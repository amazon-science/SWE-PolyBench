# sveltejs__svelte-1227

Local evaluation result: resolved.

Submitted patch SHA-256: `97edfb35274c9c6a5bf0e4b5faf463d89868c6cfa924abd483fa145c606857b0`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -50; grep -rn "canUseInnerHTML\|innerHTML\|needsScopeAttr\|_needsCssAttribute\|stylesheet.id\|_cssRefId" src | grep -v shared; ls test/css/samples test/css
~~~

**Result 1**

~~~
exit code 0, 0.5s
dc4fdcf7 -> v1.57.2
26c5982d Merge pull request #1226 from sveltejs/gh-1224
61319635 use setAttribute for any namespaced element
9037e939 set arbitrary compile options when calling SSR register function
b7637142 allow SVG elements to have scoped CSS - fixes #1224
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.57.2",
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
src/css/Selector.ts:34:				node._needsCssAttribute = true;
src/css/Stylesheet.ts:356:			if (stack.length === 0) node._needsCssAttribute = true;
src/generators/server-side-rendering/visitors/Element.ts:53:			const value = attribute.name === 'class' && node._needsCssAttribute
src/generators/server-side-rendering/visitors/Element.ts:56:					data: ` ${generator.stylesheet.id}`
src/generators/server-side-rendering/visitors/Element.ts:64:	if (node._needsCssAttribute && !node.attributes.find(a => a.type === 'Attribute' && a.name === 'class')) {
src/generators/server-side-rendering/visitors/Element.ts:65:		openingTag += ` class="${generator.stylesheet.id}"`;
src/generators/server-side-rendering/visitors/Element.ts:68:	if (node._needsCssAttribute) {
src/generators/dom/index.ts:147:				style.id = '${generator.stylesheet.id}-style';
src/generators/dom/index.ts:234:				${css && `this.shadowRoot.innerHTML = \`<style>${escape(css, { onlyEscapeAtSymbol: true }).replace(/\\/g, '\\\\')}${options.dev ? `\n/*# sourceMappingURL=${cssMap.toUrl()} */` : ''}</style>\`;`}
src/generators/dom/index.ts:237:			`if (!document.getElementById("${generator.stylesheet.id}-style")) @add_css();`)
src/generators/nodes/Attribute.ts:144:			if (node._needsCssAttribute && name === 'class') {
src/generators/nodes/Attribute.ts:145:				value = `(${value}) + " ${this.generator.stylesheet.id}"`;
src/generators/nodes/Attribute.ts:232:				this.parent._needsCssAttribute &&
src/generators/nodes/Attribute.ts:238:					? `'${this.generator.stylesheet.id}'`
src/generators/nodes/Attribute.ts:239:					: stringify(this.value[0].data.concat(` ${this.generator.stylesheet.id}`))
src/generators/nodes/RawMustacheTag.ts:37:			detach = `${parentNode}.innerHTML = '';`;
src/generators/nodes/RawMustacheTag.ts:38:			insert = content => `${parentNode}.innerHTML = ${content};`;
src/generators/nodes/Element.ts:216:		if (this._needsCssAttribute && !this.generator.customElement) {
src/generators/nodes/Element.ts:220:						? `@setAttribute(${name}, "class", "${this.generator.stylesheet.id}");`
src/generators/nodes/Element.ts:221:						: `${name}.className = "${this.generator.stylesheet.id}";`
src/generators/nodes/Element.ts:233:		// insert static children with textContent or innerHTML
src/generators/nodes/Element.ts:234:		if (!this.namespace && this.canUseInnerHTML && this.children.length > 0) {
src/generators/nodes/Element.ts:241:					`${name}.innerHTML = ${stringify(this.children.map(toHTML).join(''))};`
src/generators/nodes/Element.ts:441:				const value = node._needsCssAttribute && attr.name === 'class'
src/generators/nodes/Element.ts:442:					? attr.value.concat({ type: 'Text', data: ` ${generator.stylesheet.id}` })
src/generators/nodes/Element.ts:448:			if (node._needsCssAttribute && !node.attributes.find(a => a.name === 'class')) {
src/generators/nodes/Element.ts:449:				open += ` class="${generator.stylesheet.id}"`;
test/css:
index.js
samples

test/css/samples:
attribute-selector-only-name
attribute-selector-unquoted
basic
cascade-false
cascade-false-empty-rule
cascade-false-empty-rule-dev
cascade-false-global
cascade-false-global-keyframes
cascade-false-keyframes
cascade-false-keyframes-from-to
cascade-false-pseudo-element
cascade-false-universal-selector
combinator-child
css-vars
descendant-selector-non-top-level-outer
empty-class
keyframes
media-query
media-query-word
omit-scoping-attribute
omit-scoping-attribute-attribute-selector
omit-scoping-attribute-attribute-selector-contains
omit-scoping-attribute-attribute-selector-equals
omit-scoping-attribute-attribute-selector-equals-case-insensitive
omit-scoping-attribute-attribute-selector-equals-dynamic
omit-scoping-attribute-attribute-selector-pipe-equals
omit-scoping-attribute-attribute-selector-prefix
omit-scoping-attribute-attribute-selector-suffix
omit-scoping-attribute-attribute-selector-word-equals
omit-scoping-attribute-class-dynamic
omit-scoping-attribute-class-static
omit-scoping-attribute-descendant
omit-scoping-attribute-descendant-global-inner
omit-scoping-attribute-descendant-global-inner-class
omit-scoping-attribute-descendant-global-inner-multiple
omit-scoping-attribute-descendant-global-outer
omit-scoping-attribute-descendant-global-outer-multiple
omit-scoping-attribute-global
omit-scoping-attribute-id
omit-scoping-attribute-whitespace
omit-scoping-attribute-whitespace-multiple
refs
refs-qualified
supports-query
universal-selector
unknown-at-rule
unused-selector
unused-selector-leading
unused-selector-ternary

~~~

#### 2. bash

~~~
cd /testbed; cat src/generators/nodes/Element.ts; cat test/css/index.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
import deindent from '../../utils/deindent';
import { stringify, escapeHTML } from '../../utils/stringify';
import flattenReference from '../../utils/flattenReference';
import isVoidElementName from '../../utils/isVoidElementName';
import validCalleeObjects from '../../utils/validCalleeObjects';
import reservedNames from '../../utils/reservedNames';
import fixAttributeCasing from '../../utils/fixAttributeCasing';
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

		if (this.name === 'noscript') return;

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
		const renderStatement = getRenderStatement(this.generator, this.namespace,
...[12070 characters omitted]...
e.addLine(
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

	remount(name: string) {
		const slot = this.attributes.find(attribute => attribute.name === 'slot');
		if (slot) {
			return `@appendNode(${this.var}, ${name}._slotted.${this.getStaticAttributeValue('slot')});`;
		}

		return `@appendNode(${this.var}, ${name}._slotted${this.generator.legacy ? `["default"]` : `.default`});`;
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
	},
	{
		eventNames: ['volumechange'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'volume'
	}
];
import assert from 'assert';
import * as fs from 'fs';
import { parse } from 'acorn';
import { addLineNumbers, env, normalizeHtml, svelte } from '../helpers.js';

function tryRequire(file) {
	try {
		const mod = require(file);
		return mod.default || mod;
	} catch (err) {
		if (err.code !== 'MODULE_NOT_FOUND') throw err;
		return null;
	}
}

function normalizeWarning(warning) {
	warning.frame = warning.frame
		.replace(/^\n/, '')
		.replace(/^\t+/gm, '')
		.replace(/\s+$/gm, '');
	delete warning.filename;
	delete warning.toString;
	return warning;
}

function checkCodeIsValid(code) {
	try {
		parse(code);
	} catch (err) {
		console.error(addLineNumbers(code));
		throw new Error(err.message);
	}
}

describe('css', () => {
	fs.readdirSync('test/css/samples').forEach(dir => {
		if (dir[0] === '.') return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);
		const skip = /\.skip/.test(dir);

		if (solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		(solo ? it.only : skip ? it.skip : it)(dir, () => {
			const config = tryRequire(`./samples/${dir}/_config.js`) || {};
			const input = fs
				.readFileSync(`test/css/samples/${dir}/input.html`, 'utf-8')
				.replace(/\s+$/, '');

			const expectedWarnings = (config.warnings || []).map(normalizeWarning);
			const domWarnings = [];
			const ssrWarnings = [];

			const dom = svelte.compile(
				input,
				Object.assign(config, {
					format: 'iife',
					name: 'SvelteComponent',
					onwarn: warning => {
						domWarnings.push(warning);
					}
				})
			);

			const ssr = svelte.compile(
				input,
				Object.assign(config, {
					format: 'iife',
					generate: 'ssr',
					name: 'SvelteComponent',
					onwarn: warning => {
						ssrWarnings.push(warning);
					}
				})
			);

			// check the code is valid
			checkCodeIsValid(dom.code);
			checkCodeIsValid(ssr.code);

			assert.equal(dom.css, ssr.css);

			assert.deepEqual(
				domWarnings.map(normalizeWarning),
				ssrWarnings.map(normalizeWarning)
			);
			assert.deepEqual(domWarnings.map(normalizeWarning), expectedWarnings);

			fs.writeFileSync(`test/css/samples/${dir}/_actual.css`, dom.css);
			const expected = {
				html: read(`test/css/samples/${dir}/expected.html`),
				css: read(`test/css/samples/${dir}/expected.css`)
			};

			assert.equal(dom.css.replace(/svelte(-ref)?-[a-z0-9]+/g, (m, $1) => $1 ? m : 'svelte-xyz'), expected.css);

			// verify that the right elements have scoping selectors
			if (expected.html !== null) {
				const window = env();

				// dom
				try {
					const Component = eval(
						`(function () { ${dom.code}; return SvelteComponent; }())`
					);
					const target = window.document.querySelector('main');

					new Component({ target, data: config.data });
					const html = target.innerHTML;

					fs.writeFileSync(`test/css/samples/${dir}/_actual.html`, html);

					assert.equal(
						normalizeHtml(window, html.replace(/svelte(-ref)?-[a-z0-9]+/g, (m, $1) => $1 ? m : 'svelte-xyz')),
						normalizeHtml(window, expected.html)
					);

					window.document.head.innerHTML = ''; // remove added styles
				} catch (err) {
					console.log(dom.code);
					throw err;
				}

				// ssr
				try {
					const component = eval(
						`(function () { ${ssr.code}; return SvelteComponent; }())`
					);

					assert.equal(
						normalizeHtml(
							window,
							component.render(config.data).html.replace(/svelte(-ref)?-[a-z0-9]+/g, (m, $1) => $1 ? m : 'svelte-xyz')
						),
						normalizeHtml(window, expected.html)
					);
				} catch (err) {
					console.log(ssr.code);
					throw err;
				}
			}
		});
	});
});

function read(file) {
	try {
		return fs.readFileSync(file, 'utf-8');
	} catch (err) {
		return null;
	}
}
~~~

#### 3. bash

~~~
cd /testbed; cat src/css/Selector.ts src/css/Stylesheet.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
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
	'$=': (value: string, flags: string)
...[3489 characters omitted]...
ascade || selector.used) {
				const separator = started ? ',' : '';
				if ((selector.node.start - c) > separator.length) {
					code.overwrite(c, selector.node.start, separator);
				}

				if (!cascade) selector.minify(code);
				c = selector.node.end;

				started = true;
			}
		});

		code.remove(c, this.node.block.start);

		c = this.node.block.start + 1;
		this.declarations.forEach((declaration, i) => {
			const separator = i > 0 ? ';' : '';
			if ((declaration.node.start - c) > separator.length) {
				code.overwrite(c, declaration.node.start, separator);
			}

			declaration.minify(code);

			c = declaration.node.end;
		});

		code.remove(c, this.node.block.end - 1);
	}

	transform(code: MagicString, id: string, keyframes: Map<string, string>, cascade: boolean) {
		if (this.parent && this.parent.node.type === 'Atrule' && this.parent.node.name === 'keyframes') return true;

		const attr = `.${id}`;

		if (cascade) {
			this.selectors.forEach(selector => {
				// TODO disable cascading (without :global(...)) in v2
				const { start, end, children } = selector.node;

				const css = code.original;
				const selectorString = css.slice(start, end);

				const firstToken = children[0];

				let transformed;

				if (firstToken.type === 'TypeSelector') {
					const insert = firstToken.end;
					const head = firstToken.name === '*' ? '' : css.slice(start, insert);
					const tail = css.slice(insert, end);

					transformed = `${head}${attr}${tail},${attr} ${selectorString}`;
				} else {
					transformed = `${attr}${selectorString},${attr} ${selectorString}`;
				}

				code.overwrite(start, end, transformed);
			});
		} else {
			this.selectors.forEach(selector => selector.transform(code, attr));
		}

		this.declarations.forEach(declaration => declaration.transform(code, keyframes));
	}

	validate(validator: Validator) {
		this.selectors.forEach(selector => {
			selector.validate(validator);
		});
	}

	warnOnUnusedSelector(handler: (selector: Selector) => void) {
		this.selectors.forEach(selector => {
			if (!selector.used) handler(selector);
		});
	}
}

class Declaration {
	node: Node;

	constructor(node: Node) {
		this.node = node;
	}

	transform(code: MagicString, keyframes: Map<string, string>) {
		const property = this.node.property && this.node.property.toLowerCase();
		if (property === 'animation' || property === 'animation-name') {
			this.node.value.children.forEach((block: Node) => {
				if (block.type === 'Identifier') {
					const name = block.name;
					if (keyframes.has(name)) {
						code.overwrite(block.start, block.end, keyframes.get(name));
					}
				}
			});
		}
	}

	minify(code: MagicString) {
		if (!this.node.property) return; // @apply, and possibly other weird cases?

		const c = this.node.start + this.node.property.length;
		const first = this.node.value.children  ?
			this.node.value.children[0] :
			this.node.value;

		let start = first.start;
		while (/\s/.test(code.original[start])) start += 1;

		if (start - c > 1) {
			code.overwrite(c, start, ':');
		}
	}
}

class Atrule {
	node: Node;
	children: (Atrule|Rule)[];

	constructor(node: Node) {
		this.node = node;
		this.children = [];
	}

	apply(node: Element, stack: Element[]) {
		if (this.node.name === 'media' || this.node.name === 'supports') {
			this.children.forEach(child => {
				child.apply(node, stack);
			});
		}

		else if (this.node.name === 'keyframes') {
			this.children.forEach((rule: Rule) => {
				rule.selectors.forEach(selector => {
					selector.used = true;
				});
			});
		}
	}

	isUsed(dev: boolean) {
		return true; // TODO
	}

	minify(code: MagicString, cascade: boolean, dev: boolean) {
		if (this.node.name === 'media') {
			const expressionChar = code.original[this.node.expression.start];
			let c = this.node.start + (expressionChar === '(' ? 6 : 7);
			if (this.node.expression.start > c) code.remove(c, this.node.expression.start);

			this.node.expression.children.forEach((query: Node) => {
				// TODO minify queries
				c = query.end;
			});

			code.remove(c, this.node.block.start);
		} else if (this.node.name === 'keyframes') {
			let c = this.node.start + 10;
			if (this.node.expression.start - c > 1) code.overwrite(c, this.node.expression.start, ' ');
			c = this.node.expression.end;
			if (this.node.block.start - c > 0) code.remove(c, this.node.block.start);
		} else if (this.node.name === 'supports') {
			let c = this.node.start + 9;
			if (this.node.expression.start - c > 1) code.overwrite(c, this.node.expression.start, ' ');
			this.node.expression.children.forEach((query: Node) => {
				// TODO minify queries
				c = query.end;
			});
			code.remove(c, this.node.block.start);
		}

		// TODO other atrules

		if (this.node.block) {
			let c = this.node.block.start + 1;

			this.children.forEach(child => {
				if (cascade || child.isUsed(dev)) {
					code.remove(c, child.node.start);
					child.minify(code, cascade, dev);
					c = child.node.end;
				}
			});

			code.remove(c, this.node.block.end - 1);
		}
	}

	transform(code: MagicString, id: string, keyframes: Map<string, string>, cascade: boolean) {
		if (this.node.name === 'keyframes') {
			this.node.expression.children.forEach(({ type, name, start, end }: Node) => {
				if (type === 'Identifier') {
					if (name.startsWith('-global-')) {
						code.remove(start, start + 8);
					} else {
						code.overwrite(start, end, keyframes.get(name));
					}
				}
			});
		}

		this.children.forEach(child => {
			child.transform(code, id, keyframes, cascade);
		})
	}

	validate(validator: Validator) {
		this.children.forEach(child => {
			child.validate(validator);
		});
	}

	warnOnUnusedSelector(handler: (selector: Selector) => void) {
		if (this.node.name !== 'media') return;

		this.children.forEach(child => {
			child.warnOnUnusedSelector(handler);
		});
	}
}

const keys = {};

export default class Stylesheet {
	source: string;
	parsed: Parsed;
	cascade: boolean;
	filename: string;
	dev: boolean;

	hasStyles: boolean;
	id: string;

	children: (Rule|Atrule)[];
	keyframes: Map<string, string>;

	constructor(source: string, parsed: Parsed, filename: string, cascade: boolean, dev: boolean) {
		this.source = source;
		this.parsed = parsed;
		this.cascade = cascade;
		this.filename = filename;
		this.dev = dev;

		this.children = [];
		this.keyframes = new Map();

		if (parsed.css && parsed.css.children.length) {
			this.id = `svelte-${hash(parsed.css.content.styles)}`;

			this.hasStyles = true;

			const stack: (Rule | Atrule)[] = [];
			let currentAtrule: Atrule = null;

			walk(this.parsed.css, {
				enter: (node: Node) => {
					if (node.type === 'Atrule') {
						const last = stack[stack.length - 1];

						const atrule = new Atrule(node);
						stack.push(atrule);

						// this is an awkward special case — @apply (and
						// possibly other future constructs)
						if (last && !(last instanceof Atrule)) return;

						if (currentAtrule) {
							currentAtrule.children.push(atrule);
						} else {
							this.children.push(atrule);
						}

						if (node.name === 'keyframes') {
							node.expression.children.forEach((expression: Node) => {
								if (expression.type === 'Identifier' && !expression.name.startsWith('-global-')) {
									this.keyframes.set(expression.name, `${this.id}-${expression.name}`);
								}
							});
						}

						currentAtrule = atrule;
					}

					if (node.type === 'Rule') {
						const rule = new Rule(node, currentAtrule);
						stack.push(rule);

						if (currentAtrule) {
							currentAtrule.children.push(rule);
						} else {
							this.children.push(rule);
						}
					}
				},

				leave: (node: Node) => {
					if (node.type === 'Rule' || node.type === 'Atrule') stack.pop();
					if (node.type === 'Atrule') currentAtrule = <Atrule>stack[stack.length - 1];
				}
			});
		} else {
			this.hasStyles = false;
		}
	}

	apply(node: Element) {
		if (!this.hasStyles) return;

		const stack: Element[] = [];
		let parent: Node = node;
		while (parent = parent.parent) {
			if (parent.type === 'Element') stack.unshift(<Element>parent);
		}

		if (this.cascade) {
			if (stack.length === 0) node._needsCssAttribute = true;
			return;
		}

		for (let i = 0; i < this.children.length; i += 1) {
			const child = this.children[i];
			child.apply(node, stack);
		}
	}

	render(cssOutputFilename: string, shouldTransformSelectors: boolean) {
		if (!this.hasStyles) {
			return { css: null, cssMap: null };
		}

		const code = new MagicString(this.source);

		walk(this.parsed.css, {
			enter: (node: Node) => {
				code.addSourcemapLocation(node.start);
				code.addSourcemapLocation(node.end);
			}
		});

		if (shouldTransformSelectors) {
			this.children.forEach((child: (Atrule|Rule)) => {
				child.transform(code, this.id, this.keyframes, this.cascade);
			});
		}

		let c = 0;
		this.children.forEach(child => {
			if (this.cascade || child.isUsed(this.dev)) {
				code.remove(c, child.node.start);
				child.minify(code, this.cascade, this.dev);
				c = child.node.end;
			}
		});

		code.remove(c, this.source.length);

		return {
			css: code.toString(),
			cssMap: code.generateMap({
				includeContent: true,
				source: this.filename,
				file: cssOutputFilename
			})
		};
	}

	validate(validator: Validator) {
		this.children.forEach(child => {
			child.validate(validator);
		});
	}

	warnOnUnusedSelectors(onwarn: (warning: Warning) => void) {
		if (this.cascade) return;

		let locator;

		const handler = (selector: Selector) => {
			const pos = selector.node.start;

			if (!locator) locator = getLocator(this.source);
			const { line, column } = locator(pos);

			const frame = getCodeFrame(this.source, line, column);
			const message = `Unused CSS selector`;

			onwarn({
				message,
				frame,
				loc: { line: line + 1, column },
				pos,
				filename: this.filename,
				toString: () => `${message} (${line + 1}:${column})\n${frame}`,
			});
		};

		this.children.forEach(child => {
			child.warnOnUnusedSelector(handler);
		});
	}
}
~~~

#### 4. bash

~~~
cd /testbed; sed -n 185,270p src/generators/nodes/Element.ts; echo -------; sed -n 405,480p src/generators/nodes/Element.ts; echo; echo ------; cat src/generators/server-side-rendering/visitors/Element.ts src/generators/nodes/Attribute.ts | head -230
~~~

**Result 4**

~~~
exit code 0, 0.3s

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
			if (!this.attributes.find(a => a.type === 'Attribute' && a.name === 'class')) {
				block.builders.hydrate.addLine(
					this.namespace
						? `@setAttribute(${name}, "class", "${this.generator.stylesheet.id}");`
						: `${name}.className = "${this.generator.stylesheet.id}";`
				);
			}

			// TODO move this into a class as well?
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
-------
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
				const value = node._needsCssAttribute && attr.name === 'class'
					? attr.value.concat({ type: 'Text', data: ` ${generator.stylesheet.id}` })
					: attr.value;

				open += ` ${fixAttributeCasing(attr.name)}${stringifyAttributeValue(value)}`
			});

			if (node._needsCssAttribute && !node.attributes.find(a => a.name === 'class')) {
				open += ` class="${generator.stylesheet.id}"`;
			}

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

