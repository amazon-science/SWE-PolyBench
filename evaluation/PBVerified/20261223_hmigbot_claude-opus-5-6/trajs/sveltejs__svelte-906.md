# sveltejs__svelte-906

Local evaluation result: resolved.

Submitted patch SHA-256: `230ce6d61fa030d1de550934c16056451ad8a4940fd224ff8af9fc9f307b974d`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; cat src/css/Selector.ts; ls test/css/samples; cat test/css/index.js; grep -n -A25 '"scripts"' package.json; git status --short
~~~

**Result 1**

~~~
exit code 0, 0.4s
1dad8f19 add test for #891
218dcace Merge branch 'patch-1' of https://github.com/petterek/svelte into petterek-patch-1
0a7d39d0 -> v1.41.1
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
attribute-selector-unquoted
basic
cascade-false
cascade-false-global
cascade-false-global-keyframes
cascade-false-keyframes
cascade-false-keyframes-from-to
cascade-false-pseudo-element
cascade-false-universal-selector
combinator-child
css-vars
descendant-selector-non-top-level-outer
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

			assert.equal(dom.css.replace(/svelte-\d+/g, 'svelte-xyz'), expected.css);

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
						normalizeHtml(window, html.replace(/svelte-\d+/g, 'svelte-xyz')),
						normalizeHtml(window, expected.html)
					);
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
							component.render(config.data).replace(/svelte-\d+/g, 'svelte-xyz')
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
}12:  "scripts": {
13-    "test": "mocha --opts mocha.opts",
14-    "quicktest": "mocha --opts mocha.opts",
15-    "precoverage": "export COVERAGE=true && nyc mocha --opts mocha.coverage.opts",
16-    "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
17-    "codecov": "codecov",
18-    "precodecov": "npm run coverage",
19-    "lint": "echo noop",
20-    "build": "node src/shared/_build.js && rollup -c",
21-    "dev": "node src/shared/_build.js && rollup -c -w",
22-    "pretest": "npm run build",
23-    "prepublishOnly": "npm run lint && npm test",
24-    "prettier": "prettier --write \"src/**/*.ts\""
25-  },
26-  "repository": {
27-    "type": "git",
28-    "url": "https://github.com/sveltejs/svelte.git"
29-  },
30-  "keywords": [
31-    "UI",
32-    "framework",
33-    "templates",
34-    "templating"
35-  ],
36-  "author": "Rich Harris",
37-  "license": "MIT",
 M package.json
 M yarn.lock

~~~

#### 2. bash

~~~
cd /testbed; for d in test/css/samples/omit-scoping-attribute*; do echo "== $d"; ls $d; cat $d/_config.js $d/input.html $d/expected.css $d/expected.html 2>/dev/null; done; git log --oneline -8 -- src/css/Selector.ts; ls test/css/samples/unused-selector; grep -rn "getStaticAttributeValue" src | head -30
~~~

**Result 2**

~~~
exit code 0, 1.6s
== test/css/samples/omit-scoping-attribute
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<p>this is styled</p>
</div>

<style>
	p {
		color: red;
	}
</style>p[svelte-xyz]{color:red}<div><p svelte-xyz="">this is styled</p></div>== test/css/samples/omit-scoping-attribute-attribute-selector
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<video autoplay></video>
	<video></video>
</div>

<style>
	[autoplay] {
		color: red;
	}
</style>[autoplay][svelte-xyz]{color:red}<div><video svelte-xyz autoplay></video>
	<video></video></div>== test/css/samples/omit-scoping-attribute-attribute-selector-contains
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<p data-foo='foobarbaz'>this is styled</p>
	<p data-foo='fooBARbaz'>this is unstyled</p>
</div>

<style>
	[data-foo*='bar'] {
		color: red;
	}
</style>[data-foo*='bar'][svelte-xyz]{color:red}<div><p svelte-xyz="" data-foo="foobarbaz">this is styled</p>
	<p data-foo="fooBARbaz">this is unstyled</p></div>== test/css/samples/omit-scoping-attribute-attribute-selector-equals
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<p data-foo='bar'>this is styled</p>
	<p data-foo='baz'>this is unstyled</p>
</div>

<style>
	[data-foo='bar'] {
		color: red;
	}
</style>[data-foo='bar'][svelte-xyz]{color:red}<div><p svelte-xyz="" data-foo="bar">this is styled</p>
	<p data-foo="baz">this is unstyled</p></div>== test/css/samples/omit-scoping-attribute-attribute-selector-equals-case-insensitive
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<p data-foo='BAR'>this is styled</p>
	<p data-foo='BAZ'>this is unstyled</p>
</div>

<style>
	[data-foo='bar' i] {
		color: red;
	}
</style>[data-foo='bar' i][svelte-xyz]{color:red}<div><p svelte-xyz="" data-foo="BAR">this is styled</p>
	<p data-foo="BAZ">this is unstyled</p></div>== test/css/samples/omit-scoping-attribute-attribute-selector-equals-dynamic
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false,
	data: {
		dynamic: 'whatever'
	}
};<div>
	<p data-foo='{{dynamic}}'>this is styled</p>
	<p data-foo='baz'>this is unstyled</p>
