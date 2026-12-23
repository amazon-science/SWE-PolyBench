# sveltejs__svelte-1095

Local evaluation result: resolved.

Submitted patch SHA-256: `1ff4ab081bdee90a2d842106ddbf842ab57a53702ae6562c371accdc4eca94fc`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; cat package.json | head -60; ls . src src/* test test/validator; grep -rniE "viewbox|namespace|svg" src --include=*.ts --include=*.js | head -80
~~~

**Result 1**

~~~
exit code 0, 0.3s
9cfa1747 -> v1.51.1
8d04da68 Merge pull request #1086 from sveltejs/gh-1082
f6e6cb69 add test to ensure only <, > and & are escaped
fbb856eb update test
00a0445c update DOM rendering of <script> and <style>
{
  "name": "svelte",
  "version": "1.51.1",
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
    "codecov": "^2.2.0",
    "console-group": "^0.3.2",
    "css-tree": "1.0.0-alpha22",
    "eslint": "^4.3.0",
    "eslint-plugin-html": "^3.0.0",
    "eslint-plugin-import": "^2.2.0",
    "estree-walker": "^0.5.1",
    "glob": "^7.1.1",
    "jsdom": "^11.1.0",
    "locate-character": "^2.0.0",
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
flattenReference.ts
getCodeFrame.ts
getExpressionPrecedence.ts
getName.ts
getObject.ts
getStaticAttributeValue.ts
getTailSnippet.ts
globalWhitelist.ts
isReference.ts
isThisGetCallExpression.ts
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

test/validator:
index.js
samples
src/utils/namespaces.ts:3:export const svg = 'http://www.w3.org/2000/svg';
src/utils/namespaces.ts:5:export const xml = 'http://www.w3.org/XML/1998/namespace';
src/utils/namespaces.ts:8:export const validNamespaces = [
src/utils/namespaces.ts:11:	'svg',
src/utils/namespaces.ts:17:	svg,
src/utils/namespaces.ts:23:const namespaces: Record<string, string> = { html, mathml, svg, xlink, xml, xmlns };
src/utils/namespaces.ts:25:export default namespaces;
src/validate/index.ts:29:	namespace: string;
src/validate/index.ts:51:		this.namespace = null;
src/validate/html/a11y.ts:1:import * as namespaces from '../../utils/namespaces';
src/validate/html/a11y.ts:122:			// anchor-in-svg-is-valid
src/validate/html/validateElement.ts:1:import * as namespaces from '../../utils/namespaces';
src/validate/html/validateElement.ts:6:const svg = /^(?:altGlyph|altGlyphDef|altGlyphItem|animate|animateColor|animateMotion|animateTransform|circle|clipPath|color-profile|cursor|defs|desc|discard|ellipse|feBlend|feColorMatrix|feComponentTransfer|feComposite|feConvolveMatrix|feDiffuseLighting|feDisplacementMap|feDistantLight|feDropShadow|feFlood|feFuncA|feFuncB|feFuncG|feFuncR|feGaussianBlur|feImage|feMerge|feMergeNode|feMorphology|feOffset|fePointLight|feSpecularLighting|feSpotLight|feTile|feTurbulence|filter|font|font-face|font-face-format|font-face-name|font-face-src|font-face-uri|foreignObject|g|glyph|glyphRef|hatch|hatchpath|hkern|image|line|linearGradient|marker|mask|mesh|meshgradient|meshpatch|meshrow|metadata|missing-glyph|mpath|path|pattern|polygon|polyline|radialGradient|rect|set|solidcolor|stop|switch|symbol|text|textPath|tref|tspan|unknown|use|view|vkern)$/;
src/validate/html/validateElement.ts:28:	if (elementStack.length === 0 && validator.namespace !== namespaces.svg && svg.test(node.name)) {
src/validate/html/validateElement.ts:30:			`<${node.name}> is an SVG element – did you forget to add { namespace: 'svg' } ?`,
src/validate/js/index.ts:5:import namespaces from '../../utils/namespaces';
src/validate/js/index.ts:79:			if (props.has('namespace')) {
src/validate/js/index.ts:80:				const ns = props.get('namespace').value.value;
src/validate/js/index.ts:81:				validator.namespace = namespaces[ns] || ns;
src/validate/js/propValidators/index.ts:11:import namespace from './namespace';
src/validate/js/propValidators/index.ts:30:	namespace,
src/validate/js/propValidators/namespace.ts:1:import * as namespaces from '../../../utils/namespaces';
src/validate/js/propValidators/namespace.ts:6:const valid = new Set(namespaces.validNamespaces);
src/validate/js/propValidators/namespace.ts:8:export default function namespace(validator: Validator, prop: Node) {
src/validate/js/propValidators/namespace.ts:13:			`The 'namespace' property must be a string literal representing a valid namespace`,
src/validate/js/propValidators/namespace.ts:19:		const match = fuzzymatch(ns, namespaces.validNamespaces);
src/validate/js/propValidators/namespace.ts:22:				`Invalid namespace '${ns}' (did you mean '${match}'?)`,
src/validate/js/propValidators/namespace.ts:26:			validator.error(`Invalid namespace '${ns}'`, prop.start);
src/shared/dom.js:64:export function createSvgElement(name) {
src/shared/dom.js:65:	return document.createElementNS('http://www.w3.org/2000/svg', name);
src/shared/dom.js:116:export function claimElement (nodes, name, attributes, svg) {
src/shared/dom.js:128:	return svg ? createSvgElement(name) : createElement(name);
src/generators/Generator.ts:10:import namespaces from '../utils/namespaces';
src/generators/Generator.ts:95:	namespace: string;
src/generators/Generator.ts:586:				if (templateProperties.namespace) {
src/generators/Generator.ts:587:					const ns = templateProperties.namespace.value.value;
src/generators/Generator.ts:588:					this.namespace = namespaces[ns] || ns;
src/generators/wrapModule.ts:33:		const namespaceImport = declaration.specifiers.find(
src/generators/wrapModule.ts:34:			(x: Node) => x.type === 'ImportNamespaceSpecifier'
src/generators/wrapModule.ts:42:		const name = defaultImport || namespaceImport
src/generators/wrapModule.ts:43:			? (defaultImport || namespaceImport).local.name
src/generators/dom/index.ts:94:		namespace,
src/generators/dom/shared.ts:16:	"createSvgElement": "function createSvgElement(name) {\n\treturn document.createElementNS('http://www.w3.org/2000/svg', name);\n}",
src/generators/dom/shared.ts:27:	"claimElement": "function claimElement (nodes, name, attributes, svg) {\n\tfor (var i = 0; i < nodes.length; i += 1) {\n\t\tvar node = nodes[i];\n\t\tif (node.nodeName === name) {\n\t\t\tfor (var j = 0; j < node.attributes.length; j += 1) {\n\t\t\t\tvar attribute = node.attributes[j];\n\t\t\t\tif (!attributes[attribute.name]) node.removeAttribute(attribute.name);\n\t\t\t}\n\t\t\treturn nodes.splice(i, 1)[0]; // TODO strip unwanted attributes\n\t\t}\n\t}\n\n\treturn svg ? createSvgElement(name) : createElement(name);\n}",
src/generators/nodes/Attribute.ts:56:		let metadata = node.namespace ? null : attributeLookup[name];
src/generators/nodes/Attribute.ts:74:		// namespaced attributes but I'm not sure that's applicable in
src/generators/nodes/Attribute.ts:83:		const isDataSet = /^data-/.test(name) && !this.generator.legacy && !node.namespace;
src/generators/nodes/Text.ts:28:	return parentElement.namespace || elementsWithoutText.has(parentElement.name);
src/generators/nodes/Element.ts:15:import * as namespaces from '../../utils/namespaces';
src/generators/nodes/Element.ts:33:		this.namespace = this.name === 'svg' ?
src/generators/nodes/Element.ts:34:			namespaces.svg :
src/generators/nodes/Element.ts:35:			parentElement ? parentElement.namespace : this.generator.namespace;
src/generators/nodes/Element.ts:42:					this.namespace = attribute.value[0].data;
src/generators/nodes/Element.ts:178:		const renderStatement = getRenderStatement(this.generator, this.namespace, this.name);
src/generators/nodes/Element.ts:186:					${name} = ${getClaimStatement(generator, this.namespace, parentNodes, this)};
src/generators/nodes/Element.ts:227:		if (!this.namespace && this.canUseInnerHTML && this.children.length > 0) {
src/generators/nodes/Element.ts:671:	namespace: string,
src/generators/nodes/Element.ts:674:	if (namespace === 'http://www.w3.org/2000/svg') {
src/generators/nodes/Element.ts:675:		return `@createSvgElement("${name}")`;
src/generators/nodes/Element.ts:678:	if (namespace) {
src/generators/nodes/Element.ts:679:		return `document.createElementNS("${namespace}", "${name}")`;
src/generators/nodes/Element.ts:687:	namespace: string,
src/generators/nodes/Element.ts:696:	const name = namespace ? node.name : node.name.toUpperCase();
src/generators/nodes/Element.ts:700:		: `{}`}, ${namespace === namespaces.svg ? true : false})`;

~~~

#### 2. bash

~~~
cd /testbed; ls test/validator/samples test/runtime/samples test/js/samples| grep -iE "svg|a11y|attr|case|names"; git status --short | head; grep -rliE "<svg|<:Window|svg" test/*/samples --include=*.html | head -60
~~~

**Result 2**

~~~
exit code 0, 0.3s
dont-use-dataset-in-svg
svg-title
attribute-boolean-indeterminate
attribute-dynamic
attribute-dynamic-multiple
attribute-dynamic-reserved
attribute-dynamic-shorthand
attribute-dynamic-type
attribute-empty
attribute-empty-svg
attribute-namespaced
attribute-partial-number
attribute-prefer-expression
attribute-static
attribute-static-at-symbol
attribute-static-boolean
attribute-static-quotemarks
css-space-in-attribute
ignore-unchanged-attribute
ignore-unchanged-attribute-compound
names-deconflicted
names-deconflicted-nested
svg
svg-attributes
svg-child-component-declared-namespace
svg-child-component-declared-namespace-shorthand
svg-class
svg-each-block-anchor
svg-each-block-namespace
svg-multiple
svg-no-whitespace
svg-xlink
svg-xmlns
a11y-alt-text
a11y-anchor-has-content
a11y-anchor-in-svg-is-valid
a11y-anchor-is-valid
a11y-aria-props
a11y-aria-role
a11y-aria-unsupported-element
a11y-figcaption-right-place
a11y-figcaption-wrong-place
a11y-heading-has-content
a11y-html-has-lang
a11y-iframe-has-title
a11y-no-access-key
a11y-no-autofocus
a11y-no-distracting-elements
a11y-scope
a11y-tabindex-no-positive
component-slot-dynamic-attribute
namespace-invalid
namespace-invalid-unguessable
namespace-non-literal
slot-attribute-invalid
svg-child-component-declared-namespace
svg-child-component-undeclared-namespace
title-no-attributes
 M package.json
 M yarn.lock
