# sveltejs__svelte-738

Local evaluation result: resolved.

Submitted patch SHA-256: `0fab6257472579265fcb7faaea73296ffbbb38f936f6c1cd1ec8aa239b56ab9c`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -60; ls . src src/* test test/css test/css/samples test/validator/samples; cat src/css/*.ts
~~~

**Result 1**

~~~
exit code 0, 0.3s
ae060cf Merge pull request #737 from sveltejs/update-deps
f7738fe Merge pull request #735 from sveltejs/gh-643
a7876c7 Merge pull request #736 from sveltejs/typescript-fixes
ac3c108 use Records to remove TS errors
0da8b3e remove node 4 from build matrix
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.27.0",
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
    "prepublishOnly": "npm run build && npm run lint",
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
    "@types/node": "^8.0.17",
    "acorn": "^5.1.1",
    "chalk": "^2.0.1",
    "codecov": "^2.2.0",
    "console-group": "^0.3.2",
    "css-tree": "1.0.0-alpha16",
    "eslint": "^4.3.0",
    "eslint-plugin-html": "^3.0.0",
    "eslint-plugin-import": "^2.2.0",
    "estree-walker": "^0.5.0",
    "glob": "^7.1.1",
    "jsdom": "^11.1.0",
    "locate-character": "^2.0.0",
    "magic-string": "^0.22.3",
    "mocha": "^3.2.0",
    "node-resolve": "^1.3.3",
    "nyc": "^11.1.0",
    "prettier": "^1.4.1",
src/index.ts
src/interfaces.ts

.:
CHANGELOG.md
LICENSE
README.md
appveyor.yml
mocha.coverage.opts
mocha.opts
node_modules
package-lock.json
package.json
rollup.config.js
src
test
tsconfig.json
yarn.lock

src:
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
server-side-rendering
shared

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
deindent.ts
flattenReference.ts
getCodeFrame.ts
getObject.ts
getTailSnippet.ts
globalWhitelist.ts
isReference.ts
isVoidElementName.ts
namespaces.ts
patterns.ts
removeNode.ts
reservedNames.ts
spaces.ts
stringify.ts
trim.ts

src/validate:
html
index.ts
js
utils

test:
create
css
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

test/css:
index.js
samples

test/css/samples:
basic
cascade-false
cascade-false-global
cascade-false-global-keyframes
cascade-false-keyframes
cascade-false-pseudo-element
cascade-false-universal-selector
keyframes
media-query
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
universal-selector
unused-selector
unused-selector-ternary

test/validator/samples:
binding-input-checked
binding-input-static-type
binding-invalid
binding-invalid-on-element
component-cannot-be-called-state
css-invalid-global
css-invalid-global-placement
event-handler-ref
event-handler-ref-invalid
export-default-duplicated
export-default-must-be-object
helper-clash-context
helper-purity-check-needs-arguments
helper-purity-check-no-this
helper-purity-check-this-get
helper-purity-check-uses-arguments
method-arrow-no-this
method-arrow-this
method-nonexistent
method-nonexistent-helper
missing-component
named-export
namespace-invalid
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
textarea-value-children
transition-duplicate-in
transition-duplicate-in-transition
transition-duplicate-out
transition-duplicate-out-transition
transition-duplicate-transition
transition-duplicate-transition-in
transition-duplicate-transition-out
transition-missing
window-binding-invalid
window-binding-invalid-innerwidth
window-binding-invalid-value
window-binding-invalid-width
window-event-invalid
import MagicString from 'magic-string';
import { gatherPossibleValues, UNKNOWN } from './gatherPossibleValues';
import { Validator } from '../validate/index';
import { Node } from '../interfaces';

e
...[6291 characters omitted]...
.combinator = combinator;
		this.global = false;
		this.selectors = [];

		this.start = null;
		this.end = null;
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
}import MagicString from 'magic-string';
import { walk } from 'estree-walker';
import { getLocator } from 'locate-character';
import Selector from './Selector';
import getCodeFrame from '../utils/getCodeFrame';
import { Validator } from '../validate/index';
import { Node, Parsed, Warning } from '../interfaces';

class Rule {
	selectors: Selector[];
	declarations: Declaration[];
	node: Node;
	parent: Atrule;

	constructor(node: Node, parent: Atrule) {
		this.node = node;
		this.parent = parent;
		this.selectors = node.selector.children.map((node: Node) => new Selector(node));
		this.declarations = node.block.children.map((node: Node) => new Declaration(node));

		if (parent) parent.rules.push(this);
	}

	apply(node: Node, stack: Node[]) {
		this.selectors.forEach(selector => selector.apply(node, stack)); // TODO move the logic in here?
	}

	isUsed() {
		if (this.parent && this.parent.node.type === 'Atrule' && this.parent.node.name === 'keyframes') return true;
		return this.selectors.some(s => s.used);
	}

	minify(code: MagicString, cascade: boolean) {
		let c = this.node.start;
		this.selectors.forEach((selector, i) => {
			if (cascade || selector.used) {
				const separator = i > 0 ? ',' : '';
				if ((selector.node.start - c) > separator.length) {
					code.overwrite(c, selector.node.start, separator);
				}

				selector.minify(code);
				c = selector.node.end;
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

		const attr = `[${id}]`;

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
}

class Declaration {
	node: Node;

	constructor(node: Node) {
		this.node = node;
	}

	transform(code: MagicString, keyframes: Map<string, string>) {
		const property = this.node.property.toLowerCase();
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
		const c = this.node.start + this.node.property.length;
		const first = this.node.value.children[0];

		if (first.start - c > 1) {
			code.overwrite(c, first.start, ':');
		}
	}
}

class Atrule {
	node: Node;
	rules: Rule[];

	constructor(node: Node) {
		this.node = node;
		this.rules = [];
	}

	isUsed() {
		return true; // TODO
	}

	minify(code: MagicString, cascade: boolean) {
		if (this.node.name === 'media') {
			let c = this.node.start + 6;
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
		}

		// TODO other atrules

		if (this.node.block) {
			let c = this.node.block.start + 1;

			this.rules.forEach(rule => {
				if (cascade || rule.isUsed()) {
					code.remove(c, rule.node.start);
					rule.minify(code, cascade);
					c = rule.node.end;
				}
			});

			code.remove(c, this.node.block.end - 1);
		}
	}

	transform(code: MagicString, id: string, keyframes: Map<string, string>) {
		if (this.node.name !== 'keyframes') return;

		this.node.expression.children.forEach((expression: Node) => {
			if (expression.type === 'Identifier') {
				if (expression.name.startsWith('-global-')) {
					code.remove(expression.start, expression.start + 8);
				} else {
					const newName = `${id}-${expression.name}`;
					code.overwrite(expression.start, expression.end, newName);
					keyframes.set(expression.name, newName);
				}
			}
		});
	}
}

const keys = {};

export default class Stylesheet {
	source: string;
	parsed: Parsed;
	cascade: boolean;
	filename: string;

	hasStyles: boolean;
	id: string;

	nodes: (Rule|Atrule)[];
	rules: Rule[];
	atrules: Atrule[];

	constructor(source: string, parsed: Parsed, filename: string, cascade: boolean) {
		this.source = source;
		this.parsed = parsed;
		this.cascade = cascade;
		this.filename = filename;

		this.id = `svelte-${parsed.hash}`;

		this.nodes = [];
		this.rules = [];
		this.atrules = [];

		if (parsed.css && parsed.css.children.length) {
			this.hasStyles = true;

			const stack: Atrule[] = [];
			let currentAtrule: Atrule = null;

			walk(this.parsed.css, {
				enter: (node: Node) => {
					if (node.type === 'Atrule') {
						const atrule = currentAtrule = new Atrule(node);
						stack.push(atrule);

						this.nodes.push(atrule);
						this.atrules.push(atrule);
					}

					if (node.type === 'Rule') {
						// TODO this is a bit confusing. Don't have a separate
						// array of rules, just transform top-level nodes and
						// let them worry about their children
						const rule = new Rule(node, currentAtrule);

						this.rules.push(rule);

						if (!currentAtrule) {
							this.nodes.push(rule);
						}
					}
				},

				leave: (node: Node) => {
					if (node.type === 'Atrule') {
						stack.pop();
						currentAtrule = stack[stack.length - 1];
					}
				}
			});
		} else {
			this.hasStyles = false;
		}
	}

	apply(node: Node, stack: Node[]) {
		if (!this.hasStyles) return;

		if (this.cascade) {
			if (stack.length === 0) node._needsCssAttribute = true;
			return;
		}

		for (let i = 0; i < this.rules.length; i += 1) {
			const rule = this.rules[i];
			rule.apply(node, stack);
		}
	}

	render(cssOutputFilename: string) {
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

		// TODO all transform/minify in single pass. The mutation of
		// `keyframes` here is confusing
		const keyframes = new Map();
		this.atrules.forEach((atrule: Atrule) => {
			atrule.transform(code, this.id, keyframes);
		});

		this.rules.forEach((rule: Rule) => {
			rule.transform(code, this.id, keyframes, this.cascade);
		});

		let c = 0;
		this.nodes.forEach(node => {
			if (this.cascade || node.isUsed()) {
				code.remove(c, node.node.start);
				node.minify(code, this.cascade);
				c = node.node.end;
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
		this.rules.forEach(rule => {
			rule.selectors.forEach(selector => {
				selector.validate(validator);
			});
		});
	}

	warnOnUnusedSelectors(onwarn: (warning: Warning) => void) {
		if (this.cascade) return;

		let locator;

		this.rules.forEach((rule: Rule) => {
			rule.selectors.forEach(selector => {
				if (!selector.used) {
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
				}
			});
		});
	}
}import { Node } from '../interfaces';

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
}
~~~

#### 2. bash

~~~
cd /testbed; cat test/css/index.js; grep -rn "ref:\|'Ref'\|svelte-\|_needsCssAttribute\|cssAttribute" src test/*/*.js --include=*.ts --include=*.js | head -60; cat src/validate/css/*.ts src/parse/read/style.ts
~~~

**Result 2**

~~~
exit code 1, 0.2s
import assert from "assert";
import * as fs from "fs";
import { env, normalizeHtml, svelte } from "../helpers.js";

function tryRequire(file) {
	try {
		const mod = require(file);
		return mod.default || mod;
	} catch (err) {
		if (err.code !== "MODULE_NOT_FOUND") throw err;
		return null;
	}
}

function normalizeWarning(warning) {
	warning.frame = warning.frame.replace(/^\n/, '').replace(/^\t+/gm, '').replace(/\s+$/gm, '');
	delete warning.filename;
	delete warning.toString;
	return warning;
}

describe("css", () => {
	fs.readdirSync("test/css/samples").forEach(dir => {
		if (dir[0] === ".") return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);
		const skip = /\.skip/.test(dir);

		if (solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(solo ? it.only : skip ? it.skip : it)(dir, () => {
			const config = tryRequire(`./samples/${dir}/_config.js`) || {};
			const input = fs
				.readFileSync(`test/css/samples/${dir}/input.html`, "utf-8")
				.replace(/\s+$/, "");

			const expectedWarnings = (config.warnings || []).map(normalizeWarning);
			const domWarnings = [];
			const ssrWarnings = [];

			const dom = svelte.compile(input, Object.assign(config, {
				format: 'iife',
				name: 'SvelteComponent',
				onwarn: warning => {
					domWarnings.push(warning);
				}
			}));

			const ssr = svelte.compile(input, Object.assign(config, {
				format: 'iife',
				generate: 'ssr',
				name: 'SvelteComponent',
				onwarn: warning => {
					ssrWarnings.push(warning);
				}
			}));

			assert.equal(dom.css, ssr.css);

			assert.deepEqual(domWarnings.map(normalizeWarning), ssrWarnings.map(normalizeWarning));
			assert.deepEqual(domWarnings.map(normalizeWarning), expectedWarnings);

			fs.writeFileSync(`test/css/samples/${dir}/_actual.css`, dom.css);
			const expected = {
				html: read(`test/css/samples/${dir}/expected.html`),
				css: read(`test/css/samples/${dir}/expected.css`)
			};

			assert.equal(dom.css.replace(/svelte-\d+/g, 'svelte-xyz'), expected.css);

			// verify that the right elements have scoping selectors
			if (expected.html !== null) {
				const window = env();

				const Component = eval(`(function () { ${dom.code}; return SvelteComponent; }())`);
				const target = window.document.querySelector("main");

				new Component({ target, data: config.data });
				const html = target.innerHTML;

				fs.writeFileSync(`test/css/samples/${dir}/_actual.html`, html);

				// dom
				assert.equal(
					normalizeHtml(window, html).replace(/svelte-\d+/g, 'svelte-xyz'),
					normalizeHtml(window, expected.html)
				);

				// ssr
				const component = eval(`(function () { ${ssr.code}; return SvelteComponent; }())`);

				assert.equal(
					normalizeHtml(window, component.render(config.data)).replace(/svelte-\d+/g, 'svelte-xyz'),
					normalizeHtml(window, expected.html)
				);
			}
		});
	});
});

function read(file) {
	try {
		return fs.readFileSync(file, 'utf-8');
	} catch(err) {
		return null;
	}
}src/validate/html/validateElement.ts:19:		if (attribute.type === 'Ref') {
src/css/Selector.ts:34:			// add svelte-123xyz attribute to outermost and innermost
src/css/Selector.ts:36:			node._needsCssAttribute = true;
src/css/Selector.ts:37:			if (stack[0] && this.node.children.find(isDescendantSelector)) stack[0]._needsCssAttribute = true;
src/css/Stylesheet.ts:218:		this.id = `svelte-${parsed.hash}`;
src/css/Stylesheet.ts:270:			if (stack.length === 0) node._needsCssAttribute = true;
src/generators/server-side-rendering/visitors/Element.ts:59:	if (node._needsCssAttribute) {
src/generators/dom/visitors/Element/lookup.ts:110:	href: { appliesTo: ['a', 'area', 'base', 'link'] },
src/generators/dom/visitors/Element/Element.ts:85:	if (node._needsCssAttribute) {
src/parse/state/tag.ts:264:	if (/^ref:/.test(name)) {
src/parse/state/tag.ts:268:			type: 'Ref',
test/css/index.js:72:			assert.equal(dom.css.replace(/svelte-\d+/g, 'svelte-xyz'), expected.css);
test/css/index.js:88:					normalizeHtml(window, html).replace(/svelte-\d+/g, 'svelte-xyz'),
test/css/index.js:96:					normalizeHtml(window, component.render(config.data)).replace(/svelte-\d+/g, 'svelte-xyz'),
/usr/bin/cat: 'src/validate/css/*.ts': No such file or directory
import parse from 'css-tree/lib/parser/index.js';
import walk from 'css-tree/lib/utils/walk.js';
import { Parser } from '../index';
import { Node } from '../../interfaces';

export default function readStyle(parser: Parser, start: number, attributes: Node[]) {
	const contentStart = parser.index;
	const styles = parser.readUntil(/<\/style>/);
	const contentEnd = parser.index;

	let ast;

	try {
		ast = parse(styles, {
			positions: true,
			offset: contentStart,
		});
	} catch (err) {
		if (err.name === 'CssSyntaxError') {
			parser.error(err.message, err.offset);
		} else {
			throw err;
		}
	}

	// tidy up AST
	walk.all(ast, (node: Node) => {
		if (node.loc) {
			node.start = node.loc.start.offset;
			node.end = node.loc.end.offset;
			delete node.loc;
		}
	});

	parser.eat('</style>', true);
	const end = parser.index;

	return {
		start,
		end,
		attributes,
		children: JSON.parse(JSON.stringify(ast.children)),
		content: {
			start: contentStart,
			end: contentEnd,
			styles,
		},
	};
}

~~~

#### 3. bash

~~~
cd /testbed; cat src/css/Selector.ts; cat src/generators/server-side-rendering/visitors/Element.ts; sed -n 60,130p src/generators/dom/visitors/Element/Element.ts; cat src/generators/dom/visitors/Element/Ref.ts; sed -n 250,290p src/parse/state/tag.ts; git diff | head -40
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
		const applies = selectorAppliesTo(this.localBlocks.slice(), node, stack.slice());

		if (applies) {
			this.used = true;

			// add svelte-123xyz attribute to outermost and innermost
			// elements — no need to add it to intermediate elements
			node._needsCssAttribute = true;
			if (stack[0] && this.node.children.find(isDescendantSelector)) stack[0]._needsCssAttribute = true;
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

				return;
			}
		}

		this.blocks.forEach((block, i) => {
			if (block.global) {
				const selector = block.selectors[0];
				const first = selector.children[0];
				const last = selector.children[selector.children.length - 1];
				code.remove(selector.start, first.start).remove(last.end, selector.end);
			} else if (i === 0 || i === this.blocks.length - 1) {
				encapsulateBlock(block);
			}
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

function selectorAppliesTo(blocks: Block[], node: Node, stack: Node[]): boolean {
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
			if (!attributeMatches(node, selector.name.name, selector.value && unquote(selector.value.value), selector.operator, selector.flags)) return false;
		}

		else if (selector.type === 'TypeSelector') {
			if (node.name !== selector.name && selector.name !== '*') return false;
		}

		else {
			// bail. TODO figure out what these could be
			return true;
		}
	}

	if (block.combinator) {
		if (block.combinator.type === 'WhiteSpace') {
			while (stack.length) {
				if (selectorAppliesTo(blocks.slice(), stack.pop(), stack)) {
					return true;
				}
			}

			return false;
		} else if (block.combinator.name === '>') {
			return selectorAppliesTo(blocks, stack.pop(), stack);
		}

		// TODO other combinators
		return true;
	}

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

	const pattern = operators[operator](expectedValue, caseInsensitive ? 'i' : '');
	const value = attr.value[0];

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

function unquote(str: string) {
	if (str[0] === str[str.length - 1] && str[0] === "'" || str[0] === '"') {
		return str.slice(1, str.length - 1);
	}
}

class Block {
	global: boolean;
	combinator: Node;
	selectors: Node[]
	start: number;
	end: number;

	constructor(combinator: Node) {
		this.combinator = combinator;
		this.global = false;
		this.selectors = [];

		this.start = null;
		this.end = null;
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
}import visitComponent from './Component';
import isVoidElementName from '../../../utils/isVoidElementName';
import visit from '../visit';
import visitWindow from './meta/Window';
import { SsrGenerator } from '../index';
import Block from '../Block';
import { Node } from '../../../interfaces';

const meta = {
	':Window': visitWindow,
};

function stringifyAttributeValue(block: Block, chunks: Node[]) {
	return chunks
		.map((chunk: Node) => {
			if (chunk.type === 'Text') {
				return chunk.data;
			}

			const { snippet } = block.contextualise(chunk.expression);
			return '${' + snippet + '}';
		})
		.join('');
}

export default function visitElement(
	generator: SsrGenerator,
	block: Block,
	node: Node
) {
	if (node.name in meta) {
		return meta[node.name](generator, block, node);
	}

	if (generator.components.has(node.name) || node.name === ':Self') {
		visitComponent(generator, block, node);
		return;
	}

	let openingTag = `<${node.name}`;
	let textareaContents; // awkward special case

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
	}

	openingTag += '>';

	generator.append(openingTag);

	if (node.name === 'textarea' && textareaContents !== undefined) {
		generator.append(textareaContents);
	} else {
		generator.elementDepth += 1;

		node.children.forEach((child: Node) => {
			visit(generator, block, child);
		});

		generator.elementDepth -= 1;
	}

	if (!isVoidElementName(node.name)) {
		generator.append(`</${node.name}>`);
	}
}
		)};`
	);

	if (generator.hydratable) {
		block.builders.claim.addBlock(deindent`
			${name} = ${getClaimStatement(
			generator,
			childState.namespace,
			state.parentNodes,
			node
		)};
			var ${childState.parentNodes} = @children( ${name} );
		`);
	}

	if (state.parentNode) {
		block.builders.mount.addLine(
			`@appendNode( ${name}, ${state.parentNode} );`
		);
	} else {
		block.builders.mount.addLine(`@insertNode( ${name}, #target, anchor );`);
	}

	// add CSS encapsulation attribute
	// TODO add a helper for this, rather than repeating it
	if (node._needsCssAttribute) {
		generator.needsEncapsulateHelper = true;
		block.builders.hydrate.addLine(
			`@encapsulateStyles( ${name} );`
		);
	}

	function visitAttributesAndAddProps() {
		let intro;
		let outro;

		node.attributes
			.sort((a: Node, b: Node) => order[a.type] - order[b.type])
			.forEach((attribute: Node) => {
				if (attribute.type === 'Transition') {
					if (attribute.intro) intro = attribute;
					if (attribute.outro) outro = attribute;
					return;
				}

				visitors[attribute.type](generator, block, childState, node, attribute);
			});

		if (intro || outro)
			addTransitions(generator, block, childState, node, intro, outro);

		if (childState.allUsedContexts.length || childState.usesComponent) {
			const initialProps: string[] = [];
			const updates: string[] = [];

			if (childState.usesComponent) {
				initialProps.push(`component: #component`);
			}

			childState.allUsedContexts.forEach((contextName: string) => {
				if (contextName === 'state') return;

				const listName = block.listNames.get(contextName);
				const indexName = block.indexNames.get(contextName);

				initialProps.push(
					`${listName}: ${listName},\n${indexName}: ${indexName}`
				);
				updates.push(
					`${name}._svelte.${listName} = ${listName};\n${name}._svelte.${indexName} = ${indexName};`
				);
import deindent from '../../../../utils/deindent';
import { DomGenerator } from '../../index';
import Block from '../../Block';
import { Node } from '../../../../interfaces';
import { State } from '../../interfaces';

export default function visitRef(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	attribute: Node
) {
	const name = attribute.name;

	block.builders.mount.addLine(
		`#component.refs.${name} = ${state.parentNode};`
	);

	block.builders.destroy.addLine(deindent`
		if ( #component.refs.${name} === ${state.parentNode} ) #component.refs.${name} = null;
	`);

	generator.usesRefs = true; // so this component.refs object is created
}
	}

	uniqueNames.add(name);

	parser.allowWhitespace();

	if (/^on:/.test(name)) {
		return readEventHandlerDirective(parser, start, name.slice(3), parser.eat('='));
	}

	if (/^bind:/.test(name)) {
		return readBindingDirective(parser, start, name.slice(5));
	}

	if (/^ref:/.test(name)) {
		return {
			start,
			end: parser.index,
			type: 'Ref',
			name: name.slice(4),
		};
	}

	const match = /^(in|out|transition):/.exec(name);
	if (match) {
		return readTransitionDirective(
			parser,
			start,
			name.slice(match[0].length),
			match[1]
		);
	}

	let value;

	// :foo is shorthand for foo='{{foo}}'
	if (/^:\w+$/.test(name)) {
		name = name.slice(1);
		value = getShorthandValue(start + 1, name);
	} else {
		value = parser.eat('=') ? readAttributeValue(parser) : true;
diff --git a/package.json b/package.json
index ece5b03..7bec301 100644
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
index 7eae474..318fa4a 100644
--- a/yarn.lock
+++ b/yarn.lock
@@ -3,2931 +3,3144 @@


 "@types/mocha@^2.2.41":
-  version "2.2.41"
-  resolved "https://registry.yarnpkg.com/@types/mocha/-/mocha-2.2.41.tgz#e27cf0817153eb9f2713b2d3f6c68f1e1c3ca608"
+  "integrity" "sha512-hJml0RXXC7KqYvN+tzZCDXb3FU5Nm15o3ghe9MFaVH1gHe8U5P7llRyIjTljrT+R+hrHEpVTM51EiQp16Pzs7g=="
+  "resolved" "https://registry.npmjs.org/@types/mocha/-/mocha-2.2.41.tgz"
+  "version" "2.2.41"

 "@types/node@^6.0.46":
-  version "6.0.85"
-  resolved "https://registry.yarnpkg.com/@types/node/-/node-6.0.85.tgz#ec02bfe54a61044f2be44f13b389c6a0e8ee05ae"
+  "integrity" "sha512-6qLZpfQFO/g5Ns2e7RsW6brk0Q6Xzwiw7kVVU/XiQNOiJXSojhX76GP457PBYIsNMH2WfcGgcnZB4awFDHrwpA=="
+  "resolved" "https://registry.npmjs.org/@types/node/-/node-6.0.85.tgz"
+  "version" "6.0.85"

 "@types/node@^8.0.17":
-  version "8.0.17"
-  resolved "https://registry.yarnpkg.com/@types/node/-/node-8.0.17.tgz#677bc8c118cfb76013febb62ede1f31d2c7222a1"
-
-abab@^1.0.3:
-  version "1.0.3"

~~~

#### 4. bash

~~~
cd /testbed; for d in cascade-false-pseudo-element omit-scoping-attribute-id unused-selector omit-scoping-attribute-descendant universal-selector; do head -50 test/css/samples/$d/*; done; ls -d test/parser/samples/*css* test/parser/samples/*ref*; cat test/parser/samples/css/*; cat test/parser/index.js; git log --stat -5 -- src/css src/parse/read/style.ts test/css | grep -v package | head -80; head -20 CHANGELOG.md; grep -rln "\bref:" test/*/samples README.md; ls node_modules/estree-walker/; grep -rn "\.css\b" src --include=*.ts
~~~

