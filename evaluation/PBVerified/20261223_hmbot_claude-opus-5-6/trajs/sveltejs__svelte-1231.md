# sveltejs__svelte-1231

Local evaluation result: unresolved.

Submitted patch SHA-256: `a4dc79c7d65f55d632ff4f7b8d6a968498759ddc736eb3b339a556db5b7b5280`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -60; ls . src src/* test test/js test/hydration test/hydration/samples; grep -rn "alias\|getUniqueName\|reservedNames\|userVars\|usedNames" src --include=*.ts
~~~

**Result 1**

~~~
exit code 0, 0.3s
0ac77019 -> v1.57.3
83c1e182 Merge pull request #1228 from sveltejs/scope-class-redo
b35aab37 only apply stylesheet once
92452ef3 separate AST modification into Stylesheet#reify
e4032ea5 apply CSS scoping classes directly to AST (WIP)
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.57.3",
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
    "acorn": "^5.4.1",
    "acorn-dynamic-import": "^2.0.2",
    "chalk": "^2.0.1",
    "codecov": "^2.2.0",
    "console-group": "^0.3.2",
    "css-tree": "1.0.0-alpha22",
    "eslint": "^4.3.0",
    "eslint-plugin-html": "^3.0.0",
    "eslint-plugin-import": "^2.2.0",
    "estree-walker": "^0.5.1",
    "glob": "^7.1.1",
    "is-reference": "^1.1.0",
    "jsdom": "^11.6.1",
src/config.ts
src/index.ts
src/interfaces.ts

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

src:
config.ts
css
generators
index.ts
interfaces.ts
parse
server-side-rendering
shared
utils
validate

src/css:
Selector.ts
Stylesheet.ts
gatherPossibleValues.ts

src/generators:
Generator.ts
dom
nodes
server-side-rendering
wrapModule.ts

src/parse:
index.ts
read
state
utils

src/server-side-rendering:
register.js

src/shared:
_build.js
dom.js
index.js
transitions.js
utils.js

src/utils:
CodeBuilder.ts
CompileError.ts
__test__.ts
annotateWithScopes.ts
clone.ts
createDebuggingComment.ts
deindent.ts
fixAttributeCasing.ts
flattenReference.ts
fullCharCodeAt.ts
getCodeFrame.ts
getExpressionPrecedence.ts
getName.ts
getObject.ts
getStaticAttributeValue.ts
getTailSnippet.ts
globalWhitelist.ts
hash.ts
isThisGetCallExpression.ts
isValidIdentifier.ts
isVoidElementName.ts
list.ts
namespaces.ts
patterns.ts
removeNode.ts
repeat.ts
reservedNames.ts
stringify.ts
stringifyProps.ts
trim.ts
validCalleeObjects.ts
walkThroughTopFunctionScope.ts

src/validate:
html
index.ts
js
utils

test:
create
css
custom-elements
formats
helpers.js
hydration
js
parser
preprocess
runtime
server-side-rendering
setup.js
sourcemaps
store
test.js
validator

test/hydration:
index.js
samples

test/hydration/samples:
basic
binding-input
component
component-in-element
dynamic-text
dynamic-text-changed
each-block
each-block-arg-clash
element-attribute-added
element-attribute-changed
element-attribute-removed
element-attribute-unchanged
element-nested
element-ref
event-handler
if-block
if-block-anchor
if-block-false
if-block-update
raw
top-level-text

test/js:
README.md
index.js
samples
update.js
src/utils/reservedNames.ts:1:const reservedNames = new Set([
src/utils/reservedNames.ts:52:export default reservedNames;
src/validate/js/propValidators/computed.ts:5:import reservedNames from '../../../utils/reservedNames';
src/validate/js/propValidators/computed.ts:38:		if (reservedNames.has(name)) {
src/interfaces.ts:73:	helpers?: { name: string, alias: string }[];
src/generators/Generator.ts:9:import reservedNames from '../utils/reservedNames';
src/generators/Generator.ts:113:	userVars: Set<string>;
src/generators/Generator.ts:115:	aliases: Map<string, string>;
src/generators/Generator.ts:116:	usedNames: Set<string>;
src/generators/Generator.ts:157:		this.userVars = new Set();
src/generators/Generator.ts:159:		this.aliases = new Map();
src/generators/Generator.ts:160:		this.usedNames = new Set();
src/generators/Generator.ts:166:		this.name = this.alias(name);
src/generators/Generator.ts:194:	alias(name: string) {
src/generators/Generator.ts:195:		if (!this.aliases.has(name)) {
src/generators/Generator.ts:196:			this.aliases.set(name, this.getUniqueName(name));
src/generators/Generator.ts:199:		return this.aliases.get(name);
src/generators/Generator.ts:269:						const alias = self.templateVars.get(`helpers-${name}`);
src/generators/Generator.ts:270:						if (alias !== name) code.overwrite(object.start, object.end, alias);
src/generators/Generator.ts:363:	getUniqueName(name: string) {
src/generators/Generator.ts:365:		let alias = name;
src/generators/Generator.ts:368:			reservedNames.has(alias) ||
src/generators/Generator.ts:369:			this.userVars.has(alias) ||
src/generators/Generator.ts:370:			this.usedNames.has(alias);
src/generators/Generator.ts:371:			alias = `${name}_${i++}`
src/generators/Generator.ts:373:		this.usedNames.add(alias);
src/generators/Generator.ts:374:		return alias;
src/generators/Generator.ts:377:	getUniqueNameMaker() {
src/generators/Generator.ts:384:		reservedNames.forEach(add);
src/generators/Generator.ts:385:		this.userVars.forEach(add);
src/generators/Generator.ts:389:			let alias = name;
src/generators/Generator.ts:392:				this.usedNames.has(alias) ||
src/generators/Generator.ts:393:
...[3471 characters omitted]...
/index.ts:437:							if (alias !== node.name)
src/generators/dom/index.ts:438:								code.overwrite(node.start, node.end, alias);
src/generators/dom/index.ts:452:				inlineHelpers += `\n\nvar ${generator.alias('transitionManager')} = window.${global} || (window.${global} = ${code});\n\n`;
src/generators/dom/index.ts:454:				const alias = generator.alias(expression.id.name);
src/generators/dom/index.ts:455:				if (alias !== expression.id.name)
src/generators/dom/index.ts:456:					code.overwrite(expression.id.start, expression.id.end, alias);
src/generators/nodes/Slot.ts:3:import reservedNames from '../../utils/reservedNames';
src/generators/nodes/Slot.ts:22:		this.var = block.getUniqueName('slot');
src/generators/nodes/Slot.ts:39:		const content_name = block.getUniqueName(`slot_content_${slotName}`);
src/generators/nodes/Slot.ts:40:		const prop = !isValidIdentifier(slotName) || (generator.legacy && reservedNames.has(slotName)) ? `["${slotName}"]` : `.${slotName}`;
src/generators/nodes/Slot.ts:47:			? block.getUniqueName(`${content_name}_before`)
src/generators/nodes/Slot.ts:51:			? block.getUniqueName(`${content_name}_after`)
src/generators/nodes/EachBlock.ts:30:		this.var = block.getUniqueName(`each`);
src/generators/nodes/EachBlock.ts:31:		this.iterations = block.getUniqueName(`${this.var}_blocks`);
src/generators/nodes/EachBlock.ts:32:		this.each_context = block.getUniqueName(`${this.var}_context`);
src/generators/nodes/EachBlock.ts:39:			name: this.generator.getUniqueName('create_each_block'),
src/generators/nodes/EachBlock.ts:67:		const context = this.block.getUniqueName(this.context);
src/generators/nodes/EachBlock.ts:72:				const context = this.block.getUniqueName(this.destructuredContexts[i]);
src/generators/nodes/EachBlock.ts:97:				name: this.generator.getUniqueName(`${this.block.name}_else`),
src/generators/nodes/EachBlock.ts:125:			? block.getUniqueName(`${each}_anchor`)
src/generators/nodes/EachBlock.ts:167:			const each_block_else = generator.getUniqueName(`${each}_else`);
src/generators/nodes/EachBlock.ts:251:		const key = block.getUniqueName('key');
src/generators/nodes/EachBlock.ts:252:		const lookup = block.getUniqueName(`${each}_lookup`);
src/generators/nodes/EachBlock.ts:253:		const iteration = block.getUniqueName(`${each}_iteration`);
src/generators/nodes/EachBlock.ts:254:		const head = block.getUniqueName(`${each}_head`);
src/generators/nodes/EachBlock.ts:255:		const last = block.getUniqueName(`${each}_last`);
src/generators/nodes/EachBlock.ts:256:		const expected = block.getUniqueName(`${each}_expected`);
src/generators/nodes/EachBlock.ts:265:			this.block.first = this.block.getUniqueName('first');
src/generators/nodes/EachBlock.ts:323:			const fn = block.getUniqueName(`${each}_outro`);
src/generators/nodes/EachBlock.ts:347:			const fn = block.getUniqueName(`${each}_destroy`);
src/generators/nodes/EachBlock.ts:550:			const outro = block.getUniqueName('outro');
src/generators/nodes/IfBlock.ts:39:			node.var = block.getUniqueName(`if_block`);
src/generators/nodes/IfBlock.ts:45:				name: generator.getUniqueName(`create_if_block`),
src/generators/nodes/IfBlock.ts:64:					name: generator.getUniqueName(`create_if_block`),
src/generators/nodes/IfBlock.ts:101:			? block.getUniqueName(`${name}_anchor`)
src/generators/nodes/IfBlock.ts:150:		const select_block_type = this.generator.getUniqueName(`select_block_type`);
src/generators/nodes/IfBlock.ts:151:		const current_block_type = block.getUniqueName(`current_block_type`);
src/generators/nodes/IfBlock.ts:224:		const select_block_type = block.getUniqueName(`select_block_type`);
src/generators/nodes/IfBlock.ts:225:		const current_block_type_index = block.getUniqueName(`current_block_type_index`);
src/generators/nodes/IfBlock.ts:226:		const previous_block_index = block.getUniqueName(`previous_block_index`);
src/generators/nodes/IfBlock.ts:227:		const if_block_creators = block.getUniqueName(`if_block_creators`);
src/generators/nodes/IfBlock.ts:228:		const if_blocks = block.getUniqueName(`if_blocks`);
src/generators/nodes/Title.ts:61:			const last = shouldCache && block.getUniqueName(
src/generators/nodes/Window.ts:7:import reservedNames from '../../utils/reservedNames';
src/generators/nodes/Window.ts:67:						`${block.alias('component')}.`
src/generators/nodes/Window.ts:71:				const handlerName = block.getUniqueName(`onwindow${attribute.name}`);
src/generators/nodes/Window.ts:115:		const lock = block.getUniqueName(`window_updating`);
src/generators/nodes/Window.ts:116:		const clear = block.getUniqueName(`clear_window_updating`);
src/generators/nodes/Window.ts:117:		const timeout = block.getUniqueName(`window_updating_timeout`);
src/generators/nodes/Window.ts:120:			const handlerName = block.getUniqueName(`onwindow${event}`);
src/generators/nodes/Window.ts:159:			const observerCallback = block.getUniqueName(`scrollobserver`);
src/generators/nodes/Window.ts:199:			const handlerName = block.getUniqueName(`onlinestatuschanged`);
src/generators/nodes/Attribute.ts:147:			const last = (shouldCache || isSelectValueAttribute) && block.getUniqueName(
src/generators/nodes/Attribute.ts:164:				const i = block.getUniqueName('i');
src/generators/nodes/Attribute.ts:165:				const option = block.getUniqueName('option');
src/generators/nodes/AwaitBlock.ts:26:		this.var = block.getUniqueName('await_block');
src/generators/nodes/AwaitBlock.ts:40:				name: this.generator.getUniqueName(`create_${status}_block`),
src/generators/nodes/AwaitBlock.ts:47:				child.block.contexts.set(arg, arg); // TODO should be using getUniqueName
src/generators/nodes/AwaitBlock.ts:78:		const promise = block.getUniqueName(`promise`);
src/generators/nodes/AwaitBlock.ts:79:		const resolved = block.getUniqueName(`resolved`);
src/generators/nodes/AwaitBlock.ts:80:		const await_block = block.getUniqueName(`await_block`);
src/generators/nodes/AwaitBlock.ts:81:		const await_block_type = block.getUniqueName(`await_block_type`);
src/generators/nodes/AwaitBlock.ts:82:		const token = block.getUniqueName(`token`);
src/generators/nodes/AwaitBlock.ts:83:		const await_token = block.getUniqueName(`await_token`);
src/generators/nodes/AwaitBlock.ts:84:		const handle_promise = block.getUniqueName(`handle_promise`);
src/generators/nodes/AwaitBlock.ts:85:		const replace_await_block = block.getUniqueName(`replace_await_block`);
src/generators/nodes/AwaitBlock.ts:86:		const old_block = block.getUniqueName(`old_block`);
src/generators/nodes/AwaitBlock.ts:87:		const value = block.getUniqueName(`value`);
src/generators/nodes/AwaitBlock.ts:88:		const error = block.getUniqueName(`error`);
src/generators/nodes/shared/Node.ts:146:			? block.getUniqueName(`${this.var}_anchor`)
src/generators/nodes/shared/Tag.ts:20:		const value = shouldCache && block.getUniqueName(`${this.var}_value`);
src/generators/nodes/Binding.ts:85:			const last = block.getUniqueName(`${node.var}_is_paused`);
src/generators/nodes/RawMustacheTag.ts:9:		this.var = block.getUniqueName('raw');
src/generators/nodes/RawMustacheTag.ts:24:			? block.getUniqueName(`${name}_before`)
src/generators/nodes/RawMustacheTag.ts:28:			? block.getUniqueName(`${name}_after`)
src/generators/nodes/MustacheTag.ts:8:		this.var = block.getUniqueName('text');
src/generators/nodes/Text.ts:44:		this.var = block.getUniqueName(`text`);
src/generators/nodes/Component.ts:9:import reservedNames from '../../utils/reservedNames';
src/generators/nodes/Component.ts:15:	if (!isValidIdentifier || (legacy && reservedNames.has(name))) return `"${name}"`;
src/generators/nodes/Component.ts:51:		this.var = block.getUniqueName(
src/generators/nodes/Component.ts:140:				name_updating = block.alias(`${name}_updating`);
src/generators/nodes/Component.ts:141:				name_initial_data = block.getUniqueName(`${name}_initial_data`);
src/generators/nodes/Component.ts:258:			value: block.getUniqueName('switch_value'),
src/generators/nodes/Component.ts:259:			props: block.getUniqueName('switch_props')
src/generators/nodes/Component.ts:520:			`${block.alias('component')}.`
src/generators/nodes/Component.ts:536:			${block.alias('component')}.fire('${handler.name}', event);
src/generators/nodes/Component.ts:542:		var: block.getUniqueName(`${node.var}_${handler.name}`),
src/generators/nodes/Element.ts:6:import reservedNames from '../../utils/reservedNames';
src/generators/nodes/Element.ts:141:		this.var = block.getUniqueName(
src/generators/nodes/Element.ts:167:			parentNodes: parentNodes && block.getUniqueName(`${this.var}_nodes`) // if we're in unclaimable territory, i.e. <head>, parentNodes is null
src/generators/nodes/Element.ts:262:						`${block.alias('component')}.`
src/generators/nodes/Element.ts:282:						return `var state = ${block.alias('component')}.get();`;
src/generators/nodes/Element.ts:298:			const handlerName = (shouldHoist ? generator : block).getUniqueName(
src/generators/nodes/Element.ts:305:					`var ${block.alias('component')} = ${ctx}._svelte.component;`}
src/generators/nodes/Element.ts:309:					`${block.alias('component')}.fire("${attribute.name}", event);`}
src/generators/nodes/Element.ts:451:			block.getUniqueName(`${this.var}_updating`) :
src/generators/nodes/Element.ts:466:			const handler = block.getUniqueName(`${this.var}_${group.events.join('_')}_handler`);
src/generators/nodes/Element.ts:503:				animation_frame = block.getUniqueName(`${this.var}_animationframe`);
src/generators/nodes/Element.ts:562:			const name = block.getUniqueName(`${this.var}_transition`);
src/generators/nodes/Element.ts:588:			const introName = intro && block.getUniqueName(`${this.var}_intro`);
src/generators/nodes/Element.ts:589:			const outroName = outro && block.getUniqueName(`${this.var}_outro`);
src/generators/nodes/Element.ts:729:	const isLegacyPropName = legacy && reservedNames.has(name);
src/parse/index.ts:7:import reservedNames from '../utils/reservedNames';
src/parse/index.ts:169:		if (reservedNames.has(identifier)) {
src/parse/state/mustache.ts:4:import reservedNames from '../../utils/reservedNames';

~~~

#### 2. bash

~~~
cd /testbed; cat src/generators/Generator.ts src/generators/dom/index.ts; cat test/hydration/index.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
import MagicString, { Bundle } from 'magic-string';
import isReference from 'is-reference';
import { walk, childKeys } from 'estree-walker';
import { getLocator } from 'locate-character';
import deindent from '../utils/deindent';
import CodeBuilder from '../utils/CodeBuilder';
import getCodeFrame from '../utils/getCodeFrame';
import flattenReference from '../utils/flattenReference';
import reservedNames from '../utils/reservedNames';
import namespaces from '../utils/namespaces';
import { removeNode, removeObjectKey } from '../utils/removeNode';
import wrapModule from './wrapModule';
import annotateWithScopes, { Scope } from '../utils/annotateWithScopes';
import getName from '../utils/getName';
import clone from '../utils/clone';
import Stylesheet from '../css/Stylesheet';
import { test } from '../config';
import nodes from './nodes/index';
import { Node, GenerateOptions, Parsed, CompileOptions, CustomElementOptions } from '../interfaces';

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

// We need to tell estree-walker that it should always
// look for an `else` block, otherwise it might get
// the wrong idea about the shape of each/if blocks
childKeys.EachBlock = childKeys.IfBlock = ['children', 'else'];
childKeys.Attribute = ['value'];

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

		this.computations = [];
		this.templateProperties = {};

		this.walkJs(dom);
		this.name = this.alias(name);

		if (options.customElement === true) {
			this.customElement = {
				tag: this.tag,
				props: this.props
			}
		} else {
			this.customElement = options.customElement;
		}

		if (this.customElement && !this.customElement.tag) {
			throw new Error(`No tag name specified`); // TODO better error
		}

		this.walkTemplate();
		if (!this.customElement) this.stylesheet.reify();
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
					i
...[24974 characters omitted]...
r.slots.size && `this._slotted = options.slots || {};`}

		${generator.customElement ?
			deindent`
				this.attachShadow({ mode: 'open' });
				${css && `this.shadowRoot.innerHTML = \`<style>${escape(css, { onlyEscapeAtSymbol: true }).replace(/\\/g, '\\\\')}${options.dev ? `\n/*# sourceMappingURL=${cssMap.toUrl()} */` : ''}</style>\`;`}
			` :
			(generator.stylesheet.hasStyles && options.css !== false &&
			`if (!document.getElementById("${generator.stylesheet.id}-style")) @add_css();`)
		}

		${templateProperties.oncreate && `var _oncreate = %oncreate.bind(this);`}

		${(templateProperties.oncreate || generator.hasComponents || generator.hasComplexBindings || generator.hasIntroTransitions) && deindent`
			if (!options.root) {
				this._oncreate = [];
				${(generator.hasComponents || generator.hasComplexBindings) && `this._beforecreate = [];`}
				${(generator.hasComponents || generator.hasIntroTransitions) && `this._aftercreate = [];`}
			}
		`}

		${generator.slots.size && `this.slots = {};`}

		this._fragment = @create_main_fragment(this, this._state);

		${(templateProperties.oncreate) && deindent`
			this.root._oncreate.push(_oncreate);
		`}

		${generator.customElement ? deindent`
			this._fragment.c();
			this._fragment.${block.hasIntroMethod ? 'i' : 'm'}(this.shadowRoot, null);

			if (options.target) this._mount(options.target, options.anchor);
		` : deindent`
			if (options.target) {
				${generator.hydratable
					? deindent`
						var nodes = @children(options.target);
						options.hydrate ? this._fragment.l(nodes) : this._fragment.c();
						nodes.forEach(@detachNode);
					` :
					deindent`
						${options.dev && `if (options.hydrate) throw new Error("options.hydrate only works if the component was compiled with the \`hydratable: true\` option");`}
						this._fragment.c();
					`}
				this._mount(options.target, options.anchor);

				${(generator.hasComponents || generator.hasComplexBindings || templateProperties.oncreate || generator.hasIntroTransitions) && deindent`
					${generator.hasComponents && `this._lock = true;`}
					${(generator.hasComponents || generator.hasComplexBindings) && `@callAll(this._beforecreate);`}
					${(generator.hasComponents || templateProperties.oncreate) && `@callAll(this._oncreate);`}
					${(generator.hasComponents || generator.hasIntroTransitions) && `@callAll(this._aftercreate);`}
					${generator.hasComponents && `this._lock = false;`}
				`}
			}
		`}
	`;

	if (generator.customElement) {
		const props = generator.props || Array.from(generator.expectedProperties);

		builder.addBlock(deindent`
			class ${name} extends HTMLElement {
				constructor(options = {}) {
					super();
					${constructorBody}
				}

				static get observedAttributes() {
					return ${JSON.stringify(props)};
				}

				${props.map(prop => deindent`
					get ${prop}() {
						return this.get('${prop}');
					}

					set ${prop}(value) {
						this.set({ ${prop}: value });
					}
				`).join('\n\n')}

				${generator.slots.size && deindent`
					connectedCallback() {
						Object.keys(this._slotted).forEach(key => {
							this.appendChild(this._slotted[key]);
						});
					}`}

				attributeChangedCallback(attr, oldValue, newValue) {
					this.set({ [attr]: newValue });
				}

				${(generator.hasComponents || generator.hasComplexBindings || templateProperties.oncreate || generator.hasIntroTransitions) && deindent`
					connectedCallback() {
						${generator.hasComponents && `this._lock = true;`}
						${(generator.hasComponents || generator.hasComplexBindings) && `@callAll(this._beforecreate);`}
						${(generator.hasComponents || templateProperties.oncreate) && `@callAll(this._oncreate);`}
						${(generator.hasComponents || generator.hasIntroTransitions) && `@callAll(this._aftercreate);`}
						${generator.hasComponents && `this._lock = false;`}
					}
				`}
			}

			customElements.define("${generator.tag}", ${name});
			@assign(${prototypeBase}, ${proto}, {
				_mount(target, anchor) {
					target.insertBefore(this, anchor);
				},

				_unmount() {
					this.parentNode.removeChild(this);
				}
			});
		`);
	} else {
		builder.addBlock(deindent`
			function ${name}(options) {
				${constructorBody}
			}

			@assign(${prototypeBase}, ${proto});
		`);
	}

	const immutable = templateProperties.immutable ? templateProperties.immutable.value.value : options.immutable;

	builder.addBlock(deindent`
		${options.dev && deindent`
			${name}.prototype._checkReadOnly = function _checkReadOnly(newState) {
				${Array.from(generator.readonly).map(
					prop =>
						`if ('${prop}' in newState && !this._updatingReadonlyProperty) throw new Error("${debugName}: Cannot set read-only property '${prop}'");`
				)}
			};
		`}

		${computations.length ? deindent`
			${name}.prototype._recompute = function _recompute(changed, state) {
				${computationBuilder}
			}
		` : (!sharedPath && `${name}.prototype._recompute = @noop;`)}

		${templateProperties.setup && `%setup(${name});`}

		${templateProperties.preload && `${name}.preload = %preload;`}

		${immutable && `${name}.prototype._differs = @_differsImmutable;`}
	`);

	const usedHelpers = new Set();

	let result = builder
		.toString()
		.replace(/(%+|@+)(\w*(?:-\w*)?)/g, (match: string, sigil: string, name: string) => {
			if (sigil === '@') {
				if (name in shared) {
					if (options.dev && `${name}Dev` in shared) name = `${name}Dev`;
					usedHelpers.add(name);
				}

				return generator.alias(name);
			}

			if (sigil === '%') {
				return generator.templateVars.get(name);
			}

			return sigil.slice(1) + name;
		});

	let helpers;

	if (sharedPath) {
		if (format !== 'es' && format !== 'cjs') {
			throw new Error(`Components with shared helpers must be compiled with \`format: 'es'\` or \`format: 'cjs'\``);
		}
		const used = Array.from(usedHelpers).sort();
		helpers = used.map(name => {
			const alias = generator.alias(name);
			return { name, alias };
		});
	} else {
		let inlineHelpers = '';

		usedHelpers.forEach(key => {
			const str = shared[key];
			const code = new MagicString(str);
			const expression = parseExpressionAt(str, 0);

			let { scope } = annotateWithScopes(expression);

			walk(expression, {
				enter(node: Node, parent: Node) {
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

				leave(node: Node) {
					if (node._scope) scope = scope.parent;
				},
			});

			if (key === 'transitionManager') {
				// special case
				const global = `_svelteTransitionManager`;

				inlineHelpers += `\n\nvar ${generator.alias('transitionManager')} = window.${global} || (window.${global} = ${code});\n\n`;
			} else {
				const alias = generator.alias(expression.id.name);
				if (alias !== expression.id.name)
					code.overwrite(expression.id.start, expression.id.end, alias);

				inlineHelpers += `\n\n${code}`;
			}
		});

		result += inlineHelpers;
	}

	const filename = options.filename && (
		typeof process !== 'undefined' ? options.filename.replace(process.cwd(), '').replace(/^[\/\\]/, '') : options.filename
	);

	return generator.generate(result, options, {
		banner: `/* ${filename ? `${filename} ` : ``}generated by Svelte v${"__VERSION__"} */`,
		sharedPath,
		helpers,
		name,
		format,
	});
}
import assert from 'assert';
import path from 'path';
import fs from 'fs';