test/js/samples/window-binding-scroll/input.html
test/js/samples/svg-title/input.html
test/js/samples/dont-use-dataset-in-svg/input.html
test/parser/samples/error-window-inside-element/input.html
test/parser/samples/error-window-duplicate/input.html
test/parser/samples/error-window-children/input.html
test/parser/samples/error-window-inside-block/input.html
test/runtime/samples/svg-xmlns/main.html
test/runtime/samples/attribute-empty-svg/main.html
test/runtime/samples/svg-xlink/main.html
test/runtime/samples/svg-attributes/main.html
test/runtime/samples/svg-each-block-anchor/main.html
test/runtime/samples/svg/main.html
test/runtime/samples/svg-child-component-declared-namespace/Rect.html
test/runtime/samples/svg-child-component-declared-namespace/main.html
test/runtime/samples/svg-child-component-declared-namespace-shorthand/Rect.html
test/runtime/samples/svg-child-component-declared-namespace-shorthand/main.html
test/runtime/samples/dev-warning-readonly-window-binding/main.html
test/runtime/samples/attribute-namespaced/main.html
test/runtime/samples/svg-no-whitespace/main.html
test/runtime/samples/window-binding-resize/main.html
test/runtime/samples/svg-class/main.html
test/runtime/samples/window-event/main.html
test/runtime/samples/window-bind-scroll-update/main.html
test/runtime/samples/window-event-context/main.html
test/runtime/samples/svg-each-block-namespace/main.html
test/runtime/samples/svg-multiple/main.html
test/validator/samples/window-binding-invalid-width/input.html
test/validator/samples/window-binding-invalid-innerwidth/input.html
test/validator/samples/window-binding-invalid-value/input.html
test/validator/samples/svg-child-component-declared-namespace/input.html
test/validator/samples/a11y-anchor-in-svg-is-valid/input.html
test/validator/samples/window-binding-online/input.html
test/validator/samples/window-binding-invalid/input.html
test/validator/samples/namespace-invalid/input.html
test/validator/samples/window-event-invalid/input.html
test/validator/samples/namespace-non-literal/input.html

~~~

#### 3. bash

~~~
cd /testbed; cat src/generators/nodes/Attribute.ts | head -340; cat src/validate/html/validateElement.ts; git diff | head -40; head -60 CHANGELOG.md
~~~

**Result 3**

~~~
exit code 0, 0.2s
import deindent from '../../utils/deindent';
import { stringify } from '../../utils/stringify';
import getExpressionPrecedence from '../../utils/getExpressionPrecedence';
import { DomGenerator } from '../dom/index';
import Node from './shared/Node';
import Element from './Element';
import Block from '../dom/Block';

export interface StyleProp {
	key: string;
	value: Node[];
}

export default class Attribute {
	type: 'Attribute';
	start: number;
	end: number;

	generator: DomGenerator;
	parent: Element;
	name: string;
	value: true | Node[]
	expression: Node;

	constructor({
		generator,
		name,
		value,
		parent
	}: {
		generator: DomGenerator,
		name: string,
		value: Node[],
		parent: Element
	}) {
		this.type = 'Attribute';
		this.generator = generator;
		this.parent = parent;

		this.name = name;
		this.value = value;
	}

	render(block: Block) {
		const node = this.parent;
		const name = this.name;

		if (name === 'style') {
			const styleProps = optimizeStyle(this.value);
			if (styleProps) {
				this.renderStyle(block, styleProps);
				return;
			}
		}

		let metadata = node.namespace ? null : attributeLookup[name];
		if (metadata && metadata.appliesTo && !~metadata.appliesTo.indexOf(node.name))
			metadata = null;

		const isIndirectlyBoundValue =
			name === 'value' &&
			(node.name === 'option' || // TODO check it's actually bound
				(node.name === 'input' &&
					node.attributes.find(
						(attribute: Attribute) =>
							attribute.type === 'Binding' && /checked|group/.test(attribute.name)
						)));

		const propertyName = isIndirectlyBoundValue
			? '__value'
			: metadata && metadata.propertyName;

		// xlink is a special case... we could maybe extend this to generic
		// namespaced attributes but I'm not sure that's applicable in
		// HTML5?
		const method = name.slice(0, 6) === 'xlink:'
			? '@setXlinkAttribute'
			: '@setAttribute';

		const isDynamic = this.isDynamic();
		const isLegacyInputType = this.generator.legacy && name === 'type' && this.parent.name === 'input';

		const isDataSet = /^data-/.test(name) && !this.generator.legacy && !node.namespace;
		const camelCaseName = isDataSet ? name.replace('data-', '').replace(/(-\w)/g, function (m) {
			return m[1].toUpperCase();
		}) : name;

		if (isDynamic) {
			let value;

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
							}
						})
						.join(' + ');

				shouldCache = true;
			}

			const isSelectValueAttribute =
				name === 'value' && node.name === 'select';

			const last = (shouldCache || isSelectValueAttribute) && block.getUniqueName(
				`${node.var}_${name.replace(/[^a-zA-Z_$]/g, '_')}_value`
			);

			if (shouldCache || isSelectValueAttribute) block.addVariable(last);

			let updater;
			const init = shouldCache ? `${last} = ${value}` : value;

			if (isLegacyInputType) {
				block.builders.hydrate.addLine(
					`@setInputType(${node.var}, ${init});`
				);
				updater = `@setInputType(${node.var}, ${shouldCache ? last : value});`;
			} else if (isSelectValueAttribute) {
				// annoying special case
				const isMultipleSelect = node.getStaticAttributeValue('multiple');
				const i = block.getUniqueName('i');
				const option = block.getUniqueName('option');

				const ifStatement = isMultipleSelect
					? deindent`
						${option}.selected = ~${last}.indexOf(${option}.__value);`
					: deindent`
						if (${option}.__value === ${last}) {
							${option}.selected = true;
							break;
						}`;

				updater = deindent`
					for (var ${i} = 0; ${i} < ${node.var}.options.length; ${i} += 1) {
						var ${option} = ${node.var}.options[${i}];

						${ifStatement}
					}
				`;

				block.builders.hydrate.addBlock(deindent`
					${last} = ${value};
					${updater}
				`);

				block.builders.update.addLine(`${last} = ${value};`);
			} else if (propertyName) {
				block.builders.hydrate.addLine(
					`${node.var}.${propertyName} = ${init};`
				);
				updater = `${node.var}.${propertyName} = ${shouldCache || isSelectValueAttribute ? last : value};`;
			} else if (isDataSet) {
				block.builders.hydrate.addLine(
					`${node.var}.dataset.${camelCaseName} = ${init};`
				);
				updater = `${node.var}.dataset.${camelCaseName} = ${shouldCache || isSelectValueAttribute ? last : value};`;
			} else {
				block.builders.hydrate.addLine(
					`${method}(${node.var}, "${name}", ${init});`
				);
				updater = `${method}(${node.var}, "${name}", ${shouldCache || isSelectValueAttribute ? last : value});`;
			}

			if (allDependencies.size || hasChangeableIndex || isSelectValueAttribute) {
				const d
...[6674 characters omitted]...
nd {{tags}}`,
					child.start
				);
			}
		});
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
			validator.used.events.add(attribute.name);
			validateEventHandler(validator, attribute, refCallees);
		} else if (attribute.type === 'Transition') {
			if (isComponent) {
				validator.error(`Transitions can only be applied to DOM elements, not components`, attribute.start);
			}

			validator.used.transitions.add(attribute.name);

			const bidi = attribute.intro && attribute.outro;

			if (hasTransition) {
				if (bidi)
					validator.error(
						`An element can only have one 'transition' directive`,
						attribute.start
					);
				validator.error(
					`An element cannot have both a 'transition' directive and an '${attribute.intro
						? 'in'
						: 'out'}' directive`,
					attribute.start
				);
			}

			if ((hasIntro && attribute.intro) || (hasOutro && attribute.outro)) {
				if (bidi)
					validator.error(
						`An element cannot have both an '${hasIntro
							? 'in'
							: 'out'}' directive and a 'transition' directive`,
						attribute.start
					);
				validator.error(
					`An element can only have one '${hasIntro ? 'in' : 'out'}' directive`,
					attribute.start
				);
			}

			if (attribute.intro) hasIntro = true;
			if (attribute.outro) hasOutro = true;
			if (bidi) hasTransition = true;

			if (!validator.transitions.has(attribute.name)) {
				validator.error(
					`Missing transition '${attribute.name}'`,
					attribute.start
				);
			}
		} else if (attribute.type === 'Attribute') {
			if (attribute.name === 'value' && node.name === 'textarea') {
				if (node.children.length) {
					validator.error(
						`A <textarea> can have either a value attribute or (equivalently) child content, but not both`,
						attribute.start
					);
				}
			}

			if (attribute.name === 'slot' && !isComponent) {
				checkSlotAttribute(validator, node, attribute, stack);
			}
		}
	});
}

function checkTypeAttribute(validator: Validator, node: Node) {
	const attribute = node.attributes.find(
		(attribute: Node) => attribute.name === 'type'
	);
	if (!attribute) return null;

	if (attribute.value === true) {
		validator.error(`'type' attribute must be specified`, attribute.start);
	}

	if (isDynamic(attribute)) {
		validator.error(
			`'type' attribute cannot be dynamic if input uses two-way binding`,
			attribute.start
		);
	}

	return attribute.value[0].data;
}

function checkSlotAttribute(validator: Validator, node: Node, attribute: Node, stack: Node[]) {
	if (isDynamic(attribute)) {
		validator.error(
			`slot attribute cannot have a dynamic value`,
			attribute.start
		);
	}

	let i = stack.length;
	while (i--) {
		const parent = stack[i];
		if (parent.type === 'Element') {
			// if we're inside a component or a custom element, gravy
			if (parent.name === ':Self' || parent.name === ':Component' || validator.components.has(parent.name)) return;
			if (/-/.test(parent.name)) return;
		}

		if (parent.type === 'IfBlock' || parent.type === 'EachBlock') {
			const message = `Cannot place slotted elements inside an ${parent.type === 'IfBlock' ? 'if' : 'each'}-block`;
			validator.error(message, attribute.start);
		}
	}

	validator.error(`Element with a slot='...' attribute must be a descendant of a component or custom element`, attribute.start);
}

function isDynamic(attribute: Node) {
	return attribute.value.length > 1 || attribute.value[0].type !== 'Text';
}
diff --git a/package.json b/package.json
index a2d4890c..85905c4d 100644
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
diff --git a/yarn.lock b/yarn.lock
index bf6229ba..67fc9ff6 100644
--- a/yarn.lock
+++ b/yarn.lock
@@ -3,3505 +3,3845 @@


 "@types/mocha@^2.2.41":
-  version "2.2.44"
-  resolved "https://registry.yarnpkg.com/@types/mocha/-/mocha-2.2.44.tgz#1d4a798e53f35212fd5ad4d04050620171cd5b5e"
+  "integrity" "sha512-k2tWTQU8G4+iSMvqKi0Q9IIsWAp/n8xzdZS4Q4YVIltApoMA00wFBFdlJnmoaK1/z7B0Cy0yPe6GgXteSmdUNw=="
+  "resolved" "https://registry.npmjs.org/@types/mocha/-/mocha-2.2.44.tgz"
+  "version" "2.2.44"

 "@types/node@*", "@types/node@^8.0.17":
