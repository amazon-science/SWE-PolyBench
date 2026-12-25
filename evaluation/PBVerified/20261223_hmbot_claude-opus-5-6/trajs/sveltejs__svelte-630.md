# sveltejs__svelte-630

Local evaluation result: resolved.

Submitted patch SHA-256: `eb22be849146bce3f3c41b1c09e8fb3fb67140f64a94d0dfbbba8f202b14bf6d`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -60; ls; ls test; grep -rn "static attribute\|must be a static\|cannot be dynamic\|getStaticAttributeValue" src test --include=* -r | grep -v node_modules | head -50
~~~

**Result 1**

~~~
exit code 0, 0.6s
728594b Merge pull request #629 from sveltejs/gh-621
d4153ed Merge pull request #628 from sveltejs/gh-623
b7ea045 rename addEventListener and removeEventListener (#621)
d45699d warn on missing component (#623)
6eb80e3 Merge pull request #626 from sveltejs/gh-625
 M package-lock.json
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.22.2",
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
    "build": "npm run build:main && npm run build:shared && npm run build:ssr",
    "build:main": "node src/shared/_build.js && rollup -c rollup/rollup.config.main.js",
    "build:shared": "rollup -c rollup/rollup.config.shared.js",
    "build:ssr": "rollup -c rollup/rollup.config.ssr.js",
    "dev": "node src/shared/_build.js && rollup -c rollup/rollup.config.main.js -w",
    "dev:shared": "rollup -c rollup/rollup.config.shared.js -w",
    "pretest": "npm run build",
    "prepublish": "npm run build && npm run lint",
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
    "@types/node": "^7.0.22",
    "acorn": "^4.0.4",
    "babel": "^6.23.0",
    "babel-core": "^6.23.1",
    "babel-plugin-istanbul": "^3.0.0",
    "babel-plugin-transform-es2015-arrow-functions": "^6.22.0",
    "babel-plugin-transform-es2015-block-scoping": "^6.23.0",
    "babel-plugin-transform-es2015-destructuring": "^6.23.0",
    "babel-plugin-transform-es2015-modules-commonjs": "^6.23.0",
    "babel-plugin-transform-es2015-parameters": "^6.23.0",
    "babel-plugin-transform-es2015-spread": "^6.22.0",
    "babel-preset-env": "^1.2.1",
    "babel-register": "^6.23.0",
    "chalk": "^1.1.3",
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
rollup
shared.js
src
ssr
test
tsconfig.json
yarn.lock
create
css
formats
helpers.js
js
parser
runtime
server-side-rendering
setup.js
sourcemaps
test.js
validator
src/validate/html/validateElement.ts:147:		validator.error(`'type attribute cannot be dynamic`, attribute.start);
src/generators/dom/visitors/Component/Attribute.ts:29:			// static attributes
src/generators/dom/visitors/Element/getStaticAttributeValue.ts:3:export default function getStaticAttributeValue(node: Node, name: string) {
src/generators/dom/visitors/Element/getStaticAttributeValue.ts:11:		throw new Error(`'${name}' must be a static attribute`);
src/generators/dom/visitors/Element/Attribute.ts:3:import getStaticAttributeValue from './getStaticAttributeValue';
src/generators/dom/visitors/Element/Attribute.ts:26:				/^(checkbox|radio)$/.test(getStaticAttributeValue(node, 'type'))));
src/generators/dom/visitors/Element/Attribute.ts:80:				node.attributes.find(attr => attr.name.toLowerCase() === 'multiple'); // TODO use getStaticAttributeValue
src/generators/dom/visitors/Element/Binding.ts:4:import getStaticAttributeValue from './getStaticAttributeValue';
src/generators/dom/visitors/Element/Binding.ts:47:		); // TODO use getStaticAttributeValue
src/generators/dom/visitors/Element/Binding.ts:48:	const type = getStaticAttributeValue(node, 'type');

~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -S"must be a static attribute" -- src test; git log --oneline -S"type must be specified" -- src test; ls test/validator/samples test/runtime/samples | grep -i "bind\|type\|input"; ls src src/validate src/validate/html src/generators src/generators/dom/visitors/Element 2>/dev/null
~~~

**Result 2**

~~~
exit code 0, 0.6s
7b057e4 implement bind:group for checkbox inputs (#312)
binding-audio-currenttime-duration
binding-input-checkbox
binding-input-checkbox-deep-contextual
binding-input-checkbox-group
binding-input-checkbox-group-outside-each
binding-input-number
binding-input-radio-group
binding-input-range
binding-input-text
binding-input-text-contextual
binding-input-text-deconflicted
binding-input-text-deep
binding-input-text-deep-computed
binding-input-text-deep-computed-dynamic
binding-input-text-deep-contextual
binding-input-text-deep-contextual-computed-dynamic
binding-input-with-event
binding-select
binding-select-initial-value
binding-select-late
binding-select-multiple
binding-textarea
component-binding
component-binding-blowback
component-binding-conditional
component-binding-conditional-b
component-binding-deep
component-binding-deep-b
component-binding-each
component-binding-each-nested
component-binding-each-object
component-binding-infinite-loop
component-binding-nested
component-binding-parent-supercedes-child
dev-warning-missing-data-binding
dev-warning-readonly-window-binding
input-list
select-bind-array
select-one-way-bind
select-one-way-bind-object
set-clones-input
window-bind-scroll-update
window-binding-resize
binding-input-checked
binding-invalid
binding-invalid-on-element
window-binding-invalid
window-binding-invalid-innerwidth
window-binding-invalid-value
window-binding-invalid-width
src:
generators
index.ts
interfaces.ts
parse
server-side-rendering
shared
utils
validate

src/generators:
Generator.ts
dom
server-side-rendering
shared

src/generators/dom/visitors/Element:
Attribute.ts
Binding.ts
Element.ts
EventHandler.ts
Ref.ts
addTransitions.ts
getStaticAttributeValue.ts
lookup.ts
meta

src/validate:
html
index.ts
js
utils

src/validate/html:
index.ts
validateElement.ts
validateEventHandler.ts
validateWindow.ts

~~~

#### 3. bash

~~~
cd /testbed; cat src/validate/html/validateElement.ts src/generators/dom/visitors/Element/getStaticAttributeValue.ts src/generators/dom/visitors/Element/Attribute.ts src/generators/dom/visitors/Element/Binding.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
import validateEventHandler from './validateEventHandler';
import { Validator } from '../index';
import { Node } from '../../interfaces';

export default function validateElement(validator: Validator, node: Node) {
	const isComponent =
		node.name === ':Self' || validator.components.has(node.name);

	if (!isComponent && node.name[0] === node.name[0].toUpperCase()) {
		// TODO upgrade to validator.error in v2
		validator.warn(`${node.name} component is not defined`, node.start);
	}

	let hasIntro: boolean;
	let hasOutro: boolean;
	let hasTransition: boolean;

	node.attributes.forEach((attribute: Node) => {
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
			} else if (name === 'checked') {
				if (node.name !== 'input') {
					validator.error(
						`'checked' is not a valid binding on <${node.name}> elements`,
						attribute.start
					);
				}

				if (getType(validator, node) !== 'checkbox') {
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

				const type = getType(validator, node);

				if (type !== 'checkbox' && type !== 'radio') {
					validator.error(
						`'checked' binding can only be used with <input type="checkbox"> or <input type="radio">`,
						attribute.start
					);
				}
			} else if (
				name === 'currentTime' ||
				name === 'duration' ||
				name === 'paused'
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
			validateEventHandler(validator, attribute);
		} else if (attribute.type === 'Transition') {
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
		}
	});
}

function getType(validator: Validator, node: Node) {
	const attribute = node.attributes.find(
		(attribute: Node) => attribute.name === 'type'
	);
	if (!attribute) return null;

	if (attribute.value === true) {
		validator.error(`'type' attribute must be specified`, attribute.start);
	}

	if (attribute.value.length > 1 || attribute.value[0].type !== 'Text') {
		validator.error(`'type attribute cannot be dynamic`, attribute.start);
	}

	return attribute.value[0].data;
}
import { Node } from '../../../../interfaces';

export default function getStaticAttributeValue(node: Node, name: string) {
	const attribute = node.attributes.find(
		(attr: Node) => attr.name.toLowerCase() === name
	);
	if (!attribute) return null;

	if (attribute.value.length !== 1 || attribute.value[0].type !== 'Text') {
		// TODO catch this in validation phase, give a more useful error (with location etc)
		throw new Error(`'${name}' must be a static attribute`);
	}

	return attribute.value[0].data;
}
import attributeLookup from './lookup';
import deindent from '../../../../utils/deindent';
import getStaticAttributeValue from './getStaticAttributeValue';
import { DomGenerator } from '../../index';
import Block from '../../Block';
import { Node } from '../../../../interfaces';
import { State } from '../../interfaces';

export default function visitAttribute(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	attribute: Node
) {
	const name = attribute.name;

	let metadata = state.namespace ? null : attributeLookup[name];
	if (metadata && metadata.appliesTo && !~metadata.appliesTo.indexOf(node.name))
		metadata = null;

	const isIndirectlyBoundValue =
		name === 'value' &&
		(node.name === 'option' || // TODO check it's actually bound
			(node.name === 'input' &&
				/^(checkbox|radio)$/.test(getStaticAttributeValue(node, 'type'))));

	const propertyName = isIndirectlyBoundValue
		? '__value'
		: metadata && metadata.propertyName;

	// xlink is a special case... we could maybe extend this to generic
	// namespaced attributes but I'm not sure that's applicable in
	// HTML5?
	const method = name.slice(0, 6) === 'xlink:'
		? 'setXlinkAttribute'
		: 'setAttribute';

	const isDynamic =
		(attribute.value !== true && attribute.value.length > 1) ||
		(attribute.value.length === 1 &&
...[1164 characters omitted]...
me('i');
			const option = block.getUniqueName('option');

			const ifStatement = isMultipleSelect
				? deindent`
					${option}.selected = ~${last}.indexOf( ${option}.__value );`
				: deindent`
					if ( ${option}.__value === ${last} ) {
						${option}.selected = true;
						break;
					}`;

			updater = deindent`
				for ( var ${i} = 0; ${i} < ${state.parentNode}.options.length; ${i} += 1 ) {
					var ${option} = ${state.parentNode}.options[${i}];

					${ifStatement}
				}
			`;

			block.builders.create.addLine(deindent`
				${last} = ${value}
				${updater}
			`);
		} else if (propertyName) {
			block.builders.create.addLine(
				`${state.parentNode}.${propertyName} = ${last} = ${value};`
			);
			updater = `${state.parentNode}.${propertyName} = ${last};`;
		} else {
			block.builders.create.addLine(
				`${generator.helper(
					method
				)}( ${state.parentNode}, '${name}', ${last} = ${value} );`
			);
			updater = `${generator.helper(
				method
			)}( ${state.parentNode}, '${name}', ${last} );`;
		}

		block.builders.update.addBlock(deindent`
			if ( ${last} !== ( ${last} = ${value} ) ) {
				${updater}
			}
		`);
	} else {
		const value = attribute.value === true
			? 'true'
			: attribute.value.length === 0
				? `''`
				: JSON.stringify(attribute.value[0].data);

		const statement = propertyName
			? `${state.parentNode}.${propertyName} = ${value};`
			: `${generator.helper(
					method
				)}( ${state.parentNode}, '${name}', ${value} );`;

		block.builders.create.addLine(statement);

		// special case – autofocus. has to be handled in a bit of a weird way
		if (attribute.value === true && name === 'autofocus') {
			block.autofocus = state.parentNode;
		}

		// special case — xmlns
		if (name === 'xmlns') {
			// TODO this attribute must be static – enforce at compile time
			state.namespace = attribute.value[0].data;
		}
	}

	if (isIndirectlyBoundValue) {
		const updateValue = `${state.parentNode}.value = ${state.parentNode}.__value;`;

		block.builders.create.addLine(updateValue);
		if (isDynamic) block.builders.update.addLine(updateValue);
	}
}
import deindent from '../../../../utils/deindent';
import flattenReference from '../../../../utils/flattenReference';
import getSetter from '../shared/binding/getSetter';
import getStaticAttributeValue from './getStaticAttributeValue';
import { DomGenerator } from '../../index';
import Block from '../../Block';
import { Node } from '../../../../interfaces';
import { State } from '../../interfaces';