import {
	showOutput,
	loadConfig,
	loadSvelte,
	env,
	setupHtmlEqual
} from '../helpers.js';

let compileOptions = null;

function getName(filename) {
	const base = path.basename(filename).replace('.html', '');
	return base[0].toUpperCase() + base.slice(1);
}

describe('hydration', () => {
	before(() => {
		const svelte = loadSvelte();

		require.extensions['.html'] = function(module, filename) {
			const options = Object.assign(
				{ filename, name: getName(filename), hydratable: true, format: 'cjs' },
				compileOptions
			);

			const { code } = svelte.compile(fs.readFileSync(filename, 'utf-8'), options);

			return module._compile(code, filename);
		};

		return setupHtmlEqual();
	});

	function runTest(dir) {
		if (dir[0] === '.') return;

		const config = loadConfig(`./hydration/samples/${dir}/_config.js`);

		if (config.solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		(config.skip ? it.skip : config.solo ? it.only : it)(dir, () => {
			const cwd = path.resolve(`test/hydration/samples/${dir}`);

			compileOptions = config.compileOptions || {};
			compileOptions.shared = path.resolve('shared.js');
			compileOptions.dev = config.dev;
			compileOptions.hydrate = true;

			const window = env();

			try {
				global.window = window;

				let SvelteComponent;

				try {
					SvelteComponent = require(`${cwd}/main.html`);
				} catch (err) {
					throw err;
				}

				const target = window.document.body;
				target.innerHTML = fs.readFileSync(`${cwd}/_before.html`, 'utf-8');

				const snapshot = config.snapshot ? config.snapshot(target) : {};

				const component = new SvelteComponent({
					target,
					hydrate: true,
					data: config.data
				});

				assert.htmlEqual(target.innerHTML, fs.readFileSync(`${cwd}/_after.html`, 'utf-8'));

				if (config.test) {
					config.test(assert, target, snapshot, component, window);
				} else {
					component.destroy();
					assert.equal(target.innerHTML, '');
				}
			} catch (err) {
				showOutput(cwd, { shared: 'svelte/shared.js' }); // eslint-disable-line no-console
				throw err;
			}

			if (config.show) showOutput(cwd, { shared: 'svelte/shared.js' });
		});
	}

	fs.readdirSync('test/hydration/samples').forEach(dir => {
		runTest(dir, null);
	});
});

~~~

#### 3. bash

~~~
cd /testbed; cat src/generators/dom/Block.ts; git log --oneline -i --grep="conflict\|deconflict\|shadow\|helper" | head -30
~~~

**Result 3**

~~~
exit code 0, 0.2s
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
	contextTypes?: Map<string, string>;
	indexes?: Map<string, string>;
	changeableIndexes?: Map<string, boolean>;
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
	contextTypes: Map<string, string>;
	indexes: Map<string, string>;
	changeableIndexes: Map<string, boolean>;
	dependencies: Set<string>;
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
		this.contextTypes = options.contextTypes;
		this.indexes = options.indexes;
		this.changeableIndexes = options.changeableIndexes;
		this.dependencies = new Set();

		this.indexNames = options.indexNames;
		this.listNames = options.listNames;

		this.indexName = options.indexName;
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

		this.getUniqueName = this.generator.getUniqueNameMaker();
		this.variables = new Map();

		this.aliases = new Map()
			.set('component', this.getUniqueName('component'))
			.set('state', this.getUniqueName('state'));
		if (this.key) this.aliases.set('key', this.getUniqueName('key'));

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
		return new Block(Object.assign({}, this, { key: null }, options, { parent: this }));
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

		// TODO `this.contexts` is possibly redundant post-#1122
		const initializers = [];
		const updaters = [];
		this.contexts.forEach((alias, name) => {
			// TODO only the ones that are actually used in this block...
			const assignment = `${alias} = state.${name}`;

			initializers.push(assignment);
			updaters.push(`${assignment};`);

			this.hasUpdateMethod = true;
		});

		this.indexNames.forEach((alias, name) => {
			// TODO only the ones that are actually used in this block...
			const assignment = `${alias} = state.${alias}`; // TODO this is wrong!!!

			initializers.push(assignment);
			updaters.push(`${assignment};`);

			this.hasUpdateMethod = true;
		});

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

		if (!this.builders.hydrate.isEmpty()) {
			properties.addBlock(deindent`
				h: function hydrate() {
					${this.builders.hydrate}
				},
			`);
		}

		if (this.builders.mount.isEmpty()) {
			properties.addBlock(`m: @noop,`);
		} else {
			properties.addBlock(deindent`
				m: function mount(#target, anchor) {
					${this.builders.mount}
				},
			`);
		}

		if (this.hasUpdateMethod) {
			if (this.builders.update.isEmpty() && updaters.length === 0) {
				properties.addBlock(`p: @noop,`);
			} else {
				properties.addBlock(deindent`
					p: function update(changed, state) {
						${updaters}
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
					o: function outro(#outrocallback) {
						if (${outroing}) return;
						${outroing} = true;
						${hasIntros && `${introing} = false;`}

						var #outros = ${this.outros};

						${this.builders.outro}
					},
				`);
			} else {
				properties.addBlock(deindent`
					o: @run,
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
			function ${this.name}(#component${this.key ? `, ${localKey}` : ''}, state) {
				${initializers.length > 0 &&
					`var ${initializers.join(', ')};`}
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
				};
			}
		`.replace(/(#+)(\w*)/g, (match: string, sigil: string, name: string) => {
			return sigil === '#' ? this.alias(name) : sigil.slice(1) + name;
		});
	}
}
ba770b69 Merge pull request #1092 from sveltejs/gh-1079-alt
728d2fa9 deconflict referenced globals - fixes #1079
bc505161 deconflict properly
bc7ade0b Merge pull request #1019 from sveltejs/gh-1012
e4d257da deconflict computed properties with arguments to _recompute - fixes #1012
b2b3588c use helper
70750a9d Merge pull request #920 from sveltejs/gh-919
f80cc613 add tslib and use importHelpers - fixes #919
49403d43 deconflict
446fff38 Merge pull request #845 from sveltejs/gh-840
770c1495 escape shadow DOM CSS - fixes #840
1bdd624b prevent accidentally reintroducing ES6 into shared helpers
5f2ea34d always attach fragment to shadow root (fixes #821)
186b770e use helper for setting styles
8b9380fb Merge pull request #755 from sveltejs/gh-744
86fb0e4c handle set after destroy, and move destroy into shared helpers
b99e9207 reuse helper
608f8943 Merge pull request #733 from sveltejs/gh-375
70a99925 use helper to encapsulate styles, rather than being repetitious (fixes #375)
f485c256 create reusable walkRules helper
b1d1cea3 Merge pull request #674 from sveltejs/gh-655
7ad4befd deconflict name with imports (#655)
078f3ad8 simplify helpers
a538f7a0 update tests to use new assign helper
1db0d465 Merge pull request #600 from sveltejs/gh-575
75ea5275 always use helpers if referenced, not just for CallExpressions, and warn on context clashes (#575)
e796fefc stringify helpers before bundling
8ff66f34 Merge pull request #553 from sveltejs/gh-538
ccafb11c correctly handle when helper functions have been internally renamed in Svelte bundle (#538)
0ed26a80 Merge pull request #499 from sveltejs/gh-495

~~~

#### 4. bash

~~~
cd /testbed; sed -n 200,420p src/generators/Generator.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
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
							// this is true for 'reserved' names like `state` and `component`,
							// also destructured contexts
							code.overwrite(
								node.start,
								node.start + name.length,
								contextName,
								{ storeName: true, contentOnly: false }
							);

							const destructuredName = contextName.replace(/\[\d+\]/, '');
							if (destructuredName !== contextName) {
								// so that hoisting the context works correctly
								usedContexts.add(destructuredName);
							}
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

	getUniqueNameMaker() {
		const localUsedNames = new Set();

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

	walkJs(dom: boolean) {
		const {
			code,
			source,
			computations,
			templateProperties,
			imports
		} = this;

		const { js } = this.parsed;

		const componentDefinition = new CodeBuilder();

		if (js) {
			this.addSourcemapLocations(js.content);

			const indentation = detectIndentation(source.slice(js.start, js.end));
			const indentationLevel = getIndentationLevel(source, js.content.body[0].start);
			const indentExclusionRanges = getIndentExclusionRanges(js.content);


~~~

#### 5. bash

~~~
cd /testbed; sed -n 420,760p src/generators/Generator.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s

			const { scope, globals } = annotateWithScopes(js.content);

			scope.declarations.forEach(name => {
				this.userVars.add(name);
			});

			globals.forEach(name => {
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
					templateProperties[getName(prop.key)] = prop;
				});

				['helpers', 'events', 'components', 'transitions'].forEach(key => {
					if (templateProperties[key]) {
						templateProperties[key].value.properties.forEach((prop: Node) => {
							this[key].add(getName(prop.key));
						});
					}
				});

				const addArrowFunctionExpression = (name: string, node: Node) => {
					const { body, params, async } = node;
					const fnKeyword = async ? 'async function' : 'function';

					const paramString = params.length ?
						`[✂${params[0].start}-${params[params.length - 1].end}✂]` :
						``;

					if (body.type === 'BlockStatement') {
						componentDefinition.addBlock(deindent`
							${fnKeyword} ${name}(${paramString}) [✂${body.start}-${body.end}✂]
						`);
					} else {
						componentDefinition.addBlock(deindent`
							${fnKeyword} ${name}(${paramString}) {
								return [✂${body.start}-${body.end}✂];
							}
						`);
					}
				};

				const addFunctionExpression = (name: string, node: Node) => {
					const { async } = node;
					const fnKeyword = async ? 'async function' : 'function';

					let c = node.start;
					while (this.source[c] !== '(') c += 1;
					componentDefinition.addBlock(deindent`
						${fnKeyword} ${name}[✂${c}-${node.end}✂];
					`);
				};

				const addValue = (name: string, node: Node) => {
					componentDefinition.addBlock(deindent`
						var ${name} = [✂${node.start}-${node.end}✂];
					`);
				};

				const addDeclaration = (key: string, node: Node, disambiguator?: string, conflicts?: Record<string, boolean>) => {
					const qualified = disambiguator ? `${disambiguator}-${key}` : key;

					if (node.type === 'Identifier' && node.name === key) {
						this.templateVars.set(qualified, key);
						return;
					}

					let deconflicted = key;
					if (conflicts) while (deconflicted in conflicts) deconflicted += '_'

					let name = this.getUniqueName(deconflicted);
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
						addDeclaration(getName(property.key), property.value, 'components');
					});
				}

				if (templateProperties.computed) {
					const dependencies = new Map();

					templateProperties.computed.value.properties.forEach((prop: Node) => {
						const key = getName(prop.key);
						const value = prop.value;

						const deps = value.params.map(
							(param: Node) =>
								param.type === 'AssignmentPattern' ? param.left.name : param.name
						);
						deps.forEach(dep => {
							this.expectedProperties.add(dep);
						});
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

						const prop = templateProperties.computed.value.properties.find((prop: Node) => getName(prop.key) === key);

						addDeclaration(key, prop.value, 'computed', {
							state: true,
							changed: true
						});
					};

					templateProperties.computed.value.properties.forEach((prop: Node) =>
						visit(getName(prop.key))
					);
				}

				if (templateProperties.data) {
					addDeclaration('data', templateProperties.data.value);
				}

				if (templateProperties.events && dom) {
					templateProperties.events.value.properties.forEach((property: Node) => {
						addDeclaration(getName(property.key), property.value, 'events');
					});
				}

				if (templateProperties.helpers) {
					templateProperties.helpers.value.properties.forEach((property: Node) => {
						addDeclaration(getName(property.key), property.value, 'helpers');
					});
				}

				if (templateProperties.methods && dom) {
					addDeclaration('methods', templateProperties.methods.value);
				}

				if (templateProperties.namespace) {
					const ns = templateProperties.namespace.value.value;
					this.namespace = namespaces[ns] || ns;
				}

				if (templateProperties.onrender) templateProperties.oncreate = templateProperties.onrender; // remove after v2
				if (templateProperties.oncreate && dom) {
					addDeclaration('oncreate', templateProperties.oncreate.value);
				}

				if (templateProperties.onteardown) templateProperties.ondestroy = templateProperties.onteardown; // remove after v2
				if (templateProperties.ondestroy && dom) {
					addDeclaration('ondestroy', templateProperties.ondestroy.value);
				}

				if (templateProperties.preload) {
					addDeclaration('preload', templateProperties.preload.value);
				}

				if (templateProperties.props) {
					this.props = templateProperties.props.value.elements.map((element: Node) => element.value);
				}

				if (templateProperties.setup) {
					addDeclaration('setup', templateProperties.setup.value);
				}

				if (templateProperties.store) {
					addDeclaration('store', templateProperties.store.value);
				}

				if (templateProperties.tag) {
					this.tag = templateProperties.tag.value.value;
				}

				if (templateProperties.transitions) {
					templateProperties.transitions.value.properties.forEach((property: Node) => {
						addDeclaration(getName(property.key), property.value, 'transitions');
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
	}

	walkTemplate() {
		const generator = this;
		const {
			code,
			expectedProperties,
			helpers
		} = this;
		const { html } = this.parsed;

		const contextualise = (
			node: Node, contextDependencies: Map<string, string[]>,
			indexes: Set<string>,
			isEventHandler: boolean
		) => {
			this.addSourcemapLocations(node); // TODO this involves an additional walk — can we roll it in somewhere else?
			let { scope } = annotateWithScopes(node);

			const dependencies: Set<string> = new Set();

			walk(node, {
				enter(node: Node, parent: Node) {
					code.addSourcemapLocation(node.start);
					code.addSourcemapLocation(node.end);

					if (node._scope) {
						scope = node._scope;
						return;
					}

					if (isReference(node, parent)) {
						const { name } = flattenReference(node);
						if (scope && scope.has(name) || helpers.has(name) || (name === 'event' && isEventHandler)) return;

						if (contextDependencies.has(name)) {
							contextDependencies.get(name).forEach(dependency => {
								dependencies.add(dependency);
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

		function parentIsHead(node) {
			if (!node) return false;
			if (node.type === 'Component' || node.type === 'Element') return false;
			if (node.type === 'Head') return true;

			return parentIsHead(node.parent);
		}

		walk(html, {
			enter(node: Node, parent: Node, key: string) {
				// TODO this is hacky as hell
				if (key === 'parent') return this.skip();
				node.parent = parent;

				node.generator = generator;

				if (node.type === 'Element' && (node.name === ':Component' || node.name === ':Self' || generator.components.has(node.name))) {
					node.type = 'Component';
					Object.setPrototypeOf(node, nodes.Component.prototype);
				} else if (node.type === 'Element' && node.name === 'title' && parentIsHead(parent)) { // TODO do this in parse?
					node.type = 'Title';
					Object.setPrototypeOf(node, nodes.Title.prototype);
				} else if (node.type === 'Element' && node.name === 'slot' && !generator.customElement) {
					node.type = 'Slot';

~~~

#### 6. bash

~~~
cd /testbed; sed -n 1,215p src/generators/dom/index.ts; cat src/shared/_build.js; git check-ignore src/generators/dom/shared.ts compiler shared.js; grep -o "^export function \w*\|^export var \w*" src/shared/*.js
~~~

**Result 6**

~~~
exit code 0, 0.2s
import MagicString from 'magic-string';
import isReference from 'is-reference';
import { parseExpressionAt } from 'acorn';
import annotateWithScopes from '../../utils/annotateWithScopes';
import { walk } from 'estree-walker';
import deindent from '../../utils/deindent';
import { stringify, escape } from '../../utils/stringify';
import CodeBuilder from '../../utils/CodeBuilder';
import globalWhitelist from '../../utils/globalWhitelist';
import reservedNames from '../../utils/reservedNames';
import shared from './shared';
import Generator from '../Generator';
import Stylesheet from '../../css/Stylesheet';
import Block from './Block';
import { test } from '../../config';
import { Parsed, CompileOptions, Node } from '../../interfaces';

export class DomGenerator extends Generator {
	blocks: (Block|string)[];
	readonly: Set<string>;
	metaBindings: string[];

	hydratable: boolean;
	legacy: boolean;

	hasIntroTransitions: boolean;
	hasOutroTransitions: boolean;
	hasComplexBindings: boolean;

	needsEncapsulateHelper: boolean;

	constructor(
		parsed: Parsed,
		source: string,
		name: string,
		stylesheet: Stylesheet,
		options: CompileOptions
	) {
		super(parsed, source, name, stylesheet, options, true);
		this.blocks = [];

		this.readonly = new Set();

		this.hydratable = options.hydratable;
		this.legacy = options.legacy;
		this.needsEncapsulateHelper = false;

		// initial values for e.g. window.innerWidth, if there's a <:Window> meta tag
		this.metaBindings = [];
	}

	getUniqueNameMaker() {
		const localUsedNames = new Set();

		function add(name: string) {
			localUsedNames.add(name);
		}

		reservedNames.forEach(add);
		this.userVars.forEach(add);
		for (const name in shared) {
			localUsedNames.add(test ? `${name}$` : name);
		}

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
		name,
		templateProperties,
		namespace,
	} = generator;

	parsed.html.build();
	const { block } = parsed.html;

	// prevent fragment being created twice (#1063)
	if (options.customElement) block.builders.create.addLine(`this.c = @noop;`);

	generator.stylesheet.warnOnUnusedSelectors(options.onwarn);

	const builder = new CodeBuilder();
	const computationBuilder = new CodeBuilder();
	const computationDeps = new Set();

	if (computations.length) {
		computations.forEach(({ key, deps }) => {
			deps.forEach(dep => {
				computationDeps.add(dep);
			});

			if (generator.readonly.has(key)) {
				// <:Window> bindings
				throw new Error(
					`Cannot have a computed value '${key}' that clashes with a read-only property`
				);
			}

			generator.readonly.add(key);

			const condition = `${deps.map(dep => `changed.${dep}`).join(' || ')}`;

			const statement = `if (this._differs(state.${key}, (state.${key} = %computed-${key}(${deps
				.map(dep => `state.${dep}`)
				.join(', ')})))) changed.${key} = true;`;

			computationBuilder.addConditional(condition, statement);
		});
	}

	if (generator.javascript) {
		builder.addBlock(generator.javascript);
	}

	const { css, cssMap } = generator.stylesheet.render(options.filename, !generator.customElement);
	const styles = generator.stylesheet.hasStyles && stringify(options.dev ?
		`${css}\n/*# sourceMappingURL=${cssMap.toUrl()} */` :
		css, { onlyEscapeAtSymbol: true });

	if (styles && generator.options.css !== false && !generator.customElement) {
		builder.addBlock(deindent`
			function @add_css() {
				var style = @createElement("style");
				style.id = '${generator.stylesheet.id}-style';
				style.textContent = ${styles};
				@appendNode(style, document.head);
			}
		`);
	}

	generator.blocks.forEach(block => {
		builder.addBlock(block.toString());
	});

	const sharedPath: string = options.shared === true
		? 'svelte/shared.js'
		: options.shared || '';

	const prototypeBase =
		`${name}.prototype` +
		(templateProperties.methods ? `, %methods` : '');
	const proto = sharedPath
		? `@proto`
		: deindent`
		{
			${['destroy', 'get', 'fire', 'observe', 'on', 'set', 'teardown', '_set', '_mount', '_unmount', '_differs']
				.map(n => `${n}: @${n === 'teardown' ? 'destroy' : n}`)
				.join(',\n')}
		}`;

	const debugName = `<${generator.customElement ? generator.tag : name}>`;

	// generate initial state object
	const expectedProperties = Array.from(generator.expectedProperties);
	const globals = expectedProperties.filter(prop => globalWhitelist.has(prop));
	const storeProps = options.store || templateProperties.store ? expectedProperties.filter(prop => prop[0] === '$') : [];
	const initialState = [];

	if (globals.length > 0) {
		initialState.push(`{ ${globals.map(prop => `${prop} : ${prop}`).join(', ')} }`);
	}

	if (storeProps.length > 0) {
		initialState.push(`this.store._init([${storeProps.map(prop => `"${prop.slice(1)}"`)}])`);
	}

	if (templateProperties.data) {
		initialState.push(`%data()`);
	} else if (globals.length === 0 && storeProps.length === 0) {
		initialState.push('{}');
	}

	initialState.push(`options.data`);

	const constructorBody = deindent`
		${options.dev && `this._debugName = '${debugName}';`}
		${options.dev && !generator.customElement &&
			`if (!options || (!options.target && !options.root)) throw new Error("'target' is a required option");`}
		@init(this, options);
		${templateProperties.store && `this.store = %store();`}
		${generator.usesRefs && `this.refs = {};`}
		this._state = @assign(${initialState.join(', ')});
		${storeProps.length > 0 && `this.store._add(this, [${storeProps.map(prop => `"${prop.slice(1)}"`)}]);`}
		${generator.metaBindings}
		${computations.length && `this._recompute({ ${Array.from(computationDeps).map(dep => `${dep}: 1`).join(', ')} }, this._state);`}
		${options.dev &&
			Array.from(generator.expectedProperties).map(prop => {
				const message = generator.components.has(prop) ?
					`${debugName} expected to find '${prop}' in \`data\`, but found it in \`components\` instead` :
					`${debugName} was created without expected data property '${prop}'`;

				const conditions = [`!('${prop}' in this._state)`];
const fs = require('fs');
const path = require('path');
const acorn = require('acorn');

const declarations = {};

fs.readdirSync(__dirname).forEach(file => {
	if (!/^[a-z]+\.js$/.test(file)) return;

	const source = fs.readFileSync(path.join(__dirname, file), 'utf-8');
	const ast = acorn.parse(source, {
		ecmaVersion: 6,
		sourceType: 'module'
	});

	ast.body.forEach(node => {
		if (node.type !== 'ExportNamedDeclaration') return;

		// check no ES6+ slipped in
		acorn.parse(source.slice(node.declaration.start, node.end), {
			ecmaVersion: 5
		});

		const declaration = node.declaration;
		if (!declaration) return;

		const name = declaration.type === 'VariableDeclaration'
			? declaration.declarations[0].id.name
			: declaration.id.name;

		const value = declaration.type === 'VariableDeclaration'
			? declaration.declarations[0].init
			: declaration;

		declarations[name] = source.slice(value.start, value.end);
	});
});

fs.writeFileSync(
	'src/generators/dom/shared.ts',
	`// this file is auto-generated, do not edit it
const shared: Record<string, string> = ${JSON.stringify(declarations, null, '\t')};

export default shared;`
);
src/generators/dom/shared.ts
compiler
shared.js
src/shared/dom.js:export function appendNode
src/shared/dom.js:export function insertNode
src/shared/dom.js:export function detachNode
src/shared/dom.js:export function detachBetween
src/shared/dom.js:export function detachBefore
src/shared/dom.js:export function detachAfter
src/shared/dom.js:export function reinsertBetween
src/shared/dom.js:export function reinsertChildren
src/shared/dom.js:export function reinsertAfter
src/shared/dom.js:export function reinsertBefore
src/shared/dom.js:export function destroyEach
src/shared/dom.js:export function createFragment
src/shared/dom.js:export function createElement
src/shared/dom.js:export function createSvgElement
src/shared/dom.js:export function createText
src/shared/dom.js:export function createComment
src/shared/dom.js:export function addListener
src/shared/dom.js:export function removeListener
src/shared/dom.js:export function setAttribute
src/shared/dom.js:export function setXlinkAttribute
src/shared/dom.js:export function getBindingGroupValue
src/shared/dom.js:export function toNumber
src/shared/dom.js:export function timeRangesToArray
src/shared/dom.js:export function children
src/shared/dom.js:export function claimElement
src/shared/dom.js:export function claimText
src/shared/dom.js:export function setInputType
src/shared/dom.js:export function setStyle
src/shared/dom.js:export function selectOption
src/shared/dom.js:export function selectOptions
src/shared/dom.js:export function selectValue
src/shared/dom.js:export function selectMultipleValue
src/shared/index.js:export function blankObject
src/shared/index.js:export function destroy
src/shared/index.js:export function destroyDev
src/shared/index.js:export function _differs
src/shared/index.js:export function _differsImmutable
src/shared/index.js:export function dispatchObservers
src/shared/index.js:export function fire
src/shared/index.js:export function get
src/shared/index.js:export function init
src/shared/index.js:export function observe
src/shared/index.js:export function observeDev
src/shared/index.js:export function on
src/shared/index.js:export function onDev
src/shared/index.js:export function run
src/shared/index.js:export function set
src/shared/index.js:export function _set
src/shared/index.js:export function setDev
src/shared/index.js:export function callAll
src/shared/index.js:export function _mount
src/shared/index.js:export function _unmount
src/shared/index.js:export function isPromise
src/shared/index.js:export var PENDING
src/shared/index.js:export var SUCCESS
src/shared/index.js:export var FAILURE
src/shared/index.js:export function removeFromStore
src/shared/index.js:export var proto
src/shared/index.js:export var protoDev
src/shared/transitions.js:export function linear
src/shared/transitions.js:export function generateRule
src/shared/transitions.js:export function hash
src/shared/transitions.js:export function wrapTransition
src/shared/transitions.js:export var transitionManager
src/shared/utils.js:export function noop
src/shared/utils.js:export function assign

~~~

#### 7. bash

~~~
cd /testbed; sed -n 1,120p src/generators/nodes/EachBlock.ts; sed -n 20,140p src/generators/nodes/AwaitBlock.ts; head -60 src/utils/reservedNames.ts; for d in test/hydration/samples/each-block-arg-clash test/hydration/samples/if-block; do for f in $d/*; do echo "== $f"; cat $f; done; done; ls test/runtime/samples | grep -i "conflict\|clash\|helper\|shadow\|name"; ls test/js/samples; cat test/js/index.js; cat test/runtime/index.js | head -200
~~~

**Result 7**

~~~
exit code 0, 0.3s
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
		this.each_context = block.getUniqueName(`${this.var}_context`);

		const { dependencies } = this.metadata;
		block.addDependencies(dependencies);

		this.block = block.child({
			comment: createDebuggingComment(this, this.generator),
			name: this.generator.getUniqueName('create_each_block'),
			context: this.context,
			key: this.key,

			contexts: new Map(block.contexts),
			contextTypes: new Map(block.contextTypes),
			indexes: new Map(block.indexes),
			changeableIndexes: new Map(block.changeableIndexes),

			listName: (
				(this.expression.type === 'MemberExpression' && !this.expression.computed) ? this.expression.property.name :
				this.expression.type === 'Identifier' ? this.expression.name :
				`each_value`
			),
			indexName: this.index || `${this.context}_index`,

			indexNames: new Map(block.indexNames),
			listNames: new Map(block.listNames)
		});

		this.block.contextTypes.set(this.context, 'each');
		this.block.indexNames.set(this.context, this.block.indexName);
		this.block.listNames.set(this.context, this.block.listName);
		if (this.index) {
			this.block.indexes.set(this.index, this.context);
			this.block.changeableIndexes.set(this.index, this.key)
		}

		const context = this.block.getUniqueName(this.context);
		this.block.contexts.set(this.context, context); // TODO this is now redundant?

		if (this.destructuredContexts) {
			for (let i = 0; i < this.destructuredContexts.length; i += 1) {
				const context = this.block.getUniqueName(this.destructuredContexts[i]);
				this.block.contexts.set(this.destructuredContexts[i], context);
			}
		}

		this.contextProps = [
			`${this.block.listName}: ${this.block.listName}`,
			`${this.context}: ${this.block.listName}[#i]`,
			`${this.block.indexName}: #i`
		];

		if (this.destructuredContexts) {
			for (let i = 0; i < this.destructuredContexts.length; i += 1) {
				this.contextProps.push(`${this.destructuredContexts[i]}: ${this.block.listName}[#i][${i}]`);
			}
		}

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

		const each = this.var;

		const create_each_block = this.block.name;
		const each_block_value = this.block.listName;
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

			child.block = block.child({
				comment: createDebuggingComment(child, this.generator),
				name: this.generator.getUniqueName(`create_${status}_block`),
				contexts: new Map(block.contexts),
				contextTypes: new Map(block.contextTypes)
			});

			if (arg) {
				child.block.context = arg;
				child.block.contexts.set(arg, arg); // TODO should be using getUniqueName
				child.block.contextTypes.set(arg, status);
			}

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

		// the `#component
...[2183 characters omitted]...
les/each-block-arg-clash/_before.html
<ul>
	<li>animal</li>
	<li>vegetable</li>
	<li>mineral</li>
</ul>== test/hydration/samples/each-block-arg-clash/_config.js
export default {
	data: {
		things: {
			foo: [
				'animal',
				'vegetable',
				'mineral'
			]
		}
	},

	snapshot(target) {
		const ul = target.querySelector('ul');
		const lis = ul.querySelectorAll('li');

		return {
			ul,
			lis
		};
	},

	test(assert, target, snapshot) {
		const ul = target.querySelector('ul');
		const lis = ul.querySelectorAll('li');

		assert.equal(ul, snapshot.ul);
		assert.equal(lis[0], snapshot.lis[0]);
		assert.equal(lis[1], snapshot.lis[1]);
		assert.equal(lis[2], snapshot.lis[2]);
	}
};
== test/hydration/samples/each-block-arg-clash/main.html
<ul>
	{{#each things.foo as foo}}
		<li>{{foo}}</li>
	{{/each}}
</ul>
== test/hydration/samples/if-block/_after.html
<p>foo!</p>== test/hydration/samples/if-block/_before.html
<p>foo!</p>== test/hydration/samples/if-block/_config.js
export default {
	data: {
		foo: true
	},

	snapshot(target) {
		const p = target.querySelector('p');

		return {
			p
		};
	},

	test(assert, target, snapshot) {
		const p = target.querySelector('p');

		assert.equal(p, snapshot.p);
	}
};== test/hydration/samples/if-block/main.html
{{#if foo}}
	<p>foo!</p>
{{/if}}attribute-namespaced
binding-input-text-deconflicted
component-slot-named
computed-values-deconflicted
deconflict-builtins
deconflict-component-refs
deconflict-contexts
deconflict-non-helpers
deconflict-self
deconflict-template-1
deconflict-template-2
deconflict-vars
dev-warning-helper
element-invalid-name
event-handler-each-deconflicted
globals-shadowed-by-data
globals-shadowed-by-helpers
helpers
helpers-not-call-expression
imported-renamed-components
names-deconflicted
names-deconflicted-nested
state-deconflicted
svg-child-component-declared-namespace
svg-child-component-declared-namespace-shorthand
svg-each-block-namespace
collapses-text-around-comments
component-static
component-static-immutable
component-static-immutable2
computed-collapsed-if
css-media-query
css-shadow-dom-keyframes
deconflict-globals
do-use-dataset
dont-use-dataset-in-legacy
dont-use-dataset-in-svg
each-block-changed-check
event-handlers-custom
head-no-whitespace
if-block-no-update
if-block-simple
inline-style-optimized
inline-style-optimized-multiple
inline-style-optimized-url
inline-style-unoptimized
input-without-blowback-guard
legacy-default
legacy-input-type
legacy-quote-class
media-bindings
non-imported-component
onrender-onteardown-rewritten
setup-method
ssr-no-oncreate-etc
svg-title
title
use-elements-as-anchors
window-binding-scroll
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
import assert from "assert";
import chalk from 'chalk';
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

		(config.skip ? it.skip : config.solo ? it.only : it)(`${dir} (${shared ? 'shared' : 'inline'} helpers${hydrate ? ' , hydration' : ''})`, () => {
			if (failed.has(dir)) {
				// this makes debugging easier, by only printing compiled output once
				throw new Error('skipping test, already failed');
			}

			const cwd = path.resolve(`test/runtime/samples/${dir}`);
			global.document.title = '';

			compileOptions = config.compileOptions || {};
			compileOptions.shared = shared;
			compileOptions.hydratable = hydrate;
			compileOptions.dev = config.dev;
			compileOptions.store = !!config.store;
			compileOptions.immutable = config.immutable;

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
					window.performance.now = () => raf.time;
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

~~~

#### 8. bash

~~~
cd /testbed; sed -n 105,560p src/generators/nodes/EachBlock.ts
~~~

**Result 8**

~~~
exit code 0, 0.2s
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
					${each_block_else} = ${this.else.block.name}(#component, state);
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
						${each_block_else}.p(changed, state);
					} else if (!${each_block_value}.${length}) {
						${each_block_else} = ${this.else.block.name}(#component, state);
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
						${each_block_else} = ${this.else.block.name}(#component, state);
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
				var ${iteration} = ${lookup}[${key}] = ${create_each_block}(#component, ${key}, @assign({}, state, {
					${this.contextProps.join(',\n')}
				}));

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
					${fn}(${expected});
					${expected} = ${expected}.next;
				}

				for (#i = 0; #i < discard_pile.length; #i += 1) {
					if (discard_pile[#i].discard) {
						${fn}(discard_pile[#i]);
					}
				}
			`;
		} else {
			const fn = block.getUniqueName(`${each}_destroy`);
			block.builders.init.addBlock(deindent`
				function ${fn}(iteration) {
					iteration.u();
					iteration.d();
					${lookup}[iteration.key] = null;
				}
			`);

			destroy = deindent`
				while (${expected}) {
					${fn}(${expected});
					${expected} = ${expected}.next;
				}

				for (#i = 0; #i < discard_pile.length; #i += 1) {
					var ${iteration} = discard_pile[#i];
					if (${iteration}.discard) {
						${fn}(${iteration});
					}
				}
			`;
		}

		block.builders.update.addBlock(deindent`
			var ${each_block_value} = ${snippet};

			var ${expected} = ${head};
			var ${last} = null;

			var discard_pile = [];

			for (#i = 0; #i < ${each_block_value}.${length}; #i += 1) {
				var ${key} = ${each_block_value}[#i].${this.key};
				var ${iteration} = ${lookup}[${key}];

				var ${this.each_context} = @assign({}, state, {
					${this.contextProps.join(',\n')}
				});

				${dynamic &&
					`if (${iteration}) ${iteration}.p(changed, ${this.each_context});`}

				if (${expected}) {
					if (${key} === ${expected}.key) {
						${expected} = ${expected}.next;
					} else {
						if (${iteration}) {
							// probably a deletion
							while (${expected} && ${expected}.key !== ${key}) {
								${expected}.discard = true;
								discard_pile.push(${expected});
								${expected} = ${expected}.next;
							};

							${expected} = ${expected} && ${expected}.next;
							${iteration}.discard = false;
							${iteration}.last = ${last};

							if (!${expected}) ${iteration}.m(${updateMountNode}, ${anchor});
						} else {
							// key is being inserted
							${iteration} = ${lookup}[${key}] = ${create_each_block}(#component, ${key}, ${this.each_context});
							${iteration}.c();
							${iteration}.${mountOrIntro}(${updateMountNode}, ${expected}.first);

							${expected}.last = ${iteration};
							${iteration}.next = ${expected};
						}
					}
				} else {
					// we're appending from this point forward
					if (${iteration}) {
						${iteration}.discard = false;
						${iteration}.next = null;
						${iteration}.m(${updateMountNode}, ${anchor});
					} else {
						${iteration} = ${lookup}[${key}] = ${create_each_block}(#component, ${key}, ${this.each_context});
						${iteration}.c();
						${iteration}.${mountOrIntro}(${updateMountNode}, ${anchor});
					}
				}

				if (${last}) ${last}.next = ${iteration};
				${iteration}.last = ${last};
				${this.block.hasIntroMethod && `${iteration}.i(${updateMountNode}, ${anchor});`}
				${last} = ${iteration};
			}

			if (${last}) ${last}.next = null;

			${destroy}

			${head} = ${lookup}[${each_block_value}[0] && ${each_block_value}[0].${this.key}];
		`);

		if (!parentNode) {
			block.builders.unmount.addBlock(deindent`
				var ${iteration} = ${head};
				while (${iteration}) {
					${iteration}.u();
					${iteration} = ${iteration}.next;
				}
			`);
		}

		block.builders.destroy.addBlock(deindent`
			var ${iteration} = ${head};
			while (${iteration}) {
				${iteration}.d();
				${iteration} = ${iteration}.next;
			}
		`);
	}

	buildUnkeyed(
		block: Block,
		parentNode: string,
		parentNodes: string,
		snippet: string,
		{
			create_each_block,
			each_block_value,
			length,
			iterations,
			anchor,
			mountOrIntro,
		}
	) {
		block.builders.init.addBlock(deindent`
			var ${iterations} = [];

			for (var #i = 0; #i < ${each_block_value}.${length}; #i += 1) {
				${iterations}[#i] = ${create_each_block}(#component, @assign({}, state, {
					${this.contextProps.join(',\n')}
				}));
			}
		`);

		const initialMountNode = parentNode || '#target';
		const updateMountNode = this.getUpdateMountNode(anchor);
		const anchorNode = parentNode ? 'null' : 'anchor';

		block.builders.create.addBlock(deindent`
			for (var #i = 0; #i < ${iterations}.length; #i += 1) {
				${iterations}[#i].c();
			}
		`);

		if (parentNodes) {
			block.builders.claim.addBlock(deindent`
				for (var #i = 0; #i < ${iterations}.length; #i += 1) {
					${iterations}[#i].l(${parentNodes});
				}
			`);
		}

		block.builders.mount.addBlock(deindent`
			for (var #i = 0; #i < ${iterations}.length; #i += 1) {
				${iterations}[#i].${mountOrIntro}(${initialMountNode}, ${anchorNode});
			}
		`);

		const allDependencies = new Set(this.block.dependencies);
		const { dependencies } = this.metadata;
		dependencies.forEach((dependency: string) => {
			allDependencies.add(dependency);
		});

		// TODO do this for keyed blocks as well
		const condition = Array.from(allDependencies)
			.map(dependency => `changed.${dependency}`)
			.join(' || ');

		if (condition !== '') {
			const forLoopBody = this.block.hasUpdateMethod
				? this.block.hasIntroMethod
					? deindent`
						if (${iterations}[#i]) {
							${iterations}[#i].p(changed, ${this.each_context});
						} else {
							${iterations}[#i] = ${create_each_block}(#component, ${this.each_context});
							${iterations}[#i].c();
						}
						${iterations}[#i].i(${updateMountNode}, ${anchor});
					`
					: deindent`
						if (${iterations}[#i]) {
							${iterations}[#i].p(changed, ${this.each_context});
						} else {
							${iterations}[#i] = ${create_each_block}(#component, ${this.each_context});
							${iterations}[#i].c();
							${iterations}[#i].m(${updateMountNode}, ${anchor});
						}
					`
				: deindent`
					${iterations}[#i] = ${create_each_block}(#component, ${this.each_context});
					${iterations}[#i].c();
					${iterations}[#i].${mountOrIntro}(${updateMountNode}, ${anchor});
				`;

			const start = this.block.hasUpdateMethod ? '0' : `${iterations}.length`;

			const outro = block.getUniqueName('outro');
			const destroy = this.block.hasOutroMethod
				? deindent`
					function ${outro}(i) {
						if (${iterations}[i]) {
							${iterations}[i].o(function() {
								${iterations}[i].u();
								${iterations}[i].d();
								${iterations}[i] = null;
							});
						}

~~~

#### 9. bash

~~~
cd /testbed; grep -rnE "listName|indexName|\.indexes|contextTypes|changeableIndexes|each_context|\.contexts\b" src/generators | grep -v "EachBlock.ts\|dom/Block.ts"; sed -n 120,235p src/generators/nodes/AwaitBlock.ts
~~~

**Result 9**

~~~
exit code 0, 0.2s
src/generators/server-side-rendering/Block.ts:47:		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
src/generators/server-side-rendering/visitors/AwaitBlock.ts:16:	const contexts = new Map(block.contexts);
src/generators/server-side-rendering/visitors/Component.ts:68:				const keypath = block.contexts.has(name)
src/generators/nodes/Title.ts:35:					block.contexts.has(expression.name)
src/generators/nodes/Attribute.ts:109:				hasChangeableIndex = Array.from(indexes).some(index => block.changeableIndexes.get(index));
src/generators/nodes/Attribute.ts:113:					block.contexts.has(expression.name) ||
src/generators/nodes/Attribute.ts:128:								if (Array.from(indexes).some(index => block.changeableIndexes.get(index))) {
src/generators/nodes/Attribute.ts:279:								if (Array.from(indexes).some(index => block.changeableIndexes.get(index))) {
src/generators/nodes/AwaitBlock.ts:41:				contexts: new Map(block.contexts),
src/generators/nodes/AwaitBlock.ts:42:				contextTypes: new Map(block.contextTypes)
src/generators/nodes/AwaitBlock.ts:47:				child.block.contexts.set(arg, arg); // TODO should be using getUniqueName
src/generators/nodes/AwaitBlock.ts:48:				child.block.contextTypes.set(arg, status);
src/generators/nodes/Fragment.ts:17:			changeableIndexes: new Map(),
src/generators/nodes/Fragment.ts:19:			indexNames: new Map(),
src/generators/nodes/Fragment.ts:20:			listNames: new Map(),
src/generators/nodes/shared/Tag.ts:12:		const hasChangeableIndex = Array.from(indexes).some(index => block.changeableIndexes.get(index));
src/generators/nodes/shared/Tag.ts:16:			block.contexts.has(this.expression.name) ||
src/generators/nodes/Binding.ts:169:	if (block.contexts.has(name)) {
src/generators/nodes/Binding.ts:174:		const list = `context.${block.listNames.get(name)}`;
src/generators/nodes/Binding.ts:175:		const index = `context.${block.indexNames.get(name)}`;
src/generators/nodes/Component.ts:154:					binding.contexts.forEach(context => {
src/generators/nodes/Component.ts:160:					if (block.contexts.has(key)) {
src/generators/nodes/Component.ts:165:							var list = state.${block.listNames.get(key)};
src/generators/nodes/Component.ts:166:							var index = ${block.indexNames.get(key)};
src/generators/nodes/Component.ts:485:	const contextual = block.contexts.has(name);
src/generators/nodes/Component.ts:491:		obj = `state.${block.listNames.get(name)}`;
src/generators/nodes/Component.ts:492:		prop = `${block.indexNames.get(name)}`;
src/generators/nodes/Element.ts:285:					const contextType = block.contextTypes.get(name);
src/generators/nodes/Element.ts:287:						const listName = block.listNames.get(name);
src/generators/nodes/Element.ts:288:						const indexName = block.indexNames.get(name);
src/generators/nodes/Element.ts:289:						const contextName = block.contexts.get(name);
src/generators/nodes/Element.ts:291:						return `var ${listName} = ${ctx}._svelte.${listName}, ${indexName} = ${ctx}._svelte.${indexName}, ${contextName} = ${listName}[${indexName}];`;
src/generators/nodes/Element.ts:374:				if (block.contextTypes.get(contextName) !== 'each') return;
src/generators/nodes/Element.ts:376:				const listName = block.listNames.get(contextName);
src/generators/nodes/Element.ts:377:				const indexName = block.indexNames.get(contextName);
src/generators/nodes/Element.ts:380:					`${listName}: state.${listName},\n${indexName}: state.${indexName}`
src/generators/nodes/Element.ts:383:					`${name}._svelte.${listName} = state.${listName};\n${name}._svelte.${indexName} = state.${indexName};`
			function ${handle_promise}(${promise}, state) {
				var ${token} = ${await_token} = {};

				if (@isPromise(${promise})) {
					${promise}.then(function(${value}) {
						${this.then.block.context ? deindent`
							var state = #component.get();
							${resolved} = { ${this.then.block.context}: ${value} };
							${replace_await_block}(${token}, ${create_then_block}, @assign({}, state, ${resolved}));
						` : deindent`
							${replace_await_block}(${token}, null, null);
						`}
					}, function (${error}) {
						${this.catch.block.context ? deindent`
							var state = #component.get();
							${resolved} = { ${this.catch.block.context}: ${error} };
							${replace_await_block}(${token}, ${create_catch_block}, @assign({}, state, ${resolved}));
						` : deindent`
							${replace_await_block}(${token}, null, null);
						`}
					});

					// if we previously had a then/catch block, destroy it
					if (${await_block_type} !== ${create_pending_block}) {
						${replace_await_block}(${token}, ${create_pending_block}, state);
						return true;
					}
				} else {
					${resolved} = { ${this.then.block.context}: ${promise} };
					if (${await_block_type} !== ${create_then_block}) {
						${replace_await_block}(${token}, ${create_then_block}, @assign({}, state, ${resolved}));
						return true;
					}
				}
			}

			${handle_promise}(${promise} = ${snippet}, state);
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
			`${handle_promise}(${promise}, state)`
		);

		if (this.pending.block.hasUpdateMethod) {
			block.builders.update.addBlock(deindent`
				if (${conditions.join(' && ')}) {
					// nothing
				} else {
					${await_block}.p(changed, @assign({}, state, ${resolved}));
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
}
~~~

#### 10. bash

~~~
cd /testbed; cat src/generators/nodes/Binding.ts; sed -n 195,560p src/generators/nodes/Element.ts
~~~

**Result 10**

~~~
exit code 0, 0.2s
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

		if (this.name === 'currentTime' || this.name === 'volume') {
			updateCondition = `!isNaN(${snippet})`;

			if (this.name === 'currentTime')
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
			usesSta
...[3231 characters omitted]...
 eventHandlerUsesComponent = false;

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
						if (!~usedContexts.indexOf(context)) usedContexts.push(context);
						allUsedContexts.add(context);
					});
				});
			}

			const ctx = context || 'this';
			const declarations = usedContexts
				.map(name => {
					if (name === 'state') {
						if (shouldHoist) eventHandlerUsesComponent = true;
						return `var state = ${block.alias('component')}.get();`;
					}

					const contextType = block.contextTypes.get(name);
					if (contextType === 'each') {
						const listName = block.listNames.get(name);
						const indexName = block.indexNames.get(name);
						const contextName = block.contexts.get(name);

						return `var ${listName} = ${ctx}._svelte.${listName}, ${indexName} = ${ctx}._svelte.${indexName}, ${contextName} = ${listName}[${indexName}];`;
					}
				})
				.filter(Boolean);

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

		this.addTransitions(block);

		if (allUsedContexts.size || eventHandlerUsesComponent) {
			const initialProps: string[] = [];
			const updates: string[] = [];

			if (eventHandlerUsesComponent) {
				initialProps.push(`component: #component`);
			}

			allUsedContexts.forEach((contextName: string) => {
				if (contextName === 'state') return;
				if (block.contextTypes.get(contextName) !== 'each') return;

				const listName = block.listNames.get(contextName);
				const indexName = block.indexNames.get(contextName);

				initialProps.push(
					`${listName}: state.${listName},\n${indexName}: state.${indexName}`
				);
				updates.push(
					`${name}._svelte.${listName} = state.${listName};\n${name}._svelte.${indexName} = state.${indexName};`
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
			block.builders.mount.addBlock(this.initialUpdate);
		}

		if (childState.parentNodes) {
			block.builders.claim.addLine(
				`${childState.parentNodes}.forEach(@detachNode);`
			);
		}

		function toHTML(node: Element | Text) {
			if (node.type === 'Text') {
				return node.parent &&
					node.parent.type === 'Element' &&
					(node.parent.name === 'script' || node.parent.name === 'style')
					? node.data
					: escapeHTML(node.data);
			}

			if (node.name === 'noscript') return '';

			let open = `<${node.name}`;

			if (node._cssRefAttribute) {
				open += ` svelte-ref-${node._cssRefAttribute}`;
			}

			node.attributes.forEach((attr: Node) => {
				open += ` ${fixAttributeCasing(attr.name)}${stringifyAttributeValue(attr.value)}`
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

~~~

#### 11. bash

~~~
cd /testbed; sed -n 120,340p src/generators/nodes/Component.ts; sed -n 480,570p src/generators/nodes/Component.ts
~~~

**Result 11**

~~~
exit code 0, 0.1s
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

				let hasLocalBindings = false;
				let hasStoreBindings = false;

				const builder = new CodeBuilder();

				bindings.forEach((binding: Binding) => {
					let { name: key } = getObject(binding.value);

					binding.contexts.forEach(context => {
						allContexts.add(context);
					});

					let setFromChild;

					if (block.contexts.has(key)) {
						const computed = isComputed(binding.value);
						const tail = binding.value.type === 'MemberExpression' ? getTailSnippet(binding.value) : '';

						setFromChild = deindent`
							var list = state.${block.listNames.get(key)};
							var index = ${block.indexNames.get(key)};
							list[index]${tail} = childState.${binding.name};

							${binding.dependencies
								.map((name: string) => {
									const isStoreProp = generator.options.store && name[0] === '$';
									const prop = isStoreProp ? name.slice(1) : name;
									const newState = isStoreProp ? 'newStoreState' : 'newState';

									if (isStoreProp) hasStoreBindings = true;
									else hasLocalBindings = true;

									return `${newState}.${prop} = state.${name};`;
								})
								.join('\n')}
						`;
					}

					else {
						const isStoreProp = generator.options.store && key[0] === '$';
						const prop = isStoreProp ? key.slice(1) : key;
						const newState = isStoreProp ? 'newStoreState' : 'newState';

						if (isStoreProp) hasStoreBindings = true;
						else hasLocalBindings = true;

						if (binding.value.type === 'MemberExpression') {
							setFromChild = deindent`
								${binding.snippet} = childState.${binding.name};
								${newState}.${prop} = state.${key};
							`;
						}

						else {
							setFromChild = `${newState}.${prop} = childState.${binding.name};`;
						}
					}

					statements.push(deindent`
						if (${binding.prop} in ${binding.obj}) {
							${name_initial_data}.${binding.name} = ${binding.snippet};
							${name_updating}.${binding.name} = true;
						}`
					);

					builder.addConditional(
						`!${name_updating}.${binding.name} && changed.${binding.name}`,
						setFromChild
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

				const initialisers = [
					'state = #component.get()',
					hasLocalBindings && 'newState = {}',
					hasStoreBindings && 'newStoreState = {}',
				].filter(Boolean).join(', ');

				componentInitProperties.push(deindent`
					_bind: function(changed, childState) {
						var ${initialisers};
						${builder}
						${hasStoreBindings && `#component.store.set(newStoreState);`}
						${hasLocalBindings && `#component._set(newState);`}
						${name_updating} = {};
					}
				`);

				beforecreate = deindent`
					#component.root._beforecreate.push(function() {
						${name}._bind({ ${bindings.map(b => `${b.name}: 1`).join(', ')} }, ${name}.get());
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

		const expression = (
			this.name === ':Self' ? generator.name :
			isDynamicComponent ? switch_vars.value :
			`%components-${this.name}`
		);

		if (isDynamicComponent) {
			block.contextualise(this.expression);
			const { dependencies, snippet } = this.metadata;

			const anchor = this.getOrCreateAnchor(block, parentNode, parentNodes);

			block.builders.init.addBlock(deindent`
				var ${switch_vars.value} = ${snippet};

				function ${switch_vars.props}(state) {
					${statements.length > 0 && statements.join('\n')}
					return {
						${componentInitProperties.join(',\n')}
					};
				}

				if (${switch_vars.value}) {
					var ${name} = new ${expression}(${switch_vars.props}(state));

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
						${name} = new ${switch_vars.value}(${switch_vars.props}(state));
						${name}._fragment.c();

						${this.children.map(child => child.remount(name))}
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
function mungeBinding(binding: Node, block: Block): Binding {
	const { name } = getObject(binding.value);
	const { contexts } = block.contextualise(binding.value);
	const { dependencies, snippet } = binding.metadata;

	const contextual = block.contexts.has(name);

	let obj;
	let prop;

	if (contextual) {
		obj = `state.${block.listNames.get(name)}`;
		prop = `${block.indexNames.get(name)}`;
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

function mungeEventHandler(generator: DomGenerator, node: Node, handler: Node, block: Block, allContexts: Set<string>) {
	let body;

	if (handler.expression) {
		generator.addSourcemapLocations(handler.expression);
		generator.code.prependRight(
			handler.expression.start,
			`${block.alias('component')}.`
		);

		handler.expression.arguments.forEach((arg: Node) => {
			const { contexts } = block.contextualise(arg, null, true);

			contexts.forEach(context => {
				allContexts.add(context);
			});
		});

		body = deindent`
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
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; cat test/js/samples/each-block-changed-check/{input.html,expected.js}; cat src/config.ts src/utils/__test__.ts rollup.config.js mocha.opts test/setup.js; for d in test/runtime/samples/{deconflict-contexts,deconflict-builtins,deconflict-vars,names-deconflicted,event-handler-each-deconflicted,each-block-destructured-array}; do for f in $d/*; do echo \"== $f\"; cat $f; done; done; git log --oneline -5 -- test/runtime/samples/deconflict-contexts test/hydration/samples; (npm run build && npx mocha --opts mocha.opts) 2>&1 | tail -60",
 "timeout_s": 600
}
~~~

**Result 12**

~~~
exit code 0, 103.8s
{{#each comments as comment, i}}
	<div class='comment'>
		<strong>{{i}}</strong>

		<span class='meta'>
			{{comment.author}} wrote {{elapsed(comment.time, time)}} ago:
		</span>

		{{{comment.html}}}
	</div>
{{/each}}

<p>{{foo}}</p>/* generated by Svelte vX.Y.Z */
import { appendNode, assign, createElement, createText, destroyEach, detachAfter, detachNode, init, insertNode, noop, proto } from "svelte/shared.js";

function create_main_fragment(component, state) {
	var text, p, text_1;

	var comments = state.comments;

	var each_blocks = [];

	for (var i = 0; i < comments.length; i += 1) {
		each_blocks[i] = create_each_block(component, assign({}, state, {
			comments: comments,
			comment: comments[i],
			i: i
		}));
	}

	return {
		c: function create() {
			for (var i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].c();
			}

			text = createText("\n\n");
			p = createElement("p");
			text_1 = createText(state.foo);
		},

		m: function mount(target, anchor) {
			for (var i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].m(target, anchor);
			}

			insertNode(text, target, anchor);
			insertNode(p, target, anchor);
			appendNode(text_1, p);
		},

		p: function update(changed, state) {
			var comments = state.comments;

			if (changed.comments || changed.elapsed || changed.time) {
				for (var i = 0; i < comments.length; i += 1) {
					var each_context = assign({}, state, {
						comments: comments,
						comment: comments[i],
						i: i
					});

					if (each_blocks[i]) {
						each_blocks[i].p(changed, each_context);
					} else {
						each_blocks[i] = create_each_block(component, each_context);
						each_blocks[i].c();
						each_blocks[i].m(text.parentNode, text);
					}
				}

				for (; i < each_blocks.length; i += 1) {
					each_blocks[i].u();
					each_blocks[i].d();
				}
				each_blocks.length = comments.length;
			}

			if (changed.foo) {
				text_1.data = state.foo;
			}
		},

		u: function unmount() {
			for (var i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].u();
			}

			detachNode(text);
			detachNode(p);
		},

		d: function destroy() {
			destroyEach(each_blocks);
		}
	};
}

// (1:0) {{#each comments as comment, i}}
function create_each_block(component, state) {
	var comment = state.comment, i = state.i;
	var div, strong, text, text_1, span, text_2_value = comment.author, text_2, text_3, text_4_value = state.elapsed(comment.time, state.time), text_4, text_5, text_6, raw_value = comment.html, raw_before;

	return {
		c: function create() {
			div = createElement("div");
			strong = createElement("strong");
			text = createText(i);
			text_1 = createText("\n\n\t\t");
			span = createElement("span");
			text_2 = createText(text_2_value);
			text_3 = createText(" wrote ");
			text_4 = createText(text_4_value);
			text_5 = createText(" ago:");
			text_6 = createText("\n\n\t\t");
			raw_before = createElement('noscript');
			this.h();
		},

		h: function hydrate() {
			span.className = "meta";
			div.className = "comment";
		},

		m: function mount(target, anchor) {
			insertNode(div, target, anchor);
			appendNode(strong, div);
			appendNode(text, strong);
			appendNode(text_1, div);
			appendNode(span, div);
			appendNode(text_2, span);
			appendNode(text_3, span);
			appendNode(text_4, span);
			appendNode(text_5, span);
			appendNode(text_6, div);
			appendNode(raw_before, div);
			raw_before.insertAdjacentHTML("afterend", raw_value);
		},

		p: function update(changed, state) {
			comment = state.comment;
			i = state.i;
			if ((changed.comments) && text_2_value !== (text_2_value = comment.author)) {
				text_2.data = text_2_value;
			}

			if ((changed.elapsed || changed.comments || changed.time) && text_4_value !== (text_4_value = state.elapsed(comment.time, state.time))) {
				text_4.data = text_4_value;
			}

			if ((changed.comments) && raw_value !== (raw_value = comment.html)) {
				detachAfter(raw_before);
				raw_before.insertAdjacentHTML("afterend", raw_value);
			}
		},

		u: function unmount() {
			detachAfter(raw_before);

			detachNode(div);
		},

		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._fragment = create_main_fragment(this, this._state);

	if (options.target) {
		this._fragment.c();
		this._mount(options.target, options.anchor);
	}
}

assign(SvelteComponent.prototype, proto);
export default SvelteComponent;export const test = typeof process !== 'undefined' && process.env.TEST;import * as assert from 'assert';
import deindent from './deindent';
import CodeBuilder from './CodeBuilder';

describe('deindent', () => {
	it('deindents a simple string', () => {
		const deindented = deindent`
			deindent me please
		`;

		assert.equal(deindented, `deindent me please`);
	});

	it('deindents a multiline string', () => {
		const deindented = deindent`
			deindent me please
			and me as well
		`;

		assert.equal(deindented, `deindent me please\nand me as well`);
	});

	it('preserves indentation of inserted values', () => {
		const insert = deindent`
			line one
			line two
		`;

		const deindented = deindent`
			before
				${insert}
			after
		`;

		assert.equal(deindented, `before\n\tline one\n\tline two\nafter`);
	});
});

describe('CodeBuilder', () => {
	it('creates an empty block', () => {
		const builder = new CodeBuilder();
		assert.equal(builder.toString(), '');
	});

	it('creates a block with a line', () => {
		const builder = new CodeBuilder();

		builder.addLine('var answer = 42;');
		assert.equal(builder.toString(), 'var answer = 42;');
	});

	it('creates a block with two lines', () => {
		const builder = new CodeBuilder();

		builder.addLine('var problems = 99;');
		builder.addLine('var answer = 42;');
		assert.equal(builder.toString(), 'var problems = 99;\nvar answer = 42;');
	});

	it('adds newlines around blocks', () => {
		const builder = new CodeBuilder();

		builder.addLine('// line 1');
		builder.addLine('// line 2');
		builder.addBloc
...[530 characters omitted]...
2');
		builder.addBlock(deindent`
			if ( foo ) {
				${child}
			}
		`);
		builder.addLine('// line 3');
		builder.addLine('// line 4');

		assert.equal(
			builder.toString(),
			deindent`
			// line 1
			// line 2

			if ( foo ) {
				var obj = {
					answer: 42
				};
			}

			// line 3
			// line 4
		`
		);
	});

	it('adds a line at start', () => {
		const builder = new CodeBuilder();

		builder.addLine('// second');
		builder.addLineAtStart('// first');

		assert.equal(
			builder.toString(),
			deindent`
			// first
			// second
		`
		);
	});

	it('adds a line at start before a block', () => {
		const builder = new CodeBuilder();

		builder.addBlock('// second');
		builder.addLineAtStart('// first');

		assert.equal(
			builder.toString(),
			deindent`
			// first

			// second
		`
		);
	});

	it('adds a block at start', () => {
		const builder = new CodeBuilder();

		builder.addLine('// second');
		builder.addBlockAtStart('// first');

		assert.equal(
			builder.toString(),
			deindent`
			// first

			// second
		`
		);
	});

	it('adds a block at start before a block', () => {
		const builder = new CodeBuilder();

		builder.addBlock('// second');
		builder.addBlockAtStart('// first');

		assert.equal(
			builder.toString(),
			deindent`
			// first

			// second
		`
		);
	});
});
import path from 'path';
import replace from 'rollup-plugin-replace';
import resolve from 'rollup-plugin-node-resolve';
import commonjs from 'rollup-plugin-commonjs';
import json from 'rollup-plugin-json';
import typescript from 'rollup-plugin-typescript';
import buble from 'rollup-plugin-buble';
import pkg from './package.json';

export default [
	/* compiler/svelte.js */
	{
		input: 'src/index.ts',
		plugins: [
			replace({
				__VERSION__: pkg.version
			}),
			resolve(),
			commonjs(),
			json(),
			typescript({
				include: 'src/**',
				exclude: 'src/shared/**',
				typescript: require('typescript')
			})
		],
		output: {
			file: 'compiler/svelte.js',
			format: 'umd',
			name: 'svelte',
			sourcemap: true
		}
	},

	/* ssr/register.js */
	{
		input: 'src/server-side-rendering/register.js',
		plugins: [
			resolve(),
			commonjs(),
			buble({
				include: 'src/**',
				exclude: 'src/shared/**',
				target: {
					node: 4
				}
			})
		],
		external: [path.resolve('src/index.ts'), 'fs', 'path'],
		output: {
			file: 'ssr/register.js',
			format: 'cjs',
			paths: {
				[path.resolve('src/index.ts')]: '../compiler/svelte.js'
			},
			sourcemap: true
		}
	},

	/* shared.js */
	{
		input: 'src/shared/index.js',
		output: {
			file: 'shared.js',
			format: 'es'
		}
	}
];
test/test.jsconst fs = require('fs');
const path = require('path');

require('console-group').install();
require('source-map-support').install();

process.env.TEST = true;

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
};== test/runtime/samples/deconflict-contexts/_config.js
export default {
	html: `
		<ul><li>foo</li><li>bar</li><li>baz</li></ul>
	`,

	data: {
		components: [ 'foo', 'bar', 'baz' ]
	}
};== test/runtime/samples/deconflict-contexts/main.html
<ul>
	{{#each components as component}}
		<li>{{component}}</li>
	{{/each}}
</ul>== test/runtime/samples/deconflict-builtins/_config.js
export default {
	html: `<span>got</span>`,

	test ( assert, component ) {
		assert.equal( component.get( 'foo' ), 'got' );
		component.destroy();
	}
};== test/runtime/samples/deconflict-builtins/get.js
export function get () {
	return 'got';
}== test/runtime/samples/deconflict-builtins/main.html
<span>{{foo}}</span>

<script>
	import { get } from './get.js';

	export default {
		data () {
			return {
				foo: get()
			};
		}
	};
</script>== test/runtime/samples/deconflict-vars/_config.js
export default {
	html: `<p>ab</p>`
};
== test/runtime/samples/deconflict-vars/main.html
<p>{{value}}</p>

<script>
	function throwError() {
		throw new Error('nope');
	}

	const createElement = throwError;
	const createElement$ = throwError;

	export default {
		data() {
			return {
				value: template() + template$()
			};
		}
	};

	function template() {
		return 'a';
	}

	function template$() {
		return 'b';
	}
</script>
== test/runtime/samples/names-deconflicted/Widget.html
<p>{{index + 1}}: {{widget.name}}</p>
== test/runtime/samples/names-deconflicted/_config.js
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
== test/runtime/samples/names-deconflicted/main.html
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
== test/runtime/samples/event-handler-each-deconflicted/_config.js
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

<p>clicked: {{clicked}}</p>== test/runtime/samples/each-block-destructured-array/_config.js
export default {
	data: {
		animalPawsEntries: [
			['raccoon', 'hands'],
			['eagle', 'wings']
		]
	},

	html: `
		<p>raccoon: hands</p>
		<p>eagle: wings</p>
	`,

	test ( assert, component, target ) {
		component.set({ animalPawsEntries: [['foo', 'bar']] });
		assert.htmlEqual( target.innerHTML, `
			<p>foo: bar</p>
		`);
	},
};
== test/runtime/samples/each-block-destructured-array/main.html
{{#each animalPawsEntries as [animal, pawType]}}
	<p>{{animal}}: {{pawType}}</p>
{{/each}}
9218f203 Use a block scoped unique name for the context
97b70bcc events, bindings, if block fixes
dc29b2d4 fix component hydration
0bbd9174 more hydration
14fe89ea hydration working with elements, text nodes, tags and if blocks
      at processTimers (node:internal/timers:502:7)

  4) custom-elements nested:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  5) custom-elements new:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  6) custom-elements new-styled:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  7) custom-elements no-missing-prop-warnings:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  8) custom-elements oncreate:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  9) runtime binding-select (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  HTMLOptionElement {
    __value: 'one'
  },
  HTMLOptionElement {
    __value: 'two'
  },
  HTMLOptionElement {
    __value: 'three'
  }
]

should loosely deep-equal

HTMLOptionsCollection {}
      at Object.test (test/runtime/samples/binding-select/_config.js:22:10)
      at test/runtime/index.js:188:37

  10) runtime binding-select (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  11) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)




~~~

#### 13. bash

~~~
cd /testbed; sed -n 1,118p src/generators/nodes/Component.ts; echo -------; sed -n 338,480p src/generators/nodes/Component.ts
~~~

**Result 13**

~~~
exit code 0, 0.2s
import deindent from '../../utils/deindent';
import { stringify } from '../../utils/stringify';
import stringifyProps from '../../utils/stringifyProps';
import CodeBuilder from '../../utils/CodeBuilder';
import getTailSnippet from '../../utils/getTailSnippet';
import getObject from '../../utils/getObject';
import getExpressionPrecedence from '../../utils/getExpressionPrecedence';
import isValidIdentifier from '../../utils/isValidIdentifier';
import reservedNames from '../../utils/reservedNames';
import Node from './shared/Node';
import Block from '../dom/Block';
import Attribute from './Attribute';

function quoteIfNecessary(name, legacy) {
	if (!isValidIdentifier || (legacy && reservedNames.has(name))) return `"${name}"`;
	return name;
}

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
			const slots = Array.from(this._slots).map(name => `${quoteIfNecessary(name, generator.legacy)}: @createFragment()`);
			componentInitProperties.push(`slots: { ${slots.join(', ')} }`);

			this.children.forEach((child: Node) => {
				child.build(block, `${this.var}._slotted${generator.legacy ? `["default"]` : `.default`}`, 'nodes');
			});
		}

		const allContexts = new Set();
		const statements: string[] = [];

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
			.map(a => mungeEventHandler(generator, this, a, block, allContexts));

		const ref = this.attributes.find((a: Node) => a.type === 'Ref');
		if (ref) generator.usesRefs = true;

		const updates: string[] = [];

		if (attributes.length || bindings.length) {
			const initialProps = attributes
				.map((attribute: Attribute) => `${attribute.name}: ${attribute.value}`);

			const initialPropString = stringifyProps(initialProps);

-------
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
	}

	remount(name: string) {
		return `${this.var}._mount(${name}._slotted${this.generator.legacy ? `["default"]` : `.default`}, null);`;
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

~~~

#### 14. bash

~~~
cd /testbed; cat src/generators/nodes/Fragment.ts src/generators/server-side-rendering/Block.ts src/generators/server-side-rendering/visitors/{EachBlock,AwaitBlock}.ts; sed -n 1,80p test/helpers.js; grep -n "loadSvelte" -A12 test/helpers.js; grep -rn "getUniqueNameMaker\|\.each_context\|block\.context\b\|\.listName\b\|\.indexName\b" src; git status --short; cat test/hydration/samples/each-block/_config.js; grep -rlE "#each .*, *\w+ *(@|\})" test/*/samples/*/*.html
~~~

**Result 14**

~~~
exit code 0, 0.4s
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
}import deindent from '../../utils/deindent';
import flattenReference from '../../utils/flattenReference';
import { SsrGenerator } from './index';
import { Node } from '../../interfaces';
import getObject from '../../utils/getObject';

interface BlockOptions {
	// TODO
}

export default class Block {
	generator: SsrGenerator;
	conditions: string[];

	contexts: Map<string, string>;
	indexes: Map<string, string>;
	contextDependencies: Map<string, string[]>;

	constructor(options: BlockOptions) {
		Object.assign(this, options);
	}

	addBinding(binding: Node, name: string) {
		const conditions = [`!('${binding.name}' in state)`].concat(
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

	const open = `\${ ${node.else ? `${snippet}.length ? ` : ''}${snippet}.map(${node.index ? `(${node.context}, ${node.index})` : `(${node.context})`} => \``;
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
			contextDependencies.set(node.destructuredContexts[i], dependencies);
		}
	}

	const childBlock = block.child({
		contexts,
		indexes,
		contextDependencies,
	});

	node.children.forEach((child: Node) => {
		visit(generator, childBlock, child);
	});

	const close = `\`).join("")`;
	generator.append(close);

	if (node.else) {
		generator.append(` : \``);
		node.else.children.forEach((child: Node) => {
			visit(generator, block, child);
		});
		generator.append(`\``);
	}

	generator.append('}');
}
import visit from '../visit';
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
import { JSDOM } from 'jsdom';
import assert from 'assert';
import glob from 'glob';
import fs from 'fs';
import path from 'path';
import chalk from 'chalk';

// for coverage purposes, we need to test source files,
// but for sanity purposes, we need to test dist files
export function loadSvelte(test) {
	process.env.TEST = test ? 'true' : '';

	const resolved = require.resolve('../compiler/svelte.js');

	delete require.cache[resolved];
	return require(resolved);
}

export const svelte = loadSvelte();

export function exists(path) {
	try {
		fs.statSync(path);
		return true;
	} catch (err) {
		return false;
	}
}

export function tryToLoadJson(file) {
	try {
		return JSON.parse(fs.readFileSync(file));
	} catch (err) {
		if (err.code !== 'ENOENT') throw err;
		return null;
	}
}

export function tryToReadFile(file) {
	try {
		return fs.readFileSync(file, 'utf-8');
	} catch (err) {
		if (err.code !== 'ENOENT') throw err;
		return null;
	}
}

const { window } = new JSDOM('<main></main>');
global.document = window.document;

export function env() {
	window._svelteTransitionManager = null;
	window.document.body.innerHTML = '<main></main>';

	return window;
}

function cleanChildren(node) {
	let previous = null;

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
10:export function loadSvelte(test) {
11-	process.env.TEST = test ? 'true' : '';
12-
13-	const resolved = require.resolve('../compiler/svelte.js');
14-
15-	delete require.cache[resolved];
16-	return require(resolved);
17-}
18-
19:export const svelte = loadSvelte();
20-
21-export function exists(path) {
22-	try {
23-		fs.statSync(path);
24-		return true;
25-	} catch (err) {
26-		return false;
27-	}
28-}
29-
30-export function tryToLoadJson(file) {
31-	try {
src/generators/Generator.ts:377:	getUniqueNameMaker() {
src/generators/dom/Block.ts:94:		this.indexName = options.indexName;
src/generators/dom/Block.ts:95:		this.listName = options.listName;
src/generators/dom/Block.ts:115:		this.getUniqueName = this.generator.getUniqueNameMaker();
src/generators/dom/index.ts:52:	getUniqueNameMaker() {
src/generators/nodes/EachBlock.ts:32:		this.each_context = block.getUniqueName(`${this.var}_context`);
src/generators/nodes/EachBlock.ts:60:		this.block.indexNames.set(this.context, this.block.indexName);
src/generators/nodes/EachBlock.ts:61:		this.block.listNames.set(this.context, this.block.listName);
src/generators/nodes/EachBlock.ts:78:			`${this.block.listName}: ${this.block.listName}`,
src/generators/nodes/EachBlock.ts:79:			`${this.context}: ${this.block.listName}[#i]`,
src/generators/nodes/EachBlock.ts:80:			`${this.block.indexName}: #i`
src/generators/nodes/EachBlock.ts:85:				this.contextProps.push(`${this.destructuredContexts[i]}: ${this.block.listName}[#i][${i}]`);
src/generators/nodes/EachBlock.ts:120:		const each_block_value = this.block.listName;
src/generators/nodes/EachBlock.ts:383:				var ${this.each_context} = @assign({}, state, {
src/generators/nodes/EachBlock.ts:388:					`if (${iteration}) ${iteration}.p(changed, ${this.each_context});`}
src/generators/nodes/EachBlock.ts:409:							${iteration} = ${lookup}[${key}] = ${create_each_block}(#component, ${key}, ${this.each_context});
src/generators/nodes/EachBlock.ts:424:						${iteration} = ${lookup}[${key}] = ${create_each_block}(#component, ${key}, ${this.each_context});
src/generators/nodes/EachBlock.ts:526:							${iterations}[#i].p(changed, ${this.each_context});
src/generators/nodes/EachBlock.ts:528:							${iterations}[#i] = ${create_each_block}(#component, ${this.each_context});
src/generators/nodes/EachBlock.ts:535:							${iterations}[#i].p(changed, ${this.each_context});
src/generators/nodes/EachBlock.ts:537:							${iterations}[#i] = ${create_each_block}(#component, ${this.each_context});
src/generators/nodes/EachBlock.ts:543:					${iterations}[#i] = ${create_each_block}(#component, ${this.each_context});
src/generators/nodes/EachBlock.ts:578:						var ${this.each_context} = @assign({}, state, {
src/generators/nodes/AwaitBlock.ts:46:				child.block.context = arg;
src/generators/nodes/AwaitBlock.ts:125:						${this.then.block.context ? deindent`
src/generators/nodes/AwaitBlock.ts:127:							${resolved} = { ${this.then.block.context}: ${value} };
src/generators/nodes/AwaitBlock.ts:133:						${this.catch.block.context ? deindent`
src/generators/nodes/AwaitBlock.ts:135:							${resolved} = { ${this.catch.block.context}: ${error} };
src/generators/nodes/AwaitBlock.ts:148:					${resolved} = { ${this.then.block.context}: ${promise} };
src/parse/state/mustache.ts:259:				block.context = block.destructuredContexts.join('_');
src/parse/state/mustache.ts:264:				block.context = parser.readIdentifier();
src/parse/state/mustache.ts:265:				if (!block.context) parser.error(`Expected name`);
 M package.json
 M yarn.lock
export default {
	data: {
		things: [
			'animal',
			'vegetable',
			'mineral'
		]
	},

	snapshot(target) {
		const ul = target.querySelector('ul');
		const lis = ul.querySelectorAll('li');

		return {
			ul,
			lis
		};
	},

	test(assert, target, snapshot) {
		const ul = target.querySelector('ul');
		const lis = ul.querySelectorAll('li');

		assert.equal(ul, snapshot.ul);
		assert.equal(lis[0], snapshot.lis[0]);
		assert.equal(lis[1], snapshot.lis[1]);
		assert.equal(lis[2], snapshot.lis[2]);
	}
};test/js/samples/each-block-changed-check/input.html
test/parser/samples/each-block-indexed/input.html
test/runtime/samples/attribute-dynamic-multiple/main.html
test/runtime/samples/each-block-indexed/main.html
test/runtime/samples/each-block-keyed/main.html
test/runtime/samples/names-deconflicted-nested/main.html
test/runtime/samples/names-deconflicted/main.html
test/runtime/samples/svg-each-block-namespace/main.html
test/server-side-rendering/samples/each-block/main.html

~~~

#### 15. bash

~~~
cd /testbed; git diff --stat; git log -3 --stat --format=%s -- src/generators/nodes/EachBlock.ts; grep -n "_index\|alias" -r src/validate | head; node -v; cat node_modules/is-reference/package.json | grep '"version"'; cat node_modules/is-reference/dist/is-reference.cjs.js 2>/dev/null || ls node_modules/is-reference/dist
~~~

**Result 15**

~~~
exit code 0, 0.4s
 package.json |    2 +-
 yarn.lock    | 7184 ++++++++++++++++++++++++++++++----------------------------
 2 files changed, 3768 insertions(+), 3418 deletions(-)
add each_value to contextProps - fixes #1206

 src/generators/nodes/EachBlock.ts | 1 +
 1 file changed, 1 insertion(+)
implement remount on individual nodes

 src/generators/nodes/EachBlock.ts | 5 +++++
 1 file changed, 5 insertions(+)
all tests passing

 src/generators/nodes/EachBlock.ts | 14 +++++++-------
 1 file changed, 7 insertions(+), 7 deletions(-)
v16.20.2
  "version": "1.1.0",
is-reference.es.js
is-reference.js
types

~~~

**Solver note**

~~~
The cause is in the generated code: each-block list names, indexes and await arguments are emitted raw, unlike other locals. I'm writing tests for that first, using the runner without the `$` suffix.


~~~

#### 16. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-list/main.html",
 "content": "{{#if children}}\n\t<ul>\n\t\t{{#each children as child}}\n\t\t\t<li>{{child}}</li>\n\t\t{{/each}}\n\t</ul>\n{{/if}}\n"
}
~~~

**Result 16**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-list/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-list/_before.html",
 "content": "<ul><li>animal</li><li>vegetable</li></ul>"
}
~~~

**Result 17**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-list/_before.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-list/_after.html",
 "content": "<ul><li>animal</li><li>vegetable</li></ul>"
}
~~~

**Result 18**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-list/_after.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-list/_config.js",
 "content": "export default {\n\tdata: {\n\t\tchildren: ['animal', 'vegetable']\n\t},\n\n\tsnapshot(target) {\n\t\treturn {\n\t\t\tul: target.querySelector('ul'),\n\t\t\tlis: target.querySelectorAll('li')\n\t\t};\n\t},\n\n\ttest(assert, target, snapshot, component) {\n\t\tconst lis = target.querySelectorAll('li');\n\n\t\tassert.equal(target.querySelector('ul'), snapshot.ul);\n\t\tassert.equal(lis[0], snapshot.lis[0]);\n\t\tassert.equal(lis[1], snapshot.lis[1]);\n\n\t\tcomponent.set({ children: ['a', 'b', 'c'] });\n\t\tassert.htmlEqual(target.innerHTML, '<ul><li>a</li><li>b</li><li>c</li></ul>');\n\t}\n};\n"
}
~~~

**Result 19**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-list/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-nested/main.html",
 "content": "{{#each tree.children as child @id}}\n\t<div>\n\t\t<input bind:value='child.name'>\n\t\t{{#each child.children as children, createText}}\n\t\t\t<p><button on:click='set({ children, createText, clicked: child.name })'>{{createText}}: {{children}}</button></p>\n\t\t{{else}}\n\t\t\t<p>{{child.name}} is empty</p>\n\t\t{{/each}}\n\t</div>\n{{/each}}\n"
}
~~~

**Result 20**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-nested/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-nested/_before.html",
 "content": "<div><input> <p><button>0: x</button></p><p><button>1: y</button></p></div><div><input> <p>b is empty</p></div>"
}
~~~

**Result 21**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-nested/_before.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-nested/_after.html",
 "content": "<div><input> <p><button>0: x</button></p><p><button>1: y</button></p></div><div><input> <p>b is empty</p></div>"
}
~~~

**Result 22**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-nested/_after.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-nested/_config.js",
 "content": "export default {\n\tdata: {\n\t\ttree: {\n\t\t\tchildren: [\n\t\t\t\t{ id: 1, name: 'a', children: ['x', 'y'] },\n\t\t\t\t{ id: 2, name: 'b', children: [] }\n\t\t\t]\n\t\t}\n\t},\n\n\tsnapshot(target) {\n\t\treturn {\n\t\t\tdivs: target.querySelectorAll('div'),\n\t\t\tbuttons: target.querySelectorAll('button')\n\t\t};\n\t},\n\n\ttest(assert, target, snapshot, component, window) {\n\t\tconst divs = target.querySelectorAll('div');\n\t\tconst buttons = target.querySelectorAll('button');\n\n\t\tassert.equal(divs[0], snapshot.divs[0]);\n\t\tassert.equal(divs[1], snapshot.divs[1]);\n\t\tassert.equal(buttons[1], snapshot.buttons[1]);\n\n\t\tbuttons[1].dispatchEvent(new window.MouseEvent('click'));\n\t\tassert.equal(component.get('children'), 'y');\n\t\tassert.equal(component.get('createText'), 1);\n\t\tassert.equal(component.get('clicked'), 'a');\n\n\t\tconst input = target.querySelector('input');\n\t\tinput.value = 'z';\n\t\tinput.dispatchEvent(new window.Event('input'));\n\t\tassert.equal(component.get('tree').children[0].name, 'z');\n\n\t\tcomponent.set({ tree: { children: [{ id: 1, name: 'c', children: ['q'] }] } });\n\t\tassert.htmlEqual(target.innerHTML, '<div><input> <p><button>0: q</button></p></div>');\n\t}\n};\n"
}
~~~

**Result 23**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-nested/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-index/main.html",
 "content": "<ul>\n\t{{#each things as thing, children}}\n\t\t{{#if thing}}\n\t\t\t<li title='{{children}}'><span>{{children + 1}}: {{thing}}</span></li>\n\t\t{{/if}}\n\t{{/each}}\n</ul>\n"
}
~~~

**Result 24**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-index/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-index/_before.html",
 "content": "<ul><li title=\"0\"><span>1: animal</span></li><li title=\"1\"><span>2: vegetable</span></li></ul>"
}
~~~

**Result 25**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-index/_before.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-index/_after.html",
 "content": "<ul><li title=\"0\"><span>1: animal</span></li><li title=\"1\"><span>2: vegetable</span></li></ul>"
}
~~~

**Result 26**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-index/_after.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-each-index/_config.js",
 "content": "export default {\n\tdata: {\n\t\tthings: ['animal', 'vegetable']\n\t},\n\n\ttest(assert, target, snapshot, component) {\n\t\tcomponent.set({ things: ['a', '', 'c'] });\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<ul><li title=\"0\"><span>1: a</span></li><li title=\"2\"><span>3: c</span></li></ul>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 27**

~~~
Created /testbed/test/hydration/samples/helper-clash-each-index/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-await/main.html",
 "content": "<div>\n\t{{#await thing}}\n\t\t<p>loading</p>\n\t{{then children}}\n\t\t<p>{{children}}</p>\n\t{{catch detachNode}}\n\t\t<p>{{detachNode}}</p>\n\t{{/await}}\n</div>\n"
}
~~~

**Result 28**

~~~
Created /testbed/test/hydration/samples/helper-clash-await/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-await/_before.html",
 "content": "<div><p>animal</p></div>"
}
~~~

**Result 29**

~~~
Created /testbed/test/hydration/samples/helper-clash-await/_before.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-await/_after.html",
 "content": "<div><p>animal</p></div>"
}
~~~

**Result 30**

~~~
Created /testbed/test/hydration/samples/helper-clash-await/_after.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 31. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-await/_config.js",
 "content": "export default {\n\tdata: {\n\t\tthing: 'animal'\n\t},\n\n\tsnapshot(target) {\n\t\treturn { div: target.querySelector('div') };\n\t},\n\n\ttest(assert, target, snapshot, component) {\n\t\tassert.equal(target.querySelector('div'), snapshot.div);\n\n\t\tcomponent.destroy();\n\t\tassert.equal(target.innerHTML, '');\n\t}\n};\n"
}
~~~

**Result 31**

~~~
Created /testbed/test/hydration/samples/helper-clash-await/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-component-binding/Widget.html",
 "content": "<p>{{index}}: {{value}}</p>\n"
}
~~~

**Result 32**

~~~
Created /testbed/test/hydration/samples/helper-clash-component-binding/Widget.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-component-binding/main.html",
 "content": "<div>\n\t{{#each children as child, assign}}\n\t\t<Widget ref:widget bind:value='child.name' index='{{assign}}'/>\n\t{{/each}}\n</div>\n\n<script>\n\timport Widget from './Widget.html';\n\n\texport default {\n\t\tcomponents: { Widget }\n\t};\n</script>\n"
}
~~~

**Result 33**

~~~
Created /testbed/test/hydration/samples/helper-clash-component-binding/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 34. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-component-binding/_before.html",
 "content": "<div><p>0: a</p><p>1: b</p></div>"
}
~~~

**Result 34**

~~~
Created /testbed/test/hydration/samples/helper-clash-component-binding/_before.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 35. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-component-binding/_after.html",
 "content": "<div><p>0: a</p><p>1: b</p></div>"
}
~~~

**Result 35**

~~~
Created /testbed/test/hydration/samples/helper-clash-component-binding/_after.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 36. create

~~~
{
 "path": "/testbed/test/hydration/samples/helper-clash-component-binding/_config.js",
 "content": "export default {\n\tdata: {\n\t\tchildren: [{ name: 'a' }, { name: 'b' }]\n\t},\n\n\ttest(assert, target, snapshot, component) {\n\t\tcomponent.refs.widget.set({ value: 'z' });\n\t\tassert.deepEqual(component.get('children'), [{ name: 'a' }, { name: 'z' }]);\n\n\t\tcomponent.set({ children: [{ name: 'c' }, { name: 'd' }] });\n\t\tassert.htmlEqual(target.innerHTML, '<div><p>0: c</p><p>1: d</p></div>');\n\n\t\tcomponent.refs.widget.set({ value: 'e' });\n\t\tassert.deepEqual(component.get('children'), [{ name: 'c' }, { name: 'e' }]);\n\t}\n};\n"
}
~~~

**Result 36**

~~~
Created /testbed/test/hydration/samples/helper-clash-component-binding/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"hydration helper-clash\" 2>&1 | grep -v \"^ *[0-9]*:\" | tail -60; npx mocha --opts mocha.opts -g \"^(?!custom-elements)\" 2>&1 | grep -A3 -E \"passing|^  [0-9]+\\)\"",
 "timeout_s": 300
}
~~~

**Result 37**

~~~
exit code 0, 16.6s
    2) helper-clash-component-binding

>> main.html
<< main.html
    3) helper-clash-each-index

>> main.html
<< main.html
    4) helper-clash-each-list

>> main.html
<< main.html
    5) helper-clash-each-nested


  0 passing (191ms)
  5 failing

  1) hydration helper-clash-await:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-await/main.html:157:18)
      at Object.claim [as l] (test/hydration/samples/helper-clash-await/main.html:79:18)
      at new Main (test/hydration/samples/helper-clash-await/main.html:230:36)
      at Context.<anonymous> (test/hydration/index.js:73:23)
      at processImmediate (node:internal/timers:466:21)

  2) hydration helper-clash-component-binding:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-component-binding/main.html:46:20)
      at new Main (test/hydration/samples/helper-clash-component-binding/main.html:190:36)
      at Context.<anonymous> (test/hydration/index.js:73:23)
      at processImmediate (node:internal/timers:466:21)

  3) hydration helper-clash-each-index:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-index/main.html:174:19)
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-index/main.html:119:27)
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-index/main.html:49:20)
      at new Main (test/hydration/samples/helper-clash-each-index/main.html:223:36)
      at Context.<anonymous> (test/hydration/index.js:73:23)
      at processImmediate (node:internal/timers:466:21)

  4) hydration helper-clash-each-list:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-list/main.html:135:19)
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-list/main.html:32:27)
      at new Main (test/hydration/samples/helper-clash-each-list/main.html:202:36)
      at Context.<anonymous> (test/hydration/index.js:73:23)
      at processImmediate (node:internal/timers:466:21)

  5) hydration helper-clash-each-nested:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-nested/main.html:235:20)
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-nested/main.html:63:20)
      at new Main (test/hydration/samples/helper-clash-each-nested/main.html:482:36)
      at Context.<anonymous> (test/hydration/index.js:73:23)
      at processImmediate (node:internal/timers:466:21)



  1675 passing (12s)
  53 pending
  8 failing

  1) hydration helper-clash-await:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-await/main.html:157:18)
      at Object.claim [as l] (test/hydration/samples/helper-clash-await/main.html:79:18)