**Result 4**

~~~
exit code 0, 0.4s
==> test/css/samples/cascade-false-pseudo-element/_config.js <==
export default {
	cascade: false
};
==> test/css/samples/cascade-false-pseudo-element/expected.css <==
span[svelte-xyz]::after{content:'i am a pseudo-element'}span[svelte-xyz]:first-child{color:red}span[svelte-xyz]:last-child::after{color:blue}
==> test/css/samples/cascade-false-pseudo-element/input.html <==
<span></span>

<style>
	span::after {
		content: 'i am a pseudo-element';
	}

	span:first-child {
		color: red;
	}

	span:last-child::after {
		color: blue;
	}
</style>==> test/css/samples/omit-scoping-attribute-id/_config.js <==
export default {
	cascade: false
};
==> test/css/samples/omit-scoping-attribute-id/expected.css <==
#foo[svelte-xyz]{color:red}
==> test/css/samples/omit-scoping-attribute-id/expected.html <==
<div svelte-xyz="" id="foo"></div>
<div id="bar"></div>
==> test/css/samples/omit-scoping-attribute-id/input.html <==
<div id='foo'></div>
<div id='bar'></div>

<style>
	#foo {
		color: red;
	}
</style>==> test/css/samples/unused-selector/_config.js <==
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
.foo[svelte-xyz]{color:red}
==> test/css/samples/unused-selector/expected.html <==
<div svelte-xyz="" class="foo"></div>
==> test/css/samples/unused-selector/input.html <==
<div class='foo'></div>

<style>
	.foo {
		color: red;
	}

	.bar {
		color: blue;
	}
</style>==> test/css/samples/omit-scoping-attribute-descendant/_config.js <==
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
==> test/css/samples/omit-scoping-attribute-descendant/expected.css <==

==> test/css/samples/omit-scoping-attribute-descendant/expected.html <==
<div><section><p>this is not styled</p></section></div>
==> test/css/samples/omit-scoping-attribute-descendant/input.html <==
<div>
	<section>
		<p>this is not styled</p>
	</section>
</div>

<style>
	div > p {
		color: red;
	}
</style>==> test/css/samples/universal-selector/expected.css <==
[svelte-xyz],[svelte-xyz] *{color:red}
==> test/css/samples/universal-selector/input.html <==
<div></div>

<style>
	* {
		color: red;
	}
</style>test/parser/samples/css
test/parser/samples/error-css
test/parser/samples/error-self-reference
test/parser/samples/refs
test/parser/samples/self-reference
<div>foo</div>

<style>
	div {
		color: red;
	}
</style>
{
	"hash": 1147407419,
	"html": {
		"start": 0,
		"end": 14,
		"type": "Fragment",
		"children": [
			{
				"start": 0,
				"end": 14,
				"type": "Element",
				"name": "div",
				"attributes": [],
				"children": [
					{
						"start": 5,
						"end": 8,
						"type": "Text",
						"data": "foo"
					}
				]
			},
			{
				"start": 14,
				"end": 16,
				"type": "Text",
				"data": "\n\n"
			}
		]
	},
	"css": {
		"start": 16,
		"end": 56,
		"attributes": [],
		"children": [
			{
				"type": "Rule",
				"selector": {
					"type": "SelectorList",
					"children": [
						{
							"type": "Selector",
							"children": [
								{
									"type": "TypeSelector",
									"name": "div",
									"start": 25,
									"end": 28
								}
							],
							"start": 25,
							"end": 28
						}
					],
					"start": 25,
					"end": 28
				},
				"block": {
					"type": "Block",
					"children": [
						{
							"type": "Declaration",
							"important": false,
							"property": "color",
							"value": {
								"type": "Value",
								"children": [
									{
										"type": "Identifier",
										"name": "red",
										"start": 40,
										"end": 43
									}
								],
								"start": 39,
								"end": 43
							},
							"start": 33,
							"end": 43
						}
					],
					"start": 29,
					"end": 47
				},
				"start": 25,
				"end": 47
			}
		],
		"content": {
			"start": 23,
			"end": 48,
			"styles": "\n\tdiv {\n\t\tcolor: red;\n\t}\n"
		}
	},
	"js": null
}import assert from 'assert';
import fs from 'fs';
import { svelte } from '../helpers.js';

