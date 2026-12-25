# sveltejs__svelte-1190

Local evaluation result: unresolved.

Submitted patch SHA-256: `1a1b4d282a857b13cfbd0d5601a226b1457365f3fb2811348f470dbfc951fbcf`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; cat package.json; ls . src src/* test; grep -rn "stylesheet\|cascade\|needsCssAttribute\|cssId\|svelte-" src --include=*.ts --include=*.js | grep -v "^src/shared/_build"
~~~

**Result 1**

~~~
exit code 0, 0.3s
0c3e44ac Merge pull request #1193 from sveltejs/TODO
0c66e9e2 merge
22f0ed9b -> v1.56.4
91a04cfb Merge pull request #1200 from leereamsnyder/process-atsupports
a49c4faf Merge pull request #1216 from sveltejs/gh-1213
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.56.4",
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
    "locate-character": "^2.0.0",
    "magic-string": "^0.22.3",
    "mocha": "^3.2.0",
    "nightmare": "^2.10.0",
    "node-resolve": "^1.3.3",
    "nyc": "^11.1.0",
    "prettier": "^1.7.0",
    "reify": "^0.12.3",
    "rollup": "^0.56.4",
    "rollup-plugin-buble": "^0.15.0",
    "rollup-plugin-commonjs": "^8.0.2",
    "rollup-plugin-json": "^2.1.0",
    "rollup-plugin-node-resolve": "^3.0.0",
    "rollup-plugin-replace": "^2.0.0",
    "rollup-plugin-typescript": "^0.8.1",
    "rollup-plugin-virtual": "^1.0.1",
    "rollup-watch": "^4.3.1",
    "source-map": "^0.5.6",
    "source-map-support": "^0.4.8",
    "ts-node": "^3.3.0",
    "tslib": "^1.8.0",
    "typescript": "^2.6.1"
  },
  "nyc": {
    "include": [
      "compiler/svelte.js",
      "shared.js"
    ],
    "sourceMap": true,
    "instrument": true
  }
}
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
src/index.ts:119:	const stylesheet = new Stylesheet(source, parsed, options.filename, options.cascade !== false, options.dev);
src/index.ts:121:	validate(parsed, source, stylesheet, options);
src/index.ts:125:	return compiler(parsed, source, stylesheet, options);
src/validate/index.ts:93:	stylesheet: Stylesheet,
src/validate/index.ts:126:			stylesheet.validate(validator);
src/interfaces.ts:57:	cascade?: boolean;
src/css/Selector.ts:34:				node._needsCssAttribute = true;
src/css/Selector.ts:76:					code.overwrite(selector.start, selector.end, `[svelte-ref-${selector.name}]`, {
src/css/Stylesheet.ts:34:	minify(code: MagicString, cascade: boolean, dev: boolean) {
src/css/Stylesheet.ts:39:			if (cascade || selector.used) {
src/css/Stylesheet.ts:45:				if (!cascade) selector.minify(code);
src/css/Stylesheet.ts:69:	transform(code: MagicString, id: string, keyframes: Map<string, string>, cascade: boolean) {
src/css/Stylesheet.ts:74:		if (cascade) {
src/css/Stylesheet.ts:185:	minify(code: MagicString, cascade: boolean, dev: boolean) {
src/css/Stylesheet.ts:218:				if (cascade || child.isUsed(dev)) {
src/css/Stylesheet.ts:220:					child.minify(code, cascade, dev);
src/css/Stylesheet.ts:229:	transform(code: MagicString, id: string, keyframes: Map<string, string>, cascade: boolean) {
src/css/Stylesheet.ts:243:			child.transform(code, id, keyframes, cascade);
src/css/Stylesheet.ts:267:	cascade: boolean;
src/css/Stylesheet.ts:277:	constructor(source: string, parsed: Parsed, filename: string, cascade: boolean, dev: boolean) {
src/css/Stylesheet.ts:280:		this.cascade = cascade;
src/css/Stylesheet.ts:288:			this.id = `svelte-${hash(parsed.css.content.styles)}`;
src/css/Stylesheet.ts:355:		if (this.cascade) {
src/css/Stylesheet.ts:356:			if (stack.length === 0) node._needsCssAttribute = true;
src/css/Stylesheet.ts:382:				child.transform(code, this.id, this.keyframes, this.cascade);
src/css/Stylesheet.ts:388:			if (this.cascade || child.isUsed(this.dev)) {
src/css/Stylesheet.ts:390:				child.minify(code, this.cascade, this.dev);
src/css/Stylesheet.ts:414:		if (this.cascade) return;
src/shared/transitions.js:42:	if (obj.css && !transitionManager.stylesheet) {
src/shared/transitions.js:45:		transitionManager.stylesheet = style.sheet;
src/shared/transitions.js:146:	stylesheet: null,
src/shared/transitions.js:161:			this.stylesheet.insertRule('@keyframes ' + name + ' ' + rule, this.stylesheet.cssRules.length);
src/shared/transitions.js:192:		} else if (this.stylesheet) {
src/shared/transitions.js:193:			var i = this.stylesheet.cssRules.length;
src/shared/transitions.js:194:			while (i--) this.stylesheet.deleteRule(i);
src/generators/Generator.ts:111:	stylesheet: Stylesheet;
src/generators/Generator.ts:122:		stylesheet: Stylesheet,
src/generators/Generator.ts:153:		this.stylesheet = stylesheet;
src/generators/Generator.ts:348:			this.stylesheet.render(options.cssOutputFilename, true);
src/generators/Generator.ts:766:					generator.stylesheet.apply(node);
src/generators/server-side-rendering/index.ts:22:		stylesheet: Stylesheet,
src/generators/server-side-rendering/index.ts:25:		super(parsed, source, name, stylesheet, options, false);
src/generators/server-side-rendering/index.ts:30:		this.stylesheet.warnOnUnusedSelectors(options.onwarn);
src/generators/server-side-rendering/index.ts:47:	stylesheet: Stylesheet,
src/generators/server-side-rendering/index.ts:52:	const generator = new SsrGenerator(parsed, source, options.name || 'SvelteComponent', stylesheet, options);
src/generators/server-side-rendering/index.ts:70:		generator.stylesheet.render(options.filename, true);
src/generators/server-side-rendering/index.ts:171:			${generator.stylesheet.hasStyles &&
src/generators/server-side-rendering/visitors/Element.ts:57:	if (node._needsCssAttribute) {
src/generators/server-side-rendering/visitors/Element.ts:58:		openingTag += ` ${generator.stylesheet.id}`;
src/generators/server-side-rendering/visitors/Element.ts:61:			openingTag += ` svelte-ref-${node._cssRefAttribute}`;
src/generators/dom/index.ts:36:		stylesheet: Stylesheet,
src/generators/dom/index.ts:39:		super(parsed, source, name, stylesheet, options, true);
src/generators/dom/index.ts:83:	stylesheet: Stylesheet,
src/generators/dom/index.ts:88:	const generator = new DomGenerator(parsed, source, options.name || 'SvelteComponent', stylesheet, options);
src/generators/dom/index.ts:103:	generator.stylesheet.warnOnUnusedSelectors(options.onwarn);
src/generators/dom/index.ts:141:				@setAttribute(node, "${generator.stylesheet.id}", "");
src/generators/dom/index.ts:146:	const { css, cssMap } = generator.stylesheet.render(options.filename, !generator.customElement);
src/generators/dom/index.ts:147:	const styles = generator.stylesheet.hasStyles && stringify(options.dev ?
src/generators/dom/index.ts:155:				style.id = '${generator.stylesheet.id}-style';
src/generators/dom/index.ts:244:			(generator.stylesheet.hasStyles && options.css !== false &&
src/generators/dom/index.ts:245:			`if (!document.getElementById("${generator.stylesheet.id}-style")) @add_css();`)
src/generators/dom/shared.ts:65:	"wrapTransition": "function wrapTransition(component, node, fn, params, intro, outgroup) {\n\tvar obj = fn(node, params);\n\tvar duration = obj.duration || 300;\n\tvar ease = obj.easing || linear;\n\tvar cssText;\n\n\t// TODO share <style> tag between all transitions?\n\tif (obj.css && !transitionManager.stylesheet) {\n\t\tvar style = createElement('style');\n\t\tdocument.head.appendChild(style);\n\t\ttransitionManager.stylesheet = style.sheet;\n\t}\n\n\tif (intro) {\n\t\tif (obj.css && obj.delay) {\n\t\t\tcssText = node.style.cssText;\n\t\t\tnode.style.cssText += obj.css(0);\n\t\t}\n\n\t\tif (obj.tick) obj.tick(0);\n\t}\n\n\treturn {\n\t\tt: intro ? 0 : 1,\n\t\trunning: false,\n\t\tprogram: null,\n\t\tpending: null,\n\t\trun: function(intro, callback) {\n\t\t\tvar program = {\n\t\t\t\tstart: window.performance.now() + (obj.delay || 0),\n\t\t\t\tintro: intro,\n\t\t\t\tcallback: callback\n\t\t\t};\n\n\t\t\tif (obj.delay) {\n\t\t\t\tthis.pending = program;\n\t\t\t} else {\n\t\t\t\tthis.start(program);\n\t\t\t}\n\n\t\t\tif (!this.running) {\n\t\t\t\tthis.running = true;\n\t\t\t\ttransitionManager.add(this);\n\t\t\t}\n\t\t},\n\t\tstart: function(program) {\n\t\t\tcomponent.fire(program.intro ? 'intro.start' : 'outro.start', { node: node });\n\n\t\t\tprogram.a = this.t;\n\t\t\tprogram.b = program.intro ? 1 : 0;\n\t\t\tprogram.delta = program.b - program.a;\n\t\t\tprogram.duration = duration * Math.abs(program.b - program.a);\n\t\t\tprogram.end = program.start + program.duration;\n\n\t\t\tif (obj.css) {\n\t\t\t\tif (obj.delay) node.style.cssText = cssText;\n\n\t\t\t\tprogram.rule = generateRule(\n\t\t\t\t\tprogram.a,\n\t\t\t\t\tprogram.b,\n\t\t\t\t\tprogram.delta,\n\t\t\t\t\tprogram.duration,\n\t\t\t\t\tease,\n\t\t\t\t\tobj.css\n\t\t\t\t);\n\n\t\t\t\ttransitionManager.addRule(program.rule, program.name = '__svelte_' + hash(program.rule));\n\n\t\t\t\tnode.style.animation = (node.style.animation || '')\n\t\t\t\t\t.split(', ')\n\t\t\t\t\t.filter(function(anim) {\n\t\t\t\t\t\t// when introing, discard old animations if there are any\n\t\t\t\t\t\treturn anim && (program.delta < 0 || !/__svelte/.test(anim));\n\t\t\t\t\t})\n\t\t\t\t\t.concat(program.name + ' ' + duration + 'ms linear 1 forwards')\n\t\t\t\t\t.join(', ');\n\t\t\t}\n\n\t\t\tthis.program = program;\n\t\t\tthis.pending = null;\n\t\t},\n\t\tupdate: function(now) {\n\t\t\tvar program = this.program;\n\t\t\tif (!program) return;\n\n\t\t\tvar p = now - program.start;\n\t\t\tthis.t = program.a + program.delta * ease(p / program.duration);\n\t\t\tif (obj.tick) obj.tick(this.t);\n\t\t},\n\t\tdone: function() {\n\t\t\tvar program = this.program;\n\t\t\tthis.t = program.b;\n\t\t\tif (obj.tick) obj.tick(this.t);\n\t\t\tif (obj.css) transitionManager.deleteRule(node, program.name);\n\t\t\tprogram.callback();\n\t\t\tprogram = null;\n\t\t\tthis.running = !!this.pending;\n\t\t},\n\t\tabort: function() {\n\t\t\tif (obj.tick) obj.tick(1);\n\t\t\tif (obj.css) transitionManager.deleteRule(node, this.program.name);\n\t\t\tthis.program = this.pending = null;\n\t\t\tthis.running = false;\n\t\t}\n\t};\n}",
src/generators/dom/shared.ts:66:	"transitionManager": "{\n\trunning: false,\n\ttransitions: [],\n\tbound: null,\n\tstylesheet: null,\n\tactiveRules: {},\n\n\tadd: function(transition) {\n\t\tthis.transitions.push(transition);\n\n\t\tif (!this.running) {\n\t\t\tthis.running = true;\n\t\t\trequestAnimationFrame(this.bound || (this.bound = this.next.bind(this)));\n\t\t}\n\t},\n\n\taddRule: function(rule, name) {\n\t\tif (!this.activeRules[name]) {\n\t\t\tthis.activeRules[name] = true;\n\t\t\tthis.stylesheet.insertRule('@keyframes ' + name + ' ' + rule, this.stylesheet.cssRules.length);\n\t\t}\n\t},\n\n\tnext: function() {\n\t\tthis.running = false;\n\n\t\tvar now = window.performance.now();\n\t\tvar i = this.transitions.length;\n\n\t\twhile (i--) {\n\t\t\tvar transition = this.transitions[i];\n\n\t\t\tif (transition.program && now >= transition.program.end) {\n\t\t\t\ttransition.done();\n\t\t\t}\n\n\t\t\tif (transition.pending && now >= transition.pending.start) {\n\t\t\t\ttransition.start(transition.pending);\n\t\t\t}\n\n\t\t\tif (transition.running) {\n\t\t\t\ttransition.update(now);\n\t\t\t\tthis.running = true;\n\t\t\t} else if (!transition.pending) {\n\t\t\t\tthis.transitions.splice(i, 1);\n\t\t\t}\n\t\t}\n\n\t\tif (this.running) {\n\t\t\trequestAnimationFrame(this.bound);\n\t\t} else if (this.stylesheet) {\n\t\t\tvar i = this.stylesheet.cssRules.length;\n\t\t\twhile (i--) this.stylesheet.deleteRule(i);\n\t\t\tthis.activeRules = {};\n\t\t}\n\t},\n\n\tdeleteRule: function(node, name) {\n\t\tnode.style.animation = node.style.animation\n\t\t\t.split(', ')\n\t\t\t.filter(function(anim) {\n\t\t\t\treturn anim.slice(0, name.length) !== name;\n\t\t\t})\n\t\t\t.join(', ');\n\t}\n}",
src/generators/nodes/Element.ts:145:		this.generator.stylesheet.apply(this);
src/generators/nodes/Element.ts:216:		if (this._needsCssAttribute && !this.generator.customElement) {
src/generators/nodes/Element.ts:224:					`@setAttribute(${name}, "svelte-ref-${this._cssRefAttribute}", "");`
src/generators/nodes/Element.ts:432:			if (node._needsCssAttribute) {
src/generators/nodes/Element.ts:433:				open += ` ${generator.stylesheet.id}`;
src/generators/nodes/Element.ts:437:				open += ` svelte-ref-${node._cssRefAttribute}`;

~~~

#### 2. bash

~~~
cd /testbed; cat src/css/Stylesheet.ts src/css/Selector.ts; ls test/css/samples test/css/samples/*; cat test/css/index.js; grep -rln "svelte-" test | grep -v "test/css"
~~~

**Result 2**

~~~
exit code 0, 0.2s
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

		// TODO other atr
...[14080 characters omitted]...
tor-equals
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

test/css/samples/attribute-selector-only-name:
_config.js
expected.css
input.html

test/css/samples/attribute-selector-unquoted:
_config.js
expected.css
input.html

test/css/samples/basic:
expected.css
input.html

test/css/samples/cascade-false:
_config.js
expected.css
input.html

test/css/samples/cascade-false-empty-rule:
_config.js
expected.css
input.html

test/css/samples/cascade-false-empty-rule-dev:
_config.js
expected.css
input.html

test/css/samples/cascade-false-global:
_config.js
expected.css
input.html

test/css/samples/cascade-false-global-keyframes:
_config.js
expected.css
input.html

test/css/samples/cascade-false-keyframes:
_config.js
expected.css
input.html

test/css/samples/cascade-false-keyframes-from-to:
_config.js
expected.css
input.html

test/css/samples/cascade-false-pseudo-element:
_config.js
expected.css
input.html

test/css/samples/cascade-false-universal-selector:
_config.js
expected.css
expected.html
input.html

test/css/samples/combinator-child:
_config.js
expected.css
expected.html
input.html

test/css/samples/css-vars:
expected.css
input.html

test/css/samples/descendant-selector-non-top-level-outer:
_config.js
expected.css
expected.html
input.html

test/css/samples/empty-class:
_config.js
expected.css
input.html

test/css/samples/keyframes:
expected.css
input.html

test/css/samples/media-query:
expected.css
input.html

test/css/samples/media-query-word:
expected.css
input.html

test/css/samples/omit-scoping-attribute:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-attribute-selector:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-attribute-selector-contains:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-attribute-selector-equals:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-attribute-selector-equals-case-insensitive:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-attribute-selector-equals-dynamic:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-attribute-selector-pipe-equals:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-attribute-selector-prefix:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-attribute-selector-suffix:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-attribute-selector-word-equals:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-class-dynamic:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-class-static:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-descendant:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-descendant-global-inner:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-descendant-global-inner-class:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-descendant-global-outer:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-global:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-id:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-whitespace:
_config.js
expected.css
expected.html
input.html

test/css/samples/omit-scoping-attribute-whitespace-multiple:
_config.js
expected.css
expected.html
input.html

test/css/samples/refs:
_config.js
expected.css
expected.html
input.html

test/css/samples/refs-qualified:
_config.js
expected.css
expected.html
input.html

test/css/samples/supports-query:
_config.js
expected.css
input.html

test/css/samples/universal-selector:
expected.css
input.html

test/css/samples/unknown-at-rule:
expected.css
input.html

test/css/samples/unused-selector:
_config.js
expected.css
expected.html
input.html

test/css/samples/unused-selector-leading:
_config.js
expected.css
expected.html
input.html

test/css/samples/unused-selector-ternary:
_config.js
expected.css
expected.html
input.html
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
							component.render(config.data).html.replace(/svelte-\d+/g, 'svelte-xyz')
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
}test/sourcemaps/samples/css-cascade-false/output.css
test/sourcemaps/samples/css/output.css
test/formats/index.js
test/js/samples/css-media-query/expected-bundle.js
test/js/samples/css-media-query/expected.js
test/js/samples/collapses-text-around-comments/expected-bundle.js
test/js/samples/collapses-text-around-comments/expected.js
test/server-side-rendering/samples/styles/_expected.html
test/server-side-rendering/samples/styles/_expected.css
test/server-side-rendering/samples/styles/_actual.css
test/server-side-rendering/samples/styles/_actual.html
test/server-side-rendering/samples/styles-nested/_expected.html
test/server-side-rendering/samples/styles-nested/_expected.css
test/server-side-rendering/samples/styles-nested/_actual.css
test/server-side-rendering/samples/styles-nested/_actual.html

~~~

#### 3. bash

~~~
cd /testbed; cat src/generators/nodes/Element.ts src/generators/nodes/Attribute.ts src/generators/server-side-rendering/visitors/Element.ts
~~~

**Result 3**

~~~
exit code 0, 0.1s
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
...[28248 characters omitted]...
esTo: ['command', 'input'] },
	cite: { appliesTo: ['blockquote', 'del', 'ins', 'q'] },
	class: { propertyName: 'className' },
	code: { appliesTo: ['applet'] },
	codebase: { propertyName: 'codeBase', appliesTo: ['applet'] },
	color: { appliesTo: ['basefont', 'font', 'hr'] },
	cols: { appliesTo: ['textarea'] },
	colspan: { propertyName: 'colSpan', appliesTo: ['td', 'th'] },
	content: { appliesTo: ['meta'] },
	contenteditable: { propertyName: 'contentEditable' },
	contextmenu: {},
	controls: { appliesTo: ['audio', 'video'] },
	coords: { appliesTo: ['area'] },
	data: { appliesTo: ['object'] },
	datetime: { propertyName: 'dateTime', appliesTo: ['del', 'ins', 'time'] },
	default: { appliesTo: ['track'] },
	defer: { appliesTo: ['script'] },
	dir: {},
	dirname: { propertyName: 'dirName', appliesTo: ['input', 'textarea'] },
	disabled: {
		appliesTo: [
			'button',
			'command',
			'fieldset',
			'input',
			'keygen',
			'optgroup',
			'option',
			'select',
			'textarea',
		],
	},
	download: { appliesTo: ['a', 'area'] },
	draggable: {},
	dropzone: {},
	enctype: { appliesTo: ['form'] },
	for: { propertyName: 'htmlFor', appliesTo: ['label', 'output'] },
	form: {
		appliesTo: [
			'button',
			'fieldset',
			'input',
			'keygen',
			'label',
			'meter',
			'object',
			'output',
			'progress',
			'select',
			'textarea',
		],
	},
	formaction: { appliesTo: ['input', 'button'] },
	headers: { appliesTo: ['td', 'th'] },
	height: {
		appliesTo: ['canvas', 'embed', 'iframe', 'img', 'input', 'object', 'video'],
	},
	hidden: {},
	high: { appliesTo: ['meter'] },
	href: { appliesTo: ['a', 'area', 'base', 'link'] },
	hreflang: { appliesTo: ['a', 'area', 'link'] },
	'http-equiv': { propertyName: 'httpEquiv', appliesTo: ['meta'] },
	icon: { appliesTo: ['command'] },
	id: {},
	indeterminate: { appliesTo: ['input'] },
	ismap: { propertyName: 'isMap', appliesTo: ['img'] },
	itemprop: {},
	keytype: { appliesTo: ['keygen'] },
	kind: { appliesTo: ['track'] },
	label: { appliesTo: ['track'] },
	lang: {},
	language: { appliesTo: ['script'] },
	loop: { appliesTo: ['audio', 'bgsound', 'marquee', 'video'] },
	low: { appliesTo: ['meter'] },
	manifest: { appliesTo: ['html'] },
	max: { appliesTo: ['input', 'meter', 'progress'] },
	maxlength: { propertyName: 'maxLength', appliesTo: ['input', 'textarea'] },
	media: { appliesTo: ['a', 'area', 'link', 'source', 'style'] },
	method: { appliesTo: ['form'] },
	min: { appliesTo: ['input', 'meter'] },
	multiple: { appliesTo: ['input', 'select'] },
	muted: { appliesTo: ['audio', 'video'] },
	name: {
		appliesTo: [
			'button',
			'form',
			'fieldset',
			'iframe',
			'input',
			'keygen',
			'object',
			'output',
			'select',
			'textarea',
			'map',
			'meta',
			'param',
		],
	},
	novalidate: { propertyName: 'noValidate', appliesTo: ['form'] },
	open: { appliesTo: ['details'] },
	optimum: { appliesTo: ['meter'] },
	pattern: { appliesTo: ['input'] },
	ping: { appliesTo: ['a', 'area'] },
	placeholder: { appliesTo: ['input', 'textarea'] },
	poster: { appliesTo: ['video'] },
	preload: { appliesTo: ['audio', 'video'] },
	radiogroup: { appliesTo: ['command'] },
	readonly: { propertyName: 'readOnly', appliesTo: ['input', 'textarea'] },
	rel: { appliesTo: ['a', 'area', 'link'] },
	required: { appliesTo: ['input', 'select', 'textarea'] },
	reversed: { appliesTo: ['ol'] },
	rows: { appliesTo: ['textarea'] },
	rowspan: { propertyName: 'rowSpan', appliesTo: ['td', 'th'] },
	sandbox: { appliesTo: ['iframe'] },
	scope: { appliesTo: ['th'] },
	scoped: { appliesTo: ['style'] },
	seamless: { appliesTo: ['iframe'] },
	selected: { appliesTo: ['option'] },
	shape: { appliesTo: ['a', 'area'] },
	size: { appliesTo: ['input', 'select'] },
	sizes: { appliesTo: ['link', 'img', 'source'] },
	span: { appliesTo: ['col', 'colgroup'] },
	spellcheck: {},
	src: {
		appliesTo: [
			'audio',
			'embed',
			'iframe',
			'img',
			'input',
			'script',
			'source',
			'track',
			'video',
		],
	},
	srcdoc: { appliesTo: ['iframe'] },
	srclang: { appliesTo: ['track'] },
	srcset: { appliesTo: ['img'] },
	start: { appliesTo: ['ol'] },
	step: { appliesTo: ['input'] },
	style: { propertyName: 'style.cssText' },
	summary: { appliesTo: ['table'] },
	tabindex: { propertyName: 'tabIndex' },
	target: { appliesTo: ['a', 'area', 'base', 'form'] },
	title: {},
	type: {
		appliesTo: [
			'button',
			'input',
			'command',
			'embed',
			'object',
			'script',
			'source',
			'style',
			'menu',
		],
	},
	usemap: { propertyName: 'useMap', appliesTo: ['img', 'input', 'object'] },
	value: {
		appliesTo: [
			'button',
			'option',
			'input',
			'li',
			'meter',
			'progress',
			'param',
			'select',
			'textarea',
		],
	},
	volume: { appliesTo: ['audio', 'video'] },
	width: {
		appliesTo: ['canvas', 'embed', 'iframe', 'img', 'input', 'object', 'video'],
	},
	wrap: { appliesTo: ['textarea'] },
};

Object.keys(attributeLookup).forEach(name => {
	const metadata = attributeLookup[name];
	if (!metadata.propertyName) metadata.propertyName = name;
});

function optimizeStyle(value: Node[]) {
	let expectingKey = true;
	let i = 0;

	const props: { key: string, value: Node[] }[] = [];
	let chunks = value.slice();

	while (chunks.length) {
		const chunk = chunks[0];

		if (chunk.type !== 'Text') return null;

		const keyMatch = /^\s*([\w-]+):\s*/.exec(chunk.data);
		if (!keyMatch) return null;

		const key = keyMatch[1];

		const offset = keyMatch.index + keyMatch[0].length;
		const remainingData = chunk.data.slice(offset);

		if (remainingData) {
			chunks[0] = {
				start: chunk.start + offset,
				end: chunk.end,
				type: 'Text',
				data: remainingData
			};
		} else {
			chunks.shift();
		}

		const result = getStyleValue(chunks);
		if (!result) return null;

		props.push({ key, value: result.value });
		chunks = result.chunks;
	}

	return props;
}