--
  2) hydration helper-clash-component-binding:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-component-binding/main.html:46:20)
      at new Main (test/hydration/samples/helper-clash-component-binding/main.html:190:36)
--
  3) hydration helper-clash-each-index:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-index/main.html:174:19)
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-index/main.html:119:27)
--
  4) hydration helper-clash-each-list:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-list/main.html:135:19)
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-list/main.html:32:27)
--
  5) hydration helper-clash-each-nested:
     TypeError: children is not a function
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-nested/main.html:235:20)
      at Object.claim [as l] (test/hydration/samples/helper-clash-each-nested/main.html:63:20)
--
  6) runtime binding-select (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
--
  7) runtime binding-select (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)
--
  8) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

~~~

#### 38. bash

~~~
cd /testbed; cat > /tmp/noop; sed -n 100,175p src/generators/nodes/shared/Node.ts; sed -n 565,640p src/generators/nodes/EachBlock.ts; grep -rn "contextualise(" src | grep -v "block.contextualise"
~~~

**Result 38**

~~~
exit code 0, 0.3s
			const shouldTrim = (
				nextSibling ?  (nextSibling.type === 'Text' && /^\s/.test(nextSibling.data)) : !this.hasAncestor('EachBlock')
			);

			if (shouldTrim) {
				lastChild.data = trimEnd(lastChild.data);
				if (!lastChild.data) {
					cleaned.pop();
					lastChild = cleaned[cleaned.length - 1];
					lastChild.next = null;
				}
			}
		}

		this.children = cleaned;
		if (windowComponent) cleaned.unshift(windowComponent);
	}

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		// implemented by subclasses
	}

	isDomNode() {
		return this.type === 'Element' || this.type === 'Text' || this.type === 'MustacheTag';
	}

	hasAncestor(type: string) {
		return this.parent ?
			this.parent.type === type || this.parent.hasAncestor(type) :
			false;
	}

	findNearest(selector: RegExp) {
		if (selector.test(this.type)) return this;
		if (this.parent) return this.parent.findNearest(selector);
	}

	getOrCreateAnchor(block: Block, parentNode: string, parentNodes: string) {
		// TODO use this in EachBlock and IfBlock — tricky because
		// children need to be created first
		const needsAnchor = this.next ? !this.next.isDomNode() : !parentNode || !this.parent.isDomNode();
		const anchor = needsAnchor
			? block.getUniqueName(`${this.var}_anchor`)
			: (this.next && this.next.var) || 'null';

		if (needsAnchor) {
			block.addElement(
				anchor,
				`@createComment()`,
				parentNodes && `@createComment()`,
				parentNode
			);
		}

		return anchor;
	}

	getUpdateMountNode(anchor: string) {
		return this.parent.isDomNode() ? this.parent.var : `${anchor}.parentNode`;
	}

	remount(name: string) {
		return `${this.var}.m(${name}._slotted${this.generator.legacy ? `["default"]` : `.default`}, null);`;
	}
}				: deindent`
					for (; #i < ${iterations}.length; #i += 1) {
						${iterations}[#i].u();
						${iterations}[#i].d();
					}
					${iterations}.length = ${each_block_value}.${length};
				`;

			block.builders.update.addBlock(deindent`
				var ${each_block_value} = ${snippet};

				if (${condition}) {
					for (var #i = ${start}; #i < ${each_block_value}.${length}; #i += 1) {
						var ${this.each_context} = @assign({}, state, {
							${this.contextProps.join(',\n')}
						});

						${forLoopBody}
					}

					${destroy}
				}
			`);
		}

		block.builders.unmount.addBlock(deindent`
			for (var #i = 0; #i < ${iterations}.length; #i += 1) {
				${iterations}[#i].u();
			}
		`);

		block.builders.destroy.addBlock(`@destroyEach(${iterations});`);
	}

	remount(name: string) {
		// TODO consider keyed blocks
		return `for (var #i = 0; #i < ${this.iterations}.length; #i += 1) ${this.iterations}[#i].m(${name}._slotted${this.generator.legacy ? `["default"]` : `.default`}, null);`;
	}
}
src/generators/Generator.ts:202:	contextualise(
src/generators/Generator.ts:771:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:792:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:802:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:806:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:811:					node.metadata = contextualise(node.value, contextDependencies, indexes, false);
src/generators/Generator.ts:817:						arg.metadata = contextualise(arg, contextDependencies, indexes, true);
src/generators/Generator.ts:823:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:828:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/server-side-rendering/Block.ts:46:	contextualise(expression: Node, context?: string, isEventHandler?: boolean) {
src/generators/server-side-rendering/Block.ts:47:		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
src/generators/dom/Block.ts:173:	contextualise(expression: Node, context?: string, isEventHandler?: boolean) {
src/generators/dom/Block.ts:174:		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);

~~~

#### 39. edit

~~~
{
 "path": "/testbed/src/generators/Generator.ts",
 "old": "\t\tcontext: string,\n\t\tisEventHandler: boolean\n\t): {\n\t\tcontexts: Set<string>,",
 "new": "\t\tcontext: string,\n\t\tisEventHandler: boolean,\n\t\tindexAliases?: Map<string, string>\n\t): {\n\t\tcontexts: Set<string>,"
}
~~~

**Result 39**

~~~
Edited /testbed/src/generators/Generator.ts (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "/testbed/src/generators/Generator.ts",
 "old": "\t\t\t\t\tif (scope && scope.has(name)) return;\n\n\t\t\t\t\tif (name === 'event' && isEventHandler) {\n\t\t\t\t\t\t// noop\n\t\t\t\t\t} else if (contexts.has(name)) {\n\t\t\t\t\t\tconst contextName = contexts.get(name);\n\t\t\t\t\t\tif (contextName !== name) {\n\t\t\t\t\t\t\t// this is true for 'reserved' names like `state` and `component`,\n\t\t\t\t\t\t\t// also destructured contexts\n\t\t\t\t\t\t\tcode.overwrite(\n\t\t\t\t\t\t\t\tnode.start,\n\t\t\t\t\t\t\t\tnode.start + name.length,\n\t\t\t\t\t\t\t\tcontextName,\n\t\t\t\t\t\t\t\t{ storeName: true, contentOnly: false }\n\t\t\t\t\t\t\t);\n",
 "new": "\t\t\t\t\tif (scope && scope.has(name)) return;\n\n\t\t\t\t\t// `{ foo }` has to become `{ foo: alias }`. The key and the value\n\t\t\t\t\t// are the same node, and the key is visited first\n\t\t\t\t\tconst isShorthandKey = parent && parent.type === 'Property' && parent.shorthand && key === 'key';\n\n\t\t\t\t\tconst rename = (alias: string) => {\n\t\t\t\t\t\tcode.overwrite(\n\t\t\t\t\t\t\tnode.start,\n\t\t\t\t\t\t\tnode.start + name.length,\n\t\t\t\t\t\t\talias,\n\t\t\t\t\t\t\t{ storeName: true, contentOnly: false }\n\t\t\t\t\t\t);\n\t\t\t\t\t};\n\n\t\t\t\t\tif (name === 'event' && isEventHandler) {\n\t\t\t\t\t\t// noop\n\t\t\t\t\t} else if (contexts.has(name)) {\n\t\t\t\t\t\tconst contextName = contexts.get(name);\n\t\t\t\t\t\tif (contextName !== name) {\n\t\t\t\t\t\t\t// this is true for 'reserved' names like `state` and `component`,\n\t\t\t\t\t\t\t// names of shared helpers, also destructured contexts\n\t\t\t\t\t\t\tif (isShorthandKey) {\n\t\t\t\t\t\t\t\tcode.appendLeft(node.start, `${name}: `);\n\t\t\t\t\t\t\t\treturn;\n\t\t\t\t\t\t\t}\n\n\t\t\t\t\t\t\trename(contextName);\n"
}
~~~

**Result 40**

~~~
Edited /testbed/src/generators/Generator.ts (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "/testbed/src/generators/Generator.ts",
 "old": "\t\t\t\t\t\tconst context = indexes.get(name);\n\t\t\t\t\t\tusedContexts.add(context); // TODO is this right?\n\t\t\t\t\t\tusedIndexes.add(name);\n\t\t\t\t\t} else {\n\t\t\t\t\t\t// handle shorthand properties\n\t\t\t\t\t\tif (parent && parent.type === 'Property' && parent.shorthand) {\n\t\t\t\t\t\t\tif (key === 'key') {\n\t\t\t\t\t\t\t\tcode.appendLeft(node.start, `${name}: `);\n\t\t\t\t\t\t\t\treturn;\n\t\t\t\t\t\t\t}\n\t\t\t\t\t\t}\n",
 "new": "\t\t\t\t\t\tconst alias = indexAliases && indexAliases.get(name);\n\t\t\t\t\t\tif (alias && alias !== name) {\n\t\t\t\t\t\t\tif (isShorthandKey) {\n\t\t\t\t\t\t\t\tcode.appendLeft(node.start, `${name}: `);\n\t\t\t\t\t\t\t\treturn;\n\t\t\t\t\t\t\t}\n\n\t\t\t\t\t\t\trename(alias);\n\t\t\t\t\t\t}\n\n\t\t\t\t\t\tconst context = indexes.get(name);\n\t\t\t\t\t\tusedContexts.add(context); // TODO is this right?\n\t\t\t\t\t\tusedIndexes.add(name);\n\t\t\t\t\t} else {\n\t\t\t\t\t\tif (isShorthandKey) {\n\t\t\t\t\t\t\tcode.appendLeft(node.start, `${name}: `);\n\t\t\t\t\t\t\treturn;\n\t\t\t\t\t\t}\n"
}
~~~

**Result 41**

~~~
Edited /testbed/src/generators/Generator.ts (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "/testbed/src/generators/dom/index.ts",
 "old": "\tgetUniqueNameMaker() {\n\t\tconst localUsedNames = new Set();",
 "new": "\tgetUniqueNameMaker(inheritedNames: string[] = []) {\n\t\tconst localUsedNames = new Set(inheritedNames);"
}
~~~

**Result 42**

~~~
Edited /testbed/src/generators/dom/index.ts (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "/testbed/src/generators/dom/index.ts",
 "old": "\t\t\tlocalUsedNames.add(test ? `${name}$` : name);\n\t\t}",
 "new": "\t\t\tlocalUsedNames.add(test ? `${name}$` : name);\n\n\t\t\t// if the helper itself has to be renamed, because the user has\n\t\t\t// declared something with the same name, reserve that name too\n\t\t\tlocalUsedNames.add(this.alias(name));\n\t\t}"
}
~~~

**Result 43**

~~~
Edited /testbed/src/generators/dom/index.ts (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "\tindexNames?: Map<string, string>;\n\tlistNames?: Map<string, string>;\n\tindexName?: string;\n\tlistName?: string;\n\tdependencies",
 "new": "\tindexAliases?: Map<string, string>;\n\tindexNames?: Map<string, string>;\n\tlistNames?: Map<string, string>;\n\tdependencies"
}
~~~

**Result 44**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "\tdependencies: Set<string>;\n\tindexNames: Map<string, string>;\n\tlistNames: Map<string, string>;\n\tindexName: string;\n\tlistName: string;\n",
 "new": "\tdependencies: Set<string>;\n\tindexAliases: Map<string, string>; // user-specified index -> name in generated code\n\tindexNames: Map<string, string>; // context -> name of its index in generated code\n\tlistNames: Map<string, string>; // context -> name of its list in generated code\n"
}
~~~

**Result 45**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "\t\tthis.indexNames = options.indexNames;\n\t\tthis.listNames = options.listNames;\n\n\t\tthis.indexName = options.indexName;\n\t\tthis.listName = options.listName;\n",
 "new": "\t\tthis.indexAliases = options.indexAliases;\n\t\tthis.indexNames = options.indexNames;\n\t\tthis.listNames = options.listNames;\n"
}
~~~

