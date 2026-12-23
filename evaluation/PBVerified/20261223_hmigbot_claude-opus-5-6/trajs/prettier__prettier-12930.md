# prettier__prettier-12930

Local evaluation result: resolved.

Submitted patch SHA-256: `fe3a8236deb58019d949a1710cdfa57ada07bd8a9ae8995a5127a5b12bf3b17c`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; grep -rn "TSEnumMember\|EnumMember" src --include=*.js | head -40; cat src/language-js/print/property.js; ls tests/format/typescript | grep -i -E "enum|comput"; ls -R tests/format/typescript/enum tests/format/typescript/computed* ; ls changelog_unreleased changelog_unreleased/*
~~~

**Result 1**

~~~
exit code 0, 0.6s
3147244f5 Update dependencies to support TypeScript 4.7 (#12921)
5b113e71b Add changelog for TypeScript 4.7 (#12901)
2fc6e5dd4 Support TS 4.7 optional variance (#12900)
 M package.json
src/language-js/print/typescript.js:416:    case "TSEnumMember":
"use strict";

const { printComments } = require("../../main/comments.js");
const { printString, printNumber } = require("../../common/util.js");
const {
  isNumericLiteral,
  isSimpleNumber,
  isStringLiteral,
  isStringPropSafeToUnquote,
  rawText,
} = require("../utils/index.js");
const { printAssignment } = require("./assignment.js");

const needsQuoteProps = new WeakMap();

function printPropertyKey(path, options, print) {
  const node = path.getNode();

  if (node.computed) {
    return ["[", print("key"), "]"];
  }

  const parent = path.getParentNode();
  const { key } = node;

  // flow has `Identifier` key, other parsers use `PrivateIdentifier` (ESTree) or `PrivateName`
  if (node.type === "ClassPrivateProperty" && key.type === "Identifier") {
    return ["#", print("key")];
  }

  if (options.quoteProps === "consistent" && !needsQuoteProps.has(parent)) {
    const objectHasStringProp = (
      parent.properties ||
      parent.body ||
      parent.members
    ).some(
      (prop) =>
        !prop.computed &&
        prop.key &&
        isStringLiteral(prop.key) &&
        !isStringPropSafeToUnquote(prop, options)
    );
    needsQuoteProps.set(parent, objectHasStringProp);
  }

  if (
    (key.type === "Identifier" ||
      (isNumericLiteral(key) &&
        isSimpleNumber(printNumber(rawText(key))) &&
        // Avoid converting 999999999999999999999 to 1e+21, 0.99999999999999999 to 1 and 1.0 to 1.
        String(key.value) === printNumber(rawText(key)) &&
        // Quoting number keys is safe in JS and Flow, but not in TypeScript (as
        // mentioned in `isStringPropSafeToUnquote`).
        !(options.parser === "typescript" || options.parser === "babel-ts"))) &&
    (options.parser === "json" ||
      (options.quoteProps === "consistent" && needsQuoteProps.get(parent)))
  ) {
    // a -> "a"
    // 1 -> "1"
    // 1.5 -> "1.5"
    const prop = printString(
      JSON.stringify(
        key.type === "Identifier" ? key.name : key.value.toString()
      ),
      options
    );
    return path.call((keyPath) => printComments(keyPath, prop, options), "key");
  }

  if (
    isStringPropSafeToUnquote(node, options) &&
    (options.quoteProps === "as-needed" ||
      (options.quoteProps === "consistent" && !needsQuoteProps.get(parent)))
  ) {
    // 'a' -> a
    // '1' -> 1
    // '1.5' -> 1.5
    return path.call(
      (keyPath) =>
        printComments(
          keyPath,
          /^\d/.test(key.value) ? printNumber(key.value) : key.value,
          options
        ),
      "key"
    );
  }

  return print("key");
}

function printProperty(path, options, print) {
  const node = path.getValue();
  if (node.shorthand) {
    return print("value");
  }

  return printAssignment(
    path,
    options,
    print,
    printPropertyKey(path, options, print),
    ":",
    "value"
  );
}

module.exports = { printProperty, printPropertyKey };
enum
/usr/bin/ls: cannot access 'tests/format/typescript/computed*': No such file or directory
tests/format/typescript/enum:
__snapshots__
enum.ts
jsfmt.spec.js
multiline.ts

tests/format/typescript/enum/__snapshots__:
jsfmt.spec.js.snap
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
misc
scss
typescript
vue
yaml

changelog_unreleased/angular:

changelog_unreleased/api:

changelog_unreleased/cli:
12561.md
12603.md
12682.md

changelog_unreleased/css:

changelog_unreleased/flow:

changelog_unreleased/graphql:
12519.md
12608.md

changelog_unreleased/handlebars:

changelog_unreleased/html:
12882.md

changelog_unreleased/javascript:
12746.md
12779.md
12860.md

changelog_unreleased/json:

changelog_unreleased/less:

changelog_unreleased/lwc:

changelog_unreleased/markdown:

changelog_unreleased/mdx:

changelog_unreleased/misc:

changelog_unreleased/scss:

changelog_unreleased/typescript:
12706.md
12896.md

changelog_unreleased/vue:
12584.md
12707.md

changelog_unreleased/yaml:

~~~

#### 2. bash

~~~
cat tests/format/typescript/enum/*.ts tests/format/typescript/enum/jsfmt.spec.js; cat tests/format/typescript/enum/__snapshots__/*; grep -rln "enum" tests/format --include=*.ts --include=*.js --include=*.tsx| head -60; grep -n '"test\|"jest\|"build\|typescript' package.json; cat changelog_unreleased/TEMPLATE.md
~~~

**Result 2**

~~~
exit code 0, 0.2s
enum Direction {
    Up = 1,
    Down,
    Left,
    Right
}

enum FileAccess {
    // constant members
    None,
    Read    = 1 << 1,
    Write   = 1 << 2,
    ReadWrite  = Read | Write,
    // computed member
    G = "123".length
}

enum Empty {
}

const enum Enum {
    A = 1,
    B = A * 2
}
declare enum
E
{}
run_spec(__dirname, ["typescript"]);
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`enum.ts format 1`] = `
====================================options=====================================
parsers: ["typescript"]
printWidth: 80
                                                                                | printWidth
=====================================input======================================
enum Direction {
    Up = 1,
    Down,
    Left,
    Right
}

enum FileAccess {
    // constant members
    None,
    Read    = 1 << 1,
    Write   = 1 << 2,
    ReadWrite  = Read | Write,
    // computed member
    G = "123".length
}

enum Empty {
}

const enum Enum {
    A = 1,
    B = A * 2
}

=====================================output=====================================
enum Direction {
  Up = 1,
  Down,
  Left,
  Right,
}

enum FileAccess {
  // constant members
  None,
  Read = 1 << 1,
  Write = 1 << 2,
  ReadWrite = Read | Write,
  // computed member
  G = "123".length,
}

enum Empty {}

const enum Enum {
  A = 1,
  B = A * 2,
}

================================================================================
`;

exports[`multiline.ts format 1`] = `
====================================options=====================================
parsers: ["typescript"]
printWidth: 80
                                                                                | printWidth
=====================================input======================================
declare enum
E
{}

=====================================output=====================================
declare enum E {}

================================================================================
`;
tests/format/jsx/fbt/test.js
tests/format/flow/enums/enum-string-explicit-initialized.js
tests/format/flow/enums/enum-number-implicit.js
tests/format/flow/enums/enum-string-implicit-initialized.js
tests/format/flow/enums/enum-export.js
tests/format/flow/enums/enum-boolean-implicit.js
tests/format/flow/enums/enum-string-implicit-defaulted.js
tests/format/flow/enums/enum-empty.js
tests/format/flow/enums/enum-string-explicit-defaulted.js
tests/format/flow/enums/enum-number-explicit.js
tests/format/flow/enums/enum-comments.js
tests/format/flow/enums/enum-symbol.js
tests/format/flow/enums/enum-boolean-explicit.js
tests/format/flow/enums/enum-name.js
tests/format/flow/enums/enum-no-trailing-comma.js
tests/format/flow/enums-unknown-members/enum-unknown-members-empty.js
tests/format/flow/enums-unknown-members/enum-unknown-members.js
tests/format/misc/errors/invalid-typescript-decorators/decorator.ts
tests/format/misc/errors/invalid-typescript-decorators/enums.ts
tests/format/js/babel-plugins/decorators.js
tests/format/js/decorators/multiple.js
tests/format/flow-repo/disjoint-union-perf/ast.js
tests/format/flow-repo/record/test.js
tests/format/flow-repo/object_api/object_keys.js
tests/format/flow-repo/iter/iter.js
tests/format/flow-repo/react/proptype_oneOf.js
tests/format/flow-repo/literal/enum_client.js
tests/format/typescript/conformance/types/enumDeclaration/enumDeclaration.ts
tests/format/typescript/conformance/types/constKeyword/constKeyword.ts
tests/format/typescript/conformance/types/ambient/ambientDeclarations.ts
tests/format/typescript/conformance/internalModules/importDeclarations/invalidImportAliasIdentifiers.ts
tests/format/typescript/declare/declare_enum.ts
tests/format/typescript/trailing-comma/trailing.ts
tests/format/typescript/decorators-ts/method-decorator.ts
tests/format/typescript/keywords/keywords.ts
tests/format/typescript/keywords/module.ts
tests/format/typescript/enum/multiline.ts
tests/format/typescript/enum/enum.ts
30:    "@typescript-eslint/typescript-estree": "5.26.0",
59:    "jest-docblock": "27.5.1",
85:    "typescript": "4.7.2",
100:    "@typescript-eslint/eslint-plugin": "5.20.0",
122:    "jest": "27.5.1",
123:    "jest-snapshot-serializer-ansi": "1.0.0",
124:    "jest-snapshot-serializer-raw": "1.2.0",
125:    "jest-watch-typeahead": "1.0.0",
139:    "test": "jest",
140:    "test:dev-package": "cross-env INSTALL_PACKAGE=1 jest",
141:    "test:dist": "cross-env NODE_ENV=production jest",
142:    "test:dist-standalone": "cross-env NODE_ENV=production TEST_STANDALONE=1 jest",
143:    "test:integration": "jest tests/integration",
144:    "test:dist-lint": "eslint --no-eslintrc --no-ignore --no-inline-config --config=./scripts/bundle-eslint-config.cjs \"dist/**/*.{js,mjs}\"",
159:    "build": "node ./scripts/build/build.mjs",
160:    "build:website": "node ./scripts/build-website.mjs",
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

