# prettier__prettier-8046

Local evaluation result: resolved.

Submitted patch SHA-256: `8a2930844e494bfc29279df94e5ec0334388ec75644b187dc2f175acb46870cf`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; cat src/language-js/parser-babel.js; ls tests | grep -i -E "error|babel|cast|misc"; ls changelog_unreleased changelog_unreleased/* | head -80; grep -n '"@babel/parser"\|"version"' package.json node_modules/@babel/parser/package.json
~~~

**Result 1**

~~~
exit code 0, 0.8s
19545e049 docs: HTTPS link (#8273)
85a2db5a0 Fix css tests (#8264)
ce2114533 Fix extra space after minus in CSS-in-JS (#8255)
 M package.json
"use strict";

const createError = require("../common/parser-create-error");
const { hasPragma } = require("./pragma");
const locFns = require("./loc");
const postprocess = require("./postprocess");

function babelOptions({ sourceType, extraPlugins = [] }) {
  return {
    sourceType,
    allowAwaitOutsideFunction: true,
    allowImportExportEverywhere: true,
    allowReturnOutsideFunction: true,
    allowSuperOutsideMethod: true,
    allowUndeclaredExports: true,
    errorRecovery: true,
    createParenthesizedExpressions: true,
    plugins: [
      "doExpressions",
      "objectRestSpread",
      "classProperties",
      "exportDefaultFrom",
      "exportNamespaceFrom",
      "asyncGenerators",
      "functionBind",
      "functionSent",
      "dynamicImport",
      "numericSeparator",
      "importMeta",
      "optionalCatchBinding",
      "optionalChaining",
      "classPrivateProperties",
      "nullishCoalescingOperator",
      "bigInt",
      "throwExpressions",
      "logicalAssignment",
      "classPrivateMethods",
      "v8intrinsic",
      "partialApplication",
      ["decorators", { decoratorsBeforeExport: false }],
      ...extraPlugins,
    ],
  };
}

function resolvePluginsConflict(
  condition,
  pluginCombinations,
  conflictPlugins
) {
  if (!condition) {
    return pluginCombinations;
  }
  const combinations = [];
  for (const combination of pluginCombinations) {
    for (const plugin of conflictPlugins) {
      combinations.push([...combination, plugin]);
    }
  }
  return combinations;
}

function createParse(parseMethod, ...pluginCombinations) {
  return (text, parsers, opts) => {
    // Inline the require to avoid loading all the JS if we don't use it
    const babel = require("@babel/parser");

    const sourceType =
      opts && opts.__babelSourceType === "script" ? "script" : "module";

    let ast;
    try {
      const combinations = resolvePluginsConflict(
        text.includes("|>"),
        pluginCombinations,
        [
          ["pipelineOperator", { proposal: "smart" }],
          ["pipelineOperator", { proposal: "minimal" }],
          ["pipelineOperator", { proposal: "fsharp" }],
        ]
      );
      ast = tryCombinations(
        (options) => babel[parseMethod](text, options),
        combinations.map((extraPlugins) =>
          babelOptions({ sourceType, extraPlugins })
        )
      );
    } catch (error) {
      throw createError(
        // babel error prints (l:c) with cols that are zero indexed
        // so we need our custom error
        error.message.replace(/ \(.*\)/, ""),
        {
          start: {
            line: error.loc.line,
            column: error.loc.column + 1,
          },
        }
      );
    }
    delete ast.tokens;
    return postprocess(ast, { ...opts, originalText: text });
  };
}

const parse = createParse("parse", ["jsx", "flow"]);
const parseFlow = createParse("parse", [
  "jsx",
  ["flow", { all: true, enums: true }],
]);
const parseTypeScript = createParse(
  "parse",
  ["jsx", "typescript"],
  ["typescript"]
);
const parseExpression = createParse("parseExpression", ["jsx"]);

function tryCombinations(fn, combinations) {
  let error;
  for (let i = 0; i < combinations.length; i++) {
    try {
      return fn(combinations[i]);
    } catch (_error) {
      if (!error) {
        error = _error;
      }
    }
  }
  throw error;
}

function parseJson(text, parsers, opts) {
  const ast = parseExpression(text, parsers, opts);

  ast.comments.forEach(assertJsonNode);
  assertJsonNode(ast);

  return ast;
}

function assertJsonNode(node, parent) {
  switch (node.type) {
    case "ArrayExpression":
      return node.elements.forEach(assertJsonChildNode);
    case "ObjectExpression":
      return node.properties.forEach(assertJsonChildNode);
    case "ObjectProperty":
      if (node.computed) {
        throw createJsonError("computed");
      }

      if (node.shorthand) {
        throw createJsonError("shorthand");
      }
      return [node.key, node.value].forEach(assertJsonChildNode);
    case "UnaryExpression":
      switch (node.operator) {
        case "+":
        case "-":
          return assertJsonChildNode(node.argument);
        default:
          throw createJsonError("operator");
      }
    case "Identifier":
      if (parent && parent.type === "ObjectProperty" && parent.key === node) {
        return;
      }
      throw createJsonError();
    case "NullLiteral":
    case "BooleanLiteral":
    case "NumericLiteral":
    case "StringLiteral":
      return;
    default:
      throw createJsonError();
  }

  function assertJsonChildNode(child) {
    return assertJsonNode(child, node);
  }

  function createJsonError(attribute) {
    const name = !attribute
      ? node.type
      : `${node.type} with ${attribute}=${JSON.stringify(node[attribute])}`;
    return createError(`${name} is not allowed in JSON.`, {
      start: {
        line: node.loc.start.line,
        column: node.loc.start.column + 1,
      },
    });
  }
}

const babel = { parse, astFormat: "estree", hasPragma, ...locFns };
const babelFlow = { ...babel, parse: parseFlow };
const babelTypeScript = { ...babel, parse: parseTypeScript };
const babelExpression = { ...babel, parse: parseExpression };

// Export as a plugin so we can reuse the same bundle for UMD loading
module.exports = {
  parsers: {
    babel,
    "babel-flow": babelFlow,
    "babel-ts": babelTypeScript,
    json: {
      ...babelExpression,
      hasPragma() {
        return true;
      },
    },
    json5: babelExpression,
    "json-stringify": {
      parse: parseJson,
      astFormat: "estree-json",
      ...locFns,
    },
    /** @internal */
    __js_expression: babelExpression,
    /** for vue filter */
    __vue_expression: babelExpression,
    /** for vue event binding to handle semicolon */
    __vue_event_binding: babel,
  },
};
misc
changelog_unreleased/TEMPLATE.md
changelog_unreleased/blog-post-intro.md

changelog_unreleased:
TEMPLATE.md
angular
api
blog-post-intro.md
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
pr-8253.md
pr-8254.md

changelog_unreleased/api:

changelog_unreleased/cli:
pr-8098.md

changelog_unreleased/css:
pr-7009.md

changelog_unreleased/flow:

changelog_unreleased/graphql:
pr-7721.md
pr-8006.md
pr-8007.md

changelog_unreleased/handlebars:

changelog_unreleased/html:
pr-8013.md
pr-8137.md
pr-8173.md

changelog_unreleased/javascript:
pr-6319.md
pr-7787.md
pr-7875.md
pr-7889.md
pr-8069.md
pr-8097.md
pr-8111.md
pr-8160.md
pr-8255.md

changelog_unreleased/json:

changelog_unreleased/less:
pr-8178.md

changelog_unreleased/lwc:

changelog_unreleased/markdown:

changelog_unreleased/mdx:

changelog_unreleased/scss:

changelog_unreleased/typescript:

changelog_unreleased/vue:
pr-8023.md

package.json:3:  "version": "2.1.0-dev",
package.json:24:    "@babel/parser": "7.9.6",
node_modules/@babel/parser/package.json:2:  "name": "@babel/parser",
node_modules/@babel/parser/package.json:3:  "version": "7.9.6",
node_modules/@babel/parser/package.json:17:    "@babel/parser"

~~~

#### 2. bash

~~~
grep -rn "TypeCastExpression\|TSTypeCast" src node_modules/@babel/parser/lib/index.js; cat tests_config/run_spec.js; git log --oneline -8 -- src/language-js/parser-babel.js; grep -rln "toThrowErrorMatchingSnapshot" tests tests_integration --include=*.js | head -30
~~~

**Result 2**