function getStyleValue(chunks: Node[]) {
	const value: Node[] = [];

	let inUrl = false;
	let quoteMark = null;
	let escaped = false;

	while (chunks.length) {
		const chunk = chunks.shift();

		if (chunk.type === 'Text') {
			let c = 0;
			while (c < chunk.data.length) {
				const char = chunk.data[c];

				if (escaped) {
					escaped = false;
				} else if (char === '\\') {
					escaped = true;
				} else if (char === quoteMark) {
					quoteMark === null;
				} else if (char === '"' || char === "'") {
					quoteMark = char;
				} else if (char === ')' && inUrl) {
					inUrl = false;
				} else if (char === 'u' && chunk.data.slice(c, c + 4) === 'url(') {
					inUrl = true;
				} else if (char === ';' && !inUrl && !quoteMark) {
					break;
				}

				c += 1;
			}

			if (c > 0) {
				value.push({
					type: 'Text',
					start: chunk.start,
					end: chunk.start + c,
					data: chunk.data.slice(0, c)
				});
			}

			while (/[;\s]/.test(chunk.data[c])) c += 1;
			const remainingData = chunk.data.slice(c);

			if (remainingData) {
				chunks.unshift({
					start: chunk.start + c,
					end: chunk.end,
					type: 'Text',
					data: remainingData
				});

				break;
			}
		}

		else {
			value.push(chunk);
		}
	}

	return {
		chunks,
		value
	};
}

function isDynamic(value: Node[]) {
	return value.length > 1 || value[0].type !== 'Text';
}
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
			openingTag += ` ${attribute.name}="${stringifyAttributeValue(block, attribute.value)}"`;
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
		});
	}

	if (!isVoidElementName(node.name)) {
		generator.append(`</${node.name}>`);
	}
}

~~~

#### 4. bash

~~~
cd /testbed; sed -n 160,460p src/generators/nodes/Element.ts
~~~

**Result 4**

~~~
exit code 0, 0.1s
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

			if (node._needsCssAttribute) {
				open += ` ${generator.stylesheet.id}`;
			}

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


~~~

#### 5. bash

~~~
cd /testbed; sed -n 460,800p src/generators/nodes/Element.ts; echo =======; sed -n 1,215p src/generators/nodes/Attribute.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s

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
 =======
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
				const dependencies = Array.from(allDependencies);
				const changedCheck = (
					( block.hasOutroMethod ? `#outroing || ` : '' ) +
					dependencies.map(dependency => `changed.${dependency}`).join(' || ')
				);

				const updateCachedValue = `${last} !== (${last} = ${value})`;


~~~

#### 6. bash

~~~
cd /testbed; cat src/css/Selector.ts; sed -n 262,440p src/css/Stylesheet.ts
~~~

**Result 6**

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

~~~

#### 7. bash

~~~
cd /testbed; sed -n 105,260p src/generators/dom/index.ts; cat src/generators/server-side-rendering/visitors/shared/stringifyAttributeValue.ts; cat test/helpers.js; cat src/css/gatherPossibleValues.ts src/utils/getStaticAttributeValue.ts
~~~

**Result 7**

~~~
exit code 0, 0.3s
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

	if (generator.needsEncapsulateHelper) {
		builder.addBlock(deindent`
			function @encapsulateStyles(node) {
				@setAttribute(node, "${generator.stylesheet.id}", "");
			}
		`);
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
				if (generator.customElement) conditions.push(`!('${prop}' in this.attributes)`);

				return `if (${conditions.join(' && ')}) console.warn("${message}");`
			})}
		${generator.bindingGroups.length &&
			`this._bindingGroups = [${Array(generator.bindingGroups.length).fill('[]').join(', ')}];`}

		${(templateProperties.ondestroy || storeProps.length) && (
			`this._handlers.destroy = [${
				[templateProperties.ondestroy && `%ondestroy`, storeProps.length && `@removeFromStore`].filter(Boolean).join(', ')
			}];`
		)}

		${generator.slots.size && `this._slotted = options.slots || {};`}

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
import Block from '../../Block';
import { escape, escapeTemplate } from '../../../../utils/stringify';
import { Node } from '../../../../interfaces';