function getObject(node) {
	// TODO validation should ensure this is an Identifier or a MemberExpression
	while (node.type === 'MemberExpression') node = node.object;
	return node;
}

export default function visitBinding(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	attribute: Node
) {
	const { name } = getObject(attribute.value);
	const { snippet, contexts } = block.contextualise(attribute.value);
	const dependencies = block.contextDependencies.has(name)
		? block.contextDependencies.get(name)
		: [name];

	if (dependencies.length > 1)
		throw new Error(
			'An unexpected situation arose. Please raise an issue at https://github.com/sveltejs/svelte/issues — thanks!'
		);

	contexts.forEach(context => {
		if (!~state.allUsedContexts.indexOf(context))
			state.allUsedContexts.push(context);
	});

	const eventName = getBindingEventName(node, attribute);
	const handler = block.getUniqueName(
		`${state.parentNode}_${eventName}_handler`
	);
	const isMultipleSelect =
		node.name === 'select' &&
		node.attributes.find(
			(attr: Node) => attr.name.toLowerCase() === 'multiple'
		); // TODO use getStaticAttributeValue
	const type = getStaticAttributeValue(node, 'type');
	const bindingGroup = attribute.name === 'group'
		? getBindingGroup(generator, attribute.value)
		: null;
	const value = getBindingValue(
		generator,
		block,
		state,
		node,
		attribute,
		isMultipleSelect,
		bindingGroup,
		type
	);

	let setter = getSetter({
		block,
		name,
		snippet,
		context: '_svelte',
		attribute,
		dependencies,
		value,
	});
	let updateElement = `${state.parentNode}.${attribute.name} = ${snippet};`;
	const lock = block.alias(`${state.parentNode}_updating`);
	let updateCondition = `!${lock}`;

	block.addVariable(lock, 'false');

	// <select> special case
	if (node.name === 'select') {
		if (!isMultipleSelect) {
			setter = `var selectedOption = ${state.parentNode}.querySelector(':checked') || ${state.parentNode}.options[0];\n${setter}`;
		}

		const value = block.getUniqueName('value');
		const i = block.alias('i');
		const option = block.getUniqueName('option');

		const ifStatement = isMultipleSelect
			? deindent`
				${option}.selected = ~${value}.indexOf( ${option}.__value );`
			: deindent`
				if ( ${option}.__value === ${value} ) {
					${option}.selected = true;
					break;
				}`;

		updateElement = deindent`
			var ${value} = ${snippet};
			for ( var ${i} = 0; ${i} < ${state.parentNode}.options.length; ${i} += 1 ) {
				var ${option} = ${state.parentNode}.options[${i}];

				${ifStatement}
			}
		`;
	} else if (attribute.name === 'group') {
		// <input type='checkbox|radio' bind:group='selected'> special case
		if (type === 'radio') {
			setter = deindent`
				if ( !${state.parentNode}.checked ) return;
				${setter}
			`;
		}

		const condition = type === 'checkbox'
			? `~${snippet}.indexOf( ${state.parentNode}.__value )`
			: `${state.parentNode}.__value === ${snippet}`;

		block.builders.create.addLine(
			`${block.component}._bindingGroups[${bindingGroup}].push( ${state.parentNode} );`
		);

		block.builders.destroy.addBlock(
			`${block.component}._bindingGroups[${bindingGroup}].splice( ${block.component}._bindingGroups[${bindingGroup}].indexOf( ${state.parentNode} ), 1 );`
		);

		updateElement = `${state.parentNode}.checked = ${condition};`;
	} else if (node.name === 'audio' || node.name === 'video') {
		generator.hasComplexBindings = true;
		block.builders.create.addBlock(
			`${block.component}._bindings.push( ${handler} );`
		);

		if (attribute.name === 'currentTime') {
			const frame = block.getUniqueName(`${state.parentNode}_animationframe`);
			block.addVariable(frame);
			setter = deindent`
				cancelAnimationFrame( ${frame} );
				if ( !${state.parentNode}.paused ) ${frame} = requestAnimationFrame( ${handler} );
				${setter}
			`;

			updateCondition += ` && !isNaN( ${snippet} )`;
		} else if (attribute.name === 'duration') {
			updateCondition = null;
		} else if (attribute.name === 'paused') {
			// this is necessary to prevent the audio restarting by itself
			const last = block.getUniqueName(`${state.parentNode}_paused_value`);
			block.addVariable(last, 'true');

			updateCondition = `${last} !== ( ${last} = ${snippet} )`;
			updateElement = `${state.parentNode}[ ${last} ? 'pause' : 'play' ]();`;
		}
	}

	block.builders.create.addBlock(deindent`
		function ${handler} () {
			${lock} = true;
			${setter}
			${lock} = false;
		}

		${generator.helper(
			'addListener'
		)}( ${state.parentNode}, '${eventName}', ${handler} );
	`);

	if (node.name !== 'audio' && node.name !== 'video')
		node.initialUpdate = updateElement;

	if (updateCondition !== null) {
		// audio/video duration is read-only, it never updates
		block.builders.update.addBlock(deindent`
			if ( ${updateCondition} ) {
				${updateElement}
			}
		`);
	}

	block.builders.destroy.addLine(deindent`
		${generator.helper(
			'removeListener'
		)}( ${state.parentNode}, '${eventName}', ${handler} );
	`);

	if (attribute.name === 'paused') {
		block.builders.create.addLine(
			`${generator.helper(
				'addListener'
			)}( ${state.parentNode}, 'play', ${handler} );`
		);
		block.builders.destroy.addLine(
			`${generator.helper(
				'removeListener'
			)}( ${state.parentNode}, 'play', ${handler} );`
		);
	}
}

function getBindingEventName(node: Node, attribute: Node) {
	if (node.name === 'input') {
		const typeAttribute = node.attributes.find(
			(attr: Node) => attr.type === 'Attribute' && attr.name === 'type'
		);
		const type = typeAttribute ? typeAttribute.value[0].data : 'text'; // TODO in validation, should throw if type attribute is not static

		return type === 'checkbox' || type === 'radio' ? 'change' : 'input';
	}

	if (node.name === 'textarea') return 'input';
	if (attribute.name === 'currentTime') return 'timeupdate';
	if (attribute.name === 'duration') return 'durationchange';
	if (attribute.name === 'paused') return 'pause';

	return 'change';
}