~~~
exit code 0, 0.5s
src/language-js/printer-estree.js:3055:    case "TypeCastExpression": {
src/language-js/printer-estree.js:3070:      // As noted in the TypeCastExpression comments above, we're able to use a normal whitespace regex here
src/language-js/printer-estree.js:5208:    node.type === "TypeCastExpression" ||
src/language-js/needs-parens.js:545:        case "TypeCastExpression":
src/language-js/needs-parens.js:722:          parent.type !== "TypeCastExpression" &&
node_modules/@babel/parser/lib/index.js:2737:      return this.finishNode(typeCastNode, "TypeCastExpression");
node_modules/@babel/parser/lib/index.js:2892:      case "TypeCastExpression":
node_modules/@babel/parser/lib/index.js:2905:    if (node.type === "TypeCastExpression") {
node_modules/@babel/parser/lib/index.js:2916:      if (expr && expr.type === "TypeCastExpression") {
node_modules/@babel/parser/lib/index.js:2928:      if (expr && expr.type === "TypeCastExpression" && (!expr.extra || !expr.extra.parenthesized) && (exprList.length > 1 || !isParenthesizedExpr)) {
node_modules/@babel/parser/lib/index.js:2937:    if (expr.type !== "TypeCastExpression") {
node_modules/@babel/parser/lib/index.js:6651:      return this.finishNode(typeCastNode, "TSTypeCastExpression");
node_modules/@babel/parser/lib/index.js:6897:      case "TSTypeCastExpression":
node_modules/@babel/parser/lib/index.js:6916:      case "TSTypeCastExpression":
node_modules/@babel/parser/lib/index.js:6993:        case "TSTypeCastExpression":
node_modules/@babel/parser/lib/index.js:7022:      if (expr && expr.type === "TSTypeCastExpression") {
"use strict";

const fs = require("fs");
const path = require("path");
const raw = require("jest-snapshot-serializer-raw").wrap;
const { isCI } = require("ci-info");
const checkParsers = require("./utils/check-parsers");

const { TEST_STANDALONE } = process.env;
const AST_COMPARE = isCI || process.env.AST_COMPARE;
const DEEP_COMPARE = isCI || process.env.DEEP_COMPARE;
const TEST_CRLF =
  (isCI && process.platform === "win32") || process.env.TEST_CRLF;

const CURSOR_PLACEHOLDER = "<|>";
const RANGE_START_PLACEHOLDER = "<<<PRETTIER_RANGE_START>>>";
const RANGE_END_PLACEHOLDER = "<<<PRETTIER_RANGE_END>>>";

const prettier = !TEST_STANDALONE
  ? require("prettier/local")
  : require("prettier/standalone");

// TODO: these test files need fix
const unstableTests = new Map(
  [
    "js/class-comment/comments.js",
    ["js/comments/dangling_array.js", (options) => options.semi === false],
    ["js/comments/jsx.js", (options) => options.semi === false],
    "js/comments/binary-expressions-single-comments.js",
    "js/comments/return-statement.js",
    "js/comments/tagged-template-literal.js",
    "js/comments-closure-typecast/iife.js",
    "markdown/footnoteDefinition/multiline.md",
    "markdown/spec/example-234.md",
    "markdown/spec/example-235.md",
    "html/multiparser-js/script-tag-escaping.html",
    [
      "js/multiparser-markdown/codeblock.js",
      (options) => options.proseWrap === "always",
    ],
    ["js/no-semi/comments.js", (options) => options.semi === false],
    "yaml/prettier-ignore/document.yml",
  ].map((fixture) => {
    const [file, isUnstable = () => true] = Array.isArray(fixture)
      ? fixture
      : [fixture];
    return [path.join(__dirname, "../tests/", file), isUnstable];
  })
);

const isTestDirectory = (dirname, name) =>
  dirname.startsWith(path.join(__dirname, "../tests", name));

global.run_spec = (fixtures, parsers, options) => {
  fixtures = typeof fixtures === "string" ? { dirname: fixtures } : fixtures;
  const { dirname } = fixtures;

  // Make sure tests are in correct location
  checkParsers(dirname, parsers);

  // `IS_PARSER_INFERENCE_TESTS` mean to test `inferParser` on `standalone`
  const IS_PARSER_INFERENCE_TESTS = isTestDirectory(
    dirname,
    "misc/parser-inference"
  );

  // `IS_ERROR_TESTS` mean to watch errors like:
  // - syntax parser hasn't supported yet
  // - syntax errors that should throws
  const IS_ERROR_TESTS = isTestDirectory(dirname, "misc/errors");

  if (IS_PARSER_INFERENCE_TESTS) {
    parsers = [];
  } else if (!parsers || !parsers.length) {
    throw new Error(`No parsers were specified for ${dirname}`);
  }

  const snippets = (fixtures.snippets || []).map((test, index) => {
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
        basename === "jsfmt.spec.js"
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

  const stringifiedOptions = stringifyOptions(options);

  for (const { name, filename, code, output } of [...files, ...snippets]) {
    describe(`${name}${
      stringifiedOptions ? ` - ${stringifiedOptions}` : ""
    }`, () => {
      let rangeStart;
      let rangeEnd;
      let cursorOffset;

      const source = (TEST_CRLF ? code.replace(/\n/g, "\r\n") : code)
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

      const baseOptions = {
        printWidth: 80,
        ...options,
        rangeStart,
        rangeEnd,
        cursorOffset,
      };
      const mainOptions = {
        ...baseOptions,
        ...(IS_PARSER_INFERENCE_TESTS
          ? { filepath: filename }
          : { parser: parsers[0] }),
      };

      const hasEndOfLine = "endOfLine" in mainOptions;

      if (IS_ERROR_TESTS) {
        test("error test", () => {
          expect(() => {
            format(input, filename, mainOptions);
          }).toThrowErrorMatchingSnapshot();
        });
        return;
      }

      const formattedWithCursor = format(input, filename, mainOptions);
      const formatted = formattedWithCursor.replace(CURSOR_PLACEHOLDER, "");
      const visualizedOutput = visualizeEndOfLine(formattedWithCursor);

      test("format", () => {
        expect(visualizedOutput).toEqual(
          visualizeEndOfLine(consistentEndOfLine(formattedWithCursor))
        );
        if (typeof output === "string") {
          expect(formatted).toEqual(output);
        } else {
          expect(
            raw(
              createSnapshot(
                hasEndOfLine
                  ? visualizeEndOfLine(
                      code
                        .replace(RANGE_START_PLACEHOLDER, "")
                        .replace(RANGE_END_PLACEHOLDER, "")
                    )
                  : source,
                hasEndOfLine ? visualizedOutput : formattedWithCursor,
                { ...baseOptions, parsers }
              )
            )
          ).toMatchSnapshot();
        }
      });

      const parsersToVerify = parsers.slice(1);
      if (parsers.includes("typescript") && !parsers.includes("babel-ts")) {
        parsersToVerify.push("babel-ts");
      }

      for (const parser of parsersToVerify) {
        const verifyOptions = { ...baseOptions, parser };

        test(`verify (${parser})`, () => {
          if (
            parser === "babel-ts" &&
            options &&
            (options.disableBabelTS === true ||
              (Array.isArray(options.disableBabelTS) &&
                options.disableBabelTS.includes(name)))
          ) {
            expect(() => {
              format(input, filename, verifyOptions);
            }).toThrow(TEST_STANDALONE ? undefined : SyntaxError);
          } else {
            const verifyOutput = format(input, filename, verifyOptions);
            expect(visualizeEndOfLine(verifyOutput)).toEqual(visualizedOutput);
          }
        });
      }

      const isUnstable = unstableTests.get(filename);
      const isUnstableTest = isUnstable && isUnstable(options || {});
      if (
        DEEP_COMPARE &&
        (formatted !== input || isUnstableTest) &&
        typeof rangeStart === "undefined" &&
        typeof rangeEnd === "undefined" &&
        typeof cursorOffset === "undefined" &&
        !TEST_CRLF
      ) {
        test("second format", () => {
          const secondOutput = format(formatted, filename, mainOptions);
          if (isUnstableTest) {
            // To keep eye on failed tests, this assert never supposed to pass,
            // if it fails, just remove the file from `unstableTests`
            expect(secondOutput).not.toEqual(formatted);
          } else {
            expect(secondOutput).toEqual(formatted);
          }
        });
      }

      if (AST_COMPARE && formatted !== input) {
        test("compare AST", () => {
          const { cursorOffset, ...parseOptions } = mainOptions;
          const originalAst = parse(input, parseOptions);
          const formattedAst = parse(formatted, parseOptions);
          expect(originalAst).toEqual(formattedAst);
        });
      }
    });
  }
};

function parse(source, options) {
  return prettier.__debug.parse(source, options, /* massage */ true).ast;
}

function format(source, filename, options) {
  const result = prettier.formatWithCursor(source, {
    filepath: filename,
    ...options,
  });

  return options.cursorOffset >= 0
    ? result.formatted.slice(0, result.cursorOffset) +
        CURSOR_PLACEHOLDER +
        result.formatted.slice(result.cursorOffset)
    : result.formatted;
}

function consistentEndOfLine(text) {
  let firstEndOfLine;
  return text.replace(/\r\n?|\n/g, (endOfLine) => {
    if (!firstEndOfLine) {
      firstEndOfLine = endOfLine;
    }
    return firstEndOfLine;
  });
}

function visualizeEndOfLine(text) {
  return text.replace(/\r\n?|\n/g, (endOfLine) => {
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
          (k) =>
            k === "rangeStart" ||
            k === "rangeEnd" ||
            k === "cursorOffset" ||
            k === "disableBabelTS"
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
  return keys.map((key) => `${key}: ${stringify(options[key])}`).join("\n");
  function stringify(value) {
    return value === Infinity
      ? "Infinity"
      : Array.isArray(value)
      ? `[${value.map((v) => JSON.stringify(v)).join(", ")}]`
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

function stringifyOptions(options) {
  const string = JSON.stringify(options || {}, (key, value) =>
    key === "disableBabelTS"
      ? undefined
      : value === Infinity
      ? "Infinity"
      : value
  );

  return string === "{}" ? "" : string;
}
aa2c003aa Support HTML-like Comments(only in html) (#8173)
09d24debf Test json parse errors (#8103)
17d6e38d3 JavaScript: Fix pipeline bugs (#7979)
ccaaad007 JavaScript: Support Smart and F#-style Pipeline (#6319)
9dad95b35 Bump Prettier dependency to 2.0.0
1ad13d742 Ultimate fix for Closure-style type casts (#7791)
b3f0102a8 Remove `babylon` parser (#7533)
tests_integration/__tests__/format.js
tests_integration/__tests__/load-toml.js

~~~

#### 3. bash

~~~
find tests/misc/errors | sort; for f in $(find tests/misc/errors -name jsfmt.spec.js); do echo "== $f"; cat $f; done; cat tests_config/utils/check-parsers.js; cat src/language-js/postprocess.js; git log --stat -4 -- tests/misc/errors | head -80
~~~

**Result 3**

~~~
exit code 0, 0.6s
tests/misc/errors
tests/misc/errors/graphql
tests/misc/errors/graphql/__snapshots__
tests/misc/errors/graphql/__snapshots__/jsfmt.spec.js.snap
tests/misc/errors/graphql/jsfmt.spec.js
tests/misc/errors/graphql/type-interfaces.graphql
tests/misc/errors/js
tests/misc/errors/js/__snapshots__
tests/misc/errors/js/__snapshots__/jsfmt.spec.js.snap
tests/misc/errors/js/html-like-comments.js
tests/misc/errors/js/jsfmt.spec.js
tests/misc/errors/js/partial-template-strings.js
tests/misc/errors/js/static-import-source-should-not-has-extra-token.js
tests/misc/errors/json
tests/misc/errors/json/__snapshots__
tests/misc/errors/json/__snapshots__/jsfmt.spec.js.snap
tests/misc/errors/json/jsfmt.spec.js
tests/misc/errors/vue
tests/misc/errors/vue/__snapshots__
tests/misc/errors/vue/__snapshots__/jsfmt.spec.js.snap
tests/misc/errors/vue/custom_block.vue
tests/misc/errors/vue/jsfmt.spec.js
== tests/misc/errors/json/jsfmt.spec.js
run_spec(
  {
    dirname: __dirname,
    snippets: [
      "{foo}",
      '{["foo"]:"bar"}',
      '{"foo": ~1}',
      '{"foo": false || "bar"}',
      '{"foo": undefined}',
      '{"foo": () => {}}',
    ],
  },
  ["json-stringify"]
);
== tests/misc/errors/vue/jsfmt.spec.js
run_spec(__dirname, ["vue"]);
run_spec(__dirname, ["vue"], { trailingComma: "none" });
run_spec(__dirname, ["vue"]);
run_spec(__dirname, ["vue"], { semi: false });
run_spec(__dirname, ["vue"], { vueIndentScriptAndStyle: true });
run_spec(__dirname, ["vue"], { embeddedLanguageFormatting: "off" });
== tests/misc/errors/js/jsfmt.spec.js
run_spec(__dirname, ["babel"]);
== tests/misc/errors/graphql/jsfmt.spec.js
run_spec(__dirname, ["graphql"]);
"use strict";

const path = require("path");
const { outdent } = require("outdent");

const TESTS_ROOT = path.join(__dirname, "../../tests");

const getCategory = (dirname) =>
  path.relative(TESTS_ROOT, dirname).split(path.sep).shift();

const categoryParsers = new Map(
  [
    ["angular", ["angular", "__ng_interpolation"]],
    ["css", ["css"]],
    ["flow", ["babel", "flow", "babel-flow"]],
    ["flow-repo", ["babel", "flow", "babel-flow"]],
    ["graphql", ["graphql"]],
    ["handlebars", ["glimmer"]],
    ["html", ["html"]],
    ["js", ["babel", "flow", "babel-flow", "typescript", "babel-ts"]],
    ["json", ["json", "json5", "json-stringify"]],
    ["jsx", ["babel", "flow", "babel-flow", "typescript", "babel-ts"]],
    ["less", ["less"]],
    ["lwc", ["lwc"]],
    ["markdown", ["markdown"]],
    ["mdx", ["mdx"]],
    ["scss", ["scss"]],
    ["stylefmt-repo", ["css", "scss"]],
    ["typescript", ["typescript", "babel-ts"]],
    ["vue", ["vue"]],
    ["yaml", ["yaml"]],
  ].map(([category, parsers]) => [category, new Set(parsers)])
);

const getParserCategories = (parser) => {
  const categories = [];
  for (const [category, parsers] of categoryParsers) {
    if (parsers.has(parser)) {
      categories.push(category);
    }
  }

  return categories;
};

const checkParser = (dirname, parsers) => {
  const category = getCategory(dirname);
  const allowedParsers = categoryParsers.get(category);

  if (!allowedParsers) {
    return;
  }

  for (const parser of parsers) {
    if (!allowedParsers.has(parser)) {
      const suggestCategories = getParserCategories(parser);

      const suggestion =
        suggestCategories.length === 0
          ? ""
          : outdent`
              Suggest move your tests to:
              ${suggestCategories
                .map((category) => `- ${path.join(TESTS_ROOT, category)}`)
                .join("\n")}

              Or config to allow use this parser in "${__filename}".
            `;

      throw new Error(
        `Parser "${parser}" should not used in "${dirname}".${
          suggestion ? `\n\n${suggestion}` : ""
        }`
      );
    }
  }
};

module.exports = checkParser;
"use strict";

const {
  getLast,
  getNextNonSpaceNonCommentCharacter,
} = require("../common/util");
const { composeLoc, locEnd } = require("./loc");
const { isTypeCastComment } = require("./comments");

function postprocess(ast, options) {
  // Keep Babel's non-standard ParenthesizedExpression nodes only if they have Closure-style type cast comments.
  if (options.parser !== "typescript" && options.parser !== "flow") {
    const startOffsetsOfTypeCastedNodes = new Set();

    // Comments might be attached not directly to ParenthesizedExpression but to its ancestor.
    // E.g.: /** @type {Foo} */ (foo).bar();
    // Let's use the fact that those ancestors and ParenthesizedExpression have the same start offset.

    visitNode(ast, (node) => {
      if (
        node.leadingComments &&
        node.leadingComments.some(isTypeCastComment)
      ) {
        startOffsetsOfTypeCastedNodes.add(node.start);
      }
    });

    visitNode(ast, (node) => {
      if (
        node.type === "ParenthesizedExpression" &&
        !startOffsetsOfTypeCastedNodes.has(node.start)
      ) {
        const { expression } = node;
        if (!expression.extra) {
          expression.extra = {};
        }
        expression.extra.parenthesized = true;
        expression.extra.parenStart = node.start;
        return expression;
      }
    });
  }

  visitNode(ast, (node) => {
    switch (node.type) {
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
        return { ...node.typeAnnotation, ...composeLoc(node) };
      }
      case "TSUnionType":
      case "TSIntersectionType":
        if (node.types.length === 1) {
          // override loc, so that comments are attached properly
          return { ...node.types[0], ...composeLoc(node) };
        }
        break;
      case "TSTypeParameter":
        // babel-ts
        if (typeof node.name === "string") {
          node.name = {
            type: "Identifier",
            name: node.name,
            ...composeLoc(node, node.name.length),
          };
        }
        break;
      case "SequenceExpression":
        // Babel (unlike other parsers) includes spaces and comments in the range. Let's unify this.
        if (node.end && node.end > getLast(node.expressions).end) {
          node.end = getLast(node.expressions).end;
        }
        break;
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
    if (Array.isArray(toBeOverriddenNode.range)) {
      toBeOverriddenNode.range = [
        toBeOverriddenNode.range[0],
        toOverrideNode.range[1],
      ];
    } else {
      toBeOverriddenNode.end = toOverrideNode.end;
    }
    toBeOverriddenNode.loc = {
      ...toBeOverriddenNode.loc,
      end: toBeOverriddenNode.loc.end,
    };
  }
}

function visitNode(node, fn, parent, property) {
  if (!node || typeof node !== "object") {
    return;
  }

  if (Array.isArray(node)) {
    for (let i = 0; i < node.length; i++) {
      visitNode(node[i], fn, node, i);
    }
    return;
  }

  if (typeof node.type !== "string") {
    return;
  }

  for (const key of Object.keys(node)) {
    visitNode(node[key], fn, node, key);
  }

  const replacement = fn(node);

  if (replacement) {
    parent[property] = replacement;
  }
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
      ...composeLoc(node.left, node.right.left),
    }),
    right: node.right.right,
    ...composeLoc(node),
  });
}

module.exports = postprocess;
commit aa2c003aa2a1eb069197baea72c56bbbea858314
Author: [author removed]
Date:   Fri May 8 21:37:59 2020 +0800

    Support HTML-like Comments(only in html) (#8173)

 tests/misc/errors/js/__snapshots__/jsfmt.spec.js.snap | 11 +++++++++++
 tests/misc/errors/js/html-like-comments.js            |  5 +++++
 2 files changed, 16 insertions(+)

commit 7ad515111e79a3f304d5480d6586314222052333
Author: [author removed]
Date:   Fri May 8 01:29:34 2020 +0800

     Categorize tests part 4(CSS, flow, misc) (#8251)

 .../graphql/__snapshots__/jsfmt.spec.js.snap       | 12 +++++
 tests/misc/errors/graphql/jsfmt.spec.js            |  1 +
 tests/misc/errors/graphql/type-interfaces.graphql  |  7 +++
 .../errors/js/__snapshots__/jsfmt.spec.js.snap     | 21 +++++++++
 tests/misc/errors/js/jsfmt.spec.js                 |  1 +
 tests/misc/errors/js/partial-template-strings.js   |  9 ++++
 ...tic-import-source-should-not-has-extra-token.js |  4 ++
 .../errors/json/__snapshots__/jsfmt.spec.js.snap   | 37 +++++++++++++++
 tests/misc/errors/json/jsfmt.spec.js               | 14 ++++++
 .../errors/vue/__snapshots__/jsfmt.spec.js.snap    | 55 ++++++++++++++++++++++
 tests/misc/errors/vue/custom_block.vue             |  3 ++
 tests/misc/errors/vue/jsfmt.spec.js                |  6 +++
 12 files changed, 170 insertions(+)

~~~

#### 4. bash

~~~
sed -n 6625,6665p node_modules/@babel/parser/lib/index.js; sed -n 6880,7060p node_modules/@babel/parser/lib/index.js; sed -n 2690,2745p node_modules/@babel/parser/lib/index.js; sed -n 2895,2960p node_modules/@babel/parser/lib/index.js; git diff package.json; cat src/common/parser-create-error.js; cat changelog_unreleased/TEMPLATE.md changelog_unreleased/javascript/pr-8111.md
~~~

**Result 4**

~~~
exit code 0, 0.4s
      return super.parseConditional(expr, noIn, startPos, startLoc, refNeedsArrowPos);
    }

    const result = this.tryParse(() => super.parseConditional(expr, noIn, startPos, startLoc));

    if (!result.node) {
      refNeedsArrowPos.start = result.error.pos || this.state.start;
      return expr;
    }

    if (result.error) this.state = result.failState;
    return result.node;
  }

  parseParenItem(node, startPos, startLoc) {
    node = super.parseParenItem(node, startPos, startLoc);

    if (this.eat(types.question)) {
      node.optional = true;
      this.resetEndLocation(node);
    }

    if (this.match(types.colon)) {
      const typeCastNode = this.startNodeAt(startPos, startLoc);
      typeCastNode.expression = node;
      typeCastNode.typeAnnotation = this.tsParseTypeAnnotation();
      return this.finishNode(typeCastNode, "TSTypeCastExpression");
    }

    return node;
  }

  parseExportDeclaration(node) {
    const startPos = this.state.start;
    const startLoc = this.state.startLoc;
    const isDeclare = this.eatContextual("declare");
    let declaration;

    if (this.match(types.name)) {
      declaration = this.tsTryParseExportDeclaration();
    }
  parseAssignableListItemTypes(param) {
    if (this.eat(types.question)) {
      if (param.type !== "Identifier") {
        this.raise(param.start, TSErrors.PatternIsOptional);
      }

      param.optional = true;
    }

    const type = this.tsTryParseTypeAnnotation();
    if (type) param.typeAnnotation = type;
    this.resetEndLocation(param);
    return param;
  }

  toAssignable(node) {
    switch (node.type) {
      case "TSTypeCastExpression":
        return super.toAssignable(this.typeCastToParameter(node));

      case "TSParameterProperty":
        return super.toAssignable(node);

      case "TSAsExpression":
      case "TSNonNullExpression":
      case "TSTypeAssertion":
        node.expression = this.toAssignable(node.expression);
        return node;

      default:
        return super.toAssignable(node);
    }
  }

  checkLVal(expr, bindingType = BIND_NONE, checkClashes, contextDescription) {
    switch (expr.type) {
      case "TSTypeCastExpression":
        return;

      case "TSParameterProperty":
        this.checkLVal(expr.parameter, bindingType, checkClashes, "parameter property");
        return;

      case "TSAsExpression":
      case "TSNonNullExpression":
      case "TSTypeAssertion":
        this.checkLVal(expr.expression, bindingType, checkClashes, contextDescription);
        return;

      default:
        super.checkLVal(expr, bindingType, checkClashes, contextDescription);
        return;
    }
  }

  parseBindingAtom() {
    switch (this.state.type) {
      case types._this:
        return this.parseIdentifier(true);

      default:
        return super.parseBindingAtom();
    }
  }

  parseMaybeDecoratorArguments(expr) {
    if (this.isRelational("<")) {
      const typeArguments = this.tsParseTypeArguments();

      if (this.match(types.parenL)) {
        const call = super.parseMaybeDecoratorArguments(expr);
        call.typeParameters = typeArguments;
        return call;
      }

      this.unexpected(this.state.start, types.parenL);
    }

    return super.parseMaybeDecoratorArguments(expr);
  }

  isClassMethod() {
    return this.isRelational("<") || super.isClassMethod();
  }

  isClassProperty() {
    return this.match(types.bang) || this.match(types.colon) || super.isClassProperty();
  }

  parseMaybeDefault(...args) {
    const node = super.parseMaybeDefault(...args);

    if (node.type === "AssignmentPattern" && node.typeAnnotation && node.right.start < node.typeAnnotation.start) {
      this.raise(node.typeAnnotation.start, TSErrors.TypeAnnotationAfterAssign);
    }

    return node;
  }

  getTokenFromCode(code) {
    if (this.state.inType && (code === 62 || code === 60)) {
      return this.finishOp(types.relational, 1);
    } else {
      return super.getTokenFromCode(code);
    }
  }

  toAssignableList(exprList) {
    for (let i = 0; i < exprList.length; i++) {
      const expr = exprList[i];
      if (!expr) continue;

      switch (expr.type) {
        case "TSTypeCastExpression":
          exprList[i] = this.typeCastToParameter(expr);
          break;

        case "TSAsExpression":
        case "TSTypeAssertion":
          if (!this.state.maybeInArrowParameters) {
            exprList[i] = this.typeCastToParameter(expr);
          } else {
            this.raise(expr.start, TSErrors.UnexpectedTypeCastInParameter);
          }

          break;
      }
    }

    return super.toAssignableList(...arguments);
  }

  typeCastToParameter(node) {
    node.expression.typeAnnotation = node.typeAnnotation;
    this.resetEndLocation(node.expression, node.typeAnnotation.end, node.typeAnnotation.loc.end);
    return node.expression;
  }

  toReferencedList(exprList, isInParens) {
    for (let i = 0; i < exprList.length; i++) {
      const expr = exprList[i];

      if (expr && expr.type === "TSTypeCastExpression") {
        this.raise(expr.start, TSErrors.UnexpectedTypeAnnotation);
      }
    }

    return exprList;
  }

  shouldParseArrow() {
    return this.match(types.colon) || super.shouldParseArrow();
  }

  shouldParseAsyncArrow() {
    return this.match(types.colon) || super.shouldParseAsyncArrow();
  }

  canHaveLeadingDecorator() {
    return super.canHaveLeadingDecorator() || this.isAbstractClass();
  }

  jsxParseOpeningElementAfterName(node) {
    if (this.isRelational("<")) {
      const typeArguments = this.tsTryParseAndCatch(() => this.tsParseTypeArguments());
      if (typeArguments) node.typeParameters = typeArguments;
    }

    return super.jsxParseOpeningElementAfterName(node);
  }

  getGetterSetterExpectedParamCount(method) {
    const baseCount = super.getGetterSetterExpectedParamCount(method);
    const firstParam = method.params[0];
    const hasContextParam = firstParam && firstParam.type === "Identifier" && firstParam.name === "this";
    return hasContextParam ? baseCount + 1 : baseCount;
  }

});

types.placeholder = new TokenType("%%", {
        stack.push(node.alternate);
      }
    }

    if (disallowInvalid) {
      arrows.forEach(node => this.finishArrowValidation(node));
      return [arrows, []];
    }

    return partition(arrows, node => node.params.every(param => this.isAssignable(param, true)));
  }

  finishArrowValidation(node) {
    var _node$extra;

    this.toAssignableList(node.params, (_node$extra = node.extra) == null ? void 0 : _node$extra.trailingComma);
    this.scope.enter(SCOPE_FUNCTION | SCOPE_ARROW);
    super.checkParams(node, false, true);
    this.scope.exit();
  }

  forwardNoArrowParamsConversionAt(node, parse) {
    let result;

    if (this.state.noArrowParamsConversionAt.indexOf(node.start) !== -1) {
      this.state.noArrowParamsConversionAt.push(this.state.start);
      result = parse();
      this.state.noArrowParamsConversionAt.pop();
    } else {
      result = parse();
    }

    return result;
  }

  parseParenItem(node, startPos, startLoc) {
    node = super.parseParenItem(node, startPos, startLoc);

    if (this.eat(types.question)) {
      node.optional = true;
      this.resetEndLocation(node);
    }

    if (this.match(types.colon)) {
      const typeCastNode = this.startNodeAt(startPos, startLoc);
      typeCastNode.expression = node;
      typeCastNode.typeAnnotation = this.flowParseTypeAnnotation();
      return this.finishNode(typeCastNode, "TypeCastExpression");
    }

    return node;
  }

  assertModuleNodeAllowed(node) {
    if (node.type === "ImportDeclaration" && (node.importKind === "type" || node.importKind === "typeof") || node.type === "ExportNamedDeclaration" && node.exportKind === "type" || node.type === "ExportAllDeclaration" && node.exportKind === "type") {
      return;
      case "MemberExpression":
      case "OptionalMemberExpression":
        return !isBinding;

      default:
        return false;
    }
  }

  toAssignable(node) {
    if (node.type === "TypeCastExpression") {
      return super.toAssignable(this.typeCastToParameter(node));
    } else {
      return super.toAssignable(node);
    }
  }

  toAssignableList(exprList, trailingCommaPos) {
    for (let i = 0; i < exprList.length; i++) {
      const expr = exprList[i];

      if (expr && expr.type === "TypeCastExpression") {
        exprList[i] = this.typeCastToParameter(expr);
      }
    }

    return super.toAssignableList(exprList, trailingCommaPos);
  }

  toReferencedList(exprList, isParenthesizedExpr) {
    for (let i = 0; i < exprList.length; i++) {
      const expr = exprList[i];

      if (expr && expr.type === "TypeCastExpression" && (!expr.extra || !expr.extra.parenthesized) && (exprList.length > 1 || !isParenthesizedExpr)) {
        this.raise(expr.typeAnnotation.start, FlowErrors.TypeCastInPattern);
      }
    }

    return exprList;
  }

  checkLVal(expr, bindingType = BIND_NONE, checkClashes, contextDescription) {
    if (expr.type !== "TypeCastExpression") {
      return super.checkLVal(expr, bindingType, checkClashes, contextDescription);
    }
  }

  parseClassProperty(node) {
    if (this.match(types.colon)) {
      node.typeAnnotation = this.flowParseTypeAnnotation();
    }

    return super.parseClassProperty(node);
  }

  parseClassPrivateProperty(node) {
    if (this.match(types.colon)) {
      node.typeAnnotation = this.flowParseTypeAnnotation();
    }

    return super.parseClassPrivateProperty(node);
  }

  isClassMethod() {
    return this.isRelational("<") || super.isClassMethod();
  }
diff --git a/package.json b/package.json
index cba9e362a..84c33ca48 100644
--- a/package.json
+++ b/package.json
@@ -140,6 +140,7 @@
     "lint:spellcheck": "cspell \"**/*\" \".github/**/*\"",
     "lint:deps": "node ./scripts/check-deps.js",
     "build": "node --max-old-space-size=3072 ./scripts/build/build.js",
-    "build-docs": "node ./scripts/build-docs.js"
+    "build-docs": "node ./scripts/build-docs.js",
+    "lint": "echo noop"
   }
 }
"use strict";

function createError(message, loc) {
  // Construct an error similar to the ones thrown by Babel.
  const error = new SyntaxError(
    message + " (" + loc.start.line + ":" + loc.start.column + ")"
  );
  error.loc = loc;
  return error;
}

module.exports = createError;
<!--

1. Choose a folder based on which language your PR is for.

   - For JavaScript, choose `javascript/` etc.
   - For TypeScript specific syntax, choose `typescript/`.
   - If your PR applies to multiple languages, such as TypeScript/Flow, choose one folder and mention which languages it applies to.

2. In your chosen folder, create a file with your PR number: `pr-XXXX.md`. For example: `typescript/pr-6728.md`.

3. Copy the content below and paste it in your new file.

4. Fill in a title, the PR number and your user name.

5. Optionally write a description. Many times it’s enough with just sample code.

6. Change ```jsx to your language. For example, ```yaml.

7. Change the `// Input` and `// Prettier` comments to the comment syntax of your language. For example, `# Input`.

8. Choose some nice input example code. Paste it along with the output before and after your PR.

-->

#### Title ([#XXXX](https://github.com/prettier/prettier/pull/XXXX) by [@user](https://github.com/user))

Optional description if it makes sense.

<!-- prettier-ignore -->
```jsx
// Input
(foo ?? baz) || baz;

// Prettier stable
foo ?? baz || baz;

// Prettier master
(foo ?? baz) || baz;
```
#### Fix object trailing commas that last property is ignored ([#8111](https://github.com/prettier/prettier/pull/8111) by [@fisker](https://github.com/fisker))

<!-- prettier-ignore -->
```js
// Input
const foo = {
  // prettier-ignore
  bar: "baz"
}

// Prettier stable
const foo = {
  // prettier-ignore
  bar: "baz"
};

// Prettier master
const foo = {
  // prettier-ignore
  bar: "baz",
};
```

~~~

#### 5. bash

~~~
cat > /tmp/t.js <<'E'
const p=require("/testbed/src/index.js");
const cs=["(a:b)","(a:b);","(a:b, c)","(a, b:c)","((a:b))","((a:b)) => 1","(a:b) => 1","(a:b): c => 1","(a?:b)","(a?)","(a?, b)","(a?:b) => 1","[a:b]","[(a:b)]","f(a:b)","f((a:b))","f(a?)","f(a?:b)","new F(a:b)","`${(a:b)}`","x = (a:b)","(a:b) = c","((a:b)) = c","(a.b:c)","async(a:b)","async (a:b) => 1","async(a?)","({x:(a:b)})","(a:b).c","[a:b] = c","[(a:b)] = c","for ((a:b) of c);","(a:b)++","<div>{(a:b)}</div>","<T>(a:b)","x ? (a:b) : c","x ? (a) : b => c","x ? (a:b) => c : d","a?.(b:c)","(...a:b)","([a:b])","(a:b) as c","(a: b\n)","// @flow\n(a:b)","(/* c */ a:b)", "(a as any) = 1","f<T>(a:b)","(a,b,)","()","(x: any): y","[...(a:b)]", "(yield:b)","import((a:b))"];
for(const c of cs)for(const parser of ["babel-ts","typescript","babel","flow"]){let r;try{r="OK  "+JSON.stringify(p.format(c,{parser}))}catch(e){r=e.name+": "+e.message.split("\n")[0]}console.log(JSON.stringify(c).padEnd(24),parser.padEnd(11),r)}
E
node /tmp/t.js
~~~

**Result 5**

~~~
exit code 0, 2.8s
"(a:b)"                  babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a:b)"                  typescript  SyntaxError: '=>' expected. (1:6)
"(a:b)"                  babel       OK  "(a: b);\n"
"(a:b)"                  flow        OK  "(a: b);\n"
"(a:b);"                 babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a:b);"                 typescript  SyntaxError: '=>' expected. (1:6)
"(a:b);"                 babel       OK  "(a: b);\n"
"(a:b);"                 flow        OK  "(a: b);\n"
"(a:b, c)"               babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a:b, c)"               typescript  SyntaxError: '=>' expected. (1:9)
"(a:b, c)"               babel       OK  "(a: b), c;\n"
"(a:b, c)"               flow        SyntaxError: Unexpected token `,`, expected the token `)` (1:5)
"(a, b:c)"               babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a, b:c)"               typescript  SyntaxError: ')' expected. (1:6)
"(a, b:c)"               babel       OK  "a, (b: c);\n"
"(a, b:c)"               flow        SyntaxError: Unexpected token `:`, expected the token `)` (1:6)
"((a:b))"                babel-ts    Error: unknown type: "TSTypeCastExpression"
"((a:b))"                typescript  SyntaxError: '=>' expected. (1:7)
"((a:b))"                babel       OK  "(a: b);\n"
"((a:b))"                flow        OK  "(a: b);\n"
"((a:b)) => 1"           babel-ts    Error: unknown type: "TSTypeCastExpression"
"((a:b)) => 1"           typescript  SyntaxError: '=>' expected. (1:7)
"((a:b)) => 1"           babel       OK  "((a: b: b)) => 1;\n"
"((a:b)) => 1"           flow        SyntaxError: Unexpected token `=>`, expected the end of an expression statement (`;`) (1:9)
"(a:b) => 1"             babel-ts    OK  "(a: b) => 1;\n"
"(a:b) => 1"             typescript  OK  "(a: b) => 1;\n"
"(a:b) => 1"             babel       OK  "(a: b) => 1;\n"
"(a:b) => 1"             flow        OK  "(a: b) => 1;\n"
"(a:b): c => 1"          babel-ts    OK  "(a: b): c => 1;\n"
"(a:b): c => 1"          typescript  OK  "(a: b): c => 1;\n"
"(a:b): c => 1"          babel       OK  "(a: b): c => 1;\n"
"(a:b): c => 1"          flow        OK  "(a: b): c => 1;\n"
"(a?:b)"                 babel-ts    SyntaxError: Unexpected token (1:4)
"(a?:b)"                 typescript  SyntaxError: '=>' expected. (1:7)
"(a?:b)"                 babel       SyntaxError: Unexpected token (1:4)
"(a?:b)"                 flow        SyntaxError: Unexpected token `:` (1:4)
"(a?)"                   babel-ts    SyntaxError: Unexpected token (1:4)
"(a?)"                   typescript  SyntaxError: '=>' expected. (1:5)
"(a?)"                   babel       SyntaxError: Unexpected token (1:4)
"(a?)"                   flow        SyntaxError: Unexpected token `)` (1:4)
"(a?, b)"                babel-ts    SyntaxError: Unexpected token (1:4)
"(a?, b)"                typescript  SyntaxError: '=>' expected. (1:8)
"(a?, b)"                babel       SyntaxError: Unexpected token (1:4)
"(a?, b)"                flow        SyntaxError: Unexpected token `,` (1:4)
"(a?:b) => 1"            babel-ts    OK  "(a?: b) => 1;\n"
"(a?:b) => 1"            typescript  OK  "(a?: b) => 1;\n"
"(a?:b) => 1"            babel       OK  "(a?: b) => 1;\n"
"(a?:b) => 1"            flow        OK  "(a?: b) => 1;\n"
"[a:b]"                  babel-ts    Error: unknown type: "TSTypeCastExpression"
"[a:b]"                  typescript  SyntaxError: ',' expected. (1:3)
"[a:b]"                  babel       OK  "[(a: b)];\n"
"[a:b]"                  flow        SyntaxError: Unexpected token `:`, expected the token `,` (1:3)
"[(a:b)]"                babel-ts    Error: unknown type: "TSTypeCastExpression"
"[(a:b)]"                typescript  SyntaxError: '=>' expected. (1:7)
"[(a:b)]"                babel       OK  "[(a: b)];\n"
"[(a:b)]"                flow        OK  "[(a: b)];\n"
"f(a:b)"                 babel-ts    Error: unknown type: "TSTypeCastExpression"
"f(a:b)"                 typescript  SyntaxError: ',' expected. (1:4)
"f(a:b)"                 babel       OK  "f((a: b));\n"
"f(a:b)"                 flow        SyntaxError: Unexpected token `:`, expected the token `,` (1:4)
"f((a:b))"               babel-ts    Error: unknown type: "TSTypeCastExpression"
"f((a:b))"               typescript  SyntaxError: '=>' expected. (1:8)
"f((a:b))"               babel       OK  "f((a: b));\n"
"f((a:b))"               flow        OK  "f((a: b));\n"
"f(a?)"                  babel-ts    SyntaxError: Unexpected token (1:5)
"f(a?)"                  typescript  SyntaxError: Expression expected. (1:5)
"f(a?)"                  babel       SyntaxError: Unexpected token (1:5)
"f(a?)"                  flow        SyntaxError: Unexpected token `)` (1:5)
"f(a?:b)"                babel-ts    SyntaxError: Unexpected token (1:5)
"f(a?:b)"                typescript  SyntaxError: Expression expected. (1:5)
"f(a?:b)"                babel       SyntaxError: Unexpected token (1:5)
"f(a?:b)"                flow        SyntaxError: Unexpected token `:` (1:5)
"new F(a:b)"             babel-ts    Error: unknown type: "TSTypeCastExpression"
"new F(a:b)"             typescript  SyntaxError: ',' expected. (1:8)
"new F(a:b)"             babel       OK  "new F((a: b));\n"
"new F(a:b)"             flow        SyntaxError: Unexpected token `:`, expected the token `,` (1:8)
"`${(a:b)}`"             babel-ts    Error: unknown type: "TSTypeCastExpression"
"`${(a:b)}`"             typescript  SyntaxError: '=>' expected. (1:9)
"`${(a:b)}`"             babel       OK  "`${(a: b)}`;\n"
"`${(a:b)}`"             flow        OK  "`${(a: b)}`;\n"
"x = (a:b)"              babel-ts    Error: unknown type: "TSTypeCastExpression"
"x = (a:b)"              typescript  SyntaxError: '=>' expected. (1:10)
"x = (a:b)"              babel       OK  "x = (a: b);\n"
"x = (a:b)"              flow        OK  "x = (a: b);\n"
"(a:b) = c"              babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a:b) = c"              typescript  SyntaxError: '=>' expected. (1:7)
"(a:b) = c"              babel       OK  "(a: b: b) = c;\n"
"(a:b) = c"              flow        SyntaxError: Invalid left-hand side in assignment (1:2)
"((a:b)) = c"            babel-ts    Error: unknown type: "TSTypeCastExpression"
"((a:b)) = c"            typescript  SyntaxError: '=>' expected. (1:7)
"((a:b)) = c"            babel       OK  "(a: b: b) = c;\n"
"((a:b)) = c"            flow        SyntaxError: Invalid left-hand side in assignment (1:3)
"(a.b:c)"                babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a.b:c)"                typescript  SyntaxError: ')' expected. (1:5)
"(a.b:c)"                babel       OK  "(a.b: c);\n"
"(a.b:c)"                flow        OK  "(a.b: c);\n"
"async(a:b)"             babel-ts    Error: unknown type: "TSTypeCastExpression"
"async(a:b)"             typescript  SyntaxError: '=>' expected. (1:11)
"async(a:b)"             babel       OK  "async((a: b));\n"
"async(a:b)"             flow        SyntaxError: Unexpected token `:`, expected the token `,` (1:8)
"async (a:b) => 1"       babel-ts    OK  "async (a: b) => 1;\n"
"async (a:b) => 1"       typescript  OK  "async (a: b) => 1;\n"
"async (a:b) => 1"       babel       OK  "async (a: b) => 1;\n"
"async (a:b) => 1"       flow        OK  "async (a: b) => 1;\n"
"async(a?)"              babel-ts    OK  "async(a?);\n"
"async(a?)"              typescript  SyntaxError: '=>' expected. (1:10)
"async(a?)"              babel       OK  "async(a?);\n"
"async(a?)"              flow        SyntaxError: Unexpected token `)` (1:9)
"({x:(a:b)})"            babel-ts    Error: unknown type: "TSTypeCastExpression"
"({x:(a:b)})"            typescript  SyntaxError: '=>' expected. (1:10)
"({x:(a:b)})"            babel       OK  "({ x: (a: b) });\n"
"({x:(a:b)})"            flow        OK  "({ x: (a: b) });\n"
"(a:b).c"                babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a:b).c"                typescript  SyntaxError: '=>' expected. (1:6)
"(a:b).c"                babel       OK  "(a: b).c;\n"
"(a:b).c"                flow        OK  "(a: b).c;\n"
"[a:b] = c"              babel-ts    OK  "[a: b] = c;\n"
"[a:b] = c"              typescript  SyntaxError: ',' expected. (1:3)
"[a:b] = c"              babel       OK  "[a: b] = c;\n"
"[a:b] = c"              flow        SyntaxError: Unexpected token `:`, expected the token `,` (1:3)
"[(a:b)] = c"            babel-ts    Error: unknown type: "TSTypeCastExpression"
"[(a:b)] = c"            typescript  SyntaxError: '=>' expected. (1:7)
"[(a:b)] = c"            babel       OK  "[(a: b: b)] = c;\n"
"[(a:b)] = c"            flow        SyntaxError: Invalid left-hand side in assignment (1:3)
"for ((a:b) of c);"      babel-ts    Error: unknown type: "TSTypeCastExpression"
"for ((a:b) of c);"      typescript  SyntaxError: '=>' expected. (1:12)
"for ((a:b) of c);"      babel       OK  "for ((a: b: b) of c);\n"
"for ((a:b) of c);"      flow        SyntaxError: Invalid left-hand side in for-of (1:7)
"(a:b)++"                babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a:b)++"                typescript  SyntaxError: '=>' expected. (1:6)
"(a:b)++"                babel       OK  "(a: b)++;\n"
"(a:b)++"                flow        SyntaxError: Invalid left-hand side in assignment (1:2)
"<div>{(a:b)}</div>"     babel-ts    Error: unknown type: "TSTypeCastExpression"
"<div>{(a:b)}</div>"     typescript  SyntaxError: '=>' expected. (1:12)
"<div>{(a:b)}</div>"     babel       OK  "<div>{(a: b)}</div>;\n"
"<div>{(a:b)}</div>"     flow        OK  "<div>{(a: b)}</div>;\n"
"<T>(a:b)"               babel-ts    Error: unknown type: "TSTypeCastExpression"
"<T>(a:b)"               typescript  SyntaxError: ')' expected. (1:6)
"<T>(a:b)"               babel       SyntaxError: Unterminated JSX contents (1:4)
"<T>(a:b)"               flow        SyntaxError: Unexpected token ILLEGAL (1:9)
"x ? (a:b) : c"          babel-ts    Error: unknown type: "TSTypeCastExpression"
"x ? (a:b) : c"          typescript  SyntaxError: '=>' expected. (1:14)
"x ? (a:b) : c"          babel       OK  "x ? (a: b) : c;\n"
"x ? (a:b) : c"          flow        OK  "x ? (a: b) : c;\n"
"x ? (a) : b => c"       babel-ts    SyntaxError: Unexpected token, expected ":" (1:17)
"x ? (a) : b => c"       typescript  SyntaxError: ':' expected. (1:17)
"x ? (a) : b => c"       babel       OK  "x ? a : (b) => c;\n"
"x ? (a) : b => c"       flow        SyntaxError: Unexpected end of input, expected the token `:` (1:17)
"x ? (a:b) => c : d"     babel-ts    OK  "x ? (a: b) => c : d;\n"
"x ? (a:b) => c : d"     typescript  OK  "x ? (a: b) => c : d;\n"
"x ? (a:b) => c : d"     babel       OK  "x ? (a: b) => c : d;\n"
"x ? (a:b) => c : d"     flow        OK  "x ? (a: b) => c : d;\n"
"a?.(b:c)"               babel-ts    Error: unknown type: "TSTypeCastExpression"
"a?.(b:c)"               typescript  SyntaxError: ',' expected. (1:6)
"a?.(b:c)"               babel       OK  "a?.((b: c));\n"
"a?.(b:c)"               flow        SyntaxError: Unexpected token `:`, expected the token `,` (1:6)
"(...a:b)"               babel-ts    SyntaxError: Unexpected token (1:2)
"(...a:b)"               typescript  SyntaxError: '=>' expected. (1:9)
"(...a:b)"               babel       SyntaxError: Unexpected token (1:2)
"(...a:b)"               flow        SyntaxError: Unexpected end of input, expected the token `=>` (1:9)
"([a:b])"                babel-ts    Error: unknown type: "TSTypeCastExpression"
"([a:b])"                typescript  SyntaxError: ',' expected. (1:4)
"([a:b])"                babel       OK  "[(a: b)];\n"
"([a:b])"                flow        SyntaxError: Unexpected token `:`, expected the token `,` (1:4)
"(a:b) as c"             babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a:b) as c"             typescript  SyntaxError: '=>' expected. (1:7)
"(a:b) as c"             babel       SyntaxError: Unexpected token, expected ";" (1:7)
"(a:b) as c"             flow        SyntaxError: Unexpected identifier, expected the end of an expression statement (`;`) (1:7)
"(a: b\n)"               babel-ts    Error: unknown type: "TSTypeCastExpression"
"(a: b\n)"               typescript  SyntaxError: '=>' expected. (2:2)
"(a: b\n)"               babel       OK  "(a: b);\n"
"(a: b\n)"               flow        OK  "(a: b);\n"
"// @flow\n(a:b)"        babel-ts    Error: unknown type: "TSTypeCastExpression"
"// @flow\n(a:b)"        typescript  SyntaxError: '=>' expected. (2:6)
"// @flow\n(a:b)"        babel       OK  "// @flow\n(a: b);\n"
"// @flow\n(a:b)"        flow        OK  "// @flow\n(a: b);\n"
"(/* c */ a:b)"          babel-ts    Error: unknown type: "TSTypeCastExpression"
"(/* c */ a:b)"          typescript  SyntaxError: '=>' expected. (1:14)
"(/* c */ a:b)"          babel       OK  "/* c */ (a: b);\n"
"(/* c */ a:b)"          flow        OK  "/* c */ (a: b);\n"
"(a as any) = 1"         babel-ts    OK  "(a as any) = 1;\n"
"(a as any) = 1"         typescript  OK  "(a as any) = 1;\n"
"(a as any) = 1"         babel       SyntaxError: Unexpected token, expected "," (1:4)
"(a as any) = 1"         flow        SyntaxError: Unexpected identifier, expected the token `)` (1:4)
"f<T>(a:b)"              babel-ts    Error: unknown type: "TSTypeCastExpression"
"f<T>(a:b)"              typescript  SyntaxError: ',' expected. (1:7)
"f<T>(a:b)"              babel       OK  "f < T > (a: b);\n"
"f<T>(a:b)"              flow        OK  "f < T > (a: b);\n"
"(a,b,)"                 babel-ts    SyntaxError: Unexpected token (1:6)
"(a,b,)"                 typescript  SyntaxError: Expression expected. (1:6)
"(a,b,)"                 babel       SyntaxError: Unexpected token (1:6)
"(a,b,)"                 flow        SyntaxError: Unexpected token `)` (1:6)
"()"                     babel-ts    SyntaxError: Unexpected token (1:2)
"()"                     typescript  SyntaxError: Expression expected. (1:2)
"()"                     babel       SyntaxError: Unexpected token (1:2)
"()"                     flow        SyntaxError: Unexpected end of input, expected the token `=>` (1:3)
"(x: any): y"            babel-ts    SyntaxError: Unexpected token, expected ";" (1:9)
"(x: any): y"            typescript  SyntaxError: '=>' expected. (1:12)
"(x: any): y"            babel       SyntaxError: Unexpected token, expected ";" (1:9)
"(x: any): y"            flow        SyntaxError: Unexpected token `:`, expected the end of an expression statement (`;`) (1:9)
"[...(a:b)]"             babel-ts    Error: unknown type: "TSTypeCastExpression"
"[...(a:b)]"             typescript  SyntaxError: '=>' expected. (1:10)
"[...(a:b)]"             babel       OK  "[...(a: b)];\n"
"[...(a:b)]"             flow        OK  "[...(a: b)];\n"
"(yield:b)"              babel-ts    Error: unknown type: "TSTypeCastExpression"
"(yield:b)"              typescript  SyntaxError: '=>' expected. (1:10)
"(yield:b)"              babel       OK  "(yield: b);\n"
"(yield:b)"              flow        OK  "(yield: b);\n"
"import((a:b))"          babel-ts    Error: unknown type: "TSTypeCastExpression"
"import((a:b))"          typescript  SyntaxError: '=>' expected. (1:13)
"import((a:b))"          babel       OK  "import((a: b));\n"
"import((a:b))"          flow        OK  "import((a: b));\n"
(node:205) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)