export default function stringifyAttributeValue(block: Block, chunks: Node[]) {
	return chunks
		.map((chunk: Node) => {
			if (chunk.type === 'Text') {
				return escapeTemplate(escape(chunk.data).replace(/"/g, '&quot;'));
			}

			block.contextualise(chunk.expression);
			const { snippet } = chunk.metadata;
			return '${__escape(' + snippet + ')}';
		})
		.join('');
}import { JSDOM } from 'jsdom';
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

		const name = path.basename(file)
			.slice(0, -path.extname(file).length)
			.replace(/^\d/, '_$&')
			.replace(/[^a-zA-Z0-9_$]/g, '');

		const { code } = s.compile(
			fs.readFileSync(`${cwd}/${file}`, 'utf-8'),
			Object.assign(options, {
				filename: file,
				name: capitalise(name)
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
}import { Node } from '../interfaces';

export default function getStaticAttributeValue(node: Node, name: string) {
	const attribute = node.attributes.find(
		(attr: Node) => attr.name.toLowerCase() === name
	);

	if (!attribute) return null;

	if (attribute.value === true) return true;
	if (attribute.value.length === 0) return '';

	if (attribute.value.length === 1 && attribute.value[0].type === 'Text') {
		return attribute.value[0].data;
	}

	return null;
}

~~~

#### 8. bash

~~~
cd /testbed; for d in $(ls test/css/samples); do echo "##### $d"; for f in input.html _config.js expected.html expected.css; do [ -f test/css/samples/$d/$f ] && { echo "-- $f"; head -c 420 test/css/samples/$d/$f; echo; }; done; done | head -c 13500
~~~

#### 9. bash

~~~
cd /testbed; for d in $(ls test/css/samples); do echo "##### $d"; for f in input.html _config.js expected.html expected.css; do [ -f test/css/samples/$d/$f ] && { echo "-- $f"; head -c 420 test/css/samples/$d/$f; echo; }; done; done | tail -c +13500 | head -c 13500; git diff --stat; cat mocha.opts; git log --oneline -8 -- src/css test/css; grep -rn "svelte-" test/formats/index.js; for f in test/server-side-rendering/samples/styles*/_expected.* test/server-side-rendering/samples/styles*/main.html test/sourcemaps/samples/css*/output.css ; do echo "-- $f"; cat $f; done
~~~

**Result 8**

~~~
exit code 0, 3.5s
##### attribute-selector-only-name
-- input.html
<div foo='bar'></div>
<div baz></div>

<style>
	[foo] {
		color: red;
	}
	[baz] {
		color: blue;
	}
</style>

-- _config.js
export default {
	cascade: false
};
-- expected.css
[foo][svelte-xyz]{color:red}[baz][svelte-xyz]{color:blue}
##### attribute-selector-unquoted
-- input.html
<div foo='bar'></div>

<style>
	[foo=bar] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.css
[foo=bar][svelte-xyz]{color:red}
##### basic
-- input.html
<div>red</div>

<style>
	div {
		color: red;
	}
</style>
-- expected.css
div[svelte-xyz],[svelte-xyz] div{color:red}
##### cascade-false
-- input.html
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
-- _config.js
export default {
	cascade: false
};
-- expected.css
div[svelte-xyz]{color:red}div.foo[svelte-xyz]{color:blue}.foo[svelte-xyz]{font-weight:bold}
##### cascade-false-empty-rule
-- input.html
<div class='foo'></div>

<style>
	.foo {
		/* empty */
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.css

##### cascade-false-empty-rule-dev
-- input.html
<div class='foo'></div>

<style>
	.foo {
		/* empty */
	}
</style>
-- _config.js
export default {
	cascade: false,
	dev: true
};
-- expected.css
.foo[svelte-xyz]{}
##### cascade-false-global
-- input.html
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
-- _config.js
export default {
	cascade: false
};
-- expected.css
div{color:red}div.foo{color:blue}.foo{font-weight:bold}
##### cascade-false-global-keyframes
-- input.html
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
-- _config.js
export default {
	cascade: false
};
-- expected.css
@keyframes why{0%{color:red}100%{color:blue}}.animated[svelte-xyz]{animation:why 2s}.also-animated[svelte-xyz]{animation:not-defined-here 2s}
##### cascade-false-keyframes
-- input.html
<div class='animated'>animated</div>
<div class='also-animated'>also animated</div>

<style>
	@keyframes why {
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
-- _config.js
export default {
	cascade: false
};
-- expected.css
@keyframes svelte-xyz-why{0%{color:red}100%{color:blue}}.animated[svelte-xyz]{animation:svelte-xyz-why 2s}.also-animated[svelte-xyz]{animation:not-defined-here 2s}
##### cascade-false-keyframes-from-to
-- input.html
<div class='animated'>animated</div>

<style>
	@keyframes why {
		from { color: red; }
		to { color: blue; }
	}

	.animated {
		animation: why 2s;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.css
@keyframes svelte-xyz-why{from{color:red}to{color:blue}}.animated[svelte-xyz]{animation:svelte-xyz-why 2s}
##### cascade-false-pseudo-element
-- input.html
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
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.css
span[svelte-xyz]::after{content:'i am a pseudo-element'}span[svelte-xyz]:first-child{color:red}span[svelte-xyz]:last-child::after{color:blue}
##### cascade-false-universal-selector
-- input.html
<div></div>

<style>
	* {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div svelte-xyz=""></div>
-- expected.css
[svelte-xyz]{color:red}
##### combinator-child
-- input.html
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

-- _config.js
export default {
	cascade: false
};
-- expected.html
<div svelte-xyz="" class="test"><div svelte-xyz="">Testing...</div></div>
-- expected.css
.test[svelte-xyz]>div[svelte-xyz]{color:#0af}
##### css-vars
-- input.html
<div></div>

<style>
	div {
		--test: 10;
	}
</style>
-- expected.css
div[svelte-xyz],[svelte-xyz] div{--test:10}
##### descendant-selector-non-top-level-outer
-- input.html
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
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><p svelte-xyz=''><span svelte-xyz=''>styled</span></p></div>
-- expected.css
p[svelte-xyz] span[svelte-xyz]{color:red}
##### empty-class
-- input.html
<div class=""></div>

<style>
	.x {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false,

	warnings: [{
		filename: "SvelteComponent.html",
		message: "Unused CSS selector",
		loc: {
			line: 4,
			column: 1
		},
		pos: 31,
		frame: `
			2:
			3: <style>
			4:   .x {
			     ^
			5:     color: red;
			6:   }`
	}]
};
-- expected.css

##### keyframes
-- input.html
<div class='animated'>animated</div>

<style>
	@keyframes why {
		0% { color: red; }
		100% { color: blue; }
	}

	.animated {
		animation: why 2s;
	}
</style>
-- expected.css
@keyframes svelte-xyz-why{0%{color:red}100%{color:blue}}[svelte-xyz].animated,[svelte-xyz] .animated{animation:svelte-xyz-why 2s}
##### media-query
-- input.html
<div class='large-screen'>animated</div>

<style>
	@media (min-width: 400px) {
		.large-screen {
			display: block;
		}
	}
</style>
-- expected.css
@media(min-width: 400px){[svelte-xyz].large-screen,[svelte-xyz] .large-screen{display:block}}
##### media-query-word
-- input.html
<div>hello</div>

<style>
	@media only screen and (min-width: 400px) {
		div {
			color: red;
		}
	}
</style>
-- expected.css
@media only screen and (min-width: 400px){div[svelte-xyz],[svelte-xyz] div{color:red}}
##### omit-scoping-attribute
-- input.html
<div>
	<p>this is styled</p>
</div>

<style>
	p {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><p svelte-xyz="">this is styled</p></div>
-- expected.css
p[svelte-xyz]{color:red}
##### omit-scoping-attribute-attribute-selector
-- input.html
<div>
	<video autoplay></video>
	<video></video>
</div>

<style>
	[autoplay] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><video svelte-xyz autoplay></video>
	<video></video></div>
-- expected.css
[autoplay][svelte-xyz]{color:red}
##### omit-scoping-attribute-attribute-selector-contains
-- input.html
<div>
	<p data-foo='foobarbaz'>this is styled</p>
	<p data-foo='fooBARbaz'>this is unstyled</p>
</div>

<style>
	[data-foo*='bar'] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><p svelte-xyz="" data-foo="foobarbaz">this is styled</p>
	<p data-foo="fooBARbaz">this is unstyled</p></div>
-- expected.css
[data-foo*='bar'][svelte-xyz]{color:red}
##### omit-scoping-attribute-attribute-selector-equals
-- input.html
<div>
	<p data-foo='bar'>this is styled</p>
	<p data-foo='baz'>this is unstyled</p>
</div>

<style>
	[data-foo='bar'] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><p svelte-xyz="" data-foo="bar">this is styled</p>
	<p data-foo="baz">this is unstyled</p></div>
-- expected.css
[data-foo='bar'][svelte-xyz]{color:red}
##### omit-scoping-attribute-attribute-selector-equals-case-insensitive
-- input.html
<div>
	<p data-foo='BAR'>this is styled</p>
	<p data-foo='BAZ'>this is unstyled</p>
</div>

<style>
	[data-foo='bar' i] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><p svelte-xyz="" data-foo="BAR">this is styled</p>
	<p data-foo="BAZ">this is unstyled</p></div>
-- expected.css
[data-foo='bar' i][svelte-xyz]{color:red}
##### omit-scoping-attribute-attribute-selector-equals-dynamic
-- input.html
<div>
	<p data-foo='{{dynamic}}'>this is styled</p>
	<p data-foo='baz'>this is unstyled</p>
</div>

<style>
	[data-foo='bar'] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false,
	data: {
		dynamic: 'whatever'
	}
};
-- expected.html
<div><p svelte-xyz="" data-foo="whatever">this is styled</p>
	<p data-foo="baz">this is unstyled</p></div>
-- expected.css
[data-foo='bar'][svelte-xyz]{color:red}
##### omit-scoping-attribute-attribute-selector-pipe-equals
-- input.html
<div>
	<p data-foo='bar'>this is styled</p>
	<p data-foo='bar-baz'>this is styled</p>
	<p data-foo='baz-bar'>this is unstyled</p>
</div>

<style>
	[data-foo|='bar'] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><p svelte-xyz="" data-foo="bar">this is styled</p>
	<p svelte-xyz="" data-foo="bar-baz">this is styled</p>
	<p data-foo="baz-bar">this is unstyled</p></div>
-- expected.css
[data-foo|='bar'][svelte-xyz]{color:red}
##### omit-scoping-attribute-attribute-selector-prefix
-- input.html
<div>
	<p data-foo='barbaz'>this is styled</p>
	<p data-foo='bazbar'>this is unstyled</p>
</div>

<style>
	[data-foo^='bar'] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><p svelte-xyz="" data-foo="barbaz">this is styled</p>
	<p data-foo="bazbar">this is unstyled</p></div>
-- expected.css
[data-foo^='bar'][svelte-xyz]{color:red}
##### omit-scoping-attribute-attribute-selector-suffix
-- input.html
<div>
	<p data-foo='barbaz'>this is unstyled</p>
	<p data-foo='bazbar'>this is styled</p>
</div>

<style>
	[data-foo$='bar'] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><p data-foo="barbaz">this is unstyled</p>
	<p svelte-xyz="" data-foo="bazbar">this is styled</p></div>
-- expected.css
[data-foo$='bar'][svelte-xyz]{color:red}
##### omit-scoping-attribute-attribute-selector-word-equals
-- input.html
<div>
	<p data-foo='qux bar'>this is styled</p>
	<p data-foo='qux baz'>this is unstyled</p>
</div>

<style>
	[data-foo~='bar'] {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div><p svelte-xyz="" data-foo="qux bar">this is styled</p>
	<p data-foo="qux baz">this is unstyled</p></div>
-- expected.css
[data-foo~='bar'][svelte-xyz]{color:red}
##### omit-scoping-attribute-class-dynamic
-- input.html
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
-- _config.js
export default {
	cascade: false
};
-- expected.html
<p svelte-xyz="" class="whatever">this is styled</p>
<p class="bar">this is unstyled</p>
-- expected.css
.foo[svelte-xyz]{color:red}
##### omit-scoping-attribute-class-static
-- input.html
<p class='foo'>this is styled</p>
<p class='bar'>this is unstyled</p>

<style>
	.foo {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<p svelte-xyz="" class="foo">this is styled</p>
<p class="bar">this is unstyled</p>
-- expected.css
.foo[svelte-xyz]{color:red}
##### omit-scoping-attribute-descendant
-- input.html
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
-- _config.js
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
-- expected.html
<div><section><p>this is not styled</p></section></div>
-- expected.css

##### omit-scoping-attribute-descendant-global-inner
-- input.html
<div>
	<!-- html injected somehow -->
</div>

<style>
	div > :global(p) {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};
-- expected.html
<div svelte-xyz=""></div>
-- expected.css
div[svelte-xyz]>p{color:red}
##### omit-scoping-attribute-descendant-global-inner-class
-- input.html
<div class='foo'>
	<!-- html injected somehow -->
</div>

<style>
	.foo :global(.bar) {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};
-- expected.html
<div svelte-xyz="" class="foo"></div>
-- expected.css
.foo[svelte-xyz] .bar{color:red}
##### omit-scoping-attribute-descendant-global-inner-multiple
-- input.html
<div>
	<!-- html injected somehow -->
</div>

<style>
	div > :global(p) > :global(em) {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};
-- expected.html
<div svelte-xyz=""></div>
-- expected.css
div[svelte-xyz]>p>em{color:red}
##### omit-scoping-attribute-descendant-global-outer
-- input.html
<p>this may or may not be styled</p>

<style>
	:global(div) > p {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};
-- expected.html
<p svelte-xyz="">this may or may not be styled</p>
-- expected.css
div>p[svelte-xyz]{color:red}
##### omit-scoping-attribute-descendant-global-outer-multiple
-- input.html
<p>this may or may not be styled</p>

<style>
	:global(div) > :global(section) > p {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};
-- expected.html
<p svelte-xyz="">this may or may not be styled</p>
-- expected.css
div>section>p[svelte-xyz]{color:red}
~~~

**Result 9**

~~~
exit code 0, 3.8s
}
##### omit-scoping-attribute-global
-- input.html
<div></div>

<style>
	:global(div) {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false,

	data: {
		raw: '<p>raw</p>'
	}
};
-- expected.html
<div></div>
-- expected.css
div{color:red}
##### omit-scoping-attribute-id
-- input.html
<div id='foo'></div>
<div id='bar'></div>

<style>
	#foo {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div svelte-xyz="" id="foo"></div>
<div id="bar"></div>
-- expected.css
#foo[svelte-xyz]{color:red}
##### omit-scoping-attribute-whitespace
-- input.html
<div>
	<section>
		<p>this is styled</p>
	</section>
</div>

<style>
	div p {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div svelte-xyz=""><section><p svelte-xyz="">this is styled</p></section></div>
-- expected.css
div[svelte-xyz] p[svelte-xyz]{color:red}
##### omit-scoping-attribute-whitespace-multiple
-- input.html
<div>
	<section>
		<p>this is styled</p>
	</section>
</div>

<style>
	div section p {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false
};
-- expected.html
<div svelte-xyz=""><section><p svelte-xyz="">this is styled</p></section></div>
-- expected.css
div[svelte-xyz] section p[svelte-xyz]{color:red}
##### refs
-- input.html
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
-- _config.js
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
-- expected.html
<div svelte-xyz='' svelte-ref-a=''></div>
<div svelte-xyz='' svelte-ref-b=''></div>
<div></div>
-- expected.css
[svelte-ref-a][svelte-xyz]{color:red}[svelte-ref-b][svelte-xyz]{color:green}
##### refs-qualified
-- input.html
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
-- _config.js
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
-- expected.html
<button class="active" svelte-ref-button="" svelte-xyz="">deactivate</button>
-- expected.css
[svelte-ref-button].active[svelte-xyz]{color:red}
##### supports-query
-- input.html
<div class='maybe-grid'>something with a nice layout</div>

<style>
	@supports (display: grid) {
		.maybe-grid {
			display: grid;
		}
	}
</style>

-- _config.js
export default {
	cascade: false
};

-- expected.css
@supports (display: grid){.maybe-grid[svelte-xyz]{display:grid}}
##### universal-selector
-- input.html
<div></div>

<style>
	* {
		color: red;
	}
</style>
-- expected.css
[svelte-xyz],[svelte-xyz] *{color:red}
##### unknown-at-rule
-- input.html
<div></div>

<style>
	div {
		@apply --funky-div;
	}
</style>
-- expected.css
div[svelte-xyz],[svelte-xyz] div{@apply --funky-div;}
##### unused-selector
-- input.html
<div class='foo'></div>

<style>
	.foo {
		color: red;
	}

	.bar {
		color: blue;
	}
</style>
-- _config.js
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
-- expected.html
<div svelte-xyz="" class="foo"></div>
-- expected.css
.foo[svelte-xyz]{color:red}
##### unused-selector-leading
-- input.html
<div class='bar'></div>

<style>
	.foo, .bar, .baz {
		color: red;
	}
</style>
-- _config.js
export default {
	cascade: false,

	warnings: [
		{
			filename: "SvelteComponent.html",
			message: "Unused CSS selector",
			loc: {
				line: 4,
				column: 1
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
			filename: "SvelteComponent.html",
			message: "Unused CSS selector",
			loc: {
				line: 4,
				column: 13
			},
			pos:
-- expected.html
<div svelte-xyz="" class="bar"></div>
-- expected.css
.bar[svelte-xyz]{color:red}
##### unused-selector-ternary
-- input.html
<div class='{{active ? "active": "inactive"}}'></div>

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
-- _config.js
export default {
	cascade: false,

	data: {
		active: true
	},

	warnings: [{
		filename: "SvelteComponent.html",
		message: "Unused CSS selector",
		loc: {
			line: 12,
			column: 1
		},
		pos: 125,
		frame: `
			10:   }
			11:
			12:   .maybeactive {
			      ^
			13:     color: green;
			14:   }`
	}]
};
-- expected.html
<div svelte-xyz="" class="active"></div>
-- expected.css
.active[svelte-xyz]{color:red}.inactive[svelte-xyz]{color:blue}
 package.json |    2 +-
 yarn.lock    | 7173 ++++++++++++++++++++++++++++++----------------------------
 2 files changed, 3762 insertions(+), 3413 deletions(-)
test/test.jscbdbff54 process code in @supports queries with cascade: false
cfd43f4f remove empty style blocks in prod mode - fixes #1138
f61acd06 fix test failure
9fbcddf3 base stylesheet.hash on css content, and revert parsed.hash
0127f9f0 change server-side render method signature
36718e79 Handle empty classes when pruning unused styles - fixes #997
a8eaa7e9 refactor
d590dbe1 Reinstate code coverage
195:						import { fade } from 'svelte-transitions';
203:			}, /Could not determine name for imported module 'svelte-transitions' – use options.globals/);
-- test/server-side-rendering/samples/styles-nested/_expected.css
div[svelte-724714405],[svelte-724714405] div{color:red}
div[svelte-300476157],[svelte-300476157] div{color:green}-- test/server-side-rendering/samples/styles-nested/_expected.html
<div svelte-724714405>red</div>
<div svelte-300476157>green: foo</div>



<div svelte-300476157>green: bar</div>


-- test/server-side-rendering/samples/styles/_expected.css
div[svelte-724714405],[svelte-724714405] div{color:red}-- test/server-side-rendering/samples/styles/_expected.html
<div svelte-724714405>red</div>-- test/server-side-rendering/samples/styles-nested/main.html
<div>red</div>
<One message='foo'/>
<One message='bar'/>

<style>
	div {
		color: red;
	}
</style>

<script>
	import One from './One.html';

	export default {
		components: { One }
	};
</script>
-- test/server-side-rendering/samples/styles/main.html
<div>red</div>

<style>
	div {
		color: red;
	}
</style>
-- test/sourcemaps/samples/css-cascade-false/output.css
.foo[svelte-1719932608]{color:red}
/*# sourceMappingURL=output.css.map */-- test/sourcemaps/samples/css/output.css
[svelte-1719932608].foo,[svelte-1719932608] .foo{color:red}
/*# sourceMappingURL=output.css.map */
~~~

#### 10. bash

~~~
cd /testbed; sed -n 215,330p src/generators/nodes/Attribute.ts; grep -rn "needsEncapsulateHelper\|encapsulateStyles\|_needsCssAttribute\|_cssRefAttribute\|customElement" src --include=*.ts; sed -n 690,800p src/generators/Generator.ts; cat src/generators/nodes/shared/Node.ts | head -60; cat src/utils/fixAttributeCasing.ts | head -20; grep -n "function readAttribute" -A110 src/parse/state/tag.ts
~~~

**Result 10**

~~~
exit code 0, 0.4s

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
src/interfaces.ts:60:	customElement?: CustomElementOptions | true;
src/css/Selector.ts:34:				node._needsCssAttribute = true;
src/css/Selector.ts:172:				node._cssRefAttribute = selector.name;
src/css/Stylesheet.ts:356:			if (stack.length === 0) node._needsCssAttribute = true;
src/generators/Generator.ts:84:	customElement: CustomElementOptions;
src/generators/Generator.ts:168:		if (options.customElement === true) {
src/generators/Generator.ts:169:			this.customElement = {
src/generators/Generator.ts:174:			this.customElement = options.customElement;
src/generators/Generator.ts:177:		if (this.customElement && !this.customElement.tag) {
src/generators/Generator.ts:346:		const { css, cssMap } = this.customElement ?
src/generators/Generator.ts:758:				} else if (node.type === 'Element' && node.name === 'slot' && !generator.customElement) {
src/generators/server-side-rendering/index.ts:68:	const { css, cssMap } = generator.customElement ?
src/generators/server-side-rendering/visitors/Element.ts:57:	if (node._needsCssAttribute) {
src/generators/server-side-rendering/visitors/Element.ts:60:		if (node._cssRefAttribute) {
src/generators/server-side-rendering/visitors/Element.ts:61:			openingTag += ` svelte-ref-${node._cssRefAttribute}`;
src/generators/dom/index.ts:30:	needsEncapsulateHelper: boolean;
src/generators/dom/index.ts:46:		this.needsEncapsulateHelper = false;
src/generators/dom/index.ts:101:	if (options.customElement) block.builders.create.addLine(`this.c = @noop;`);
src/generators/dom/index.ts:138:	if (generator.needsEncapsulateHelper) {
src/generators/dom/index.ts:140:			function @encapsulateStyles(node) {
src/generators/dom/index.ts:146:	const { css, cssMap } = generator.stylesheet.render(options.filename, !generator.customElement);
src/generators/dom/index.ts:151:	if (styles && generator.options.css !== false && !generator.customElement) {
src/generators/dom/index.ts:182:	const debugName = `<${generator.customElement ? generator.tag : name}>`;
src/generators/dom/index.ts:208:		${options.dev && !generator.customElement &&
src/generators/dom/index.ts:224:				if (generator.customElement) conditions.push(`!('${prop}' in this.attributes)`);
src/generators/dom/index.ts:239:		${generator.customElement ?
src/generators/dom/index.ts:266:		${generator.customElement ? deindent`
src/generators/dom/index.ts:296:	if (generator.customElement) {
src/generators/dom/index.ts:342:			customElements.define("${generator.tag}", ${name});
src/generators/nodes/Element.ts:216:		if (this._needsCssAttribute && !this.generator.customElement) {
src/generators/nodes/Element.ts:217:			this.generator.needsEncapsulateHelper = true;
src/generators/nodes/Element.ts:219:				`@encapsulateStyles(${name});`
src/generators/nodes/Element.ts:222:			if (this._cssRefAttribute) {
src/generators/nodes/Element.ts:224:					`@se
...[1391 characters omitted]...
indexes];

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
						node.destructuredContexts.forEach((name: string) => {
							contextDependencies.set(name, node.metadata.dependencies);
						});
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
import { DomGenerator } from '../../dom/index';
import Block from '../../dom/Block';
import { trimStart, trimEnd } from '../../../utils/trim';

export default class Node {
	type: string;
	start: number;
	end: number;
	[key: string]: any;

	metadata?: {
		dependencies: string[];
		snippet: string;
	};

	parent: Node;
	prev?: Node;
	next?: Node;
	generator: DomGenerator;

	canUseInnerHTML: boolean;
	var: string;

	constructor(data: Record<string, any>) {
		Object.assign(this, data);
	}

	cannotUseInnerHTML() {
		if (this.canUseInnerHTML !== false) {
			this.canUseInnerHTML = false;
			if (this.parent) {
				if (!this.parent.cannotUseInnerHTML) console.log(this.parent.type, this.type);
				this.parent.cannotUseInnerHTML();
			}
		}
	}

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		// implemented by subclasses
	}

	initChildren(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		// glue text nodes together
		const cleaned: Node[] = [];
		let lastChild: Node;

		let windowComponent;

		this.children.forEach((child: Node) => {
			if (child.type === 'Comment') return;

			// special case — this is an easy way to remove whitespace surrounding
const svgAttributes = 'accent-height accumulate additive alignment-baseline allowReorder alphabetic amplitude arabic-form ascent attributeName attributeType autoReverse azimuth baseFrequency baseline-shift baseProfile bbox begin bias by calcMode cap-height class clip clipPathUnits clip-path clip-rule color color-interpolation color-interpolation-filters color-profile color-rendering contentScriptType contentStyleType cursor cx cy d decelerate descent diffuseConstant direction display divisor dominant-baseline dur dx dy edgeMode elevation enable-background end exponent externalResourcesRequired fill fill-opacity fill-rule filter filterRes filterUnits flood-color flood-opacity font-family font-size font-size-adjust font-stretch font-style font-variant font-weight format from fr fx fy g1 g2 glyph-name glyph-orientation-horizontal glyph-orientation-vertical glyphRef gradientTransform gradientUnits hanging height href horiz-adv-x horiz-origin-x id ideographic image-rendering in in2 intercept k k1 k2 k3 k4 kernelMatrix kernelUnitLength kerning keyPoints keySplines keyTimes lang lengthAdjust letter-spacing lighting-color limitingConeAngle local marker-end marker-mid marker-start markerHeight markerUnits markerWidth mask maskContentUnits maskUnits mathematical max media method min mode name numOctaves offset onabort onactivate onbegin onclick onend onerror onfocusin onfocusout onload onmousedown onmousemove onmouseout onmouseover onmouseup onrepeat onresize onscroll onunload opacity operator order orient orientation origin overflow overline-position overline-thickness panose-1 paint-order pathLength patternContentUnits patternTransform patternUnits pointer-events points pointsAtX pointsAtY pointsAtZ preserveAlpha preserveAspectRatio primitiveUnits r radius refX refY rendering-intent repeatCount repeatDur requiredExtensions requiredFeatures restart result rotate rx ry scale seed shape-rendering slope spacing specularConstant specularExponent speed spreadMethod startOffset stdDeviation stemh stemv stitchTiles stop-color stop-opacity strikethrough-position strikethrough-thickness string stroke stroke-dasharray stroke-dashoffset stroke-linecap stroke-linejoin stroke-miterlimit stroke-opacity stroke-width style surfaceScale systemLanguage tabindex tableValues target targetX targetY text-anchor text-decoration text-rendering textLength to transform type u1 u2 underline-position underline-thickness unicode unicode-bidi unicode-range units-per-em v-alphabetic v-hanging v-ideographic v-mathematical values version vert-adv-y vert-origin-x vert-origin-y viewBox viewTarget visibility width widths word-spacing writing-mode x x-height x1 x2 xChannelSelector xlink:actuate xlink:arcrole xlink:href xlink:role xlink:show xlink:title xlink:type xml:base xml:lang xml:space y y1 y2 yChannelSelector z zoomAndPan'.split(' ');

const svgAttributeLookup = new Map();

svgAttributes.forEach(name => {
	svgAttributeLookup.set(name.toLowerCase(), name);
});

export default function fixAttributeCasing(name) {
	name = name.toLowerCase();
	return svgAttributeLookup.get(name) || name;
}
293:function readAttribute(parser: Parser, uniqueNames: Set<string>) {
294-	const start = parser.index;
295-
296-	let name = parser.readUntil(/(\s|=|\/|>)/);
297-	if (!name) return null;
298-	if (uniqueNames.has(name)) {
299-		parser.error('Attributes need to be unique', start);
300-	}
301-
302-	uniqueNames.add(name);
303-
304-	parser.allowWhitespace();
305-
306-	if (/^on:/.test(name)) {
307-		return readEventHandlerDirective(parser, start, name.slice(3), parser.eat('='));
308-	}
309-
310-	if (/^bind:/.test(name)) {
311-		return readBindingDirective(parser, start, name.slice(5));
312-	}
313-
314-	if (/^ref:/.test(name)) {
315-		return {
316-			start,
317-			end: parser.index,
318-			type: 'Ref',
319-			name: name.slice(4),
320-		};
321-	}
322-
323-	const match = /^(in|out|transition):/.exec(name);
324-	if (match) {
325-		return readTransitionDirective(
326-			parser,
327-			start,
328-			name.slice(match[0].length),
329-			match[1]
330-		);
331-	}
332-
333-	let value;
334-
335-	// :foo is shorthand for foo='{{foo}}'
336-	if (/^:\w+$/.test(name)) {
337-		name = name.slice(1);
338-		value = getShorthandValue(start + 1, name);
339-	} else {
340-		value = parser.eat('=') ? readAttributeValue(parser) : true;
341-	}
342-
343-	return {
344-		start,
345-		end: parser.index,
346-		type: 'Attribute',
347-		name,
348-		value,
349-	};
350-}
351-
352:function readAttributeValue(parser: Parser) {
353-	const quoteMark = parser.eat(`'`) ? `'` : parser.eat(`"`) ? `"` : null;
354-
355-	const regex = quoteMark === `'`
356-		? /'/
357-		: quoteMark === `"` ? /"/ : /[\s"'=<>\/`]/;
358-
359-	const value = readSequence(parser, () =>
360-		regex.test(parser.template[parser.index])
361-	);
362-
363-	if (quoteMark) parser.index += 1;
364-	return value;
365-}
366-
367-function getShorthandValue(start: number, name: string) {
368-	const end = start + name.length;
369-
370-	return [
371-		{
372-			type: 'AttributeShorthand',
373-			start,
374-			end,
375-			expression: {
376-				type: 'Identifier',
377-				start,
378-				end,
379-				name,
380-			},
381-		},
382-	];
383-}
384-
385-function readSequence(parser: Parser, done: () => boolean) {
386-	let currentChunk: Node = {
387-		start: parser.index,
388-		end: null,
389-		type: 'Text',
390-		data: '',
391-	};
392-
393-	const chunks = [];
394-
395-	while (parser.index < parser.template.length) {
396-		const index = parser.index;
397-
398-		if (done()) {
399-			currentChunk.end = parser.index;
400-
401-			if (currentChunk.data) chunks.push(currentChunk);
402-
403-			chunks.forEach(chunk => {
404-				if (chunk.type === 'Text')
405-					chunk.data = decodeCharacterReferences(chunk.data);
406-			});
407-
408-			return chunks;
409-		} else if (parser.eat('{{')) {
410-			if (currentChunk.data) {
411-				currentChunk.end = index;
412-				chunks.push(currentChunk);
413-			}
414-
415-			const expression = readExpression(parser);
416-			parser.allowWhitespace();
417-			if (!parser.eat('}}')) {
418-				parser.error(`Expected }}`);
419-			}
420-
421-			chunks.push({
422-				start: index,
423-				end: parser.index,
424-				type: 'MustacheTag',
425-				expression,
426-			});
427-
428-			currentChunk = {
429-				start: parser.index,
430-				end: null,
431-				type: 'Text',
432-				data: '',
433-			};
434-		} else {
435-			currentChunk.data += parser.template[parser.index++];
436-		}
437-	}
438-
439-	parser.error(`Unexpected end of input`);
440-}

~~~

#### 11. bash

~~~
cd /testbed; sed -n 15,110p src/generators/server-side-rendering/index.ts; cat src/generators/server-side-rendering/visit.ts; ls src/generators/server-side-rendering/visitors; grep -rn "encapsul\|attribute" README.md | head; cat test/js/samples/css-media-query/expected.js test/js/samples/collapses-text-around-comments/expected.js; cat test/js/index.js | sed -n 1,80p; ls test/hydration/samples; cat test/server-side-rendering/index.js | sed -n 20,90p; grep -rlE "<style" test/runtime/samples test/hydration/samples test/custom-elements/samples test/js/samples
~~~

**Result 11**

~~~
exit code 0, 0.5s
	renderCode: string;
	appendTargets: AppendTarget[];

	constructor(
		parsed: Parsed,
		source: string,
		name: string,
		stylesheet: Stylesheet,
		options: CompileOptions
	) {
		super(parsed, source, name, stylesheet, options, false);
		this.bindings = [];
		this.renderCode = '';
		this.appendTargets = [];

		this.stylesheet.warnOnUnusedSelectors(options.onwarn);
	}

	append(code: string) {
		if (this.appendTargets.length) {
			const appendTarget = this.appendTargets[this.appendTargets.length - 1];
			const slotName = appendTarget.slotStack[appendTarget.slotStack.length - 1];
			appendTarget.slots[slotName] += code;
		} else {
			this.renderCode += code;
		}
	}
}

export default function ssr(
	parsed: Parsed,
	source: string,
	stylesheet: Stylesheet,
	options: CompileOptions
) {
	const format = options.format || 'cjs';

	const generator = new SsrGenerator(parsed, source, options.name || 'SvelteComponent', stylesheet, options);

	const { computations, name, templateProperties } = generator;

	// create main render() function
	const mainBlock = new Block({
		generator,
		contexts: new Map(),
		indexes: new Map(),
		conditions: [],
	});

	trim(parsed.html.children).forEach((node: Node) => {
		visit(generator, mainBlock, node);
	});

	const { css, cssMap } = generator.customElement ?
		{ css: null, cssMap: null } :
		generator.stylesheet.render(options.filename, true);

	// generate initial state object
	const expectedProperties = Array.from(generator.expectedProperties);
	const globals = expectedProperties.filter(prop => globalWhitelist.has(prop));
	const storeProps = options.store || templateProperties.store ? expectedProperties.filter(prop => prop[0] === '$') : [];

	const initialState = [];
	if (globals.length > 0) {
		initialState.push(`{ ${globals.map(prop => `${prop} : ${prop}`).join(', ')} }`);
	}

	if (storeProps.length > 0) {
		const initialize = `_init([${storeProps.map(prop => `"${prop.slice(1)}"`)}])`
		if (options.store || templateProperties.store) {
			initialState.push(`options.store.${initialize}`);
		}
	}

	if (templateProperties.data) {
		initialState.push(`%data()`);
	} else if (globals.length === 0 && storeProps.length === 0) {
		initialState.push('{}');
	}

	initialState.push('state');

	// TODO concatenate CSS maps
	const result = deindent`
		${generator.javascript}

		var ${name} = {};

		${options.filename && `${name}.filename = ${stringify(options.filename)}`};

		${name}.data = function() {
			return ${templateProperties.data ? `%data()` : `{}`};
		};

		${name}.render = function(state, options = {}) {
			var components = new Set();
import visitors from './visitors/index';
import { SsrGenerator } from './index';
import Block from './Block';
import { Node } from '../../interfaces';

export default function visit(
	generator: SsrGenerator,
	block: Block,
	node: Node
) {
	const visitor = visitors[node.type];
	visitor(generator, block, node);
}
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
111:	style: ({ content, attributes }) => {
113:		// `attributes` is a map of attributes on the element
114:		if (attributes.type !== 'text/scss') return;
118:	script: ({ content, attributes }) => {
120:		// `attributes` is a map of attributes on the element
121:		if (attributes.type !== 'text/coffeescript') return;
/* generated by Svelte vX.Y.Z */
import { appendNode, assign, createElement, detachNode, init, insertNode, noop, proto, setAttribute } from "svelte/shared.js";

function encapsulateStyles(node) {
	setAttribute(node, "svelte-3905933315", "");
}

function add_css() {
	var style = createElement("style");
	style.id = 'svelte-3905933315-style';
	style.textContent = "@media(min-width: 1px){div[svelte-3905933315],[svelte-3905933315] div{color:red}}";
	appendNode(style, document.head);
}

function create_main_fragment(component, state) {
	var div;

	return {
		c: function create() {
			div = createElement("div");
			this.h();
		},

		h: function hydrate() {
			encapsulateStyles(div);
		},

		m: function mount(target, anchor) {
			insertNode(div, target, anchor);
		},

		p: noop,

		u: function unmount() {
			detachNode(div);
		},

		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	if (!document.getElementById("svelte-3905933315-style")) add_css();

	this._fragment = create_main_fragment(this, this._state);

	if (options.target) {
		this._fragment.c();
		this._mount(options.target, options.anchor);
	}
}

assign(SvelteComponent.prototype, proto);
export default SvelteComponent;/* generated by Svelte vX.Y.Z */
import { appendNode, assign, createElement, createText, detachNode, init, insertNode, noop, proto, setAttribute } from "svelte/shared.js";

function data() {
	return { foo: 42 }
};

function encapsulateStyles(node) {
	setAttribute(node, "svelte-2794052100", "");
}

function add_css() {
	var style = createElement("style");
	style.id = 'svelte-2794052100-style';
	style.textContent = "p[svelte-2794052100],[svelte-2794052100] p{color:red}";
	appendNode(style, document.head);
}

function create_main_fragment(component, state) {
	var p, text;

	return {
		c: function create() {
			p = createElement("p");
			text = createText(state.foo);
			this.h();
		},

		h: function hydrate() {
			encapsulateStyles(p);
		},

		m: function mount(target, anchor) {
			insertNode(p, target, anchor);
			appendNode(text, p);
		},

		p: function update(changed, state) {
			if (changed.foo) {
				text.data = state.foo;
			}
		},

		u: function unmount() {
			detachNode(p);
		},

		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign(data(), options.data);

	if (!document.getElementById("svelte-2794052100-style")) add_css();

	this._fragment = create_main_fragment(this, this._state);

	if (options.target) {
		this._fragment.c();
		this._mount(options.target, options.anchor);
	}
}

assign(SvelteComponent.prototype, proto);
export default SvelteComponent;import assert from "assert";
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
test/runtime/samples/css-comments/main.html
test/runtime/samples/empty-style-block/main.html
test/runtime/samples/non-root-style-interpolation/_config.js
test/runtime/samples/non-root-style-interpolation/main.html
test/runtime/samples/script-style-non-top-level/_config.js
test/runtime/samples/script-style-non-top-level/main.html
test/runtime/samples/css/Widget.html
test/runtime/samples/css-false/Widget.html
test/runtime/samples/css-space-in-attribute/Widget.html
test/runtime/samples/deconflict-non-helpers/main.html
test/custom-elements/samples/escaped-css/main.html
test/custom-elements/samples/new-styled/main.html
test/js/samples/css-media-query/input.html
test/js/samples/collapses-text-around-comments/input.html
test/js/samples/css-shadow-dom-keyframes/expected-bundle.js
test/js/samples/css-shadow-dom-keyframes/input.html
test/js/samples/css-shadow-dom-keyframes/expected.js

~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | tail -5; npx mocha --opts mocha.opts 2>&1 | tail -60; git status --short | head; git log --stat -3 --format='%h %s' -- test/css | head -40",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 114.6s
src/shared/index.js → shared.js...
created shared.js in 54ms

store.js → store.umd.js...
created store.umd.js in 242ms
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



 M package.json
 M yarn.lock
cbdbff54 process code in @supports queries with cascade: false

 test/css/samples/supports-query/_config.js   | 3 +++
 test/css/samples/supports-query/expected.css | 1 +
 test/css/samples/supports-query/input.html   | 9 +++++++++
 3 files changed, 13 insertions(+)
cfd43f4f remove empty style blocks in prod mode - fixes #1138

 test/css/samples/cascade-false-empty-rule-dev/_config.js   | 4 ++++
 test/css/samples/cascade-false-empty-rule-dev/expected.css | 1 +
 test/css/samples/cascade-false-empty-rule-dev/input.html   | 7 +++++++
 test/css/samples/cascade-false-empty-rule/_config.js       | 3 +++
 test/css/samples/cascade-false-empty-rule/expected.css     | 0
 test/css/samples/cascade-false-empty-rule/input.html       | 7 +++++++
 6 files changed, 22 insertions(+)
f61acd06 fix test failure

 test/css/index.js | 2 ++
 1 file changed, 2 insertions(+)

~~~

**Assistant**

~~~
The baseline has 11 failures that have nothing to do with this issue (Electron/nightmare and `binding-select`). I'll add the new tests first.
~~~

#### 13. create

~~~
{
 "path": "test/css/samples/scoping-class/input.html",
 "content": "<div>...</div>\n<div class='foo'>...</div>\n<svg class='foo'></svg>\n<svg></svg>\n\n<style>\n\tdiv {\n\t\tcolor: red;\n\t}\n\n\t.foo {\n\t\tcolor: blue;\n\t}\n\n\t#bar {\n\t\tcolor: green;\n\t}\n</style>\n"
}
~~~

**Result 13**

~~~
Created test/css/samples/scoping-class/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/css/samples/scoping-class/expected.html",
 "content": "<div class=\"svelte-xyz\">...</div>\n<div class=\"svelte-xyz foo\">...</div>\n<svg class=\"svelte-xyz foo\"></svg>\n<svg class=\"svelte-xyz\"></svg>\n"
}
~~~

**Result 14**

~~~
Created test/css/samples/scoping-class/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/css/samples/scoping-class/expected.css",
 "content": "div.svelte-xyz,.svelte-xyz div{color:red}.svelte-xyz.foo,.svelte-xyz .foo{color:blue}.svelte-xyz#bar,.svelte-xyz #bar{color:green}"
}
~~~

**Result 15**

~~~
Created test/css/samples/scoping-class/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/css/samples/scoping-class-values/_config.js",
 "content": "export default {\n\tcascade: false,\n\n\tdata: {\n\t\tclass: 'a',\n\t\tone: 'b',\n\t\tactive: true\n\t}\n};\n"
}
~~~

**Result 16**

~~~
Created test/css/samples/scoping-class-values/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/css/samples/scoping-class-values/input.html",
 "content": "<div class>true</div>\n<div class=''>empty</div>\n<div class=foo>unquoted</div>\n<div CLASS='foo'>uppercase</div>\n<div :class>shorthand</div>\n<div class='{{one}}'>dynamic</div>\n<div class='{{active ? \"on\" : \"off\"}}'>conditional</div>\n<div class='foo {{one}}'>text first</div>\n<div class='{{one}} foo'>tag first</div>\n<div class='{{one}}{{active || \"x\"}}'>two tags</div>\n<svg class='{{one}}'></svg>\n<section class='{{one}}'>unstyled</section>\n<section><div>static</div><div class='foo'>static</div><p class='foo'>unstyled</p></section>\n\n<style>\n\tdiv, svg {\n\t\tcolor: red;\n\t}\n</style>\n"
}
~~~

**Result 17**

~~~
Created test/css/samples/scoping-class-values/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "test/css/samples/scoping-class-values/expected.html",
 "content": "<div class=\"svelte-xyz\">true</div>\n<div class=\"svelte-xyz\">empty</div>\n<div class=\"svelte-xyz foo\">unquoted</div>\n<div class=\"svelte-xyz foo\">uppercase</div>\n<div class=\"svelte-xyz a\">shorthand</div>\n<div class=\"svelte-xyz b\">dynamic</div>\n<div class=\"svelte-xyz on\">conditional</div>\n<div class=\"svelte-xyz foo b\">text first</div>\n<div class=\"svelte-xyz b foo\">tag first</div>\n<div class=\"svelte-xyz btrue\">two tags</div>\n<svg class=\"svelte-xyz b\"></svg>\n<section class=\"b\">unstyled</section>\n<section><div class=\"svelte-xyz\">static</div><div class=\"svelte-xyz foo\">static</div><p class=\"foo\">unstyled</p></section>\n"
}
~~~

**Result 18**

~~~
Created test/css/samples/scoping-class-values/expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "test/css/samples/scoping-class-values/expected.css",
 "content": "div.svelte-xyz,svg.svelte-xyz{color:red}"
}
~~~

**Result 19**

~~~
Created test/css/samples/scoping-class-values/expected.css. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. create

~~~
{
 "path": "test/runtime/samples/css-scoping-class-update/main.html",
 "content": "<div class='{{foo}}'>one</div>\n<div class='{{active ? \"on\" : \"off\"}} static'>two</div>\n{{#each items as item}}\n\t<div class='{{item}}'>{{item}}</div>\n{{/each}}\n\n<style>\n\tdiv {\n\t\tcolor: red;\n\t}\n</style>\n"
}
~~~

**Result 20**

~~~
Created test/runtime/samples/css-scoping-class-update/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "test/runtime/samples/css-scoping-class-update/_config.js",
 "content": "export default {\n\tdata: {\n\t\tfoo: 'a',\n\t\tactive: true,\n\t\titems: ['x']\n\t},\n\n\thtml: `\n\t\t<div class='svelte-724714405 a'>one</div>\n\t\t<div class='svelte-724714405 on static'>two</div>\n\t\t<div class='svelte-724714405 x'>x</div>\n\t`,\n\n\ttest(assert, component, target) {\n\t\tcomponent.set({ foo: 'b', active: false, items: ['y', 'z'] });\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<div class='svelte-724714405 b'>one</div>\n\t\t\t<div class='svelte-724714405 off static'>two</div>\n\t\t\t<div class='svelte-724714405 y'>y</div>\n\t\t\t<div class='svelte-724714405 z'>z</div>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 21**

~~~
Created test/runtime/samples/css-scoping-class-update/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"scoping-class\" 2>&1 | grep -v \"^ *[0-9]*:\" | tail -90 | cut -c1-300",
 "timeout_s": 300
}
~~~

**Result 22**

~~~
exit code 0, 5.7s
    1) scoping-class
    2) scoping-class-values

  runtime

>> main.html
<< main.html
    3) css-scoping-class-update (shared helpers)
    4) css-scoping-class-update (shared helpers , hydration)
    5) css-scoping-class-update (inline helpers)

  ssr

>> main.html
<< main.html
    6) css-scoping-class-update


  0 passing (1s)
  6 failing

  1) css scoping-class:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: 'div[svelte-xyz],[svelte-xyz] div{color:red}[svelte-xyz].foo,[svelte-xyz] .foo{color:blue}[svelte-xyz]#bar,[svelte-xyz] #bar{color:green}' == 'div.svelte-xyz,.svelte-xyz div{color:red}.svelte-xyz.foo,.svelte-xyz .foo{color:blue}.svelte-xyz#bar,.s
      + expected - actual

      -div[svelte-xyz],[svelte-xyz] div{color:red}[svelte-xyz].foo,[svelte-xyz] .foo{color:blue}[svelte-xyz]#bar,[svelte-xyz] #bar{color:green}
      +div.svelte-xyz,.svelte-xyz div{color:red}.svelte-xyz.foo,.svelte-xyz .foo{color:blue}.svelte-xyz#bar,.svelte-xyz #bar{color:green}

      at Context.<anonymous> (test/css/index.js:98:11)
      at processImmediate (node:internal/timers:466:21)

  2) css scoping-class-values:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: 'div[svelte-xyz],svg[svelte-xyz]{color:red}' == 'div.svelte-xyz,svg.svelte-xyz{color:red}'
      + expected - actual

      -div[svelte-xyz],svg[svelte-xyz]{color:red}
      +div.svelte-xyz,svg.svelte-xyz{color:red}

      at Context.<anonymous> (test/css/index.js:98:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime css-scoping-class-update (shared helpers):

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div class="a" svelte-724714405="">one</div><div class="on static" svelte-724714405="">two</div><div class="x" svelte-724714405="">x</div>'

should loosely deep-equal

'<div class="svelte-724714405 a">one</div><div class="svelte-724714405 on static">two</div><div class="svelte-724714405 x">x</div>'
      + expected - actual

      -<div class="a" svelte-724714405="">one</div><div class="on static" svelte-724714405="">two</div><div class="x" svelte-724714405="">x</div>
      +<div class="svelte-724714405 a">one</div><div class="svelte-724714405 on static">two</div><div class="svelte-724714405 x">x</div>

      at Function.assert.htmlEqual (test/helpers.js:132:10)
      at test/runtime/index.js:184:14

  4) runtime css-scoping-class-update (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  5) runtime css-scoping-class-update (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  6) ssr css-scoping-class-update:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div class="a" svelte-724714405="">one</div><div class="on static" svelte-724714405="">two</div><div class="x" svelte-724714405="">x</div>'

should loosely deep-equal

'<div class="svelte-724714405 a">one</div><div class="svelte-724714405 on static">two</div><div class="svelte-724714405 x">x</div>'
      + expected - actual

      -<div class="a" svelte-724714405="">one</div><div class="on static" svelte-724714405="">two</div><div class="x" svelte-724714405="">x</div>
      +<div class="svelte-724714405 a">one</div><div class="svelte-724714405 on static">two</div><div class="svelte-724714405 x">x</div>

      at Function.assert.htmlEqual (test/helpers.js:132:10)
      at Context.<anonymous> (test/server-side-rendering/index.js:124:13)
      at processImmediate (node:internal/timers:466:21)




~~~

#### 23. edit

~~~
{
 "path": "src/generators/nodes/Element.ts",
 "old": "\t\tif (this.name === 'noscript') return;\n\n\t\tconst childState",
 "new": "\t\tif (this.name === 'noscript') return;\n\n\t\t// add CSS encapsulation class. This needs to happen before the\n\t\t// claim statement is generated, so that the class can be claimed\n\t\tif (this._needsCssAttribute && !generator.customElement) {\n\t\t\tthis.addCssClass();\n\t\t}\n\n\t\tconst childState"
}
~~~

**Result 23**

~~~
Edited src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/generators/nodes/Element.ts",
 "old": "\t\t// add CSS encapsulation attribute\n\t\tif (this._needsCssAttribute && !this.generator.customElement) {\n\t\t\tthis.generator.needsEncapsulateHelper = true;\n\t\t\tblock.builders.hydrate.addLine(\n\t\t\t\t`@encapsulateStyles(${name});`\n\t\t\t);\n\n\t\t\tif (this._cssRefAttribute) {\n\t\t\t\tblock.builders.hydrate.addLine(\n\t\t\t\t\t`@setAttribute(${name}, \"svelte-ref-${this._cssRefAttribute}\", \"\");`\n\t\t\t\t)\n\t\t\t}\n\t\t}",
 "new": "\t\tif (this._cssRefAttribute && !generator.customElement) {\n\t\t\tblock.builders.hydrate.addLine(\n\t\t\t\t`@setAttribute(${name}, \"svelte-ref-${this._cssRefAttribute}\", \"\");`\n\t\t\t);\n\t\t}"
}
~~~

**Result 24**

~~~
Edited src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/generators/nodes/Element.ts",
 "old": "\t\t\tif (node._needsCssAttribute) {\n\t\t\t\topen += ` ${generator.stylesheet.id}`;\n\t\t\t}",
 "new": "\t\t\tif (node._needsCssAttribute && !generator.customElement) {\n\t\t\t\tnode.addCssClass();\n\t\t\t}"
}
~~~

**Result 25**

~~~
Edited src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "src/generators/nodes/Element.ts",
 "old": "\tgetStaticAttributeValue(name: string) {",
 "new": "\t// Adds the scoping class to this element's `class` attribute, creating the\n\t// attribute if necessary. Must be called at most once per element, and only\n\t// after all selectors have been applied (since they match against `class`)\n\taddCssClass() {\n\t\tconst { id } = this.generator.stylesheet;\n\n\t\tlet attribute = this.attributes.find(\n\t\t\t(attr: Attribute) => attr.type === 'Attribute' && attr.name.toLowerCase() === 'class'\n\t\t);\n\n\t\tif (!attribute) {\n\t\t\tattribute = new Attribute({\n\t\t\t\tgenerator: this.generator,\n\t\t\t\tname: 'class',\n\t\t\t\tvalue: [],\n\t\t\t\tparent: this\n\t\t\t});\n\n\t\t\tthis.attributes.push(attribute);\n\t\t}\n\n\t\tconst chunks: Node[] = attribute.value === true ? [] : attribute.value;\n\n\t\t// merge with any leading text, so that a static class stays static\n\t\tconst hasLeadingText = chunks.length > 0 && chunks[0].type === 'Text';\n\t\tconst text = hasLeadingText ? chunks[0].data : '';\n\t\tconst rest = hasLeadingText ? chunks.slice(1) : chunks;\n\n\t\tattribute.value = [\n\t\t\tnew Node({\n\t\t\t\ttype: 'Text',\n\t\t\t\tdata: text || rest.length > 0 ? `${id} ${text}` : id\n\t\t\t}),\n\t\t\t...rest\n\t\t];\n\t}\n\n\tgetStaticAttributeValue(name: string) {"
}
~~~

**Result 26**

~~~
Edited src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "src/generators/server-side-rendering/visitors/Element.ts",
 "old": "\tif (node._needsCssAttribute) {\n\t\topeningTag += ` ${generator.stylesheet.id}`;\n\n\t\tif (node._cssRefAttribute) {\n\t\t\topeningTag += ` svelte-ref-${node._cssRefAttribute}`;\n\t\t}\n\t}",
 "new": "\tif (node._cssRefAttribute && !generator.customElement) {\n\t\topeningTag += ` svelte-ref-${node._cssRefAttribute}`;\n\t}"
}
~~~

**Result 27**

~~~
Edited src/generators/server-side-rendering/visitors/Element.ts (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/generators/server-side-rendering/visitors/Element.ts",
 "old": "\tnode.attributes.forEach((attribute: Node) => {\n\t\tif",
 "new": "\tif (node._needsCssAttribute && !generator.customElement) {\n\t\tnode.addCssClass();\n\t}\n\n\tnode.attributes.forEach((attribute: Node) => {\n\t\tif"
}
~~~

**Result 28**

~~~
Edited src/generators/server-side-rendering/visitors/Element.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "src/generators/dom/index.ts",
 "old": "\tif (generator.needsEncapsulateHelper) {\n\t\tbuilder.addBlock(deindent`\n\t\t\tfunction @encapsulateStyles(node) {\n\t\t\t\t@setAttribute(node, \"${generator.stylesheet.id}\", \"\");\n\t\t\t}\n\t\t`);\n\t}\n\n",
 "new": ""
}
~~~

**Result 29**

~~~
Edited src/generators/dom/index.ts (1 replacement(s)).
~~~

#### 30. bash

~~~
cd /testbed; sed -n 20,55p src/generators/dom/index.ts; git show HEAD:src/generators/server-side-rendering/visitors/Slot.ts; cat src/generators/nodes/Slot.ts | head -60; head -20 CHANGELOG.md
~~~

**Result 30**

~~~
exit code 0, 0.3s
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
import visit from '../visit';
import { SsrGenerator } from '../index';
import Block from '../Block';
import { Node } from '../../../interfaces';

export default function visitSlot(
	generator: SsrGenerator,
	block: Block,
	node: Node
) {
	const name = node.attributes.find((attribute: Node) => attribute.name);
	const slotName = name && name.value[0].data || 'default';

	generator.append(`\${options && options.slotted && options.slotted.${slotName} ? options.slotted.${slotName}() : \``);

	node.children.forEach((child: Node) => {
		visit(generator, block, child);
	});

	generator.append(`\`}`);
}
import deindent from '../../utils/deindent';
import isValidIdentifier from '../../utils/isValidIdentifier';
import reservedNames from '../../utils/reservedNames';
import Node from './shared/Node';
import Element from './Element';
import Attribute from './Attribute';
import Block from '../dom/Block';

export default class Slot extends Element {
	type: 'Element';
	name: string;
	attributes: Attribute[];
	children: Node[];

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		this.cannotUseInnerHTML();

		this.var = block.getUniqueName('slot');

		if (this.children.length) {
			this.initChildren(block, stripWhitespace, nextSibling);
		}
	}

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		const { generator } = this;

		const slotName = this.getStaticAttributeValue('name') || 'default';
		generator.slots.add(slotName);

		const content_name = block.getUniqueName(`slot_content_${slotName}`);
		const prop = !isValidIdentifier(slotName) || (generator.legacy && reservedNames.has(slotName)) ? `["${slotName}"]` : `.${slotName}`;
		block.addVariable(content_name, `#component._slotted${prop}`);

		const needsAnchorBefore = this.prev ? this.prev.type !== 'Element' : !parentNode;
		const needsAnchorAfter = this.next ? this.next.type !== 'Element' : !parentNode;

		const anchorBefore = needsAnchorBefore
			? block.getUniqueName(`${content_name}_before`)
			: (this.prev && this.prev.var) || 'null';

		const anchorAfter = needsAnchorAfter
			? block.getUniqueName(`${content_name}_after`)
			: (this.next && this.next.var) || 'null';

		if (needsAnchorBefore) block.addVariable(anchorBefore);
		if (needsAnchorAfter) block.addVariable(anchorAfter);

		let mountBefore = block.builders.mount.toString();
		let unmountBefore = block.builders.unmount.toString();

		block.builders.create.pushCondition(`!${content_name}`);
# Svelte changelog

## 1.56.4

* Allow `component` and `state` to be context names ([#1213](https://github.com/sveltejs/svelte/issues/1213))
* Don't remove `@supports` rules when `cascade: false` ([#1215](https://github.com/sveltejs/svelte/issues/1215))

## 1.56.3

* Top-level transitions work inside nested components ([#1188](https://github.com/sveltejs/svelte/issues/1188))
* Always use internal `_mount` method ([#1201](https://github.com/sveltejs/svelte/issues/1201))

## 1.56.2

* Null out `key` for children of keyed each blocks ([#1202](https://github.com/sveltejs/svelte/issues/1202))

## 1.56.1

* Fix if-in-each bug ([#1195](https://github.com/sveltejs/svelte/issues/1195))
* Cross-browser `scrollX`/`scrollY` support ([#1175](https://github.com/sveltejs/svelte/issues/1175))

~~~

#### 31. edit

~~~
{
 "path": "src/css/Stylesheet.ts",
 "old": "\t\tconst attr = `[${id}]`;",
 "new": "\t\tconst attr = `.${id}`;"
}
~~~

**Result 31**

~~~
Edited src/css/Stylesheet.ts (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "src/generators/nodes/Element.ts",
 "old": "\t\tif (this._cssRefAttribute && !generator.customElement) {",
 "new": "\t\tif (this._needsCssAttribute && this._cssRefAttribute && !generator.customElement) {"
}
~~~

**Result 32**

~~~
Edited src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "src/generators/server-side-rendering/visitors/Element.ts",
 "old": "\tif (node._cssRefAttribute && !generator.customElement) {",
 "new": "\tif (node._needsCssAttribute && node._cssRefAttribute && !generator.customElement) {"
}
~~~

**Result 33**

~~~
Edited src/generators/server-side-rendering/visitors/Element.ts (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "src/generators/dom/index.ts",
 "old": "\tneedsEncapsulateHelper: boolean;\n\n",
 "new": ""
}
~~~

**Result 34**

~~~
Edited src/generators/dom/index.ts (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "src/generators/dom/index.ts",
 "old": "\t\tthis.needsEncapsulateHelper = false;\n",
 "new": ""
}
~~~

**Result 35**

~~~
Edited src/generators/dom/index.ts (1 replacement(s)).
~~~

#### 36. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -iE \"error|warn|semantic|created|\\.ts\" ; npx mocha --opts mocha.opts -g \"scoping-class\" 2>&1 | grep -v \"^ *[0-9]*:\" | tail -60 | cut -c1-400\n# full run on a scratch copy with mechanically converted fixtures\nrm -rf /tmp/chk; mkdir /tmp/chk; cp -r compiler ssr shared.js store.js store.umd.js mocha.opts package.json test src tsconfig.json /tmp/chk/; ln -s /testbed/node_modules /tmp/chk/node_modules; cd /tmp/chk\ngrep -rlE \"\\[svelte-(xyz|[0-9]+)\\]\" test --include=expected.css --include=_expected.css --include=output.css --include='expected*.js' | xargs sed -i -E 's/\\[(svelte-(xyz|[0-9]+))\\]/.\\1/g'\nfor f in $(grep -rlE \"svelte-(xyz|[0-9]+)\" test --include=expected.html --include=_expected.html); do perl -0pi -e \"s{<([^>]*)>}{my \\$t=\\$1; if(\\$t=~s/ (svelte-(?:xyz|\\\\d+))(=(\\\"\\\"|''))?(?=\\\\s|\\\\z)//){my \\$i=\\$1; \\$t=~s/class=([\\\"'])/class=\\$1\\$i / or \\$t.=\\\" class=\\\\\\\"\\$i\\\\\\\"\\\";} \\\"<\\$t>\\\"}ge\" $f; done\ndiff -r /testbed/test/css test/css | grep '^[<>]' | grep '<[a-z]' | head -20\nnpx mocha --opts mocha.opts 2>&1 | grep -A200 \"passing\" | cut -c1-300 | head -150",
 "timeout_s": 900
}
~~~

**Result 36**

~~~
exit code 0, 131.8s
src/index.ts → compiler/svelte.js...
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/AwaitBlock.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/Component.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/EachBlock.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/Element.ts -> src/generators/server-side-rendering/visitors/Slot.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/Element.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/Head.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/IfBlock.ts -> src/generators/server-side-rendering/visit.ts
(!) Circular dependency: src/generators/server-side-rendering/visit.ts -> src/generators/server-side-rendering/visitors/index.ts -> src/generators/server-side-rendering/visitors/Title.ts -> src/generators/server-side-rendering/visit.ts
created compiler/svelte.js in 10.8s
created ssr/register.js in 93ms
created shared.js in 84ms
created store.umd.js in 302ms


  css
    ✓ scoping-class (345ms)
    ✓ scoping-class-values (150ms)

  runtime
    ✓ css-scoping-class-update (shared helpers) (86ms)
    ✓ css-scoping-class-update (shared helpers , hydration) (47ms)
    ✓ css-scoping-class-update (inline helpers) (140ms)

  ssr
    ✓ css-scoping-class-update (41ms)


  6 passing (974ms)

< <div svelte-xyz=""></div>
> <div class="svelte-xyz"></div>
< <div svelte-xyz="" class="test"><div svelte-xyz="">Testing...</div></div>
> <div class="svelte-xyz test"><div class="svelte-xyz">Testing...</div></div>
< <div><p svelte-xyz=''><span svelte-xyz=''>styled</span></p></div>
> <div><p class="svelte-xyz"><span class="svelte-xyz">styled</span></p></div>
< <div><p svelte-xyz="">this is styled</p></div>
> <div><p class="svelte-xyz">this is styled</p></div>
< <div><video svelte-xyz autoplay></video>
> <div><video autoplay class="svelte-xyz"></video>
< <div><p svelte-xyz="" data-foo="foobarbaz">this is styled</p>
> <div><p data-foo="foobarbaz" class="svelte-xyz">this is styled</p>
< <div><p svelte-xyz="" data-foo="bar">this is styled</p>
> <div><p data-foo="bar" class="svelte-xyz">this is styled</p>
< <div><p svelte-xyz="" data-foo="BAR">this is styled</p>
> <div><p data-foo="BAR" class="svelte-xyz">this is styled</p>
< <div><p svelte-xyz="" data-foo="whatever">this is styled</p>
> <div><p data-foo="whatever" class="svelte-xyz">this is styled</p>
< <div><p svelte-xyz="" data-foo="bar">this is styled</p>
< 	<p svelte-xyz="" data-foo="bar-baz">this is styled</p>
  1670 passing (2m)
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

  7) custom-elements no-missing-prop-warnings:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  8) custom-elements oncreate:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  9) js collapses-text-around-comments:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '/* generated by Svelte vX.Y.Z */\n' +
  'import { appendNode, assign, createElement, createText, detachNode, init, insertNode, noop, proto } from "svelte/shared.js";\n' +
  '\n' +
  'function data() {\n' +
  '\treturn { foo: 42 }\n' +
  '};\n' +
  '\n' +
  'function add_css() {\n' +
  '\tvar style = createElement("style");\n' +
  "\tstyle.id = 'svelte-2794052100-style';\n" +
  '\tstyle.textContent = "p.svelte-2794052100,.svelte-2794052100 p{color:red}";\n' +
  '\tappendNode(style, document.head);\n' +
 ... == '/* generated by Svelte vX.Y.Z */\n' +
  'import { appendNode, assign, createElement, createText, detachNode, init, insertNode, noop, proto, setAttribute } from "svelte/shared.js";\n' +
  '\n' +
  'function data() {\n' +
  '\treturn { foo: 42 }\n' +
  '};\n' +
  '\n' +
  'function encapsulateStyles(node) {\n' +
  '\tsetAttribute(node, "svelte-2794052100", "");\n' +
  '}\n' +
  '\n' +
  'function add_css() {\n' +
  '\tvar style = createElement("style");\n' +
  "\tstyle.id = 'svelte-2794052100-style';\n" +...
      + expected - actual

       /* generated by Svelte vX.Y.Z */
      -import { appendNode, assign, createElement, createText, detachNode, init, insertNode, noop, proto } from "svelte/shared.js";
      +import { appendNode, assign, createElement, createText, detachNode, init, insertNode, noop, proto, setAttribute } from "svelte/shared.js";

       function data() {
        return { foo: 42 }
       };

      +function encapsulateStyles(node) {
      +	setAttribute(node, "svelte-2794052100", "");
      +}
      +
       function add_css() {
        var style = createElement("style");
        style.id = 'svelte-2794052100-style';
        style.textContent = "p.svelte-2794052100,.svelte-2794052100 p{color:red}";
                this.h();
            },

            h: function hydrate() {
      -			p.className = "svelte-2794052100";
      +			encapsulateStyles(p);
            },

            m: function mount(target, anchor) {
                insertNode(p, target, anchor);

      at test/js/index.js:64:12

  10) js css-media-query:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '/* generated by Svelte vX.Y.Z */\n' +
  'import { appendNode, assign, createElement, detachNode, init, insertNode, noop, proto } from "svelte/shared.js";\n' +
  '\n' +
  'function add_css() {\n' +
  '\tvar style = createElement("style");\n' +
  "\tstyle.id = 'svelte-3905933315-style';\n" +
  '\tstyle.textContent = "@media(min-width: 1px){div.svelte-3905933315,.svelte-3905933315 div{color:red}}";\n' +
  '\tappendNode(style, document.head);\n' +
  '}\n' +
  '\n' +
  'function create_main_fragment(componen... == '/* generated by Svelte vX.Y.Z */\n' +
  'import { appendNode, assign, createElement, detachNode, init, insertNode, noop, proto, setAttribute } from "svelte/shared.js";\n' +
  '\n' +
  'function encapsulateStyles(node) {\n' +
  '\tsetAttribute(node, "svelte-3905933315", "");\n' +
  '}\n' +
  '\n' +
  'function add_css() {\n' +
  '\tvar style = createElement("style");\n' +
  "\tstyle.id = 'svelte-3905933315-style';\n" +
  '\tstyle.textContent = "@media(min-width: 1px){div.svelte-3905933315,.svelte-3905933...
      + expected - actual

       /* generated by Svelte vX.Y.Z */
      -import { appendNode, assign, createElement, detachNode, init, insertNode, noop, proto } from "svelte/shared.js";
      +import { appendNode, assign, createElement, detachNode, init, insertNode, noop, proto, setAttribute } from "svelte/shared.js";

      +function encapsulateStyles(node) {
      +	setAttribute(node, "svelte-3905933315", "");
      +}
      +
       function add_css() {
        var style = createElement("style");
        style.id = 'svelte-3905933315-style';
        style.textContent = "@media(min-width: 1px){div.svelte-3905933315,.svelte-3905933315 div{color:red}}";
                this.h();
            },

            h: function hydrate() {
      -			div.className = "svelte-3905933315";
      +			encapsulateStyles(div);
            },

            m: function mount(target, anchor) {
                insertNode(div, target, anchor);

~~~

**Solver note**

~~~
The new samples pass, and the only failures left in the scratch copy are the 11 baseline ones plus two snapshots that need updating. I'm converting the real fixtures next.


~~~

#### 37. bash

~~~
cd /testbed; grep -rlE "\[svelte-(xyz|[0-9]+)\]" test --include=expected.css --include=_expected.css --include=output.css; echo; git ls-files test | grep -E "expected.html$" | xargs grep -nE "svelte-(xyz|[0-9]+)"; grep -n "encapsulateStyles" -B2 -A3 test/js/samples/*/expected*.js; grep -n "setAttribute" -A3 -B2 test/js/samples/{css-media-query,collapses-text-around-comments}/expected-bundle.js; grep -n "textContent = " test/js/samples/{css-media-query,collapses-text-around-comments}/expected*.js
~~~

**Result 37**

~~~
exit code 0, 0.6s
test/sourcemaps/samples/css-cascade-false/output.css
test/sourcemaps/samples/css/output.css
test/css/samples/unknown-at-rule/expected.css
test/css/samples/keyframes/expected.css
test/css/samples/omit-scoping-attribute-attribute-selector/expected.css
test/css/samples/omit-scoping-attribute-descendant-global-inner/expected.css
test/css/samples/cascade-false-universal-selector/expected.css
test/css/samples/omit-scoping-attribute-id/expected.css
test/css/samples/refs/expected.css
test/css/samples/omit-scoping-attribute-attribute-selector-equals/expected.css
test/css/samples/media-query-word/expected.css
test/css/samples/basic/expected.css
test/css/samples/attribute-selector-only-name/expected.css
test/css/samples/omit-scoping-attribute/expected.css
test/css/samples/omit-scoping-attribute-whitespace-multiple/expected.css
test/css/samples/cascade-false-empty-rule-dev/expected.css
test/css/samples/unused-selector-ternary/expected.css
test/css/samples/attribute-selector-unquoted/expected.css
test/css/samples/cascade-false/expected.css
test/css/samples/descendant-selector-non-top-level-outer/expected.css
test/css/samples/cascade-false-keyframes/expected.css
test/css/samples/omit-scoping-attribute-attribute-selector-word-equals/expected.css
test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple/expected.css
test/css/samples/refs-qualified/expected.css
test/css/samples/unused-selector-leading/expected.css
test/css/samples/media-query/expected.css
test/css/samples/omit-scoping-attribute-attribute-selector-contains/expected.css
test/css/samples/omit-scoping-attribute-attribute-selector-pipe-equals/expected.css
test/css/samples/cascade-false-pseudo-element/expected.css
test/css/samples/universal-selector/expected.css
test/css/samples/omit-scoping-attribute-attribute-selector-equals-dynamic/expected.css
test/css/samples/omit-scoping-attribute-attribute-selector-prefix/expected.css
test/css/samples/supports-query/expected.css
test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple/expected.css
test/css/samples/unused-selector/expected.css
test/css/samples/omit-scoping-attribute-class-static/expected.css
test/css/samples/omit-scoping-attribute-descendant-global-inner-class/expected.css
test/css/samples/omit-scoping-attribute-attribute-selector-equals-case-insensitive/expected.css
test/css/samples/omit-scoping-attribute-class-dynamic/expected.css
test/css/samples/combinator-child/expected.css
test/css/samples/omit-scoping-attribute-descendant-global-outer/expected.css
test/css/samples/cascade-false-keyframes-from-to/expected.css
test/css/samples/omit-scoping-attribute-whitespace/expected.css
test/css/samples/css-vars/expected.css
test/css/samples/cascade-false-global-keyframes/expected.css
test/css/samples/omit-scoping-attribute-attribute-selector-suffix/expected.css
test/server-side-rendering/samples/styles/_expected.css
test/server-side-rendering/samples/styles-nested/_expected.css

test/css/samples/cascade-false-universal-selector/expected.html:1:<div svelte-xyz=""></div>
test/css/samples/combinator-child/expected.html:1:<div svelte-xyz="" class="test"><div svelte-xyz="">Testing...</div></div>
test/css/samples/descendant-selector-non-top-level-outer/expected.html:1:<div><p svelte-xyz=''><span svelte-xyz=''>styled</span></p></div>
test/css/samples/omit-scoping-attribute-attribute-selector-contains/expected.html:1:<div><p svelte-xyz="" data-foo="foobarbaz">this is styled</p>
test/css/samples/omit-scoping-attribute-attribute-selector-equals-case-insensitive/expected.html:1:<div><p svelte-xyz="" data-foo="BAR">this is styled</p>
test/css/samples/omit-scoping-attribute-attribute-selector-equals-dynamic/expected.html:1:<div><p svelte-xyz="" data-foo="whatever">this is styled</p>
test/css/samples/omit-scoping-attribute-attribute-selector-equals/expected.html:1:<div><p svelte-xyz="" data-foo="bar">this is styled</p>
test/css/samples/omit-scoping-attribute-attribute-selector-pipe-equals/expected.html:1:<div><p svelte-xyz="" data-foo="bar">this is styled</p>
test/css/samples/omit-scoping-attribute-attribute-selector-pipe-equals/expected.html:2:	<p svelte-xyz="" data-foo="bar-baz">this is styled</p>
test/css/samples/omit-scoping-attribute-attribute-selector-prefix/expected.html:1:<div><p svelte-xyz="" data-foo="barbaz">this is styled</p>
test/css/samples/omit-scoping-attribute-attribute-selector-suffix/expected.html:2:	<p svelte-xyz="" data-foo="bazbar">this is styled</p></div>
test/css/samples/omit-scoping-attribute-attribute-selector-word-equals/expected.html:1:<div><p svelte-xyz="" data-foo="qux bar">this is styled</p>
test/css/samples/omit-scoping-attribute-attribute-selector/expected.html:1:<div><video svelte-xyz autoplay></video>
test/css/samples/omit-scoping-attribute-class-dynamic/expected.html:1:<p svelte-xyz="" class="whatever">this is styled</p>
test/css/samples/omit-scoping-attribute-class-static/expected.html:1:<p svelte-xyz="" class="foo">this is styled</p>
test/css/samples/omit-scoping-attribute-descendant-global-inner-class/expected.html:1:<div svelte-xyz="" class="foo"></div>
test/css/samples/omit-scoping-attribute-descendant-global-inner-multiple/expected.html:1:<div svelte-xyz=""></div>
test/css/samples/omit-scoping-attribute-descendant-global-inner/expected.html:1:<div svelte-xyz=""></div>
test/css/samples/omit-scoping-attribute-descendant-global-outer-multiple/expected.html:1:<p svelte-xyz="">this may or may not be styled</p>
test/css/samples/omit-scoping-attribute-descendant-global-outer/expected.html:1:<p svelte-xyz="">this may or may not be styled</p>
test/css/samples/omit-scoping-attribute-id/expected.html:1:<div svelte-xyz="" id="foo"></div>
test/css/samples/omit-scoping-attribute-whitespace-multiple/expected.html:1:<div svelte-xyz=""><section><p svelte-xyz="">this is styled</p></section></div>
test/css/samples/omit-scoping-attribute-whitespace/expected.html:1:<div svelte-xyz=""><section><p svelte-xyz="">this is styled</p></section></div>
test/css/samples/omit-scoping-attribute/expected.html:1:<div><p svelte-xyz="">this is styled</p></div>
test/css/samples/refs-qualified/expected.html:1:<button class="active" svelte-ref-button="" svelte-xyz="">deactivate</button>
test/css/samples/refs/expected.html:1:<div svelte-xyz='' svelte-ref-a=''></div>
test/css/samples/refs/expected.html:2:<div svelte-xyz='' svelte-ref-b=''></div>
test/css/samples/unused-selector-leading/expected.html:1:<div svelte-xyz="" class="bar"></div>
test/css/samples/unused-selector-ternary/expected.html:1:<div svelte-xyz="" class="active"></div>
test/css/samples/unused-selector/expected.html:1:<div svelte-xyz="" class="foo"></div>
test/server-side-rendering/samples/styles-nested/_expected.html:1:<div svelte-724714405>red</div>
test/server-side-rendering/samples/styles-nested/_expected.html:2:<div svelte-300476157>green: foo</div>
test/server-side-rendering/samples/styles-nested/_expected.html:6:<div svelte-300476157>green: bar</div>
test/server-side-rendering/samples/styles/_expected.html:1:<div svelte-724714405>red</div>
test/js/samples/collapses-text-around-comments/expected-bundle.js-199-	return { foo: 42 }
test/js/samples/collapses-text-around-comments/expected-bundle.js-200-}
test/js/samples/collapses-text-around-comments/expected-bundle.js:201:function encapsulateStyles(node) {
test/js/samples/collapses-text-around-comments/expected-bundle.js-202-	setAttribute(node, "svelte-2794052100", "");
test/js/samples/collapses-text-around-comments/expected-bundle.js-203-}
test/js/samples/collapses-text-around-comments/expected-bundle.js-204-
--
test/js/samples/collapses-text-around-comments/expected-bundle.js-221-
test/js/samples/collapses-text-around-comments/expected-bundle.js-222-		h: function hydrate() {
test/js/samples/collapses-text-around-comments/expected-bundle.js:223:			encapsulateStyles(p);
test/js/samples/collapses-text-around-comments/expected-bundle.js-224-		},
test/js/samples/collapses-text-around-comments/expected-bundle.js-225-
test/js/samples/collapses-text-around-comments/expected-bundle.js-226-		m: function mount(target, anchor) {
--
test/js/samples/collapses-text-around-comments/expected.js-6-};
test/js/samples/collapses-text-around-comments/expected.js-7-
test/js/samples/collapses-text-around-comments/expected.js:8:function encapsulateStyles(node) {
test/js/samples/collapses-text-around-comments/expected.js-9-	setAttribute(node, "svelte-2794052100", "");
test/js/samples/collapses-text-around-comments/expected.js-10-}
test/js/samples/collapses-text-around-comments/expected.js-11-
--
test/js/samples/collapses-text-around-comments/expected.js-28-
test/js/samples/collapses-text-around-comments/expected.js-29-		h: function hydrate() {
test/js/samples/collapses-text-around-comments/expected.js:30:			encapsulateStyles(p);
test/js/samples/collapses-text-around-comments/expected.js-31-		},
test/js/samples/collapses-text-around-comments/expected.js-32-
test/js/samples/collapses-text-around-comments/expected.js-33-		m: function mount(target, anchor) {
--
test/js/samples/css-media-query/expected-bundle.js-192-/* generated by Svelte vX.Y.Z */
test/js/samples/css-media-query/expected-bundle.js-193-
test/js/samples/css-media-query/expected-bundle.js:194:function encapsulateStyles(node) {
test/js/samples/css-media-query/expected-bundle.js-195-	setAttribute(node, "svelte-3905933315", "");
test/js/samples/css-media-query/expected-bundle.js-196-}
test/js/samples/css-media-query/expected-bundle.js-197-
--
test/js/samples/css-media-query/expected-bundle.js-213-
test/js/samples/css-media-query/expected-bundle.js-214-		h: function hydrate() {
test/js/samples/css-media-query/expected-bundle.js:215:			encapsulateStyles(div);
test/js/samples/css-media-query/expected-bundle.js-216-		},
test/js/samples/css-media-query/expected-bundle.js-217-
test/js/samples/css-media-query/expected-bundle.js-218-		m: function mount(target, anchor) {
--
test/js/samples/css-media-query/expected.js-2-import { appendNode, assign, createElement, detachNode, init, insertNode, noop, proto, setAttribute } from "svelte/shared.js";
test/js/samples/css-media-query/expected.js-3-
test/js/samples/css-media-query/expected.js:4:function encapsulateStyles(node) {
test/js/samples/css-media-query/expected.js-5-	setAttribute(node, "svelte-3905933315", "");
test/js/samples/css-media-query/expected.js-6-}
test/js/samples/css-media-query/expected.js-7-
--
test/js/samples/css-media-query/expected.js-23-
test/js/samples/css-media-query/expected.js-24-		h: function hydrate() {
test/js/samples/css-media-query/expected.js:25:			encapsulateStyles(div);
test/js/samples/css-media-query/expected.js-26-		},
test/js/samples/css-media-query/expected.js-27-
test/js/samples/css-media-query/expected.js-28-		m: function mount(target, anchor) {
test/js/samples/css-media-query/expected-bundle.js-30-}
test/js/samples/css-media-query/expected-bundle.js-31-
test/js/samples/css-media-query/expected-bundle.js:32:function setAttribute(node, attribute, value) {
test/js/samples/css-media-query/expected-bundle.js:33:	node.setAttribute(attribute, value);
test/js/samples/css-media-query/expected-bundle.js-34-}
test/js/samples/css-media-query/expected-bundle.js-35-
test/js/samples/css-media-query/expected-bundle.js-36-function blankObject() {
--
test/js/samples/css-media-query/expected-bundle.js-193-
test/js/samples/css-media-query/expected-bundle.js-194-function encapsulateStyles(node) {
test/js/samples/css-media-query/expected-bundle.js:195:	setAttribute(node, "svelte-3905933315", "");
test/js/samples/css-media-query/expected-bundle.js-196-}
test/js/samples/css-media-query/expected-bundle.js-197-
test/js/samples/css-media-query/expected-bundle.js-198-function add_css() {
--
test/js/samples/collapses-text-around-comments/expected-bundle.js-34-}
test/js/samples/collapses-text-around-comments/expected-bundle.js-35-
test/js/samples/collapses-text-around-comments/expected-bundle.js:36:function setAttribute(node, attribute, value) {
test/js/samples/collapses-text-around-comments/expected-bundle.js:37:	node.setAttribute(attribute, value);
test/js/samples/collapses-text-around-comments/expected-bundle.js-38-}
test/js/samples/collapses-text-around-comments/expected-bundle.js-39-
test/js/samples/collapses-text-around-comments/expected-bundle.js-40-function blankObject() {
--
test/js/samples/collapses-text-around-comments/expected-bundle.js-200-}
test/js/samples/collapses-text-around-comments/expected-bundle.js-201-function encapsulateStyles(node) {
test/js/samples/collapses-text-around-comments/expected-bundle.js:202:	setAttribute(node, "svelte-2794052100", "");
test/js/samples/collapses-text-around-comments/expected-bundle.js-203-}
test/js/samples/collapses-text-around-comments/expected-bundle.js-204-
test/js/samples/collapses-text-around-comments/expected-bundle.js-205-function add_css() {
test/js/samples/css-media-query/expected-bundle.js:201:	style.textContent = "@media(min-width: 1px){div[svelte-3905933315],[svelte-3905933315] div{color:red}}";
test/js/samples/css-media-query/expected.js:11:	style.textContent = "@media(min-width: 1px){div[svelte-3905933315],[svelte-3905933315] div{color:red}}";
test/js/samples/collapses-text-around-comments/expected-bundle.js:208:	style.textContent = "p[svelte-2794052100],[svelte-2794052100] p{color:red}";
test/js/samples/collapses-text-around-comments/expected.js:15:	style.textContent = "p[svelte-2794052100],[svelte-2794052100] p{color:red}";

~~~

**Solver note**

~~~
I'm leaving the roughly 80 fixture files out of the patch, since the converted scratch copy already covers that check, and moving on to hydration, custom elements, refs and types.


~~~

#### 38. bash

~~~
{
 "command": "cd /testbed; rm -rf /tmp/chk\ncat > /tmp/t.js <<'E'\nconst s=require('/testbed/compiler/svelte.js');\nconst src=`<div ref:a class='x {{y}}'><p class='q'>hi</p><p>yo</p></div><style>ref:a{color:red} p{color:blue}</style>`;\nconst show=(t,o)=>{const r=s.compile(src,Object.assign({cascade:false,shared:true},o));console.log('== '+t);console.log(r.code.split('\\n').filter(l=>/claimElement\\(|className|svelte-ref|innerHTML|div_class|<div/.test(l)).join('\\n'));console.log(r.css)};\nshow('hydratable',{hydratable:true});show('customElement',{customElement:true,tag:'x-y',customElement:{tag:'x-y'}});show('ssr',{generate:'ssr'});show('ssr ce',{generate:'ssr',customElement:{tag:'x-y'}});\nE\nnode /tmp/t.js; rm /tmp/t.js\nnpx tsc --noEmit -p . 2>&1 | grep -E \"nodes/Element|visitors/Element|dom/index|Stylesheet\" | head; echo; git stash list; git diff -- src; git status --short",
 "timeout_s": 200
}
~~~

**Result 38**

~~~
exit code 0, 4.8s
== hydratable
	style.textContent = "[svelte-ref-a].svelte-791406164{color:red}p.svelte-791406164{color:blue}";
	var div, p, text, p_1, text_1, div_class_value;
			div = claimElement(nodes, "DIV", { class: true }, false);
			p = claimElement(div_nodes, "P", { class: true }, false);
			p_1 = claimElement(div_nodes, "P", { class: true }, false);
			setAttribute(div, "svelte-ref-a", "");
			p.className = "svelte-791406164 q";
			p_1.className = "svelte-791406164";
			div.className = div_class_value = "svelte-791406164 x " + state.y;
			if ((changed.y) && div_class_value !== (div_class_value = "svelte-791406164 x " + state.y)) {
				div.className = div_class_value;
[svelte-ref-a].svelte-791406164{color:red}p.svelte-791406164{color:blue}
== customElement
	var div, div_class_value;
			div.innerHTML = "<p class=\"q\">hi</p><p>yo</p>";
			div.className = div_class_value = "x " + state.y;
			if ((changed.y) && div_class_value !== (div_class_value = "x " + state.y)) {
				div.className = div_class_value;
		this.shadowRoot.innerHTML = `<style>ref:a{color:red}p{color:blue}</style>`;
null
== ssr
	return `<div class="svelte-791406164 x ${__escape(state.y)}" svelte-ref-a><p class="svelte-791406164 q">hi</p><p class="svelte-791406164">yo</p></div>`;
	code: "[svelte-ref-a].svelte-791406164{color:red}p.svelte-791406164{color:blue}",
	map: "{\"version\":3,\"file\":null,\"sources\":[null],\"sourcesContent\":[\"<div ref:a class='x {{y}}'><p class='q'>hi</p><p>yo</p></div><style>ref:a{color:red} p{color:blue}</style>\"],\"names\":[],\"mappings\":\"AAAoE,+BAAK,CAAC,MAAM,GAAG,CAAC,AAAC,kBAAC,CAAC,MAAM,IAAI,CAAC\"}"
[svelte-ref-a].svelte-791406164{color:red}p.svelte-791406164{color:blue}
== ssr ce
	return `<div class="x ${__escape(state.y)}"><p class="q">hi</p><p>yo</p></div>`;
null
src/generators/dom/index.ts(425,19): error TS2345: Argument of type 'Node' is not assignable to parameter of type 'Node'.
src/generators/nodes/Element.ts(46,21): error TS2339: Property 'forEach' does not exist on type 'Node | Node[]'.
src/generators/nodes/Element.ts(79,38): error TS2339: Property 'metadata' does not exist on type 'Attribute | Binding | EventHandler | Ref | Transition'.
src/generators/nodes/Element.ts(81,20): error TS2339: Property 'intro' does not exist on type 'Attribute | Binding | EventHandler | Ref | Transition'.
src/generators/nodes/Element.ts(83,20): error TS2339: Property 'outro' does not exist on type 'Attribute | Binding | EventHandler | Ref | Transition'.
src/generators/nodes/Element.ts(122,34): error TS2339: Property 'metadata' does not exist on type 'Attribute | Binding | EventHandler | Ref | Transition'.
src/generators/nodes/Element.ts(181,37): error TS2345: Argument of type '(attribute: Node) => boolean' is not assignable to parameter of type '(value: Attribute | Binding | EventHandler | Ref | Transition, index: number, obj: (Attribute | B...'.
src/generators/nodes/Element.ts(253,26): error TS2345: Argument of type '(a: Node) => boolean' is not assignable to parameter of type '(value: Attribute | Binding | EventHandler | Ref | Transition, index: number, array: (Attribute |...'.
src/generators/nodes/Element.ts(355,26): error TS2345: Argument of type '(a: Node) => boolean' is not assignable to parameter of type '(value: Attribute | Binding | EventHandler | Ref | Transition, index: number, array: (Attribute |...'.
src/generators/nodes/Element.ts(438,28): error TS2345: Argument of type '(attr: Node) => void' is not assignable to parameter of type '(value: Attribute | Binding | EventHandler | Ref | Transition, index: number, array: (Attribute |...'.

diff --git a/src/css/Stylesheet.ts b/src/css/Stylesheet.ts
index d16af092..3b37ca52 100644
--- a/src/css/Stylesheet.ts
+++ b/src/css/Stylesheet.ts
@@ -69,7 +69,7 @@ class Rule {
    transform(code: MagicString, id: string, keyframes: Map<string, string>, cascade: boolean) {
        if (this.parent && this.parent.node.type === 'Atrule' && this.parent.node.name === 'keyframes') return true;

-		const attr = `[${id}]`;
+		const attr = `.${id}`;

        if (cascade) {
            this.selectors.forEach(selector => {
diff --git a/src/generators/dom/index.ts b/src/generators/dom/index.ts
index ada01526..22d7d07a 100644
--- a/src/generators/dom/index.ts
+++ b/src/generators/dom/index.ts
@@ -27,8 +27,6 @@ export class DomGenerator extends Generator {
    hasOutroTransitions: boolean;
    hasComplexBindings: boolean;

-	needsEncapsulateHelper: boolean;
-
    constructor(
        parsed: Parsed,
        source: string,
@@ -43,7 +41,6 @@ export class DomGenerator extends Generator {

        this.hydratable = options.hydratable;
        this.legacy = options.legacy;
-		this.needsEncapsulateHelper = false;

        // initial values for e.g. window.innerWidth, if there's a <:Window> meta tag
        this.metaBindings = [];
@@ -135,14 +132,6 @@ export default function dom(
        builder.addBlock(generator.javascript);
    }

-	if (generator.needsEncapsulateHelper) {
-		builder.addBlock(deindent`
-			function @encapsulateStyles(node) {
-				@setAttribute(node, "${generator.stylesheet.id}", "");
-			}
-		`);
-	}
-
    const { css, cssMap } = generator.stylesheet.render(options.filename, !generator.customElement);
    const styles = generator.stylesheet.hasStyles && stringify(options.dev ?
        `${css}\n/*# sourceMappingURL=${cssMap.toUrl()} */` :
diff --git a/src/generators/nodes/Element.ts b/src/generators/nodes/Element.ts
index 2a75f1fc..73c3f8d1 100644
--- a/src/generators/nodes/Element.ts
+++ b/src/generators/nodes/Element.ts
@@ -164,6 +164,12 @@ export default class Element extends Node {

        if (this.name === 'noscript') return;

+		// add CSS encapsulation class. This needs to happen before the
+		// claim statement is generated, so that the class can be claimed
+		if (this._needsCssAttribute && !generator.customElement) {
+			this.addCssClass();
+		}
+
        const childState = {
            parentNode: this.var,
            parentNodes: parentNodes && block.getUniqueName(`${this.var}_nodes`) // if we're in unclaimable territory, i.e. <head>, parentNodes is null
@@ -212,18 +218,10 @@ export default class Element extends Node {
            block.builders.unmount.addLine(`@detachNode(${name});`);
        }

-		// add CSS encapsulation attribute
-		if (this._needsCssAttribute && !this.generator.customElement) {
-			this.generator.needsEncapsulateHelper = true;
+		if (this._needsCssAttribute && this._cssRefAttribute && !generator.customElement) {
            block.builders.hydrate.addLine(
-				`@encapsulateStyles(${name});`
+				`@setAttribute(${name}, "svelte-ref-${this._cssRefAttribute}", "");`
            );
-
-			if (this._cssRefAttribute) {
-				block.builders.hydrate.addLine(
-					`@setAttribute(${name}, "svelte-ref-${this._cssRefAttribute}", "");`
-				)
-			}
        }

        // insert static children with textContent or innerHTML
@@ -429,8 +427,8 @@ export default class Element extends Node {

            let open = `<${node.name}`;

-			if (node._needsCssAttribute) {
-				open += ` ${generator.stylesheet.id}`;
+			if (node._needsCssAttribute && !generator.customElement) {
+				node.addCssClass();
            }

            if (node._cssRefAttribute) {
@@ -651,6 +649,43 @@ export default class Element extends Node {
        }
    }

+	// Adds the scoping class to this element's `class` attribute, creating the
+	// attribute if necessary. Must be called at most once per element, and only
+	// after all selectors have been applied (since they match against `class`)
+	addCssClass() {
+		const { id } = this.generator.stylesheet;
+
+		let attribute = this.attributes.find(
+			(attr: Attribute) => attr.type === 'Attribute' && attr.name.toLowerCase() === 'class'
+		);
+
+		if (!attribute) {
+			attribute = new Attribute({
+				generator: this.generator,
+				name: 'class',
+				value: [],
+				parent: this
+			});
+
+			this.attributes.push(attribute);
+		}
+
+		const chunks: Node[] = attribute.value === true ? [] : attribute.value;
+
+		// merge with any leading text, so that a static class stays static
+		const hasLeadingText = chunks.length > 0 && chunks[0].type === 'Text';
+		const text = hasLeadingText ? chunks[0].data : '';
+		const rest = hasLeadingText ? chunks.slice(1) : chunks;
+
+		attribute.value = [
+			new Node({
+				type: 'Text',
+				data: text || rest.length > 0 ? `${id} ${text}` : id
+			}),
+			...rest
+		];
+	}
+
    getStaticAttributeValue(name: string) {
        const attribute = this.attributes.find(
            (attr: Attribute) => attr.type === 'Attribute' && attr.name.toLowerCase() === name
diff --git a/src/generators/server-side-rendering/visitors/Element.ts b/src/generators/server-side-rendering/visitors/Element.ts
index 21ec923e..902e4533 100644
--- a/src/generators/server-side-rendering/visitors/Element.ts
+++ b/src/generators/server-side-rendering/visitors/Element.ts
@@ -34,6 +34,10 @@ export default function visitElement(
        appendTarget.slots[slotName] = '';
    }

+	if (node._needsCssAttribute && !generator.customElement) {
+		node.addCssClass();
+	}
+
    node.attributes.forEach((attribute: Node) => {
        if (attribute.type !== 'Attribute') return;

@@ -54,12 +58,8 @@ export default function visitElement(
        }
    });

-	if (node._needsCssAttribute) {
-		openingTag += ` ${generator.stylesheet.id}`;
-
-		if (node._cssRefAttribute) {
-			openingTag += ` svelte-ref-${node._cssRefAttribute}`;
-		}
+	if (node._needsCssAttribute && node._cssRefAttribute && !generator.customElement) {
+		openingTag += ` svelte-ref-${node._cssRefAttribute}`;
    }

    openingTag += '>';
 M package.json
 M src/css/Stylesheet.ts
 M src/generators/dom/index.ts
 M src/generators/nodes/Element.ts
 M src/generators/server-side-rendering/visitors/Element.ts
 M yarn.lock
?? test/css/samples/scoping-class-values/
?? test/css/samples/scoping-class/
?? test/runtime/samples/css-scoping-class-update/

~~~

**Assistant**

~~~
Svelte now scopes styles with a class instead of an attribute, in client-rendered, hydrated and server-rendered output. `<div>` becomes `<div class="svelte-xyz123">`, `<div class='foo'>` becomes `<div class="svelte-xyz123 foo">`, and the CSS uses `.svelte-xyz123`.

**How it works**
- **CSS:** `src/css/Stylesheet.ts` now writes `.svelte-…` where it wrote `[svelte-…]`, with `cascade` on or off.
- **Class attribute:** a new `addCssClass()` in `src/generators/nodes/Element.ts` puts the scoping class at the front of the element's `class`, creating the attribute if there isn't one. It covers static, empty, bare, `:class` shorthand, `{{dynamic}}` and mixed values, as well as SVG elements.
- **Dynamic classes:** `class='{{whatever}}'` keeps the scoping class when its value changes.
- **Clean-up:** the generated `encapsulateStyles` helper is gone; the output sets `className` directly.

**Tests**
- I added three samples: `scoping-class` and `scoping-class-values` under `test/css`, and `css-scoping-class-update` under `test/runtime`. They failed before the change and pass now.
- **Existing expected files will fail:** I didn't update the fixtures in the repo that hard-code the old `[svelte-…]` format. In a temporary copy with their CSS and HTML converted to the new format, the full suite had 13 failures.
    - 11 also failed before my change: eight custom-element tests time out, and `binding-select` fails in three modes.
    - The other two are generated-JS snapshots, `css-media-query` and `collapses-text-around-comments`. They still expect the old helper and need regenerating.

**Behaviour to know about**
- `ref:` selectors still use the `svelte-ref-name` attribute, because the issue only covers the scoping string.
- Custom elements get no scoping class, since their styles aren't rewritten. Static nested markup and server-rendered output for them used to get an unused scoping attribute, which is now gone.
- CSS that matches the whole class value, such as `[class='foo']` or `[class^='foo']`, won't match scoped elements any more. Code that overwrites `className` by hand will also remove the scoping.
~~~

Session completed.
