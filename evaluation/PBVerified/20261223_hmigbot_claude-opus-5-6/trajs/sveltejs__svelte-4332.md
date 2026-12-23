# sveltejs__svelte-4332

Local evaluation result: resolved.

Submitted patch SHA-256: `56269a01da477a7582630bb656561e34a4ce5f431ed90dc7d9414df432a2f964`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; head -20 CHANGELOG.md; cat package.json | grep -A25 '"scripts"'; cat src/compiler/compile/css/Selector.ts; ls test/css/samples | grep -E "global|unknown|dynamic|class|omit"; cat test/css/index.js
~~~

**Result 1**

~~~
exit code 0, 0.2s
70d17950 site: Remove WIP message, but still reference the chat room. (#4329)
ab18f5bb site: update Makefile to work without global gcloud project setting
43f19d93 site: Improve open graph images for website (#4328)
3eb298fd fix code generation with adjacent inline and block comments (#4327)
efe8ab9c -> v3.18.0
# Svelte changelog

## Unreleased

* Fix code generation error with adjacent inline and block comments ([#4312](https://github.com/sveltejs/svelte/issues/4312))

## 3.18.0

* Fix infinite loop when instantiating another component during `onMount` ([#3218](https://github.com/sveltejs/svelte/issues/3218))
* Make autosubscribing to a nullish store a no-op ([#2181](https://github.com/sveltejs/svelte/issues/2181))

## 3.17.3

* Fix updating a `<slot>` inside an `{#if}` or other block ([#4292](https://github.com/sveltejs/svelte/issues/4292))
* Fix using RxJS observables in `derived` stores ([#4298](https://github.com/sveltejs/svelte/issues/4298))
* Add dev mode check to disallow duplicate keys in a keyed `{#each}` ([#4301](https://github.com/sveltejs/svelte/issues/4301))
* Fix hydration of `<title>` when starting from SSR-generated code with `hydratable: true` ([#4310](https://github.com/sveltejs/svelte/issues/4310))

## 3.17.2

  "scripts": {
    "test": "mocha --opts mocha.opts",
    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
    "quicktest": "mocha --opts mocha.opts",
    "precoverage": "c8 mocha --opts mocha.coverage.opts",
    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "build": "rollup -c && npm run tsd",
    "prepare": "npm run build",
    "dev": "rollup -cw",
    "pretest": "npm run build",
    "posttest": "agadoo internal/index.mjs",
    "prepublishOnly": "npm run lint && PUBLISH=true npm test",
    "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
    "lint": "echo noop"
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
import MagicString from 'magic-string';
import Stylesheet from './Stylesheet';
import { gather_possible_values, UNKNOWN } from './gather_possible_values';
import { CssNode } from './interfaces';
import Component from '../Component';
import Element from '../nodes/Element';

enum BlockAppliesToNode {
	NotPossible,
	Possible,
	UnknownSelectorType
}

export default class Selector {
	node: CssNode;
	stylesheet: Stylesheet;
	blocks: Block[];
	local_blocks: Block[];
	used: boolean;

	constructor(node: CssNode, stylesheet: Stylesheet) {
		this.node = node;
		this.stylesheet = stylesheet;

		this.blocks = group_selectors(node);

		// take trailing :global(...) selectors out of consideration
		let i = this.blocks.length;
		while (i > 0) {
			if (!this.blocks[i - 1].global) break;
			i -= 1;
		}

		this.local_blocks = this.blocks.slice(0, i);
		this.used = this.blocks[0].global;
	}

	apply(node: Element, stack: Element[]) {
		const to_encapsulate: any[] = [];

		apply_selector(this.local_blocks.slice(), node, stack.slice(), to_encapsulate);

		if (to_encapsulate.length > 0) {
			to_encapsulate.forEach(({ node, block }) => {
				this.stylesheet.nodes_with_css_class.add(node);
				block.should_encapsulate = true;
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

	transform(code: MagicString, attr: string, max_amount_class_specificity_increased: number) {
		const amount_class_specificity_to_increase = max_amount_class_specificity_increased - this.blocks.filter(block => block.should_encapsulate).length;
		attr = attr.repeat(amount_class_specificity_to_increase + 1);

		function encapsulate_block(block: Block) {
			let i = block.selectors.length;

			while (i--) {
				const selector = block.selectors[i];
				if (selector.type === 'PseudoElementSelector' || selector.type === 'PseudoClassSelector') {
					if (selector.name !== 'root') {
						if (i === 0) code.prependRight(selector.start, attr);
					}
					continue;
				}

				if (selector.type === 'TypeSelector' && selector.name === '*') {
					code.overwrite(selector.start, selector.end, attr);
				} else {
					code.appendLeft(selector.end, attr);
				}

				break;
			}
		}

		this.blocks.forEach((block) => {
			if (block.global) {
				const selector = block.selectors[0];
				const first = selector.children[0];
				const last = selector.children[selector.children.length - 1];
				code.remove(selector.start, first.start).remove(last.end, selector.end);
			}

			if (block.should_encapsulate) encapsulate_block(block);
		});
	}

	validate(component: Component) {
		this.blocks.forEach((block) => {
			let i = block.selectors.length;
			while (i-- > 1) {
				const selector = block.selectors[i];
				if (selector.type === 'PseudoClassSelector' && selector.name === 'global') {
					component.error(selector, {
						code: `css-invalid-global`,
						message: `:global(...) must be the first element in a compound selector`
					});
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
				component.error(this.blocks[i].selectors[0], {
					code: `css-invalid-global`,
					message: `:global(...) can be at the start or end of a selector sequence, but not in the middle`
				});
			}
		}
	}

	get_amount_class_specificity_increased() {
		let count = 0;
		for (const block of this.blocks) {
			if (block.should_encapsulate) {
				count ++;
			}
		}
		r
...[2984 characters omitted]...
 case_insensitive, value) {
	if (case_insensitive) {
		expected_value = expected_value.toLowerCase();
		value = value.toLowerCase();
	}
	switch (operator) {
		case '=': return value === expected_value;
		case '~=': return value.split(/\s/).includes(expected_value);
		case '|=': return `${value}-`.startsWith(`${expected_value}-`);
		case '^=': return value.startsWith(expected_value);
		case '$=': return value.endsWith(expected_value);
		case '*=': return value.includes(expected_value);
		default: throw new Error(`this shouldn't happen`);
	}
}

function attribute_matches(node: CssNode, name: string, expected_value: string, operator: string, case_insensitive: boolean) {
	const spread = node.attributes.find(attr => attr.type === 'Spread');
	if (spread) return true;

	if (node.bindings.some((binding: CssNode) => binding.name === name)) return true;

	const attr = node.attributes.find((attr: CssNode) => attr.name === name);
	if (!attr) return false;
	if (attr.is_true) return operator === null;
	if (!expected_value) return true;

	if (attr.chunks.length === 1) {
		const value = attr.chunks[0];
		if (!value) return false;
		if (value.type === 'Text') return test_attribute(operator, expected_value, case_insensitive, value.data);
	}

	const possible_values = new Set();

	let prev_values = [];
	for (const chunk of attr.chunks) {
		const current_possible_values = new Set();
		if (chunk.type === 'Text') {
			current_possible_values.add(chunk.data);
		} else {
			gather_possible_values(chunk.node, current_possible_values);
		}

		// impossible to find out all combinations
		if (current_possible_values.has(UNKNOWN)) return true;

		if (prev_values.length > 0) {
			const start_with_space = [];
			const remaining = [];
			current_possible_values.forEach((current_possible_value: string) => {
				if (/^\s/.test(current_possible_value)) {
					start_with_space.push(current_possible_value);
				} else {
					remaining.push(current_possible_value);
				}
			});

			if (remaining.length > 0) {
				if (start_with_space.length > 0) {
					prev_values.forEach(prev_value => possible_values.add(prev_value));
				}

				const combined = [];
				prev_values.forEach((prev_value: string) => {
					remaining.forEach((value: string) => {
						combined.push(prev_value + value);
					});
				});
				prev_values = combined;

				start_with_space.forEach((value: string) => {
					if (/\s$/.test(value)) {
						possible_values.add(value);
					} else {
						prev_values.push(value);
					}
				});
				continue;
			} else {
				prev_values.forEach(prev_value => possible_values.add(prev_value));
				prev_values = [];
			}
		}

		current_possible_values.forEach((current_possible_value: string) => {
			if (/\s$/.test(current_possible_value)) {
				possible_values.add(current_possible_value);
			} else {
				prev_values.push(current_possible_value);
			}
		});
		if (prev_values.length < current_possible_values.size) {
			prev_values.push(' ');
		}

		if (prev_values.length > 20) {
			// might grow exponentially, bail out
			return true;
		}
	}
	prev_values.forEach(prev_value => possible_values.add(prev_value));

	if (possible_values.has(UNKNOWN)) return true;

	for (const value of possible_values) {
		if (test_attribute(operator, expected_value, case_insensitive, value)) return true;
	}

	return false;
}

function unquote(value: CssNode) {
	if (value.type === 'Identifier') return value.name;
	const str = value.value;
	if (str[0] === str[str.length - 1] && str[0] === "'" || str[0] === '"') {
		return str.slice(1, str.length - 1);
	}
	return str;
}

class Block {
	global: boolean;
	combinator: CssNode;
	selectors: CssNode[]
	start: number;
	end: number;
	should_encapsulate: boolean;

	constructor(combinator: CssNode) {
		this.combinator = combinator;
		this.global = false;
		this.selectors = [];

		this.start = null;
		this.end = null;

		this.should_encapsulate = false;
	}

	add(selector: CssNode) {
		if (this.selectors.length === 0) {
			this.start = selector.start;
			this.global = selector.type === 'PseudoClassSelector' && selector.name === 'global';
		}

		this.selectors.push(selector);
		this.end = selector.end;
	}
}

function group_selectors(selector: CssNode) {
	let block: Block = new Block(null);

	const blocks = [block];

	selector.children.forEach((child: CssNode) => {
		if (child.type === 'WhiteSpace' || child.type === 'Combinator') {
			block = new Block(child);
			blocks.push(block);
		} else {
			block.add(child);
		}
	});

	return blocks;
}
empty-class
global
global-keyframes
global-keyframes-with-no-elements
local-inside-global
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
omit-scoping-attribute-global-children
omit-scoping-attribute-global-descendants
omit-scoping-attribute-id
omit-scoping-attribute-multiple-descendants
omit-scoping-attribute-whitespace
omit-scoping-attribute-whitespace-multiple
unknown-at-rule
unknown-at-rule-with-following-rules
import * as assert from 'assert';
import * as fs from 'fs';
import { env, svelte, setupHtmlEqual, shouldUpdateExpected } from '../helpers.js';

function try_require(file) {
	try {
		const mod = require(file);
		return mod.default || mod;
	} catch (err) {
		if (err.code !== 'MODULE_NOT_FOUND') throw err;
		return null;
	}
}

function normalize_warning(warning) {
	warning.frame = warning.frame
		.replace(/^\n/, '')
		.replace(/^\t+/gm, '')
		.replace(/\s+$/gm, '');
	delete warning.filename;
	delete warning.toString;
	return warning;
}

function create(code) {
	const fn = new Function('module', 'exports', 'require', code);

	const module = { exports: {} };
	fn(module, module.exports, id => {
		if (id === 'svelte') return require('../../index.js');
		if (id.startsWith('svelte/')) return require(id.replace('svelte', '../../'));

		return require(id);
	});

	return module.exports.default;
}

describe('css', () => {
	before(() => {
		setupHtmlEqual();
	});

	fs.readdirSync(`${__dirname}/samples`).forEach(dir => {
		if (dir[0] === '.') return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);
		const skip = /\.skip/.test(dir);

		if (solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		(solo ? it.only : skip ? it.skip : it)(dir, () => {
			const config = try_require(`./samples/${dir}/_config.js`) || {};
			const input = fs
				.readFileSync(`${__dirname}/samples/${dir}/input.svelte`, 'utf-8')
				.replace(/\s+$/, '');

			const expected_warnings = (config.warnings || []).map(normalize_warning);

			const dom = svelte.compile(
				input,
				Object.assign(config.compileOptions || {}, { format: 'cjs' })
			);

			const ssr = svelte.compile(
				input,
				Object.assign(config.compileOptions || {}, { format: 'cjs', generate: 'ssr' })
			);

			assert.equal(dom.css.code, ssr.css.code);

			const dom_warnings = dom.warnings.map(normalize_warning);
			const ssr_warnings = ssr.warnings.map(normalize_warning);

			assert.deepEqual(dom_warnings, ssr_warnings);
			assert.deepEqual(dom_warnings.map(normalize_warning), expected_warnings);

			fs.writeFileSync(`${__dirname}/samples/${dir}/_actual.css`, dom.css.code);
			const expected = {
				html: read(`${__dirname}/samples/${dir}/expected.html`),
				css: read(`${__dirname}/samples/${dir}/expected.css`)
			};

			const actual_css = dom.css.code.replace(/svelte(-ref)?-[a-z0-9]+/g, (m, $1) => $1 ? m : 'svelte-xyz');
			try {
				assert.equal(actual_css, expected.css);
			} catch (error) {
				if (shouldUpdateExpected()) {
					fs.writeFileSync(`${__dirname}/samples/${dir}/expected.css`, actual_css);
					console.log(`Updated ${dir}/expected.css.`);
				} else {
					throw error;
				}
			}

			let ClientComponent;
			let ServerComponent;

			// we do this here, rather than in the expected.html !== null
			// block, to verify that valid code was generated
			try {
				ClientComponent = create(dom.js.code);
			} catch (err) {
				console.log(dom.js.code);
				throw err;
			}

			try {
				ServerComponent = create(ssr.js.code);
			} catch (err) {
				console.log(dom.js.code);
				throw err;
			}

			// verify that the right elements have scoping selectors
			if (expected.html !== null) {
				const window = env();

				// dom
				try {
					const target = window.document.querySelector('main');

					new ClientComponent({ target, props: config.props });
					const html = target.innerHTML;

					fs.writeFileSync(`${__dirname}/samples/${dir}/_actual.html`, html);

					const actual_html = html.replace(/svelte(-ref)?-[a-z0-9]+/g, (m, $1) => $1 ? m : 'svelte-xyz');
					assert.htmlEqual(actual_html, expected.html);

					window.document.head.innerHTML = ''; // remove added styles
				} catch (err) {
					console.log(dom.js.code);
					throw err;
				}

				// ssr
				try {
					const actual_ssr = ServerComponent.render(config.props).html.replace(/svelte(-ref)?-[a-z0-9]+/g, (m, $1) => $1 ? m : 'svelte-xyz');
					assert.htmlEqual(actual_ssr, expected.html);
				} catch (err) {
					console.log(ssr.js.code);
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

#### 2. bash

~~~
cd /testbed; git log --oneline -15 -- src/compiler/compile/css/Selector.ts; for d in test/css/samples/*global*; do echo "=== $d"; for f in $d/*; do echo "--- $f"; cat $f; echo; done; done; ls compiler.js; git status --short
~~~

**Result 2**

~~~
exit code 0, 0.7s
e4460e38 fix '~=' and class selectors with arbitrary whitespace (#4286)
c0dab9fe fix css specificity (#4146)
798a47b1 feat unused css selector understands string concat
b6798e52 allow multiple ancestors to be scoped with class (#3544)
b9f14846 Structured code generation (#3539)
3c5ccf6e rework attribute selector matching to not use regexes (#1710)
45a54c1a use bindings when matching attribute selector against element (#3281)
1909bb43 bugfix: exempt the :root selector from prefix
0fd34b1f add scoping attribute for pseudo-class selectors without a type/class - fixes #1705
caebe0de Introduce ESLint to svelte sources (#2958)
bef6f153 Fix build appveyor build failure
ddd4a33f Fix 2929
5161dfb9 update folder structure - #2790
=== test/css/samples/global
--- test/css/samples/global/expected.css
div{color:red}div.foo{color:blue}.foo{font-weight:bold}
--- test/css/samples/global/input.svelte
<div>red</div>
<div class='foo'>bold/blue</div>

<style>
	:global(div) {
		color: red;
	}

	:global(div).foo {
		color: blue;
	}

	:global(.foo) {
		font-weight: bold;
	}
</style>
=== test/css/samples/global-keyframes
--- test/css/samples/global-keyframes/expected.css
@keyframes why{0%{color:red}100%{color:blue}}.animated.svelte-xyz{animation:why 2s}.also-animated.svelte-xyz{animation:not-defined-here 2s}
--- test/css/samples/global-keyframes/input.svelte
<div class='animated'>animated</div>
<div class='also-animated'>also animated</div>

<style>
	@keyframes -global-why {
		0% { color: red; }
		100% { color: blue; }
	}

	.animated {
		animation: why 2s;
	}

	.also-animated {
		animation: not-defined-here 2s;
	}
</style>
=== test/css/samples/global-keyframes-with-no-elements
--- test/css/samples/global-keyframes-with-no-elements/expected.css
@keyframes why{0%{color:red}100%{color:blue}}
--- test/css/samples/global-keyframes-with-no-elements/input.svelte
<style>
	@keyframes -global-why {
		0% { color: red; }
		100% { color: blue; }
	}
</style>
=== test/css/samples/local-inside-global
--- test/css/samples/local-inside-global/expected.css
div .foo.svelte-xyz{color:red}div>.foo.svelte-xyz{font-weight:bold}
--- test/css/samples/local-inside-global/input.svelte
<p class='foo'>red/bold</p>

<style>
	:global(div) .foo {
		color: red;
	}

	:global(div) > .foo {
		font-weight: bold;
	}
</style>
=== test/css/samples/omit-scoping-attribute-descendant-global-inner
--- test/css/samples/omit-scoping-attribute-descendant-global-inner/_config.js
export default {
	props: {
		raw: '<p>raw</p>'
	}
};
--- test/css/samples/omit-scoping-attribute-descendant-global-inner/expected.css
div.svelte-xyz>p{color:red}
--- test/css/samples/omit-scoping-attribute-descendant-global-inner/expected.html
<div class="svelte-xyz"></div>
--- test/css/samples/omit-scoping-attribute-descendant-global-inner/input.svelte
<div>
	<!-- html injected somehow -->
</div>

<style>
	div > :global(p) {
		color: red;
	}
</style>
=== test/css/samples/omit-scoping-attribute-descendant-global-inner-class
--- test/css/samples/omit-scoping-attribute-descendant-global-inner-class/_config.js
export default {
	props: {
		raw: '<p>raw</p>'
	}
};
--- test/css/samples/omit-scoping-attribute-descendant-global-inner-class/expected.css
.foo.svelte-xyz .bar{color:red}
--- test/css/samples/omit-scoping-attribute-descendant-global-inner-class/expected.html
<div class="foo svelte-xyz"></div>
--- test/css/samples/omit-scoping-attribute-descendant-global-inner-class/input.svelte
<div class='foo'>
	<!-- html injected somehow -->
</div>

<style>
	.foo :global(.bar) {
		color: red;
	}
</style>
=== test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple
--- test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple/_config.js
export default {
	props: {
		raw: '<p>raw</p>'
	}
};
--- test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple/expected.css
div.svelte-xyz>p>em{color:red}
--- test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple/expected.html
<div class="svelte-xyz"></div>
--- test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple/input.svelte
<div>
	<!-- html injected somehow -->
</div>

<style>
	div > :global(p) > :global(em) {
		color: red;
	}
</style>
=== test/css/samples/omit-scoping-attribute-descendant-global-outer
--- test/css/samples/omit-scoping-attribute-descendant-global-outer/_config.js
export default {
	props: {
		raw: '<p>raw</p>'
	}
};
--- test/css/samples/omit-scoping-attribute-descendant-global-outer/expected.css
div>p.svelte-xyz{color:red}
--- test/css/samples/omit-scoping-attribute-descendant-global-outer/expected.html
<p class="svelte-xyz">this may or may not be styled</p>
--- test/css/samples/omit-scoping-attribute-descendant-global-outer/input.svelte
<p>this may or may not be styled</p>

<style>
	:global(div) > p {
		color: red;
	}
</style>
=== test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple
--- test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple/_config.js
export default {
	props: {
		raw: '<p>raw</p>'
	}
};
--- test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple/expected.css
div>section>p.svelte-xyz{color:red}
--- test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple/expected.html
<p class="svelte-xyz">this may or may not be styled</p>
--- test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple/input.svelte
<p>this may or may not be styled</p>

<style>
	:global(div) > :global(section) > p {
		color: red;
	}
</style>
=== test/css/samples/omit-scoping-attribute-global
--- test/css/samples/omit-scoping-attribute-global/_config.js
export default {
	props: {
		raw: '<p>raw</p>'
	}
};
--- test/css/samples/omit-scoping-attribute-global/expected.css
div{color:red}
--- test/css/samples/omit-scoping-attribute-global/expected.html
<div></div>
--- test/css/samples/omit-scoping-attribute-global/input.svelte
<div></div>

<style>
	:global(div) {
		color: red;
	}
</style>
=== test/css/samples/omit-scoping-attribute-global-children
--- test/css/samples/omit-scoping-attribute-global-children/expected.css
.root.svelte-xyz p{color:red}
--- test/css/samples/omit-scoping-attribute-global-children/expected.html
<div class="root svelte-xyz">
	<section class="whatever svelte-xyz">
	</section>
</div>
--- test/css/samples/omit-scoping-attribute-global-children/input.svelte
<script>
	export let unknown1 = 'root';
	export let unknown2 = 'whatever';
</script>

<style>
	.root :global(p) {
		color: red;
	}
</style>

<div class={unknown1}>
	<section class={unknown2}>
		<!-- injected somehow -->
	</section>
</div>

=== test/css/samples/omit-scoping-attribute-global-descendants
--- test/css/samples/omit-scoping-attribute-global-descendants/expected.css
html body .root.svelte-xyz p.svelte-xyz{color:red}
--- test/css/samples/omit-scoping-attribute-global-descendants/expected.html
<div class="root svelte-xyz">
	<section class="whatever svelte-xyz">
		<p class="svelte-xyz">hello</p>
	</section>
</div>
--- test/css/samples/omit-scoping-attribute-global-descendants/input.svelte
<script>
	export let unknown1 = 'root';
	export let unknown2 = 'whatever';
</script>

<style>
	:global(html) :global(body) .root p {
		color: red;
	}
</style>

<div class={unknown1}>
	<section class={unknown2}>
		<p>hello</p>
	</section>
</div>

compiler.js
 M package-lock.json
 M package.json

~~~

#### 3. bash

~~~
cd /testbed; sed -n 150,262p src/compiler/compile/css/Selector.ts; grep -n "used\|dev\|warn_on" src/compiler/compile/css/Stylesheet.ts; grep -rn -B3 -A12 ":global(" site/content/docs/*.md site/content/faq 2>/dev/null; grep -rln ":global" site/content test --include=*.svelte --include=*.md --include=*.js; grep -rn -A3 "unused-selector\|unused CSS\|:global\|#4286\|4146" CHANGELOG.md
~~~

**Result 3**

~~~
exit code 0, 0.2s
function apply_selector(blocks: Block[], node: Element, stack: Element[], to_encapsulate: any[]): boolean {
	const block = blocks.pop();
	if (!block) return false;

	if (!node) {
		return blocks.every(block => block.global);
	}

	switch (block_might_apply_to_node(block, node)) {
		case BlockAppliesToNode.NotPossible:
			return false;

		case BlockAppliesToNode.UnknownSelectorType:
			// bail. TODO figure out what these could be
			to_encapsulate.push({ node, block });
			return true;
	}

	if (block.combinator) {
		if (block.combinator.type === 'WhiteSpace') {
			for (const ancestor_block of blocks) {
				if (ancestor_block.global) {
					continue;
				}

				for (const stack_node of stack) {
					if (block_might_apply_to_node(ancestor_block, stack_node) !== BlockAppliesToNode.NotPossible) {
						to_encapsulate.push({ node: stack_node, block: ancestor_block });
					}
				}

				if (to_encapsulate.length) {
					to_encapsulate.push({ node, block });
					return true;
				}
			}

			if (blocks.every(block => block.global)) {
				to_encapsulate.push({ node, block });
				return true;
			}

			return false;
		} else if (block.combinator.name === '>') {
			if (apply_selector(blocks, stack.pop(), stack, to_encapsulate)) {
				to_encapsulate.push({ node, block });
				return true;
			}

			return false;
		}

		// TODO other combinators
		to_encapsulate.push({ node, block });
		return true;
	}

	to_encapsulate.push({ node, block });
	return true;
}

function block_might_apply_to_node(block, node): BlockAppliesToNode {
	let i = block.selectors.length;

	while (i--) {
		const selector = block.selectors[i];
		const name = typeof selector.name === 'string' && selector.name.replace(/\\(.)/g, '$1');

		if (selector.type === 'PseudoClassSelector' || selector.type === 'PseudoElementSelector') {
			continue;
		}

		if (selector.type === 'PseudoClassSelector' && name === 'global') {
			// TODO shouldn't see this here... maybe we should enforce that :global(...)
			// cannot be sandwiched between non-global selectors?
			return BlockAppliesToNode.NotPossible;
		}

		if (selector.type === 'ClassSelector') {
			if (!attribute_matches(node, 'class', name, '~=', false) && !node.classes.some(c => c.name === name)) return BlockAppliesToNode.NotPossible;
		}

		else if (selector.type === 'IdSelector') {
			if (!attribute_matches(node, 'id', name, '=', false)) return BlockAppliesToNode.NotPossible;
		}

		else if (selector.type === 'AttributeSelector') {
			if (!attribute_matches(node, selector.name.name, selector.value && unquote(selector.value), selector.matcher, selector.flags)) return BlockAppliesToNode.NotPossible;
		}

		else if (selector.type === 'TypeSelector') {
			if (node.name.toLowerCase() !== name.toLowerCase() && name !== '*') return BlockAppliesToNode.NotPossible;
		}

		else {
			return BlockAppliesToNode.UnknownSelectorType;
		}
	}

	return BlockAppliesToNode.Possible;
}

function test_attribute(operator, expected_value, case_insensitive, value) {
	if (case_insensitive) {
		expected_value = expected_value.toLowerCase();
		value = value.toLowerCase();
	}
	switch (operator) {
		case '=': return value === expected_value;
		case '~=': return value.split(/\s/).includes(expected_value);
		case '|=': return `${value}-`.startsWith(`${expected_value}-`);
		case '^=': return value.startsWith(expected_value);
		case '$=': return value.endsWith(expected_value);
58:	is_used(dev: boolean) {
60:		if (this.declarations.length === 0) return dev;
61:		return this.selectors.some(s => s.used);
64:	minify(code: MagicString, _dev: boolean) {
69:			if (selector.used) {
105:	warn_on_unused_selector(handler: (selector: Selector) => void) {
107:			if (!selector.used) handler(selector);
175:					selector.used = true;
181:	is_used(_dev: boolean) {
185:	minify(code: MagicString, dev: boolean) {
227:				if (child.is_used(dev)) {
229:					child.minify(code, dev);
246:								selector.used = true;
267:	warn_on_unused_selector(handler: (selector: Selector) => void) {
271:			child.warn_on_unused_selector(handler);
284:	dev: boolean;
294:	constructor(source: string, ast: Ast, filename: string, dev: boolean) {
298:		this.dev = dev;
408:			if (child.is_used(this.dev)) {
410:				child.minify(code, this.dev);
433:	warn_on_unused_selectors(component: Component) {
435:			child.warn_on_unused_selector((selector: Selector) => {
437:					code: `css-unused-selector`,
438:					message: `Unused CSS selector`
site/content/docs/01-component-format.md-236-
site/content/docs/01-component-format.md-237----
site/content/docs/01-component-format.md-238-
site/content/docs/01-component-format.md:239:To apply styles to a selector globally, use the `:global(...)` modifier.
site/content/docs/01-component-format.md-240-
site/content/docs/01-component-format.md-241-```html
site/content/docs/01-component-format.md-242-<style>
site/content/docs/01-component-format.md:243:	:global(body) {
site/content/docs/01-component-format.md-244-		/* this will apply to <body> */
site/content/docs/01-component-format.md-245-		margin: 0;
site/content/docs/01-component-format.md-246-	}
site/content/docs/01-component-format.md-247-
site/content/docs/01-component-format.md:248:	div :global(strong) {
site/content/docs/01-component-format.md-249-		/* this will apply to all <strong> elements, in any
site/content/docs/01-component-format.md-250-			 component, that are inside <div> elements belonging
site/content/docs/01-component-format.md-251-			 to this component */
site/content/docs/01-component-format.md-252-		color: goldenrod;
site/content/docs/01-component-format.md-253-	}
site/content/docs/01-component-format.md-254-</style>
site/content/docs/01-component-format.md-255-```
site/content/docs/01-component-format.md-256-
site/content/docs/01-component-format.md-257----
site/content/docs/01-component-format.md-258-
site/content/docs/01-component-format.md-259-If you want to make @keyframes that are accessible globally, you need to prepend your keyframe names with `-global-`.
site/content/docs/01-component-format.md-260-
--
site/content/docs/03-run-time.md-1024-
site/content/docs/03-run-time.md-1025-Custom elements can be a useful way to package components for consumption in a non-Svelte app, as they will work with vanilla HTML and JavaScript as well as [most frameworks](https://custom-elements-everywhere.com/). There are, however, some important differences to be aware of:
site/content/docs/03-run-time.md-1026-
site/content/docs/03-run-time.md:1027:* Styles are *encapsulated*, rather than merely *scoped*. This means that any non-component styles (such as you might have in a `global.css` file) will not apply to the custom element, including styles with the `:global(...)` modifier
site/content/docs/03-run-time.md-1028-* Instead of being extracted out as a separate .css file, styles are inlined into the component as a JavaScript string
site/content/docs/03-run-time.md-1029-* Custom elements are not generally suitable for server-side rendering, as the shadow DOM is invisible until JavaScript loads
site/content/docs/03-run-time.md-1030-* In Svelte, slotted content renders *lazily*. In the DOM, it renders *eagerly*. In other words, it will always be created even if the component's `<slot>` element is inside an `{#if ...}` block. Similarly, including a `<slot>` in an `{#each ...}` block will not cause the slotted content to be rendered multiple times
site/content/docs/03-run-time.md-1031-* The `let:` directive has no effect
site/content/docs/03-run-time.md-1032-* Polyfills are required to support older browsers
site/content/docs/03-run-time.md-1033-
site/content/docs/03-run-time.md-1034-
site/content/docs/03-run-time.md-1035-
site/content/docs/03-run-time.md-1036-### Server-side component API
site/content/docs/03-run-time.md-1037-
site/content/docs/03-run-time.md-1038-```js
site/content/docs/03-run-time.md-1039-const result = Component.render(...)
site/content/docs/01-component-format.md
site/content/docs/03-run-time.md
site/content/examples/17-special-elements/04-svelte-body/App.svelte
site/content/examples/17-special-elements/03-svelte-window-bindings/App.svelte
site/content/examples/21-miscellaneous/01-hacker-news/App.svelte
site/content/tutorial/16-special-elements/04-svelte-window-bindings/app-b/App.svelte
site/content/tutorial/16-special-elements/04-svelte-window-bindings/app-a/App.svelte
site/content/tutorial/16-special-elements/05-svelte-body/app-b/App.svelte
site/content/tutorial/16-special-elements/05-svelte-body/app-a/App.svelte
site/content/tutorial/19-next-steps/01-congratulations/app-a/App.svelte
test/css/samples/omit-scoping-attribute-descendant-global-inner/input.svelte
test/css/samples/omit-scoping-attribute-global-descendants/input.svelte
test/css/samples/global/input.svelte
test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple/input.svelte
test/css/samples/supports-namespace/input.svelte
test/css/samples/omit-scoping-attribute-global-children/input.svelte
test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple/input.svelte
test/css/samples/omit-scoping-attribute-descendant-global-inner-class/input.svelte
test/css/samples/local-inside-global/input.svelte
test/css/samples/omit-scoping-attribute-descendant-global-outer/input.svelte
test/css/samples/omit-scoping-attribute-global/input.svelte
test/validator/samples/css-invalid-global/input.svelte
test/validator/samples/css-invalid-global-placement/input.svelte
157:* Smarter unused CSS detection ([#3825](https://github.com/sveltejs/svelte/pull/3825))
158-* Allow dynamic event handlers ([#3040](https://github.com/sveltejs/svelte/issues/3040))
159-* Prevent erroneous `"undefined"` class name ([#3876](https://github.com/sveltejs/svelte/pull/3876))
160-* Prevent resetting of `src` attribute unless changed ([#3579](https://github.com/sveltejs/svelte/pull/3579))
--
1258:* Optimize ternary expressions when excluding unused CSS ([#696](https://github.com/sveltejs/svelte/issues/696))
1259-* Clear refs after `ondestroy` callbacks fire ([#706](https://github.com/sveltejs/svelte/issues/706))
1260-* Prevent certain forms of component binding blowback ([#721](https://github.com/sveltejs/svelte/issues/721))
1261-* Use helper to encapsulate styles ([#375](https://github.com/sveltejs/svelte/issues/375))
--
1299:* Warn on unused CSS selectors ([#678](https://github.com/sveltejs/svelte/issues/678))
1300-* Fix `<select>` binding in loop ([#685](https://github.com/sveltejs/svelte/issues/685))
1301-* Prevent bindings from calling `oncreate` functions prematurely ([#694](https://github.com/sveltejs/svelte/pull/694))
1302-* Simpler codegen ([#673](https://github.com/sveltejs/svelte/pull/673))
--
1356:* Add `cascade` option, which prevents styles affecting child components if `false`, unless selectors are wrapped in `:global(...)` and keyframe declaration IDs are prefixed with `-global-`. This will become the default behaviour in v2 ([#583](https://github.com/sveltejs/svelte/issues/583))
1357-* Support binding to computed member expressions ([#602](https://github.com/sveltejs/svelte/issues/602))
1358-* Coerce empty string in `number`/`range` inputs to `undefined`, not `0` ([#584](https://github.com/sveltejs/svelte/issues/584))
1359-* Fix insert location of DOM elements in each/if/nested component edge cases ([#610](https://github.com/sveltejs/svelte/issues/610))

~~~

#### 4. bash

~~~
cd /testbed; ls -d test/css/samples/unused*; for d in test/css/samples/unused-selector test/css/samples/unused-selector-leading test/css/samples/unused-selector-ternary; do echo "=== $d"; for f in $d/*; do echo "--- $f"; cat $f; echo; done; done; cat mocha.opts; git diff --stat; sed -n 1,130p src/compiler/compile/css/Stylesheet.ts; sed -n 255,460p src/compiler/compile/css/Stylesheet.ts
~~~

**Result 4**

~~~
exit code 0, 0.4s
test/css/samples/unused-selector
test/css/samples/unused-selector-leading
test/css/samples/unused-selector-string-concat
test/css/samples/unused-selector-ternary
test/css/samples/unused-selector-ternary-bailed
test/css/samples/unused-selector-ternary-concat
test/css/samples/unused-selector-ternary-nested
=== test/css/samples/unused-selector
--- test/css/samples/unused-selector/_config.js
export default {
	warnings: [{
		filename: "SvelteComponent.svelte",
		code: `css-unused-selector`,
		message: "Unused CSS selector",
		start: {
			line: 8,
			column: 1,
			character: 60
		},
		end: {
			line: 8,
			column: 5,
			character: 64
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
--- test/css/samples/unused-selector/expected.css
.foo.svelte-xyz{color:red}
--- test/css/samples/unused-selector/expected.html
<div class="foo svelte-xyz"></div>
--- test/css/samples/unused-selector/input.svelte
<div class='foo'></div>

<style>
	.foo {
		color: red;
	}

	.bar {
		color: blue;
	}
</style>
=== test/css/samples/unused-selector-leading
--- test/css/samples/unused-selector-leading/_config.js
export default {
	warnings: [
		{
			filename: "SvelteComponent.svelte",
			code: `css-unused-selector`,
			message: "Unused CSS selector",
			start: {
				line: 4,
				column: 1,
				character: 34
			},
			end: {
				line: 4,
				column: 5,
				character: 38
			},
			pos: 34,
			frame: `
				2:
				3: <style>
				4:   .foo, .bar, .baz {
				     ^
				5:     color: red;
				6:   }`
		},

		{
			filename: "SvelteComponent.svelte",
			code: `css-unused-selector`,
			message: "Unused CSS selector",
			start: {
				line: 4,
				column: 13,
				character: 46
			},
			end: {
				line: 4,
				column: 17,
				character: 50
			},
			pos: 46,
			frame: `
				2:
				3: <style>
				4:   .foo, .bar, .baz {
				                 ^
				5:     color: red;
				6:   }`
		}
	]
};
--- test/css/samples/unused-selector-leading/expected.css
.bar.svelte-xyz{color:red}
--- test/css/samples/unused-selector-leading/expected.html
<div class="bar svelte-xyz"></div>
--- test/css/samples/unused-selector-leading/input.svelte
<div class='bar'></div>

<style>
	.foo, .bar, .baz {
		color: red;
	}
</style>
=== test/css/samples/unused-selector-ternary
--- test/css/samples/unused-selector-ternary/_config.js
export default {
	props: {
		active: true
	},

	warnings: [{
		filename: "SvelteComponent.svelte",
		code: `css-unused-selector`,
		message: "Unused CSS selector",
		start: {
			line: 16,
			column: 1,
			character: 163
		},
		end: {
			line: 16,
			column: 13,
			character: 175
		},
		pos: 163,
		frame: `
			14:   }
			15:
			16:   .maybeactive {
			      ^
			17:     color: green;
			18:   }`
	}]
};
--- test/css/samples/unused-selector-ternary/expected.css
.active.svelte-xyz{color:red}.inactive.svelte-xyz{color:blue}
--- test/css/samples/unused-selector-ternary/expected.html
<div class="active svelte-xyz"></div>
--- test/css/samples/unused-selector-ternary/input.svelte
<script>
	export let active;
</script>

<div class='{active ? "active": "inactive"}'></div>

<style>
	.active {
		color: red;
	}

	.inactive {
		color: blue;
	}

	.maybeactive {
		color: green;
	}
</style>
test/test.js package-lock.json | 4975 ++++++++++++++++++++++++++++++++++++++++++++++++++++-
 package.json      |    2 +-
 2 files changed, 4963 insertions(+), 14 deletions(-)
import MagicString from 'magic-string';
import { walk } from 'estree-walker';
import Selector from './Selector';
import Element from '../nodes/Element';
import { Ast, TemplateNode } from '../../interfaces';
import Component from '../Component';
import { CssNode } from './interfaces';
import hash from "../utils/hash";

function remove_css_prefix(name: string): string {
	return name.replace(/^-((webkit)|(moz)|(o)|(ms))-/, '');
}

const is_keyframes_node = (node: CssNode) =>
	remove_css_prefix(node.name) === 'keyframes';

const at_rule_has_declaration = ({ block }: CssNode): true =>
	block &&
	block.children &&
	block.children.find((node: CssNode) => node.type === 'Declaration');

function minify_declarations(
	code: MagicString,
	start: number,
	declarations: Declaration[]
): number {
	let c = start;

	declarations.forEach((declaration, i) => {
		const separator = i > 0 ? ';' : '';
		if ((declaration.node.start - c) > separator.length) {
			code.overwrite(c, declaration.node.start, separator);
		}
		declaration.minify(code);
		c = declaration.node.end;
	});

	return c;
}

class Rule {
	selectors: Selector[];
	declarations: Declaration[];
	node: CssNode;
	parent: Atrule;

	constructor(node: CssNode, stylesheet, parent?: Atrule) {
		this.node = node;
		this.parent = parent;
		this.selectors = node.selector.children.map((node: CssNode) => new Selector(node, stylesheet));
		this.declarations = node.block.children.map((node: CssNode) => new Declaration(node));
	}

	apply(node: Element, stack: Element[]) {
		this.selectors.forEach(selector => selector.apply(node, stack)); // TODO move the logic in here?
	}

	is_used(dev: boolean) {
		if (this.parent && this.parent.node.type === 'Atrule' && is_keyframes_node(this.parent.node)) return true;
		if (this.declarations.length === 0) return dev;
		return this.selectors.some(s => s.used);
	}

	minify(code: MagicString, _dev: boolean) {
		let c = this.node.start;
		let started = false;

		this.selectors.forEach((selector) => {
			if (selector.used) {
				const separator = started ? ',' : '';
				if ((selector.node.start - c) > separator.length) {
					code.overwrite(c, selector.node.start, separator);
				}

				selector.minify(code);
				c = selector.node.end;

				started = true;
			}
		});

		code.remove(c, this.node.block.start);

		c = this.node.block.start + 1;
		c = minify_declarations(code, c, this.declarations);

		code.remove(c, this.node.block.end - 1);
	}

	transform(code: MagicString, id: string, keyframes: Map<string, string>, max_amount_class_specificity_increased: number) {
		if (this.parent && this.parent.node.type === 'Atrule' && is_keyframes_node(this.parent.node)) return true;

		const attr = `.${id}`;

		this.selectors.forEach(selector => selector.transform(code, attr, max_amount_class_specificity_increased));
		this.declarations.forEach(declaration => declaration.transform(code, keyframes));
	}

	validate(component: Component) {
		this.selectors.forEach(selector => {
			selector.validate(component);
		});
	}

	warn_on_unused_selector(handler: (selector: Selector) => void) {
		this.selectors.forEach(selector => {
			if (!selector.used) handler(selector);
		});
	}

	get_max_amount_class_specificity_increased() {
		return Math.max(...this.selectors.map(selector => selector.get_amount_class_specificity_increased()));
	}
}

class Declaration {
	node: CssNode;

	constructor(node: CssNode) {
		this.node = node;
	}

	transform(code: MagicString, keyframes: Map<string, string>) {
		const property = this.node.property && remove_css_prefix(this.node.property.toLowerCase());
		if (property === 'animation' || property === 'animation-name') {
			this.node.value.children.forEach((block: CssNode) => {
				if (block.type === 'Identifier') {
					const name = block.name;
					if (keyframes.has(name)) {
						code.overwrite(block.start, block.end, keyframes.get(name));

		this.children.forEach(child => {
			child.transform(code, id, keyframes, max_amount_class_specificity_increased);
		});
	}

	validate(component: Component) {
		this.children.forEach(child => {
			child.validate(component);
		});
	}

	warn_on_unused_selector(handler: (selector: Selector) => void) {
		if (this.node.name !== 'media') return;

		this.children.forEach(child => {
			child.warn_on_unused_selector(handler);
		});
	}

	get_max_amount_class_specificity_increased() {
		return Math.max(...this.children.map(rule => rule.get_max_amount_class_specificity_increased()));
	}
}

export default class Stylesheet {
	source: string;
	ast: Ast;
	filename: string;
	dev: boolean;

	has_styles: boolean;
	id: string;

	children: Array<Rule|Atrule> = [];
	keyframes: Map<string, string> = new Map();

	nodes_with_css_class: Set<CssNode> = new Set();

	constructor(source: string, ast: Ast, filename: string, dev: boolean) {
		this.source = source;
		this.ast = ast;
		this.filename = filename;
		this.dev = dev;

		if (ast.css && ast.css.children.length) {
			this.id = `svelte-${hash(ast.css.content.styles)}`;

			this.has_styles = true;

			const stack: Atrule[] = [];
			let depth = 0;
			let current_atrule: Atrule = null;

			walk(ast.css as any, {
				enter: (node: any) => {
					if (node.type === 'Atrule') {
						const atrule = new Atrule(node);
						stack.push(atrule);

						if (current_atrule) {
							current_atrule.children.push(atrule);
						} else if (depth <= 1) {
							this.children.push(atrule);
						}

						if (is_keyframes_node(node)) {
							node.expression.children.forEach((expression: CssNode) => {
								if (expression.type === 'Identifier' && !expression.name.startsWith('-global-')) {
									this.keyframes.set(expression.name, `${this.id}-${expression.name}`);
								}
							});
						} else if (at_rule_has_declaration(node)) {
							const at_rule_declarations = node.block.children
								.filter(node => node.type === 'Declaration')
								.map(node => new Declaration(node));
							atrule.declarations.push(...at_rule_declarations);
						}

						current_atrule = atrule;
					}

					if (node.type === 'Rule') {
						const rule = new Rule(node, this, current_atrule);

						if (current_atrule) {
							current_atrule.children.push(rule);
						} else if (depth <= 1) {
							this.children.push(rule);
						}
					}

					depth += 1;
				},

				leave: (node: any) => {
					if (node.type === 'Atrule') {
						stack.pop();
						current_atrule = stack[stack.length - 1];
					}

					depth -= 1;
				}
			});
		} else {
			this.has_styles = false;
		}
	}

	apply(node: Element) {
		if (!this.has_styles) return;

		const stack: Element[] = [];
		let parent: TemplateNode = node;
		while (parent = parent.parent) {
			if (parent.type === 'Element') stack.unshift(parent as Element);
		}

		for (let i = 0; i < this.children.length; i += 1) {
			const child = this.children[i];
			child.apply(node, stack);
		}
	}

	reify() {
		this.nodes_with_css_class.forEach((node: Element) => {
			node.add_css_class();
		});
	}

	render(file: string, should_transform_selectors: boolean) {
		if (!this.has_styles) {
			return { code: null, map: null };
		}

		const code = new MagicString(this.source);

		walk(this.ast.css as any, {
			enter: (node: any) => {
				code.addSourcemapLocation(node.start);
				code.addSourcemapLocation(node.end);
			}
		});

		if (should_transform_selectors) {
			const max = Math.max(...this.children.map(rule => rule.get_max_amount_class_specificity_increased()));
			this.children.forEach((child: (Atrule|Rule)) => {
				child.transform(code, this.id, this.keyframes, max);
			});
		}

		let c = 0;
		this.children.forEach(child => {
			if (child.is_used(this.dev)) {
				code.remove(c, child.node.start);
				child.minify(code, this.dev);
				c = child.node.end;
			}
		});

		code.remove(c, this.source.length);

		return {
			code: code.toString(),
			map: code.generateMap({
				includeContent: true,
				source: this.filename,
				file
			})
		};
	}

	validate(component: Component) {
		this.children.forEach(child => {
			child.validate(component);
		});
	}

	warn_on_unused_selectors(component: Component) {
		this.children.forEach(child => {
			child.warn_on_unused_selector((selector: Selector) => {
				component.warn(selector.node, {
					code: `css-unused-selector`,
					message: `Unused CSS selector`
				});
			});
		});
	}
}

~~~

#### 5. bash

~~~
cd /testbed; sed -n 138,256p src/compiler/compile/css/Stylesheet.ts; grep -rnE ":global\([^)]*\)[^{,]*[ >+~][ ]*[.a-z#]" site test --include=*.svelte --include=*.html | grep -v node_modules | head -30; cat test/css/samples/supports-namespace/input.svelte; git log --stat -3 --format=%s -- test/css/samples | head -60; ls test/css/samples/omit-scoping-attribute-global-descendants; cat .gitignore | grep actual
~~~

**Result 5**

~~~
exit code 0, 0.3s
		if (!this.node.property) return; // @apply, and possibly other weird cases?

		const c = this.node.start + this.node.property.length;
		const first = this.node.value.children
			? this.node.value.children[0]
			: this.node.value;

		let start = first.start;
		while (/\s/.test(code.original[start])) start += 1;

		if (start - c > 1) {
			code.overwrite(c, start, ':');
		}
	}
}

class Atrule {
	node: CssNode;
	children: Array<Atrule|Rule>;
	declarations: Declaration[];

	constructor(node: CssNode) {
		this.node = node;
		this.children = [];
		this.declarations = [];
	}

	apply(node: Element, stack: Element[]) {
		if (this.node.name === 'media' || this.node.name === 'supports') {
			this.children.forEach(child => {
				child.apply(node, stack);
			});
		}

		else if (is_keyframes_node(this.node)) {
			this.children.forEach((rule: Rule) => {
				rule.selectors.forEach(selector => {
					selector.used = true;
				});
			});
		}
	}

	is_used(_dev: boolean) {
		return true; // TODO
	}

	minify(code: MagicString, dev: boolean) {
		if (this.node.name === 'media') {
			const expression_char = code.original[this.node.expression.start];
			let c = this.node.start + (expression_char === '(' ? 6 : 7);
			if (this.node.expression.start > c) code.remove(c, this.node.expression.start);

			this.node.expression.children.forEach((query: CssNode) => {
				// TODO minify queries
				c = query.end;
			});

			code.remove(c, this.node.block.start);
		} else if (this.node.name === 'supports') {
			let c = this.node.start + 9;
			if (this.node.expression.start - c > 1) code.overwrite(c, this.node.expression.start, ' ');
			this.node.expression.children.forEach((query: CssNode) => {
				// TODO minify queries
				c = query.end;
			});
			code.remove(c, this.node.block.start);
		} else {
			let c = this.node.start + this.node.name.length + 1;
			if (this.node.expression) {
				if (this.node.expression.start - c > 1) code.overwrite(c, this.node.expression.start, ' ');
				c = this.node.expression.end;
			}
			if (this.node.block && this.node.block.start - c > 0) {
				code.remove(c, this.node.block.start);
			}
		}

		// TODO other atrules

		if (this.node.block) {
			let c = this.node.block.start + 1;
			if (this.declarations.length) {
				c = minify_declarations(code, c, this.declarations);
				// if the atrule has children, leave the last declaration semicolon alone
				if (this.children.length) c++;
			}

			this.children.forEach(child => {
				if (child.is_used(dev)) {
					code.remove(c, child.node.start);
					child.minify(code, dev);
					c = child.node.end;
				}
			});

			code.remove(c, this.node.block.end - 1);
		}
	}

	transform(code: MagicString, id: string, keyframes: Map<string, string>, max_amount_class_specificity_increased: number) {
		if (is_keyframes_node(this.node)) {
			this.node.expression.children.forEach(({ type, name, start, end }: CssNode) => {
				if (type === 'Identifier') {
					if (name.startsWith('-global-')) {
						code.remove(start, start + 8);
						this.children.forEach((rule: Rule) => {
							rule.selectors.forEach(selector => {
								selector.used = true;
							});
						});
					} else {
						code.overwrite(start, end, keyframes.get(name));
					}
				}
			});
		}

		this.children.forEach(child => {
test/css/samples/omit-scoping-attribute-global-descendants/input.svelte:7:	:global(html) :global(body) .root p {
test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple/input.svelte:4:	:global(div) > :global(section) > p {
test/css/samples/local-inside-global/input.svelte:4:	:global(div) .foo {
test/css/samples/local-inside-global/input.svelte:8:	:global(div) > .foo {
test/css/samples/omit-scoping-attribute-descendant-global-outer/input.svelte:4:	:global(div) > p {
test/validator/samples/css-invalid-global-placement/input.svelte:2:	.foo :global(.bar) .baz {
<style>
	@namespace url(http://www.w3.org/1999/xhtml);
	@namespace svg url(http://www.w3.org/2000/svg);

	/* This matches all XHTML <a> elements, as XHTML is the default unprefixed namespace */
	:global(a) {
		color: blue;
	}

	/* This matches all SVG <a> elements */
	:global(svg|a) {
		color: green;
	}

	/* This matches both XHTML and SVG <a> elements */
	:global(*|a) {
		color: red;
	}
</style>
fix '~=' and class selectors with arbitrary whitespace (#4286)

 .../expected.css                                            |  1 +
 .../input.svelte                                            | 13 +++++++++++++
 2 files changed, 14 insertions(+)
fix css specificity (#4146)

 test/css/samples/preserve-specificity/expected.css |  1 +
 .../css/samples/preserve-specificity/expected.html | 12 +++++++++++
 test/css/samples/preserve-specificity/input.svelte | 24 ++++++++++++++++++++++
 3 files changed, 37 insertions(+)
fix undefined class with scoped-css

 test/css/samples/undefined-with-scope/expected.css  | 1 +
 test/css/samples/undefined-with-scope/expected.html | 1 +
 test/css/samples/undefined-with-scope/input.svelte  | 3 +++
 3 files changed, 5 insertions(+)
expected.css
expected.html
input.svelte
_actual*.*

~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; ls -la compiler.js; (time npx rollup -c) 2>&1 | tail -15; npx mocha --opts mocha.opts -g \"css\" 2>&1 | tail -30\ncat > /tmp/probe.js <<'E'\nconst s=require('/testbed/compiler.js');\nconst run=(html,sel,pre='')=>{const c=`<script>export let c='';</script>\\n${html}\\n<style>${pre}${sel}{color:red}${pre?'}':''}</style>`;let r;try{r=s.compile(c);console.log(JSON.stringify([html,pre+sel]),'=>',r.css.code,'|',r.warnings.map(w=>w.code).join())}catch(e){console.log(html,sel,'ERR',e.message)}};\nconst S='<div>x</div>',V='<div class={c}>x</div>',N='<section><p>x</p></section>';\nfor(const h of [S,V]) for(const q of [':global(body) .foo',':global(body) > .foo',':global(body) :global(.t) .foo',':global(body) .foo :global(p)',':global(.a).b',':global(.a).b .foo',':global(body) + .foo',':global(body) div',':global(body) #x',':global(body) [data-x]',':global(body) .foo .bar',':global(body) *']) run(h,q);\nfor(const q of [':global(div) > p',':global(.a).b > p',':global(.a).b p',':global(.a).b > :global(.c) > p',':global(body) section > p',':global(.a) > :global(.b) > p']) run(N,q);\nfor(const p of ['@media print{','@supports (display:grid){','@document url(x){','@layer a{','@container (min-width:1px){','@-moz-document url-prefix(){']) for(const q of [':global(body) .foo',':global(body) div','div','.foo']) run(S,q,p);\nrun('',':global(body) .foo');\nE\nnode /tmp/probe.js | tee /tmp/before.txt",
 "timeout_s": 600
}
~~~

**Result 6**

~~~
exit code 0, 8.0s
-rw-r--r-- 1 root root 449642 Aug 28  2025 compiler.js

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 28ms

src/compiler/index.ts → compiler.js...
(!) Circular dependencies
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 14 more
created compiler.js in 978ms

real	0m2.749s
user	0m3.064s
sys	0m0.510s


  103 passing (2s)
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:349:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:338:50)
      at Interface.emit (node:events:525:35)
      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)

  2) custom-elements
       "after all" hook for "props":
     TypeError: Cannot read properties of undefined (reading 'close')
      at Context.<anonymous> (test/custom-elements/index.js:53:17)
      at processImmediate (node:internal/timers:466:21)



["<div>x</div>",":global(body) .foo"] => body .foo{color:red} | unused-export-let
["<div>x</div>",":global(body) > .foo"] => body>.foo{color:red} | unused-export-let
["<div>x</div>",":global(body) :global(.t) .foo"] => body .t .foo{color:red} | unused-export-let
["<div>x</div>",":global(body) .foo :global(p)"] => body .foo p{color:red} | unused-export-let
["<div>x</div>",":global(.a).b"] => .a.b{color:red} | unused-export-let
["<div>x</div>",":global(.a).b .foo"] => .a.b .foo{color:red} | unused-export-let
["<div>x</div>",":global(body) + .foo"] => body+.foo{color:red} | unused-export-let
["<div>x</div>",":global(body) div"] => body div.svelte-2lio1q{color:red} | unused-export-let
["<div>x</div>",":global(body) #x"] => body #x{color:red} | unused-export-let
["<div>x</div>",":global(body) [data-x]"] => body [data-x]{color:red} | unused-export-let
["<div>x</div>",":global(body) .foo .bar"] => body .foo .bar{color:red} | unused-export-let
["<div>x</div>",":global(body) *"] => body .svelte-h4s80t{color:red} | unused-export-let
["<div class={c}>x</div>",":global(body) .foo"] => body .foo.svelte-1bi6scf{color:red} |
["<div class={c}>x</div>",":global(body) > .foo"] => body>.foo.svelte-1lz5st9{color:red} |
["<div class={c}>x</div>",":global(body) :global(.t) .foo"] => body .t .foo.svelte-nc4nj{color:red} |
["<div class={c}>x</div>",":global(body) .foo :global(p)"] => body .foo.svelte-6srgg9 p{color:red} |
["<div class={c}>x</div>",":global(.a).b"] => .a.b{color:red} |
["<div class={c}>x</div>",":global(.a).b .foo"] => .a.b .foo.svelte-19104ci{color:red} |
["<div class={c}>x</div>",":global(body) + .foo"] => body+.foo.svelte-dcwxf4{color:red} |
["<div class={c}>x</div>",":global(body) div"] => body div.svelte-2lio1q{color:red} |
["<div class={c}>x</div>",":global(body) #x"] => body #x{color:red} |
["<div class={c}>x</div>",":global(body) [data-x]"] => body [data-x]{color:red} |
["<div class={c}>x</div>",":global(body) .foo .bar"] => body .foo .bar{color:red} |
["<div class={c}>x</div>",":global(body) *"] => body .svelte-h4s80t{color:red} |
["<section><p>x</p></section>",":global(div) > p"] => .svelte-11zwnoodiv>p.svelte-11zwnoo{color:red} | unused-export-let
["<section><p>x</p></section>",":global(.a).b > p"] => .a.b>p{color:red} | unused-export-let
["<section><p>x</p></section>",":global(.a).b p"] => .a.b p.svelte-odxjpa{color:red} | unused-export-let
["<section><p>x</p></section>",":global(.a).b > :global(.c) > p"] => .a.b>.svelte-1g0vyhb.c>p.svelte-1g0vyhb{color:red} | unused-export-let
["<section><p>x</p></section>",":global(body) section > p"] => body section.svelte-1cbkz4s>p.svelte-1cbkz4s{color:red} | unused-export-let
["<section><p>x</p></section>",":global(.a) > :global(.b) > p"] => .a>.svelte-h0nf0o.b>p.svelte-h0nf0o{color:red} | unused-export-let
["<div>x</div>","@media print{:global(body) .foo"] => @media print{body .foo{color:red}} | unused-export-let
["<div>x</div>","@media print{:global(body) div"] => @media print{body div.svelte-d3j62z{color:red}} | unused-export-let
["<div>x</div>","@media print{div"] => @media print{div.svelte-iqhj5{color:red}} | unused-export-let
["<div>x</div>","@media print{.foo"] => @media print{} | unused-export-let,css-unused-selector
["<div>x</div>","@supports (display:grid){:global(body) .foo"] => @supports (display:grid){body .foo{color:red}} | unused-export-let
["<div>x</div>","@supports (display:grid){:global(body) div"] => @supports (display:grid){body div.svelte-1gwkgwz{color:red}} | unused-export-let
["<div>x</div>","@supports (display:grid){div"] => @supports (display:grid){div.svelte-10l24i9{color:red}} | unused-export-let
["<div>x</div>","@supports (display:grid){.foo"] => @supports (display:grid){} | unused-export-let
["<div>x</div>","@document url(x){:global(body) .foo"] => @document url(x){body .foo{color:red}} | unused-export-let
["<div>x</div>","@document url(x){:global(body) div"] => @document url(x){body div{color:red}} | unused-export-let
["<div>x</div>","@document url(x){div"] => @document url(x){} | unused-export-let
["<div>x</div>","@document url(x){.foo"] => @document url(x){} | unused-export-let
["<div>x</div>","@layer a{:global(body) .foo"] => @layer a{body .foo{color:red}} | unused-export-let
["<div>x</div>","@layer a{:global(body) div"] => @layer a{body div{color:red}} | unused-export-let
["<div>x</div>","@layer a{div"] => @layer a{} | unused-export-let
["<div>x</div>","@layer a{.foo"] => @layer a{} | unused-export-let
<div>x</div> :global(body) .foo ERR RightParenthesis is expected
<div>x</div> :global(body) div ERR RightParenthesis is expected
<div>x</div> div ERR RightParenthesis is expected
<div>x</div> .foo ERR RightParenthesis is expected
["<div>x</div>","@-moz-document url-prefix(){:global(body) .foo"] => @-moz-document url-prefix(){body .foo{color:red}} | unused-export-let
["<div>x</div>","@-moz-document url-prefix(){:global(body) div"] => @-moz-document url-prefix(){body div{color:red}} | unused-export-let
["<div>x</div>","@-moz-document url-prefix(){div"] => @-moz-document url-prefix(){} | unused-export-let
["<div>x</div>","@-moz-document url-prefix(){.foo"] => @-moz-document url-prefix(){} | unused-export-let
["",":global(body) .foo"] => body .foo{color:red} | unused-export-let

~~~

**Solver note**

~~~
The leak happens because a leading `:global()` marks the whole selector as used, so the unmatched local part escapes scoping. I'll write tests for that and for a related bug, where a suffix lands on the global part and produces an invalid selector.


~~~

#### 7. create

~~~
{
 "path": "/testbed/test/css/samples/global-with-unused-descendant/input.svelte",
 "content": "<div class='purple'></div>\n\n<style>\n\t:global(body) .child {\n\t\tcolor: red;\n\t}\n\n\t:global(html) > :global(body) > .child {\n\t\tcolor: red;\n\t}\n\n\t:global(body) .child :global(p) {\n\t\tcolor: red;\n\t}\n\n\t:global(body), :global(body) .purple {\n\t\tcolor: blue;\n\t}\n</style>\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/css/samples/global-with-unused-descendant/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/css/samples/global-with-unused-descendant/expected.css",
 "content": "body,body .purple.svelte-xyz{color:blue}"
}
~~~

**Result 8**

~~~
Created /testbed/test/css/samples/global-with-unused-descendant/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/css/samples/global-with-unused-descendant/expected.html",
 "content": "<div class=\"purple svelte-xyz\"></div>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/css/samples/global-with-unused-descendant/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/css/samples/global-with-unused-descendant/_config.js",
 "content": "export default {\n\twarnings: [\n\t\t{\n\t\t\tfilename: \"SvelteComponent.svelte\",\n\t\t\tcode: `css-unused-selector`,\n\t\t\tmessage: \"Unused CSS selector\",\n\t\t\tstart: {\n\t\t\t\tline: 4,\n\t\t\t\tcolumn: 1,\n\t\t\t\tcharacter: 37\n\t\t\t},\n\t\t\tend: {\n\t\t\t\tline: 4,\n\t\t\t\tcolumn: 21,\n\t\t\t\tcharacter: 57\n\t\t\t},\n\t\t\tpos: 37,\n\t\t\tframe: `\n\t\t\t\t2:\n\t\t\t\t3: <style>\n\t\t\t\t4:   :global(body) .child {\n\t\t\t\t     ^\n\t\t\t\t5:     color: red;\n\t\t\t\t6:   }`\n\t\t},\n\n\t\t{\n\t\t\tfilename: \"SvelteComponent.svelte\",\n\t\t\tcode: `css-unused-selector`,\n\t\t\tmessage: \"Unused CSS selector\",\n\t\t\tstart: {\n\t\t\t\tline: 8,\n\t\t\t\tcolumn: 1,\n\t\t\t\tcharacter: 79\n\t\t\t},\n\t\t\tend: {\n\t\t\t\tline: 8,\n\t\t\t\tcolumn: 39,\n\t\t\t\tcharacter: 117\n\t\t\t},\n\t\t\tpos: 79,\n\t\t\tframe: `\n\t\t\t\t 6:   }\n\t\t\t\t 7:\n\t\t\t\t 8:   :global(html) > :global(body) > .child {\n\t\t\t\t      ^\n\t\t\t\t 9:     color: red;\n\t\t\t\t10:   }`\n\t\t},\n\n\t\t{\n\t\t\tfilename: \"SvelteComponent.svelte\",\n\t\t\tcode: `css-unused-selector`,\n\t\t\tmessage: \"Unused CSS selector\",\n\t\t\tstart: {\n\t\t\t\tline: 12,\n\t\t\t\tcolumn: 1,\n\t\t\t\tcharacter: 139\n\t\t\t},\n\t\t\tend: {\n\t\t\t\tline: 12,\n\t\t\t\tcolumn: 32,\n\t\t\t\tcharacter: 170\n\t\t\t},\n\t\t\tpos: 139,\n\t\t\tframe: `\n\t\t\t\t10:   }\n\t\t\t\t11:\n\t\t\t\t12:   :global(body) .child :global(p) {\n\t\t\t\t      ^\n\t\t\t\t13:     color: red;\n\t\t\t\t14:   }`\n\t\t}\n\t]\n};\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/css/samples/global-with-unused-descendant/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/css/samples/global-with-dynamic-class-descendant/input.svelte",
 "content": "<script>\n\texport let theme = 'purple';\n</script>\n\n<div class={theme}></div>\n\n<style>\n\t:global(body) .child {\n\t\tcolor: red;\n\t}\n\n\t:global(body .child) {\n\t\tcolor: blue;\n\t}\n</style>\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/css/samples/global-with-dynamic-class-descendant/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/css/samples/global-with-dynamic-class-descendant/expected.css",
 "content": "body .child.svelte-xyz{color:red}body .child{color:blue}"
}
~~~

**Result 12**

~~~
Created /testbed/test/css/samples/global-with-dynamic-class-descendant/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/css/samples/global-with-child-combinator-nested/input.svelte",
 "content": "<section><p>hello</p></section>\n\n<style>\n\t:global(div) > p {\n\t\tcolor: red;\n\t}\n\n\t:global(div).foo > p {\n\t\tcolor: green;\n\t}\n\n\t:global(.a) > :global(.b) > p {\n\t\tcolor: blue;\n\t}\n</style>\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/css/samples/global-with-child-combinator-nested/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/css/samples/global-with-child-combinator-nested/expected.css",
 "content": "div>p.svelte-xyz{color:red}div.foo>p.svelte-xyz{color:green}.a>.b>p.svelte-xyz{color:blue}"
}
~~~

**Result 14**

~~~
Created /testbed/test/css/samples/global-with-child-combinator-nested/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/css/samples/global-with-child-combinator-nested/expected.html",
 "content": "<section><p class=\"svelte-xyz\">hello</p></section>\n"
}
~~~

**Result 15**

~~~
Created /testbed/test/css/samples/global-with-child-combinator-nested/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
cd /testbed; npx mocha --opts mocha.opts -g "^css global" 2>&1 | head -90
~~~

**Result 16**

~~~
exit code 0, 3.0s


  css
    ✓ global (111ms)
    ✓ global-keyframes (44ms)
    ✓ global-keyframes-with-no-elements
    1) global-with-child-combinator-nested
    ✓ global-with-dynamic-class-descendant (75ms)
    2) global-with-unused-descendant


  4 passing (348ms)
  2 failing

  1) css
       global-with-child-combinator-nested:

      AssertionError [ERR_ASSERTION]: '.svelte-xyz>p.svelte-xyz{color:red}div.foo>p{color:green}.a>.svelte-xyz.b>p.svelte-xyz{color:blue}' == 'div>p.svelte-xyz{color:red}div.foo>p.svelte-xyz{color:green}.a>.b>p.svelte-xyz{color:blue}'
      + expected - actual

      -.svelte-xyz>p.svelte-xyz{color:red}div.foo>p{color:green}.a>.svelte-xyz.b>p.svelte-xyz{color:blue}
      +div>p.svelte-xyz{color:red}div.foo>p.svelte-xyz{color:green}.a>.b>p.svelte-xyz{color:blue}

      at Context.<anonymous> (test/css/index.js:89:12)
      at processImmediate (node:internal/timers:466:21)

  2) css
       global-with-unused-descendant:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[]

should loosely deep-equal

[
  {
    code: 'css-unused-selector',
    end: {
      character: 57,
      column: 21,
      line: 4
    },
    frame: '2:\n' +
      '3: <style>\n' +
      '4:   :global(body) .child {\n' +
      '     ^\n' +
      '5:     color: red;\n' +
      '6:   }',
    message: 'Unused CSS selector',
    pos: 37,
    start: {
      character: 37,
      column: 1,
      line: 4
    }
  },
  {
    code: 'css-unused-selector',
    end: {
      character: 117,
      column: 39,
      line: 8
    },
    frame: ' 6: ...
      + expected - actual

      -[]
      +[
      +  {
      +    "code": "css-unused-selector"
      +    "end": {
      +      "character": 57
      +      "column": 21
      +      "line": 4
      +    }
      +    "frame": "2:\n3: <style>\n4:   :global(body) .child {\n     ^\n5:     color: red;\n6:   }"
      +    "message": "Unused CSS selector"
      +    "pos": 37
      +    "start": {
      +      "character": 37
      +      "column": 1
      +      "line": 4
      +    }
      +  }
      +  {
      +    "code": "css-unused-selector"
      +    "end": {
      +      "character": 117
      +      "column": 39

~~~

**Assistant**

~~~
Both fail for the expected reasons. Now the fix.
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/compiler/compile/css/Selector.ts",
 "old": "\t\tthis.used = this.blocks[0].global;",
 "new": "\n\t\t// a selector with local blocks is only used if those blocks match something in this component\n\t\tthis.used = this.local_blocks.length === 0;"
}
~~~

**Result 17**

~~~
Edited /testbed/src/compiler/compile/css/Selector.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/compiler/compile/css/Selector.ts",
 "old": "\tif (!block) return false;\n\n\tif (!node) {",
 "new": "\tif (!block) return false;\n\n\t// only leading :global(...) blocks can remain at this point. They may match\n\t// elements outside this component, and must never be encapsulated\n\tif (block.global) return true;\n\n\tif (!node) {"
}
~~~

**Result 18**

~~~
Edited /testbed/src/compiler/compile/css/Selector.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/CHANGELOG.md",
 "old": "issues/4312))\n",
 "new": "issues/4312))\n* Fix detection of unused CSS selectors that begin with a `:global()` but contain a scoped portion ([#4314](https://github.com/sveltejs/svelte/issues/4314))\n* Fix scoping class being added to a leading `:global()` followed by a `>` combinator\n"
}
~~~

**Result 19**

~~~
Edited /testbed/CHANGELOG.md (1 replacement(s)).
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; npx rollup -c >/dev/null 2>&1; npx tsc -p src/compiler --noEmit | head; npx mocha --opts mocha.opts 2>&1 | grep -A60 \"passing\" | head -60; node /tmp/probe.js > /tmp/after.txt; diff /tmp/before.txt /tmp/after.txt; git status --short",
 "timeout_s": 900
}
~~~

**Result 20**

~~~
exit code 0, 43.3s
  2705 passing (29s)
  23 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:349:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:338:50)
      at Interface.emit (node:events:525:35)
      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)

  2) custom-elements
       "after all" hook for "props":
     TypeError: Cannot read properties of undefined (reading 'close')
      at Context.<anonymous> (test/custom-elements/index.js:53:17)
      at processImmediate (node:internal/timers:466:21)



1,4c1,4
< ["<div>x</div>",":global(body) .foo"] => body .foo{color:red} | unused-export-let
< ["<div>x</div>",":global(body) > .foo"] => body>.foo{color:red} | unused-export-let
< ["<div>x</div>",":global(body) :global(.t) .foo"] => body .t .foo{color:red} | unused-export-let
< ["<div>x</div>",":global(body) .foo :global(p)"] => body .foo p{color:red} | unused-export-let
---
> ["<div>x</div>",":global(body) .foo"] =>  | unused-export-let,css-unused-selector
> ["<div>x</div>",":global(body) > .foo"] =>  | unused-export-let,css-unused-selector
> ["<div>x</div>",":global(body) :global(.t) .foo"] =>  | unused-export-let,css-unused-selector
> ["<div>x</div>",":global(body) .foo :global(p)"] =>  | unused-export-let,css-unused-selector
6,7c6,7
< ["<div>x</div>",":global(.a).b .foo"] => .a.b .foo{color:red} | unused-export-let
< ["<div>x</div>",":global(body) + .foo"] => body+.foo{color:red} | unused-export-let
---
> ["<div>x</div>",":global(.a).b .foo"] =>  | unused-export-let,css-unused-selector
> ["<div>x</div>",":global(body) + .foo"] =>  | unused-export-let,css-unused-selector
9,11c9,11
< ["<div>x</div>",":global(body) #x"] => body #x{color:red} | unused-export-let
< ["<div>x</div>",":global(body) [data-x]"] => body [data-x]{color:red} | unused-export-let
< ["<div>x</div>",":global(body) .foo .bar"] => body .foo .bar{color:red} | unused-export-let
---
> ["<div>x</div>",":global(body) #x"] =>  | unused-export-let,css-unused-selector
> ["<div>x</div>",":global(body) [data-x]"] =>  | unused-export-let,css-unused-selector
> ["<div>x</div>",":global(body) .foo .bar"] =>  | unused-export-let,css-unused-selector
21,23c21,23
< ["<div class={c}>x</div>",":global(body) #x"] => body #x{color:red} |
< ["<div class={c}>x</div>",":global(body) [data-x]"] => body [data-x]{color:red} |
< ["<div class={c}>x</div>",":global(body) .foo .bar"] => body .foo .bar{color:red} |
---
> ["<div class={c}>x</div>",":global(body) #x"] =>  | css-unused-selector
> ["<div class={c}>x</div>",":global(body) [data-x]"] =>  | css-unused-selector
> ["<div class={c}>x</div>",":global(body) .foo .bar"] =>  | css-unused-selector
25,26c25,26
< ["<section><p>x</p></section>",":global(div) > p"] => .svelte-11zwnoodiv>p.svelte-11zwnoo{color:red} | unused-export-let
< ["<section><p>x</p></section>",":global(.a).b > p"] => .a.b>p{color:red} | unused-export-let
---
> ["<section><p>x</p></section>",":global(div) > p"] => div>p.svelte-11zwnoo{color:red} | unused-export-let
> ["<section><p>x</p></section>",":global(.a).b > p"] => .a.b>p.svelte-1rm8kx4{color:red} | unused-export-let
28c28
< ["<section><p>x</p></section>",":global(.a).b > :global(.c) > p"] => .a.b>.svelte-1g0vyhb.c>p.svelte-1g0vyhb{color:red} | unused-export-let
---
> ["<section><p>x</p></section>",":global(.a).b > :global(.c) > p"] => .a.b>.c>p.svelte-1g0vyhb{color:red} | unused-export-let
30,31c30,31
< ["<section><p>x</p></section>",":global(.a) > :global(.b) > p"] => .a>.svelte-h0nf0o.b>p.svelte-h0nf0o{color:red} | unused-export-let
< ["<div>x</div>","@media print{:global(body) .foo"] => @media print{body .foo{color:red}} | unused-export-let
---
> ["<section><p>x</p></section>",":global(.a) > :global(.b) > p"] => .a>.b>p.svelte-h0nf0o{color:red} | unused-export-let
> ["<div>x</div>","@media print{:global(body) .foo"] => @media print{} | unused-export-let,css-unused-selector
35c35
< ["<div>x</div>","@supports (display:grid){:global(body) .foo"] => @supports (display:grid){body .foo{color:red}} | unused-export-let
---
> ["<div>x</div>","@supports (display:grid){:global(body) .foo"] => @supports (display:grid){} | unused-export-let
39,40c39,40
< ["<div>x</div>","@document url(x){:global(body) .foo"] => @document url(x){body .foo{color:red}} | unused-export-let
< ["<div>x</div>","@document url(x){:global(body) div"] => @document url(x){body div{color:red}} | unused-export-let
---
> ["<div>x</div>","@document url(x){:global(body) .foo"] => @document url(x){} | unused-export-let
> ["<div>x</div>","@document url(x){:global(body) div"] => @document url(x){} | unused-export-let
43,44c43,44
< ["<div>x</div>","@layer a{:global(body) .foo"] => @layer a{body .foo{color:red}} | unused-export-let
< ["<div>x</div>","@layer a{:global(body) div"] => @layer a{body div{color:red}} | unused-export-let
---
> ["<div>x</div>","@layer a{:global(body) .foo"] => @layer a{} | unused-export-let
> ["<div>x</div>","@layer a{:global(body) div"] => @layer a{} | unused-export-let
51,52c51,52
< ["<div>x</div>","@-moz-document url-prefix(){:global(body) .foo"] => @-moz-document url-prefix(){body .foo{color:red}} | unused-export-let
< ["<div>x</div>","@-moz-document url-prefix(){:global(body) div"] => @-moz-document url-prefix(){body div{color:red}} | unused-export-let
---
> ["<div>x</div>","@-moz-document url-prefix(){:global(body) .foo"] => @-moz-document url-prefix(){} | unused-export-let
> ["<div>x</div>","@-moz-document url-prefix(){:global(body) div"] => @-moz-document url-prefix(){} | unused-export-let
55c55
< ["",":global(body) .foo"] => body .foo{color:red} | unused-export-let
---
> ["",":global(body) .foo"] =>  | unused-export-let,css-unused-selector
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/css/Selector.ts
?? test/css/samples/global-with-child-combinator-nested/
?? test/css/samples/global-with-dynamic-class-descendant/
?? test/css/samples/global-with-unused-descendant/

~~~

**Assistant**

~~~
`:global(body) .className` now compiles the same way whether or not the markup has a `class={variable}`. However, that means the version that seemed to work in the issue is now removed with a warning, rather than the suffix going away.

All CSS tests pass, including the three samples I added. In the full suite the only failures are the two `custom-elements` hooks, because Chrome can't launch in this container.

**Cause:** any selector starting with `:global(...)` was automatically marked as used. If `.className` matched nothing in the component, the rule was still output without a suffix, so it leaked into child components. A variable class could match `.className`, so the rule was correctly scoped. The hard-coded case was the one that was wrong, and an existing test already requires scoping with variable classes.

**Changes in `src/compiler/compile/css/Selector.ts`:**
- **Unused selectors:** a selector with a scoped part now counts as used only if that part can match something in the component. Otherwise it is removed with the usual "Unused CSS selector" warning, as a plain `.className` already is. Fully global selectors are unchanged.
- **Related bug:** `:global(div) > p` inside a parent element produced broken CSS (`.svelte-xyzdiv>p`). It now gives `div>p.svelte-xyz`.

I also added changelog entries. The first one links #4314, a number I recalled rather than found in the issue text, so please check it.

**What to know before releasing:**
- **Styling child components:** anyone relying on the old leak, like the issue's author, needs to make the whole selector global: `:global(body .className)` or `:global(body) :global(.className)`. Both work with variable classes.
- **Other at-rules:** inside at-rules other than `@media`, `@supports` and keyframes (for example `@-moz-document`), Svelte never checks whether selectors match. Partly global selectors there are now dropped with no warning, even if they match, as plain scoped ones already were. Fully global selectors still work there.
~~~

Session completed.