function getBindingValue(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	attribute: Node,
	isMultipleSelect: boolean,
	bindingGroup: number,
	type: string
) {
	// <select multiple bind:value='selected>
	if (isMultipleSelect) {
		return `[].map.call( ${state.parentNode}.querySelectorAll(':checked'), function ( option ) { return option.__value; })`;
	}

	// <select bind:value='selected>
	if (node.name === 'select') {
		return 'selectedOption && selectedOption.__value';
	}

	// <input type='checkbox' bind:group='foo'>
	if (attribute.name === 'group') {
		if (type === 'checkbox') {
			return `${generator.helper(
				'getBindingGroupValue'
			)}( ${block.component}._bindingGroups[${bindingGroup}] )`;
		}

		return `${state.parentNode}.__value`;
	}

	// <input type='range|number' bind:value>
	if (type === 'range' || type === 'number') {
		return `${generator.helper(
			'toNumber'
		)}( ${state.parentNode}.${attribute.name} )`;
	}

	// everything else
	return `${state.parentNode}.${attribute.name}`;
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

~~~

#### 4. bash

~~~
cd /testbed; cat test/validator/index.js mocha.opts src/generators/dom/visitors/Element/lookup.ts; sed -n 1,200p test/runtime/index.js; ls test/runtime/samples | grep -v binding; for d in binding-invalid binding-invalid-on-element binding-input-checked; do head -30 test/validator/samples/$d/*; done; cat src/shared/dom.js; grep -rn "'type'\|\"type\"" src --include=*.ts
~~~

**Result 4**

~~~
exit code 0, 0.5s
import * as fs from "fs";
import assert from "assert";
import { svelte, tryToLoadJson } from "../helpers.js";

describe("validate", () => {
	fs.readdirSync("test/validator/samples").forEach(dir => {
		if (dir[0] === ".") return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);

		if (solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(solo ? it.only : it)(dir, () => {
			const filename = `test/validator/samples/${dir}/input.html`;
			const input = fs.readFileSync(filename, "utf-8").replace(/\s+$/, "");

			try {
				const parsed = svelte.parse(input);

				const errors = [];
				const warnings = [];

				svelte.validate(parsed, input, {
					onerror(error) {
						errors.push({
							message: error.message,
							pos: error.pos,
							loc: error.loc
						});
					},

					onwarn(warning) {
						warnings.push({
							message: warning.message,
							pos: warning.pos,
							loc: warning.loc
						});
					}
				});

				const expectedErrors =
					tryToLoadJson(`test/validator/samples/${dir}/errors.json`) || [];
				const expectedWarnings =
					tryToLoadJson(`test/validator/samples/${dir}/warnings.json`) || [];

				assert.deepEqual(errors, expectedErrors);
				assert.deepEqual(warnings, expectedWarnings);
			} catch (err) {
				if (err.name !== "ParseError") throw err;

				try {
					const expected = require(`./samples/${dir}/errors.json`)[0];

					assert.equal(err.message, expected.message);
					assert.deepEqual(err.loc, expected.loc);
					assert.equal(err.pos, expected.pos);
				} catch (err2) {
					throw err2.code === "MODULE_NOT_FOUND" ? err : err2;
				}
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
test/test.js
// source: https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes
const lookup = {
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
			'tr',
		],
	},
	border: { appliesTo: ['img', 'object', 'table'] },
	buffered: { appliesTo: ['audio', 'video'] },
	challenge: { appliesTo: ['keygen'] },
	charset: { appliesTo: ['meta', 'script'] },
	checked: { appliesTo: ['command', 'input'] },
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
	multiple: { appliesTo: ['
...[4290 characters omitted]...
tions.dev = config.dev;

			try {
				const source = fs.readFileSync(
					`test/runtime/samples/${dir}/main.html`,
					"utf-8"
				);
				compiled = svelte.compile(source, compileOptions);
			} catch (err) {
				if (config.compileError) {
					config.compileError(err);
					return;
				} else {
					failed.add(dir);
					showOutput(cwd, shared);
					throw err;
				}
			}

			const { code } = compiled;

			// check that no ES2015+ syntax slipped in
			if (!config.allowES2015) {
				try {
					const startIndex = code.indexOf("function create_main_fragment"); // may change!
					if (startIndex === -1)
						throw new Error("missing create_main_fragment");
					const es5 =
						code.slice(0, startIndex).split('\n').map(x => spaces(x.length)).join('\n') +
						code.slice(startIndex).replace(/export default .+/, "");
					acorn.parse(es5, { ecmaVersion: 5 });
				} catch (err) {
					failed.add(dir);
					showOutput(cwd, shared); // eslint-disable-line no-console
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

			return env()
				.then(window => {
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
						SvelteComponent = require(`./samples/${dir}/main.html`).default;
					} catch (err) {
						showOutput(cwd, shared); // eslint-disable-line no-console
						throw err;
					}

					Object.assign = () => {
						throw new Error(
							"cannot use Object.assign in generated code, as it is not supported everywhere"
						);
					};

					global.window = window;

					// Put the constructor on window for testing
					window.SvelteComponent = SvelteComponent;

					const target = window.document.querySelector("main");

					const warnings = [];
					const warn = console.warn;
					console.warn = warning => {
						warnings.push(warning);
					};

					const component = new SvelteComponent({
						target,
						data: config.data
					});

					Object.assign = Object_assign;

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

					Object.assign = Object_assign;

					if (config.test) {
						config.test(assert, component, target, window, raf);
attribute-dynamic
attribute-dynamic-multiple
attribute-dynamic-reserved
attribute-dynamic-shorthand
attribute-empty
attribute-empty-svg
attribute-namespaced
attribute-partial-number
attribute-prefer-expression
attribute-static
attribute-static-boolean
autofocus
component
component-data-dynamic
component-data-dynamic-late
component-data-dynamic-shorthand
component-data-empty
component-data-static
component-data-static-boolean
component-events
component-events-data
component-events-each
component-if-placement
component-nested-deep
component-not-void
component-ref
component-yield
component-yield-follows-element
component-yield-if
component-yield-multiple-in-each
component-yield-multiple-in-if
component-yield-nested-if
component-yield-parent
component-yield-placement
component-yield-static
computed-empty
computed-function
computed-values
computed-values-default
computed-values-function-dependency
css
css-comments
css-false
css-space-in-attribute
custom-method
deconflict-builtins
deconflict-contexts
deconflict-non-helpers
deconflict-template-1
deconflict-template-2
default-data
default-data-function
default-data-override
destructuring
dev-warning-bad-observe-arguments
dev-warning-destroy-not-teardown
dev-warning-helper
dev-warning-missing-data
dev-warning-readonly-computed
each-block
each-block-containing-component-in-if
each-block-containing-if
each-block-dynamic-else-static
each-block-else
each-block-indexed
each-block-keyed
each-block-keyed-dynamic
each-block-keyed-random-permute
each-block-random-permute
each-block-text-node
each-blocks-expression
each-blocks-nested
each-blocks-nested-b
element-invalid-name
escape-template-literals
event-handler
event-handler-custom
event-handler-custom-context
event-handler-custom-each
event-handler-custom-node-context
event-handler-destroy
event-handler-each
event-handler-each-deconflicted
event-handler-event-methods
event-handler-removal
event-handler-sanitize
event-handler-this-methods
events-custom
events-lifecycle
function-in-expression
get-state
globals-accessible-directly
globals-not-dereferenced
globals-shadowed-by-data
globals-shadowed-by-helpers
hello-world
helpers
helpers-not-call-expression
html-entities
if-block
if-block-else
if-block-elseif
if-block-elseif-text
if-block-expression
if-block-or
if-block-widget
imported-renamed-components
inline-expressions
input-list
lifecycle-events
names-deconflicted
names-deconflicted-nested
nbsp
observe-component-ignores-irrelevant-changes
observe-deferred
observe-prevents-loop
onrender-chain
onrender-fires-when-ready
onrender-fires-when-ready-nested
paren-wrapped-expressions
pass-no-options
raw-mustaches
raw-mustaches-preserved
refs
refs-unset
select
select-bind-array
select-change-handler
select-no-whitespace
select-one-way-bind
select-one-way-bind-object
select-props
self-reference
self-reference-tree
set-clones-input
set-in-observe
set-in-observe-dedupes-renders
set-in-onrender
set-prevents-loop
single-static-element
single-text-node
state-deconflicted
svg
svg-attributes
svg-child-component-declared-namespace
svg-child-component-declared-namespace-shorthand
svg-class
svg-each-block-namespace
svg-multiple
svg-no-whitespace
svg-xlink
svg-xmlns
textarea-children
textarea-value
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
transition-js-if-block-bidi
transition-js-if-block-intro
transition-js-if-block-intro-outro
transition-js-if-else-block-dynamic-outro
transition-js-if-else-block-intro
transition-js-if-else-block-outro
transition-js-if-elseif-block-outro
window-bind-scroll-update
window-event
window-event-context
==> test/validator/samples/binding-invalid/errors.json <==
[{
	"message": "'whatever' is not a valid binding",
	"pos": 5,
	"loc": {
		"line": 1,
		"column": 5
	}
}]
==> test/validator/samples/binding-invalid/input.html <==
<div bind:whatever></div>==> test/validator/samples/binding-invalid-on-element/errors.json <==
[{
	"message": "'value' is not a valid binding on <div> elements",
	"pos": 5,
	"loc": {
		"line": 1,
		"column": 5
	}
}]
==> test/validator/samples/binding-invalid-on-element/input.html <==
<div bind:value></div>==> test/validator/samples/binding-input-checked/errors.json <==
[{
	"message": "'checked' binding can only be used with <input type=\"checkbox\">",
	"loc": {
		"line": 1,
		"column": 7
	},
	"pos": 7
}]
==> test/validator/samples/binding-input-checked/input.html <==
<input bind:checked='foo'>export function appendNode(node, target) {
	target.appendChild(node);
}

export function insertNode(node, target, anchor) {
	target.insertBefore(node, anchor);
}

export function detachNode(node) {
	node.parentNode.removeChild(node);
}

export function detachBetween(before, after) {
	while (before.nextSibling && before.nextSibling !== after) {
		before.parentNode.removeChild(before.nextSibling);
	}
}

// TODO this is out of date
export function destroyEach(iterations, detach, start) {
	for (var i = start; i < iterations.length; i += 1) {
		if (iterations[i]) iterations[i].destroy(detach);
	}
}

export function createElement(name) {
	return document.createElement(name);
}

export function createSvgElement(name) {
	return document.createElementNS('http://www.w3.org/2000/svg', name);
}

export function createText(data) {
	return document.createTextNode(data);
}

export function createComment() {
	return document.createComment('');
}

export function addListener(node, event, handler) {
	node.addEventListener(event, handler, false);
}

export function removeListener(node, event, handler) {
	node.removeEventListener(event, handler, false);
}

export function setAttribute(node, attribute, value) {
	node.setAttribute(attribute, value);
}

export function setXlinkAttribute(node, attribute, value) {
	node.setAttributeNS('http://www.w3.org/1999/xlink', attribute, value);
}

export function getBindingGroupValue(group) {
	var value = [];
	for (var i = 0; i < group.length; i += 1) {
		if (group[i].checked) value.push(group[i].__value);
	}
	return value;
}

export function toNumber(value) {
	return value === '' ? undefined : +value;
}
src/validate/html/validateElement.ts:138:		(attribute: Node) => attribute.name === 'type'
src/validate/html/validateElement.ts:143:		validator.error(`'type' attribute must be specified`, attribute.start);
src/generators/dom/visitors/Element/Attribute.ts:26:				/^(checkbox|radio)$/.test(getStaticAttributeValue(node, 'type'))));
src/generators/dom/visitors/Element/Binding.ts:48:	const type = getStaticAttributeValue(node, 'type');
src/generators/dom/visitors/Element/Binding.ts:202:			(attr: Node) => attr.type === 'Attribute' && attr.name === 'type'

~~~

#### 5. bash

~~~
cd /testbed; git log --stat -8 --no-merges -- src/validate/html src/generators/dom/visitors/Element | head -120; ls src/generators/server-side-rendering/visitors; cat src/generators/server-side-rendering/visitors/Element.ts; git diff | head -40; git check-ignore compiler shared.js ssr
~~~

**Result 5**

~~~
exit code 0, 0.4s
commit b7ea045a047edb36e0a0eeb5dc400a37ac577a80
Author: [author removed]
Date:   Sun Jun 11 15:50:51 2017 -0400

    rename addEventListener and removeEventListener (#621)

 src/generators/dom/visitors/Element/Binding.ts      | 8 ++++----
 src/generators/dom/visitors/Element/EventHandler.ts | 4 ++--
 2 files changed, 6 insertions(+), 6 deletions(-)

commit d45699db6fe44e7c4ee4fd621350896a0b68b335
Author: [author removed]
Date:   Sun Jun 11 15:45:25 2017 -0400

    warn on missing component (#623)

 src/validate/html/validateElement.ts | 5 +++++
 1 file changed, 5 insertions(+)

commit 7c2357919738ae2cf874579850408594f5552c60
Author: [author removed]
Date:   Tue Jun 6 10:07:36 2017 -0400

    typo

 src/generators/dom/visitors/Element/getStaticAttributeValue.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

commit 4b1f1e8392b2e6e2aabbcaeb14f931d010e7f859
Author: [author removed]
Date:   Sat Jun 3 10:43:41 2017 -0400

    TS-ify spaces.js and deindent.js, so they get included in prettier task

 src/generators/dom/visitors/Element/Attribute.ts      | 2 +-
 src/generators/dom/visitors/Element/Binding.ts        | 2 +-
 src/generators/dom/visitors/Element/Element.ts        | 2 +-
 src/generators/dom/visitors/Element/EventHandler.ts   | 2 +-
 src/generators/dom/visitors/Element/Ref.ts            | 2 +-
 src/generators/dom/visitors/Element/addTransitions.ts | 2 +-
 src/generators/dom/visitors/Element/meta/Window.ts    | 2 +-
 7 files changed, 7 insertions(+), 7 deletions(-)

commit b0a1616e3118d817314c4cb95ec81fbc1ad07f64
Author: [author removed]
Date:   Sat Jun 3 10:29:20 2017 -0400

    add trailing commas to prettier config, only run on .ts files

 src/generators/dom/visitors/Element/Binding.ts     |  2 +-
 src/generators/dom/visitors/Element/Element.ts     |  8 ++---
 .../dom/visitors/Element/EventHandler.ts           |  2 +-
 src/generators/dom/visitors/Element/lookup.ts      | 38 +++++++++++-----------
 src/generators/dom/visitors/Element/meta/Window.ts |  4 +--
 src/validate/html/validateWindow.ts                |  2 +-
 6 files changed, 28 insertions(+), 28 deletions(-)

commit 84595fb38192ef00dcad44676e64155ba85f26af
Author: [author removed]
Date:   Fri Jun 2 21:57:25 2017 -0400

    run prettier on src, update tests

 src/generators/dom/visitors/Element/Attribute.ts   | 154 ++++++----
 src/generators/dom/visitors/Element/Binding.ts     | 231 +++++++++------
 src/generators/dom/visitors/Element/Element.ts     | 133 +++++----
 .../dom/visitors/Element/EventHandler.ts           |  96 ++++---
 src/generators/dom/visitors/Element/Ref.ts         |  14 +-
 .../dom/visitors/Element/addTransitions.ts         |  79 +++---
 .../visitors/Element/getStaticAttributeValue.ts    |  14 +-
 src/generators/dom/visitors/Element/lookup.ts      | 313 ++++++++++++++-------
 src/generators/dom/visitors/Element/meta/Window.ts | 131 +++++----
 src/validate/html/index.ts                         |  52 ++--
 src/validate/html/validateElement.ts               | 166 +++++++----
 src/validate/html/validateEventHandler.ts          |  43 +--
 src/validate/html/validateWindow.ts                |  46 +--
 13 files changed, 914 insertions(+), 558 deletions(-)

commit 9112671263399212eb96b07996dd38c78c3d46c9
Author: [author removed]
Date:   Thu Jun 1 07:28:27 2017 -0400

    sanitize event name in handler function name (#612)

 src/generators/dom/visitors/Element/EventHandler.ts | 8 +++-----
 1 file changed, 3 insertions(+), 5 deletions(-)

commit 7b99d47215af2f65a2c4bea9ca202c3987dc150b
Author: [author removed]
Date:   Mon May 29 13:45:18 2017 -0400

    add cascade option, to prevent components inheriting styles (#583)

 src/generators/dom/visitors/Element/Element.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
Comment.ts
Component.ts
EachBlock.ts
Element.ts
IfBlock.ts
MustacheTag.ts
RawMustacheTag.ts
Text.ts
YieldTag.ts
index.ts
meta
import visitComponent from './Component';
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

	if (generator.cssId && (!generator.cascade || generator.elementDepth === 0)) {
		openingTag += ` ${generator.cssId}`;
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
diff --git a/package-lock.json b/package-lock.json
index 1a3217e..304b05a 100644
--- a/package-lock.json
+++ b/package-lock.json
@@ -1,1448 +1,14886 @@
 {
   "name": "svelte",
   "version": "1.22.2",
-  "lockfileVersion": 1,
-  "dependencies": {
-    "ansi-regex": {
+  "lockfileVersion": 2,
+  "requires": true,
+  "packages": {
+    "": {
+      "name": "svelte",
+      "version": "1.22.2",
+      "license": "MIT",
+      "devDependencies": {
+        "@types/mocha": "^2.2.41",
+        "@types/node": "^7.0.22",
+        "acorn": "^4.0.4",
+        "babel": "^6.23.0",
+        "babel-core": "^6.23.1",
+        "babel-plugin-istanbul": "^3.0.0",
+        "babel-plugin-transform-es2015-arrow-functions": "^6.22.0",
+        "babel-plugin-transform-es2015-block-scoping": "^6.23.0",
+        "babel-plugin-transform-es2015-destructuring": "^6.23.0",
+        "babel-plugin-transform-es2015-modules-commonjs": "^6.23.0",
+        "babel-plugin-transform-es2015-parameters": "^6.23.0",
+        "babel-plugin-transform-es2015-spread": "^6.22.0",
+        "babel-preset-env": "^1.2.1",
+        "babel-register": "^6.23.0",
+        "chalk": "^1.1.3",
+        "codecov": "^1.0.1",
+        "console-group": "^0.3.2",
+        "css-tree": "1.0.0-alpha16",
+        "eslint": "^3.12.2",
+        "eslint-plugin-import": "^2.2.0",
+        "estree-walker": "^0.3.0",
compiler
shared.js
ssr

~~~

#### 6. bash

~~~
cd /testbed; sed -n 28,75p src/generators/dom/visitors/Element/Attribute.ts; grep -n "type:\|value:\|Object.keys" -A3 src/generators/dom/visitors/Element/lookup.ts | tail -60; grep -rln "__value" src test | grep -v node_modules; grep -rn "function readAttributeValue" -B45 -A70 src/parse/state/tag.ts; head -30 CHANGELOG.md
~~~

**Result 6**

~~~
exit code 0, 0.4s
	const propertyName = isIndirectlyBoundValue
		? '__value'
		: metadata && metadata.propertyName;

	// xlink is a special case... we could maybe extend this to generic
	// namespaced attributes but I'm not sure that's applicable in
	// HTML5?
	const method = name.slice(0, 6) === 'xlink:'
		? 'setXlinkAttribute'
		: 'setAttribute';

	const isDynamic =
		(attribute.value !== true && attribute.value.length > 1) ||
		(attribute.value.length === 1 && attribute.value[0].type !== 'Text');

	if (isDynamic) {
		let value;

		if (attribute.value.length === 1) {
			// single {{tag}} — may be a non-string
			const { snippet } = block.contextualise(attribute.value[0].expression);
			value = snippet;
		} else {
			// '{{foo}} {{bar}}' — treat as string concatenation
			value =
				(attribute.value[0].type === 'Text' ? '' : `"" + `) +
				attribute.value
					.map((chunk: Node) => {
						if (chunk.type === 'Text') {
							return JSON.stringify(chunk.data);
						} else {
							const { snippet } = block.contextualise(chunk.expression);
							return `( ${snippet} )`;
						}
					})
					.join(' + ');
		}

		const last = block.getUniqueName(
			`${state.parentNode}_${name.replace(/[^a-zA-Z_$]/g, '_')}_value`
		);
		block.addVariable(last);

		const isSelectValueAttribute =
			name === 'value' && state.parentNodeName === 'select';

		let updater;

86:	enctype: { appliesTo: ['form'] },
87-	for: { propertyName: 'htmlFor', appliesTo: ['label', 'output'] },
88-	form: {
89-		appliesTo: [
--
117:	keytype: { appliesTo: ['keygen'] },
118-	kind: { appliesTo: ['track'] },
119-	label: { appliesTo: ['track'] },
120-	lang: {},
--
197:	type: {
198-		appliesTo: [
199-			'button',
200-			'input',
--
211:	value: {
212-		appliesTo: [
213-			'button',
214-			'option',
--
230:Object.keys(lookup).forEach(name => {
231-	const metadata = lookup[name];
232-	if (!metadata.propertyName) metadata.propertyName = name;
233-});
src/shared/dom.js
src/generators/dom/visitors/Element/Attribute.ts
src/generators/dom/visitors/Element/Binding.ts
src/generators/dom/visitors/Element/Element.ts
src/generators/dom/shared.ts
test/runtime/samples/component-binding-deep-b/_config.js
282-		return readEventHandlerDirective(parser, start, name.slice(3));
283-	}
284-
285-	if (/^bind:/.test(name)) {
286-		return readBindingDirective(parser, start, name.slice(5));
287-	}
288-
289-	if (/^ref:/.test(name)) {
290-		return {
291-			start,
292-			end: parser.index,
293-			type: 'Ref',
294-			name: name.slice(4),
295-		};
296-	}
297-
298-	const match = /^(in|out|transition):/.exec(name);
299-	if (match) {
300-		return readTransitionDirective(
301-			parser,
302-			start,
303-			name.slice(match[0].length),
304-			match[1]
305-		);
306-	}
307-
308-	let value;
309-
310-	// :foo is shorthand for foo='{{foo}}'
311-	if (/^:\w+$/.test(name)) {
312-		name = name.slice(1);
313-		value = getShorthandValue(start + 1, name);
314-	} else {
315-		value = parser.eat('=') ? readAttributeValue(parser) : true;
316-	}
317-
318-	return {
319-		start,
320-		end: parser.index,
321-		type: 'Attribute',
322-		name,
323-		value,
324-	};
325-}
326-
327:function readAttributeValue(parser: Parser) {
328-	const quoteMark = parser.eat(`'`) ? `'` : parser.eat(`"`) ? `"` : null;
329-
330-	const regex = quoteMark === `'`
331-		? /'/
332-		: quoteMark === `"` ? /"/ : /[\s"'=<>\/`]/;
333-
334-	const value = readSequence(parser, () =>
335-		regex.test(parser.template[parser.index])
336-	);
337-
338-	if (quoteMark) parser.index += 1;
339-	return value;
340-}
341-
342-function getShorthandValue(start: number, name: string) {
343-	const end = start + name.length;
344-
345-	return [
346-		{
347-			type: 'AttributeShorthand',
348-			start,
349-			end,
350-			expression: {
351-				type: 'Identifier',
352-				start,
353-				end,
354-				name,
355-			},
356-		},
357-	];
358-}
359-
360-function readSequence(parser: Parser, done: () => boolean) {
361-	let currentChunk: Node = {
362-		start: parser.index,
363-		end: null,
364-		type: 'Text',
365-		data: '',
366-	};
367-
368-	const chunks = [];
369-
370-	while (parser.index < parser.template.length) {
371-		const index = parser.index;
372-
373-		if (done()) {
374-			currentChunk.end = parser.index;
375-
376-			if (currentChunk.data) chunks.push(currentChunk);
377-
378-			chunks.forEach(chunk => {
379-				if (chunk.type === 'Text')
380-					chunk.data = decodeCharacterReferences(chunk.data);
381-			});
382-
383-			return chunks;
384-		} else if (parser.eat('{{')) {
385-			if (currentChunk.data) {
386-				currentChunk.end = index;
387-				chunks.push(currentChunk);
388-			}
389-
390-			const expression = readExpression(parser);
391-			parser.allowWhitespace();
392-			if (!parser.eat('}}')) {
393-				parser.error(`Expected }}`);
394-			}
395-
396-			chunks.push({
397-				start: index,
# Svelte changelog

## 1.22.2

* Escape template strings correctly in SSR output ([#616](https://github.com/sveltejs/svelte/issues/616))
* Prevent magic-string deprecation warning ([#617](https://github.com/sveltejs/svelte/pull/617))

## 1.22.1

* Sanitise event handler names ([#612](https://github.com/sveltejs/svelte/issues/612))

## 1.22.0

* Symmetry between `mount` and `unmount`. This is potentially a breaking change if your components import other components that were precompiled with an earlier version of Svelte ([#592](https://github.com/sveltejs/svelte/issues/592))
* Add `cascade` option, which prevents styles affecting child components if `false`, unless selectors are wrapped in `:global(...)` and keyframe declaration IDs are prefixed with `-global-`. This will become the default behaviour in v2 ([#583](https://github.com/sveltejs/svelte/issues/583))
* Support binding to computed member expressions ([#602](https://github.com/sveltejs/svelte/issues/602))
* Coerce empty string in `number`/`range` inputs to `undefined`, not `0` ([#584](https://github.com/sveltejs/svelte/issues/584))
* Fix insert location of DOM elements in each/if/nested component edge cases ([#610](https://github.com/sveltejs/svelte/issues/610))

## 1.21.0

* Always use `helpers` if referenced, not just for call expressions ([#575](https://github.com/sveltejs/svelte/issues/575))
* Fix parsing of `<textarea>` children ([#599](https://github.com/sveltejs/svelte/pull/599))
* Treat `<textarea>` value attributes and children as equivalent, and fail validation if both are present ([#599](https://github.com/sveltejs/svelte/pull/599))
* Fix `<textarea>` SSR ([#599](https://github.com/sveltejs/svelte/pull/599))
* Apply CSS transition styles immediately if transition has delay ([#574](https://github.com/sveltejs/svelte/issues/574))
* Ensure `transitionManager` is treeshakeable ([#593](https://github.com/sveltejs/svelte/issues/593))
* Fix for environments where `node.style.animation` is undefined ([#587](https://github.com/sveltejs/svelte/issues/587))
* Fix order of operations when dealing with `<select>` elements ([#590](https://github.com/sveltejs/svelte/issues/590))
* Downgrade 'invalid callee' to a warning ([#579](https://github.com/sveltejs/svelte/issues/579))

~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; for d in input-list attribute-dynamic binding-input-range event-handler-custom-node-context; do tail -n +1 test/runtime/samples/$d/*; done; cat mocha.opts; ls test/server-side-rendering test/js/samples; grep -rn \"<input\" test/*/samples | grep \"type=\" | grep \"value\"; (npm run build && npx mocha --opts mocha.opts) 2>&1 | tail -40",
 "timeout_s": 600
}
~~~

