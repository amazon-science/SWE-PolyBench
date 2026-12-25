# prettier__prettier-6604

Local evaluation result: resolved.

Submitted patch SHA-256: `45d4e07c78b88e75e94395a079ea0fbc07909318c1b763b1ab999ec5b409e837`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "TSParenthesizedType\|ParenthesizedType" src tests --include=*.js --include=*.ts -l; grep -rn "ParenthesizedType" src; ls tests | grep -i "typescript\|paren"; ls changelog_unreleased 2>/dev/null; head -60 CHANGELOG.unreleased.md; grep -n '"scripts"' -A25 package.json
~~~

**Result 1**

~~~
exit code 0, 0.5s
affa24ce Bump codemirror-graphql from 0.9.0 to 0.11.1 in /website (#6615)
6b1e0b29 Bump concurrently from 4.1.2 to 5.0.0 in /website (#6614)
64b036f8 Bump react-dom from 16.10.1 to 16.10.2 in /website (#6613)
 M package.json
src/language-js/clean.js
src/language-js/printer-estree.js
src/language-js/needs-parens.js
src/language-js/clean.js:63:  // (TypeScript) bypass TSParenthesizedType
src/language-js/clean.js:64:  if (ast.type === "TSParenthesizedType") {
src/language-js/printer-estree.js:2827:          (parent.type === "TSParenthesizedType" &&
src/language-js/printer-estree.js:2834:            greatGrandParent.type === "TSParenthesizedType" &&
src/language-js/printer-estree.js:3171:    case "TSParenthesizedType": {
src/language-js/needs-parens.js:383:    case "TSParenthesizedType": {
src/language-js/needs-parens.js:404:          parent.type === "TSParenthesizedType" ||
src/language-js/needs-parens.js:411:      // Delegate to inner TSParenthesizedType
src/language-js/needs-parens.js:413:        node.typeAnnotation.type === "TSParenthesizedType" &&
src/language-js/needs-parens.js:790:  return node.type === "TSParenthesizedType"
css_parens
empty_paren_comment
flow_function_parentheses
no-semi-typescript
quote_props_typescript
typescript
typescript_ambient
typescript_argument_expansion
typescript_array
typescript_arrow
typescript_as
typescript_bigint
typescript_cast
typescript_class
typescript_comments
typescript_conditional_types
typescript_declare
typescript_decorators
typescript_definite
typescript_destructuring
typescript_enum
typescript_export
typescript_function_type
typescript_generic
typescript_import_require
typescript_import_type
typescript_index_signature
typescript_interface
typescript_keyof
typescript_keywords
typescript_method
typescript_module
typescript_never
typescript_new
typescript_non_null
typescript_nosemi
typescript_optional_type
typescript_readonly
typescript_rest
typescript_rest_type
typescript_semi
typescript_symbol
typescript_trailing_comma
typescript_tsx
typescript_tuple
typescript_typeparams
typescript_union
typescript_unique_symbol
typescript_unknown
<!--

NOTE: Don't forget to add a link to your GitHub profile and the PR in the end of the file.

Format:

#### Category: Title ([#PR] by [@user])

Description

```
// Input
Code Sample

// Output (Prettier stable)
Code Sample

// Output (Prettier master)
Code Sample
```

Details:

  Description: optional if the `Title` is enough to explain everything.

Examples:

#### TypeScript: Correctly handle `//` in TSX ([#5728] by [@JamesHenry])

Previously, putting `//` as a child of a JSX element in TypeScript led to an error
because it was interpreted as a comment. Prettier master fixes this issue.

<!-- prettier-ignore --\>
```js
// Input
const link = <a href="example.com">http://example.com</a>

// Output (Prettier stable)
// Error: Comment location overlaps with node location

// Output (Prettier master)
const link = <a href="example.com">http://example.com</a>;
```

-->

#### JavaScript: More readable parentheses for new-call ([#6412] by [@bakkot])

<!-- prettier-ignore -->
```js
// Input
var a = new (x().y)();
var a = new (x().y.z)();
var a = new (x().y().z)();

// Output (Prettier stable)
var a = new (x()).y();
var a = new (x()).y.z();
var a = new (x().y()).z();

118:  "scripts": {
119-    "prepublishOnly": "echo \"Error: must publish from dist/\" && exit 1",
120-    "prepare-release": "yarn && yarn build && yarn test:dist",
121-    "test": "jest",
122-    "test:dist": "node ./scripts/test-dist.js",
123-    "test-integration": "jest tests_integration",
124-    "perf-repeat": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
125-    "perf-repeat-inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
126-    "perf-benchmark": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-benchmark --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
127-    "lint": "echo noop",
128-    "lint-docs": "prettylint {.,docs,website,website/blog}/*.md",
129-    "lint-dist": "eslint --no-eslintrc --no-ignore --env=browser \"dist/!(bin-prettier|index|third-party).js\"",
130-    "build": "node --max-old-space-size=3072 ./scripts/build/build.js",
131-    "build-docs": "node ./scripts/build-docs.js",
132-    "check-deps": "node ./scripts/check-deps.js"
133-  }
134-}

~~~

#### 2. bash

~~~
cd /testbed; cat src/language-js/needs-parens.js; cat src/language-js/postprocess.js 2>/dev/null; cat src/language-js/parser-typescript.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
"use strict";

const assert = require("assert");

const util = require("../common/util");
const comments = require("./comments");
const {
  getLeftSidePathName,
  hasNakedLeftSide,
  hasFlowShorthandAnnotationComment
} = require("./utils");

function hasClosureCompilerTypeCastComment(text, path) {
  // https://github.com/google/closure-compiler/wiki/Annotating-Types#type-casts
  // Syntax example: var x = /** @type {string} */ (fruit);

  const n = path.getValue();

  return (
    isParenthesized(n) &&
    (hasTypeCastComment(n) || hasAncestorTypeCastComment(0))
  );

  // for sub-item: /** @type {array} */ (numberOrString).map(x => x);
  function hasAncestorTypeCastComment(index) {
    const ancestor = path.getParentNode(index);
    return ancestor && !isParenthesized(ancestor)
      ? hasTypeCastComment(ancestor) || hasAncestorTypeCastComment(index + 1)
      : false;
  }

  function hasTypeCastComment(node) {
    return (
      node.comments &&
      node.comments.some(
        comment =>
          comment.leading &&
          comments.isBlockComment(comment) &&
          isTypeCastComment(comment.value)
      )
    );
  }

  function isParenthesized(node) {
    // Closure typecast comments only really make sense when _not_ using
    // typescript or flow parsers, so we take advantage of the babel parser's
    // parenthesized expressions.
    return node.extra && node.extra.parenthesized;
  }

  function isTypeCastComment(comment) {
    const cleaned = comment
      .trim()
      .split("\n")
      .map(line => line.replace(/^[\s*]+/, ""))
      .join(" ")
      .trim();
    if (!/^@type\s*\{[^]+\}$/.test(cleaned)) {
      return false;
    }
    let isCompletelyClosed = false;
    let unpairedBracketCount = 0;
    for (const char of cleaned) {
      if (char === "{") {
        if (isCompletelyClosed) {
          return false;
        }
        unpairedBracketCount++;
      } else if (char === "}") {
        if (unpairedBracketCount === 0) {
          return false;
        }
        unpairedBracketCount--;
        if (unpairedBracketCount === 0) {
          isCompletelyClosed = true;
        }
      }
    }
    return unpairedBracketCount === 0;
  }
}

function needsParens(path, options) {
  const parent = path.getParentNode();
  if (!parent) {
    return false;
  }

  const name = path.getName();
  const node = path.getNode();

  // If the value of this path is some child of a Node and not a Node
  // itself, then it doesn't need parentheses. Only Node objects (in
  // fact, only Expression nodes) need parentheses.
  if (path.getValue() !== node) {
    return false;
  }

  // to avoid unexpected `}}` in HTML interpolations
  if (
    options.__isInHtmlInterpolation &&
    !options.bracketSpacing &&
    endsWithRightBracket(node) &&
    isFollowedByRightBracket(path)
  ) {
    return true;
  }

  // Only statements don't need parentheses.
  if (isStatement(node)) {
    return false;
  }

  // Closure compiler requires that type casted expressions to be surrounded by
  // parentheses.
  if (hasClosureCompilerTypeCastComment(options.originalText, path)) {
    return true;
  }

  if (
    // Preserve parens if we have a Flow annotation comment, unless we're using the Flow
    // parser. The Flow parser turns Flow comments into type annotation nodes in its
    // AST, which we handle separately.
    options.parser !== "flow" &&
    hasFlowShorthandAnnotationComment(path.getValue())
  ) {
    return true;
  }

  // Identifiers never need parentheses.
  if (node.type === "Identifier") {
    // ...unless those identifiers are embed placeholders. They might be substituted by complex
    // expressions, so the parens around them should not be dropped. Example (JS-in-HTML-in-JS):
    //     let tpl = html`<script> f((${expr}) / 2); </script>`;
    // If the inner JS formatter removes the parens, the expression might change its meaning:
    //     f((a + b) / 2)  vs  f(a + b / 2)
    if (
      node.extra &&
      node.extra.parenthesized &&
      /^PRETTIER_HTML_PLACEHOLDER_\d+_\d+_IN_JS$/.test(node.name)
    ) {
      return true;
    }
    return false;
  }

  if (parent.type === "ParenthesizedExpression") {
    return false;
  }

  // Add parens around the extends clause of a class. It is needed for almost
  // all expressions.
  if (
    (parent.type === "ClassDeclaration" || parent.type === "ClassExpression") &&
    parent.superClass === node &&
    (node.type === "ArrowFunctionExpression" ||
      node.type === "AssignmentExpression" ||
      node.type === "AwaitExpression" ||
      node.type === "BinaryExpression" ||
      node.type === "ConditionalExpression" ||
      node.type === "LogicalExpression" ||
      node.type === "NewExpression" ||
      node.type === "ObjectExpression" ||
      node.type === "ParenthesizedExpression" ||
      node.type === "SequenceExpression" ||
      node.type === "TaggedTemplateExpression" ||
      node.type === "UnaryExpression" ||
      node.type === "UpdateExpression" ||
      node.type === "YieldExpression")
  ) {
    return true;
  }

  // `export default function` or `export default class` can't be followed by
  // anything after. So an expression like `export default (function(){}).toString()`
  // needs to be followed by a parentheses
  if (parent.type === "ExportDefaultDeclaration") {
    return shouldWrapFunctionForExportDefault(path, options);
  }

  if (parent.type === "Decorator" && parent.expression === node) {
    let hasCallExpression = false;
    let hasMemberExpression = false;
    let current = node;
    while (current) {
      switch (current.type) {
        case "MemberExpression":
          hasMemberExpression = true;
          current = current.object;
          break;
        case "CallExpression":
          if (
            /** @(x().y) */ hasMemberExpression ||
            /** @(x().y()) */ hasCallExpression
          ) {
            return true;
          }
          hasCallExpression = true;
          current = current.callee;
...[13302 characters omitted]...
e "NewExpression":
          return name === "callee" && parent.callee === node;
        default:
          return false;
      }

    case "OptionalMemberExpression":
      return parent.type === "MemberExpression";

    case "CallExpression":
    case "MemberExpression":
    case "TaggedTemplateExpression":
    case "TSNonNullExpression":
      if (
        (parent.type === "BindExpression" || parent.type === "NewExpression") &&
        name === "callee" &&
        parent.callee === node
      ) {
        let object = node;
        while (object) {
          switch (object.type) {
            case "CallExpression":
              return true;
            case "MemberExpression":
            case "BindExpression":
              object = object.object;
              break;
            // tagged templates are basically member expressions from a grammar perspective
            // see https://tc39.github.io/ecma262/#prod-MemberExpression
            case "TaggedTemplateExpression":
              object = object.tag;
              break;
            case "TSNonNullExpression":
              object = object.expression;
              break;
            default:
              return false;
          }
        }
      }
      return false;

    case "BindExpression":
      if (
        (parent.type === "BindExpression" &&
          name === "callee" &&
          parent.callee === node) ||
        (parent.type === "MemberExpression" &&
          name === "object" &&
          parent.object === node) ||
        (parent.type === "NewExpression" &&
          name === "callee" &&
          parent.callee === node)
      ) {
        return true;
      }
      return false;
    case "NGPipeExpression":
      if (
        parent.type === "NGRoot" ||
        parent.type === "NGMicrosyntaxExpression" ||
        parent.type === "ObjectProperty" ||
        parent.type === "ArrayExpression" ||
        ((parent.type === "CallExpression" ||
          parent.type === "OptionalCallExpression") &&
          parent.arguments[name] === node) ||
        (parent.type === "NGPipeExpression" && name === "right") ||
        (parent.type === "MemberExpression" && name === "property") ||
        parent.type === "AssignmentExpression"
      ) {
        return false;
      }
      return true;
  }

  return false;
}

function isStatement(node) {
  return (
    node.type === "BlockStatement" ||
    node.type === "BreakStatement" ||
    node.type === "ClassBody" ||
    node.type === "ClassDeclaration" ||
    node.type === "ClassMethod" ||
    node.type === "ClassProperty" ||
    node.type === "ClassPrivateProperty" ||
    node.type === "ContinueStatement" ||
    node.type === "DebuggerStatement" ||
    node.type === "DeclareClass" ||
    node.type === "DeclareExportAllDeclaration" ||
    node.type === "DeclareExportDeclaration" ||
    node.type === "DeclareFunction" ||
    node.type === "DeclareInterface" ||
    node.type === "DeclareModule" ||
    node.type === "DeclareModuleExports" ||
    node.type === "DeclareVariable" ||
    node.type === "DoWhileStatement" ||
    node.type === "ExportAllDeclaration" ||
    node.type === "ExportDefaultDeclaration" ||
    node.type === "ExportNamedDeclaration" ||
    node.type === "ExpressionStatement" ||
    node.type === "ForAwaitStatement" ||
    node.type === "ForInStatement" ||
    node.type === "ForOfStatement" ||
    node.type === "ForStatement" ||
    node.type === "FunctionDeclaration" ||
    node.type === "IfStatement" ||
    node.type === "ImportDeclaration" ||
    node.type === "InterfaceDeclaration" ||
    node.type === "LabeledStatement" ||
    node.type === "MethodDefinition" ||
    node.type === "ReturnStatement" ||
    node.type === "SwitchStatement" ||
    node.type === "ThrowStatement" ||
    node.type === "TryStatement" ||
    node.type === "TSDeclareFunction" ||
    node.type === "TSEnumDeclaration" ||
    node.type === "TSImportEqualsDeclaration" ||
    node.type === "TSInterfaceDeclaration" ||
    node.type === "TSModuleDeclaration" ||
    node.type === "TSNamespaceExportDeclaration" ||
    node.type === "TypeAlias" ||
    node.type === "VariableDeclaration" ||
    node.type === "WhileStatement" ||
    node.type === "WithStatement"
  );
}

function getUnparenthesizedNode(node) {
  return node.type === "TSParenthesizedType"
    ? getUnparenthesizedNode(node.typeAnnotation)
    : node;
}

function endsWithRightBracket(node) {
  switch (node.type) {
    case "ObjectExpression":
      return true;
    default:
      return false;
  }
}

function isFollowedByRightBracket(path) {
  const node = path.getValue();
  const parent = path.getParentNode();
  const name = path.getName();
  switch (parent.type) {
    case "NGPipeExpression":
      if (
        typeof name === "number" &&
        parent.arguments[name] === node &&
        parent.arguments.length - 1 === name
      ) {
        return path.callParent(isFollowedByRightBracket);
      }
      break;
    case "ObjectProperty":
      if (name === "value") {
        const parentParent = path.getParentNode(1);
        return (
          parentParent.properties[parentParent.properties.length - 1] === parent
        );
      }
      break;
    case "BinaryExpression":
    case "LogicalExpression":
      if (name === "right") {
        return path.callParent(isFollowedByRightBracket);
      }
      break;
    case "ConditionalExpression":
      if (name === "alternate") {
        return path.callParent(isFollowedByRightBracket);
      }
      break;
    case "UnaryExpression":
      if (parent.prefix) {
        return path.callParent(isFollowedByRightBracket);
      }
      break;
  }
  return false;
}

function shouldWrapFunctionForExportDefault(path, options) {
  const node = path.getValue();
  const parent = path.getParentNode();

  if (node.type === "FunctionExpression" || node.type === "ClassExpression") {
    return (
      parent.type === "ExportDefaultDeclaration" ||
      // in some cases the function is already wrapped
      // (e.g. `export default (function() {})();`)
      // in this case we don't need to add extra parens
      !needsParens(path, options)
    );
  }

  if (
    !hasNakedLeftSide(node) ||
    (parent.type !== "ExportDefaultDeclaration" && needsParens(path, options))
  ) {
    return false;
  }

  return path.call.apply(
    path,
    [
      childPath => shouldWrapFunctionForExportDefault(childPath, options)
    ].concat(getLeftSidePathName(path, node))
  );
}

module.exports = needsParens;
"use strict";

const { getLast } = require("../common/util");

// fix unexpected locEnd caused by --no-semi style
function postprocess(ast, options) {
  visitNode(ast, node => {
    switch (node.type) {
      case "VariableDeclaration": {
        const lastDeclaration = getLast(node.declarations);
        if (lastDeclaration && lastDeclaration.init) {
          overrideLocEnd(node, lastDeclaration);
        }
        break;
      }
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
    if (options.parser === "flow") {
      toBeOverriddenNode.range = [
        toBeOverriddenNode.range[0],
        toOverrideNode.range[1]
      ];
    } else {
      toBeOverriddenNode.end = toOverrideNode.end;
    }
    toBeOverriddenNode.loc = Object.assign({}, toBeOverriddenNode.loc, {
      end: toBeOverriddenNode.loc.end
    });
  }

  function locEnd(node) {
    return options.parser === "flow" ? node.range[1] : node.end;
  }
}

function visitNode(node, fn) {
  if (!node || typeof node !== "object") {
    return;
  }

  if (Array.isArray(node)) {
    for (const subNode of node) {
      visitNode(subNode, fn);
    }
    return;
  }

  if (typeof node.type !== "string") {
    return;
  }

  for (const key of Object.keys(node)) {
    visitNode(node[key], fn);
  }

  fn(node);
}

module.exports = postprocess;
"use strict";

const createError = require("../common/parser-create-error");
const includeShebang = require("../common/parser-include-shebang");
const hasPragma = require("./pragma").hasPragma;
const locFns = require("./loc");
const postprocess = require("./postprocess");

function parse(text, parsers, opts) {
  const jsx = isProbablyJsx(text);
  let ast;
  try {
    // Try passing with our best guess first.
    ast = tryParseTypeScript(text, jsx);
  } catch (firstError) {
    try {
      // But if we get it wrong, try the opposite.
      ast = tryParseTypeScript(text, !jsx);
    } catch (secondError) {
      // suppose our guess is correct
      const e = firstError;

      if (typeof e.lineNumber === "undefined") {
        throw e;
      }

      throw createError(e.message, {
        start: { line: e.lineNumber, column: e.column + 1 }
      });
    }
  }

  delete ast.tokens;
  includeShebang(text, ast);
  return postprocess(ast, Object.assign({}, opts, { originalText: text }));
}

function tryParseTypeScript(text, jsx) {
  const parser = require("@typescript-eslint/typescript-estree");
  return parser.parse(text, {
    loc: true,
    range: true,
    tokens: true,
    comment: true,
    useJSXTextNode: true,
    jsx,
    // Override logger function with noop,
    // to avoid unsupported version errors being logged
    loggerFn: () => {}
  });
}

/**
 * Use a naive regular expression to detect JSX
 */
function isProbablyJsx(text) {
  return new RegExp(
    [
      "(^[^\"'`]*</)", // Contains "</" when probably not in a string
      "|",
      "(^[^/]{2}.*/>)" // Contains "/>" on line not starting with "//"
    ].join(""),
    "m"
  ).test(text);
}