~~~

**Solver note**

~~~
The Babel parser leaves a TSTypeCastExpression node for `(a: b)` without `=>`, which the printer can't handle, and the typescript parser rejects these positions too. I'm writing the tests first.


~~~

#### 6. bash

~~~
cat tests/misc/errors/js/__snapshots__/jsfmt.spec.js.snap tests/misc/errors/json/__snapshots__/jsfmt.spec.js.snap; ls tests/typescript | grep -i -E "arrow|cast|annot|param"; ls tests/typescript/arrow; cat tests/typescript/arrow/jsfmt.spec.js; grep -rn "snippets" tests --include=jsfmt.spec.js -l; grep -n "UnexpectedTypeAnnotation" node_modules/@babel/parser/lib/index.js; grep -n '"test\|"jest' package.json; ls changelog_unreleased/typescript -a
~~~

**Result 6**

~~~
exit code 0, 0.4s
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`html-like-comments.js error test 1`] = `
"Unexpected token (3:1)
  1 | // Only support HTML-like comment in HTML
  2 | alert(
> 3 | <!-- comment
    | ^
  4 | 'hello world'
  5 | )
  6 | "
`;

exports[`partial-template-strings.js error test 1`] = `
"Unexpected token (6:42)
  4 |
  5 | const Diagnostics = {
> 6 |   unexpected_token: \`Unexpected token: \${?}\`,
    |                                          ^
  7 |   name_not_found: \`'\${?}' not found.\`
  8 | };
  9 | Diagnostics.name_not_found(\\"foo\\"); // \\"'foo' not found.\\""
`;

