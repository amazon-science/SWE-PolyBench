# prettier__prettier-3436

Local evaluation result: resolved.

Submitted patch SHA-256: `a8a6731b2955e21ee84f5afe1eaf80f66bc5ef122ff0448c89565699a0edc52e`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; cat package.json | grep -n -A25 '"scripts"\|"jest"'; grep -n "UnionType\|IntersectionType\|TSParenthesizedType\|shouldHug\b" -r src | head -80; ls -d tests/*union* tests/*intersection* tests/typescript*/ ; ls tests/union tests/intersection tests/typescript_union tests/typescript/*union* tests/typescript/*intersection* 2>/dev/null
~~~

**Result 1**

~~~
exit code 2, 0.4s
69f6ee78 Only prevent lone `get` and `set` if property has no value (#3434)
90e8b13e Ignore whitespace in docblock right after /** (#3430)
7cff189d Print trailing comma when last arg is arrow (#3428)
 M package.json
67:    "jest": "21.1.0",
68-    "mkdirp": "0.5.1",
69-    "prettier": "1.9.1",
70-    "prettylint": "1.0.0",
71-    "rimraf": "2.6.2",
72-    "rollup": "0.41.6",
73-    "rollup-plugin-commonjs": "7.0.2",
74-    "rollup-plugin-json": "2.1.1",
75-    "rollup-plugin-node-builtins": "2.0.0",
76-    "rollup-plugin-node-globals": "1.1.0",
77-    "rollup-plugin-node-resolve": "2.0.0",
78-    "rollup-plugin-replace": "1.2.1",
79-    "shelljs": "0.7.8",
80-    "strip-ansi": "4.0.0",
81-    "sw-toolbox": "3.6.0",
82-    "uglify-es": "3.0.28",
83-    "webpack": "2.6.1"
84-  },
85:  "scripts": {
86-    "prepublishOnly": "echo \"Error: must publish from dist/\" && exit 1",
87-    "prepare-release": "yarn && yarn build && yarn test:dist",
88:    "test": "jest",
89-    "test:dist": "cross-env NODE_ENV=production yarn test",
90-    "test-integration": "jest tests_integration",
91-    "lint": "echo noop",
92-    "lint-docs": "prettylint {.,docs,website}/*.md",
93-    "build": "node ./scripts/build/build.js",
94-    "build-docs": "node ./scripts/build/build-docs.js",
95-    "check-deps": "node ./scripts/check-deps.js"
96-  }
97-}
src/printer.js:2252:    case "TSIntersectionType":
src/printer.js:2253:    case "IntersectionTypeAnnotation": {
src/printer.js:2278:    case "TSUnionType":
src/printer.js:2279:    case "UnionTypeAnnotation": {
src/printer.js:2304:      const shouldHug = shouldHugType(n);
src/printer.js:2312:        if (!shouldHug && shouldIndent) {
src/printer.js:2318:      if (shouldHug) {
src/printer.js:2571:    case "TSParenthesizedType": {
src/printer.js:3251:      parent.type === "UnionTypeAnnotation" ||
src/printer.js:3252:      parent.type === "TSUnionType" ||
src/printer.js:3253:      parent.type === "IntersectionTypeAnnotation" ||
src/printer.js:4957:  if (node.type === "UnionTypeAnnotation" || node.type === "TSUnionType") {
src/printer.js:5110:    // UnionTypeAnnotation has to align the child without the comments
src/printer.js:5117:            parent.type === "UnionTypeAnnotation" ||
src/printer.js:5118:            parent.type === "TSUnionType" ||
src/printer-graphql.js:465:    case "UnionTypeDefinition": {
src/comments.js:212:        handleUnionTypeComments(
src/comments.js:789:function handleUnionTypeComments(
src/comments.js:797:    (enclosingNode.type === "UnionTypeAnnotation" ||
src/comments.js:798:      enclosingNode.type === "TSUnionType")
src/fast-path.js:373:    case "TSParenthesizedType": {
src/fast-path.js:387:      // Delegate to inner TSParenthesizedType
src/fast-path.js:388:      if (node.typeAnnotation.type === "TSParenthesizedType") {
src/fast-path.js:458:    case "IntersectionTypeAnnotation":
src/fast-path.js:459:    case "UnionTypeAnnotation":
src/fast-path.js:463:        parent.type === "IntersectionTypeAnnotation" ||
src/fast-path.js:464:        parent.type === "UnionTypeAnnotation"
src/fast-path.js:472:        parent.type === "UnionTypeAnnotation" ||
src/fast-path.js:473:        parent.type === "IntersectionTypeAnnotation" ||
src/clean-ast.js:179:    // (TypeScript) bypass TSParenthesizedType
src/clean-ast.js:181:      ast.type === "TSParenthesizedType" &&
tests/flow_array_union
tests/flow_union
tests/graphql_union_types
tests/intersection
tests/typescript/
tests/typescript_ambient/
tests/typescript_array/
tests/typescript_arrow/
tests/typescript_as/
tests/typescript_cast/
tests/typescript_class/
tests/typescript_comments/
tests/typescript_declare/
tests/typescript_decorators/
tests/typescript_destructuring/
tests/typescript_enum/
tests/typescript_export/
tests/typescript_import_require/
tests/typescript_index_signature/
tests/typescript_interface/
tests/typescript_keyof/
tests/typescript_keywords/
tests/typescript_method/
tests/typescript_module/
tests/typescript_never/
tests/typescript_new/
tests/typescript_non_null/
tests/typescript_nosemi/
tests/typescript_readonly/
tests/typescript_rest/
tests/typescript_semi/
tests/typescript_symbol/
tests/typescript_trailing_comma/
tests/typescript_tsx/
tests/typescript_tuple/
tests/typescript_typeparams/
tests/typescript_union
tests/typescript_union/
tests/union_intersection
tests/union_intersection
tests/intersection:
__snapshots__
intersection.js
jsfmt.spec.js

tests/typescript_union:
__snapshots__
inlining.ts
jsfmt.spec.js
union-parens.ts
with-type-params.ts

~~~

#### 2. bash

~~~
grep -n 'case "UnionTypeAnnotation"\|case "TSUnionType"\|case "IntersectionTypeAnnotation"\|case "TSParenthesizedType"' src/language-js/*.js src/*.js 2>/dev/null; git log --oneline -8 -- tests/typescript_union tests/union tests/flow_union tests/intersection tests/typescript/union; grep -rln "& (\s*$\|^ *) *&\|(\s*$" tests/*union* tests/*intersection* tests/typescript* --include=*.snap | head -30
~~~

**Result 2**

~~~
exit code 0, 0.2s
src/fast-path.js:373:    case "TSParenthesizedType": {
src/fast-path.js:458:    case "IntersectionTypeAnnotation":
src/fast-path.js:459:    case "UnionTypeAnnotation":
src/printer.js:2253:    case "IntersectionTypeAnnotation": {
src/printer.js:2278:    case "TSUnionType":
src/printer.js:2279:    case "UnionTypeAnnotation": {
src/printer.js:2571:    case "TSParenthesizedType": {
f119d4a9 Change run_spec to have explicit parser list (#3356)
46572968 Fix indentation of intersection object types (#3074)
5e146cda Use semicolons in Flow interface-like bodies (#2593)
987b9312 Fix: Union type with type params regression (#2688)
188c466c Don't call shouldHugType for function arguments, fixes #2458 (#2496)
e8f12cf6 TypeScript: Remove parens from type annotations where possible (#2098)
c7cacf05 Break if string | null (#2028)
db0be7fd fix conflict
tests/flow_union/__snapshots__/jsfmt.spec.js.snap
tests/typescript_union/__snapshots__/jsfmt.spec.js.snap
tests/typescript/conformance/classes/__snapshots__/jsfmt.spec.js.snap
tests/typescript/conformance/types/functions/__snapshots__/jsfmt.spec.js.snap
tests/typescript/conformance/types/firstTypeNode/__snapshots__/jsfmt.spec.js.snap
tests/typescript/webhost/__snapshots__/jsfmt.spec.js.snap
tests/typescript/custom/typeParameters/__snapshots__/jsfmt.spec.js.snap
tests/typescript_ambient/__snapshots__/jsfmt.spec.js.snap
tests/typescript_arrow/__snapshots__/jsfmt.spec.js.snap
tests/typescript_cast/__snapshots__/jsfmt.spec.js.snap
tests/typescript_comments/__snapshots__/jsfmt.spec.js.snap
tests/typescript_decorators/__snapshots__/jsfmt.spec.js.snap
tests/typescript_new/__snapshots__/jsfmt.spec.js.snap
tests/typescript_typeparams/__snapshots__/jsfmt.spec.js.snap
tests/typescript_union/__snapshots__/jsfmt.spec.js.snap

~~~

#### 3. bash

~~~
sed -n 2245,2365p src/printer.js; sed -n 2565,2580p src/printer.js; grep -n "TSParenthesizedType" -r src; sed -n 4935,4985p src/printer.js; sed -n 365,400p src/language-js/fast-path.js 2>/dev/null; sed -n 365,400p src/fast-path.js; sed -n 440,500p src/fast-path.js; grep -n "shouldHugType" -r src; sed -n 5095,5150p src/printer.js
~~~

**Result 3**

~~~
exit code 0, 0.4s
    }
    case "ClassImplements":
    case "InterfaceExtends":
      return concat([
        path.call(print, "id"),
        path.call(print, "typeParameters")
      ]);
    case "TSIntersectionType":
    case "IntersectionTypeAnnotation": {
      const types = path.map(print, "types");
      const result = [];
      let wasIndented = false;
      for (let i = 0; i < types.length; ++i) {
        if (i === 0) {
          result.push(types[i]);
        } else if (isObjectType(n.types[i - 1]) && isObjectType(n.types[i])) {
          // If both are objects, don't indent
          result.push(
            concat([" & ", wasIndented ? indent(types[i]) : types[i]])
          );
        } else if (!isObjectType(n.types[i - 1]) && !isObjectType(n.types[i])) {
          // If no object is involved, go to the next line if it breaks
          result.push(indent(concat([" &", line, types[i]])));
        } else {
          // If you go from object to non-object or vis-versa, then inline it
          if (i > 1) {
            wasIndented = true;
          }
          result.push(" & ", i > 1 ? indent(types[i]) : types[i]);
        }
      }
      return group(concat(result));
    }
    case "TSUnionType":
    case "UnionTypeAnnotation": {
      // single-line variation
      // A | B | C

      // multi-line variation
      // | A
      // | B
      // | C

      const parent = path.getParentNode();
      // If there's a leading comment, the parent is doing the indentation
      const shouldIndent =
        parent.type !== "TypeParameterInstantiation" &&
        parent.type !== "GenericTypeAnnotation" &&
        parent.type !== "TSTypeReference" &&
        !(
          (parent.type === "TypeAlias" ||
            parent.type === "VariableDeclarator") &&
          hasLeadingOwnLineComment(options.originalText, n)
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
        if (!shouldHug && shouldIndent) {
          printedType = align(2, printedType);
        }
        return comments.printComments(typePath, () => printedType, options);
      }, "types");

      if (shouldHug) {
        return join(" | ", printed);
      }

      const code = concat([
        ifBreak(concat([shouldIndent ? line : "", "| "])),
        join(concat([line, "| "]), printed)
      ]);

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

      return concat([
        n.static ? "static " : "",
        isGetterOrSetter(n) ? n.kind + " " : "",
        variance || "",
        printPropertyKey(path, options, print),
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
src/printer.js:2571:    case "TSParenthesizedType": {
src/fast-path.js:373:    case "TSParenthesizedType": {
src/fast-path.js:387:      // Delegate to inner TSParenthesizedType
src/fast-path.js:388:      if (node.typeAnnotation.type === "TSParenthesizedType") {
src/clean-ast.js:179:    // (TypeScript) bypass TSParenthesizedType
src/clean-ast.js:181:      ast.type === "TSParenthesizedType" &&
  );
}

function isNodeStartingWithDeclare(node, options) {
  if (!(options.parser === "flow" || options.parser === "typescript")) {
    return false;
  }
  return (
    options.originalText
      .slice(0, util.locStart(node))
      .match(/declare[ \t]*$/) ||
    options.originalText
      .slice(node.range[0], node.range[1])
      .startsWith("declare ")
  );
}

function shouldHugType(node) {
  if (isObjectType(node)) {
    return true;
  }

  if (node.type === "UnionTypeAnnotation" || node.type === "TSUnionType") {
    const voidCount = node.types.filter(
      n =>
        n.type === "VoidTypeAnnotation" ||
        n.type === "TSVoidKeyword" ||
        n.type === "NullLiteralTypeAnnotation" ||
        n.type === "TSNullKeyword"
    ).length;

    const objectCount = node.types.filter(
      n =>
        n.type === "ObjectTypeAnnotation" ||
        n.type === "TSTypeLiteral" ||
        // This is a bit aggressive but captures Array<{x}>
        n.type === "GenericTypeAnnotation" ||
        n.type === "TSTypeReference"
    ).length;

    if (node.types.length - 1 === voidCount && objectCount > 0) {
      return true;
    }
  }

  return false;
}

function shouldHugArguments(fun) {
  return (
    fun &&

          return false;
        }

        default:
          return false;
      }

    case "TSParenthesizedType": {
      const grandParent = this.getParentNode(1);
      if (
        (parent.type === "TypeParameter" ||
          parent.type === "VariableDeclarator" ||
          parent.type === "TypeAnnotation" ||
          parent.type === "GenericTypeAnnotation" ||
          parent.type === "TSTypeReference") &&
        (node.typeAnnotation.type === "TypeAnnotation" &&
          node.typeAnnotation.typeAnnotation.type !== "TSFunctionType" &&
          grandParent.type !== "TSTypeOperator")
      ) {
        return false;
      }
      // Delegate to inner TSParenthesizedType
      if (node.typeAnnotation.type === "TSParenthesizedType") {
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

    case "FunctionTypeAnnotation":
      return (
        parent.type === "UnionTypeAnnotation" ||
        parent.type === "IntersectionTypeAnnotation" ||
        parent.type === "ArrayTypeAnnotation"
      );

    case "StringLiteral":
    case "NumericLiteral":
    case "Literal":
      if (
        typeof node.value === "string" &&
        parent.type === "ExpressionStatement" &&
        // TypeScript workaround for eslint/typescript-eslint-parser#267
        // See corresponding workaround in printer.js case: "Literal"
        ((options.parser !== "typescript" && !parent.directive) ||
          (options.parser === "typescript" &&
            options.originalText.substr(util.locStart(node) - 1, 1) === "("))
      ) {
        // To avoid becoming a directive
        const grandParent = this.getParentNode(1);

        return (
          grandParent.type === "Program" ||
          grandParent.type === "BlockStatement"
        );
      }

      return (
        parent.type === "MemberExpression" &&
        typeof node.value === "number" &&
src/printer.js:1039:        (shouldHugType(n) &&
src/printer.js:2304:      const shouldHug = shouldHugType(n);
src/printer.js:3558:      (shouldHugType(n[paramsKey][0]) ||
src/printer.js:3560:          shouldHugType(n[paramsKey][0].id)) ||
src/printer.js:3562:          shouldHugType(n[paramsKey][0].typeName)) ||
src/printer.js:4952:function shouldHugType(node) {
function printAstToDoc(ast, options, addAlignmentSize) {
  addAlignmentSize = addAlignmentSize || 0;

  const cache = new Map();

  function printGenerically(path, args) {
    const node = path.getValue();

    const shouldCache = node && typeof node === "object" && args === undefined;
    if (shouldCache && cache.has(node)) {
      return cache.get(node);
    }

    const parent = path.getParentNode(0);
    // We let JSXElement print its comments itself because it adds () around
    // UnionTypeAnnotation has to align the child without the comments
    let res;
    if (
      ((node && isJSXNode(node)) ||
        (parent &&
          (parent.type === "JSXSpreadAttribute" ||
            parent.type === "JSXSpreadChild" ||
            parent.type === "UnionTypeAnnotation" ||
            parent.type === "TSUnionType" ||
            ((parent.type === "ClassDeclaration" ||
              parent.type === "ClassExpression") &&
              parent.superClass === node)))) &&
      !hasIgnoreComment(path)
    ) {
      res = genericPrint(path, options, printGenerically, args);
    } else {
      res = comments.printComments(
        path,
        p => genericPrint(p, options, printGenerically, args),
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
  if (addAlignmentSize > 0) {
    // Add a hardline to make the indents take effect
    // It should be removed in index.js format()
    doc = addAlignmentToDoc(
      docUtils.removeLines(concat([hardline, doc])),
      addAlignmentSize,
      options.tabWidth
    );
  }

~~~

#### 4. bash

~~~
cat tests/typescript_union/*.ts tests/typescript_union/jsfmt.spec.js tests/flow_union/jsfmt.spec.js tests/union_intersection/jsfmt.spec.js tests/intersection/*.js; ls tests/flow_union tests/union_intersection tests/typescript_keyof tests/typescript_tuple; cat tests/union_intersection/*.js; cat tests/typescript_union/__snapshots__/*; git diff package.json; cat tests/flow_union/*.js; cat tests_config/run_spec.js
~~~

**Result 4**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 0.3s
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
type GetChatsSagaEffects =
  | CallEffect
  | PutEffect<
      | GetUsersRequestedAction
      | GetChatsSucceededAction
      | GetChatsFailedAction
      | GetChatsStartedAction
    >
  | SelectEffect
run_spec(__dirname, ["typescript"]);
run_spec(__dirname, ["flow", "babylon"]);
run_spec(__dirname, ["flow"]);
export type ReallyBigSocketServer = ReallyBigSocketServerInterface & ReallyBigSocketServerStatics;

type Props = {
  propA: X
} & {
  propB: X
} & {
  propC: X
} & {
  propD: X
};

type Props = {
  focusedChildren?: React.Children,
  onClick: () => void,
  overlayChildren?: React.Children,
  style?: Object,
  thumbnail: ImageSource,
} & FooterProps;

type DuplexStreamOptions = ReadableStreamOptions & {
  allowHalfOpen?: boolean,
  readableObjectMode?: boolean
};

type DuplexStreamOptions = {
  allowHalfOpen?: boolean,
  readableObjectMode?: boolean
} & {
  allowHalfOpen?: boolean,
  readableObjectMode?: boolean
};

type DuplexStreamOptions = ReadableStreamOptions &
  WritableStreamOptions & {
    allowHalfOpen?: boolean,
    readableObjectMode?: boolean
  };

type DuplexStreamOptions = ReadableStreamOptions &
  WritableStreamOptions & {
    allowHalfOpen?: boolean,
    readableObjectMode?: boolean
  } & {
    allowHalfOpen?: boolean,
    readableObjectMode?: boolean
  };
run_spec(__dirname, ["flow"]);
tests/flow_union:
__snapshots__
jsfmt.spec.js
union.js

tests/typescript_keyof:
__snapshots__
jsfmt.spec.js
keyof.ts

tests/typescript_tuple:
__snapshots__
jsfmt.spec.js
trailing-comma.ts
tuple.ts

tests/union_intersection:
__snapshots__
jsfmt.spec.js
test.js
run_spec(__dirname, ["flow"]);
type T5 = "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" | "10" | "11" | "12" | "13";

type T6 = "a-long-string" | "another-long-string" | "yet-another-long-string" | "one-more-for-good-measure";

type T7 =
  { eventName: "these", a: number } |
  { eventName: "will", b: number } |
  { eventName: "not", c: number } |
  { eventName: "fit", d: number } |
  { eventName: "on", e: number } |
  { eventName: "one", f: number } |
  { eventName: "line", g: number };

type Comment = {
  type: 'CommentLine';
  _CommentLine: void;
  value: string;
  end: number;
  loc: {
    end: {column: number, line: number},
    start: {column: number, line: number},
  };
  start: number;
} | {
  type: 'CommentBlock';
  _CommentBlock: void;
  value: string;
  end: number;
  loc: {
    end: {column: number, line: number},
    start: {column: number, line: number},
  };
  start: number;
};
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`inlining.ts 1`] = `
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
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
interface RelayProps {
  articles: a | null;
}
interface RelayProps {
  articles: Array<{
    __id: string;
  } | null> | null | void;
}

type UploadState<E, EM, D> =
  // The upload hasnt begun yet
  | { type: "Not_begun" }
  // The upload timed out
  | { type: "Timed_out" }
  // Failed somewhere on the line
  | { type: "Failed"; error: E; errorMsg: EM }
  // Uploading to aws3 and CreatePostMutation succeeded
  | { type: "Success"; data: D };

type UploadState<E, EM, D> =
  // The upload hasnt begun yet
  | A
  // The upload timed out
  | B
  // Failed somewhere on the line
  | C
  // Uploading to aws3 and CreatePostMutation succeeded
  | D;

type window = Window & {
  __REDUX_DEVTOOLS_EXTENSION_COMPOSE__: Function;
};

`;

exports[`union-parens.ts 1`] = `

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
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
export type A =
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb;

export type B =
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb;

export type C =
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb;

export type D =
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb;

export type Multi = (string | number)[];

function f(): string | number {}

var x: string | number;
var y: string | number;

class Foo<T extends string | number> {}

interface Interface {
  i: (X | Y) & Z;
  j: Partial<X | Y>;
}

`;

exports[`with-type-params.ts 1`] = `
type GetChatsSagaEffects =
  | CallEffect
  | PutEffect<
      | GetUsersRequestedAction
      | GetChatsSucceededAction
      | GetChatsFailedAction
      | GetChatsStartedAction
    >
  | SelectEffect
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
type GetChatsSagaEffects =
  | CallEffect
  | PutEffect<
      | GetUsersRequestedAction
      | GetChatsSucceededAction
      | GetChatsFailedAction
      | GetChatsStartedAction
    >
  | SelectEffect;

`;
diff --git a/package.json b/package.json
index 685488d3..c618b85d 100644
--- a/package.json
+++ b/package.json
@@ -88,7 +88,7 @@
     "test": "jest",
     "test:dist": "cross-env NODE_ENV=production yarn test",
     "test-integration": "jest tests_integration",
-    "lint": "cross-env EFF_NO_LINK_RULES=true eslint . --format node_modules/eslint-friendly-formatter",
+    "lint": "echo noop",
     "lint-docs": "prettylint {.,docs,website}/*.md",
     "build": "node ./scripts/build/build.js",
     "build-docs": "node ./scripts/build/build-docs.js",
run_spec(__dirname, ["flow", "babylon"]);
interface RelayProps {
  articles: Array<{
    __id: string,
  } | null> | null | void | 1,
}

interface RelayProps {
  articles: Array<{
    __id: string,
  } | null> | null | void,
}

export function aPrettyLongFunction(aRatherLongParamName: string | null): string {}

export function aPrettyLongFunctionA(aRatherLongParameterName: {} | null): string[] {}
export function aPrettyLongFunctionB(aRatherLongParameterName: Function | null): string[] {}
export interface MyInterface {}
export function aPrettyLongFunctionC(aRatherLongParameterName: MyInterface | null): string[] {}
export type MyType = MyInterface
export function aPrettyLongFunctionD(aRatherLongParameterName: MyType | null): string[] {}

export function aShortFn(aShortParmName: MyType | null): string[] {}

export function aPrettyLongFunctionE(aRatherLongParameterName: Array<{
  __id: string,
} | null> | null | void): string[] {}
"use strict";

const fs = require("fs");
const extname = require("path").extname;
const prettier = require("./require_prettier");
const parser = require("../src/parser");
const massageAST = require("../src/clean-ast.js").massageAST;

const AST_COMPARE = process.env["AST_COMPARE"];
const VERIFY_ALL_PARSERS = process.env["VERIFY_ALL_PARSERS"] || false;
const ALL_PARSERS = process.env["ALL_PARSERS"]
  ? JSON.parse(process.env["ALL_PARSERS"])
  : ["flow", "graphql", "babylon", "typescript"];

function run_spec(dirname, parsers, options) {
  /* instabul ignore if */
  if (!parsers || !parsers.length) {
    throw new Error(`No parsers were specified for ${dirname}`);
  }

  fs.readdirSync(dirname).forEach(filename => {
    const path = dirname + "/" + filename;
    if (
      extname(filename) !== ".snap" &&
      fs.lstatSync(path).isFile() &&
      filename[0] !== "." &&
      filename !== "jsfmt.spec.js"
    ) {
      let rangeStart = 0;
      let rangeEnd = Infinity;
      const source = read(path)
        .replace(/\r\n/g, "\n")
        .replace("<<<PRETTIER_RANGE_START>>>", (match, offset) => {
          rangeStart = offset;
          return "";
        })
        .replace("<<<PRETTIER_RANGE_END>>>", (match, offset) => {
          rangeEnd = offset;
          return "";
        });

      const mergedOptions = Object.assign(mergeDefaultOptions(options || {}), {
        parser: parsers[0],
        rangeStart: rangeStart,
        rangeEnd: rangeEnd
      });
      const output = prettyprint(source, path, mergedOptions);
      test(`${filename} - ${mergedOptions.parser}-verify`, () => {
        expect(raw(source + "~".repeat(80) + "\n" + output)).toMatchSnapshot(
          filename
        );
      });

      getParsersToVerify(mergedOptions.parser, parsers.slice(1)).forEach(
        parserName => {
          test(`${filename} - ${parserName}-verify`, () => {
            const verifyOptions = Object.assign(mergedOptions, {
              parser: parserName
            });
            const verifyOutput = prettyprint(source, path, verifyOptions);
            expect(output).toEqual(verifyOutput);
          });
        }
      );

      if (AST_COMPARE) {
        const ast = parse(source, mergedOptions);
        const astMassaged = massageAST(ast);
        let ppastMassaged;
        let pperr = null;
        try {
          const ppast = parse(
            prettyprint(source, path, mergedOptions),
            mergedOptions
          );
          ppastMassaged = massageAST(ppast);
        } catch (e) {
          pperr = e.stack;
        }

        test(path + " parse", () => {
          expect(pperr).toBe(null);
          expect(ppastMassaged).toBeDefined();
          if (!ast.errors || ast.errors.length === 0) {
            expect(astMassaged).toEqual(ppastMassaged);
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
  if (typeof ast === "object") {
    const newObj = {};
    for (const key in ast) {
      if (
        key === "loc" ||
        key === "range" ||
        key === "raw" ||
        key === "comments" ||
        key === "parent" ||
        key === "prev"
      ) {
        continue;
      }
      newObj[key] = stripLocation(ast[key]);
    }
    return newObj;
  }
  return ast;
}

function parse(string, opts) {
  return stripLocation(parser.parse(string, opts));
}

function prettyprint(src, filename, options) {
  return prettier.format(
    src,
    Object.assign(
      {
        filepath: filename
      },
      options
    )
  );
}

function read(filename) {
  return fs.readFileSync(filename, "utf8");
}

/**
 * Wraps a string in a marker object that is used by `./raw-serializer.js` to
 * directly print that string in a snapshot without escaping all double quotes.
 * Backticks will still be escaped.
 */
function raw(string) {
  if (typeof string !== "string") {
    throw new Error("Raw snapshots have to be strings.");
  }
  return { [Symbol.for("raw")]: string };
}

function mergeDefaultOptions(parserConfig) {
  return Object.assign(
    {
      printWidth: 80
    },
    parserConfig
  );
}

function getParsersToVerify(parser, additionalParsers) {
  if (VERIFY_ALL_PARSERS) {
    return ALL_PARSERS.splice(ALL_PARSERS.indexOf(parser), 1);
  }
  return additionalParsers;
}

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 5. bash (JSON string)

~~~
"cat > /tmp/a.ts <<'E'\ntype State = {\n    sharedProperty: any;\n} & (\n    | { discriminant: \"FOO\"; foo: any }\n    | { discriminant: \"BAR\"; bar: any }\n    | { discriminant: \"BAZ\"; baz: any } \n);\ntype A1 = (\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | cccccccccccccccccccccc\n)[];\ntype A2 = keyof (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | cccccccccccccccccccccc);\ntype A3 = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | cccccccccccccccccccccc) & Foo;\ntype A4 = Foo & (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | cccccccccccccccccccccc);\ntype A5 = Foo & (A | B);\ntype A6 = {a: string} & ({aaaaaaaaaaaaaaaaaaaaaaaaaaaa: string, bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb: number,ccccccccc: string} | null);\ntype A7 = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | cccccccccccccccccccccc)[\"foo\"];\ntype A8 = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa & bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb & cccccccccccccccccccccc)[];\ntype A9 = [(aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | cccccccccccccccccccccc), B];\ntype B1 = X | (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | cccccccccccccccccccccc);\nlet b2: (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | cccccccccccccccccccccc);\nfunction f(a: (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb | cccccccccccccccccccccc)) {}\ntype B3 = { a: string } & (\n  // comment\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n);\ntype B4 = X | (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa & bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb & cccccccccccccccccccccc);\nE\nnode bin/prettier.js --parser typescript /tmp/a.ts; echo =====FLOW; grep -v \"A2\\|A7\" /tmp/a.ts | node bin/prettier.js --parser flow --stdin"
~~~

**Result 5**

~~~
exit code 0, 2.3s
type State = {
  sharedProperty: any;
} & (
  | { discriminant: "FOO"; foo: any }
  | { discriminant: "BAR"; bar: any }
  | { discriminant: "BAZ"; baz: any });
type A1 = (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc)[];
type A2 = keyof (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc);
type A3 = (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc) &
  Foo;
type A4 = Foo &
  (
    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    | cccccccccccccccccccccc);
type A5 = Foo & (A | B);
type A6 = { a: string } & ({
  aaaaaaaaaaaaaaaaaaaaaaaaaaaa: string;
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb: number;
  ccccccccc: string;
} | null);
type A7 = (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc)["foo"];
type A8 = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa &
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb &
  cccccccccccccccccccccc)[];
type A9 = [
  (
    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    | cccccccccccccccccccccc),
  B
];
type B1 =
  | X
  | (
      | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
      | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
      | cccccccccccccccccccccc);
let b2:
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc;
function f(
  a:
    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    | cccccccccccccccccccccc
) {}
type B3 = { a: string } & (// comment

  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);
type B4 =
  | X
  | (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa &
      bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb &
      cccccccccccccccccccccc);
=====FLOW
type State = {
  sharedProperty: any
} & (
  | { discriminant: "FOO", foo: any }
  | { discriminant: "BAR", bar: any }
  | { discriminant: "BAZ", baz: any });
type A1 = (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc)[];
type A3 = (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc) &
  Foo;
type A4 = Foo &
  (
    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    | cccccccccccccccccccccc);
type A5 = Foo & (A | B);
type A6 = { a: string } & ({
  aaaaaaaaaaaaaaaaaaaaaaaaaaaa: string,
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb: number,
  ccccccccc: string
} | null);
type A8 = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa &
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb &
  cccccccccccccccccccccc)[];
type A9 = [

    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    | cccccccccccccccccccccc,
  B
];
type B1 =
  | X
  | (
      | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
      | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
      | cccccccccccccccccccccc);
let b2:
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc;
function f(
  a:
    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    | cccccccccccccccccccccc
) {}
type B3 = { a: string } & // comment
(
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);
type B4 =
  | X
  | (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa &
      bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb &
      cccccccccccccccccccccc);

~~~

#### 6. bash

~~~
{
 "command": "sed -n 1,175p src/fast-path.js; grep -n \"needsParens\" -r src; cat > /tmp/p.js <<'E'\nconst p=require('/testbed/src/parser');\nfor (const s of [\"type A = B & (C | D);\",\"type A = ((C | D))[];\",\"type A = keyof (C|D);\",\"type A=(C|D)['x']\",\"type A=[(C|D)]\",\"let x: (C|D)\"]) {\n const f=(n)=>n&&typeof n==='object'?Array.isArray(n)?n.map(f):Object.keys(n).filter(k=>!['range','loc','tokens','comments','start','end'].includes(k)).reduce((o,k)=>(o[k]=f(n[k]),o),{}):n;\n console.log(s, JSON.stringify(f(p.parse(s,{parser:'typescript',originalText:s})).body[0]));\n}\nE\nnode /tmp/p.js; cat tests/typescript_keyof/*.ts tests/intersection/*.js; tail -c 1500 tests/flow_union/__snapshots__/*; npx jest 2>&1 | tail -15; git log --oneline -5 -- tests/flow_union",
 "timeout_s": 900
}
~~~

**Result 6**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 37.5s
"use strict";

const assert = require("assert");
const util = require("./util");
const startsWithNoLookaheadToken = util.startsWithNoLookaheadToken;

function FastPath(value) {
  assert.ok(this instanceof FastPath);
  this.stack = [value];
}

// The name of the current property is always the penultimate element of
// this.stack, and always a String.
FastPath.prototype.getName = function getName() {
  const s = this.stack;
  const len = s.length;
  if (len > 1) {
    return s[len - 2];
  }
  // Since the name is always a string, null is a safe sentinel value to
  // return if we do not know the name of the (root) value.
  /* istanbul ignore next */
  return null;
};

// The value of the current property is always the final element of
// this.stack.
FastPath.prototype.getValue = function getValue() {
  const s = this.stack;
  return s[s.length - 1];
};

function getNodeHelper(path, count) {
  const s = path.stack;

  for (let i = s.length - 1; i >= 0; i -= 2) {
    const value = s[i];

    if (value && !Array.isArray(value) && --count < 0) {
      return value;
    }
  }

  return null;
}

FastPath.prototype.getNode = function getNode(count) {
  return getNodeHelper(this, ~~count);
};

FastPath.prototype.getParentNode = function getParentNode(count) {
  return getNodeHelper(this, ~~count + 1);
};

// Temporarily push properties named by string arguments given after the
// callback function onto this.stack, then call the callback with a
// reference to this (modified) FastPath object. Note that the stack will
// be restored to its original state after the callback is finished, so it
// is probably a mistake to retain a reference to the path.
FastPath.prototype.call = function call(callback /*, name1, name2, ... */) {
  const s = this.stack;
  const origLen = s.length;
  let value = s[origLen - 1];
  const argc = arguments.length;
  for (let i = 1; i < argc; ++i) {
    const name = arguments[i];
    value = value[name];
    s.push(name, value);
  }
  const result = callback(this);
  s.length = origLen;
  return result;
};

// Similar to FastPath.prototype.call, except that the value obtained by
// accessing this.getValue()[name1][name2]... should be array-like. The
// callback will be called with a reference to this path object for each
// element of the array.
FastPath.prototype.each = function each(callback /*, name1, name2, ... */) {
  const s = this.stack;
  const origLen = s.length;
  let value = s[origLen - 1];
  const argc = arguments.length;

  for (let i = 1; i < argc; ++i) {
    const name = arguments[i];
    value = value[name];
    s.push(name, value);
  }

  for (let i = 0; i < value.length; ++i) {
    if (i in value) {
      s.push(i, value[i]);
      // If the callback needs to know the value of i, call
      // path.getName(), assuming path is the parameter name.
      callback(this);
      s.length -= 2;
    }
  }

  s.length = origLen;
};

// Similar to FastPath.prototype.each, except that the results of the
// callback function invocations are stored in an array and returned at
// the end of the iteration.
FastPath.prototype.map = function map(callback /*, name1, name2, ... */) {
  const s = this.stack;
  const origLen = s.length;
  let value = s[origLen - 1];
  const argc = arguments.length;

  for (let i = 1; i < argc; ++i) {
    const name = arguments[i];
    value = value[name];
    s.push(name, value);
  }

  const result = new Array(value.length);

  for (let i = 0; i < value.length; ++i) {
    if (i in value) {
      s.push(i, value[i]);
      result[i] = callback(this, i);
      s.length -= 2;
    }
  }

  s.length = origLen;

  return result;
};

FastPath.prototype.needsParens = function(options) {
  const parent = this.getParentNode();
  if (!parent) {
    return false;
  }

  const name = this.getName();
  const node = this.getNode();

  // If the value of this path is some child of a Node and not a Node
  // itself, then it doesn't need parentheses. Only Node objects (in
  // fact, only Expression nodes) need parentheses.
  if (this.getValue() !== node) {
    return false;
  }

  // Only statements don't need parentheses.
  if (isStatement(node)) {
    return false;
  }

  // Closure compiler requires that type casted expressions to be surrounded by
  // parentheses.
  if (util.hasClosureCompilerTypeCastComment(options.originalText, node)) {
    return true;
  }

  // Identifiers never need parentheses.
  if (node.type === "Identifier") {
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
src/printer.js:140:  let needsParens = false;
src/printer.js:206:    // computing path.needsParens() except in this case.
src/printer.js:207:    needsParens = path.needsParens(options);
src/printer.js:211:  if (needsParens) {
src/printer.js:217:  if (needsParens) {
src/printer.js:1209:      // See corresponding workaround in fast-path.js needsParens()
src/printer.js:2163:      const needsParens =
src/printer.js:2174:      if (needsParens) {
src/printer.js:2198:      if (needsParens) {
src/printer.js:4759:    path.needsParens(options) ||
src/fast-path.js:134:FastPath.prototype.needsParens = function(options) {
type A = B & (C | D); {"type":"VariableDeclaration","kind":"type","declarations":[{"type":"VariableDeclarator","id":{"type":"Identifier","name":"A"},"init":{"type":"TSIntersectionType","types":[{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"B"}},{"type":"TSParenthesizedType","typeAnnotation":{"type":"TypeAnnotation","typeAnnotation":{"type":"TSUnionType","types":[{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"C"}},{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"D"}}]}}}]}}]}
type A = ((C | D))[]; {"type":"VariableDeclaration","kind":"type","declarations":[{"type":"VariableDeclarator","id":{"type":"Identifier","name":"A"},"init":{"type":"TSArrayType","elementType":{"type":"TSParenthesizedType","typeAnnotation":{"type":"TypeAnnotation","typeAnnotation":{"type":"TSParenthesizedType","typeAnnotation":{"type":"TypeAnnotation","typeAnnotation":{"type":"TSUnionType","types":[{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"C"}},{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"D"}}]}}}}}}}]}
type A = keyof (C|D); {"type":"VariableDeclaration","kind":"type","declarations":[{"type":"VariableDeclarator","id":{"type":"Identifier","name":"A"},"init":{"type":"TSTypeOperator","operator":127,"typeAnnotation":{"type":"TypeAnnotation","typeAnnotation":{"type":"TSParenthesizedType","typeAnnotation":{"type":"TypeAnnotation","typeAnnotation":{"type":"TSUnionType","types":[{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"C"}},{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"D"}}]}}}}}}]}
type A=(C|D)['x'] {"type":"VariableDeclaration","kind":"type","declarations":[{"type":"VariableDeclarator","id":{"type":"Identifier","name":"A"},"init":{"type":"TSIndexedAccessType","objectType":{"type":"TSParenthesizedType","typeAnnotation":{"type":"TypeAnnotation","typeAnnotation":{"type":"TSUnionType","types":[{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"C"}},{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"D"}}]}}},"indexType":{"type":"TSLastTypeNode","literal":{"type":"Literal","raw":"'x'","value":"x"}}}}]}
type A=[(C|D)] {"type":"VariableDeclaration","kind":"type","declarations":[{"type":"VariableDeclarator","id":{"type":"Identifier","name":"A"},"init":{"type":"TSTupleType","elementTypes":[{"type":"TSParenthesizedType","typeAnnotation":{"type":"TypeAnnotation","typeAnnotation":{"type":"TSUnionType","types":[{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"C"}},{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"D"}}]}}}]}}]}
let x: (C|D) {"type":"VariableDeclaration","declarations":[{"type":"VariableDeclarator","id":{"type":"Identifier","name":"x","typeAnnotation":{"type":"TypeAnnotation","typeAnnotation":{"type":"TSParenthesizedType","typeAnnotation":{"type":"TypeAnnotation","typeAnnotation":{"type":"TSUnionType","types":[{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"C"}},{"type":"TSTypeReference","typeName":{"type":"Identifier","name":"D"}}]}}}}},"init":null}],"kind":"let"}
type A = keyof (T | U);
type B = keyof (X & Y);
type C = keyof T | U;
type D = keyof X & Y;