const parser = Object.assign({ parse, astFormat: "estree", hasPragma }, locFns);

// Export as a plugin so we can reuse the same bundle for UMD loading
module.exports = {
  parsers: {
    typescript: parser
  }
};

~~~

#### 3. bash

~~~
cd /testbed; sed -n 340,520p src/language-js/needs-parens.js; echo =======; sed -n 45,100p src/language-js/clean.js; echo; grep -n "case \"TSConditionalType\"\|case \"TSUnionType\"\|case \"UnionTypeAnnotation\"\|TSFunctionType\|TSTypeOperator\|TSIndexedAccess\|TSArrayType\|TSRestType\|TSOptionalType\|TSInferType" -r src
~~~

**Result 3**

~~~
exit code 0, 0.2s
          if (!node.operator && node.type !== "TSTypeAssertion") {
            return true;
          }

          const po = parent.operator;
          const pp = util.getPrecedence(po);
          const no = node.operator;
          const np = util.getPrecedence(no);

          if (pp > np) {
            return true;
          }

          if ((po === "||" || po === "??") && no === "&&") {
            return true;
          }

          if (pp === np && name === "right") {
            assert.strictEqual(parent.right, node);
            return true;
          }

          if (pp === np && !util.shouldFlatten(po, no)) {
            return true;
          }

          if (pp < np && no === "%") {
            return po === "+" || po === "-";
          }

          // Add parenthesis when working with bitwise operators
          // It's not stricly needed but helps with code understanding
          if (util.isBitwiseOperator(po)) {
            return true;
          }

          return false;
        }

        default:
          return false;
      }

    case "TSParenthesizedType": {
      const grandParent = path.getParentNode(1);

      /**
       * const foo = (): (() => void) => (): void => null;
       *                 ^          ^
       */
      if (
        getUnparenthesizedNode(node).type === "TSFunctionType" &&
        parent.type === "TSTypeAnnotation" &&
        grandParent.type === "ArrowFunctionExpression" &&
        grandParent.returnType === parent
      ) {
        return true;
      }

      if (
        (parent.type === "TSTypeParameter" ||
          parent.type === "TypeParameter" ||
          parent.type === "TSTypeAliasDeclaration" ||
          parent.type === "TSTypeAnnotation" ||
          parent.type === "TSParenthesizedType" ||
          parent.type === "TSTypeParameterInstantiation") &&
        (grandParent.type !== "TSTypeOperator" &&
          grandParent.type !== "TSOptionalType")
      ) {
        return false;
      }
      // Delegate to inner TSParenthesizedType
      if (
        node.typeAnnotation.type === "TSParenthesizedType" &&
        parent.type !== "TSArrayType"
      ) {
        return false;
      }
      return true;
    }

    case "SequenceExpression":
      switch (parent.type) {
        case "ReturnStatement":
          return false;

        case "ForStatement":
          // Although parentheses wouldn't hurt around sequence
          // expressions in the head of for loops, traditional style
          // dictates that e.g. i++, j++ should not be wrapped with
          // parentheses.
          return false;

        case "ExpressionStatement":
          return name !== "expression";

        case "ArrowFunctionExpression":
          // We do need parentheses, but SequenceExpressions are handled
          // specially when printing bodies of arrow functions.
          return name !== "body";

        default:
          // Otherwise err on the side of overparenthesization, adding
          // explicit exceptions above if this proves overzealous.
          return true;
      }

    case "YieldExpression":
      if (
        parent.type === "UnaryExpression" ||
        parent.type === "AwaitExpression" ||
        parent.type === "TSAsExpression" ||
        parent.type === "TSNonNullExpression"
      ) {
        return true;
      }
    // else fallthrough
    case "AwaitExpression":
      switch (parent.type) {
        case "TaggedTemplateExpression":
        case "UnaryExpression":
        case "BinaryExpression":
        case "LogicalExpression":
        case "SpreadElement":
        case "SpreadProperty":
        case "TSAsExpression":
        case "TSNonNullExpression":
        case "BindExpression":
        case "OptionalMemberExpression":
          return true;

        case "MemberExpression":
          return parent.object === node;

        case "NewExpression":
        case "CallExpression":
          return parent.callee === node;

        case "ConditionalExpression":
          return parent.test === node;

        default:
          return false;
      }

    case "ArrayTypeAnnotation":
      return parent.type === "NullableTypeAnnotation";

    case "IntersectionTypeAnnotation":
    case "UnionTypeAnnotation":
      return (
        parent.type === "ArrayTypeAnnotation" ||
        parent.type === "NullableTypeAnnotation" ||
        parent.type === "IntersectionTypeAnnotation" ||
        parent.type === "UnionTypeAnnotation"
      );

    case "NullableTypeAnnotation":
      return parent.type === "ArrayTypeAnnotation";

    case "FunctionTypeAnnotation": {
      const ancestor =
        parent.type === "NullableTypeAnnotation"
          ? path.getParentNode(1)
          : parent;

      return (
        ancestor.type === "UnionTypeAnnotation" ||
        ancestor.type === "IntersectionTypeAnnotation" ||
        ancestor.type === "ArrayTypeAnnotation" ||
        // We should check ancestor's parent to know whether the parentheses
        // are really needed, but since ??T doesn't make sense this check
        // will almost never be true.
        ancestor.type === "NullableTypeAnnotation"
      );
    }

    case "StringLiteral":
    case "NumericLiteral":
    case "Literal":
      if (
 =======
  ) {
    return {
      type: "Identifier",
      name: ast.parameter.name,
      typeAnnotation: newObj.parameter.typeAnnotation,
      decorators: newObj.decorators
    };
  }

  // (TypeScript) ignore empty `specifiers` array
  if (
    ast.type === "TSNamespaceExportDeclaration" &&
    ast.specifiers &&
    ast.specifiers.length === 0
  ) {
    delete newObj.specifiers;
  }

  // (TypeScript) bypass TSParenthesizedType
  if (ast.type === "TSParenthesizedType") {
    return newObj.typeAnnotation;
  }

  // (TypeScript) Bypass `& foo` and `| foo` into `foo`
  // https://github.com/microsoft/TypeScript/issues/30995
  if (
    (ast.type === "TSIntersectionType" || ast.type === "TSUnionType") &&
    ast.types.length === 1
  ) {
    return newObj.types[0];
  }

  // We convert <div></div> to <div />
  if (ast.type === "JSXOpeningElement") {
    delete newObj.selfClosing;
  }
  if (ast.type === "JSXElement") {
    delete newObj.closingElement;
  }

  // We change {'key': value} into {key: value}
  if (
    (ast.type === "Property" ||
      ast.type === "ObjectProperty" ||
      ast.type === "MethodDefinition" ||
      ast.type === "ClassProperty" ||
      ast.type === "TSPropertySignature" ||
      ast.type === "ObjectTypeProperty") &&
    typeof ast.key === "object" &&
    ast.key &&
    (ast.key.type === "Literal" ||
      ast.key.type === "StringLiteral" ||
      ast.key.type === "Identifier")
  ) {
    delete newObj.key;
  }