exports[`static-import-source-should-not-has-extra-token.js error test 1`] = `
"Unexpected token (4:16)
  2 | // be parenthesized, that accidentally break #8016
  3 |
> 4 | import {} from (('a'));
    |                ^
  5 | "
`;
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`snippet: #0 error test 1`] = `
"ObjectProperty with shorthand=true is not allowed in JSON. (1:2)
> 1 | {foo}
    |  ^"
`;

exports[`snippet: #1 error test 1`] = `
"ObjectProperty with computed=true is not allowed in JSON. (1:2)
> 1 | {[\\"foo\\"]:\\"bar\\"}
    |  ^"
`;

exports[`snippet: #2 error test 1`] = `
"UnaryExpression with operator=\\"~\\" is not allowed in JSON. (1:9)
> 1 | {\\"foo\\": ~1}
    |         ^"
`;

exports[`snippet: #3 error test 1`] = `
"LogicalExpression is not allowed in JSON. (1:9)
> 1 | {\\"foo\\": false || \\"bar\\"}
    |         ^"
`;

exports[`snippet: #4 error test 1`] = `
"Identifier is not allowed in JSON. (1:9)
> 1 | {\\"foo\\": undefined}
    |         ^"
`;

exports[`snippet: #5 error test 1`] = `
"ArrowFunctionExpression is not allowed in JSON. (1:9)
> 1 | {\\"foo\\": () => {}}
    |         ^"
`;
arrow
cast
typeparams
__snapshots__
arrow_regression.js
comments.js
jsfmt.spec.js
run_spec(__dirname, ["typescript"]);
run_spec(__dirname, ["typescript"], { semi: false });
tests/jsx/whitespace/jsfmt.spec.js
tests/html/whitespace/jsfmt.spec.js
tests/misc/empty/jsfmt.spec.js
tests/misc/errors/json/jsfmt.spec.js
tests/js/comments/jsfmt.spec.js
tests/js/empty/jsfmt.spec.js
4975:  UnexpectedTypeAnnotation: "Did not expect a type annotation here.",
7023:        this.raise(expr.start, TSErrors.UnexpectedTypeAnnotation);
53:    "jest-docblock": "26.0.0",
105:    "jest": "26.0.1",
106:    "jest-snapshot-serializer-ansi": "1.0.0",
107:    "jest-snapshot-serializer-raw": "1.1.0",
108:    "jest-watch-typeahead": "0.6.0",
127:    "test": "jest",
128:    "test:dev-package": "cross-env INSTALL_PACKAGE=1 jest",
129:    "test:dist": "cross-env NODE_ENV=production jest",
130:    "test:dist-standalone": "cross-env NODE_ENV=production TEST_STANDALONE=1 jest tests/",
131:    "test:integration": "jest tests_integration",
.
..
.gitkeep

