# sveltejs__svelte-1310

Local evaluation result: resolved.

Submitted patch SHA-256: `04d48dffc17e369f3f2269b372d87fcce42fe78ee1d8b878b51cc681d6a6dcd9`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; cat package.json | head -50; cat src/css/Selector.ts; ls test/css test/css/samples; cat test/css/index.js; grep -rn "Spread" src --include=*.ts | head -40
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -15 -- src/css/Selector.ts test/css/samples; cat src/css/Stylesheet.ts; grep -rn "addClass\|_needsCssAttribute\|cssModified\|stylesheet.id" src --include=*.ts; ls test/runtime/samples | grep -i spread
~~~

**Result 1**

~~~
exit code 0, 1.7s
b4ade9d4 remove duplicated code (#1301
4661fbbb -> v1.60.1
6266d6fb Merge pull request #1308 from sveltejs/gh-1307
ee7f6769 spread on dynamic component - fixes #1307
db21e80a Merge pull request #1302 from sveltejs/gh-1301
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.60.1",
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
import MagicString from 'magic-string';
import Stylesheet from './Stylesheet';
import { gatherPossibleValues, UNKNOWN } from './gatherPossibleValues';
import { Validator } from '../validate/index';
import { Node } from '../interfaces';

export default class Selector {
	node: Node;
	stylesheet: Stylesheet;
	blocks: Block[];
	localBlocks: Block[];
	used: boolean;

	constructor(node: Node, stylesheet: Stylesheet) {
		this.node = node;
		this.stylesheet = stylesheet;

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
				this.stylesheet.nodesWithCssClass.add(node);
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
					validator.error(`:global(...) must be the first element in a compound selector`, selector);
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
				validator.error(`:global(...) can be at the start or end of a selector sequence, but not in the middle`, this.blocks[i].selectors[0]);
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

		else if (se
...[2232 characters omitted]...
e) return true;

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
cascade-false-nested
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

			assert.equal(dom.css.toString(), ssr.css.toString());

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
}src/utils/getExpressionPrecedence.ts:47:	SpreadElement: () => 1,
src/validate/html/a11y.ts:30:		if (attribute.type === 'Spread') return;
src/generators/Generator.ts:871:				if (node.type === 'Spread') {
src/generators/server-side-rendering/visitors/Component.ts:30:	let usesSpread;
src/generators/server-side-rendering/visitors/Component.ts:33:		if (attribute.type === 'Attribute' || attribute.type === 'Spread') {
src/generators/server-side-rendering/visitors/Component.ts:34:			if (attribute.type === 'Spread') usesSpread = true;
src/generators/server-side-rendering/visitors/Component.ts:71:	const props = usesSpread
src/generators/server-side-rendering/visitors/Component.ts:75:					if (attribute.type === 'Spread') {
src/generators/server-side-rendering/visitors/Element.ts:38:	if (node.attributes.find(attr => attr.type === 'Spread')) {
src/generators/server-side-rendering/visitors/Element.ts:42:			if (attribute.type === 'Spread') {
src/generators/dom/shared.ts:67:	"getSpreadUpdate": "function getSpreadUpdate(levels, updates) {\n\tvar update = {};\n\n\tvar to_null_out = {};\n\tvar accounted_for = {};\n\n\tvar i = levels.length;\n\twhile (i--) {\n\t\tvar o = levels[i];\n\t\tvar n = updates[i];\n\n\t\tif (n) {\n\t\t\tfor (var key in o) {\n\t\t\t\tif (!(key in n)) to_null_out[key] = 1;\n\t\t\t}\n\n\t\t\tfor (var key in n) {\n\t\t\t\tif (!accounted_for[key]) {\n\t\t\t\t\tupdate[key] = n[key];\n\t\t\t\t\taccounted_for[key] = 1;\n\t\t\t\t}\n\t\t\t}\n\n\t\t\tlevels[i] = n;\n\t\t} else {\n\t\t\tfor (var key in o) {\n\t\t\t\taccounted_for[key] = 1;\n\t\t\t}\n\t\t}\n\t}\n\n\tfor (var key in to_null_out) {\n\t\tif (!(key in update)) update[key] = undefined;\n\t}\n\n\treturn update;\n}",
src/generators/nodes/shared/mungeAttribute.ts:16:	if (attribute.type === 'Spread') {
src/generators/nodes/Component.ts:91:			.filter(a => a.type === 'Attribute' || a.type === 'Spread')
src/generators/nodes/Component.ts:107:		const usesSpread = !!attributes.find(a => a.spread);
src/generators/nodes/Component.ts:109:		const attributeObject = usesSpread
src/generators/nodes/Component.ts:119:		if ((!usesSpread && attributes.filter(a => a.dynamic).length) || bindings.length) {
src/generators/nodes/Component.ts:124:			if (usesSpread) {
src/generators/nodes/Component.ts:161:					var ${name_changes} = @getSpreadUpdate(${levels}, [
src/generators/nodes/Element.ts:441:		if (this.attributes.find(attr => attr.type === 'Spread')) {
src/generators/nodes/Element.ts:442:			this.addSpreadAttributes(block);
src/generators/nodes/Element.ts:451:	addSpreadAttributes(block: Block) {
src/generators/nodes/Element.ts:459:			.filter(attr => attr.type === 'Attribute' || attr.type === 'Spread')
src/generators/nodes/Element.ts:498:			@setAttributes(${this.var}, @getSpreadUpdate(${levels}, [
src/parse/state/tag.ts:304:			type: 'Spread',

~~~

**Result 2**

~~~
exit code 0, 0.8s
4081a8a3 pass node through where possible
da6a7401 add end position to errors
92452ef3 separate AST modification into Stylesheet#reify
e4032ea5 apply CSS scoping classes directly to AST (WIP)
eae98f95 add CSS scoping classes when stringifying child nodes - fixes #1223
2f01115a merge master -> gh-1118
cbdbff54 process code in @supports queries with cascade: false
81743a25 update more tests
99712836 update tests
cfd43f4f remove empty style blocks in prod mode - fixes #1138
36718e79 Handle empty classes when pruning unused styles - fixes #997
97d81250 test attribute only selector when html is also attribute only
8edfd643 match css attribute name only selectors (no value)
f8ac12c5 test for attribute name only selector
86a11b54 handle unknown at-rules that are declaration-like — fixes #871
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

	constructor(node: Node, stylesheet, parent?: Atrule) {
		this.node = node;
		this.parent = parent;
		this.selectors = node.selector.children.map((node: Node) => new Selector(node, stylesheet));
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

	nodesWithCssClass: Set<Node>;

	constructor(source: string, parsed: Parsed, filename: string, cascade: boolean, dev: boolean) {
		this.source = source;
		this.parsed = parsed;
		this.cascade = cascade;
		this.filename = filename;
		this.dev = dev;

		this.children = [];
		this.keyframes = new Map();

		this.nodesWithCssClass = new Set();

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
						const rule = new Rule(node, this, currentAtrule);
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
			if (stack.length === 0) this.nodesWithCssClass.add(node);
			return;
		}

		for (let i = 0; i < this.children.length; i += 1) {
			const child = this.children[i];
			child.apply(node, stack);
		}
	}

	reify() {
		this.nodesWithCssClass.forEach((node: Node) => {
			node.addCssClass();
		});
	}

	render(cssOutputFilename: string, shouldTransformSelectors: boolean) {
		if (!this.hasStyles) {
			return { code: null, map: null };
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
			code: code.toString(),
			map: code.generateMap({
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
src/generators/dom/index.ts:147:				style.id = '${generator.stylesheet.id}-style';
src/generators/dom/index.ts:240:			`if (!document.getElementById("${generator.stylesheet.id}-style")) @add_css();`)
src/generators/nodes/Element.ts:799:				classAttribute.value[0].data += ` ${this.generator.stylesheet.id}`;
src/generators/nodes/Element.ts:802:					new Node({ type: 'Text', data: ` ${this.generator.stylesheet.id}` })
src/generators/nodes/Element.ts:810:					value: [new Node({ type: 'Text', data: `${this.generator.stylesheet.id}` })],
spread-component
spread-component-dynamic
spread-element
spread-element-boolean
spread-element-multiple

~~~

#### 3. bash

~~~
cd /testbed; sed -n 165,275p src/css/Selector.ts; echo =======; sed -n 185,300p src/generators/nodes/Element.ts; echo ....; sed -n 430,560p src/generators/nodes/Element.ts; sed -n 730,850p src/generators/nodes/Element.ts
~~~

**Result 3**

~~~
exit code 0, 0.4s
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
 =======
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

		// TODO move this into a class as well?
		if (this._cssRefAttribute) {
			block.builders.hydrate.addLine(
				`@setAttribute(${name}, "svelte-ref-${this._cssRefAttribute}", "");`
			)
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
		const eventHandlerUsesComponent = this.addEventHandlers(block, allUsedContexts);
		this.addRefs(block);
		this.addAttributes(block);
		this.addTransitions(block);
		this.addActions(block);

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
....

				block.builders.hydrate.addLine(
					`if (!(${allInitialStateIsDefined})) #component.root._beforecreate.push(${handler});`
				);
			}
		});

		this.initialUpdate = mungedBindings.map(binding => binding.initialUpdate).filter(Boolean).join('\n');
	}

	addAttributes(block: Block) {
		if (this.attributes.find(attr => attr.type === 'Spread')) {
			this.addSpreadAttributes(block);
			return;
		}

		this.attributes.filter((a: Attribute) => a.type === 'Attribute').forEach((attribute: Attribute) => {
			attribute.render(block);
		});
	}

	addSpreadAttributes(block: Block) {
		const levels = block.getUniqueName(`${this.var}_levels`);
		const data = block.getUniqueName(`${this.var}_data`);

		const initialProps = [];
		const updates = [];

		this.attributes
			.filter(attr => attr.type === 'Attribute' || attr.type === 'Spread')
			.forEach(attr => {
				if (attr.type === 'Attribute') {
					const { dynamic, value, dependencies } = mungeAttribute(attr, block);

					const snippet = `{ ${quoteIfNecessary(attr.name, this.generator.legacy)}: ${value} }`;
					initialProps.push(snippet);

					const condition = dependencies && dependencies.map(d => `changed.${d}`).join(' || ');
					updates.push(condition ? `${condition} && ${snippet}` : snippet);
				}

				else {
					block.contextualise(attr.expression); // TODO gah
					const { snippet, dependencies } = attr.metadata;

					initialProps.push(snippet);

					const condition = dependencies && dependencies.map(d => `changed.${d}`).join(' || ');
					updates.push(condition ? `${condition} && ${snippet}` : snippet);
				}
			});

		block.builders.init.addBlock(deindent`
			var ${levels} = [
				${initialProps.join(',\n')}
			];

			var ${data} = {};
			for (var #i = 0; #i < ${levels}.length; #i += 1) {
				${data} = @assign(${data}, ${levels}[#i]);
			}
		`);

		block.builders.hydrate.addLine(
			`@setAttributes(${this.var}, ${data});`
		);

		block.builders.update.addBlock(deindent`
			@setAttributes(${this.var}, @getSpreadUpdate(${levels}, [
				${updates.join(',\n')}
			]));
		`);
	}

	addEventHandlers(block: Block, allUsedContexts) {
		const { generator } = this;
		let eventHandlerUsesComponent = false;

		this.attributes.filter((a: EventHandler) => a.type === 'EventHandler').forEach((attribute: EventHandler) => {
			const isCustomEvent = generator.events.has(attribute.name);
			const shouldHoist = !isCustomEvent && this.hasAncestor('EachBlock');

			const context = shouldHoist ? null : this.var;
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
			if (expression) {
				this.generator.addSourcemapLocations(expression);
				block.contextualise(expression);
				snippet = attribute.metadata.snippet;
				dependencies = attribute.metadata.dependencies;
			}

			const name = block.getUniqueName(
				`${attribute.name.replace(/[^a-zA-Z0-9_$]/g, '_')}_action`
			);

			block.addVariable(name);
			const fn = `%actions-${attribute.name}`;

			block.builders.hydrate.addLine(
				`${name} = ${fn}.call(#component, ${this.var}${snippet ? `, ${snippet}` : ''}) || {};`
			);

			if (dependencies && dependencies.length) {
				let conditional = `typeof ${name}.update === 'function' && `;
				const deps = dependencies.map(dependency => `changed.${dependency}`).join(' || ');
				conditional += dependencies.length > 1 ? `(${deps})` : deps;

				block.builders.update.addConditional(
					conditional,
					`${name}.update.call(#component, ${snippet});`
				);
			}

			block.builders.destroy.addLine(
				`if (typeof ${name}.destroy === 'function') ${name}.destroy.call(#component);`
			);
		});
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

	addCssClass() {
		const classAttribute = this.attributes.find(a => a.name === 'class');
		if (classAttribute && classAttribute.value !== true) {
			if (classAttribute.value.length === 1 && classAttribute.value[0].type === 'Text') {
				classAttribute.value[0].data += ` ${this.generator.stylesheet.id}`;
			} else {
				(<Node[]>classAttribute.value).push(
					new Node({ type: 'Text', data: ` ${this.generator.stylesheet.id}` })
				);
			}
		} else {
			this.attributes.push(
				new Attribute({
					generator: this.generator,
					name: 'class',
					value: [new Node({ type: 'Text', data: `${this.generator.stylesheet.id}` })],
					parent: this,
				})
			);
		}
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

~~~

#### 4. bash

~~~
cd /testbed; cat src/generators/server-side-rendering/visitors/Element.ts src/shared/ssr.js src/generators/nodes/shared/mungeAttribute.ts src/generators/nodes/Ref.ts; grep -n "function setAttributes" -B12 -A25 src/shared/dom.js; cat src/shared/spread.js src/shared/_build.js; git status --short --ignored; sed -n 840,960p src/generators/Generator.ts
~~~

**Result 4**

~~~
exit code 0, 0.8s
import visitComponent from './Component';
import visitSlot from './Slot';
import isVoidElementName from '../../../utils/isVoidElementName';
import quoteIfNecessary from '../../../utils/quoteIfNecessary';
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

	if (node.attributes.find(attr => attr.type === 'Spread')) {
		// TODO dry this out
		const args = [];
		node.attributes.forEach((attribute: Node) => {
			if (attribute.type === 'Spread') {
				block.contextualise(attribute.expression);
				args.push(attribute.metadata.snippet);
			} else if (attribute.type === 'Attribute') {
				if (attribute.name === 'value' && node.name === 'textarea') {
					textareaContents = stringifyAttributeValue(block, attribute.value);
				} else if (attribute.value === true) {
					args.push(`{ ${quoteIfNecessary(attribute.name)}: true }`);
				} else if (
					booleanAttributes.has(attribute.name) &&
					attribute.value.length === 1 &&
					attribute.value[0].type !== 'Text'
				) {
					// a boolean attribute with one non-Text chunk
					block.contextualise(attribute.value[0].expression);
					args.push(`{ ${quoteIfNecessary(attribute.name)}: ${attribute.value[0].metadata.snippet} }`);
				} else {
					args.push(`{ ${quoteIfNecessary(attribute.name)}: \`${stringifyAttributeValue(block, attribute.value)}\` }`);
				}
			}
		});

		openingTag += "${__spread([" + args.join(', ') + "])}";
	} else {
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
				openingTag += ` ${attribute.name}="${stringifyAttributeValue(block, attribute.value)}"`;
			}
		});
	}

	if (node._cssRefAttribute) {
		openingTag += ` svelte-ref-${node._cssRefAttribute}`;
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
/usr/bin/cat: src/shared/ssr.js: No such file or directory
import { stringify } from '../../../utils/stringify';
import getExpressionPrecedence from '../../../utils/getExpressionPrecedence';
import Node from './Node';
import Attribute from '../Attribute';
import Block from '../../dom/Block';

type MungedAttribute = {
	spread: boolean;
	name: string;
	value: string | true;
	dependencies: string[];
	dynamic: boolean;
}

export default function mungeAttribute(attribute: Node, block: Block): MungedAttribute {
	if (attribute.type === 'Spread') {
		block.contextualise(attribute.expression); // TODO remove
		const { dependencies, snippet } = attribute.metadata;

		return {
			spread: true,
			name: null,
			value: snippet,
			dynamic: dependencies.length > 0,
			dependencies
		};
	}

	if (attribute.value === true) {
		// attributes without values, e.g. <textarea readonly>
		return {
			spread: false,
			name: attribute.name,
			value: true,
			dynamic: false,
			dependencies: []
		};
	}

	if (attribute.value.length === 0) {
		return {
			spread: false,
			name: attribute.name,
			value: `''`,
			dynamic: false,
			dependencies: []
		};
	}

	if (attribute.value.length === 1) {
		const value = attribute.value[0];

		if (value.type === 'Text') {
			// static attributes
			return {
				spread: false,
				name: attribute.name,
				value: isNaN(value.data) ? stringify(value.data) : value.data,
				dynamic: false,
				dependencies: []
			};
		}

		// simple dynamic attributes
		block.contextualise(value.expression); // TODO remove
		const { dependencies, snippet } = value.metadata;

		// TODO only update attributes that have changed
		return {
			spread: false,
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
		spread: false,
		name: attribute.name,
		value,
		dependencies: Array.from(allDependencies),
		dynamic: true
	};
}import Node from './shared/Node';

export default class Ref extends Node {
	name: string;
	value: Node[]
	expression: Node
}76-export function addListener(node, event, handler) {
77-	node.addEventListener(event, handler, false);
78-}
79-
80-export function removeListener(node, event, handler) {
81-	node.removeEventListener(event, handler, false);
82-}
83-
84-export function setAttribute(node, attribute, value) {
85-	node.setAttribute(attribute, value);
86-}
87-
88:export function setAttributes(node, attributes) {
89-	for (var key in attributes) {
90-		if (key in node) {
91-			node[key] = attributes[key];
92-		} else {
93-			if (attributes[key] === undefined) removeAttribute(node, key);
94-			else setAttribute(node, key, attributes[key]);
95-		}
96-	}
97-}
98-
99-export function removeAttribute(node, attribute) {
100-	node.removeAttribute(attribute);
101-}
102-
103-export function setXlinkAttribute(node, attribute, value) {
104-	node.setAttributeNS('http://www.w3.org/1999/xlink', attribute, value);
105-}
106-
107-export function getBindingGroupValue(group) {
108-	var value = [];
109-	for (var i = 0; i < group.length; i += 1) {
110-		if (group[i].checked) value.push(group[i].__value);
111-	}
112-	return value;
113-}
export function getSpreadUpdate(levels, updates) {
	var update = {};

	var to_null_out = {};
	var accounted_for = {};

	var i = levels.length;
	while (i--) {
		var o = levels[i];
		var n = updates[i];

		if (n) {
			for (var key in o) {
				if (!(key in n)) to_null_out[key] = 1;
			}

			for (var key in n) {
				if (!accounted_for[key]) {
					update[key] = n[key];
					accounted_for[key] = 1;
				}
			}

			levels[i] = n;
		} else {
			for (var key in o) {
				accounted_for[key] = 1;
			}
		}
	}

	for (var key in to_null_out) {
		if (!(key in update)) update[key] = undefined;
	}

	return update;
}const fs = require('fs');
const path = require('path');
const acorn = require('acorn');

const declarations = {};

fs.readdirSync(__dirname).forEach(file => {
	if (!/^[a-z\-]+\.js$/.test(file)) return;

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
 M package.json
 M yarn.lock
!! compiler/
!! node_modules/
!! package-lock.json
!! shared.js
!! src/generators/dom/shared.ts
!! ssr/
!! store.umd.js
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

				if (node.type === 'Action' && node.expression) {
					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
					if (node.expression.type === 'CallExpression') {
						node.expression.arguments.forEach((arg: Node) => {
							arg.metadata = contextualise(arg, contextDependencies, indexes, true);
						});
					}
					this.skip();
				}

				if (node.type === 'Component' && node.name === ':Component') {
					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
				}

				if (node.type === 'Spread') {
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

~~~

#### 5. bash

~~~
cd /testbed; for d in spread-element spread-element-multiple; do head -50 test/runtime/samples/$d/*; done; for d in omit-scoping-attribute-class-dynamic unused-selector refs refs-qualified omit-scoping-attribute-attribute-selector-equals-dynamic; do head -50 test/css/samples/$d/*; done; cat mocha.opts; git diff package.json; head -30 CHANGELOG.md; git log --oneline -5 -- CHANGELOG.md; sed -n 1,60p src/css/gatherPossibleValues.ts; grep -n "nullable\|setAttribute" src/shared/dom.js
~~~

**Result 5**

~~~
exit code 0, 0.7s
==> test/runtime/samples/spread-element/_config.js <==
export default {
	html: `<div data-named="value" data-foo="bar">red</div>`,

	test ( assert, component, target ) {
		const div = target.querySelector( 'div' );

		assert.equal( div.dataset.foo, 'bar' );
		assert.equal( div.dataset.named, 'value' );

		component.set({ color: 'blue', props: { 'data-foo': 'baz', 'data-named': 'qux' } });
		assert.htmlEqual( target.innerHTML, `<div data-named="value" data-foo="baz">blue</div>` );
		assert.equal( div.dataset.foo, 'baz' );
		assert.equal( div.dataset.named, 'value' );

		component.set({ color: 'blue', props: {} });
		assert.htmlEqual( target.innerHTML, `<div data-named="value">blue</div>` );
		assert.equal( div.dataset.foo, undefined );
	}
};

==> test/runtime/samples/spread-element/main.html <==
<div {{...props}} data-named="value">{{color}}</div>

<script>
	export default {
		data: () => ({
			color: 'red',
			props: {
				'data-foo': 'bar',
				'data-named': 'qux'
			}
		})
	};
</script>
==> test/runtime/samples/spread-element-multiple/_config.js <==
export default {
	data: {
		a: {
			'data-one': 1,
			'data-two': 2,
		},
		c: {
			'data-b': 'overridden',
		},
		d: 'deeeeee',
	},

	html: `
		<div data-one="1" data-two="2" data-b="overridden" data-d="deeeeee" >test</div>
	`,

	test(assert, component, target) {
		component.set({
			a: {
				'data-one': 10
			},
			c: {
				'data-c': 'new'
			},
			d: 'DEEEEEE'
		});

		assert.htmlEqual(
			target.innerHTML,
			`<div data-one="10" data-b="b" data-c="new" data-d="DEEEEEE" >test</div>`
		);
	},
};

==> test/runtime/samples/spread-element-multiple/main.html <==
<div {{...a}} data-b="b" {{...c}} data-d={{d}} >test</div>==> test/css/samples/omit-scoping-attribute-class-dynamic/_config.js <==
export default {
	cascade: false
};
==> test/css/samples/omit-scoping-attribute-class-dynamic/expected.css <==
.foo.svelte-xyz{color:red}
==> test/css/samples/omit-scoping-attribute-class-dynamic/expected.html <==
<p class="whatever svelte-xyz">this is styled</p>
<p class="bar">this is unstyled</p>
==> test/css/samples/omit-scoping-attribute-class-dynamic/input.html <==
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
</script>==> test/css/samples/unused-selector/_config.js <==
export default {
	cascade: false,

	warnings: [{
		filename: "SvelteComponent.html",
		message: "Unused CSS selector",
		loc: {
			line: 8,
			column: 1
		},
		pos: 60,
		frame: `
			 6:   }
			 7:
			 8:   .bar {
			      ^
			 9:     color: blue;
			10:   }`
	}]
};
==> test/css/samples/unused-selector/expected.css <==
.foo.svelte-xyz{color:red}
==> test/css/samples/unused-selector/expected.html <==
<div class="foo svelte-xyz"></div>
==> test/css/samples/unused-selector/input.html <==
<div class='foo'></div>

<style>
	.foo {
		color: red;
	}

	.bar {
		color: blue;
	}
</style>==> test/css/samples/refs/_config.js <==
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
==> test/css/samples/refs/expected.css <==
[svelte-ref-a].svelte-xyz{color:red}[svelte-ref-b].svelte-xyz{color:green}
==> test/css/samples/refs/expected.html <==
<div class="svelte-xyz" svelte-ref-a=''></div>
<div class="svelte-xyz" svelte-ref-b=''></div>
<div></div>
==> test/css/samples/refs/input.html <==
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
</style>==> test/css/samples/refs-qualified/_config.js <==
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
==> test/css/samples/refs-qualified/expected.css <==
[svelte-ref-button].active.svelte-xyz{color:red}
==> test/css/samples/refs-qualified/expected.html <==
<button svelte-ref-button="" class="active svelte-xyz">deactivate</button>
==> test/css/samples/refs-qualified/input.html <==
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
</style>==> test/css/samples/omit-scoping-attribute-attribute-selector-equals-dynamic/_config.js <==
export default {
	cascade: false,
	data: {
		dynamic: 'whatever'
	}
};
==> test/css/samples/omit-scoping-attribute-attribute-selector-equals-dynamic/expected.css <==
[data-foo='bar'].svelte-xyz{color:red}
==> test/css/samples/omit-scoping-attribute-attribute-selector-equals-dynamic/expected.html <==
<div><p class="svelte-xyz" data-foo="whatever">this is styled</p>
	<p data-foo="baz">this is unstyled</p></div>
==> test/css/samples/omit-scoping-attribute-attribute-selector-equals-dynamic/input.html <==
<div>
	<p data-foo='{{dynamic}}'>this is styled</p>
	<p data-foo='baz'>this is unstyled</p>
</div>

<style>
	[data-foo='bar'] {
		color: red;
	}
</style>test/test.jsdiff --git a/package.json b/package.json
index 72a790de..75304dc4 100644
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
# Svelte changelog

## 1.60.1

* Fix spread updates on dynamic components ([#1307](https://github.com/sveltejs/svelte/issues/1307))

## 1.60.0

* Spread properties ([#195](https://github.com/sveltejs/svelte/issues/195))
* `svelte.compile` returns an object with `{ js, css, ast }` properties, where `js` and `css` are `{ code, map }` objects ([#1298](https://github.com/sveltejs/svelte/pull/1298))
* Fixed broken compile errors when using Rollup ([#1296](https://github.com/sveltejs/svelte/pull/1296))

## 1.59.0

* Deprecate `teardown` in custom event handlers ([#531](https://github.com/sveltejs/svelte/issues/531))
* Allow static content in keyed `each` block ([#1291](https://github.com/sveltejs/svelte/issues/1291))
* Allow empty content in keyed `each` block ([#1295](https://github.com/sveltejs/svelte/issues/1295))
* Only delete applicable transitions ([#1290](https://github.com/sveltejs/svelte/issues/1290))

## 1.58.5

* Allow backtick string literals for `svg`, `tag`, and `props` properties ([#1284](https://github.com/sveltejs/svelte/issues/1284))
* Fix removal of transition styles under Firefox ([#1288](https://github.com/sveltejs/svelte/pull/1288))

## 1.58.4

* Fix initial state regression ([#1283](https://github.com/sveltejs/svelte/pull/1283))

## 1.58.3

4661fbbb -> v1.60.1
f493dcca -> v1.60.0
ae25641f -> v1.59.0
78f506a5 -> v1.58.5
b506e5a5 -> v1.58.4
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
}84:export function setAttribute(node, attribute, value) {
85:	node.setAttribute(attribute, value);
88:export function setAttributes(node, attributes) {
94:			else setAttribute(node, key, attributes[key]);
104:	node.setAttributeNS('http://www.w3.org/1999/xlink', attribute, value);

~~~

#### 6. bash

~~~
cd /testbed; grep -rn "__spread" --include=*.ts --include=*.js src test | head -20; grep -n "" src/generators/server-side-rendering/index.ts | sed -n 60,220p; grep -rln "{{\.\.\." test; grep -n "annotUseInnerHTML\|addClass\|Spread" -r src/generators/nodes src/shared/*.js; sed -n 25,130p src/generators/nodes/Element.ts; cat .gitignore test/css/samples/universal-selector/*
~~~

**Result 6**

~~~
exit code 0, 0.7s
src/generators/server-side-rendering/index.ts:241:			/__spread/.test(generator.renderCode) && deindent`
src/generators/server-side-rendering/index.ts:242:				function __spread(args) {
src/generators/server-side-rendering/visitors/Element.ts:64:		openingTag += "${__spread([" + args.join(', ') + "])}";
60:		indexes: new Map(),
61:		conditions: [],
62:	});
63:
64:	trim(parsed.html.children).forEach((node: Node) => {
65:		visit(generator, mainBlock, node);
66:	});
67:
68:	const css = generator.customElement ?
69:		{ code: null, map: null } :
70:		generator.stylesheet.render(options.filename, true);
71:
72:	// generate initial state object
73:	const expectedProperties = Array.from(generator.expectedProperties);
74:	const globals = expectedProperties.filter(prop => globalWhitelist.has(prop));
75:	const storeProps = options.store || templateProperties.store ? expectedProperties.filter(prop => prop[0] === '$') : [];
76:
77:	const initialState = [];
78:	if (globals.length > 0) {
79:		initialState.push(`{ ${globals.map(prop => `${prop} : ${prop}`).join(', ')} }`);
80:	}
81:
82:	if (storeProps.length > 0) {
83:		const initialize = `_init([${storeProps.map(prop => `"${prop.slice(1)}"`)}])`
84:		if (options.store || templateProperties.store) {
85:			initialState.push(`options.store.${initialize}`);
86:		}
87:	}
88:
89:	if (templateProperties.data) {
90:		initialState.push(`%data()`);
91:	} else if (globals.length === 0 && storeProps.length === 0) {
92:		initialState.push('{}');
93:	}
94:
95:	initialState.push('state');
96:
97:	// TODO concatenate CSS maps
98:	const result = deindent`
99:		${generator.javascript}
100:
101:		var ${name} = {};
102:
103:		${options.filename && `${name}.filename = ${stringify(options.filename)}`};
104:
105:		${name}.data = function() {
106:			return ${templateProperties.data ? `%data()` : `{}`};
107:		};
108:
109:		${name}.render = function(state, options = {}) {
110:			var components = new Set();
111:
112:			function addComponent(component) {
113:				components.add(component);
114:			}
115:
116:			var result = { head: '', addComponent };
117:			var html = ${name}._render(result, state, options);
118:
119:			var cssCode = Array.from(components).map(c => c.css && c.css.code).filter(Boolean).join('\\n');
120:
121:			return {
122:				html,
123:				head: result.head,
124:				css: { code: cssCode, map: null },
125:				toString() {
126:					return html;
127:				}
128:			};
129:		}
130:
131:		${name}._render = function(__result, state, options) {
132:			${templateProperties.store && `options.store = %store();`}
133:			__result.addComponent(${name});
134:
135:			state = Object.assign(${initialState.join(', ')});
136:
137:			${computations.map(
138:				({ key, deps }) =>
139:					`state.${key} = %computed-${key}(${deps.map(dep => `state.${dep}`).join(', ')});`
140:			)}
141:
142:			${generator.bindings.length &&
143:				deindent`
144:				var settled = false;
145:				var tmp;
146:
147:				while (!settled) {
148:					settled = true;
149:
150:					${generator.bindings.join('\n\n')}
151:				}
152:			`}
153:
154:			return \`${generator.renderCode}\`;
155:		};
156:
157:		${name}.css = {
158:			code: ${css.code ? stringify(css.code) : `''`},
159:			map: ${css.map ? stringify(css.map.toString()) : 'null'}
160:		};
161:
162:		var warned = false;
163:		${name}.renderCss = function() {
164:			if (!warned) {
165:				console.error('Component.renderCss(...) is deprecated and will be removed in v2 — use Component.render(...).css instead');
166:				warned = true;
167:			}
168:
169:			var components = [];
170:
171:			${generator.stylesheet.hasStyles &&
172:				deindent`
173:				components.push({
174:					filename: ${name}.filename,
175:					css: ${name}.css && ${name}.css.code,
176:					map: ${name}.css && ${name}.css.map
177:				});
178:			`}
179:
180:			${templateProperties.components &&
181:				deindent`
182:				var seen = {};
183:
184:				function addComponent(component) {
185:					var result = component.renderCss();
186:					result.components.forEach(x => {
187:						if (seen[x.filename]) return;
188:						seen[x.filename] = true;
189:						components.push(x);
190:					});
191:				}
192:
193:				${templateProperties.components.value.properties.map((prop: Node) => {
194:					return `addComponent(%components-${getName(prop.key)});`;
195:				})}
196:			`}
197:
198:			return {
199:				css: components.map(x => x.css).join('\\n'),
200:				map: null,
201:				components
202:			};
203:		};
204:
205:		${templateProperties.preload && `${name}.preload = %preload;`}
206:
207:		${
208:			// TODO this is a bit hacky
209:			/__escape/.test(generator.renderCode) && deindent`
210:				var escaped = {
211:					'"': '&quot;',
212:					"'": '&##39;',
213:					'&': '&amp;',
214:					'<': '&lt;',
215:					'>': '&gt;'
216:				};
217:
218:				function __escape(html) {
219:					return String(html).replace(/["'&<>]/g, match => escaped[match]);
220:				}
test/parser/samples/spread/input.html
test/runtime/samples/spread-component-dynamic/main.html
test/runtime/samples/spread-component/main.html
test/runtime/samples/spread-element/main.html
test/runtime/samples/spread-element-boolean/main.html
test/runtime/samples/spread-element-multiple/main.html
src/generators/nodes/Slot.ts:20:		this.cannotUseInnerHTML();
src/generators/nodes/EachBlock.ts:27:		this.cannotUseInnerHTML();
src/generators/nodes/IfBlock.ts:31:		this.cannotUseInnerHTML();
src/generators/nodes/AwaitBlock.ts:24:		this.cannotUseInnerHTML();
src/generators/nodes/shared/Node.ts:28:	cannotUseInnerHTML() {
src/generators/nodes/shared/Node.ts:32:				if (!this.parent.cannotUseInnerHTML) console.log(this.parent.type, this.type);
src/generators/nodes/shared/Node.ts:33:				this.parent.cannotUseInnerHTML();
src/generators/nodes/shared/mungeAttribute.ts:16:	if (attribute.type === 'Spread') {
src/generators/nodes/RawMustacheTag.ts:8:		this.cannotUseInnerHTML();
src/generators/nodes/MustacheTag.ts:7:		this.cannotUseInnerHTML();
src/generators/nodes/Component.ts:23:		this.cannotUseInnerHTML();
src/generators/nodes/Component.ts:91:			.filter(a => a.type === 'Attribute' || a.type === 'Spread')
src/generators/nodes/Component.ts:107:		const usesSpread = !!attributes.find(a => a.spread);
src/generators/nodes/Component.ts:109:		const attributeObject = usesSpread
src/generators/nodes/Component.ts:119:		if ((!usesSpread && attributes.filter(a => a.dynamic).length) || bindings.length) {
src/generators/nodes/Component.ts:124:			if (usesSpread) {
src/generators/nodes/Component.ts:161:					var ${name_changes} = @getSpreadUpdate(${levels}, [
src/generators/nodes/Element.ts:33:			this.cannotUseInnerHTML();
src/generators/nodes/Element.ts:51:						if (this.parent) this.parent.cannotUseInnerHTML();
src/generators/nodes/Element.ts:75:				if (this.parent) this.parent.cannotUseInnerHTML();
src/generators/nodes/Element.ts:139:			this.cannotUseInnerHTML();
src/generators/nodes/Element.ts:441:		if (this.attributes.find(attr => attr.type === 'Spread')) {
src/generators/nodes/Element.ts:442:			this.addSpreadAttributes(block);
src/generators/nodes/Element.ts:451:	addSpreadAttributes(block: Block) {
src/generators/nodes/Element.ts:459:			.filter(attr => attr.type === 'Attribute' || attr.type === 'Spread')
src/generators/nodes/Element.ts:498:			@setAttributes(${this.var}, @getSpreadUpdate(${levels}, [
src/shared/spread.js:1:export function getSpreadUpdate(levels, updates) {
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
				} else if (attribute.type === 'Action' && attribute.expression) {
					block.addDependencies(attribute.metadata.dependencies);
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
.idea/
*.iml
store.umd.js
yarn-error.log.svelte-xyz,.svelte-xyz *{color:red}<div></div>

<style>
	* {
		color: red;
	}
</style>
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; sed -n 1,140p src/css/Selector.ts | sed -n 125,140p; sed -n 60,260p test/runtime/index.js; ls test/server-side-rendering; (npx mocha --opts mocha.opts 2>&1 | tail -40)",
 "timeout_s": 600
}
~~~

**Result 7**

~~~
exit code 0, 105.3s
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

				// this makes debugging easier, by only printing compiled output once
				throw new Error('skipping test, already failed');
			}

			compile = (config.preserveIdentifiers ? svelte : svelte$).compile;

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
					const { code } = compile(source, compileOptions);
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
					showOutput(cwd, { shared, format: 'cjs', store: !!compileOptions.store }, compile); // eslint-disable-line no-console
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
						showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, compile); // eslint-disable-line no-console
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
						showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, compile); // eslint-disable-line no-console
						throw err;
					}
				})
				.then(() => {
					if (config.show) showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, compile);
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
		const { code } = svelte$.compile(`<div></div>`, {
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
		const { code } = svelte$.compile(`<div></div>`, {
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
index.js
samples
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
      at test/runtime/index.js:193:37

  10) runtime binding-select (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:61:11)
      at processImmediate (node:internal/timers:466:21)

  11) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:61:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
Eleven tests already failed before my changes, so I'm writing the tests first, and scoping the spread's class attribute needs handling too since addCssClass would overwrite foo.


~~~

#### 8. create

~~~
{
 "path": "/testbed/test/css/samples/spread/_config.js",
 "content": "export default {\n\tcascade: false,\n\n\tdata: {\n\t\tprops: {\n\t\t\tclass: 'foo'\n\t\t}\n\t}\n};\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/css/samples/spread/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/css/samples/spread/input.html",
 "content": "<div {{...props}} >\n\tBig red Comic Sans\n</div>\n\n<style>\n\t.foo {\n\t\tcolor: red;\n\t\tfont-size: 2em;\n\t\tfont-family: 'Comic Sans MS';\n\t}\n</style>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/css/samples/spread/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/css/samples/spread/expected.css",
 "content": ".foo.svelte-xyz{color:red;font-size:2em;font-family:'Comic Sans MS'}"
}
~~~

**Result 10**

~~~
Created /testbed/test/css/samples/spread/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/css/samples/spread/expected.html",
 "content": "<div class=\"foo svelte-xyz\">\n\tBig red Comic Sans\n</div>\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/css/samples/spread/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/css/samples/spread-missing/_config.js",
 "content": "export default {\n\tcascade: false\n};\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/css/samples/spread-missing/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/css/samples/spread-missing/input.html",
 "content": "<div {{...props}}>a</div>\n\n<style>\n\t.foo {\n\t\tcolor: red;\n\t}\n</style>\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/css/samples/spread-missing/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/css/samples/spread-missing/expected.css",
 "content": ".foo.svelte-xyz{color:red}"
}
~~~

**Result 14**

~~~
Created /testbed/test/css/samples/spread-missing/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/css/samples/spread-missing/expected.html",
 "content": "<div class=\"svelte-xyz\">a</div>\n"
}
~~~

**Result 15**

~~~
Created /testbed/test/css/samples/spread-missing/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "/testbed/test/css/samples/spread-cascade/_config.js",
 "content": "export default {\n\tdata: {\n\t\tprops: {\n\t\t\tclass: 'foo'\n\t\t}\n\t}\n};\n"
}
~~~

**Result 16**

~~~
Created /testbed/test/css/samples/spread-cascade/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "/testbed/test/css/samples/spread-cascade/input.html",
 "content": "<div {{...props}}>a</div>\n\n<style>\n\t.foo {\n\t\tcolor: red;\n\t}\n</style>\n"
}
~~~

**Result 17**

~~~
Created /testbed/test/css/samples/spread-cascade/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "/testbed/test/css/samples/spread-cascade/expected.css",
 "content": ".svelte-xyz.foo,.svelte-xyz .foo{color:red}"
}
~~~

**Result 18**

~~~
Created /testbed/test/css/samples/spread-cascade/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "/testbed/test/css/samples/spread-cascade/expected.html",
 "content": "<div class=\"foo svelte-xyz\">a</div>\n"
}
~~~

**Result 19**

~~~
Created /testbed/test/css/samples/spread-cascade/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. create

~~~
{
 "path": "/testbed/test/css/samples/spread-selectors/_config.js",
 "content": "export default {\n\tcascade: false,\n\n\tdata: {\n\t\tprops: {\n\t\t\tid: 'baz',\n\t\t\t'data-foo': 'x'\n\t\t}\n\t}\n};\n"
}
~~~

**Result 20**

~~~
Created /testbed/test/css/samples/spread-selectors/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "/testbed/test/css/samples/spread-selectors/input.html",
 "content": "<section>\n\t<p {{...props}}><b>a</b></p>\n\t<i>b</i>\n</section>\n\n<style>\n\t#baz {\n\t\tcolor: red;\n\t}\n\n\t[data-foo] {\n\t\tcolor: green;\n\t}\n\n\t[data-foo='x'] {\n\t\tcolor: blue;\n\t}\n\n\t.foo b {\n\t\tcolor: pink;\n\t}\n</style>\n"
}
~~~

**Result 21**

~~~
Created /testbed/test/css/samples/spread-selectors/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. create

~~~
{
 "path": "/testbed/test/css/samples/spread-selectors/expected.css",
 "content": "#baz.svelte-xyz{color:red}[data-foo].svelte-xyz{color:green}[data-foo='x'].svelte-xyz{color:blue}.foo.svelte-xyz b.svelte-xyz{color:pink}"
}
~~~

**Result 22**

~~~
Created /testbed/test/css/samples/spread-selectors/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. create

~~~
{
 "path": "/testbed/test/css/samples/spread-selectors/expected.html",
 "content": "<section>\n\t<p id=\"baz\" data-foo=\"x\" class=\"svelte-xyz\"><b class=\"svelte-xyz\">a</b></p>\n\t<i>b</i>\n</section>\n"
}
~~~

**Result 23**

~~~
Created /testbed/test/css/samples/spread-selectors/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. create

~~~
{
 "path": "/testbed/test/css/samples/spread-attribute-order/_config.js",
 "content": "export default {\n\tcascade: false,\n\n\tdata: {\n\t\tprops: {\n\t\t\tclass: 'foo'\n\t\t}\n\t},\n\n\t// the last attribute wins, so the second <p> can only ever have class 'c'\n\twarnings: [{\n\t\tmessage: 'Unused CSS selector',\n\t\tloc: {\n\t\t\tline: 9,\n\t\t\tcolumn: 1\n\t\t},\n\t\tpos: 126,\n\t\tframe: `\n\t\t\t 7:   }\n\t\t\t 8:\n\t\t\t 9:   b.foo {\n\t\t\t      ^\n\t\t\t10:     color: blue;\n\t\t\t11:   }`\n\t}]\n};\n"
}
~~~

**Result 24**

~~~
Created /testbed/test/css/samples/spread-attribute-order/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. create

~~~
{
 "path": "/testbed/test/css/samples/spread-attribute-order/input.html",
 "content": "<div><p class='bar' {{...props}}>a</p>\n<b {{...props}} class='c'>b</b></div>\n\n<style>\n\tp.foo {\n\t\tcolor: red;\n\t}\n\n\tb.foo {\n\t\tcolor: blue;\n\t}\n\n\tb.c {\n\t\tcolor: green;\n\t}\n</style>\n"
}
~~~

**Result 25**

~~~
Created /testbed/test/css/samples/spread-attribute-order/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. create

~~~
{
 "path": "/testbed/test/css/samples/spread-attribute-order/expected.css",
 "content": "p.foo.svelte-xyz{color:red}b.c.svelte-xyz{color:green}"
}
~~~

**Result 26**

~~~
Created /testbed/test/css/samples/spread-attribute-order/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. create

~~~
{
 "path": "/testbed/test/css/samples/spread-attribute-order/expected.html",
 "content": "<div><p class=\"foo svelte-xyz\">a</p>\n<b class=\"c svelte-xyz\">b</b></div>\n"
}
~~~

**Result 27**

~~~
Created /testbed/test/css/samples/spread-attribute-order/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. create

~~~
{
 "path": "/testbed/test/runtime/samples/spread-element-scoped-class/_config.js",
 "content": "export default {\n\tdata: {\n\t\tprops: { class: 'foo' }\n\t},\n\n\ttest(assert, component, target) {\n\t\tconst div = target.querySelector('div');\n\t\tconst [, scope] = /^foo (svelte-\\w+)$/.exec(div.getAttribute('class'));\n\n\t\tcomponent.set({ props: { class: 'bar' } });\n\t\tassert.equal(div.getAttribute('class'), `bar ${scope}`);\n\n\t\tcomponent.set({ props: { class: 'bar', id: 'x' } });\n\t\tassert.equal(div.getAttribute('class'), `bar ${scope}`);\n\n\t\tcomponent.set({ props: {} });\n\t\tassert.equal(div.getAttribute('class'), scope);\n\n\t\tcomponent.set({ unrelated: 1 });\n\t\tassert.equal(div.getAttribute('class'), scope);\n\t}\n};\n"
}
~~~

**Result 28**

~~~
Created /testbed/test/runtime/samples/spread-element-scoped-class/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. create

~~~
{
 "path": "/testbed/test/runtime/samples/spread-element-scoped-class/main.html",
 "content": "<div {{...props}}>text</div>\n\n<style>\n\t.foo {\n\t\tcolor: red;\n\t}\n</style>\n"
}
~~~

**Result 29**

~~~
Created /testbed/test/runtime/samples/spread-element-scoped-class/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g spread 2>&1 | grep -A200 \"passing\" | grep -v \"^    *at \" | head -120; sed -n 222,262p src/generators/server-side-rendering/index.ts; grep -bo \"b.foo\" test/css/samples/spread-attribute-order/input.html; sed -n 1,25p src/generators/nodes/Element.ts",
 "timeout_s": 300
}
~~~

**Result 30**

~~~
exit code 0, 4.3s
  22 passing (1s)
  8 failing

  1) css spread:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  {
    frame: '4:\n' +
      '5: <style>\n' +
      '6:   .foo {\n' +
      '     ^\n' +
      '7:     color: red;\n' +
      '8:     font-size: 2em;',
    loc: {
      column: 1,
      line: 6
    },
    message: 'Unused CSS selector',
    pos: 57
  }
]

should loosely deep-equal

[]
      + expected - actual

      -[
      -  {
      -    "frame": "4:\n5: <style>\n6:   .foo {\n     ^\n7:     color: red;\n8:     font-size: 2em;"
      -    "loc": {
      -      "column": 1
      -      "line": 6
      -    }
      -    "message": "Unused CSS selector"
      -    "pos": 57
      -  }
      -]
      +[]


  2) css spread-attribute-order:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  {
    frame: '3:\n4: <style>\n5:   p.foo {\n     ^\n6:     color: red;\n7:   }',
    loc: {
      column: 1,
      line: 5
    },
    message: 'Unused CSS selector',
    pos: 87
  },
  {
    frame: ' 7:   }\n 8:\n 9:   b.foo {\n      ^\n10:     color: blue;\n11:   }',
    loc: {
      column: 1,
      line: 9
    },
    message: 'Unused CSS selector',
    pos: 114
  }
]

should loosely deep-equal

[
  {
    frame: ' 7:   }\n 8:\n 9:   b.foo {\n      ^\n10:     color: blue;\n11:   }',
    loc: {
      column: 1,
      line: 9
    },
    message: 'Unused CSS selector',
    pos: 126
  }
]
      + expected - actual

       [
         {
      -    "frame": "3:\n4: <style>\n5:   p.foo {\n     ^\n6:     color: red;\n7:   }"
      -    "loc": {
      -      "column": 1
      -      "line": 5
      -    }
      -    "message": "Unused CSS selector"
      -    "pos": 87
      -  }
      -  {
           "frame": " 7:   }\n 8:\n 9:   b.foo {\n      ^\n10:     color: blue;\n11:   }"
           "loc": {
             "column": 1
             "line": 9
           }
           "message": "Unused CSS selector"
      -    "pos": 114
      +    "pos": 126
         }
       ]


  3) css spread-cascade:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '<div class="svelte-xyz">a</div>' == '<div class="foo svelte-xyz">a</div>'
      + expected - actual

      -<div class="svelte-xyz">a</div>
      +<div class="foo svelte-xyz">a</div>


  4) css spread-missing:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
		}

		${
			/__isPromise/.test(generator.renderCode) && deindent`
				function __isPromise(value) {
					return value && typeof value.then === 'function';
				}
			`
		}

		${
			/__missingComponent/.test(generator.renderCode) && deindent`
				var __missingComponent = {
					_render: () => ''
				};
			`
		}

		${
			/__spread/.test(generator.renderCode) && deindent`
				function __spread(args) {
					const attributes = Object.assign({}, ...args);
					let str = '';

					Object.keys(attributes).forEach(name => {
						const value = attributes[name];
						if (value === undefined) return;
						if (value === true) str += " " + name;
						str += " " + name + "=" + JSON.stringify(value);
					});

					return str;
				}
			`
		}
	`.replace(/(@+|#+|%+)(\w*(?:-\w*)?)/g, (match: string, sigil: string, name: string) => {
		if (sigil === '@') return generator.alias(name);
		if (sigil === '%') return generator.templateVars.get(name);
		return sigil.slice(1) + name;
	});

114:b.foo
import deindent from '../../utils/deindent';
import { stringify, escapeHTML } from '../../utils/stringify';
import flattenReference from '../../utils/flattenReference';
import isVoidElementName from '../../utils/isVoidElementName';
import validCalleeObjects from '../../utils/validCalleeObjects';
import reservedNames from '../../utils/reservedNames';
import fixAttributeCasing from '../../utils/fixAttributeCasing';
import quoteIfNecessary from '../../utils/quoteIfNecessary';
import mungeAttribute from './shared/mungeAttribute';
import Node from './shared/Node';
import Block from '../dom/Block';
import Attribute from './Attribute';
import Binding from './Binding';
import EventHandler from './EventHandler';
import Ref from './Ref';
import Transition from './Transition';
import Action from './Action';
import Text from './Text';
import * as namespaces from '../../utils/namespaces';

export default class Element extends Node {
	type: 'Element';
	name: string;
	attributes: (Attribute | Binding | EventHandler | Ref | Transition | Action)[]; // TODO split these up sooner
	children: Node[];

~~~

**Assistant**

~~~
All of the new CSS cases fail for the issue's reason, except that I got one `pos` wrong (it should be 114). Now the fix.
~~~

#### 31. edit

~~~
{
 "path": "/testbed/test/css/samples/spread-attribute-order/_config.js",
 "old": "\t\tpos: 126,",
 "new": "\t\tpos: 114,"
}
~~~

**Result 31**

~~~
Edited /testbed/test/css/samples/spread-attribute-order/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. edit

~~~
{
 "path": "/testbed/src/css/Selector.ts",
 "old": "\tconst attr = node.attributes.find((attr: Node) => attr.name === name);\n\tif (!attr) return false;",
 "new": "\tconst index = node.attributes.findIndex((attr: Node) => attr.name === name);\n\n\t// a spread could contain any attribute, with any value, unless\n\t// it is overridden by an explicit attribute that comes after it\n\tif (node.attributes.slice(index + 1).some((attr: Node) => attr.type === 'Spread')) return true;\n\n\tconst attr = node.attributes[index];\n\tif (!attr) return false;"
}
~~~

**Result 32**

~~~
Edited /testbed/src/css/Selector.ts (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "\taddCssClass() {\n",
 "new": "\taddCssClass() {\n\t\tif (this.attributes.some(attr => attr.type === 'Spread')) {\n\t\t\t// the spread may or may not contain a class, so the\n\t\t\t// scoping class has to be added at runtime\n\t\t\tthis._spreadCssClass = this.generator.stylesheet.id;\n\t\t\treturn;\n\t\t}\n\n"
}
~~~

**Result 33**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "\tchildren: Node[];\n\n\tinit(",
 "new": "\tchildren: Node[];\n\t_spreadCssClass?: string; // scoping class for elements with spread attributes\n\n\tinit("
}
~~~

**Result 34**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "\t\t\t\t${updates.join(',\\n')}\n\t\t\t]));\n\t\t`);\n\t}",
 "new": "\t\t\t\t${updates.join(',\\n')}\n\t\t\t]));\n\t\t`);\n\n\t\tif (this._spreadCssClass) {\n\t\t\tconst addClass = `@addClass(${this.var}, \"${this._spreadCssClass}\");`;\n\t\t\tblock.builders.hydrate.addLine(addClass);\n\t\t\tblock.builders.update.addLine(addClass);\n\t\t}\n\t}"
}
~~~

**Result 35**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "/testbed/src/shared/dom.js",
 "old": "export function removeAttribute(node, attribute) {",
 "new": "export function addClass(node, name) {\n\tvar current = node.getAttribute('class');\n\tif (!current) {\n\t\tsetAttribute(node, 'class', name);\n\t} else if ((' ' + current + ' ').indexOf(' ' + name + ' ') === -1) {\n\t\tsetAttribute(node, 'class', current + ' ' + name);\n\t}\n}\n\nexport function removeAttribute(node, attribute) {"
}
~~~

**Result 36**

~~~
Edited /testbed/src/shared/dom.js (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "/testbed/src/generators/server-side-rendering/visitors/Element.ts",
 "old": "\t\topeningTag += \"${__spread([\" + args.join(', ') + \"])}\";",
 "new": "\t\tconst cssClass = node._spreadCssClass ? `, \"${node._spreadCssClass}\"` : '';\n\t\topeningTag += \"${__spread([\" + args.join(', ') + \"]\" + cssClass + \")}\";"
}
~~~

**Result 37**

~~~
Edited /testbed/src/generators/server-side-rendering/visitors/Element.ts (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "/testbed/src/generators/server-side-rendering/index.ts",
 "old": "\t\t\t\tfunction __spread(args) {\n\t\t\t\t\tconst attributes = Object.assign({}, ...args);\n",
 "new": "\t\t\t\tfunction __spread(args, cssClass) {\n\t\t\t\t\tconst attributes = Object.assign({}, ...args);\n\t\t\t\t\tif (cssClass) {\n\t\t\t\t\t\tattributes.class = attributes.class ? attributes.class + ' ' + cssClass : cssClass;\n\t\t\t\t\t}\n"
}
~~~

**Result 38**

~~~
Edited /testbed/src/generators/server-side-rendering/index.ts (1 replacement(s)).
~~~

#### 39. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | tail -15; npx mocha --opts mocha.opts 2>&1 | grep -A300 \" passing\" | grep -E \"passing|failing|^  [0-9]+\\)\"; git status --short; npx tsc --noEmit -p . 2>&1 | grep -E \"Selector.ts|nodes/Element.ts|visitors/Element.ts\" | head",
 "timeout_s": 600
}
~~~

**Result 39**

~~~
exit code 0, 130.9s
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/Element.ts -> src/generators/server-side-rendering/visitors/Slot.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/Element.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/Head.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/IfBlock.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/Title.ts -> src/generators/server-side-rendering/visit.ts
created compiler/svelte.js in 11.5s

src/server-side-rendering/register.js → ssr/register.js...
created ssr/register.js in 109ms

src/shared/index.js → shared.js...
created shared.js in 82ms

store.js → store.umd.js...
created store.umd.js in 515ms
  1774 passing (2m)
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
 M package.json
 M src/css/Selector.ts
 M src/generators/nodes/Element.ts
 M src/generators/server-side-rendering/index.ts
 M src/generators/server-side-rendering/visitors/Element.ts
 M src/shared/dom.js
 M yarn.lock
?? test/css/samples/spread-attribute-order/
?? test/css/samples/spread-cascade/
?? test/css/samples/spread-missing/
?? test/css/samples/spread-selectors/
?? test/css/samples/spread/
?? test/runtime/samples/spread-element-scoped-class/
src/css/Selector.ts(1,25): error TS2307: Cannot find module 'magic-string'.
src/generators/nodes/Element.ts(50,21): error TS2339: Property 'forEach' does not exist on type 'Node | Node[]'.
src/generators/nodes/Element.ts(83,38): error TS2339: Property 'metadata' does not exist on type 'Attribute | Binding | EventHandler | Ref | Transition | Action'.
src/generators/nodes/Element.ts(85,20): error TS2339: Property 'intro' does not exist on type 'Attribute | Binding | EventHandler | Ref | Transition | Action'.
src/generators/nodes/Element.ts(87,20): error TS2339: Property 'outro' does not exist on type 'Attribute | Binding | EventHandler | Ref | Transition | Action'.
src/generators/nodes/Element.ts(92,38): error TS2339: Property 'metadata' does not exist on type 'Attribute | Binding | EventHandler | Ref | Transition | Action'.
src/generators/nodes/Element.ts(128,34): error TS2339: Property 'metadata' does not exist on type 'Attribute | Binding | EventHandler | Ref | Transition | Action'.
src/generators/nodes/Element.ts(183,37): error TS2345: Argument of type '(attribute: Node) => boolean' is not assignable to parameter of type '(value: Attribute | Binding | EventHandler | Ref | Transition | Action, index: number, obj: (Attr...'.
src/generators/nodes/Element.ts(317,28): error TS2345: Argument of type '(attr: Node) => void' is not assignable to parameter of type '(value: Attribute | Binding | EventHandler | Ref | Transition | Action, index: number, array: (At...'.
src/generators/nodes/Element.ts(331,9): error TS2322: Type '(Attribute | Binding | EventHandler | Ref | Transition | Action)[]' is not assignable to type 'Binding[]'.

~~~

**Assistant**

~~~
The issue is fixed: CSS rules that a spread property might match are now kept, so `.foo` in the issue's example survives. All the new tests pass. The full suite has 11 failures, the same ones as before I changed anything: 8 custom-elements tests and the 3 `binding-select` runs.

**The bug from the issue (`src/css/Selector.ts`)**
- When deciding whether a class, id or attribute selector is used, the compiler ignored spreads. Now a spread counts as possibly containing any attribute with any value.
- The exception is an explicit attribute placed after the spread. It overrides the spread at runtime, so unused rules there are still removed: with `<b {{...props}} class='c'>`, `b.foo` is still reported as unused.

**A related bug that would have kept `.foo` from applying**
- Svelte's scoping class was added as a `class` attribute after the spread, so it overwrote the `class` coming from `props`. The element ended up with only `svelte-xyz` and no `foo`. This also happened in the default `cascade: true` mode.
- Elements with a spread now get the scoping class added to whatever class they end up with, on first render and after each update. This uses a small new `addClass` helper in `src/shared/dom.js`.
- Server-side rendering does the same in its `__spread` function.

**Tests added**
- **CSS samples:**
  - the issue's exact example
  - missing props
  - cascade mode
  - id, attribute and descendant selectors
  - attribute order
- **Runtime sample:** checks that the scoping class survives when `props` changes.
~~~

Session completed.