describe('parse', () => {
	fs.readdirSync('test/parser/samples').forEach(dir => {
		if (dir[0] === '.') return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo$/.test(dir);

		if (solo && process.env.CI) {
			throw new Error(
				`Forgot to remove '.solo' from test parser/samples/${dir}`
			);
		}

		(solo ? it.only : it)(dir, () => {
			const input = fs
				.readFileSync(`test/parser/samples/${dir}/input.html`, 'utf-8')
				.replace(/\s+$/, '');

			try {
				const actual = svelte.parse(input);
				fs.writeFileSync(
					`test/parser/samples/${dir}/_actual.json`,
					JSON.stringify(actual, null, '\t')
				);
				const expected = require(`./samples/${dir}/output.json`);

				assert.deepEqual(actual.html, expected.html);
				assert.deepEqual(actual.css, expected.css);
				assert.deepEqual(actual.js, expected.js);
			} catch (err) {
				if (err.name !== 'ParseError') throw err;

				try {
					const expected = require(`./samples/${dir}/error.json`);

					assert.equal(err.message, expected.message);
					assert.deepEqual(err.loc, expected.loc);
					assert.equal(err.pos, expected.pos);
				} catch (err2) {
					throw err2.code === 'MODULE_NOT_FOUND' ? err : err2;
				}
			}
		});
	});

	it('handles errors with options.onerror', () => {
		let errored = false;

		svelte.compile(`<h1>unclosed`, {
			onerror(err) {
				errored = true;
				assert.equal(err.message, `<h1> was left open`);
			}
		});

		assert.ok(errored);
	});

	it('throws without options.onerror', () => {
		assert.throws(() => {
			svelte.compile(`<h1>unclosed`);
		}, /<h1> was left open/);
	});

	it('includes AST in svelte.compile output', () => {
		const dir = fs.readdirSync('test/parser/samples')[0];
		const source = fs.readFileSync(`test/parser/samples/${dir}/input.html`, 'utf-8');

		const { ast } = svelte.compile(source);
		const parsed = svelte.parse(source);
		assert.deepEqual(ast, parsed);
	});
});
commit ae060cfa3b228ff2d1646e60700e77aace1e4780
Merge: f7738fe 0da8b3e
Author: [author removed]
Date:   Thu Aug 3 22:14:29 2017 -0400

    Merge pull request #737 from sveltejs/update-deps

    [WIP] Update dependencies etc

commit 46cb2a4da3bbd14485d85e9658174889a61531cf
Author: [author removed]
Date:   Sat Jul 29 22:26:22 2017 -0400

    update jsdom

 test/css/index.js | 36 ++++++++++++++++++------------------
 1 file changed, 18 insertions(+), 18 deletions(-)

commit aa59dafb8122df0c9218644089248c6333b06693
Author: [author removed]
Date:   Sat Jul 29 21:55:12 2017 -0400

    more TS fixes

 src/parse/read/style.ts | 5 +++--
 1 file changed, 3 insertions(+), 2 deletions(-)