// Prettier main
(foo ?? baz) || baz;
```

~~~

#### 3. bash

~~~
grep -rn "\.computed" src/language-js | head -60; grep -n -i "enum" -r src/language-js | head -60
~~~

**Result 3**

~~~
exit code 0, 0.2s
src/language-js/utils/is-node-matches.js:28:      node.computed ||
src/language-js/utils/index.js:863:      (p) => !p.computed && (p.shorthand || (p.value && isChildSimple(p.value)))
src/language-js/needs-parens.js:541:        parent.computed
src/language-js/parse/json.js:62:      if (node.computed) {
src/language-js/print/binaryish.js:84:    (isMemberExpression(parent) && !parent.computed)
src/language-js/print/property.js:19:  if (node.computed) {
src/language-js/print/property.js:38:        !prop.computed &&
src/language-js/print/statement.js:198:  if (!nextNode.computed) {
src/language-js/print/statement.js:220:      return nextNode.computed;
src/language-js/print/statement.js:234:      if (nextNode.computed || isGenerator) {
src/language-js/print/member-chain.js:189:        printedNodes[i].node.computed &&
src/language-js/print/member-chain.js:222:        printedNodes[i].node.computed &&
src/language-js/print/member-chain.js:280:    const hasComputed = groups[1].length > 0 && groups[1][0].node.computed;
src/language-js/print/member.js:37:    node.computed ||
src/language-js/print/member.js:60:  if (!node.computed) {
src/language-js/print/misc.js:21:    (node.type === "OptionalMemberExpression" && node.computed)
src/language-js/print/typescript.js:341:        node.computed ? "[" : "",
src/language-js/print/typescript.js:343:        node.computed ? "]" : "",
src/language-js/print/ternary.js:338:    !parent.computed;
src/language-js/utils/index.js:682:      (isSimpleNumber(node.key.value) &&
src/language-js/utils/index.js:693:function isSimpleNumber(numberString) {
src/language-js/utils/index.js:1334:  isSimpleNumber,
src/language-js/needs-parens.js:816:    node.type === "EnumDeclaration" ||
src/language-js/needs-parens.js:835:    node.type === "TSEnumDeclaration" ||
src/language-js/parse/babel.js:160:  appendPlugins(["jsx", ["flow", { all: true, enums: true }]])
src/language-js/parse/flow.js:15:  // `enums` (boolean, default `false`) - enable parsing of Flow enums
src/language-js/parse/flow.js:16:  enums: true,
src/language-js/parse/espree.js:25:  const { message, lineNumber, column } = error;
src/language-js/parse/espree.js:28:  if (typeof lineNumber !== "number") {
src/language-js/parse/espree.js:32:  return createError(message, { start: { line: lineNumber, column } });
src/language-js/parse/typescript.js:23:  const { message, lineNumber, column } = error;
src/language-js/parse/typescript.js:26:  if (typeof lineNumber !== "number") {
src/language-js/parse/typescript.js:31:    start: { line: lineNumber, column: column + 1 },
src/language-js/print/property.js:7:  isSimpleNumber,
src/language-js/print/property.js:49:        isSimpleNumber(printNumber(rawText(key))) &&
src/language-js/print/flow.js:133:    case "EnumDeclaration":
src/language-js/print/flow.js:134:      return ["enum ", print("id"), " ", print("body")];
src/language-js/print/flow.js:135:    case "EnumBooleanBody":
src/language-js/print/flow.js:136:    case "EnumNumberBody":
src/language-js/print/flow.js:137:    case "EnumStringBody":
src/language-js/print/flow.js:138:    case "EnumSymbolBody": {
src/language-js/print/flow.js:139:      if (node.type === "EnumSymbolBody" || node.explicitType) {
src/language-js/print/flow.js:142:          case "EnumBooleanBody":
src/language-js/print/flow.js:145:          case "EnumNumberBody":
src/language-js/print/flow.js:148:          case "EnumStringBody":
src/language-js/print/flow.js:151:          case "EnumSymbolBody":
src/language-js/print/flow.js:186:    case "EnumBooleanMember":
src/language-js/print/flow.js:187:    case "EnumNumberMember":
src/language-js/print/flow.js:188:    case "EnumStringMember":
src/language-js/print/flow.js:194:    case "EnumDefaultedMember":
src/language-js/print/typescript.js:381:    case "TSEnumDeclaration":
src/language-js/print/typescript.js:393:      parts.push("enum ", print("id"), " ");
src/language-js/print/typescript.js:416:    case "TSEnumMember":
src/language-js/print/module.js:149:    declarationType !== "EnumDeclaration"

~~~

#### 4. bash

~~~
sed -n 215,450p src/language-js/print/typescript.js; sed -n 525,550p src/language-js/needs-parens.js; sed -n 640,700p src/language-js/utils/index.js; git diff package.json; git log --stat -5 -- tests/format/typescript/enum; cat changelog_unreleased/typescript/12706.md; grep -rn "babel-ts" tests/config/*.js | head -20; ls tests/format/typescript/quote-props tests/format/typescript/method-signature* tests/format/misc/errors tests/format/misc/errors/typescript
~~~

**Result 4**

~~~
exit code 2, 0.4s
        node.parameters.length > 1
          ? ifBreak(shouldPrintComma(options) ? "," : "")
          : "";

      const parametersGroup = group([
        indent([
          softline,
          join([", ", softline], path.map(print, "parameters")),
        ]),
        trailingComma,
        softline,
      ]);

      return [
        node.export ? "export " : "",
        node.accessibility ? [node.accessibility, " "] : "",
        node.static ? "static " : "",
        node.readonly ? "readonly " : "",
        node.declare ? "declare " : "",
        "[",
        node.parameters ? parametersGroup : "",
        node.typeAnnotation ? "]: " : "]",
        node.typeAnnotation ? print("typeAnnotation") : "",
        parent.type === "ClassBody" ? semi : "",
      ];
    }
    case "TSTypePredicate":
      return [
        node.asserts ? "asserts " : "",
        print("parameterName"),
        node.typeAnnotation ? [" is ", print("typeAnnotation")] : "",
      ];
    case "TSNonNullExpression":
      return [print("expression"), "!"];
    case "TSImportType":
      return [
        !node.isTypeOf ? "" : "typeof ",
        "import(",
        print(node.parameter ? "parameter" : "argument"),
        ")",
        !node.qualifier ? "" : [".", print("qualifier")],
        printTypeParameters(path, options, print, "typeParameters"),
      ];
    case "TSLiteralType":
      return print("literal");
    case "TSIndexedAccessType":
      return printIndexedAccessType(path, options, print);
    case "TSConstructSignatureDeclaration":
    case "TSCallSignatureDeclaration":
    case "TSConstructorType": {
      if (node.type === "TSConstructorType" && node.abstract) {
        parts.push("abstract ");
      }
      if (node.type !== "TSCallSignatureDeclaration") {
        parts.push("new ");
      }

      parts.push(
        group(
          printFunctionParameters(
            path,
            print,
            options,
            /* expandArg */ false,
            /* printTypeParams */ true
          )
        )
      );

      if (node.returnType || node.typeAnnotation) {
        const isType = node.type === "TSConstructorType";
        parts.push(
          isType ? " => " : ": ",
          print("returnType"),
          print("typeAnnotation")
        );
      }
      return parts;
    }
    case "TSTypeOperator":
      return [node.operator, " ", print("typeAnnotation")];
    case "TSMappedType": {
      const shouldBreak = hasNewlineInRange(
        options.originalText,
        locStart(node),
        locEnd(node)
      );
      return group(
        [
          "{",
          indent([
            options.bracketSpacing ? line : softline,
            node.readonly
              ? [
                  getTypeScriptMappedTypeModifier(node.readonly, "readonly"),
                  " ",
                ]
              : "",
            printTypeScriptModifiers(path, options, print),
            print("typeParameter"),
            node.optional
              ? getTypeScriptMappedTypeModifier(node.optional, "?")
              : "",
            node.typeAnnotation ? ": " : "",
            print("typeAnnotation"),
            ifBreak(semi),
          ]),
          printDanglingComments(path, options, /* sameIndent */ true),
          options.bracketSpacing ? line : softline,
          "}",
        ],
        { shouldBreak }
      );
    }
    case "TSMethodSignature": {
      const kind = node.kind && node.kind !== "method" ? `${node.kind} ` : "";
      parts.push(
        node.accessibility ? [node.accessibility, " "] : "",
        kind,
        node.export ? "export " : "",
        node.static ? "static " : "",
        node.readonly ? "readonly " : "",
        // "abstract" and "declare" are supported by only "babel-ts"
        // https://github.com/prettier/prettier/issues/9760
        node.abstract ? "abstract " : "",
        node.declare ? "declare " : "",
        node.computed ? "[" : "",
        print("key"),
        node.computed ? "]" : "",
        printOptionalToken(path)
      );

      const parametersDoc = printFunctionParameters(
        path,
        print,
        options,
        /* expandArg */ false,
        /* printTypeParams */ true
      );

      const returnTypePropertyName = node.returnType
        ? "returnType"
        : "typeAnnotation";
      const returnTypeNode = node[returnTypePropertyName];
      const returnTypeDoc = returnTypeNode ? print(returnTypePropertyName) : "";
      const shouldGroupParameters = shouldGroupFunctionParameters(
        node,
        returnTypeDoc
      );

      parts.push(shouldGroupParameters ? group(parametersDoc) : parametersDoc);

      if (returnTypeNode) {
        parts.push(": ", group(returnTypeDoc));
      }

      return group(parts);
    }
    case "TSNamespaceExportDeclaration":
      parts.push("export as namespace ", print("id"));

      if (options.semi) {
        parts.push(";");
      }

      return group(parts);
    case "TSEnumDeclaration":
      if (node.declare) {
        parts.push("declare ");
      }

      if (node.modifiers) {
        parts.push(printTypeScriptModifiers(path, options, print));
      }
      if (node.const) {
        parts.push("const ");
      }

      parts.push("enum ", print("id"), " ");

      if (node.members.length === 0) {
        parts.push(
          group(["{", printDanglingComments(path, options), softline, "}"])
        );
      } else {
        parts.push(
          group([
            "{",
            indent([
              hardline,
              printArrayItems(path, options, "members", print),
              shouldPrintComma(options, "es5") ? "," : "",
            ]),
            printDanglingComments(path, options, /* sameIndent */ true),
            hardline,
            "}",
          ])
        );
      }

      return parts;
    case "TSEnumMember":
      parts.push(print("id"));
      if (node.initializer) {
        parts.push(" = ", print("initializer"));
      }
      return parts;
    case "TSImportEqualsDeclaration":
      if (node.isExport) {
        parts.push("export ");
      }

      parts.push("import ");

      if (node.importKind && node.importKind !== "value") {
        parts.push(node.importKind, " ");
      }

      parts.push(print("id"), " = ", print("moduleReference"));

      if (options.semi) {
        parts.push(";");
      }

      return group(parts);
    case "TSExternalModuleReference":
      return ["require(", print("expression"), ")"];
    case "TSModuleDeclaration": {
      const parent = path.getParentNode();
      const isExternalModule = isLiteral(node.id);
      const parentIsDeclaration = parent.type === "TSModuleDeclaration";
      const bodyIsDeclaration =
        node.body && node.body.type === "TSModuleDeclaration";

      if (parentIsDeclaration) {
        parts.push(".");
        name === "object" &&
        parent.type === "MemberExpression" &&
        typeof node.value === "number"
      );

    case "AssignmentExpression": {
      const grandParent = path.getParentNode(1);

      if (name === "body" && parent.type === "ArrowFunctionExpression") {
        return true;
      }

      if (
        name === "key" &&
        (parent.type === "ClassProperty" ||
          parent.type === "PropertyDefinition") &&
        parent.computed
      ) {
        return false;
      }

      if (
        (name === "init" || name === "update") &&
        parent.type === "ForStatement"
      ) {
        return false;
    hasNewline(text, locEnd(comment))
  );
}

// Note: Quoting/unquoting numbers in TypeScript is not safe.
//
// let a = { 1: 1, 2: 2 }
// let b = { '1': 1, '2': 2 }
//
// declare let aa: keyof typeof a;
// declare let bb: keyof typeof b;
//
// aa = bb;
// ^^
// Type '"1" | "2"' is not assignable to type '1 | 2'.
//   Type '"1"' is not assignable to type '1 | 2'.(2322)
//
// And in Flow, you get:
//
// const x = {
//   0: 1
//   ^ Non-string literal property keys not supported. [unsupported-syntax]
// }
//
// Angular does not support unquoted numbers in expressions.
//
// So we play it safe and only unquote numbers for the JavaScript parsers.
// (Vue supports unquoted numbers in expressions, but let’s keep it simple.)
//
// Identifiers can be unquoted in more circumstances, though.
function isStringPropSafeToUnquote(node, options) {
  return (
    options.parser !== "json" &&
    isStringLiteral(node.key) &&
    rawText(node.key).slice(1, -1) === node.key.value &&
    ((isIdentifierName(node.key.value) &&
      // With `--strictPropertyInitialization`, TS treats properties with quoted names differently than unquoted ones.
      // See https://github.com/microsoft/TypeScript/pull/20075
      !(
        (options.parser === "babel-ts" && node.type === "ClassProperty") ||
        (options.parser === "typescript" && node.type === "PropertyDefinition")
      )) ||
      (isSimpleNumber(node.key.value) &&
        String(Number(node.key.value)) === node.key.value &&
        (options.parser === "babel" ||
          options.parser === "acorn" ||
          options.parser === "espree" ||
          options.parser === "meriyah" ||
          options.parser === "__babel_estree")))
  );
}

// Matches “simple” numbers like `123` and `2.5` but not `1_000`, `1e+100` or `0b10`.
function isSimpleNumber(numberString) {
  return /^(?:\d+|\d+\.\d+)$/.test(numberString);
}

/**
 * @param {Node} node
 * @param {Node} parentNode
 * @returns {boolean}
diff --git a/package.json b/package.json
index b4efcf10d..5b3eb893b 100644
--- a/package.json
+++ b/package.json
@@ -145,7 +145,7 @@
     "perf": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js",
     "perf:inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js",
     "perf:benchmark": "yarn perf --debug-benchmark",
-    "lint": "run-p lint:*",
+    "lint": "echo noop",
     "lint:typecheck": "tsc",
     "lint:eslint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
     "lint:changelog": "node ./scripts/lint-changelog.mjs",
commit ece93681f1010796e7d8eb4394196ccaef0cbc9c
Author: [author removed]
Date:   Sun Apr 25 20:01:56 2021 +0800

    Restructure test files (#10415)

 .../enum/__snapshots__/jsfmt.spec.js.snap          | 76 ++++++++++++++++++++++
 tests/format/typescript/enum/enum.ts               | 24 +++++++
 tests/format/typescript/enum/jsfmt.spec.js         |  1 +
 tests/format/typescript/enum/multiline.ts          |  3 +
 4 files changed, 104 insertions(+)
#### Print `as` instead of `:` for `babel-ts` parser (#12706 by @HosokawaR)

<!-- prettier-ignore -->
```tsx
// Input
[x as any] = x;