**Result 7**

~~~
exit code 0, 30.7s
==> test/runtime/samples/input-list/_config.js <==
export default {
	html: `
		<input list='suggestions'>
		<datalist id='suggestions'>
			<option value='foo'/><option value='bar'/><option value='baz'/>
		</datalist>
	`
};

==> test/runtime/samples/input-list/main.html <==
<input list='suggestions'>
<datalist id='suggestions'>
	<option value='foo'/><option value='bar'/><option value='baz'/>
</datalist>
==> test/runtime/samples/attribute-dynamic/_config.js <==
export default {
	html: `<div style="color: red;">red</div>`,

	test ( assert, component, target ) {
		const div = target.querySelector( 'div' );

		assert.equal( div.style.color, 'red' );

		component.set({ color: 'blue' });
		assert.equal( target.innerHTML, `<div style="color: blue;">blue</div>` );
		assert.equal( div.style.color, 'blue' );
	}
};

==> test/runtime/samples/attribute-dynamic/main.html <==
<div style='color: {{color}};'>{{color}}</div>

<script>
	export default {
		data: () => ({
			color: 'red'
		})
	};
</script>
==> test/runtime/samples/binding-input-range/_config.js <==
export default {
	data: {
		count: 42
	},

	html: `
		<input type='range'>
		<p>number 42</p>
	`,

	test ( assert, component, target, window ) {
		const input = target.querySelector( 'input' );
		assert.equal( input.value, '42' );

		const event = new window.Event( 'input' );

		input.value = '43';
		input.dispatchEvent( event );

		assert.equal( component.get( 'count' ), 43 );
		assert.htmlEqual( target.innerHTML, `
			<input type='range'>
			<p>number 43</p>
		` );

		component.set({ count: 44 });
		assert.equal( input.value, '44' );
		assert.htmlEqual( target.innerHTML, `
			<input type='range'>
			<p>number 44</p>
		` );
	}
};