</div>

<style>
	[data-foo='bar'] {
		color: red;
	}
</style>[data-foo='bar'][svelte-xyz]{color:red}<div><p svelte-xyz="" data-foo="whatever">this is styled</p>
	<p data-foo="baz">this is unstyled</p></div>== test/css/samples/omit-scoping-attribute-attribute-selector-pipe-equals
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<p data-foo='bar'>this is styled</p>
	<p data-foo='bar-baz'>this is styled</p>
	<p data-foo='baz-bar'>this is unstyled</p>
</div>

<style>
	[data-foo|='bar'] {
		color: red;
	}
</style>[data-foo|='bar'][svelte-xyz]{color:red}<div><p svelte-xyz="" data-foo="bar">this is styled</p>
	<p svelte-xyz="" data-foo="bar-baz">this is styled</p>
	<p data-foo="baz-bar">this is unstyled</p></div>== test/css/samples/omit-scoping-attribute-attribute-selector-prefix
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<p data-foo='barbaz'>this is styled</p>
	<p data-foo='bazbar'>this is unstyled</p>
</div>

<style>
	[data-foo^='bar'] {
		color: red;
	}
</style>[data-foo^='bar'][svelte-xyz]{color:red}<div><p svelte-xyz="" data-foo="barbaz">this is styled</p>
	<p data-foo="bazbar">this is unstyled</p></div>== test/css/samples/omit-scoping-attribute-attribute-selector-suffix
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<p data-foo='barbaz'>this is unstyled</p>
	<p data-foo='bazbar'>this is styled</p>
</div>

<style>
	[data-foo$='bar'] {
		color: red;
	}
</style>[data-foo$='bar'][svelte-xyz]{color:red}<div><p data-foo="barbaz">this is unstyled</p>
	<p svelte-xyz="" data-foo="bazbar">this is styled</p></div>== test/css/samples/omit-scoping-attribute-attribute-selector-word-equals
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<p data-foo='qux bar'>this is styled</p>
	<p data-foo='qux baz'>this is unstyled</p>
</div>

<style>
	[data-foo~='bar'] {
		color: red;
	}
</style>[data-foo~='bar'][svelte-xyz]{color:red}<div><p svelte-xyz="" data-foo="qux bar">this is styled</p>
	<p data-foo="qux baz">this is unstyled</p></div>== test/css/samples/omit-scoping-attribute-class-dynamic
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<p class='{{unknown}}'>this is styled</p>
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
</script>.foo[svelte-xyz]{color:red}<p svelte-xyz="" class="whatever">this is styled</p>
<p class="bar">this is unstyled</p>== test/css/samples/omit-scoping-attribute-class-static
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<p class='foo'>this is styled</p>
<p class='bar'>this is unstyled</p>

<style>
	.foo {
		color: red;
	}
</style>.foo[svelte-xyz]{color:red}<p svelte-xyz="" class="foo">this is styled</p>
<p class="bar">this is unstyled</p>== test/css/samples/omit-scoping-attribute-descendant
_config.js
expected.css
expected.html
input.html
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
};<div>
	<section>
		<p>this is not styled</p>
	</section>
</div>

<style>
	div > p {
		color: red;
	}
</style><div><section><p>this is not styled</p></section></div>== test/css/samples/omit-scoping-attribute-descendant-global-inner
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};<div>
	<!-- html injected somehow -->
</div>

<style>
	div > :global(p) {
		color: red;
	}
</style>div[svelte-xyz]>p{color:red}<div svelte-xyz=""></div>== test/css/samples/omit-scoping-attribute-descendant-global-inner-class
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};<div class='foo'>
	<!-- html injected somehow -->
</div>

<style>
	.foo :global(.bar) {
		color: red;
	}
</style>.foo[svelte-xyz] .bar{color:red}<div svelte-xyz="" class="foo"></div>== test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};<div>
	<!-- html injected somehow -->
</div>

<style>
	div > :global(p) > :global(em) {
		color: red;
	}
</style>div[svelte-xyz]>p>em{color:red}<div svelte-xyz=""></div>== test/css/samples/omit-scoping-attribute-descendant-global-outer
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};<p>this may or may not be styled</p>

<style>
	:global(div) > p {
		color: red;
	}
</style>div>p[svelte-xyz]{color:red}<p svelte-xyz="">this may or may not be styled</p>== test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};<p>this may or may not be styled</p>

<style>
	:global(div) > :global(section) > p {
		color: red;
	}
</style>div>section>p[svelte-xyz]{color:red}<p svelte-xyz="">this may or may not be styled</p>== test/css/samples/omit-scoping-attribute-global
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};<div></div>

<style>
	:global(div) {
		color: red;
	}