------
import visitComponent from './Component';
import visitSlot from './Slot';
import isVoidElementName from '../../../utils/isVoidElementName';
import visit from '../visit';
import { SsrGenerator } from '../index';
import Element from '../../nodes/Element';
import Block from '../Block';
import { Node } from '../../../interfaces';
import stringifyAttributeValue from './shared/stringifyAttributeValue';
import { escape } from '../../../utils/stringify';

// source: https://gist.github.com/ArjanSchouten/0b8574a6ad7f5065a5e7
const booleanAttributes = new Set('async autocomplete autofocus autoplay border challenge checked compact contenteditable controls default defer disabled formnovalidate frameborder hidden indeterminate ismap loop multiple muted nohref noresize noshade novalidate nowrap open readonly required reversed scoped scrolling seamless selected sortable spellcheck translate'.split(' '));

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
		} else if (attribute.value === true) {
			openingTag += ` ${attribute.name}`;
		} else if (
			booleanAttributes.has(attribute.name) &&
			attribute.value.length === 1 &&
			attribute.value[0].type !== 'Text'
		) {
			// a boolean attribute with one non-Text chunk
			block.contextualise(attribute.value[0].expression);
			openingTag += '${' + attribute.value[0].metadata.snippet + ' ? " ' + attribute.name + '" : "" }';
		} else {
			const value = attribute.name === 'class' && node._needsCssAttribute
				? attribute.value.concat({
					type: 'Text',
					data: ` ${generator.stylesheet.id}`
				})
				: attribute.value;

			openingTag += ` ${attribute.name}="${stringifyAttributeValue(block, value)}"`;
		}
	});

	if (node._needsCssAttribute && !node.attributes.find(a => a.type === 'Attribute' && a.name === 'class')) {
		openingTag += ` class="${generator.stylesheet.id}"`;
	}

	if (node._needsCssAttribute) {
		if (node._cssRefAttribute) {
			openingTag += ` svelte-ref-${node._cssRefAttribute}`;
		}
	}

	openingTag += '>';

	generator.append(openingTag);

	if (node.name === 'textarea' && textareaContents !== undefined) {
		generator.append(textareaContents);
	} else {
		node.children.forEach((child: Node) => {
			visit(generator, block, child);
		});
	}

	if (!isVoidElementName(node.name)) {
		generator.append(`</${node.name}>`);
	}
}
import deindent from '../../utils/deindent';
import { stringify } from '../../utils/stringify';
import fixAttributeCasing from '../../utils/fixAttributeCasing';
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
		const name = fixAttributeCasing(this.name);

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