~~~

#### 7. create

~~~
{
 "path": "tests/misc/errors/babel-ts/jsfmt.spec.js",
 "content": "// Type annotations are only allowed on parameters, not on other expressions\nrun_spec(\n  {\n    dirname: __dirname,\n    snippets: [\n      \"(a:b)\",\n      \"(a, b:c)\",\n      \"((a:b)) => 1\",\n      \"[a:b]\",\n      \"f(a:b)\",\n      \"new F(a:b)\",\n      \"a?.(b:c)\",\n      \"x = (a:b)\",\n      \"(a:b) = c\",\n      \"(a:b).c\",\n      \"<div>{(a:b)}</div>\",\n      \"<T>(a:b)\",\n    ],\n  },\n  [\"babel-ts\"]\n);\n"
}
~~~

**Result 7**

~~~
Created tests/misc/errors/babel-ts/jsfmt.spec.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "tests/misc/errors/babel-ts/__snapshots__/jsfmt.spec.js.snap",
 "content": "// Jest Snapshot v1, https://goo.gl/fbAQLP\n\nexports[`snippet: #0 error test 1`] = `\n\"Did not expect a type annotation here. (1:2)\n> 1 | (a:b)\n    |  ^\"\n`;\n\nexports[`snippet: #1 error test 1`] = `\n\"Did not expect a type annotation here. (1:5)\n> 1 | (a, b:c)\n    |     ^\"\n`;\n\nexports[`snippet: #2 error test 1`] = `\n\"Did not expect a type annotation here. (1:3)\n> 1 | ((a:b)) => 1\n    |   ^\"\n`;\n\nexports[`snippet: #3 error test 1`] = `\n\"Did not expect a type annotation here. (1:2)\n> 1 | [a:b]\n    |  ^\"\n`;\n\nexports[`snippet: #4 error test 1`] = `\n\"Did not expect a type annotation here. (1:3)\n> 1 | f(a:b)\n    |   ^\"\n`;\n\nexports[`snippet: #5 error test 1`] = `\n\"Did not expect a type annotation here. (1:7)\n> 1 | new F(a:b)\n    |       ^\"\n`;\n\nexports[`snippet: #6 error test 1`] = `\n\"Did not expect a type annotation here. (1:5)\n> 1 | a?.(b:c)\n    |     ^\"\n`;\n\nexports[`snippet: #7 error test 1`] = `\n\"Did not expect a type annotation here. (1:6)\n> 1 | x = (a:b)\n    |      ^\"\n`;\n\nexports[`snippet: #8 error test 1`] = `\n\"Did not expect a type annotation here. (1:2)\n> 1 | (a:b) = c\n    |  ^\"\n`;\n\nexports[`snippet: #9 error test 1`] = `\n\"Did not expect a type annotation here. (1:2)\n> 1 | (a:b).c\n    |  ^\"\n`;\n\nexports[`snippet: #10 error test 1`] = `\n\"Did not expect a type annotation here. (1:8)\n> 1 | <div>{(a:b)}</div>\n    |        ^\"\n`;\n\nexports[`snippet: #11 error test 1`] = `\n\"Did not expect a type annotation here. (1:5)\n> 1 | <T>(a:b)\n    |     ^\"\n`;\n"
}
~~~