</style>div{color:red}<div></div>== test/css/samples/omit-scoping-attribute-id
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div id='foo'></div>
<div id='bar'></div>

<style>
	#foo {
		color: red;
	}
</style>#foo[svelte-xyz]{color:red}<div svelte-xyz="" id="foo"></div>
<div id="bar"></div>== test/css/samples/omit-scoping-attribute-whitespace
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<section>
		<p>this is styled</p>
	</section>
</div>

<style>
	div p {
		color: red;
	}
</style>div[svelte-xyz] p[svelte-xyz]{color:red}<div svelte-xyz=""><section><p svelte-xyz="">this is styled</p></section></div>== test/css/samples/omit-scoping-attribute-whitespace-multiple
_config.js
expected.css
expected.html
input.html
export default {
	cascade: false
};<div>
	<section>
		<p>this is styled</p>
	</section>
</div>

<style>
	div section p {
		color: red;
	}
</style>div[svelte-xyz] section p[svelte-xyz]{color:red}<div svelte-xyz=""><section><p svelte-xyz="">this is styled</p></section></div>88048188 update to css-tree@1.0.0-alpha22
39681565 handle unquoted attribute values (fixes #798)
bf4e6ef6 smarter handling of keyframes - fixes #774
b2a81fbe rename function
c135d0cf apply encapsulating attributes to correct elements and selector parts (#767)
82559c37 support ref:foo as a CSS selector (#693)
4daa57c6 optimise for ternary expressions when excluding unused css (#696)
7b129990 minify css and remove unused styles (#697)
_config.js
expected.css
expected.html
input.html
src/utils/getStaticAttributeValue.ts:3:export default function getStaticAttributeValue(node: Node, name: string) {
src/validate/html/a11y.ts:2:import getStaticAttributeValue from '../../utils/getStaticAttributeValue';
src/validate/html/a11y.ts:56:			const value = getStaticAttributeValue(node, 'role');
src/validate/html/a11y.ts:83:			const value = getStaticAttributeValue(node, 'tabindex');
src/validate/html/a11y.ts:113:			const value = getStaticAttributeValue(node, 'href');
src/validate/html/a11y.ts:128:	if (node.name === 'input' && getStaticAttributeValue(node, 'type') === 'image') {
src/generators/server-side-rendering/preprocess.ts:1:import getStaticAttributeValue from '../../utils/getStaticAttributeValue';
src/generators/server-side-rendering/preprocess.ts:68:			const slot = getStaticAttributeValue(node, 'slot');
src/generators/dom/preprocess.ts:4:import getStaticAttributeValue from '../../utils/getStaticAttributeValue';
src/generators/dom/preprocess.ts:403:			const slot = getStaticAttributeValue(node, 'slot');
src/generators/dom/visitors/Slot.ts:5:import getStaticAttributeValue from '../../../utils/getStaticAttributeValue';
src/generators/dom/visitors/Slot.ts:17:	const slotName = getStaticAttributeValue(node, 'name') || 'default';
src/generators/dom/visitors/Element/Attribute.ts:6:import getStaticAttributeValue from '../../../../utils/getStaticAttributeValue';
src/generators/dom/visitors/Element/Attribute.ts:134:				); // TODO use getStaticAttributeValue
src/generators/dom/visitors/Element/Binding.ts:3:import getStaticAttributeValue from '../../../../utils/getStaticAttributeValue';
src/generators/dom/visitors/Element/Binding.ts:43:		); // TODO use getStaticAttributeValue
src/generators/dom/visitors/Element/Binding.ts:44:	const type = getStaticAttributeValue(node, 'type');
src/generators/dom/visitors/Element/StyleAttribute.ts:5:import getStaticAttributeValue from '../../../../utils/getStaticAttributeValue';
src/generators/dom/visitors/Element/Element.ts:11:import getStaticAttributeValue from '../../../../utils/getStaticAttributeValue';
src/generators/dom/visitors/Element/Element.ts:53:			const slotName = getStaticAttributeValue(node, 'name') || 'default';

~~~

**Solver note**

~~~
The crash happens at `operators[operator]` because a bare `[foo]` leaves `operator` null. I'm adding tests for the issue's example and the other value forms before touching the source.


~~~

#### 3. create

~~~
{
 "path": "/testbed/test/css/samples/attribute-selector-only-name/input.html",
 "content": "<button foo=\"bar\"></button>\n\n<style>\nbutton[foo] {}\n</style>\n"
}
~~~

**Result 3**

~~~
Created /testbed/test/css/samples/attribute-selector-only-name/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. create

~~~
{
 "path": "/testbed/test/css/samples/attribute-selector-only-name/_config.js",
 "content": "export default {\n\tcascade: false\n};\n"
}
~~~

**Result 4**

~~~
Created /testbed/test/css/samples/attribute-selector-only-name/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. create

~~~
{
 "path": "/testbed/test/css/samples/attribute-selector-only-name/expected.html",
 "content": "<button svelte-xyz=\"\" foo=\"bar\"></button>"
}
~~~

**Result 5**

~~~
Created /testbed/test/css/samples/attribute-selector-only-name/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "/testbed/test/css/samples/attribute-selector-only-name/expected.css",
 "content": "button[foo][svelte-xyz]{}"
}
~~~

**Result 6**

~~~
Created /testbed/test/css/samples/attribute-selector-only-name/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/input.html",
 "content": "<div>\n\t<p data-foo>this is styled</p>\n\t<p data-foo=''>this is styled</p>\n\t<p data-foo='bar'>this is styled</p>\n\t<p data-foo='{{dynamic}}'>this is styled</p>\n\t<p data-foo='a {{dynamic}}'>this is styled</p>\n\t<p data-foo='{{dynamic ? \"a\" : \"b\"}}'>this is styled</p>\n\t<p data-bar='foo'>this is unstyled</p>\n\t<p>this is unstyled</p>\n</div>\n\n<style>\n\t[data-foo] {\n\t\tcolor: red;\n\t}\n</style>\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/_config.js",
 "content": "export default {\n\tcascade: false,\n\tdata: {\n\t\tdynamic: 'whatever'\n\t}\n};\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/expected.html",
 "content": "<div><p svelte-xyz=\"\" data-foo=\"\">this is styled</p>\n\t<p svelte-xyz=\"\" data-foo=\"\">this is styled</p>\n\t<p svelte-xyz=\"\" data-foo=\"bar\">this is styled</p>\n\t<p svelte-xyz=\"\" data-foo=\"whatever\">this is styled</p>\n\t<p svelte-xyz=\"\" data-foo=\"a whatever\">this is styled</p>\n\t<p svelte-xyz=\"\" data-foo=\"a\">this is styled</p>\n\t<p data-bar=\"foo\">this is unstyled</p>\n\t<p>this is unstyled</p></div>"
}
~~~

**Result 9**

~~~
Created /testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/expected.css",
 "content": "[data-foo][svelte-xyz]{color:red}"
}
~~~

**Result 10**

~~~
Created /testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; cat mocha.opts; git diff | head -40; cat src/css/gatherPossibleValues.ts; grep -n \"Binding\\|value\" src/parse/state/tag.ts src/parse/read/directives.ts | head -60; npm run build 2>&1 | tail -15; npx mocha --opts mocha.opts -g \"css\" 2>&1 | grep -v \"^ *✓\" | tail -60",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 34.2s
test/test.jsdiff --git a/package.json b/package.json
index 407f7e6a..ea4dda88 100644
--- a/package.json
+++ b/package.json
@@ -16,7 +16,7 @@
     "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
     "codecov": "codecov",
     "precodecov": "npm run coverage",
-    "lint": "eslint src test/*.js",
+    "lint": "echo noop",
     "build": "node src/shared/_build.js && rollup -c",
     "dev": "node src/shared/_build.js && rollup -c -w",
     "pretest": "npm run build",
diff --git a/yarn.lock b/yarn.lock
index d3329db3..7f150a86 100644
--- a/yarn.lock
+++ b/yarn.lock
@@ -3,3198 +3,3574 @@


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
-  version "8.0.19"
-  resolved "https://registry.yarnpkg.com/@types/node/-/node-8.0.19.tgz#e46e2b0243de7d03f15b26b45c59ebb84f657a4e"
+  "integrity" "sha512-VRQB+Q0L3YZWs45uRdpN9oWr82meL/8TrJ6faoKT5tp0uub2l/aRMhtm5fo68h7kjYKH60f9/bay1nF7ZpTW5g=="
+  "resolved" "https://registry.npmjs.org/@types/node/-/node-8.0.19.tgz"
+  "version" "8.0.19"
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
}src/parse/state/tag.ts:6:	readBindingDirective,
src/parse/state/tag.ts:274:		return readBindingDirective(parser, start, name.slice(5));
src/parse/state/tag.ts:296:	let value;
src/parse/state/tag.ts:301:		value = getShorthandValue(start + 1, name);
src/parse/state/tag.ts:303:		value = parser.eat('=') ? readAttributeValue(parser) : true;
src/parse/state/tag.ts:311:		value,
src/parse/state/tag.ts:322:	const value = readSequence(parser, () =>
src/parse/state/tag.ts:327:	return value;
src/parse/read/directives.ts:72:export function readBindingDirective(
src/parse/read/directives.ts:77:	let value;
src/parse/read/directives.ts:85:			let message = 'bound values should not be wrapped';
src/parse/read/directives.ts:88:				const value = parser.template.slice(parser.index, b);
src/parse/read/directives.ts:89:				message += ` — use '${value}', not '{{${value}}}'`;
src/parse/read/directives.ts:105:		value = parseExpressionAt(source, a);
src/parse/read/directives.ts:107:		if (value.type !== 'Identifier' && value.type !== 'MemberExpression') {
src/parse/read/directives.ts:108:			parser.error(`Cannot bind to rvalue`, value.start);
src/parse/read/directives.ts:118:		value = {
src/parse/read/directives.ts:129:		type: 'Binding',
src/parse/read/directives.ts:131:		value,

> svelte@1.41.1 build
> node src/shared/_build.js && rollup -c


src/index.ts → compiler/svelte.js...
created compiler/svelte.js in 11.3s

src/server-side-rendering/register.js → ssr/register.js...
created ssr/register.js in 209ms

src/shared/index.js → shared.js...
created shared.js in 115ms

  sourcemaps

  validate


  73 passing (14s)
  3 failing

  1) css attribute-selector-only-name:
     TypeError: operators[operator] is not a function
      at attributeMatches (src/css/Selector.ts:228:37)
      at _loop_1 (src/css/Selector.ts:163:9)
      at applySelector (compiler/svelte.js:18411:23)
      at Selector.apply (src/css/Selector.ts:30:3)
      at src/css/Stylesheet.ts:23:47
      at Array.forEach (<anonymous>)
      at Rule.apply (src/css/Stylesheet.ts:23:18)
      at Stylesheet.apply (src/css/Stylesheet.ts:343:10)
      at Element (src/generators/dom/preprocess.ts:427:25)
      at src/generators/dom/preprocess.ts:482:21
      at Array.forEach (<anonymous>)
      at preprocessChildren (src/generators/dom/preprocess.ts:477:10)
      at preprocess (src/generators/dom/preprocess.ts:541:2)
      at dom (src/generators/dom/index.ts:100:8)
      at Object.compile (src/index.ts:54:9)
      at Context.<anonymous> (test/css/index.js:57:23)
      at processImmediate (node:internal/timers:466:21)

  2) css omit-scoping-attribute-attribute-selector-only-name:
     TypeError: operators[operator] is not a function
      at attributeMatches (src/css/Selector.ts:228:37)
      at _loop_1 (src/css/Selector.ts:163:9)
      at applySelector (compiler/svelte.js:18411:23)
      at Selector.apply (src/css/Selector.ts:30:3)
      at src/css/Stylesheet.ts:23:47
      at Array.forEach (<anonymous>)
      at Rule.apply (src/css/Stylesheet.ts:23:18)
      at Stylesheet.apply (src/css/Stylesheet.ts:343:10)
      at Element (src/generators/dom/preprocess.ts:427:25)
      at src/generators/dom/preprocess.ts:482:21
      at Array.forEach (<anonymous>)
      at preprocessChildren (src/generators/dom/preprocess.ts:477:10)
      at Element (src/generators/dom/preprocess.ts:436:5)
      at src/generators/dom/preprocess.ts:482:21
      at Array.forEach (<anonymous>)
      at preprocessChildren (src/generators/dom/preprocess.ts:477:10)
      at preprocess (src/generators/dom/preprocess.ts:541:2)
      at dom (src/generators/dom/index.ts:100:8)
      at Object.compile (src/index.ts:54:9)
      at Context.<anonymous> (test/css/index.js:57:23)
      at processImmediate (node:internal/timers:466:21)

  3) custom-elements escaped-css:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)




~~~

**Solver note**

~~~
Both tests fail with the same error, and a third browser test times out, which I'm checking against prior behavior. Next I'll make a selector with no operator check only for the attribute's presence.


~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/css/Selector.ts",
 "old": "\tif (attr.value === true) return operator === null;\n\tif (attr.value.length > 1) return true;",
 "new": "\tif (operator === null) return true; // `[foo]` only tests for the attribute's presence\n\tif (attr.value === true) return false;\n\tif (attr.value.length > 1) return true;"
}
~~~