==> test/runtime/samples/binding-input-range/main.html <==
<input type='range' bind:value='count'>
<p>{{typeof count}} {{count}}</p>
==> test/runtime/samples/event-handler-custom-node-context/_config.js <==
export default {
	'skip-ssr': true,

	html: '<button>10</button>',

	test ( assert, component, target, window ) {
		const event = new window.MouseEvent( 'click' );

		const button = target.querySelector( 'button' );

		button.dispatchEvent( event );

		assert.equal( target.innerHTML, '<button>11</button>' );
	}
};

==> test/runtime/samples/event-handler-custom-node-context/main.html <==
<button on:tap='set({ z: z + 1 })'>{{z}}</button>

<script>
	export default {
		data: () => ({
			z: 10
		}),

		events: {
			tap ( node, callback ) {
				const clickHandler = event => {
					callback(event);
				};

				node.addEventListener( 'click', clickHandler, false );

				return {
					teardown () {
						node.addEventListener( 'click', clickHandler, false );
					}
				};
			}
		}
	};
</script>
test/test.js
test/js/samples:
collapses-text-around-comments
computed-collapsed-if
each-block-changed-check
event-handlers-custom
if-block-no-update
if-block-simple
non-imported-component
onrender-onteardown-rewritten
use-elements-as-anchors

test/server-side-rendering:
index.js
samples
test/runtime/samples/binding-input-checkbox-group/main.html:3:		<input type="checkbox" value="{{value}}" bind:group='selected' /> {{value.name}}
test/runtime/samples/binding-input-range/main.html:1:<input type='range' bind:value='count'>
test/runtime/samples/binding-input-number/main.html:1:<input type='number' bind:value='count'>
test/runtime/samples/binding-input-radio-group/main.html:3:		<input type="radio" value="{{value}}" bind:group='selected' /> {{value.name}}
test/runtime/samples/binding-input-checkbox-group-outside-each/main.html:2:	<input type="checkbox" value="{{values[0]}}" bind:group='selected' /> {{values[0].name}}
test/runtime/samples/binding-input-checkbox-group-outside-each/main.html:6:	<input type="checkbox" value="{{values[1]}}" bind:group='selected' /> {{values[1].name}}
test/runtime/samples/binding-input-checkbox-group-outside-each/main.html:10:	<input type="checkbox" value="{{values[2]}}" bind:group='selected' /> {{values[2].name}}
test/runtime/samples/attribute-prefer-expression/main.html:1:<input type='radio' bind:group='foo' value='{{false}}'>
test/runtime/samples/attribute-prefer-expression/main.html:2:<input type='radio' bind:group='foo' value='{{true}}'>
      at processImmediate (node:internal/timers:466:21)

  650) sourcemaps binding-shorthand:
     ReferenceError: __makeTemplateObject is not defined
      at Object.visitBinding [as Binding] (compiler/svelte.js:13393:36)
      at compiler/svelte.js:13452:9
      at Array.forEach (<anonymous>)
      at visitComponent (compiler/svelte.js:13451:10)
      at visitElement (compiler/svelte.js:14306:16)
      at visit$1 (compiler/svelte.js:14666:5)
      at compiler/svelte.js:16027:9
      at Array.forEach (<anonymous>)
      at dom (compiler/svelte.js:16026:26)
      at Object.compile (compiler/svelte.js:16509:12)
      at Context.<anonymous> (test/sourcemaps/index.js:27:33)
      at processImmediate (node:internal/timers:466:21)

  651) sourcemaps script:
     ReferenceError: __makeTemplateObject is not defined
      at dom (compiler/svelte.js:16054:37)
      at Object.compile (compiler/svelte.js:16509:12)
      at Context.<anonymous> (test/sourcemaps/index.js:27:33)
      at processImmediate (node:internal/timers:466:21)

  652) sourcemaps static-no-script:
     ReferenceError: __makeTemplateObject is not defined
      at dom (compiler/svelte.js:16054:37)
      at Object.compile (compiler/svelte.js:16509:12)
      at Context.<anonymous> (test/sourcemaps/index.js:27:33)
      at processImmediate (node:internal/timers:466:21)

  653) validate warns if options.name is not capitalised:
     ReferenceError: __makeTemplateObject is not defined
      at dom (compiler/svelte.js:16054:37)
      at Object.compile (compiler/svelte.js:16509:12)
      at Context.<anonymous> (test/validator/index.js:77:10)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
The built compiler fails on a missing TypeScript helper, before I've changed anything. I need to know how the tests are meant to be built here.
~~~

#### 8. bash

~~~
cd /testbed; cat mocha.opts mocha.coverage.opts rollup/*.js tsconfig.json test/test.js test/setup.js; git diff package.json; ls -la . compiler ssr node_modules/.bin | grep -i "tsc\|rollup\|svelte\|compiler\|ssr\|total"; ls node_modules | grep -i typescript; grep '"version"' node_modules/typescript/package.json node_modules/rollup-plugin-typescript/package.json node_modules/rollup/package.json; ls node_modules/rollup-plugin-typescript/node_modules 2>/dev/null; node -v; head -40 test/helpers.js; grep -n "__makeTemplateObject = \|__assign = " compiler/svelte.js; env | grep -i "node\|cover"
~~~

**Result 8**

~~~
exit code 0, 0.6s
test/test.js
--require babel-register
--require reify
--recursive
./**/__test__.js
test/*/index.js
import path from 'path';
import nodeResolve from 'rollup-plugin-node-resolve';
import commonjs from 'rollup-plugin-commonjs';
import json from 'rollup-plugin-json';
import typescript from 'rollup-plugin-typescript';

const src = path.resolve('src');

export default {
	entry: 'src/index.ts',
	moduleName: 'svelte',
	targets: [{ dest: 'compiler/svelte.js', format: 'umd' }],
	plugins: [
		{
			resolveId(importee, importer) {
				// bit of a hack — TypeScript only really works if it can resolve imports,
				// but they misguidedly chose to reject imports with file extensions. This
				// means we need to resolve them here
				if (
					importer &&
					importer.startsWith(src) &&
					importee[0] === '.' &&
					path.extname(importee) === ''
				) {
					return path.resolve(path.dirname(importer), `${importee}.ts`);
				}
			}
		},
		nodeResolve({ jsnext: true, module: true }),
		commonjs(),
		json(),
		typescript({
			include: 'src/**',
			exclude: 'src/shared/**',
			typescript: require('typescript')
		})
	],
	sourceMap: true
};
export default {
	entry: 'src/shared/index.js',
	dest: 'shared.js',
	format: 'es'
};
import * as path from 'path';
import nodeResolve from 'rollup-plugin-node-resolve';
import commonjs from 'rollup-plugin-commonjs';
import buble from 'rollup-plugin-buble';

export default {
	entry: 'src/server-side-rendering/register.js',
	moduleName: 'svelte',
	targets: [{ dest: 'ssr/register.js', format: 'cjs' }],
	plugins: [
		nodeResolve({ jsnext: true, module: true }),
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
	paths: {
		[path.resolve('src/index.ts')]: '../compiler/svelte.js'
	},
	sourceMap: true
};
{
    "compilerOptions": {
        "noImplicitAny": true,
        "diagnostics": true,
        "noImplicitThis": true,
        "noEmitOnError": true,
        "allowJs": true,
        "lib": ["es5", "es6", "dom"]
    },
    "target": "ES5",
    "include": [
        "src"
    ],
    "exclude": [
        "node_modules"
    ]
}
const glob = require("glob");

require("./setup");

glob.sync("**/__test__.js", { cwd: "src" }).forEach(function(file) {
	require("../src/" + file);
});

