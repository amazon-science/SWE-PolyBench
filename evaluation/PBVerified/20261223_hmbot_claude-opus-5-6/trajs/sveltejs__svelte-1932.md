# sveltejs__svelte-1932

Local evaluation result: resolved.

Submitted patch SHA-256: `a07fe86e1349b65840e636be3481f3c71287c57d743a62bc4defecfa3ec7f6ea`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; cat package.json; grep -rn "\$\$props\|ExportNamed\|exports" src/compile --include=*.ts | head -60
~~~

#### 2. bash

~~~
cd /testbed; ls test test/js/samples; ls test/runtime/samples | grep -i "prop\|export\|semi\|declar"; grep -n "rewrite_props" -A190 src/compile/Component.ts | head -330
~~~

**Result 1**

~~~
exit code 0, 0.6s
fc0ef221 Merge pull request #1929 from sveltejs/gh-1914
18c2ae71 prevent false positive detection of events that can be made passive - fixes #1914
cd4f987f prevent annoying sidebar scrolling glitch
cfb6f52f Merge pull request #1925 from sveltejs/gh-1924
11e82709 Merge pull request #1923 from sveltejs/gh-1919
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.0.0-alpha12",
  "description": "The magical disappearing UI framework",
  "module": "index.mjs",
  "main": "index.js",
  "bin": {
    "svelte": "svelte"
  },
  "files": [
    "cli",
    "compiler.js",
    "register.js",
    "index.*",
    "internal.*",
    "store.*",
    "transition.*",
    "easing.*",
    "svelte",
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
    "build": "rollup -c",
    "prepare": "npm run build",
    "dev": "rollup -c -w",
    "pretest": "npm run build",
    "posttest": "agadoo src/internal/index.js",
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
    "@types/mocha": "^5.2.0",
    "@types/node": "^10.5.5",
    "acorn": "^5.4.1",
    "acorn-dynamic-import": "^3.0.0",
    "agadoo": "^1.0.1",
    "codecov": "^3.0.0",
    "css-tree": "1.0.0-alpha22",
    "eslint": "^5.3.0",
    "eslint-plugin-html": "^4.0.3",
    "eslint-plugin-import": "^2.11.0",
    "estree-walker": "^0.6.0",
    "is-reference": "^1.1.0",
    "jsdom": "^11.8.0",
    "kleur": "^3.0.0",
    "locate-character": "^2.0.5",
    "magic-string": "^0.25.0",
    "mocha": "^5.2.0",
    "nightmare": "^3.0.1",
    "node-resolve": "^1.3.3",
    "nyc": "^12.0.2",
    "prettier": "^1.12.1",
    "rollup": "^0.63.5",
    "rollup-plugin-commonjs": "^9.1.0",
    "rollup-plugin-json": "^3.0.0",
    "rollup-plugin-node-resolve": "^3.3.0",
    "rollup-plugin-replace": "^2.0.0",
    "rollup-plugin-typescript": "^0.8.1",
    "rollup-plugin-virtual": "^1.0.1",
    "rollup-watch": "^4.3.1",
    "sade": "^1.4.0",
    "sander": "^0.6.0",
    "shelljs": "^0.8.2",
    "source-map": "0.6",
    "source-map-support": "^0.5.4",
    "tiny-glob": "^0.2.1",
    "ts-node": "^7.0.0",
    "tslib": "^1.8.0",
    "typescript": "^3.0.1"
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
src/compile/render-ssr/index.ts:36:		user_code = `let { ${props.join(', ')} } = $$props;`
src/compile/render-ssr/index.ts:51:			return `if ($$props.${prop.as} === void 0 && $$bindings.${prop.as} && ${prop.name} !== void 0) $$bindings.${prop.as}(${prop.name});`;
src/compile/render-ssr/index.ts:97:		const ${name} = @create_ssr_component(($$result, $$props, $$bindings, $$slots) => {
src/compile/render-dom/index.ts:76:			$$props => {
src/compile/render-dom/index.ts:79:				@assign(${component.meta.props}, $$props);
src/compile/render-dom/index.ts:83:				`if ('${prop.as}' in $$props) $$invalidate('${prop.name}', ${prop.name} = $$props.${prop.as});`)}
src/compile/render-dom/index.ts:234:	if (component.props.length > 0 || component.has_reactive_assignments) args.push('$$props', '$$invalidate');
src/compile/render-dom/index.ts:282:			? `let { ${filtered_props.map(x => x.name === x.as ? x.as : `${x.as}: ${x.name}`).join(', ')} } = $$props;`
src/compile/wrapModule.ts:29:	module_exports: Export[],
src/compile/wrapModule.ts:35:		return esm(code, name, options, banner, sveltePath, internalPath, helpers, imports, module_exports, source);
src/compile/wrapModule.ts:38:	if (format === 'cjs') return cjs(code, name, banner, sveltePath, internalPath, helpers, imports, module_exports);
src/compile/wrapModule.ts:53:	module_exports: Export[],
src/compile/wrapModule.ts:82:		${module_exports.length > 0 && `export { ${module_exports.map(e => e.name === e.as ? e.name : `${e.name} as ${e.as}`).join(', ')} };`}`;
src/compile/wrapModule.ts:93:	module_exports: Export[]
src/compile/wrapModule.ts:127:	const exports = [`exports.default = ${name};`].concat(
src/compile/wrapModule.ts:128:		module_exports.map(x => `exports.${x.as} = ${x.name};`)
src/compile/wrapModule.ts:140:		${exports}`
src/compile/Component.ts:40:childKeys.ExportNamedDeclaration = ['declaration', 'specifiers'];
src/compile/Component.ts:74:	module_exports: Array<{ name: string, as: string }> = [];
src/compile/Component.ts:237:			this.module_exports,
src/compile/Component.ts:390:	extract_imports_and_exports(content, imports, exports) {
src/compile/Component.ts:401:			if (node.type === 'ExportNamedDeclaration') {
src/compile/Component.ts:406:								exports.push({ name, as: name });
src/compile/Component.ts:411:						exports.push({ name, as: name });
src/compile/Component.ts:418:						exports.push({
src/compile/Component.ts:501:		this.extract_imports_and_exports(script.content, this.imports, this.module_exports);
src/compile/Component.ts:539:		this.extract_imports_and_exports(script.content, this.imports, this.props);
src/compile/Component.ts:574:						let has_exports = false;
src/compile/Component.ts:575:						let has_only_exports = true;
src/compile/Component.ts:595:										code.appendLeft(declarator.end, ' = $$props');
src/compile/Component.ts:597:										code.overwrite(declarator.id.end, declarator.end, ' = $$props');
src/compile/Component.ts:604:									has_exports = true;
src/compile/Component.ts:606:									has_only_exports = false;
src/compile/Component.ts:611:						if (has_only_exports) {
src/compile/Component.ts:624:							if (has_exports) {
src/compile/Component.ts:633:					if (node.type !== 'ExportNamedDeclaration') {
src/compile/Component.ts:676:				code.prependRight(c, ' } = $$props');
src/compile/Component.ts:703:			if (node.type === 'ExportNamedDeclaration' && node.declaration && node.declaration.type === 'FunctionDeclaration') {
src/compile/Component.ts:716:			if (fn_declaration.type === 'ExportNamedDeclaration') {

~~~

**Result 2**

~~~
exit code 0, 0.3s
test:
cli
css
custom-elements
helpers.js
hydration
js
parser
preprocess
runtime
server-side-rendering
setup.js
sourcemaps
stats
store
test.js
validator

test/js/samples:
action
action-custom-event-handler
bind-width-height
collapses-text-around-comments
component-static
component-static-array
component-static-immutable
component-static-immutable2
computed-collapsed-if
css-media-query
css-shadow-dom-keyframes
debug-empty
debug-foo
debug-foo-bar-baz-things
debug-ssr-foo
deconflict-builtins
deconflict-globals
dev-warning-missing-data-computed
do-use-dataset
dont-use-dataset-in-legacy
dont-use-dataset-in-svg
dynamic-import
each-block-changed-check
each-block-keyed
each-block-keyed-animated
event-handler-no-passive
event-modifiers
head-no-whitespace
hoisted-const
if-block-no-update
if-block-simple
inline-style-optimized
inline-style-optimized-multiple
inline-style-optimized-url
inline-style-unoptimized
input-files
input-range
input-without-blowback-guard
instrumentation-script-if-no-block
instrumentation-script-x-equals-x
instrumentation-template-if-no-block
instrumentation-template-x-equals-x
legacy-input-type
media-bindings
non-imported-component
select-dynamic-value
setup-method
ssr-no-oncreate-etc
ssr-preserve-comments
svg-title
title
use-elements-as-anchors
window-binding-scroll
assignment-to-computed-property
each-block-keyed-non-prop
event-handler-modifier-stop-propagation
select-props
spread-own-props
store-auto-subscribe-in-reactive-declaration
store-prevent-user-declarations
svg-child-component-declared-namespace
svg-child-component-declared-namespace-shorthand
540:		this.rewrite_props();
541-		this.hoist_instance_declarations();
542-		this.extract_reactive_declarations();
543-		this.javascript = this.extract_javascript(script);
544-	}
545-
546:	rewrite_props() {
547-		const component = this;
548-		const { code, instance_scope, instance_scope_map: map, meta } = this;
549-		let scope = instance_scope;
550-
551-		// TODO we will probably end up wanting to use this elsewhere
552-		const exported = new Set();
553-		this.props.forEach(prop => {
554-			exported.add(prop.name);
555-		});
556-
557-		const coalesced_declarations = [];
558-		let current_group;
559-
560-		walk(this.instance_script.content, {
561-			enter(node, parent) {
562-				if (/Function/.test(node.type)) {
563-					current_group = null;
564-					return this.skip();
565-				}
566-
567-				if (map.has(node)) {
568-					scope = map.get(node);
569-				}
570-
571-				if (node.type === 'VariableDeclaration') {
572-					if (node.kind === 'var' || scope === instance_scope) {
573-						let has_meta_props = false;
574-						let has_exports = false;
575-						let has_only_exports = true;
576-
577-						node.declarations.forEach(declarator => {
578-							extractNames(declarator.id).forEach(name => {
579-								if (name === meta.props_object) {
580-									if (exported.has(name)) {
581-										component.error(declarator, {
582-											code: 'exported-meta-props',
583-											message: `Cannot export props binding`
584-										});
585-									}
586-
587-									if (declarator.id.type !== 'Identifier') {
588-										component.error(declarator, {
589-											code: 'todo',
590-											message: `props binding in destructured declaration is not yet supported`
591-										});
592-									}
593-
594-									if (declarator.id.end === declarator.end) {
595-										code.appendLeft(declarator.end, ' = $$props');
596-									} else {
597-										code.overwrite(declarator.id.end, declarator.end, ' = $$props');
598-									}
599-
600-									has_meta_props = true;
601-								}
602-
603-								if (exported.has(name)) {
604-									has_exports = true;
605-								} else {
606-									has_only_exports = false;
607-								}
608-							});
609-						});
610-
611-						if (has_only_exports) {
612-							if (current_group && current_group[current_group.length - 1].kind !== node.kind) {
613-								current_group = null;
614-							}
615-
616-							// rewrite as a group, later
617-							if (!current_group) {
618-								current_group = [];
619-								coalesced_declarations.push(current_group);
620-							}
621-
622-							current_group.push(node);
623-						} else {
624-							if (has_exports) {
625-								// rewrite in place
626-								throw new Error('TODO rewrite prop declaration in place');
627-							}
628-
629-							current_group = null;
630-						}
631-					}
632-				} else {
633-					if (node.type !== 'ExportNamedDeclaration') {
634-						if (!parent) current_group = null;
635-					}
636-				}
637-			},
638-
639-			leave(node) {
640-				if (map.has(node)) {
641-					scope = scope.parent;
642-				}
643-			}
644-		});
645-
646-		coalesced_declarations.forEach(group => {
647-			const kind = group[0].kind;
648-			let c = 0;
649-
650-			let combining = false;
651-
652-			group.forEach(node => {
653-				node.declarations.forEach(declarator => {
654-					const { id, init } = declarator;
655-
656-					if (id.type === 'Identifier') {
657-						const value = init
658-							? this.code.slice(id.start, init.end)
659-							: this.code.slice(id.start, id.end);
660-
661-						if (combining) {
662-							code.overwrite(c, id.start, ', ');
663-						} else {
664-							code.appendLeft(id.start, '{ ');
665-							combining = true;
666-						}
667-					} else {
668-						throw new Error('TODO destructured declarations');
669-					}
670-
671-					c = declarator.end;
672-				});
673-			});
674-
675-			if (combining) {
676-				code.prependRight(c, ' } = $$props');
677-			}
678-		});
679-	}
680-
681-	hoist_instance_declarations() {
682-		// we can safely hoist `const` declarations that are
683-		// initialised to literals, and functions that don't
684-		// reference instance variables other than other
685-		// hoistable functions. TODO others?
686-
687-		const { hoistable_names, hoistable_nodes } = this;
688-
689-		const top_level_function_declarations = new Map();
690-
691-		this.instance_script.content.body.forEach(node => {
692-			if (node.kind === 'const') { // TODO or let or var, if never reassigned in <script> or template
693-				if (node.declarations.every(d => d.init.type === 'Literal')) {
694-					node.declarations.forEach(d => {
695-						hoistable_names.add(d.id.name);
696-					});
697-
698-					hoistable_nodes.add(node);
699-					this.fully_hoisted.push(`[✂${node.start}-${node.end}✂]`);
700-				}
701-			}
702-
703-			if (node.type === 'ExportNamedDeclaration' && node.declaration && node.declaration.type === 'FunctionDeclaration') {
704-				top_level_function_declarations.set(node.declaration.id.name, node);
705-			}
706-
707-			if (node.type === 'FunctionDeclaration') {
708-				top_level_function_declarations.set(node.id.name, node);
709-			}
710-		});
711-
712-		const checked = new Set();
713-		let walking = new Set();
714-
715-		const is_hoistable = fn_declaration => {
716-			if (fn_declaration.type === 'ExportNamedDeclaration') {
717-				fn_declaration = fn_declaration.declaration;
718-			}
719-
720-			const instance_scope = this.instance_scope;
721-			let scope = this.instance_scope;
722-			let map = this.instance_scope_map;
723-
724-			let hoistable = true;
725-
726-			// handle cycles
727-			walking.add(fn_declaration);
728-
729-			walk(fn_declaration, {
730-				enter(node, parent) {
731-					if (map.has(node)) {
732-						scope = map.get(node);
733-					}
734-
735-					if (isReference(node, parent)) {
736-						const { name } = flattenReference(node);

~~~

#### 3. bash

~~~
cd /testbed; sed -n 30,48p src/compile/Component.ts; sed -n 200,260p src/compile/Component.ts; sed -n 380,546p src/compile/Component.ts; sed -n 735,1010p src/compile/Component.ts
~~~

**Result 3**

~~~
exit code 0, 0.4s
	immutable?: boolean;
	props?: string;
	props_object?: string;
};

// We need to tell estree-walker that it should always
// look for an `else` block, otherwise it might get
// the wrong idea about the shape of each/if blocks
childKeys.EachBlock = childKeys.IfBlock = ['children', 'else'];
childKeys.Attribute = ['value'];
childKeys.ExportNamedDeclaration = ['declaration', 'specifiers'];

export default class Component {
	stats: Stats;

	ast: Ast;
	source: string;
	code: MagicString;
	name: string;
		const { format = 'esm' } = options;

		const banner = `/* ${this.file ? `${this.file} ` : ``}generated by Svelte v${"__VERSION__"} */`;

		const helpers = new Set();

		// TODO use same regex for both
		result = result.replace(options.generate === 'ssr' ? /(@+|#+)(\w*(?:-\w*)?)/g : /(@+)(\w*(?:-\w*)?)/g, (match: string, sigil: string, name: string) => {
			if (sigil === '@') {
				if (name in internal) {
					if (options.dev && `${name}Dev` in internal) name = `${name}Dev`;
					helpers.add(name);
				}

				return this.alias(name);
			}

			return sigil.slice(1) + name;
		});

		const importedHelpers = Array.from(helpers)
			.sort()
			.map(name => {
				const alias = this.alias(name);
				return { name, alias };
			});

		const module = wrapModule(
			result,
			format,
			name,
			options,
			this.stats,
			banner,
			options.sveltePath,
			importedHelpers,
			this.imports,
			this.module_exports,
			this.source
		);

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
			message: warning.message,
			frame,
			start,
			end,
			pos: pos.start,
			filename: this.options.filename,
			toString: () => `${warning.message} (${start.line + 1}:${start.column})\n${frame}`,
		});
	}

	extract_imports_and_exports(content, imports, exports) {
		const { code } = this;

		content.body.forEach(node => {
			if (node.type === 'ExportDefaultDeclaration') {
				this.error(node, {
					code: `default-export`,
					message: `A component cannot have a default export`
				});
			}

			if (node.type === 'ExportNamedDeclaration') {
				if (node.declaration) {
					if (node.declaration.type === 'VariableDeclaration') {
						node.declaration.declarations.forEach(declarator => {
							extractNames(declarator.id).forEach(name => {
								exports.push({ name, as: name });
							});
						});
					} else {
						const { name } = node.declaration.id;
						exports.push({ name, as: name });
					}

					code.remove(node.start, node.declaration.start);
				} else {
					removeNode(code, content.start, content.end, content.body, node);
					node.specifiers.forEach(specifier => {
						exports.push({
							name: specifier.local.name,
							as: specifier.exported.name
						});
					});
				}
			}

			// imports need to be hoisted out of the IIFE
			else if (node.type === 'ImportDeclaration') {
				removeNode(code, content.start, content.end, content.body, node);
				imports.push(node);

				node.specifiers.forEach((specifier: Node) => {
					if (specifier.local.name[0] === '$') {
						this.error(specifier.local, {
							code: 'illegal-declaration',
							message: `The $ prefix is reserved, and cannot be used for variable and import names`
						});
					}

					this.userVars.add(specifier.local.name);
					this.imported_declarations.add(specifier.local.name);
				});
			}
		});
	}

	extract_javascript(script) {
		const nodes_to_include = script.content.body.filter(node => {
			if (this.hoistable_nodes.has(node)) return false;
			if (this.reactive_declaration_nodes.has(node)) return false;
			if (node.type === 'ImportDeclaration') return false;
			if (node.type === 'ExportDeclaration' && node.specifiers.length > 0) return false;
			return true;
		});

		if (nodes_to_include.length === 0) return null;

		let a = script.content.start;
		while (/\s/.test(this.source[a])) a += 1;

		let b = a;

		let result = '';

		script.content.body.forEach((node, i) => {
			if (this.hoistable_nodes.has(node) || this.reactive_declaration_nodes.has(node)) {
				if (a !== b) result += `[✂${a}-${b}✂]`;
				a = node.end;
			}

			b = node.end;
		});

		// while (/\s/.test(this.source[a - 1])) a -= 1;

		b = script.content.end;
		while (/\s/.test(this.source[b - 1])) b -= 1;

		if (a < b) result += `[✂${a}-${b}✂]`;

		return result || null;
	}

	walk_module_js() {
		const script = this.module_script;
		if (!script) return;

		this.addSourcemapLocations(script.content);

		let { scope } = createScopes(script.content);
		this.module_scope = scope;

		scope.declarations.forEach((node, name) => {
			if (name[0] === '$') {
				this.error(node, {
					code: 'illegal-declaration',
					message: `The $ prefix is reserved, and cannot be used for variable and import names`
				});
			}
		});

		this.extract_imports_and_exports(script.content, this.imports, this.module_exports);
		remove_indentation(this.code, script.content);
		this.module_javascript = this.extract_javascript(script);
	}

	walk_instance_js() {
		const script = this.instance_script;
		if (!script) return;

		this.addSourcemapLocations(script.content);

		let { scope: instance_scope, map, globals } = createScopes(script.content);
		this.instance_scope = instance_scope;
		this.instance_scope_map = map;

		instance_scope.declarations.forEach((node, name) => {
			if (name[0] === '$') {
				this.error(node, {
					code: 'illegal-declaration',
					message: `The $ prefix is reserved, and cannot be used for variable and import names`
				});
			}
		});

		instance_scope.declarations.forEach((node, name) => {
			this.userVars.add(name);
			this.declarations.push(name);

			this.node_for_declaration.set(name, node);
		});

		this.writable_declarations = instance_scope.writable_declarations;
		this.initialised_declarations = instance_scope.initialised_declarations;

		globals.forEach(name => {
			this.userVars.add(name);
		});

		this.extract_imports_and_exports(script.content, this.imports, this.props);
		this.rewrite_props();
		this.hoist_instance_declarations();
		this.extract_reactive_declarations();
		this.javascript = this.extract_javascript(script);
	}

	rewrite_props() {
					if (isReference(node, parent)) {
						const { name } = flattenReference(node);
						const owner = scope.findOwner(name);

						if (owner === instance_scope) {
							if (name === fn_declaration.id.name) return;
							if (hoistable_names.has(name)) return;

							if (top_level_function_declarations.has(name)) {
								const other_declaration = top_level_function_declarations.get(name);

								if (walking.has(other_declaration)) {
									hoistable = false;
								} else if (!is_hoistable(other_declaration)) {
									hoistable = false;
								}
							}

							else {
								hoistable = false;
							}
						}

						this.skip();
					}
				},

				leave(node) {
					if (map.has(node)) {
						scope = scope.parent;
					}
				}
			});

			checked.add(fn_declaration);
			walking.delete(fn_declaration);

			return hoistable;
		};

		for (const [name, node] of top_level_function_declarations) {
			if (!checked.has(node) && is_hoistable(node)) {
				hoistable_names.add(name);
				hoistable_nodes.add(node);

				remove_indentation(this.code, node);

				this.fully_hoisted.push(`[✂${node.start}-${node.end}✂]`);
			}
		}
	}

	extract_reactive_declarations() {
		const component = this;

		const unsorted_reactive_declarations = [];

		this.instance_script.content.body.forEach(node => {
			if (node.type === 'LabeledStatement' && node.label.name === '$') {
				this.reactive_declaration_nodes.add(node);

				const assignees = new Set();
				const dependencies = new Set();

				let scope = this.instance_scope;
				let map = this.instance_scope_map;

				walk(node.body, {
					enter(node, parent) {
						if (map.has(node)) {
							scope = map.get(node);
						}

						if (parent && parent.type === 'AssignmentExpression' && node === parent.left) {
							return this.skip();
						}

						if (node.type === 'AssignmentExpression') {
							assignees.add(getObject(node.left).name);
						} else if (node.type === 'UpdateExpression') {
							assignees.add(getObject(node.argument).name);
							this.skip();
						} else if (isReference(node, parent)) {
							const object = getObject(node);
							const { name } = object;

							if (component.declarations.indexOf(name) !== -1) {
								dependencies.add(name);
							} else if (name[0] === '$') {
								component.warn_if_undefined(object, null);

								// cheeky hack
								component.template_references.add(name);
								dependencies.add(name);
							}

							this.skip();
						}
					},

					leave(node) {
						if (map.has(node)) {
							scope = scope.parent;
						}
					}
				});

				add_indentation(this.code, node.body, 2);

				unsorted_reactive_declarations.push({
					assignees,
					dependencies,
					node,
					snippet: node.body.type === 'BlockStatement'
						? `[✂${node.body.start}-${node.end}✂]`
						: deindent`
							{
								[✂${node.body.start}-${node.end}✂]
							}`
				});
			}
		});

		const lookup = new Map();
		let seen;

		unsorted_reactive_declarations.forEach(declaration => {
			declaration.assignees.forEach(name => {
				if (!lookup.has(name)) {
					lookup.set(name, []);
				}

				// TODO warn or error if a name is assigned to in
				// multiple reactive declarations?
				lookup.get(name).push(declaration);
			});
		});

		const add_declaration = declaration => {
			if (seen.has(declaration)) {
				this.error(declaration.node, {
					code: 'cyclical-reactive-declaration',
					message: 'Cyclical dependency detected'
				});
			}

			seen.add(declaration);

			if (declaration.dependencies.size === 0) {
				this.error(declaration.node, {
					code: 'invalid-reactive-declaration',
					message: 'Invalid reactive declaration — must depend on local state'
				});
			}

			declaration.dependencies.forEach(name => {
				if (declaration.assignees.has(name)) return;
				const earlier_declarations = lookup.get(name);
				if (earlier_declarations) earlier_declarations.forEach(declaration => {
					if (this.reactive_declarations.indexOf(declaration) === -1) {
						add_declaration(declaration);
					}
				});
			});

			this.reactive_declarations.push(declaration);
		};

		unsorted_reactive_declarations.forEach(declaration => {
			seen = new Set();
			add_declaration(declaration);
		});
	}

	qualify(name) {
		if (this.hoistable_names.has(name)) return name;
		if (this.imported_declarations.has(name)) return name;
		if (this.declarations.indexOf(name) === -1) return name;

		this.template_references.add(name); // TODO we can probably remove most other occurrences of this
		return `ctx.${name}`;
	}

	warn_if_undefined(node, template_scope: TemplateScope, allow_implicit?: boolean) {
		let { name } = node;

		if (name[0] === '$') {
			name = name.slice(1);
			this.has_reactive_assignments = true;
		}

		if (allow_implicit && !this.instance_script) return;
		if (this.instance_scope && this.instance_scope.declarations.has(name)) return;
		if (this.module_scope && this.module_scope.declarations.has(name)) return;
		if (template_scope && template_scope.names.has(name)) return;
		if (globalWhitelist.has(name)) return;

		this.warn(node, {
			code: 'missing-declaration',
			message: `'${name}' is not defined`
		});
	}

	get_context(script) {
		const context = script.attributes.find(attribute => attribute.name === 'context');
		if (!context) return 'default';

		if (context.value.length !== 1 || context.value[0].type !== 'Text') {
			this.error(script, {
				code: 'invalid-script',
				message: `context attribute must be static`
			});
		}

		const value = context.value[0].data;

		if (value !== 'module') {
			this.error(context, {
				code: `invalid-script`,
				message: `If the context attribute is supplied, its value must be "module"`
			});
		}

		return value;
	}
}

function process_meta(component, nodes) {
	const meta: Meta = {};
	const node = nodes.find(node => node.name === 'svelte:meta');

	function get_value(attribute, message) {
		const { name, value } = attribute;

		if (value.length > 1 || (value[0] && value[0].type !== 'Text')) {
			component.error(attribute, {
				code: `invalid-${name}-attribute`,
				message
			});
		}

		return value[0] ? value[0].data : true;
	}

	if (node) {
		node.attributes.forEach(attribute => {
			if (attribute.type === 'Attribute') {
				const { name } = attribute;

				switch (name) {
					case 'tag':
						const tag = get_value(attribute, `'tag' must be a string literal`);

						if (!/^[a-zA-Z][a-zA-Z0-9]*-[a-zA-Z0-9-]+$/.test(tag)) {
							component.error(attribute, {
								code: `invalid-tag-property`,
								message: `tag name must be two or more words joined by the '-' character`
							});
						}

						meta.tag = tag;
						break;

					case 'namespace':
						const ns = get_value(attribute, `The 'namespace' attribute must be a string literal representing a valid namespace`);

						if (validNamespaces.indexOf(ns) === -1) {
							const match = fuzzymatch(ns, validNamespaces);
							if (match) {
								component.error(attribute, {
									code: `invalid-namespace-property`,
									message: `Invalid namespace '${ns}' (did you mean '${match}'?)`
								});
							} else {
								component.error(attribute, {
									code: `invalid-namespace-property`,

~~~

#### 4. bash

~~~
cd /testbed; git log -S'coalesced_declarations' --stat --oneline | head -80; sed -n 1,140p test/js/index.js; cat mocha.opts; ls *.js; cat test/test.js; cat src/compile/render-ssr/index.ts; sed -n 60,420p src/compile/render-dom/index.ts; git log --oneline -12 --stat -- src/compile/Component.ts | head -120
~~~

**Result 4**

~~~
exit code 0, 1.1s
f45e2b70 Implement reactive assignments (#1839)
 src/compile/Component.ts | 1241 ++++++++++++++++++++++++----------------------
 1 file changed, 661 insertions(+), 580 deletions(-)
import * as assert from "assert";
import * as fs from "fs";
import * as path from "path";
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

			const input = fs.readFileSync(`${dir}/input.html`, "utf-8").replace(/\s+$/, "");

			let actual;

			try {
				const options = Object.assign(config.options || {}, {
					shared: true
				});

				actual = svelte.compile(input, options).js.code.replace(/generated by Svelte v\d+\.\d+\.\d+(-\w+)?/, 'generated by Svelte vX.Y.Z');
			} catch (err) {
				console.log(err.frame);
				throw err;
			}

			const output = `${dir}/_actual.js`;
			fs.writeFileSync(output, actual);

			const expected = fs.readFileSync(`${dir}/expected.js`, "utf-8");

			assert.equal(
				actual.trim().replace(/^[ \t]+$/gm, ""),
				expected.trim().replace(/^[ \t]+$/gm, "")
			);
		});
	});
});
test/test.jscompiler.js
easing.js
index.js
internal.js
register.js
rollup.config.js
store.js
transition.js
const glob = require("tiny-glob/sync.js");

require("./setup");

glob("*/index.js", { cwd: "test" }).forEach(function(file) {
	require("./" + file);
});import deindent from '../../utils/deindent';
import Component from '../Component';
import { CompileOptions } from '../../interfaces';
import { stringify } from '../../utils/stringify';
import Renderer from './Renderer';

export default function ssr(
	component: Component,
	options: CompileOptions
) {
	const renderer = new Renderer();

	const { name } = component;

	// create $$render function
	renderer.render(trim(component.fragment.children), Object.assign({
		locate: component.locate
	}, options));

	// TODO concatenate CSS maps
	const css = options.customElement ?
		{ code: null, map: null } :
		component.stylesheet.render(options.filename, true);

	let user_code;

	if (component.javascript) {
		user_code = component.javascript;
	} else if (component.ast.js.length === 0 && component.props.length > 0) {
		const props = component.props.map(prop => {
			return prop.as === prop.name
				? prop.as
				: `${prop.as}: ${prop.name}`
		});

		user_code = `let { ${props.join(', ')} } = $$props;`
	}

	const reactive_stores = Array.from(component.template_references).filter(n => n[0] === '$');
	const reactive_store_values = reactive_stores.map(name => {
		const assignment = `const ${name} = @get_store_value(${name.slice(1)});`;

		return component.options.dev
			? `@validate_store(${name.slice(1)}, '${name.slice(1)}'); ${assignment}`
			: assignment;
	});

	// TODO only do this for props with a default value
	const parent_bindings = component.javascript
		? component.props.map(prop => {
			return `if ($$props.${prop.as} === void 0 && $$bindings.${prop.as} && ${prop.name} !== void 0) $$bindings.${prop.as}(${prop.name});`;
		})
		: [];

	const main = renderer.has_bindings
		? deindent`
			let $$settled;
			let $$rendered;

			do {
				$$settled = true;

				${reactive_store_values}

				${component.reactive_declarations.map(d => d.snippet)}

				$$rendered = \`${renderer.code}\`;
			} while (!$$settled);

			return $$rendered;
		`
		: deindent`
			${reactive_store_values}

			${component.reactive_declarations.map(d => d.snippet)}

			return \`${renderer.code}\`;`;

	const blocks = [
		user_code,
		parent_bindings.join('\n'),
		css.code && `$$result.css.add(#css);`,
		main
	].filter(Boolean);

	return (deindent`
		${css.code && deindent`
		const #css = {
			code: ${css.code ? stringify(css.code) : `''`},
			map: ${css.map ? stringify(css.map.toString()) : 'null'}
		};`}

		${component.module_javascript}

		${component.fully_hoisted.length > 0 && component.fully_hoisted.join('\n\n')}

		const ${name} = @create_ssr_component(($$result, $$props, $$bindings, $$slots) => {
			${blocks.join('\n\n')}
		});
	`).trim();
}

function trim(nodes) {
	let start = 0;
	for (; start < nodes.length; start += 1) {
		const node = nodes[start];
		if (node.type !== 'Text') break;

		node.data = node.data.replace(/^\s+/, '');
		if (node.data) break;
	}

	let end = nodes.length;
	for (; end > start; end -= 1) {
		const node = nodes[end - 1];
		if (node.type !== 'Text') break;

		node.data = node.data.replace(/\s+$/, '');
		if (node.data) break;
	}

	return nodes.slice(start, end);
}
			'throw new Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");'
		);
	}

	// TODO injecting CSS this way is kinda dirty. Maybe it should be an
	// explicit opt-in, or something?
	const should_add_css = (
		!options.customElement &&
		component.stylesheet.hasStyles &&
		options.css !== false
	);

	const props = component.props.filter(x => component.writable_declarations.has(x.name));

	const set = component.meta.props || props.length > 0
		? deindent`
			$$props => {
				${component.meta.props && deindent`
				if (!${component.meta.props}) ${component.meta.props} = {};
				@assign(${component.meta.props}, $$props);
				$$invalidate('${component.meta.props_object}', ${component.meta.props_object});
				`}
				${props.map(prop =>
				`if ('${prop.as}' in $$props) $$invalidate('${prop.name}', ${prop.name} = $$props.${prop.as});`)}
			}
		`
		: null;

	const body = [];

	const not_equal = component.options.immutable ? `@not_equal` : `@safe_not_equal`;
	let dev_props_check;

	component.props.forEach(x => {
		if (component.imported_declarations.has(x.name) || component.hoistable_names.has(x.name)) {
			body.push(deindent`
				get ${x.as}() {
					return ${x.name};
				}
			`);
		} else {
			body.push(deindent`
				get ${x.as}() {
					return this.$$.ctx.${x.name};
				}
			`);
		}

		if (component.writable_declarations.has(x.as) && !renderer.readonly.has(x.as)) {
			body.push(deindent`
				set ${x.as}(${x.name}) {
					this.$set({ ${x.name} });
					@flush();
				}
			`);
		} else if (component.options.dev) {
			body.push(deindent`
				set ${x.as}(value) {
					throw new Error("<${component.tag}>: Cannot set read-only property '${x.as}'");
				}
			`);
		}
	});

	if (component.options.dev) {
		// TODO check no uunexpected props were passed, as well as
		// checking that expected ones were passed
		const expected = component.props
			.map(x => x.name)
			.filter(name => !component.initialised_declarations.has(name));

		if (expected.length) {
			dev_props_check = deindent`
				const { ctx } = this.$$;
				const props = ${options.customElement ? `this.attributes` : `options.props || {}`};
				${expected.map(name => deindent`
				if (ctx.${name} === undefined && !('${name}' in props)) {
					console.warn("<${component.tag}> was created without expected prop '${name}'");
				}`)}
			`;
		}
	}

	// instrument assignments
	if (component.instance_script) {
		let scope = component.instance_scope;
		let map = component.instance_scope_map;

		let pending_assignments = new Set();

		walk(component.instance_script.content, {
			enter: (node, parent) => {
				if (map.has(node)) {
					scope = map.get(node);
				}
			},

			leave(node, parent) {
				if (map.has(node)) {
					scope = scope.parent;
				}

				if (node.type === 'AssignmentExpression') {
					const names = node.left.type === 'MemberExpression'
						? [getObject(node.left).name]
						: extractNames(node.left);

					if (node.operator === '=' && nodes_match(node.left, node.right)) {
						const dirty = names.filter(name => {
							return scope.findOwner(name) === component.instance_scope;
						});

						if (dirty.length) component.has_reactive_assignments = true;

						code.overwrite(node.start, node.end, dirty.map(n => `$$invalidate('${n}', ${n})`).join('; '));
					} else {
						names.forEach(name => {
							if (scope.findOwner(name) === component.instance_scope) {
								pending_assignments.add(name);
								component.has_reactive_assignments = true;
							}
						});
					}
				}

				else if (node.type === 'UpdateExpression') {
					const { name } = getObject(node.argument);

					if (scope.findOwner(name) === component.instance_scope) {
						pending_assignments.add(name);
						component.has_reactive_assignments = true;
					}
				}

				if (pending_assignments.size > 0) {
					if (node.type === 'ArrowFunctionExpression') {
						const insert = [...pending_assignments].map(name => `$$invalidate('${name}', ${name})`).join(';');
						pending_assignments = new Set();

						code.prependRight(node.body.start, `{ const $$result = `);
						code.appendLeft(node.body.end, `; ${insert}; return $$result; }`);

						pending_assignments = new Set();
					}

					else if (/Statement/.test(node.type)) {
						const insert = [...pending_assignments].map(name => `$$invalidate('${name}', ${name})`).join('; ');

						if (/^(Break|Continue|Return)Statement/.test(node.type)) {
							if (node.argument) {
								code.overwrite(node.start, node.argument.start, `var $$result = `);
								code.appendLeft(node.argument.end, `; ${insert}; return $$result`);
							} else {
								code.prependRight(node.start, `${insert}; `);
							}
						} else if (parent && /(If|For(In|Of)?|While)Statement/.test(parent.type) && node.type !== 'BlockStatement') {
							code.prependRight(node.start, '{ ');
							code.appendLeft(node.end, `${code.original[node.end - 1] === ';' ? '' : ';'} ${insert}; }`);
						} else {
							code.appendLeft(node.end, `${code.original[node.end - 1] === ';' ? '' : ';'} ${insert};`);
						}

						pending_assignments = new Set();
					}
				}
			}
		});

		if (pending_assignments.size > 0) {
			throw new Error(`TODO this should not happen!`);
		}
	}

	const args = ['$$self'];
	if (component.props.length > 0 || component.has_reactive_assignments) args.push('$$props', '$$invalidate');

	builder.addBlock(deindent`
		function create_fragment(${component.alias('component')}, ctx) {
			${block.getContents()}
		}

		${component.module_javascript}

		${component.fully_hoisted.length > 0 && component.fully_hoisted.join('\n\n')}
	`);

	const filtered_declarations = component.declarations.filter(name => {
		if (component.hoistable_names.has(name)) return false;
		if (component.imported_declarations.has(name)) return false;
		if (component.props.find(p => p.as === name)) return true;
		return component.template_references.has(name);
	});

	const filtered_props = component.props.filter(prop => {
		if (component.hoistable_names.has(prop.name)) return false;
		if (component.imported_declarations.has(prop.name)) return false;
		return true;
	});

	const reactive_stores = Array.from(component.template_references).filter(n => n[0] === '$');
	filtered_declarations.push(...reactive_stores);

	const has_definition = (
		component.javascript ||
		filtered_props.length > 0 ||
		component.partly_hoisted.length > 0 ||
		filtered_declarations.length > 0 ||
		reactive_stores.length > 0 ||
		component.reactive_declarations.length > 0
	);

	const definition = has_definition
		? component.alias('instance')
		: '@identity';

	const all_reactive_dependencies = new Set();
	component.reactive_declarations.forEach(d => {
		addToSet(all_reactive_dependencies, d.dependencies);
	});

	const user_code = component.javascript || (
		component.ast.js.length === 0 && filtered_props.length > 0
			? `let { ${filtered_props.map(x => x.name === x.as ? x.as : `${x.as}: ${x.name}`).join(', ')} } = $$props;`
			: null
	);

	const reactive_store_subscriptions = reactive_stores.length > 0 && reactive_stores
		.map(name => deindent`
			let ${name};
			${component.options.dev && `@validate_store(${name.slice(1)}, '${name.slice(1)}');`}
			$$self.$$.on_destroy.push(${name.slice(1)}.subscribe($$value => { ${name} = $$value; $$invalidate('${name}', ${name}); }));
		`)
		.join('\n\n');

	if (has_definition) {
		builder.addBlock(deindent`
			function ${definition}(${args.join(', ')}) {
				${user_code}

				${component.partly_hoisted.length > 0 && component.partly_hoisted.join('\n\n')}

				${reactive_store_subscriptions}

				${set && `$$self.$set = ${set};`}

				${component.reactive_declarations.length > 0 && deindent`
				$$self.$$.update = ($$dirty = { ${Array.from(all_reactive_dependencies).map(n => `${n}: 1`).join(', ')} }) => {
					${component.reactive_declarations.map(d => deindent`
					if (${Array.from(d.dependencies).map(n => `$$dirty.${n}`).join(' || ')}) ${d.snippet}`)}
				};
				`}

				return ${stringifyProps(filtered_declarations)};
			}
		`);
	}

	if (options.customElement) {
		builder.addBlock(deindent`
			class ${name} extends @SvelteElement {
				constructor(options) {
					super();

					${css.code && `this.shadowRoot.innerHTML = \`<style>${escape(css.code, { onlyEscapeAtSymbol: true }).replace(/\\/g, '\\\\')}${options.dev ? `\n/*# sourceMappingURL=${css.map.toUrl()} */` : ''}</style>\`;`}

					@init(this, { target: this.shadowRoot }, ${definition}, create_fragment, ${not_equal});

					${dev_props_check}

					if (options) {
						if (options.target) {
							@insert(options.target, this, options.anchor);
						}

						${(component.props.length > 0 || component.meta.props) && deindent`
						if (options.props) {
							this.$set(options.props);
							@flush();
						}`}
					}
				}

				static get observedAttributes() {
					return ${JSON.stringify(component.props.map(x => x.as))};
				}

				${body.length > 0 && body.join('\n\n')}
			}

			customElements.define("${component.tag}", ${name});
		`);
	} else {
		const superclass = options.dev ? 'SvelteComponentDev' : 'SvelteComponent';

		builder.addBlock(deindent`
			class ${name} extends @${superclass} {
				constructor(options) {
					super(${options.dev && `options`});
					${should_add_css && `if (!document.getElementById("${component.stylesheet.id}-style")) @add_css();`}
					@init(this, options, ${definition}, create_fragment, ${not_equal});

					${dev_props_check}
				}

				${body.length > 0 && body.join('\n\n')}
			}
		`);
	}

	return builder.toString();
}
88c67407 always use stats.warn instead of options.onwarn - fixes #1918
 src/compile/Component.ts | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
29052aba Bring svelte.technology source into main repo
 src/compile/Component.ts | 1 +
 1 file changed, 1 insertion(+)
f991a41d store auto-subscriptions
 src/compile/Component.ts | 45 +++++++++++++++++++++++++++++++++++++++++----
 1 file changed, 41 insertions(+), 4 deletions(-)
48f1f6b4 implement `bind:this`
 src/compile/Component.ts | 1 -
 1 file changed, 1 deletion(-)
f45e2b70 Implement reactive assignments (#1839)
 src/compile/Component.ts | 1241 ++++++++++++++++++++++++----------------------
 1 file changed, 661 insertions(+), 580 deletions(-)
e0fe3132 move render logic into separate phase (#1678)
 src/compile/Component.ts | 25 ++++++++-----------------
 1 file changed, 8 insertions(+), 17 deletions(-)
945134bc warn on unused helpers - fixes #1704
 src/compile/Component.ts | 3 +--
 1 file changed, 1 insertion(+), 2 deletions(-)
9031c169 [WIP] Refactor, change where validation occurs (#1721)
 src/compile/Component.ts | 947 +++++++++++++++++++++++++++++++++++++++++++++++
 1 file changed, 947 insertions(+)

~~~

#### 5. bash

~~~
cd /testbed; sed -n 44,200p src/compile/Component.ts; sed -n 255,330p src/compile/Component.ts; cat src/utils/removeNode.ts src/utils/remove_indentation.ts src/utils/indentation.ts; ls src/utils; git diff package.json; cat mocha.opts; sed -n 1,60p src/compile/render-dom/index.ts
~~~

**Result 5**

~~~
exit code 0, 0.4s

	ast: Ast;
	source: string;
	code: MagicString;
	name: string;
	options: CompileOptions;
	fragment: Fragment;
	module_scope: Scope;
	instance_scope: Scope;
	instance_scope_map: WeakMap<Node, Scope>;

	meta: Meta;
	namespace: string;
	tag: string;

	instance_script: Node;
	module_script: Node;

	imports: Node[] = [];
	module_javascript: string;
	javascript: string;

	declarations: string[] = [];
	props: Array<{ name: string, as: string }> = [];
	writable_declarations: Set<string> = new Set();
	initialised_declarations: Set<string> = new Set();
	imported_declarations: Set<string> = new Set();
	hoistable_names: Set<string> = new Set();
	hoistable_nodes: Set<Node> = new Set();
	node_for_declaration: Map<string, Node> = new Map();
	module_exports: Array<{ name: string, as: string }> = [];
	partly_hoisted: string[] = [];
	fully_hoisted: string[] = [];
	reactive_declarations: Array<{ assignees: Set<string>, dependencies: Set<string>, snippet: string }> = [];
	reactive_declaration_nodes: Set<Node> = new Set();
	has_reactive_assignments = false;

	indirectDependencies: Map<string, Set<string>> = new Map();
	template_references: Set<string> = new Set();

	file: string;
	locate: (c: number) => { line: number, column: number };

	// TODO this does the same as component.locate! remove one or the other
	locator: (search: number, startIndex?: number) => {
		line: number,
		column: number
	};

	stylesheet: Stylesheet;

	userVars: Set<string> = new Set();
	aliases: Map<string, string> = new Map();
	usedNames: Set<string> = new Set();

	constructor(
		ast: Ast,
		source: string,
		name: string,
		options: CompileOptions,
		stats: Stats
	) {
		this.name = this.getUniqueName(name);

		this.stats = stats;
		this.ast = ast;
		this.source = source;
		this.options = options;

		this.file = options.filename && (
			typeof process !== 'undefined' ? options.filename.replace(process.cwd(), '').replace(/^[\/\\]/, '') : options.filename
		);
		this.locate = getLocator(this.source);

		this.code = new MagicString(source);

		// styles
		this.stylesheet = new Stylesheet(source, ast, options.filename, options.dev);
		this.stylesheet.validate(this);

		const module_scripts = ast.js.filter(script => this.get_context(script) === 'module');
		const instance_scripts = ast.js.filter(script => this.get_context(script) === 'default');

		if (module_scripts.length > 1) {
			this.error(module_scripts[1], {
				code: `invalid-script`,
				message: `A component can only have one <script context="module"> element`
			});
		}

		if (instance_scripts.length > 1) {
			this.error(instance_scripts[1], {
				code: `invalid-script`,
				message: `A component can only have one instance-level <script> element`
			});
		}

		this.module_script = module_scripts[0];
		this.instance_script = instance_scripts[0];

		this.meta = process_meta(this, this.ast.html.children);
		this.namespace = namespaces[this.meta.namespace] || this.meta.namespace;

		if (this.meta.props) {
			this.has_reactive_assignments = true;
		}

		if (options.customElement === true && !this.meta.tag) {
			throw new Error(`No tag name specified`); // TODO better error
		}

		this.tag = options.customElement
			? options.customElement === true
				? this.meta.tag
				: <string>options.customElement
			: this.name;

		this.walk_module_js();
		this.walk_instance_js();

		this.fragment = new Fragment(this, ast.html);
		if (!options.customElement) this.stylesheet.reify();

		this.stylesheet.warnOnUnusedSelectors(stats);

		if (!this.instance_script) {
			const props = [...this.template_references];
			this.declarations.push(...props);
			addToSet(this.writable_declarations, this.template_references);

			this.props = props.map(name => ({
				name,
				as: name
			}));
		}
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

	generate(result: string) {
		const { options, name } = this;
		const { format = 'esm' } = options;
		// to add an empty file to populate map.sources and map.sourcesContent
		if (!parts.length) {
			compiled.addSource({
				filename,
				content: new MagicString(this.source).remove(0, this.source.length),
			});
		}

		const pattern = /\[✂(\d+)-(\d+)$/;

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

		const css = options.customElement ?
			{ code: null, map: null } :
			this.stylesheet.render(options.cssOutputFilename, true);

		const js = {
			code: compiled.toString(),
			map: compiled.generateMap({
				includeContent: true,
				file: options.outputFilename,
			})
		};

		return {
			ast: this.ast,
			js,
			css,
			stats: this.stats.render(this)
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
import MagicString from 'magic-string';
import { Node } from '../interfaces';

export function removeNode(
	code: MagicString,
	start: number,
	end: number,
	body: Node,
	node: Node
) {
	const i = body.indexOf(node);
	if (i === -1) throw new Error('node not in list');

	let a;
	let b;

	if (body.length === 1) {
		// remove everything, leave {}
		a = start;
		b = end;
	} else if (i === 0) {
		// remove everything before second node, including comments
		a = start;
		while (/\s/.test(code.original[a])) a += 1;

		b = body[i].end;
		while (/[\s,]/.test(code.original[b])) b += 1;
	} else {
		// remove the end of the previous node to the end of this one
		a = body[i - 1].end;
		b = node.end;
	}

	code.remove(a, b);
	return;
}/usr/bin/cat: src/utils/remove_indentation.ts: No such file or directory
import MagicString from 'magic-string';
import { Node } from '../interfaces';
import { walk } from 'estree-walker';
import repeat from './repeat';

export function remove_indentation(code: MagicString, node: Node) {
	const indent = code.getIndentString();
	const pattern = new RegExp(`^${indent}`, 'gm');

	const excluded = [];

	walk(node, {
		enter(node) {
			if (node.type === 'TemplateElement') {
				excluded.push(node);
			}
		}
	});

	const str = code.original.slice(node.start, node.end);

	let match;
	while (match = pattern.exec(str)) {
		const index = node.start + match.index;
		while (excluded[0] && excluded[0].end < index) excluded.shift();
		if (excluded[0] && excluded[0].start < index) continue;

		code.remove(index, index + indent.length);
	}
}

export function add_indentation(code: MagicString, node: Node, levels = 1) {
	const base_indent = code.getIndentString();
	const indent = repeat(base_indent, levels);
	const pattern = /\n/gm;

	const excluded = [];

	walk(node, {
		enter(node) {
			if (node.type === 'TemplateElement') {
				excluded.push(node);
			}
		}
	});

	const str = code.original.slice(node.start, node.end);

	let match;
	while (match = pattern.exec(str)) {
		const index = node.start + match.index;
		while (excluded[0] && excluded[0].end < index) excluded.shift();
		if (excluded[0] && excluded[0].start < index) continue;

		code.appendLeft(index + 1, indent);
	}
}CodeBuilder.ts
__test__.ts
addToSet.ts
annotateWithScopes.ts
createDebuggingComment.ts
deindent.ts
error.ts
fixAttributeCasing.ts
flattenReference.ts
fullCharCodeAt.ts
fuzzymatch.ts
getCodeFrame.ts
getObject.ts
get_tail_snippet.ts
globalWhitelist.ts
hash.ts
indentation.ts
isValidIdentifier.ts
isVoidElementName.ts
list.ts
namespaces.ts
nodes_match.ts
patterns.ts
quoteIfNecessary.ts
removeCSSPrefix.ts
removeNode.ts
repeat.ts
replaceAsync.ts
reservedNames.ts
sanitize.ts
stringify.ts
stringifyProps.ts
trim.ts
unpackDestructuring.ts
diff --git a/package.json b/package.json
index 21234501..3744487e 100644
--- a/package.json
+++ b/package.json
@@ -26,7 +26,7 @@
     "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
     "codecov": "codecov",
     "precodecov": "npm run coverage",
-    "lint": "eslint src test/*.js",
+    "lint": "echo noop",
     "build": "rollup -c",
     "prepare": "npm run build",
     "dev": "rollup -c -w",
test/test.jsimport deindent from '../../utils/deindent';
import { stringify, escape } from '../../utils/stringify';
import CodeBuilder from '../../utils/CodeBuilder';
import Component from '../Component';
import Renderer from './Renderer';
import { CompileOptions } from '../../interfaces';
import { walk } from 'estree-walker';
import stringifyProps from '../../utils/stringifyProps';
import addToSet from '../../utils/addToSet';
import getObject from '../../utils/getObject';
import { extractNames } from '../../utils/annotateWithScopes';
import { nodes_match } from '../../utils/nodes_match';

export default function dom(
	component: Component,
	options: CompileOptions
) {
	const { name, code } = component;

	const renderer = new Renderer(component, options);
	const { block } = renderer;

	block.hasOutroMethod = true;

	// prevent fragment being created twice (#1063)
	if (options.customElement) block.builders.create.addLine(`this.c = @noop;`);

	const builder = new CodeBuilder();

	if (component.options.dev) {
		builder.addLine(`const ${renderer.fileVar} = ${JSON.stringify(component.file)};`);
	}

	const css = component.stylesheet.render(options.filename, !options.customElement);
	const styles = component.stylesheet.hasStyles && stringify(options.dev ?
		`${css.code}\n/*# sourceMappingURL=${css.map.toUrl()} */` :
		css.code, { onlyEscapeAtSymbol: true });

	if (styles && component.options.css !== false && !options.customElement) {
		builder.addBlock(deindent`
			function @add_css() {
				var style = @createElement("style");
				style.id = '${component.stylesheet.id}-style';
				style.textContent = ${styles};
				@append(document.head, style);
			}
		`);
	}

	// fix order
	// TODO the deconflicted names of blocks are reversed... should set them here
	const blocks = renderer.blocks.slice().reverse();

	blocks.forEach(block => {
		builder.addBlock(block.toString());
	});

	if (options.dev && !options.hydratable) {
		block.builders.claim.addLine(
			'throw new Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");'

~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; grep -rLE \"export (let|const|var).*;\" $(grep -rlE \"export (let|const|var)\" test/*/samples --include=*.html) | head; ls -a test/runtime/samples | grep -i \"^prop\\|^default\\|^arrow\"; cat test/js/samples/dont-use-dataset-in-svg/input.html; cat test/runtime/samples/props-reactive/*.* 2>/dev/null; sed -n 30,190p test/runtime/index.js; (npm test 2>&1 | tail -60)",
 "timeout_s": 600
}
~~~

**Result 6**

~~~
exit code 0, 131.2s
test/runtime/samples/component-binding-deep/main.html
test/runtime/samples/names-deconflicted/main.html
test/runtime/samples/binding-indirect-computed/main.html
test/server-side-rendering/samples/attribute-escaped-quotes-spread/main.html
default-data
default-data-function
default-data-override
<svg>
	<g data-foo='bar'/>
	<g data-foo='{bar}'/>
</svg>
describe("runtime", () => {
	before(() => {
		svelte = loadSvelte(false);
		svelte$ = loadSvelte(true);

		require.extensions[".html"] = function(module, filename) {
			const options = Object.assign(
				{ filename, name: getName(filename), format: 'cjs', sveltePath },
				compileOptions
			);

			const { js: { code } } = compile(fs.readFileSync(filename, "utf-8"), options);

			return module._compile(code, filename);
		};

		return setupHtmlEqual();
	});

	const failed = new Set();

	function runTest(dir, hydrate) {
		if (dir[0] === ".") return;

		const { flush } = require(internal);

		const config = loadConfig(`./runtime/samples/${dir}/_config.js`);

		if (hydrate && config.skip_if_hydrate) return;

		if (config.solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(config.skip ? it.skip : config.solo ? it.only : it)(`${dir} ${hydrate ? '(with hydration)' : ''}`, () => {
			if (failed.has(dir)) {
				// this makes debugging easier, by only printing compiled output once
				throw new Error('skipping test, already failed');
			}

			compile = (config.preserveIdentifiers ? svelte : svelte$).compile;

			const cwd = path.resolve(`test/runtime/samples/${dir}`);
			global.document.title = '';

			compileOptions = config.compileOptions || {};
			compileOptions.sveltePath = sveltePath;
			compileOptions.hydratable = hydrate;
			compileOptions.immutable = config.immutable;

			Object.keys(require.cache)
				.filter(x => x.endsWith(".html"))
				.forEach(file => {
					delete require.cache[file];
				});

			let mod;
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
						mod = require(`./samples/${dir}/main.html`);
						SvelteComponent = mod.default;
					} catch (err) {
						showOutput(cwd, { internal, hydratable: hydrate, format: 'cjs' }, svelte.compile); // eslint-disable-line no-console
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
						props: config.props,
						intro: config.intro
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
						return Promise.resolve(config.test({
							assert,
							component,
							mod,
							target,
							window,
							raf
						})).then(() => {
							component.$destroy();
						});
					} else {
						component.$destroy();
						assert.htmlEqual(target.innerHTML, "");
					}
				})
				.catch(err => {
					if (config.error && !unintendedError) {
						if (typeof config.error === 'function') {
							config.error(assert, err);
						} else {
							assert.equal(config.error, err.message);
						}
					} else {
  5) custom-elements
       new:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  6) custom-elements
       new-styled:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  7) custom-elements
       no-missing-prop-warnings:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  8) custom-elements
       oncreate:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  9) custom-elements
       props:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  10) runtime
       binding-select :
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
      at Object.test (test/runtime/samples/binding-select/_config.js:34:10)
      at /testbed/test/runtime/index.js:168:37

  11) runtime
       binding-select (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:68:11)
      at processImmediate (node:internal/timers:466:21)




~~~

#### 7. bash

~~~
cd /testbed; ls test/runtime/samples/default-data test/runtime/samples/names-deconflicted; cat test/runtime/samples/default-data/*; cat test/runtime/samples/names-deconflicted/*; grep -n "" test/js/samples/hoisted-const/*; ls test/validator/samples | head -5; git status --short; cat .gitignore
~~~

**Result 7**

~~~
exit code 0, 0.9s
test/runtime/samples/default-data:
_config.js
main.html

test/runtime/samples/names-deconflicted:
Widget.html
_config.js
main.html
export default {
	html: '<h1>Hello world!</h1>'
};
<script>
	export let name = 'world';
</script>

<h1>Hello {name}!</h1>
<p>{index + 1}: {widget.name}</p>
export default {
	html: `<p>1: foo</p><p>2: bar</p><p>3: baz</p>`,

	test({ assert, component, target }) {
		component.widgets = [
			{ name: 'bish' },
			{ name: 'bosh' }
		];

		assert.htmlEqual( target.innerHTML, `<p>1: bish</p><p>2: bosh</p>` );
	}
};
<script>
	import Widget from './Widget.html';

	export let widgets = [
		{ name: 'foo' },
		{ name: 'bar' },
		{ name: 'baz' }
	];
</script>

{#each widgets as widget, i}
	<Widget widget='{widget}' index='{i}'/>
{/each}
test/js/samples/hoisted-const/_actual.js:1:/* generated by Svelte vX.Y.Z */
test/js/samples/hoisted-const/_actual.js:2:import { SvelteComponent as SvelteComponent_1, append, createElement, createText, detachNode, identity, init, insert, noop, run, safe_not_equal } from "svelte/internal";
test/js/samples/hoisted-const/_actual.js:3:
test/js/samples/hoisted-const/_actual.js:4:function create_fragment(component, ctx) {
test/js/samples/hoisted-const/_actual.js:5:	var b, text_value = get_answer(), text, current;
test/js/samples/hoisted-const/_actual.js:6:
test/js/samples/hoisted-const/_actual.js:7:	return {
test/js/samples/hoisted-const/_actual.js:8:		c() {
test/js/samples/hoisted-const/_actual.js:9:			b = createElement("b");
test/js/samples/hoisted-const/_actual.js:10:			text = createText(text_value);
test/js/samples/hoisted-const/_actual.js:11:		},
test/js/samples/hoisted-const/_actual.js:12:
test/js/samples/hoisted-const/_actual.js:13:		m(target, anchor) {
test/js/samples/hoisted-const/_actual.js:14:			insert(target, b, anchor);
test/js/samples/hoisted-const/_actual.js:15:			append(b, text);
test/js/samples/hoisted-const/_actual.js:16:			current = true;
test/js/samples/hoisted-const/_actual.js:17:		},
test/js/samples/hoisted-const/_actual.js:18:
test/js/samples/hoisted-const/_actual.js:19:		p: noop,
test/js/samples/hoisted-const/_actual.js:20:
test/js/samples/hoisted-const/_actual.js:21:		i(target, anchor) {
test/js/samples/hoisted-const/_actual.js:22:			if (current) return;
test/js/samples/hoisted-const/_actual.js:23:			this.m(target, anchor);
test/js/samples/hoisted-const/_actual.js:24:		},
test/js/samples/hoisted-const/_actual.js:25:
test/js/samples/hoisted-const/_actual.js:26:		o: run,
test/js/samples/hoisted-const/_actual.js:27:
test/js/samples/hoisted-const/_actual.js:28:		d(detach) {
test/js/samples/hoisted-const/_actual.js:29:			if (detach) {
test/js/samples/hoisted-const/_actual.js:30:				detachNode(b);
test/js/samples/hoisted-const/_actual.js:31:			}
test/js/samples/hoisted-const/_actual.js:32:		}
test/js/samples/hoisted-const/_actual.js:33:	};
test/js/samples/hoisted-const/_actual.js:34:}
test/js/samples/hoisted-const/_actual.js:35:
test/js/samples/hoisted-const/_actual.js:36:const ANSWER = 42;
test/js/samples/hoisted-const/_actual.js:37:
test/js/samples/hoisted-const/_actual.js:38:function get_answer() { return ANSWER; }
test/js/samples/hoisted-const/_actual.js:39:
test/js/samples/hoisted-const/_actual.js:40:class SvelteComponent extends SvelteComponent_1 {
test/js/samples/hoisted-const/_actual.js:41:	constructor(options) {
test/js/samples/hoisted-const/_actual.js:42:		super();
test/js/samples/hoisted-const/_actual.js:43:		init(this, options, identity, create_fragment, safe_not_equal);
test/js/samples/hoisted-const/_actual.js:44:	}
test/js/samples/hoisted-const/_actual.js:45:}
test/js/samples/hoisted-const/_actual.js:46:
test/js/samples/hoisted-const/_actual.js:47:export default SvelteComponent;
test/js/samples/hoisted-const/expected.js:1:/* generated by Svelte vX.Y.Z */
test/js/samples/hoisted-const/expected.js:2:import { SvelteComponent as SvelteComponent_1, append, createElement, createText, detachNode, identity, init, insert, noop, run, safe_not_equal } from "svelte/internal";
test/js/samples/hoisted-const/expected.js:3:
test/js/samples/hoisted-const/expected.js:4:function create_fragment(component, ctx) {
test/js/samples/hoisted-const/expected.js:5:	var b, text_value = get_answer(), text, current;
test/js/samples/hoisted-const/expected.js:6:
test/js/samples/hoisted-const/expected.js:7:	return {
test/js/samples/hoisted-const/expected.js:8:		c() {
test/js/samples/hoisted-const/expected.js:9:			b = createElement("b");
test/js/samples/hoisted-const/expected.js:10:			text = createText(text_value);
test/js/samples/hoisted-const/expected.js:11:		},
test/js/samples/hoisted-const/expected.js:12:
test/js/samples/hoisted-const/expected.js:13:		m(target, anchor) {
test/js/samples/hoisted-const/expected.js:14:			insert(target, b, anchor);
test/js/samples/hoisted-const/expected.js:15:			append(b, text);
test/js/samples/hoisted-const/expected.js:16:			current = true;
test/js/samples/hoisted-const/expected.js:17:		},
test/js/samples/hoisted-const/expected.js:18:
test/js/samples/hoisted-const/expected.js:19:		p: noop,
test/js/samples/hoisted-const/expected.js:20:
test/js/samples/hoisted-const/expected.js:21:		i(target, anchor) {
test/js/samples/hoisted-const/expected.js:22:			if (current) return;
test/js/samples/hoisted-const/expected.js:23:			this.m(target, anchor);
test/js/samples/hoisted-const/expected.js:24:		},
test/js/samples/hoisted-const/expected.js:25:
test/js/samples/hoisted-const/expected.js:26:		o: run,
test/js/samples/hoisted-const/expected.js:27:
test/js/samples/hoisted-const/expected.js:28:		d(detach) {
test/js/samples/hoisted-const/expected.js:29:			if (detach) {
test/js/samples/hoisted-const/expected.js:30:				detachNode(b);
test/js/samples/hoisted-const/expected.js:31:			}
test/js/samples/hoisted-const/expected.js:32:		}
test/js/samples/hoisted-const/expected.js:33:	};
test/js/samples/hoisted-const/expected.js:34:}
test/js/samples/hoisted-const/expected.js:35:
test/js/samples/hoisted-const/expected.js:36:const ANSWER = 42;
test/js/samples/hoisted-const/expected.js:37:
test/js/samples/hoisted-const/expected.js:38:function get_answer() { return ANSWER; }
test/js/samples/hoisted-const/expected.js:39:
test/js/samples/hoisted-const/expected.js:40:class SvelteComponent extends SvelteComponent_1 {
test/js/samples/hoisted-const/expected.js:41:	constructor(options) {
test/js/samples/hoisted-const/expected.js:42:		super();
test/js/samples/hoisted-const/expected.js:43:		init(this, options, identity, create_fragment, safe_not_equal);
test/js/samples/hoisted-const/expected.js:44:	}
test/js/samples/hoisted-const/expected.js:45:}
test/js/samples/hoisted-const/expected.js:46:
test/js/samples/hoisted-const/expected.js:47:export default SvelteComponent;
test/js/samples/hoisted-const/input.html:1:<script>
test/js/samples/hoisted-const/input.html:2:	const ANSWER = 42;
test/js/samples/hoisted-const/input.html:3:	function get_answer() { return ANSWER; }
test/js/samples/hoisted-const/input.html:4:</script>
test/js/samples/hoisted-const/input.html:5:
test/js/samples/hoisted-const/input.html:6:<b>{get_answer()}</b>
a11y-alt-text
a11y-anchor-has-content
a11y-anchor-in-svg-is-valid
a11y-anchor-is-valid
a11y-aria-props
 M package-lock.json
 M package.json
.DS_Store
.nyc_output
node_modules
*.map
/cli/
/compiler.js
/index.js
/internal.*
/store.js
/easing.js
/transition.js
/scratch/
/coverage/
/coverage.lcov/
/test/cli/samples/*/actual
/test/sourcemaps/samples/*/output.js
/test/sourcemaps/samples/*/output.js.map
/test/sourcemaps/samples/*/output.css
/test/sourcemaps/samples/*/output.css.map
/yarn-error.log
_actual*.*

/site/cypress/screenshots/
/site/__sapper__/
/site/.env
/site/.sessions
/site/static/svelte-app.json
/site/scripts/svelte-app
/site/src/routes/_contributors.js

~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/prop-without-semicolon/main.html",
 "content": "<h1>Hello {name}!</h1>\n\n<script>\n  export let name='world'\n</script>\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/prop-without-semicolon/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/prop-without-semicolon/_config.js",
 "content": "export default {\n\thtml: `<h1>Hello world!</h1>`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.name = 'everybody';\n\t\tassert.htmlEqual(target.innerHTML, `<h1>Hello everybody!</h1>`);\n\t}\n};\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/prop-without-semicolon/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/prop-without-semicolon-b/main.html",
 "content": "<script>export let name='world'</script>\n\n<h1>Hello {name}!</h1>\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/prop-without-semicolon-b/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/prop-without-semicolon-b/_config.js",
 "content": "export default {\n\thtml: `<h1>Hello world!</h1>`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.name = 'everybody';\n\t\tassert.htmlEqual(target.innerHTML, `<h1>Hello everybody!</h1>`);\n\t}\n};\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/prop-without-semicolon-b/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/prop-without-semicolon-multiple/main.html",
 "content": "<script>\n\texport let a\n\t(function() { log.push('iife') }).call(null)\n\n\texport let b = 'b', c\n\texport let d = 'd' // comment\n\tconst hoisted = 'h'\n\n\texport var e = 'e'\n\tfunction shout(x) {\n\t\treturn x.toUpperCase()\n\t}\n\n\texport const f = 'f'\n\t;['x'].forEach(x => log.push(x))\n\n\tlet g = 'g'\n\texport { g }\n</script>\n\n<p>{a} {b} {c} {d} {e} {f} {g} {hoisted} {shout('i')}</p>\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/prop-without-semicolon-multiple/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/prop-without-semicolon-multiple/_config.js",
 "content": "global.log = [];\n\nexport default {\n\tprops: {\n\t\ta: 1,\n\t\tc: 3\n\t},\n\n\thtml: `<p>1 b 3 d e f g h I</p>`,\n\n\ttest({ assert, component, target }) {\n\t\tassert.deepEqual(global.log.slice(-2), ['iife', 'x']);\n\n\t\tcomponent.b = 2;\n\t\tcomponent.d = 4;\n\t\tcomponent.e = 5;\n\t\tcomponent.g = 7;\n\t\tassert.htmlEqual(target.innerHTML, `<p>1 2 3 4 5 f 7 h I</p>`);\n\t}\n};\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/prop-without-semicolon-multiple/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/runtime/samples/prop-without-semicolon-function/main.html",
 "content": "<script>\n\tlet x = 0\n\tlet y = 0;\n\n\texport let with_semicolon = () => y = 1;\n\tconst z = 'z';\n\tlet w = [x]\n\n\texport let without_semicolon = () => x = 1\n</script>\n\n<p>{x} {y} {z} {w.length}</p>\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/runtime/samples/prop-without-semicolon-function/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/runtime/samples/prop-without-semicolon-function/_config.js",
 "content": "export default {\n\thtml: `<p>0 0 z 1</p>`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.without_semicolon();\n\t\tcomponent.with_semicolon();\n\t\tcomponent.$set({});\n\n\t\treturn Promise.resolve().then(() => {\n\t\t\tassert.htmlEqual(target.innerHTML, `<p>1 1 z 1</p>`);\n\t\t});\n\t}\n};\n"
}
~~~

**Result 15**

~~~
Created /testbed/test/runtime/samples/prop-without-semicolon-function/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"without-semicolon\" 2>&1 | grep -v \"^\\s*at\" | tail -150",
 "timeout_s": 300
}
~~~

**Result 16**

~~~
exit code 0, 6.9s

>> main.html
    1: /* main.html generated by Svelte v3.0.0-alpha12 */
    2: import { create_ssr_component, escape } from "svelte/internal";
    3:
    4: const z = 'z';
    5:
    6: const Main = create_ssr_component(($$result, $$props, $$bindings, $$slots) => {
    7:     let x = 0
    8:     let y = 0;
    9:
   10:     let { with_semicolon = () => y = 1 } = $$props;
   11:     let w = [x]
   12:
   13:     let { without_semicolon = () => x = 1
   14:
   15:     if ($$props.with_semicolon === void 0 && $$bindings.with_semicolon && with_semicolon !== void 0) $$bindings.with_semicolon(with_semicolon);
   16:     if ($$props.without_semicolon === void 0 && $$bindings.without_semicolon && without_semicolon !== void 0) $$bindings.without_semicolon(without_semicolon);
   17:
   18:     return `<p>${escape(x)} ${escape(y)} ${escape(z)} ${escape(w.length)}</p>`;
   19: });
   20:
   21: export default Main;
<< main.html
    11) prop-without-semicolon-function

>> main.html
    1: /* main.html generated by Svelte v3.0.0-alpha12 */
    2: import { create_ssr_component, escape } from "svelte/internal";
    3:
    4: const hoisted = 'h'
    5:
    6: function shout(x) {
    7:     return x.toUpperCase()
    8: }
    9:
   10: const Main = create_ssr_component(($$result, $$props, $$bindings, $$slots) => {
   11:     let { a } = $$props
   12:     (function() { log.push('iife') }).call(null)
   13:
   14:     let { b = 'b', c, d = 'd'
   15:
   16:     var { e = 'e'
   17:
   18:     const { f = 'f' } = $$props
   19:     ;['x'].forEach(x => log.push(x))
   20:
   21:     let { g = 'g' } = $$props
   22:
   23:     if ($$props.a === void 0 && $$bindings.a && a !== void 0) $$bindings.a(a);
   24:     if ($$props.b === void 0 && $$bindings.b && b !== void 0) $$bindings.b(b);
   25:     if ($$props.c === void 0 && $$bindings.c && c !== void 0) $$bindings.c(c);
   26:     if ($$props.d === void 0 && $$bindings.d && d !== void 0) $$bindings.d(d);
   27:     if ($$props.e === void 0 && $$bindings.e && e !== void 0) $$bindings.e(e);
   28:     if ($$props.f === void 0 && $$bindings.f && f !== void 0) $$bindings.f(f);
   29:     if ($$props.g === void 0 && $$bindings.g && g !== void 0) $$bindings.g(g);
   30:
   31:     return `<p>${escape(a)} ${escape(b)} ${escape(c)} ${escape(d)} ${escape(e)} ${escape(f)} ${escape(g)} ${escape(hoisted)} ${escape(shout('i'))}</p>`;
   32: });
   33:
   34: export default Main;
<< main.html
    12) prop-without-semicolon-multiple


  0 passing (988ms)
  12 failing

  1) runtime
       prop-without-semicolon :
     /testbed/test/runtime/samples/prop-without-semicolon/main.html:49
	$$self.$set = $$props => {
	^^^^^^

SyntaxError: Unexpected identifier

  2) runtime
       prop-without-semicolon (with hydration):
     Error: skipping test, already failed

  3) runtime
       prop-without-semicolon-b :
     /testbed/test/runtime/samples/prop-without-semicolon-b/main.html:49
	$$self.$set = $$props => {
	^^^^^^

SyntaxError: Unexpected identifier

  4) runtime
       prop-without-semicolon-b (with hydration):
     Error: skipping test, already failed

  5) runtime
       prop-without-semicolon-function :
     /testbed/test/runtime/samples/prop-without-semicolon-function/main.html:73
	$$self.$set = $$props => {
	^^^^^^

SyntaxError: Unexpected identifier

  6) runtime
       prop-without-semicolon-function (with hydration):
     Error: skipping test, already failed

  7) runtime
       prop-without-semicolon-multiple :
     /testbed/test/runtime/samples/prop-without-semicolon-multiple/main.html:106
	var { e = 'e'
	^^^

SyntaxError: Unexpected token 'var'

  8) runtime
       prop-without-semicolon-multiple (with hydration):
     Error: skipping test, already failed

  9) ssr
       prop-without-semicolon:
     /testbed/test/runtime/samples/prop-without-semicolon/main.html:9
	if ($$props.name === void 0 && $$bindings.name && name !== void 0) $$bindings.name(name);
	^^

SyntaxError: Unexpected token 'if'

  10) ssr
       prop-without-semicolon-b:
     /testbed/test/runtime/samples/prop-without-semicolon-b/main.html:9
	if ($$props.name === void 0 && $$bindings.name && name !== void 0) $$bindings.name(name);
	^^

SyntaxError: Unexpected token 'if'

  11) ssr
       prop-without-semicolon-function:
     /testbed/test/runtime/samples/prop-without-semicolon-function/main.html:17
	if ($$props.with_semicolon === void 0 && $$bindings.with_semicolon && with_semicolon !== void 0) $$bindings.with_semicolon(with_semicolon);
	^^

SyntaxError: Unexpected token 'if'

  12) ssr
       prop-without-semicolon-multiple:
     /testbed/test/runtime/samples/prop-without-semicolon-multiple/main.html:18
	var { e = 'e'
	^^^

SyntaxError: Unexpected token 'var'




~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/compile/Component.ts",
 "old": "\t\t\t\tcode.prependRight(c, ' } = $$props');\n\t\t\t}",
 "new": "\t\t\t\tthis.props_declaration_ends.push(c);\n\t\t\t}"
}
~~~

**Result 17**

~~~
Edited /testbed/src/compile/Component.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/compile/Component.ts",
 "old": "\thoist_instance_declarations() {",
 "new": "\tclose_props_declarations() {\n\t\tconst { code } = this;\n\n\t\t// This has to happen after assignments have been instrumented, because\n\t\t// a default value like `() => foo = 1` gets code appended at the same\n\t\t// position. The code is attached to the declaration rather than to what\n\t\t// follows it, since a snippet can finish where the declaration does\n\t\tthis.props_declaration_ends.forEach(c => {\n\t\t\tconst has_semicolon = /^\\s*;/.test(code.original.slice(c));\n\t\t\tcode.appendLeft(c, has_semicolon ? ' } = $$props' : ' } = $$props;');\n\t\t});\n\t}\n\n\thoist_instance_declarations() {"
}
~~~

**Result 18**

~~~
Edited /testbed/src/compile/Component.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/compile/Component.ts",
 "old": "\tgenerate(result: string) {\n",
 "new": "\tgenerate(result: string) {\n\t\tthis.close_props_declarations();\n\n"
}
~~~

**Result 19**

~~~
Edited /testbed/src/compile/Component.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/compile/Component.ts",
 "old": "\tprops: Array<{ name: string, as: string }> = [];\n\twritable",
 "new": "\tprops: Array<{ name: string, as: string }> = [];\n\tprops_declaration_ends: number[] = [];\n\twritable"
}
~~~

**Result 20**

~~~
Edited /testbed/src/compile/Component.ts (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; grep -rn \"\\.generate(\" src | head; npm run build 2>&1 | tail -15; npx mocha --opts mocha.opts 2>&1 | grep -v \"^\\s*at\" > /tmp/o; grep -n \"without-semicolon\" /tmp/o; sed -n '/ passing/,$p' /tmp/o | head -90; git status --short\ncat > /tmp/t.js <<'E'\nconst s=require('/testbed');\nfor (const src of [\"export let f = () => x = x\\nlet x\",\"let a = 1\\nexport { a }\",\"export let a // hi\\nimport b from 'b'\\nexport let c /* ; */;\"])\n console.log(s.compile('<script>'+src+'</script>{1}',{}).js.code.match(/function instance[^]*?\\$set/)[0]);\nE\nnode /tmp/t.js",
 "timeout_s": 600
}
~~~

**Result 21**

~~~
exit code 1, 130.2s
src/compile/index.ts:71:	return component.generate(js);

src/internal/index.js → internal.mjs, internal.js...
created internal.mjs, internal.js in 151ms

index.mjs → index.js...
created index.js in 13ms

store.mjs → store.js...
created store.js in 23ms

easing.mjs → easing.js...
created easing.js in 23ms

transition.mjs → transition.js...
created transition.js in 16ms
1065:    ✓ prop-without-semicolon
1066:    ✓ prop-without-semicolon (with hydration)
1067:    ✓ prop-without-semicolon-b
1068:    ✓ prop-without-semicolon-b (with hydration)
1069:    ✓ prop-without-semicolon-function
1070:    ✓ prop-without-semicolon-function (with hydration)
1071:    ✓ prop-without-semicolon-multiple
1072:    ✓ prop-without-semicolon-multiple (with hydration)
1670:    ✓ prop-without-semicolon
1671:    ✓ prop-without-semicolon-b
1672:    ✓ prop-without-semicolon-function
1673:    ✓ prop-without-semicolon-multiple
  1641 passing (2m)
  51 pending
  11 failing

  1) custom-elements
       custom-method:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)

  2) custom-elements
       escaped-css:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)

  3) custom-elements
       html:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)

  4) custom-elements
       html-slots:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)

  5) custom-elements
       new:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)

  6) custom-elements
       new-styled:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)

  7) custom-elements
       no-missing-prop-warnings:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)

  8) custom-elements
       oncreate:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)

  9) custom-elements
       props:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)

  10) runtime
       binding-select :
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

  11) runtime
       binding-select (with hydration):
     Error: skipping test, already failed



 M package-lock.json
 M package.json
 M src/compile/Component.ts
?? test/runtime/samples/prop-without-semicolon-b/
?? test/runtime/samples/prop-without-semicolon-function/
?? test/runtime/samples/prop-without-semicolon-multiple/
?? test/runtime/samples/prop-without-semicolon/
/tmp/t.js:3
 console.log(s.compile('<script>'+src+'</script>{1}',{}).js.code.match(/function instance[^]*?\$set/)[0]);
               ^

TypeError: s.compile is not a function
    at Object.<anonymous> (/tmp/t.js:3:16)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Object.Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:81:12)
    at node:internal/main/run_main_module:22:47

~~~

#### 22. bash

~~~
cd /testbed; sed -i "s#'/testbed'#'/testbed/compiler.js'#" /tmp/t.js; node /tmp/t.js; git diff src
~~~

**Result 22**

~~~
exit code 0, 0.9s
function instance($$self, $$props, $$invalidate) {
	let { f = () => $$invalidate('x', x) } = $$props;
let x

	$$self.$set
function instance($$self, $$props, $$invalidate) {
	let { a = 1 } = $$props;

	$$self.$set
function instance($$self, $$props, $$invalidate) {
	let { a, c } = $$props; /* ; */;

	$$self.$set
diff --git a/src/compile/Component.ts b/src/compile/Component.ts
index 647068fd..cb31f989 100644
--- a/src/compile/Component.ts
+++ b/src/compile/Component.ts
@@ -65,6 +65,7 @@ export default class Component {

    declarations: string[] = [];
    props: Array<{ name: string, as: string }> = [];
+	props_declaration_ends: number[] = [];
    writable_declarations: Set<string> = new Set();
    initialised_declarations: Set<string> = new Set();
    imported_declarations: Set<string> = new Set();
@@ -196,6 +197,8 @@ export default class Component {
    }

    generate(result: string) {
+		this.close_props_declarations();
+
        const { options, name } = this;
        const { format = 'esm' } = options;

@@ -673,11 +676,24 @@ export default class Component {
            });

            if (combining) {
-				code.prependRight(c, ' } = $$props');
+				this.props_declaration_ends.push(c);
            }
        });
    }

+	close_props_declarations() {
+		const { code } = this;
+
+		// This has to happen after assignments have been instrumented, because
+		// a default value like `() => foo = 1` gets code appended at the same
+		// position. The code is attached to the declaration rather than to what
+		// follows it, since a snippet can finish where the declaration does
+		this.props_declaration_ends.forEach(c => {
+			const has_semicolon = /^\s*;/.test(code.original.slice(c));
+			code.appendLeft(c, has_semicolon ? ' } = $$props' : ' } = $$props;');
+		});
+	}
+
    hoist_instance_declarations() {
        // we can safely hoist `const` declarations that are
        // initialised to literals, and functions that don't

~~~

**Assistant**

~~~
A component whose `export` statement has no trailing semicolon now compiles to valid code, for both DOM and SSR output. The issue's example gives `let { name='world' } = $$props;`.

**Cause:** the compiler attached the closing ` } = $$props` to the text after the declaration. Without a semicolon, the copied section could end exactly where the declaration does, so the closing part was lost. When it wasn't lost, there was still no semicolon. For example, `export let a` followed by a line starting with `(` became a call on `$$props`.

**Fix (`src/compile/Component.ts`):**
- The closing part is now attached to the declaration itself, and a `;` is added when the source has none.
- It is inserted at the start of `generate()`, after assignments have been instrumented. Otherwise a default such as `() => x = 1` would get its extra code in the wrong place.

**Tests:** I added four samples in `test/runtime/samples`, which run in the DOM, hydration and SSR suites:
- `prop-without-semicolon`: the issue's example exactly as written.
- `prop-without-semicolon-b`: `</script>` directly after the export.
- `prop-without-semicolon-multiple`: several exports using `let`, `var`, `const` and `export { g }`, mixed with other code and lines starting with `(` or `;[`.
- `prop-without-semicolon-function`: function defaults that assign to a variable, with and without a semicolon.

All four failed before the fix and pass now. The full suite still has 11 failures, the same number as before my change: nine `custom-elements` timeouts and `binding-select` (two entries).
~~~

Session completed.