**Result 12**

~~~
Edited /testbed/src/css/Selector.ts (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -i \"error\\|created\"; npx mocha --opts mocha.opts 2>&1 | grep -v \"^ *✓\" | tail -70; git status --short\ncat > /tmp/t.js <<'E'\nconst s=require('/testbed/compiler/svelte.js');\nfor (const cascade of [true,false]) for (const src of ['<button foo=\"bar\"></button>\\n\\n<style>\\nbutton[foo] {}\\n</style>','<input bind:value>\\n<style>[value]{color:red}</style>','<input foo>\\n<style>[foo=\"a\"]{color:red}</style>']) for (const generate of ['dom','ssr'])\n try{console.log(cascade,generate,JSON.stringify(s.compile(src,{cascade,generate,onwarn:w=>console.log('warn',w.message)}).css))}catch(e){console.log('ERR',e.message)}\nE\nnode /tmp/t.js",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 97.8s
created compiler/svelte.js in 10.5s
created ssr/register.js in 290ms
created shared.js in 96ms
      at processTimers (node:internal/timers:502:7)

  3) custom-elements html:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  4) custom-elements html-slots:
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

  7) runtime binding-select (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  <ref *8> HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: <ref *33> NamedNodeMap {
        [Symbol(NamedNodeMap internal)]: {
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

  8) runtime binding-select (shared helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:57:11)
      at processImmediate (node:internal/timers:466:21)

  9) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:57:11)
      at processImmediate (node:internal/timers:466:21)



 M package.json
 M src/css/Selector.ts
 M yarn.lock