**Result 8**

~~~
Created tests/misc/errors/babel-ts/__snapshots__/jsfmt.spec.js.snap. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "tests/typescript/arrow-params/jsfmt.spec.js",
 "content": "run_spec(\n  {\n    dirname: __dirname,\n    snippets: [\n      { code: \"(a:b) => 1\", output: \"(a: b) => 1;\\n\" },\n      { code: \"(a?:b) => 1\", output: \"(a?: b) => 1;\\n\" },\n      { code: \"(a:b, c:d): e => 1\", output: \"(a: b, c: d): e => 1;\\n\" },\n      { code: \"async (a:b) => 1\", output: \"async (a: b) => 1;\\n\" },\n      { code: \"x ? (a:b) => c : d\", output: \"x ? (a: b) => c : d;\\n\" },\n      { code: \"(a as any) = 1\", output: \"(a as any) = 1;\\n\" },\n    ],\n  },\n  [\"typescript\", \"babel-ts\"]\n);\n"
}
~~~

#### 10. bash

~~~
npx jest --ci tests/misc/errors tests/typescript/arrow-params 2>&1 | grep -E "✓|✕|^Tests|Received message|PASS|FAIL|\+ " | head -60
~~~

**Result 9**

~~~
Created tests/typescript/arrow-params/jsfmt.spec.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 10**