// Prettier stable
[x: any] = x;

// Prettier main
[x as any] = x;
```
tests/config/format-test.js:198:      !parsers.includes("babel-ts") &&
tests/config/format-test.js:201:      allParsers.push("babel-ts");
/usr/bin/ls: cannot access 'tests/format/typescript/method-signature*': No such file or directory
tests/format/misc/errors:
babel-flow
babel-ts
broken-plugin
flow
graphql
handlebars
invalid
invalid-typescript-decorators
js
json
less
typescript
vue
yaml

tests/format/misc/errors/typescript:
__snapshots__
babel-ts
default-escaped.ts
export-declare.ts
invalid-jsx-1.ts
jsfmt.spec.js
module-attributes-static.ts
newline-before-arrow.ts
value-of-abstract-property.ts

tests/format/typescript/quote-props:
__snapshots__
jsfmt.spec.js
types.ts

~~~

#### 5. bash

~~~
cat > /tmp/t.js <<'E'
const p=require("/testbed/src/index.js");
const c=["enum A {\n  [i++]\n}\n",'const a = "b"\nenum A {\n  [a] = 2\n}\n',"enum A {['a']}","enum A {['a-b']=1}","enum A {[`a`]=1}","enum A {[`a${b}`]=1}","enum A {[1]=1}","enum A {1=1}","enum A {'a'=1, b}","enum A {'a-b'=1, b}","enum A {[/*c*/ a /*d*/]=1}","enum A {[a.b]=1,[a,b]}","declare enum A {[a]}","const enum A {[a]}","enum A{[]}","enum A{[a in b]=1}","enum A{'a-b', ['c'], d}", "interface A{[a]:1;['b']:2;[a]():1}"];
for(const s of c){console.log("=== "+s);for(const parser of ["typescript","babel-ts"]){for(const quoteProps of ["as-needed","consistent"]){
try{console.log(parser,quoteProps,JSON.stringify(p.format(s,{parser,quoteProps})))}catch(e){console.log(parser,"ERR",e.message.split("\n")[0])}}}
try{const {ast}=p.__debug.parse(s,{parser:"typescript"});const n=ast.body.at(-1);if(n.members)console.log(n.members.map(m=>[m.computed,(m.id||m.key).type]).join(" | "))}catch{}}
E
node /tmp/t.js
~~~

**Result 5**

~~~
exit code 0, 1.3s
=== enum A {
  [i++]
}

typescript as-needed "enum A {\n  i++,\n}\n"
typescript consistent "enum A {\n  i++,\n}\n"
babel-ts ERR Unexpected token (2:3)
babel-ts ERR Unexpected token (2:3)
true,UpdateExpression
=== const a = "b"
enum A {
  [a] = 2
}

typescript as-needed "const a = \"b\";\nenum A {\n  a = 2,\n}\n"
typescript consistent "const a = \"b\";\nenum A {\n  a = 2,\n}\n"
babel-ts ERR Unexpected token (3:3)
babel-ts ERR Unexpected token (3:3)
true,Identifier
=== enum A {['a']}
typescript as-needed "enum A {\n  \"a\",\n}\n"
typescript consistent "enum A {\n  \"a\",\n}\n"
babel-ts ERR Unexpected token (1:9)
babel-ts ERR Unexpected token (1:9)
true,Literal
=== enum A {['a-b']=1}
typescript as-needed "enum A {\n  \"a-b\" = 1,\n}\n"
typescript consistent "enum A {\n  \"a-b\" = 1,\n}\n"
babel-ts ERR Unexpected token (1:9)
babel-ts ERR Unexpected token (1:9)
true,Literal
=== enum A {[`a`]=1}
typescript as-needed "enum A {\n  `a` = 1,\n}\n"
typescript consistent "enum A {\n  `a` = 1,\n}\n"
babel-ts ERR Unexpected token (1:9)
babel-ts ERR Unexpected token (1:9)
true,TemplateLiteral
=== enum A {[`a${b}`]=1}
typescript as-needed "enum A {\n  `a${b}` = 1,\n}\n"
typescript consistent "enum A {\n  `a${b}` = 1,\n}\n"
babel-ts ERR Unexpected token (1:9)
babel-ts ERR Unexpected token (1:9)
true,TemplateLiteral
=== enum A {[1]=1}
typescript as-needed "enum A {\n  1 = 1,\n}\n"
typescript consistent "enum A {\n  1 = 1,\n}\n"
babel-ts ERR Unexpected token (1:9)
babel-ts ERR Unexpected token (1:9)
true,Literal
=== enum A {1=1}
typescript as-needed "enum A {\n  1 = 1,\n}\n"
typescript consistent "enum A {\n  1 = 1,\n}\n"
babel-ts ERR Unexpected token (1:9)
babel-ts ERR Unexpected token (1:9)
,Literal
=== enum A {'a'=1, b}
typescript as-needed "enum A {\n  \"a\" = 1,\n  b,\n}\n"
typescript consistent "enum A {\n  \"a\" = 1,\n  b,\n}\n"
babel-ts as-needed "enum A {\n  \"a\" = 1,\n  b,\n}\n"
babel-ts consistent "enum A {\n  \"a\" = 1,\n  b,\n}\n"
,Literal | ,Identifier
=== enum A {'a-b'=1, b}
typescript as-needed "enum A {\n  \"a-b\" = 1,\n  b,\n}\n"
typescript consistent "enum A {\n  \"a-b\" = 1,\n  b,\n}\n"
babel-ts as-needed "enum A {\n  \"a-b\" = 1,\n  b,\n}\n"
babel-ts consistent "enum A {\n  \"a-b\" = 1,\n  b,\n}\n"
,Literal | ,Identifier
=== enum A {[/*c*/ a /*d*/]=1}
typescript as-needed "enum A {\n  /*c*/ a /*d*/ = 1,\n}\n"
typescript consistent "enum A {\n  /*c*/ a /*d*/ = 1,\n}\n"
babel-ts ERR Unexpected token (1:9)
babel-ts ERR Unexpected token (1:9)
true,Identifier
=== enum A {[a.b]=1,[a,b]}
typescript as-needed "enum A {\n  a.b = 1,\n  (a, b),\n}\n"
typescript consistent "enum A {\n  a.b = 1,\n  (a, b),\n}\n"
babel-ts ERR Unexpected token (1:9)
babel-ts ERR Unexpected token (1:9)
true,MemberExpression | true,SequenceExpression
=== declare enum A {[a]}
typescript as-needed "declare enum A {\n  a,\n}\n"
typescript consistent "declare enum A {\n  a,\n}\n"
babel-ts ERR Unexpected token (1:17)
babel-ts ERR Unexpected token (1:17)
true,Identifier
=== const enum A {[a]}
typescript as-needed "const enum A {\n  a,\n}\n"
typescript consistent "const enum A {\n  a,\n}\n"
babel-ts ERR Unexpected token (1:15)
babel-ts ERR Unexpected token (1:15)
true,Identifier
=== enum A{[]}
typescript ERR Expression expected. (1:9)
typescript ERR Expression expected. (1:9)
babel-ts ERR Unexpected token (1:8)
babel-ts ERR Unexpected token (1:8)
=== enum A{[a in b]=1}
typescript as-needed "enum A {\n  a in b = 1,\n}\n"
typescript consistent "enum A {\n  a in b = 1,\n}\n"
babel-ts ERR Unexpected token (1:8)
babel-ts ERR Unexpected token (1:8)
true,BinaryExpression
=== enum A{'a-b', ['c'], d}
typescript as-needed "enum A {\n  \"a-b\",\n  \"c\",\n  d,\n}\n"
typescript consistent "enum A {\n  \"a-b\",\n  \"c\",\n  d,\n}\n"
babel-ts ERR Unexpected token (1:15)
babel-ts ERR Unexpected token (1:15)
,Literal | true,Literal | ,Identifier
=== interface A{[a]:1;['b']:2;[a]():1}
typescript as-needed "interface A {\n  [a]: 1;\n  [\"b\"]: 2;\n  [a](): 1;\n}\n"
typescript consistent "interface A {\n  [a]: 1;\n  [\"b\"]: 2;\n  [a](): 1;\n}\n"
babel-ts as-needed "interface A {\n  [a]: 1;\n  [\"b\"]: 2;\n  [a](): 1;\n}\n"
babel-ts consistent "interface A {\n  [a]: 1;\n  [\"b\"]: 2;\n  [a](): 1;\n}\n"

~~~

#### 6. bash

~~~
grep -rn "errors:" tests/format/typescript --include=jsfmt.spec.js | head; sed -n 95,240p tests/config/format-test.js
cat > /tmp/u.js <<'E'
const p=require("/testbed/src/index.js");
for(const k of ["a = 1","a, b","a in b","() => 1","a ? b : c"])for(const s of [`x={[${k}]:1}`,`class A{[${k}]=1}`,`class A{[${k}](){}}`,`interface A{[${k}]:1}`,`interface A{[${k}]():1}`,`enum A{[${k}]=1}`])try{console.log(s,"=>",JSON.stringify(p.format(s,{parser:"typescript"})))}catch(e){console.log(s,"ERR",e.message.split("\n")[0])}
E
node /tmp/u.js
~~~

**Result 6**

~~~
exit code 0, 1.1s
tests/format/typescript/conformance/parser/ecmascript5/Statements/jsfmt.spec.js:1:run_spec(__dirname, ["typescript"], { errors: { "babel-ts": true } });
tests/format/typescript/conformance/classes/classDeclarations/classAbstractKeyword/jsfmt.spec.js:2:  errors: {
tests/format/typescript/conformance/classes/constructorDeclarations/constructorParameters/jsfmt.spec.js:2:  errors: {
tests/format/typescript/conformance/types/functions/jsfmt.spec.js:2:  errors: { "babel-ts": ["functionOverloadErrorsSyntax.ts"] },
tests/format/typescript/compiler/jsfmt.spec.js:2:  errors: {
tests/format/typescript/namespace/jsfmt.spec.js:1:run_spec(__dirname, ["typescript"], { errors: { "babel-ts": true } });
tests/format/typescript/typeparams/consistent/jsfmt.spec.js:2:  errors: {
tests/format/typescript/keywords/jsfmt.spec.js:2:  errors: { "babel-ts": ["module.ts", "keywords.ts"] },
tests/format/typescript/type-arguments-bit-shift-left-like/jsfmt.spec.js:2:  errors: { typescript: ["3.ts", "4.ts", "5.tsx"] },
tests/format/typescript/class/jsfmt.spec.js:2:  errors: { "babel-ts": ["constructor.ts", "generics.ts", "methods.ts"] },

  if (!testFunction) {
    return false;
  }

  return testFunction(options);
};

const shouldThrowOnFormat = (filename, options) => {
  const { errors = {} } = options;
  if (errors === true) {
    return true;
  }

  const files = errors[options.parser];

  if (files === true || (Array.isArray(files) && files.includes(filename))) {
    return true;
  }

  return false;
};

const isTestDirectory = (dirname, name) =>
  (dirname + path.sep).startsWith(
    path.join(__dirname, "../format", name) + path.sep
  );

function runSpec(fixtures, parsers, options) {
  let { dirname, snippets = [] } =
    typeof fixtures === "string" ? { dirname: fixtures } : fixtures;

  // `IS_PARSER_INFERENCE_TESTS` mean to test `inferParser` on `standalone`
  const IS_PARSER_INFERENCE_TESTS = isTestDirectory(
    dirname,
    "misc/parser-inference"
  );

  // `IS_ERROR_TESTS` mean to watch errors like:
  // - syntax parser hasn't supported yet
  // - syntax errors that should throws
  const IS_ERROR_TESTS = isTestDirectory(dirname, "misc/errors");
  if (IS_ERROR_TESTS) {
    options = { errors: true, ...options };
  }

  const IS_TYPESCRIPT_ONLY_TEST = isTestDirectory(
    dirname,
    "misc/typescript-only"
  );

  if (IS_PARSER_INFERENCE_TESTS) {
    parsers = [undefined];
  }

  snippets = snippets.map((test, index) => {
    test = typeof test === "string" ? { code: test } : test;
    return {
      ...test,
      name: `snippet: ${test.name || `#${index}`}`,
    };
  });

  const files = fs
    .readdirSync(dirname, { withFileTypes: true })
    .map((file) => {
      const basename = file.name;
      const filename = path.join(dirname, basename);
      if (
        path.extname(basename) === ".snap" ||
        !file.isFile() ||
        basename[0] === "." ||
        basename === "jsfmt.spec.js" ||
        // VSCode creates this file sometime https://github.com/microsoft/vscode/issues/105191
        basename === "debug.log"
      ) {
        return;
      }

      const text = fs.readFileSync(filename, "utf8");

      return {
        name: basename,
        filename,
        code: text,
      };
    })
    .filter(Boolean);

  // Make sure tests are in correct location
  if (process.env.CHECK_TEST_PARSERS) {
    if (!Array.isArray(parsers) || parsers.length === 0) {
      throw new Error(`No parsers were specified for ${dirname}`);
    }
    checkParsers({ dirname, files }, parsers);
  }

  const [parser] = parsers;
  const allParsers = [...parsers];

  if (!IS_ERROR_TESTS) {
    if (
      parsers.includes("typescript") &&
      !parsers.includes("babel-ts") &&
      !IS_TYPESCRIPT_ONLY_TEST
    ) {
      allParsers.push("babel-ts");
    }

    if (parsers.includes("babel") && isTestDirectory(dirname, "js")) {
      if (!parsers.includes("espree") && !espreeDisabledTests.has(dirname)) {
        allParsers.push("espree");
      }
      if (!parsers.includes("meriyah") && !meriyahDisabledTests.has(dirname)) {
        allParsers.push("meriyah");
      }
      if (!parsers.includes("acorn") && !acornDisabledTests.has(dirname)) {
        allParsers.push("acorn");
      }
    }

    if (parsers.includes("babel") && !parsers.includes("__babel_estree")) {
      allParsers.push("__babel_estree");
    }
  }

  const stringifiedOptions = stringifyOptionsForTitle(options);

  for (const { name, filename, code, output } of [...files, ...snippets]) {
    const title = `${name}${
      stringifiedOptions ? ` - ${stringifiedOptions}` : ""
    }`;

    describe(title, () => {
      const formatOptions = {
        printWidth: 80,
        // Should not search plugins by default
        pluginSearchDirs: false,
        ...options,
        filepath: filename,
        parser,
      };
      const shouldThrowOnMainParserFormat = shouldThrowOnFormat(
        name,
        formatOptions
      );
x={[a = 1]:1} => "x = { [(a = 1)]: 1 };\n"
class A{[a = 1]=1} => "class A {\n  [a = 1] = 1;\n}\n"
class A{[a = 1](){}} => "class A {\n  [(a = 1)]() {}\n}\n"
interface A{[a = 1]:1} => "interface A {\n  [a = 1]: 1;\n}\n"
interface A{[a = 1]():1} => "interface A {\n  [(a = 1)](): 1;\n}\n"
enum A{[a = 1]=1} => "enum A {\n  (a = 1) = 1,\n}\n"
x={[a, b]:1} => "x = { [(a, b)]: 1 };\n"
class A{[a, b]=1} ERR ';' expected. (1:15)
class A{[a, b](){}} ERR ';' expected. (1:15)
interface A{[a, b]:1} => "interface A {\n  [a, b]: 1;\n}\n"
interface A{[a, b]():1} ERR ';' expected. (1:19)
enum A{[a, b]=1} => "enum A {\n  (a, b) = 1,\n}\n"
x={[a in b]:1} => "x = { [a in b]: 1 };\n"
class A{[a in b]=1} => "class A {\n  [a in b] = 1;\n}\n"
class A{[a in b](){}} => "class A {\n  [a in b]() {}\n}\n"
interface A{[a in b]:1} => "interface A {\n  [a in b]: 1;\n}\n"
interface A{[a in b]():1} => "interface A {\n  [a in b](): 1;\n}\n"
enum A{[a in b]=1} => "enum A {\n  a in b = 1,\n}\n"
x={[() => 1]:1} => "x = { [() => 1]: 1 };\n"
class A{[() => 1]=1} => "class A {\n  [() => 1] = 1;\n}\n"
class A{[() => 1](){}} => "class A {\n  [() => 1]() {}\n}\n"
interface A{[() => 1]:1} => "interface A {\n  [() => 1]: 1;\n}\n"
interface A{[() => 1]():1} => "interface A {\n  [() => 1](): 1;\n}\n"
enum A{[() => 1]=1} => "enum A {\n  () => 1 = 1,\n}\n"
x={[a ? b : c]:1} => "x = { [a ? b : c]: 1 };\n"
class A{[a ? b : c]=1} => "class A {\n  [a ? b : c] = 1;\n}\n"
class A{[a ? b : c](){}} => "class A {\n  [a ? b : c]() {}\n}\n"
interface A{[a ? b : c]:1} => "interface A {\n  [a ? b : c]: 1;\n}\n"
interface A{[a ? b : c]():1} => "interface A {\n  [a ? b : c](): 1;\n}\n"
enum A{[a ? b : c]=1} => "enum A {\n  a ? b : c = 1,\n}\n"

~~~

**Solver note**

~~~
Every other member kind keeps its brackets, but TSEnumMember drops them, and babel-ts can't parse this syntax at all. I'm writing the tests first, with the snapshot built by hand.


~~~

#### 7. create

~~~
{
 "path": "tests/format/typescript/enum/computed-members.ts",
 "content": "enum A {\n  [i++]\n}\n\nconst a = \"b\"\nenum B {\n  [a] = 2\n}\n\nenum C {\n  [foo()] = 2,\n  [a.b],\n  ['c'],\n  ['d-e'] = 1,\n  [1] = 1,\n  [`f`] = 1,\n  [`${a}g`] = 1,\n  [a + \"h\"] = 1,\n  [/* leading */ a /* trailing */] = 1,\n  // not computed\n  i,\n  'j' = 1,\n  'k-l',\n}\n\ndeclare enum D { [a] }\n\nconst enum E { [a] = 1 }\n"
}
~~~

**Result 7**

~~~
Created tests/format/typescript/enum/computed-members.ts. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "tests/format/typescript/enum/jsfmt.spec.js",
 "old": "run_spec(__dirname, [\"typescript\"]);",
 "new": "run_spec(__dirname, [\"typescript\"], {\n  errors: { \"babel-ts\": [\"computed-members.ts\"] },\n});"
}
~~~

**Result 8**

~~~
Edited tests/format/typescript/enum/jsfmt.spec.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/format/typescript/enum/__snapshots__/jsfmt.spec.js.snap",
 "old": "exports[`enum.ts format 1`] = `",
 "new": "exports[`computed-members.ts format 1`] = `\n====================================options=====================================\nparsers: [\"typescript\"]\nprintWidth: 80\n                                                                                | printWidth\n=====================================input======================================\nenum A {\n  [i++]\n}\n\nconst a = \"b\"\nenum B {\n  [a] = 2\n}\n\nenum C {\n  [foo()] = 2,\n  [a.b],\n  ['c'],\n  ['d-e'] = 1,\n  [1] = 1,\n  [\\`f\\`] = 1,\n  [\\`\\${a}g\\`] = 1,\n  [a + \"h\"] = 1,\n  [/* leading */ a /* trailing */] = 1,\n  // not computed\n  i,\n  'j' = 1,\n  'k-l',\n}\n\ndeclare enum D { [a] }\n\nconst enum E { [a] = 1 }\n\n=====================================output=====================================\nenum A {\n  [i++],\n}\n\nconst a = \"b\";\nenum B {\n  [a] = 2,\n}\n\nenum C {\n  [foo()] = 2,\n  [a.b],\n  [\"c\"],\n  [\"d-e\"] = 1,\n  [1] = 1,\n  [\\`f\\`] = 1,\n  [\\`\\${a}g\\`] = 1,\n  [a + \"h\"] = 1,\n  [/* leading */ a /* trailing */] = 1,\n  // not computed\n  i,\n  \"j\" = 1,\n  \"k-l\",\n}\n\ndeclare enum D {\n  [a],\n}\n\nconst enum E {\n  [a] = 1,\n}\n\n================================================================================\n`;\n\nexports[`enum.ts format 1`] = `"
}
~~~