?? test/css/samples/attribute-selector-only-name/
?? test/css/samples/omit-scoping-attribute-attribute-selector-only-name/
true dom "button[svelte-445319649][foo],[svelte-445319649] button[foo]{}"
true ssr "button[svelte-445319649][foo],[svelte-445319649] button[foo]{}"
true dom "[svelte-2424468567][value],[svelte-2424468567] [value]{color:red}"
true ssr "[svelte-2424468567][value],[svelte-2424468567] [value]{color:red}"
true dom "[svelte-1294672238][foo=\"a\"],[svelte-1294672238] [foo=\"a\"]{color:red}"
true ssr "[svelte-1294672238][foo=\"a\"],[svelte-1294672238] [foo=\"a\"]{color:red}"
false dom "button[foo][svelte-445319649]{}"
false ssr "button[foo][svelte-445319649]{}"
false dom "[value][svelte-2424468567]{color:red}"
false ssr "[value][svelte-2424468567]{color:red}"
warn Unused CSS selector
false dom ""
warn Unused CSS selector
false ssr ""

~~~

**Assistant**

~~~
The issue is fixed. I'll run the original source in a scratch copy to confirm the remaining failures were there before.
~~~

#### 14. bash

~~~
{
 "command": "mkdir /tmp/base && cd /testbed && cp -r $(ls -A | grep -v -e node_modules -e '^.git$') /tmp/base/ && ln -s /testbed/node_modules /tmp/base/node_modules && git show HEAD:src/css/Selector.ts > /tmp/base/src/css/Selector.ts && cd /tmp/base && npm run build 2>&1 | grep -i \"error\\|created\"; npx mocha --opts mocha.opts > /tmp/base.log 2>&1; cd /testbed; npx mocha --opts mocha.opts > /tmp/new.log 2>&1; for f in base new; do echo \"== $f\"; grep -E \"^ +[0-9]+ (passing|failing|pending)|^  [0-9]+\\) \" /tmp/$f.log; done; rm -rf /tmp/base; git status --short",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
exit code 0, 169.5s
created compiler/svelte.js in 10s
created ssr/register.js in 158ms
created shared.js in 195ms
== base
  1318 passing (1m)
  36 pending
  10 failing
  1) css attribute-selector-only-name:
  2) css omit-scoping-attribute-attribute-selector-only-name:
  3) custom-elements escaped-css:
  4) custom-elements html:
  5) custom-elements html-slots:
  6) custom-elements new:
  7) custom-elements new-styled:
  8) runtime binding-select (shared helpers):
  9) runtime binding-select (shared helpers):
  10) runtime binding-select (inline helpers):