~~~
exit code 0, 10.0s
PASS tests/misc/errors/json/jsfmt.spec.js
PASS tests/misc/errors/vue/jsfmt.spec.js
PASS tests/misc/errors/graphql/jsfmt.spec.js
PASS tests/misc/errors/js/jsfmt.spec.js
FAIL tests/misc/errors/babel-ts/jsfmt.spec.js
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
    + Received  + 1
    + unknown type: "TSTypeCastExpression"
PASS tests/typescript/arrow-params/jsfmt.spec.js
Tests:       12 failed, 28 passed, 40 total

~~~

**Assistant**

~~~
Every rejection case fails for the issue's reason, and the valid parameter cases already pass. The fix goes in `postprocess`, where every AST is already walked.
~~~

#### 11. edit

~~~
{
 "path": "src/language-js/postprocess.js",
 "old": "} = require(\"../common/util\");\n",
 "new": "} = require(\"../common/util\");\nconst createError = require(\"../common/parser-create-error\");\n"
}
~~~

**Result 11**

~~~
Edited src/language-js/postprocess.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/language-js/postprocess.js",
 "old": "      case \"SequenceExpression\":\n        // Babel (unlike",
 "new": "      // babel-ts\n      case \"TSTypeCastExpression\":\n        // Babel uses this node for `a: b` while it doesn't know yet whether it's a parameter.\n        // If the node is still in the final AST, the type annotation is misplaced, e.g. `(a: b)`.\n        throw createError(\"Did not expect a type annotation here.\", {\n          start: {\n            line: node.loc.start.line,\n            column: node.loc.start.column + 1,\n          },\n        });\n      case \"SequenceExpression\":\n        // Babel (unlike"
}
~~~