commit 4daa57c67b5f45a64b5c0f3ebb3df3b6d6ee152c
Author: [author removed]
Date:   Sat Jul 29 20:01:23 2017 -0400

    optimise for ternary expressions when excluding unused css (#696)

 src/css/Selector.ts                                | 19 +++++++++++++----
 src/css/gatherPossibleValues.ts                    | 18 ++++++++++++++++
 test/css/index.js                                  |  2 +-
 .../css/samples/unused-selector-ternary/_config.js | 24 ++++++++++++++++++++++
 .../samples/unused-selector-ternary/expected.css   |  1 +
 .../samples/unused-selector-ternary/expected.html  |  1 +
 .../css/samples/unused-selector-ternary/input.html | 15 ++++++++++++++
 test/css/samples/unused-selector/warnings.json     | 10 ---------
 8 files changed, 75 insertions(+), 15 deletions(-)

commit 7b1299904be5d5e8de5023bcc659e02258811947
Author: [author removed]
Date:   Sat Jul 29 15:51:15 2017 -0400

    minify css and remove unused styles (#697)

 src/css/Selector.ts                                |  63 +++++---
 src/css/Stylesheet.ts                              | 166 ++++++++++++++++++---
 test/css/index.js                                  |   2 +-
 test/css/samples/basic/expected.css                |   5 +-
 .../cascade-false-global-keyframes/expected.css    |  14 +-
 test/css/samples/cascade-false-global/expected.css |  13 +-
 .../samples/cascade-false-keyframes/expected.css   |  14 +-
 .../cascade-false-pseudo-element/expected.css      |  13 +-
 .../cascade-false-universal-selector/expected.css  |   5 +-
 test/css/samples/cascade-false/expected.css        |  13 +-
 test/css/samples/keyframes/expected.css            |  10 +-
 test/css/samples/media-query/expected.css          |   7 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../expected.css                                   |   5 +-
 .../omit-scoping-attribute-descendant/expected.css |   4 -
 .../omit-scoping-attribute-global/expected.css     |   5 +-
 .../samples/omit-scoping-attribute-id/expected.css |   5 +-
# Svelte changelog

## 1.27.0

* Minify CSS and remove unused styles ([#697](https://github.com/sveltejs/svelte/issues/697))
* Optimize ternary expressions when excluding unused CSS ([#696](https://github.com/sveltejs/svelte/issues/696))
* Clear refs after `ondestroy` callbacks fire ([#706](https://github.com/sveltejs/svelte/issues/706))
* Prevent certain forms of component binding blowback ([#721](https://github.com/sveltejs/svelte/issues/721))
* Use helper to encapsulate styles ([#375](https://github.com/sveltejs/svelte/issues/375))
* Event propagation shorthand — `on:foo` equals `on:foo='fire("foo", event)` ([#638](https://github.com/sveltejs/svelte/issues/638))
* Allow `refs.*` in event handlers, and validate them ([#686](https://github.com/sveltejs/svelte/issues/686))

## 1.26.2

* Unescape `#` characters ([#722](https://github.com/sveltejs/svelte/issues/722))

## 1.26.1

* Fix select binding regression  ([#724](https://github.com/sveltejs/svelte/issues/724))

test/hydration/samples/element-ref/main.html
test/parser/samples/refs/input.html
test/runtime/samples/transition-js-if-else-block-outro/main.html
test/runtime/samples/transition-js-if-else-block-dynamic-outro/main.html
test/runtime/samples/autofocus/main.html
test/runtime/samples/observe-component-ignores-irrelevant-changes/main.html
test/runtime/samples/observe-deferred/main.html
test/runtime/samples/refs/main.html
test/runtime/samples/ondestroy-before-cleanup/Top.html
test/runtime/samples/ondestroy-before-cleanup/main.html
test/runtime/samples/event-handler-removal/main.html
test/runtime/samples/bindings-before-oncreate/main.html
test/runtime/samples/transition-js-if-elseif-block-outro/main.html
test/runtime/samples/binding-select-in-yield/main.html
test/runtime/samples/component-nested-deeper/Level2.html
test/runtime/samples/component-nested-deeper/Level3.html
test/runtime/samples/transition-js-if-else-block-intro/main.html
test/runtime/samples/onrender-chain/main.html
test/runtime/samples/component-ref/main.html
test/runtime/samples/onrender-fires-when-ready-nested/Widget.html
test/runtime/samples/refs-unset/main.html
test/runtime/samples/onrender-fires-when-ready/Widget.html
test/runtime/samples/component-nested-deep/main.html
test/runtime/samples/component-yield-if/main.html
test/server-side-rendering/samples/component-refs/main.html
test/server-side-rendering/samples/component-refs-and-attributes/main.html
test/validator/samples/event-handler-ref-invalid/input.html
test/validator/samples/event-handler-ref/input.html
CHANGELOG.md
README.md
dist
package.json
src
src/validate/index.ts:106:		if (parsed.css) {
src/css/Stylesheet.ts:224:		if (parsed.css && parsed.css.children.length) {
src/css/Stylesheet.ts:230:			walk(this.parsed.css, {
src/css/Stylesheet.ts:287:		walk(this.parsed.css, {
src/generators/server-side-rendering/index.ts:164:				css: components.map( x => x.css ).join( '\\n' ),
src/generators/dom/index.ts:145:	if (generator.stylesheet.hasStyles && options.css !== false) {
src/generators/dom/index.ts:216:				options.css !== false &&
src/parse/index.ts:57:		this.css = null;
src/parse/index.ts:179:		css: parser.css,

~~~

#### 5. bash

~~~
cd /testbed; cat src/validate/html/validateElement.ts | head -60; cat src/validate/index.ts src/validate/html/index.ts; cat mocha.opts; (npm run build && npx mocha --opts mocha.opts) 2>&1 | tail -40; git status --short; cat > /tmp/p.js <<'E'
const parse=require('/testbed/node_modules/css-tree/lib/parser/index.js');
for (const s of ['ref:a{}','ref:a.b:hover > ref:c::before{}','.x ref:a-b{}','ref:foo:hover{}','.x, ref:foo{}',':not(ref:foo){}','ref:not(.a){}','ref:Foo_1{}','ref:$foo{}','ref :a{}','ref:_x{}','REF:x{}','ref::before{}','ref:before{}','@media x{ref:a{color:red}}'])
 try{console.log(s,JSON.stringify(parse(s,{positions:false}),(k,v)=>k==='loc'?undefined:v))}catch(e){console.log(s,'ERR',e.message)}
E
node /tmp/p.js
~~~

**Result 5**

~~~
exit code 0, 31.8s
import validateEventHandler from './validateEventHandler';
import { Validator } from '../index';
import { Node } from '../../interfaces';

export default function validateElement(validator: Validator, node: Node, refs: Map<string, Node[]>, refCallees: Node[]) {
	const isComponent =
		node.name === ':Self' || validator.components.has(node.name);

	if (!isComponent && /^[A-Z]/.test(node.name[0])) {
		// TODO upgrade to validator.error in v2
		validator.warn(`${node.name} component is not defined`, node.start);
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
			} else if (name === 'checked') {
				if (node.name !== 'input') {
					validator.error(
						`'checked' is not a valid binding on <${node.name}> elements`,
						attribute.start
					);
				}

				if (checkTypeAttribute(validator, node) !== 'checkbox') {
					validator.error(
						`'checked' binding can only be used with <input type="checkbox">`,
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
import validateJs from './js/index';
import validateHtml from './html/index';
import { getLocator, Location } from 'locate-character';
import getCodeFrame from '../utils/getCodeFrame';
import CompileError from '../utils/CompileError';
import Stylesheet from '../css/Stylesheet';
import { Node, Parsed, CompileOptions, Warning } from '../interfaces';

class ValidationError extends CompileError {
	constructor(
		message: string,
		template: string,
		index: number,
		filename: string
	) {
		super(message, template, index, filename);
		this.name = 'ValidationError';
	}
}

export class Validator {
	readonly source: string;
	readonly filename: string;

	onwarn: ({}) => void;
	locator?: (pos: number) => Location;

	namespace: string;
	defaultExport: Node;
	properties: Map<string, Node>;
	components: Map<string, Node>;
	methods: Map<string, Node>;
	helpers: Map<string, Node>;
	transitions: Map<string, Node>;

	constructor(parsed: Parsed, source: string, options: CompileOptions) {
		this.source = source;
		this.filename = options.filename;

		this.onwarn = options.onwarn;

		this.namespace = null;
		this.defaultExport = null;

		this.properties = new Map();
		this.components = new Map();
		this.methods = new Map();
		this.helpers = new Map();
		this.transitions = new Map();
	}

	error(message: string, pos: number) {
		throw new ValidationError(message, this.source, pos, this.filename);
	}

	warn(message: string, pos: number) {
		if (!this.locator) this.locator = getLocator(this.source);
		const { line, column } = this.locator(pos);

		const frame = getCodeFrame(this.source, line, column);

		this.onwarn({
			message,
			frame,
			loc: { line: line + 1, column },
			pos,
			filename: this.filename,
			toString: () => `${message} (${line + 1}:${column})\n${frame}`,
		});
	}
}

export default function validate(
	parsed: Parsed,
	source: string,
	stylesheet: Stylesheet,
	options: CompileOptions
) {
	const { onwarn, onerror, name, filename } = options;

	try {
		if (name && !/^[a-zA-Z_$][a-zA-Z_$0-9]*$/.test(name)) {
			const error = new Error(`options.name must be a valid identifier (got '${name}')`);
			throw error;
		}

		if (name && !/^[A-Z]/.test(name)) {
			const message = `options.name should be capitalised`;
			onwarn({
				message,
				filename,
				toString: () => message,
			});
		}

		const validator = new Validator(parsed, source, {
			onwarn,
			name,
			filename,
		});

		if (parsed.js) {
			validateJs(validator, parsed.js);
		}

		if (parsed.css) {
			stylesheet.validate(validator);
		}

		if (parsed.html) {
			validateHtml(validator, parsed.html);
		}
	} catch (err) {
		if (onerror) {
			onerror(err);
		} else {
			throw err;
		}
	}
}
import * as namespaces from '../../utils/namespaces';
import validateElement from './validateElement';
import validateWindow from './validateWindow';
import fuzzymatch from '../utils/fuzzymatch'
import flattenReference from '../../utils/flattenReference';
import { Validator } from '../index';
import { Node } from '../../interfaces';

const svg = /^(?:altGlyph|altGlyphDef|altGlyphItem|animate|animateColor|animateMotion|animateTransform|circle|clipPath|color-profile|cursor|defs|desc|discard|ellipse|feBlend|feColorMatrix|feComponentTransfer|feComposite|feConvolveMatrix|feDiffuseLighting|feDisplacementMap|feDistantLight|feDropShadow|feFlood|feFuncA|feFuncB|feFuncG|feFuncR|feGaussianBlur|feImage|feMerge|feMergeNode|feMorphology|feOffset|fePointLight|feSpecularLighting|feSpotLight|feTile|feTurbulence|filter|font|font-face|font-face-format|font-face-name|font-face-src|font-face-uri|foreignObject|g|glyph|glyphRef|hatch|hatchpath|hkern|image|line|linearGradient|marker|mask|mesh|meshgradient|meshpatch|meshrow|metadata|missing-glyph|mpath|path|pattern|polygon|polyline|radialGradient|rect|set|solidcolor|stop|switch|symbol|text|textPath|title|tref|tspan|unknown|use|view|vkern)$/;

const meta = new Map([[':Window', validateWindow]]);

export default function validateHtml(validator: Validator, html: Node) {
	let elementDepth = 0;

	const refs = new Map();
	const refCallees: Node[] = [];

	function visit(node: Node) {
		if (node.type === 'Element') {
			if (
				elementDepth === 0 &&
				validator.namespace !== namespaces.svg &&
				svg.test(node.name)
			) {
				validator.warn(
					`<${node.name}> is an SVG element – did you forget to add { namespace: 'svg' } ?`,
					node.start
				);
			}

			if (meta.has(node.name)) {
				return meta.get(node.name)(validator, node, refs, refCallees);
			}

			elementDepth += 1;

			validateElement(validator, node, refs, refCallees);
		} else if (node.type === 'EachBlock') {
			if (validator.helpers.has(node.context)) {
				let c = node.expression.end;

				// find start of context
				while (/\s/.test(validator.source[c])) c += 1;
				c += 2;
				while (/\s/.test(validator.source[c])) c += 1;

				validator.warn(
					`Context clashes with a helper. Rename one or the other to eliminate any ambiguity`,
					c
				);
			}
		}

		if (node.children) {
			node.children.forEach(visit);
		}

		if (node.else) {
			visit(node.else);
		}

		if (node.type === 'Element') {
			elementDepth -= 1;
		}
	}

	html.children.forEach(visit);

	refCallees.forEach(callee => {
		const { parts } = flattenReference(callee);
		const ref = parts[1];

		if (refs.has(ref)) {
			// TODO check method is valid, e.g. `audio.stop()` should be `audio.pause()`
		} else {
			const match = fuzzymatch(ref, Array.from(refs.keys()));

			let message = `'refs.${ref}' does not exist`;
			if (match) message += ` (did you mean 'refs.${match}'?)`;

			validator.error(message, callee.start);
		}
	});
}
test/test.js          attributeList: [],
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

  2) runtime binding-select (shared helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:59:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:59:11)
      at processImmediate (node:internal/timers:466:21)



 M package.json
 M yarn.lock
ref:a{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"a","children":null}]}]},"block":{"type":"Block","children":[]}}]}
ref:a.b:hover > ref:c::before{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"a","children":null},{"type":"ClassSelector","name":"b"},{"type":"PseudoClassSelector","name":"hover","children":null},{"type":"Combinator","name":">"},{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"c","children":null},{"type":"PseudoElementSelector","name":"before","children":null}]}]},"block":{"type":"Block","children":[]}}]}
.x ref:a-b{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"ClassSelector","name":"x"},{"type":"WhiteSpace","value":" "},{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"a-b","children":null}]}]},"block":{"type":"Block","children":[]}}]}
ref:foo:hover{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"foo","children":null},{"type":"PseudoClassSelector","name":"hover","children":null}]}]},"block":{"type":"Block","children":[]}}]}
.x, ref:foo{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"ClassSelector","name":"x"}]},{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"foo","children":null}]}]},"block":{"type":"Block","children":[]}}]}
:not(ref:foo){} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"PseudoClassSelector","name":"not","children":[{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"foo","children":null}]}]}]}]}]},"block":{"type":"Block","children":[]}}]}
ref:not(.a){} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"not","children":[{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"ClassSelector","name":"a"}]}]}]}]}]},"block":{"type":"Block","children":[]}}]}
ref:Foo_1{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"Foo_1","children":null}]}]},"block":{"type":"Block","children":[]}}]}
ref:$foo{} ERR Identifier is expected
ref :a{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"WhiteSpace","value":" "},{"type":"PseudoClassSelector","name":"a","children":null}]}]},"block":{"type":"Block","children":[]}}]}
ref:_x{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"_x","children":null}]}]},"block":{"type":"Block","children":[]}}]}
REF:x{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"REF"},{"type":"PseudoClassSelector","name":"x","children":null}]}]},"block":{"type":"Block","children":[]}}]}
ref::before{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoElementSelector","name":"before","children":null}]}]},"block":{"type":"Block","children":[]}}]}
ref:before{} {"type":"StyleSheet","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"before","children":null}]}]},"block":{"type":"Block","children":[]}}]}
@media x{ref:a{color:red}} {"type":"StyleSheet","children":[{"type":"Atrule","name":"media","expression":{"type":"MediaQueryList","children":[{"type":"MediaQuery","children":[{"type":"Identifier","name":"x"}]}]},"block":{"type":"Block","children":[{"type":"Rule","selector":{"type":"SelectorList","children":[{"type":"Selector","children":[{"type":"TypeSelector","name":"ref"},{"type":"PseudoClassSelector","name":"a","children":null}]}]},"block":{"type":"Block","children":[{"type":"Declaration","important":false,"property":"color","value":{"type":"Value","children":[{"type":"Identifier","name":"red"}]}}]}}]}}]}

~~~

#### 6. bash

~~~
cd /testbed; grep -rn "stylesheet\|applyCss\|setAttribute\|encapsulateHelper\|needsEncapsulate" -i src --include=*.ts --include=*.js | grep -v "^src/css"; grep -n "normalizeHtml" -B25 -A15 test/helpers.js | head -90; cat node_modules/estree-walker/src/estree-walker.js; ls test/js/samples test/hydration/samples; cat test/hydration/samples/element-ref/*; cat test/parser/samples/refs/output.json; cat test/css/samples/cascade-false/*; grep -n "css" -r .gitignore; cat .gitignore
~~~

**Result 6**

~~~
exit code 0, 0.4s
src/index.ts:7:import Stylesheet from './css/Stylesheet';
src/index.ts:48:	const stylesheet = new Stylesheet(source, parsed, options.filename, options.cascade !== false);
src/index.ts:50:	validate(parsed, source, stylesheet, options);
src/index.ts:54:	return compiler(parsed, source, stylesheet, options);
src/validate/index.ts:6:import Stylesheet from '../css/Stylesheet';
src/validate/index.ts:76:	stylesheet: Stylesheet,
src/validate/index.ts:107:			stylesheet.validate(validator);
src/shared/dom.js:50:export function setAttribute(node, attribute, value) {
src/shared/dom.js:51:	node.setAttribute(attribute, value);
src/shared/dom.js:55:	node.setAttributeNS('http://www.w3.org/1999/xlink', attribute, value);
src/shared/transitions.js:42:	if (obj.css && !transitionManager.stylesheet) {
src/shared/transitions.js:45:		transitionManager.stylesheet = style.sheet;
src/shared/transitions.js:146:	stylesheet: null,
src/shared/transitions.js:161:			this.stylesheet.insertRule('@keyframes ' + name + ' ' + rule, this.stylesheet.cssRules.length);
src/shared/transitions.js:192:		} else if (this.stylesheet) {
src/shared/transitions.js:193:			var i = this.stylesheet.cssRules.length;
src/shared/transitions.js:194:			while (i--) this.stylesheet.deleteRule(i);
src/generators/Generator.ts:17:import Stylesheet from '../css/Stylesheet';
src/generators/Generator.ts:54:	stylesheet: Stylesheet;
src/generators/Generator.ts:64:		stylesheet: Stylesheet,
src/generators/Generator.ts:91:		this.stylesheet = stylesheet;
src/generators/Generator.ts:365:		const { css, cssMap } = this.stylesheet.render(options.cssOutputFilename);
src/generators/server-side-rendering/index.ts:3:import Stylesheet from '../../css/Stylesheet';
src/generators/server-side-rendering/index.ts:19:		stylesheet: Stylesheet,
src/generators/server-side-rendering/index.ts:22:		super(parsed, source, name, stylesheet, options);
src/generators/server-side-rendering/index.ts:32:		this.stylesheet.warnOnUnusedSelectors(options.onwarn);
src/generators/server-side-rendering/index.ts:68:	stylesheet: Stylesheet,
src/generators/server-side-rendering/index.ts:73:	const generator = new SsrGenerator(parsed, source, options.name || 'SvelteComponent', stylesheet, options);
src/generators/server-side-rendering/index.ts:89:	const { css, cssMap } = generator.stylesheet.render(options.filename);
src/generators/server-side-rendering/index.ts:132:			${generator.stylesheet.hasStyles &&
src/generators/server-side-rendering/preprocess.ts:64:			generator.stylesheet.apply(node, elementStack);
src/generators/server-side-rendering/visitors/Element.ts:60:		openingTag += ` ${generator.stylesheet.id}`;
src/generators/dom/index.ts:12:import Stylesheet from '../../css/Stylesheet';
src/generators/dom/index.ts:28:	needsEncapsulateHelper: boolean;
src/generators/dom/index.ts:34:		stylesheet: Stylesheet,
src/generators/dom/index.ts:37:		super(parsed, source, name, stylesheet, options);
src/generators/dom/index.ts:43:		this.needsEncapsulateHelper = false;
src/generators/dom/index.ts:53:	stylesheet: Stylesheet,
src/generators/dom/index.ts:58:	const generator = new DomGenerator(parsed, source, options.name || 'SvelteComponent', stylesheet, options);
src/generators/dom/index.ts:70:	generator.stylesheet.warnOnUnusedSelectors(options.onwarn);
src/generators/dom/index.ts:137:	if (generator.needsEncapsulateHelper) {
src/generators/dom/index.ts:140:				@setAttribute( node, '${generator.stylesheet.id}', '' );
src/generators/dom/index.ts:145:	if (generator.stylesheet.hasStyles && options.css !== false) {
src/generators/dom/index.ts:146:		const { css, cssMap } = generator.stylesheet.render(options.filename);
src/generators/dom/index.ts:155:				style.id = '${generator.stylesheet.id}-style';
src/generators/dom/index.ts:215:			${generator.stylesheet.hasStyles &&
src/generators/dom/index.ts:217:				`if ( !document.getElementById( '${generator.stylesheet.id}-style' ) ) @add_css();`}
src/generators/dom/preprocess.ts:340:			generator.stylesheet.apply(node, elementStack);
src/generators/dom/visitors/Element/Attribute.ts:41:		: '@setAttribute';
src/generators/dom/visitors/Element/Element.ts:86:		generator.needsEncapsulateHelper = true;
src/generators/dom/shared.ts:14:	"setAttribute": "function setAttribute(node, attribute, value) {\n\tnode.setAttribute(attribute, value);\n}",
src/generators/dom/shared.ts:15:	"setXlinkAttribute": "function setXlinkAttribute(node, attribute, value) {\n\tnode.setAttributeNS('http://www.w3.org/1999/xlink', attribute, value);\n}",
src/generators/dom/shared.ts:36:	"wrapTransition": "function wrapTransition(component, node, fn, params, intro, outgroup) {\n\tvar obj = fn(node, params);\n\tvar duration = obj.duration || 300;\n\tvar ease = obj.easing || linear;\n\tvar cssText;\n\n\t// TODO share <style> tag between all transitions?\n\tif (obj.css && !transitionManager.stylesheet) {\n\t\tvar style = createElement('style');\n\t\tdocument.head.appendChild(style);\n\t\ttransitionManager.stylesheet = style.sheet;\n\t}\n\n\tif (intro) {\n\t\tif (obj.css && obj.delay) {\n\t\t\tcssText = node.style.cssText;\n\t\t\tnode.style.cssText += obj.css(0);\n\t\t}\n\n\t\tif (obj.tick) obj.tick(0);\n\t}\n\n\treturn {\n\t\tt: intro ? 0 : 1,\n\t\trunning: false,\n\t\tprogram: null,\n\t\tpending: null,\n\t\trun: function(intro, callback) {\n\t\t\tvar program = {\n\t\t\t\tstart: window.performance.now() + (obj.delay || 0),\n\t\t\t\tintro: intro,\n\t\t\t\tcallback: callback\n\t\t\t};\n\n\t\t\tif (obj.delay) {\n\t\t\t\tthis.pending = program;\n\t\t\t} else {\n\t\t\t\tthis.start(program);\n\t\t\t}\n\n\t\t\tif (!this.running) {\n\t\t\t\tthis.running = true;\n\t\t\t\ttransitionManager.add(this);\n\t\t\t}\n\t\t},\n\t\tstart: function(program) {\n\t\t\tcomponent.fire(program.intro ? 'intro.start' : 'outro.start', { node: node });\n\n\t\t\tprogram.a = this.t;\n\t\t\tprogram.b = program.intro ? 1 : 0;\n\t\t\tprogram.delta = program.b - program.a;\n\t\t\tprogram.duration = duration * Math.abs(program.b - program.a);\n\t\t\tprogram.end = program.start + program.duration;\n\n\t\t\tif (obj.css) {\n\t\t\t\tif (obj.delay) node.style.cssText = cssText;\n\n\t\t\t\tprogram.rule = generateRule(\n\t\t\t\t\tprogram.a,\n\t\t\t\t\tprogram.b,\n\t\t\t\t\tprogram.delta,\n\t\t\t\t\tprogram.duration,\n\t\t\t\t\tease,\n\t\t\t\t\tobj.css\n\t\t\t\t);\n\n\t\t\t\ttransitionManager.addRule(program.rule, program.name = '__svelte_' + hash(program.rule));\n\n\t\t\t\tnode.style.animation = (node.style.animation || '')\n\t\t\t\t\t.split(', ')\n\t\t\t\t\t.filter(function(anim) {\n\t\t\t\t\t\t// when introing, discard old animations if there are any\n\t\t\t\t\t\treturn anim && (program.delta < 0 || !/__svelte/.test(anim));\n\t\t\t\t\t})\n\t\t\t\t\t.concat(program.name + ' ' + duration + 'ms linear 1 forwards')\n\t\t\t\t\t.join(', ');\n\t\t\t}\n\n\t\t\tthis.program = program;\n\t\t\tthis.pending = null;\n\t\t},\n\t\tupdate: function(now) {\n\t\t\tvar program = this.program;\n\t\t\tif (!program) return;\n\n\t\t\tvar p = now - program.start;\n\t\t\tthis.t = program.a + program.delta * ease(p / program.duration);\n\t\t\tif (obj.tick) obj.tick(this.t);\n\t\t},\n\t\tdone: function() {\n\t\t\tvar program = this.program;\n\t\t\tthis.t = program.b;\n\t\t\tif (obj.tick) obj.tick(this.t);\n\t\t\tif (obj.css) transitionManager.deleteRule(node, program.name);\n\t\t\tprogram.callback();\n\t\t\tprogram = null;\n\t\t\tthis.running = !!this.pending;\n\t\t},\n\t\tabort: function() {\n\t\t\tif (obj.tick) obj.tick(1);\n\t\t\tif (obj.css) transitionManager.deleteRule(node, this.program.name);\n\t\t\tthis.program = this.pending = null;\n\t\t\tthis.running = false;\n\t\t}\n\t};\n}",
src/generators/dom/shared.ts:37:	"transitionManager": "{\n\trunning: false,\n\ttransitions: [],\n\tbound: null,\n\tstylesheet: null,\n\tactiveRules: {},\n\n\tadd: function(transition) {\n\t\tthis.transitions.push(transition);\n\n\t\tif (!this.running) {\n\t\t\tthis.running = true;\n\t\t\trequestAnimationFrame(this.bound || (this.bound = this.next.bind(this)));\n\t\t}\n\t},\n\n\taddRule: function(rule, name) {\n\t\tif (!this.activeRules[name]) {\n\t\t\tthis.activeRules[name] = true;\n\t\t\tthis.stylesheet.insertRule('@keyframes ' + name + ' ' + rule, this.stylesheet.cssRules.length);\n\t\t}\n\t},\n\n\tnext: function() {\n\t\tthis.running = false;\n\n\t\tvar now = window.performance.now();\n\t\tvar i = this.transitions.length;\n\n\t\twhile (i--) {\n\t\t\tvar transition = this.transitions[i];\n\n\t\t\tif (transition.program && now >= transition.program.end) {\n\t\t\t\ttransition.done();\n\t\t\t}\n\n\t\t\tif (transition.pending && now >= transition.pending.start) {\n\t\t\t\ttransition.start(transition.pending);\n\t\t\t}\n\n\t\t\tif (transition.running) {\n\t\t\t\ttransition.update(now);\n\t\t\t\tthis.running = true;\n\t\t\t} else if (!transition.pending) {\n\t\t\t\tthis.transitions.splice(i, 1);\n\t\t\t}\n\t\t}\n\n\t\tif (this.running) {\n\t\t\trequestAnimationFrame(this.bound);\n\t\t} else if (this.stylesheet) {\n\t\t\tvar i = this.stylesheet.cssRules.length;\n\t\t\twhile (i--) this.stylesheet.deleteRule(i);\n\t\t\tthis.activeRules = {};\n\t\t}\n\t},\n\n\tdeleteRule: function(node, name) {\n\t\tnode.style.animation = node.style.animation\n\t\t\t.split(', ')\n\t\t\t.filter(function(anim) {\n\t\t\t\treturn anim.slice(0, name.length) !== name;\n\t\t\t})\n\t\t\t.join(', ');\n\t}\n}",
97-				previous.data += child.data;
98-				previous.data = previous.data.replace(/\s{2,}/, '\n');
99-
100-				node.removeChild(child);
101-				child = previous;
102-			}
103-		} else {
104-			cleanChildren(child);
105-		}
106-
107-		previous = child;
108-	});
109-
110-	// collapse whitespace
111-	if (node.firstChild && node.firstChild.nodeType === 3) {
112-		node.firstChild.data = node.firstChild.data.replace(/^\s+/, '');
113-		if (!node.firstChild.data) node.removeChild(node.firstChild);
114-	}
115-
116-	if (node.lastChild && node.lastChild.nodeType === 3) {
117-		node.lastChild.data = node.lastChild.data.replace(/\s+$/, '');
118-		if (!node.lastChild.data) node.removeChild(node.lastChild);
119-	}
120-}
121-
122:export function normalizeHtml(window, html) {
123-	const node = window.document.createElement('div');
124-	node.innerHTML = html
125-		.replace(/>[\s\r\n]+</g, '><')
126-		.trim();
127-	cleanChildren(node, '');
128-	return node.innerHTML;
129-}
130-
131-export function setupHtmlEqual() {
132-	const window = env();
133-
134-	assert.htmlEqual = (actual, expected, message) => {
135-		assert.deepEqual(
136:			normalizeHtml(window, actual),
137:			normalizeHtml(window, expected),
138-			message
139-		);
140-	};
141-}
142-
143-export function loadConfig(file) {
144-	try {
145-		const resolved = require.resolve(file);
146-		delete require.cache[resolved];
147-
148-		const config = require(resolved);
149-		return config.default || config;
150-	} catch (err) {
151-		if (err.code === 'MODULE_NOT_FOUND') {
152-			return {};
export function walk ( ast, { enter, leave }) {
	visit( ast, null, enter, leave );
}

const context = {
	skip: () => context.shouldSkip = true,
	shouldSkip: false
};

export const childKeys = {};

const toString = Object.prototype.toString;

function isArray ( thing ) {
	return toString.call( thing ) === '[object Array]';
}

function visit ( node, parent, enter, leave, prop, index ) {
	if ( !node ) return;

	if ( enter ) {
		context.shouldSkip = false;
		enter.call( context, node, parent, prop, index );
		if ( context.shouldSkip ) return;
	}

	const keys = childKeys[ node.type ] || (
		childKeys[ node.type ] = Object.keys( node ).filter( key => typeof node[ key ] === 'object' )
	);

	for ( let i = 0; i < keys.length; i += 1 ) {
		const key = keys[i];
		const value = node[ key ];

		if ( isArray( value ) ) {
			for ( let j = 0; j < value.length; j += 1 ) {
				visit( value[j], node, enter, leave, key, j );
			}
		}

		else if ( value && value.type ) {
			visit( value, node, enter, leave, key, null );
		}
	}

	if ( leave ) {
		leave( node, parent, prop, index );
	}
}
test/hydration/samples:
basic
binding-input
component
component-in-element
dynamic-text
dynamic-text-changed
each-block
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

test/js/samples:
collapses-text-around-comments
computed-collapsed-if
css-media-query
each-block-changed-check
event-handlers-custom
if-block-no-update
if-block-simple
non-imported-component
onrender-onteardown-rewritten
use-elements-as-anchors
<h1>Hello world!</h1><h1>Hello world!</h1>export default {
	snapshot(target) {
		const h1 = target.querySelector('h1');

		return {
			h1,
		};
	},

	test(assert, target, snapshot, component) {
		const h1 = target.querySelector('h1');

		assert.equal(h1, snapshot.h1);
		assert.equal(component.refs.h1, h1);
	}
};<h1 ref:h1>Hello world!</h1>{
	"hash": 850398275,
	"html": {
		"start": 0,
		"end": 25,
		"type": "Fragment",
		"children": [
			{
				"start": 0,
				"end": 25,
				"type": "Element",
				"name": "canvas",
				"attributes": [
					{
						"start": 8,
						"end": 15,
						"type": "Ref",
						"name": "foo"
					}
				],
				"children": []
			}
		]
	},
	"css": null,
	"js": null
}div[svelte-781920915]{color:red}div.foo[svelte-781920915]{color:blue}.foo[svelte-781920915]{font-weight:bold}export default {
	cascade: false
};div[svelte-xyz]{color:red}div.foo[svelte-xyz]{color:blue}.foo[svelte-xyz]{font-weight:bold}<div>red</div>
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
</style>.DS_Store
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
~~~

#### 7. bash

~~~
cd /testbed; sed -n 320,375p src/generators/dom/preprocess.ts; sed -n 45,85p src/generators/server-side-rendering/preprocess.ts; sed -n 130,145p src/generators/dom/index.ts; sed -n 60,96p test/helpers.js
~~~

**Result 7**

~~~
exit code 0, 0.2s
			node._state = getChildState(state, {
				isYield: true
			});
		} else {
			const name = block.getUniqueName(
				node.name.replace(/[^a-zA-Z0-9_$]/g, '_')
			);

			node._state = getChildState(state, {
				isTopLevel: false,
				name,
				parentNode: name,
				parentNodes: block.getUniqueName(`${name}_nodes`),
				parentNodeName: node.name,
				namespace: node.name === 'svg'
					? 'http://www.w3.org/2000/svg'
					: state.namespace,
				allUsedContexts: [],
			});

			generator.stylesheet.apply(node, elementStack);
		}

		if (node.children.length) {
			if (isComponent) {
				const name = block.getUniqueName(
					(node.name === ':Self' ? generator.name : node.name).toLowerCase()
				);

				node._block = block.child({
					name: generator.getUniqueName(`create_${name}_yield_fragment`),
				});

				generator.blocks.push(node._block);
				preprocessChildren(generator, node._block, node._state, node, inEachBlock, elementStack, stripWhitespace, nextSibling);
				block.addDependencies(node._block.dependencies);
				node._block.hasUpdateMethod = node._block.dependencies.size > 0;
			} else {
				if (node.name === 'pre' || node.name === 'textarea') stripWhitespace = false;
				preprocessChildren(generator, block, node._state, node, inEachBlock, elementStack.concat(node), stripWhitespace, nextSibling);
			}
		}
	},
};

function preprocessChildren(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	inEachBlock: boolean,
	elementStack: Node[],
	stripWhitespace: boolean,
	nextSibling: Node
) {
	// glue text nodes together

		if (node.else) {
			preprocessChildren(
				generator,
				node.else,
				elementStack
			);
		}
	},

	Element: (
		generator: SsrGenerator,
		node: Node,
		elementStack: Node[]
	) => {
		const isComponent =
			generator.components.has(node.name) || node.name === ':Self';

		if (!isComponent) {
			generator.stylesheet.apply(node, elementStack);
		}

		if (node.children.length) {
			if (isComponent) {
				preprocessChildren(generator, node, elementStack);
			} else {
				preprocessChildren(generator, node, elementStack.concat(node));
			}
		}
	},
};

function preprocessChildren(
	generator: SsrGenerator,
	node: Node,
	elementStack: Node[]
) {
	node.children.forEach((child: Node, i: number) => {
		const preprocessor = preprocessors[child.type];
		if (preprocessor) preprocessor(generator, child, elementStack);
	});
		@dispatchObservers( this, this._observers.post, newState, oldState );
	`;

	if (hasJs) {
		builder.addBlock(`[✂${parsed.js.content.start}-${parsed.js.content.end}✂]`);
	}

	if (generator.needsEncapsulateHelper) {
		builder.addBlock(deindent`
			function @encapsulateStyles ( node ) {
				@setAttribute( node, '${generator.stylesheet.id}', '' );
			}
		`);
	}

	if (generator.stylesheet.hasStyles && options.css !== false) {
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
		if (child.nodeType === 8) {
			// comment
			node.removeChild(child);
			return;
		}

		if (child.nodeType === 3) {
			if (
				node.namespaceURI === 'http://www.w3.org/2000/svg' &&
				node.tagName !== 'text' &&
				node.tagName !== 'tspan'
			) {
				node.removeChild(child);
			}

			child.data = child.data.replace(/\s{2,}/, '\n');

			// text
			if (previous && previous.nodeType === 3) {

~~~

#### 8. create

~~~
{
 "path": "test/css/samples/refs/_config.js",
 "content": "export default {\n\tcascade: false,\n\n\twarnings: [{\n\t\tmessage: 'Unused CSS selector',\n\t\tloc: {\n\t\t\tline: 18,\n\t\t\tcolumn: 1\n\t\t},\n\t\tpos: 169,\n\t\tframe: `\n\t\t\t16:   }\n\t\t\t17: \n\t\t\t18:   ref:d {\n\t\t\t      ^\n\t\t\t19:     color: red;\n\t\t\t20:   }`\n\t}]\n};\n"
}
~~~

**Result 8**

~~~
Created test/css/samples/refs/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/css/samples/refs/input.html",
 "content": "<div ref:a></div>\n<div ref:b></div>\n<div ref:c></div>\n\n<style>\n\tref:a {\n\t\tcolor: red;\n\t}\n\n\tref:b {\n\t\tcolor: green;\n\t}\n\n\tref:c {\n\t\tcolor: blue;\n\t}\n\n\tref:d {\n\t\tcolor: red;\n\t}\n</style>\n"
}
~~~

**Result 9**

~~~
Created test/css/samples/refs/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/css/samples/refs/expected.css",
 "content": "[svelte-ref-a][svelte-xyz]{color:red}[svelte-ref-b][svelte-xyz]{color:green}[svelte-ref-c][svelte-xyz]{color:blue}"
}
~~~

**Result 10**

~~~
Created test/css/samples/refs/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/css/samples/refs/expected.html",
 "content": "<div svelte-ref-a=\"\" svelte-xyz=\"\"></div>\n<div svelte-ref-b=\"\" svelte-xyz=\"\"></div>\n<div svelte-ref-c=\"\" svelte-xyz=\"\"></div>\n"
}
~~~

**Result 11**

~~~
Created test/css/samples/refs/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/css/samples/refs-qualified/_config.js",
 "content": "export default {\n\tcascade: false,\n\n\tdata: {\n\t\tactive: true\n\t}\n};\n"
}
~~~

**Result 12**

~~~
Created test/css/samples/refs-qualified/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/css/samples/refs-qualified/input.html",
 "content": "<section ref:outer>\n\t<div ref:middle>\n\t\t<button ref:button ref:other class='{{active ? \"active\" : \"inactive\"}}'>toggle</button>\n\t</div>\n</section>\n<p>text</p>\n\n<style>\n\tref:button {\n\t\tcolor: red;\n\t}\n\n\tref:button.active {\n\t\tcolor: green;\n\t}\n\n\tref:button.inactive:hover {\n\t\tcolor: gray;\n\t}\n\n\tref:button::before, ref:other {\n\t\tcontent: 'x';\n\t}\n\n\tref:outer ref:middle > ref:button {\n\t\tcolor: blue;\n\t}\n\n\tp:not(ref:outer) {\n\t\tcolor: pink;\n\t}\n\n\t@media (min-width: 400px) {\n\t\tref:outer {\n\t\t\tcolor: black;\n\t\t}\n\t}\n</style>\n"
}
~~~

**Result 13**

~~~
Created test/css/samples/refs-qualified/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/css/samples/refs-qualified/expected.css",
 "content": "[svelte-ref-button][svelte-xyz]{color:red}[svelte-ref-button].active[svelte-xyz]{color:green}[svelte-ref-button].inactive[svelte-xyz]:hover{color:gray}[svelte-ref-button][svelte-xyz]::before,[svelte-ref-other][svelte-xyz]{content:'x'}[svelte-ref-outer][svelte-xyz] [svelte-ref-middle]>[svelte-ref-button][svelte-xyz]{color:blue}p[svelte-xyz]:not([svelte-ref-outer]){color:pink}@media(min-width: 400px){[svelte-ref-outer][svelte-xyz]{color:black}}"
}
~~~

**Result 14**

~~~
Created test/css/samples/refs-qualified/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/css/samples/refs-qualified/expected.html",
 "content": "<section svelte-ref-outer=\"\" svelte-xyz=\"\">\n\t<div svelte-ref-middle=\"\">\n\t\t<button class=\"active\" svelte-ref-button=\"\" svelte-ref-other=\"\" svelte-xyz=\"\">toggle</button>\n\t</div>\n</section>\n<p svelte-xyz=\"\">text</p>\n"
}
~~~

**Result 15**

~~~
Created test/css/samples/refs-qualified/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/css/samples/refs-cascade/input.html",
 "content": "<div class=\"container\" ref:container>\n\t<p ref:text>styled</p>\n\t<p ref:unstyled>not styled</p>\n</div>\n\n<style>\n\tref:container {\n\t\tcolor: red;\n\t}\n\n\t.container ref:text:hover {\n\t\tcolor: blue;\n\t}\n\n\tp:not(ref:text) {\n\t\tcolor: green;\n\t}\n</style>\n"
}
~~~

**Result 16**

~~~
Created test/css/samples/refs-cascade/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/css/samples/refs-cascade/expected.css",
 "content": "[svelte-xyz][svelte-ref-container],[svelte-xyz] [svelte-ref-container]{color:red}[svelte-xyz].container [svelte-ref-text]:hover,[svelte-xyz] .container [svelte-ref-text]:hover{color:blue}p[svelte-xyz]:not([svelte-ref-text]),[svelte-xyz] p:not([svelte-ref-text]){color:green}"
}
~~~

**Result 17**

~~~
Created test/css/samples/refs-cascade/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "test/css/samples/refs-cascade/expected.html",
 "content": "<div class=\"container\" svelte-ref-container=\"\" svelte-xyz=\"\">\n\t<p svelte-ref-text=\"\">styled</p>\n\t<p>not styled</p>\n</div>\n"
}
~~~

**Result 18**

~~~
Created test/css/samples/refs-cascade/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "test/css/samples/refs-not-in-css/input.html",
 "content": "<div class=\"container\" ref:container></div>\n\n<style>\n\t.container {\n\t\tcolor: red\n\t}\n</style>\n"
}
~~~

**Result 19**

~~~
Created test/css/samples/refs-not-in-css/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. create

~~~
{
 "path": "test/css/samples/refs-not-in-css/expected.css",
 "content": "[svelte-xyz].container,[svelte-xyz] .container{color:red}"
}
~~~

**Result 20**

~~~
Created test/css/samples/refs-not-in-css/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "test/css/samples/refs-not-in-css/expected.html",
 "content": "<div class=\"container\" svelte-xyz=\"\"></div>\n"
}
~~~

**Result 21**

~~~
Created test/css/samples/refs-not-in-css/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. create

~~~
{
 "path": "test/parser/samples/css-ref-selector/input.html",
 "content": "<div ref:foo></div>\n\n<style>\n\tref:foo {\n\t\tcolor: red;\n\t}\n</style>\n"
}
~~~

**Result 22**

~~~
Created test/parser/samples/css-ref-selector/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. create

~~~
{
 "path": "test/parser/samples/css-ref-selector/output.json",
 "content": "{\n\t\"hash\": 0,\n\t\"html\": {\n\t\t\"start\": 0,\n\t\t\"end\": 19,\n\t\t\"type\": \"Fragment\",\n\t\t\"children\": [\n\t\t\t{\n\t\t\t\t\"start\": 0,\n\t\t\t\t\"end\": 19,\n\t\t\t\t\"type\": \"Element\",\n\t\t\t\t\"name\": \"div\",\n\t\t\t\t\"attributes\": [\n\t\t\t\t\t{\n\t\t\t\t\t\t\"start\": 5,\n\t\t\t\t\t\t\"end\": 12,\n\t\t\t\t\t\t\"type\": \"Ref\",\n\t\t\t\t\t\t\"name\": \"foo\"\n\t\t\t\t\t}\n\t\t\t\t],\n\t\t\t\t\"children\": []\n\t\t\t},\n\t\t\t{\n\t\t\t\t\"start\": 19,\n\t\t\t\t\"end\": 21,\n\t\t\t\t\"type\": \"Text\",\n\t\t\t\t\"data\": \"\\n\\n\"\n\t\t\t}\n\t\t]\n\t},\n\t\"css\": {\n\t\t\"start\": 21,\n\t\t\"end\": 65,\n\t\t\"attributes\": [],\n\t\t\"children\": [\n\t\t\t{\n\t\t\t\t\"type\": \"Rule\",\n\t\t\t\t\"selector\": {\n\t\t\t\t\t\"type\": \"SelectorList\",\n\t\t\t\t\t\"children\": [\n\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\"type\": \"Selector\",\n\t\t\t\t\t\t\t\"children\": [\n\t\t\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\t\t\"type\": \"RefSelector\",\n\t\t\t\t\t\t\t\t\t\"start\": 30,\n\t\t\t\t\t\t\t\t\t\"end\": 37,\n\t\t\t\t\t\t\t\t\t\"name\": \"foo\"\n\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t],\n\t\t\t\t\t\t\t\"start\": 30,\n\t\t\t\t\t\t\t\"end\": 37\n\t\t\t\t\t\t}\n\t\t\t\t\t],\n\t\t\t\t\t\"start\": 30,\n\t\t\t\t\t\"end\": 37\n\t\t\t\t},\n\t\t\t\t\"block\": {\n\t\t\t\t\t\"type\": \"Block\",\n\t\t\t\t\t\"children\": [\n\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\"type\": \"Declaration\",\n\t\t\t\t\t\t\t\"important\": false,\n\t\t\t\t\t\t\t\"property\": \"color\",\n\t\t\t\t\t\t\t\"value\": {\n\t\t\t\t\t\t\t\t\"type\": \"Value\",\n\t\t\t\t\t\t\t\t\"children\": [\n\t\t\t\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\t\t\t\"type\": \"Identifier\",\n\t\t\t\t\t\t\t\t\t\t\"name\": \"red\",\n\t\t\t\t\t\t\t\t\t\t\"start\": 49,\n\t\t\t\t\t\t\t\t\t\t\"end\": 52\n\t\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t\t],\n\t\t\t\t\t\t\t\t\"start\": 48,\n\t\t\t\t\t\t\t\t\"end\": 52\n\t\t\t\t\t\t\t},\n\t\t\t\t\t\t\t\"start\": 42,\n\t\t\t\t\t\t\t\"end\": 52\n\t\t\t\t\t\t}\n\t\t\t\t\t],\n\t\t\t\t\t\"start\": 38,\n\t\t\t\t\t\"end\": 56\n\t\t\t\t},\n\t\t\t\t\"start\": 30,\n\t\t\t\t\"end\": 56\n\t\t\t}\n\t\t],\n\t\t\"content\": {\n\t\t\t\"start\": 28,\n\t\t\t\"end\": 57,\n\t\t\t\"styles\": \"\\n\\tref:foo {\\n\\t\\tcolor: red;\\n\\t}\\n\"\n\t\t}\n\t},\n\t\"js\": null\n}\n"
}
~~~

**Result 23**

~~~
Created test/parser/samples/css-ref-selector/output.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
cd /testbed; npx mocha --opts mocha.opts -g "refs|css-ref" 2>&1 | grep -v "^      at" | head -120
~~~

**Result 24**

~~~
exit code 0, 3.6s


  css
    1) refs
    2) refs-cascade
    3) refs-not-in-css
    4) refs-qualified

  parse
    5) css-ref-selector
    ✓ refs

  runtime
    ✓ refs (shared helpers) (57ms)
    ✓ refs (shared helpers)
    ✓ refs (inline helpers) (111ms)
    ✓ refs-unset (shared helpers)
    ✓ refs-unset (shared helpers)
    ✓ refs-unset (inline helpers) (43ms)

  ssr
    ✓ component-refs
    ✓ component-refs-and-attributes
    ✓ refs
    ✓ refs-unset


  11 passing (653ms)
  5 failing

  1) css refs:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  {
    frame: '4:\n5: <style>\n6:   ref:a {\n     ^\n7:     color: red;\n8:   }',
    loc: {
      column: 1,
      line: 6
    },
    message: 'Unused CSS selector',
    pos: 64
  },
  {
    frame: ' 8:   }\n 9:\n10:   ref:b {\n      ^\n11:     color: green;\n12:   }',
    loc: {
      column: 1,
      line: 10
    },
    message: 'Unused CSS selector',
    pos: 91
  },
  {
    frame: '12:   }\n13:\n14:   ref:c {\n      ^\n15:     color: blue;\n16:   }',
    loc: {
      column: 1,
      line: 14
   ...

should loosely deep-equal

[
  {
    frame: '16:   }\n17:\n18:   ref:d {\n      ^\n19:     color: red;\n20:   }',
    loc: {
      column: 1,
      line: 18
    },
    message: 'Unused CSS selector',
    pos: 169
  }
]
      + expected - actual

       [
         {
      -    "frame": "4:\n5: <style>\n6:   ref:a {\n     ^\n7:     color: red;\n8:   }"
      -    "loc": {
      -      "column": 1
      -      "line": 6
      -    }
      -    "message": "Unused CSS selector"
      -    "pos": 64
      -  }
      -  {
      -    "frame": " 8:   }\n 9:\n10:   ref:b {\n      ^\n11:     color: green;\n12:   }"
      -    "loc": {
      -      "column": 1
      -      "line": 10
      -    }
      -    "message": "Unused CSS selector"
      -    "pos": 91
      -  }
      -  {
      -    "frame": "12:   }\n13:\n14:   ref:c {\n      ^\n15:     color: blue;\n16:   }"
      -    "loc": {
      -      "column": 1
      -      "line": 14
      -    }
      -    "message": "Unused CSS selector"
      -    "pos": 120
      -  }
      -  {
           "frame": "16:   }\n17:\n18:   ref:d {\n      ^\n19:     color: red;\n20:   }"
           "loc": {
             "column": 1
             "line": 18
           }
           "message": "Unused CSS selector"
      -    "pos": 148
      +    "pos": 169
         }
       ]


  2) css refs-cascade:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: 'ref[svelte-xyz]:container,[svelte-xyz] ref:container{color:red}[svelte-xyz].container ref:text:hover,[svelte-xyz] .container ref:text:hover{color:blue}p[svelte-xyz]:not(ref:text),[svelte-xyz] p:not(ref:text){color:green}' == '[svelte-xyz][svelte-ref-container],[svelte-xyz] [svelte-ref-container]{color:red}[svelte-xyz].container [svelte-ref-text]:hover,[svelte-xyz] .container [svelte-ref-text]:hover{color:blue}p[svelte-xyz]:not([svelte-ref-text]),[svelte-xyz] p:not([svelte-ref-text]){color:green}'
      + expected - actual

~~~

#### 25. edit

~~~
{
 "path": "test/css/samples/refs/_config.js",
 "old": "pos: 169",
 "new": "pos: 148"
}
~~~

**Result 25**

~~~
Edited test/css/samples/refs/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. edit

~~~
{
 "path": "src/parse/read/style.ts",
 "old": "\t\t\tdelete node.loc;\n\t\t}\n\t});\n",
 "new": "\t\t\tdelete node.loc;\n\t\t}\n\t});\n\n\tconst children = JSON.parse(JSON.stringify(ast.children));\n\tchildren.forEach(replaceRefSelectors);\n"
}
~~~

**Result 26**

~~~
Edited src/parse/read/style.ts (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "src/parse/read/style.ts",
 "old": "\t\tchildren: JSON.parse(JSON.stringify(ast.children)),\n\t\tcontent: {\n\t\t\tstart: contentStart,\n\t\t\tend: contentEnd,\n\t\t\tstyles,\n\t\t},\n\t};\n}",
 "new": "\t\tchildren,\n\t\tcontent: {\n\t\t\tstart: contentStart,\n\t\t\tend: contentEnd,\n\t\t\tstyles,\n\t\t},\n\t};\n}\n\n// css-tree parses `ref:foo` as a type selector followed by a pseudo-class\n// selector. Replace each such pair with a single RefSelector node\nfunction replaceRefSelectors(root: Node) {\n\twalkNodes(root, {\n\t\tenter: (node: Node) => {\n\t\t\tif (node.type !== 'Selector') return;\n\n\t\t\tfor (let i = 0; i < node.children.length - 1; i += 1) {\n\t\t\t\tconst a = node.children[i];\n\t\t\t\tconst b = node.children[i + 1];\n\n\t\t\t\tif (isRefSelector(a, b)) {\n\t\t\t\t\tnode.children.splice(i, 2, {\n\t\t\t\t\t\ttype: 'RefSelector',\n\t\t\t\t\t\tstart: a.start,\n\t\t\t\t\t\tend: b.end,\n\t\t\t\t\t\tname: b.name,\n\t\t\t\t\t});\n\t\t\t\t}\n\t\t\t}\n\t\t},\n\t});\n}\n\nfunction isRefSelector(a: Node, b: Node) {\n\treturn (\n\t\ta.type === 'TypeSelector' &&\n\t\ta.name === 'ref' &&\n\t\tb.type === 'PseudoClassSelector' &&\n\t\t!b.children // `ref:not(...)` etc can't be a reference\n\t);\n}"
}
~~~

**Result 27**

~~~
Edited src/parse/read/style.ts (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/parse/read/style.ts",
 "old": "import walk from 'css-tree/lib/utils/walk.js';\n",
 "new": "import walk from 'css-tree/lib/utils/walk.js';\nimport { walk as walkNodes } from 'estree-walker';\n"
}
~~~

**Result 28**

~~~
Edited src/parse/read/style.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "src/css/Selector.ts",
 "old": "\t\telse if (selector.type === 'TypeSelector') {\n\t\t\tif (node.name !== selector.name && selector.name !== '*') return false;\n\t\t}\n",
 "new": "\t\telse if (selector.type === 'TypeSelector') {\n\t\t\tif (node.name !== selector.name && selector.name !== '*') return false;\n\t\t}\n\n\t\telse if (selector.type === 'RefSelector') {\n\t\t\tif (!node.attributes.some((attr: Node) => attr.type === 'Ref' && attr.name === selector.name)) return false;\n\t\t}\n"
}
~~~

**Result 29**

~~~
Edited src/css/Selector.ts (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "src/css/Stylesheet.ts",
 "old": "\t\t\t\tconst css = code.original;\n\t\t\t\tconst selectorString = css.slice(start, end);\n\n\t\t\t\tconst firstToken = children[0];\n\n\t\t\t\tlet transformed;\n\n\t\t\t\tif (firstToken.type === 'TypeSelector') {\n\t\t\t\t\tconst insert = firstToken.end;\n\t\t\t\t\tconst head = firstToken.name === '*' ? '' : css.slice(start, insert);\n\t\t\t\t\tconst tail = css.slice(insert, end);\n",
 "new": "\t\t\t\tconst css = code.original;\n\t\t\t\tconst selectorString = stringifyWithRefs(css, selector.node, start, end);\n\n\t\t\t\tconst firstToken = children[0];\n\n\t\t\t\tlet transformed;\n\n\t\t\t\tif (firstToken.type === 'TypeSelector') {\n\t\t\t\t\tconst insert = firstToken.end;\n\t\t\t\t\tconst head = firstToken.name === '*' ? '' : css.slice(start, insert);\n\t\t\t\t\tconst tail = stringifyWithRefs(css, selector.node, insert, end);\n"
}
~~~

**Result 30**

~~~
Edited src/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "src/css/Stylesheet.ts",
 "old": "\t\t\tthis.selectors.forEach(selector => selector.transform(code, attr));\n\t\t}",
 "new": "\t\t\tthis.selectors.forEach(selector => {\n\t\t\t\tfindRefSelectors(selector.node).forEach(ref => {\n\t\t\t\t\tcode.overwrite(ref.start, ref.end, `[${getRefAttribute(ref.name)}]`);\n\t\t\t\t});\n\n\t\t\t\tselector.transform(code, attr);\n\t\t\t});\n\t\t}"
}
~~~

**Result 31**

~~~
Edited src/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "src/css/Stylesheet.ts",
 "old": "class Rule {\n\tselectors",
 "new": "// the attribute added to elements with `ref:name`, if\n// the stylesheet contains a `ref:name` selector\nfunction getRefAttribute(name: string) {\n\treturn `svelte-ref-${name}`;\n}\n\nfunction findRefSelectors(node: Node) {\n\tconst refs: Node[] = [];\n\n\t// includes nested selectors, e.g. `:not(ref:foo)`\n\twalk(node, {\n\t\tenter: (child: Node) => {\n\t\t\tif (child.type === 'RefSelector') refs.push(child);\n\t\t}\n\t});\n\n\treturn refs;\n}\n\n// get the source between `start` and `end`, with ref selectors replaced\nfunction stringifyWithRefs(source: string, node: Node, start: number, end: number) {\n\tlet result = '';\n\tlet c = start;\n\n\tfindRefSelectors(node).forEach(ref => {\n\t\tif (ref.start < start) return;\n\t\tresult += `${source.slice(c, ref.start)}[${getRefAttribute(ref.name)}]`;\n\t\tc = ref.end;\n\t});\n\n\treturn result + source.slice(c, end);\n}\n\nclass Rule {\n\tselectors"
}
~~~

**Result 32**

~~~
Edited src/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "src/css/Stylesheet.ts",
 "old": "\tatrules: Atrule[];\n\n\tconstructor",
 "new": "\tatrules: Atrule[];\n\trefs: Set<string>;\n\n\tconstructor"
}
~~~

**Result 33**

~~~
Edited src/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "src/css/Stylesheet.ts",
 "old": "\t\tthis.atrules = [];\n\n\t\tif",
 "new": "\t\tthis.atrules = [];\n\t\tthis.refs = new Set();\n\n\t\tif"
}
~~~

**Result 34**

~~~
Edited src/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "src/css/Stylesheet.ts",
 "old": "\t\t\t\t\t\t\tthis.nodes.push(rule);\n\t\t\t\t\t\t}\n\t\t\t\t\t}\n",
 "new": "\t\t\t\t\t\t\tthis.nodes.push(rule);\n\t\t\t\t\t\t}\n\t\t\t\t\t}\n\n\t\t\t\t\tif (node.type === 'RefSelector') {\n\t\t\t\t\t\tthis.refs.add(node.name);\n\t\t\t\t\t}\n"
}
~~~

**Result 35**

~~~
Edited src/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "src/css/Stylesheet.ts",
 "old": "\t\tif (!this.hasStyles) return;\n\n\t\tif (this.cascade) {",
 "new": "\t\tif (!this.hasStyles) return;\n\n\t\tnode._cssRefAttributes = node.attributes\n\t\t\t.filter((attr: Node) => attr.type === 'Ref' && this.refs.has(attr.name))\n\t\t\t.map((attr: Node) => getRefAttribute(attr.name));\n\n\t\tif (this.cascade) {"
}
~~~

**Result 36**

~~~
Edited src/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "src/generators/server-side-rendering/visitors/Element.ts",
 "old": "\t\topeningTag += ` ${generator.stylesheet.id}`;\n\t}\n",
 "new": "\t\topeningTag += ` ${generator.stylesheet.id}`;\n\t}\n\n\tif (node._cssRefAttributes) {\n\t\tnode._cssRefAttributes.forEach((attribute: string) => {\n\t\t\topeningTag += ` ${attribute}`;\n\t\t});\n\t}\n"
}
~~~

**Result 37**

~~~
Edited src/generators/server-side-rendering/visitors/Element.ts (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "src/generators/dom/visitors/Element/Element.ts",
 "old": "\t\t\t`@encapsulateStyles( ${name} );`\n\t\t);\n\t}\n",
 "new": "\t\t\t`@encapsulateStyles( ${name} );`\n\t\t);\n\t}\n\n\t// add attributes targeted by `ref:name` selectors\n\tif (node._cssRefAttributes) {\n\t\tnode._cssRefAttributes.forEach((attribute: string) => {\n\t\t\tblock.builders.hydrate.addLine(\n\t\t\t\t`@setAttribute( ${name}, '${attribute}', '' );`\n\t\t\t);\n\t\t});\n\t}\n"
}
~~~

**Result 38**

~~~
Edited src/generators/dom/visitors/Element/Element.ts (1 replacement(s)).
~~~

#### 39. bash

~~~
cd /testbed; npm run build 2>&1 | tail -30; npx mocha --opts mocha.opts > /tmp/o 2>&1; grep -nE "passing|failing|^  +[0-9]+\) " /tmp/o; grep -A12 -E "^  [0-9]+\) (css|parse)" /tmp/o; git diff src/parse src/css; git status --short
~~~

**Result 39**

~~~
exit code 0, 15.7s

> svelte@1.27.0 build
> node src/shared/_build.js && rollup -c

40:    1) refs
41:    2) refs-cascade
42:    3) refs-not-in-css
43:    4) refs-qualified
433:    5) binding-select (shared helpers)
434:    6) binding-select (shared helpers)
435:    7) binding-select (inline helpers)
1494:  1139 passing (9s)
1496:  7 failing
1498:  1) css refs:
1509:  2) css refs-cascade:
1520:  3) css refs-not-in-css:
1532:  4) css refs-qualified:
1543:  5) runtime binding-select (shared helpers):
1579:  6) runtime binding-select (shared helpers):
1584:  7) runtime binding-select (inline helpers):
  1) css refs:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '<div svelte-xyz="" svelte-ref-a=""></div><div svelte-xyz="" svelte-ref-b=""></div><div svelte-xyz="" svelte-ref-c=""></div>' == '<div svelte-ref-a="" svelte-xyz=""></div><div svelte-ref-b="" svelte-xyz=""></div><div svelte-ref-c="" svelte-xyz=""></div>'
      + expected - actual

      -<div svelte-xyz="" svelte-ref-a=""></div><div svelte-xyz="" svelte-ref-b=""></div><div svelte-xyz="" svelte-ref-c=""></div>
      +<div svelte-ref-a="" svelte-xyz=""></div><div svelte-ref-b="" svelte-xyz=""></div><div svelte-ref-c="" svelte-xyz=""></div>

      at Context.<anonymous> (test/css/index.js:87:12)
      at processImmediate (node:internal/timers:466:21)

  2) css refs-cascade:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '<div class="container" svelte-xyz="" svelte-ref-container=""><p svelte-ref-text="">styled</p><p>not styled</p></div>' == '<div class="container" svelte-ref-container="" svelte-xyz=""><p svelte-ref-text="">styled</p><p>not styled</p></div>'
      + expected - actual

      -<div class="container" svelte-xyz="" svelte-ref-container=""><p svelte-ref-text="">styled</p><p>not styled</p></div>
      +<div class="container" svelte-ref-container="" svelte-xyz=""><p svelte-ref-text="">styled</p><p>not styled</p></div>

      at Context.<anonymous> (test/css/index.js:87:12)
      at processImmediate (node:internal/timers:466:21)

  3) css refs-not-in-css:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '[svelte-xyz].container,[svelte-xyz] .container{color:red\n\t}' == '[svelte-xyz].container,[svelte-xyz] .container{color:red}'
      + expected - actual

      -[svelte-xyz].container,[svelte-xyz] .container{color:red
      -	}
      +[svelte-xyz].container,[svelte-xyz] .container{color:red}

      at Context.<anonymous> (test/css/index.js:72:11)
      at processImmediate (node:internal/timers:466:21)

  4) css refs-qualified:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '<section svelte-xyz="" svelte-ref-outer=""><div svelte-ref-middle=""><button class="active" svelte-xyz="" svelte-ref-button="" svelte-ref-other="">toggle</button></div></section><p svelte-xyz="">text</p>' == '<section svelte-ref-outer="" svelte-xyz=""><div svelte-ref-middle=""><button class="active" svelte-ref-button="" svelte-ref-other="" svelte-xyz="">toggle</button></div></section><p svelte-xyz="">text</p>'
      + expected - actual

      -<section svelte-xyz="" svelte-ref-outer=""><div svelte-ref-middle=""><button class="active" svelte-xyz="" svelte-ref-button="" svelte-ref-other="">toggle</button></div></section><p svelte-xyz="">text</p>
      +<section svelte-ref-outer="" svelte-xyz=""><div svelte-ref-middle=""><button class="active" svelte-ref-button="" svelte-ref-other="" svelte-xyz="">toggle</button></div></section><p svelte-xyz="">text</p>

      at Context.<anonymous> (test/css/index.js:87:12)
      at processImmediate (node:internal/timers:466:21)

  5) runtime binding-select (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
diff --git a/src/css/Selector.ts b/src/css/Selector.ts
index 07a0fb9..ba038df 100644
--- a/src/css/Selector.ts
+++ b/src/css/Selector.ts
@@ -154,6 +154,10 @@ function selectorAppliesTo(blocks: Block[], node: Node, stack: Node[]): boolean
            if (node.name !== selector.name && selector.name !== '*') return false;
        }

+		else if (selector.type === 'RefSelector') {
+			if (!node.attributes.some((attr: Node) => attr.type === 'Ref' && attr.name === selector.name)) return false;
+		}
+
        else {
            // bail. TODO figure out what these could be
            return true;
diff --git a/src/css/Stylesheet.ts b/src/css/Stylesheet.ts
index d0fcd10..74e741c 100644
--- a/src/css/Stylesheet.ts
+++ b/src/css/Stylesheet.ts
@@ -6,6 +6,39 @@ import getCodeFrame from '../utils/getCodeFrame';
 import { Validator } from '../validate/index';
 import { Node, Parsed, Warning } from '../interfaces';

+// the attribute added to elements with `ref:name`, if
+// the stylesheet contains a `ref:name` selector
+function getRefAttribute(name: string) {
+	return `svelte-ref-${name}`;
+}
+
+function findRefSelectors(node: Node) {
+	const refs: Node[] = [];
+
+	// includes nested selectors, e.g. `:not(ref:foo)`
+	walk(node, {
+		enter: (child: Node) => {
+			if (child.type === 'RefSelector') refs.push(child);
+		}
+	});
+
+	return refs;
+}
+
+// get the source between `start` and `end`, with ref selectors replaced
+function stringifyWithRefs(source: string, node: Node, start: number, end: number) {
+	let result = '';
+	let c = start;
+
+	findRefSelectors(node).forEach(ref => {
+		if (ref.start < start) return;
+		result += `${source.slice(c, ref.start)}[${getRefAttribute(ref.name)}]`;
+		c = ref.end;
+	});
+
+	return result + source.slice(c, end);
+}
+
 class Rule {
    selectors: Selector[];
    declarations: Declaration[];
@@ -72,7 +105,7 @@ class Rule {
                const { start, end, children } = selector.node;

                const css = code.original;
-				const selectorString = css.slice(start, end);
+				const selectorString = stringifyWithRefs(css, selector.node, start, end);

                const firstToken = children[0];

@@ -81,7 +114,7 @@ class Rule {
                if (firstToken.type === 'TypeSelector') {
                    const insert = firstToken.end;
                    const head = firstToken.name === '*' ? '' : css.slice(start, insert);
-					const tail = css.slice(insert, end);
+					const tail = stringifyWithRefs(css, selector.node, insert, end);

                    transformed = `${head}${attr}${tail},${attr} ${selectorString}`;
                } else {
@@ -91,7 +124,13 @@ class Rule {
                code.overwrite(start, end, transformed);
            });
        } else {
-			this.selectors.forEach(selector => selector.transform(code, attr));
+			this.selectors.forEach(selector => {
+				findRefSelectors(selector.node).forEach(ref => {
+					code.overwrite(ref.start, ref.end, `[${getRefAttribute(ref.name)}]`);
+				});
+
+				selector.transform(code, attr);
+			});
        }

        this.declarations.forEach(declaration => declaration.transform(code, keyframes));
@@ -208,6 +247,7 @@ export default class Stylesheet {
    nodes: (Rule|Atrule)[];
    rules: Rule[];
    atrules: Atrule[];
+	refs: Set<string>;

    constructor(source: string, parsed: Parsed, filename: string, cascade: boolean) {
        this.source = source;
@@ -220,6 +260,7 @@ export default class Stylesheet {
        this.nodes = [];
        this.rules = [];
        this.atrules = [];
+		this.refs = new Set();

        if (parsed.css && parsed.css.children.length) {
            this.hasStyles = true;
@@ -249,6 +290,10 @@ export default class Stylesheet {
                            this.nodes.push(rule);
                        }
                    }
+
+					if (node.type === 'RefSelector') {
+						this.refs.add(node.name);
+					}
                },

                leave: (node: Node) => {
@@ -266,6 +311,10 @@ export default class Stylesheet {
    apply(node: Node, stack: Node[]) {
        if (!this.hasStyles) return;

+		node._cssRefAttributes = node.attributes
+			.filter((attr: Node) => attr.type === 'Ref' && this.refs.has(attr.name))
+			.map((attr: Node) => getRefAttribute(attr.name));
+
        if (this.cascade) {
            if (stack.length === 0) node._needsCssAttribute = true;
            return;
diff --git a/src/parse/read/style.ts b/src/parse/read/style.ts
index d12cd0a..61b55c7 100644
--- a/src/parse/read/style.ts
+++ b/src/parse/read/style.ts
@@ -1,5 +1,6 @@
 import parse from 'css-tree/lib/parser/index.js';
 import walk from 'css-tree/lib/utils/walk.js';
+import { walk as walkNodes } from 'estree-walker';
 import { Parser } from '../index';
 import { Node } from '../../interfaces';

@@ -32,6 +33,9 @@ export default function readStyle(parser: Parser, start: number, attributes: Nod
        }
    });

+	const children = JSON.parse(JSON.stringify(ast.children));
+	children.forEach(replaceRefSelectors);
+
    parser.eat('</style>', true);
    const end = parser.index;

@@ -39,7 +43,7 @@ export default function readStyle(parser: Parser, start: number, attributes: Nod
        start,
        end,
        attributes,
-		children: JSON.parse(JSON.stringify(ast.children)),
+		children,
        content: {
            start: contentStart,
            end: contentEnd,
@@ -47,3 +51,36 @@ export default function readStyle(parser: Parser, start: number, attributes: Nod
        },
    };
 }
+
+// css-tree parses `ref:foo` as a type selector followed by a pseudo-class
+// selector. Replace each such pair with a single RefSelector node
+function replaceRefSelectors(root: Node) {
+	walkNodes(root, {
+		enter: (node: Node) => {
+			if (node.type !== 'Selector') return;
+
+			for (let i = 0; i < node.children.length - 1; i += 1) {
+				const a = node.children[i];
+				const b = node.children[i + 1];
+
+				if (isRefSelector(a, b)) {
+					node.children.splice(i, 2, {
+						type: 'RefSelector',
+						start: a.start,
+						end: b.end,
+						name: b.name,
+					});
+				}
+			}
+		},
+	});
+}
+
+function isRefSelector(a: Node, b: Node) {
+	return (
+		a.type === 'TypeSelector' &&
+		a.name === 'ref' &&
+		b.type === 'PseudoClassSelector' &&
+		!b.children // `ref:not(...)` etc can't be a reference
+	);
+}
 M package.json
 M src/css/Selector.ts
 M src/css/Stylesheet.ts
 M src/generators/dom/visitors/Element/Element.ts
 M src/generators/server-side-rendering/visitors/Element.ts
 M src/parse/read/style.ts
 M yarn.lock
?? test/css/samples/refs-cascade/
?? test/css/samples/refs-not-in-css/
?? test/css/samples/refs-qualified/
?? test/css/samples/refs/
?? test/parser/samples/css-ref-selector/

~~~

**Solver note**

~~~
The remaining CSS failures are in my fixtures and the harness, since normalizeHtml sorts attributes before the hash is swapped out. I'm fixing the hash replacement and the missing semicolon first, then checking hydration, dev output and edge cases.


~~~

#### 40. edit

~~~
{
 "path": "test/css/index.js",
 "old": "\t\t\t\t\tnormalizeHtml(window, html).replace(/svelte-\\d+/g, 'svelte-xyz'),",
 "new": "\t\t\t\t\tnormalizeHtml(window, html.replace(/svelte-\\d+/g, 'svelte-xyz')),"
}
~~~

**Result 40**

~~~
Edited test/css/index.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 41. edit

~~~
{
 "path": "test/css/index.js",
 "old": "\t\t\t\t\tnormalizeHtml(window, component.render(config.data)).replace(/svelte-\\d+/g, 'svelte-xyz'),",
 "new": "\t\t\t\t\tnormalizeHtml(window, component.render(config.data).replace(/svelte-\\d+/g, 'svelte-xyz')),"
}
~~~

**Result 41**

~~~
Edited test/css/index.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 42. edit

~~~
{
 "path": "test/css/samples/refs-not-in-css/input.html",
 "old": "color: red\n",
 "new": "color: red;\n"
}
~~~

**Result 42**

~~~
Edited test/css/samples/refs-not-in-css/input.html (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 43. bash

~~~
cd /testbed; npx mocha --opts mocha.opts > /tmp/o 2>&1; grep -nE "passing|failing|^  +[0-9]+\) " /tmp/o; grep -A12 -E "^  [0-9]+\) (css|parse)" /tmp/o
cat > /tmp/q.js <<'E'
const s=require('/testbed/compiler/svelte.js');
const t=(src,o)=>{const w=[];const r=s.compile(src,Object.assign({onwarn:x=>w.push(x.message)},o));console.log(r.css,w, (r.code.match(/.*svelte-ref.*/g)||[]).map(x=>x.trim().slice(0,150)))};
t('<div class="container" ref:container></div><style>ref:container{color:red}</style>',{});
t('<div ref:a/><p>x</p><style>ref:a:hover:not(.b), :global(.x) ref:a, p{color:red}</style>',{cascade:false,hydratable:true});
t('{{#each x as y}}<div ref:fooBar-x/>{{/each}}<style>ref:fooBar-x + p{color:red}</style>',{hydratable:true,css:false});
t('<W ref:a/><style>ref:a{color:red}</style><script>import W from "w";export default{components:{W}}</script>',{cascade:false});
t('<ref/><style>ref{color:red} ref::before{color:red}</style>',{cascade:false});
E
node /tmp/q.js; npx tsc --noEmit -p . 2>&1 | grep -E "css/|read/style|visitors/Element" | head; git diff --stat
~~~