== new
  1319 passing (1m)
  36 pending
  9 failing
  1) css omit-scoping-attribute-attribute-selector-only-name:
  2) custom-elements escaped-css:
  3) custom-elements html:
  4) custom-elements html-slots:
  5) custom-elements new:
  6) custom-elements new-styled:
  7) runtime binding-select (shared helpers):
  8) runtime binding-select (shared helpers):
  9) runtime binding-select (inline helpers):
 M package.json
 M src/css/Selector.ts
 M yarn.lock
?? test/css/samples/attribute-selector-only-name/
?? test/css/samples/omit-scoping-attribute-attribute-selector-only-name/

~~~

**Assistant**

~~~
My second new test still fails with the fix in place, so I need to see why.
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"only-name\" 2>&1 | tail -60; cat test/css/samples/omit-scoping-attribute-attribute-selector-only-name/_actual.*; sed -n 315,400p src/parse/state/tag.ts; cat src/generators/server-side-rendering/visitors/Element.ts | head -90",
 "timeout_s": 200
}
~~~

**Result 15**

~~~
exit code 0, 3.5s
		this._fragment.m(target, anchor);
	}

	function _unmount() {
		this._fragment.u();
	}

	function blankObject() {
		return Object.create(null);
	}

	function callAll(fns) {
		while (fns && fns.length) fns.pop()();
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
	return SvelteComponent;
}());
    1) omit-scoping-attribute-attribute-selector-only-name


  1 passing (391ms)
  1 failing

  1) css omit-scoping-attribute-attribute-selector-only-name:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '<div><p data-foo="true" svelte-xyz="">this is styled</p><p data-foo="" svelte-xyz="">this is styled</p><p data-foo="bar" svelte-xyz="">this is styled</p><p data-foo="whatever" svelte-xyz="">this is styled</p><p data-foo="a whatever" svelte-xyz="">this is styled</p><p data-foo="a" svelte-xyz="">this is styled</p><p data-bar="foo">this is unstyled</p><p>this is unstyled</p></div>' == '<div><p data-foo="" svelte-xyz="">this is styled</p><p data-foo="" svelte-xyz="">this is styled</p><p data-foo="bar" svelte-xyz="">this is styled</p><p data-foo="whatever" svelte-xyz="">this is styled</p><p data-foo="a whatever" svelte-xyz="">this is styled</p><p data-foo="a" svelte-xyz="">this is styled</p><p data-bar="foo">this is unstyled</p><p>this is unstyled</p></div>'
      + expected - actual

      -<div><p data-foo="true" svelte-xyz="">this is styled</p><p data-foo="" svelte-xyz="">this is styled</p><p data-foo="bar" svelte-xyz="">this is styled</p><p data-foo="whatever" svelte-xyz="">this is styled</p><p data-foo="a whatever" svelte-xyz="">this is styled</p><p data-foo="a" svelte-xyz="">this is styled</p><p data-bar="foo">this is unstyled</p><p>this is unstyled</p></div>
      +<div><p data-foo="" svelte-xyz="">this is styled</p><p data-foo="" svelte-xyz="">this is styled</p><p data-foo="bar" svelte-xyz="">this is styled</p><p data-foo="whatever" svelte-xyz="">this is styled</p><p data-foo="a whatever" svelte-xyz="">this is styled</p><p data-foo="a" svelte-xyz="">this is styled</p><p data-bar="foo">this is unstyled</p><p>this is unstyled</p></div>

      at Context.<anonymous> (test/css/index.js:116:13)
      at processImmediate (node:internal/timers:466:21)



