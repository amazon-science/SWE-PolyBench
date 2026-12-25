# prettier__prettier-361

Local evaluation result: resolved.

Submitted patch SHA-256: `f0c8003d8b1505b6b369516a17ee46d58b92b2007a745cddcacc54e0900a682b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json; ls . tests | head -150; grep -n "Export" -r src | head -80; grep -rln "export \* as\|export [a-z]* from\|export [a-z]*, " tests --include=*.js | head -30
~~~

**Result 1**

~~~
exit code 0, 0.5s
237e6f4 Use a Symbol instead of the private dep (#359)
21729d8 Drop jsesc (#357)
080b7f8 Swap quotes (#355)
d20a580 Run prettier on the codebase (#354)
92f14d7 v0.0.10 (#353)
 M package.json
{
  "name": "prettier",
  "version": "0.0.10",
  "description": "Prettier is an opinionated JavaScript formatter",
  "bin": {
    "prettier": "./bin/prettier.js"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/jlongster/prettier.git"
  },
  "author": "James Long",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/jlongster/prettier/issues"
  },
  "main": "./index.js",
  "dependencies": {
    "ast-types": "git+https://github.com/jlongster/ast-types.git",
    "babylon": "6.15.0",
    "esutils": "2.0.2",
    "flow-parser": "0.38.0",
    "get-stdin": "5.0.1",
    "minimist": "1.2.0"
  },
  "devDependencies": {
    "jest": "18.0.0",
    "rollup": "0.41.1",
    "rollup-plugin-commonjs": "7.0.0",
    "rollup-plugin-json": "^2.1.0",
    "rollup-plugin-node-builtins": "2.0.0",
    "rollup-plugin-node-resolve": "2.0.0",
    "rollup-plugin-real-babili": "1.0.0-alpha3"
  },
  "scripts": {
    "test": "jest",
    "format": "./bin/prettier.js --write",
    "format:single": "npm run format -- src/printer.js",
    "format:all": "npm run format -- index.js src/*.js bin/*.js",
    "build:docs": "rollup -c docs/rollup.config.js",
    "lint": "echo noop"
  },
  "jest": {
    "setupFiles": [
      "<rootDir>/tests_config/run_spec.js"
    ],
    "testRegex": "jsfmt\\.spec\\.js$",
    "testPathIgnorePatterns": [
      "tests/new_react",
      "tests/more_react"
    ]
  }
}
.:
CHANGELOG.md
LICENSE
README.md
bin
commands.md
docs
editors
index.js
node_modules
package.json
src
tests
tests_config
yarn.lock

tests:
abnormal
annot
annot2
any
arith
array-filter
array_spread
arraylib
arrays
arrows
async
async_iteration
autocomplete
auxiliary
binary
binding
bom
bounded_poly
bracketSpacing
break
builtin_uses
builtins
call_properties
callable
check-contents
class_munging
class_statics
class_subtyping
class_type
classes
closure
comments
commonjs
computed_props
conditional
config_all
config_all_false
config_all_weak
config_file_extensions
config_ignore
config_module_name_mapper_PROJECT_ROOT-1.0
config_module_name_mapper_filetype
config_module_name_rewrite_haste
config_module_name_rewrite_node
config_module_system_node_resolve_dirname
config_munging_underscores
config_munging_underscores2
const_params
constructor
constructor_annots
contents
core_tests
covariance
coverage
cycle
date
declaration_files_haste
declaration_files_incremental_haste
declaration_files_incremental_node
declaration_files_node
declare_class
declare_export
declare_fun
declare_module_exports
declare_type
def_site_variance
demo
deps
destructuring
dictionary
disjoint-union-perf
docblock_flow
dom
dump-types
duplicate_methods
empty_statement
encaps
enumerror
equals
error_messages
es6modules
es_declare_module
esproposal_export_star_as.enable
esproposal_export_star_as.ignore
export
export_default
export_type
extensions
facebook_fbt_none
facebook_fbt_some
facebookisms
fetch
find-module
fixpoint
flow_ast.template_strings
for
forof
function
funrec
generators
generics
geolocation
get-def
get-def2
get-imports-and-importers
getters_and_setters_disabled
getters_and_setters_enabled
haste_cycle
haste_dupe
ignore_package
immutable_methods
import
import_type
import_typeof
include
incremental
incremental_basic
incremental_cycle
incremental_delete
incremental_duplicate_delete
incremental_json
incremental_mixed_naming_cycle
incremental_non_flow_move
incremental_path
indexer
init
instanceof
integration
interface
intersection
issues-11
iter
iterable
src/util.js:27:  } else if (node.declaration && isExportDeclaration(node)) {
src/util.js:57:function isExportDeclaration(node) {
src/util.js:59:      case "ExportDeclaration":
src/util.js:60:      case "ExportDefaultDeclaration":
src/util.js:61:      case "ExportDefaultSpecifier":
src/util.js:62:      case "DeclareExportDeclaration":
src/util.js:63:      case "ExportNamedDeclaration":
src/util.js:64:      case "ExportAllDeclaration":
src/util.js:71:function getParentExportDeclaration(path) {
src/util.js:73:  if (path.getName() === "declaration" && isExportDeclaration(parentNode)) {
src/util.js:222:  isExportDeclaration,
src/util.js:223:  getParentExportDeclaration,
src/printer.js:52:      !util.getParentExportDeclaration(path)
src/printer.js:61:    util.isExportDeclaration(node) &&
src/printer.js:65:    // Export declarations are responsible for printing any decorators
src/printer.js:339:    case "ExportSpecifier":
src/printer.js:355:    case "ExportBatchSpecifier":
src/printer.js:373:    case "ExportDeclaration":
src/printer.js:374:    case "ExportDefaultDeclaration":
src/printer.js:375:    case "ExportNamedDeclaration":
src/printer.js:376:      return printExportDeclaration(path, options, print);
src/printer.js:377:    case "ExportAllDeclaration":
src/printer.js:387:    case "ExportNamespaceSpecifier":
src/printer.js:389:    case "ExportDefaultSpecifier":
src/printer.js:1247:    case "DeclareModuleExports":
src/printer.js:1259:    case "DeclareExportAllDeclaration":
src/printer.js:1261:    case "DeclareExportDeclaration":
src/printer.js:1264:        printExportDeclaration(path, options, print)
src/printer.js:1815:function printExportDeclaration(path, options, print) {
src/printer.js:1821:  if (decl["default"] || decl.type === "ExportDefaultDeclaration") {
src/printer.js:1829:      decl.type === "ExportDefaultDeclaration" &&
src/printer.js:1840:          decl.specifiers[0].type === "ExportBatchSpecifier"
src/printer.js:1878:  var parentExportDecl = util.getParentExportDeclaration(path);
src/printer.js:1880:  if (parentExportDecl) {
src/printer.js:1881:    assert.strictEqual(parentExportDecl.type, "DeclareExportDeclaration");
src/printer.js:1883:    // If the parent node has type DeclareExportDeclaration, then it
src/parser.js:31:    allowImportExportEverywhere: false,

~~~

#### 2. bash

~~~
cd /testbed; cat tests_config/run_spec.js; cat src/parser.js; grep -n "function printExportDeclaration" -A110 src/printer.js
~~~

**Result 2**

~~~
exit code 0, 0.3s
"use strict";
const fs = require('fs');
const prettier = require("../");
const types = require("ast-types");
const parser = require('../src/parser');

const RUN_AST_TESTS = process.env["AST_COMPARE"];

// Ignoring empty statements that are added into the output removes a
// lot of noise from test failures and let's us focus on the real
// failures when comparing asts
function removeEmptyStatements(ast) {
  return types.visit(ast, {
    visitEmptyStatement: function(path) {
      path.prune();
      return false;
    }
  });
}

function run_spec(dirname, options) {
  fs.readdirSync(dirname).forEach(filename => {
    if (filename.endsWith('.js') && filename !== 'jsfmt.spec.js') {
      const path = dirname + '/' + filename;

      if (!RUN_AST_TESTS) {
        const source = read(path).replace(/\r\n/g, '\n');
        const output = prettyprint(source, path, options || {});
        test(filename, () => {
          expect(source + '~'.repeat(80) + '\n' + output).toMatchSnapshot();
        });
      }

      if (RUN_AST_TESTS) {
        const source = read(dirname + '/' + filename);
        const ast = removeEmptyStatements(parse(source));
        let prettyprinted = false;
        let ppast;
        let pperr = null;
        try {
          ppast = removeEmptyStatements(parse(prettyprint(source, path)));
        }
        catch(e) {
          pperr = e.stack;
        }

        test(path + ' parse', () => {
          expect(pperr).toBe(null);
          expect(ppast).toBeDefined();
          if(ast.errors.length === 0) {
            expect(ast).toEqual(ppast);
          }
        });
      }

    }
  });
}
global.run_spec = run_spec;

function stripLocation(ast) {
  if (Array.isArray(ast)) {
    return ast.map(e => stripLocation(e));
  }
  if (typeof ast === 'object') {
    const newObj = {};
    for (var key in ast) {
      if (key === 'loc' || key === 'range' || key === 'raw' || key === 'comments') {
        continue;
      }
      newObj[key] = stripLocation(ast[key]);
    }
    return newObj;
  }
  return ast;
}

function parse(string) {
  return stripLocation(parser.parseWithFlow(string));
}

function prettyprint(src, filename, options) {
  return prettier.format(src, Object.assign({
    filename,
    parser: 'flow',
    printWidth: 80,
  }, options));
}

function read(filename) {
  return fs.readFileSync(filename, 'utf8');
}
"use strict";
function parseWithFlow(text, filename) {
  // Inline the require to avoid loading all the JS if we don't use it
  const flowParser = require("flow-parser");

  const ast = flowParser.parse(text, {
    esproposal_class_instance_fields: true,
    esproposal_class_static_fields: true,
    esproposal_export_star_as: true
  });

  if (ast.errors.length > 0) {
    let msg = ast.errors[0].message +
      " on line " +
      ast.errors[0].loc.start.line;
    if (filename) {
      msg += " in file " + filename;
    }
    throw new Error(msg);
  }

  return ast;
}

function parseWithBabylon(text) {
  // Inline the require to avoid loading all the JS if we don't use it
  const babylon = require("babylon");

  return babylon.parse(text, {
    sourceType: "module",
    allowImportExportEverywhere: false,
    allowReturnOutsideFunction: false,
    plugins: [
      "jsx",
      "flow",
      "doExpressions",
      "objectRestSpread",
      "decorators",
      "classProperties",
      "exportExtensions",
      "asyncGenerators",
      "functionBind",
      "functionSent",
      "dynamicImport"
    ]
  });
}

module.exports = { parseWithFlow, parseWithBabylon };
1815:function printExportDeclaration(path, options, print) {
1816-  var decl = path.getValue();
1817-  var parts = [ "export " ];
1818-
1819-  namedTypes.Declaration.assert(decl);
1820-
1821-  if (decl["default"] || decl.type === "ExportDefaultDeclaration") {
1822-    parts.push("default ");
1823-  }
1824-
1825-  if (decl.declaration) {
1826-    parts.push(path.call(print, "declaration"));
1827-
1828-    if (
1829-      decl.type === "ExportDefaultDeclaration" &&
1830-        (decl.declaration.type !== "ClassDeclaration" &&
1831-          decl.declaration.type !== "FunctionDeclaration" &&
1832-          decl.declaration.type !== "FunctionExpression")
1833-    ) {
1834-      parts.push(";");
1835-    }
1836-  } else {
1837-    if (decl.specifiers && decl.specifiers.length > 0) {
1838-      if (
1839-        decl.specifiers.length === 1 &&
1840-          decl.specifiers[0].type === "ExportBatchSpecifier"
1841-      ) {
1842-        parts.push("*");
1843-      } else {
1844-        parts.push(
1845-          decl.exportKind === "type" ? "type " : "",
1846-          multilineGroup(
1847-            concat([
1848-              "{",
1849-              indent(
1850-                options.tabWidth,
1851-                concat([
1852-                  options.bracketSpacing ? line : softline,
1853-                  join(concat([ ",", line ]), path.map(print, "specifiers"))
1854-                ])
1855-              ),
1856-              ifBreak(options.trailingComma ? "," : ""),
1857-              options.bracketSpacing ? line : softline,
1858-              "}"
1859-            ])
1860-          )
1861-        );
1862-      }
1863-    } else {
1864-      parts.push("{}");
1865-    }
1866-
1867-    if (decl.source) {
1868-      parts.push(" from ", path.call(print, "source"));
1869-    }
1870-
1871-    parts.push(";");
1872-  }
1873-
1874-  return concat(parts);
1875-}
1876-
1877-function printFlowDeclaration(path, parts) {
1878-  var parentExportDecl = util.getParentExportDeclaration(path);
1879-
1880-  if (parentExportDecl) {
1881-    assert.strictEqual(parentExportDecl.type, "DeclareExportDeclaration");
1882-  } else {
1883-    // If the parent node has type DeclareExportDeclaration, then it
1884-    // will be responsible for printing the "declare" token. Otherwise
1885-    // it needs to be printed with this non-exported declaration node.
1886-    parts.unshift("declare ");
1887-  }
1888-
1889-  return concat(parts);
1890-}
1891-
1892-function printClass(path, print) {
1893-  const n = path.getValue();
1894-  const parts = [ "class" ];
1895-
1896-  if (n.id) {
1897-    parts.push(" ", path.call(print, "id"), path.call(print, "typeParameters"));
1898-  }
1899-
1900-  if (n.superClass) {
1901-    parts.push(
1902-      " extends ",
1903-      path.call(print, "superClass"),
1904-      path.call(print, "superTypeParameters")
1905-    );
1906-  } else if (n.extends && n.extends.length > 0) {
1907-    parts.push(" extends ", join(", ", path.map(print, "extends")));
1908-  }
1909-
1910-  if (n["implements"] && n["implements"].length > 0) {
1911-    parts.push(" implements ", join(", ", path.map(print, "implements")));
1912-  }
1913-
1914-  parts.push(" ", path.call(print, "body"));
1915-
1916-  return parts;
1917-}
1918-
1919-function printMemberLookup(path, print) {
1920-  const property = path.call(print, "property");
1921-  const n = path.getValue();
1922-  return concat(n.computed ? [ "[", property, "]" ] : [ ".", property ]);
1923-}
1924-
1925-// We detect calls on member expressions specially to format a

~~~

#### 3. bash

~~~
cd /testbed; sed -n 300,480p src/printer.js; git diff; ls -R tests/export tests/export_default tests/esproposal_export_star_as* tests/decorators* tests/import; grep -rn "babylon" tests/*/jsfmt.spec.js tests_config; grep -rnE "export (type )?[*a-zA-Z_]+( as \w+)?( from|,)" tests --include=*.js|head -30; git log --stat -12 | grep tests/; cat index.js; sed -n 1,140p src/printer.js
~~~

**Result 3**

~~~
exit code 0, 0.5s
      if (n.argument) parts.push(" ", path.call(print, "argument"));

      return concat(parts);
    case "AwaitExpression":
      parts.push("await");

      if (n.all) parts.push("*");

      if (n.argument) parts.push(" ", path.call(print, "argument"));

      return concat(parts);
    case "ModuleDeclaration":
      parts.push("module", path.call(print, "id"));

      if (n.source) {
        assert.ok(!n.body);

        parts.push("from", path.call(print, "source"));
      } else {
        parts.push(path.call(print, "body"));
      }

      return join(" ", parts);
    case "ImportSpecifier":
      if (n.imported) {
        parts.push(path.call(print, "imported"));

        if (n.local && n.local.name !== n.imported.name) {
          parts.push(" as ", path.call(print, "local"));
        }
      } else if (n.id) {
        parts.push(path.call(print, "id"));

        if (n.name) {
          parts.push(" as ", path.call(print, "name"));
        }
      }

      return concat(parts);
    case "ExportSpecifier":
      if (n.local) {
        parts.push(path.call(print, "local"));

        if (n.exported && n.exported.name !== n.local.name) {
          parts.push(" as ", path.call(print, "exported"));
        }
      } else if (n.id) {
        parts.push(path.call(print, "id"));

        if (n.name) {
          parts.push(" as ", path.call(print, "name"));
        }
      }

      return concat(parts);
    case "ExportBatchSpecifier":
      return "*";
    case "ImportNamespaceSpecifier":
      parts.push("* as ");

      if (n.local) {
        parts.push(path.call(print, "local"));
      } else if (n.id) {
        parts.push(path.call(print, "id"));
      }

      return concat(parts);
    case "ImportDefaultSpecifier":
      if (n.local) {
        return path.call(print, "local");
      }

      return path.call(print, "id");
    case "ExportDeclaration":
    case "ExportDefaultDeclaration":
    case "ExportNamedDeclaration":
      return printExportDeclaration(path, options, print);
    case "ExportAllDeclaration":
      parts.push("export *");

      if (n.exported) {
        parts.push(" as ", path.call(print, "exported"));
      }

      parts.push(" from ", path.call(print, "source"), ";");

      return concat(parts);
    case "ExportNamespaceSpecifier":
      return concat([ "* as ", path.call(print, "exported") ]);
    case "ExportDefaultSpecifier":
      return path.call(print, "exported");
    case "ImportDeclaration":
      parts.push("import ");

      if (n.importKind && n.importKind !== "value") {
        parts.push(n.importKind + " ");
      }

      if (n.specifiers && n.specifiers.length > 0) {
        var standalones = [];
        var grouped = [];

        path.each(
          function(specifierPath) {
            var value = specifierPath.getValue();
            if (
              namedTypes.ImportDefaultSpecifier.check(value) ||
                namedTypes.ImportNamespaceSpecifier.check(value)
            ) {
              standalones.push(print(specifierPath));
            } else {
              grouped.push(print(specifierPath));
            }
          },
          "specifiers"
        );

        assert.ok(standalones.length <= 1);

        if (standalones.length > 0) {
          parts.push(standalones[0]);
        }

        if (standalones.length > 0 && grouped.length > 0) {
          parts.push(", ");
        }

        if (grouped.length > 0) {
          parts.push(
            multilineGroup(
              concat([
                "{",
                indent(
                  options.tabWidth,
                  concat([
                    options.bracketSpacing ? line : softline,
                    join(concat([ ",", line ]), grouped)
                  ])
                ),
                ifBreak(options.trailingComma ? "," : ""),
                options.bracketSpacing ? line : softline,
                "}"
              ])
            )
          );
        }

        parts.push(" from ");
      }

      parts.push(path.call(print, "source"), ";");

      return concat(parts);
    case "BlockStatement":
      var naked = path.call(
        function(bodyPath) {
          return printStatementSequence(bodyPath, options, print);
        },
        "body"
      );

      const hasContent = getFirstString(naked);
      const hasDirectives = n.directives && n.directives.length > 0;

      parts.push("{");

      // Babel 6
      if (hasDirectives) {
        path.each(
          function(childPath) {
            parts.push(
              indent(
                options.tabWidth,
                concat([ hardline, print(childPath), ";" ])
              )
            );
          },
          "directives"
        );
      }

diff --git a/package.json b/package.json
index b28bbda..b97d475 100644
--- a/package.json
+++ b/package.json
@@ -37,7 +37,8 @@
     "format": "./bin/prettier.js --write",
     "format:single": "npm run format -- src/printer.js",
     "format:all": "npm run format -- index.js src/*.js bin/*.js",
-    "build:docs": "rollup -c docs/rollup.config.js"
+    "build:docs": "rollup -c docs/rollup.config.js",
+    "lint": "echo noop"
   },
   "jest": {
     "setupFiles": [
/usr/bin/ls: cannot access 'tests/decorators*': No such file or directory
tests/esproposal_export_star_as.enable:
__snapshots__
dest.js
jsfmt.spec.js
source.js

tests/esproposal_export_star_as.enable/__snapshots__:
jsfmt.spec.js.snap

tests/esproposal_export_star_as.ignore:
__snapshots__
dest.js
jsfmt.spec.js
source.js

tests/esproposal_export_star_as.ignore/__snapshots__:
jsfmt.spec.js.snap

tests/export:
__snapshots__
bracket.js
empty.js
jsfmt.spec.js

tests/export/__snapshots__:
jsfmt.spec.js.snap

tests/export_default:
P.js
__snapshots__
jsfmt.spec.js
lib
test.js

tests/export_default/__snapshots__:
jsfmt.spec.js.snap

tests/export_default/lib:
__snapshots__
jsfmt.spec.js
lib.js

tests/export_default/lib/__snapshots__:
jsfmt.spec.js.snap

tests/import:
__snapshots__
brackets.js
jsfmt.spec.js

tests/import/__snapshots__:
jsfmt.spec.js.snap
tests/array_spread/jsfmt.spec.js:2:run_spec(__dirname, {parser: 'babylon'});
tests/comments/jsfmt.spec.js:2:run_spec(__dirname, {parser: 'babylon'});
tests/jsx_escape/jsfmt.spec.js:2:run_spec(__dirname, {parser: 'babylon'});
tests/declare_export/ES6_ExportAllFrom_Intermediary2.js:6:declare export * from "ES6_ExportAllFrom_Source2";
tests/declare_export/ES6_ExportAllFromMulti.js:3:declare export * from "./ES6_ExportAllFrom_Source1";
tests/declare_export/ES6_ExportAllFromMulti.js:4:declare export * from "./ES6_ExportAllFrom_Source2";
tests/declare_export/ES6_ExportAllFrom_Intermediary1.js:6:declare export * from "ES6_ExportAllFrom_Source1";
tests/es6modules/ES6_ExportAllFrom_Intermediary2.js:6:export * from "ES6_ExportAllFrom_Source2";
tests/es6modules/ES6_ExportAllFromMulti.js:3:export * from "./ES6_ExportAllFrom_Source1";
tests/es6modules/ES6_ExportAllFromMulti.js:4:export * from "./ES6_ExportAllFrom_Source2";
tests/es6modules/ES6_ExportAllFrom_Intermediary1.js:6:export * from "ES6_ExportAllFrom_Source1";
 tests/quotes/__snapshots__/jsfmt.spec.js.snap  | 12 +++---
 tests/strings/__snapshots__/jsfmt.spec.js.snap |  6 +--
 tests/unicode/__snapshots__/jsfmt.spec.js.snap |  4 +-
 tests/while/__snapshots__/jsfmt.spec.js.snap | 21 +++++++++++++++++++++
 tests/while/indent.js                        |  2 ++
 tests/async/__snapshots__/jsfmt.spec.js.snap | 11 +++++++++++
 tests/async/conditional-expression.js        |  3 +++
 tests/array_spread/jsfmt.spec.js |  2 +-
 tests/comments/jsfmt.spec.js     |  2 +-
 tests/jsx_escape/jsfmt.spec.js   |  2 +-
 tests/es6modules/__snapshots__/jsfmt.spec.js.snap    | 4 ++--
 tests/import_typeof/__snapshots__/jsfmt.spec.js.snap | 2 +-
"use strict";
const comments = require("./src/comments");
const version = require("./package.json").version;
const printAstToDoc = require("./src/printer").printAstToDoc;
const printDocToString = require("./src/doc-printer").printDocToString;
const normalizeOptions = require("./src/options").normalize;
const parser = require("./src/parser");
const printDocToDebug = require("./src/doc-debug").printDocToDebug;

function parse(text, opts) {
  if (opts.parser === "flow") {
    return parser.parseWithFlow(text, opts.filename);
  }
  return parser.parseWithBabylon(text);
}

function attachComments(text, ast, opts) {
  if (ast.comments) {
    comments.attach(ast.comments, ast, text);
    ast.comments = [];
  }
  ast.tokens = [];
  opts.originalText = text;
}

function format(text, opts) {
  const ast = parse(text, opts);
  attachComments(text, ast, opts);
  const doc = printAstToDoc(ast, opts);
  const str = printDocToString(doc, opts.printWidth);
  return str;
}

function formatWithShebang(text, opts) {
  if (!text.startsWith("#!")) {
    return format(text, opts);
  }

  const index = text.indexOf("\n");
  const shebang = text.slice(0, index + 1);
  const programText = text.slice(index + 1);
  const nextChar = text.charAt(index + 1);
  const addNewline = nextChar == "\n" || nextChar == "\r";

  return shebang + (addNewline ? "\n" : "") + format(programText, opts);
}

module.exports = {
  format: function(text, opts) {
    return formatWithShebang(text, normalizeOptions(opts));
  },
  version: version,
  __debug: {
    // Doesn't handle shebang for now
    formatDoc: function(doc, opts) {
      opts = normalizeOptions(opts);
      const debug = printDocToDebug(doc);
      const str = format(debug, opts);
      return str;
    },
    printToDoc: function(text, opts) {
      opts = normalizeOptions(opts);
      const ast = parse(text, opts);
      attachComments(text, ast, opts);
      const doc = printAstToDoc(ast, opts);
      return doc;
    },
    printDocToString: function(doc, opts) {
      opts = normalizeOptions(opts);
      const str = printDocToString(doc, opts.printWidth);
      return str;
    }
  }
};
"use strict";
var assert = require("assert");
var comments = require("./comments");
var FastPath = require("./fast-path");
var util = require("./util");
var isIdentifierName = require("esutils").keyword.isIdentifierNameES6;

var docBuilders = require("./doc-builders");
var concat = docBuilders.concat;
var join = docBuilders.join;
var line = docBuilders.line;
var hardline = docBuilders.hardline;
var softline = docBuilders.softline;
var literalline = docBuilders.literalline;
var group = docBuilders.group;
var multilineGroup = docBuilders.multilineGroup;
var indent = docBuilders.indent;
var conditionalGroup = docBuilders.conditionalGroup;
var ifBreak = docBuilders.ifBreak;

var docUtils = require("./doc-utils");
var hasHardLine = docUtils.hasHardLine;
var getFirstString = docUtils.getFirstString;
var isEmpty = docUtils.isEmpty;

var types = require("ast-types");
var namedTypes = types.namedTypes;
var isString = types.builtInTypes.string;
var isObject = types.builtInTypes.object;

function maybeAddParens(path, lines) {
  return path.needsParens() ? concat([ "(", lines, ")" ]) : lines;
}

function genericPrint(path, options, printPath) {
  assert.ok(path instanceof FastPath);

  var node = path.getValue();
  var parts = [];
  var needsParens = false;
  var linesWithoutParens = genericPrintNoParens(path, options, printPath);

  if (!node || isEmpty(linesWithoutParens)) {
    return linesWithoutParens;
  }

  if (
    node.decorators &&
      node.decorators.length > 0 &&
      // If the parent node is an export declaration, it will be
      // responsible for printing node.decorators.
      !util.getParentExportDeclaration(path)
  ) {
    path.each(
      function(decoratorPath) {
        parts.push(printPath(decoratorPath), line);
      },
      "decorators"
    );
  } else if (
    util.isExportDeclaration(node) &&
      node.declaration &&
      node.declaration.decorators
  ) {
    // Export declarations are responsible for printing any decorators
    // that logically apply to node.declaration.
    path.each(
      function(decoratorPath) {
        parts.push(printPath(decoratorPath), line);
      },
      "declaration",
      "decorators"
    );
  } else {
    // Nodes with decorators can't have parentheses, so we can avoid
    // computing path.needsParens() except in this case.
    needsParens = path.needsParens();
  }

  if (needsParens) {
    parts.unshift("(");
  }

  parts.push(linesWithoutParens);

  if (needsParens) {
    parts.push(")");
  }

  return concat(parts);
}

function genericPrintNoParens(path, options, print) {
  var n = path.getValue();

  if (!n) {
    return "";
  }

  if (typeof n === "string") {
    return n;
  }

  // TODO: For some reason NumericLiteralTypeAnnotation is not
  // printable so this throws, but I think that's a bug in ast-types.
  // This assert isn't very useful though.
  // namedTypes.Printable.assert(n);
  var parts = [];
  switch (n.type) {
    case "File":
      return path.call(print, "program");
    case "Program":
      // Babel 6
      if (n.directives) {
        path.each(
          function(childPath) {
            parts.push(print(childPath), ";", hardline);
          },
          "directives"
        );
      }

      parts.push(
        path.call(
          function(bodyPath) {
            return printStatementSequence(bodyPath, options, print);
          },
          "body"
        )
      );

      parts.push(hardline);

      return concat(parts);
    // Babel extension.
    case "Noop":
    case "EmptyStatement":
      return "";
    case "ExpressionStatement":
      return concat([ path.call(print, "expression"), ";" ]);

~~~

#### 4. bash

~~~
cd /testbed; cat > /tmp/t.js <<'E'
const p=require('/testbed');const {parseWithBabylon:b,parseWithFlow:f}=require('/testbed/src/parser');
const long='aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc';
for(const s of ["export reducer from './reducer'","export * as ns from 'mod';","export v, * as ns2 from 'mod';","export v, { x, y as w } from 'mod';","export v, {} from 'mod';","export {} from 'mod';","export {};","export * from 'mod';","export { default } from 'mod';","export { default as v } from 'mod';","export {a, b};","export type { A } from 'mod';","export type {} from 'mod';","export v, {"+long+"} from 'mod';","export {"+long+"} from 'mod';","export default from 'mod';","export default, {a} from 'mod';","import a, {} from 'a'","import {} from 'a'","import a, * as b from 'a'","import a, {"+long+"} from 'a'","export /* c */ v /* d */ from 'mod'; // e"])
 for(const parser of ['babylon','flow']){let o;try{o=p.format(s,{parser})}catch(e){o='ERR '+e.message.split('\n')[0]}
 let k='';try{const n=(parser=='flow'?f:b)(s);const d=(n.program||n).body[0];k=d.type+':'+(d.specifiers||[]).map(x=>x.type)}catch(e){}
 console.log(parser,'|',s,'\n   =>',o.trim(),'\n   ',k)}
E
node /tmp/t.js; npx jest 2>&1 | tail -30
~~~

**Result 4**

~~~
exit code 0, 26.3s
babylon | export reducer from './reducer'
   => export { reducer } from "./reducer";
    ExportNamedDeclaration:ExportDefaultSpecifier
flow | export reducer from './reducer'
   => ERR Unexpected identifier on line 1

babylon | export * as ns from 'mod';
   => export { * as ns } from "mod";
    ExportNamedDeclaration:ExportNamespaceSpecifier
flow | export * as ns from 'mod';
   => export { * as ns } from "mod";
    ExportNamedDeclaration:ExportNamespaceSpecifier
babylon | export v, * as ns2 from 'mod';
   => export { v, * as ns2 } from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier,ExportNamespaceSpecifier
flow | export v, * as ns2 from 'mod';
   => ERR Unexpected identifier on line 1

babylon | export v, { x, y as w } from 'mod';
   => export { v, x, y as w } from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier,ExportSpecifier,ExportSpecifier
flow | export v, { x, y as w } from 'mod';
   => ERR Unexpected identifier on line 1

babylon | export v, {} from 'mod';
   => export { v } from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier
flow | export v, {} from 'mod';
   => ERR Unexpected identifier on line 1

babylon | export {} from 'mod';
   => export {} from "mod";
    ExportNamedDeclaration:
flow | export {} from 'mod';
   => export {} from "mod";
    ExportNamedDeclaration:
babylon | export {};
   => export {};
    ExportNamedDeclaration:
flow | export {};
   => export {};
    ExportNamedDeclaration:
babylon | export * from 'mod';
   => export * from "mod";
    ExportAllDeclaration:
flow | export * from 'mod';
   => export * from "mod";
    ExportAllDeclaration:
babylon | export { default } from 'mod';
   => export { default } from "mod";
    ExportNamedDeclaration:ExportSpecifier
flow | export { default } from 'mod';
   => export { default } from "mod";
    ExportNamedDeclaration:ExportSpecifier
babylon | export { default as v } from 'mod';
   => export { default as v } from "mod";
    ExportNamedDeclaration:ExportSpecifier
flow | export { default as v } from 'mod';
   => export { default as v } from "mod";
    ExportNamedDeclaration:ExportSpecifier
babylon | export {a, b};
   => export { a, b };
    ExportNamedDeclaration:ExportSpecifier,ExportSpecifier
flow | export {a, b};
   => export { a, b };
    ExportNamedDeclaration:ExportSpecifier,ExportSpecifier
babylon | export type { A } from 'mod';
   => export type { A } from "mod";
    ExportNamedDeclaration:ExportSpecifier
flow | export type { A } from 'mod';
   => export type { A } from "mod";
    ExportNamedDeclaration:ExportSpecifier
babylon | export type {} from 'mod';
   => export {} from "mod";
    ExportNamedDeclaration:
flow | export type {} from 'mod';
   => export {} from "mod";
    ExportNamedDeclaration:
babylon | export v, {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'mod';
   => export {
  v,
  aaaaaaaaaaaaaaaaaaaaaa,
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  cccccccccccccccccccccccccc
} from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier,ExportSpecifier,ExportSpecifier,ExportSpecifier
flow | export v, {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'mod';
   => ERR Unexpected identifier on line 1

babylon | export {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'mod';
   => export {
  aaaaaaaaaaaaaaaaaaaaaa,
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  cccccccccccccccccccccccccc
} from "mod";
    ExportNamedDeclaration:ExportSpecifier,ExportSpecifier,ExportSpecifier
flow | export {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'mod';
   => export {
  aaaaaaaaaaaaaaaaaaaaaa,
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  cccccccccccccccccccccccccc
} from "mod";
    ExportNamedDeclaration:ExportSpecifier,ExportSpecifier,ExportSpecifier
babylon | export default from 'mod';
   => export { default } from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier
flow | export default from 'mod';
   => ERR Unexpected string on line 1

babylon | export default, {a} from 'mod';
   => export { default, a } from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier,ExportSpecifier
flow | export default, {a} from 'mod';
   => ERR Unexpected token , on line 1

babylon | import a, {} from 'a'
   => import a from "a";
    ImportDeclaration:ImportDefaultSpecifier
flow | import a, {} from 'a'
   => import a from "a";
    ImportDeclaration:ImportDefaultSpecifier
babylon | import {} from 'a'
   => import "a";
    ImportDeclaration:
flow | import {} from 'a'
   => import "a";
    ImportDeclaration:
babylon | import a, * as b from 'a'
   => ERR The expression evaluated to a falsy value:
    ImportDeclaration:ImportDefaultSpecifier,ImportNamespaceSpecifier
flow | import a, * as b from 'a'
   => ERR The expression evaluated to a falsy value:
    ImportDeclaration:ImportDefaultSpecifier,ImportNamespaceSpecifier
babylon | import a, {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'a'
   => import a, {
  aaaaaaaaaaaaaaaaaaaaaa,
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  cccccccccccccccccccccccccc
} from "a";
    ImportDeclaration:ImportDefaultSpecifier,ImportSpecifier,ImportSpecifier,ImportSpecifier
flow | import a, {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'a'
   => import a, {
  aaaaaaaaaaaaaaaaaaaaaa,
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  cccccccccccccccccccccccccc
} from "a";
    ImportDeclaration:ImportDefaultSpecifier,ImportSpecifier,ImportSpecifier,ImportSpecifier
babylon | export /* c */ v /* d */ from 'mod'; // e
   => export {
  /* c */
  v /* d */
} from "mod"; // e
    ExportNamedDeclaration:ExportDefaultSpecifier
flow | export /* c */ v /* d */ from 'mod'; // e
   => ERR Unexpected identifier on line 1

 PASS  tests/declare_export/jsfmt.spec.js
 PASS  tests/enumerror/jsfmt.spec.js
 PASS  tests/config_module_name_mapper_filetype/jsfmt.spec.js
 PASS  tests/error_messages/jsfmt.spec.js
 PASS  tests/optional/jsfmt.spec.js
 PASS  tests/shape/jsfmt.spec.js
 PASS  tests/taint/jsfmt.spec.js
 PASS  tests/getters_and_setters_enabled/jsfmt.spec.js
 PASS  tests/strict/jsfmt.spec.js
 PASS  tests/issues-11/jsfmt.spec.js
 PASS  tests/class_subtyping/jsfmt.spec.js
 PASS  tests/config_all_false/jsfmt.spec.js
 PASS  tests/jsx/jsfmt.spec.js
 PASS  tests/annot/any/jsfmt.spec.js
 PASS  tests/refi/jsfmt.spec.js
 PASS  tests/annot/jsfmt.spec.js
 PASS  tests/auxiliary/lib/jsfmt.spec.js
 PASS  tests/import_type/jsfmt.spec.js
 PASS  tests/auxiliary/jsfmt.spec.js
 PASS  tests/disjoint-union-perf/jsfmt.spec.js
 PASS  tests/symlink/jsfmt.spec.js
 PASS  tests/lib_interfaces/declarations/jsfmt.spec.js
 PASS  tests/switch/jsfmt.spec.js
 PASS  tests/union-intersection/jsfmt.spec.js

Test Suites: 382 passed, 382 total
Tests:       1095 passed, 1095 total
Snapshots:   1095 passed, 1095 total
Time:        20.85s
Ran all test suites.

~~~

#### 5. bash

~~~
cd /testbed; cat tests/esproposal_export_star_as*/source.js; grep -rnE "export \{? ?\*" tests --include=*.snap | head -20; cat tests/export/*.js tests/import/*.js tests/export/__snapshots__/*; cat tests/jsx_escape/jsfmt.spec.js; grep -rnE "import (type )?\w+, ?\*" tests | head; head -20 CHANGELOG.md
~~~

**Result 5**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 0.4s
// @flow

export var str = 'asdf';
export var num = 42;
// @flow

export var str = 'asdf';
export var num = 42;
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:263:declare export * from \"ES6_ExportAllFrom_Source1\";
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:270:declare export * from \"ES6_ExportAllFrom_Source1\"
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:280:declare export * from \"ES6_ExportAllFrom_Source2\";
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:287:declare export * from \"ES6_ExportAllFrom_Source2\"
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:328:declare export * from \"./ES6_ExportAllFrom_Source1\";
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:329:declare export * from \"./ES6_ExportAllFrom_Source2\";
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:333:declare export * from \"./ES6_ExportAllFrom_Source1\"
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:334:declare export * from \"./ES6_ExportAllFrom_Source2\"
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:869:// == Multi \`export *\` should combine exports == //
tests/declare_export/__snapshots__/jsfmt.spec.js.snap:1193:// == Multi \`export *\` should combine exports == //
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:338:export * from \"ES6_ExportAllFrom_Source1\";
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:345:export * from \"ES6_ExportAllFrom_Source1\";
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:355:export * from \"ES6_ExportAllFrom_Source2\";
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:362:export * from \"ES6_ExportAllFrom_Source2\";
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:403:export * from \"./ES6_ExportAllFrom_Source1\";
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:404:export * from \"./ES6_ExportAllFrom_Source2\";
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:408:export * from \"./ES6_ExportAllFrom_Source1\";
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:409:export * from \"./ES6_ExportAllFrom_Source2\";
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:967:// == Multi \`export *\` should combine exports == //
tests/es6modules/__snapshots__/jsfmt.spec.js.snap:1326:// == Multi \`export *\` should combine exports == //
export {
  runTaskForChanged,
  description,
  someOtherLabel,
  thatMakes,
  itGo,
  multiLine,
  andMore,
  soWeCanGetItTo80Columns
};
export {fitsIn, oneLine};
export {};
export {} from ".";
run_spec(__dirname);
run_spec(__dirname, {bracketSpacing: false});
import {
  runTaskForChanged,
  description,
  someOtherLabel,
  thatMakes,
  itGo,
  multiLine,
  andMore,
  soWeCanGetItTo80Columns
} from '.';
import {fitsIn, oneLine} from '.';
run_spec(__dirname);
run_spec(__dirname, {bracketSpacing: false});
exports[`test bracket.js 1`] = `
"export {
  runTaskForChanged,
  description,
  someOtherLabel,
  thatMakes,
  itGo,
  multiLine,
  andMore,
  soWeCanGetItTo80Columns
};
export {fitsIn, oneLine};
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
export {
  runTaskForChanged,
  description,
  someOtherLabel,
  thatMakes,
  itGo,
  multiLine,
  andMore,
  soWeCanGetItTo80Columns
};
export { fitsIn, oneLine };
"
`;

exports[`test bracket.js 2`] = `
"export {
  runTaskForChanged,
  description,
  someOtherLabel,
  thatMakes,
  itGo,
  multiLine,
  andMore,
  soWeCanGetItTo80Columns
};
export {fitsIn, oneLine};
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
export {
  runTaskForChanged,
  description,
  someOtherLabel,
  thatMakes,
  itGo,
  multiLine,
  andMore,
  soWeCanGetItTo80Columns
};
export {fitsIn, oneLine};
"
`;

exports[`test empty.js 1`] = `
"export {};
export {} from \".\";
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
export {};
export {} from \".\";
"
`;

exports[`test empty.js 2`] = `
"export {};
export {} from \".\";
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
export {};
export {} from \".\";
"
`;
run_spec(__dirname);
run_spec(__dirname, {parser: 'babylon'});
# 0.0.10

[link](https://github.com/jlongster/prettier/compare/0.0.9...0.0.10)

* Add description to package.json (#320)
* Fix crash for single rest on class declaration (#315)
* Add canonical link to Prettier SublimeText package. (#318)
* Properly escape JSXText (#329)
* Hug objects and arrays inside of JSXExpressionContainer (#213)
* Add quotes around unicode keys in flow parser (#328)
* Add tests for comments (#330)
* Print dangling comments in blocks (#331)
* Remove Printer module in favor of single function (#333)
* Split pp.js into doc-{printer,builders,utils}.js (#334)
* Fix node 4 (#336)
* Remove unused functions from recast (#337)
* Kill fromString (#335)
* Extract parser.js (#338)
* Normalize exports (#339)
* Refactor index.js (#340)

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Assistant**

~~~
Now the tests, with the expected output written by hand. It follows the issue's rule and the way imports already print default and grouped specifiers.
~~~

#### 6. create

~~~
{
 "path": "/testbed/tests/export_extension/jsfmt.spec.js",
 "content": "run_spec(__dirname, {parser: 'babylon'});\nrun_spec(__dirname, {parser: 'babylon', bracketSpacing: false});\n"
}
~~~

**Result 6**

~~~
Created /testbed/tests/export_extension/jsfmt.spec.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "/testbed/tests/export_extension/export.js",
 "content": "export reducer from './reducer'\nexport default from 'mod';\nexport * as ns from 'mod';\nexport v, * as ns2 from 'mod';\nexport v2, { x, y as w } from 'mod';\nexport v3, { runTaskForChanged, description, someOtherLabel, thatMakes, itGo } from 'mod';\nexport { a } from 'mod';\nexport { default as b } from 'mod';\nexport * from 'mod';\nexport {} from 'mod';\n"
}
~~~

**Result 7**

~~~
Created /testbed/tests/export_extension/export.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
 "path": "/testbed/tests/export_extension/__snapshots__/jsfmt.spec.js.snap",
 "content": "exports[`test export.js 1`] = `\n\"export reducer from \\'./reducer\\'\nexport default from \\'mod\\';\nexport * as ns from \\'mod\\';\nexport v, * as ns2 from \\'mod\\';\nexport v2, { x, y as w } from \\'mod\\';\nexport v3, { runTaskForChanged, description, someOtherLabel, thatMakes, itGo } from \\'mod\\';\nexport { a } from \\'mod\\';\nexport { default as b } from \\'mod\\';\nexport * from \\'mod\\';\nexport {} from \\'mod\\';\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nexport reducer from \\\"./reducer\\\";\nexport default from \\\"mod\\\";\nexport * as ns from \\\"mod\\\";\nexport v, * as ns2 from \\\"mod\\\";\nexport v2, { x, y as w } from \\\"mod\\\";\nexport v3, {\n  runTaskForChanged,\n  description,\n  someOtherLabel,\n  thatMakes,\n  itGo\n} from \\\"mod\\\";\nexport { a } from \\\"mod\\\";\nexport { default as b } from \\\"mod\\\";\nexport * from \\\"mod\\\";\nexport {} from \\\"mod\\\";\n\"\n`;\n\nexports[`test export.js 2`] = `\n\"export reducer from \\'./reducer\\'\nexport default from \\'mod\\';\nexport * as ns from \\'mod\\';\nexport v, * as ns2 from \\'mod\\';\nexport v2, { x, y as w } from \\'mod\\';\nexport v3, { runTaskForChanged, description, someOtherLabel, thatMakes, itGo } from \\'mod\\';\nexport { a } from \\'mod\\';\nexport { default as b } from \\'mod\\';\nexport * from \\'mod\\';\nexport {} from \\'mod\\';\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nexport reducer from \\\"./reducer\\\";\nexport default from \\\"mod\\\";\nexport * as ns from \\\"mod\\\";\nexport v, * as ns2 from \\\"mod\\\";\nexport v2, {x, y as w} from \\\"mod\\\";\nexport v3, {\n  runTaskForChanged,\n  description,\n  someOtherLabel,\n  thatMakes,\n  itGo\n} from \\\"mod\\\";\nexport {a} from \\\"mod\\\";\nexport {default as b} from \\\"mod\\\";\nexport * from \\\"mod\\\";\nexport {} from \\\"mod\\\";\n\"\n`;\n"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Result 8**