~~~

#### 5. bash

~~~
cd /testbed; sed -n 230,345p src/css/Selector.ts; sed -n 1,75p src/css/Stylesheet.ts; cat src/css/gatherPossibleValues.ts src/interfaces.ts; cat mocha.opts test/test.js; git log --format='%h %s' --stat -12 -- test/css | head -120; git log --format='%h %s' -S_needsCssAttribute -- src
~~~

**Result 5**

~~~
exit code 0, 0.6s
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

	const blocks = [block];

	selector.children.forEach((child: Node, i: number) => {
		if (child.type === 'WhiteSpace' || child.type === 'Combinator') {
			block = new Block(child);
			blocks.push(block);
		} else {
			block.add(child);
		}
	});

	return blocks;
}
import MagicString from 'magic-string';
import { walk } from 'estree-walker';
import { getLocator } from 'locate-character';
import Selector from './Selector';
import getCodeFrame from '../utils/getCodeFrame';
import hash from '../utils/hash';
import Element from '../generators/nodes/Element';
import { Validator } from '../validate/index';
import { Node, Parsed, Warning } from '../interfaces';

class Rule {
	selectors: Selector[];
	declarations: Declaration[];
	node: Node;
	parent: Atrule;

	constructor(node: Node, parent?: Atrule) {
		this.node = node;
		this.parent = parent;
		this.selectors = node.selector.children.map((node: Node) => new Selector(node));
		this.declarations = node.block.children.map((node: Node) => new Declaration(node));
	}

