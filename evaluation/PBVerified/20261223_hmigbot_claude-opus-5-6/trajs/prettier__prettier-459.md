# prettier__prettier-459

Local evaluation result: unresolved.

Submitted patch SHA-256: `a3085a4ed467b808ae5cebe41dcbc076f7793196c8e1655bd561413862f58d8f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json; grep -n -i "decorator" -r src | head -50; ls tests | grep -i decor; ls tests/decorators*; cat tests/decorators*/*; git log --oneline -Sdecorators -- src tests | head -20
~~~

#### 2. bash

~~~
cd /testbed; cat tests_config/run_spec.js; grep -rln "^ *@[a-z]" tests --include=*.js --include=*.ts --include=*.snap | head -30; grep -n "hasNewline\|function " src/util.js
~~~

**Result 1**

~~~
exit code 0, 0.8s
6e68f74 Support printing import("a") (#458)
f8f0b34 Update lockfile
69b5d09 Update package.json, use ast-types 0.9.4 (#453)
3375cfe Move tests around (#454)
f6708a5 Fix integer CLI arguments (#452)
 M package.json
{
  "name": "prettier",
  "version": "0.11.0",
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
    "ast-types": "0.9.4",
    "babel-code-frame": "6.22.0",
    "babylon": "6.15.0",
    "esutils": "2.0.2",
    "flow-parser": "0.38.0",
    "get-stdin": "5.0.1",
    "glob": "7.1.1",
    "minimist": "1.2.0"
  },
  "devDependencies": {
    "jest": "18.0.0",
    "jest-validate": "18.2.0",
    "rollup": "0.41.1",
    "rollup-plugin-commonjs": "7.0.0",
    "rollup-plugin-json": "2.1.0",
    "rollup-plugin-node-builtins": "2.0.0",
    "rollup-plugin-node-globals": "1.1.0",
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
src/util.js:21:  if (node.decorators) {
src/util.js:22:    // Expand the loc of the node responsible for printing the decorators
src/util.js:23:    // (here, the decorated node) so that it includes node.decorators.
src/util.js:24:    node.decorators.forEach(function(decorator) {
src/util.js:25:      expandLoc(node, decorator);
src/util.js:28:    // Expand the loc of the node responsible for printing the decorators
src/util.js:29:    // (here, the export declaration) so that it includes node.decorators.
src/util.js:30:    var decorators = node.declaration.decorators;
src/util.js:31:    if (decorators) {
src/util.js:32:      decorators.forEach(function(decorator) {
src/util.js:33:        expandLoc(node, decorator);
src/printer.js:48:    node.decorators &&
src/printer.js:49:      node.decorators.length > 0 &&
src/printer.js:51:      // responsible for printing node.decorators.
src/printer.js:55:      function(decoratorPath) {
src/printer.js:56:        parts.push(printPath(decoratorPath), line);
src/printer.js:58:      "decorators"
src/printer.js:63:      node.declaration.decorators
src/printer.js:65:    // Export declarations are responsible for printing any decorators
src/printer.js:68:      function(decoratorPath) {
src/printer.js:69:        parts.push(printPath(decoratorPath), line);
src/printer.js:72:      "decorators"
src/printer.js:75:    // Nodes with decorators can't have parentheses, so we can avoid
src/printer.js:650:    case "Decorator":
src/parser.js:45:      "decorators",
/usr/bin/ls: cannot access 'tests/decorators*': No such file or directory
/usr/bin/cat: 'tests/decorators*/*': No such file or directory
aef3e38 Extract parser.js (#338)
5c53a2d Use babylon directly and convert recast's comment algorith to use our own API
bcd44b4 Keep blank lines from original source
835befe Always output comment newlines, fix edge case with function param output
9acd34d update snapshots
cf45afb Add testing
9b4535e Merge in forked recast printer that uses Wadler's algorithm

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
tests/flow/any/__snapshots__/jsfmt.spec.js.snap
tests/flow/any/flowfixme.js
tests/flow/any/flowissue.js
tests/flow/incremental/__snapshots__/jsfmt.spec.js.snap
tests/flow/incremental/b.js
tests/flow/window/__snapshots__/jsfmt.spec.js.snap
tests/flow/window/window1.js
tests/flow/parse/__snapshots__/jsfmt.spec.js.snap
tests/flow/parse/no_parse_error.js
6:function comparePos(pos1, pos2) {
10:function expandLoc(parentNode, childNode) {
20:function fixFaultyLocations(node, text) {
57:function isExportDeclaration(node) {
71:function getParentExportDeclaration(path) {
80:function getLast(arr) {
87:function skipNewLineForward(text, index) {
104:function findNewline(text, index, backwards) {
122:function newlineExistsBefore(text, index) {
126:function newlineExistsAfter(text, index) {
130:function skipSpaces(text, index, backwards) {
146:function locStart(node) {
153:function locEnd(node) {
160:function setLocStart(node, index) {
168:function setLocEnd(node, index) {
177:function htmlEscapeInsideDoubleQuote(str) {
187:function htmlEscapeInsideAngleBracket(str) {
214:function getPrecedence(op) {

~~~

#### 3. bash

~~~
cd /testbed; git diff; cat src/parser.js; sed -n 1,215p src/util.js; sed -n 1,130p src/printer.js; sed -n 640,665p src/printer.js; grep -n 'case "Class\|MethodDefinition\|case "ClassMethod\|genericPrintNoParens\|printClass\|util\.newline' src/printer.js; ls tests; cat index.js; cat README.md | grep -n -i -B3 -A3 'decorator'; grep -rl "Decorator" tests
~~~

**Result 3**

~~~
exit code 0, 0.5s
diff --git a/package.json b/package.json
index 67da1b0..c85168a 100644
--- a/package.json
+++ b/package.json
@@ -41,7 +41,8 @@
     "format": "./bin/prettier.js --write",
     "format:single": "npm run format -- src/printer.js",
     "format:all": "npm run format -- index.js src/*.js bin/*.js",
-    "build:docs": "rollup -c docs/rollup.config.js"
+    "build:docs": "rollup -c docs/rollup.config.js",
+    "lint": "echo noop"
   },
   "jest": {
     "setupFiles": [
"use strict";
function parseWithFlow(text) {
  // Inline the require to avoid loading all the JS if we don't use it
  const flowParser = require("flow-parser");

  const ast = flowParser.parse(text, {
    esproposal_class_instance_fields: true,
    esproposal_class_static_fields: true,
    esproposal_export_star_as: true
  });

  if (ast.errors.length > 0) {
    // Construct an error similar to the ones thrown by Babylon.
    const loc = {
      line: ast.errors[0].loc.start.line,
      column: ast.errors[0].loc.start.column
    };
    const msg = ast.errors[0].message +
      " (" +
      loc.line +
      ":" +
      loc.column +
      ")";
    const error = new SyntaxError(msg);
    error.loc = loc;
    throw error;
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
"use strict";
var assert = require("assert");
var types = require("ast-types");
var n = types.namedTypes;

function comparePos(pos1, pos2) {
  return pos1.line - pos2.line || pos1.column - pos2.column;
}

function expandLoc(parentNode, childNode) {
  if (locStart(childNode) - locStart(parentNode) < 0) {
    setLocStart(parentNode, locStart(childNode));
  }

  if (locEnd(parentNode) - locEnd(childNode) < 0) {
    setLocEnd(parentNode, locEnd(childNode));
  }
}

function fixFaultyLocations(node, text) {
  if (node.decorators) {
    // Expand the loc of the node responsible for printing the decorators
    // (here, the decorated node) so that it includes node.decorators.
    node.decorators.forEach(function(decorator) {
      expandLoc(node, decorator);
    });
  } else if (node.declaration && isExportDeclaration(node)) {
    // Expand the loc of the node responsible for printing the decorators
    // (here, the export declaration) so that it includes node.decorators.
    var decorators = node.declaration.decorators;
    if (decorators) {
      decorators.forEach(function(decorator) {
        expandLoc(node, decorator);
      });
    }
  } else if (
    n.MethodDefinition && n.MethodDefinition.check(node) ||
      n.Property.check(node) && (node.method || node.shorthand)
  ) {
    if (n.FunctionExpression.check(node.value)) {
      // FunctionExpression method values should be anonymous,
      // because their .id fields are ignored anyway.
      node.value.id = null;
    }
  } else if (node.type === "ObjectTypeProperty") {
    var end = skipSpaces(text, locEnd(node), true);
    if (end !== false && text.charAt(end) === ",") {
      // Some parsers accidentally include trailing commas in the
      // end information for ObjectTypeProperty nodes.
      if ((end = skipSpaces(text, end - 1, true)) !== false) {
        setLocEnd(node, end);
      }
    }
  }
}

function isExportDeclaration(node) {
  if (node) switch (node.type) {
      case "ExportDeclaration":
      case "ExportDefaultDeclaration":
      case "ExportDefaultSpecifier":
      case "DeclareExportDeclaration":
      case "ExportNamedDeclaration":
      case "ExportAllDeclaration":
        return true;
    }

  return false;
}

function getParentExportDeclaration(path) {
  var parentNode = path.getParentNode();
  if (path.getName() === "declaration" && isExportDeclaration(parentNode)) {
    return parentNode;
  }

  return null;
}

function getLast(arr) {
  if (arr.length > 0) {
    return arr[arr.length - 1];
  }
  return null;
}

function skipNewLineForward(text, index) {
  // What the "end" location points to is not consistent in parsers.
  // For some statement/expressions, it's the character immediately
  // afterward. For others, it's the last character in it. We need to
  // scan until we hit a newline in order to skip it.
  while (index < text.length) {
    if (text.charAt(index) === "\n") {
      return index + 1;
    }
    if (text.charAt(index) === "\r" && text.charAt(index + 1) === "\n") {
      return index + 2;
    }
    index++;
  }
  return index;
}

function findNewline(text, index, backwards) {
  const length = text.length;
  let cursor = backwards ? index - 1 : skipNewLineForward(text, index);
  // Look forward and see if there is a newline after/before this code
  // by scanning up/back to the next non-indentation character.
  while (cursor > 0 && cursor < length) {
    const c = text.charAt(cursor);
    // Skip any indentation characters
    if (c !== " " && c !== "\t") {
      // Check if the next non-indentation character is a newline or
      // not.
      return c === "\n" || c === "\r";
    }
    backwards ? cursor-- : cursor++;
  }
  return false;
}

function newlineExistsBefore(text, index) {
  return findNewline(text, index, true);
}

function newlineExistsAfter(text, index) {
  return findNewline(text, index);
}

function skipSpaces(text, index, backwards) {
  const length = text.length;
  let cursor = backwards ? index - 1 : index;
  // Look forward and see if there is a newline after/before this code
  // by scanning up/back to the next non-indentation character.
  while (cursor > 0 && cursor < length) {
    const c
...[59 characters omitted]...
  if (!c.match(/\S/)) {
      return cursor;
    }
    backwards ? cursor-- : cursor++;
  }
  return false;
}

function locStart(node) {
  if (node.range) {
    return node.range[0];
  }
  return node.start;
}

function locEnd(node) {
  if (node.range) {
    return node.range[1];
  }
  return node.end;
}

function setLocStart(node, index) {
  if (node.range) {
    node.range[0] = index;
  } else {
    node.start = index;
  }
}

function setLocEnd(node, index) {
  if (node.range) {
    node.range[1] = index;
  } else {
    node.end = index;
  }
}

// http://stackoverflow.com/a/7124052
function htmlEscapeInsideDoubleQuote(str) {
  return str.replace(/&/g, "&amp;").replace(/"/g, "&quot;");
  // Intentionally disable the following since it is safe inside of a
  // double quote context
  //    .replace(/'/g, '&#39;')
  //    .replace(/</g, '&lt;')
  //    .replace(/>/g, '&gt;');
}

// http://stackoverflow.com/a/7124052
function htmlEscapeInsideAngleBracket(str) {
  return str.replace(/</g, "&lt;").replace(/>/g, "&gt;");
  // Intentionally disable the following since it is safe inside of a
  // angle bracket context
  //    .replace(/&/g, '&amp;')
  //    .replace(/"/g, '&quot;')
  //    .replace(/'/g, '&#39;')
}

var PRECEDENCE = {};
[
  [ "||" ],
  [ "&&" ],
  [ "|" ],
  [ "^" ],
  [ "&" ],
  [ "==", "===", "!=", "!==" ],
  [ "<", ">", "<=", ">=", "in", "instanceof" ],
  [ ">>", "<<", ">>>" ],
  [ "+", "-" ],
  [ "*", "/", "%", "**" ]
].forEach(function(tier, i) {
  tier.forEach(function(op) {
    PRECEDENCE[op] = i;
  });
});

function getPrecedence(op) {
  return PRECEDENCE[op];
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
var indent = docBuilders.indent;
var conditionalGroup = docBuilders.conditionalGroup;
var ifBreak = docBuilders.ifBreak;

var docUtils = require("./doc-utils");
var willBreak = docUtils.willBreak;
var isLineNext = docUtils.isLineNext;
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
      if (n.static) {
        parts.push("static ");
      }

      parts = parts.concat(printObjectMethod(path, options, print));

      return concat(parts);
    case // Babel 6
    "ObjectMethod":
      return printObjectMethod(path, options, print);
    case "Decorator":
      return concat([ "@", path.call(print, "expression") ]);
    case "ArrayExpression":
    case "ArrayPattern":
      if (n.elements.length === 0) {
        parts.push("[]");
      } else {
        const lastElem = util.getLast(n.elements);
        const canHaveTrailingComma = !(lastElem &&
          lastElem.type === "RestElement");

        // JavaScript allows you to have empty elements in an array which
        // changes its length based on the number of commas. The algorithm
        // is that if the last argument is null, we need to force insert
        // a comma to ensure JavaScript recognizes it.
        //   [,].length === 1
41:  var linesWithoutParens = genericPrintNoParens(path, options, printPath);
93:function genericPrintNoParens(path, options, print) {
297:    case "MethodDefinition":
1144:    case "ClassBody":
1166:    case "ClassPropertyDefinition":
1169:      if (!namedTypes.MethodDefinition.check(n.definition)) parts.push(";");
1172:    case "ClassProperty":
1197:    case "ClassDeclaration":
1198:    case "ClassExpression":
1199:      return concat(printClass(path, print));
1288:      return printFlowDeclaration(path, printClass(path, print));
1389:    case "ClassImplements":
1553:    case "ClassHeritage":
1622:      util.newlineExistsAfter(text, util.locEnd(stmt)) &&
1957:function printClass(path, print) {
array_spread
arrays
arrows
async
binary-expressions
bracketSpacing
class_extends
classes
comments
computed_props
directives
dynamic_import
empty_statement
es6modules
export
export_default
export_extension
exports
flow
for
function
import
interface
jsx
jsx-multiline-assign
jsx-significant-space
jsx-split-attrs
jsx-stateless-arrow-fn
jsx_escape
label
last_argument_expansion
line
literal
method-chain
new_expression
object-prop-break-in
objects
optional-type-name
quotes
rest
shebang
strings
switch
tabWith
template
trailing_comma
trailing_whitespace
unary
unary_expression
unicode
union_intersection
update_expression
while
yield
"use strict";
const codeFrame = require("babel-code-frame");
const comments = require("./src/comments");
const version = require("./package.json").version;
const printAstToDoc = require("./src/printer").printAstToDoc;
const printDocToString = require("./src/doc-printer").printDocToString;
const normalizeOptions = require("./src/options").normalize;
const parser = require("./src/parser");
const printDocToDebug = require("./src/doc-debug").printDocToDebug;

function parse(text, opts) {
  const parseFunction = opts.parser === "flow"
    ? parser.parseWithFlow
    : parser.parseWithBabylon;

  try {
    return parseFunction(text);
  } catch (error) {
    const loc = error.loc;

    if (loc) {
      error.codeFrame = codeFrame(text, loc.line, loc.column + 1, {
        highlightCode: true
      });
      error.message += "\n" + error.codeFrame;
    }

    throw error;
  }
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
    formatAST: function(ast, opts) {
      opts = normalizeOptions(opts);
      const doc = printAstToDoc(ast, opts);
      const str = printDocToString(doc, opts.printWidth);
      return str;
    },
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
tests/flow/type-printer/types.js
tests/flow/type-printer/__snapshots__/jsfmt.spec.js.snap

~~~

#### 4. bash

~~~
cd /testbed; cat > /tmp/a.js <<'E'
import {observable} from "mobx";

class OrderLine {
    @observable price:number = 0;
    @observable amount:number = 1;

    constructor(price) {
        this.price = price;
    }

    @computed get total() {
        return this.price * this.amount;
    }
    @action.bound setPrice(price) { this.price = price; }
    @computed
    get total2() { return 1; }
    @a @b() c = 1;
    @a
    @b() d = 1;
    @a @b
    e = 1;
    @action static foo = () => {};
    @observable
    // hi
    x = 1;
    @observable /* c */ y = 1;
}
@Foo class A {}
@Foo
class B {}
@Foo export class C {}
@Foo() @Bar()
export default class D {}
const o = { @a b: 1, @c d() {}, @e
 f: 1 };
const q = @deco class Baz {};
const q2 = (@deco class { foo() {} });
class Z { m(@inject x, @inject() y) {} }
E
for p in babylon flow; do echo "== $p"; ./bin/prettier.js --parser $p /tmp/a.js; done; npx jest 2>&1 | tail -15
~~~

**Result 4**

~~~
exit code 0, 20.7s
== babylon
import { observable } from "mobx";

class OrderLine {
  @observable
  price: number = 0;
  @observable
  amount: number = 1;

  constructor(price) {
    this.price = price;
  }

  @computed
  get total() {
    return this.price * this.amount;
  }
  @action.bound
  setPrice(price) {
    this.price = price;
  }
  @computed
  get total2() {
    return 1;
  }
  @a
  @b()
  c = 1;
  @a
  @b()
  d = 1;
  @a
  @b
  e = 1;
  @action
  static foo = () => {};
  @observable
  // hi
  x = 1;
  @observable
  /* c */
  y = 1;
}
@Foo
class A {}
@Foo
class B {}
@Foo
export class C {}
@Foo()
@Bar()
export default class D {}
const o = {
  @a b: 1,
  @c
  d() {
  },
  @e f: 1
};
const q = @deco class Baz {};
const q2 = @deco
class {
  foo() {
  }
};
class Z {
  m(@inject x, @inject() y) {
  }
}
== flow
/tmp/a.js: SyntaxError: Unexpected token @ (4:4)
  2 |
  3 | class OrderLine {
> 4 |     @observable price:number = 0;
    |     ^
  5 |     @observable amount:number = 1;
  6 |
  7 |     constructor(price) {
 PASS  tests/flow/symlink/jsfmt.spec.js
 PASS  tests/flow/switch/jsfmt.spec.js
 PASS  tests/line/jsfmt.spec.js
 PASS  tests/while/jsfmt.spec.js
 PASS  tests/jsx/jsfmt.spec.js
 PASS  tests/jsx-stateless-arrow-fn/jsfmt.spec.js
 PASS  tests/switch/jsfmt.spec.js
 PASS  tests/flow/disjoint-union-perf/jsfmt.spec.js
 PASS  tests/flow/union-intersection/jsfmt.spec.js

Test Suites: 418 passed, 418 total
Tests:       1147 passed, 1147 total
Snapshots:   1147 passed, 1147 total
Time:        15.6s
Ran all test suites.

~~~

#### 5. bash

~~~
cd /testbed; sed -n 1,260p src/doc-printer.js; cat src/doc-utils.js; sed -n 1140,1200p src/printer.js; grep -n -i "original styl\|consistent style\|preserv\|removes all" README.md CHANGELOG.md; head -40 CHANGELOG.md; cat tests/classes/jsfmt.spec.js tests/async/jsfmt.spec.js; grep -rn babylon tests --include=jsfmt.spec.js; ls tests/classes tests/dynamic_import; cat tests/dynamic_import/jsfmt.spec.js; git show --stat HEAD | cat
~~~

**Result 5**

~~~
exit code 0, 0.4s
"use strict";
const MODE_BREAK = 1;
const MODE_FLAT = 2;

function fits(next, restCommands, width) {
  let restIdx = restCommands.length;
  const cmds = [ next ];
  while (width >= 0) {
    if (cmds.length === 0) {
      if (restIdx === 0) {
        return true;
      } else {
        cmds.push(restCommands[restIdx - 1]);

        restIdx--;

        continue;
      }
    }

    const x = cmds.pop();
    const ind = x[0];
    const mode = x[1];
    const doc = x[2];

    if (typeof doc === "string") {
      width -= doc.length;
    } else {
      switch (doc.type) {
        case "concat":
          for (var i = doc.parts.length - 1; i >= 0; i--) {
            cmds.push([ ind, mode, doc.parts[i] ]);
          }

          break;
        case "indent":
          cmds.push([ ind + doc.n, mode, doc.contents ]);

          break;
        case "group":
          cmds.push([ ind, doc.break ? MODE_BREAK : mode, doc.contents ]);

          break;
        case "if-break":
          if (mode === MODE_BREAK) {
            if (doc.breakContents) {
              cmds.push([ ind, mode, doc.breakContents ]);
            }
          }
          if (mode === MODE_FLAT) {
            if (doc.flatContents) {
              cmds.push([ ind, mode, doc.flatContents ]);
            }
          }

          break;
        case "line":
          switch (mode) {
            // fallthrough
            case MODE_FLAT:
              if (!doc.hard) {
                if (!doc.soft) {
                  width -= 1;
                }

                break;
              }

            case MODE_BREAK:
              return true;
          }
          break;
      }
    }
  }
  return false;
}

function printDocToString(doc, w) {
  let pos = 0;
  // cmds is basically a stack. We've turned a recursive call into a
  // while loop which is much faster. The while loop below adds new
  // cmds to the array instead of recursively calling `print`.
  let cmds = [ [ 0, MODE_BREAK, doc ] ];
  let out = [];
  let shouldRemeasure = false;
  while (cmds.length !== 0) {
    const x = cmds.pop();
    const ind = x[0];
    const mode = x[1];
    const doc = x[2];

    if (typeof doc === "string") {
      out.push(doc);

      pos += doc.length;
    } else {
      switch (doc.type) {
        case "concat":
          for (var i = doc.parts.length - 1; i >= 0; i--) {
            cmds.push([ ind, mode, doc.parts[i] ]);
          }

          break;
        case "indent":
          cmds.push([ ind + doc.n, mode, doc.contents ]);

          break;
        case "group":
          switch (mode) {
            // fallthrough
            case MODE_FLAT:
              if (!shouldRemeasure) {
                cmds.push([
                  ind,
                  doc.break ? MODE_BREAK : MODE_FLAT,
                  doc.contents
                ]);

                break;
              }

            case MODE_BREAK:
              shouldRemeasure = false;

              const next = [ ind, MODE_FLAT, doc.contents ];
              let rem = w - pos;

              if (!doc.break && fits(next, cmds, rem)) {
                cmds.push(next);
              } else {
                // Expanded states are a rare case where a document
                // can manually provide multiple representations of
                // itself. It provides an array of documents
                // going from the least expanded (most flattened)
                // representation first to the most expanded. If a
                // group has these, we need to manually go through
                // these states and find the first one that fits.
                if (doc.expandedStates) {
                  const mostExpanded = doc.expandedStates[doc.expandedStates.length -
                    1];

                  if (doc.break) {
                    cmds.push([ ind, MODE_BREAK, mostExpanded ]);

                    break;
                  } else {
                    for (var i = 1; i < doc.expandedStates.length + 1; i++) {
                      if (i >= doc.expandedStates.length) {
                        cmds.push([ ind, MODE_BREAK, mostExpanded ]);

                        break;
                      } else {
                        const state = doc.expandedStates[i];
                        const cmd = [ ind, MODE_FLAT, state ];

                        if (fits(cmd, cmds, rem)) {
                          cmds.push(cmd);

                          break;
                        }
                      }
                    }
                  }
                } else {
                  cmds.push([ ind, MODE_BREAK, doc.contents ]);
                }
              }

              break;
          }
          break;
        case "if-break":
          if (mode === MODE_BREAK) {
            if (doc.breakContents) {
              cmds.push([ ind, mode, doc.breakContents ]);
            }
          }
          if (mode === MODE_FLAT) {
            if (doc.flatContents) {
              cmds.push([ ind, mode, doc.flatContents ]);
            }
          }

          break;
        case "line":
          switch (mode) {
            // fallthrough
            case MODE_FLAT:
              if (!doc.hard) {
                if (!doc.soft) {
                  out.push(" ");

                  pos += 1;
                }

                break;
              } else {
                // This line was forced into the output even if we
                // were in flattened mode, so we need to tell the next
                // group that no matter what, it needs to remeasure
                // because the previous measurement didn't accurately
                // capture the entire expression (this is necessary
                // for nested groups)
                shouldRemeasure = true;
              }

            case MODE_BREAK:
              if (doc.literal) {
                out.push("\n");

                pos = 0;
              } else {
                if (out.length > 0) {
                  // Trim whitespace at the end of line
                  out[out.length - 1] = out[out.length - 1].replace(
                    /[^\S\n]*$/,
                    ""
                  );
                }

                out.push("\n" + " ".repeat(ind));

                pos = ind;
              }

              break;
          }
          break;
        default:
      }
    }
  }
  return out.join("");
}

module.exports = { printDocToString };
"use strict";

function traverseDoc(doc, onEnter, onExit) {
  var hasStopped = false;
  function traverseDocRec(doc) {
    if (onEnter) {
      hasStopped = hasStopped || onEnter(doc) === false;
    }
    if (hasStopped) {
      return;
    }

    if (doc.type === "concat") {
      for (var i = 0; i < doc.parts.length; i++) {
        traverseDocRec(doc.parts[i]);
      }
    } else if (doc.type === "if-break") {
      if (doc.breakContents) {
        traverseDocRec(doc.breakContents);
      }
      if (doc.flatContents) {
        traverseDocRec(doc.flatContents);
      }
    } else if (doc.contents) {
      traverseDocRec(doc.contents);
    }

    if (onExit) {
      onExit(doc);
    }
  }

  traverseDocRec(doc);
}

function findInDoc(doc, fn, defaultValue) {
  var result = defaultValue;
  traverseDoc(doc, function(doc) {
    var maybeResult = fn(doc);
    if (maybeResult !== undefined) {
      result = maybeResult;
      return false;
    }
  });
  return result;
}


function isEmpty(n) {
  return typeof n === "string" && n.length === 0;
}

function getFirstString(doc) {
  return findInDoc(doc, doc => {
    if (typeof doc === "string" && doc.trim().length !== 0) {
      return doc;
    }
  }, null);
}

function isLineNext(doc) {
  return findInDoc(doc, doc => {
    if (typeof doc === "string") {
      return false;
    }
    if (doc.type === "line") {
      return true;
    }
  }, false);
}

function willBreak(doc) {
  return findInDoc(doc, doc => {
    if (doc.type === "group" && doc.break) {
      return true;
    }
    if (doc.type === "line" && doc.hard) {
      return true;
    }
  }, false);
}

function breakParentGroup(groupStack) {
  if(groupStack.length > 0) {
    const parentGroup = groupStack[groupStack.length - 1];
    // Breaks are not propagated through conditional groups because
    // the user is expected to manually handle what breaks.
    if(!parentGroup.expandedStates) {
      parentGroup.break = true;
    }
  }
  return null;
}

function propagateBreaks(doc) {
  const groupStack = [];
  traverseDoc(
    doc,
    doc => {
      if (doc.type === "break-parent") {
        breakParentGroup(groupStack);
      }
      if (doc.type === "group") {
        groupStack.push(doc);
      }
    },
    doc => {
      if (doc.type === "group") {
        const group = groupStack.pop();
        if (group.break) {
          breakParentGroup(groupStack);
        }
      }
    }
  );
}

module.exports = {
  isEmpty,
  getFirstString,
  willBreak,
  isLineNext,
  traverseDoc,
  propagateBreaks
};
        path.call(print, "annotation"),
        " ",
        path.call(print, "identifier")
      ]);
    case "ClassBody":
      if (n.body.length === 0) {
        return "{}";
      }

      return concat([
        "{",
        indent(
          options.tabWidth,
          concat([
            hardline,
            path.call(
              function(bodyPath) {
                return printStatementSequence(bodyPath, options, print);
              },
              "body"
            )
          ])
        ),
        hardline,
        "}"
      ]);
    case "ClassPropertyDefinition":
      parts.push("static ", path.call(print, "definition"));

      if (!namedTypes.MethodDefinition.check(n.definition)) parts.push(";");

      return concat(parts);
    case "ClassProperty":
      if (n.static) parts.push("static ");

      var key;

      if (n.computed) {
        key = concat([ "[", path.call(print, "key"), "]" ]);
      } else {
        key = printPropertyKey(path, options, print);
        if (n.variance === "plus") {
          key = concat([ "+", key ]);
        } else if (n.variance === "minus") {
          key = concat([ "-", key ]);
        }
      }

      parts.push(key);

      if (n.typeAnnotation) parts.push(path.call(print, "typeAnnotation"));

      if (n.value) parts.push(" = ", path.call(print, "value"));

      parts.push(";");

      return concat(parts);
    case "ClassDeclaration":
    case "ClassExpression":
      return concat(printClass(path, print));
    case "TemplateElement":
README.md:10:all original styling and ensures that all outputted JavaScript
README.md:11:conforms to a consistent style. (See this [blog post](http://jlongster.com/A-Prettier-Formatter))
CHANGELOG.md:106:* [JSX] Split elements on newlines and preserve whitespace (w/@yamafaktory) (#234)
CHANGELOG.md:138:* Preserve the way numbers were written (#257)
# 0.11.0

[link](https://github.com/jlongster/prettier/compare/0.0.10...0.11.0)

Now using minor versions instead of patch versions for the releases.

 * Swap quotes (#355)
 * Drop jsesc (#357)
 * Use a Symbol instead of the private dep (#359)
 * Add parens for default export FunctionExpressions (#345)
 * Fix export extension output (#361)
 * Exit with an error if an unknown CLI option is passed (#365)
 * Warn if using deprecated CLI options (#364)
 * s/jscodefmt/prettier/ (#370)
 * Fix CLI options (#369)
 * Fix some parens cases for UpdateExpressions (#381)
 * Output strings with the minimum amount of escaped quotes (#390)
 * Ignore EmptyStatement inside of switch case (#391)
 * Support multiple standalones in import (#389)
 * Fix missing semi-colon in for loop and var body (#388)
 * Fix empty labels (#383)
 * Fix forced trailing comma (#382)
 * Empty switch should not have an empty line (#384)
 * add formatAST() for formatting ASTs directly (#393)
 * Fix class extends parenthesis (#396)
 * Fix class inside of binary expression missing parenthesis (#397)
 * Fix parenthesis in object as left-hand-side of template (#398)
 * Remove unneeded parens for FunctionExpression inside LogicalExpression (#399)
 * Remove trailing comma for array destructuring with rest (#400)
 * Fix +++x (#401)
 * Also do the class extend parenthesis for class expressions (#403)
 * Fix various parenthesis issues on the left side of template (#404)
 * Fix in inside of the first group of a for (#406)
 * Add parenthesis for arrow function inside of ternary (#408)
 * Add parenthesis around class expression when left side of call expression (#409)
 * Ensure computed method names don't lose quotes (#419)
 * Add parenthesis for yield inside of a conditional (#418)
 * Add parenthesis around assignment for arrow function body (#422)
 * Add parenthesis around export default assignments (#423)
 * Add parenthesis for class expression on left of member expression (#421)
run_spec(__dirname);
run_spec(__dirname);
tests/yield/jsfmt.spec.js:1:run_spec(__dirname, {parser: 'babylon'});
tests/dynamic_import/jsfmt.spec.js:1:run_spec(__dirname, {parser: 'babylon'});
tests/export_extension/jsfmt.spec.js:1:run_spec(__dirname, {parser: 'babylon'});
tests/comments/jsfmt.spec.js:2:run_spec(__dirname, {parser: 'babylon'});
tests/jsx_escape/jsfmt.spec.js:2:run_spec(__dirname, {parser: 'babylon'});
tests/classes:
__snapshots__
binary.js
call.js
jsfmt.spec.js
member.js
ternary.js

tests/dynamic_import:
__snapshots__
jsfmt.spec.js
test.js
run_spec(__dirname, {parser: 'babylon'});
commit 6e68f7495fba705c4d1e58e63efb5a41dea2df7d
Author: [author removed]
Date:   Wed Jan 25 10:33:48 2017 -0500

    Support printing import("a") (#458)

 src/printer.js                                        | 4 ++++
 tests/dynamic_import/__snapshots__/jsfmt.spec.js.snap | 8 ++++++++
 tests/dynamic_import/jsfmt.spec.js                    | 1 +
 tests/dynamic_import/test.js                          | 2 ++
 4 files changed, 15 insertions(+)

~~~

**Solver note**

~~~
The README says prettier removes all original styling, so layout should depend only on the code; I'm writing the expected snapshot by hand before touching the printer.


~~~

#### 6. bash

~~~
cd /testbed; cat -A tests/dynamic_import/__snapshots__/jsfmt.spec.js.snap; cat src/doc-builders.js | head -60; grep -n -A25 "function printObjectMethod" src/printer.js
~~~

**Result 6**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 0.3s
exports[`test test.js 1`] = `$
"import(\"module.js\");$
import(\"module.js\").then((a) => a);$
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~$
import(\"module.js\");$
import(\"module.js\").then(a => a);$
"$
`;$
"use strict";
const utils = require("./doc-utils");
const willBreak = utils.willBreak;

function assertDoc(val) {
  if (!(typeof val === "string" || val != null && typeof val.type === "string")) {
    throw new Error("Value " + JSON.stringify(val) + " is not a valid document");
  }
}

function concat(parts) {
  parts.forEach(assertDoc);

  return { type: "concat", parts };
}

function indent(n, contents) {
  assertDoc(contents);

  return { type: "indent", contents, n };
}

function group(contents, opts) {
  opts = opts || {};

  assertDoc(contents);

  return {
    type: "group",
    contents: contents,
    break: !!opts.shouldBreak,
    expandedStates: opts.expandedStates
  };
}

function conditionalGroup(states, opts) {
  return group(
    states[0],
    Object.assign(opts || {}, { expandedStates: states })
  );
}

function ifBreak(breakContents, flatContents) {
  if (breakContents) {
    assertDoc(breakContents);
  }
  if (flatContents) {
    assertDoc(flatContents);
  }

  return { type: "if-break", breakContents, flatContents };
}

const breakParent =  { type: "break-parent" };
const line = { type: "line" };
const softline = { type: "line", soft: true };
const hardline = concat([{ type: "line", hard: true }, breakParent ]);
const literalline = concat([{ type: "line", hard: true, literal: true }, breakParent ]);

function join(sep, arr) {
1816:function printObjectMethod(path, options, print) {
1817-  var objMethod = path.getValue();
1818-  var parts = [];
1819-
1820-  if (objMethod.async) parts.push("async ");
1821-
1822-  if (objMethod.generator) parts.push("*");
1823-
1824-  if (
1825-    objMethod.method || objMethod.kind === "get" || objMethod.kind === "set"
1826-  ) {
1827-    return printMethod(path, options, print);
1828-  }
1829-
1830-  var key = printPropertyKey(path, options, print);
1831-
1832-  if (objMethod.computed) {
1833-    parts.push("[", key, "]");
1834-  } else {
1835-    parts.push(key);
1836-  }
1837-
1838-  if (objMethod.typeParameters) {
1839-    parts.push(path.call(print, "typeParameters"));
1840-  }
1841-

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 7. create

~~~
{
 "path": "/testbed/tests/decorators/jsfmt.spec.js",
 "content": "run_spec(__dirname, {parser: 'babylon'});\n"
}
~~~

**Result 7**

~~~
Created /testbed/tests/decorators/jsfmt.spec.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/tests/decorators/mobx.js",
 "content": "import {observable} from \"mobx\";\n\nclass OrderLine {\n    @observable price:number = 0;\n    @observable amount:number = 1;\n\n    constructor(price) {\n        this.price = price;\n    }\n\n    @computed get total() {\n        return this.price * this.amount;\n    }\n\n    @action.bound setPrice(price) {\n        this.price = price;\n    }\n\n    @computed\n    get discount() {\n        return 0;\n    }\n\n    @action(\"reset\") reset() {\n        this.price = 0;\n    }\n\n    @observable static count;\n    @serializable @observable name = \"\";\n}\n"
}
~~~

**Result 8**

~~~
Created /testbed/tests/decorators/mobx.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/tests/decorators/classes.js",
 "content": "@observer class A {}\n\n@observer\nclass B {}\n\n@inject(\"store\") @observer class C {}\n\n@observer export class D {}\n\n@observer export default class E {}\n"
}
~~~

**Result 9**

~~~
Created /testbed/tests/decorators/classes.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/tests/decorators/members.js",
 "content": "const store = {\n  @observable price: 1,\n  @action setPrice(price) {\n    this.price = price;\n  },\n  @computed get total() {\n    return this.price;\n  }\n};\n\nclass Long {\n  @someVeryLongDecoratorName(\"with an argument\") @anotherVeryLongDecoratorName property = 1;\n\n  constructor(@inject firstVeryLongParameterName, @inject() secondVeryLongParameterName) {\n    this.a = 1;\n  }\n}\n"
}
~~~

**Result 10**

~~~
Created /testbed/tests/decorators/members.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
 "path": "/testbed/tests/decorators/__snapshots__/jsfmt.spec.js.snap",
 "content": "exports[`test classes.js 1`] = `\n\"@observer class A {}\n\n@observer\nclass B {}\n\n@inject(\\\"store\\\") @observer class C {}\n\n@observer export class D {}\n\n@observer export default class E {}\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\n@observer\nclass A {}\n\n@observer\nclass B {}\n\n@inject(\\\"store\\\")\n@observer\nclass C {}\n\n@observer\nexport class D {}\n\n@observer\nexport default class E {}\n\"\n`;\n\nexports[`test members.js 1`] = `\n\"const store = {\n  @observable price: 1,\n  @action setPrice(price) {\n    this.price = price;\n  },\n  @computed get total() {\n    return this.price;\n  }\n};\n\nclass Long {\n  @someVeryLongDecoratorName(\\\"with an argument\\\") @anotherVeryLongDecoratorName property = 1;\n\n  constructor(@inject firstVeryLongParameterName, @inject() secondVeryLongParameterName) {\n    this.a = 1;\n  }\n}\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nconst store = {\n  @observable price: 1,\n  @action setPrice(price) {\n    this.price = price;\n  },\n  @computed get total() {\n    return this.price;\n  }\n};\n\nclass Long {\n  @someVeryLongDecoratorName(\\\"with an argument\\\")\n  @anotherVeryLongDecoratorName\n  property = 1;\n\n  constructor(\n    @inject firstVeryLongParameterName,\n    @inject() secondVeryLongParameterName\n  ) {\n    this.a = 1;\n  }\n}\n\"\n`;\n\nexports[`test mobx.js 1`] = `\n\"import {observable} from \\\"mobx\\\";\n\nclass OrderLine {\n    @observable price:number = 0;\n    @observable amount:number = 1;\n\n    constructor(price) {\n        this.price = price;\n    }\n\n    @computed get total() {\n        return this.price * this.amount;\n    }\n\n    @action.bound setPrice(price) {\n        this.price = price;\n    }\n\n    @computed\n    get discount() {\n        return 0;\n    }\n\n    @action(\\\"reset\\\") reset() {\n        this.price = 0;\n    }\n\n    @observable static count;\n    @serializable @observable name = \\\"\\\";\n}\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nimport { observable } from \\\"mobx\\\";\n\nclass OrderLine {\n  @observable price: number = 0;\n  @observable amount: number = 1;\n\n  constructor(price) {\n    this.price = price;\n  }\n\n  @computed get total() {\n    return this.price * this.amount;\n  }\n\n  @action.bound setPrice(price) {\n    this.price = price;\n  }\n\n  @computed get discount() {\n    return 0;\n  }\n\n  @action(\\\"reset\\\") reset() {\n    this.price = 0;\n  }\n\n  @observable static count;\n  @serializable @observable name = \\\"\\\";\n}\n\"\n`;\n"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Result 11**

~~~
Created /testbed/tests/decorators/__snapshots__/jsfmt.spec.js.snap. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed; npx jest --ci tests/decorators 2>&1 | head -150
~~~

**Result 12**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 13.2s
Unrecognized options: ci
 PASS  tests/flow/refinements/jsfmt.spec.js
 PASS  tests/flow/union-intersection/jsfmt.spec.js
 PASS  tests/flow/refi/jsfmt.spec.js
 PASS  tests/flow/es6modules/jsfmt.spec.js
 PASS  tests/flow/union/jsfmt.spec.js
 PASS  tests/flow/disjoint-union-perf/jsfmt.spec.js
 PASS  tests/flow/union_new/jsfmt.spec.js
 PASS  tests/flow/this_type/jsfmt.spec.js
 PASS  tests/flow/destructuring/jsfmt.spec.js
 PASS  tests/flow/dom/jsfmt.spec.js
 PASS  tests/flow/binding/jsfmt.spec.js
 PASS  tests/flow/type-printer/jsfmt.spec.js
 PASS  tests/flow/new_react/jsfmt.spec.js
 PASS  tests/flow/async/jsfmt.spec.js
 PASS  tests/bracketSpacing/jsfmt.spec.js
 PASS  tests/flow/logical/jsfmt.spec.js
 PASS  tests/import/jsfmt.spec.js
 PASS  tests/flow/predicates-abstract/jsfmt.spec.js
 PASS  tests/flow/fetch/jsfmt.spec.js
 PASS  tests/flow/taint/jsfmt.spec.js
 PASS  tests/flow/promises/jsfmt.spec.js
 PASS  tests/trailing_comma/jsfmt.spec.js
 PASS  tests/quotes/jsfmt.spec.js
 PASS  tests/flow/annot/jsfmt.spec.js
 PASS  tests/flow/declare_export/jsfmt.spec.js
 PASS  tests/flow/predicates-declared/jsfmt.spec.js
 PASS  tests/flow/arith/jsfmt.spec.js
 PASS  tests/flow/try/jsfmt.spec.js
 PASS  tests/export/jsfmt.spec.js
 PASS  tests/flow/this/jsfmt.spec.js
 PASS  tests/flow/optional/jsfmt.spec.js
 PASS  tests/tabWith/jsfmt.spec.js
 PASS  tests/flow/poly/jsfmt.spec.js
 PASS  tests/comments/jsfmt.spec.js
 PASS  tests/flow/function/jsfmt.spec.js
 PASS  tests/flow/getters_and_setters_enabled/jsfmt.spec.js
 FAIL  tests/decorators/jsfmt.spec.js
  ● members.js

    expect(value).toMatchSnapshot()

    Received value does not match stored snapshot 1.

    - Snapshot
    + Received

    @@ -16,26 +16,30 @@
       }
     }
     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     const store = {
       @observable price: 1,
    -  @action setPrice(price) {
    +  @action
    +  setPrice(price) {
         this.price = price;
       },
    -  @computed get total() {
    +  @computed
    +  get total() {
         return this.price;
       }
     };

     class Long {
       @someVeryLongDecoratorName("with an argument")
       @anotherVeryLongDecoratorName
       property = 1;

       constructor(
    -    @inject firstVeryLongParameterName,
    -    @inject() secondVeryLongParameterName
    +    @inject
    +    firstVeryLongParameterName,
    +    @inject()
    +    secondVeryLongParameterName
       ) {
         this.a = 1;
       }
     }
     "

      at Object.<anonymous> (tests_config/run_spec.js:30:59)
      at handle (node_modules/worker-farm/lib/child/index.js:41:8)
      at process.<anonymous> (node_modules/worker-farm/lib/child/index.js:47:3)
      at process.emit (node:events:513:28)
      at emit (node:internal/child_process:946:14)
      at processTicksAndRejections (node:internal/process/task_queues:84:21)

  ● mobx.js

    expect(value).toMatchSnapshot()

    Received value does not match stored snapshot 1.

    - Snapshot
    + Received

    @@ -30,32 +30,41 @@
     }
     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     import { observable } from "mobx";

     class OrderLine {
    -  @observable price: number = 0;
    -  @observable amount: number = 1;
    +  @observable
    +  price: number = 0;
    +  @observable
    +  amount: number = 1;

       constructor(price) {
         this.price = price;
       }

    -  @computed get total() {
    +  @computed
    +  get total() {
         return this.price * this.amount;
       }

    -  @action.bound setPrice(price) {
    +  @action.bound
    +  setPrice(price) {
         this.price = price;
       }

    -  @computed get discount() {
    +  @computed
    +  get discount() {
         return 0;
       }

    -  @action("reset") reset() {
    +  @action("reset")
    +  reset() {
         this.price = 0;
       }

    -  @observable static count;
    -  @serializable @observable name = "";
    +  @observable
    +  static count;
    +  @serializable
    +  @observable
    +  name = "";
     }
     "


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Assistant**

~~~
The tests fail only on decorator layout, which is the issue's reason. Next is the fix.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/printer.js",
 "old": "    path.each(\n      function(decoratorPath) {\n        parts.push(printPath(decoratorPath), line);\n      },\n      \"decorators\"\n    );\n  } else if (",
 "new": "    const decorators = [];\n    path.each(\n      function(decoratorPath) {\n        decorators.push(printPath(decoratorPath), line);\n      },\n      \"decorators\"\n    );\n\n    // Decorators of a class go on their own line above it. Anything else\n    // (class members, object members, parameters) keeps its decorators on\n    // the same line as long as they fit.\n    const isClass = node.type === \"ClassDeclaration\" ||\n      node.type === \"ClassExpression\";\n    parts.push(isClass ? concat(decorators) : group(concat(decorators)));\n  } else if ("
}
~~~

**Result 13**

~~~
Edited /testbed/src/printer.js (1 replacement(s)).
~~~

#### 14. bash

~~~
cd /testbed; cat >> /tmp/a.js <<'E'
class Y {
  @Input({
    a: 1, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb: 2, ccccccccccccccccccccccccccccccccccccccc: 3 }) foo;
  // lead
  @action handleDecrease = (event: React.ChangeEvent<HTMLInputElement>) => this.count--;
  @action.bound async setSomethingVeryLong(parameterNumberOne, parameterNumberTwo, three) {}
  @a // trailing
  b = 1;
  @a [computed] = 1;
  @a *gen() {}
  @a "str" = 2;
  @f(() => { return 1; }) z = 1;
}
E
./bin/prettier.js /tmp/a.js | tee /tmp/b.js; ./bin/prettier.js /tmp/b.js | diff /tmp/b.js - && echo idempotent; npx jest 2>&1 | grep -v PASS | tail -60; git status --short
~~~

**Result 14**

~~~
exit code 0, 19.5s
/tmp/a.js: SyntaxError: Unexpected token (48:12)
  46 |   b = 1;
  47 |   @a [computed] = 1;
> 48 |   @a *gen() {}
     |             ^
  49 |   @a "str" = 2;
  50 |   @f(() => { return 1; }) z = 1;
  51 | }
0a1
>

Test Suites: 419 passed, 419 total
Tests:       1150 passed, 1150 total
Snapshots:   1150 passed, 1150 total
Time:        15.456s
Ran all test suites.
 M package.json
 M src/printer.js
?? tests/decorators/

~~~

**Assistant**

~~~
`@a [computed]` and `@a *gen` are ambiguous to this babylon version, which absorbs them into the decorator expression. I'll drop them from the scratch check.
~~~

#### 15. bash

~~~
cd /testbed; sed -i '/@a \[computed\]/d;/@a \*gen/d' /tmp/a.js
./bin/prettier.js /tmp/a.js | tee /tmp/b.js; ./bin/prettier.js /tmp/b.js | diff /tmp/b.js - ; git diff src
~~~

**Result 15**

~~~
exit code 0, 2.0s
import { observable } from "mobx";

class OrderLine {
  @observable price: number = 0;
  @observable amount: number = 1;

  constructor(price) {
    this.price = price;
  }

  @computed get total() {
    return this.price * this.amount;
  }
  @action.bound setPrice(price) {
    this.price = price;
  }
  @computed get total2() {
    return 1;
  }
  @a @b() c = 1;
  @a @b() d = 1;
  @a @b e = 1;
  @action static foo = () => {};
  @observable // hi
  x = 1;
  @observable /* c */
  y = 1;
}
@Foo
class A {}
@Foo
class B {}
@Foo
export class C {}
@Foo()
@Bar()
export default class D {}
const o = {
  @a b: 1,
  @c d() {
  },
  @e f: 1
};
const q = @deco class Baz {};
const q2 = @deco
class {
  foo() {
  }
};
class Z {
  m(@inject x, @inject() y) {
  }
}
class Y {
  @Input({
    a: 1,
    bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb: 2,
    ccccccccccccccccccccccccccccccccccccccc: 3
  })
  foo;
  // lead
  @action handleDecrease = (event: React.ChangeEvent<HTMLInputElement>) =>
    this.count--;
  @action.bound async setSomethingVeryLong(
    parameterNumberOne,
    parameterNumberTwo,
    three
  ) {
  }
  @a // trailing
  b = 1;
  @a str = 2;
  @f(() => {
    return 1;
  }) z = 1;
}
diff --git a/src/printer.js b/src/printer.js
index 28990dd..314b332 100644
--- a/src/printer.js
+++ b/src/printer.js
@@ -51,12 +51,20 @@ function genericPrint(path, options, printPath) {
       // responsible for printing node.decorators.
       !util.getParentExportDeclaration(path)
   ) {
+    const decorators = [];
     path.each(
       function(decoratorPath) {
-        parts.push(printPath(decoratorPath), line);
+        decorators.push(printPath(decoratorPath), line);
       },
       "decorators"
     );
+
+    // Decorators of a class go on their own line above it. Anything else
+    // (class members, object members, parameters) keeps its decorators on
+    // the same line as long as they fit.
+    const isClass = node.type === "ClassDeclaration" ||
+      node.type === "ClassExpression";
+    parts.push(isClass ? concat(decorators) : group(concat(decorators)));
   } else if (
     util.isExportDeclaration(node) &&
       node.declaration &&

~~~

**Assistant**

~~~
Decorators on class members now stay on the same line as what they annotate. The issue's example prints as `@observable price: number = 0;` and `@computed get total() {`. The full test suite passes, including the new decorator tests.

**The rule** (in `genericPrint`, `src/printer.js`):
- **Members and parameters:** decorators on class members, object members and parameters are printed inline when they fit. This includes `@action.bound`, `@action("x")` and several decorators in a row. If they don't fit the print width, or an argument such as `@Input({...})` spans several lines, each decorator goes on its own line.
- **Classes:** decorators on class declarations, including exported ones, still go on their own line above the class, as the issue describes. Class expressions are also unchanged.

**Source layout is ignored:** a member written with `@computed` on the line above is also joined onto one line when it fits. I chose this because the README says prettier removes all original styling. If you would rather keep the author's line breaks, that would be a small change to this rule.

**Tests:** I added `tests/decorators/`, which covers the issue's example, class and exported-class decorators, object members, parameters and decorators too long for one line. I wrote the expected output by hand before the fix; the member and parameter cases failed until the change went in.
~~~

Session completed.