~~~
Created /testbed/tests/export_extension/__snapshots__/jsfmt.spec.js.snap. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/tests/import/default_and_namespace.js",
 "content": "import a, * as b from 'a';\n"
}
~~~

**Result 9**

~~~
Created /testbed/tests/import/default_and_namespace.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
cd /testbed; npx jest --ci tests/export_extension/ tests/import/ 2>&1 | head -90; git status --short; tail -5 tests/import/__snapshots__/*
~~~

**Result 10**

~~~
exit code 0, 2.0s
Unrecognized options: ci
No tests found
  1 file checked.
  testPathDirs: /testbed - 1 match
  testPathIgnorePatterns: tests/new_react,tests/more_react - 1 match
  testRegex: jsfmt\.spec\.js$ - 0 matches
 M package.json
?? tests/export_extension/
?? tests/import/default_and_namespace.js
  soWeCanGetItTo80Columns
} from \".\";
import {fitsIn, oneLine} from \".\";
"
`;

~~~

#### 11. edit

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
 "path": "/testbed/tests/import/__snapshots__/jsfmt.spec.js.snap",
 "old": "import {fitsIn, oneLine} from \\\".\\\";\n\"\n`;\n",
 "new": "import {fitsIn, oneLine} from \\\".\\\";\n\"\n`;\n\nexports[`test default_and_namespace.js 1`] = `\n\"import a, * as b from \\'a\\';\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nimport a, * as b from \\\"a\\\";\n\"\n`;\n\nexports[`test default_and_namespace.js 2`] = `\n\"import a, * as b from \\'a\\';\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nimport a, * as b from \\\"a\\\";\n\"\n`;\n"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Result 11**

~~~
Edited /testbed/tests/import/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed; npx jest 'tests/(export_extension|import)/' 2>&1 | head -120
~~~

**Result 12**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 2.9s
 FAIL  tests/export_extension/jsfmt.spec.js
  ● export.js

    expect(value).toMatchSnapshot()

    Received value does not match stored snapshot 1.

    - Snapshot
    + Received

    @@ -7,16 +7,17 @@
     export { a } from 'mod';
     export { default as b } from 'mod';
     export * from 'mod';
     export {} from 'mod';
     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    -export reducer from "./reducer";
    -export default from "mod";
    -export * as ns from "mod";
    -export v, * as ns2 from "mod";
    -export v2, { x, y as w } from "mod";
    -export v3, {
    +export { reducer } from "./reducer";
    +export { default } from "mod";
    +export { * as ns } from "mod";
    +export { v, * as ns2 } from "mod";
    +export { v2, x, y as w } from "mod";
    +export {
    +  v3,
       runTaskForChanged,
       description,
       someOtherLabel,
       thatMakes,
       itGo

      at Object.<anonymous> (tests_config/run_spec.js:30:59)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  ● export.js

    expect(value).toMatchSnapshot()

    Received value does not match stored snapshot 2.

    - Snapshot
    + Received

    @@ -7,16 +7,17 @@
     export { a } from 'mod';
     export { default as b } from 'mod';
     export * from 'mod';
     export {} from 'mod';
     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    -export reducer from "./reducer";
    -export default from "mod";
    -export * as ns from "mod";
    -export v, * as ns2 from "mod";
    -export v2, {x, y as w} from "mod";
    -export v3, {
    +export {reducer} from "./reducer";
    +export {default} from "mod";
    +export {* as ns} from "mod";
    +export {v, * as ns2} from "mod";
    +export {v2, x, y as w} from "mod";
    +export {
    +  v3,
       runTaskForChanged,
       description,
       someOtherLabel,
       thatMakes,
       itGo

      at Object.<anonymous> (tests_config/run_spec.js:30:59)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

 FAIL  tests/import/jsfmt.spec.js
  ● Test suite failed to run

    AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:

      assert.ok(standalones.length <= 1)


      at genericPrintNoParens (src/printer.js:417:16)
      at genericPrint (src/printer.js:41:28)
      at src/printer.js:2401:10
      at Object.printComments (src/comments.js:293:17)
      at printGenerically (src/printer.js:2399:21)
      at src/printer.js:1558:25
      at FastPath.map (src/fast-path.js:153:19)
      at printStatementSequence (src/printer.js:1543:8)
      at src/printer.js:126:16
      at FastPath.call (src/fast-path.js:99:16)

Snapshot Summary
 › 2 snapshot tests failed in 1 test suite. Inspect your code changes or run with `npm run npx -- -u` to update them.

Test Suites: 2 failed, 2 total
Tests:       2 failed, 2 total
Snapshots:   2 failed, 2 total
Time:        0.741s, estimated 1s
Ran all test suites matching "tests/(export_extension|import)/".

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Assistant**

~~~
They fail for the expected reason. Import and export specifiers follow the same rule: braces go only around named specifiers. So I'll use one helper for both.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/printer.js",
 "old": "        var standalones = [];\n        var grouped = [];\n\n        path.each(\n          function(specifierPath) {\n            var value = specifierPath.getValue();\n            if (\n              namedTypes.ImportDefaultSpecifier.check(value) ||\n                namedTypes.ImportNamespaceSpecifier.check(value)\n            ) {\n              standalones.push(print(specifierPath));\n            } else {\n              grouped.push(print(specifierPath));\n            }\n          },\n          \"specifiers\"\n        );\n\n        assert.ok(standalones.length <= 1);\n\n        if (standalones.length > 0) {\n          parts.push(standalones[0]);\n        }\n\n        if (standalones.length > 0 && grouped.length > 0) {\n          parts.push(\", \");\n        }\n\n        if (grouped.length > 0) {\n          parts.push(\n            multilineGroup(\n              concat([\n                \"{\",\n                indent(\n                  options.tabWidth,\n                  concat([\n                    options.bracketSpacing ? line : softline,\n                    join(concat([ \",\", line ]), grouped)\n                  ])\n                ),\n                ifBreak(options.trailingComma ? \",\" : \"\"),\n                options.bracketSpacing ? line : softline,\n                \"}\"\n              ])\n            )\n          );\n        }\n\n        parts.push(\" from \");\n      }",
 "new": "        parts.push(printModuleSpecifiers(path, options, print), \" from \");\n      }"
}
~~~

**Result 13**

~~~
Edited /testbed/src/printer.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/printer.js",
 "old": "      if (\n        decl.specifiers.length === 1 &&\n          decl.specifiers[0].type === \"ExportBatchSpecifier\"\n      ) {\n        parts.push(\"*\");\n      } else {\n        parts.push(\n          decl.exportKind === \"type\" ? \"type \" : \"\",\n          multilineGroup(\n            concat([\n              \"{\",\n              indent(\n                options.tabWidth,\n                concat([\n                  options.bracketSpacing ? line : softline,\n                  join(concat([ \",\", line ]), path.map(print, \"specifiers\"))\n                ])\n              ),\n              ifBreak(options.trailingComma ? \",\" : \"\"),\n              options.bracketSpacing ? line : softline,\n              \"}\"\n            ])\n          )\n        );\n      }\n    } else {",
 "new": "      parts.push(\n        decl.exportKind === \"type\" ? \"type \" : \"\",\n        printModuleSpecifiers(path, options, print)\n      );\n    } else {"
}
~~~

**Result 14**

~~~
Edited /testbed/src/printer.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/printer.js",
 "old": "function printExportDeclaration(path, options, print) {",
 "new": "// Prints the specifiers of an import or export declaration. Only named\n// specifiers belong inside the braces; default, namespace and batch\n// specifiers are printed on their own in front of them:\n//\n//   import a, { b, c as d } from \"mod\";\n//   export a, * as b from \"mod\";\nfunction printModuleSpecifiers(path, options, print) {\n  const standalones = [];\n  const grouped = [];\n\n  path.each(\n    function(specifierPath) {\n      const type = specifierPath.getValue().type;\n      if (type === \"ImportSpecifier\" || type === \"ExportSpecifier\") {\n        grouped.push(print(specifierPath));\n      } else {\n        standalones.push(print(specifierPath));\n      }\n    },\n    \"specifiers\"\n  );\n\n  const parts = standalones.slice();\n\n  if (grouped.length > 0) {\n    parts.push(\n      multilineGroup(\n        concat([\n          \"{\",\n          indent(\n            options.tabWidth,\n            concat([\n              options.bracketSpacing ? line : softline,\n              join(concat([ \",\", line ]), grouped)\n            ])\n          ),\n          ifBreak(options.trailingComma ? \",\" : \"\"),\n          options.bracketSpacing ? line : softline,\n          \"}\"\n        ])\n      )\n    );\n  }\n\n  return join(\", \", parts);\n}\n\nfunction printExportDeclaration(path, options, print) {"
}
~~~

**Result 15**

~~~
Edited /testbed/src/printer.js (1 replacement(s)).
~~~

#### 16. bash

~~~
cd /testbed; node /tmp/t.js | grep -A8 "^babylon"; npx jest 2>&1 | grep -v PASS | tail -40; git status --short; git diff --stat
~~~

**Result 16**

~~~
exit code 0, 12.3s
babylon | export reducer from './reducer'
   => export reducer from "./reducer";
    ExportNamedDeclaration:ExportDefaultSpecifier
flow | export reducer from './reducer'
   => ERR Unexpected identifier on line 1

babylon | export * as ns from 'mod';
   => export * as ns from "mod";
    ExportNamedDeclaration:ExportNamespaceSpecifier
flow | export * as ns from 'mod';
   => export * as ns from "mod";
    ExportNamedDeclaration:ExportNamespaceSpecifier
babylon | export v, * as ns2 from 'mod';
   => export v, * as ns2 from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier,ExportNamespaceSpecifier
flow | export v, * as ns2 from 'mod';
   => ERR Unexpected identifier on line 1

babylon | export v, { x, y as w } from 'mod';
   => export v, { x, y as w } from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier,ExportSpecifier,ExportSpecifier
flow | export v, { x, y as w } from 'mod';
   => ERR Unexpected identifier on line 1

babylon | export v, {} from 'mod';
   => export v from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier
flow | export v, {} from 'mod';
   => ERR Unexpected identifier on line 1

babylon | export {} from 'mod';
   => export {} from "mod";
    ExportNamedDeclaration:
flow | export {} from 'mod';
   => export {} from "mod";
    ExportNamedDeclaration:
babylon | export {};
   => export {};
    ExportNamedDeclaration:
flow | export {};
   => export {};
    ExportNamedDeclaration:
babylon | export * from 'mod';
   => export * from "mod";
    ExportAllDeclaration:
flow | export * from 'mod';
   => export * from "mod";
    ExportAllDeclaration:
babylon | export { default } from 'mod';
   => export { default } from "mod";
    ExportNamedDeclaration:ExportSpecifier
flow | export { default } from 'mod';
   => export { default } from "mod";
    ExportNamedDeclaration:ExportSpecifier
babylon | export { default as v } from 'mod';
   => export { default as v } from "mod";
    ExportNamedDeclaration:ExportSpecifier
flow | export { default as v } from 'mod';
   => export { default as v } from "mod";
    ExportNamedDeclaration:ExportSpecifier
babylon | export {a, b};
   => export { a, b };
    ExportNamedDeclaration:ExportSpecifier,ExportSpecifier
flow | export {a, b};
   => export { a, b };
    ExportNamedDeclaration:ExportSpecifier,ExportSpecifier
babylon | export type { A } from 'mod';
   => export type { A } from "mod";
    ExportNamedDeclaration:ExportSpecifier
flow | export type { A } from 'mod';
   => export type { A } from "mod";
    ExportNamedDeclaration:ExportSpecifier
babylon | export type {} from 'mod';
   => export {} from "mod";
    ExportNamedDeclaration:
flow | export type {} from 'mod';
   => export {} from "mod";
    ExportNamedDeclaration:
babylon | export v, {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'mod';
   => export v, {
  aaaaaaaaaaaaaaaaaaaaaa,
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  cccccccccccccccccccccccccc
} from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier,ExportSpecifier,ExportSpecifier,ExportSpecifier
flow | export v, {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'mod';
   => ERR Unexpected identifier on line 1
--
babylon | export {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'mod';
   => export {
  aaaaaaaaaaaaaaaaaaaaaa,
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  cccccccccccccccccccccccccc
} from "mod";
    ExportNamedDeclaration:ExportSpecifier,ExportSpecifier,ExportSpecifier
flow | export {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'mod';
   => export {
--
babylon | export default from 'mod';
   => export default from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier
flow | export default from 'mod';
   => ERR Unexpected string on line 1

babylon | export default, {a} from 'mod';
   => export default, { a } from "mod";
    ExportNamedDeclaration:ExportDefaultSpecifier,ExportSpecifier
flow | export default, {a} from 'mod';
   => ERR Unexpected token , on line 1

babylon | import a, {} from 'a'
   => import a from "a";
    ImportDeclaration:ImportDefaultSpecifier
flow | import a, {} from 'a'
   => import a from "a";
    ImportDeclaration:ImportDefaultSpecifier
babylon | import {} from 'a'
   => import "a";
    ImportDeclaration:
flow | import {} from 'a'
   => import "a";
    ImportDeclaration:
babylon | import a, * as b from 'a'
   => import a, * as b from "a";
    ImportDeclaration:ImportDefaultSpecifier,ImportNamespaceSpecifier
flow | import a, * as b from 'a'
   => import a, * as b from "a";
    ImportDeclaration:ImportDefaultSpecifier,ImportNamespaceSpecifier
babylon | import a, {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'a'
   => import a, {
  aaaaaaaaaaaaaaaaaaaaaa,
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  cccccccccccccccccccccccccc
} from "a";
    ImportDeclaration:ImportDefaultSpecifier,ImportSpecifier,ImportSpecifier,ImportSpecifier
flow | import a, {aaaaaaaaaaaaaaaaaaaaaa, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, cccccccccccccccccccccccccc} from 'a'
   => import a, {
--
babylon | export /* c */ v /* d */ from 'mod'; // e
   => export /* c */