	apply(node: Element, stack: Element[]) {
		this.selectors.forEach(selector => selector.apply(node, stack)); // TODO move the logic in here?
	}

	isUsed(dev: boolean) {
		if (this.parent && this.parent.node.type === 'Atrule' && this.parent.node.name === 'keyframes') return true;
		if (this.declarations.length === 0) return dev;
		return this.selectors.some(s => s.used);
	}

	minify(code: MagicString, cascade: boolean, dev: boolean) {
		let c = this.node.start;
		let started = false;

		this.selectors.forEach((selector, i) => {
			if (cascade || selector.used) {
				const separator = started ? ',' : '';
				if ((selector.node.start - c) > separator.length) {
					code.overwrite(c, selector.node.start, separator);
				}

				if (!cascade) selector.minify(code);
				c = selector.node.end;

				started = true;
			}
		});

		code.remove(c, this.node.block.start);

		c = this.node.block.start + 1;
		this.declarations.forEach((declaration, i) => {
			const separator = i > 0 ? ';' : '';
			if ((declaration.node.start - c) > separator.length) {
				code.overwrite(c, declaration.node.start, separator);
			}

			declaration.minify(code);

			c = declaration.node.end;
		});

		code.remove(c, this.node.block.end - 1);
	}

	transform(code: MagicString, id: string, keyframes: Map<string, string>, cascade: boolean) {
		if (this.parent && this.parent.node.type === 'Atrule' && this.parent.node.name === 'keyframes') return true;

		const attr = `.${id}`;

		if (cascade) {
			this.selectors.forEach(selector => {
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
}import {SourceMap} from 'magic-string';

export interface Node {
	start: number;
	end: number;
	type: string;
	[propName: string]: any;
}

export interface Parser {
	readonly template: string;
	readonly filename?: string;

	index: number;
	stack: Array<Node>;

	html: Node;
	css: Node;
	js: Node;
	metaTags: {};
}

export interface Parsed {
	hash: number;
	html: Node;
	css: Node;
	js: Node;
}

export interface Warning {
	loc?: { line: number; column: number; pos?: number };
	pos?: number;
	message: string;
	filename?: string;
	frame?: string;
	toString: () => string;
}

export type ModuleFormat = 'es' | 'amd' | 'cjs' | 'iife' | 'umd' | 'eval';

export interface CompileOptions {
	format?: ModuleFormat;
	name?: string;
	filename?: string;
	generate?: string;
	globals?: ((id: string) => string) | object;
	amd?: {
		id?: string;
	};

	outputFilename?: string;
	cssOutputFilename?: string;

	dev?: boolean;
	immutable?: boolean;
	shared?: boolean | string;
	cascade?: boolean;
	hydratable?: boolean;
	legacy?: boolean;
	customElement?: CustomElementOptions | true;
	css?: boolean;
	store?: boolean;

	onerror?: (error: Error) => void;
	onwarn?: (warning: Warning) => void;
}

export interface GenerateOptions {
	name: string;
	format: ModuleFormat;
	banner?: string;
	sharedPath?: string;
	helpers?: { name: string, alias: string }[];
}

export interface Visitor {
	enter: (node: Node) => void;
	leave?: (node: Node) => void;
}

export interface CustomElementOptions {
	tag?: string;
	props?: string[];
}

export interface PreprocessOptions {
	markup?: (options: {content: string, filename: string}) => { code: string, map?: SourceMap | string };
	style?: Preprocessor;
	script?: Preprocessor;
	filename?: string
}

export type Preprocessor = (options: {content: string, attributes: Record<string, string | boolean>, filename?: string}) => { code: string, map?: SourceMap | string };
test/test.jsconst glob = require("glob");

require("./setup");

glob.sync("**/__test__.js", { cwd: "src" }).forEach(function(file) {
	require("../src/" + file);
});

glob.sync("*/index.js", { cwd: "test" }).forEach(function(file) {
	require("./" + file);
});
3f7f237a switch back to using svelte- instead of name-

 test/css/index.js                                                   | 6 +++---
 test/css/samples/attribute-selector-only-name/expected.css          | 2 +-
 test/css/samples/attribute-selector-unquoted/expected.css           | 2 +-
 test/css/samples/basic/expected.css                                 | 2 +-
 test/css/samples/cascade-false-empty-rule-dev/expected.css          | 2 +-
 test/css/samples/cascade-false-global-keyframes/expected.css        | 2 +-
 test/css/samples/cascade-false-keyframes-from-to/expected.css       | 2 +-
 test/css/samples/cascade-false-keyframes/expected.css               | 2 +-
 test/css/samples/cascade-false-pseudo-element/expected.css          | 2 +-
 test/css/samples/cascade-false-universal-selector/expected.css      | 2 +-
 test/css/samples/cascade-false-universal-selector/expected.html     | 2 +-
 test/css/samples/cascade-false/expected.css                         | 2 +-
 test/css/samples/combinator-child/expected.css                      | 2 +-
 test/css/samples/combinator-child/expected.html                     | 2 +-
 test/css/samples/css-vars/expected.css                              | 2 +-
 .../samples/descendant-selector-non-top-level-outer/expected.css    | 2 +-
 .../samples/descendant-selector-non-top-level-outer/expected.html   | 2 +-
 test/css/samples/keyframes/expected.css                             | 2 +-
 test/css/samples/media-query-word/expected.css                      | 2 +-
 test/css/samples/media-query/expected.css                           | 2 +-
 .../omit-scoping-attribute-attribute-selector-contains/expected.css | 2 +-
 .../expected.html                                                   | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 2 +-
 .../omit-scoping-attribute-attribute-selector-equals/expected.css   | 2 +-
 .../omit-scoping-attribute-attribute-selector-equals/expected.html  | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 4 ++--
 .../omit-scoping-attribute-attribute-selector-prefix/expected.css   | 2 +-
 .../omit-scoping-attribute-attribute-selector-prefix/expected.html  | 2 +-
 .../omit-scoping-attribute-attribute-selector-suffix/expected.css   | 2 +-
 .../omit-scoping-attribute-attribute-selector-suffix/expected.html  | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 2 +-
 .../samples/omit-scoping-attribute-attribute-selector/expected.css  | 2 +-
 .../samples/omit-scoping-attribute-attribute-selector/expected.html | 2 +-
 test/css/samples/omit-scoping-attribute-class-dynamic/expected.css  | 2 +-
 test/css/samples/omit-scoping-attribute-class-dynamic/expected.html | 2 +-
 test/css/samples/omit-scoping-attribute-class-static/expected.css   | 2 +-
 test/css/samples/omit-scoping-attribute-class-static/expected.html  | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 2 +-
 .../omit-scoping-attribute-descendant-global-inner/expected.css     | 2 +-
 .../omit-scoping-attribute-descendant-global-inner/expected.html    | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 2 +-
 .../omit-scoping-attribute-descendant-global-outer/expected.css     | 2 +-
 .../omit-scoping-attribute-descendant-global-outer/expected.html    | 2 +-
 test/css/samples/omit-scoping-attribute-id/expected.css             | 2 +-
 test/css/samples/omit-scoping-attribute-id/expected.html            | 2 +-
 .../samples/omit-scoping-attribute-whitespace-multiple/expected.css | 2 +-
 .../omit-scoping-attribute-whitespace-multiple/expected.html        | 2 +-
 test/css/samples/omit-scoping-attribute-whitespace/expected.css     | 2 +-
 test/css/samples/omit-scoping-attribute-whitespace/expected.html    | 2 +-
 test/css/samples/omit-scoping-attribute/expected.css                | 2 +-
 test/css/samples/omit-scoping-attribute/expected.html               | 2 +-
 test/css/samples/refs-qualified/expected.css                        | 2 +-
 test/css/samples/refs-qualified/expected.html                       | 2 +-
 test/css/samples/refs/expected.css                                  | 2 +-
 test/css/samples/refs/expected.html                                 | 4 ++--
 test/css/samples/universal-selector/expected.css                    | 2 +-
 test/css/samples/unknown-at-rule/expected.css                       | 2 +-
 test/css/samples/unused-selector-leading/expected.css               | 2 +-
 test/css/samples/unused-selector-leading/expected.html              | 2 +-
 test/css/samples/unused-selector-ternary/expected.css               | 2 +-
 test/css/samples/unused-selector-ternary/expected.html              | 2 +-
 test/css/samples/unused-selector/expected.css                       | 2 +-
 test/css/samples/unused-selector/expected.html                      | 2 +-
 72 files changed, 76 insertions(+), 76 deletions(-)
428784d5 Merge branch 'gh-1118' into gh-1118-base36
2f01115a merge master -> gh-1118
cbdbff54 process code in @supports queries with cascade: false

 test/css/samples/supports-query/_config.js   | 3 +++
 test/css/samples/supports-query/expected.css | 1 +
 test/css/samples/supports-query/input.html   | 9 +++++++++
 3 files changed, 13 insertions(+)
1ad28e6f use base36 for style classes

 test/css/index.js                                                   | 6 +++---
 test/css/samples/attribute-selector-only-name/expected.css          | 2 +-
 test/css/samples/attribute-selector-unquoted/expected.css           | 2 +-
 test/css/samples/basic/expected.css                                 | 2 +-
 test/css/samples/cascade-false-empty-rule-dev/expected.css          | 2 +-
 test/css/samples/cascade-false-global-keyframes/expected.css        | 2 +-
 test/css/samples/cascade-false-keyframes-from-to/expected.css       | 2 +-
 test/css/samples/cascade-false-keyframes/expected.css               | 2 +-
 test/css/samples/cascade-false-pseudo-element/expected.css          | 2 +-
 test/css/samples/cascade-false-universal-selector/expected.css      | 2 +-
 test/css/samples/cascade-false-universal-selector/expected.html     | 2 +-
 test/css/samples/cascade-false/expected.css                         | 2 +-
 test/css/samples/combinator-child/expected.css                      | 2 +-
 test/css/samples/combinator-child/expected.html                     | 2 +-
 test/css/samples/css-vars/expected.css                              | 2 +-
 .../samples/descendant-selector-non-top-level-outer/expected.css    | 2 +-
 .../samples/descendant-selector-non-top-level-outer/expected.html   | 2 +-
 test/css/samples/keyframes/expected.css                             | 2 +-
 test/css/samples/media-query-word/expected.css                      | 2 +-
 test/css/samples/media-query/expected.css                           | 2 +-
 .../omit-scoping-attribute-attribute-selector-contains/expected.css | 2 +-
 .../expected.html                                                   | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 2 +-
 .../omit-scoping-attribute-attribute-selector-equals/expected.css   | 2 +-
 .../omit-scoping-attribute-attribute-selector-equals/expected.html  | 2 +-
 .../expected.css                                                    | 2 +-
 .../expected.html                                                   | 4 ++--
 .../omit-scoping-attribute-attribute-selector-prefix/expected.css   | 2 +-
 .../omit-scoping-attribute-attribute-selector-prefix/expected.html  | 2 +-
 .../omit-scoping-attribute-attribute-selector-suffix/expected.css   | 2 +-
 .../omit-scoping-attribute-attribute-selector-suffix/expected.html  | 2 +-
 .../expected.css                                                    | 2 +-
cbd1a115 use classes instead of attributes - fixes #1118
a8eaa7e9 refactor
66ae0d9c use textContent and innerHTML where appropriate (#23)
c135d0cf apply encapsulating attributes to correct elements and selector parts (#767)
4639b8d3 move css logic into new Stylesheet class, add CSS sourcemap support
2ec0a850 apply css optimisations to SSR
ab400074 move CSS analysis into preprocess

~~~

#### 6. bash

~~~
cd /testbed; cd test/css/samples; for d in combinator-child omit-scoping-attribute-descendant omit-scoping-attribute-descendant-global-outer omit-scoping-attribute-descendant-global-inner-multiple refs refs-qualified universal-selector omit-scoping-attribute-class-dynamic cascade-false descendant-selector-non-top-level-outer; do for f in $d/*; do echo "== $f"; cat $f; echo; done; done
~~~

**Result 6**

~~~
exit code 0, 1.0s
== combinator-child/_config.js
export default {
	cascade: false
};
== combinator-child/expected.css
.test.svelte-xyz>div.svelte-xyz{color:#0af}
== combinator-child/expected.html
<div class="test svelte-xyz"><div class="svelte-xyz">Testing...</div></div>
== combinator-child/input.html
<div class="test">
	<div>
		Testing...
	</div>
</div>

<style>
	.test > div {
		color: #0af;
	}
</style>

== omit-scoping-attribute-descendant/_config.js
export default {
	cascade: false,

	warnings: [{
		message: 'Unused CSS selector',
		loc: {
			line: 8,
			column: 1
		},
		pos: 74,
		frame: `
			 6:
			 7: <style>
			 8:   div > p {
			      ^
			 9:     color: red;
			10:   }`
	}]
};
== omit-scoping-attribute-descendant/expected.css

== omit-scoping-attribute-descendant/expected.html
<div><section><p>this is not styled</p></section></div>
== omit-scoping-attribute-descendant/input.html
<div>
	<section>
		<p>this is not styled</p>
	</section>
</div>

<style>
	div > p {
		color: red;
	}
</style>
== omit-scoping-attribute-descendant-global-outer/_config.js
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};
== omit-scoping-attribute-descendant-global-outer/expected.css
div>p.svelte-xyz{color:red}
== omit-scoping-attribute-descendant-global-outer/expected.html
<p class="svelte-xyz">this may or may not be styled</p>
== omit-scoping-attribute-descendant-global-outer/input.html
<p>this may or may not be styled</p>

<style>
	:global(div) > p {
		color: red;
	}
</style>
== omit-scoping-attribute-descendant-global-inner-multiple/_config.js
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};
== omit-scoping-attribute-descendant-global-inner-multiple/expected.css
div.svelte-xyz>p>em{color:red}
== omit-scoping-attribute-descendant-global-inner-multiple/expected.html
<div class="svelte-xyz"></div>
== omit-scoping-attribute-descendant-global-inner-multiple/input.html
<div>
	<!-- html injected somehow -->
</div>

<style>
	div > :global(p) > :global(em) {
		color: red;
	}
</style>
== refs/_config.js
export default {
	cascade: false,

	warnings: [{
		message: 'Unused CSS selector',
		loc: {
			column: 1,
			line: 14
		},
		pos: 120,
		frame: `
			12:   }
			13:
			14:   ref:d {
			      ^
			15:     color: blue;
			16:   }`
	}]
};
== refs/expected.css
[svelte-ref-a].svelte-xyz{color:red}[svelte-ref-b].svelte-xyz{color:green}
== refs/expected.html
<div class="svelte-xyz" svelte-ref-a=''></div>
<div class="svelte-xyz" svelte-ref-b=''></div>
<div></div>
== refs/input.html
<div ref:a></div>
<div ref:b></div>
<div ref:c></div>

<style>
	ref:a {
		color: red;
	}

	ref:b {
		color: green;
	}

	ref:d {
		color: blue;
	}
</style>
== refs-qualified/_config.js
export default {
	cascade: false,

	data: {
		active: true
	},

	warnings: [{
		message: 'Unused CSS selector',
		loc: {
			column: 1,
			line: 12
		},
		pos: 174,
		frame: `
			10:   }
			11:
			12:   ref:button.inactive {
			      ^
			13:     color: green;
			14:   }`
	}]
};
== refs-qualified/expected.css
[svelte-ref-button].active.svelte-xyz{color:red}
== refs-qualified/expected.html
<button svelte-ref-button="" class="active svelte-xyz">deactivate</button>
== refs-qualified/input.html
{{#if active}}
	<button ref:button class='active'>deactivate</button>
{{else}}
	<button ref:button>activate</button>
{{/if}}

<style>
	ref:button.active {
		color: red;
	}

	ref:button.inactive {
		color: green;
	}
</style>
== universal-selector/expected.css
.svelte-xyz,.svelte-xyz *{color:red}
== universal-selector/input.html
<div></div>

<style>
	* {
		color: red;
	}
</style>
== omit-scoping-attribute-class-dynamic/_config.js
export default {
	cascade: false
};
== omit-scoping-attribute-class-dynamic/expected.css
.foo.svelte-xyz{color:red}
== omit-scoping-attribute-class-dynamic/expected.html
<p class="whatever svelte-xyz">this is styled</p>
<p class="bar">this is unstyled</p>
== omit-scoping-attribute-class-dynamic/input.html
<p class='{{unknown}}'>this is styled</p>
<p class='bar'>this is unstyled</p>

<style>
	.foo {
		color: red;
	}
</style>

<script>
	export default {
		data () {
			return {
				unknown: 'whatever'
			};
		}
	};
</script>
== cascade-false/_config.js
export default {
	cascade: false
};
== cascade-false/expected.css
div.svelte-xyz{color:red}div.foo.svelte-xyz{color:blue}.foo.svelte-xyz{font-weight:bold}
== cascade-false/input.html
<div>red</div>
<div class='foo'>bold/blue</div>

<style>
	div {
		color: red;
	}

	div.foo {
		color: blue;
	}

	.foo {
		font-weight: bold;
	}
</style>
== descendant-selector-non-top-level-outer/_config.js
export default {
	cascade: false
};
== descendant-selector-non-top-level-outer/expected.css
p.svelte-xyz span.svelte-xyz{color:red}
== descendant-selector-non-top-level-outer/expected.html
<div><p class="svelte-xyz"><span class="svelte-xyz">styled</span></p></div>
== descendant-selector-non-top-level-outer/input.html
<div>
	<p>
		<span>styled</span>
	</p>
</div>

<style>
	p span {
		color: red;
	}
</style>

~~~

**Solver note**

~~~
`toHTML` appends the scoping class as a second value chunk, but `stringifyAttributeValue` only prints the first one, which is the likely cause. I'm writing the tests before changing the source.


~~~

#### 7. bash

~~~
cd /testbed; sed -n 205,232p src/css/Selector.ts; sed -n 220,262p src/generators/nodes/Attribute.ts; grep -n "require\|import" test/helpers.js test/setup.js; cat rollup.config.js | head -30; git status --short --ignored | head; grep -rln "class" test/js/samples/*/input.html test/hydration/samples/*/main.html test/custom-elements/samples/*/*.html
~~~

**Result 7**

~~~
exit code 0, 0.6s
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
				const condition = shouldCache ?
					( dependencies.length ? `(${changedCheck}) && ${updateCachedValue}` : updateCachedValue ) :
					changedCheck;

				block.builders.update.addConditional(
					condition,
					updater
				);
			}
		} else {
			const isScopedClassAttribute = (
				name === 'class' &&
				this.parent._needsCssAttribute &&
				!this.generator.customElement
			);

			const value = isScopedClassAttribute && this.value !== true
				? this.value.length === 0
					? `'${this.generator.stylesheet.id}'`
					: stringify(this.value[0].data.concat(` ${this.generator.stylesheet.id}`))
				: this.value === true
					? 'true'
					: this.value.length === 0
						? `''`
						: stringify(this.value[0].data);

			const statement = (
				isLegacyInputType
					? `@setInputType(${node.var}, ${value});`
					: propertyName
						? `${node.var}.${propertyName} = ${value};`
						: isDataSet
							? `${node.var}.dataset.${camelCaseName} = ${value};`
							: `${method}(${node.var}, "${name}", ${value});`
			);

			block.builders.hydrate.addLine(statement);

			// special case – autofocus. has to be handled in a bit of a weird way
			if (this.value === true && name === 'autofocus') {
				block.autofocus = node.var;
			}
		}
test/helpers.js:1:import { JSDOM } from 'jsdom';
test/helpers.js:2:import assert from 'assert';
test/helpers.js:3:import glob from 'glob';
test/helpers.js:4:import fs from 'fs';
test/helpers.js:5:import path from 'path';
test/helpers.js:6:import chalk from 'chalk';
test/helpers.js:13:	const resolved = require.resolve('../compiler/svelte.js');
test/helpers.js:15:	delete require.cache[resolved];
test/helpers.js:16:	return require(resolved);
test/helpers.js:142:		const resolved = require.resolve(file);
test/helpers.js:143:		delete require.cache[resolved];
test/helpers.js:145:		const config = require(resolved);
test/setup.js:1:const fs = require('fs');
test/setup.js:2:const path = require('path');
test/setup.js:4:require('console-group').install();
test/setup.js:5:require('source-map-support').install();
test/setup.js:9:require.extensions['.js'] = function(module, filename) {
test/setup.js:13:		.replace(/^import (?:\* as )?(\w+) from ['"]([^'"]+)['"];?/gm, 'var $1 = require("$2");')
test/setup.js:14:		.replace(/^import {([^}]+)} from ['"](.+)['"];?/gm, 'var {$1} = require("$2");')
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
 M package.json
 M yarn.lock
!! compiler/
!! node_modules/
!! package-lock.json
!! shared.js
!! src/generators/dom/shared.ts
!! ssr/
!! store.umd.js
test/js/samples/each-block-changed-check/input.html
test/js/samples/legacy-quote-class/input.html
test/hydration/samples/element-attribute-added/main.html
test/hydration/samples/element-attribute-changed/main.html
test/hydration/samples/element-attribute-unchanged/main.html
test/custom-elements/samples/escaped-css/main.html

~~~

#### 8. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class/_config.js",
 "content": "export default {\n\tcascade: false\n};\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/css/samples/static-nested-class/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class/input.html",
 "content": "<div class=\"cl1\">\n\tTest\n\t<div class=\"cl2\">Test 2</div>\n</div>\n\n<style>\n\t.cl1 {\n\t\tcolor: red;\n\t}\n\n\t.cl2 {\n\t\tcolor: blue;\n\t}\n</style>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/css/samples/static-nested-class/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class/expected.css",
 "content": ".cl1.svelte-xyz{color:red}.cl2.svelte-xyz{color:blue}"
}
~~~

**Result 10**

~~~
Created /testbed/test/css/samples/static-nested-class/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class/expected.html",
 "content": "<div class=\"cl1 svelte-xyz\">Test <div class=\"cl2 svelte-xyz\">Test 2</div></div>"
}
~~~

**Result 11**

~~~
Created /testbed/test/css/samples/static-nested-class/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class-deep/_config.js",
 "content": "export default {\n\tcascade: false\n};\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/css/samples/static-nested-class-deep/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class-deep/input.html",
 "content": "<section>\n\t<div class=\"a b\" title=\"x\"><p class=\"unstyled\"><span id=\"i\" class=\"c\">deep</span></p></div>\n\t<em class=\"\">empty</em>\n\t<em>none</em>\n\t<img class=\"d\" alt=\"void\">\n</section>\n\n<style>\n\t.a .c {\n\t\tcolor: red;\n\t}\n\n\tem {\n\t\tcolor: blue;\n\t}\n\n\t.d {\n\t\tcolor: green;\n\t}\n</style>\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/css/samples/static-nested-class-deep/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class-deep/expected.css",
 "content": ".a.svelte-xyz .c.svelte-xyz{color:red}em.svelte-xyz{color:blue}.d.svelte-xyz{color:green}"
}
~~~

**Result 14**

~~~
Created /testbed/test/css/samples/static-nested-class-deep/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class-deep/expected.html",
 "content": "<section><div class=\"a b svelte-xyz\" title=\"x\"><p class=\"unstyled\"><span id=\"i\" class=\"c svelte-xyz\">deep</span></p></div> <em class=\" svelte-xyz\">empty</em> <em class=\"svelte-xyz\">none</em> <img class=\"d svelte-xyz\" alt=\"void\"></section>"
}
~~~

**Result 15**

~~~
Created /testbed/test/css/samples/static-nested-class-deep/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class-cascade/input.html",
 "content": "<div class=\"cl1\">\n\tTest\n\t<div class=\"cl2\">Test 2</div>\n</div>\n\n<style>\n\t.cl2 {\n\t\tcolor: blue;\n\t}\n</style>\n"
}
~~~

**Result 16**

~~~
Created /testbed/test/css/samples/static-nested-class-cascade/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class-cascade/expected.css",
 "content": ".svelte-xyz.cl2,.svelte-xyz .cl2{color:blue}"
}
~~~