**Result 9**

~~~
Edited tests/format/typescript/enum/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
npx jest --ci tests/format/typescript/enum 2>&1 | tail -90
~~~

**Result 10**

~~~
exit code 0, 3.4s
      enum C {
    -   [foo()] = 2,
    -   [a.b],
    -   ["c"],
    -   ["d-e"] = 1,
    -   [1] = 1,
    -   [`f`] = 1,
    -   [`${a}g`] = 1,
    -   [a + "h"] = 1,
    -   [/* leading */ a /* trailing */] = 1,
    +   foo() = 2,
    +   a.b,
    +   "c",
    +   "d-e" = 1,
    +   1 = 1,
    +   `f` = 1,
    +   `${a}g` = 1,
    +   a + "h" = 1,
    +   /* leading */ a /* trailing */ = 1,
        // not computed
        i,
        "j" = 1,
        "k-l",
      }

      declare enum D {
    -   [a],
    +   a,
      }

      const enum E {
    -   [a] = 1,
    +   a = 1,
      }

      ================================================================================

      332 |       CURSOR_PLACEHOLDER,
      333 |     })
    > 334 |   ).toMatchSnapshot();
          |     ^
      335 |
      336 |   if (!FULL_TEST) {
      337 |     return;

      at runTest (tests/config/format-test.js:334:5)
      at Object.<anonymous> (tests/config/format-test.js:267:17)
          at runMicrotasks (<anonymous>)

  ● computed-members.ts › [babel-ts] format

    expect(received).rejects.toThrowErrorMatchingSnapshot()

    Snapshot name: `computed-members.ts [babel-ts] format 1`

    New snapshot was not written. The update flag must be explicitly passed to write a new snapshot.

    This is likely because this test is run in a continuous integration (CI) environment in which snapshots are not written by default.

    Received:
    "Unexpected token (2:3)
      1 | enum A {
    > 2 |   [i++]
        |   ^
      3 | }
      4 |
      5 | const a = "b""

      303 |
      304 |     if (shouldThrowOnFormat(name, formatOptions)) {
    > 305 |       await expect(runFormat()).rejects.toThrowErrorMatchingSnapshot();
          |                                         ^
      306 |       return;
      307 |     }
      308 |

      at Object.toThrowErrorMatchingSnapshot (node_modules/expect/build/index.js:285:22)
      at runTest (tests/config/format-test.js:305:41)
      at Object.<anonymous> (tests/config/format-test.js:267:17)
          at runMicrotasks (<anonymous>)

 › 2 snapshots failed.
Snapshot Summary
 › 2 snapshots failed from 1 test suite. Inspect your code changes or run `npm run npx -- -u` to update them.

Test Suites: 1 failed, 1 total
Tests:       2 failed, 4 passed, 6 total
Snapshots:   2 failed, 2 passed, 4 total
Time:        0.685 s
Ran all test suites matching /tests\/format\/typescript\/enum/i.

~~~

**Assistant**

~~~
The failures are the ones the issue describes, plus the missing `babel-ts` error snapshot. Now the fix.
~~~

#### 11. edit

~~~
{
 "path": "src/language-js/print/typescript.js",
 "old": "      parts.push(print(\"id\"));\n      if (node.initializer) {\n        parts.push(\" = \", print(\"initializer\"));\n      }\n      return parts;\n    case \"TSImportEquals",
 "new": "      if (node.computed) {\n        parts.push(\"[\", print(\"id\"), \"]\");\n      } else {\n        parts.push(print(\"id\"));\n      }\n\n      if (node.initializer) {\n        parts.push(\" = \", print(\"initializer\"));\n      }\n      return parts;\n    case \"TSImportEquals"
}
~~~

**Result 11**

~~~
Edited src/language-js/print/typescript.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "tests/format/typescript/enum/__snapshots__/jsfmt.spec.js.snap",
 "old": "exports[`computed-members.ts format 1`] = `",
 "new": "exports[`computed-members.ts [babel-ts] format 1`] = `\n\"Unexpected token (2:3)\n  1 | enum A {\n> 2 |   [i++]\n    |   ^\n  3 | }\n  4 |\n  5 | const a = \\\\\"b\\\\\"\"\n`;\n\nexports[`computed-members.ts format 1`] = `"
}
~~~