**Result 46**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "\t\tthis.getUniqueName = this.generator.getUniqueNameMaker();",
 "new": "\t\t// names that come from parent blocks are declared in this block as well\n\t\tthis.getUniqueName = this.generator.getUniqueNameMaker([\n\t\t\t...Array.from(this.contexts.values()),\n\t\t\t...Array.from(this.indexNames.values()),\n\t\t\t...Array.from(this.listNames.values())\n\t\t]);"
}
~~~

**Result 47**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "expression, context, isEventHandler);",
 "new": "expression, context, isEventHandler, this.indexAliases);"
}
~~~

**Result 48**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Fragment.ts",
 "old": "\t\t\tindexNames: new Map(),",
 "new": "\t\t\tindexAliases: new Map(),\n\t\t\tindexNames: new Map(),"
}
~~~

**Result 49**

~~~
Edited /testbed/src/generators/nodes/Fragment.ts (1 replacement(s)).
~~~

#### 50. edit

~~~
{
 "path": "/testbed/src/generators/nodes/AwaitBlock.ts",
 "old": "\t\t\t\tchild.block.contexts.set(arg, arg); // TODO should be using getUniqueName",
 "new": "\t\t\t\tchild.block.contexts.set(arg, child.block.getUniqueName(arg));"
}
~~~