**Result 43**

~~~
exit code 0, 21.8s
433:    1) binding-select (shared helpers)
434:    2) binding-select (shared helpers)
435:    3) binding-select (inline helpers)
1494:  1143 passing (14s)
1496:  3 failing
1498:  1) runtime binding-select (shared helpers):
1534:  2) runtime binding-select (shared helpers):
1539:  3) runtime binding-select (inline helpers):
[svelte-2502190583][svelte-ref-container],[svelte-2502190583] [svelte-ref-container]{color:red} [] [
  'style.textContent = "[svelte-2502190583][svelte-ref-container],[svelte-2502190583] [svelte-ref-container]{color:red}";',
  "setAttribute( div, 'svelte-ref-container', '' );"
]
[svelte-ref-a][svelte-1861358751]:hover:not(.b),.x [svelte-ref-a][svelte-1861358751],p[svelte-1861358751]{color:red} [] [
  'style.textContent = "[svelte-ref-a][svelte-1861358751]:hover:not(.b),.x [svelte-ref-a][svelte-1861358751],p[svelte-1861358751]{color:red}";',
  "setAttribute( div, 'svelte-ref-a', '' );"
]
/testbed/compiler/svelte.js:12684
			throw new Error( ("Cannot split a chunk that has already been edited (" + (loc.line) + ":" + (loc.column) + " – \"" + (chunk.original) + "\")") );
			^

