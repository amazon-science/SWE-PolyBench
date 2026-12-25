# sveltejs__svelte-4146

Local evaluation result: resolved.

Submitted patch SHA-256: `d0b5d520fdc51b96f73ed6c41a3ec9b4039e8938470f3b85bb9a73647e716e3d`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; cat package.json | head -60; ls . src/compiler/compile/css 2>/dev/null; cat $(find src -name 'Selector.ts' -o -name 'Stylesheet.ts' | grep -v node_modules); ls test/css test/css/samples; cat test/css/index.*
~~~

**Result 1**

~~~
exit code 0, 0.5s
fb6d570b tutorial 12.a inconsistency fix
8da8da3c Add IOTA Foundation logo to  `WhoIsUsingSvelte` component
11002c93 site: fix wrong link to tweened (#4137)
109639c5 adds link to REPL from example page.
6a5e1d50 refactor: use Array.includes
{
  "name": "svelte",
  "version": "3.16.5",
  "description": "Cybernetically enhanced web apps",
  "module": "index.mjs",
  "main": "index",
  "files": [
    "types",
    "compiler.*",
    "register.js",
    "index.*",
    "internal",
    "store",
    "animate",
    "transition",
    "easing",
    "motion",
    "svelte",
    "README.md"
  ],
  "engines": {
    "node": ">= 8"
  },
  "types": "types/runtime/index.d.ts",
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
  ],
  "author": "Rich Harris",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/sveltejs/svelte/issues"
  },
  "homepage": "https://github.com/sveltejs/svelte#README",
  "devDependencies": {
    "@rollup/plugin-replace": "^2.2.1",
    "@types/mocha": "^5.2.7",
.:
CHANGELOG.md
CONTRIBUTING.md
LICENSE
README.md
animate
banner.png
compiler.d.ts
compiler.js
compiler.js.map
easing
index.js
index.mjs
internal
mocha.coverage.opts
mocha.opts
motion
node_modules
package-lock.json
package.json
register.js
rollup.config.js
site
src
store
test
transition
tsconfig.json
types

src/compiler/compile/css:
Selector.ts
Stylesheet.ts
gather_possible_values.ts
interfaces.ts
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

	transform(code: MagicString, attr: string) {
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
}

function apply_selector(blocks: Block[], node: Element, stack: Element[], to_encapsulate: any[]): boolean {
	const block = blocks.pop();
	if (!block) return false;

	if (!node) {
		return blocks.every(block => block.global);
	}

	switch (block_might_apply_to_node(block, node)) {
		case BlockAppliesToNode.NotPossible:
			return f
...[14598 characters omitted]...
ector(handler);
		});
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
			this.children.forEach((child: (Atrule|Rule)) => {
				child.transform(code, this.id, this.keyframes);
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
test/css:
index.js
samples

test/css/samples:
attribute-selector-bind
attribute-selector-only-name
attribute-selector-unquoted
basic
combinator-child
css-vars
descendant-selector-non-top-level-outer
directive-special-character
empty-class
empty-rule
empty-rule-dev
global
global-keyframes
global-keyframes-with-no-elements
keyframes
keyframes-autoprefixed
keyframes-from-to
local-inside-global
media-query
media-query-word
nested
not-selector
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
pseudo-element
spread
supports-charset
supports-font-face
supports-import
supports-namespace
supports-nested-page
supports-page
supports-query
undefined-with-scope
universal-selector
unknown-at-rule
unknown-at-rule-with-following-rules
unused-selector
unused-selector-leading
unused-selector-string-concat
unused-selector-ternary
unused-selector-ternary-bailed
unused-selector-ternary-concat
unused-selector-ternary-nested
weird-selectors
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
cd /testbed; git log --oneline -8 -- test/css/samples; grep -rlE "svelte-[a-z0-9]+" test --include=* | grep -v '^test/css/' | head -50; grep -rniE "specificity|scoped|svelte-123" site/content CHANGELOG.md README.md| head -30
~~~

**Result 2**

~~~
exit code 0, 0.5s
b22abc79 fix undefined class with scoped-css
798a47b1 feat unused css selector understands string concat
b59c942e Revert "remove empty value declaration from style tree"
1a476d45 remove empty value declaration from style tree
b6798e52 allow multiple ancestors to be scoped with class (#3544)
3c5ccf6e rework attribute selector matching to not use regexes (#1710)
b286fdc2 Support other atrules (#2995)
45a54c1a use bindings when matching attribute selector against element (#3281)
test/runtime/samples/spread-element-scope/_config.js
test/runtime/samples/svg-with-style/_config.js
test/runtime/samples/attribute-null-classname-with-style/_config.js
test/runtime/samples/attribute-null-func-classname-with-style/_config.js
test/runtime/samples/inline-style-important/_config.js
test/runtime/samples/attribute-null-classnames-with-style/_config.js
test/runtime/samples/attribute-null-func-classnames-with-style/_config.js
test/runtime/index.js
test/js/samples/css-media-query/expected.js
test/js/samples/collapses-text-around-comments/expected.js
test/server-side-rendering/samples/styles/_expected.html
test/server-side-rendering/samples/styles/_expected.css
test/server-side-rendering/samples/styles-nested/_expected.html
test/server-side-rendering/samples/styles-nested/_expected.css
test/validator/samples/ignore-warning/input.svelte
test/validator/samples/ignore-warnings-newline/input.svelte
test/validator/samples/ignore-warnings-cumulative/input.svelte
test/validator/samples/ignore-warnings/input.svelte
test/validator/samples/ignore-warnings-stacked/input.svelte
site/content/docs/01-component-format.md:227:CSS inside a `<style>` block will be scoped to that component.
site/content/docs/01-component-format.md:229:This works by adding a class to affected elements, which is based on a hash of the component styles (e.g. `svelte-123xyz`).
site/content/docs/03-run-time.md:1023:* Styles are *encapsulated*, rather than merely *scoped*. This means that any non-component styles (such as you might have in a `global.css` file) will not apply to the custom element, including styles with the `:global(...)` modifier
site/content/blog/2017-12-31-sapper-towards-the-ideal-web-app-framework.md:69:If you're in that camp, I'd invite you to at least try alternative frameworks. You might be pleasantly surprised! The [Sapper RealWorld](https://github.com/sveltejs/realworld) implementation totals 1,201 lines of source code, compared to 2,377 for the reference implementation, because you're able to express concepts very concisely using Svelte's template syntax (which [takes all of five minutes to master](https://v2.svelte.dev/guide#template-syntax)). You get [scoped CSS](blog/the-zen-of-just-writing-css), with unused style removal and minification built-in, and you can use preprocessors like LESS if you want. You no longer need to use Babel. SSR is ridiculously fast, because it's just string concatenation. And we recently introduced [svelte/store](https://v2.svelte.dev/guide#state-management), a tiny global store that synchronises state across your component hierarchy with zero boilerplate. The worst that can happen is that you'll end up feeling vindicated!
site/content/blog/2017-09-06-the-zen-of-just-writing-css.md:38:* Your styles are *scoped to the component*. No more leakage, no more unpredictable cascade. And no more sesquipedalian classnames designed to prevent conflicts.
site/content/blog/2018-12-26-svelte-css-in-js.md:17:Here, we're using [Emotion](https://emotion.sh) to generate scoped class names that can be used across multiple components:
site/content/tutorial/01-introduction/04-styling/text.md:19:Importantly, these rules are *scoped to the component*. You won't accidentally change the style of `<p>` elements elsewhere in your app, as we'll see in the next step.
CHANGELOG.md:186:* Prevent `class` on element with scoped styles from rendering as `undefined` ([#3283](https://github.com/sveltejs/svelte/issues/3283))
CHANGELOG.md:825:* Fix scoped CSS on static child elements ([#1223](https://github.com/sveltejs/svelte/issues/1223))
CHANGELOG.md:829:* Fix scoped CSS on SVG elements ([#1224](https://github.com/sveltejs/svelte/issues/1224))
CHANGELOG.md:1645:* Remove leading spaces from scoped CSS ([#140](https://github.com/sveltejs/svelte/issues/140))

~~~

#### 3. bash

~~~
cd /testbed; sed -n 150,420p src/compiler/compile/css/Selector.ts; echo =======; sed -n 1,250p src/compiler/compile/css/Stylesheet.ts
~~~

**Result 3**

~~~
exit code 0, 0.3s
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
		case '~=': return ` ${value} `.includes(` ${expected_value} `);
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
 =======
import MagicString from 'magic-string';
import { walk } from 'estree-walker';
import Selector from './Selector';
import Element from '../nodes/Element';
import { Ast, TemplateNode } from '../../interfaces';
import Component from '../Component';
import { CssNode } from './interfaces';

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

// https://github.com/darkskyapp/string-hash/blob/master/index.js
function hash(str: string): string {
	let hash = 5381;
	let i = str.length;

	while (i--) hash = ((hash << 5) - hash) ^ str.charCodeAt(i);
	return (hash >>> 0).toString(36);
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

	transform(code: MagicString, id: string, keyframes: Map<string, string>) {
		if (this.parent && this.parent.node.type === 'Atrule' && is_keyframes_node(this.parent.node)) return true;

		const attr = `.${id}`;

		this.selectors.forEach(selector => selector.transform(code, attr));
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
					}
				}
			});
		}
	}

	minify(code: MagicString) {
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

	transform(code: MagicString, id: string, keyframes: Map<string, string>) {
		if (is_keyframes_node(this.node)) {
			this.node.expression.children.forEach(({ type, name, start, end }: CssNode) => {
				if (type === 'Identifier') {
					if (name.startsWith('-global-')) {
						code.remove(start, start + 8);
						this.children.forEach((rule: Rule) => {
							rule.selectors.forEach(selector => {
								selector.used = true;

~~~

#### 4. bash

~~~
cd /testbed; for f in test/css/samples/*/; do echo "## $(basename $f)"; cat $f/expected.css; echo; done; cat test/server-side-rendering/samples/styles*/_expected.css; head -20 CHANGELOG.md; git status --short | head; cat mocha.opts; sed -n 220,270p site/content/docs/01-component-format.md
~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; (npm run build 2>&1 | tail -15; npx mocha --opts mocha.opts 2>&1 | tail -40); git status --short | head",
 "timeout_s": 900
}
~~~

**Result 4**

~~~
exit code 0, 4.4s
## attribute-selector-bind
details[open].svelte-xyz{color:red}
## attribute-selector-only-name
[foo].svelte-xyz{color:red}[baz].svelte-xyz{color:blue}
## attribute-selector-unquoted
[foo=bar].svelte-xyz{color:red}
## basic
div.svelte-xyz{color:red}
## combinator-child
.test.svelte-xyz>div.svelte-xyz{color:#0af}
## css-vars
:root{--root-test:20}div.svelte-xyz{--test:10}
## descendant-selector-non-top-level-outer
p.svelte-xyz span.svelte-xyz{color:red}
## directive-special-character
.foo\:bar.svelte-xyz{color:red}
## empty-class

## empty-rule-dev
.foo.svelte-xyz{}
## empty-rule

## global-keyframes-with-no-elements
@keyframes why{0%{color:red}100%{color:blue}}
## global-keyframes
@keyframes why{0%{color:red}100%{color:blue}}.animated.svelte-xyz{animation:why 2s}.also-animated.svelte-xyz{animation:not-defined-here 2s}
## global
div{color:red}div.foo{color:blue}.foo{font-weight:bold}
## keyframes-autoprefixed
@keyframes svelte-xyz-why{0%{color:red}100%{color:blue}}@-webkit-keyframes svelte-xyz-why{0%{color:red}100%{color:blue}}@-moz-keyframes svelte-xyz-why{0%{color:red}100%{color:blue}}@-o-keyframes svelte-xyz-why{0%{color:red}100%{color:blue}}.animated.svelte-xyz{-webkit-animation:svelte-xyz-why 2s;animation:svelte-xyz-why 2s}.also-animated.svelte-xyz{-webkit-animation:not-defined-here 2s;animation:not-defined-here 2s}
## keyframes-from-to
@keyframes svelte-xyz-why{from{color:red}to{color:blue}}.animated.svelte-xyz{animation:svelte-xyz-why 2s}
## keyframes
@keyframes svelte-xyz-why{0%{color:red}100%{color:blue}}.animated.svelte-xyz{animation:svelte-xyz-why 2s}.also-animated.svelte-xyz{animation:not-defined-here 2s}
## local-inside-global
div .foo.svelte-xyz{color:red}div>.foo.svelte-xyz{font-weight:bold}
## media-query-word
@media only screen and (min-width: 400px){div.svelte-xyz{color:red}}
## media-query
@media(min-width: 400px){.large-screen.svelte-xyz{display:block}}
## nested
.foo.svelte-xyz{color:red}.bar.svelte-xyz{font-style:italic}
## not-selector
.svelte-xyz:not(.foo){color:red}
## omit-scoping-attribute-attribute-selector-contains
[data-foo*='bar'].svelte-xyz{color:red}
## omit-scoping-attribute-attribute-selector-equals-case-insensitive
[data-foo='bar' i].svelte-xyz{color:red}
## omit-scoping-attribute-attribute-selector-equals-dynamic
[data-foo='bar'].svelte-xyz{color:red}
## omit-scoping-attribute-attribute-selector-equals
[data-foo='bar'].svelte-xyz{color:red}
## omit-scoping-attribute-attribute-selector-pipe-equals
[data-foo|='bar'].svelte-xyz{color:red}
## omit-scoping-attribute-attribute-selector-prefix
[data-foo^='bar'].svelte-xyz{color:red}
## omit-scoping-attribute-attribute-selector-suffix
[data-foo$='bar'].svelte-xyz{color:red}
## omit-scoping-attribute-attribute-selector-word-equals
[data-foo~='bar'].svelte-xyz{color:red}
## omit-scoping-attribute-attribute-selector
[autoplay].svelte-xyz{color:red}
## omit-scoping-attribute-class-dynamic
.foo.svelte-xyz{color:red}
## omit-scoping-attribute-class-static
.foo.svelte-xyz{color:red}
## omit-scoping-attribute-descendant-global-inner-class
.foo.svelte-xyz .bar{color:red}
## omit-scoping-attribute-descendant-global-inner-multiple
div.svelte-xyz>p>em{color:red}
## omit-scoping-attribute-descendant-global-inner
div.svelte-xyz>p{color:red}
## omit-scoping-attribute-descendant-global-outer-multiple
div>section>p.svelte-xyz{color:red}
## omit-scoping-attribute-descendant-global-outer
div>p.svelte-xyz{color:red}
## omit-scoping-attribute-descendant

## omit-scoping-attribute-global-children
.root.svelte-xyz p{color:red}
## omit-scoping-attribute-global-descendants
html body .root.svelte-xyz p.svelte-xyz{color:red}
## omit-scoping-attribute-global
div{color:red}
## omit-scoping-attribute-id
#foo.svelte-xyz{color:red}
## omit-scoping-attribute-multiple-descendants
.root.svelte-xyz p.svelte-xyz{color:red}
## omit-scoping-attribute-whitespace-multiple
div.svelte-xyz section p.svelte-xyz{color:red}
## omit-scoping-attribute-whitespace
div.svelte-xyz p.svelte-xyz{color:red}
## omit-scoping-attribute
p.svelte-xyz{color:red}
## pseudo-element
span.svelte-xyz::after{content:'i am a pseudo-element'}span.svelte-xyz:first-child{color:red}span.svelte-xyz:last-child::after{color:blue}
## spread
.foo.svelte-xyz{color:red;font-size:2em;font-family:'Comic Sans MS'}
## supports-charset
@charset "utf-8";
## supports-font-face
@font-face{font-family:MyHelvetica;src:local('Helvetica Neue Bold'), local('HelveticaNeue-Bold'), url(MgOpenModernaBold.ttf);font-weight:bold}
## supports-import
@import 'custom.css';@import "common.css" screen;@import url(chrome://communicator/skin/);@import url(fineprint.css) print;@import url(landscape.css) screen and (orientation:landscape);@import url(red.css) (min-width:400px);
## supports-namespace
@namespace url(http://www.w3.org/1999/xhtml);@namespace svg url(http://www.w3.org/2000/svg);a{color:blue}svg|a{color:green}*|a{color:red}
## supports-nested-page
@page vertical{size:A4 portrait;@top-center{content:"Vertical"}}@page :right{@top-center{content:"Preliminary edition"}@bottom-center{content:counter(page)}}@page :first{color:green;font-size:20pt;@top-left{content:"foo";color:blue}@top-right{content:"bar"}}
## supports-page
@page{margin:1cm;size:A4;bleed:7pt}
## supports-query
@supports (display: grid){.maybe-grid.svelte-xyz{display:grid}}
## undefined-with-scope
p.svelte-xyz{color:red}
## universal-selector
.svelte-xyz{color:red}
## unknown-at-rule-with-following-rules
div.svelte-xyz{@apply --funky-div;}
## unknown-at-rule
div.svelte-xyz{@apply --funky-div;}
## unused-selector-leading
.bar.svelte-xyz{color:red}
## unused-selector-string-concat
.foo.svelte-xyz{color:red}.foocc.svelte-xyz{color:red}.aa.svelte-xyz{color:red}.bb.svelte-xyz{color:red}.cc.svelte-xyz{color:red}.dd.svelte-xyz{color:red}.aabar.svelte-xyz{color:red}.fooddbar.svelte-xyz{color:red}.baz.svelte-xyz{color:red}
## unused-selector-ternary-bailed
.thing.svelte-xyz{color:blue}.active.svelte-xyz{color:blue}.thing.active.svelte-xyz{color:blue}.hover.svelte-xyz{color:blue}.hover.unused.svelte-xyz{color:blue}.unused.svelte-xyz{color:blue}
## unused-selector-ternary-concat
.thing.svelte-xyz{color:blue}.active.svelte-xyz{color:blue}.thing.active.svelte-xyz{color:blue}
## unused-selector-ternary-nested
.thing.svelte-xyz{color:blue}.active.svelte-xyz{color:blue}.thing.active.svelte-xyz{color:blue}.hover.svelte-xyz{color:blue}
## unused-selector-ternary
.active.svelte-xyz{color:red}.inactive.svelte-xyz{color:blue}
## unused-selector
.foo.svelte-xyz{color:red}
## weird-selectors
.-foo.svelte-xyz{color:red}[title='['].svelte-xyz{color:blue}
div.svelte-bzh57p{color:red}
div.svelte-4yw8vx{color:green}div.svelte-bzh57p{color:red}# Svelte changelog

## 3.16.5

* Better fix for cascading invalidations and fix some regressions ([#4098](https://github.com/sveltejs/svelte/issues/4098), [#4114](https://github.com/sveltejs/svelte/issues/4114), [#4120](https://github.com/sveltejs/svelte/issues/4120))

## 3.16.4

* Fix slots with props not propagating through to inner slots ([#4061](https://github.com/sveltejs/svelte/issues/4061))
* Fix noting autosubscribed stores as `referenced` in `vars` for tooling ([#4081](https://github.com/sveltejs/svelte/issues/4081))
* Fix cascading invalidations in certain situations ([#4094](https://github.com/sveltejs/svelte/issues/4094))

## 3.16.3

* Fix bitmask overflow when using slotted components ([#4077](https://github.com/sveltejs/svelte/issues/4077))
* Remove unnecessary `$$invalidate` calls from init block ([#4018](https://github.com/sveltejs/svelte/issues/4018))

## 3.16.2

* Handle slot updates when parent component has a bitmask overflow  ([#4078](https://github.com/sveltejs/svelte/pull/4078))
 M package-lock.json
 M package.json
test/test.js```


### &lt;style&gt;

---

CSS inside a `<style>` block will be scoped to that component.

This works by adding a class to affected elements, which is based on a hash of the component styles (e.g. `svelte-123xyz`).

```html
<style>
	p {
		/* this will only affect <p> elements in this component */
		color: burlywood;
	}
</style>
```

---

To apply styles to a selector globally, use the `:global(...)` modifier.

```html
<style>
	:global(body) {
		/* this will apply to <body> */
		margin: 0;
	}

	div :global(strong) {
		/* this will apply to all <strong> elements, in any
			 component, that are inside <div> elements belonging
			 to this component */
		color: goldenrod;
	}
</style>
```

~~~

**Result 5**

~~~
exit code 0, 103.2s
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/PendingBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/ThenBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/CatchBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/EachBlock.ts -> src/compiler/compile/nodes/ElseBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/EachBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/Element.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/Head.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/IfBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/InlineComponent.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/Title.ts -> src/compiler/compile/nodes/shared/map_children.ts
created compiler.js in 3s

> svelte@3.16.5 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

    ✓ template-references, generate: dom
    ✓ template-references, generate: ssr
    ✓ template-references, generate: false
    ✓ transitions, generate: dom
    ✓ transitions, generate: ssr
    ✓ transitions, generate: false
    ✓ undeclared, generate: dom
    ✓ undeclared, generate: ssr
    ✓ undeclared, generate: false


  2625 passing (1m)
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



 M package-lock.json
 M package.json

~~~

#### 6. bash

~~~
cd /testbed; sed -n 122,152p src/compiler/compile/css/Selector.ts; grep -n "transform(code: MagicString, id" -A35 src/compiler/compile/css/Stylesheet.ts | tail -45; git diff package.json | head -30; git log --format='%h %s' --stat -3 -- src/compiler/compile/css | cat; ls test/css/samples/{combinator-child,global,pseudo-element}; cat test/css/samples/combinator-child/*
cat > /tmp/t.js <<'E'
const s=require('/testbed/compiler.js');
const t=c=>console.log(s.compile(c).css.code.replace(/svelte-\w+/g,'S'));
t('<div><section><p>x</p></section></div><style>:global(section) > p{color:red} :global(div) > :global(section) > p{color:red}</style>');
t('<div><section><p>x</p></section></div><style>:root p{color:red} :root div p{color:red} :root{color:red} :root > div > section{color:red} div :hover{color:red}</style>');
E
node /tmp/t.js
~~~

**Result 6**

~~~
exit code 0, 2.1s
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
}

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
126-
127-	transform(code: MagicString, keyframes: Map<string, string>) {
128-		const property = this.node.property && remove_css_prefix(this.node.property.toLowerCase());
129-		if (property === 'animation' || property === 'animation-name') {
130-			this.node.value.children.forEach((block: CssNode) => {
131-				if (block.type === 'Identifier') {
132-					const name = block.name;
133-					if (keyframes.has(name)) {
--
242:	transform(code: MagicString, id: string, keyframes: Map<string, string>) {
243-		if (is_keyframes_node(this.node)) {
244-			this.node.expression.children.forEach(({ type, name, start, end }: CssNode) => {
245-				if (type === 'Identifier') {
246-					if (name.startsWith('-global-')) {
247-						code.remove(start, start + 8);
248-						this.children.forEach((rule: Rule) => {
249-							rule.selectors.forEach(selector => {
250-								selector.used = true;
251-							});
252-						});
253-					} else {
254-						code.overwrite(start, end, keyframes.get(name));
255-					}
256-				}
257-			});
258-		}
259-
260-		this.children.forEach(child => {
261-			child.transform(code, id, keyframes);
262-		});
263-	}
264-
265-	validate(component: Component) {
266-		this.children.forEach(child => {
267-			child.validate(component);
268-		});
269-	}
270-
271-	warn_on_unused_selector(handler: (selector: Selector) => void) {
272-		if (this.node.name !== 'media') return;
273-
274-		this.children.forEach(child => {
275-			child.warn_on_unused_selector(handler);
276-		});
277-	}
diff --git a/package.json b/package.json
index 36eaf2e3..4e3d0ce3 100644
--- a/package.json
+++ b/package.json
@@ -37,7 +37,7 @@
     "posttest": "agadoo internal/index.mjs",
     "prepublishOnly": "npm run lint && PUBLISH=true npm test",
     "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
-    "lint": "eslint \"{src,test}/**/*.{ts,js}\""
+    "lint": "echo noop"
   },
   "repository": {
     "type": "git",
798a47b1 feat unused css selector understands string concat

 src/compiler/compile/css/Selector.ts | 87 ++++++++++++++++++++++++++++++++----
 1 file changed, 78 insertions(+), 9 deletions(-)
b6798e52 allow multiple ancestors to be scoped with class (#3544)

 src/compiler/compile/css/Selector.ts | 104 ++++++++++++++++++++++-------------
 1 file changed, 66 insertions(+), 38 deletions(-)
b9f14846 Structured code generation (#3539)

 src/compiler/compile/css/Selector.ts               | 32 +++++++-------
 src/compiler/compile/css/Stylesheet.ts             | 51 +++++++++++-----------
 src/compiler/compile/css/gather_possible_values.ts |  2 +-
 src/compiler/compile/css/interfaces.ts             |  6 +++
 4 files changed, 49 insertions(+), 42 deletions(-)
test/css/samples/combinator-child:
_actual.css
_actual.html
expected.css
expected.html
input.svelte

test/css/samples/global:
_actual.css
expected.css
input.svelte

test/css/samples/pseudo-element:
_actual.css
expected.css
input.svelte
.test.svelte-1pinfeq>div.svelte-1pinfeq{color:#0af}<div class="test svelte-1pinfeq"><div class="svelte-1pinfeq">
		Testing...
	</div></div>.test.svelte-xyz>div.svelte-xyz{color:#0af}<div class="test svelte-xyz"><div class="svelte-xyz">Testing...</div></div><div class="test">
	<div>
		Testing...
	</div>
</div>

<style>
	.test > div {
		color: #0af;
	}
</style>
.S>p.S{color:red}.S>.S>p.S{color:red}
:root p.S{color:red}:root div p.S{color:red}:root{color:red}:root>div.S>section.S{color:red}div.S .S:hover{color:red}

~~~

#### 7. bash

~~~
cd /testbed; cat test/css/samples/unused-selector/_config.js; cat test/css/samples/omit-scoping-attribute-whitespace-multiple/{input.svelte,expected.html}; tail -c 20 test/css/samples/basic/expected.css | xxd; git check-ignore -v test/css/samples/basic/_actual.css
~~~

**Result 7**

~~~
exit code 0, 0.4s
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
};<div>
	<section>
		<p>this is styled</p>
	</section>
</div>

<style>
	div section p {
		color: red;
	}
</style><div class="svelte-xyz"><section><p class="svelte-xyz">this is styled</p></section></div>/usr/bin/bash: line 1: xxd: command not found
.gitignore:25:_actual*.*	test/css/samples/basic/_actual.css

~~~

#### 8. create

~~~
{
 "path": "test/css/samples/preserve-specificity/input.svelte",
 "content": "<div>\n  <div>\n    <div>\n      <span>\n        Big red Comic Sans\n      </span>\n      <span class='foo'>\n        Big red Comic Sans\n      </span>\n    </div>\n  </div>\n</div>\n\n<style>\n  div div div span {\n    color: red;\n    font-size: 2em;\n    font-family: 'Comic Sans MS';\n  }\n  .foo {\n    color: green;\n  }\n</style>\n"
}
~~~

**Result 8**

~~~
Created test/css/samples/preserve-specificity/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/css/samples/preserve-specificity/expected.css",
 "content": "div.svelte-xyz div div span.svelte-xyz{color:red;font-size:2em;font-family:'Comic Sans MS'}.foo.svelte-xyz.svelte-xyz{color:green}"
}
~~~

**Result 9**

~~~
Created test/css/samples/preserve-specificity/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/css/samples/preserve-specificity/expected.html",
 "content": "<div class=\"svelte-xyz\">\n  <div class=\"svelte-xyz\">\n    <div class=\"svelte-xyz\">\n      <span class=\"svelte-xyz\">\n        Big red Comic Sans\n      </span>\n      <span class=\"foo svelte-xyz\">\n        Big red Comic Sans\n      </span>\n    </div>\n  </div>\n</div>\n"
}
~~~

**Result 10**

~~~
Created test/css/samples/preserve-specificity/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/css/samples/preserve-specificity-at-rules/input.svelte",
 "content": "<div>\n\t<p class='foo'>green</p>\n</div>\n\n<style>\n\t.foo {\n\t\tcolor: green;\n\t}\n\n\t@supports (display: grid) {\n\t\tdiv p {\n\t\t\tcolor: red;\n\t\t}\n\t}\n\n\t@media (min-width: 400px) {\n\t\t.foo {\n\t\t\tcolor: blue;\n\t\t}\n\t}\n</style>\n"
}
~~~

**Result 11**

~~~
Created test/css/samples/preserve-specificity-at-rules/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/css/samples/preserve-specificity-at-rules/expected.css",
 "content": ".foo.svelte-xyz.svelte-xyz{color:green}@supports (display: grid){div.svelte-xyz p.svelte-xyz{color:red}}@media(min-width: 400px){.foo.svelte-xyz.svelte-xyz{color:blue}}"
}
~~~

**Result 12**

~~~
Created test/css/samples/preserve-specificity-at-rules/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/css/samples/preserve-specificity-selector-types/input.svelte",
 "content": "<div>\n\t<p class='foo'><span>text</span></p>\n</div>\n\n<style>\n\tdiv > p > span {\n\t\tcolor: red;\n\t}\n\n\tdiv p, .foo {\n\t\tcolor: green;\n\t}\n\n\t* {\n\t\tcolor: blue;\n\t}\n\n\tp::first-line {\n\t\tcolor: red;\n\t}\n\n\t:hover {\n\t\tcolor: red;\n\t}\n\n\t:global(body) p {\n\t\tcolor: red;\n\t}\n\n\t.foo :global(em) {\n\t\tcolor: red;\n\t}\n\n\t:root p {\n\t\tcolor: red;\n\t}\n\n\t:global(em) {\n\t\tcolor: red;\n\t}\n\n\t:root {\n\t\tcolor: red;\n\t}\n</style>\n"
}
~~~

**Result 13**

~~~
Created test/css/samples/preserve-specificity-selector-types/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/css/samples/preserve-specificity-selector-types/expected.css",
 "content": "div.svelte-xyz>p.svelte-xyz>span.svelte-xyz{color:red}div.svelte-xyz p.svelte-xyz.svelte-xyz,.foo.svelte-xyz.svelte-xyz.svelte-xyz{color:green}.svelte-xyz.svelte-xyz.svelte-xyz{color:blue}p.svelte-xyz.svelte-xyz.svelte-xyz::first-line{color:red}.svelte-xyz.svelte-xyz.svelte-xyz:hover{color:red}body p.svelte-xyz.svelte-xyz.svelte-xyz{color:red}.foo.svelte-xyz.svelte-xyz.svelte-xyz em{color:red}:root p.svelte-xyz.svelte-xyz.svelte-xyz{color:red}em{color:red}:root{color:red}"
}
~~~

**Result 14**

~~~
Created test/css/samples/preserve-specificity-selector-types/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/css/samples/preserve-specificity-unscoped/input.svelte",
 "content": "<p class='foo'>text</p>\n\n<style>\n\t:root p {\n\t\tcolor: red;\n\t}\n\n\t.foo {\n\t\tcolor: green;\n\t}\n\n\tul li {\n\t\tcolor: blue;\n\t}\n</style>\n"
}
~~~

**Result 15**

~~~
Created test/css/samples/preserve-specificity-unscoped/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/css/samples/preserve-specificity-unscoped/expected.css",
 "content": ":root p.svelte-xyz{color:red}.foo.svelte-xyz{color:green}"
}
~~~

**Result 16**

~~~
Created test/css/samples/preserve-specificity-unscoped/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/css/samples/preserve-specificity-unscoped/_config.js",
 "content": "export default {\n\twarnings: [{\n\t\tfilename: \"SvelteComponent.svelte\",\n\t\tcode: `css-unused-selector`,\n\t\tmessage: \"Unused CSS selector\",\n\t\tstart: {\n\t\t\tline: 12,\n\t\t\tcolumn: 1,\n\t\t\tcharacter: 91\n\t\t},\n\t\tend: {\n\t\t\tline: 12,\n\t\t\tcolumn: 6,\n\t\t\tcharacter: 96\n\t\t},\n\t\tpos: 91,\n\t\tframe: `\n\t\t\t10:   }\n\t\t\t11:\n\t\t\t12:   ul li {\n\t\t\t      ^\n\t\t\t13:     color: blue;\n\t\t\t14:   }`\n\t}]\n};\n"
}
~~~

**Result 17**

~~~
Created test/css/samples/preserve-specificity-unscoped/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
cd /testbed; npx mocha --opts mocha.opts -g '^css ' 2>&1 | grep -A150 passing
~~~

**Result 18**

~~~
exit code 0, 6.2s
  68 passing (2s)
  4 failing

  1) css
       preserve-specificity:

      AssertionError [ERR_ASSERTION]: "div.svelte-xyz div div span.svelte-xyz{color:red;font-size:2em;font-family:'Comic Sans MS'}.foo.svelte-xyz{color:green}" == "div.svelte-xyz div div span.svelte-xyz{color:red;font-size:2em;font-family:'Comic Sans MS'}.foo.svelte-xyz.svelte-xyz{color:green}"
      + expected - actual

      -div.svelte-xyz div div span.svelte-xyz{color:red;font-size:2em;font-family:'Comic Sans MS'}.foo.svelte-xyz{color:green}
      +div.svelte-xyz div div span.svelte-xyz{color:red;font-size:2em;font-family:'Comic Sans MS'}.foo.svelte-xyz.svelte-xyz{color:green}

      at Context.<anonymous> (test/css/index.js:89:12)
      at processImmediate (node:internal/timers:466:21)

  2) css
       preserve-specificity-at-rules:

      AssertionError [ERR_ASSERTION]: '.foo.svelte-xyz{color:green}@supports (display: grid){div.svelte-xyz p.svelte-xyz{color:red}}@media(min-width: 400px){.foo.svelte-xyz{color:blue}}' == '.foo.svelte-xyz.svelte-xyz{color:green}@supports (display: grid){div.svelte-xyz p.svelte-xyz{color:red}}@media(min-width: 400px){.foo.svelte-xyz.svelte-xyz{color:blue}}'
      + expected - actual

      -.foo.svelte-xyz{color:green}@supports (display: grid){div.svelte-xyz p.svelte-xyz{color:red}}@media(min-width: 400px){.foo.svelte-xyz{color:blue}}
      +.foo.svelte-xyz.svelte-xyz{color:green}@supports (display: grid){div.svelte-xyz p.svelte-xyz{color:red}}@media(min-width: 400px){.foo.svelte-xyz.svelte-xyz{color:blue}}

      at Context.<anonymous> (test/css/index.js:89:12)
      at processImmediate (node:internal/timers:466:21)

  3) css
       preserve-specificity-selector-types:

      AssertionError [ERR_ASSERTION]: 'div.svelte-xyz>p.svelte-xyz>span.svelte-xyz{color:red}div.svelte-xyz p.svelte-xyz,.foo.svelte-xyz{color:green}.svelte-xyz{color:blue}p.svelte-xyz::first-line{color:red}.svelte-xyz:hover{color:red}body p.svelte-xyz{color:red}.foo.svelte-xyz em{color:red}:root p.svelte-xyz{color:red}em{color:red}:root{color:red}' == 'div.svelte-xyz>p.svelte-xyz>span.svelte-xyz{color:red}div.svelte-xyz p.svelte-xyz.svelte-xyz,.foo.svelte-xyz.svelte-xyz.svelte-xyz{color:green}.svelte-xyz.svelte-xyz.svelte-xyz{color:blue}p.svelte-xyz.svelte-xyz.svelte-xyz::first-line{color:red}.svelte-xyz.svelte-xyz.svelte-xyz:hover{color:red}body p.svelte-xyz.svelte-xyz.svelte-xyz{color:red}.foo.svelte-xyz.svelte-xyz.svelte-xyz em{color:red}:root p.svelte-xyz.svelte-xyz.svelte-xyz{color:red}em{color:red}:root{color:red}'
      + expected - actual

      -div.svelte-xyz>p.svelte-xyz>span.svelte-xyz{color:red}div.svelte-xyz p.svelte-xyz,.foo.svelte-xyz{color:green}.svelte-xyz{color:blue}p.svelte-xyz::first-line{color:red}.svelte-xyz:hover{color:red}body p.svelte-xyz{color:red}.foo.svelte-xyz em{color:red}:root p.svelte-xyz{color:red}em{color:red}:root{color:red}
      +div.svelte-xyz>p.svelte-xyz>span.svelte-xyz{color:red}div.svelte-xyz p.svelte-xyz.svelte-xyz,.foo.svelte-xyz.svelte-xyz.svelte-xyz{color:green}.svelte-xyz.svelte-xyz.svelte-xyz{color:blue}p.svelte-xyz.svelte-xyz.svelte-xyz::first-line{color:red}.svelte-xyz.svelte-xyz.svelte-xyz:hover{color:red}body p.svelte-xyz.svelte-xyz.svelte-xyz{color:red}.foo.svelte-xyz.svelte-xyz.svelte-xyz em{color:red}:root p.svelte-xyz.svelte-xyz.svelte-xyz{color:red}em{color:red}:root{color:red}

      at Context.<anonymous> (test/css/index.js:89:12)
      at processImmediate (node:internal/timers:466:21)

  4) css
       preserve-specificity-unscoped:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  {
    code: 'css-unused-selector',
    end: {
      character: 41,
      column: 8,
      line: 4
    },
    frame: '2:\n3: <style>\n4:   :root p {\n     ^\n5:     color: red;\n6:   }',
    message: 'Unused CSS selector',
    pos: 34,
    start: {
      character: 34,
      column: 1,
      line: 4
    }
  },
  {
    code: 'css-unused-selector',
    end: {
      character: 96,
      column: 6,
      line: 12
    },
    frame: '10:   }\n11:\n12:   ul li {\n      ^\n13:     color: blue;\n14:   }',
    ...

should loosely deep-equal

[
  {
    code: 'css-unused-selector',
    end: {
      character: 96,
      column: 6,
      line: 12
    },
    frame: '10:   }\n11:\n12:   ul li {\n      ^\n13:     color: blue;\n14:   }',
    message: 'Unused CSS selector',
    pos: 91,
    start: {
      character: 91,
      column: 1,
      line: 12
    }
  }
]
      + expected - actual

       [
         {
           "code": "css-unused-selector"
           "end": {
      -      "character": 41
      -      "column": 8
      -      "line": 4
      -    }
      -    "frame": "2:\n3: <style>\n4:   :root p {\n     ^\n5:     color: red;\n6:   }"
      -    "message": "Unused CSS selector"
      -    "pos": 34
      -    "start": {
      -      "character": 34
      -      "column": 1
      -      "line": 4
      -    }
      -  }
      -  {
      -    "code": "css-unused-selector"
      -    "end": {
             "character": 96
             "column": 6
             "line": 12
           }

      at Context.<anonymous> (test/css/index.js:79:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Three fail for the issue's reason. The fourth fails because `:root p` on a root-level element is already reported as unused, which has nothing to do with this issue, so I'll give that `p` a parent.
~~~

#### 19. edit

~~~
{
 "path": "test/css/samples/preserve-specificity-unscoped/input.svelte",
 "old": "<p class='foo'>text</p>",
 "new": "<div><p class='foo'>text</p></div>"
}
~~~

**Result 19**

~~~
Edited test/css/samples/preserve-specificity-unscoped/input.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "test/css/samples/preserve-specificity-unscoped/_config.js",
 "old": "91",
 "new": "102",
 "replace_all": true
}
~~~

**Result 20**

~~~
Edited test/css/samples/preserve-specificity-unscoped/_config.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "test/css/samples/preserve-specificity-unscoped/_config.js",
 "old": "96",
 "new": "107"
}
~~~

**Result 21**

~~~
Edited test/css/samples/preserve-specificity-unscoped/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "src/compiler/compile/css/Selector.ts",
 "old": "\ttransform(code: MagicString, attr: string) {\n\t\tfunction encapsulate_block(block: Block) {",
 "new": "\t// the number of scoping classes this selector needs, i.e. how much\n\t// encapsulation increases its specificity\n\tget_scoping_class_count() {\n\t\treturn this.blocks.filter(receives_scoping_class).length;\n\t}\n\n\t// `scoping_class_count` is the number of scoping classes every encapsulated selector\n\t// in the stylesheet should end up with, so that their relative specificity is preserved\n\ttransform(code: MagicString, attr: string, scoping_class_count: number) {\n\t\tconst scoped_blocks = this.blocks.filter(receives_scoping_class);\n\t\tconst last_scoped_block = scoped_blocks[scoped_blocks.length - 1];\n\t\tconst padded_attr = attr.repeat(1 + scoping_class_count - scoped_blocks.length);\n\n\t\tfunction encapsulate_block(block: Block, attr: string) {"
}
~~~

**Result 22**

~~~
Edited src/compiler/compile/css/Selector.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/compiler/compile/css/Selector.ts",
 "old": "\t\t\tif (block.should_encapsulate) encapsulate_block(block);",
 "new": "\t\t\tif (block.should_encapsulate) encapsulate_block(block, block === last_scoped_block ? padded_attr : attr);"
}
~~~

**Result 23**

~~~
Edited src/compiler/compile/css/Selector.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/compiler/compile/css/Selector.ts",
 "old": "function apply_selector(",
 "new": "function is_pseudo_selector(selector: CssNode) {\n\treturn selector.type === 'PseudoClassSelector' || selector.type === 'PseudoElementSelector';\n}\n\n// `:root` (and e.g. `:root:hover`) is left alone, even if the block is encapsulated\nfunction receives_scoping_class(block: Block) {\n\treturn block.should_encapsulate && !(block.selectors[0].name === 'root' && block.selectors.every(is_pseudo_selector));\n}\n\nfunction apply_selector("
}
~~~

**Result 24**

~~~
Edited src/compiler/compile/css/Selector.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/compiler/compile/css/Selector.ts",
 "old": "\t\t\t\tif (selector.type === 'PseudoElementSelector' || selector.type === 'PseudoClassSelector') {\n\t\t\t\t\tif (selector.name",
 "new": "\t\t\t\tif (is_pseudo_selector(selector)) {\n\t\t\t\t\tif (selector.name"
}
~~~

**Result 25**

~~~
Edited src/compiler/compile/css/Selector.ts (1 replacement(s)).
~~~

#### 26. bash

~~~
cd /testbed; grep -n "target\|lib" tsconfig.json src/compiler/tsconfig.json
~~~

**Result 26**

~~~
exit code 0, 0.2s
tsconfig.json:7:		// target node v8+ (https://node.green/)
tsconfig.json:9:		"lib": ["es2017"],
tsconfig.json:10:		"target": "es2017",
src/compiler/tsconfig.json:6:		"lib": ["es2017", "webworker"]

~~~

#### 27. edit

~~~
{
 "path": "src/compiler/compile/css/Stylesheet.ts",
 "old": "\ttransform(code: MagicString, id: string, keyframes: Map<string, string>) {\n\t\tif (this.parent && this.parent.node.type === 'Atrule' && is_keyframes_node(this.parent.node)) return true;\n\n\t\tconst attr = `.${id}`;\n\n\t\tthis.selectors.forEach(selector => selector.transform(code, attr));",
 "new": "\tget_max_scoping_class_count(): number {\n\t\treturn Math.max(0, ...this.selectors.map(selector => selector.get_scoping_class_count()));\n\t}\n\n\ttransform(code: MagicString, id: string, keyframes: Map<string, string>, scoping_class_count: number) {\n\t\tif (this.parent && this.parent.node.type === 'Atrule' && is_keyframes_node(this.parent.node)) return true;\n\n\t\tconst attr = `.${id}`;\n\n\t\tthis.selectors.forEach(selector => selector.transform(code, attr, scoping_class_count));"
}
~~~

**Result 27**

~~~
Edited src/compiler/compile/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/compiler/compile/css/Stylesheet.ts",
 "old": "\ttransform(code: MagicString, id: string, keyframes: Map<string, string>) {\n\t\tif (is_keyframes_node(this.node)) {",
 "new": "\tget_max_scoping_class_count(): number {\n\t\treturn Math.max(0, ...this.children.map(child => child.get_max_scoping_class_count()));\n\t}\n\n\ttransform(code: MagicString, id: string, keyframes: Map<string, string>, scoping_class_count: number) {\n\t\tif (is_keyframes_node(this.node)) {"
}
~~~

**Result 28**

~~~
Edited src/compiler/compile/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "src/compiler/compile/css/Stylesheet.ts",
 "old": "\t\t\tchild.transform(code, id, keyframes);",
 "new": "\t\t\tchild.transform(code, id, keyframes, scoping_class_count);"
}
~~~

**Result 29**

~~~
Edited src/compiler/compile/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "src/compiler/compile/css/Stylesheet.ts",
 "old": "\t\t\tthis.children.forEach((child: (Atrule|Rule)) => {\n\t\t\t\tchild.transform(code, this.id, this.keyframes);",
 "new": "\t\t\tconst scoping_class_count = Math.max(0, ...this.children.map(child => child.get_max_scoping_class_count()));\n\n\t\t\tthis.children.forEach((child: (Atrule|Rule)) => {\n\t\t\t\tchild.transform(code, this.id, this.keyframes, scoping_class_count);"
}
~~~

**Result 30**

~~~
Edited src/compiler/compile/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "# Svelte changelog\n",
 "new": "# Svelte changelog\n\n## Unreleased\n\n* Preserve the relative specificity of selectors when encapsulating component styles\n"
}
~~~

**Result 31**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -iE \"error|TS[0-9]+|created\"; node /tmp/t.js; npx mocha --opts mocha.opts 2>&1 | grep -A80 ' passing'; git status --short; git diff src",
 "timeout_s": 900
}
~~~

**Result 32**

~~~
exit code 0, 75.3s
created index.mjs, index.js in 42ms
created animate/index.mjs, animate/index.js in 97ms
created easing/index.mjs, easing/index.js in 249ms
created internal/index.mjs, internal/index.js in 512ms
created motion/index.mjs, motion/index.js in 66ms
created store/index.mjs, store/index.js in 30ms
created transition/index.mjs, transition/index.js in 42ms
created compiler.js in 2s
.S>p.S.S{color:red}.S>.S>p.S{color:red}
:root p.S.S{color:red}:root div p.S.S{color:red}:root{color:red}:root>div.S>section.S{color:red}div.S .S:hover{color:red}
  2629 passing (54s)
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



 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/css/Selector.ts
 M src/compiler/compile/css/Stylesheet.ts
?? test/css/samples/preserve-specificity-at-rules/
?? test/css/samples/preserve-specificity-selector-types/
?? test/css/samples/preserve-specificity-unscoped/
?? test/css/samples/preserve-specificity/
diff --git a/src/compiler/compile/css/Selector.ts b/src/compiler/compile/css/Selector.ts
index d99af7a1..1e3d62a2 100644
--- a/src/compiler/compile/css/Selector.ts
+++ b/src/compiler/compile/css/Selector.ts
@@ -63,12 +63,24 @@ export default class Selector {
        });
    }

-	transform(code: MagicString, attr: string) {
-		function encapsulate_block(block: Block) {
+	// the number of scoping classes this selector needs, i.e. how much
+	// encapsulation increases its specificity
+	get_scoping_class_count() {
+		return this.blocks.filter(receives_scoping_class).length;
+	}
+
+	// `scoping_class_count` is the number of scoping classes every encapsulated selector
+	// in the stylesheet should end up with, so that their relative specificity is preserved
+	transform(code: MagicString, attr: string, scoping_class_count: number) {
+		const scoped_blocks = this.blocks.filter(receives_scoping_class);
+		const last_scoped_block = scoped_blocks[scoped_blocks.length - 1];
+		const padded_attr = attr.repeat(1 + scoping_class_count - scoped_blocks.length);
+
+		function encapsulate_block(block: Block, attr: string) {
            let i = block.selectors.length;
            while (i--) {
                const selector = block.selectors[i];
-				if (selector.type === 'PseudoElementSelector' || selector.type === 'PseudoClassSelector') {
+				if (is_pseudo_selector(selector)) {
                    if (selector.name !== 'root') {
                        if (i === 0) code.prependRight(selector.start, attr);
                    }
@@ -93,7 +105,7 @@ export default class Selector {
                code.remove(selector.start, first.start).remove(last.end, selector.end);
            }

-			if (block.should_encapsulate) encapsulate_block(block);
+			if (block.should_encapsulate) encapsulate_block(block, block === last_scoped_block ? padded_attr : attr);
        });
    }

@@ -133,6 +145,15 @@ export default class Selector {
    }
 }

+function is_pseudo_selector(selector: CssNode) {
+	return selector.type === 'PseudoClassSelector' || selector.type === 'PseudoElementSelector';
+}
+
+// `:root` (and e.g. `:root:hover`) is left alone, even if the block is encapsulated
+function receives_scoping_class(block: Block) {
+	return block.should_encapsulate && !(block.selectors[0].name === 'root' && block.selectors.every(is_pseudo_selector));
+}
+
 function apply_selector(blocks: Block[], node: Element, stack: Element[], to_encapsulate: any[]): boolean {
    const block = blocks.pop();
    if (!block) return false;
diff --git a/src/compiler/compile/css/Stylesheet.ts b/src/compiler/compile/css/Stylesheet.ts
index 8342c3fa..b3267325 100644
--- a/src/compiler/compile/css/Stylesheet.ts
+++ b/src/compiler/compile/css/Stylesheet.ts
@@ -95,12 +95,16 @@ class Rule {
        code.remove(c, this.node.block.end - 1);
    }

-	transform(code: MagicString, id: string, keyframes: Map<string, string>) {
+	get_max_scoping_class_count(): number {
+		return Math.max(0, ...this.selectors.map(selector => selector.get_scoping_class_count()));
+	}
+
+	transform(code: MagicString, id: string, keyframes: Map<string, string>, scoping_class_count: number) {
        if (this.parent && this.parent.node.type === 'Atrule' && is_keyframes_node(this.parent.node)) return true;

        const attr = `.${id}`;

-		this.selectors.forEach(selector => selector.transform(code, attr));
+		this.selectors.forEach(selector => selector.transform(code, attr, scoping_class_count));
        this.declarations.forEach(declaration => declaration.transform(code, keyframes));
    }

@@ -239,7 +243,11 @@ class Atrule {
        }
    }

-	transform(code: MagicString, id: string, keyframes: Map<string, string>) {
+	get_max_scoping_class_count(): number {
+		return Math.max(0, ...this.children.map(child => child.get_max_scoping_class_count()));
+	}
+
+	transform(code: MagicString, id: string, keyframes: Map<string, string>, scoping_class_count: number) {
        if (is_keyframes_node(this.node)) {
            this.node.expression.children.forEach(({ type, name, start, end }: CssNode) => {
                if (type === 'Identifier') {
@@ -258,7 +266,7 @@ class Atrule {
        }

        this.children.forEach(child => {
-			child.transform(code, id, keyframes);
+			child.transform(code, id, keyframes, scoping_class_count);
        });
    }

@@ -397,8 +405,10 @@ export default class Stylesheet {
        });

        if (should_transform_selectors) {
+			const scoping_class_count = Math.max(0, ...this.children.map(child => child.get_max_scoping_class_count()));
+
            this.children.forEach((child: (Atrule|Rule)) => {
-				child.transform(code, this.id, this.keyframes);
+				child.transform(code, this.id, this.keyframes, scoping_class_count);
            });
        }


~~~

**Assistant**

~~~
One gap left: a selector with a leading combinator (`> p`) produces an empty block, and `selectors[0].name` would throw on it. I'll rewrite the predicate to handle that.
~~~

#### 33. edit

~~~
{
 "path": "src/compiler/compile/css/Selector.ts",
 "old": "\treturn block.should_encapsulate && !(block.selectors[0].name === 'root' && block.selectors.every(is_pseudo_selector));",
 "new": "\treturn block.should_encapsulate && block.selectors.some((selector, i) => {\n\t\treturn !is_pseudo_selector(selector) || (i === 0 && selector.name !== 'root');\n\t});"
}
~~~

**Result 33**

~~~
Edited src/compiler/compile/css/Selector.ts (1 replacement(s)).
~~~

#### 34. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/u.js <<'E'\nconst s=require('/testbed/compiler.js');\ntry{console.log(s.compile('<div><p>x</p></div><style>> p{color:red} div p{color:red}</style>').css.code)}catch(e){console.log(e.message)}\nE\nnode /tmp/u.js; npm run build 2>&1 | grep -iE \"error|TS[0-9]+\"; node /tmp/u.js; npx mocha --opts mocha.opts 2>&1 | grep -A12 ' passing'",
 "timeout_s": 900
}
~~~

**Result 34**

~~~
exit code 0, 79.0s
Cannot read properties of undefined (reading 'name')
> >
  2629 passing (51s)
  23 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:349:14)

~~~

**Assistant**

~~~
The example from the issue now compiles to what you'd expect, so the second span is green:

```css
div.svelte-xyz div div span.svelte-xyz{…}.foo.svelte-xyz.svelte-xyz{color:green}
```

**The fix:** the compiler finds the largest number of scoping classes any selector in the component needs. It then repeats the class on every other scoped selector until they all have the same number. Every scoped selector gains the same amount of specificity, so their order relative to each other is what the author wrote. Components where every selector already needs the same number compile exactly as before.

- **Rules inside `@media` and `@supports`:** these are counted and padded together with the top-level rules.
- **Where the extra classes go:** they are added to the last scoped part of the selector, so `.foo :global(em)` is padded on `.foo`.
- **What isn't padded:** fully `:global(...)` selectors and a bare `:root` never get a scoping class, so they are left alone. They can still lose to scoped rules, and by a wider margin when the component has deep selectors.

The changes are in `Selector.ts` and `Stylesheet.ts` under `src/compiler/compile/css`, and I added a changelog line under "Unreleased".

**Tests:** I added four `preserve-specificity*` samples in `test/css/samples`: the issue's example, at-rules, the different selector types, and cases that must not change. After a rebuild, all CSS tests pass and the full run has 2,629 passing. The only two failures are the `custom-elements` setup and teardown hooks. Chrome can't launch in this container because `libXss` is missing, and they failed the same way before my change, so the custom element tests didn't run.

`package.json` and `package-lock.json` show as modified in git, but those edits were there before I started.
~~~

Session completed.