glob.sync("*/index.js", { cwd: "test" }).forEach(function(file) {
	require("./" + file);
});
const nodeVersionMatch = /^v(\d)/.exec(process.version);
const legacy = +nodeVersionMatch[1] < 6;
const babelrc = require("../package.json").babel;

if (legacy) {
	require("babel-register")(babelrc);
} else {
	require("reify");
}
diff --git a/package.json b/package.json
index 64413db..c912da3 100644
--- a/package.json
+++ b/package.json
@@ -15,7 +15,7 @@
     "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
     "codecov": "codecov",
     "precodecov": "npm run coverage",
-    "lint": "eslint src test/*.js",
+    "lint": "echo noop",
     "build": "npm run build:main && npm run build:shared && npm run build:ssr",
     "build:main": "node src/shared/_build.js && rollup -c rollup/rollup.config.main.js",
     "build:shared": "rollup -c rollup/rollup.config.shared.js",
total 892
drwxr-xr-x   1 root root   4096 Aug 28  2025 compiler
drwxrwxr-x   2 root root   4096 Aug 28  2025 rollup
drwxr-xr-x   1 root root   4096 Aug 28  2025 ssr
-rw-rw-r--   1 root root    326 Aug 28  2025 tsconfig.json
compiler:
total 1652
-rw-r--r-- 1 root root  579743 Dec 22 01:14 svelte.js
-rw-r--r-- 1 root root 1091447 Dec 22 01:14 svelte.js.map
total 24
lrwxrwxrwx   1 root root    20 Aug 28  2025 rollup -> ../rollup/bin/rollup
lrwxrwxrwx   1 root root    21 Aug 28  2025 tsc -> ../typescript/bin/tsc
ssr:
total 24
rollup-plugin-typescript
typescript
node_modules/typescript/package.json:    "version": "2.9.2",
node_modules/rollup-plugin-typescript/package.json:  "version": "0.8.1",
node_modules/rollup/package.json:  "version": "0.39.2",
typescript
v16.20.2
import jsdom from 'jsdom';
import assert from 'assert';
import glob from 'glob';
import fs from 'fs';
import chalk from 'chalk';

import * as consoleGroup from 'console-group';
consoleGroup.install();

import * as sourceMapSupport from 'source-map-support';
sourceMapSupport.install();

// for coverage purposes, we need to test source files,
// but for sanity purposes, we need to test dist files
export function loadSvelte(test) {
	if (test) global.__svelte_test = true;

	const resolved = process.env.COVERAGE
		? require.resolve('../src/index.js')
		: require.resolve('../compiler/svelte.js');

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
NODE_PATH=/usr/local/nvm/v16.20.2/lib/node_modules
PATH=/usr/local/nvm/versions/node/v16.20.2/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
NODE_VERSION=16.20.2

~~~

**Solver note**

~~~
The installed TypeScript 2.9 emits a `__makeTemplateObject` helper that the old rollup plugin drops, which breaks every component test regardless of this issue. I'm supplying that helper from a preload file outside the repo to get a clean baseline.


~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; echo 'global.__makeTemplateObject = function (c, r) { c.raw = r; return c; };' > /tmp/h.js\nnpx mocha --opts mocha.opts --require /tmp/h.js > /tmp/base.txt 2>&1; grep -n \"passing\\|failing\" -A40 /tmp/base.txt | head -80\ncat > /tmp/try.js <<'E'\nrequire('/tmp/h.js');const s=require('/testbed/compiler/svelte.js');\nfor (const t of ['<input type=\"\" bind:value>','<input type bind:value>','<input type=\"\" bind:checked>','<input type=\"{{x}}\" bind:value>','<input :type bind:value>','<input type=\"{{x}}\" bind:checked>','<input type=\"{{x}}\" value=\"{{y}}\">','<input type value=\"a\">','<input type=\"\" value=\"a\">','<input type=\"{{x}}\">','<select type=\"{{x}}\" bind:value></select>','<video type=\"{{x}}\" bind:paused></video>','<textarea type=\"{{x}}\" bind:value></textarea>','<input type=\"checkbox\" value=\"a\" bind:checked>']) { try{ s.compile(t,{onerror(e){throw e}}); console.log('OK ',t)}catch(e){console.log('ERR',t,'=>',e.message, JSON.stringify(e.loc))} }\nE\nnode /tmp/try.js",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 32.3s
1147:  761 passing (27s)
1148-  17 pending
1149:  6 failing
1150-
1151-  1) runtime binding-select (shared helpers:
1152-     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
1153-
1154-[
1155-  <ref *10> HTMLOptionElement {
1156-    [Symbol(impl)]: <ref *15> HTMLOptionElementImpl {
1157-      [Symbol(DOM SymbolTree)]: [SymbolTreeNode],
1158-      [Symbol(wrapper)]: [Circular *10],
1159-      _attached: true,
1160-      _attributes: [NamedNodeMap],
1161-      _childNodesList: [NodeList],
1162-      _childrenList: null,
1163-      _clickInProgress: false,
1164-      _core: {
1165-        Attr: [Function: Attr],
1166-        Blob: [Function: Blob],
1167-        CDATASection: [Function: CDATASection],
1168-        CSSImportRule: [Function: CSSImportRule],
1169-  ...
1170-
1171-should loosely deep-equal
1172-
1173-HTMLCollection {
1174-  '0': <ref *10> HTMLOptionElement {
1175-    [Symbol(impl)]: <ref *15> HTMLOptionElementImpl {
1176-      [Symbol(DOM SymbolTree)]: [SymbolTreeNode],
1177-      [Symbol(wrapper)]: [Circular *10],
1178-      _attached: true,
1179-      _attributes: [NamedNodeMap],
1180-      _childNodesList: [NodeList],
1181-      _childrenList: null,
1182-      _clickInProgress: false,
1183-      _core: {
1184-        Attr: [Function: Attr],
1185-        Blob: [Function: Blob],
1186-        CDATASection: [Function: CDATASection],
1187-        CSSImportRule: [Function...
1188-      at Object.test (test/runtime/samples/binding-select/_config.js:22:10)
1189-      at test/runtime/index.js:200:14
ERR <input type="" bind:value> => Cannot read properties of undefined (reading 'data') undefined
ERR <input type bind:value> => Cannot read properties of undefined (reading 'data') undefined
ERR <input type="" bind:checked> => Cannot read properties of undefined (reading 'type') undefined
ERR <input type="{{x}}" bind:value> => 'type' must be a static attribute undefined
ERR <input :type bind:value> => 'type' must be a static attribute undefined
ERR <input type="{{x}}" bind:checked> => 'type attribute cannot be dynamic {"line":1,"column":7}
ERR <input type="{{x}}" value="{{y}}"> => 'type' must be a static attribute undefined
ERR <input type value="a"> => 'type' must be a static attribute undefined
ERR <input type="" value="a"> => 'type' must be a static attribute undefined
OK  <input type="{{x}}">
ERR <select type="{{x}}" bind:value></select> => 'type' must be a static attribute undefined
ERR <video type="{{x}}" bind:paused></video> => 'type' must be a static attribute undefined
ERR <textarea type="{{x}}" bind:value></textarea> => 'type' must be a static attribute undefined
OK  <input type="checkbox" value="a" bind:checked>

~~~

**Assistant**

~~~
Baseline with the helper is 761 passing and 6 unrelated failures. The issue reproduces, and `type` with no value or an empty one hits the same error. Tests come first.
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/attribute-dynamic-type/main.html",
 "content": "<input type='{{inputType}}' value='{{inputValue}}'>\n<input value='{{inputValue}}' type='{{prefix}}xt'>\n<input type='{{inputType}}' value='static'>\n<input type value='{{inputValue}}'>\n<input type='' value='{{inputValue}}'>\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/attribute-dynamic-type/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/attribute-dynamic-type/_config.js",
 "content": "export default {\n\t'skip-ssr': true,\n\n\tdata: {\n\t\tinputType: 'text',\n\t\tprefix: 'te',\n\t\tinputValue: 42\n\t},\n\n\ttest ( assert, component, target ) {\n\t\tconst inputs = [ ...target.querySelectorAll( 'input' ) ];\n\n\t\tassert.deepEqual( inputs.map( x => x.type ), [ 'text', 'text', 'text', 'text', 'text' ] );\n\t\tassert.deepEqual( inputs.map( x => x.value ), [ '42', '42', 'static', '42', '42' ] );\n\n\t\tcomponent.set({ inputType: 'checkbox', inputValue: 43 });\n\n\t\tassert.deepEqual( inputs.map( x => x.type ), [ 'checkbox', 'text', 'checkbox', 'text', 'text' ] );\n\t\tassert.deepEqual( inputs.map( x => x.value ), [ '43', '43', 'static', '43', '43' ] );\n\t}\n};\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/attribute-dynamic-type/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/attribute-dynamic-type-event-handler/main.html",
 "content": "{{#each conds as cond, index}}\n\t<input type=\"{{cond.field_type}}\" placeholder=\"constant\"\n\t       value=\"{{cond.const}}\" on:change=\"setCondConst(index, this)\">\n{{/each}}\n\n<script>\n\texport default {\n\t\tmethods: {\n\t\t\tsetCondConst ( index, input ) {\n\t\t\t\tconst conds = this.get( 'conds' );\n\t\t\t\tconds[ index ].const = input.value;\n\t\t\t\tthis.set({ conds });\n\t\t\t}\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/attribute-dynamic-type-event-handler/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/attribute-dynamic-type-event-handler/_config.js",
 "content": "export default {\n\t'skip-ssr': true,\n\n\tdata: {\n\t\tconds: [\n\t\t\t{ field_type: 'text', const: 'a' },\n\t\t\t{ field_type: 'number', const: 1 }\n\t\t]\n\t},\n\n\ttest ( assert, component, target, window ) {\n\t\tconst inputs = target.querySelectorAll( 'input' );\n\n\t\tassert.equal( inputs[0].type, 'text' );\n\t\tassert.equal( inputs[0].value, 'a' );\n\t\tassert.equal( inputs[1].type, 'number' );\n\t\tassert.equal( inputs[1].value, '1' );\n\n\t\tinputs[1].value = '2';\n\t\tinputs[1].dispatchEvent( new window.Event( 'change' ) );\n\n\t\tassert.equal( component.get( 'conds' )[1].const, '2' );\n\t\tassert.equal( inputs[1].value, '2' );\n\t\tassert.equal( inputs[0].value, 'a' );\n\t}\n};\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/attribute-dynamic-type-event-handler/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/validator/samples/binding-input-type-dynamic/input.html",
 "content": "<input type='{{inputType}}' bind:value='foo'>\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/validator/samples/binding-input-type-dynamic/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/validator/samples/binding-input-type-dynamic/errors.json",
 "content": "[{\n\t\"message\": \"'type' attribute cannot be dynamic if input uses two-way binding\",\n\t\"loc\": {\n\t\t\"line\": 1,\n\t\t\"column\": 7\n\t},\n\t\"pos\": 7\n}]\n"
}
~~~

**Result 15**

~~~
Created /testbed/test/validator/samples/binding-input-type-dynamic/errors.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "/testbed/test/validator/samples/binding-input-type-dynamic-group/input.html",
 "content": "<input type='{{inputType}}' bind:group='foo' value='a'>\n"
}
~~~

**Result 16**

~~~
Created /testbed/test/validator/samples/binding-input-type-dynamic-group/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "/testbed/test/validator/samples/binding-input-type-dynamic-group/errors.json",
 "content": "[{\n\t\"message\": \"'type' attribute cannot be dynamic if input uses two-way binding\",\n\t\"loc\": {\n\t\t\"line\": 1,\n\t\t\"column\": 7\n\t},\n\t\"pos\": 7\n}]\n"
}
~~~

**Result 17**

~~~
Created /testbed/test/validator/samples/binding-input-type-dynamic-group/errors.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "/testbed/test/validator/samples/binding-input-type-boolean/input.html",
 "content": "<input type bind:value='foo'>\n"
}
~~~

**Result 18**

~~~
Created /testbed/test/validator/samples/binding-input-type-boolean/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "/testbed/test/validator/samples/binding-input-type-boolean/errors.json",
 "content": "[{\n\t\"message\": \"'type' attribute must be specified\",\n\t\"loc\": {\n\t\t\"line\": 1,\n\t\t\"column\": 7\n\t},\n\t\"pos\": 7\n}]\n"
}
~~~

**Result 19**

~~~
Created /testbed/test/validator/samples/binding-input-type-boolean/errors.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. create

~~~
{
 "path": "/testbed/test/validator/samples/binding-input-type-empty/input.html",
 "content": "<input type='' bind:value='foo'>\n"
}
~~~

**Result 20**

~~~
Created /testbed/test/validator/samples/binding-input-type-empty/input.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "/testbed/test/validator/samples/binding-input-type-empty/errors.json",
 "content": "[{\n\t\"message\": \"'type' attribute must be specified\",\n\t\"loc\": {\n\t\t\"line\": 1,\n\t\t\"column\": 7\n\t},\n\t\"pos\": 7\n}]\n"
}
~~~

**Result 21**

~~~
Created /testbed/test/validator/samples/binding-input-type-empty/errors.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts --require /tmp/h.js -g \"type\" 2>&1 | grep -v \"^ *at \" | tail -90 | cut -c1-200; sed -n 1,40p src/validate/index.ts; grep -n \"__value\" -B6 -A6 src/generators/dom/visitors/Element/Element.ts",
 "timeout_s": 600
}
~~~

**Result 22**

~~~
exit code 0, 5.0s
      + expected - actual

      -[]
      +[
      +  {
      +    "loc": {
      +      "column": 7
      +      "line": 1
      +    }
      +    "message": "'type' attribute cannot be dynamic if input uses two-way binding"
      +    "pos": 7
      +  }
      +]


  7) validate binding-input-type-dynamic-group:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  {
    loc: {
      column: 7,
      line: 1
    },
    message: "'type attribute cannot be dynamic",
    pos: 7
  }
]

should loosely deep-equal

[
  {
    loc: {
      column: 7,
      line: 1
    },
    message: "'type' attribute cannot be dynamic if input uses two-way binding",
    pos: 7
  }
]
      + expected - actual

           "loc": {
             "column": 7
             "line": 1
           }
      -    "message": "'type attribute cannot be dynamic"
      +    "message": "'type' attribute cannot be dynamic if input uses two-way binding"
           "pos": 7
         }
       ]


  8) validate binding-input-type-empty:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[]