Error: Cannot split a chunk that has already been edited (0:63 – "ref:fooBar-x + p")
    at MagicString$1._splitChunk (/testbed/compiler/svelte.js:12684:10)
    at MagicString$1._split (/testbed/compiler/svelte.js:12673:51)
    at MagicString$1.overwrite (/testbed/compiler/svelte.js:12485:8)
    at /testbed/compiler/svelte.js:16783:26
    at Array.forEach (<anonymous>)
    at Selector.minify (/testbed/compiler/svelte.js:16780:21)
    at /testbed/compiler/svelte.js:17034:26
    at Array.forEach (<anonymous>)
    at Rule.minify (/testbed/compiler/svelte.js:17028:24)
    at /testbed/compiler/svelte.js:17262:22
src/css/Selector.ts(202,18): error TS7017: Element implicitly has an 'any' type because type '{ '=': (value: string, flags: string) => RegExp; '~=': (value: string, flags: string) => RegExp; ...' has no index signature.
src/css/Stylesheet.ts(2,22): error TS7016: Could not find a declaration file for module 'estree-walker'. '/testbed/node_modules/estree-walker/dist/estree-walker.umd.js' implicitly has an 'any' type.
src/css/Stylesheet.ts(3,28): error TS7016: Could not find a declaration file for module 'locate-character'. '/testbed/node_modules/locate-character/dist/locate-character.umd.js' implicitly has an 'any' type.
src/css/Stylesheet.ts(386,7): error TS7034: Variable 'locator' implicitly has type 'any' in some locations where its type cannot be determined.
src/css/Stylesheet.ts(393,11): error TS7005: Variable 'locator' implicitly has an 'any' type.
src/css/Stylesheet.ts(394,31): error TS7005: Variable 'locator' implicitly has an 'any' type.
src/generators/dom/visitors/Element/Attribute.ts(19,42): error TS7017: Element implicitly has an 'any' type because type '{ accept: { appliesTo: string[]; }; 'accept-charset': { propertyName: string; appliesTo: string[]...' has no index signature.
src/generators/dom/visitors/Element/Element.ts(42,10): error TS7017: Element implicitly has an 'any' type because type '{ ':Window': (generator: DomGenerator, block: Block, node: Node) => void; }' has no index signature.
src/generators/dom/visitors/Element/Element.ts(106,32): error TS7017: Element implicitly has an 'any' type because type '{ Attribute: number; Binding: number; EventHandler: number; Ref: number; }' has no index signature.
src/generators/dom/visitors/Element/Element.ts(106,48): error TS7017: Element implicitly has an 'any' type because type '{ Attribute: number; Binding: number; EventHandler: number; Ref: number; }' has no index signature.
 package.json                                       |    2 +-
 src/css/Selector.ts                                |    4 +
 src/css/Stylesheet.ts                              |   55 +-
 src/generators/dom/visitors/Element/Element.ts     |    9 +
 .../server-side-rendering/visitors/Element.ts      |    6 +
 src/parse/read/style.ts                            |   39 +-
 test/css/index.js                                  |    4 +-
 yarn.lock                                          | 5915 ++++++++++----------
 8 files changed, 3176 insertions(+), 2858 deletions(-)