export type ReallyBigSocketServer = ReallyBigSocketServerInterface & ReallyBigSocketServerStatics;

type Props = {
  propA: X
} & {
  propB: X
} & {
  propC: X
} & {
  propD: X
};

type Props = {
  focusedChildren?: React.Children,
  onClick: () => void,
  overlayChildren?: React.Children,
  style?: Object,
  thumbnail: ImageSource,
} & FooterProps;

type DuplexStreamOptions = ReadableStreamOptions & {
  allowHalfOpen?: boolean,
  readableObjectMode?: boolean
};

type DuplexStreamOptions = {
  allowHalfOpen?: boolean,
  readableObjectMode?: boolean
} & {
  allowHalfOpen?: boolean,
  readableObjectMode?: boolean
};

type DuplexStreamOptions = ReadableStreamOptions &
  WritableStreamOptions & {
    allowHalfOpen?: boolean,
    readableObjectMode?: boolean
  };

type DuplexStreamOptions = ReadableStreamOptions &
  WritableStreamOptions & {
    allowHalfOpen?: boolean,
    readableObjectMode?: boolean
  } & {
    allowHalfOpen?: boolean,
    readableObjectMode?: boolean
  };
run_spec(__dirname, ["flow"]);
l): string[] {}
export interface MyInterface {}
export function aPrettyLongFunctionC(aRatherLongParameterName: MyInterface | null): string[] {}
export type MyType = MyInterface
export function aPrettyLongFunctionD(aRatherLongParameterName: MyType | null): string[] {}