**Result 17**

~~~
Created /testbed/test/css/samples/static-nested-class-cascade/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class-cascade/expected.html",
 "content": "<div class=\"cl1 svelte-xyz\">Test <div class=\"cl2\">Test 2</div></div>"
}
~~~

**Result 18**

~~~
Created /testbed/test/css/samples/static-nested-class-cascade/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | tail -5; npx mocha --opts mocha.opts 2>&1 | grep -v \"^var \\|✓\" | grep -A150 \"passing\" | head -120",
 "timeout_s": 900
}
~~~

**Result 19**

~~~
exit code 0, 108.4s
src/shared/index.js → shared.js...
created shared.js in 38ms

store.js → store.umd.js...
created store.umd.js in 168ms
  1674 passing (2m)
  53 pending
  14 failing

  1) css static-nested-class:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '<div class="cl1 svelte-xyz">Test\n<div class="cl2">Test 2</div></div>' == '<div class="cl1 svelte-xyz">Test <div class="cl2 svelte-xyz">Test 2</div></div>'
      + expected - actual

      -<div class="cl1 svelte-xyz">Test
      -<div class="cl2">Test 2</div></div>
      +<div class="cl1 svelte-xyz">Test <div class="cl2 svelte-xyz">Test 2</div></div>

      at Context.<anonymous> (test/css/index.js:116:13)
      at processImmediate (node:internal/timers:466:21)

  2) css static-nested-class-cascade:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '<div class="cl1 svelte-xyz">Test\n<div class="cl2">Test 2</div></div>' == '<div class="cl1 svelte-xyz">Test <div class="cl2">Test 2</div></div>'
      + expected - actual

      -<div class="cl1 svelte-xyz">Test
      -<div class="cl2">Test 2</div></div>
      +<div class="cl1 svelte-xyz">Test <div class="cl2">Test 2</div></div>

      at Context.<anonymous> (test/css/index.js:116:13)
      at processImmediate (node:internal/timers:466:21)

  3) css static-nested-class-deep:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '<section><div class="a b" title="x"><p class="unstyled"><span class="c" id="i">deep</span></p></div><em class=" svelte-xyz">empty</em><em class="svelte-xyz">none</em><img alt="void" class="d"></section>' == '<section><div class="a b svelte-xyz" title="x"><p class="unstyled"><span class="c svelte-xyz" id="i">deep</span></p></div><em class=" svelte-xyz">empty</em><em class="svelte-xyz">none</em><img alt="void" class="d svelte-xyz"></section>'
      + expected - actual

      -<section><div class="a b" title="x"><p class="unstyled"><span class="c" id="i">deep</span></p></div><em class=" svelte-xyz">empty</em><em class="svelte-xyz">none</em><img alt="void" class="d"></section>
      +<section><div class="a b svelte-xyz" title="x"><p class="unstyled"><span class="c svelte-xyz" id="i">deep</span></p></div><em class=" svelte-xyz">empty</em><em class="svelte-xyz">none</em><img alt="void" class="d svelte-xyz"></section>

      at Context.<anonymous> (test/css/index.js:116:13)
      at processImmediate (node:internal/timers:466:21)

  4) custom-elements escaped-css:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  5) custom-elements html:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  6) custom-elements html-slots:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  7) custom-elements nested:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  8) custom-elements new:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  9) custom-elements new-styled:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  10) custom-elements no-missing-prop-warnings:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  11) custom-elements oncreate:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  12) runtime binding-select (shared helpers):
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

  13) runtime binding-select (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  14) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