~~~

#### 44. bash

~~~
cd /testbed; sed -i "s/{{\/each}}<style>ref:fooBar-x + p/{{\/each}}<style>ref:fooBar-x p/" /tmp/q.js; node /tmp/q.js 2>&1 | tail -12
git stash list; rm -rf /tmp/base; mkdir /tmp/base; git archive HEAD | tar x -C /tmp/base; ln -s /testbed/node_modules /tmp/base/node_modules; cd /tmp/base; (node src/shared/_build.js && node_modules/.bin/rollup -c) 2>&1 | tail -5
node -e "const s=require('/tmp/base/compiler/svelte.js');try{console.log(s.compile('<p class=x></p><style>.x + p{color:red}</style>').css)}catch(e){console.log('BASE ERR',e.message)}"
~~~

**Result 44**

~~~
exit code 0, 9.8s
[svelte-2502190583][svelte-ref-container],[svelte-2502190583] [svelte-ref-container]{color:red} [] [
  'style.textContent = "[svelte-2502190583][svelte-ref-container],[svelte-2502190583] [svelte-ref-container]{color:red}";',
  "setAttribute( div, 'svelte-ref-container', '' );"
]
[svelte-ref-a][svelte-1861358751]:hover:not(.b),.x [svelte-ref-a][svelte-1861358751],p[svelte-1861358751]{color:red} [] [
  'style.textContent = "[svelte-ref-a][svelte-1861358751]:hover:not(.b),.x [svelte-ref-a][svelte-1861358751],p[svelte-1861358751]{color:red}";',
  "setAttribute( div, 'svelte-ref-a', '' );"
]
[svelte-1289282789][svelte-ref-fooBar-x] p,[svelte-1289282789] [svelte-ref-fooBar-x] p{color:red} [] [ "setAttribute( div, 'svelte-ref-fooBar-x', '' );" ]
 [ 'Unused CSS selector' ] []