should loosely deep-equal

[
  {
    loc: {
      column: 7,
      line: 1
    },
    message: "'type' attribute must be specified",
    pos: 7
  }
]
      + expected - actual

      -[]
      +[
      +  {
      +    "loc": {
      +      "column": 7
      +      "line": 1
      +    }
      +    "message": "'type' attribute must be specified"
      +    "pos": 7
      +  }
      +]




import validateJs from './js/index';
import validateHtml from './html/index';
import { getLocator, Location } from 'locate-character';
import getCodeFrame from '../utils/getCodeFrame';
import CompileError from '../utils/CompileError';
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
		this.filename = options !== undefined ? options.filename : undefined;

		this.onwarn = options !== undefined ? options.onwarn : undefined;

154-		!node.attributes.find(
155-			(attribute: Node) =>
156-				attribute.type === 'Attribute' && attribute.name === 'value'
157-		)
158-	) {
159-		// TODO check it's bound
160:		const statement = `${name}.__value = ${name}.textContent;`;
161-		node.initialUpdate = node.lateUpdate = statement;
162-	}
163-
164-	node.children.forEach((child: Node) => {
165-		visit(generator, block, childState, child);
166-	});

~~~

**Solver note**

~~~
Those tests fail for the expected reasons. I'm fixing `Attribute.ts` so only `bind:group`, which is the one binding that reads `__value`, decides whether it's used, with the static-type check moved into validation for two-way bindings.


~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/Element/Attribute.ts",
 "old": "\t\t\t\t/^(checkbox|radio)$/.test(getStaticAttributeValue(node, 'type'))));",
 "new": "\t\t\t\tnode.attributes.some(\n\t\t\t\t\t(attr: Node) => attr.type === 'Binding' && attr.name === 'group'\n\t\t\t\t)));"
}
~~~

**Result 23**

~~~
Edited /testbed/src/generators/dom/visitors/Element/Attribute.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/Element/Attribute.ts",
 "old": "import getStaticAttributeValue from './getStaticAttributeValue';\n",
 "new": ""
}
~~~

**Result 24**

~~~
Edited /testbed/src/generators/dom/visitors/Element/Attribute.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/Element/Binding.ts",
 "old": "\tconst type = getStaticAttributeValue(node, 'type');",
 "new": "\tconst type =\n\t\tnode.name === 'input' ? getStaticAttributeValue(node, 'type') : null;"
}
~~~

**Result 25**

~~~
Edited /testbed/src/generators/dom/visitors/Element/Binding.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/Element/Binding.ts",
 "old": " : 'text'; // TODO in validation, should throw if type attribute is not static",
 "new": " : 'text'; // validation ensures the type attribute is static"
}
~~~

**Result 26**

~~~
Edited /testbed/src/generators/dom/visitors/Element/Binding.ts (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/validate/html/validateElement.ts",
 "old": "\t\t\t\t\t\t`'value' is not a valid binding on <${node.name}> elements`,\n\t\t\t\t\t\tattribute.start\n\t\t\t\t\t);\n\t\t\t\t}\n",
 "new": "\t\t\t\t\t\t`'value' is not a valid binding on <${node.name}> elements`,\n\t\t\t\t\t\tattribute.start\n\t\t\t\t\t);\n\t\t\t\t}\n\n\t\t\t\t// the generated code depends on the type, so it must be known\n\t\t\t\tif (node.name === 'input') getType(validator, node);\n"
}
~~~

**Result 27**

~~~
Edited /testbed/src/validate/html/validateElement.ts (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/src/validate/html/validateElement.ts",
 "old": "\tif (attribute.value === true) {",
 "new": "\tif (attribute.value === true || attribute.value.length === 0) {"
}
~~~

**Result 28**

~~~
Edited /testbed/src/validate/html/validateElement.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/src/validate/html/validateElement.ts",
 "old": "\t\tvalidator.error(`'type attribute cannot be dynamic`, attribute.start);",
 "new": "\t\tvalidator.error(\n\t\t\t`'type' attribute cannot be dynamic if input uses two-way binding`,\n\t\t\tattribute.start\n\t\t);"
}
~~~

**Result 29**

~~~
Edited /testbed/src/validate/html/validateElement.ts (1 replacement(s)).
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -i \"error\\|warn\"; node /tmp/try.js; npx mocha --opts mocha.opts --require /tmp/h.js > /tmp/new.txt 2>&1; for f in base new; do grep -E \"passing|failing|^  [0-9]+\\) \" /tmp/$f.txt; done; echo NOHELPER; npx mocha --opts mocha.opts -g \"validate\" 2>&1 | grep -E \"passing|failing|^  [0-9]+\\) \"; git status --short; git diff src",
 "timeout_s": 600
}
~~~

**Result 30**

~~~
exit code 0, 44.6s
ERR <input type="" bind:value> => 'type' attribute must be specified {"line":1,"column":7}
ERR <input type bind:value> => 'type' attribute must be specified {"line":1,"column":7}
ERR <input type="" bind:checked> => 'type' attribute must be specified {"line":1,"column":7}
ERR <input type="{{x}}" bind:value> => 'type' attribute cannot be dynamic if input uses two-way binding {"line":1,"column":7}
ERR <input :type bind:value> => 'type' attribute cannot be dynamic if input uses two-way binding {"line":1,"column":7}
ERR <input type="{{x}}" bind:checked> => 'type' attribute cannot be dynamic if input uses two-way binding {"line":1,"column":7}
OK  <input type="{{x}}" value="{{y}}">
OK  <input type value="a">
OK  <input type="" value="a">
OK  <input type="{{x}}">
OK  <select type="{{x}}" bind:value></select>
OK  <video type="{{x}}" bind:paused></video>
OK  <textarea type="{{x}}" bind:value></textarea>
OK  <input type="checkbox" value="a" bind:checked>
  761 passing (27s)
  6 failing
  1) runtime binding-select (shared helpers:
  2) runtime binding-select (inline helpers:
  3) runtime window-binding-resize (shared helpers:
  4) runtime window-binding-resize (inline helpers:
  5) runtime window-event (shared helpers:
  6) runtime window-event (inline helpers:
  767 passing (21s)
  8 failing
  1) runtime attribute-dynamic-type (shared helpers:
  2) runtime attribute-dynamic-type (inline helpers:
  3) runtime binding-select (shared helpers:
  4) runtime binding-select (inline helpers:
  5) runtime window-binding-resize (shared helpers:
  6) runtime window-binding-resize (inline helpers:
  7) runtime window-event (shared helpers:
  8) runtime window-event (inline helpers:
NOHELPER
  53 passing (371ms)
  1 failing
  1) validate warns if options.name is not capitalised:
 M package-lock.json
 M package.json
 M src/generators/dom/visitors/Element/Attribute.ts
 M src/generators/dom/visitors/Element/Binding.ts
 M src/validate/html/validateElement.ts
 M yarn.lock
?? test/runtime/samples/attribute-dynamic-type-event-handler/
?? test/runtime/samples/attribute-dynamic-type/
?? test/validator/samples/binding-input-type-boolean/
?? test/validator/samples/binding-input-type-dynamic-group/
?? test/validator/samples/binding-input-type-dynamic/
?? test/validator/samples/binding-input-type-empty/
diff --git a/src/generators/dom/visitors/Element/Attribute.ts b/src/generators/dom/visitors/Element/Attribute.ts
index 7fbb733..4cf7974 100644
--- a/src/generators/dom/visitors/Element/Attribute.ts
+++ b/src/generators/dom/visitors/Element/Attribute.ts
@@ -1,6 +1,5 @@
 import attributeLookup from './lookup';
 import deindent from '../../../../utils/deindent';
-import getStaticAttributeValue from './getStaticAttributeValue';
 import { DomGenerator } from '../../index';
 import Block from '../../Block';
 import { Node } from '../../../../interfaces';