src/language-js/printer-estree.js:2598:    case "TSFunctionType": {
src/language-js/printer-estree.js:2606:        n.type === "TSFunctionType" ||
src/language-js/printer-estree.js:2667:    case "TSRestType":
src/language-js/printer-estree.js:2669:    case "TSOptionalType":
src/language-js/printer-estree.js:2761:    case "TSUnionType":
src/language-js/printer-estree.js:2762:    case "UnionTypeAnnotation": {
src/language-js/printer-estree.js:2831:              grandParent.type === "TSTypeOperator" ||
src/language-js/printer-estree.js:2832:              grandParent.type === "TSArrayType")) ||
src/language-js/printer-estree.js:3108:    case "TSArrayType":
src/language-js/printer-estree.js:3210:    case "TSIndexedAccessType":
src/language-js/printer-estree.js:3242:    case "TSTypeOperator":
src/language-js/printer-estree.js:3436:    case "TSConditionalType":
src/language-js/printer-estree.js:3454:    case "TSInferType":
src/language-js/needs-parens.js:391:        getUnparenthesizedNode(node).type === "TSFunctionType" &&
src/language-js/needs-parens.js:406:        (grandParent.type !== "TSTypeOperator" &&
src/language-js/needs-parens.js:407:          grandParent.type !== "TSOptionalType")
src/language-js/needs-parens.js:414:        parent.type !== "TSArrayType"
src/language-js/needs-parens.js:489:    case "UnionTypeAnnotation":

~~~

#### 4. bash

~~~
cd /testbed; sed -n 2770,2880p src/language-js/printer-estree.js; echo ====; sed -n 3150,3420p src/language-js/printer-estree.js
~~~

**Result 4**