**Result 50**

~~~
Edited /testbed/src/generators/nodes/AwaitBlock.ts (1 replacement(s)).
~~~

#### 51. edit

~~~
{
 "path": "/testbed/src/generators/nodes/EachBlock.ts",
 "old": "\t\tthis.block = block.child({\n\t\t\tcomment: createDebuggingComment(this, this.generator),",
 "new": "\t\t// the list is declared in the parent block, so its name must be unique there\n\t\tthis.listName = block.getUniqueName(\n\t\t\t(this.expression.type === 'MemberExpression' && !this.expression.computed) ? this.expression.property.name :\n\t\t\tthis.expression.type === 'Identifier' ? this.expression.name :\n\t\t\t`each_value`\n\t\t);\n\n\t\tthis.block = block.child({\n\t\t\tcomment: createDebuggingComment(this, this.generator),"
}
~~~

**Result 51**

~~~
Edited /testbed/src/generators/nodes/EachBlock.ts (1 replacement(s)).
~~~

#### 52. edit

~~~
{
 "path": "/testbed/src/generators/nodes/EachBlock.ts",
 "old": "\t\t\tlistName: (\n\t\t\t\t(this.expression.type === 'MemberExpression' && !this.expression.computed) ? this.expression.property.name :\n\t\t\t\tthis.expression.type === 'Identifier' ? this.expression.name :\n\t\t\t\t`each_value`\n\t\t\t),\n\t\t\tindexName: this.index || `${this.context}_index`,\n\n\t\t\tindexNames: new Map(block.indexNames),\n\t\t\tlistNames: new Map(block.listNames)\n\t\t});\n\n\t\tthis.block.contextTypes.set(this.context, 'each');\n\t\tthis.block.indexNames.set(this.context, this.block.indexName);\n\t\tthis.block.listNames.set(this.context, this.block.listName);\n\t\tif (this.index) {\n\t\t\tthis.block.indexes.set(this.index, this.context);\n\t\t\tthis.block.changeableIndexes.set(this.index, this.key)\n\t\t}",
 "new": "\t\t\tindexAliases: new Map(block.indexAliases),\n\t\t\tindexNames: new Map(block.indexNames),\n\t\t\tlistNames: new Map(block.listNames).set(this.context, this.listName)\n\t\t});\n\n\t\t// the index is declared in the child block\n\t\tconst indexName = this.block.getUniqueName(this.index || `${this.context}_index`);\n\n\t\tthis.block.contextTypes.set(this.context, 'each');\n\t\tthis.block.indexNames.set(this.context, indexName);\n\t\tif (this.index) {\n\t\t\tthis.block.indexes.set(this.index, this.context);\n\t\t\tthis.block.indexAliases.set(this.index, indexName);\n\t\t\tthis.block.changeableIndexes.set(this.index, this.key)\n\t\t}"
}
~~~