**Result 12**

~~~
Edited tests/format/typescript/enum/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "FULL_TEST=1 npx jest --ci tests/format/typescript/enum 2>&1 | tail -60; npx jest --ci tests/format/typescript tests/format/flow tests/format/misc tests/format/js 2>&1 | tail -15; node /tmp/t.js | grep \"^typescript\"; node /tmp/u.js | grep ^enum; npx eslint src/language-js/print/typescript.js tests/format/typescript/enum/jsfmt.spec.js; git status --short",
 "timeout_s": 1200
}
~~~

**Result 13**

~~~
exit code 124 (timed out), 1202.1s
FAIL tests/format/typescript/enum/jsfmt.spec.js
  computed-members.ts
    ✓ format (62 ms)
    ✕ [babel-ts] format (19 ms)
  enum.ts
    ✓ format (39 ms)
    ✓ [babel-ts] format (14 ms)
  multiline.ts
    ✓ format (6 ms)
    ✓ [babel-ts] format (2 ms)

  ● computed-members.ts › [babel-ts] format

    expect(received).rejects.toThrowErrorMatchingSnapshot()

    Snapshot name: `computed-members.ts [babel-ts] format 1`

    - Snapshot  - 1
    + Received  + 1

    @@ -2,6 +2,6 @@
        1 | enum A {
      > 2 |   [i++]
          |   ^
        3 | }
        4 |
    -   5 | const a = \"b\""
    +   5 | const a = "b""

      303 |
      304 |     if (shouldThrowOnFormat(name, formatOptions)) {
    > 305 |       await expect(runFormat()).rejects.toThrowErrorMatchingSnapshot();
          |                                         ^
      306 |       return;
      307 |     }
      308 |

      at Object.toThrowErrorMatchingSnapshot (node_modules/expect/build/index.js:285:22)
      at runTest (tests/config/format-test.js:305:41)
      at Object.<anonymous> (tests/config/format-test.js:267:17)

 › 1 snapshot failed.