~~~
exit code 0, 0.1s

      const parent = path.getParentNode();

      // If there's a leading comment, the parent is doing the indentation
      const shouldIndent =
        parent.type !== "TypeParameterInstantiation" &&
        parent.type !== "TSTypeParameterInstantiation" &&
        parent.type !== "GenericTypeAnnotation" &&
        parent.type !== "TSTypeReference" &&
        parent.type !== "TSTypeAssertion" &&
        !(parent.type === "FunctionTypeParam" && !parent.name) &&
        !(
          (parent.type === "TypeAlias" ||
            parent.type === "VariableDeclarator" ||
            parent.type === "TSTypeAliasDeclaration") &&
          hasLeadingOwnLineComment(options.originalText, n, options)
        );

      // {
      //   a: string
      // } | null | void
      // should be inlined and not be printed in the multi-line variant
      const shouldHug = shouldHugType(n);

      // We want to align the children but without its comment, so it looks like
      // | child1
      // // comment
      // | child2
      const printed = path.map(typePath => {
        let printedType = typePath.call(print);
        if (!shouldHug) {
          printedType = align(2, printedType);
        }
        return comments.printComments(typePath, () => printedType, options);
      }, "types");

      if (shouldHug) {
        return join(" | ", printed);
      }

      const shouldAddStartLine =
        shouldIndent &&
        !hasLeadingOwnLineComment(options.originalText, n, options);

      const code = concat([
        ifBreak(concat([shouldAddStartLine ? line : "", "| "])),
        join(concat([line, "| "]), printed)
      ]);

      let hasParens;

      if (n.type === "TSUnionType") {
        const grandParent = path.getNode(2);
        const greatGrandParent = path.getParentNode(2);
        const greatGreatGrandParent = path.getParentNode(3);

        hasParens =
          (parent.type === "TSParenthesizedType" &&
            (grandParent.type === "TSAsExpression" ||
              grandParent.type === "TSUnionType" ||
              grandParent.type === "TSIntersectionType" ||
              grandParent.type === "TSTypeOperator" ||
              grandParent.type === "TSArrayType")) ||
          (greatGrandParent &&
            greatGrandParent.type === "TSParenthesizedType" &&
            greatGreatGrandParent &&
            (greatGreatGrandParent.type === "TSUnionType" ||
              greatGreatGrandParent.type === "TSIntersectionType"));
      } else {
        hasParens = pathNeedsParens(path, options);
      }

      if (hasParens) {
        return group(concat([indent(code), softline]));
      }

      return group(shouldIndent ? indent(code) : code);
    }
    case "NullableTypeAnnotation":
      return concat(["?", path.call(print, "typeAnnotation")]);
    case "TSNullKeyword":
    case "NullLiteralTypeAnnotation":
      return "null";
    case "ThisTypeAnnotation":
      return "this";
    case "NumberTypeAnnotation":
      return "number";
    case "ObjectTypeCallProperty":
      if (n.static) {
        parts.push("static ");
      }

      parts.push(path.call(print, "value"));

      return concat(parts);
    case "ObjectTypeIndexer": {
      const variance = getFlowVariance(n);
      return concat([
        variance || "",
        "[",
        path.call(print, "id"),
        n.id ? ": " : "",
        path.call(print, "key"),
        "]: ",
        path.call(print, "value")
      ]);
    }
    case "ObjectTypeProperty": {
      const variance = getFlowVariance(n);

      let modifier = "";
====
      }
      if (n.export) {
        parts.push("export ");
      }
      if (n.static) {
        parts.push("static ");
      }
      if (n.readonly) {
        parts.push("readonly ");
      }

      parts.push(path.call(print, "parameter"));

      return concat(parts);
    case "TSTypeReference":
      return concat([
        path.call(print, "typeName"),
        printTypeParameters(path, options, print, "typeParameters")
      ]);
    case "TSTypeQuery":
      return concat(["typeof ", path.call(print, "exprName")]);
    case "TSParenthesizedType": {
      return path.call(print, "typeAnnotation");
    }
    case "TSIndexSignature": {
      const parent = path.getParentNode();

      return concat([
        n.export ? "export " : "",
        n.accessibility ? concat([n.accessibility, " "]) : "",
        n.static ? "static " : "",
        n.readonly ? "readonly " : "",
        "[",
        n.parameters ? concat(path.map(print, "parameters")) : "",
        "]: ",
        path.call(print, "typeAnnotation"),
        parent.type === "ClassBody" ? semi : ""
      ]);
    }
    case "TSTypePredicate":
      return concat([
        path.call(print, "parameterName"),
        " is ",
        path.call(print, "typeAnnotation")
      ]);
    case "TSNonNullExpression":
      return concat([path.call(print, "expression"), "!"]);
    case "TSThisType":
      return "this";
    case "TSImportType":
      return concat([
        !n.isTypeOf ? "" : "typeof ",
        "import(",
        path.call(print, "parameter"),
        ")",
        !n.qualifier ? "" : concat([".", path.call(print, "qualifier")]),
        printTypeParameters(path, options, print, "typeParameters")
      ]);
    case "TSLiteralType":
      return path.call(print, "literal");
    case "TSIndexedAccessType":
      return concat([
        path.call(print, "objectType"),
        "[",
        path.call(print, "indexType"),
        "]"
      ]);
    case "TSConstructSignatureDeclaration":
    case "TSCallSignatureDeclaration":
    case "TSConstructorType": {
      if (n.type !== "TSCallSignatureDeclaration") {
        parts.push("new ");
      }

      parts.push(
        group(
          printFunctionParams(
            path,
            print,
            options,
            /* expandArg */ false,
            /* printTypeParams */ true
          )
        )
      );

      if (n.returnType) {
        const isType = n.type === "TSConstructorType";
        parts.push(isType ? " => " : ": ", path.call(print, "returnType"));
      }
      return concat(parts);
    }
    case "TSTypeOperator":
      return concat([n.operator, " ", path.call(print, "typeAnnotation")]);
    case "TSMappedType": {
      const shouldBreak = hasNewlineInRange(
        options.originalText,
        options.locStart(n),
        options.locEnd(n)
      );
      return group(
        concat([
          "{",
          indent(
            concat([
              options.bracketSpacing ? line : softline,
              n.readonly
                ? concat([
                    getTypeScriptMappedTypeModifier(n.readonly, "readonly"),
                    " "
                  ])
                : "",
              printTypeScriptModifiers(path, options, print),
              path.call(print, "typeParameter"),
              n.optional
                ? getTypeScriptMappedTypeModifier(n.optional, "?")
                : "",
              ": ",
              path.call(print, "typeAnnotation"),
              ifBreak(semi, "")
            ])
          ),
          comments.printDanglingComments(path, options, /* sameIndent */ true),
          options.bracketSpacing ? line : softline,
          "}"
        ]),
        { shouldBreak }
      );
    }
    case "TSMethodSignature":
      parts.push(
        n.accessibility ? concat([n.accessibility, " "]) : "",
        n.export ? "export " : "",
        n.static ? "static " : "",
        n.readonly ? "readonly " : "",
        n.computed ? "[" : "",
        path.call(print, "key"),
        n.computed ? "]" : "",
        printOptionalToken(path),
        printFunctionParams(
          path,
          print,
          options,
          /* expandArg */ false,
          /* printTypeParams */ true
        )
      );

      if (n.returnType) {
        parts.push(": ", path.call(print, "returnType"));
      }
      return group(concat(parts));
    case "TSNamespaceExportDeclaration":
      parts.push("export as namespace ", path.call(print, "id"));

      if (options.semi) {
        parts.push(";");
      }

      return group(concat(parts));
    case "TSEnumDeclaration":
      if (isNodeStartingWithDeclare(n, options)) {
        parts.push("declare ");
      }

      if (n.modifiers) {
        parts.push(printTypeScriptModifiers(path, options, print));
      }
      if (n.const) {
        parts.push("const ");
      }

      parts.push("enum ", path.call(print, "id"), " ");

      if (n.members.length === 0) {
        parts.push(
          group(
            concat([
              "{",
              comments.printDanglingComments(path, options),
              softline,
              "}"
            ])
          )
        );
      } else {
        parts.push(
          group(
            concat([
              "{",
              indent(
                concat([
                  hardline,
                  printArrayItems(path, options, "members", print),
                  shouldPrintComma(options, "es5") ? "," : ""
                ])
              ),
              comments.printDanglingComments(
                path,
                options,
                /* sameIndent */ true
              ),
              hardline,
              "}"
            ])
          )
        );
      }

      return concat(parts);
    case "TSEnumMember":
      parts.push(path.call(print, "id"));
      if (n.initializer) {
        parts.push(" = ", path.call(print, "initializer"));
      }
      return concat(parts);
    case "TSImportEqualsDeclaration":
      if (n.isExport) {
        parts.push("export ");
      }
      parts.push(
        "import ",
        path.call(print, "id"),
        " = ",
        path.call(print, "moduleReference")
      );

      if (options.semi) {
        parts.push(";");
      }

      return group(concat(parts));
    case "TSExternalModuleReference":
      return concat(["require(", path.call(print, "expression"), ")"]);
    case "TSModuleDeclaration": {
      const parent = path.getParentNode();
      const isExternalModule = isLiteral(n.id);
      const parentIsDeclaration = parent.type === "TSModuleDeclaration";
      const bodyIsDeclaration = n.body && n.body.type === "TSModuleDeclaration";

      if (parentIsDeclaration) {
        parts.push(".");
      } else {
        if (n.declare === true) {
          parts.push("declare ");
        }
        parts.push(printTypeScriptModifiers(path, options, print));

        const textBetweenNodeAndItsId = options.originalText.slice(
          options.locStart(n),
          options.locStart(n.id)
        );

        // Global declaration looks like this:
        // (declare)? global { ... }
        const isGlobalDeclaration =
          n.id.type === "Identifier" &&
          n.id.name === "global" &&
          !/namespace|module/.test(textBetweenNodeAndItsId);

        if (!isGlobalDeclaration) {
          parts.push(
            isExternalModule ||
              /(^|\s)module(\s|$)/.test(textBetweenNodeAndItsId)
              ? "module "
              : "namespace "
          );
        }
      }

      parts.push(path.call(print, "id"));

~~~

#### 5. bash

~~~
cd /testbed; ls tests/typescript_conditional_types tests/typescript_keyof tests/typescript_union tests/typescript_array tests/typescript_tuple tests/typescript_optional_type tests/typescript_rest_type tests/typescript_function_type tests/typescript_readonly tests/typescript_unique_symbol; cat tests/typescript_union/*.ts tests/typescript_keyof/*.ts tests/typescript_keyof/jsfmt.spec.js tests/typescript_conditional_types/jsfmt.spec.js tests/typescript_conditional_types/pare*; grep -rnE "\(\s*\((\w+|\w+ \| \w+)\)\s*\)" tests --include=*.ts --include=*.tsx | head -20; cat tests_config/run_spec.js; sed -n 60,2000p CHANGELOG.unreleased.md | grep -n "####\|^\[" ; git log --oneline -8 -- src/language-js/needs-parens.js; git diff package.json; git log --oneline -S"getUnparenthesizedNode" -- src
~~~

**Result 5**

~~~
exit code 0, 0.5s
tests/typescript_array:
__snapshots__
comment.js
jsfmt.spec.js

tests/typescript_conditional_types:
__snapshots__
conditonal-types.ts
infer-type.ts
jsfmt.spec.js

tests/typescript_function_type:
__snapshots__
jsfmt.spec.js
type-annotation.ts

tests/typescript_keyof:
__snapshots__
jsfmt.spec.js
keyof.ts

tests/typescript_optional_type:
__snapshots__
complex.ts
jsfmt.spec.js
simple.ts

tests/typescript_readonly:
__snapshots__
array.ts
jsfmt.spec.js
readonly.ts

tests/typescript_rest_type:
__snapshots__
jsfmt.spec.js
simple.ts

tests/typescript_tuple:
__snapshots__
jsfmt.spec.js
trailing-comma.ts
tuple.ts

tests/typescript_union:
__snapshots__
inlining.ts
jsfmt.spec.js
union-parens.ts
with-type-params.ts

tests/typescript_unique_symbol:
__snapshots__
jsfmt.spec.js
unique-symbol.ts
interface RelayProps {
  articles: a | null,
}
interface RelayProps {
  articles: Array<{
    __id: string,
  } | null> | null | void,
}

type UploadState<E, EM, D>
  // The upload hasnt begun yet
  = {type: "Not_begun"}
  // The upload timed out
  | {type: "Timed_out"}
  // Failed somewhere on the line
  | {type: "Failed", error: E, errorMsg: EM}
  // Uploading to aws3 and CreatePostMutation succeeded
  | {type: "Success", data: D};

type UploadState<E, EM, D>
  // The upload hasnt begun yet
  = A
  // The upload timed out
  | B
  // Failed somewhere on the line
  | C
  // Uploading to aws3 and CreatePostMutation succeeded
  | D;

type window = Window & {
  __REDUX_DEVTOOLS_EXTENSION_COMPOSE__: Function;
};

export type A = (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
);

export type B = (
  aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa |
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
);

export type C =
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb;

export type D =
  aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa |
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb;

export type Multi = (string | number)[];

function f(): (string | number) {}

var x: (string | number);
var y: ((string | number));

class Foo<T extends (string | number)> {}

interface Interface {
    i: (X | Y) & Z;
    j: Partial<(X | Y)>;
}

type State = {
  sharedProperty: any;
} & (
  | { discriminant: "FOO"; foo: any }
  | { discriminant: "BAR"; bar: any }
  | { discriminant: "BAZ"; baz: any }
);

const foo = [abc, def, ghi, jkl, mno, pqr, stu, vwx, yz] as (
  | string
  | undefined
)[];

const foo: (
  | AAAAAAAAAAAAAAAAAAAAAA
  | BBBBBBBBBBBBBBBBBBBBBB
  | CCCCCCCCCCCCCCCCCCCCCC
  | DDDDDDDDDDDDDDDDDDDDDD
)[] = [];

const foo: keyof (
  | AAAAAAAAAAAAAAAAAAAAAA
  | BBBBBBBBBBBBBBBBBBBBBB
  | CCCCCCCCCCCCCCCCCCCCCC
  | DDDDDDDDDDDDDDDDDDDDDD
) = bar;

const foo:
  | foo
  | (
      | AAAAAAAAAAAAAAAAAAAAAA
      | BBBBBBBBBBBBBBBBBBBBBB
      | CCCCCCCCCCCCCCCCCCCCCC
      | DDDDDDDDDDDDDDDDDDDDDD
    ) = bar;
type GetChatsSagaEffects =
  | CallEffect
  | PutEffect<
      | GetUsersRequestedAction
      | GetChatsSucceededAction
      | GetChatsFailedAction
      | GetChatsStartedAction
    >
  | SelectEffect
type A = keyof (T | U);
type B = keyof (X & Y);
type C = keyof T | U;
type D = keyof X & Y;
type E = (keyof T)[];
type F = ((keyof T))[];

run_spec(__dirname, ["typescript"]);
run_spec(__dirname, ["typescript"]);
/usr/bin/cat: 'tests/typescript_conditional_types/pare*': No such file or directory
tests/typescript/compiler/decrementAndIncrementOperators.ts:34:((x))++;
tests/typescript/compiler/decrementAndIncrementOperators.ts:35:((x))--;
tests/typescript_union/union-parens.ts:25:var y: ((string | number));
"use strict";

const fs = require("fs");
const path = require("path");
const raw = require("jest-snapshot-serializer-raw").wrap;

const AST_COMPARE = process.env["AST_COMPARE"];
const TEST_STANDALONE = process.env["TEST_STANDALONE"];
const TEST_CRLF = process.env["TEST_CRLF"];

const CURSOR_PLACEHOLDER = "<|>";
const RANGE_START_PLACEHOLDER = "<<<PRETTIER_RANGE_START>>>";
const RANGE_END_PLACEHOLDER = "<<<PRETTIER_RANGE_END>>>";

const prettier = !TEST_STANDALONE
  ? require("prettier/local")
  : require("prettier/standalone");

global.run_spec = (dirname, parsers, options) => {
  // istanbul ignore next
  if (!parsers || !parsers.length) {
    throw new Error(`No parsers were specified for ${dirname}`);
  }

  fs.readdirSync(dirname).forEach(basename => {
    const filename = path.join(dirname, basename);

    if (
      path.extname(basename) === ".snap" ||
      !fs.lstatSync(filename).isFile() ||
      basename[0] === "." ||
      basename === "jsfmt.spec.js"
    ) {
      return;
    }

    let rangeStart;
    let rangeEnd;
    let cursorOffset;

    const text = fs.readFileSync(filename, "utf8");

    const source = (TEST_CRLF ? text.replace(/\n/g, "\r\n") : text)
      .replace(RANGE_START_PLACEHOLDER, (match, offset) => {
        rangeStart = offset;
        return "";
      })
      .replace(RANGE_END_PLACEHOLDER, (match, offset) => {
        rangeEnd = offset;
        return "";
      });

    const input = source.replace(CURSOR_PLACEHOLDER, (match, offset) => {
      cursorOffset = offset;
      return "";
    });

    const baseOptions = Object.assign({ printWidth: 80 }, options, {
      rangeStart,
      rangeEnd,
      cursorOffset
    });
    const mainOptions = Object.assign({}, baseOptions, {
      parser: parsers[0]
    });

    const hasEndOfLine = "endOfLine" in mainOptions;

    const output = format(input, filename, mainOptions);
    const visualizedOutput = visualizeEndOfLine(output);

    test(basename, () => {
      expect(visualizedOutput).toEqual(
        visualizeEndOfLine(consistentEndOfLine(output))
      );
      expect(
        raw(
          createSnapshot(
            hasEndOfLine
              ? visualizeEndOfLine(
                  text
                    .replace(RANGE_START_PLACEHOLDER, "")
                    .replace(RANGE_END_PLACEHOLDER, "")
                )
              : source,
            hasEndOfLine ? visualizedOutput : output,
            Object.assign({}, baseOptions, { parsers })
          )
        )
      ).toMatchSnapshot();
    });

    for (const parser of parsers.slice(1)) {
      const verifyOptions = Object.assign({}, baseOptions, { parser });
      test(`${basename} - ${parser}-verify`, () => {
        const verifyOutput = format(input, filename, verifyOptions);
        expect(visualizedOutput).toEqual(visualizeEndOfLine(verifyOutput));
      });
    }

    if (AST_COMPARE) {
      test(`${filename} parse`, () => {
        const parseOptions = Object.assign({}, mainOptions);
        delete parseOptions.cursorOffset;

        const originalAst = parse(input, parseOptions);
        let formattedAst;

        expect(() => {
          formattedAst = parse(
            output.replace(CURSOR_PLACEHOLDER, ""),
            parseOptions
          );
        }).not.toThrow();
        expect(originalAst).toEqual(formattedAst);
      });
    }
  });
};

function parse(source, options) {
  return prettier.__debug.parse(source, options, /* massage */ true).ast;
}

function format(source, filename, options) {
  const result = prettier.formatWithCursor(
    source,
    Object.assign({ filepath: filename }, options)
  );

  return options.cursorOffset >= 0
    ? result.formatted.slice(0, result.cursorOffset) +
        CURSOR_PLACEHOLDER +
        result.formatted.slice(result.cursorOffset)
    : result.formatted;
}