-  version "8.0.53"
-  resolved "https://registry.yarnpkg.com/@types/node/-/node-8.0.53.tgz#396b35af826fa66aad472c8cb7b8d5e277f4e6d8"
+  "integrity" "sha512-54Dm6NwYeiSQmRB1BLXKr5GELi0wFapR1npi8bnZhEcu84d/yQKqnwwXQ56hZ0RUbTG6L5nqDZaN3dgByQXQRQ=="
+  "resolved" "https://registry.npmjs.org/@types/node/-/node-8.0.53.tgz"
+  "version" "8.0.53"

 "@types/node@^7.0.18":
-  version "7.0.48"
-  resolved "https://registry.yarnpkg.com/@types/node/-/node-7.0.48.tgz#24bfdc0aa82e8f6dbd017159c58094a2e06d0abb"
-
-abab@^1.0.3:
-  version "1.0.4"
# Svelte changelog

## 1.51.1

* Only escape <, > and & characters ([#1082](https://github.com/sveltejs/svelte/issues/1082))

## 1.51.0

* Lock `scroll` bindings ([#1071](https://github.com/sveltejs/svelte/issues/1071))
* Escape HTML entities when compiling to static HTML ([#1066](https://github.com/sveltejs/svelte/issues/1066))
* Apply a11y warnings to SVG `<a>` attributes with `xlink:href` ([#1008](https://github.com/sveltejs/svelte/issues/1008))

## 1.50.1

* Prevent main fragment being created twice in custom elements ([#1064](https://github.com/sveltejs/svelte/pull/1064))

## 1.50.0

* Detect unused/misplaced components ([#1039](https://github.com/sveltejs/svelte/issues/1039))
* Warn on unused event definitions/transitions ([#1051](https://github.com/sveltejs/svelte/issues/1051))
* Remove whitespace inside `<:Head>` ([#1026](https://github.com/sveltejs/svelte/issues/1026))
* Optimise `<title>` ([#1027](https://github.com/sveltejs/svelte/issues/1027))
* Add `bind: false` option to disable two-way binding ([#54](https://github.com/sveltejs/svelte/issues/54))

## 1.49.3

* Return `html` from SSR compiler `render().toString()` methods ([#1044](https://github.com/sveltejs/svelte/issues/1044))
* Correctly reinitialise dynamic components ([#1040](https://github.com/sveltejs/svelte/issues/1040))
* Allow `<option>` outside `<select>` ([#1022](https://github.com/sveltejs/svelte/issues/1022))
* Fix data references in await-block event handlers ([#1032](https://github.com/sveltejs/svelte/issues/1032))

## 1.49.2

* Add `store.umd.js` ([#967](https://github.com/sveltejs/svelte/issues/967))
* Warn on use of `this` inside computed properties ([#1033](https://github.com/sveltejs/svelte/pull/1033))

## 1.49.1

* Pass `store` to children in SSR mode ([#1029](https://github.com/sveltejs/svelte/pull/1029))

## 1.49.0

* Support `store` as a component property ([#1028](https://github.com/sveltejs/svelte/pull/1028))

## 1.48.0

* Added `<:Head>` component for injecting contents into document head ([#1013](https://github.com/sveltejs/svelte/issues/1013)))
* SSR `render(...)` method now returns a `{ html, css: { code, map }, head }` object ([#1013](https://github.com/sveltejs/svelte/issues/1013))
* SSR `renderCss(...)` method is deprecated ([#1013](https://github.com/sveltejs/svelte/issues/1013))
* Add a `preload` function to components ([#1015](https://github.com/sveltejs/svelte/issues/1015))
* Expose `this.root` on nested components ([#1023](https://github.com/sveltejs/svelte/pull/1023))

## 1.47.2

* Deconflict computed properties against arguments to `_recompute` ([#1012](https://github.com/sveltejs/svelte/issues/1012))
* Allow `await` blocks in slots ([#1018](https://github.com/sveltejs/svelte/issues/1018))
* Allow components without slots to have whitespace as only child ([#1007](https://github.com/sveltejs/svelte/issues/1007))
* Correctly set `toString` on `CompileError` ([#1016](https://github.com/sveltejs/svelte/pull/1016))

## 1.47.1

~~~

#### 4. bash

~~~
cd /testbed; cat src/generators/nodes/Element.ts; ls src/generators/server-side-rendering src/generators/server-side-rendering/*; cat src/generators/server-side-rendering/visitors/Element.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
import deindent from '../../utils/deindent';
import { stringify, escapeHTML } from '../../utils/stringify';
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

		if (this.generato
...[9721 characters omitted]...
indenting is fixed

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

				const fn = `%transitions-${outro.name}`;

				// TODO hide elements that have outro'd (unless they belong to a still-outroing
				// group) prior to their removal from the DOM
				block.builders.outro.addBlock(deindent`
					${outroName} = @wrapTransition(#component, ${this.var}, ${fn}, ${snippet}, false, null);
					${outroName}.run(false, function() {
						#component.fire("outro.end", { node: ${this.var} });
						if (--#outros === 0) #outrocallback();
					});
				`);
			}
		}
	}

	getStaticAttributeValue(name: string) {
		const attribute = this.attributes.find(
			(attr: Attribute) => attr.type === 'Attribute' && attr.name.toLowerCase() === name
		);

		if (!attribute) return null;

		if (attribute.value === true) return true;
		if (attribute.value.length === 0) return '';

		if (attribute.value.length === 1 && attribute.value[0].type === 'Text') {
			return attribute.value[0].data;
		}

		return null;
	}

	isMediaNode() {
		return this.name === 'audio' || this.name === 'video';
	}
}

function getRenderStatement(
	generator: DomGenerator,
	namespace: string,
	name: string
) {
	if (namespace === 'http://www.w3.org/2000/svg') {
		return `@createSvgElement("${name}")`;
	}

	if (namespace) {
		return `document.createElementNS("${namespace}", "${name}")`;
	}

	return `@createElement("${name}")`;
}

function getClaimStatement(
	generator: DomGenerator,
	namespace: string,
	nodes: string,
	node: Node
) {
	const attributes = node.attributes
		.filter((attr: Node) => attr.type === 'Attribute')
		.map((attr: Node) => `${quoteProp(attr.name, generator.legacy)}: true`)
		.join(', ');

	const name = namespace ? node.name : node.name.toUpperCase();

	return `@claimElement(${nodes}, "${name}", ${attributes
		? `{ ${attributes} }`
		: `{}`}, ${namespace === namespaces.svg ? true : false})`;
}

function quoteProp(name: string, legacy: boolean) {
	const isLegacyPropName = legacy && reservedNames.has(name);

	if (/[^a-zA-Z_$0-9]/.test(name) || isLegacyPropName) return `"${name}"`;
	return name;
}

function stringifyAttributeValue(value: Node | true) {
	if (value === true) return '';
	if (value.length === 0) return `=""`;

	const data = value[0].data;
	return `=${JSON.stringify(data)}`;
}

const events = [
	{
		eventNames: ['input'],
		filter: (node: Element, name: string) =>
			node.name === 'textarea' ||
			node.name === 'input' && !/radio|checkbox/.test(node.getStaticAttributeValue('type'))
	},
	{
		eventNames: ['change'],
		filter: (node: Element, name: string) =>
			node.name === 'select' ||
			node.name === 'input' && /radio|checkbox|range/.test(node.getStaticAttributeValue('type'))
	},

	// media events
	{
		eventNames: ['timeupdate'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			(name === 'currentTime' || name === 'played')
	},
	{
		eventNames: ['durationchange'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'duration'
	},
	{
		eventNames: ['play', 'pause'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'paused'
	},
	{
		eventNames: ['progress'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'buffered'
	},
	{
		eventNames: ['loadedmetadata'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			(name === 'buffered' || name === 'seekable')
	}
];
src/generators/server-side-rendering/Block.ts
src/generators/server-side-rendering/index.ts
src/generators/server-side-rendering/interfaces.ts
src/generators/server-side-rendering/visit.ts

src/generators/server-side-rendering:
Block.ts
index.ts
interfaces.ts
visit.ts
visitors

src/generators/server-side-rendering/visitors:
AwaitBlock.ts
Comment.ts
Component.ts
EachBlock.ts
Element.ts
Head.ts
IfBlock.ts
MustacheTag.ts
RawMustacheTag.ts
Slot.ts
Text.ts
Title.ts
Window.ts
index.ts
shared
import visitComponent from './Component';
import visitSlot from './Slot';
import isVoidElementName from '../../../utils/isVoidElementName';
import visit from '../visit';
import { SsrGenerator } from '../index';
import Element from '../../nodes/Element';
import Block from '../Block';
import { Node } from '../../../interfaces';
import stringifyAttributeValue from './shared/stringifyAttributeValue';

export default function visitElement(
	generator: SsrGenerator,
	block: Block,
	node: Element
) {
	if (node.name === 'slot') {
		visitSlot(generator, block, node);
		return;
	}

	let openingTag = `<${node.name}`;
	let textareaContents; // awkward special case

	const slot = node.getStaticAttributeValue('slot');
	if (slot && node.hasAncestor('Component')) {
		const slot = node.attributes.find((attribute: Node) => attribute.name === 'slot');
		const slotName = slot.value[0].data;
		const appendTarget = generator.appendTargets[generator.appendTargets.length - 1];
		appendTarget.slotStack.push(slotName);
		appendTarget.slots[slotName] = '';
	}

	node.attributes.forEach((attribute: Node) => {
		if (attribute.type !== 'Attribute') return;

		if (attribute.name === 'value' && node.name === 'textarea') {
			textareaContents = stringifyAttributeValue(block, attribute.value);
		} else {
			let str = ` ${attribute.name}`;

			if (attribute.value !== true) {
				str += `="${stringifyAttributeValue(block, attribute.value)}"`;
			}

			openingTag += str;
		}
	});

	if (node._needsCssAttribute) {
		openingTag += ` ${generator.stylesheet.id}`;

		if (node._cssRefAttribute) {
			openingTag += ` svelte-ref-${node._cssRefAttribute}`;
		}
	}

	openingTag += '>';

	generator.append(openingTag);

	if (node.name === 'textarea' && textareaContents !== undefined) {
		generator.append(textareaContents);
	} else if (node.name === 'script' || node.name === 'style') {
		generator.append(node.data);
	} else {
		node.children.forEach((child: Node) => {
			visit(generator, block, child);
		});
	}

	if (!isVoidElementName(node.name)) {
		generator.append(`</${node.name}>`);
	}
}

~~~

#### 5. bash

~~~
cd /testbed; cat test/runtime/index.js; for d in svg-attributes svg svg-xlink attribute-empty-svg svg-child-component-declared-namespace; do tail -n +1 test/runtime/samples/$d/*; done; cat test/server-side-rendering/index.js; tail -n +1 test/js/samples/svg-title/*; ls test/server-side-rendering/samples test/hydration/samples; git log --oneline -- test/js/samples/svg-title test/runtime/samples/svg-attributes; cat test/validator/index.js; sed -n 1,200p src/css/Selector.ts
~~~

**Result 5**

~~~
exit code 0, 0.3s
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
					}
				})
				.then(() => {
					if (config.show) showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, svelte);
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
			name
...[12091 characters omitted]...
is._fragment.m(options.target, options.anchor || null);
	}
}

assign(SvelteComponent.prototype, proto);

export default SvelteComponent;

==> test/js/samples/svg-title/expected.js <==
/* generated by Svelte vX.Y.Z */
import { appendNode, assign, createSvgElement, createText, detachNode, init, insertNode, noop, proto } from "svelte/shared.js";

function create_main_fragment(state, component) {
	var svg, title, text;

	return {
		c: function create() {
			svg = createSvgElement("svg");
			title = createSvgElement("title");
			text = createText("a title");
		},

		m: function mount(target, anchor) {
			insertNode(svg, target, anchor);
			appendNode(title, svg);
			appendNode(text, title);
		},

		p: noop,

		u: function unmount() {
			detachNode(svg);
		},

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

assign(SvelteComponent.prototype, proto);
export default SvelteComponent;
==> test/js/samples/svg-title/input.html <==
<svg>
	<title>a title</title>
</svg>test/hydration/samples:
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

test/server-side-rendering/samples:
attribute-boolean
attribute-dynamic
attribute-static
comment
component
component-binding
component-binding-renamed
component-data-dynamic
component-data-empty
component-data-static
component-refs
component-refs-and-attributes
component-with-different-extension
component-yield
computed
default-data
default-data-override
directives
dynamic-text
dynamic-text-escaped
each-block
empty-elements-closed
entities
head-title
helpers
if-block-false
if-block-true
import-non-component
raw-mustaches
sanitize-name
static-div
static-text
styles
styles-nested
textarea-children
textarea-value
triple
a8f7d57c only optimise <title> inside <:Head>
803d1d27 move test/generator to test/runtime, and have separate input -> output tests for codegen. add test for #433
import * as fs from "fs";
import assert from "assert";
import { svelte, tryToLoadJson } from "../helpers.js";

describe("validate", () => {
	fs.readdirSync("test/validator/samples").forEach(dir => {
		if (dir[0] === ".") return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);
		const skip = /\.skip/.test(dir);

		if (solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(solo ? it.only : skip ? it.skip : it)(dir, () => {
			const filename = `test/validator/samples/${dir}/input.html`;
			const input = fs.readFileSync(filename, "utf-8").replace(/\s+$/, "");

			const expectedWarnings = tryToLoadJson(`test/validator/samples/${dir}/warnings.json`) || [];
			const expectedErrors = tryToLoadJson(`test/validator/samples/${dir}/errors.json`);
			let error;

			try {
				const warnings = [];

				svelte.compile(input, {
					onwarn(warning) {
						warnings.push({
							message: warning.message,
							pos: warning.pos,
							loc: warning.loc
						});
					}
				});

				assert.deepEqual(warnings, expectedWarnings);
			} catch (e) {
				error = e;
			}

			const expected = expectedErrors && expectedErrors[0];

			if (error || expected) {
				if (error && !expected) {
					throw error;
				}

				if (expected && !error) {
					throw new Error(`Expected an error: ${expected.message}`);
				}

				assert.equal(error.message, expected.message);
				assert.deepEqual(error.loc, expected.loc);
				assert.equal(error.pos, expected.pos);
			}
		});
	});

	it("errors if options.name is illegal", () => {
		assert.throws(() => {
			svelte.compile("<div></div>", {
				name: "not.valid"
			});
		}, /options\.name must be a valid identifier/);
	});

	it("warns if options.name is not capitalised", () => {
		const warnings = [];
		svelte.compile("<div></div>", {
			name: "lowercase",
			onwarn(warning) {
				warnings.push({
					message: warning.message,
					pos: warning.pos,
					loc: warning.loc
				});
			}
		});
		assert.deepEqual(warnings, [
			{
				message: "options.name should be capitalised",
				pos: undefined,
				loc: undefined
			}
		]);
	});
});
import MagicString from 'magic-string';
import { gatherPossibleValues, UNKNOWN } from './gatherPossibleValues';
import { Validator } from '../validate/index';
import { Node } from '../interfaces';

export default class Selector {
	node: Node;
	blocks: Block[];
	localBlocks: Block[];
	used: boolean;

	constructor(node: Node) {
		this.node = node;

		this.blocks = groupSelectors(node);

		// take trailing :global(...) selectors out of consideration
		let i = this.blocks.length;
		while (i > 0) {
			if (!this.blocks[i - 1].global) break;
			i -= 1;
		}

		this.localBlocks = this.blocks.slice(0, i);
		this.used = this.blocks[0].global;
	}

	apply(node: Node, stack: Node[]) {
		const toEncapsulate: Node[] = [];
		applySelector(this.localBlocks.slice(), node, stack.slice(), toEncapsulate);

		if (toEncapsulate.length > 0) {
			toEncapsulate.filter((_, i) => i === 0 || i === toEncapsulate.length - 1).forEach(({ node, block }) => {
				node._needsCssAttribute = true;
				block.shouldEncapsulate = true;
			});

			this.used = true;
		}
	}

	minify(code: MagicString) {
		let c: number = null;
		this.blocks.forEach((block, i) => {
			if (i > 0) {
				if (block.start - c > 1) {
					code.overwrite(c, block.start, block.combinator.name || ' ');
				}
			}

			c = block.end;
		});
	}

	transform(code: MagicString, attr: string) {
		function encapsulateBlock(block: Block) {
			let i = block.selectors.length;
			while (i--) {
				const selector = block.selectors[i];
				if (selector.type === 'PseudoElementSelector' || selector.type === 'PseudoClassSelector') continue;

				if (selector.type === 'TypeSelector' && selector.name === '*') {
					code.overwrite(selector.start, selector.end, attr);
				} else {
					code.appendLeft(selector.end, attr);
				}

				break;
			}

			i = block.selectors.length;
			while (i--) {
				const selector = block.selectors[i];

				if (selector.type === 'RefSelector') {
					code.overwrite(selector.start, selector.end, `[svelte-ref-${selector.name}]`, {
						contentOnly: true,
						storeName: false
					});
				}
			}
		}

		this.blocks.forEach((block, i) => {
			if (block.global) {
				const selector = block.selectors[0];
				const first = selector.children[0];
				const last = selector.children[selector.children.length - 1];
				code.remove(selector.start, first.start).remove(last.end, selector.end);
			}

			if (block.shouldEncapsulate) encapsulateBlock(block);
		});
	}

	validate(validator: Validator) {
		this.blocks.forEach((block) => {
			let i = block.selectors.length;
			while (i-- > 1) {
				const selector = block.selectors[i];
				if (selector.type === 'PseudoClassSelector' && selector.name === 'global') {
					validator.error(`:global(...) must be the first element in a compound selector`, selector.start);
				}
			}
		});

		let start = 0;
		let end = this.blocks.length;

		for (; start < end; start += 1) {
			if (!this.blocks[start].global) break;
		}

		for (; end > start; end -= 1) {
			if (!this.blocks[end - 1].global) break;
		}

		for (let i = start; i < end; i += 1) {
			if (this.blocks[i].global) {
				validator.error(`:global(...) can be at the start or end of a selector sequence, but not in the middle`, this.blocks[i].selectors[0].start);
			}
		}
	}
}

function isDescendantSelector(selector: Node) {
	return selector.type === 'WhiteSpace' || selector.type === 'Combinator';
}

function applySelector(blocks: Block[], node: Node, stack: Node[], toEncapsulate: any[]): boolean {
	const block = blocks.pop();
	if (!block) return false;

	if (!node) {
		return blocks.every(block => block.global);
	}

	let i = block.selectors.length;
	let j = stack.length;

	while (i--) {
		const selector = block.selectors[i];

		if (selector.type === 'PseudoClassSelector' && selector.name === 'global') {
			// TODO shouldn't see this here... maybe we should enforce that :global(...)
			// cannot be sandwiched between non-global selectors?
			return false;
		}

		if (selector.type === 'PseudoClassSelector' || selector.type === 'PseudoElementSelector') {
			continue;
		}

		if (selector.type === 'ClassSelector') {
			if (!attributeMatches(node, 'class', selector.name, '~=', false)) return false;
		}

		else if (selector.type === 'IdSelector') {
			if (!attributeMatches(node, 'id', selector.name, '=', false)) return false;
		}

		else if (selector.type === 'AttributeSelector') {
			if (!attributeMatches(node, selector.name.name, selector.value && unquote(selector.value), selector.matcher, selector.flags)) return false;
		}

		else if (selector.type === 'TypeSelector') {
			if (node.name !== selector.name && selector.name !== '*') return false;
		}

		else if (selector.type === 'RefSelector') {
			if (node.attributes.some((attr: Node) => attr.type === 'Ref' && attr.name === selector.name)) {
				node._cssRefAttribute = selector.name;
				toEncapsulate.push({ node, block });
				return true;
			}
			return;
		}

		else {
			// bail. TODO figure out what these could be
			toEncapsulate.push({ node, block });
			return true;
		}
	}

	if (block.combinator) {
		if (block.combinator.type === 'WhiteSpace') {
			while (stack.length) {
				if (applySelector(blocks.slice(), stack.pop(), stack, toEncapsulate)) {
					toEncapsulate.push({ node, block });
					return true;
				}
			}

			return false;
		} else if (block.combinator.name === '>') {
			if (applySelector(blocks, stack.pop(), stack, toEncapsulate)) {
				toEncapsulate.push({ node, block });
				return true;
			}

~~~

#### 6. bash

~~~
cd /testbed; sed -n 200,360p src/generators/nodes/Attribute.ts; echo; echo -----LOOKUP; sed -n 360,640p src/generators/nodes/Attribute.ts | grep -nE "[a-z]+[A-Z][A-Za-z]*'?: \{|^\s+'?[A-Za-z-]+'?: \{|propertyName" | tr '\n' ' '
~~~

**Result 6**

~~~
exit code 0, 0.2s
				block.builders.hydrate.addLine(
					`${method}(${node.var}, "${name}", ${init});`
				);
				updater = `${method}(${node.var}, "${name}", ${shouldCache || isSelectValueAttribute ? last : value});`;
			}

			if (allDependencies.size || hasChangeableIndex || isSelectValueAttribute) {
				const dependencies = Array.from(allDependencies);
				const changedCheck = (
					( block.hasOutroMethod ? `#outroing || ` : '' ) +
					dependencies.map(dependency => `changed.${dependency}`).join(' || ')
				);

				const updateCachedValue = `${last} !== (${last} = ${value})`;

				const condition = shouldCache ?
					( dependencies.length ? `(${changedCheck}) && ${updateCachedValue}` : updateCachedValue ) :
					changedCheck;

				block.builders.update.addConditional(
					condition,
					updater
				);
			}
		} else {
			const value = this.value === true
				? 'true'
				: this.value.length === 0
					? `''`
					: stringify(this.value[0].data);

			const statement = (
				isLegacyInputType ? `@setInputType(${node.var}, ${value});` :
				propertyName ? `${node.var}.${propertyName} = ${value};` :
					isDataSet ? `${node.var}.dataset.${camelCaseName} = ${value};` :
				`${method}(${node.var}, "${name}", ${value});`
			);

			block.builders.hydrate.addLine(statement);

			// special case – autofocus. has to be handled in a bit of a weird way
			if (this.value === true && name === 'autofocus') {
				block.autofocus = node.var;
			}
		}

		if (isIndirectlyBoundValue) {
			const updateValue = `${node.var}.value = ${node.var}.__value;`;

			block.builders.hydrate.addLine(updateValue);
			if (isDynamic) block.builders.update.addLine(updateValue);
		}
	}

	renderStyle(
		block: Block,
		styleProps: StyleProp[]
	) {
		styleProps.forEach((prop: StyleProp) => {
			let value;

			if (isDynamic(prop.value)) {
				const allDependencies = new Set();
				let shouldCache;
				let hasChangeableIndex;

				value =
					((prop.value.length === 1 || prop.value[0].type === 'Text') ? '' : `"" + `) +
					prop.value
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

								return getExpressionPrecedence(chunk.expression) <= 13 ? `( ${snippet} )` : snippet;
							}
						})
						.join(' + ');

				if (allDependencies.size || hasChangeableIndex) {
					const dependencies = Array.from(allDependencies);
					const condition = (
						( block.hasOutroMethod ? `#outroing || ` : '' ) +
						dependencies.map(dependency => `changed.${dependency}`).join(' || ')
					);

					block.builders.update.addConditional(
						condition,
						`@setStyle(${this.parent.var}, "${prop.key}", ${value});`
					);
				}
			} else {
				value = stringify(prop.value[0].data);
			}

			block.builders.hydrate.addLine(
				`@setStyle(${this.parent.var}, "${prop.key}", ${value});`
			);
		});
	}

	isDynamic() {
		if (this.value === true || this.value.length === 0) return false;
		if (this.value.length > 1) return true;
		return this.value[0].type !== 'Text';
	}
}

// source: https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes
const attributeLookup = {
	accept: { appliesTo: ['form', 'input'] },
	'accept-charset': { propertyName: 'acceptCharset', appliesTo: ['form'] },
	accesskey: { propertyName: 'accessKey' },
	action: { appliesTo: ['form'] },
	align: {
		appliesTo: [
			'applet',
			'caption',
			'col',
			'colgroup',
			'hr',
			'iframe',
			'img',
			'table',
			'tbody',
			'td',
			'tfoot',
			'th',
			'thead',
			'tr',
		],
	},
	allowfullscreen: { propertyName: 'allowFullscreen', appliesTo: ['iframe'] },
	alt: { appliesTo: ['applet', 'area', 'img', 'input'] },
	async: { appliesTo: ['script'] },
	autocomplete: { appliesTo: ['form', 'input'] },
	autofocus: { appliesTo: ['button', 'input', 'keygen', 'select', 'textarea'] },
	autoplay: { appliesTo: ['audio', 'video'] },
	autosave: { appliesTo: ['input'] },
	bgcolor: {
		propertyName: 'bgColor',
		appliesTo: [
			'body',
			'col',
			'colgroup',
			'marquee',
			'table',
			'tbody',
			'tfoot',
			'td',
			'th',

-----LOOKUP
5:	border: { appliesTo: ['img', 'object', 'table'] }, 6:	buffered: { appliesTo: ['audio', 'video'] }, 7:	challenge: { appliesTo: ['keygen'] }, 8:	charset: { appliesTo: ['meta', 'script'] }, 9:	checked: { appliesTo: ['command', 'input'] }, 10:	cite: { appliesTo: ['blockquote', 'del', 'ins', 'q'] }, 11:	class: { propertyName: 'className' }, 12:	code: { appliesTo: ['applet'] }, 13:	codebase: { propertyName: 'codeBase', appliesTo: ['applet'] }, 14:	color: { appliesTo: ['basefont', 'font', 'hr'] }, 15:	cols: { appliesTo: ['textarea'] }, 16:	colspan: { propertyName: 'colSpan', appliesTo: ['td', 'th'] }, 17:	content: { appliesTo: ['meta'] }, 18:	contenteditable: { propertyName: 'contentEditable' }, 19:	contextmenu: {}, 20:	controls: { appliesTo: ['audio', 'video'] }, 21:	coords: { appliesTo: ['area'] }, 22:	data: { appliesTo: ['object'] }, 23:	datetime: { propertyName: 'dateTime', appliesTo: ['del', 'ins', 'time'] }, 24:	default: { appliesTo: ['track'] }, 25:	defer: { appliesTo: ['script'] }, 26:	dir: {}, 27:	dirname: { propertyName: 'dirName', appliesTo: ['input', 'textarea'] }, 28:	disabled: { 41:	download: { appliesTo: ['a', 'area'] }, 42:	draggable: {}, 43:	dropzone: {}, 44:	enctype: { appliesTo: ['form'] }, 45:	for: { propertyName: 'htmlFor', appliesTo: ['label', 'output'] }, 46:	form: { 61:	formaction: { appliesTo: ['input', 'button'] }, 62:	headers: { appliesTo: ['td', 'th'] }, 63:	height: { 66:	hidden: {}, 67:	high: { appliesTo: ['meter'] }, 68:	href: { appliesTo: ['a', 'area', 'base', 'link'] }, 69:	hreflang: { appliesTo: ['a', 'area', 'link'] }, 70:	'http-equiv': { propertyName: 'httpEquiv', appliesTo: ['meta'] }, 71:	icon: { appliesTo: ['command'] }, 72:	id: {}, 73:	indeterminate: { appliesTo: ['input'] }, 74:	ismap: { propertyName: 'isMap', appliesTo: ['img'] }, 75:	itemprop: {}, 76:	keytype: { appliesTo: ['keygen'] }, 77:	kind: { appliesTo: ['track'] }, 78:	label: { appliesTo: ['track'] }, 79:	lang: {}, 80:	language: { appliesTo: ['script'] }, 81:	loop: { appliesTo: ['audio', 'bgsound', 'marquee', 'video'] }, 82:	low: { appliesTo: ['meter'] }, 83:	manifest: { appliesTo: ['html'] }, 84:	max: { appliesTo: ['input', 'meter', 'progress'] }, 85:	maxlength: { propertyName: 'maxLength', appliesTo: ['input', 'textarea'] }, 86:	media: { appliesTo: ['a', 'area', 'link', 'source', 'style'] }, 87:	method: { appliesTo: ['form'] }, 88:	min: { appliesTo: ['input', 'meter'] }, 89:	multiple: { appliesTo: ['input', 'select'] }, 90:	muted: { appliesTo: ['audio', 'video'] }, 91:	name: { 108:	novalidate: { propertyName: 'noValidate', appliesTo: ['form'] }, 109:	open: { appliesTo: ['details'] }, 110:	optimum: { appliesTo: ['meter'] }, 111:	pattern: { appliesTo: ['input'] }, 112:	ping: { appliesTo: ['a', 'area'] }, 113:	placeholder: { appliesTo: ['input', 'textarea'] }, 114:	poster: { appliesTo: ['video'] }, 115:	preload: { appliesTo: ['audio', 'video'] }, 116:	radiogroup: { appliesTo: ['command'] }, 117:	readonly: { propertyName: 'readOnly', appliesTo: ['input', 'textarea'] }, 118:	rel: { appliesTo: ['a', 'area', 'link'] }, 119:	required: { appliesTo: ['input', 'select', 'textarea'] }, 120:	reversed: { appliesTo: ['ol'] }, 121:	rows: { appliesTo: ['textarea'] }, 122:	rowspan: { propertyName: 'rowSpan', appliesTo: ['td', 'th'] }, 123:	sandbox: { appliesTo: ['iframe'] }, 124:	scope: { appliesTo: ['th'] }, 125:	scoped: { appliesTo: ['style'] }, 126:	seamless: { appliesTo: ['iframe'] }, 127:	selected: { appliesTo: ['option'] }, 128:	shape: { appliesTo: ['a', 'area'] }, 129:	size: { appliesTo: ['input', 'select'] }, 130:	sizes: { appliesTo: ['link', 'img', 'source'] }, 131:	span: { appliesTo: ['col', 'colgroup'] }, 132:	spellcheck: {}, 133:	src: { 146:	srcdoc: { appliesTo: ['iframe'] }, 147:	srclang: { appliesTo: ['track'] }, 148:	srcset: { appliesTo: ['img'] }, 149:	start: { appliesTo: ['ol'] }, 150:	step: { appliesTo: ['input'] }, 151:	style: { propertyName: 'style.cssText' }, 152:	summary: { appliesTo: ['table'] }, 153:	tabindex: { propertyName: 'tabIndex' }, 154:	target: { appliesTo: ['a', 'area', 'base', 'form'] }, 155:	title: {}, 156:	type: { 169:	usemap: { propertyName: 'useMap', appliesTo: ['img', 'input', 'object'] }, 170:	value: { 183:	width: { 186:	wrap: { appliesTo: ['textarea'] }, 191:	if (!metadata.propertyName) metadata.propertyName = name;
~~~

#### 7. bash

~~~
cd /testbed; sed -n 185,440p src/generators/nodes/Element.ts
~~~

**Result 7**

~~~
exit code 0, 0.2s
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
			block.builders.mount.addBlock(this.initialUpdate);
		}

		if (childState.parentNodes) {
			block.builders.claim.addLine(
				`${childState.parentNodes}.forEach(@detachNode);`
			);
		}

		function toHTML(node: Element | Text) {
			if (node.type === 'Text') return escapeHTML(node.data);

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

			if (node.name === 'script' || node.name === 'style') {
				return `${open}>${node.data}</${node.name}>`;
			}

			return `${open}>${node.children.map(toHTML).join('')}</${node.name}>`;
		}

~~~

#### 8. bash

~~~
cd /testbed; sed -n 690,840p src/generators/Generator.ts; cat src/css/gatherPossibleValues.ts; sed -n 200,290p src/css/Selector.ts; grep -rnE "attribute[s]?\b.*name|attr\.name" src/validate src/css src/generators src/parse --include=*.ts | grep -v "nodes/Attribute.ts" | cut -c1-170
~~~

**Result 8**

~~~
exit code 0, 0.2s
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
				} else if (node.name === ':Window') { // TODO do this in parse?
					node.type = 'Window';
					Object.setPrototypeOf(node, nodes.Window.prototype);
				} else if (node.name === ':Head') { // TODO do this in parse?
					node.type = 'Head';
					Object.setPrototypeOf(node, nodes.Head.prototype);
				} else if (node.type === 'Element' && node.name === 'title' && parentIsHead(parent)) { // TODO do this in parse?
					node.type = 'Title';
					Object.setPrototypeOf(node, nodes.Title.prototype);
				} else if (node.type === 'Element' && node.name === 'slot' && !generator.customElement) {
					node.type = 'Slot';
					Object.setPrototypeOf(node, nodes.Slot.prototype);
				} else if (node.type in nodes) {
					Object.setPrototypeOf(node, nodes[node.type].prototype);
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
import { Node } from '../interfaces';

export const UNKNOWN = {};

export function gatherPossibleValues(node: Node, set: Set<string|{}>) {
	if (node.type === 'Literal') {
		set.add(node.value);
	}

	else if (node.type === 'ConditionalExpression') {
		gatherPossibleValues(node.consequent, set);
		gatherPossibleValues(node.alternate, set);
	}

	else {
		set.add(UNKNOWN);
	}
}			}
			return false;
		}

		// TODO other combinators
		toEncapsulate.push({ node, block });
		return true;
	}

	toEncapsulate.push({ node, block });
	return true;
}

const operators = {
	'=' : (value: string, flags: string) => new RegExp(`^${value}$`, flags),
	'~=': (value: string, flags: string) => new RegExp(`\\b${value}\\b`, flags),
	'|=': (value: string, flags: string) => new RegExp(`^${value}(-.+)?$`, flags),
	'^=': (value: string, flags: string) => new RegExp(`^${value}`, flags),
	'$=': (value: string, flags: string) => new RegExp(`${value}$`, flags),
	'*=': (value: string, flags: string) => new RegExp(value, flags)
};

function attributeMatches(node: Node, name: string, expectedValue: string, operator: string, caseInsensitive: boolean) {
	const attr = node.attributes.find((attr: Node) => attr.name === name);
	if (!attr) return false;
	if (attr.value === true) return operator === null;
	if (attr.value.length > 1) return true;
	if (!expectedValue) return true;

	const pattern = operators[operator](expectedValue, caseInsensitive ? 'i' : '');
	const value = attr.value[0];

	if (!value) return false;
	if (value.type === 'Text') return pattern.test(value.data);

	const possibleValues = new Set();
	gatherPossibleValues(value.expression, possibleValues);
	if (possibleValues.has(UNKNOWN)) return true;

	for (const x of Array.from(possibleValues)) { // TypeScript for-of is slightly unlike JS
		if (pattern.test(x)) return true;
	}

	return false;
}

function isDynamic(value: Node) {
	return value.length > 1 || value[0].type !== 'Text';
}

function unquote(value: Node) {
	if (value.type === 'Identifier') return value.name;
	const str = value.value;
	if (str[0] === str[str.length - 1] && str[0] === "'" || str[0] === '"') {
		return str.slice(1, str.length - 1);
	}
	return str;
}

class Block {
	global: boolean;
	combinator: Node;
	selectors: Node[]
	start: number;
	end: number;
	shouldEncapsulate: boolean;

	constructor(combinator: Node) {
		this.combinator = combinator;
		this.global = false;
		this.selectors = [];

		this.start = null;
		this.end = null;

		this.shouldEncapsulate = false;
	}

	add(selector: Node) {
		if (this.selectors.length === 0) {
			this.start = selector.start;
			this.global = selector.type === 'PseudoClassSelector' && selector.name === 'global';
		}

		this.selectors.push(selector);
		this.end = selector.end;
	}
}

function groupSelectors(selector: Node) {
	let block: Block = new Block(null);
src/validate/html/a11y.ts:30:		const name = attribute.name.toLowerCase();
src/validate/html/a11y.ts:89:		attributeMap.set(attribute.name, attribute);
src/validate/html/a11y.ts:92:	function shouldHaveAttribute(attributes: string[], name = node.name) {
src/validate/html/a11y.ts:93:		if (attributes.length === 0 || !attributes.some((name: string) => attributeMap.has(name))) {
src/validate/html/validateWindow.ts:32:			if (!~validBindings.indexOf(attribute.name)) {
src/validate/html/validateWindow.ts:33:				const match = attribute.name === 'width'
src/validate/html/validateWindow.ts:35:					: attribute.name === 'height'
src/validate/html/validateWindow.ts:37:						: fuzzymatch(attribute.name, validBindings);
src/validate/html/validateWindow.ts:39:				const message = `'${attribute.name}' is not a valid binding on <:Window>`;
src/validate/html/validateElement.ts:36:		const nameAttribute = node.attributes.find((attribute: Node) => attribute.name === 'name');
src/validate/html/validateElement.ts:88:			if (!refs.has(attribute.name)) refs.set(attribute.name, []);
src/validate/html/validateElement.ts:89:			refs.get(attribute.name).push(node);
src/validate/html/validateElement.ts:154:					`'${attribute.name}' is not a valid binding`,
src/validate/html/validateElement.ts:159:			validator.used.events.add(attribute.name);
src/validate/html/validateElement.ts:166:			validator.used.transitions.add(attribute.name);
src/validate/html/validateElement.ts:202:			if (!validator.transitions.has(attribute.name)) {
src/validate/html/validateElement.ts:204:					`Missing transition '${attribute.name}'`,
src/validate/html/validateElement.ts:209:			if (attribute.name === 'value' && node.name === 'textarea') {
src/validate/html/validateElement.ts:218:			if (attribute.name === 'slot' && !isComponent) {
src/validate/html/validateElement.ts:227:		(attribute: Node) => attribute.name === 'type'
src/css/Selector.ts:171:			if (node.attributes.some((attr: Node) => attr.type === 'Ref' && attr.name === selector.name)) {
src/css/Selector.ts:223:	const attr = node.attributes.find((attr: Node) => attr.name === name);
src/generators/Generator.ts:843:					const valueAttribute = node.attributes.find((attribute: Node) => attribute.name === 'value');
src/generators/server-side-rendering/visitors/Slot.ts:11:	const name = node.attributes.find((attribute: Node) => attribute.name);
src/generators/server-side-rendering/visitors/Component.ts:57:			return `${attribute.name}: ${value}`;
src/generators/server-side-rendering/visitors/Element.ts:26:		const slot = node.attributes.find((attribute: Node) => attribute.name === 'slot');
src/generators/server-side-rendering/visitors/Element.ts:36:		if (attribute.name === 'value' && node.name === 'textarea') {
src/generators/server-side-rendering/visitors/Element.ts:39:			let str = ` ${attribute.name}`;
src/generators/dom/shared.ts:27:	"claimElement": "function claimElement (nodes, name, attributes, svg) {\n\tfor (var i = 0; i < nodes.length; i += 1) {\n\t\tvar node = no
src/generators/nodes/Slot.ts:125:			(attr: Node) => attr.name.toLowerCase() === name
src/generators/nodes/Window.ts:66:				const handlerName = block.getUniqueName(`onwindow${attribute.name}`);
src/generators/nodes/Window.ts:76:					window.addEventListener("${attribute.name}", ${handlerName});
src/generators/nodes/Window.ts:80:					window.removeEventListener("${attribute.name}", ${handlerName});
src/generators/nodes/Window.ts:86:				if (readonly.has(attribute.name)) {
src/generators/nodes/Window.ts:87:					generator.readonly.add(attribute.value.name);
src/generators/nodes/Window.ts:90:				bindings[attribute.name] = attribute.value.name;
src/generators/nodes/Window.ts:93:				if (attribute.name === 'online') return;
src/generators/nodes/Window.ts:95:				const associatedEvent = associatedEvents[attribute.name];
src/generators/nodes/Window.ts:99:					`${attribute.value.name}: this.${attribute.name}`
src/generators/nodes/Window.ts:104:					`this._state.${attribute.value.name} = window.${attribute.name};`
src/generators/nodes/Component.ts:109:				.map((attribute: Attribute) => `${attribute.name}: ${attribute.value}`);
src/generators/nodes/Component.ts:120:								.join(' || ')}) ${name}_changes.${attribute.name} = ${attribute.value};
src/generators/nodes/Component.ts:127:						updates.push(`${name}_changes.${attribute.name} = ${attribute.value};`);
src/generators/nodes/Component.ts:423:			name: attribute.name,
src/generators/nodes/Component.ts:431:			name: attribute.name,
src/generators/nodes/Component.ts:443:				name: attribute.name,
src/generators/nodes/Component.ts:455:			name: attribute.name,
src/generators/nodes/Component.ts:485:		name: attribute.name,
src/generators/nodes/Component.ts:591:		const slot = node.attributes.find(attribute => attribute.name === 'slot');
src/generators/nodes/Element.ts:40:				if (attribute.name === 'xmlns') {
src/generators/nodes/Element.ts:55:							attribute.name === 'value'
src/generators/nodes/Element.ts:90:		const valueAttribute = this.attributes.find((attribute: Attribute) => attribute.name === 'value');
src/generators/nodes/Element.ts:118:			const binding = this.attributes.find(node => node.type === 'Binding' && node.name === 'value');
src/generators/nodes/Element.ts:172:		const slot = this.attributes.find((attribute: Node) => attribute.name === 'slot');
src/generators/nodes/Element.ts:253:			const isCustomEvent = generator.events.has(attribute.name);
src/generators/nodes/Element.ts:305:				`${attribute.name.replace(/[^a-zA-Z0-9_$]/g, '_')}_handler`
src/generators/nodes/Element.ts:315:					`${block.alias('component')}.fire("${attribute.name}", event);`}
src/generators/nodes/Element.ts:322:					${handlerName} = %events-${attribute.name}.call(#component, ${name}, function(event) {
src/generators/nodes/Element.ts:344:					`@addListener(${name}, "${attribute.name}", ${handlerName});`
src/generators/nodes/Element.ts:348:					`@removeListener(${name}, "${attribute.name}", ${handlerName});`
src/generators/nodes/Element.ts:355:			const ref = `#component.refs.${attribute.name}`;
src/generators/nodes/Element.ts:430:				open += ` ${attr.name}${stringifyAttributeValue(attr.value)}`
src/generators/nodes/Element.ts:649:			(attr: Attribute) => attr.type === 'Attribute' && attr.name.toLowerCase() === name
src/generators/nodes/Element.ts:693:		.map((attr: Node) => `${quoteProp(attr.name, generator.legacy)}: true`)

~~~

#### 9. bash

~~~
cd /testbed; for d in svg-attributes svg svg-class attribute-empty-svg; do tail -n +1 test/runtime/samples/$d/*; done; cat test/server-side-rendering/index.js; sed -n 1,200p test/hydration/index.js; tail -n +1 test/hydration/samples/element-attribute-unchanged/*; cat mocha.opts; grep -n "htmlEqual" -B30 -A25 test/helpers.js | sed -n 1,110p; grep -rnE "<[a-z]+[^>]* [a-z]*[A-Z][A-Za-z-]*=" test/*/samples --include=*.html | grep -vE "<[A-Z:]" | head -20
~~~

**Result 9**

~~~
exit code 0, 0.3s
==> test/runtime/samples/svg-attributes/_config.js <==
export default {
	html: `
		<svg>
			<g>
				<circle class='red'/>
			</g>
		</svg>
	`,

	test ( assert, component, target ) {
		const circle = target.querySelector( 'circle' );
		assert.equal( circle.getAttribute( 'class' ), 'red' );
		component.destroy();
	}
};

==> test/runtime/samples/svg-attributes/main.html <==
<svg>
	<g>
		<circle class='red'/>
	</g>
</svg>
==> test/runtime/samples/svg/_config.js <==
export default {
	data: {
		x: 0,
		y: 0,
		width: 100,
		height: 100
	},

	html: `<svg><rect x="0" y="0" width="100" height="100"></rect></svg>`,

	test ( assert, component, target ) {
		const svg = target.querySelector( 'svg' );
		const rect = target.querySelector( 'rect' );

		assert.equal( svg.namespaceURI, 'http://www.w3.org/2000/svg' );
		assert.equal( rect.namespaceURI, 'http://www.w3.org/2000/svg' );

		component.set({ width: 150, height: 50 });
		assert.equal( target.innerHTML, `<svg><rect x="0" y="0" width="150" height="50"></rect></svg>` );
	}
};

==> test/runtime/samples/svg/main.html <==
<svg>
	<rect x='{{x}}' y='{{y}}' width='{{width}}' height='{{height}}'/>
</svg>
==> test/runtime/samples/svg-class/_config.js <==
// this looks like another JSDOM quirk — svg.className = 'foo' behaves
// differently from browsers. So this test succeeds even when it should fail
export default {
	html: `<svg class='foo'></svg>`,

	test ( assert, component, target ) {
		const svg = target.querySelector( 'svg' );

		assert.equal( svg.namespaceURI, 'http://www.w3.org/2000/svg' );
		assert.equal( svg.getAttribute( 'class' ), 'foo' );

		component.destroy();
	}
};

==> test/runtime/samples/svg-class/main.html <==
<svg class='foo'></svg>
==> test/runtime/samples/attribute-empty-svg/_config.js <==
export default {
	html: `
		<svg>
			<g class=''></g>
		</svg>
	`
};

==> test/runtime/samples/attribute-empty-svg/main.html <==
<svg>
	<g class=''></g>
</svg>
import assert from "assert";
import * as fs from "fs";
import * as path from "path";
import glob from 'glob';

import {
	showOutput,
	loadConfig,
	setupHtmlEqual,
	tryToLoadJson
} from "../helpers.js";

function tryToReadFile(file) {
	try {
		return fs.readFileSync(file, "utf-8");
	} catch (err) {
		if (err.code !== "ENOENT") throw err;
		return null;
	}
}

describe("ssr", () => {
	before(() => {
		require("../../ssr/register")({
			extensions: ['.svelte', '.html'],
			store: true
		});

		return setupHtmlEqual();
	});

	fs.readdirSync("test/server-side-rendering/samples").forEach(dir => {
		if (dir[0] === ".") return;

		// add .solo to a sample directory name to only run that test, or
		// .show to always show the output. or both
		const solo = /\.solo/.test(dir);
		const show = /\.show/.test(dir);

		if (solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(solo ? it.only : it)(dir, () => {
			dir = path.resolve("test/server-side-rendering/samples", dir);
			try {
				let component;

				const mainHtmlFile = `${dir}/main.html`;
				const mainSvelteFile = `${dir}/main.svelte`;
				if (fs.existsSync(mainHtmlFile)) {
					component = require(mainHtmlFile);
				} else if (fs.existsSync(mainSvelteFile)) {
					component = require(mainSvelteFile);
				}

				const expectedHtml = tryToReadFile(`${dir}/_expected.html`);
				const expectedCss = tryToReadFile(`${dir}/_expected.css`) || "";

				const data = tryToLoadJson(`${dir}/data.json`);

				const rendered = component.render(data);
				const { html, css, head } = rendered;

				// rendered.toString() === rendered.html
				assert.equal(rendered, html);

				fs.writeFileSync(`${dir}/_actual.html`, html);
				if (css.code) fs.writeFileSync(`${dir}/_actual.css`, css.code);

				assert.htmlEqual(html, expectedHtml);
				assert.equal(
					css.code.replace(/^\s+/gm, ""),
					expectedCss.replace(/^\s+/gm, "")
				);

				if (fs.existsSync(`${dir}/_expected-head.html`)) {
					fs.writeFileSync(`${dir}/_actual-head.html`, head);
					assert.htmlEqual(
						head,
						fs.readFileSync(`${dir}/_expected-head.html`, 'utf-8')
					);
				}

				if (show) showOutput(dir, { generate: 'ssr' });
			} catch (err) {
				showOutput(dir, { generate: 'ssr' });
				throw err;
			}
		});
	});

	// duplicate client-side tests, as far as possible
	fs.readdirSync("test/runtime/samples").forEach(dir => {
		if (dir[0] === ".") return;

		const config = loadConfig(`./runtime/samples/${dir}/_config.js`);

		if (config.solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		if (config["skip-ssr"]) return;

		(config.skip ? it.skip : config.solo ? it.only : it)(dir, () => {
			const cwd = path.resolve("test/runtime/samples", dir);

			glob.sync('**/*.html', { cwd: `test/runtime/samples/${dir}` }).forEach(file => {
				const resolved = require.resolve(`../runtime/samples/${dir}/${file}`);
				delete require.cache[resolved];
			});

			require("../../ssr/register")({
				store: !!config.store
			});

			try {
				const component = require(`../runtime/samples/${dir}/main.html`);
				const { html } = component.render(config.data, {
					store: (config.store !== true) && config.store
				});

				if (config.html) {
					assert.htmlEqual(html, config.html);
				}
			} catch (err) {
				showOutput(cwd, { generate: "ssr" });
				throw err;
			}
		});
	});
});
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
==> test/hydration/samples/element-attribute-unchanged/_after.html <==
<div class='foo'></div>
==> test/hydration/samples/element-attribute-unchanged/_before.html <==
<div class='foo'></div>
==> test/hydration/samples/element-attribute-unchanged/_config.js <==
export default {
	snapshot(target) {
		const div = target.querySelector('div');

		return {
			div
		};
	},

	test(assert, target, snapshot) {
		const div = target.querySelector('div');

		assert.equal(div, snapshot.div);
	}
};
==> test/hydration/samples/element-attribute-unchanged/main.html <==
<div class='foo'></div>test/test.js101-
102-	// collapse whitespace
103-	if (node.firstChild && node.firstChild.nodeType === 3) {
104-		node.firstChild.data = node.firstChild.data.replace(/^\s+/, '');
105-		if (!node.firstChild.data) node.removeChild(node.firstChild);
106-	}
107-
108-	if (node.lastChild && node.lastChild.nodeType === 3) {
109-		node.lastChild.data = node.lastChild.data.replace(/\s+$/, '');
110-		if (!node.lastChild.data) node.removeChild(node.lastChild);
111-	}
112-}
113-
114-export function normalizeHtml(window, html) {
115-	try {
116-		const node = window.document.createElement('div');
117-		node.innerHTML = html
118-			.replace(/<!--.*?-->/g, '')
119-			.replace(/>[\s\r\n]+</g, '><')
120-			.trim();
121-		cleanChildren(node, '');
122-		return node.innerHTML.replace(/<\/?noscript\/?>/g, '');
123-	} catch (err) {
124-		throw new Error(`Failed to normalize HTML:\n${html}`);
125-	}
126-}
127-
128-export function setupHtmlEqual() {
129-	const window = env();
130-
131:	assert.htmlEqual = (actual, expected, message) => {
132-		assert.deepEqual(
133-			normalizeHtml(window, actual),
134-			normalizeHtml(window, expected),
135-			message
136-		);
137-	};
138-}
139-
140-export function loadConfig(file) {
141-	try {
142-		const resolved = require.resolve(file);
143-		delete require.cache[resolved];
144-
145-		const config = require(resolved);
146-		return config.default || config;
147-	} catch (err) {
148-		if (err.code === 'MODULE_NOT_FOUND') {
149-			return {};
150-		}
151-
152-		throw err;
153-	}
154-}
155-
156-export function addLineNumbers(code) {
test/validator/samples/a11y-no-access-key/input.html:1:<div accessKey='z'></div>

~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/attribute-casing/main.html",
 "content": "<div CLASS=\"SHOUTY\">YELL</div>\n\n<svg id=\"issue-a\" viewbox=\"-250 -250 500 500\"></svg>\n<svg id=\"issue-b\" width=500 height=500 viewbox=\"-250 -250 500 500\"></svg>\n\n<svg id=\"correct\" viewBox=\"0 0 100 100\">\n\t<text textLength=\"100\">hellooooo</text>\n</svg>\n\n<svg ID=\"upper\" VIEWBOX=\"0 0 100 100\">\n\t<text TEXTLENGTH=\"100\">hellooooo</text>\n</svg>\n\n<svg id=\"dynamic\" viewbox=\"{{x}} 0 100 100\" preserveaspectratio=\"{{par}}\">\n\t<lineargradient gradientunits=\"userSpaceOnUse\"/>\n\t<path STROKE-WIDTH=\"2\" pathlength=\"{{x}}\"/>\n\t<use XLINK:HREF=\"#foo\"/>\n</svg>\n\n<div id=\"nested\"><svg viewbox=\"0 0 10 10\"><text textlength=\"5\">hi</text></svg></div>\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/attribute-casing/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/attribute-casing/_config.js",
 "content": "// attribute names are case-insensitive in HTML, but `setAttribute` is\n// case-sensitive for SVG elements\nexport default {\n\tdata: {\n\t\tx: 1,\n\t\tpar: 'none'\n\t},\n\n\ttest(assert, component, target) {\n\t\tconst names = selector => {\n\t\t\tconst { attributes } = target.querySelector(selector);\n\t\t\treturn Array.from(attributes).map(attribute => attribute.name);\n\t\t};\n\n\t\tassert.deepEqual(names('.SHOUTY'), ['class']);\n\n\t\tassert.deepEqual(names('#issue-a'), ['id', 'viewBox']);\n\t\tassert.deepEqual(names('#issue-b'), ['id', 'width', 'height', 'viewBox']);\n\t\tassert.equal(\n\t\t\ttarget.querySelector('#issue-a').getAttribute('viewBox'),\n\t\t\t'-250 -250 500 500'\n\t\t);\n\n\t\tassert.deepEqual(names('#correct'), ['id', 'viewBox']);\n\t\tassert.deepEqual(names('#correct text'), ['textLength']);\n\n\t\tassert.deepEqual(names('#upper'), ['id', 'viewBox']);\n\t\tassert.deepEqual(names('#upper text'), ['textLength']);\n\n\t\tassert.deepEqual(names('#dynamic'), ['id', 'viewBox', 'preserveAspectRatio']);\n\t\tassert.deepEqual(names('#dynamic lineargradient'), ['gradientUnits']);\n\t\tassert.deepEqual(names('#dynamic path'), ['stroke-width', 'pathLength']);\n\t\tassert.equal(\n\t\t\ttarget.querySelector('#dynamic use').getAttributeNS('http://www.w3.org/1999/xlink', 'href'),\n\t\t\t'#foo'\n\t\t);\n\n\t\tassert.deepEqual(names('#nested svg'), ['viewBox']);\n\t\tassert.deepEqual(names('#nested text'), ['textLength']);\n\n\t\tcomponent.set({ x: 2, par: 'xMidYMid' });\n\n\t\tconst svg = target.querySelector('#dynamic');\n\t\tassert.deepEqual(names('#dynamic'), ['id', 'viewBox', 'preserveAspectRatio']);\n\t\tassert.equal(svg.getAttribute('viewBox'), '2 0 100 100');\n\t\tassert.equal(svg.getAttribute('preserveAspectRatio'), 'xMidYMid');\n\t\tassert.equal(target.querySelector('#dynamic path').getAttribute('pathLength'), '2');\n\t}\n};\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/attribute-casing/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/hydration/samples/element-attribute-casing/main.html",
 "content": "<svg viewbox='0 0 100 100'></svg>\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/hydration/samples/element-attribute-casing/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/hydration/samples/element-attribute-casing/_before.html",
 "content": "<svg viewbox='0 0 100 100'></svg>\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/hydration/samples/element-attribute-casing/_before.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/hydration/samples/element-attribute-casing/_after.html",
 "content": "<svg viewBox='0 0 100 100'></svg>\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/hydration/samples/element-attribute-casing/_after.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/hydration/samples/element-attribute-casing/_config.js",
 "content": "export default {\n\tsnapshot(target) {\n\t\tconst svg = target.querySelector('svg');\n\n\t\treturn {\n\t\t\tsvg,\n\t\t\tviewBox: svg.attributes[0]\n\t\t};\n\t},\n\n\ttest(assert, target, snapshot) {\n\t\tconst svg = target.querySelector('svg');\n\n\t\tassert.equal(svg, snapshot.svg);\n\t\tassert.equal(svg.attributes.length, 1);\n\t\tassert.equal(svg.attributes[0].name, 'viewBox');\n\n\t\t// the existing attribute should be claimed, not removed and re-added\n\t\tassert.ok(svg.attributes[0] === snapshot.viewBox);\n\t}\n};\n"
}
~~~

**Result 15**

~~~
Created /testbed/test/hydration/samples/element-attribute-casing/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; git check-ignore compiler ssr shared.js; (npm run build 2>&1 | tail -5; npx mocha --opts mocha.opts 2>&1 | grep -A60 \"passing\" | head -80)",
 "timeout_s": 600
}
~~~

**Result 16**

~~~
exit code 0, 95.3s
compiler
ssr
shared.js
src/shared/index.js → shared.js...
created shared.js in 41ms

store.js → store.umd.js...
created store.umd.js in 315ms
  1549 passing (1m)
  53 pending
  13 failing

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

  7) hydration element-attribute-casing:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: 'viewbox' == 'viewBox'
      + expected - actual

      -viewbox
      +viewBox

      at Object.test (test/hydration/samples/element-attribute-casing/_config.js:16:10)
      at Context.<anonymous> (test/hydration/index.js:82:13)
      at processImmediate (node:internal/timers:466:21)

  8) runtime attribute-casing (shared helpers):

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'id',
  'viewbox'
]

should loosely deep-equal

[
  'id',
  'viewBox'
]

~~~

**Assistant**

~~~
The new tests fail for the issue's reason. The `custom-elements` timeouts are a separate matter: they were there before I changed any source. Now the fix.
~~~

#### 17. create

~~~
{
 "path": "/testbed/src/utils/fixAttributeCasing.ts",
 "content": "// Attribute names are case-insensitive in HTML source, but `setAttribute` is\n// case-sensitive for elements outside the HTML namespace. These are the names\n// that contain uppercase characters — anything else is lowercase.\n// source: https://html.spec.whatwg.org/multipage/parsing.html#adjust-svg-attributes\n// and https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute\nconst mixedCaseAttributes = [\n\t// SVG\n\t'allowReorder',\n\t'attributeName',\n\t'attributeType',\n\t'autoReverse',\n\t'baseFrequency',\n\t'baseProfile',\n\t'calcMode',\n\t'clipPathUnits',\n\t'contentScriptType',\n\t'contentStyleType',\n\t'diffuseConstant',\n\t'edgeMode',\n\t'externalResourcesRequired',\n\t'filterRes',\n\t'filterUnits',\n\t'glyphRef',\n\t'gradientTransform',\n\t'gradientUnits',\n\t'hatchContentUnits',\n\t'hatchUnits',\n\t'kernelMatrix',\n\t'kernelUnitLength',\n\t'keyPoints',\n\t'keySplines',\n\t'keyTimes',\n\t'lengthAdjust',\n\t'limitingConeAngle',\n\t'markerHeight',\n\t'markerUnits',\n\t'markerWidth',\n\t'maskContentUnits',\n\t'maskUnits',\n\t'numOctaves',\n\t'pathLength',\n\t'patternContentUnits',\n\t'patternTransform',\n\t'patternUnits',\n\t'pointsAtX',\n\t'pointsAtY',\n\t'pointsAtZ',\n\t'preserveAlpha',\n\t'preserveAspectRatio',\n\t'primitiveUnits',\n\t'refX',\n\t'refY',\n\t'repeatCount',\n\t'repeatDur',\n\t'requiredExtensions',\n\t'requiredFeatures',\n\t'specularConstant',\n\t'specularExponent',\n\t'spreadMethod',\n\t'startOffset',\n\t'stdDeviation',\n\t'stitchTiles',\n\t'surfaceScale',\n\t'systemLanguage',\n\t'tableValues',\n\t'targetX',\n\t'targetY',\n\t'textLength',\n\t'viewBox',\n\t'viewTarget',\n\t'xChannelSelector',\n\t'yChannelSelector',\n\t'zoomAndPan',\n\n\t// MathML\n\t'definitionURL'\n];\n\nconst lookup: Map<string, string> = new Map();\nmixedCaseAttributes.forEach(name => {\n\tlookup.set(name.toLowerCase(), name);\n});\n\nexport default function fixAttributeCasing(name: string) {\n\tconst lowercase = name.toLowerCase();\n\treturn lookup.get(lowercase) || lowercase;\n}\n"
}
~~~

**Result 17**

~~~
Created /testbed/src/utils/fixAttributeCasing.ts.
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Attribute.ts",
 "old": "\t\tconst name = this.name;\n\n\t\tif (name === 'style') {",
 "new": "\t\tconst name = fixAttributeCasing(this.name);\n\n\t\tif (name === 'style') {"
}
~~~

**Result 18**

~~~
Edited /testbed/src/generators/nodes/Attribute.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Attribute.ts",
 "old": "import getExpressionPrecedence from '../../utils/getExpressionPrecedence';\n",
 "new": "import fixAttributeCasing from '../../utils/fixAttributeCasing';\nimport getExpressionPrecedence from '../../utils/getExpressionPrecedence';\n"
}
~~~

**Result 19**

~~~
Edited /testbed/src/generators/nodes/Attribute.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "import flattenReference from '../../utils/flattenReference';\n",
 "new": "import fixAttributeCasing from '../../utils/fixAttributeCasing';\nimport flattenReference from '../../utils/flattenReference';\n"
}
~~~

**Result 20**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "` ${attr.name}${stringifyAttributeValue(attr.value)}`",
 "new": "` ${fixAttributeCasing(attr.name)}${stringifyAttributeValue(attr.value)}`"
}
~~~

**Result 21**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "quoteProp(attr.name, generator.legacy)",
 "new": "quoteProp(fixAttributeCasing(attr.name), generator.legacy)"
}
~~~

**Result 22**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/generators/server-side-rendering/visitors/Element.ts",
 "old": "\t\t\tlet str = ` ${attribute.name}`;",
 "new": "\t\t\tlet str = ` ${fixAttributeCasing(attribute.name)}`;"
}
~~~

**Result 23**

~~~
Edited /testbed/src/generators/server-side-rendering/visitors/Element.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/generators/server-side-rendering/visitors/Element.ts",
 "old": "import isVoidElementName from '../../../utils/isVoidElementName';\n",
 "new": "import fixAttributeCasing from '../../../utils/fixAttributeCasing';\nimport isVoidElementName from '../../../utils/isVoidElementName';\n"
}
~~~

**Result 24**

~~~
Edited /testbed/src/generators/server-side-rendering/visitors/Element.ts (1 replacement(s)).
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -iE \"error|warn\"; npx mocha --opts mocha.opts 2>&1 | grep -A200 \"passing\" | cut -c1-200| grep -vE \"^\\s+at \" ; node -e \"\nconst s=require('./compiler/svelte.js');console.log(s.compile('<svg viewbox=\\\"-250 -250 500 500\\\"/>',{generate:'ssr'}).code.match(/<svg.*/)[0])\"; git status --short",
 "timeout_s": 600
}
~~~

**Result 25**

~~~
exit code 0, 108.1s
  1553 passing (1m)
  53 pending
  9 failing

  1) custom-elements escaped-css:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  2) custom-elements html:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  3) custom-elements html-slots:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  4) custom-elements nested:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  5) custom-elements new:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  6) custom-elements new-styled:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.

  7) runtime binding-select (shared helpers):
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

  8) runtime binding-select (shared helpers , hydration):
     Error: skipping test, already failed

  9) runtime binding-select (inline helpers):
     Error: skipping test, already failed



<svg viewBox="-250 -250 500 500"></svg>`;
 M package.json
 M src/generators/nodes/Attribute.ts
 M src/generators/nodes/Element.ts
 M src/generators/server-side-rendering/visitors/Element.ts
 M yarn.lock
?? src/utils/fixAttributeCasing.ts
?? test/hydration/samples/element-attribute-casing/
?? test/runtime/samples/attribute-casing/

~~~

**Assistant**

~~~
Svelte now accepts SVG attribute names in any case, so `<svg viewbox="-250 -250 500 500">` sets a real `viewBox` and behaves like properly cased code. This is the "accept both variants" option from the issue, so there is no compile-time warning.

**Cause:** the generated code calls `setAttribute` with the name exactly as you typed it. That call is case-sensitive for SVG elements, whereas a browser parsing HTML corrects the case itself.

**Fix:** a new helper, `src/utils/fixAttributeCasing.ts`, applies the browser's rule. Names are lowercased, except known mixed-case ones such as `viewBox`, `preserveAspectRatio`, `gradientUnits` and `textLength`, which get their proper form. It is used everywhere the compiler outputs attribute names:
- static and dynamic attributes
- hydration, where a server-rendered `viewBox` is now kept rather than removed and re-added
- static markup inserted through `innerHTML`
- server-side rendering

Because the rule is general, `CLASS=` or `ID=` on an SVG element now works too. Component props keep their case. An unknown mixed-case attribute on an SVG or other namespaced element is now lowercased, as it would be in parsed HTML.

**Tests:** I added two samples, `test/runtime/samples/attribute-casing` and `test/hydration/samples/element-attribute-casing`. They include both snippets from the issue. They failed before the fix and pass now.

Nine tests in the full suite still fail, and the failure count from before the fix shows the same nine:
- six `custom-elements` tests time out in this container
- three `binding-select` failures come from one comparison of option lists, unrelated to attribute names
~~~

Session completed.