ref[svelte-2705524641]{color:red}ref[svelte-2705524641]::before{color:red} [] []
BASE ERR Cannot split a chunk that has already been edited (0:24 – ".x + p")

~~~

**Assistant**

~~~
You can now use a ref directly as a CSS selector, so the extra class isn't needed. This is the issue's second suggestion:

```html
<style>
  ref:container { color: red }
</style>
<div ref:container></div>
```

After a rebuild, the full suite has 1143 passing and 3 failing. All three failures are the runtime `binding-select` test, which failed the same way before I changed anything.

**How it works**
- **Compiled output:** `ref:container` becomes the attribute selector `[svelte-ref-container]`, combined with the usual scoping attribute. Matching elements get that attribute in both DOM and server-rendered output. The issue doesn't name an attribute, so `svelte-ref-<name>` is my choice.
- **Where it works:** it can be combined with classes, pseudo-classes, descendant and child selectors, `:not(ref:foo)` and media queries, in both `cascade` modes.
- **Unused refs:** with `cascade: false`, a `ref:foo` that matches no element gives the usual "Unused CSS selector" warning. That includes refs on components, which can't be styled this way.
- **Existing components:** elements only get the attribute if the stylesheet mentions their ref, so output is unchanged for components that don't use the feature.

The parser now produces a `RefSelector` node. The main changes are in `src/parse/read/style.ts` and `src/css/`, with small additions to the two `Element.ts` generators.

**Tests:** I added four CSS samples and one parser sample. The CSS test runner also needed a small change: it sorted attributes before replacing the real hash with `svelte-xyz`, so the expected order could never match. Test files aren't part of the patch, so any new HTML checks for refs will need that same change in `test/css/index.js`.

**Existing bug, not fixed:** in the default cascade mode, a selector with spaces around a combinator, such as `.x + p`, crashes the compiler with "Cannot split a chunk that has already been edited". The original code does this too, and `ref:a + p` hits the same crash.
~~~

Session completed.