function consistentEndOfLine(text) {
  let firstEndOfLine;
  return text.replace(/\r\n?|\n/g, endOfLine => {
    if (!firstEndOfLine) {
      firstEndOfLine = endOfLine;
    }
    return firstEndOfLine;
  });
}

function visualizeEndOfLine(text) {
  return text.replace(/\r\n?|\n/g, endOfLine => {
    switch (endOfLine) {
      case "\n":
        return "<LF>\n";
      case "\r\n":
        return "<CRLF>\n";
      case "\r":
        return "<CR>\n";
      default:
        throw new Error(`Unexpected end of line ${JSON.stringify(endOfLine)}`);
    }
  });
}

function createSnapshot(input, output, options) {
  const separatorWidth = 80;
  const printWidthIndicator =
    options.printWidth > 0 && Number.isFinite(options.printWidth)
      ? " ".repeat(options.printWidth) + "| printWidth"
      : [];
  return []
    .concat(
      printSeparator(separatorWidth, "options"),
      printOptions(
        omit(
          options,
          k => k === "rangeStart" || k === "rangeEnd" || k === "cursorOffset"
        )
      ),
      printWidthIndicator,
      printSeparator(separatorWidth, "input"),
      input,
      printSeparator(separatorWidth, "output"),
      output,
      printSeparator(separatorWidth)
    )
    .join("\n");
}

function printSeparator(width, description) {
  description = description || "";
  const leftLength = Math.floor((width - description.length) / 2);
  const rightLength = width - leftLength - description.length;
  return "=".repeat(leftLength) + description + "=".repeat(rightLength);
}

function printOptions(options) {
  const keys = Object.keys(options).sort();
  return keys.map(key => `${key}: ${stringify(options[key])}`).join("\n");
  function stringify(value) {
    return value === Infinity
      ? "Infinity"
      : Array.isArray(value)
      ? `[${value.map(v => JSON.stringify(v)).join(", ")}]`
      : JSON.stringify(value);
  }
}

