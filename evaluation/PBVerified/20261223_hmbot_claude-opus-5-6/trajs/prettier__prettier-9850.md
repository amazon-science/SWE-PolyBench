# prettier__prettier-9850

Local evaluation result: resolved.

Submitted patch SHA-256: `3f2d311f1c2340b0dbaed16e6d254f764cc0bb2221cb2c0e4b57a7eaca7504c4`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -n '"scripts"' -A25 package.json; grep -rn -i "directive" src --include=*.js | head -60; ls tests/ignore tests/directives tests | grep -i -E "ignore|direct|js"; grep -rn "prettier-ignore\|hasIgnoreComment\|hasPrettierIgnore" src | head -40
~~~

**Result 1**

~~~
exit code 0, 0.4s
19a8df2f5 Build(deps-dev): Bump @typescript-eslint/types from 4.9.0 to 4.9.1 (#9840)
ec85c8a1f Build(deps): Bump @typescript-eslint/typescript-estree from 4.9.0 to 4.9.1 (#9842)
1c08737d7 Build(deps-dev): Bump js-yaml from 3.14.0 to 3.14.1 in /website (#9843)
 M package.json
135:  "scripts": {
136-    "prepublishOnly": "echo \"Error: must publish from dist/\" && exit 1",
137-    "prepare-release": "yarn && yarn build && yarn test:dist",
138-    "test": "jest",
139-    "test:dev-package": "cross-env INSTALL_PACKAGE=1 jest",
140-    "test:dist": "cross-env NODE_ENV=production jest",
141-    "test:dist-standalone": "cross-env NODE_ENV=production TEST_STANDALONE=1 jest",
142-    "test:integration": "jest tests_integration",
143-    "perf:repeat": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
144-    "perf:repeat-inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
145-    "perf:benchmark": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-benchmark --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
146-    "lint": "echo noop",
147-    "lint:typecheck": "tsc",
148-    "lint:eslint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
149-    "lint:changelog": "node ./scripts/lint-changelog.js",
150-    "lint:prettier": "prettier . \"!test*\" --check",
151-    "lint:dist": "eslint --no-eslintrc --no-ignore --env=es6,browser --parser-options=ecmaVersion:2018 \"dist/!(bin-prettier|index|third-party).js\"",
152-    "lint:spellcheck": "cspell \"**/*\" \".github/**/*\"",
153-    "lint:deps": "node ./scripts/check-deps.js",
154-    "fix": "run-s fix:eslint fix:prettier",
155-    "fix:eslint": "yarn lint:eslint --fix",
156-    "fix:prettier": "yarn lint:prettier --write",
157-    "build": "node --max-old-space-size=3072 ./scripts/build/build.js",
158-    "build-docs": "node ./scripts/build-docs.js"
159-  }
160-}
src/main/range-util.js:93:    type === "Directive" ||
src/main/range-util.js:118:  "DirectiveDefinition",
src/common/util.js:388:function printString(raw, options, isDirectiveLiteral) {
src/common/util.js:394:  // the quotes on a DirectiveLiteral.
src/common/util.js:395:  const canChangeDirectiveQuotes =
src/common/util.js:406:  // Directives are exact code unit sequences, which means that you can't
src/common/util.js:409:  // and https://tc39.github.io/ecma262/#directive-prologue
src/common/util.js:410:  if (isDirectiveLiteral) {
src/common/util.js:411:    if (canChangeDirectiveQuotes) {
src/language-css/utils.js:259:function isSCSSControlDirectiveNode(node) {
src/language-css/utils.js:481:  isSCSSControlDirectiveNode,
src/language-css/printer-postcss.js:43:  isSCSSControlDirectiveNode,
src/language-css/printer-postcss.js:279:                isSCSSControlDirectiveNode(node)
src/language-css/printer-postcss.js:291:              isSCSSControlDirectiveNode(node)
src/language-css/printer-postcss.js:535:      const isControlDirective =
src/language-css/printer-postcss.js:536:        atRuleAncestorNode && isSCSSControlDirectiveNode(atRuleAncestorNode);
src/language-css/printer-postcss.js:740:        // Handle keywords in SCSS control directive
src/language-css/printer-postcss.js:742:          isControlDirective &&
src/language-css/printer-postcss.js:814:      if (isControlDirective) {
src/language-css/parser-postcss.js:285:const DEFAULT_SCSS_DIRECTIVE = /(\s*?)(!default).*$/;
src/language-css/parser-postcss.js:286:const GLOBAL_SCSS_DIRECTIVE = /(\s*?)(!global).*$/;
src/language-css/parser-postcss.js:385:      const defaultSCSSDirectiveIndex = value.match(DEFAULT_SCSS_DIRECTIVE);
src/language-css/parser-postcss.js:387:      if (defaultSCSSDirectiveIndex) {
src/language-css/parser-postcss.js:388:        value = value.slice(0, defaultSCSSDirectiveIndex.index);
src/language-css/parser-postcss.js:391:        if (defaultSCSSDirectiveIndex[0].trim() !== "!default") {
src/language-css/parser-postcss.js:392:          node.raws.scssDefault = defaultSCSSDirectiveIndex[0];
src/language-css/parser-postcss.js:396:      const globalSCSSDirectiveIndex = value.match(GLOBAL_SCSS_DIRECTIVE);
src/language-css/parser-postcss.js:398:      if (globalSCSSDirectiveIndex) {
src/language-css/parser-postcss.js:399:        value = value.slice(0, globalSCSSDirectiveIndex.index);
src/language-css/parser-postcss.js:402:        if (globalSCSSDirectiveIndex[0].trim() !== "!global") {
src/language-css/parser-postcss.js:403:          node.raws.scssGlobal = globalSCSSDirectiveIndex[0];
src/language-css/parser-postcss.js:554:        // Remove unnecessary spaces before SCSS control, mixin and function directives
src/language-html/utils.js:351:    case "directive":
src/language-html/printer-html.js:1150:     *     *directive="angularDirective"
src/language-html/printer-html.js:1152:    const ngDirectiveBindingPatterns = ["^\\*"];
src/language-html/printer-html.js:1167:      // Unofficial rudimentary support for some of the most used directives of AngularJS 1.x
src/language-html/printer-html.js:1192:    if (isKeyMatched(ngDirectiveBindingPatterns)) {
src/language-html/printer-html.js:1194:        ngTextToDoc(getValue(), { parser: "__ng_directive" })
src/language-graphql/printer-graphql.js:60:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:89:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:140:          printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:226:    case "Directive": {
src/language-graphql/printer-graphql.js:264:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:282:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:333:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:337:    case "DirectiveDefinition": {
src/language-graphql/printer-graphql.js:341:        "directive ",
src/language-graphql/printer-graphql.js:378:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:407:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:419:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:431:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:457:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:500:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:527:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:537:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:554:              printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:581:        printDirectives(path, print, n),
src/language-graphql/printer-graphql.js:599:function printDirectives(path, print, n) {
src/language-graphql/printer-graphql.js:600:  if (n.directives.length === 0) {
src/language-graphql/printer-graphql.js:604:  const printed = join(line, path.map(print, "directives"));
/usr/bin/ls: cannot access 'tests/ignore': No such file or directory
/usr/bin/ls: cannot access 'tests/directives': No such file or directory
js
json
jsx
src/main/ast-to-doc.js:119:  if (printer.hasPrettierIgnore && printer.hasPrettierIgnore(path)) {
src/language-css/printer-postcss.js:988:      prevNode.text.trim() === "prettier-ignore"
src/language-html/utils.js:94:function hasPrettierIgnore(node) {
src/language-html/utils.js:114:  return node.type === "comment" && node.value.trim() === "prettier-ignore";
src/language-html/utils.js:118:  const match = value.trim().match(/^prettier-ignore-attribute(?:\s+([^]+))?$/);
src/language-html/utils.js:598:    (hasPrettierIgnore(node) || shouldPreserveContent(node.parent, options))
src/language-html/utils.js:685:  hasPrettierIgnore,
src/language-html/printer-html.js:35:  hasPrettierIgnore,
src/language-html/printer-html.js:560:    if (hasPrettierIgnore(child)) {
src/language-html/printer-html.js:598:          (hasPrettierIgnore(nextNode) ||
src/language-html/printer-html.js:689:  const hasPrettierIgnoreAttribute =
src/language-html/printer-html.js:698:    return hasPrettierIgnoreAttribute(attribute)
src/language-graphql/printer-graphql.js:673:function hasPrettierIgnore(path) {
src/language-graphql/printer-graphql.js:678:    node.comments.some((comment) => comment.value.trim() === "prettier-ignore")
src/language-graphql/printer-graphql.js:685:  hasPrettierIgnore,
src/language-markdown/printer-markdown.js:789:    /^<!--\s*prettier-ignore(?:-(start|end))?\s*-->$/
src/language-markdown/printer-markdown.js:907:function hasPrettierIgnore(path) {
src/language-markdown/printer-markdown.js:923:  hasPrettierIgnore,
src/language-markdown/constants.evaluate.js:30:const asciiPunctuationCharset = /* prettier-ignore */ regexpUtil.charset(
src/language-handlebars/utils.js:70:    node.value.trim() === "prettier-ignore"
src/language-handlebars/utils.js:74:function hasPrettierIgnore(path) {
src/language-handlebars/utils.js:85:  hasPrettierIgnore,
src/language-handlebars/printer-glimmer.js:11:  hasPrettierIgnore,
src/language-handlebars/printer-glimmer.js:31:  if (hasPrettierIgnore(path)) {
src/language-js/utils.js:808:function hasPrettierIgnore(path) {
src/language-js/utils.js:809:  return hasIgnoreComment(path) || hasJsxIgnoreComment(path);
src/language-js/utils.js:1412:  return comment.value.trim() === "prettier-ignore" && !comment.unignore;
src/language-js/utils.js:1422:function hasIgnoreComment(path) {
src/language-js/utils.js:1438:  /** @type {number} Check comment is a `prettier-ignore` comment */
src/language-js/utils.js:1524:  hasPrettierIgnore,
src/language-js/utils.js:1525:  hasIgnoreComment,
src/language-js/printer-estree.js:40:  hasPrettierIgnore,
src/language-js/printer-estree.js:1290:  hasPrettierIgnore,
src/language-js/comments.js:21:  hasIgnoreComment,
src/language-js/comments.js:973:    (!hasIgnoreComment(path) ||
src/language-yaml/utils.js:107:  return comment.value.trim() === "prettier-ignore";
src/language-yaml/utils.js:110:function hasPrettierIgnore(path) {
src/language-yaml/utils.js:342:  hasPrettierIgnore,
src/language-yaml/printer-yaml.js:36:  hasPrettierIgnore,
src/language-yaml/printer-yaml.js:109:    hasPrettierIgnore(path)

~~~

#### 2. bash

~~~
cat src/main/comments.js | sed -n 1,20p; cat src/main/ast-to-doc.js; ls tests/ignore tests/directives tests/prettier_ignore 2>/dev/null; cat tests/ignore/jsfmt.spec.js tests/directives/jsfmt.spec.js; cat tests/ignore/__snapshots__/* tests/directives/__snapshots__/*; git log --oneline -8 -- tests/ignore tests/directives
~~~

**Result 2**

~~~
exit code 0, 0.2s
"use strict";

/** @type {import("assert")} */
const assert = require("assert");

const {
  builders: {
    concat,
    line,
    hardline,
    breakParent,
    indent,
    lineSuffix,
    join,
    cursor,
  },
} = require("../document");

const {
  hasNewline,
"use strict";

const assert = require("assert");
const FastPath = require("../common/fast-path");
const doc = require("../document");
const comments = require("./comments");
const multiparser = require("./multiparser");

const docBuilders = doc.builders;
const { concat, hardline, addAlignmentToDoc } = docBuilders;
const docUtils = doc.utils;

/**
 * Takes an abstract syntax tree (AST) and recursively converts it to a
 * document (series of printing primitives).
 *
 * This is done by descending down the AST recursively. The recursion
 * involves two functions that call each other:
 *
 * 1. printGenerically(), which is defined as an inner function here.
 *    It basically takes care of node caching.
 * 2. callPluginPrintFunction(), which checks for some options, and
 *    ultimately calls the print() function provided by the plugin.
 *
 * The plugin function will call printGenerically() again for child nodes
 * of the current node, which will do its housekeeping, then call the
 * plugin function again, and so on.
 *
 * All the while, these functions pass a "path" variable around, which
 * is a stack-like data structure (FastPath) that maintains the current
 * state of the recursion. It is called "path", because it represents
 * the path to the current node through the Abstract Syntax Tree.
 */
function printAstToDoc(ast, options, alignmentSize = 0) {
  const { printer } = options;

  if (printer.preprocess) {
    ast = printer.preprocess(ast, options);
  }

  const cache = new Map();

  function printGenerically(path, args) {
    const node = path.getValue();

    const shouldCache = node && typeof node === "object" && args === undefined;
    if (shouldCache && cache.has(node)) {
      return cache.get(node);
    }

    // We let JSXElement print its comments itself because it adds () around
    // UnionTypeAnnotation has to align the child without the comments
    let res;
    if (
      printer.willPrintOwnComments &&
      printer.willPrintOwnComments(path, options)
    ) {
      res = callPluginPrintFunction(path, options, printGenerically, args);
    } else {
      // printComments will call the plugin print function and check for
      // comments to print
      res = comments.printComments(
        path,
        (p) => callPluginPrintFunction(p, options, printGenerically, args),
        options,
        args && args.needsSemi
      );
    }

    if (shouldCache) {
      cache.set(node, res);
    }

    return res;
  }

  let doc = printGenerically(new FastPath(ast));
  if (alignmentSize > 0) {
    // Add a hardline to make the indents take effect
    // It should be removed in index.js format()
    doc = addAlignmentToDoc(
      concat([hardline, doc]),
      alignmentSize,
      options.tabWidth
    );
  }
  docUtils.propagateBreaks(doc);

  return doc;
}

function printPrettierIgnoredNode(node, options) {
  const {
    originalText,
    [Symbol.for("comments")]: comments,
    locStart,
    locEnd,
  } = options;

  const start = locStart(node);
  const end = locEnd(node);

  for (const comment of comments) {
    if (locStart(comment) >= start && locEnd(comment) <= end) {
      comment.printed = true;
    }
  }

  return originalText.slice(start, end);
}

function callPluginPrintFunction(path, options, printPath, args) {
  assert.ok(path instanceof FastPath);

  const node = path.getValue();
  const { printer } = options;

  // Escape hatch
  if (printer.hasPrettierIgnore && printer.hasPrettierIgnore(path)) {
    return printPrettierIgnoredNode(node, options);
  }

  if (node) {
    try {
      // Potentially switch to a different parser
      const sub = multiparser.printSubtree(
        path,
        printPath,
        options,
        printAstToDoc
      );
      if (sub) {
        return sub;
      }
    } catch (error) {
      /* istanbul ignore if */
      if (process.env.PRETTIER_DEBUG) {
        throw error;
      }
      // Continue with current parser
    }
  }

  return printer.print(path, options, printPath, args);
}

module.exports = printAstToDoc;
/usr/bin/cat: tests/ignore/jsfmt.spec.js: No such file or directory
/usr/bin/cat: tests/directives/jsfmt.spec.js: No such file or directory
/usr/bin/cat: 'tests/ignore/__snapshots__/*': No such file or directory
/usr/bin/cat: 'tests/directives/__snapshots__/*': No such file or directory
7ad515111  Categorize tests part 4(CSS, flow, misc) (#8251)
b62257889 Categorize tests part 3 (js) (#8249)
aa3141c24 Wrap tests in `describe` (#7934)
791996df7 Set `trailingComma` default value to `es5` (#6963)
179943ccb Update `@babel/parser` to v7.6.3 (#6386)
91c20f7fb Rename "babylon" with "babel" (#5647)
952bc0cc0 fix: get rid of CRLF (#5494)
4af3dd4b0 test: improve snapshots (#5521)

~~~

#### 3. bash

~~~
sed -n 60,330p src/language-js/printer-estree.js; ls src/language-js src/language-js/print; cat src/language-js/print/statement.js; grep -rn '"directives"\|Directive' src/language-js; grep -rn "semi\b" src/language-js --include=*.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
const { printFlow } = require("./print/flow");
const { printTypescript } = require("./print/typescript");
const {
  printOptionalToken,
  printBindExpressionCallee,
  printTypeAnnotation,
  adjustClause,
} = require("./print/misc");
const {
  printImportDeclaration,
  printExportDeclaration,
  printExportAllDeclaration,
  printModuleSpecifier,
} = require("./print/module");
const { printTernary } = require("./print/ternary");
const { printTemplateLiteral } = require("./print/template-literal");
const { printArray, printArrayItems } = require("./print/array");
const { printObject } = require("./print/object");
const {
  printClass,
  printClassMethod,
  printClassBody,
  printClassProperty,
} = require("./print/class");
const { printTypeParameters } = require("./print/type-parameters");
const { printPropertyKey, printProperty } = require("./print/property");
const {
  printFunctionDeclaration,
  printArrowFunctionExpression,
  printMethod,
  printReturnStatement,
  printThrowStatement,
} = require("./print/function");
const { printCallExpression } = require("./print/call-expression");
const { printInterface } = require("./print/interface");
const {
  printVariableDeclarator,
  printAssignmentExpression,
} = require("./print/assignment");
const { printBinaryishExpression } = require("./print/binaryish");
const { printStatementSequence } = require("./print/statement");
const { printMemberExpression } = require("./print/member");
const { printBlock } = require("./print/block");
const { printComment } = require("./print/comment");

function genericPrint(path, options, printPath, args) {
  const node = path.getValue();
  let needsParens = false;
  const linesWithoutParens = printPathNoParens(path, options, printPath, args);

  if (!node || isEmpty(linesWithoutParens)) {
    return linesWithoutParens;
  }

  const parentExportDecl = getParentExportDeclaration(path);
  const decorators = [];
  if (
    node.type === "ClassMethod" ||
    node.type === "ClassPrivateMethod" ||
    node.type === "ClassProperty" ||
    node.type === "FieldDefinition" ||
    node.type === "TSAbstractClassProperty" ||
    node.type === "ClassPrivateProperty" ||
    node.type === "MethodDefinition" ||
    node.type === "TSAbstractMethodDefinition" ||
    node.type === "TSDeclareMethod"
  ) {
    // their decorators are handled themselves
  } else if (
    node.decorators &&
    node.decorators.length > 0 &&
    // If the parent node is an export declaration and the decorator
    // was written before the export, the export will be responsible
    // for printing the decorators.
    !(
      parentExportDecl &&
      locStart(parentExportDecl, { ignoreDecorators: true }) >
        locStart(node.decorators[0])
    )
  ) {
    const shouldBreak =
      node.type === "ClassExpression" ||
      node.type === "ClassDeclaration" ||
      hasNewlineBetweenOrAfterDecorators(node, options);

    const separator = shouldBreak ? hardline : line;

    path.each((decoratorPath) => {
      let decorator = decoratorPath.getValue();
      if (decorator.expression) {
        decorator = decorator.expression;
      } else {
        decorator = decorator.callee;
      }

      decorators.push(printPath(decoratorPath), separator);
    }, "decorators");

    if (parentExportDecl) {
      decorators.unshift(hardline);
    }
  } else if (
    isExportDeclaration(node) &&
    node.declaration &&
    node.declaration.decorators &&
    node.declaration.decorators.length > 0 &&
    // Only print decorators here if they were written before the export,
    // otherwise they are printed by the node.declaration
    locStart(node, { ignoreDecorators: true }) >
      locStart(node.declaration.decorators[0])
  ) {
    // Export declarations are responsible for printing any decorators
    // that logically apply to node.declaration.
    path.each(
      (decoratorPath) => {
        const decorator = decoratorPath.getValue();
        const prefix = decorator.type === "Decorator" ? "" : "@";
        decorators.push(prefix, printPath(decoratorPath), hardline);
      },
      "declaration",
      "decorators"
    );
  } else {
    // Nodes with decorators can't have parentheses, so we can avoid
    // computing pathNeedsParens() except in this case.
    needsParens = pathNeedsParens(path, options);
  }

  const parts = [];
  if (needsParens) {
    parts.unshift("(");
  }

  parts.push(linesWithoutParens);

  if (needsParens) {
    const node = path.getValue();
    if (hasFlowShorthandAnnotationComment(node)) {
      parts.push(" /*");
      parts.push(node.trailingComments[0].value.trimStart());
      parts.push("*/");
      node.trailingComments[0].printed = true;
    }

    parts.push(")");
  }

  if (decorators.length > 0) {
    return group(concat(decorators.concat(parts)));
  }
  return concat(parts);
}

function printPathNoParens(path, options, print, args) {
  const n = path.getValue();
  const semi = options.semi ? ";" : "";

  if (!n) {
    return "";
  }

  if (typeof n === "string") {
    return n;
  }

  for (const printer of [
    printHtmlBinding,
    printAngular,
    printJsx,
    printFlow,
    printTypescript,
  ]) {
    const printed = printer(path, options, print);
    if (typeof printed !== "undefined") {
      return printed;
    }
  }

  /** @type{Doc[]} */
  let parts = [];

  switch (n.type) {
    case "JsExpressionRoot":
      return path.call(print, "node");
    case "JsonRoot":
      return concat([path.call(print, "node"), hardline]);
    case "File":
      // Print @babel/parser's InterpreterDirective here so that
      // leading comments on the `Program` node get printed after the hashbang.
      if (n.program && n.program.interpreter) {
        parts.push(
          path.call(
            (programPath) => programPath.call(print, "interpreter"),
            "program"
          )
        );
      }

      parts.push(path.call(print, "program"));

      return concat(parts);

    case "Program": {
      const hasContents =

...[1232 characters omitted]...
nding") {
        const parent = path.getParentNode();
        if (
          parent.type === "Program" &&
          parent.body.length === 1 &&
          parent.body[0] === n
        ) {
          return concat([
            path.call(print, "expression"),
            isVueEventBindingExpression(n.expression) ? ";" : "",
          ]);
        }
      }

      // Do not append semicolon after the only JSX element in a program
      return concat([
        path.call(print, "expression"),
        isTheOnlyJSXElementInMarkdown(options, path) ? "" : semi,
      ]);
    // Babel non-standard node. Used for Closure-style type casts. See postprocess.js.
    case "ParenthesizedExpression": {
      const shouldHug = !hasComment(n.expression);
      if (shouldHug) {
        return concat(["(", path.call(print, "expression"), ")"]);
      }
src/language-js:
clean.js
comments.js
embed
embed.js
index.js
loc.js
needs-parens.js
options.js
parse-postprocess.js
parser-angular.js
parser-babel.js
parser-espree.js
parser-flow.js
parser-meriyah.js
parser-typescript.js
pragma.js
print
print-preprocess.js
printer-estree-json.js
printer-estree.js
types
utils.js

src/language-js/print:
angular.js
array.js
assignment.js
binaryish.js
block.js
call-arguments.js
call-expression.js
class.js
comment.js
flow.js
function-parameters.js
function.js
html-binding.js
interface.js
jsx.js
member-chain.js
member.js
misc.js
module.js
object.js
property.js
statement.js
template-literal.js
ternary.js
type-annotation.js
type-parameters.js
typescript.js
"use strict";

const { isNextLineEmpty } = require("../../common/util");
const {
  builders: { concat, join, hardline },
} = require("../../document");
const pathNeedsParens = require("../needs-parens");
const {
  classChildNeedsASIProtection,
  classPropMayCauseASIProblems,
  getLeftSidePathName,
  hasNakedLeftSide,
  isJSXNode,
  isLastStatement,
  isTheOnlyJSXElementInMarkdown,
  hasComment,
  CommentCheckFlags,
} = require("../utils");
const { locEnd } = require("../loc");
const { shouldPrintParamsWithoutParens } = require("./function");

/** @typedef {import("../../document").Doc} Doc */

function printStatement({ path, index, bodyNode, isClass }, options, print) {
  const node = path.getValue();

  // Just in case the AST has been modified to contain falsy
  // "statements," it's safer simply to skip them.
  /* istanbul ignore if */
  if (!node) {
    return;
  }

  // Skip printing EmptyStatement nodes to avoid leaving stray
  // semicolons lying around.
  if (node.type === "EmptyStatement") {
    return;
  }

  const printed = print(path);
  const text = options.originalText;
  const parts = [];

  // in no-semi mode, prepend statement with semicolon if it might break ASI
  // don't prepend the only JSX element in a program with semicolon
  if (
    !options.semi &&
    !isClass &&
    !isTheOnlyJSXElementInMarkdown(options, path) &&
    statementNeedsASIProtection(path, options)
  ) {
    if (hasComment(node, CommentCheckFlags.Leading)) {
      parts.push(print(path, { needsSemi: true }));
    } else {
      parts.push(";", printed);
    }
  } else {
    parts.push(printed);
  }

  if (!options.semi && isClass) {
    if (classPropMayCauseASIProblems(path)) {
      parts.push(";");
    } else if (
      node.type === "ClassProperty" ||
      node.type === "FieldDefinition"
    ) {
      const nextChild = bodyNode.body[index + 1];
      if (classChildNeedsASIProtection(nextChild)) {
        parts.push(";");
      }
    }
  }

  if (isNextLineEmpty(text, node, locEnd) && !isLastStatement(path)) {
    parts.push(hardline);
  }

  return concat(parts);
}

function printStatementSequence(path, options, print) {
  const bodyNode = path.getNode();
  const isClass = bodyNode.type === "ClassBody";

  const printed = path
    .map((statementPath, index) =>
      printStatement(
        {
          path,
          index,
          bodyNode,
          isClass,
        },
        options,
        print
      )
    )
    .filter(Boolean);

  return join(hardline, printed);
}

function statementNeedsASIProtection(path, options) {
  const node = path.getNode();

  if (node.type !== "ExpressionStatement") {
    return false;
  }

  return path.call(
    (childPath) => expressionNeedsASIProtection(childPath, options),
    "expression"
  );
}

function expressionNeedsASIProtection(path, options) {
  const node = path.getValue();

  const maybeASIProblem =
    pathNeedsParens(path, options) ||
    node.type === "ParenthesizedExpression" ||
    node.type === "TypeCastExpression" ||
    (node.type === "ArrowFunctionExpression" &&
      !shouldPrintParamsWithoutParens(path, options)) ||
    node.type === "ArrayExpression" ||
    node.type === "ArrayPattern" ||
    (node.type === "UnaryExpression" &&
      node.prefix &&
      (node.operator === "+" || node.operator === "-")) ||
    node.type === "TemplateLiteral" ||
    node.type === "TemplateElement" ||
    isJSXNode(node) ||
    (node.type === "BindExpression" && !node.object) ||
    node.type === "RegExpLiteral" ||
    (node.type === "Literal" && node.pattern) ||
    (node.type === "Literal" && node.regex);

  if (maybeASIProblem) {
    return true;
  }

  if (!hasNakedLeftSide(node)) {
    return false;
  }

  return path.call(
    (childPath) => expressionNeedsASIProtection(childPath, options),
    ...getLeftSidePathName(path, node)
  );
}

module.exports = { printStatementSequence };
src/language-js/utils.js:224:    node.type === "DirectiveLiteral" ||
src/language-js/clean.js:212:  if (ast.type === "InterpreterDirective") {
src/language-js/printer-estree.js:247:      // Print @babel/parser's InterpreterDirective here so that
src/language-js/printer-estree.js:277:        }, "directives");
src/language-js/printer-estree.js:560:    case "Directive":
src/language-js/printer-estree.js:562:    case "DirectiveLiteral":
src/language-js/printer-estree.js:1232:    case "InterpreterDirective":
src/language-js/printer-estree.js:1259:function nodeStr(node, options, isFlowOrTypeScriptDirectiveLiteral) {
src/language-js/printer-estree.js:1261:  const isDirectiveLiteral =
src/language-js/printer-estree.js:1262:    isFlowOrTypeScriptDirectiveLiteral || node.type === "DirectiveLiteral";
src/language-js/printer-estree.js:1263:  return printString(raw, options, isDirectiveLiteral);
src/language-js/index.js:147:  // JS - Angular Directive
src/language-js/print/block.js:28:  const hasDirectives = n.directives && n.directives.length > 0;
src/language-js/print/block.js:34:    !hasDirectives &&
src/language-js/print/block.js:57:  if (hasDirectives) {
src/language-js/print/block.js:63:    }, "directives");
src/language-js/parse-postprocess.js:119:      // fix unexpected locEnd caused by --no-semi style
src/language-js/printer-estree.js:215:  const semi = options.semi ? ";" : "";
src/language-js/printer-estree.js:270:          parts.push(print(childPath), semi, hardline);
src/language-js/printer-estree.js:303:        return concat([nodeStr(n.expression, options, true), semi]);
src/language-js/printer-estree.js:323:        isTheOnlyJSXElementInMarkdown(options, path) ? "" : semi,
src/language-js/printer-estree.js:637:        parts.push(semi);
src/language-js/printer-estree.js:805:        semi
src/language-js/printer-estree.js:819:      parts.push(semi);
src/language-js/printer-estree.js:829:      parts.push(semi);
src/language-js/printer-estree.js:936:      return concat(["debugger", semi]);
src/language-js/options.js:37:  semi: {
src/language-js/print/statement.js:44:  // in no-semi mode, prepend statement with semicolon if it might break ASI
src/language-js/print/statement.js:47:    !options.semi &&
src/language-js/print/statement.js:61:  if (!options.semi && isClass) {
src/language-js/print/object.js:28:  const semi = options.semi ? ";" : "";
src/language-js/print/object.js:89:    ? ifBreak(semi, ";")
src/language-js/print/flow.js:26:  const semi = options.semi ? ";" : "";
src/language-js/print/flow.js:38:          semi,
src/language-js/print/flow.js:58:          semi,
src/language-js/print/flow.js:64:        concat(["var ", path.call(print, "id"), semi])
src/language-js/print/class.js:205:  const semi = options.semi ? ";" : "";
src/language-js/print/class.js:240:  parts.push(semi);
src/language-js/print/type-annotation.js:53:  const semi = options.semi ? ";" : "";
src/language-js/print/type-annotation.js:70:  parts.push(semi);
src/language-js/print/type-annotation.js:76:  const semi = options.semi ? ";" : "";
src/language-js/print/type-annotation.js:96:    semi
src/language-js/print/block.js:18:  const semi = options.semi ? ";" : "";
src/language-js/print/block.js:59:      parts.push(indent(concat([hardline, print(childPath), semi])));
src/language-js/print/typescript.js:50:  const semi = options.semi ? ";" : "";
src/language-js/print/typescript.js:87:      return concat(["export = ", path.call(print, "expression"), semi]);
src/language-js/print/typescript.js:111:        semi
src/language-js/print/typescript.js:280:        parent.type === "ClassBody" ? semi : "",
src/language-js/print/typescript.js:367:              ifBreak(semi, ""),
src/language-js/print/typescript.js:407:      if (options.semi) {
src/language-js/print/typescript.js:470:      if (options.semi) {
src/language-js/print/typescript.js:520:        parts.push(semi);
src/language-js/print/function.js:68:  if (options.semi && (n.declare || !n.body)) {
src/language-js/print/function.js:121:    parts.push(options.semi ? ";" : "");
src/language-js/print/function.js:306:  const semi = options.semi ? ";" : "";
src/language-js/print/function.js:343:    parts.push(semi);
src/language-js/print/function.js:354:    parts.push(semi);
src/language-js/print/module.js:22:  const semi = options.semi ? ";" : "";
src/language-js/print/module.js:40:  parts.push(semi);
src/language-js/print/module.js:90:  const semi = options.semi ? ";" : "";
src/language-js/print/module.js:111:    semi
src/language-js/print/module.js:118:  if (!options.semi) {

~~~

#### 4. bash

~~~
find tests -ipath '*ignore*' -not -path '*/node_modules/*' | head -80; find tests -ipath '*directives*' -path '*js*'; ls changelog_unreleased changelog_unreleased/*; git log --oneline --stat -8 -- tests/js/ignore | head -80; cat tests/js/ignore/jsfmt.spec.js; cat tests/js/ignore/__snapshots__/*; cat tests/js/directives/jsfmt.spec.js; git log -S"hasPrettierIgnore" --oneline -- src/main src/language-js | head
~~~

**Result 4**

~~~
exit code 0, 0.5s
tests/jsx/ignore
tests/jsx/ignore/jsfmt.spec.js
tests/jsx/ignore/__snapshots__
tests/jsx/ignore/__snapshots__/jsfmt.spec.js.snap
tests/jsx/ignore/jsx_ignore.js
tests/flow/maybe/prettier-ignore.js
tests/flow/ignore
tests/flow/ignore/jsfmt.spec.js
tests/flow/ignore/type-cast-expression.js
tests/flow/ignore/__snapshots__
tests/flow/ignore/__snapshots__/jsfmt.spec.js.snap
tests/flow/ignore/ignore.js
tests/html/prettier_ignore
tests/html/prettier_ignore/long_lines.html
tests/html/prettier_ignore/cases.html
tests/html/prettier_ignore/jsfmt.spec.js
tests/html/prettier_ignore/__snapshots__
tests/html/prettier_ignore/__snapshots__/jsfmt.spec.js.snap
tests/html/prettier_ignore/document.html
tests/angular/angular/ignore-attribute.component.html
tests/scss/comments/prettier-ignore.scss
tests/css/comments/prettier-ignore.css
tests/css/yaml/ignore.css
tests/less/comments/prettier-ignore.less
tests/js/destructuring-ignore
tests/js/destructuring-ignore/jsfmt.spec.js
tests/js/destructuring-ignore/__snapshots__
tests/js/destructuring-ignore/__snapshots__/jsfmt.spec.js.snap
tests/js/destructuring-ignore/ignore.js
tests/js/ignore
tests/js/ignore/jsfmt.spec.js
tests/js/ignore/__snapshots__
tests/js/ignore/__snapshots__/jsfmt.spec.js.snap
tests/js/ignore/ignore.js
tests/js/ignore/ignore-2.js
tests/js/range/ignore-indentation.js
tests/js/object-property-ignore
tests/js/object-property-ignore/jsfmt.spec.js
tests/js/object-property-ignore/__snapshots__
tests/js/object-property-ignore/__snapshots__/jsfmt.spec.js.snap
tests/js/object-property-ignore/issue-5678.js
tests/js/object-property-ignore/ignore.js
tests/graphql/prettier-ignore
tests/graphql/prettier-ignore/prettier-ignore-comment.graphql
tests/graphql/prettier-ignore/jsfmt.spec.js
tests/graphql/prettier-ignore/__snapshots__
tests/graphql/prettier-ignore/__snapshots__/jsfmt.spec.js.snap
tests/flow-repo/config_ignore
tests/flow-repo/config_ignore/dir
tests/flow-repo/config_ignore/dir/foo.js
tests/flow-repo/config_ignore/dir/jsfmt.spec.js
tests/flow-repo/config_ignore/dir/__snapshots__
tests/flow-repo/config_ignore/dir/__snapshots__/jsfmt.spec.js.snap
tests/flow-repo/config_ignore/foo.js
tests/flow-repo/config_ignore/jsfmt.spec.js
tests/flow-repo/config_ignore/__snapshots__
tests/flow-repo/config_ignore/__snapshots__/jsfmt.spec.js.snap
tests/flow-repo/libdef_ignored_module
tests/flow-repo/libdef_ignored_module/test.js
tests/flow-repo/libdef_ignored_module/jsfmt.spec.js
tests/flow-repo/libdef_ignored_module/__snapshots__
tests/flow-repo/libdef_ignored_module/__snapshots__/jsfmt.spec.js.snap
tests/flow-repo/libdef_ignored_module/lib
tests/flow-repo/libdef_ignored_module/lib/foo.js
tests/flow-repo/libdef_ignored_module/lib/jsfmt.spec.js
tests/flow-repo/libdef_ignored_module/lib/__snapshots__
tests/flow-repo/libdef_ignored_module/lib/__snapshots__/jsfmt.spec.js.snap
tests/flow-repo/esproposal_decorators.ignore
tests/flow-repo/esproposal_decorators.ignore/test.js
tests/flow-repo/esproposal_decorators.ignore/jsfmt.spec.js
tests/flow-repo/esproposal_decorators.ignore/__snapshots__
tests/flow-repo/esproposal_decorators.ignore/__snapshots__/jsfmt.spec.js.snap
tests/flow-repo/esproposal_class_static_fields.ignore
tests/flow-repo/esproposal_class_static_fields.ignore/test.js
tests/flow-repo/esproposal_class_static_fields.ignore/jsfmt.spec.js
tests/flow-repo/esproposal_class_static_fields.ignore/__snapshots__
tests/flow-repo/esproposal_class_static_fields.ignore/__snapshots__/jsfmt.spec.js.snap
tests/flow-repo/contents/ignore
tests/flow-repo/contents/ignore/test.js
tests/flow-repo/contents/ignore/jsfmt.spec.js
tests/js/directives
tests/js/directives/no-newline.js
tests/js/directives/test.js
tests/js/directives/jsfmt.spec.js
tests/js/directives/__snapshots__
tests/js/directives/__snapshots__/jsfmt.spec.js.snap
tests/js/directives/last-line-2.js
tests/js/directives/newline.js
tests/js/directives/issue-7346.js
tests/js/directives/last-line-1.js
tests/js/directives/escaped.js
tests/js/directives/last-line-0.js
tests/graphql/directives/jsfmt.spec.js
tests/graphql/directives/__snapshots__/jsfmt.spec.js.snap
changelog_unreleased/BLOG_POST_INTRO_TEMPLATE.md
changelog_unreleased/TEMPLATE.md

changelog_unreleased:
BLOG_POST_INTRO_TEMPLATE.md
TEMPLATE.md
angular
api
cli
css
flow
graphql
handlebars
html
javascript
json
less
lwc
markdown
mdx
scss
typescript
vue
yaml

changelog_unreleased/angular:

changelog_unreleased/api:
8105.md

changelog_unreleased/cli:

changelog_unreleased/css:

changelog_unreleased/flow:
9767.md

changelog_unreleased/graphql:

changelog_unreleased/handlebars:
9082.md

changelog_unreleased/html:

changelog_unreleased/javascript:
9672.md
9704.md
9711.md
9743.md
9787.md

changelog_unreleased/json:

changelog_unreleased/less:

changelog_unreleased/lwc:

changelog_unreleased/markdown:
9736.md
9791.md

changelog_unreleased/mdx:

changelog_unreleased/scss:
9710.md

changelog_unreleased/typescript:

changelog_unreleased/vue:

changelog_unreleased/yaml:
08e8b40ac Move non-js syntax test out of `tests/js/` dir (#9023)
 tests/js/ignore/__snapshots__/jsfmt.spec.js.snap | 21 ---------------------
 tests/js/ignore/ignore.js                        | 11 -----------
 2 files changed, 32 deletions(-)
639e7fc86 Fix duplicated comments (#8742)
 tests/js/ignore/__snapshots__/jsfmt.spec.js.snap | 50 ++++++++++++++++++++++++
 tests/js/ignore/ignore-2.js                      | 19 +++++++++
 2 files changed, 69 insertions(+)
2c8b41983 Test: Fix parsers (#8278)
 tests/js/ignore/__snapshots__/jsfmt.spec.js.snap | 2 +-
 tests/js/ignore/jsfmt.spec.js                    | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)
b62257889 Categorize tests part 3 (js) (#8249)
 tests/js/ignore/__snapshots__/jsfmt.spec.js.snap | 150 +++++++++++++++++++++++
 tests/js/ignore/ignore.js                        |  69 +++++++++++
 tests/js/ignore/jsfmt.spec.js                    |   1 +
 3 files changed, 220 insertions(+)
run_spec(__dirname, ["babel", "flow"]);
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`ignore.js format 1`] = `
====================================options=====================================
parsers: ["babel", "flow"]
printWidth: 80
                                                                                | printWidth
=====================================input======================================
function a() {
  // prettier-ignore
  var fnString =
    '"' + this.USE + ' ' + this.STRICT + '";\\n' +
    this.filterPrefix() +
    'var fn=' + this.generateFunction('fn', 's,l,a,i') +
    extra +
    this.watchFns() +
    'return fn;';

  // prettier-ignore
  const identity = Matrix.create(
    1, 0, 0,
    0, 1, 0,
    0, 0, 0
  );

  // Let's make sure that this comment doesn't interfere

  // prettier-ignore
  const commentsWithPrettierIgnore =   {
    "ewww":
            "gross-formatting",
  };

  function giveMeSome() {
    a(  a  ); // prettier-ignore
    // shouldn't I return something?  :shrug:
  }

  // prettier-ignore
  console.error(
    'In order to use ' + prompt + ', you need to configure a ' +
    'few environment variables to be able to commit to the ' +
    'repository. Follow those steps to get you setup:\\n' +
    '\\n' +
    'Go to https://github.com/settings/tokens/new\\n' +
    ' - Fill "Token description" with "' + prompt + ' for ' +
      repoSlug + '"\\n' +
    ' - Check "public_repo"\\n' +
    ' - Press "Generate Token"\\n' +
    '\\n' +
    'In a different tab, go to https://travis-ci.org/' +
      repoSlug + '/settings\\n' +
    ' - Make sure "Build only if .travis.yml is present" is ON\\n' +
    ' - Fill "Name" with "GITHUB_USER" and "Value" with the name of the ' +
      'account you generated the token with. Press "Add"\\n' +
    '\\n' +
    'Once this is done, commit anything to the repository to restart ' +
      'Travis and it should work :)'
  );
}

const response = {
  // prettier-ignore
  '_text': 'Turn on the lights',
  intent: 'lights',
};

=====================================output=====================================
function a() {
  // prettier-ignore
  var fnString =
    '"' + this.USE + ' ' + this.STRICT + '";\\n' +
    this.filterPrefix() +
    'var fn=' + this.generateFunction('fn', 's,l,a,i') +
    extra +
    this.watchFns() +
    'return fn;';

  // prettier-ignore
  const identity = Matrix.create(
    1, 0, 0,
    0, 1, 0,
    0, 0, 0
  );

  // Let's make sure that this comment doesn't interfere

  // prettier-ignore
  const commentsWithPrettierIgnore =   {
    "ewww":
            "gross-formatting",
  };

  function giveMeSome() {
    a(  a  ); // prettier-ignore
    // shouldn't I return something?  :shrug:
  }

  // prettier-ignore
  console.error(
    'In order to use ' + prompt + ', you need to configure a ' +
    'few environment variables to be able to commit to the ' +
    'repository. Follow those steps to get you setup:\\n' +
    '\\n' +
    'Go to https://github.com/settings/tokens/new\\n' +
    ' - Fill "Token description" with "' + prompt + ' for ' +
      repoSlug + '"\\n' +
    ' - Check "public_repo"\\n' +
    ' - Press "Generate Token"\\n' +
    '\\n' +
    'In a different tab, go to https://travis-ci.org/' +
      repoSlug + '/settings\\n' +
    ' - Make sure "Build only if .travis.yml is present" is ON\\n' +
    ' - Fill "Name" with "GITHUB_USER" and "Value" with the name of the ' +
      'account you generated the token with. Press "Add"\\n' +
    '\\n' +
    'Once this is done, commit anything to the repository to restart ' +
      'Travis and it should work :)'
  );
}

const response = {
  // prettier-ignore
  '_text': 'Turn on the lights',
  intent: "lights",
};

================================================================================
`;

exports[`ignore-2.js format 1`] = `
====================================options=====================================
parsers: ["babel", "flow"]
printWidth: 80
                                                                                | printWidth
=====================================input======================================
// #8736

function HelloWorld() {
  return (
    <div
      {...{} /*
      // @ts-ignore */ /* prettier-ignore */}
      invalidProp="HelloWorld"
    >
      test
    </div>
  );
}

a = <div {.../* prettier-ignore */b}/>
a = <div {...b/* prettier-ignore */}/>
a = <div {.../* prettier-ignore */{}}/>
a = <div {...{/* prettier-ignore */}}/>
a = <div {...{}/* prettier-ignore */}/>

=====================================output=====================================
// #8736

function HelloWorld() {
  return (
    <div
      {...{} /*
      // @ts-ignore */ /* prettier-ignore */}
      invalidProp="HelloWorld"
    >
      test
    </div>
  );
}

a = <div {.../* prettier-ignore */ b} />;
a = <div {...b /* prettier-ignore */} />;
a = <div {.../* prettier-ignore */ {}} />;
a = <div {...{/* prettier-ignore */}} />;
a = <div {...{} /* prettier-ignore */} />;

================================================================================
`;
const { outdent } = require("outdent");

run_spec(
  {
    dirname: __dirname,
    snippets: [
      {
        code: outdent`
          'use strict';

          // comment
        `,
        output:
          outdent`
            "use strict";

            // comment
          ` + "\n",
      },
      {
        code: outdent`
          'use strict';
          // comment
        `,
        output:
          outdent`
            "use strict";
            // comment
          ` + "\n",
      },
      {
        code:
          outdent`
            'use strict';

            // comment
          ` + "\n",
        output:
          outdent`
            "use strict";

            // comment
          ` + "\n",
      },
    ],
  },
  ["babel", "flow", "typescript"]
);
32dd44727 Refactor: Move functions unrelated to printing from printer-estree.js to utils.js (#6562)
4c9d4061d Prettier Plugin API (#3536)

~~~

#### 5. bash

~~~
sed -n 795,830p src/language-js/utils.js; sed -n 1400,1440p src/language-js/utils.js; cat src/language-js/loc.js; sed -n 940,1000p src/language-js/comments.js; ls src/language-js/parse* ; cat src/language-js/parse-postprocess.js src/language-js/postprocess.js 2>/dev/null; grep -n "ignore" -B3 -A15 docs/ignore.md | head -80
~~~

**Result 5**

~~~
exit code 0, 0.2s
    return false;
  }

  // if there is one text child and does not contain any meaningful text
  // we can treat the element as empty.
  const child = node.children[0];
  return isLiteral(child) && !isMeaningfulJSXText(child);
}

/**
 * @param {FastPath} path
 * @returns {boolean}
 */
function hasPrettierIgnore(path) {
  return hasIgnoreComment(path) || hasJsxIgnoreComment(path);
}

/**
 * @param {FastPath} path
 * @returns {boolean}
 */
function isLastStatement(path) {
  const parent = path.getParentNode();
  if (!parent) {
    return true;
  }
  const node = path.getValue();
  const body = (parent.body || parent.consequent).filter(
    (stmt) => stmt.type !== "EmptyStatement"
  );
  return body[body.length - 1] === node;
}

/**
 * @param {string} text
 * @param {Node} typeAnnotation

function iterateCallArgumentsPath(path, iteratee) {
  const node = path.getValue();
  // See comment in `getCallArguments`
  if (node.type === "ImportExpression") {
    path.call((sourcePath) => iteratee(sourcePath, 0), "source");
  } else {
    path.each(iteratee, "arguments");
  }
}

function isPrettierIgnoreComment(comment) {
  return comment.value.trim() === "prettier-ignore" && !comment.unignore;
}

function hasNodeIgnoreComment(node) {
  return (
    node &&
    (node.prettierIgnore || hasComment(node, CommentCheckFlags.PrettierIgnore))
  );
}

function hasIgnoreComment(path) {
  const node = path.getValue();
  return hasNodeIgnoreComment(node);
}

const CommentCheckFlags = {
  /** @type {number} Check comment is a leading comment */
  Leading: 1 << 1,
  /** @type {number} Check comment is a trailing comment */
  Trailing: 1 << 2,
  /** @type {number} Check comment is a dangling comment */
  Dangling: 1 << 3,
  /** @type {number} Check comment is a block comment */
  Block: 1 << 4,
  /** @type {number} Check comment is a line comment */
  Line: 1 << 5,
  /** @type {number} Check comment is a `prettier-ignore` comment */
  PrettierIgnore: 1 << 6,
  /** @type {number} Check comment is the first attched comment */
"use strict";

/**
 * @typedef {import("./types/estree").Node} Node
 */

function locStart(node, opts) {
  const { ignoreDecorators } = opts || {};

  // Handle nodes with decorators. They should start at the first decorator
  if (!ignoreDecorators) {
    const decorators =
      (node.declaration && node.declaration.decorators) || node.decorators;

    if (decorators && decorators.length > 0) {
      return locStart(decorators[0]);
    }
  }

  return node.range ? node.range[0] : node.start;
}

function locEnd(node) {
  const end = node.range ? node.range[1] : node.end;
  return node.typeAnnotation ? Math.max(end, locEnd(node.typeAnnotation)) : end;
}

/**
 * @param {Node} startNode
 * @param {Node | number} endNodeOrLength
 * @returns {number[]}
 */
function composeLoc(startNode, endNodeOrLength = startNode) {
  const start = locStart(startNode);
  const end =
    typeof endNodeOrLength === "number"
      ? start + endNodeOrLength
      : locEnd(endNodeOrLength);

  return [start, end];
}

/**
 * @param {Node} nodeA
 * @param {Node} nodeB
 * @returns {boolean}
 */
function hasSameLocStart(nodeA, nodeB) {
  return locStart(nodeA) === locStart(nodeB);
}

/**
 * @param {Node} nodeA
 * @param {Node} nodeB
 * @returns {boolean}
 */
function hasSameLocEnd(nodeA, nodeB) {
  return locEnd(nodeA) === locEnd(nodeB);
}

/**
 * @param {Node} nodeA
 * @param {Node} nodeB
 * @returns {boolean}
 */
function hasSameLoc(nodeA, nodeB) {
  return hasSameLocStart(nodeA, nodeB) && hasSameLocEnd(nodeA, nodeB);
}

module.exports = {
  locStart,
  locEnd,
  composeLoc,
  hasSameLocStart,
  hasSameLoc,
};
    comment.value[0] === "*" &&
    // TypeScript expects the type to be enclosed in curly brackets, however
    // Closure Compiler accepts types in parens and even without any delimiters at all.
    // That's why we just search for "@type".
    /@type\b/.test(comment.value)
  );
}

/**
 * @param {FastPath} path
 * @returns {boolean}
 */
function willPrintOwnComments(path /*, options */) {
  const node = path.getValue();
  const parent = path.getParentNode();

  return (
    ((node &&
      (isJSXNode(node) ||
        hasFlowShorthandAnnotationComment(node) ||
        (parent &&
          (parent.type === "CallExpression" ||
            parent.type === "OptionalCallExpression") &&
          (hasFlowAnnotationComment(node.leadingComments) ||
            hasFlowAnnotationComment(node.trailingComments))))) ||
      (parent &&
        (parent.type === "JSXSpreadAttribute" ||
          parent.type === "JSXSpreadChild" ||
          parent.type === "UnionTypeAnnotation" ||
          parent.type === "TSUnionType" ||
          ((parent.type === "ClassDeclaration" ||
            parent.type === "ClassExpression") &&
            parent.superClass === node)))) &&
    (!hasIgnoreComment(path) ||
      parent.type === "UnionTypeAnnotation" ||
      parent.type === "TSUnionType")
  );
}

module.exports = {
  handleOwnLineComment,
  handleEndOfLineComment,
  handleRemainingComment,
  isTypeCastComment,
  getGapRegex,
  getCommentChildNodes,
  willPrintOwnComments,
};
src/language-js/parse-postprocess.js
src/language-js/parser-angular.js
src/language-js/parser-babel.js
src/language-js/parser-espree.js
src/language-js/parser-flow.js
src/language-js/parser-meriyah.js
src/language-js/parser-typescript.js
"use strict";

const {
  getLast,
  getNextNonSpaceNonCommentCharacter,
  getShebang,
} = require("../common/util");
const createError = require("../common/parser-create-error");
const { composeLoc, locStart, locEnd } = require("./loc");
const { isTypeCastComment } = require("./comments");

function postprocess(ast, options) {
  if (
    options.parser === "typescript" ||
    options.parser === "flow" ||
    options.parser === "espree"
  ) {
    includeShebang(ast, options);
  }

  // Invalid decorators are removed since `@typescript-eslint/typescript-estree` v4
  // https://github.com/typescript-eslint/typescript-eslint/pull/2375
  if (options.parser === "typescript" && options.originalText.includes("@")) {
    const {
      esTreeNodeToTSNodeMap,
      tsNodeToESTreeNodeMap,
    } = options.tsParseResult;
    ast = visitNode(ast, (node) => {
      const tsNode = esTreeNodeToTSNodeMap.get(node);
      if (!tsNode) {
        return;
      }
      const tsDecorators = tsNode.decorators;
      if (!Array.isArray(tsDecorators)) {
        return;
      }
      // `esTreeNodeToTSNodeMap.get(ClassBody)` and `esTreeNodeToTSNodeMap.get(ClassDeclaration)` has the same tsNode
      const esTreeNode = tsNodeToESTreeNodeMap.get(tsNode);
      if (esTreeNode !== node) {
        return;
      }
      const esTreeDecorators = esTreeNode.decorators;
      if (
        !Array.isArray(esTreeDecorators) ||
        esTreeDecorators.length !== tsDecorators.length ||
        tsDecorators.some((tsDecorator) => {
          const esTreeDecorator = tsNodeToESTreeNodeMap.get(tsDecorator);
          return (
            !esTreeDecorator || !esTreeDecorators.includes(esTreeDecorator)
          );
        })
      ) {
        const { start, end } = esTreeNode.loc;
        throw createError(
          "Leading decorators must be attached to a class declaration",
          {
            start: { line: start.line, column: start.column + 1 },
            end: { line: end.line, column: end.column + 1 },
          }
        );
      }
    });
  }

  // Keep Babel's non-standard ParenthesizedExpression nodes only if they have Closure-style type cast comments.
  if (
    options.parser !== "typescript" &&
    options.parser !== "flow" &&
    options.parser !== "espree" &&
    options.parser !== "meriyah"
  ) {
    const startOffsetsOfTypeCastedNodes = new Set();

    // Comments might be attached not directly to ParenthesizedExpression but to its ancestor.
    // E.g.: /** @type {Foo} */ (foo).bar();
    // Let's use the fact that those ancestors and ParenthesizedExpression have the same start offset.

    ast = visitNode(ast, (node) => {
      if (
        node.leadingComments &&
        node.leadingComments.some(isTypeCastComment)
      ) {
        startOffsetsOfTypeCastedNodes.add(locStart(node));
      }
    });

    ast = visitNode(ast, (node) => {
      if (node.type === "ParenthesizedExpression") {
        const { expression } = node;

        // Align range with `flow`
        if (expression.type === "TypeCastExpression") {
          expression.range = node.range;
          return expression;
        }

        const start = locStart(node);
        if (!startOffsetsOfTypeCastedNodes.has(start)) {
          expression.extra = { ...expression.extra, parenthesized: true };
          return expression;
        }
      }
    });
  }

  ast = visitNode(ast, (node) => {
    switch (node.type) {
      // Espree
      case "ChainExpression": {
        return transformChainExpression(node.expression);
      }
      case "LogicalExpression": {
        // We remove unneeded parens around same-operator LogicalExpressions
        if (isUnbalancedLogicalTree(node)) {
          return rebalanceLogicalTree(node);
        }
        break;
      }
      // fix unexpected locEnd caused by --no-semi style
      case "VariableDeclaration": {
        const lastDeclaration = getLast(node.declarations);
        if (lastDeclaration && lastDeclaration.init) {
          overrideLocEnd(node, lastDeclaration);
        }
        break;
      }
      // remove redundant TypeScript nodes
      case "TSParenthesizedType": {
        node.typeAnnotation.range = composeLoc(node);
        return node.typeAnnotation;
      }
      case "TSUnionType":
      case "TSIntersectionType":
        if (node.types.length === 1) {
          const [firstType] = node.types;
          // override loc, so that comments are attached properly
          firstType.range = composeLoc(node);
          return firstType;
        }
        break;
      case "TSTypeParameter":
        // babel-ts
        if (typeof node.name === "string") {
          node.name = {
            type: "Identifier",
            name: node.name,
            range: composeLoc(node, node.name.length),
          };
        }
        break;
      case "SequenceExpression": {
        // Babel (unlike other parsers) includes spaces and comments in the range. Let's unify this.
        const lastExpression = getLast(node.expressions);
        if (locEnd(node) > locEnd(lastExpression)) {
          node.range = composeLoc(node, lastExpression);
        }
        break;
      }
      case "ClassProperty":
        // TODO: Temporary auto-generated node type. To remove when typescript-estree has proper support for private fields.
        if (
          node.key &&
          node.key.type === "TSPrivateIdentifier" &&
          getNextNonSpaceNonCommentCharacter(
            options.originalText,
            node.key,
            locEnd
          ) === "?"
        ) {
          node.optional = true;
        }
        break;
    }
  });

  return ast;

  /**
   * - `toOverrideNode` must be the last thing in `toBeOverriddenNode`
   * - do nothing if there's a semicolon on `toOverrideNode.end` (no need to fix)
   */
  function overrideLocEnd(toBeOverriddenNode, toOverrideNode) {
    if (options.originalText[locEnd(toOverrideNode)] === ";") {
      return;
    }
    toBeOverriddenNode.range = composeLoc(toBeOverriddenNode, toOverrideNode);
  }
}

// This is a workaround to transform `ChainExpression` from `espree`, `meriyah`,
// and `typescript` into `babel` shape AST, we should do the opposite,
// since `ChainExpression` is the standard `estree` AST for `optional chaining`
// https://github.com/estree/estree/blob/master/es2020.md
function transformChainExpression(node) {
  if (node.type === "CallExpression") {
    node.type = "OptionalCallExpression";
    node.callee = transformChainExpression(node.callee);
  } else if (node.type === "MemberExpression") {
    node.type = "OptionalMemberExpression";
    node.object = transformChainExpression(node.object);
  }
  // typescript
  else if (node.type === "TSNonNullExpression") {
    node.expression = transformChainExpression(node.expression);
  }
  return node;
}

function visitNode(node, fn) {
  let entries;

  if (Array.isArray(node)) {
    entries = node.entries();
  } else if (
    node &&
    typeof node === "object" &&
    typeof node.type === "string"
  ) {
    entries = Object.entries(node);
  } else {
    return node;
  }

  for (const [key, child] of entries) {
    node[key] = visitNode(child, fn);
  }

  if (Array.isArray(node)) {
    return node;
  }

  return fn(node) || node;
}

function isUnbalancedLogicalTree(node) {
  return (
    node.type === "LogicalExpression" &&
    node.right.type === "LogicalExpression" &&
    node.operator === node.right.operator
  );
}

function rebalanceLogicalTree(node) {
  if (!isUnbalancedLogicalTree(node)) {
    return node;
  }

  return rebalanceLogicalTree({
    type: "LogicalExpression",
    operator: node.operator,
    left: rebalanceLogicalTree({
      type: "LogicalExpression",
      operator: node.operator,
      left: node.left,
      right: node.right.left,
      range: composeLoc(node.left, node.right.left),
    }),
    right: node.right.right,
    range: composeLoc(node),
  });
}

function includeShebang(ast, options) {
  const shebang = getShebang(options.originalText);

  if (shebang) {
    ast.comments.unshift({
      type: "Line",
      value: shebang.slice(2),
      range: [0, shebang.length],
    });
  }
}

module.exports = postprocess;
1----
2:id: ignore
3-title: Ignoring Code
4----
5-
6:Use `.prettierignore` to ignore (i.e. not reformat) certain files and folders completely.
7-
8:Use “prettier-ignore” comments to ignore parts of files.
9-
10:## Ignoring Files: .prettierignore
11-
12:To exclude files from formatting, create a `.prettierignore` file in the root of your project. `.prettierignore` uses [gitignore syntax](https://git-scm.com/docs/gitignore#_pattern_format).
13-
14-Example:
15-
16-```
17-# Ignore artifacts:
18-build
19-coverage
20-
21-# Ignore all HTML files:
22-*.html
23-```
24-
25:It’s recommended to have a `.prettierignore` in your project! This way you can run `prettier --write .` to make sure that everything is formatted (without mangling files you don’t want, or choking on generated files). And – your editor will know which files _not_ to format!
26-
27:(See also the [`--ignore-path` CLI option](cli.md#--ignore-path).)
28-
29-## JavaScript
30-
31:A JavaScript comment of `// prettier-ignore` will exclude the next node in the abstract syntax tree from formatting.
32-
33-For example:
34-
35:<!-- prettier-ignore -->
36-```js
37-matrix(
38-  1, 0, 0,
39-  0, 1, 0,
40-  0, 0, 1
41-)
42-
43:// prettier-ignore
44-matrix(
45-  1, 0, 0,
46-  0, 1, 0,
47-  0, 0, 1
48-)
49-```
50-
51-will be transformed to:
52-
53-```js
54-matrix(1, 0, 0, 0, 1, 0, 0, 0, 1);
55-
56:// prettier-ignore
57-matrix(
58-  1, 0, 0,
59-  0, 1, 0,
60-  0, 0, 1
61-)
62-```
63-
64-## JSX
65-
66-```jsx
67-<div>
68:  {/* prettier-ignore */}
69-  <span     ugly  format=''   />
70-</div>
71-```
72-
73-## HTML
74-
75-```html
76:<!-- prettier-ignore -->
77-<div         class="x"       >hello world</div            >
78-
79:<!-- prettier-ignore-attribute -->
80-<div

~~~

#### 6. bash

~~~
sed -n 256,325p src/language-js/printer-estree.js; sed -n 550,570p src/language-js/printer-estree.js; sed -n 625,640p src/language-js/printer-estree.js; sed -n 1228,1265p src/language-js/printer-estree.js; cat src/language-js/print/block.js; sed -n 70,115p src/language-js/print/object.js; sed -n 25,60p src/language-js/print/class.js; sed -n 200,250p src/language-js/print/class.js; cat changelog_unreleased/TEMPLATE.md changelog_unreleased/javascript/9787.md; git diff package.json; cat tests/js/directives/__snapshots__/* | head -60; cat tests/js/directives/last-line-*.js; ls tests/js/no-semi tests/typescript | grep -i -E "ignore|semi|jsfmt"; sed -n 270,285p src/language-js/print/typescript.js
~~~

**Result 6**

~~~
exit code 0, 0.5s
      }

      parts.push(path.call(print, "program"));

      return concat(parts);

    case "Program": {
      const hasContents =
        !n.body.every(({ type }) => type === "EmptyStatement") || hasComment(n);

      // Babel 6
      if (n.directives) {
        const directivesCount = n.directives.length;
        path.each((childPath, index) => {
          parts.push(print(childPath), semi, hardline);
          if (
            (index < directivesCount - 1 || hasContents) &&
            isNextLineEmpty(options.originalText, childPath.getValue(), locEnd)
          ) {
            parts.push(hardline);
          }
        }, "directives");
      }

      parts.push(
        path.call((bodyPath) => {
          return printStatementSequence(bodyPath, options, print);
        }, "body")
      );

      parts.push(
        comments.printDanglingComments(path, options, /* sameIndent */ true)
      );

      // Only force a trailing newline if there were any contents.
      if (hasContents) {
        parts.push(hardline);
      }

      return concat(parts);
    }
    // Babel extension.
    case "EmptyStatement":
      return "";
    case "ExpressionStatement":
      // Detect Flow and TypeScript directives
      if (n.directive) {
        return concat([nodeStr(n.expression, options, true), semi]);
      }

      if (options.parser === "__vue_event_binding") {
        const parent = path.getParentNode();
        if (
          parent.type === "Program" &&
          parent.body.length === 1 &&
          parent.body[0] === n
        ) {
          return concat([
            path.call(print, "expression"),
            isVueEventBindingExpression(n.expression) ? ";" : "",
          ]);
        }
      }

      // Do not append semicolon after the only JSX element in a program
      return concat([
        path.call(print, "expression"),
        isTheOnlyJSXElementInMarkdown(options, path) ? "" : semi,
      ]);
    // Babel non-standard node. Used for Closure-style type casts. See postprocess.js.
      if (n.bigint) {
        return n.raw.toLowerCase();
      }
      if (typeof n.value === "number") {
        return printNumber(n.raw);
      }
      if (typeof n.value !== "string") {
        return "" + n.value;
      }
      return nodeStr(n, options);
    case "Directive":
      return path.call(print, "value"); // Babel 6
    case "DirectiveLiteral":
      return nodeStr(n, options);
    case "UnaryExpression":
      parts.push(n.operator);

      if (/[a-z]$/.test(n.operator)) {
        parts.push(" ");
      }

        indent(
          concat(
            printed
              .slice(1)
              .map((p) =>
                concat([",", hasValue && !isParentForLoop ? hardline : line, p])
              )
          )
        ),
      ];

      if (!(isParentForLoop && parentNode.body !== n)) {
        parts.push(semi);
      }

      return group(concat(parts));
    case "PrivateName":
      // babel use `id`, meriyah use `name`
      return concat(["#", path.call(print, n.id ? "id" : "name")]);

    case "InterpreterDirective":
      parts.push("#!", n.value, hardline);

      if (isNextLineEmpty(options.originalText, n, locEnd)) {
        parts.push(hardline);
      }

      return concat(parts);

    case "PipelineBareFunction":
      return path.call(print, "callee");
    case "PipelineTopicExpression":
      return path.call(print, "expression");
    case "PipelinePrimaryTopicReference": {
      parts.push("#");
      return concat(parts);
    }

    case "ArgumentPlaceholder":
      return "?";

    default:
      /* istanbul ignore next */
      throw new Error("unknown type: " + JSON.stringify(n.type));
  }
}

function nodeStr(node, options, isFlowOrTypeScriptDirectiveLiteral) {
  const raw = rawText(node);
  const isDirectiveLiteral =
    isFlowOrTypeScriptDirectiveLiteral || node.type === "DirectiveLiteral";
  return printString(raw, options, isDirectiveLiteral);
}

"use strict";

const { printDanglingComments } = require("../../main/comments");
const { isNextLineEmpty } = require("../../common/util");
const {
  builders: { concat, hardline, indent },
} = require("../../document");
const { hasComment, CommentCheckFlags } = require("../utils");
const { locEnd } = require("../loc");

const { printStatementSequence } = require("./statement");

/** @typedef {import("../../document").Doc} Doc */

function printBlock(path, options, print) {
  const n = path.getValue();
  const parts = [];
  const semi = options.semi ? ";" : "";
  const naked = path.call((bodyPath) => {
    return printStatementSequence(bodyPath, options, print);
  }, "body");

  if (n.type === "StaticBlock") {
    parts.push("static ");
  }

  const hasContent = n.body.some((node) => node.type !== "EmptyStatement");
  const hasDirectives = n.directives && n.directives.length > 0;

  const parent = path.getParentNode();
  const parentParent = path.getParentNode(1);
  if (
    !hasContent &&
    !hasDirectives &&
    !hasComment(n, CommentCheckFlags.Dangling) &&
    (parent.type === "ArrowFunctionExpression" ||
      parent.type === "FunctionExpression" ||
      parent.type === "FunctionDeclaration" ||
      parent.type === "ObjectMethod" ||
      parent.type === "ClassMethod" ||
      parent.type === "ClassPrivateMethod" ||
      parent.type === "ForStatement" ||
      parent.type === "WhileStatement" ||
      parent.type === "DoWhileStatement" ||
      parent.type === "DoExpression" ||
      (parent.type === "CatchClause" && !parentParent.finalizer) ||
      parent.type === "TSModuleDeclaration" ||
      parent.type === "TSDeclareFunction" ||
      n.type === "StaticBlock")
  ) {
    return concat([...parts, "{}"]);
  }

  parts.push("{");

  // Babel 6
  if (hasDirectives) {
    path.each((childPath) => {
      parts.push(indent(concat([hardline, print(childPath), semi])));
      if (isNextLineEmpty(options.originalText, childPath.getValue(), locEnd)) {
        parts.push(hardline);
      }
    }, "directives");
  }

  if (hasContent) {
    parts.push(indent(concat([hardline, naked])));
  }

  parts.push(printDanglingComments(path, options));
  parts.push(hardline, "}");

  return concat(parts);
}

module.exports = { printBlock };
      parent.type !== "AssignmentPattern" &&
      parent.type !== "CatchClause" &&
      n.properties.some(
        (property) =>
          property.value &&
          (property.value.type === "ObjectPattern" ||
            property.value.type === "ArrayPattern")
      )) ||
    (n.type !== "ObjectPattern" &&
      firstProperty &&
      hasNewlineInRange(
        options.originalText,
        locStart(n),
        locStart(firstProperty)
      ));

  const separator = isFlowInterfaceLikeBody
    ? ";"
    : n.type === "TSInterfaceBody" || n.type === "TSTypeLiteral"
    ? ifBreak(semi, ";")
    : ",";
  const leftBrace = n.type === "RecordExpression" ? "#{" : n.exact ? "{|" : "{";
  const rightBrace = n.exact ? "|}" : "}";

  // Unfortunately, things are grouped together in the ast can be
  // interleaved in the source code. So we need to reorder them before
  // printing them.
  const propsAndLoc = [];
  fields.forEach((field) => {
    path.each((childPath) => {
      const node = childPath.getValue();
      propsAndLoc.push({
        node,
        printed: print(childPath),
        loc: locStart(node),
      });
    }, field);
  });

  let separatorParts = [];
  const props = propsAndLoc
    .sort((a, b) => a.loc - b.loc)
    .map((prop) => {
      const result = concat(separatorParts.concat(group(prop.printed)));
      separatorParts = [separator, line];
      if (
  }

  if (n.abstract) {
    parts.push("abstract ");
  }

  parts.push("class");

  // Keep old behaviour of extends in same line
  // If there is only on extends and there are not comments
  const groupMode =
    (n.id && hasComment(n.id, CommentCheckFlags.Trailing)) ||
    (n.superClass && hasComment(n.superClass)) ||
    (n.extends && n.extends.length !== 0) || // DeclareClass
    (n.mixins && n.mixins.length !== 0) ||
    (n.implements && n.implements.length !== 0);

  const partsGroup = [];
  const extendsParts = [];

  if (n.id) {
    partsGroup.push(" ", path.call(print, "id"));
  }

  partsGroup.push(path.call(print, "typeParameters"));

  if (n.superClass) {
    const printed = concat([
      "extends ",
      printSuperClass(path, options, print),
      path.call(print, "superTypeParameters"),
    ]);
    const printedWithComments = path.call(
      (superClass) => printComments(superClass, () => printed, options),
      "superClass"
    );
}

function printClassProperty(path, options, print) {
  const n = path.getValue();
  const parts = [];
  const semi = options.semi ? ";" : "";

  if (n.decorators && n.decorators.length !== 0) {
    parts.push(printDecorators(path, options, print));
  }
  if (n.accessibility) {
    parts.push(n.accessibility + " ");
  }
  if (n.declare) {
    parts.push("declare ");
  }
  if (n.static) {
    parts.push("static ");
  }
  if (n.type === "TSAbstractClassProperty" || n.abstract) {
    parts.push("abstract ");
  }
  if (n.readonly) {
    parts.push("readonly ");
  }
  if (n.variance) {
    parts.push(path.call(print, "variance"));
  }
  parts.push(
    printPropertyKey(path, options, print),
    printOptionalToken(path),
    printTypeAnnotation(path, options, print)
  );
  if (n.value) {
    parts.push(
      " =",
      printAssignmentRight(n.key, n.value, path.call(print, "value"), options)
    );
  }

  parts.push(semi);

  return group(concat(parts));
}

function printDecorators(path, options, print) {
  const node = path.getValue();
  return group(
    concat([
      join(line, path.map(print, "decorators")),
      hasNewlineBetweenOrAfterDecorators(node, options) ? hardline : line,
<!--

1. Choose a folder based on which language your PR is for.

   - For JavaScript, choose `javascript/` etc.
   - For TypeScript specific syntax, choose `typescript/`.
   - If your PR applies to multiple languages, such as TypeScript/Flow, choose one folder and mention which languages it applies to.

2. In your chosen folder, create a file with your PR number: `XXXX.md`. For example: `typescript/6728.md`.

3. Copy the content below and paste it in your new file.

4. Fill in a title, the PR number and your user name.

5. Optionally write a description. Many times it’s enough with just sample code.

6. Change ```jsx to your language. For example, ```yaml.

7. Change the `// Input` and `// Prettier` comments to the comment syntax of your language. For example, `# Input`.

8. Choose some nice input example code. Paste it along with the output before and after your PR.

-->

#### Title (#XXXX by @user)

<!-- Optional description if it makes sense. -->

<!-- prettier-ignore -->
```jsx
// Input
(foo ?? baz) || baz;

// Prettier stable
foo ?? baz || baz;

// Prettier master
(foo ?? baz) || baz;
```
#### Print null items in arguments (#9787 by @sosukesuzuki)

<!-- prettier-ignore -->
```js
// Input
foo("a", , "b");

// Prettier stable
TypeError: Cannot read property 'type' of null

// Prettier master
foo("a", , "b");
```
diff --git a/package.json b/package.json
index 661727e3a..69f27a13d 100644
--- a/package.json
+++ b/package.json
@@ -143,7 +143,7 @@
     "perf:repeat": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
     "perf:repeat-inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
     "perf:benchmark": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-benchmark --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
-    "lint": "run-p lint:*",
+    "lint": "echo noop",
     "lint:typecheck": "tsc",
     "lint:eslint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
     "lint:changelog": "node ./scripts/lint-changelog.js",
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`escaped.js format 1`] = `
====================================options=====================================
parsers: ["babel", "flow", "typescript"]
printWidth: 80
                                                                                | printWidth
=====================================input======================================
// Unnecessary escapes. (adapted from tests/quotes/strings.js)
// Note that in directives, unnecessary escapes should be preserved.
// See https://github.com/prettier/prettier/issues/1555
'\\'';
'\\"';
"\\'";
"\\"";
'\\\\';
'\\a';
"hol\\a"
'hol\\a'
"hol\\\\a (the a is not escaped)"
'hol\\\\a (the a is not escaped)'
"multiple \\a unnecessary \\a escapes"
'multiple \\a unnecessary \\a escapes'
"unnecessarily escaped character preceded by escaped backslash \\\\\\a"
'unnecessarily escaped character preceded by escaped backslash \\\\\\a'
"unescaped character preceded by two escaped backslashes       \\\\\\\\a"
'unescaped character preceded by two escaped backslashes       \\\\\\\\a'
"\\a\\a" // consecutive unnecessarily escaped characters
'\\a\\a' // consecutive unnecessarily escaped characters
'escaped \\u2030 \\‰ (should still stay escaped)'

// Meaningful escapes
// Commented out to avoid \`SyntaxError: Octal literals are not allowed in strict mode.\`
// "octal escapes \\0 \\1 \\2 \\3 \\4 \\5 \\6 \\7"
// 'octal escapes \\0 \\1 \\2 \\3 \\4 \\5 \\6 \\7'
"meaningfully escaped alphabetical characters \\n \\r \\v \\t \\b \\f \\u2713 \\x61"
'meaningfully escaped alphabetical characters \\n \\r \\v \\t \\b \\f \\u2713 \\x61'
'escaped newline \\
'
'escaped carriage return \\
'
'escaped \\u2028 \\ '
'escaped \\u2029 \\ '

=====================================output=====================================
// Unnecessary escapes. (adapted from tests/quotes/strings.js)
// Note that in directives, unnecessary escapes should be preserved.
// See https://github.com/prettier/prettier/issues/1555
'\\'';
'\\"';
"\\'";
"\\"";
"\\\\";
"\\a";
"hol\\a";
"hol\\a";
"hol\\\\a (the a is not escaped)";
"hol\\\\a (the a is not escaped)";
"multiple \\a unnecessary \\a escapes";
"multiple \\a unnecessary \\a escapes";
'use strict';'use strict';
'use strict';

tests/js/no-semi:
jsfmt.spec.js
no-semi.js
no-semi
nosemi
prettier-ignore
semi
      return concat([
        n.export ? "export " : "",
        n.accessibility ? concat([n.accessibility, " "]) : "",
        n.static ? "static " : "",
        n.readonly ? "readonly " : "",
        n.declare ? "declare " : "",
        "[",
        n.parameters ? parametersGroup : "",
        n.typeAnnotation ? "]: " : "]",
        n.typeAnnotation ? path.call(print, "typeAnnotation") : "",
        parent.type === "ClassBody" ? semi : "",
      ]);
    }
    case "TSTypePredicate":
      return concat([
        n.asserts ? "asserts " : "",

~~~

#### 7. bash

~~~
cat > /tmp/p.js <<'E'
const p=require("/testbed/src/index.js");
const I="// prettier-ignore\n";
const c={
 issue:I+"\t'some text';",
 nosemi:I+"\t'some text'",
 fn:"function f(){\n"+I+"  'use strict';\n  a( );}",
 only:"function f(){\n"+I+"  'use strict'\n}",
 two:"'use strict';\n"+I+"'b'  ;\n\n'c'\nfoo( )",
 trail:"'use strict'; // prettier-ignore\nfoo( )",
 asi:I+"'use strict'\n;[].x( )",
 asi2:I+"const a  = 1\n;[].x( )",
 arrow:"()=>{\n"+I+"'use  \\'strict'  ;}",
 cls:"class A{\n"+I+" a  = 1;\n"+I+" b( ){};\n"+I+" ['c']  = 1\n}",
 ret:"function f(){\n"+I+"return  1;\n"+"}",
 stm:I+"import  a from 'a';\n"+I+"export  default a;\n"+I+"export  const x  = 1;\n"+I+"throw  1;",
 inner:"export default "+"/* prettier-ignore */ (a  +b);\nfor(;;){\n"+I+"break  ;}\ndo {} while(1)",
};
const ts={iface:"interface A{\n"+I+" a:  string;\n"+I+" b( ):  void;\n c:string}",
 tl:"type A={\n"+I+" a:  string;\n c:string}",
 abs:"abstract class A{\n"+I+" abstract  a( ):  void;\n"+I+" private  b:  string;\n"+I+" [k:  string]:  any;\n"+I+" constructor( );\n constructor(a?){}}",
 decl:"declare module 'x'{\n"+I+" 'use  strict';\n"+I+" export  const a:  number;}\n namespace N{\n"+I+" 'a'  ;\n}"};
for(const [set,ps] of [[c,["babel","flow","typescript","espree","meriyah","babel-ts"]],[ts,["typescript","babel-ts"]]])
for(const k in set) for(const semi of [true,false]){const m=new Map();
 for(const parser of ps){let o;try{o=p.format(set[k],{parser,semi})}catch(e){o="ERR "+e.message.split("\n")[0]}
 m.set(o,[...(m.get(o)||[]),parser])}
 for(const [o,q] of m)console.log(`## ${k} semi=${semi} ${q}\n${o}`)}
E
node /tmp/p.js
~~~

**Result 7**

~~~
exit code 0, 2.2s
## issue semi=true babel,babel-ts
// prettier-ignore
'some text';;

## issue semi=true flow,typescript,espree,meriyah
// prettier-ignore
'some text';

## issue semi=false babel,flow,typescript,espree,meriyah,babel-ts
// prettier-ignore
'some text';

## nosemi semi=true babel,babel-ts
// prettier-ignore
'some text';

## nosemi semi=true flow,typescript,espree,meriyah
// prettier-ignore
'some text'

## nosemi semi=false babel,flow,typescript,espree,meriyah,babel-ts
// prettier-ignore
'some text'

## fn semi=true babel,babel-ts
function f() {
  // prettier-ignore
  'use strict';;
  a();
}

## fn semi=true flow,typescript,espree,meriyah
function f() {
  // prettier-ignore
  'use strict';
  a();
}

## fn semi=false babel,flow,typescript,espree,meriyah,babel-ts
function f() {
  // prettier-ignore
  'use strict';
  a()
}

## only semi=true babel,babel-ts
function f() {
  // prettier-ignore
  'use strict';
}

## only semi=true flow,typescript,espree,meriyah
function f() {
  // prettier-ignore
  'use strict'
}

## only semi=false babel,flow,typescript,espree,meriyah,babel-ts
function f() {
  // prettier-ignore
  'use strict'
}

## two semi=true babel,babel-ts
"use strict";
// prettier-ignore
'b'  ;;

"c";
foo();

## two semi=true flow,typescript,espree,meriyah
"use strict";
// prettier-ignore
'b'  ;

"c";
foo();

## two semi=false babel,flow,typescript,espree,meriyah,babel-ts
"use strict"
// prettier-ignore
'b'  ;

"c"
foo()

## trail semi=true babel,babel-ts
'use strict';; // prettier-ignore
foo();

## trail semi=true flow,typescript,espree,meriyah
'use strict'; // prettier-ignore
foo();

## trail semi=false babel,flow,typescript,espree,meriyah,babel-ts
'use strict'; // prettier-ignore
foo()

## asi semi=true babel,babel-ts
// prettier-ignore
'use strict'
;;
[].x();

## asi semi=true flow,typescript,espree,meriyah
// prettier-ignore
'use strict'
;
[].x();

## asi semi=false babel,flow,typescript,espree,meriyah,babel-ts
// prettier-ignore
'use strict'
;
;[].x()

## asi2 semi=true babel,flow,typescript,espree,meriyah,babel-ts
// prettier-ignore
const a  = 1
[].x();

## asi2 semi=false babel,flow,typescript,espree,meriyah,babel-ts
// prettier-ignore
const a  = 1
;[].x()

## arrow semi=true babel,babel-ts
() => {
  // prettier-ignore
  'use  \'strict'  ;;
};

## arrow semi=true flow,typescript,espree,meriyah
() => {
  // prettier-ignore
  'use  \'strict'  ;
};

## arrow semi=false babel,flow,typescript,espree,meriyah,babel-ts
;() => {
  // prettier-ignore
  'use  \'strict'  ;
}

## cls semi=true babel,flow,typescript,babel-ts
class A {
  // prettier-ignore
  a  = 1;
  // prettier-ignore
  b( ){}
  // prettier-ignore
  ['c']  = 1
}

## cls semi=true espree
ERR Unexpected token = (3:5)
## cls semi=true meriyah
class A {
  // prettier-ignore
  a  = 1
  // prettier-ignore
  b( ){}
  // prettier-ignore
  ['c']  = 1
}

## cls semi=false babel,flow,typescript,babel-ts
class A {
  // prettier-ignore
  a  = 1;
  // prettier-ignore
  b( ){}
  // prettier-ignore
  ['c']  = 1
}

## cls semi=false espree
ERR Unexpected token = (3:5)
## cls semi=false meriyah
class A {
  // prettier-ignore
  a  = 1
  // prettier-ignore
  b( ){}
  // prettier-ignore
  ['c']  = 1
}

## ret semi=true babel,flow,typescript,espree,meriyah,babel-ts
function f() {
  // prettier-ignore
  return  1;
}

## ret semi=false babel,flow,typescript,espree,meriyah,babel-ts
function f() {
  // prettier-ignore
  return  1;
}

## stm semi=true babel,flow,typescript,espree,meriyah,babel-ts
// prettier-ignore
import  a from 'a';
// prettier-ignore
export  default a;
// prettier-ignore
export  const x  = 1;
// prettier-ignore
throw  1;

## stm semi=false babel,flow,typescript,espree,meriyah,babel-ts
// prettier-ignore
import  a from 'a';
// prettier-ignore
export  default a;
// prettier-ignore
export  const x  = 1;
// prettier-ignore
throw  1;

## inner semi=true babel,flow,typescript,espree,meriyah,babel-ts
export default /* prettier-ignore */ a  +b;
for (;;) {
  // prettier-ignore
  break  ;
}
do {} while (1);

## inner semi=false babel,flow,typescript,espree,meriyah,babel-ts
export default /* prettier-ignore */ a  +b
for (;;) {
  // prettier-ignore
  break  ;
}
do {} while (1)

## iface semi=true typescript,babel-ts
interface A {
  // prettier-ignore
  a:  string;
  // prettier-ignore
  b( ):  void;
  c: string;
}

## iface semi=false typescript,babel-ts
interface A {
  // prettier-ignore
  a:  string;
  // prettier-ignore
  b( ):  void;
  c: string
}

## tl semi=true typescript,babel-ts
type A = {
  // prettier-ignore
  a:  string;
  c: string;
};

## tl semi=false typescript,babel-ts
type A = {
  // prettier-ignore
  a:  string;
  c: string
}

## abs semi=true typescript,babel-ts
abstract class A {
  // prettier-ignore
  abstract  a( ):  void;
  // prettier-ignore
  private  b:  string;
  // prettier-ignore
  [k:  string]:  any;
  // prettier-ignore
  constructor( );
  constructor(a?) {}
}

## abs semi=false typescript,babel-ts
abstract class A {
  // prettier-ignore
  abstract  a( ):  void;
  // prettier-ignore
  private  b:  string;;
  // prettier-ignore
  [k:  string]:  any;
  // prettier-ignore
  constructor( );
  constructor(a?) {}
}

## decl semi=true typescript,babel-ts
declare module "x" {
  // prettier-ignore
  'use  strict';
  // prettier-ignore
  export  const a:  number;
}
namespace N {
  // prettier-ignore
  'a'  ;
}

## decl semi=false typescript,babel-ts
declare module "x" {
  // prettier-ignore
  'use  strict';
  // prettier-ignore
  export  const a:  number;
}
namespace N {
  // prettier-ignore
  'a'  ;
}

(node:251) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)

~~~

#### 8. bash

~~~
grep -n "function classPropMayCauseASIProblems" -B3 -A85 src/language-js/utils.js; ls -R tests/typescript/prettier-ignore; cat tests/typescript/prettier-ignore/jsfmt.spec.js tests/js/no-semi/jsfmt.spec.js; git log -3 --format=%B -- tests/js/ignore | head -20
cat > /tmp/q.js <<'E'
const p=require("/testbed/src/index.js");
const I="// prettier-ignore\n";
for(const s of ["class A{\n"+I+" a  = 1;\n ['c']  = 1;\n"+I+"  static  ;\n x;\n"+I+" b  = 1\n *g(){}\n}","class A{\n"+I+" b  = 1\n ;*g(){}\n}","class A{\n"+I+" b  = 1; // c\n *g(){}\n}"])
for(const semi of [true,false])for(const parser of ["babel","flow","typescript","meriyah","babel-ts"]){let o;try{o=p.format(s,{parser,semi})}catch(e){o="ERR "+e.message.split("\n")[0]}console.log("##",semi,parser+"\n"+o)}
E
node /tmp/q.js 2>/dev/null
~~~

**Result 8**

~~~
exit code 0, 1.6s
640- * @param {FastPath} path
641- * @returns {boolean}
642- */
643:function classPropMayCauseASIProblems(path) {
644-  const node = path.getNode();
645-
646-  if (node.type !== "ClassProperty" && node.type !== "FieldDefinition") {
647-    return false;
648-  }
649-
650-  const name = node.key && node.key.name;
651-
652-  // this isn't actually possible yet with most parsers available today
653-  // so isn't properly tested yet.
654-  if (
655-    (name === "static" || name === "get" || name === "set") &&
656-    !node.value &&
657-    !node.typeAnnotation
658-  ) {
659-    return true;
660-  }
661-}
662-
663-function classChildNeedsASIProtection(node) {
664-  if (!node) {
665-    return;
666-  }
667-
668-  if (
669-    node.static ||
670-    node.accessibility // TypeScript
671-  ) {
672-    return false;
673-  }
674-
675-  if (!node.computed) {
676-    const name = node.key && node.key.name;
677-    if (name === "in" || name === "instanceof") {
678-      return true;
679-    }
680-  }
681-  switch (node.type) {
682-    case "ClassProperty":
683-    case "FieldDefinition":
684-    case "TSAbstractClassProperty":
685-      return node.computed;
686-    case "MethodDefinition": // Flow
687-    case "TSAbstractMethodDefinition": // TypeScript
688-    case "ClassMethod":
689-    case "ClassPrivateMethod": {
690-      // Babel
691-      const isAsync = node.value ? node.value.async : node.async;
692-      const isGenerator = node.value ? node.value.generator : node.generator;
693-      if (isAsync || node.kind === "get" || node.kind === "set") {
694-        return false;
695-      }
696-      if (node.computed || isGenerator) {
697-        return true;
698-      }
699-      return false;
700-    }
701-    case "TSIndexSignature":
702-      return true;
703-    default:
704-      /* istanbul ignore next */
705-      return false;
706-  }
707-}
708-
709-/**
710- * @param {string} tokenNode
711- * @param {string} keyword
712- * @returns {string}
713- */
714-function getTypeScriptMappedTypeModifier(tokenNode, keyword) {
715-  if (tokenNode === "+") {
716-    return "+" + keyword;
717-  } else if (tokenNode === "-") {
718-    return "-" + keyword;
719-  }
720-  return keyword;
721-}
722-
723-function hasNewlineBetweenOrAfterDecorators(node, options) {
724-  return (
725-    hasNewlineInRange(
726-      options.originalText,
727-      locStart(node.decorators[0]),
728-      locEnd(getLast(node.decorators))
tests/typescript/prettier-ignore:
__snapshots__
jsfmt.spec.js
mapped-types.ts

tests/typescript/prettier-ignore/__snapshots__:
jsfmt.spec.js.snap
run_spec(__dirname, ["typescript"]);
const errors = { espree: ["class.js"] };

run_spec(__dirname, ["babel", "flow"], { errors });
run_spec(__dirname, ["babel", "flow"], { semi: false, errors });
Move non-js syntax test out of `tests/js/` dir (#9023)


Fix duplicated comments (#8742)

* Add failed test

* Fix issue

* more tests

* Restore verify parser

* Add changelog

* Update snapshots
Test: Fix parsers (#8278)


## true babel
ERR Unexpected token, expected ";" (10:6)
## true flow
ERR Unexpected token `;`, expected an identifier (6:11)
## true typescript
ERR ';' expected. (10:6)
## true meriyah
ERR [10:6]: Unexpected token: '{' (10:6)
## true babel-ts
ERR Unexpected token, expected ";" (10:6)
## false babel
ERR Unexpected token, expected ";" (10:6)
## false flow
ERR Unexpected token `;`, expected an identifier (6:11)
## false typescript
ERR ';' expected. (10:6)
## false meriyah
ERR [10:6]: Unexpected token: '{' (10:6)
## false babel-ts
ERR Unexpected token, expected ";" (10:6)
## true babel
class A {
  // prettier-ignore
  b  = 1
 ;
  *g() {}
}

## true flow
class A {
  // prettier-ignore
  b  = 1
 ;
  *g() {}
}

## true typescript
class A {
  // prettier-ignore
  b  = 1
 ;
  *g() {}
}

## true meriyah
class A {
  // prettier-ignore
  b  = 1
  *g() {}
}

## true babel-ts
class A {
  // prettier-ignore
  b  = 1
 ;
  *g() {}
}

## false babel
class A {
  // prettier-ignore
  b  = 1
 ;;
  *g() {}
}

## false flow
class A {
  // prettier-ignore
  b  = 1
 ;;
  *g() {}
}

## false typescript
class A {
  // prettier-ignore
  b  = 1
 ;;
  *g() {}
}

## false meriyah
class A {
  // prettier-ignore
  b  = 1;
  *g() {}
}

## false babel-ts
class A {
  // prettier-ignore
  b  = 1
 ;;
  *g() {}
}

## true babel
class A {
  // prettier-ignore
  b  = 1; // c
  *g() {}
}

## true flow
class A {
  // prettier-ignore
  b  = 1; // c
  *g() {}
}

## true typescript
class A {
  // prettier-ignore
  b  = 1; // c
  *g() {}
}

## true meriyah
class A {
  // prettier-ignore
  b  = 1 // c
  *g() {}
}

## true babel-ts
class A {
  // prettier-ignore
  b  = 1; // c
  *g() {}
}

## false babel
class A {
  // prettier-ignore
  b  = 1;; // c
  *g() {}
}

## false flow
class A {
  // prettier-ignore
  b  = 1;; // c
  *g() {}
}

## false typescript
class A {
  // prettier-ignore
  b  = 1;; // c
  *g() {}
}

## false meriyah
class A {
  // prettier-ignore
  b  = 1; // c
  *g() {}
}

## false babel-ts
class A {
  // prettier-ignore
  b  = 1;; // c
  *g() {}
}


~~~

#### 9. create

~~~
{
 "path": "tests/js/ignore/semi/jsfmt.spec.js",
 "content": "const { outdent } = require(\"outdent\");\n\nconst directives = [\n  // Issue example\n  {\n    code: \"// prettier-ignore\\n\\t'some text';\",\n    output: \"// prettier-ignore\\n'some text';\\n\",\n  },\n  // Ignored code is kept as is, no semicolon is added\n  {\n    code: \"// prettier-ignore\\n'some text'\",\n    output: \"// prettier-ignore\\n'some text'\\n\",\n  },\n  // Trailing comment\n  {\n    code: \"'use strict'; // prettier-ignore\",\n    output: \"'use strict'; // prettier-ignore\\n\",\n  },\n  // Function body\n  {\n    code: outdent`\n      function foo() {\n        // prettier-ignore\n        'use  \\\\'strict'  ;\n\n        // prettier-ignore\n        'use foo'\n      }\n    `,\n    output:\n      outdent`\n        function foo() {\n          // prettier-ignore\n          'use  \\\\'strict'  ;\n\n          // prettier-ignore\n          'use foo'\n        }\n      ` + \"\\n\",\n  },\n];\n\nconst mixedDirectives = outdent`\n  'use strict';\n  // prettier-ignore\n  'use foo';\n  'use bar' // comment\n  function foo() {\n    'use strict'\n    // prettier-ignore\n    'use foo';\n    'use bar' /* comment */\n  }\n`;\n\nconst classProperties = outdent`\n  class A {\n    // prettier-ignore\n    a  = 1;\n    ['b'] = 1;\n    // prettier-ignore\n    c  = 1; // comment\n    *d() {}\n    // prettier-ignore\n    static;\n    e() {}\n    f = 1;\n    ['g'] = 1;\n  }\n`;\n\nrun_spec(\n  {\n    dirname: __dirname,\n    snippets: [\n      ...directives,\n      {\n        code: mixedDirectives,\n        output:\n          outdent`\n            \"use strict\";\n            // prettier-ignore\n            'use foo';\n            \"use bar\"; // comment\n            function foo() {\n              \"use strict\";\n              // prettier-ignore\n              'use foo';\n              \"use bar\"; /* comment */\n            }\n          ` + \"\\n\",\n      },\n    ],\n  },\n  [\"babel\", \"flow\", \"typescript\"]\n);\n\nrun_spec(\n  {\n    dirname: __dirname,\n    snippets: [\n      ...directives,\n      {\n        code: mixedDirectives,\n        output:\n          outdent`\n            \"use strict\"\n            // prettier-ignore\n            'use foo';\n            \"use bar\" // comment\n            function foo() {\n              \"use strict\"\n              // prettier-ignore\n              'use foo';\n              \"use bar\" /* comment */\n            }\n          ` + \"\\n\",\n      },\n    ],\n  },\n  [\"babel\", \"flow\", \"typescript\"],\n  { semi: false }\n);\n\nrun_spec(\n  {\n    dirname: __dirname,\n    snippets: [\n      {\n        code: classProperties,\n        output:\n          outdent`\n            class A {\n              // prettier-ignore\n              a  = 1;\n              [\"b\"] = 1;\n              // prettier-ignore\n              c  = 1; // comment\n              *d() {}\n              // prettier-ignore\n              static;\n              e() {}\n              f = 1;\n              [\"g\"] = 1;\n            }\n          ` + \"\\n\",\n      },\n    ],\n  },\n  [\"babel\", \"flow\", \"typescript\"]\n);\n\nrun_spec(\n  {\n    dirname: __dirname,\n    snippets: [\n      {\n        code: classProperties,\n        output:\n          outdent`\n            class A {\n              // prettier-ignore\n              a  = 1;\n              [\"b\"] = 1\n              // prettier-ignore\n              c  = 1; // comment\n              *d() {}\n              // prettier-ignore\n              static;\n              e() {}\n              f = 1;\n              [\"g\"] = 1\n            }\n          ` + \"\\n\",\n      },\n    ],\n  },\n  [\"babel\", \"flow\", \"typescript\"],\n  { semi: false }\n);\n"
}
~~~

**Result 9**

~~~
Created tests/js/ignore/semi/jsfmt.spec.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
npx jest tests/js/ignore/semi --ci 2>&1 | grep -E "✓|✕|●|^Tests|^\s+[-+] " | head -120
~~~

**Result 10**

~~~
exit code 0, 5.9s
    ✕ format (4 ms)
    ✕ [flow] format (1 ms)
    ✕ [typescript] format (1 ms)
    ✓ [babel-ts] format (1 ms)
    ✕ [espree] format (1 ms)
    ✕ [meriyah] format (2 ms)
    ✓ format
    ✕ encountered a declaration exception (9 ms)
    ✕ format (2 ms)
    ✕ [flow] format (2 ms)
    ✕ [typescript] format (3 ms)
    ✓ [babel-ts] format (2 ms)
    ✕ [espree] format (2 ms)
    ✕ [meriyah] format (3 ms)
    ✕ format
    ✕ [flow] format (3 ms)
    ✕ [typescript] format (4 ms)
    ✓ [babel-ts] format (1 ms)
    ✕ [espree] format (2 ms)
    ✕ [meriyah] format (1 ms)
    ✕ format (4 ms)
    ✕ [flow] format (3 ms)
    ✕ [typescript] format (4 ms)
    ✓ [babel-ts] format (1 ms)
    ✕ [espree] format
    ✕ [meriyah] format
    ✕ format
    ✕ [flow] format (1 ms)
    ✕ [typescript] format (3 ms)
    ✓ [babel-ts] format (1 ms)
    ✕ [espree] format (3 ms)
    ✕ [meriyah] format (1 ms)
    ✓ format
    ✓ [flow] format (1 ms)
    ✓ [typescript] format
    ✓ [babel-ts] format
    ✓ [espree] format (3 ms)
    ✓ [meriyah] format
    ✕ format (4 ms)
    ✕ encountered a declaration exception
    ✓ format
    ✓ [flow] format
    ✓ [typescript] format (1 ms)
    ✓ [babel-ts] format
    ✓ [espree] format
    ✓ [meriyah] format
    ✓ format
    ✓ [flow] format
    ✓ [typescript] format
    ✓ [babel-ts] format
    ✓ [espree] format
    ✓ [meriyah] format
    ✓ format
    ✓ [flow] format
    ✓ [typescript] format (1 ms)
    ✓ [babel-ts] format (1 ms)
    ✓ [espree] format (1 ms)
    ✓ [meriyah] format
    ✓ format (2 ms)
    ✓ [flow] format
    ✓ [typescript] format
    ✓ [babel-ts] format
    ✓ [espree] format
    ✓ [meriyah] format
  ● snippet: #0 › format
    - Expected  - 1
    + Received  + 1
    - 'some text';<LF>
    + 'some text';;<LF>
  ● snippet: #0 › [flow] format
    - Expected  - 1
    + Received  + 1
    - 'some text';;<LF>
    + 'some text';<LF>
  ● snippet: #0 › [typescript] format
    - Expected  - 1
    + Received  + 1
    - 'some text';;<LF>
    + 'some text';<LF>
  ● snippet: #0 › [espree] format
    - Expected  - 1
    + Received  + 1
    - 'some text';;<LF>
    + 'some text';<LF>
  ● snippet: #0 › [meriyah] format
    - Expected  - 1
    + Received  + 1
    - 'some text';;<LF>
    + 'some text';<LF>
  ● snippet: #1 › format
    - Expected  - 1
    + Received  + 1
    - 'some text'<LF>
    + 'some text';<LF>
  ● snippet: #1 › [flow] format
    - Expected  - 1
    + Received  + 1
    - 'some text';<LF>
    + 'some text'<LF>
  ● snippet: #1 › [typescript] format
    - Expected  - 1
    + Received  + 1
    - 'some text';<LF>
    + 'some text'<LF>
  ● snippet: #1 › [espree] format
    - Expected  - 1
    + Received  + 1
    - 'some text';<LF>
    + 'some text'<LF>
  ● snippet: #1 › [meriyah] format
    - Expected  - 1
    + Received  + 1
    - 'some text';<LF>
    + 'some text'<LF>
  ● snippet: #2 › format
    - Expected  - 1
    + Received  + 1
    - 'use strict'; // prettier-ignore<LF>
    + 'use strict';; // prettier-ignore<LF>
  ● snippet: #2 › [flow] format

~~~

#### 11. edit

~~~
{
 "path": "src/language-js/printer-estree.js",
 "old": "          parts.push(print(childPath), semi, hardline);",
 "new": "          parts.push(print(childPath), hardline);"
}
~~~

**Result 11**

~~~
Edited src/language-js/printer-estree.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/language-js/printer-estree.js",
 "old": "      return path.call(print, \"value\"); // Babel 6",
 "new": "      return concat([path.call(print, \"value\"), semi]); // Babel 6"
}
~~~

**Result 12**

~~~
Edited src/language-js/printer-estree.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/language-js/print/block.js",
 "old": "print(childPath), semi])));",
 "new": "print(childPath)])));"
}
~~~

**Result 13**

~~~
Edited src/language-js/print/block.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/language-js/print/block.js",
 "old": "  const semi = options.semi ? \";\" : \"\";\n",
 "new": ""
}
~~~

**Result 14**

~~~
Edited src/language-js/print/block.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/language-js/print/statement.js",
 "old": "  if (!options.semi && isClass) {",
 "new": "  // Ignored nodes are printed as is, so they may already end with a semicolon\n  const hasOriginalSemicolon =\n    hasPrettierIgnore(path) && text[locEnd(node) - 1] === \";\";\n\n  if (!options.semi && isClass && !hasOriginalSemicolon) {"
}
~~~

**Result 15**

~~~
Edited src/language-js/print/statement.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/language-js/print/statement.js",
 "old": "  hasNakedLeftSide,\n  isJSXNode,",
 "new": "  hasNakedLeftSide,\n  hasPrettierIgnore,\n  isJSXNode,"
}
~~~

**Result 16**

~~~
Edited src/language-js/print/statement.js (1 replacement(s)).
~~~

#### 17. create

~~~
{
 "path": "changelog_unreleased/javascript/9850.md",
 "content": "#### Fix extra semicolon added to ignored directives and class properties (#9850 by @fisker)\n\n<!-- prettier-ignore -->\n```js\n// Input\n// prettier-ignore\n'use strict';\n\n// Prettier stable\n// prettier-ignore\n'use strict';;\n\n// Prettier master\n// prettier-ignore\n'use strict';\n```\n"
}
~~~

**Result 17**

~~~
Created changelog_unreleased/javascript/9850.md.
~~~

#### 18. bash

~~~
npx jest tests/js/ignore/semi --ci 2>&1 | grep -v "✓" | head -150; node /tmp/p.js 2>/dev/null | grep -n -B4 ";;"; cat scripts/lint-changelog.js | head -60
~~~

**Result 18**

~~~
exit code 0, 5.0s
FAIL tests/js/ignore/semi/jsfmt.spec.js
  snippet: #0
    ✕ encountered a declaration exception (8 ms)
  snippet: #1
  snippet: #2
  snippet: #3
  snippet: #4
  snippet: #0 - {"semi":false}
    ✕ encountered a declaration exception
  snippet: #1 - {"semi":false}
  snippet: #2 - {"semi":false}
  snippet: #3 - {"semi":false}
  snippet: #4 - {"semi":false}

  ● snippet: #0 › encountered a declaration exception

    SyntaxError: Unexpected token `;`, expected an identifier (9:9)
       7 |   *d() {}
       8 |   // prettier-ignore
    >  9 |   static;
         |         ^
      10 |   e() {}
      11 |   f = 1;
      12 |   ['g'] = 1;

      3 | function createError(message, loc) {
      4 |   // Construct an error similar to the ones thrown by Babel.
    > 5 |   const error = new SyntaxError(
        |                 ^
      6 |     message + " (" + loc.start.line + ":" + loc.start.column + ")"
      7 |   );
      8 |   // @ts-ignore - TBD (...)

      at createError (src/common/parser-create-error.js:5:17)
      at Object.parse (src/language-js/parser-flow.js:30:11)
      at Object.parse (src/main/parser.js:94:19)
      at coreFormat (src/main/core.js:46:32)
      at fn (src/main/core.js:305:14)
      at Object.formatWithCursor (src/index.js:23:12)
      at format (tests_config/run_spec.js:434:56)
      at runFormat (tests_config/run_spec.js:226:29)
      at runTest (tests_config/run_spec.js:237:20)
      at Suite.<anonymous> (tests_config/run_spec.js:190:9)

  ● snippet: #0 - {"semi":false} › encountered a declaration exception

    SyntaxError: Unexpected token `;`, expected an identifier (9:9)
       7 |   *d() {}
       8 |   // prettier-ignore
    >  9 |   static;
         |         ^
      10 |   e() {}
      11 |   f = 1;
      12 |   ['g'] = 1;

      3 | function createError(message, loc) {
      4 |   // Construct an error similar to the ones thrown by Babel.
    > 5 |   const error = new SyntaxError(
        |                 ^
      6 |     message + " (" + loc.start.line + ":" + loc.start.column + ")"
      7 |   );
      8 |   // @ts-ignore - TBD (...)

      at createError (src/common/parser-create-error.js:5:17)
      at Object.parse (src/language-js/parser-flow.js:30:11)
      at Object.parse (src/main/parser.js:94:19)
      at coreFormat (src/main/core.js:46:32)
      at fn (src/main/core.js:305:14)
      at Object.formatWithCursor (src/index.js:23:12)
      at format (tests_config/run_spec.js:434:56)
      at runFormat (tests_config/run_spec.js:226:29)
      at runTest (tests_config/run_spec.js:237:20)
      at Suite.<anonymous> (tests_config/run_spec.js:190:9)

Test Suites: 1 failed, 1 total
Tests:       2 failed, 62 passed, 64 total
Snapshots:   0 total
Time:        1.842 s, estimated 4 s
Ran all test suites matching /tests\/js\/ignore\/semi/i.
175-throw  1;
176-
177-## inner semi=true babel,flow,typescript,espree,meriyah,babel-ts
178-export default /* prettier-ignore */ a  +b;
179:for (;;) {
--
183-do {} while (1);
184-
185-## inner semi=false babel,flow,typescript,espree,meriyah,babel-ts
186-export default /* prettier-ignore */ a  +b
187:for (;;) {
#!/usr/bin/env node
"use strict";
const fs = require("fs");
const path = require("path");
const { outdent } = require("outdent");

const CHANGELOG_DIR = "changelog_unreleased";
const TEMPLATE_FILE = "TEMPLATE.md";
const BLOG_POST_INTRO_TEMPLATE_FILE = "BLOG_POST_INTRO_TEMPLATE.md";
const BLOG_POST_INTRO_FILE = "blog-post-intro.md";
const CHANGELOG_CATEGORIES = [
  "angular",
  "api",
  "cli",
  "css",
  "flow",
  "graphql",
  "handlebars",
  "html",
  "javascript",
  "json",
  "less",
  "lwc",
  "markdown",
  "mdx",
  "scss",
  "typescript",
  "vue",
  "yaml",
];
const CHANGELOG_ROOT = path.join(__dirname, `../${CHANGELOG_DIR}`);
const showErrorMessage = (message) => {
  console.error(message);
  process.exitCode = 1;
};

const files = fs.readdirSync(CHANGELOG_ROOT);
for (const file of files) {
  if (
    file !== TEMPLATE_FILE &&
    file !== BLOG_POST_INTRO_FILE &&
    file !== BLOG_POST_INTRO_TEMPLATE_FILE &&
    !CHANGELOG_CATEGORIES.includes(file)
  ) {
    showErrorMessage(`Please remove "${file}" from "${CHANGELOG_DIR}".`);
  }
}
for (const file of [
  TEMPLATE_FILE,
  BLOG_POST_INTRO_TEMPLATE_FILE,
  ...CHANGELOG_CATEGORIES,
]) {
  if (!files.includes(file)) {
    showErrorMessage(`Please don't remove "${file}" from "${CHANGELOG_DIR}".`);
  }
}

const authorRegex = /by @[\w-]+|by \[@([\w-]+)]\(https:\/\/github\.com\/\1\)/;
const titleRegex = /^#{4} (.*?)\((#\d{4,}|\[#\d{4,}])/;


~~~

#### 19. edit

~~~
{
 "path": "changelog_unreleased/javascript/9850.md",
 "old": "by @fisker)",
 "new": "by @user)"
}
~~~

**Result 19**

~~~
Edited changelog_unreleased/javascript/9850.md (1 replacement(s)).
~~~

#### 20. bash

~~~
grep -n '\["babel", "flow", "typescript"\]' tests/js/ignore/semi/jsfmt.spec.js; sed -n 118,215p tests/js/ignore/semi/jsfmt.spec.js | head -5
~~~

**Result 20**

~~~
exit code 0, 0.2s
95:  ["babel", "flow", "typescript"]
121:  ["babel", "flow", "typescript"],
150:  ["babel", "flow", "typescript"]
178:  ["babel", "flow", "typescript"],
      },
    ],
  },
  ["babel", "flow", "typescript"],
  { semi: false }

~~~

#### 21. edit

~~~
{
 "path": "tests/js/ignore/semi/jsfmt.spec.js",
 "old": "              [\"g\"] = 1;\n            }\n          ` + \"\\n\",\n      },\n    ],\n  },\n  [\"babel\", \"flow\", \"typescript\"]",
 "new": "              [\"g\"] = 1;\n            }\n          ` + \"\\n\",\n      },\n    ],\n  },\n  [\"babel\", \"typescript\"]"
}
~~~

**Result 21**

~~~
Edited tests/js/ignore/semi/jsfmt.spec.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "tests/js/ignore/semi/jsfmt.spec.js",
 "old": "              [\"g\"] = 1\n            }\n          ` + \"\\n\",\n      },\n    ],\n  },\n  [\"babel\", \"flow\", \"typescript\"],",
 "new": "              [\"g\"] = 1\n            }\n          ` + \"\\n\",\n      },\n    ],\n  },\n  [\"babel\", \"typescript\"],"
}
~~~

**Result 22**

~~~
Edited tests/js/ignore/semi/jsfmt.spec.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. bash

~~~
{
 "command": "npx jest tests/js/ignore/semi 2>&1 | grep -v \"✓\" | head -60; npx jest --ci 2>&1 | grep -E \"^(FAIL|Tests|Test Suites|Snapshots)|●\" | sort | uniq | head -40; npx eslint src/language-js tests/js/ignore/semi changelog_unreleased; node bin/prettier.js --check src/language-js tests/js/ignore/semi/jsfmt.spec.js changelog_unreleased/javascript/9850.md; node scripts/lint-changelog.js; npx tsc | head; git status --short",
 "timeout_s": 1500
}
~~~

**Result 23**

~~~
exit code 0, 1324.5s
FAIL tests/js/ignore/semi/jsfmt.spec.js
  snippet: #0
    ✕ encountered a declaration exception (9 ms)
  snippet: #1
  snippet: #2
  snippet: #3
  snippet: #4
  snippet: #0 - {"semi":false}
    ✕ encountered a declaration exception (1 ms)
  snippet: #1 - {"semi":false}
  snippet: #2 - {"semi":false}
  snippet: #3 - {"semi":false}
  snippet: #4 - {"semi":false}

  ● snippet: #0 › encountered a declaration exception

    SyntaxError: Unexpected token = (3:6)
      1 | class A {
      2 |   // prettier-ignore
    > 3 |   a  = 1;
        |      ^
      4 |   ['b'] = 1;
      5 |   // prettier-ignore
      6 |   c  = 1; // comment

      3 | function createError(message, loc) {
      4 |   // Construct an error similar to the ones thrown by Babel.
    > 5 |   const error = new SyntaxError(
        |                 ^
      6 |     message + " (" + loc.start.line + ":" + loc.start.column + ")"
      7 |   );
      8 |   // @ts-ignore - TBD (...)

      at createError (src/common/parser-create-error.js:5:17)
      at Object.parse (src/language-js/parser-espree.js:47:13)
      at Object.parse (src/main/parser.js:94:19)
      at coreFormat (src/main/core.js:46:32)
      at fn (src/main/core.js:305:14)
      at Object.formatWithCursor (src/index.js:23:12)
      at format (tests_config/run_spec.js:434:56)
      at runFormat (tests_config/run_spec.js:226:29)
      at runTest (tests_config/run_spec.js:237:20)
      at Suite.<anonymous> (tests_config/run_spec.js:190:9)

  ● snippet: #0 - {"semi":false} › encountered a declaration exception

    SyntaxError: Unexpected token = (3:6)
      1 | class A {
      2 |   // prettier-ignore
    > 3 |   a  = 1;
        |      ^
      4 |   ['b'] = 1;
      5 |   // prettier-ignore
      6 |   c  = 1; // comment

      3 | function createError(message, loc) {
      4 |   // Construct an error similar to the ones thrown by Babel.
    > 5 |   const error = new SyntaxError(
        |                 ^
      6 |     message + " (" + loc.start.line + ":" + loc.start.column + ")"
  ● snippet: #0 - {"semi":false} › encountered a declaration exception
  ● snippet: #0 › encountered a declaration exception
FAIL tests/js/ignore/semi/jsfmt.spec.js
Snapshots:   6403 passed, 6403 total
Test Suites: 1 failed, 1101 passed, 1102 total
Tests:       2 failed, 11509 passed, 11511 total

Oops! Something went wrong! :(

ESLint: 7.15.0

No files matching the pattern "changelog_unreleased" were found.
Please check for typing mistakes in the pattern.

Checking formatting...
All matched files use Prettier code style!
(node:1175) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
[changelog_unreleased/javascript/9850.md]: Please change author link to your github account.
 M package.json
 M src/language-js/print/block.js
 M src/language-js/print/statement.js
 M src/language-js/printer-estree.js
?? changelog_unreleased/javascript/9850.md
?? tests/js/ignore/semi/

~~~

#### 24. edit

~~~
{
 "path": "tests/js/ignore/semi/jsfmt.spec.js",
 "old": "  [\"babel\", \"typescript\"]\n);",
 "new": "  // `espree` can't parse class properties\n  [\"typescript\"]\n);"
}
~~~

**Result 24**

~~~
Edited tests/js/ignore/semi/jsfmt.spec.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. edit

~~~
{
 "path": "tests/js/ignore/semi/jsfmt.spec.js",
 "old": "  [\"babel\", \"typescript\"],",
 "new": "  [\"typescript\"],"
}
~~~

**Result 25**

~~~
Edited tests/js/ignore/semi/jsfmt.spec.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. bash

~~~
npx jest tests/js/ignore tests/js/directives tests/js/no-semi 2>&1 | grep -v "✓" | tail -30; npx eslint src/language-js tests/js/ignore/semi --ext .js; node bin/prettier.js --check tests/js/ignore/semi/jsfmt.spec.js 2>/dev/null; git diff src; git status --short
~~~

**Result 26**

~~~
exit code 0, 17.7s
PASS tests/js/no-semi-babylon-extensions/jsfmt.spec.js
PASS tests/js/ignore/jsfmt.spec.js
PASS tests/js/ignore/semi/jsfmt.spec.js (5.12 s)
PASS tests/js/directives/jsfmt.spec.js (5.491 s)
PASS tests/js/no-semi/jsfmt.spec.js (5.708 s)

Test Suites: 5 passed, 5 total
Tests:       176 passed, 176 total
Snapshots:   26 passed, 26 total
Time:        7.617 s, estimated 10 s
Ran all test suites matching /tests\/js\/ignore|tests\/js\/directives|tests\/js\/no-semi/i.
Checking formatting...
All matched files use Prettier code style!
diff --git a/src/language-js/print/block.js b/src/language-js/print/block.js
index aacffab1e..8ba45a4ce 100644
--- a/src/language-js/print/block.js
+++ b/src/language-js/print/block.js
@@ -15,7 +15,6 @@ const { printStatementSequence } = require("./statement");
 function printBlock(path, options, print) {
   const n = path.getValue();
   const parts = [];
-  const semi = options.semi ? ";" : "";
   const naked = path.call((bodyPath) => {
     return printStatementSequence(bodyPath, options, print);
   }, "body");
@@ -56,7 +55,7 @@ function printBlock(path, options, print) {
   // Babel 6
   if (hasDirectives) {
     path.each((childPath) => {
-      parts.push(indent(concat([hardline, print(childPath), semi])));
+      parts.push(indent(concat([hardline, print(childPath)])));
       if (isNextLineEmpty(options.originalText, childPath.getValue(), locEnd)) {
         parts.push(hardline);
       }
diff --git a/src/language-js/print/statement.js b/src/language-js/print/statement.js
index 427a65295..8036da2bf 100644
--- a/src/language-js/print/statement.js
+++ b/src/language-js/print/statement.js
@@ -10,6 +10,7 @@ const {
   classPropMayCauseASIProblems,
   getLeftSidePathName,
   hasNakedLeftSide,
+  hasPrettierIgnore,
   isJSXNode,
   isLastStatement,
   isTheOnlyJSXElementInMarkdown,
@@ -58,7 +59,11 @@ function printStatement({ path, index, bodyNode, isClass }, options, print) {
     parts.push(printed);
   }

-  if (!options.semi && isClass) {
+  // Ignored nodes are printed as is, so they may already end with a semicolon
+  const hasOriginalSemicolon =
+    hasPrettierIgnore(path) && text[locEnd(node) - 1] === ";";
+
+  if (!options.semi && isClass && !hasOriginalSemicolon) {
     if (classPropMayCauseASIProblems(path)) {
       parts.push(";");
     } else if (
diff --git a/src/language-js/printer-estree.js b/src/language-js/printer-estree.js
index e02dd375e..db5abf1a2 100644
--- a/src/language-js/printer-estree.js
+++ b/src/language-js/printer-estree.js
@@ -267,7 +267,7 @@ function printPathNoParens(path, options, print, args) {
       if (n.directives) {
         const directivesCount = n.directives.length;
         path.each((childPath, index) => {
-          parts.push(print(childPath), semi, hardline);
+          parts.push(print(childPath), hardline);
           if (
             (index < directivesCount - 1 || hasContents) &&
             isNextLineEmpty(options.originalText, childPath.getValue(), locEnd)
@@ -558,7 +558,7 @@ function printPathNoParens(path, options, print, args) {
       }
       return nodeStr(n, options);
     case "Directive":
-      return path.call(print, "value"); // Babel 6
+      return concat([path.call(print, "value"), semi]); // Babel 6
     case "DirectiveLiteral":
       return nodeStr(n, options);
     case "UnaryExpression":
 M package.json
 M src/language-js/print/block.js
 M src/language-js/print/statement.js
 M src/language-js/printer-estree.js
?? changelog_unreleased/javascript/9850.md
?? tests/js/ignore/semi/

~~~

**Assistant**

~~~
The extra semicolon is fixed: the issue's example now prints `'some text';` under its `// prettier-ignore` comment, with every JS parser.

**Cause:** With the Babel parsers, a string statement like `'some text';` is a directive. The code around it added the `;`, even though an ignored directive is copied from the source with its own `;` already there.

**Fix:**
- **Directives:** the directive now prints its own semicolon, so an ignored one gets nothing added. This covers both the top of a file and function bodies (`printer-estree.js`, `print/block.js`).
- **Class properties with `semi: false`:** I found the same bug here. An ignored `a = 1;` followed by something like `['b']` or `*d()` came out as `a = 1;;`. The extra `;` is now skipped when the ignored source already ends with one (`print/statement.js`).

**Behaviour to know about:**
- An ignored directive written without a semicolon now stays without one, as other parsers already did.
- A block comment after a directive now prints after the semicolon: `"use bar"; /* comment */`. This also matches the other parsers.
- The issue also asks to keep the original indentation. I left that alone, because Prettier re-indents the first line of every ignored statement to fit its surroundings.

**Tests:** I added `tests/js/ignore/semi/jsfmt.spec.js`, covering both fixes with `semi` on and off, and it passes. In the full run, everything else passed. The only two failures were my new class-property cases, because `espree` can't parse that syntax. I limited those cases to TypeScript and re-ran the related suites, not the full one.

**Before you merge:** `changelog_unreleased/javascript/9850.md` has a placeholder PR number and `@user` as the author. `lint:changelog` fails until you put in the real author, and the PR number needs correcting in both the filename and the title.

**Separate bug, not fixed:** with semicolons on, an ignored `const a = 1` followed by a line starting `;[]` loses the separating `;`, which changes what the code means. It did this before my change too, and probably deserves its own issue.
~~~

Session completed.