v /* d */ from "mod"; // e
    ExportNamedDeclaration:ExportDefaultSpecifier
flow | export /* c */ v /* d */ from 'mod'; // e
   => ERR Unexpected identifier on line 1


Test Suites: 383 passed, 383 total
Tests:       1099 passed, 1099 total
Snapshots:   1099 passed, 1099 total
Time:        9.899s, estimated 11s
Ran all test suites.
 M package.json
 M src/printer.js
 M tests/import/__snapshots__/jsfmt.spec.js.snap
?? tests/export_extension/
?? tests/import/default_and_namespace.js
 package.json                                  |   3 +-
 src/printer.js                                | 126 +++++++++++---------------
 tests/import/__snapshots__/jsfmt.spec.js.snap |  14 +++
 3 files changed, 68 insertions(+), 75 deletions(-)

~~~

**Assistant**

~~~
`export reducer from './reducer'` now formats as `export reducer from "./reducer";`, with no added braces. The full test suite passes, including the new cases.

**Cause:** `printExportDeclaration` in `src/printer.js` put every specifier inside `{ … }`, including default and namespace ones.

**Fix:** a new helper, `printModuleSpecifiers`, puts only named specifiers in braces and prints the others in front of them. Imports already followed this rule in their own copy of the code, so both now use the helper.

These forms are now also printed correctly:
- `export default from 'mod'`
- `export * as ns from 'mod'`, which previously came out as the invalid `export { * as ns }`
- `export v, * as ns from 'mod'`
- `export v, { x, y as w } from 'mod'`, including when the list is long enough to wrap

**Also fixed:** `import a, * as b from 'a'` used to crash the formatter with an assertion error. It is valid standard syntax, and sharing the helper fixes it.

**Unchanged:** ordinary `export { a }`, `export {}`, `export *` and `export type { A }` print as before. The `flow` parser still rejects `export v from 'mod'` as a syntax error, so that form needs the `babylon` parser.

I added tests in `tests/export_extension/` (with and without bracket spacing) and a default-plus-namespace case in `tests/import/`.
~~~

Session completed.