**Result 52**

~~~
Edited /testbed/src/generators/nodes/EachBlock.ts (1 replacement(s)).
~~~

#### 53. edit

~~~
{
 "path": "/testbed/src/generators/nodes/EachBlock.ts",
 "old": "\t\t\t`${this.block.listName}: ${this.block.listName}`,\n\t\t\t`${this.context}: ${this.block.listName}[#i]`,\n\t\t\t`${this.block.indexName}: #i`\n\t\t];",
 "new": "\t\t\t`${this.listName}: ${this.listName}`,\n\t\t\t`${this.context}: ${this.listName}[#i]`,\n\t\t\t`${indexName}: #i`\n\t\t];"
}
~~~

**Result 53**

~~~
Edited /testbed/src/generators/nodes/EachBlock.ts (1 replacement(s)).
~~~

#### 54. edit

~~~
{
 "path": "/testbed/src/generators/nodes/EachBlock.ts",
 "old": "]}: ${this.block.listName}[#i]",
 "new": "]}: ${this.listName}[#i]"
}
~~~

**Result 54**

~~~
Edited /testbed/src/generators/nodes/EachBlock.ts (1 replacement(s)).
~~~

#### 55. edit

~~~
{
 "path": "/testbed/src/generators/nodes/EachBlock.ts",
 "old": "\t\tconst each_block_value = this.block.listName;",
 "new": "\t\tconst each_block_value = this.listName;"
}
~~~