Snapshot Summary
 › 1 snapshot failed from 1 test suite. Inspect your code changes or run `npm run npx -- -u` to update them.

Test Suites: 1 failed, 1 total
Tests:       1 failed, 5 passed, 6 total
Snapshots:   1 failed, 3 passed, 4 total
Time:        0.725 s, estimated 1 s
Ran all test suites matching /tests\/format\/typescript\/enum/i.
PASS tests/format/flow/return-arrow/jsfmt.spec.js (5.087 s)
PASS tests/format/flow/implements/jsfmt.spec.js
PASS tests/format/flow/class-field/jsfmt.spec.js (5.112 s)
PASS tests/format/flow/optional-type-name/jsfmt.spec.js
PASS tests/format/flow-repo/switch/jsfmt.spec.js (22.343 s)
PASS tests/format/misc/errors/yaml/jsfmt.spec.js (12.811 s)
PASS tests/format/flow/intersection/jsfmt.spec.js
PASS tests/format/flow/import/jsfmt.spec.js
PASS tests/format/flow/break-calls/jsfmt.spec.js
PASS tests/format/jsx/template/jsfmt.spec.js
PASS tests/format/misc/errors/vue/jsfmt.spec.js
PASS tests/format/json/range/jsfmt.spec.js (7.456 s)
PASS tests/format/jsx/fbt/jsfmt.spec.js (6.851 s)
PASS tests/format/flow/array-union/jsfmt.spec.js (11.473 s)
Terminated