[data-foo][svelte-1631619468]{color:red}<div><p svelte-1631619468="" data-foo="true">this is styled</p>
	<p svelte-1631619468="" data-foo="">this is styled</p>
	<p svelte-1631619468="" data-foo="bar">this is styled</p>
	<p svelte-1631619468="" data-foo="whatever">this is styled</p>
	<p svelte-1631619468="" data-foo="a whatever">this is styled</p>
	<p svelte-1631619468="" data-foo="a">this is styled</p>
	<p data-bar="foo">this is unstyled</p>
	<p>this is unstyled</p></div>function readAttributeValue(parser: Parser) {
	const quoteMark = parser.eat(`'`) ? `'` : parser.eat(`"`) ? `"` : null;

	const regex = quoteMark === `'`
		? /'/
		: quoteMark === `"` ? /"/ : /[\s"'=<>\/`]/;

	const value = readSequence(parser, () =>
		regex.test(parser.template[parser.index])
	);

	if (quoteMark) parser.index += 1;
	return value;
}

function getShorthandValue(start: number, name: string) {
	const end = start + name.length;

	return [
		{
			type: 'AttributeShorthand',
			start,
			end,
			expression: {
				type: 'Identifier',
				start,
				end,
				name,
			},
		},
	];
}

function readSequence(parser: Parser, done: () => boolean) {
	let currentChunk: Node = {
		start: parser.index,
		end: null,
		type: 'Text',
		data: '',
	};

	const chunks = [];

	while (parser.index < parser.template.length) {
		const index = parser.index;

		if (done()) {
			currentChunk.end = parser.index;

			if (currentChunk.data) chunks.push(currentChunk);

			chunks.forEach(chunk => {
				if (chunk.type === 'Text')
					chunk.data = decodeCharacterReferences(chunk.data);
			});

			return chunks;
		} else if (parser.eat('{{')) {
			if (currentChunk.data) {
				currentChunk.end = index;
				chunks.push(currentChunk);
			}

			const expression = readExpression(parser);
			parser.allowWhitespace();
			if (!parser.eat('}}')) {
				parser.error(`Expected }}`);
			}

			chunks.push({
				start: index,
				end: parser.index,
				type: 'MustacheTag',
				expression,
			});

			currentChunk = {
				start: parser.index,
				end: null,
				type: 'Text',
				data: '',
			};
		} else {
			currentChunk.data += parser.template[parser.index++];
		}
	}
import visitComponent from './Component';
import visitSlot from './Slot';
import isVoidElementName from '../../../utils/isVoidElementName';
import visit from '../visit';
import visitWindow from './meta/Window';
import { SsrGenerator } from '../index';
import Block from '../Block';
import { escape } from '../../../utils/stringify';
import { Node } from '../../../interfaces';

const meta = {
	':Window': visitWindow,
};

function stringifyAttributeValue(block: Block, chunks: Node[]) {
	return chunks
		.map((chunk: Node) => {
			if (chunk.type === 'Text') {
				return escape(chunk.data).replace(/"/g, '&quot;');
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

	if (node.name === 'slot') {
		visitSlot(generator, block, node);
		return;
	}

	if (generator.components.has(node.name) || node.name === ':Self') {
		visitComponent(generator, block, node);
		return;
	}

	let openingTag = `<${node.name}`;
	let textareaContents; // awkward special case

	if (node.slotted) {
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
	} else {
		node.children.forEach((child: Node) => {
			visit(generator, block, child);

~~~

**Solver note**

~~~
The selector scoping checks out; the mismatch was Svelte's DOM output rendering a bare `data-foo` as "true" while SSR leaves it bare, not the selectors. I'm dropping that line since the existing `[autoplay]` sample already covers it.


~~~

#### 16. edit

~~~
{
 "path": "/testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/input.html",
 "old": "\t<p data-foo>this is styled</p>\n",
 "new": ""
}
~~~

**Result 16**

~~~
Edited /testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/input.html (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/expected.html",
 "old": "<div><p svelte-xyz=\"\" data-foo=\"\">this is styled</p>\n\t<p svelte",
 "new": "<div><p svelte"
}
~~~

**Result 17**

~~~
Edited /testbed/test/css/samples/omit-scoping-attribute-attribute-selector-only-name/expected.html (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"^css \" 2>&1 | tail -30; git diff src\ncat > /tmp/t.js <<'E'\nconst s=require('/testbed/compiler/svelte.js');\nfor (const src of ['<p foo=\"\"></p><style>[foo=\"a\"]{color:red}</style>','<input bind:value><style>[value=\"a\"]{color:red}</style>']) try{console.log(s.compile(src,{cascade:false,onwarn(){}}).css)}catch(e){console.log('ERR',e.message)}\nE\nnode /tmp/t.js",
 "timeout_s": 200
}
~~~

**Result 18**

~~~
exit code 0, 3.7s
    ✓ omit-scoping-attribute-attribute-selector-equals-case-insensitive
    ✓ omit-scoping-attribute-attribute-selector-equals-dynamic
    ✓ omit-scoping-attribute-attribute-selector-only-name (60ms)
    ✓ omit-scoping-attribute-attribute-selector-pipe-equals
    ✓ omit-scoping-attribute-attribute-selector-prefix
    ✓ omit-scoping-attribute-attribute-selector-suffix
    ✓ omit-scoping-attribute-attribute-selector-word-equals
    ✓ omit-scoping-attribute-class-dynamic (41ms)
    ✓ omit-scoping-attribute-class-static
    ✓ omit-scoping-attribute-descendant
    ✓ omit-scoping-attribute-descendant-global-inner
    ✓ omit-scoping-attribute-descendant-global-inner-class
    ✓ omit-scoping-attribute-descendant-global-inner-multiple
    ✓ omit-scoping-attribute-descendant-global-outer
    ✓ omit-scoping-attribute-descendant-global-outer-multiple
    ✓ omit-scoping-attribute-global
    ✓ omit-scoping-attribute-id
    ✓ omit-scoping-attribute-whitespace
    ✓ omit-scoping-attribute-whitespace-multiple
    ✓ refs
    ✓ refs-qualified
    ✓ universal-selector
    ✓ unknown-at-rule
    ✓ unused-selector
    ✓ unused-selector-leading
    ✓ unused-selector-ternary


  46 passing (1s)

diff --git a/src/css/Selector.ts b/src/css/Selector.ts
index 85922c01..f27529ec 100644
--- a/src/css/Selector.ts
+++ b/src/css/Selector.ts
@@ -222,7 +222,8 @@ const operators = {
 function attributeMatches(node: Node, name: string, expectedValue: string, operator: string, caseInsensitive: boolean) {
    const attr = node.attributes.find((attr: Node) => attr.name === name);
    if (!attr) return false;
-	if (attr.value === true) return operator === null;
+	if (operator === null) return true; // `[foo]` only tests for the attribute's presence
+	if (attr.value === true) return false;
    if (attr.value.length > 1) return true;

    const pattern = operators[operator](expectedValue, caseInsensitive ? 'i' : '');
ERR Cannot read properties of undefined (reading 'type')
ERR Cannot read properties of undefined (reading 'type')

~~~

**Assistant**

~~~
A bare attribute selector like `button[foo]` now compiles when the element has a value, as in `<button foo="bar">`.

**Cause:** in `src/css/Selector.ts`, `attributeMatches` only handled a selector with no operator when the attribute also had no value. Otherwise it called `operators[null]`, which threw the error in the issue.

**Fix:** a selector with no operator now matches whenever the attribute is present, whatever its value. Selectors with an operator (`[foo="x"]`, `~=` and so on) behave as before.

**Tests:** I added two CSS samples, and both failed with the issue's error before the fix:
- `attribute-selector-only-name` is the issue's exact example.
- `omit-scoping-attribute-attribute-selector-only-name` covers empty, static, dynamic, mixed and ternary values, plus elements that shouldn't match.

All 46 CSS tests pass. In the full suite, five `custom-elements` tests (timeouts) and the `runtime binding-select` tests still fail. The same ones fail with the original source.

**Not fixed:** I found a separate crash in the same function. A selector that does have an operator throws `Cannot read properties of undefined (reading 'type')` when:
- the attribute is empty, e.g. `<p foo="">` with `[foo="a"]`
- the attribute is a binding, e.g. `<input bind:value>` with `[value="a"]`

It isn't what this issue describes, so I left it alone; it probably deserves its own issue.
~~~

Session completed.