@@ -23,7 +22,9 @@ export default function visitAttribute(
        name === 'value' &&
        (node.name === 'option' || // TODO check it's actually bound
            (node.name === 'input' &&
-				/^(checkbox|radio)$/.test(getStaticAttributeValue(node, 'type'))));
+				node.attributes.some(
+					(attr: Node) => attr.type === 'Binding' && attr.name === 'group'
+				)));

    const propertyName = isIndirectlyBoundValue
        ? '__value'
diff --git a/src/generators/dom/visitors/Element/Binding.ts b/src/generators/dom/visitors/Element/Binding.ts
index fb7f72a..74d6d2c 100644
--- a/src/generators/dom/visitors/Element/Binding.ts
+++ b/src/generators/dom/visitors/Element/Binding.ts
@@ -45,7 +45,8 @@ export default function visitBinding(
        node.attributes.find(
            (attr: Node) => attr.name.toLowerCase() === 'multiple'
        ); // TODO use getStaticAttributeValue
-	const type = getStaticAttributeValue(node, 'type');
+	const type =
+		node.name === 'input' ? getStaticAttributeValue(node, 'type') : null;
    const bindingGroup = attribute.name === 'group'
        ? getBindingGroup(generator, attribute.value)
        : null;
@@ -201,7 +202,7 @@ function getBindingEventName(node: Node, attribute: Node) {
        const typeAttribute = node.attributes.find(
            (attr: Node) => attr.type === 'Attribute' && attr.name === 'type'
        );
-		const type = typeAttribute ? typeAttribute.value[0].data : 'text'; // TODO in validation, should throw if type attribute is not static
+		const type = typeAttribute ? typeAttribute.value[0].data : 'text'; // validation ensures the type attribute is static

        return type === 'checkbox' || type === 'radio' ? 'change' : 'input';
    }
diff --git a/src/validate/html/validateElement.ts b/src/validate/html/validateElement.ts
index 5ee8766..a5ba360 100644
--- a/src/validate/html/validateElement.ts
+++ b/src/validate/html/validateElement.ts
@@ -30,6 +30,9 @@ export default function validateElement(validator: Validator, node: Node) {
                        attribute.start
                    );
                }
+
+				// the generated code depends on the type, so it must be known
+				if (node.name === 'input') getType(validator, node);
            } else if (name === 'checked') {
                if (node.name !== 'input') {
                    validator.error(
@@ -139,12 +142,15 @@ function getType(validator: Validator, node: Node) {
    );
    if (!attribute) return null;

-	if (attribute.value === true) {
+	if (attribute.value === true || attribute.value.length === 0) {
        validator.error(`'type' attribute must be specified`, attribute.start);
    }

    if (attribute.value.length > 1 || attribute.value[0].type !== 'Text') {
-		validator.error(`'type attribute cannot be dynamic`, attribute.start);
+		validator.error(
+			`'type' attribute cannot be dynamic if input uses two-way binding`,
+			attribute.start
+		);
    }

    return attribute.value[0].data;

~~~

#### 31. bash

~~~
cd /testbed; npx mocha --opts mocha.opts --require /tmp/h.js -g "attribute-dynamic-type \(shared" 2>&1 | grep -A45 "1) runtime" | tail -60; node -e "
require('/tmp/h.js');console.log(require('./compiler/svelte.js').compile('<input type value=\"{{y}}\">').code.split('function create_main')[1].slice(0,900))"
~~~

**Result 31**

~~~
exit code 0, 3.7s
  1) runtime attribute-dynamic-type (shared helpers:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'text',
  'text',
  'text',
  'true',
  'text'
]

should loosely deep-equal

[
  'text',
  'text',
  'text',
  'text',
  'text'
]
      + expected - actual

       [
         "text"
         "text"
         "text"
      -  "true"
         "text"
      +  "text"
       ]

      at Object.test (test/runtime/samples/attribute-dynamic-type/_config.js:13:10)
      at test/runtime/index.js:200:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)



_fragment ( state, component ) {
	var input_value_value;

	var input = createElement( 'input' );
	input.type = true;
	input.value = input_value_value = state.y;

	return {
		mount: function ( target, anchor ) {
			insertNode( input, target, anchor );
		},

		update: function ( changed, state ) {
			if ( input_value_value !== ( input_value_value = state.y ) ) {
				input.value = input_value_value;
			}
		},

		unmount: function () {
			detachNode( input );
		},

		destroy: noop
	};
}

function SvelteComponent ( options ) {
	options = options || {};
	this._state = options.data || {};

	this._observers = {
		pre: Object.create( null ),
		post: Object.create( null )
	};

	this._handlers = Object.create( null );

	this._root = options._root || this;
	this._yield = options._yield;

	this._torndown = false;

	this._fragment = create_main_fragment( this._state, this );
	if ( options.target ) thi

~~~

**Solver note**

~~~
The one mismatch is in my own test: this old jsdom reports a valueless attribute as "true" rather than "text", so I'm dropping that row.


~~~

#### 32. edit

~~~
{
 "path": "/testbed/test/runtime/samples/attribute-dynamic-type/main.html",
 "old": "<input type value='{{inputValue}}'>\n",
 "new": ""
}
~~~

**Result 32**

~~~
Edited /testbed/test/runtime/samples/attribute-dynamic-type/main.html (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. create

~~~
{
 "path": "/testbed/test/runtime/samples/attribute-dynamic-type/_config.js",
 "content": "export default {\n\t'skip-ssr': true,\n\n\tdata: {\n\t\tinputType: 'text',\n\t\tprefix: 'te',\n\t\tinputValue: 42\n\t},\n\n\ttest ( assert, component, target ) {\n\t\tconst inputs = [ ...target.querySelectorAll( 'input' ) ];\n\n\t\tassert.deepEqual( inputs.map( x => x.type ), [ 'text', 'text', 'text', 'text' ] );\n\t\tassert.deepEqual( inputs.map( x => x.value ), [ '42', '42', 'static', '42' ] );\n\n\t\tcomponent.set({ inputType: 'checkbox', inputValue: 43 });\n\n\t\tassert.deepEqual( inputs.map( x => x.type ), [ 'checkbox', 'text', 'checkbox', 'text' ] );\n\t\tassert.deepEqual( inputs.map( x => x.value ), [ '43', '43', 'static', '43' ] );\n\t}\n};\n"
}
~~~

**Result 33**

~~~
/testbed/test/runtime/samples/attribute-dynamic-type/_config.js already exists. Use edit.
~~~

#### 34. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts --require /tmp/h.js 2>&1 | grep -E \"passing|failing|^  [0-9]+\\) \"; rm /tmp/h.js /tmp/try.js",
 "timeout_s": 600
}
~~~

**Result 34**

~~~
exit code 0, 31.0s
  767 passing (27s)
  8 failing
  1) runtime attribute-dynamic-type (shared helpers:
  2) runtime attribute-dynamic-type (inline helpers:
  3) runtime binding-select (shared helpers:
  4) runtime binding-select (inline helpers:
  5) runtime window-binding-resize (shared helpers:
  6) runtime window-binding-resize (inline helpers:
  7) runtime window-event (shared helpers:
  8) runtime window-event (inline helpers:

~~~

**Assistant**

~~~
`create` won't overwrite an existing file, so the config still has the old expectations. I'll edit it instead.
~~~

#### 35. edit

~~~
{
 "path": "/testbed/test/runtime/samples/attribute-dynamic-type/_config.js",
 "old": "\t\tassert.deepEqual( inputs.map( x => x.type ), [ 'text', 'text', 'text', 'text', 'text' ] );\n\t\tassert.deepEqual( inputs.map( x => x.value ), [ '42', '42', 'static', '42', '42' ] );\n\n\t\tcomponent.set({ inputType: 'checkbox', inputValue: 43 });\n\n\t\tassert.deepEqual( inputs.map( x => x.type ), [ 'checkbox', 'text', 'checkbox', 'text', 'text' ] );\n\t\tassert.deepEqual( inputs.map( x => x.value ), [ '43', '43', 'static', '43', '43' ] );",
 "new": "\t\tassert.deepEqual( inputs.map( x => x.type ), [ 'text', 'text', 'text', 'text' ] );\n\t\tassert.deepEqual( inputs.map( x => x.value ), [ '42', '42', 'static', '42' ] );\n\n\t\tcomponent.set({ inputType: 'checkbox', inputValue: 43 });\n\n\t\tassert.deepEqual( inputs.map( x => x.type ), [ 'checkbox', 'text', 'checkbox', 'text' ] );\n\t\tassert.deepEqual( inputs.map( x => x.value ), [ '43', '43', 'static', '43' ] );"
}
~~~

**Result 35**

~~~
Edited /testbed/test/runtime/samples/attribute-dynamic-type/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 36. bash

~~~
{
 "command": "cd /testbed; echo 'global.__makeTemplateObject = function (c, r) { c.raw = r; return c; };' > /tmp/h.js; npx mocha --opts mocha.opts --require /tmp/h.js 2>&1 | grep -E \"passing|failing|^  [0-9]+\\) \"; rm /tmp/h.js",
 "timeout_s": 600
}
~~~

**Result 36**

~~~
exit code 0, 26.8s
  769 passing (23s)
  6 failing
  1) runtime binding-select (shared helpers:
  2) runtime binding-select (inline helpers:
  3) runtime window-binding-resize (shared helpers:
  4) runtime window-binding-resize (inline helpers:
  5) runtime window-event (shared helpers:
  6) runtime window-event (inline helpers:

~~~

**Assistant**

~~~
`<input type="{{cond.field_type}}" value="{{cond.const}}" ...>` from the issue now compiles, and both the type and the value update when the data changes.

**Cause:** when an `<input>` had a `value` attribute, the compiler insisted on a static `type`, to decide whether it was a checkbox or radio that needed special handling. Only `bind:group` actually uses that handling.

**Changes in `src`:**
- **`Attribute.ts`**: the special value handling now depends on whether the input has `bind:group`, not on its `type`. This also fixes `<input type value="…">` and `<input type="" value="…">`, which failed with the same error.
- **`validateElement.ts`**: inputs with two-way binding still need a static `type`, because the generated code depends on it. `bind:value` is now checked during validation like `bind:checked` and `bind:group`, so the error includes a line and column. It reads `'type' attribute cannot be dynamic if input uses two-way binding`, replacing a message with a stray quote. An empty `type=""` on a bound input now reports `'type' attribute must be specified` instead of crashing.
- **`Binding.ts`**: `type` is only looked up on inputs, so a dynamic `type` on a bound `<select>`, `<textarea>` or `<video>` no longer throws.

**Tests:** I added runtime tests, including the issue's markup inside an `{{#each}}`, and validator tests for the binding errors. The full run has 769 passing and 6 failing. The same 6 failed before my change: `binding-select`, `window-binding-resize` and `window-event`, each in two variants.

**Build problem in this checkout:** the installed TypeScript 2.9.2 produces code that needs a helper (`__makeTemplateObject`), which the old rollup plugin leaves out. A plain `npm test` therefore fails almost every test that compiles a component, with or without this fix. I supplied the helper from a temporary file outside the repo to get the results above, and left the build setup alone.
~~~

Session completed.