Cases 1 and 3 fail because the class is missing, which is the bug, while the cascade case only needs a newline fix in my expected file. The custom-elements and binding-select failures predate my changes, so I'm applying the fix next.


~~~

#### 20. edit

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class/expected.html",
 "old": "Test <div",
 "new": "Test\n<div"
}
~~~

**Result 20**

~~~
Edited /testbed/test/css/samples/static-nested-class/expected.html (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/test/css/samples/static-nested-class-cascade/expected.html",
 "old": "Test <div",
 "new": "Test\n<div"
}
~~~

**Result 21**

~~~
Edited /testbed/test/css/samples/static-nested-class-cascade/expected.html (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "\tconst data = value[0].data;\n\treturn `=${JSON.stringify(data)}`;",
 "new": "\t// the value can have several (static) chunks, e.g. if a scoping class was added\n\tconst data = value.map((chunk: Node) => chunk.data).join('');\n\treturn `=${JSON.stringify(data)}`;"
}
~~~

**Result 22**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "\t\t\tnode.attributes.forEach((attr: Node) => {\n\t\t\t\tconst value = node._needsCssAttribute && attr.name === 'class'",
 "new": "\t\t\t// styles inside custom elements are encapsulated by the shadow DOM\n\t\t\tconst needsScopingClass = node._needsCssAttribute && !generator.customElement;\n\n\t\t\tnode.attributes.forEach((attr: Node) => {\n\t\t\t\tconst value = needsScopingClass && attr.name === 'class'"
}
~~~