**Result 12**

~~~
Edited src/language-js/postprocess.js (1 replacement(s)).
~~~

#### 13. create

~~~
{
 "path": "changelog_unreleased/typescript/pr-XXXX.md",
 "content": "#### Throw a regular parse error on misplaced type annotations with `babel-ts` ([#XXXX](https://github.com/prettier/prettier/pull/XXXX) by [@user](https://github.com/user))\n\n<!-- prettier-ignore -->\n```ts\n// Input\n(a:b)\n\n// Prettier stable\nError: unknown type: \"TSTypeCastExpression\"\n\n// Prettier master\nSyntaxError: Did not expect a type annotation here. (1:2)\n> 1 | (a:b)\n    |  ^\n```\n"
}
~~~

**Result 13**

~~~
Created changelog_unreleased/typescript/pr-XXXX.md.
~~~

#### 14. bash

~~~
{
 "command": "node /tmp/t.js 2>&1 | grep babel-ts; npx eslint src/language-js/postprocess.js tests/misc/errors/babel-ts tests/typescript/arrow-params; node bin/prettier.js --check src/language-js/postprocess.js changelog_unreleased/typescript/*.md; grep -rn \"changelog_unreleased\" scripts | head; AST_COMPARE=1 npx jest --ci 2>&1 | grep -E \"✕|●|^Tests|^Test Suites|^Snap|FAIL\" | sort | uniq | head -40; git status --short",
 "timeout_s": 1500
}
~~~

**Result 14**

~~~
exit code 0, 393.3s
"(a:b)"                  babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"(a:b);"                 babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"(a:b, c)"               babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"(a, b:c)"               babel-ts    SyntaxError: Did not expect a type annotation here. (1:5)
"((a:b))"                babel-ts    SyntaxError: Did not expect a type annotation here. (1:3)
"((a:b)) => 1"           babel-ts    SyntaxError: Did not expect a type annotation here. (1:3)
"(a:b) => 1"             babel-ts    OK  "(a: b) => 1;\n"
"(a:b): c => 1"          babel-ts    OK  "(a: b): c => 1;\n"
"(a?:b)"                 babel-ts    SyntaxError: Unexpected token (1:4)
"(a?)"                   babel-ts    SyntaxError: Unexpected token (1:4)
"(a?, b)"                babel-ts    SyntaxError: Unexpected token (1:4)
"(a?:b) => 1"            babel-ts    OK  "(a?: b) => 1;\n"
"[a:b]"                  babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"[(a:b)]"                babel-ts    SyntaxError: Did not expect a type annotation here. (1:3)
"f(a:b)"                 babel-ts    SyntaxError: Did not expect a type annotation here. (1:3)
"f((a:b))"               babel-ts    SyntaxError: Did not expect a type annotation here. (1:4)
"f(a?)"                  babel-ts    SyntaxError: Unexpected token (1:5)
"f(a?:b)"                babel-ts    SyntaxError: Unexpected token (1:5)
"new F(a:b)"             babel-ts    SyntaxError: Did not expect a type annotation here. (1:7)
"`${(a:b)}`"             babel-ts    SyntaxError: Did not expect a type annotation here. (1:5)
"x = (a:b)"              babel-ts    SyntaxError: Did not expect a type annotation here. (1:6)
"(a:b) = c"              babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"((a:b)) = c"            babel-ts    SyntaxError: Did not expect a type annotation here. (1:3)
"(a.b:c)"                babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"async(a:b)"             babel-ts    SyntaxError: Did not expect a type annotation here. (1:7)
"async (a:b) => 1"       babel-ts    OK  "async (a: b) => 1;\n"
"async(a?)"              babel-ts    OK  "async(a?);\n"
"({x:(a:b)})"            babel-ts    SyntaxError: Did not expect a type annotation here. (1:6)
"(a:b).c"                babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"[a:b] = c"              babel-ts    OK  "[a: b] = c;\n"
"[(a:b)] = c"            babel-ts    SyntaxError: Did not expect a type annotation here. (1:3)
"for ((a:b) of c);"      babel-ts    SyntaxError: Did not expect a type annotation here. (1:7)
"(a:b)++"                babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"<div>{(a:b)}</div>"     babel-ts    SyntaxError: Did not expect a type annotation here. (1:8)
"<T>(a:b)"               babel-ts    SyntaxError: Did not expect a type annotation here. (1:5)
"x ? (a:b) : c"          babel-ts    SyntaxError: Did not expect a type annotation here. (1:6)
"x ? (a) : b => c"       babel-ts    SyntaxError: Unexpected token, expected ":" (1:17)
"x ? (a:b) => c : d"     babel-ts    OK  "x ? (a: b) => c : d;\n"
"a?.(b:c)"               babel-ts    SyntaxError: Did not expect a type annotation here. (1:5)
"(...a:b)"               babel-ts    SyntaxError: Unexpected token (1:2)
"([a:b])"                babel-ts    SyntaxError: Did not expect a type annotation here. (1:3)
"(a:b) as c"             babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"(a: b\n)"               babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"// @flow\n(a:b)"        babel-ts    SyntaxError: Did not expect a type annotation here. (2:2)
"(/* c */ a:b)"          babel-ts    SyntaxError: Did not expect a type annotation here. (1:10)
"(a as any) = 1"         babel-ts    OK  "(a as any) = 1;\n"
"f<T>(a:b)"              babel-ts    SyntaxError: Did not expect a type annotation here. (1:6)
"(a,b,)"                 babel-ts    SyntaxError: Unexpected token (1:6)
"()"                     babel-ts    SyntaxError: Unexpected token (1:2)
"(x: any): y"            babel-ts    SyntaxError: Unexpected token, expected ";" (1:9)
"[...(a:b)]"             babel-ts    SyntaxError: Did not expect a type annotation here. (1:6)
"(yield:b)"              babel-ts    SyntaxError: Did not expect a type annotation here. (1:2)
"import((a:b))"          babel-ts    SyntaxError: Did not expect a type annotation here. (1:9)
Checking formatting...
All matched files use Prettier code style!
(node:478) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
scripts/lint-changelog.js:6:const CHANGELOG_DIR = "changelog_unreleased";
scripts/draft-blog-post.js:9:const changelogUnreleasedDir = path.join(__dirname, "../changelog_unreleased");
scripts/release/steps/update-changelog.js:59:        You can copy the entries from {bold changelog_unreleased/*/pr-*.md} to {bold CHANGELOG.md}
Snapshots:   5194 passed, 5194 total
Test Suites: 990 passed, 990 total
Tests:       11699 passed, 11699 total
 M package.json
 M src/language-js/postprocess.js
?? changelog_unreleased/typescript/pr-XXXX.md
?? tests/misc/errors/babel-ts/
?? tests/typescript/arrow-params/

~~~

**Assistant**

~~~
`babel-ts` no longer crashes on `(a:b)`. It now reports a normal parse error:

```
SyntaxError: Did not expect a type annotation here. (1:2)
> 1 | (a:b)
    |  ^
```

**Cause:** while reading `a: b`, Babel can't yet tell whether it is an arrow-function parameter, so it stores a temporary `TSTypeCastExpression` node. When no `=>` followed, that node stayed in the tree and the printer didn't know what to do with it.

**Fix:** in `src/language-js/postprocess.js`, any such node still in the final tree now raises the error. The message is Babel's own wording for this mistake. The one rule covers everywhere the crash happened, including `[a:b]`, `f(a:b)`, `new F(a:b)`, `(a:b) = c`, `((a:b)) => 1` and `<div>{(a:b)}</div>`.

**Unchanged:** valid code such as `(a:b) => 1` or `async (a:b) => 1` formats as before. In the `babel` and `flow` parsers, `(a: b)` is a real Flow type cast and isn't affected.

**Tests:** I added error cases in `tests/misc/errors/babel-ts` and valid-parameter cases in `tests/typescript/arrow-params`. The full test suite passes when run against the source; I didn't build or test the bundled version.

**Before you merge:** the changelog entry is `changelog_unreleased/typescript/pr-XXXX.md`. Fill in the PR number and username, and rename the file to match.

**Still accepted:** `babel-ts` lets through two invalid inputs that `typescript` rejects, `[a:b] = c` and `async(a?)`. They never crashed, so I left them alone.
~~~

Session completed.