**Result 55**

~~~
Edited /testbed/src/generators/nodes/EachBlock.ts (1 replacement(s)).
~~~

#### 56. edit

~~~
{
 "path": "/testbed/src/generators/nodes/EachBlock.ts",
 "old": "\titerations: string;\n\tindex: string;",
 "new": "\titerations: string;\n\tlistName: string;\n\tindex: string;"
}
~~~

**Result 56**

~~~
Edited /testbed/src/generators/nodes/EachBlock.ts (1 replacement(s)).
~~~

#### 57. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Component.ts",
 "old": "\t\t\t\t\t\tsetFromChild = deindent`\n\t\t\t\t\t\t\tvar list = state.${block.listNames.get(key)};\n\t\t\t\t\t\t\tvar index = ${block.indexNames.get(key)};\n\t\t\t\t\t\t\tlist[index]${tail} = childState.${binding.name};\n",
 "new": "\t\t\t\t\t\t// the list belongs to the state of this block, rather than that of\n\t\t\t\t\t\t// the component, so we need a reference to it outside `_bind`\n\t\t\t\t\t\tconst listName = block.listNames.get(key);\n\t\t\t\t\t\tif (!block.variables.has(listName)) {\n\t\t\t\t\t\t\tblock.addVariable(listName, `state.${listName}`);\n\t\t\t\t\t\t\tblock.builders.update.addLine(`${listName} = state.${listName};`);\n\t\t\t\t\t\t}\n\n\t\t\t\t\t\tsetFromChild = deindent`\n\t\t\t\t\t\t\t${listName}[${block.indexNames.get(key)}]${tail} = childState.${binding.name};\n"
}
~~~

**Result 57**

~~~
Edited /testbed/src/generators/nodes/Component.ts (1 replacement(s)).
~~~

#### 58. bash

~~~
{
 "command": "cd /testbed; git stash -q -- src && npx tsc --noEmit -p . 2>&1 | grep \"^src\" | sed 's/([0-9,]*)//' | sort > /tmp/a; git stash pop -q; npx tsc --noEmit -p . 2>&1 | grep \"^src\" | sed 's/([0-9,]*)//' | sort > /tmp/b; wc -l /tmp/a /tmp/b; diff /tmp/a /tmp/b; npm run build 2>&1 | tail -5; npx mocha --opts mocha.opts -g \"^(?!custom-elements)\" 2>&1 | grep -A8 -E \"passing|^  [0-9]+\\)\"; git status --short",
 "timeout_s": 300
}
~~~

**Result 58**

~~~
exit code 0, 30.8s
   57 /tmp/a
   57 /tmp/b
  114 total
src/shared/index.js → shared.js...
created shared.js in 38ms