export function aShortFn(aShortParmName: MyType | null): string[] {}

export function aPrettyLongFunctionE(aRatherLongParameterName: Array<{
  __id: string,
} | null> | null | void): string[] {}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
interface RelayProps {
  articles:
    | Array<{
        __id: string
      } | null>
    | null
    | void
    | 1;
}

interface RelayProps {
  articles: Array<{
    __id: string
  } | null> | null | void;
}

export function aPrettyLongFunction(
  aRatherLongParamName: string | null
): string {}

export function aPrettyLongFunctionA(
  aRatherLongParameterName: {} | null
): string[] {}
export function aPrettyLongFunctionB(
  aRatherLongParameterName: Function | null
): string[] {}
export interface MyInterface {}
export function aPrettyLongFunctionC(
  aRatherLongParameterName: MyInterface | null
): string[] {}
export type MyType = MyInterface;
export function aPrettyLongFunctionD(
  aRatherLongParameterName: MyType | null
): string[] {}

export function aShortFn(aShortParmName: MyType | null): string[] {}

export function aPrettyLongFunctionE(
  aRatherLongParameterName: Array<{
    __id: string
  } | null> | null | void
): string[] {}

`;
PASS tests/css_numbers/jsfmt.spec.js
PASS tests/css_media/jsfmt.spec.js
PASS tests/css_trailing_comma/jsfmt.spec.js
PASS tests/css_import/jsfmt.spec.js
PASS tests/css_prefix/jsfmt.spec.js
PASS tests/range_css/jsfmt.spec.js
PASS tests/css_case/jsfmt.spec.js
PASS tests/css_grid/jsfmt.spec.js
PASS tests/css_colon/jsfmt.spec.js

Test Suites: 795 passed, 795 total
Tests:       3749 passed, 3749 total
Snapshots:   3066 passed, 3066 total
Time:        32.903s
Ran all test suites.
f119d4a9 Change run_spec to have explicit parser list (#3356)
5e146cda Use semicolons in Flow interface-like bodies (#2593)
188c466c Don't call shouldHugType for function arguments, fixes #2458 (#2496)
c7cacf05 Break if string | null (#2028)
fe496507 Inline | null and | void (#1734)

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Solver note**

~~~
The opening side of the parser breaks but the closing paren doesn't, which also affects arrays, keyof, indexed access, tuples, nested unions and Flow. I'm writing the expected snapshot output by hand before touching the source.


~~~

#### 7. edit

~~~
{
 "path": "tests/typescript_union/union-parens.ts",
 "old": "    j: Partial<(X | Y)>;\n}\n",
 "new": "    j: Partial<(X | Y)>;\n}\n\ntype State = {\n    sharedProperty: any;\n} & (\n    | { discriminant: \"FOO\"; foo: any }\n    | { discriminant: \"BAR\"; bar: any }\n    | { discriminant: \"BAZ\"; baz: any } \n);\n\ntype InIntersection = Foo & (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype FirstInIntersection = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb) & Foo;\n\ntype InUnion = Foo | (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype InArray = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)[];\n\ntype DoubleParens = ((aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb))[];\n\ntype InKeyof = keyof (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype InIndexedAccess = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)[\"foo\"];\n\ntype Short = { a: string } & (A | B);\n\ntype Hugged = { a: string } & ({ aaaaaaaaaaaaaaaaaaaaaaaaaaaa: string, bbbbbbbbbbbbbbbbbbbbbbbbbbb: number } | null);\n\nlet redundant: (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n"
}
~~~

**Result 7**

~~~
Edited tests/typescript_union/union-parens.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "tests/typescript_union/__snapshots__/jsfmt.spec.js.snap",
 "old": "    j: Partial<(X | Y)>;\n}\n",
 "new": "    j: Partial<(X | Y)>;\n}\n\ntype State = {\n    sharedProperty: any;\n} & (\n    | { discriminant: \"FOO\"; foo: any }\n    | { discriminant: \"BAR\"; bar: any }\n    | { discriminant: \"BAZ\"; baz: any } \n);\n\ntype InIntersection = Foo & (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype FirstInIntersection = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb) & Foo;\n\ntype InUnion = Foo | (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype InArray = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)[];\n\ntype DoubleParens = ((aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb))[];\n\ntype InKeyof = keyof (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype InIndexedAccess = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)[\"foo\"];\n\ntype Short = { a: string } & (A | B);\n\ntype Hugged = { a: string } & ({ aaaaaaaaaaaaaaaaaaaaaaaaaaaa: string, bbbbbbbbbbbbbbbbbbbbbbbbbbb: number } | null);\n\nlet redundant: (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n"
}
~~~

**Result 8**

~~~
Edited tests/typescript_union/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/typescript_union/__snapshots__/jsfmt.spec.js.snap",
 "old": "  j: Partial<X | Y>;\n}\n",
 "new": "  j: Partial<X | Y>;\n}\n\ntype State = {\n  sharedProperty: any;\n} & (\n  | { discriminant: \"FOO\"; foo: any }\n  | { discriminant: \"BAR\"; bar: any }\n  | { discriminant: \"BAZ\"; baz: any }\n);\n\ntype InIntersection = Foo &\n  (\n    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n  );\n\ntype FirstInIntersection = (\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n) &\n  Foo;\n\ntype InUnion =\n  | Foo\n  | (\n      | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n      | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n    );\n\ntype InArray = (\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n)[];\n\ntype DoubleParens = (\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n)[];\n\ntype InKeyof = keyof (\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n);\n\ntype InIndexedAccess = (\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n)[\"foo\"];\n\ntype Short = { a: string } & (A | B);\n\ntype Hugged = { a: string } & ({\n  aaaaaaaaaaaaaaaaaaaaaaaaaaaa: string;\n  bbbbbbbbbbbbbbbbbbbbbbbbbbb: number;\n} | null);\n\nlet redundant:\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb;\n"
}
~~~

**Result 9**

~~~
Edited tests/typescript_union/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "tests/flow_union/union-parens.js",
 "content": "type State = {\n  sharedProperty: any;\n} & (\n  | { discriminant: \"FOO\"; foo: any }\n  | { discriminant: \"BAR\"; bar: any }\n  | { discriminant: \"BAZ\"; baz: any }\n);\n\ntype InUnion = Foo | (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype InArray = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)[];\n\ntype InNullable = ?(aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype Short = { a: string } & (A | B);\n"
}
~~~

**Result 10**

~~~
Created tests/flow_union/union-parens.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
 "path": "tests/flow_union/__snapshots__/jsfmt.spec.js.snap",
 "old": "// Jest Snapshot v1, https://goo.gl/fbAQLP\n",
 "new": "// Jest Snapshot v1, https://goo.gl/fbAQLP\n\nexports[`union-parens.js 1`] = `\ntype State = {\n  sharedProperty: any;\n} & (\n  | { discriminant: \"FOO\"; foo: any }\n  | { discriminant: \"BAR\"; bar: any }\n  | { discriminant: \"BAZ\"; baz: any }\n);\n\ntype InUnion = Foo | (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype InArray = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)[];\n\ntype InNullable = ?(aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);\n\ntype Short = { a: string } & (A | B);\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\ntype State = {\n  sharedProperty: any\n} & (\n  | { discriminant: \"FOO\", foo: any }\n  | { discriminant: \"BAR\", bar: any }\n  | { discriminant: \"BAZ\", baz: any }\n);\n\ntype InUnion =\n  | Foo\n  | (\n      | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n      | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n    );\n\ntype InArray = (\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n)[];\n\ntype InNullable = ?(\n  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\n  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n);\n\ntype Short = { a: string } & (A | B);\n\n`;\n"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 12. bash

~~~
npx jest --ci tests/typescript_union tests/flow_union 2>&1 | head -150; grep -n "(\.\.\." src/*.js | head -3; grep -n '"node"' package.json
~~~

**Result 11**

~~~
Edited tests/flow_union/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 12**

~~~
exit code 0, 4.1s
FAIL tests/typescript_union/jsfmt.spec.js
  ● union-parens.ts - typescript-verify

    expect(value).toMatchSnapshot()

    Received value does not match stored snapshot 1.

    - Snapshot
    + Received

    @@ -91,51 +91,43 @@
      type State = {
        sharedProperty: any;
      } & (
        | { discriminant: "FOO"; foo: any }
        | { discriminant: "BAR"; bar: any }
    -   | { discriminant: "BAZ"; baz: any }
    - );
    +   | { discriminant: "BAZ"; baz: any });

      type InIntersection = Foo &
        (
          | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -     | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    -   );
    +     | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);

      type FirstInIntersection = (
        | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    - ) &
    +   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb) &
        Foo;

      type InUnion =
        | Foo
        | (
            | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -       | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    -     );
    +       | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);

      type InArray = (
        | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    - )[];
    +   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)[];

      type DoubleParens = (
        | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    - )[];
    +   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)[];

      type InKeyof = keyof (
        | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    - );
    +   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);

      type InIndexedAccess = (
        | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    - )["foo"];
    +   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)["foo"];

      type Short = { a: string } & (A | B);

      type Hugged = { a: string } & ({
        aaaaaaaaaaaaaaaaaaaaaaaaaaaa: string;

      at Object.<anonymous> (tests_config/run_spec.js:49:62)
          at new Promise (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

 › 1 snapshot test failed.
FAIL tests/flow_union/jsfmt.spec.js
  ● union-parens.js - flow-verify

    expect(value).toMatchSnapshot()

    Received value does not match stored snapshot 1.

    - Snapshot
    + Received

    @@ -17,26 +17,22 @@
      type State = {
        sharedProperty: any
      } & (
        | { discriminant: "FOO", foo: any }
        | { discriminant: "BAR", bar: any }
    -   | { discriminant: "BAZ", baz: any }
    - );
    +   | { discriminant: "BAZ", baz: any });

      type InUnion =
        | Foo
        | (
            | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -       | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    -     );
    +       | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);

      type InArray = (
        | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    - )[];
    +   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)[];

      type InNullable = ?(
        | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    -   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    - );
    +   | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb);

      type Short = { a: string } & (A | B);

      at Object.<anonymous> (tests_config/run_spec.js:49:62)
          at new Promise (<anonymous>)

 › 1 snapshot test failed.
Snapshot Summary
 › 2 snapshot tests failed in 2 test suites. Inspect your code changes or run with `npm run npx -- -u` to update them.

Test Suites: 2 failed, 2 total
Tests:       2 failed, 5 passed, 7 total
Snapshots:   2 failed, 3 passed, 5 total
Time:        1.139s
Ran all test suites matching /tests\/typescript_union|tests\/flow_union/i.
14:    "node": ">=4"

~~~

**Assistant**

~~~
All failures are the issue's symptom and nothing else. Now the fix.
~~~

#### 13. edit

~~~
{
 "path": "src/fast-path.js",
 "old": "function getNodeHelper(path, count) {\n  const s = path.stack;\n\n  for (let i = s.length - 1; i >= 0; i -= 2) {\n    const value = s[i];\n\n    if (value && !Array.isArray(value) && --count < 0) {\n      return value;\n    }\n  }\n\n  return null;\n}",
 "new": "function getNodeStackIndex(path, count) {\n  const s = path.stack;\n\n  for (let i = s.length - 1; i >= 0; i -= 2) {\n    const value = s[i];\n\n    if (value && !Array.isArray(value) && --count < 0) {\n      return i;\n    }\n  }\n\n  return -1;\n}\n\nfunction getNodeHelper(path, count) {\n  const index = getNodeStackIndex(path, count);\n  return index === -1 ? null : path.stack[index];\n}"
}
~~~

**Result 13**

~~~
Edited src/fast-path.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/fast-path.js",
 "old": "// Similar to FastPath.prototype.call, except that the value obtained by\n// accessing",
 "new": "// Temporarily rewind this.stack to the node that getParentNode(count) returns,\n// then call the callback with a reference to this (modified) FastPath object.\n// The stack is restored after the callback is finished.\nFastPath.prototype.callParent = function callParent(callback, count) {\n  const index = getNodeStackIndex(this, ~~count + 1);\n  assert.ok(index !== -1);\n  const rest = this.stack.splice(index + 1);\n  const result = callback(this);\n  this.stack.push.apply(this.stack, rest);\n  return result;\n};\n\n// Similar to FastPath.prototype.call, except that the value obtained by\n// accessing"
}
~~~

**Result 14**

~~~
Edited src/fast-path.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/printer.js",
 "old": "      return group(shouldIndent ? indent(code) : code);\n    }\n    case \"NullableTypeAnnotation\":",
 "new": "      return group(\n        concat([\n          shouldIndent ? indent(code) : code,\n          // Put the closing paren on its own line, like the opening one\n          isTypePrintedInParens(path, options) ? softline : \"\"\n        ])\n      );\n    }\n    case \"NullableTypeAnnotation\":"
}
~~~

**Result 15**

~~~
Edited src/printer.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/printer.js",
 "old": "function shouldHugType(node) {",
 "new": "// In Flow the type itself gets the parens. In TypeScript they are printed by a\n// surrounding TSParenthesizedType (its child is wrapped in a TypeAnnotation).\nfunction isTypePrintedInParens(path, options) {\n  if (path.needsParens(options)) {\n    return true;\n  }\n\n  let level = 0;\n  let parent = path.getParentNode(level);\n  while (\n    parent &&\n    (parent.type === \"TypeAnnotation\" || parent.type === \"TSParenthesizedType\")\n  ) {\n    if (\n      parent.type === \"TSParenthesizedType\" &&\n      path.callParent(parentPath => parentPath.needsParens(options), level)\n    ) {\n      return true;\n    }\n    parent = path.getParentNode(++level);\n  }\n\n  return false;\n}\n\nfunction shouldHugType(node) {"
}
~~~

**Result 16**

~~~
Edited src/printer.js (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "npx jest --ci 2>&1 | grep -v ^PASS | tail -60; npx eslint src; node bin/prettier.js -l src/printer.js src/fast-path.js\nnode bin/prettier.js --parser typescript /tmp/a.ts >/tmp/o.ts; cat /tmp/o.ts; node bin/prettier.js --parser typescript /tmp/o.ts | diff /tmp/o.ts - && echo stable\nprintf 'type A = X & (aaaaaaaaaaaaaa // one\\n | bbbbbbbbbbb // two\\n);' | node bin/prettier.js --stdin --parser typescript\nAST_COMPARE=1 npx jest --ci tests/typescript_union tests/flow_union 2>&1 | tail -8; git status --short",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 35.6s

Test Suites: 795 passed, 795 total
Tests:       3751 passed, 3751 total
Snapshots:   3067 passed, 3067 total
Time:        20.707s, estimated 24s
Ran all test suites.
type State = {
  sharedProperty: any;
} & (
  | { discriminant: "FOO"; foo: any }
  | { discriminant: "BAR"; bar: any }
  | { discriminant: "BAZ"; baz: any }
);
type A1 = (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc
)[];
type A2 = keyof (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc
);
type A3 = (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc
) &
  Foo;
type A4 = Foo &
  (
    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    | cccccccccccccccccccccc
  );
type A5 = Foo & (A | B);
type A6 = { a: string } & ({
  aaaaaaaaaaaaaaaaaaaaaaaaaaaa: string;
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb: number;
  ccccccccc: string;
} | null);
type A7 = (
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc
)["foo"];
type A8 = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa &
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb &
  cccccccccccccccccccccc)[];
type A9 = [
  (
    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    | cccccccccccccccccccccc
  ),
  B
];
type B1 =
  | X
  | (
      | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
      | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
      | cccccccccccccccccccccc
    );
let b2:
  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  | cccccccccccccccccccccc;
function f(
  a:
    | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    | cccccccccccccccccccccc
) {}
type B3 = { a: string } & (// comment

  | aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  | bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
);
type B4 =
  | X
  | (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa &
      bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb &
      cccccccccccccccccccccc);
70a71
>
type A = X &
  (
    | aaaaaaaaaaaaaa // one
    | bbbbbbbbbbb
  ); // two
PASS tests/flow_union/jsfmt.spec.js
PASS tests/typescript_union/jsfmt.spec.js

Test Suites: 2 passed, 2 total
Tests:       12 passed, 12 total
Snapshots:   5 passed, 5 total
Time:        1.289s
Ran all test suites matching /tests\/typescript_union|tests\/flow_union/i.
 M package.json
 M src/fast-path.js
 M src/printer.js
 M tests/flow_union/__snapshots__/jsfmt.spec.js.snap
 M tests/typescript_union/__snapshots__/jsfmt.spec.js.snap
 M tests/typescript_union/union-parens.ts
?? tests/flow_union/union-parens.js

~~~

**Assistant**

~~~
The closing parenthesis of a multi-line union now goes on its own line, and the issue's example prints exactly as expected. The full test suite passes, including the new cases, and lint is clean.

**The rule:** when a union type is printed inside parentheses and breaks over several lines, `)` goes on its own line to match `(`. This fixes the issue's `{…} & ( | … )` case. The same bug existed for unions nested in other unions, arrays (`(…)[]`), `keyof (…)`, `(…)["key"]`, TypeScript tuple elements, and Flow's `?(…)`, so those are fixed too.

**Unchanged:**
- Unions that fit on one line, such as `(A | B)`.
- Object-or-null unions such as `({ … } | null)`.
- Unions whose redundant parentheses get removed.
- Pure intersections in parentheses, `(A &\n  B)[]`, because their opening parenthesis doesn't get its own line either.

**Code changes:**
- `src/printer.js`: the union printer adds a line break before `)` when the type is printed in parentheses. In TypeScript those parentheses belong to a surrounding node, so a small helper, `isTypePrintedInParens`, checks for that.
- `src/fast-path.js`: a new `callParent` method lets the helper reuse the existing `needsParens` logic on that surrounding node.

**Tests:** I extended `tests/typescript_union/union-parens.ts` and added `tests/flow_union/union-parens.js`, which runs with both the Flow and Babylon parsers.

**Existing comment problem:** a comment placed right after the opening parenthesis in TypeScript still prints awkwardly (`(// comment` followed by a blank line), and formatting that output again adds another blank line. The awkward placement was there before this change, and I left it alone as a separate problem.
~~~

Session completed.