**Result 23**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "\t\t\tif (node._needsCssAttribute && !node.attributes.find(a => a.name === 'class')) {",
 "new": "\t\t\tif (needsScopingClass && !node.attributes.find(a => a.name === 'class')) {"
}
~~~

**Result 24**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -i \"error\\|created\"; npx mocha --opts mocha.opts 2>&1 | grep -v \"^var \\|✓\" | grep -A150 \"passing\" | grep -E \"passing|failing|pending|^  +[0-9]+\\) \"\ncat > /tmp/ce.js <<'E'\nconst s=require('/testbed/compiler/svelte.js');\nconst src=`<div class=\"a\">x <b class=\"c\">y</b><i>z</i></div><style>.a{color:red}.c{color:red}i{color:red}</style>`;\nfor (const o of [{customElement:true},{}, {hydratable:true},{legacy:true}]) console.log(JSON.stringify(o), s.compile(o.customElement?src+\"<script>export default {tag:'x-y'}</script>\":src,Object.assign({cascade:false},o)).code.split('\\n').filter(l=>/innerHTML|className/.test(l)).join('\\n'));\nE\nnode /tmp/ce.js; git status --short; git diff src",
 "timeout_s": 900
}
~~~

**Result 25**

~~~
exit code 0, 103.5s
created compiler/svelte.js in 6.4s
created ssr/register.js in 61ms
created shared.js in 43ms
created store.umd.js in 193ms
  1677 passing (2m)
  53 pending
  11 failing
  1) custom-elements escaped-css:
  2) custom-elements html:
  3) custom-elements html-slots:
  4) custom-elements nested:
  5) custom-elements new:
  6) custom-elements new-styled:
  7) custom-elements no-missing-prop-warnings:
  8) custom-elements oncreate:
  9) runtime binding-select (shared helpers):
  10) runtime binding-select (shared helpers , hydration):
  11) runtime binding-select (inline helpers):
{"customElement":true} 			div.innerHTML = "x <b class=\"c\">y</b><i>z</i>";
			div.className = "a";
		this.shadowRoot.innerHTML = `<style>.a{color:red}.c{color:red}i{color:red}</style>`;
{} 			div.innerHTML = "x <b class=\"c svelte-rupvg0\">y</b><i class=\"svelte-rupvg0\">z</i>";
			div.className = "a svelte-rupvg0";
{"hydratable":true} 			b.className = "c svelte-rupvg0";
			i.className = "svelte-rupvg0";
			div.className = "a svelte-rupvg0";
{"legacy":true} 			div.innerHTML = "x <b class=\"c svelte-rupvg0\">y</b><i class=\"svelte-rupvg0\">z</i>";
			div.className = "a svelte-rupvg0";
 M package.json
 M src/generators/nodes/Element.ts
 M yarn.lock