function omit(obj, fn) {
  return Object.keys(obj).reduce((reduced, key) => {
    const value = obj[key];
    if (!fn(key, value)) {
      reduced[key] = value;
    }
    return reduced;
  }, {});
}
8:#### MDX: fix text with whitespace after JSX trim incorrectly ([#6340] by [@JounQin])
31:#### MDX: Adjacent JSX elements should be allowed in mdx ([#6332] by [@JounQin])
81:#### TypeScript: Print comment following a JSX element with generic ([#6209] by [@duailibe])
183:#### JavaScript: Update ?? precedence to match stage 3 proposal ([#6404] by [@vjeux])
201:#### JavaScript: Keep unary expressions parentheses with comments ([#6217] by [@sosukesuzuki])
301:#### JavaScript: Stop moving comments inside tagged template literals ([#6236] by [@sosukesuzuki])
322:#### JavaScript: Fix moving comments in function calls like `useEffect` second argument ([#6270] by [@sosukesuzuki])
348:[]);
363:#### TypeScript: Fix crashes when using `//` in JSX texts ([#6289] by [@duailibe])
367:#### HTML, Vue: Don't break the template element included in a line shorter than print-width([#6284] by [@sosukesuzuki])
391:#### JavaScript: Fix breaks indentation and idempotency when an arrow function that args include object pattern is passed to a function as parameter. ([#6301] by [@sosukesuzuki])
420:#### TypeScript: Fix specific union type breaks after opening parenthesis, but not before closing ([#6307] by [@sosukesuzuki])
444:#### HTML: Script tags are now treated as blocks for the purposes of formatting ([#6423] by [@thorn0])
471:#### TypeScript: Fixed to break line and add a semicolon in one execution on one line long mapped types ([#6420] by [@sosukesuzuki])
491:#### JavaScript: Fix ugly formatting on object destructuring with parameter decorators ([#6411] by [@sosukesuzuki])
522:#### JavaScript: Handle empty object patterns with type annotations in function parameters ([#6438] by [@bakkot])
541:#### JavaScript: Fix ugly formatting parens wrap binary expressions within call expressions ([#6441] by [@sosukesuzuki])
572:#### JavaScript: Fix formatting on long named exports ([#6446] by [@sosukesuzuki])
589:#### JavaScript: Fix bad formatting for multi-line optional chaining with comment ([#6506] by [@sosukesuzuki])
617:#### JavaScript: Fix inconsistent indentation in switch statement ([#6514] by [@sosukesuzuki])
654:#### TypeScript: Keep type parameters inline for a type annotation of variable declaration ([#6467] by [@sosukesuzuki])
670:#### Handlebars: Fix --single-quote option on html attributes ([#6377] by [@dcyriller])
686:[#5910]: https://github.com/prettier/prettier/pull/5910
687:[#6033]: https://github.com/prettier/prettier/pull/6033
688:[#6186]: https://github.com/prettier/prettier/pull/6186
689:[#6206]: https://github.com/prettier/prettier/pull/6206
690:[#6209]: https://github.com/prettier/prettier/pull/6209
691:[#6217]: https://github.com/prettier/prettier/pull/6217
692:[#6234]: https://github.com/prettier/prettier/pull/6234
693:[#6236]: https://github.com/prettier/prettier/pull/6236
694:[#6270]: https://github.com/prettier/prettier/pull/6270
695:[#6289]: https://github.com/prettier/prettier/pull/6289
696:[#6284]: https://github.com/prettier/prettier/pull/6284
697:[#6301]: https://github.com/prettier/prettier/pull/6301
698:[#6307]: https://github.com/prettier/prettier/pull/6307
699:[#6332]: https://github.com/prettier/prettier/pull/6332
700:[#6340]: https://github.com/prettier/prettier/pull/6340
701:[#6412]: https://github.com/prettier/prettier/pull/6412
702:[#6423]: https://github.com/prettier/prettier/pull/6423
703:[#6420]: https://github.com/prettier/prettier/pull/6420
704:[#6411]: https://github.com/prettier/prettier/pull/6411
705:[#6438]: https://github.com/prettier/prettier/pull/6411
706:[#6441]: https://github.com/prettier/prettier/pull/6441
707:[#6446]: https://github.com/prettier/prettier/pull/6446
708:[#6506]: https://github.com/prettier/prettier/pull/6506
709:[#6514]: https://github.com/prettier/prettier/pull/6514
710:[#6467]: https://github.com/prettier/prettier/pull/6467
711:[#6377]: https://github.com/prettier/prettier/pull/6377
712:[@brainkim]: https://github.com/brainkim
713:[@duailibe]: https://github.com/duailibe
714:[@gavinjoyce]: https://github.com/gavinjoyce
715:[@sosukesuzuki]: https://github.com/sosukesuzuki
716:[@g-harel]: https://github.com/g-harel
717:[@jounqin]: https://github.com/JounQin
718:[@bakkot]: https://gibhub.com/bakkot
719:[@thorn0]: https://github.com/thorn0
720:[@dcyriller]: https://github.com/dcyriller
01dc7aec fix: more readable parentheses for new-call (#6412)
e4f0df5b fix: nested embeds (JS in HTML in JS) (#6038)
f8875c1c Prevent parens around BindExpressions as properties of MemberExpressions (#6159)
dcf4c211 Keep necessary parentheses around the bind expression passed to "new" expression (#6152)
c03fcfed Address parentheses bugs for edge cases with call and new (#6148)
b3adb46b Keep parens around non-null assertions for new-expressions only (#6140)
7e47b4ea Preserve parens around expressions in default export declaration that start with function or class (#6133)
3b3c4116 TypeScript: Keep parentheses around a function called with non-null assertion. (#6136)
diff --git a/package.json b/package.json
index 9ee6b63b..6ec3df64 100644
--- a/package.json
+++ b/package.json
@@ -124,7 +124,7 @@
     "perf-repeat": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
     "perf-repeat-inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
     "perf-benchmark": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-benchmark --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
-    "lint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
+    "lint": "echo noop",
     "lint-docs": "prettylint {.,docs,website,website/blog}/*.md",
     "lint-dist": "eslint --no-eslintrc --no-ignore --env=browser \"dist/!(bin-prettier|index|third-party).js\"",
     "build": "node --max-old-space-size=3072 ./scripts/build/build.js",
153d2d05 fix(typescript): stable parens for function type in arrow return type (#5790)

~~~

**Solver note**

~~~
Nested TSParenthesizedType is the gap, since needsParens only delegates from outer to inner parens for some parents. I'm checking single, double and triple parens in every type position against the single-paren output.


~~~

#### 6. bash

~~~
cd /testbed; cat > /tmp/cmp.js <<'E'
const p=require("/testbed/src/index.js");
const T={
"cond ext":["type A = 0 extends @ ? 5 : 6",["1 extends 2 ? 3 : 4"]],
"cond check":["type A = @ extends 4 ? 5 : 6",["1 extends 2 ? 3 : 4","() => void"]],
"cond true":["type A = 0 extends 1 ? @ : 6",["1 extends 2 ? 3 : 4"]],
"cond false":["type A = 0 extends 1 ? 5 : @",["1 extends 2 ? 3 : 4"]],
"idx obj":['type A = @["foo"]',["number | string","keyof T","A & B","() => void","new () => void","T","typeof a","A extends B ? C : D"]],
"idx idx":['type A = T[@]',["number | string","keyof T"]],
"array":["type A = @[]",["number | string","keyof T","A & B","() => void","T","infer U"]],
"keyof":["type A = keyof @",["A | B","A & B","keyof T","T","() => void"]],
"readonly":["type A = readonly @",["A[]","A | B"]],
"opt":["type A = [@?]",["A | B","keyof T","() => void"]],
"rest":["type A = [...@]",["A | B","A[]"]],
"union":["type A = @ | C",["A | B","A & B","() => void","keyof T","A extends B ? C : D"]],
"inter":["type A = @ & C",["A | B","() => void","A extends B ? C : D"]],
"alias":["type A = @",["A | B","() => void"]],
"annot":["let a: @",["A | B","() => void"]],
"arrow ret":["const f = (): @ => null",["() => void","A | B","new () => void"]],
"fn ret":["function f(): @ {}",["() => void","A | B"]],
"fntype ret":["type A = () => @",["() => void","A | B"]],
"param":["function f(a: @) {}",["{ a: string }","A | B"]],
"constraint":["class F<T extends @> {}",["A | B"]],
"default":["class F<T = @> {}",["A | B"]],
"arg":["type A = P<@>",["A | B","() => void"]],
"as":["const a = b as @",["A | B","() => void"]],
"as arr":["const a = b as @[]",["A | B"]],
"assert":["const a = <@>b",["A | B"]],
"pred":["function f(a): a is @ {}",["A | B"]],
"mapped":["type A = { [K in @]: @ }",["A | B","keyof T"]],
"comment":["type A = @[]",["/* c */ A | B","A | B /* c */"]],
"long":["type A = keyof @",["Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | Cccccccccccccc"]],
"longarr":["type A = @[]",["Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | Cccccccccccccc"]],
"longunion":["type A = D | @",["Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | Cccccccccccccc"]],
};
const f=s=>{try{return p.format(s,{parser:"typescript"}).trim()}catch(e){return "ERR "+e.message.split("\n")[0]}};
let bad=0;
for(const k in T)for(const t of T[k][1]){const o=[1,2,3].map(n=>f(T[k][0].replace(/@/g,"(".repeat(n)+t+")".repeat(n))));
const ok=o[0]===o[1]&&o[1]===o[2]; if(!ok)bad++;
console.log((ok?"ok   ":"DIFF ")+k+": "+o[0]+(ok?"":"\n       2: "+o[1]+"\n       3: "+o[2]));}
console.log("bad",bad);
E
node /tmp/cmp.js; cat tests/typescript_optional_type/complex.ts tests/typescript_rest_type/simple.ts; head -40 tests/typescript_keyof/__snapshots__/*; grep -rn "postprocess" src --include=*.js | grep -v "^src/language-js/postprocess"
~~~

**Result 6**

~~~
exit code 0, 1.5s
DIFF cond ext: type A = 0 extends (1 extends 2 ? 3 : 4) ? 5 : 6;
       2: type A = 0 extends 1 extends 2 ? 3 : 4 ? 5 : 6;
       3: type A = 0 extends 1 extends 2 ? 3 : 4 ? 5 : 6;
DIFF cond check: type A = (1 extends 2 ? 3 : 4) extends 4 ? 5 : 6;
       2: type A = 1 extends 2 ? 3 : 4 extends 4 ? 5 : 6;
       3: type A = 1 extends 2 ? 3 : 4 extends 4 ? 5 : 6;
DIFF cond check: type A = (() => void) extends 4 ? 5 : 6;
       2: type A = () => void extends 4 ? 5 : 6;
       3: type A = () => void extends 4 ? 5 : 6;
DIFF cond true: type A = 0 extends 1 ? (1 extends 2 ? 3 : 4) : 6;
       2: type A = 0 extends 1 ? 1 extends 2 ? 3 : 4 : 6;
       3: type A = 0 extends 1 ? 1 extends 2 ? 3 : 4 : 6;
DIFF cond false: type A = 0 extends 1 ? 5 : (1 extends 2 ? 3 : 4);
       2: type A = 0 extends 1 ? 5 : 1 extends 2 ? 3 : 4;
       3: type A = 0 extends 1 ? 5 : 1 extends 2 ? 3 : 4;
DIFF idx obj: type A = (number | string)["foo"];
       2: type A = number | string["foo"];
       3: type A = number | string["foo"];
DIFF idx obj: type A = (keyof T)["foo"];
       2: type A = keyof T["foo"];
       3: type A = keyof T["foo"];
DIFF idx obj: type A = (A & B)["foo"];
       2: type A = A & B["foo"];
       3: type A = A & B["foo"];
DIFF idx obj: type A = (() => void)["foo"];
       2: type A = () => void["foo"];
       3: type A = () => void["foo"];
DIFF idx obj: type A = (new () => void)["foo"];
       2: type A = new () => void["foo"];
       3: type A = new () => void["foo"];
DIFF idx obj: type A = (T)["foo"];
       2: type A = T["foo"];
       3: type A = T["foo"];
DIFF idx obj: type A = (typeof a)["foo"];
       2: type A = typeof a["foo"];
       3: type A = typeof a["foo"];
DIFF idx obj: type A = (A extends B ? C : D)["foo"];
       2: type A = A extends B ? C : D["foo"];
       3: type A = A extends B ? C : D["foo"];
DIFF idx idx: type A = T[(number | string)];
       2: type A = T[number | string];
       3: type A = T[number | string];
DIFF idx idx: type A = T[(keyof T)];
       2: type A = T[keyof T];
       3: type A = T[keyof T];
ok   array: type A = (number | string)[];
ok   array: type A = (keyof T)[];
ok   array: type A = (A & B)[];
ok   array: type A = (() => void)[];
ok   array: type A = (T)[];
ok   array: type A = (infer U)[];
DIFF keyof: type A = keyof (A | B);
       2: type A = keyof (A | B);
       3: type A = keyof A | B;
DIFF keyof: type A = keyof (A & B);
       2: type A = keyof (A & B);
       3: type A = keyof A & B;
DIFF keyof: type A = keyof (keyof T);
       2: type A = keyof (keyof T);
       3: type A = keyof keyof T;
DIFF keyof: type A = keyof (T);
       2: type A = keyof (T);
       3: type A = keyof T;
DIFF keyof: type A = keyof (() => void);
       2: type A = keyof (() => void);
       3: type A = keyof () => void;
DIFF readonly: type A = readonly (A[]);
       2: type A = readonly (A[]);
       3: type A = readonly A[];
DIFF readonly: type A = readonly (A | B);
       2: type A = readonly (A | B);
       3: type A = readonly A | B;
DIFF opt: type A = [(A | B)?];
       2: type A = [(A | B)?];
       3: type A = [A | B?];
DIFF opt: type A = [(keyof T)?];
       2: type A = [(keyof T)?];
       3: type A = [keyof T?];
DIFF opt: type A = [(() => void)?];
       2: type A = [(() => void)?];
       3: type A = [() => void?];
DIFF rest: type A = [...(A | B)];
       2: type A = [...A | B];
       3: type A = [...A | B];
DIFF rest: type A = [...(A[])];
       2: type A = [...A[]];
       3: type A = [...A[]];
DIFF union: type A = (A | B) | C;
       2: type A = A | B | C;
       3: type A = A | B | C;
DIFF union: type A = (A & B) | C;
       2: type A = A & B | C;
       3: type A = A & B | C;
DIFF union: type A = (() => void) | C;
       2: type A = () => void | C;
       3: type A = () => void | C;
DIFF union: type A = (keyof T) | C;
       2: type A = keyof T | C;
       3: type A = keyof T | C;
DIFF union: type A = (A extends B ? C : D) | C;
       2: type A = A extends B ? C : D | C;
       3: type A = A extends B ? C : D | C;
DIFF inter: type A = (A | B) & C;
       2: type A = A | B & C;
       3: type A = A | B & C;
DIFF inter: type A = (() => void) & C;
       2: type A = () => void & C;
       3: type A = () => void & C;
DIFF inter: type A = (A extends B ? C : D) & C;
       2: type A = A extends B ? C : D & C;
       3: type A = A extends B ? C : D & C;
ok   alias: type A = A | B;
ok   alias: type A = () => void;
ok   annot: let a: A | B;
ok   annot: let a: () => void;
ok   arrow ret: const f = (): (() => void) => null;
ok   arrow ret: const f = (): A | B => null;
ok   arrow ret: const f = (): new () => void => null;
ok   fn ret: function f(): () => void {}
ok   fn ret: function f(): A | B {}
ok   fntype ret: type A = () => () => void;
ok   fntype ret: type A = () => A | B;
ok   param: function f(a: { a: string }) {}
ok   param: function f(a: A | B) {}
ok   constraint: class F<T extends A | B> {}
ok   default: class F<T = A | B> {}
ok   arg: type A = P<A | B>;
ok   arg: type A = P<() => void>;
DIFF as: const a = b as (A | B);
       2: const a = b as A | B;
       3: const a = b as A | B;
DIFF as: const a = b as (() => void);
       2: const a = b as () => void;
       3: const a = b as () => void;
ok   as arr: const a = b as (A | B)[];
DIFF assert: const a = <(A | B)>b;
       2: const a = <A | B>b;
       3: const a = <A | B>b;
ok   pred: function f(a): a is A | B {}
DIFF mapped: type A = { [K in A | B]: (A | B) };
       2: type A = { [K in A | B]: A | B };
       3: type A = { [K in A | B]: A | B };
DIFF mapped: type A = { [K in keyof T]: (keyof T) };
       2: type A = { [K in keyof T]: keyof T };
       3: type A = { [K in keyof T]: keyof T };
ok   comment: type A = (/* c */ A | B)[];
ok   comment: type A = (A | B /* c */)[];
DIFF long: type A = keyof (
  | Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | Cccccccccccccc
);
       2: type A = keyof (
  | Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | Cccccccccccccc);
       3: type A = keyof
  | Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | Cccccccccccccc;
DIFF longarr: type A = (
  | Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | Cccccccccccccc
)[];
       2: type A = (
  | Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | Cccccccccccccc)[];
       3: type A = (
  | Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | Cccccccccccccc)[];
DIFF longunion: type A =
  | D
  | (
      | Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
      | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
      | Cccccccccccccc
    );
       2: type A =
  | D
  |
      | Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
      | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
      | Cccccccccccccc;
       3: type A =
  | D
  |
      | Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
      | Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
      | Cccccccccccccc
    ;
bad 43
(node:208) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
type T = [("a" | "b")?];
type X = [...number[]];
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`keyof.ts 1`] = `
====================================options=====================================
parsers: ["typescript"]
printWidth: 80
                                                                                | printWidth
=====================================input======================================
type A = keyof (T | U);
type B = keyof (X & Y);
type C = keyof T | U;
type D = keyof X & Y;
type E = (keyof T)[];
type F = ((keyof T))[];


=====================================output=====================================
type A = keyof (T | U);
type B = keyof (X & Y);
type C = keyof T | U;
type D = keyof X & Y;
type E = (keyof T)[];
type F = (keyof T)[];

================================================================================
`;
src/language-markdown/printer-markdown.js:79:        postprocessor: fill
src/language-markdown/printer-markdown.js:701:  const postprocessor = events.postprocessor || concat;
src/language-markdown/printer-markdown.js:751:  return postprocessor(parts);
src/language-js/parser-flow.js:7:const postprocess = require("./postprocess");
src/language-js/parser-flow.js:32:  return postprocess(ast, Object.assign({}, opts, { originalText: text }));
src/language-js/parser-babylon.js:9:const postprocess = require("./postprocess");
src/language-js/parser-babylon.js:88:    return postprocess(ast, Object.assign({}, opts, { originalText: text }));
src/language-js/parser-typescript.js:7:const postprocess = require("./postprocess");
src/language-js/parser-typescript.js:35:  return postprocess(ast, Object.assign({}, opts, { originalText: text }));

~~~

**Solver note**

~~~
The bug affects more than the four examples, including rest, union, intersection, array, keyof and long unions, though single-paren output is correct for all of them. I'm writing tests first, with snapshots drawn from the issue and the single-paren reference.


~~~

#### 7. create

~~~
{
 "path": "/testbed/tests/typescript_double_parens/jsfmt.spec.js",
 "content": "run_spec(__dirname, [\"typescript\"]);\n"
}
~~~

**Result 7**

~~~
Created /testbed/tests/typescript_double_parens/jsfmt.spec.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/tests/typescript_double_parens/issue.ts",
 "content": "// Correct\ntype T1 = 0 extends (1 extends 2  ? 3 : 4) ? 5 : 6\n// Bug\ntype T1_bug = 0 extends ((1 extends 2  ? 3 : 4)) ? 5 : 6\n\n// Correct\ntype T2 = (0 extends 1 ? 2 : 3) extends 4 ? 5 : 6\n// Bug\ntype T2_bug = ((0 extends 1 ? 2 : 3)) extends 4 ? 5 : 6\n\n// Correct\ntype T3 = (number | string)[\"toString\"]\n// Bug\ntype T3_bug = ((number | string))[\"toString\"]\n\n// Correct\ntype T4 = (keyof T1)[\"foo\"]\n// Bug\ntype T4_bug = ((keyof T1))[\"foo\"]\n"
}
~~~

**Result 8**

~~~
Created /testbed/tests/typescript_double_parens/issue.ts. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/tests/typescript_double_parens/nested.ts",
 "content": "type Triple = (((keyof T)))[\"foo\"];\ntype Fn = ((() => void))[\"foo\"];\ntype FnCheck = ((() => void)) extends A ? B : C;\ntype Arr = (((A | B)))[];\ntype Keyof = keyof (((A | B)));\ntype Readonly1 = readonly (((A[])));\ntype Optional = [(((A | B)))?];\ntype Rest = [...((A | B))];\ntype Union = ((() => void)) | A;\ntype Intersection = ((A | B)) & C;\ntype Comment = ((/* comment */ A | B)) & C;\n\ntype LongKeyof = keyof ((AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA | BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB | CCCCCCCCCCC));\ntype LongUnion = D | ((AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA | BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB | CCCCCCCCCCC));\n\n// Parentheses that are not needed are still removed\ntype Alias = ((A | B));\ntype Argument = Foo<((A | B))>;\nlet annotation: ((A | B));\nclass Foo<T extends ((A | B)) = ((A))> {}\n\nconst arrow = (): ((() => void)) => null;\nconst as = foo as ((A | B))[];\n"
}
~~~

**Result 9**

~~~
Created /testbed/tests/typescript_double_parens/nested.ts. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/tests/typescript_double_parens/__snapshots__/jsfmt.spec.js.snap",
 "content": "// Jest Snapshot v1, https://goo.gl/fbAQLP\n\nexports[`issue.ts 1`] = `\n====================================options=====================================\nparsers: [\"typescript\"]\nprintWidth: 80\n                                                                                | printWidth\n=====================================input======================================\n// Correct\ntype T1 = 0 extends (1 extends 2  ? 3 : 4) ? 5 : 6\n// Bug\ntype T1_bug = 0 extends ((1 extends 2  ? 3 : 4)) ? 5 : 6\n\n// Correct\ntype T2 = (0 extends 1 ? 2 : 3) extends 4 ? 5 : 6\n// Bug\ntype T2_bug = ((0 extends 1 ? 2 : 3)) extends 4 ? 5 : 6\n\n// Correct\ntype T3 = (number | string)[\"toString\"]\n// Bug\ntype T3_bug = ((number | string))[\"toString\"]\n\n// Correct\ntype T4 = (keyof T1)[\"foo\"]\n// Bug\ntype T4_bug = ((keyof T1))[\"foo\"]\n\n=====================================output=====================================\n// Correct\ntype T1 = 0 extends (1 extends 2 ? 3 : 4) ? 5 : 6;\n// Bug\ntype T1_bug = 0 extends (1 extends 2 ? 3 : 4) ? 5 : 6;\n\n// Correct\ntype T2 = (0 extends 1 ? 2 : 3) extends 4 ? 5 : 6;\n// Bug\ntype T2_bug = (0 extends 1 ? 2 : 3) extends 4 ? 5 : 6;\n\n// Correct\ntype T3 = (number | string)[\"toString\"];\n// Bug\ntype T3_bug = (number | string)[\"toString\"];\n\n// Correct\ntype T4 = (keyof T1)[\"foo\"];\n// Bug\ntype T4_bug = (keyof T1)[\"foo\"];\n\n================================================================================\n`;\n\nexports[`nested.ts 1`] = `\n====================================options=====================================\nparsers: [\"typescript\"]\nprintWidth: 80\n                                                                                | printWidth\n=====================================input======================================\ntype Triple = (((keyof T)))[\"foo\"];\ntype Fn = ((() => void))[\"foo\"];\ntype FnCheck = ((() => void)) extends A ? B : C;\ntype Arr = (((A | B)))[];\ntype Keyof = keyof (((A | B)));\ntype Readonly1 = readonly (((A[])));\ntype Optional = [(((A | B)))?];\ntype Rest = [...((A | B))];\ntype Union = ((() => void)) | A;\ntype Intersection = ((A | B)) & C;\ntype Comment = ((/* comment */ A | B)) & C;\n\ntype LongKeyof = keyof ((AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA | BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB | CCCCCCCCCCC));\ntype LongUnion = D | ((AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA | BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB | CCCCCCCCCCC));\n\n// Parentheses that are not needed are still removed\ntype Alias = ((A | B));\ntype Argument = Foo<((A | B))>;\nlet annotation: ((A | B));\nclass Foo<T extends ((A | B)) = ((A))> {}\n\nconst arrow = (): ((() => void)) => null;\nconst as = foo as ((A | B))[];\n\n=====================================output=====================================\ntype Triple = (keyof T)[\"foo\"];\ntype Fn = (() => void)[\"foo\"];\ntype FnCheck = (() => void) extends A ? B : C;\ntype Arr = (A | B)[];\ntype Keyof = keyof (A | B);\ntype Readonly1 = readonly (A[]);\ntype Optional = [(A | B)?];\ntype Rest = [...(A | B)];\ntype Union = (() => void) | A;\ntype Intersection = (A | B) & C;\ntype Comment = (/* comment */ A | B) & C;\n\ntype LongKeyof = keyof (\n  | AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA\n  | BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB\n  | CCCCCCCCCCC\n);\ntype LongUnion =\n  | D\n  | (\n      | AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA\n      | BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB\n      | CCCCCCCCCCC\n    );\n\n// Parentheses that are not needed are still removed\ntype Alias = A | B;\ntype Argument = Foo<A | B>;\nlet annotation: A | B;\nclass Foo<T extends A | B = A> {}\n\nconst arrow = (): (() => void) => null;\nconst as = foo as (A | B)[];\n\n================================================================================\n`;\n"
}
~~~

**Result 10**

~~~
Created /testbed/tests/typescript_double_parens/__snapshots__/jsfmt.spec.js.snap. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
cd /testbed; npx jest --ci tests/typescript_double_parens 2>&1 | head -120
~~~

**Result 11**

~~~
exit code 0, 2.2s
jest-haste-map: @providesModule naming collision:
  Duplicate module name: D
  Paths: /testbed/tests/flow/require/ProvidesModuleD.js collides with /testbed/tests/flow/declare_export/ProvidesModuleD.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: A
  Paths: /testbed/tests/flow/require/ProvidesModuleA.js collides with /testbed/tests/flow/declare_export/ProvidesModuleA.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: Dupe
  Paths: /testbed/tests/flow/incremental_delete/dupe2.js collides with /testbed/tests/flow/incremental_delete/dupe1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportAllFrom_Source1
  Paths: /testbed/tests/flow/es6modules/ES6_ExportAllFrom_Source1.js collides with /testbed/tests/flow/declare_export/ES6_ExportAllFrom_Source1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportAllFrom_Intermediary2
  Paths: /testbed/tests/flow/es6modules/ES6_ExportAllFrom_Intermediary2.js collides with /testbed/tests/flow/declare_export/ES6_ExportAllFrom_Intermediary2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportFrom_Intermediary1
  Paths: /testbed/tests/flow/es6modules/ES6_ExportFrom_Intermediary1.js collides with /testbed/tests/flow/declare_export/ES6_ExportFrom_Intermediary1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: CJSDefault
  Paths: /testbed/tests/flow/es6modules/ProvidesModuleCJSDefault.js collides with /testbed/tests/flow/declare_export/ProvidesModuleCJSDefault.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_Default_NamedFunction1
  Paths: /testbed/tests/flow/es6modules/ES6_Default_NamedFunction1.js collides with /testbed/tests/flow/declare_export/ES6_Default_NamedFunction1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_Default_NamedFunction2
  Paths: /testbed/tests/flow/es6modules/ES6_Default_NamedFunction2.js collides with /testbed/tests/flow/declare_export/ES6_Default_NamedFunction2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportFrom_Source2
  Paths: /testbed/tests/flow/es6modules/ES6_ExportFrom_Source2.js collides with /testbed/tests/flow/declare_export/ES6_ExportFrom_Source2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_Default_AnonFunction1
  Paths: /testbed/tests/flow/es6modules/ES6_Default_AnonFunction1.js collides with /testbed/tests/flow/declare_export/ES6_Default_AnonFunction1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportAllFrom_Source2
  Paths: /testbed/tests/flow/es6modules/ES6_ExportAllFrom_Source2.js collides with /testbed/tests/flow/declare_export/ES6_ExportAllFrom_Source2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: CommonJS_Clobbering_Class
  Paths: /testbed/tests/flow/es6modules/CommonJS_Clobbering_Class.js collides with /testbed/tests/flow/declare_export/CommonJS_Clobbering_Class.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: CommonJS_Named
  Paths: /testbed/tests/flow/es6modules/CommonJS_Named.js collides with /testbed/tests/flow/declare_export/CommonJS_Named.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportFrom_Intermediary2
  Paths: /testbed/tests/flow/es6modules/ES6_ExportFrom_Intermediary2.js collides with /testbed/tests/flow/declare_export/ES6_ExportFrom_Intermediary2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_Named1
  Paths: /testbed/tests/flow/es6modules/ES6_Named1.js collides with /testbed/tests/flow/declare_export/ES6_Named1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportAllFrom_Intermediary1
  Paths: /testbed/tests/flow/es6modules/ES6_ExportAllFrom_Intermediary1.js collides with /testbed/tests/flow/declare_export/ES6_ExportAllFrom_Intermediary1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: CommonJS_Clobbering_Lit
  Paths: /testbed/tests/flow/es6modules/CommonJS_Clobbering_Lit.js collides with /testbed/tests/flow/declare_export/CommonJS_Clobbering_Lit.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6Default
  Paths: /testbed/tests/flow/es6modules/ProvidesModuleES6Default.js collides with /testbed/tests/flow/declare_export/ProvidesModuleES6Default.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_Default_AnonFunction2
  Paths: /testbed/tests/flow/es6modules/ES6_Default_AnonFunction2.js collides with /testbed/tests/flow/declare_export/ES6_Default_AnonFunction2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_Default_NamedClass1
  Paths: /testbed/tests/flow/es6modules/ES6_Default_NamedClass1.js collides with /testbed/tests/flow/declare_export/ES6_Default_NamedClass1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_Default_NamedClass2
  Paths: /testbed/tests/flow/es6modules/ES6_Default_NamedClass2.js collides with /testbed/tests/flow/declare_export/ES6_Default_NamedClass2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_Named2
  Paths: /testbed/tests/flow/es6modules/ES6_Named2.js collides with /testbed/tests/flow/declare_export/ES6_Named2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportFrom_Source1
  Paths: /testbed/tests/flow/es6modules/ES6_ExportFrom_Source1.js collides with /testbed/tests/flow/declare_export/ES6_ExportFrom_Source1.js

This warning is caused by a @providesModule declaration with the same name across two different files.

~~~

**Assistant**

~~~
The tests fail as expected; now the fix. Collapsing nested `TSParenthesizedType` nodes in `postprocess` makes the printer and `needsParens` see one pair, which replaces the partial delegation logic.
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/language-js/postprocess.js",
 "old": "        break;\n      }\n    }\n  });",
 "new": "        break;\n      }\n      // Collapse redundant nested parentheses: `((T))` -> `(T)`.\n      // Children are visited first, so there's at most one nested level here.\n      case \"TSParenthesizedType\": {\n        if (node.typeAnnotation.type === \"TSParenthesizedType\") {\n          node.typeAnnotation = node.typeAnnotation.typeAnnotation;\n        }\n        break;\n      }\n    }\n  });"
}
~~~

**Result 12**

~~~
Edited /testbed/src/language-js/postprocess.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/language-js/postprocess.js",
 "old": "// fix unexpected locEnd caused by --no-semi style\nfunction",
 "new": "// - fix unexpected locEnd caused by --no-semi style\n// - collapse nested parentheses around TypeScript types\nfunction"
}
~~~

**Result 13**

~~~
Edited /testbed/src/language-js/postprocess.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/language-js/needs-parens.js",
 "old": "        getUnparenthesizedNode(node).type === \"TSFunctionType\" &&",
 "new": "        node.typeAnnotation.type === \"TSFunctionType\" &&"
}
~~~

**Result 14**

~~~
Edited /testbed/src/language-js/needs-parens.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/language-js/needs-parens.js",
 "old": "      if (\n        (parent.type === \"TSTypeParameter\" ||\n          parent.type === \"TypeParameter\" ||\n          parent.type === \"TSTypeAliasDeclaration\" ||\n          parent.type === \"TSTypeAnnotation\" ||\n          parent.type === \"TSParenthesizedType\" ||\n          parent.type === \"TSTypeParameterInstantiation\") &&\n        (grandParent.type !== \"TSTypeOperator\" &&\n          grandParent.type !== \"TSOptionalType\")\n      ) {\n        return false;\n      }\n      // Delegate to inner TSParenthesizedType\n      if (\n        node.typeAnnotation.type === \"TSParenthesizedType\" &&\n        parent.type !== \"TSArrayType\"\n      ) {\n        return false;\n      }\n      return true;\n    }",
 "new": "      // Nested TSParenthesizedType nodes are collapsed in postprocess.js\n      return !(\n        parent.type === \"TSTypeParameter\" ||\n        parent.type === \"TypeParameter\" ||\n        parent.type === \"TSTypeAliasDeclaration\" ||\n        parent.type === \"TSTypeAnnotation\" ||\n        parent.type === \"TSTypeParameterInstantiation\"\n      );\n    }"
}
~~~

**Result 15**

~~~
Edited /testbed/src/language-js/needs-parens.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/language-js/needs-parens.js",
 "old": "function getUnparenthesizedNode(node) {\n  return node.type === \"TSParenthesizedType\"\n    ? getUnparenthesizedNode(node.typeAnnotation)\n    : node;\n}\n\n",
 "new": ""
}
~~~

**Result 16**

~~~
Edited /testbed/src/language-js/needs-parens.js (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; sed -n 652,684p CHANGELOG.unreleased.md; node /tmp/cmp.js 2>/dev/null | grep -A2 \"DIFF\\|bad\"\ncat > /tmp/c.js <<'E'\nconst p=require(\"/testbed/src/index.js\");\nfor(const s of [\"type A = (/* a */ (B | C))[]\",\"type A = ((B | C) /* a */)[]\",\"type A = keyof (\\n// a\\n(B | C))\",\"type A = /* 0 */ ((B | C))['x']\",\"type A = ((B | C)) /* 1 */ | D\"]) console.log(p.format(s,{parser:\"typescript\"}));\nE\nnode /tmp/c.js 2>/dev/null\nnpx jest --ci 2>&1 | grep -v \"haste\\|Duplicate\\|Paths:\\|providesModule\\|^$\" | tail -60\nAST_COMPARE=1 npx jest --ci tests/typescript 2>&1 | tail -6; npx eslint src/language-js tests/typescript_double_parens/jsfmt.spec.js",
 "timeout_s": 1200
}
~~~

**Result 17**

~~~
exit code 0, 71.5s
// Input
return a
  .b()
  .c()
  // Comment
  ?.d()

// Prettier (stable)
return a
  .b()
  .c()
  ?.// Comment
  d();

// Prettier (master)
return (
  a
    .b()
    .c()
    // Comment
    ?.d()
);
```

#### JavaScript: Fix inconsistent indentation in switch statement ([#6514] by [@sosukesuzuki])

<!-- prettier-ignore -->
```js
// Input
switch ($veryLongAndVeryVerboseVariableName && $anotherVeryLongAndVeryVerboseVariableName) {
}

switch ($longButSlightlyShorterVariableName && $anotherSlightlyShorterVariableName) {
bad 0
type A = (/* a */ B | C)[];

type A = (B | C /* a */)[];

type A = keyof (// a
B | C);

type A = /* 0 */ (B | C)["x"];

type A = (B | C) /* 1 */ | D;

PASS tests/stylefmt/nested-indention/jsfmt.spec.js
PASS tests/stylefmt/media-queries-ranges/jsfmt.spec.js
PASS tests/stylefmt/nested-indention-2/jsfmt.spec.js
PASS tests/stylefmt/custom-properties/jsfmt.spec.js
PASS tests/stylefmt/comment-in-rules/jsfmt.spec.js
PASS tests/stylefmt/nested-atrule/jsfmt.spec.js
PASS tests/stylefmt/font-face/jsfmt.spec.js
PASS tests/stylefmt/media-indent-with-import/jsfmt.spec.js
PASS tests/stylefmt/nested-2/jsfmt.spec.js
PASS tests/stylefmt/color-hex-lowercase/jsfmt.spec.js
PASS tests/stylefmt/content/jsfmt.spec.js
PASS tests/stylefmt/nested-mixin-2/jsfmt.spec.js
PASS tests/stylefmt/nested/jsfmt.spec.js
PASS tests/stylefmt/shorthand-with-sass-variables/jsfmt.spec.js
PASS tests/stylefmt/charset-2/jsfmt.spec.js
PASS tests/stylefmt/attr-selector/jsfmt.spec.js
PASS tests/stylefmt/data-url/jsfmt.spec.js
PASS tests/stylefmt/charset/jsfmt.spec.js
PASS tests/stylefmt/comment/jsfmt.spec.js
PASS tests/stylefmt/at-media/jsfmt.spec.js
PASS tests/stylefmt/import/jsfmt.spec.js
PASS tests/css_selector_call/jsfmt.spec.js
PASS tests/css_empty/jsfmt.spec.js
PASS tests/css_modules/jsfmt.spec.js
PASS tests/css_atword/jsfmt.spec.js
PASS tests/css_composes/jsfmt.spec.js
PASS tests/css_fill_value/jsfmt.spec.js
PASS tests/css_postcss_plugins/jsfmt.spec.js
PASS tests/css_params/jsfmt.spec.js
PASS tests/css_selector_string/jsfmt.spec.js
PASS tests/css_inline_url/jsfmt.spec.js
PASS tests/css_color/jsfmt.spec.js
PASS tests/css_character_escaping/jsfmt.spec.js
PASS tests/css_selector_list/jsfmt.spec.js
PASS tests/css_important/jsfmt.spec.js
PASS tests/css_parens/jsfmt.spec.js
PASS tests/css_yaml/jsfmt.spec.js
PASS tests/css_long_rule/jsfmt.spec.js
PASS tests/css_indent/jsfmt.spec.js
PASS tests/css_bom/jsfmt.spec.js
PASS tests/css_pseudo_call/jsfmt.spec.js
PASS tests/range_vue/jsfmt.spec.js
PASS tests/css_case/jsfmt.spec.js
PASS tests/css_combinator/jsfmt.spec.js
PASS tests/multiparser_vue/jsfmt.spec.js
PASS tests/css_comments/jsfmt.spec.js
PASS tests/css_numbers/jsfmt.spec.js
PASS tests/range_css/jsfmt.spec.js
PASS tests/css_variables/jsfmt.spec.js
PASS tests/cursor_css/jsfmt.spec.js
PASS tests/css_grid/jsfmt.spec.js
PASS tests/css_prefix/jsfmt.spec.js
PASS tests/css_colon/jsfmt.spec.js
PASS tests/css_atrule/jsfmt.spec.js
PASS tests/flow/return/jsfmt.spec.js
Test Suites: 939 passed, 939 total
Tests:       6064 passed, 6064 total
Snapshots:   4786 passed, 4786 total
Time:        53.927s
Ran all test suites.

Test Suites: 102 passed, 102 total
Tests:       560 passed, 560 total
Snapshots:   280 passed, 280 total
Time:        6.948s
Ran all test suites matching /tests\/typescript/i.
Warning: React version not specified in eslint-plugin-react settings. See https://github.com/yannickcr/eslint-plugin-react#configuration .

~~~

**Assistant**

~~~
All green. The last piece is the changelog entry this project expects.
~~~

#### 18. edit

~~~
{
 "path": "/testbed/CHANGELOG.unreleased.md",
 "old": "#### Handlebars: Fix --single-quote option on html attributes",
 "new": "#### TypeScript: Keep necessary parentheses around types wrapped in multiple pairs of parentheses\n\n<!-- prettier-ignore -->\n```ts\n// Input\ntype A = 0 extends ((1 extends 2 ? 3 : 4)) ? 5 : 6;\ntype B = ((number | string))[\"toString\"];\ntype C = ((keyof T))[\"foo\"];\n\n// Output (Prettier stable)\ntype A = 0 extends 1 extends 2 ? 3 : 4 ? 5 : 6;\ntype B = number | string[\"toString\"];\ntype C = keyof T[\"foo\"];\n\n// Output (Prettier master)\ntype A = 0 extends (1 extends 2 ? 3 : 4) ? 5 : 6;\ntype B = (number | string)[\"toString\"];\ntype C = (keyof T)[\"foo\"];\n```\n\n#### Handlebars: Fix --single-quote option on html attributes"
}
~~~

**Result 18**

~~~
Edited /testbed/CHANGELOG.unreleased.md (1 replacement(s)).
~~~

#### 19. bash

~~~
cd /testbed; git status --short; git diff src
~~~

**Result 19**

~~~
exit code 0, 0.2s
 M CHANGELOG.unreleased.md
 M package.json
 M src/language-js/needs-parens.js
 M src/language-js/postprocess.js
?? tests/typescript_double_parens/
diff --git a/src/language-js/needs-parens.js b/src/language-js/needs-parens.js
index 014c16da..0b8f1212 100644
--- a/src/language-js/needs-parens.js
+++ b/src/language-js/needs-parens.js
@@ -388,7 +388,7 @@ function needsParens(path, options) {
        *                 ^          ^
        */
       if (
-        getUnparenthesizedNode(node).type === "TSFunctionType" &&
+        node.typeAnnotation.type === "TSFunctionType" &&
         parent.type === "TSTypeAnnotation" &&
         grandParent.type === "ArrowFunctionExpression" &&
         grandParent.returnType === parent
@@ -396,26 +396,14 @@ function needsParens(path, options) {
         return true;
       }

-      if (
-        (parent.type === "TSTypeParameter" ||
-          parent.type === "TypeParameter" ||
-          parent.type === "TSTypeAliasDeclaration" ||
-          parent.type === "TSTypeAnnotation" ||
-          parent.type === "TSParenthesizedType" ||
-          parent.type === "TSTypeParameterInstantiation") &&
-        (grandParent.type !== "TSTypeOperator" &&
-          grandParent.type !== "TSOptionalType")
-      ) {
-        return false;
-      }
-      // Delegate to inner TSParenthesizedType
-      if (
-        node.typeAnnotation.type === "TSParenthesizedType" &&
-        parent.type !== "TSArrayType"
-      ) {
-        return false;
-      }
-      return true;
+      // Nested TSParenthesizedType nodes are collapsed in postprocess.js
+      return !(
+        parent.type === "TSTypeParameter" ||
+        parent.type === "TypeParameter" ||
+        parent.type === "TSTypeAliasDeclaration" ||
+        parent.type === "TSTypeAnnotation" ||
+        parent.type === "TSTypeParameterInstantiation"
+      );
     }

     case "SequenceExpression":
@@ -786,12 +774,6 @@ function isStatement(node) {
   );
 }

-function getUnparenthesizedNode(node) {
-  return node.type === "TSParenthesizedType"
-    ? getUnparenthesizedNode(node.typeAnnotation)
-    : node;
-}
-
 function endsWithRightBracket(node) {
   switch (node.type) {
     case "ObjectExpression":
diff --git a/src/language-js/postprocess.js b/src/language-js/postprocess.js
index cdd12d36..aadef854 100644
--- a/src/language-js/postprocess.js
+++ b/src/language-js/postprocess.js
@@ -2,7 +2,8 @@

 const { getLast } = require("../common/util");

-// fix unexpected locEnd caused by --no-semi style
+// - fix unexpected locEnd caused by --no-semi style
+// - collapse nested parentheses around TypeScript types
 function postprocess(ast, options) {
   visitNode(ast, node => {
     switch (node.type) {
@@ -13,6 +14,14 @@ function postprocess(ast, options) {
         }
         break;
       }
+      // Collapse redundant nested parentheses: `((T))` -> `(T)`.
+      // Children are visited first, so there's at most one nested level here.
+      case "TSParenthesizedType": {
+        if (node.typeAnnotation.type === "TSParenthesizedType") {
+          node.typeAnnotation = node.typeAnnotation.typeAnnotation;
+        }
+        break;
+      }
     }
   });


~~~

**Assistant**

~~~
Prettier now formats a TypeScript type the same way however many pairs of parentheses surround it, so all four `_bug` examples from the issue match their correct versions. The full test suite passes, including the new tests. The TypeScript tests also pass with `AST_COMPARE`, which checks that formatting doesn't change the meaning of the code.

**Cause:** with nested parentheses, the outer pair was dropped on the assumption that the inner pair would be printed, but the inner pair was then usually dropped too. This also affected types the issue doesn't mention: rest, union and intersection members, and `keyof`, `readonly` and optional types with three or more pairs. Long unions in double parentheses were also laid out badly.

**Fix:**
- **`src/language-js/postprocess.js`**: nested parentheses around a type are reduced to one pair right after parsing, so everything later sees `((T))` as `(T)`.
- **`src/language-js/needs-parens.js`**: I removed the special handling for nested parentheses, which is no longer needed. Output for single parentheses is unchanged.

**Side effect:** a few harmless double parentheses that used to be removed completely now keep one pair. For example, `T[((keyof U))]` becomes `T[(keyof U)]`, which is how the single-pair version already printed.

**Tests:** these are in `tests/typescript_double_parens/`. They cover the issue's input exactly, the other type positions, a comment inside the parentheses, and cases where unneeded parentheses should still be removed.

**Changelog:** I added an entry to `CHANGELOG.unreleased.md`, but it still needs the PR link and author. `package.json` was already modified before I started, and I left it alone.
~~~

Session completed.