store.js → store.umd.js...
created store.umd.js in 158ms
  1680 passing (12s)
  53 pending
  3 failing

  1) runtime binding-select (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  HTMLOptionElement {
    __value: 'one'
  },
  HTMLOptionElement {
    __value: 'two'
--
  2) runtime binding-select (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)



 M package.json
 M src/generators/Generator.ts
 M src/generators/dom/Block.ts
 M src/generators/dom/index.ts
 M src/generators/nodes/AwaitBlock.ts
 M src/generators/nodes/Component.ts
 M src/generators/nodes/EachBlock.ts
 M src/generators/nodes/Fragment.ts
 M yarn.lock
?? test/hydration/samples/helper-clash-await/
?? test/hydration/samples/helper-clash-component-binding/
?? test/hydration/samples/helper-clash-each-index/
?? test/hydration/samples/helper-clash-each-list/
?? test/hydration/samples/helper-clash-each-nested/

~~~

**Assistant**

~~~
The only failures left were there before my change. Next I'll sweep every shared helper name through every role, with both inline and shared helpers.
~~~

#### 59. create

~~~
{
 "path": "/tmp/sweep/sweep.js",
 "content": "const root = '/testbed/';\nconst { JSDOM } = require(root + 'node_modules/jsdom');\nconst svelte = require(root + 'compiler/svelte.js');\nconst fs = require('fs');\nconst dom = new JSDOM('<body></body>');\nglobal.window = dom.window; global.document = dom.window.document;\nconst src = fs.readFileSync(root + 'shared.js', 'utf-8');\nconst helpers = src.match(/export \\{([^}]+)\\}/)[1].split(',').map(s => s.trim());\nconst sharedMod = {}; new Function('exports', src.replace(/export \\{[^}]+\\};?/, '') + helpers.map(h => `exports.${h}=${h};`).join(''))(sharedMod);\nconst names = helpers.concat(['p', 'ul', 'li', 'text', 'component', 'state', 'each_blocks', 'i', 'nodes', 'anchor', 'changed', 'target']);\nconst T = {\n\tlist: n => [`{{#if ${n}}}<ul>{{#each ${n} as q}}<li>{{q}}</li>{{/each}}</ul>{{/if}}`, v => ({ [n]: v })],\n\tkeyed: n => [`<ul>{{#each a.${n} as q @k}}<li>{{q.k}}</li>{{/each}}</ul>`, v => ({ a: { [n]: v.map(k => ({ k })) } })],\n\tctx: n => [`<ul>{{#each xs as ${n}}}{{#if ${n}}}<li>{{${n}}}</li>{{/if}}{{/each}}</ul>`, v => ({ xs: v })],\n\tindex: n => [`<ul>{{#each xs as x, ${n}}}<li>{{xs[${n}]}}</li>{{/each}}</ul>`, v => ({ xs: v })],\n\tdestructured: n => [`<ul>{{#each xs as [z, ${n}]}}<li>{{${n}}}</li>{{/each}}</ul>`, v => ({ xs: v.map(x => [0, x]) })],\n\tawait: n => [`<ul>{{#each xs as x}}{{#await x}}w{{then ${n}}}<li>{{${n}}}</li>{{catch e}}{{/await}}{{/each}}</ul>`, v => ({ xs: v })],\n\tuserVar: n => [`<ul>{{#each ${n} as q}}<li>{{q}}</li>{{/each}}</ul><script>const ${n} = 1; export default { data() { return { z: ${n} }; } };</script>`, v => ({ [n]: v })],\n};\nconst html = v => `<ul>${v.map(x => `<li>${x}</li>`).join('')}</ul>`;\nlet ok = 0;\nfor (const role in T) for (const n of names) for (const shared of [false, true]) for (const hydratable of [true, false]) {\n\tconst [tpl, data] = T[role](n);\n\ttry {\n\t\tconst { code } = svelte.compile(tpl, { format: 'cjs', shared, hydratable, name: 'Main', onwarn() {} });\n\t\tconst m = {}; new Function('module', 'require', code)(m, () => sharedMod);\n\t\tconst target = document.body; target.innerHTML = hydratable ? html(['a', 'b']) : '';\n\t\tconst li = target.querySelector('li');\n\t\tconst c = new m.exports({ target, hydrate: hydratable, data: data(['a', 'b']) });\n\t\tconst chk = e => { const got = target.innerHTML.replace(/<!---->/g, ''); if (got !== e) throw new Error(`got ${got}`); };\n\t\tchk(html(['a', 'b']));\n\t\tif (hydratable && target.querySelector('li') !== li) throw new Error('not reused');\n\t\tif (role !== 'await') { c.set(data(['c', 'd', 'e'])); chk(html(['c', 'd', 'e'])); }\n\t\tc.destroy(); chk(''); ok++;\n\t} catch (e) { console.log(role, n, shared ? 'shared' : 'inline', hydratable ? 'hydrate' : 'plain', String(e.message).split('\\n')[0]); }\n}\nconsole.log('ok', ok);\n"
}
~~~

**Result 59**

~~~
Created /tmp/sweep/sweep.js.
~~~

#### 60. bash

~~~
{
 "command": "cd /testbed; node /tmp/sweep/sweep.js > /tmp/new.txt; tail -60 /tmp/new.txt; git stash -q -- src; npm run build >/dev/null 2>&1; node /tmp/sweep/sweep.js > /tmp/old.txt; tail -1 /tmp/old.txt; git stash pop -q; npm run build > /dev/null 2>&1; echo NEW-ONLY; cut -d' ' -f1-4 /tmp/old.txt | sort > /tmp/o; cut -d' ' -f1-4 /tmp/new.txt | sort > /tmp/n; comm -13 /tmp/o /tmp/n; git diff src",
 "timeout_s": 300
}
~~~

**Result 60**

~~~
exit code 0, 66.5s
list changed inline hydrate got <ul><li>a</li><li>b</li></ul>
list changed inline plain got <ul><li>a</li><li>b</li></ul>
list changed shared hydrate got <ul><li>a</li><li>b</li></ul>
list changed shared plain got <ul><li>a</li><li>b</li></ul>
ctx changed inline hydrate got <ul><li>a</li><li>b</li><li>e</li></ul>
ctx changed inline plain got <ul><li>a</li><li>b</li><li>e</li></ul>
ctx changed shared hydrate got <ul><li>a</li><li>b</li><li>e</li></ul>
ctx changed shared plain got <ul><li>a</li><li>b</li><li>e</li></ul>
index changed inline hydrate got <ul><li>a</li><li>b</li><li>e</li></ul>
index changed inline plain got <ul><li>a</li><li>b</li><li>e</li></ul>
index changed shared hydrate got <ul><li>a</li><li>b</li><li>e</li></ul>
index changed shared plain got <ul><li>a</li><li>b</li><li>e</li></ul>
destructured changed inline hydrate got <ul><li>a</li><li>b</li><li>e</li></ul>
destructured changed inline plain got <ul><li>a</li><li>b</li><li>e</li></ul>
destructured changed shared hydrate got <ul><li>a</li><li>b</li><li>e</li></ul>
destructured changed shared plain got <ul><li>a</li><li>b</li><li>e</li></ul>
ok 2168
ok 2024
NEW-ONLY
ok 2168
diff --git a/src/generators/Generator.ts b/src/generators/Generator.ts
index b53851ce..2c133baf 100644
--- a/src/generators/Generator.ts
+++ b/src/generators/Generator.ts
@@ -204,7 +204,8 @@ export default class Generator {
        indexes: Map<string, string>,
        expression: Node,
        context: string,
-		isEventHandler: boolean
+		isEventHandler: boolean,
+		indexAliases?: Map<string, string>
    ): {
        contexts: Set<string>,
        indexes: Set<string>
@@ -240,19 +241,32 @@ export default class Generator {
                    const { name } = flattenReference(node);
                    if (scope && scope.has(name)) return;

+					// `{ foo }` has to become `{ foo: alias }`. The key and the value
+					// are the same node, and the key is visited first
+					const isShorthandKey = parent && parent.type === 'Property' && parent.shorthand && key === 'key';
+
+					const rename = (alias: string) => {
+						code.overwrite(
+							node.start,
+							node.start + name.length,
+							alias,
+							{ storeName: true, contentOnly: false }
+						);
+					};
+
                    if (name === 'event' && isEventHandler) {
                        // noop
                    } else if (contexts.has(name)) {
                        const contextName = contexts.get(name);
                        if (contextName !== name) {
                            // this is true for 'reserved' names like `state` and `component`,
-							// also destructured contexts
-							code.overwrite(
-								node.start,
-								node.start + name.length,
-								contextName,
-								{ storeName: true, contentOnly: false }
-							);
+							// names of shared helpers, also destructured contexts
+							if (isShorthandKey) {
+								code.appendLeft(node.start, `${name}: `);
+								return;
+							}
+
+							rename(contextName);

                            const destructuredName = contextName.replace(/\[\d+\]/, '');
                            if (destructuredName !== contextName) {
@@ -269,16 +283,23 @@ export default class Generator {
                        const alias = self.templateVars.get(`helpers-${name}`);
                        if (alias !== name) code.overwrite(object.start, object.end, alias);
                    } else if (indexes.has(name)) {
+						const alias = indexAliases && indexAliases.get(name);
+						if (alias && alias !== name) {
+							if (isShorthandKey) {
+								code.appendLeft(node.start, `${name}: `);
+								return;
+							}
+
+							rename(alias);
+						}
+
                        const context = indexes.get(name);
                        usedContexts.add(context); // TODO is this right?
                        usedIndexes.add(name);
                    } else {
-						// handle shorthand properties
-						if (parent && parent.type === 'Property' && parent.shorthand) {
-							if (key === 'key') {
-								code.appendLeft(node.start, `${name}: `);
-								return;
-							}
+						if (isShorthandKey) {
+							code.appendLeft(node.start, `${name}: `);
+							return;
                        }

                        code.prependRight(node.start, `state.`);
diff --git a/src/generators/dom/Block.ts b/src/generators/dom/Block.ts
index 48e205f6..8888f8b1 100644
--- a/src/generators/dom/Block.ts
+++ b/src/generators/dom/Block.ts
@@ -17,10 +17,9 @@ export interface BlockOptions {
    contextTypes?: Map<string, string>;
    indexes?: Map<string, string>;
    changeableIndexes?: Map<string, boolean>;
+	indexAliases?: Map<string, string>;
    indexNames?: Map<string, string>;
    listNames?: Map<string, string>;
-	indexName?: string;
-	listName?: string;
    dependencies?: Set<string>;
 }

@@ -40,10 +39,9 @@ export default class Block {
    indexes: Map<string, string>;
    changeableIndexes: Map<string, boolean>;
    dependencies: Set<string>;
-	indexNames: Map<string, string>;
-	listNames: Map<string, string>;
-	indexName: string;
-	listName: string;
+	indexAliases: Map<string, string>; // user-specified index -> name in generated code
+	indexNames: Map<string, string>; // context -> name of its index in generated code
+	listNames: Map<string, string>; // context -> name of its list in generated code

    builders: {
        init: CodeBuilder;
@@ -88,12 +86,10 @@ export default class Block {
        this.changeableIndexes = options.changeableIndexes;
        this.dependencies = new Set();

+		this.indexAliases = options.indexAliases;
        this.indexNames = options.indexNames;
        this.listNames = options.listNames;

-		this.indexName = options.indexName;
-		this.listName = options.listName;
-
        this.builders = {
            init: new CodeBuilder(),
            create: new CodeBuilder(),
@@ -112,7 +108,12 @@ export default class Block {
        this.hasOutroMethod = false;
        this.outros = 0;

-		this.getUniqueName = this.generator.getUniqueNameMaker();
+		// names that come from parent blocks are declared in this block as well
+		this.getUniqueName = this.generator.getUniqueNameMaker([
+			...Array.from(this.contexts.values()),
+			...Array.from(this.indexNames.values()),
+			...Array.from(this.listNames.values())
+		]);
        this.variables = new Map();

        this.aliases = new Map()
@@ -171,7 +172,7 @@ export default class Block {
    }

    contextualise(expression: Node, context?: string, isEventHandler?: boolean) {
-		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
+		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler, this.indexAliases);
    }

    toString() {
diff --git a/src/generators/dom/index.ts b/src/generators/dom/index.ts
index f02b013d..d0ac92c8 100644
--- a/src/generators/dom/index.ts
+++ b/src/generators/dom/index.ts
@@ -49,8 +49,8 @@ export class DomGenerator extends Generator {
        this.metaBindings = [];
    }

-	getUniqueNameMaker() {
-		const localUsedNames = new Set();
+	getUniqueNameMaker(inheritedNames: string[] = []) {
+		const localUsedNames = new Set(inheritedNames);

        function add(name: string) {
            localUsedNames.add(name);
@@ -60,6 +60,10 @@ export class DomGenerator extends Generator {
        this.userVars.forEach(add);
        for (const name in shared) {
            localUsedNames.add(test ? `${name}$` : name);
+
+			// if the helper itself has to be renamed, because the user has
+			// declared something with the same name, reserve that name too
+			localUsedNames.add(this.alias(name));
        }

        return (name: string) => {
diff --git a/src/generators/nodes/AwaitBlock.ts b/src/generators/nodes/AwaitBlock.ts
index 8cfa0a49..ba0012ff 100644
--- a/src/generators/nodes/AwaitBlock.ts
+++ b/src/generators/nodes/AwaitBlock.ts
@@ -44,7 +44,7 @@ export default class AwaitBlock extends Node {

            if (arg) {
                child.block.context = arg;
-				child.block.contexts.set(arg, arg); // TODO should be using getUniqueName
+				child.block.contexts.set(arg, child.block.getUniqueName(arg));
                child.block.contextTypes.set(arg, status);
            }

diff --git a/src/generators/nodes/Component.ts b/src/generators/nodes/Component.ts
index 566b1c83..d9ddf0bc 100644
--- a/src/generators/nodes/Component.ts
+++ b/src/generators/nodes/Component.ts
@@ -161,10 +161,16 @@ export default class Component extends Node {
                        const computed = isComputed(binding.value);
                        const tail = binding.value.type === 'MemberExpression' ? getTailSnippet(binding.value) : '';

+						// the list belongs to the state of this block, rather than that of
+						// the component, so we need a reference to it outside `_bind`
+						const listName = block.listNames.get(key);
+						if (!block.variables.has(listName)) {
+							block.addVariable(listName, `state.${listName}`);
+							block.builders.update.addLine(`${listName} = state.${listName};`);
+						}
+
                        setFromChild = deindent`
-							var list = state.${block.listNames.get(key)};
-							var index = ${block.indexNames.get(key)};
-							list[index]${tail} = childState.${binding.name};
+							${listName}[${block.indexNames.get(key)}]${tail} = childState.${binding.name};

                            ${binding.dependencies
                                .map((name: string) => {
diff --git a/src/generators/nodes/EachBlock.ts b/src/generators/nodes/EachBlock.ts
index e75e1722..e292ba52 100644
--- a/src/generators/nodes/EachBlock.ts
+++ b/src/generators/nodes/EachBlock.ts
@@ -12,6 +12,7 @@ export default class EachBlock extends Node {
    expression: Node;

    iterations: string;
+	listName: string;
    index: string;
    context: string;
    key: string;
@@ -34,6 +35,13 @@ export default class EachBlock extends Node {
        const { dependencies } = this.metadata;
        block.addDependencies(dependencies);

+		// the list is declared in the parent block, so its name must be unique there
+		this.listName = block.getUniqueName(
+			(this.expression.type === 'MemberExpression' && !this.expression.computed) ? this.expression.property.name :
+			this.expression.type === 'Identifier' ? this.expression.name :
+			`each_value`
+		);
+
        this.block = block.child({
            comment: createDebuggingComment(this, this.generator),
            name: this.generator.getUniqueName('create_each_block'),
@@ -45,22 +53,19 @@ export default class EachBlock extends Node {
            indexes: new Map(block.indexes),
            changeableIndexes: new Map(block.changeableIndexes),

-			listName: (
-				(this.expression.type === 'MemberExpression' && !this.expression.computed) ? this.expression.property.name :
-				this.expression.type === 'Identifier' ? this.expression.name :
-				`each_value`
-			),
-			indexName: this.index || `${this.context}_index`,
-
+			indexAliases: new Map(block.indexAliases),
            indexNames: new Map(block.indexNames),
-			listNames: new Map(block.listNames)
+			listNames: new Map(block.listNames).set(this.context, this.listName)
        });

+		// the index is declared in the child block
+		const indexName = this.block.getUniqueName(this.index || `${this.context}_index`);
+
        this.block.contextTypes.set(this.context, 'each');
-		this.block.indexNames.set(this.context, this.block.indexName);
-		this.block.listNames.set(this.context, this.block.listName);
+		this.block.indexNames.set(this.context, indexName);
        if (this.index) {
            this.block.indexes.set(this.index, this.context);
+			this.block.indexAliases.set(this.index, indexName);
            this.block.changeableIndexes.set(this.index, this.key)
        }

@@ -75,14 +80,14 @@ export default class EachBlock extends Node {
        }

        this.contextProps = [
-			`${this.block.listName}: ${this.block.listName}`,
-			`${this.context}: ${this.block.listName}[#i]`,
-			`${this.block.indexName}: #i`
+			`${this.listName}: ${this.listName}`,
+			`${this.context}: ${this.listName}[#i]`,
+			`${indexName}: #i`
        ];

        if (this.destructuredContexts) {
            for (let i = 0; i < this.destructuredContexts.length; i += 1) {
-				this.contextProps.push(`${this.destructuredContexts[i]}: ${this.block.listName}[#i][${i}]`);
+				this.contextProps.push(`${this.destructuredContexts[i]}: ${this.listName}[#i][${i}]`);
            }
        }

@@ -117,7 +122,7 @@ export default class EachBlock extends Node {
        const each = this.var;

        const create_each_block = this.block.name;
-		const each_block_value = this.block.listName;
+		const each_block_value = this.listName;
        const iterations = this.iterations;

        const needsAnchor = this.next ? !this.next.isDomNode() : !parentNode || !this.parent.isDomNode();
diff --git a/src/generators/nodes/Fragment.ts b/src/generators/nodes/Fragment.ts
index e4eb5596..6d3b82e7 100644
--- a/src/generators/nodes/Fragment.ts
+++ b/src/generators/nodes/Fragment.ts
@@ -16,6 +16,7 @@ export default class Fragment extends Node {
            indexes: new Map(),
            changeableIndexes: new Map(),

+			indexAliases: new Map(),
            indexNames: new Map(),
            listNames: new Map(),


~~~

**Assistant**

~~~
Keys that share a name with a shared helper, like `children` in the issue, no longer break hydration. The generated code now renames its own variable (e.g. to `children_1`) and leaves the helper alone.

**Cause:** the compiler already renames most generated variables that clash with a helper. It skipped three: the list in `{{#each children as child}}`, the index in `{{#each things as thing, children}}`, and the argument in `{{then children}}` / `{{catch children}}`.

**Fix** (in `src/generators`):
- **Naming:** those three now go through the same unique-name check as everything else. Names from outer blocks, and any new name a helper itself is given, are reserved too, so nested blocks can't clash.
- **Shorthand properties:** `set({ children })` keeps its key when the variable is renamed, becoming `{ children: children_1 }`.
- **Component bindings inside `each`:** these looked the list up by name on the component, which wouldn't survive a rename. They now use the block's own reference to the list.

If nothing clashes, names stay as they were; the existing expected-output tests pass unchanged.

**Tests:**
- I added five `helper-clash-*` samples in `test/hydration/samples`, including the issue's `{{#if children}}` case. All five failed with `children is not a function` before the fix and pass now.
- I also tried every shared helper name as a list, index, context or await argument, with inline and shared helpers, with and without hydration. No helper name fails any more.
- In the existing suite, the three `binding-select` tests still fail, as they did before my change. I left the `custom-elements` tests out of my runs after the fix because they were already timing out here, so those are unchecked.

**Not fixed:** a key named `changed` still stops `each` blocks updating properly, as it did before. It clashes with a parameter of the generated `update` function rather than with a helper, so I left it out of this fix.
~~~

Session completed.