?? test/css/samples/static-nested-class-cascade/
?? test/css/samples/static-nested-class-deep/
?? test/css/samples/static-nested-class/
diff --git a/src/generators/nodes/Element.ts b/src/generators/nodes/Element.ts
index 69997e07..9a613596 100644
--- a/src/generators/nodes/Element.ts
+++ b/src/generators/nodes/Element.ts
@@ -437,15 +437,18 @@ export default class Element extends Node {
                open += ` svelte-ref-${node._cssRefAttribute}`;
            }

+			// styles inside custom elements are encapsulated by the shadow DOM
+			const needsScopingClass = node._needsCssAttribute && !generator.customElement;
+
            node.attributes.forEach((attr: Node) => {
-				const value = node._needsCssAttribute && attr.name === 'class'
+				const value = needsScopingClass && attr.name === 'class'
                    ? attr.value.concat({ type: 'Text', data: ` ${generator.stylesheet.id}` })
                    : attr.value;

                open += ` ${fixAttributeCasing(attr.name)}${stringifyAttributeValue(value)}`
            });

-			if (node._needsCssAttribute && !node.attributes.find(a => a.name === 'class')) {
+			if (needsScopingClass && !node.attributes.find(a => a.name === 'class')) {
                open += ` class="${generator.stylesheet.id}"`;
            }

@@ -735,7 +738,8 @@ function stringifyAttributeValue(value: Node | true) {
    if (value === true) return '';
    if (value.length === 0) return `=""`;

-	const data = value[0].data;
+	// the value can have several (static) chunks, e.g. if a scoping class was added
+	const data = value.map((chunk: Node) => chunk.data).join('');
    return `=${JSON.stringify(data)}`;
 }


~~~

**Assistant**

~~~
The bug from the issue is fixed: a static child element that has its own `class` now gets the scoping class too, at any depth. In the issue's example, the inner div now renders as `<div class="cl2 svelte-…">`.

**Cause:** when an element's children are fully static, Svelte creates them with a single `innerHTML` string. That code added `svelte-…` to the class value as a second piece, but only the first piece was ever written out. Adding a `{{tag}}` made the content dynamic, which avoids that code, so the styles worked.

**Fix (`src/generators/nodes/Element.ts`):**
- All pieces of a static attribute value are now written out, not just the first.
- Static children no longer get the scoping class when compiling to a custom element. Their styles aren't rewritten to use it, and the outer static elements already skipped it. Without this, the fix would have started adding a useless class there.

**Tests:** I added three samples under `test/css/samples`:
- `static-nested-class`: the issue's example.
- `static-nested-class-deep`: deeper nesting, several classes, an empty class, no class and a void element.
- `static-nested-class-cascade`: default cascade mode, where nested elements correctly stay without the class.

The first two failed before the fix because of the missing class, and all three pass now. For custom elements I only checked the compiled output, because the browser-based `custom-elements` tests time out here.

After a rebuild, the full suite has 1677 passing and 11 failing. The same 11 failed before my change: 8 `custom-elements` timeouts and 3 `binding-select` failures.
~~~

Session completed.