[harness] Stopped at the time limit of 1200 s.

~~~

**Solver note**

~~~
The remaining failure comes from my snapshot, since this project's serializer doesn't escape quotes. The wide run timed out, so I'm fixing the snapshot and rerunning on a narrower scope.


~~~

#### 14. edit

~~~
{
 "path": "tests/format/typescript/enum/__snapshots__/jsfmt.spec.js.snap",
 "old": "  5 | const a = \\\\\"b\\\\\"\"\n`;",
 "new": "  5 | const a = \"b\"\"\n`;"
}
~~~

**Result 14**

~~~
Edited tests/format/typescript/enum/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "FULL_TEST=1 npx jest --ci tests/format/typescript/enum/ 2>&1 | tail -20; node /tmp/t.js | grep \"^typescript as\"; node /tmp/u.js | grep ^enum; timeout 100 npx eslint src/language-js/print/typescript.js tests/format/typescript/enum/jsfmt.spec.js; git status --short",
 "timeout_s": 200
}
~~~

#### 16. bash

~~~
{
 "command": "timeout 850 npx jest --ci tests/format/typescript/ tests/format/misc/typescript > /tmp/ts.log 2>&1; grep -E \"^FAIL|●\" /tmp/ts.log | head -20; tail -8 /tmp/ts.log",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 20.4s
PASS tests/format/typescript/enum/jsfmt.spec.js
  computed-members.ts
    ✓ format (207 ms)
    ✓ [babel-ts] format (68 ms)
  enum.ts
    ✓ format (139 ms)
    ✓ [babel-ts] format (48 ms)
  multiline.ts
    ✓ format (24 ms)
    ✓ [babel-ts] format (10 ms)

Test Suites: 1 passed, 1 total
Tests:       6 passed, 6 total
Snapshots:   4 passed, 4 total
Time:        2.406 s
Ran all test suites matching /tests\/format\/typescript\/enum\//i.
typescript as-needed "enum A {\n  [i++],\n}\n"
typescript as-needed "const a = \"b\";\nenum A {\n  [a] = 2,\n}\n"
typescript as-needed "enum A {\n  [\"a\"],\n}\n"
typescript as-needed "enum A {\n  [\"a-b\"] = 1,\n}\n"
typescript as-needed "enum A {\n  [`a`] = 1,\n}\n"
typescript as-needed "enum A {\n  [`a${b}`] = 1,\n}\n"
typescript as-needed "enum A {\n  [1] = 1,\n}\n"
typescript as-needed "enum A {\n  1 = 1,\n}\n"
typescript as-needed "enum A {\n  \"a\" = 1,\n  b,\n}\n"
typescript as-needed "enum A {\n  \"a-b\" = 1,\n  b,\n}\n"
typescript as-needed "enum A {\n  [/*c*/ a /*d*/] = 1,\n}\n"
typescript as-needed "enum A {\n  [a.b] = 1,\n  [(a, b)],\n}\n"
typescript as-needed "declare enum A {\n  [a],\n}\n"
typescript as-needed "const enum A {\n  [a],\n}\n"
typescript as-needed "enum A {\n  [a in b] = 1,\n}\n"
typescript as-needed "enum A {\n  \"a-b\",\n  [\"c\"],\n  d,\n}\n"
typescript as-needed "interface A {\n  [a]: 1;\n  [\"b\"]: 2;\n  [a](): 1;\n}\n"
enum A{[a = 1]=1} => "enum A {\n  [(a = 1)] = 1,\n}\n"
enum A{[a, b]=1} => "enum A {\n  [(a, b)] = 1,\n}\n"
enum A{[a in b]=1} => "enum A {\n  [a in b] = 1,\n}\n"
enum A{[() => 1]=1} => "enum A {\n  [() => 1] = 1,\n}\n"
enum A{[a ? b : c]=1} => "enum A {\n  [a ? b : c] = 1,\n}\n"
 M package.json
 M src/language-js/print/typescript.js
 M tests/format/typescript/enum/__snapshots__/jsfmt.spec.js.snap
 M tests/format/typescript/enum/jsfmt.spec.js
?? tests/format/typescript/enum/computed-members.ts

~~~

**Result 16**

~~~
exit code 0, 143.7s
PASS tests/format/typescript/argument-expansion/jsfmt.spec.js (8.372 s)
A worker process has failed to exit gracefully and has been force exited. This is likely caused by tests leaking due to improper teardown. Try running with --detectOpenHandles to find leaks. Active timers can also cause this, ensure that .unref() was called on them.

Test Suites: 152 passed, 152 total
Tests:       1103 passed, 1103 total
Snapshots:   537 passed, 537 total
Time:        138.468 s
Ran all test suites matching /tests\/format\/typescript\/|tests\/format\/misc\/typescript/i.

~~~

**Assistant**

~~~
Prettier now keeps the brackets around computed enum keys, so both examples from the issue format to valid code: `[i++],` and `[a] = 2,`.

**Cause and fix:** the `TSEnumMember` case in `src/language-js/print/typescript.js` printed the key without checking whether it was computed. It now adds the brackets whenever the parser marks the key as computed, the same way interface methods are handled. Ordinary members (`a`, `'a-b'`) print exactly as before.

**Tests:**
- **New cases:** I added `tests/format/typescript/enum/computed-members.ts`. It covers the issue's examples, other kinds of key (calls, strings, numbers, templates, comments inside the brackets), `declare` and `const` enums, and non-computed members.
- **Results:** the enum tests pass, including the second-format and AST checks (`FULL_TEST`), and so does the whole TypeScript format suite (152 suites).
- **Not fully run:** a wider run that added the Flow, JS and misc format tests hit the 20-minute limit before finishing, so I have no complete result for those. The change only touches TypeScript enum members.

**Worth knowing:**
- **`babel-ts` still rejects this syntax:** its parser throws "Unexpected token" on computed enum keys. The new test records that as an expected error.
- **No changelog entry yet:** this project names those files by PR number, so add one under `changelog_unreleased/typescript/` when you open the PR.
~~~

Session completed.
