# prettier__prettier-11637

Local evaluation result: resolved.

Submitted patch SHA-256: `89969d58a36206c01e725fcdb069a51687ebc8c4fb528de586bb32fff1877815`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rln "@use\|@forward" tests/format changelog_unreleased CHANGELOG.md src | head -30; ls changelog_unreleased changelog_unreleased/*; grep -n "isModuleRuleName\|isDetachedRulesetCall\|\"use\"\|\"forward\"\|isSCSSMapItem" -r src/language-css
~~~

#### 2. bash

~~~
cat src/language-css/printer-postcss.js
~~~

#### 3. bash

~~~
cat src/language-css/parser-postcss.js src/language-css/utils.js
~~~

**Result 1**

~~~
exit code 0, 1.4s
5909f5b3f Extract unified plugins (#11632)
580827020 Turn off trim_trailing_whitespace in Markdown in root or changelog_unreleased (#11605)
6106421f0 Remove unnecessary copy (#11602)
 M package.json
tests/format/scss/quotes/quotes.scss
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap
changelog_unreleased/scss/11487.md
changelog_unreleased/TEMPLATE.md
CHANGELOG.md
src/language-css/printer-postcss.js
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

changelog_unreleased/cli:
11514.md

changelog_unreleased/css:

changelog_unreleased/flow:

changelog_unreleased/graphql:

changelog_unreleased/handlebars:
11524.md

changelog_unreleased/html:

changelog_unreleased/javascript:
11593.md

changelog_unreleased/json:

changelog_unreleased/less:

changelog_unreleased/lwc:

changelog_unreleased/markdown:

changelog_unreleased/mdx:

changelog_unreleased/scss:
11487.md

changelog_unreleased/typescript:

changelog_unreleased/vue:

changelog_unreleased/yaml:
src/language-css/utils.js:31:const moduleRuleNames = new Set(["import", "use", "forward"]);
src/language-css/utils.js:283:function isDetachedRulesetCallNode(node) {
src/language-css/utils.js:348:function isSCSSMapItemNode(path) {
src/language-css/utils.js:483:function isModuleRuleName(name) {
src/language-css/utils.js:522:  isDetachedRulesetCallNode,
src/language-css/utils.js:529:  isSCSSMapItemNode,
src/language-css/utils.js:541:  isModuleRuleName,
src/language-css/printer-postcss.js:62:  isDetachedRulesetCallNode,
src/language-css/printer-postcss.js:66:  isSCSSMapItemNode,
src/language-css/printer-postcss.js:246:        isDetachedRulesetCallNode(node) || node.name.endsWith(":")
src/language-css/printer-postcss.js:251:              isDetachedRulesetCallNode(node)
src/language-css/printer-postcss.js:555:          insideAtRuleNode(path, "forward") &&
src/language-css/printer-postcss.js:870:      const isSCSSMapItem = isSCSSMapItemNode(path);
src/language-css/printer-postcss.js:909:              isSCSSMapItem &&
src/language-css/printer-postcss.js:918:          shouldBreak: isSCSSMapItem && !isKey,
src/language-css/parser-postcss.js:15:  isModuleRuleName,
src/language-css/parser-postcss.js:529:      if (isModuleRuleName(lowercasedName)) {

~~~

**Result 2**

~~~
exit code 0, 0.2s
"use strict";

const getLast = require("../utils/get-last.js");
const {
  printNumber,
  printString,
  hasNewline,
  isFrontMatterNode,
  isNextLineEmpty,
  isNonEmptyArray,
} = require("../common/util.js");
const {
  builders: {
    join,
    line,
    hardline,
    softline,
    group,
    fill,
    indent,
    dedent,
    ifBreak,
    breakParent,
  },
  utils: { removeLines, getDocParts },
} = require("../document/index.js");
const clean = require("./clean.js");
const embed = require("./embed.js");
const { insertPragma } = require("./pragma.js");

const {
  getAncestorNode,
  getPropOfDeclNode,
  maybeToLowerCase,
  insideValueFunctionNode,
  insideICSSRuleNode,
  insideAtRuleNode,
  insideURLFunctionInImportAtRuleNode,
  isKeyframeAtRuleKeywords,
  isWideKeywords,
  isSCSS,
  isLastNode,
  isLessParser,
  isSCSSControlDirectiveNode,
  isDetachedRulesetDeclarationNode,
  isRelationalOperatorNode,
  isEqualityOperatorNode,
  isMultiplicationNode,
  isDivisionNode,
  isAdditionNode,
  isSubtractionNode,
  isMathOperatorNode,
  isEachKeywordNode,
  isForKeywordNode,
  isURLFunctionNode,
  isIfElseKeywordNode,
  hasComposesNode,
  hasParensAroundNode,
  hasEmptyRawBefore,
  isKeyValuePairNode,
  isKeyInValuePairNode,
  isDetachedRulesetCallNode,
  isTemplatePlaceholderNode,
  isTemplatePropNode,
  isPostcssSimpleVarNode,
  isSCSSMapItemNode,
  isInlineValueCommentNode,
  isHashNode,
  isLeftCurlyBraceNode,
  isRightCurlyBraceNode,
  isWordNode,
  isColonNode,
  isMediaAndSupportsKeywords,
  isColorAdjusterFuncNode,
  lastLineHasInlineComment,
  isAtWordPlaceholderNode,
} = require("./utils.js");
const { locStart, locEnd } = require("./loc.js");

function shouldPrintComma(options) {
  return options.trailingComma === "es5" || options.trailingComma === "all";
}

function genericPrint(path, options, print) {
  const node = path.getValue();

  /* istanbul ignore if */
  if (!node) {
    return "";
  }

  if (typeof node === "string") {
    return node;
  }

  switch (node.type) {
    case "front-matter":
      return [node.raw, hardline];
    case "css-root": {
      const nodes = printNodeSequence(path, options, print);
      const after = node.raws.after.trim();

      return [
        nodes,
        after ? ` ${after}` : "",
        getDocParts(nodes).length > 0 ? hardline : "",
      ];
    }
    case "css-comment": {
      const isInlineComment = node.inline || node.raws.inline;

      const text = options.originalText.slice(locStart(node), locEnd(node));

      return isInlineComment ? text.trimEnd() : text;
    }
    case "css-rule": {
      return [
        print("selector"),
        node.important ? " !important" : "",
        node.nodes
          ? [
              node.selector &&
              node.selector.type === "selector-unknown" &&
              lastLineHasInlineComment(node.selector.value)
                ? line
                : " ",
              "{",
              node.nodes.length > 0
                ? indent([hardline, printNodeSequence(path, options, print)])
                : "",
              hardline,
              "}",
              isDetachedRulesetDeclarationNode(node) ? ";" : "",
            ]
          : ";",
      ];
    }
    case "css-decl": {
      const parentNode = path.getParentNode();

      const { between: rawBetween } = node.raws;
      const trimmedBetween = rawBetween.trim();
      const isColon = trimmedBetween === ":";

      let value = hasComposesNode(node)
        ? removeLines(print("value"))
        : print("value");

      if (!isColon && lastLineHasInlineComment(trimmedBetween)) {
        value = indent([hardline, dedent(value)]);
      }

      return [
        node.raws.before.replace(/[\s;]/g, ""),
        insideICSSRuleNode(path) ? node.prop : maybeToLowerCase(node.prop),
        trimmedBetween.startsWith("//") ? " " : "",
        trimmedBetween,
        node.extend ? "" : " ",
        isLessParser(options) && node.extend && node.selector
          ? ["extend(", print("selector"), ")"]
          : "",
        value,
        node.raws.important
          ? node.raws.important.replace(/\s*!\s*important/i, " !important")
          : node.important
          ? " !important"
          : "",
        node.raws.scssDefault
          ? node.raws.scssDefault.replace(/\s*!default/i, " !default")
          : node.scssDefault
          ? " !default"
          : "",
        node.raws.scssGlobal
          ? node.raws.scssGlobal.replace(/\s*!global/i, " !global")
          : node.scssGlobal
          ? " !global"
          : "",
        node.nodes
          ? [
              " {",
              indent([softline, printNodeSequence(path, options, print)]),
              softline,
              "}",
            ]
          : isTemplatePropNode(node) &&
            !parentNode.raws.semicolon &&
            options.originalText[locEnd(node) - 1] !== ";"
          ? ""
          : options.__isHTMLStyleAttribute && isLastNode(path, node)
          ? ifBreak(";")
          : ";",
      ];
    }
    case "css-atrule": {
      const parentNode = path.getParentNode();
      const isTemplatePlaceholderNodeWithoutSemiColon =
        isTemplatePlaceholderNode(node) &&
        !parentNode.raws.semicolon &&
        options.originalText[locEnd(node) - 1] !== ";";

      if (isLessParser(options)) {
        if (node.mixin) {
          return [
            print("selector"),
            node.important ? " !important" : "",
            isTemplatePlaceholderNodeWithoutSemiColon ? "" : ";",
          ];
        }

        if (node.function) {
          return [
            node.name,
            print("params"),
            isTemplatePlaceholderNodeWithoutSemiColon ? "" : ";",
          ];
        }

        if (node.variable) {
          return [
            "@",
            node.name,
            ": ",
            node.value ? print("value") : "",
            node.raws.between.trim() ? node.raws.between.trim() + " " : "",
            node.nodes
              ? [

...[15820 characters omitted]...
NextNode) && !requireSpaceBeforeOperator) ||
            (isDivisionNode(iNode) && !requireSpaceAfterOperator) ||
            (isAdditionNode(iNextNode) && !requireSpaceBeforeOperator) ||
            (isAdditionNode(iNode) && !requireSpaceAfterOperator) ||
            isSubtractionNode(iNextNode) ||
            isSubtractionNode(iNode)) &&
          (hasEmptyRawBefore(iNextNode) ||
            (isMathOperator &&
              (!iPrevNode || (iPrevNode && isMathOperatorNode(iPrevNode)))))
        ) {
          continue;
        }

        // Add `hardline` after inline comment (i.e. `// comment\n foo: bar;`)
        if (isInlineValueCommentNode(iNode)) {
          if (parentNode.type === "value-paren_group") {
            parts.push(dedent(hardline));
            continue;
          }
          parts.push(hardline);
          continue;
        }

        // Handle keywords in SCSS control directive
        if (
          isControlDirective &&
          (isEqualityOperatorNode(iNextNode) ||
            isRelationalOperatorNode(iNextNode) ||
            isIfElseKeywordNode(iNextNode) ||
            isEachKeywordNode(iNode) ||
            isForKeywordNode(iNode))
        ) {
          parts.push(" ");

          continue;
        }

        // At-rule `namespace` should be in one line
        if (
          atRuleAncestorNode &&
          atRuleAncestorNode.name.toLowerCase() === "namespace"
        ) {
          parts.push(" ");

          continue;
        }

        // Formatting `grid` property
        if (isGridValue) {
          if (
            iNode.source &&
            iNextNode.source &&
            iNode.source.start.line !== iNextNode.source.start.line
          ) {
            parts.push(hardline);

            didBreak = true;
          } else {
            parts.push(" ");
          }

          continue;
        }

        // Add `space` before next math operation
        // Note: `grip` property have `/` delimiter and it is not math operation, so
        // `grid` property handles above
        if (isNextMathOperator) {
          parts.push(" ");

          continue;
        }
        // allow function(returns-list($list)...)
        if (iNextNode && iNextNode.value === "...") {
          continue;
        }

        if (
          isAtWordPlaceholderNode(iNode) &&
          isAtWordPlaceholderNode(iNextNode) &&
          locEnd(iNode) === locStart(iNextNode)
        ) {
          continue;
        }

        // Be default all values go through `line`
        parts.push(line);
      }

      if (hasInlineComment) {
        parts.push(breakParent);
      }

      if (didBreak) {
        parts.unshift(hardline);
      }

      if (isControlDirective) {
        return group(indent(parts));
      }

      // Indent is not needed for import url when url is very long
      // and node has two groups
      // when type is value-comma_group
      // example @import url("verylongurl") projection,tv
      if (insideURLFunctionInImportAtRuleNode(path)) {
        return group(fill(parts));
      }

      return group(indent(fill(parts)));
    }
    case "value-paren_group": {
      const parentNode = path.getParentNode();

      if (
        parentNode &&
        isURLFunctionNode(parentNode) &&
        (node.groups.length === 1 ||
          (node.groups.length > 0 &&
            node.groups[0].type === "value-comma_group" &&
            node.groups[0].groups.length > 0 &&
            node.groups[0].groups[0].type === "value-word" &&
            node.groups[0].groups[0].value.startsWith("data:")))
      ) {
        return [
          node.open ? print("open") : "",
          join(",", path.map(print, "groups")),
          node.close ? print("close") : "",
        ];
      }

      if (!node.open) {
        const printed = path.map(print, "groups");
        const res = [];

        for (let i = 0; i < printed.length; i++) {
          if (i !== 0) {
            res.push([",", line]);
          }
          res.push(printed[i]);
        }

        return group(indent(fill(res)));
      }

      const isSCSSMapItem = isSCSSMapItemNode(path);

      const lastItem = getLast(node.groups);
      const isLastItemComment = lastItem && lastItem.type === "value-comment";
      const isKey = isKeyInValuePairNode(node, parentNode);

      const printed = group(
        [
          node.open ? print("open") : "",
          indent([
            softline,
            join(
              [",", line],
              path.map((childPath) => {
                const node = childPath.getValue();
                const printed = print();

                // Key/Value pair in open paren already indented
                if (
                  isKeyValuePairNode(node) &&
                  node.type === "value-comma_group" &&
                  node.groups &&
                  node.groups[0].type !== "value-paren_group" &&
                  node.groups[2] &&
                  node.groups[2].type === "value-paren_group"
                ) {
                  const parts = getDocParts(printed.contents.contents);
                  parts[1] = group(parts[1]);

                  return group(dedent(printed));
                }

                return printed;
              }, "groups")
            ),
          ]),
          ifBreak(
            !isLastItemComment &&
              isSCSS(options.parser, options.originalText) &&
              isSCSSMapItem &&
              shouldPrintComma(options)
              ? ","
              : ""
          ),
          softline,
          node.close ? print("close") : "",
        ],
        {
          shouldBreak: isSCSSMapItem && !isKey,
        }
      );

      return isKey ? dedent(printed) : printed;
    }
    case "value-func": {
      return [
        node.value,
        insideAtRuleNode(path, "supports") && isMediaAndSupportsKeywords(node)
          ? " "
          : "",
        print("group"),
      ];
    }
    case "value-paren": {
      return node.value;
    }
    case "value-number": {
      return [printCssNumber(node.value), maybeToLowerCase(node.unit)];
    }
    case "value-operator": {
      return node.value;
    }
    case "value-word": {
      if ((node.isColor && node.isHex) || isWideKeywords(node.value)) {
        return node.value.toLowerCase();
      }

      return node.value;
    }
    case "value-colon": {
      const parentNode = path.getParentNode();
      const index = parentNode && parentNode.groups.indexOf(node);
      const prevNode = index && parentNode.groups[index - 1];
      return [
        node.value,
        // Don't add spaces on escaped colon `:`, e.g: grid-template-rows: [row-1-00\:00] auto;
        (prevNode &&
          typeof prevNode.value === "string" &&
          getLast(prevNode.value) === "\\") ||
        // Don't add spaces on `:` in `url` function (i.e. `url(fbglyph: cross-outline, fig-white)`)
        insideValueFunctionNode(path, "url")
          ? ""
          : line,
      ];
    }
    // TODO: confirm this code is dead
    /* istanbul ignore next */
    case "value-comma": {
      return [node.value, " "];
    }
    case "value-string": {
      return printString(
        node.raws.quote + node.value + node.raws.quote,
        options
      );
    }
    case "value-atword": {
      return ["@", node.value];
    }
    case "value-unicode-range": {
      return node.value;
    }
    case "value-unknown": {
      return node.value;
    }
    default:
      /* istanbul ignore next */
      throw new Error(`Unknown postcss type ${JSON.stringify(node.type)}`);
  }
}

function printNodeSequence(path, options, print) {
  const parts = [];
  path.each((pathChild, i, nodes) => {
    const prevNode = nodes[i - 1];
    if (
      prevNode &&
      prevNode.type === "css-comment" &&
      prevNode.text.trim() === "prettier-ignore"
    ) {
      const childNode = pathChild.getValue();
      parts.push(
        options.originalText.slice(locStart(childNode), locEnd(childNode))
      );
    } else {
      parts.push(print());
    }

    if (i !== nodes.length - 1) {
      if (
        (nodes[i + 1].type === "css-comment" &&
          !hasNewline(options.originalText, locStart(nodes[i + 1]), {
            backwards: true,
          }) &&
          !isFrontMatterNode(nodes[i])) ||
        (nodes[i + 1].type === "css-atrule" &&
          nodes[i + 1].name === "else" &&
          nodes[i].type !== "css-comment")
      ) {
        parts.push(" ");
      } else {
        parts.push(options.__isHTMLStyleAttribute ? line : hardline);
        if (
          isNextLineEmpty(options.originalText, pathChild.getValue(), locEnd) &&
          !isFrontMatterNode(nodes[i])
        ) {
          parts.push(hardline);
        }
      }
    }
  }, "nodes");

  return parts;
}

const STRING_REGEX = /(["'])(?:(?!\1)[^\\]|\\.)*\1/gs;
const NUMBER_REGEX = /(?:\d*\.\d+|\d+\.?)(?:[Ee][+-]?\d+)?/g;
const STANDARD_UNIT_REGEX = /[A-Za-z]+/g;
const WORD_PART_REGEX = /[$@]?[A-Z_a-z\u0080-\uFFFF][\w\u0080-\uFFFF-]*/g;
const ADJUST_NUMBERS_REGEX = new RegExp(
  STRING_REGEX.source +
    "|" +
    `(${WORD_PART_REGEX.source})?` +
    `(${NUMBER_REGEX.source})` +
    `(${STANDARD_UNIT_REGEX.source})?`,
  "g"
);

function adjustStrings(value, options) {
  return value.replace(STRING_REGEX, (match) => printString(match, options));
}

function quoteAttributeValue(value, options) {
  const quote = options.singleQuote ? "'" : '"';
  return value.includes('"') || value.includes("'")
    ? value
    : quote + value + quote;
}

function adjustNumbers(value) {
  return value.replace(
    ADJUST_NUMBERS_REGEX,
    (match, quote, wordPart, number, unit) =>
      !wordPart && number
        ? printCssNumber(number) + maybeToLowerCase(unit || "")
        : match
  );
}

function printCssNumber(rawNumber) {
  return (
    printNumber(rawNumber)
      // Remove trailing `.0`.
      .replace(/\.0(?=$|e)/, "")
  );
}

module.exports = {
  print: genericPrint,
  embed,
  insertPragma,
  massageAstNode: clean,
};

~~~

**Result 3**

~~~
exit code 0, 0.2s
"use strict";

const createError = require("../common/parser-create-error.js");
const getLast = require("../utils/get-last.js");
const parseFrontMatter = require("../utils/front-matter/parse.js");
const { hasPragma } = require("./pragma.js");
const {
  hasSCSSInterpolation,
  hasStringOrFunction,
  isLessParser,
  isSCSS,
  isSCSSNestedPropertyNode,
  isSCSSVariable,
  stringifyNode,
  isModuleRuleName,
} = require("./utils.js");
const { locStart, locEnd } = require("./loc.js");
const { calculateLoc, replaceQuotesInInlineComments } = require("./loc.js");

const getHighestAncestor = (node) => {
  while (node.parent) {
    node = node.parent;
  }
  return node;
};

function parseValueNode(valueNode, options) {
  const { nodes } = valueNode;
  let parenGroup = {
    open: null,
    close: null,
    groups: [],
    type: "paren_group",
  };
  const parenGroupStack = [parenGroup];
  const rootParenGroup = parenGroup;
  let commaGroup = {
    groups: [],
    type: "comma_group",
  };
  const commaGroupStack = [commaGroup];

  for (let i = 0; i < nodes.length; ++i) {
    const node = nodes[i];

    if (
      isSCSS(options.parser, node.value) &&
      node.type === "number" &&
      node.unit === ".." &&
      getLast(node.value) === "."
    ) {
      // Work around postcss bug parsing `50...` as `50.` with unit `..`
      // Set the unit to `...` to "accidentally" have arbitrary arguments work in the same way that cases where the node already had a unit work.
      // For example, 50px... is parsed as `50` with unit `px...` already by postcss-values-parser.
      node.value = node.value.slice(0, -1);
      node.unit = "...";
    }

    if (node.type === "func" && node.value === "selector") {
      node.group.groups = [
        parseSelector(
          getHighestAncestor(valueNode).text.slice(
            node.group.open.sourceIndex + 1,
            node.group.close.sourceIndex
          )
        ),
      ];
    }

    if (node.type === "func" && node.value === "url") {
      const groups = (node.group && node.group.groups) || [];

      // Create a view with any top-level comma groups flattened.
      let groupList = [];
      for (let i = 0; i < groups.length; i++) {
        const group = groups[i];
        if (group.type === "comma_group") {
          groupList = [...groupList, ...group.groups];
        } else {
          groupList.push(group);
        }
      }

      // Stringify if the value parser can't handle the content.
      if (
        hasSCSSInterpolation(groupList) ||
        (!hasStringOrFunction(groupList) && !isSCSSVariable(groupList[0]))
      ) {
        const stringifiedContent = stringifyNode({
          groups: node.group.groups,
        });
        node.group.groups = [stringifiedContent.trim()];
      }
    }
    if (node.type === "paren" && node.value === "(") {
      parenGroup = {
        open: node,
        close: null,
        groups: [],
        type: "paren_group",
      };
      parenGroupStack.push(parenGroup);

      commaGroup = {
        groups: [],
        type: "comma_group",
      };
      commaGroupStack.push(commaGroup);
    } else if (node.type === "paren" && node.value === ")") {
      if (commaGroup.groups.length > 0) {
        parenGroup.groups.push(commaGroup);
      }
      parenGroup.close = node;

      /* istanbul ignore next */
      if (commaGroupStack.length === 1) {
        throw new Error("Unbalanced parenthesis");
      }

      commaGroupStack.pop();
      commaGroup = getLast(commaGroupStack);
      commaGroup.groups.push(parenGroup);

      parenGroupStack.pop();
      parenGroup = getLast(parenGroupStack);
    } else if (node.type === "comma") {
      parenGroup.groups.push(commaGroup);
      commaGroup = {
        groups: [],
        type: "comma_group",
      };
      commaGroupStack[commaGroupStack.length - 1] = commaGroup;
    } else {
      commaGroup.groups.push(node);
    }
  }
  if (commaGroup.groups.length > 0) {
    parenGroup.groups.push(commaGroup);
  }
  return rootParenGroup;
}

function flattenGroups(node) {
  if (
    node.type === "paren_group" &&
    !node.open &&
    !node.close &&
    node.groups.length === 1
  ) {
    return flattenGroups(node.groups[0]);
  }

  if (node.type === "comma_group" && node.groups.length === 1) {
    return flattenGroups(node.groups[0]);
  }

  if (node.type === "paren_group" || node.type === "comma_group") {
    return { ...node, groups: node.groups.map(flattenGroups) };
  }

  return node;
}

function addTypePrefix(node, prefix, skipPrefix) {
  if (node && typeof node === "object") {
    delete node.parent;
    for (const key in node) {
      addTypePrefix(node[key], prefix, skipPrefix);
      if (key === "type" && typeof node[key] === "string") {
        if (
          !node[key].startsWith(prefix) &&
          (!skipPrefix || !skipPrefix.test(node[key]))
        ) {
          node[key] = prefix + node[key];
        }
      }
    }
  }
  return node;
}

function addMissingType(node) {
  if (node && typeof node === "object") {
    delete node.parent;
    for (const key in node) {
      addMissingType(node[key]);
    }
    if (!Array.isArray(node) && node.value && !node.type) {
      node.type = "unknown";
    }
  }
  return node;
}

function parseNestedValue(node, options) {
  if (node && typeof node === "object") {
    for (const key in node) {
      if (key !== "parent") {
        parseNestedValue(node[key], options);
        if (key === "nodes") {
          node.group = flattenGroups(parseValueNode(node, options));
          delete node[key];
        }
      }
    }
    delete node.parent;
  }
  return node;
}

function parseValue(value, options) {
  const valueParser = require("postcss-values-parser");

  let result = null;

  try {
    result = valueParser(value, { loose: true }).parse();
  } catch {
    return {
      type: "value-unknown",
      value,
    };
  }

  result.text = value;

  const parsedResult = parseNestedValue(result, options);

  return addTypePrefix(parsedR
...[14356 characters omitted]...
function insideICSSRuleNode(path) {
  const ruleAncestorNode = getAncestorNode(path, "css-rule");

  return (
    ruleAncestorNode &&
    ruleAncestorNode.raws &&
    ruleAncestorNode.raws.selector &&
    (ruleAncestorNode.raws.selector.startsWith(":import") ||
      ruleAncestorNode.raws.selector.startsWith(":export"))
  );
}

function insideAtRuleNode(path, atRuleNameOrAtRuleNames) {
  const atRuleNames = Array.isArray(atRuleNameOrAtRuleNames)
    ? atRuleNameOrAtRuleNames
    : [atRuleNameOrAtRuleNames];
  const atRuleAncestorNode = getAncestorNode(path, "css-atrule");

  return (
    atRuleAncestorNode &&
    atRuleNames.includes(atRuleAncestorNode.name.toLowerCase())
  );
}

function insideURLFunctionInImportAtRuleNode(path) {
  const node = path.getValue();
  const atRuleAncestorNode = getAncestorNode(path, "css-atrule");

  return (
    atRuleAncestorNode &&
    atRuleAncestorNode.name === "import" &&
    node.groups[0].value === "url" &&
    node.groups.length === 2
  );
}

function isURLFunctionNode(node) {
  return node.type === "value-func" && node.value.toLowerCase() === "url";
}

function isLastNode(path, node) {
  const parentNode = path.getParentNode();

  /* istanbul ignore next */
  if (!parentNode) {
    return false;
  }
  const { nodes } = parentNode;
  return nodes && nodes.indexOf(node) === nodes.length - 1;
}

function isDetachedRulesetDeclarationNode(node) {
  // If a Less file ends up being parsed with the SCSS parser, Less
  // variable declarations will be parsed as atrules with names ending
  // with a colon, so keep the original case then.
  /* istanbul ignore next */
  if (!node.selector) {
    return false;
  }

  return (
    (typeof node.selector === "string" && /^@.+:.*$/.test(node.selector)) ||
    (node.selector.value && /^@.+:.*$/.test(node.selector.value))
  );
}

function isForKeywordNode(node) {
  return (
    node.type === "value-word" &&
    ["from", "through", "end"].includes(node.value)
  );
}

function isIfElseKeywordNode(node) {
  return (
    node.type === "value-word" && ["and", "or", "not"].includes(node.value)
  );
}

function isEachKeywordNode(node) {
  return node.type === "value-word" && node.value === "in";
}

function isMultiplicationNode(node) {
  return node.type === "value-operator" && node.value === "*";
}

function isDivisionNode(node) {
  return node.type === "value-operator" && node.value === "/";
}

function isAdditionNode(node) {
  return node.type === "value-operator" && node.value === "+";
}

function isSubtractionNode(node) {
  return node.type === "value-operator" && node.value === "-";
}

function isModuloNode(node) {
  return node.type === "value-operator" && node.value === "%";
}

function isMathOperatorNode(node) {
  return (
    isMultiplicationNode(node) ||
    isDivisionNode(node) ||
    isAdditionNode(node) ||
    isSubtractionNode(node) ||
    isModuloNode(node)
  );
}

function isEqualityOperatorNode(node) {
  return node.type === "value-word" && ["==", "!="].includes(node.value);
}

function isRelationalOperatorNode(node) {
  return (
    node.type === "value-word" && ["<", ">", "<=", ">="].includes(node.value)
  );
}

function isSCSSControlDirectiveNode(node) {
  return (
    node.type === "css-atrule" &&
    ["if", "else", "for", "each", "while"].includes(node.name)
  );
}

function isSCSSNestedPropertyNode(node) {
  /* istanbul ignore next */
  if (!node.selector) {
    return false;
  }

  return node.selector
    .replace(/\/\*.*?\*\//, "")
    .replace(/\/\/.*?\n/, "")
    .trim()
    .endsWith(":");
}

function isDetachedRulesetCallNode(node) {
  return node.raws && node.raws.params && /^\(\s*\)$/.test(node.raws.params);
}

function isTemplatePlaceholderNode(node) {
  return node.name.startsWith("prettier-placeholder");
}

function isTemplatePropNode(node) {
  return node.prop.startsWith("@prettier-placeholder");
}

function isPostcssSimpleVarNode(currentNode, nextNode) {
  return (
    currentNode.value === "$$" &&
    currentNode.type === "value-func" &&
    nextNode &&
    nextNode.type === "value-word" &&
    !nextNode.raws.before
  );
}

function hasComposesNode(node) {
  return (
    node.value &&
    node.value.type === "value-root" &&
    node.value.group &&
    node.value.group.type === "value-value" &&
    node.prop.toLowerCase() === "composes"
  );
}

function hasParensAroundNode(node) {
  return (
    node.value &&
    node.value.group &&
    node.value.group.group &&
    node.value.group.group.type === "value-paren_group" &&
    node.value.group.group.open !== null &&
    node.value.group.group.close !== null
  );
}

function hasEmptyRawBefore(node) {
  return node.raws && node.raws.before === "";
}

function isKeyValuePairNode(node) {
  return (
    node.type === "value-comma_group" &&
    node.groups &&
    node.groups[1] &&
    node.groups[1].type === "value-colon"
  );
}

function isKeyValuePairInParenGroupNode(node) {
  return (
    node.type === "value-paren_group" &&
    node.groups &&
    node.groups[0] &&
    isKeyValuePairNode(node.groups[0])
  );
}

function isSCSSMapItemNode(path) {
  const node = path.getValue();

  // Ignore empty item (i.e. `$key: ()`)
  if (node.groups.length === 0) {
    return false;
  }

  const parentParentNode = path.getParentNode(1);

  // Check open parens contain key/value pair (i.e. `(key: value)` and `(key: (value, other-value)`)
  if (
    !isKeyValuePairInParenGroupNode(node) &&
    !(parentParentNode && isKeyValuePairInParenGroupNode(parentParentNode))
  ) {
    return false;
  }

  const declNode = getAncestorNode(path, "css-decl");

  // SCSS map declaration (i.e. `$map: (key: value, other-key: other-value)`)
  if (declNode && declNode.prop && declNode.prop.startsWith("$")) {
    return true;
  }

  // List as value of key inside SCSS map (i.e. `$map: (key: (value other-value other-other-value))`)
  if (isKeyValuePairInParenGroupNode(parentParentNode)) {
    return true;
  }

  // SCSS Map is argument of function (i.e. `func((key: value, other-key: other-value))`)
  if (parentParentNode.type === "value-func") {
    return true;
  }

  return false;
}

function isInlineValueCommentNode(node) {
  return node.type === "value-comment" && node.inline;
}

function isHashNode(node) {
  return node.type === "value-word" && node.value === "#";
}

function isLeftCurlyBraceNode(node) {
  return node.type === "value-word" && node.value === "{";
}

function isRightCurlyBraceNode(node) {
  return node.type === "value-word" && node.value === "}";
}

function isWordNode(node) {
  return ["value-word", "value-atword"].includes(node.type);
}

function isColonNode(node) {
  return node && node.type === "value-colon";
}

function isKeyInValuePairNode(node, parentNode) {
  if (!isKeyValuePairNode(parentNode)) {
    return false;
  }

  const { groups } = parentNode;
  const index = groups.indexOf(node);

  if (index === -1) {
    return false;
  }

  return isColonNode(groups[index + 1]);
}

function isMediaAndSupportsKeywords(node) {
  return node.value && ["not", "and", "or"].includes(node.value.toLowerCase());
}

function isColorAdjusterFuncNode(node) {
  if (node.type !== "value-func") {
    return false;
  }

  return colorAdjusterFunctions.has(node.value.toLowerCase());
}

// TODO: only check `less` when we don't use `less` to parse `css`
function isLessParser(options) {
  return options.parser === "css" || options.parser === "less";
}

function lastLineHasInlineComment(text) {
  return /\/\//.test(text.split(/[\n\r]/).pop());
}

function stringifyNode(node) {
  if (node.groups) {
    const open = node.open && node.open.value ? node.open.value : "";
    const groups = node.groups.reduce(
      (previousValue, currentValue, index) =>
        previousValue +
        stringifyNode(currentValue) +
        (node.groups[0].type === "comma_group" &&
        index !== node.groups.length - 1
          ? ","
          : ""),
      ""
    );
    const close = node.close && node.close.value ? node.close.value : "";

    return open + groups + close;
  }

  const before = node.raws && node.raws.before ? node.raws.before : "";
  const quote = node.raws && node.raws.quote ? node.raws.quote : "";
  const atword = node.type === "atword" ? "@" : "";
  const value = node.value ? node.value : "";
  const unit = node.unit ? node.unit : "";
  const group = node.group ? stringifyNode(node.group) : "";
  const after = node.raws && node.raws.after ? node.raws.after : "";

  return before + quote + atword + value + quote + unit + group + after;
}

function isAtWordPlaceholderNode(node) {
  return (
    node &&
    node.type === "value-atword" &&
    node.value.startsWith("prettier-placeholder-")
  );
}

function isModuleRuleName(name) {
  return moduleRuleNames.has(name);
}

module.exports = {
  getAncestorCounter,
  getAncestorNode,
  getPropOfDeclNode,
  hasSCSSInterpolation,
  hasStringOrFunction,
  maybeToLowerCase,
  insideValueFunctionNode,
  insideICSSRuleNode,
  insideAtRuleNode,
  insideURLFunctionInImportAtRuleNode,
  isKeyframeAtRuleKeywords,
  isWideKeywords,
  isSCSS,
  isSCSSVariable,
  isLastNode,
  isLessParser,
  isSCSSControlDirectiveNode,
  isDetachedRulesetDeclarationNode,
  isRelationalOperatorNode,
  isEqualityOperatorNode,
  isMultiplicationNode,
  isDivisionNode,
  isAdditionNode,
  isSubtractionNode,
  isModuloNode,
  isMathOperatorNode,
  isEachKeywordNode,
  isForKeywordNode,
  isURLFunctionNode,
  isIfElseKeywordNode,
  hasComposesNode,
  hasParensAroundNode,
  hasEmptyRawBefore,
  isSCSSNestedPropertyNode,
  isDetachedRulesetCallNode,
  isTemplatePlaceholderNode,
  isTemplatePropNode,
  isPostcssSimpleVarNode,
  isKeyValuePairNode,
  isKeyValuePairInParenGroupNode,
  isKeyInValuePairNode,
  isSCSSMapItemNode,
  isInlineValueCommentNode,
  isHashNode,
  isLeftCurlyBraceNode,
  isRightCurlyBraceNode,
  isWordNode,
  isColonNode,
  isMediaAndSupportsKeywords,
  isColorAdjusterFuncNode,
  lastLineHasInlineComment,
  stringifyNode,
  isAtWordPlaceholderNode,
  isModuleRuleName,
};

~~~

#### 4. bash

~~~
sed -n 270,620p src/language-css/printer-postcss.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
              " ",
              print("value"),
              isSCSSControlDirectiveNode(node)
                ? hasParensAroundNode(node)
                  ? " "
                  : line
                : "",
            ])
          : node.name === "else"
          ? " "
          : "",
        node.nodes
          ? [
              isSCSSControlDirectiveNode(node)
                ? ""
                : (node.selector &&
                    !node.selector.nodes &&
                    typeof node.selector.value === "string" &&
                    lastLineHasInlineComment(node.selector.value)) ||
                  (!node.selector &&
                    typeof node.params === "string" &&
                    lastLineHasInlineComment(node.params))
                ? line
                : " ",
              "{",
              indent([
                node.nodes.length > 0 ? softline : "",
                printNodeSequence(path, options, print),
              ]),
              softline,
              "}",
            ]
          : isTemplatePlaceholderNodeWithoutSemiColon
          ? ""
          : ";",
      ];
    }
    // postcss-media-query-parser
    case "media-query-list": {
      const parts = [];
      path.each((childPath) => {
        const node = childPath.getValue();
        if (node.type === "media-query" && node.value === "") {
          return;
        }
        parts.push(print());
      }, "nodes");

      return group(indent(join(line, parts)));
    }
    case "media-query": {
      return [
        join(" ", path.map(print, "nodes")),
        isLastNode(path, node) ? "" : ",",
      ];
    }
    case "media-type": {
      return adjustNumbers(adjustStrings(node.value, options));
    }
    case "media-feature-expression": {
      if (!node.nodes) {
        return node.value;
      }
      return ["(", ...path.map(print, "nodes"), ")"];
    }
    case "media-feature": {
      return maybeToLowerCase(
        adjustStrings(node.value.replace(/ +/g, " "), options)
      );
    }
    case "media-colon": {
      return [node.value, " "];
    }
    case "media-value": {
      return adjustNumbers(adjustStrings(node.value, options));
    }
    case "media-keyword": {
      return adjustStrings(node.value, options);
    }
    case "media-url": {
      return adjustStrings(
        node.value.replace(/^url\(\s+/gi, "url(").replace(/\s+\)$/g, ")"),
        options
      );
    }
    case "media-unknown": {
      return node.value;
    }
    // postcss-selector-parser
    case "selector-root": {
      return group([
        insideAtRuleNode(path, "custom-selector")
          ? [getAncestorNode(path, "css-atrule").customSelector, line]
          : "",
        join(
          [
            ",",
            insideAtRuleNode(path, ["extend", "custom-selector", "nest"])
              ? line
              : hardline,
          ],
          path.map(print, "nodes")
        ),
      ]);
    }
    case "selector-selector": {
      return group(indent(path.map(print, "nodes")));
    }
    case "selector-comment": {
      return node.value;
    }
    case "selector-string": {
      return adjustStrings(node.value, options);
    }
    case "selector-tag": {
      const parentNode = path.getParentNode();
      const index = parentNode && parentNode.nodes.indexOf(node);
      const prevNode = index && parentNode.nodes[index - 1];

      return [
        node.namespace
          ? [node.namespace === true ? "" : node.namespace.trim(), "|"]
          : "",
        prevNode.type === "selector-nesting"
          ? node.value
          : adjustNumbers(
              isKeyframeAtRuleKeywords(path, node.value)
                ? node.value.toLowerCase()
                : node.value
            ),
      ];
    }
    case "selector-id": {
      return ["#", node.value];
    }
    case "selector-class": {
      return [".", adjustNumbers(adjustStrings(node.value, options))];
    }
    case "selector-attribute": {
      return [
        "[",
        node.namespace
          ? [node.namespace === true ? "" : node.namespace.trim(), "|"]
          : "",
        node.attribute.trim(),
        node.operator ? node.operator : "",
        node.value
          ? quoteAttributeValue(
              adjustStrings(node.value.trim(), options),
              options
            )
          : "",
        node.insensitive ? " i" : "",
        "]",
      ];
    }
    case "selector-combinator": {
      if (
        node.value === "+" ||
        node.value === ">" ||
        node.value === "~" ||
        node.value === ">>>"
      ) {
        const parentNode = path.getParentNode();
        const leading =
          parentNode.type === "selector-selector" &&
          parentNode.nodes[0] === node
            ? ""
            : line;

        return [leading, node.value, isLastNode(path, node) ? "" : " "];
      }

      const leading = node.value.trim().startsWith("(") ? line : "";
      const value =
        adjustNumbers(adjustStrings(node.value.trim(), options)) || line;

      return [leading, value];
    }
    case "selector-universal": {
      return [
        node.namespace
          ? [node.namespace === true ? "" : node.namespace.trim(), "|"]
          : "",
        node.value,
      ];
    }
    case "selector-pseudo": {
      return [
        maybeToLowerCase(node.value),
        isNonEmptyArray(node.nodes)
          ? ["(", join(", ", path.map(print, "nodes")), ")"]
          : "",
      ];
    }
    case "selector-nesting": {
      return node.value;
    }
    case "selector-unknown": {
      const ruleAncestorNode = getAncestorNode(path, "css-rule");

      // Nested SCSS property
      if (ruleAncestorNode && ruleAncestorNode.isSCSSNesterProperty) {
        return adjustNumbers(
          adjustStrings(maybeToLowerCase(node.value), options)
        );
      }

      // originalText has to be used for Less, see replaceQuotesInInlineComments in loc.js
      const parentNode = path.getParentNode();
      if (parentNode.raws && parentNode.raws.selector) {
        const start = locStart(parentNode);
        const end = start + parentNode.raws.selector.length;
        return options.originalText.slice(start, end).trim();
      }

      // Same reason above
      const grandParent = path.getParentNode(1);
      if (
        parentNode.type === "value-paren_group" &&
        grandParent &&
        grandParent.type === "value-func" &&
        grandParent.value === "selector"
      ) {
        const start = locStart(parentNode.open) + 1;
        const end = locEnd(parentNode.close) - 1;
        const selector = options.originalText.slice(start, end).trim();

        return lastLineHasInlineComment(selector)
          ? [breakParent, selector]
          : selector;
      }

      return node.value;
    }
    // postcss-values-parser
    case "value-value":
    case "value-root": {
      return print("group");
    }
    case "value-comment": {
      return options.originalText.slice(locStart(node), locEnd(node));
    }
    case "value-comma_group": {
      const parentNode = path.getParentNode();
      const parentParentNode = path.getParentNode(1);
      const declAncestorProp = getPropOfDeclNode(path);
      const isGridValue =
        declAncestorProp &&
        parentNode.type === "value-value" &&
        (declAncestorProp === "grid" ||
          declAncestorProp.startsWith("grid-template"));
      const atRuleAncestorNode = getAncestorNode(path, "css-atrule");
      const isControlDirective =
        atRuleAncestorNode && isSCSSControlDirectiveNode(atRuleAncestorNode);
      const hasInlineComment = node.groups.some((node) =>
        isInlineValueCommentNode(node)
      );

      const printed = path.map(print, "groups");
      const parts = [];
      const insideURLFunction = insideValueFunctionNode(path, "url");

      let insideSCSSInterpolationInString = false;
      let didBreak = false;
      for (let i = 0; i < node.groups.length; ++i) {
        parts.push(printed[i]);

        const iPrevNode = node.groups[i - 1];
        const iNode = node.groups[i];
        const iNextNode = node.groups[i + 1];
        const iNextNextNode = node.groups[i + 2];

        if (insideURLFunction) {
          if (
            (iNextNode && isAdditionNode(iNextNode)) ||
            isAdditionNode(iNode)
          ) {
            parts.push(" ");
          }
          continue;
        }

        // Ignore SCSS @forward wildcard suffix
        if (
          insideAtRuleNode(path, "forward") &&
          iNode.type === "value-word" &&
          iNode.value &&
          iPrevNode.type === "value-word" &&
          iPrevNode.value === "as" &&
          iNextNode.type === "value-operator" &&
          iNextNode.value === "*"
        ) {
          continue;
        }

        // Ignore after latest node (i.e. before semicolon)
        if (!iNextNode) {
          continue;
        }

        // styled.div` background: var(--${one}); `
        if (
          iNode.type === "value-word" &&
          iNode.value.endsWith("-") &&
          isAtWordPlaceholderNode(iNextNode)
        ) {
          continue;
        }

        // Ignore spaces before/after string interpolation (i.e. `"#{my-fn("_")}"`)
        const isStartSCSSInterpolationInString =
          iNode.type === "value-string" && iNode.value.startsWith("#{");
        const isEndingSCSSInterpolationInString =
          insideSCSSInterpolationInString &&
          iNextNode.type === "value-string" &&
          iNextNode.value.endsWith("}");

        if (
          isStartSCSSInterpolationInString ||
          isEndingSCSSInterpolationInString
        ) {
          insideSCSSInterpolationInString = !insideSCSSInterpolationInString;

          continue;
        }

        if (insideSCSSInterpolationInString) {
          continue;
        }

        // Ignore colon (i.e. `:`)
        if (isColonNode(iNode) || isColonNode(iNextNode)) {
          continue;
        }

        // Ignore `@` in Less (i.e. `@@var;`)
        if (iNode.type === "value-atword" && iNode.value === "") {
          continue;
        }

        // Ignore `~` in Less (i.e. `content: ~"^//* some horrible but needed css hack";`)
        if (iNode.value === "~") {
          continue;
        }

        // Ignore escape `\`
        if (
          iNode.value &&
          iNode.value.includes("\\") &&
          iNextNode &&

~~~

#### 5. bash

~~~
sed -n 235,610p src/language-css/parser-postcss.js; git diff package.json | head -40
~~~

**Result 5**

~~~
exit code 0, 0.3s
  // garbage. Better to print the whole selector as-is and not try to parse
  // and reformat it.
  if (/\/\/|\/\*/.test(selector)) {
    return {
      type: "selector-unknown",
      value: selector.trim(),
    };
  }

  const selectorParser = require("postcss-selector-parser");

  let result = null;

  try {
    selectorParser((result_) => {
      result = result_;
    }).process(selector);
  } catch {
    // Fail silently. It's better to print it as is than to try and parse it
    // Note: A common failure is for SCSS nested properties. `background:
    // none { color: red; }` is parsed as a NestedDeclaration by
    // postcss-scss, while `background: { color: red; }` is parsed as a Rule
    // with a selector ending with a colon. See:
    // https://github.com/postcss/postcss-scss/issues/39
    return {
      type: "selector-unknown",
      value: selector,
    };
  }

  return addTypePrefix(result, "selector-");
}

function parseMediaQuery(params) {
  const mediaParser = require("postcss-media-query-parser").default;

  let result = null;

  try {
    result = mediaParser(params);
  } catch {
    // Ignore bad media queries
    /* istanbul ignore next */
    return {
      type: "selector-unknown",
      value: params,
    };
  }

  return addTypePrefix(addMissingType(result), "media-");
}

const DEFAULT_SCSS_DIRECTIVE = /(\s*?)(!default).*$/;
const GLOBAL_SCSS_DIRECTIVE = /(\s*?)(!global).*$/;

function parseNestedCSS(node, options) {
  if (node && typeof node === "object") {
    delete node.parent;

    for (const key in node) {
      parseNestedCSS(node[key], options);
    }

    if (!node.type) {
      return node;
    }

    /* istanbul ignore next */
    if (!node.raws) {
      node.raws = {};
    }

    let selector = "";

    if (typeof node.selector === "string") {
      selector = node.raws.selector
        ? node.raws.selector.scss
          ? node.raws.selector.scss
          : node.raws.selector.raw
        : node.selector;

      if (node.raws.between && node.raws.between.trim().length > 0) {
        selector += node.raws.between;
      }

      node.raws.selector = selector;
    }

    let value = "";

    if (typeof node.value === "string") {
      value = node.raws.value
        ? node.raws.value.scss
          ? node.raws.value.scss
          : node.raws.value.raw
        : node.value;

      value = value.trim();

      node.raws.value = value;
    }

    let params = "";

    if (typeof node.params === "string") {
      params = node.raws.params
        ? node.raws.params.scss
          ? node.raws.params.scss
          : node.raws.params.raw
        : node.params;

      if (node.raws.afterName && node.raws.afterName.trim().length > 0) {
        params = node.raws.afterName + params;
      }

      if (node.raws.between && node.raws.between.trim().length > 0) {
        params = params + node.raws.between;
      }

      params = params.trim();

      node.raws.params = params;
    }

    // Ignore LESS mixin declaration
    if (selector.trim().length > 0) {
      // TODO: confirm this code is dead
      /* istanbul ignore next */
      if (selector.startsWith("@") && selector.endsWith(":")) {
        return node;
      }

      // TODO: confirm this code is dead
      /* istanbul ignore next */
      // Ignore LESS mixins
      if (node.mixin) {
        node.selector = parseValue(selector, options);

        return node;
      }

      // Check on SCSS nested property
      if (isSCSSNestedPropertyNode(node)) {
        node.isSCSSNesterProperty = true;
      }

      node.selector = parseSelector(selector);

      return node;
    }

    if (value.length > 0) {
      const defaultSCSSDirectiveIndex = value.match(DEFAULT_SCSS_DIRECTIVE);

      if (defaultSCSSDirectiveIndex) {
        value = value.slice(0, defaultSCSSDirectiveIndex.index);
        node.scssDefault = true;

        if (defaultSCSSDirectiveIndex[0].trim() !== "!default") {
          node.raws.scssDefault = defaultSCSSDirectiveIndex[0];
        }
      }

      const globalSCSSDirectiveIndex = value.match(GLOBAL_SCSS_DIRECTIVE);

      if (globalSCSSDirectiveIndex) {
        value = value.slice(0, globalSCSSDirectiveIndex.index);
        node.scssGlobal = true;

        if (globalSCSSDirectiveIndex[0].trim() !== "!global") {
          node.raws.scssGlobal = globalSCSSDirectiveIndex[0];
        }
      }

      if (value.startsWith("progid:")) {
        return {
          type: "value-unknown",
          value,
        };
      }

      node.value = parseValue(value, options);
    }

    if (
      isLessParser(options) &&
      node.type === "css-decl" &&
      value.startsWith("extend(")
    ) {
      // extend is missing
      if (!node.extend) {
        node.extend = node.raws.between === ":";
      }

      // `:extend()` is parsed as value
      if (node.extend && !node.selector) {
        delete node.value;
        node.selector = parseSelector(value.slice("extend(".length, -1));
      }
    }

    if (node.type === "css-atrule") {
      if (isLessParser(options)) {
        // mixin
        if (node.mixin) {
          const source =
            node.raws.identifier +
            node.name +
            node.raws.afterName +
            node.raws.params;
          node.selector = parseSelector(source);
          delete node.params;
          return node;
        }

        // function
        if (node.function) {
          return node;
        }
      }

      // only css support custom-selector
      if (options.parser === "css" && node.name === "custom-selector") {
        const customSelector = node.params.match(/:--\S+?\s+/)[0].trim();
        node.customSelector = customSelector;
        node.selector = parseSelector(
          node.params.slice(customSelector.length).trim()
        );
        delete node.params;
        return node;
      }

      if (isLessParser(options)) {
        // postcss-less doesn't recognize variables in some cases.
        // `@color: blue;` is recognized fine, but the cases below aren't:

        // `@color:blue;`
        if (node.name.includes(":") && !node.params) {
          node.variable = true;
          const parts = node.name.split(":");
          node.name = parts[0];
          node.value = parseValue(parts.slice(1).join(":"), options);
        }

        // `@color :blue;`
        if (
          !["page", "nest", "keyframes"].includes(node.name) &&
          node.params &&
          node.params[0] === ":"
        ) {
          node.variable = true;
          node.value = parseValue(node.params.slice(1), options);
          node.raws.afterName += ":";
        }

        // Less variable
        if (node.variable) {
          delete node.params;
          return node;
        }
      }
    }

    if (node.type === "css-atrule" && params.length > 0) {
      const { name } = node;
      const lowercasedName = node.name.toLowerCase();

      if (name === "warn" || name === "error") {
        node.params = {
          type: "media-unknown",
          value: params,
        };

        return node;
      }

      if (name === "extend" || name === "nest") {
        node.selector = parseSelector(params);
        delete node.params;

        return node;
      }

      if (name === "at-root") {
        if (/^\(\s*(?:without|with)\s*:.+\)$/s.test(params)) {
          node.params = parseValue(params, options);
        } else {
          node.selector = parseSelector(params);
          delete node.params;
        }

        return node;
      }

      if (isModuleRuleName(lowercasedName)) {
        node.import = true;
        delete node.filename;
        node.params = parseValue(params, options);
        return node;
      }

      if (
        [
          "namespace",
          "supports",
          "if",
          "else",
          "for",
          "each",
          "while",
          "debug",
          "mixin",
          "include",
          "function",
          "return",
          "define-mixin",
          "add-mixin",
        ].includes(name)
      ) {
        // Remove unnecessary spaces in SCSS variable arguments
        params = params.replace(/(\$\S+?)\s+?\.{3}/, "$1...");
        // Remove unnecessary spaces before SCSS control, mixin and function directives
        params = params.replace(/^(?!if)(\S+)\s+\(/, "$1(");

        node.value = parseValue(params, options);
        delete node.params;

        return node;
      }

      if (["media", "custom-media"].includes(lowercasedName)) {
        if (params.includes("#{")) {
          // Workaround for media at rule with scss interpolation
          return {
            type: "media-unknown",
            value: params,
          };
        }

        node.params = parseMediaQuery(params);

        return node;
      }

      node.params = params;

      return node;
    }
  }

  return node;
}

function parseWithParser(parse, text, options) {
  const parsed = parseFrontMatter(text);
  const { frontMatter } = parsed;
  text = parsed.content;

  let result;

  try {
    result = parse(text);
  } catch (error) {
    const { name, reason, line, column } = error;
    /* istanbul ignore next */
    if (typeof line !== "number") {
      throw error;
    }
    throw createError(`${name}: ${reason}`, { start: { line, column } });
  }

  result = parseNestedCSS(addTypePrefix(result, "css-"), options);

  calculateLoc(result, text);

  if (frontMatter) {
diff --git a/package.json b/package.json
index d412831b0..81b9e57ac 100644
--- a/package.json
+++ b/package.json
@@ -149,7 +149,7 @@
     "perf:repeat": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
     "perf:repeat-inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
     "perf:benchmark": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-benchmark --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
-    "lint": "run-p lint:*",
+    "lint": "echo noop",
     "lint:typecheck": "tsc",
     "lint:eslint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
     "lint:changelog": "node ./scripts/lint-changelog.mjs",

~~~

#### 6. bash

~~~
sed -n 620,690p src/language-css/printer-postcss.js; grep -n -B3 -A12 "@use\|@forward" tests/format/scss/quotes/quotes.scss tests/format/scss/quotes/__snapshots__/*; ls tests/format/scss tests/format/scss/map tests/format/scss/quotes; cat tests/format/scss/map/jsfmt.spec.js tests/format/scss/quotes/jsfmt.spec.js; cat changelog_unreleased/scss/11487.md; grep -rn -A25 "@use .*with\|@forward .*with" CHANGELOG.md; git log --oneline -S"@use" -- tests src | head; git log --oneline -8 -- src/language-css/printer-postcss.js
~~~

**Result 6**

~~~
exit code 0, 2.6s
          iNextNode &&
          iNextNode.type !== "value-comment"
        ) {
          continue;
        }

        // Ignore escaped `/`
        if (
          iPrevNode &&
          iPrevNode.value &&
          iPrevNode.value.indexOf("\\") === iPrevNode.value.length - 1 &&
          iNode.type === "value-operator" &&
          iNode.value === "/"
        ) {
          continue;
        }

        // Ignore `\` (i.e. `$variable: \@small;`)
        if (iNode.value === "\\") {
          continue;
        }

        // Ignore `$$` (i.e. `background-color: $$(style)Color;`)
        if (isPostcssSimpleVarNode(iNode, iNextNode)) {
          continue;
        }

        // Ignore spaces after `#` and after `{` and before `}` in SCSS interpolation (i.e. `#{variable}`)
        if (
          isHashNode(iNode) ||
          isLeftCurlyBraceNode(iNode) ||
          isRightCurlyBraceNode(iNextNode) ||
          (isLeftCurlyBraceNode(iNextNode) && hasEmptyRawBefore(iNextNode)) ||
          (isRightCurlyBraceNode(iNode) && hasEmptyRawBefore(iNextNode))
        ) {
          continue;
        }

        // Ignore css variables and interpolation in SCSS (i.e. `--#{$var}`)
        if (iNode.value === "--" && isHashNode(iNextNode)) {
          continue;
        }

        // Formatting math operations
        const isMathOperator = isMathOperatorNode(iNode);
        const isNextMathOperator = isMathOperatorNode(iNextNode);

        // Print spaces before and after math operators beside SCSS interpolation as is
        // (i.e. `#{$var}+5`, `#{$var} +5`, `#{$var}+ 5`, `#{$var} + 5`)
        // (i.e. `5+#{$var}`, `5 +#{$var}`, `5+ #{$var}`, `5 + #{$var}`)
        if (
          ((isMathOperator && isHashNode(iNextNode)) ||
            (isNextMathOperator && isRightCurlyBraceNode(iNode))) &&
          hasEmptyRawBefore(iNextNode)
        ) {
          continue;
        }

        // absolute paths are only parsed as one token if they are part of url(/abs/path) call
        // but if you have custom -fb-url(/abs/path/) then it is parsed as "division /" and rest
        // of the path. We don't want to put a space after that first division in this case.
        if (!iPrevNode && isDivisionNode(iNode)) {
          continue;
        }

        // Print spaces before and after addition and subtraction math operators as is in `calc` function
        // due to the fact that it is not valid syntax
        // (i.e. `calc(1px+1px)`, `calc(1px+ 1px)`, `calc(1px +1px)`, `calc(1px + 1px)`)
        if (
          insideValueFunctionNode(path, "calc") &&
          (isAdditionNode(iNode) ||
tests/format/scss/quotes/quotes.scss:1:@use "library";
tests/format/scss/quotes/quotes.scss-2-
tests/format/scss/quotes/quotes.scss:3:@use "library" with (
tests/format/scss/quotes/quotes.scss-4-  $black: #222,
tests/format/scss/quotes/quotes.scss-5-  $border-radius: 0.1rem
tests/format/scss/quotes/quotes.scss-6-  $font-family: "Helvetica, sans-serif"
tests/format/scss/quotes/quotes.scss-7-);
tests/format/scss/quotes/quotes.scss-8-
tests/format/scss/quotes/quotes.scss:9:@use "library" as *;
tests/format/scss/quotes/quotes.scss-10-
tests/format/scss/quotes/quotes.scss:11:@use "library" as f;
tests/format/scss/quotes/quotes.scss-12-
tests/format/scss/quotes/quotes.scss:13:@use "sass:map";
tests/format/scss/quotes/quotes.scss-14-
tests/format/scss/quotes/quotes.scss:15:@forward "library";
tests/format/scss/quotes/quotes.scss-16-
tests/format/scss/quotes/quotes.scss:17:@forward "library" show border, $border-color;
tests/format/scss/quotes/quotes.scss-18-
tests/format/scss/quotes/quotes.scss:19:@forward "library" hide gradient;
tests/format/scss/quotes/quotes.scss-20-
tests/format/scss/quotes/quotes.scss:21:@forward "library" as btn-*;
tests/format/scss/quotes/quotes.scss-22-
tests/format/scss/quotes/quotes.scss:23:@forward "library" as btn*;
--
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-7-singleQuote: true
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-8-                                                                                | printWidth
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-9-=====================================input======================================
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:10:@use "library";
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-11-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:12:@use "library" with (
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-13-  $black: #222,
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-14-  $border-radius: 0.1rem
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-15-  $font-family: "Helvetica, sans-serif"
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-16-);
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-17-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:18:@use "library" as *;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-19-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:20:@use "library" as f;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-21-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:22:@use "sass:map";
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-23-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:24:@forward "library";
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-25-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:26:@forward "library" show border, $border-color;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-27-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:28:@forward "library" hide gradient;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-29-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:30:@forward "library" as btn-*;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-31-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:32:@forward "library" as btn*;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-33-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-34-=====================================output=====================================
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:35:@use 'library';
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-36-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:37:@use 'library' with
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-38-  ($black: #222, $border-radius: 0.1rem $font-family: 'Helvetica, sans-serif');
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-39-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:40:@use 'library' as *;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-41-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:42:@use 'library' as f;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-43-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:44:@use 'sass:map';
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-45-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:46:@forward 'library';
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-47-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:48:@forward 'library' show border, $border-color;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-49-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:50:@forward 'library' hide gradient;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-51-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:52:@forward 'library' as btn-*;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-53-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:54:@forward 'library' as btn*;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-55-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-56-================================================================================
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-57-`;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-58-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-59-exports[`quotes.scss format 1`] = `
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-60-====================================options=====================================
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-61-parsers: ["scss"]
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-62-printWidth: 80
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-63-                                                                                | printWidth
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-64-=====================================input======================================
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:65:@use "library";
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-66-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:67:@use "library" with (
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-68-  $black: #222,
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-69-  $border-radius: 0.1rem
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-70-  $font-family: "Helvetica, sans-serif"
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-71-);
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-72-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:73:@use "library" as *;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-74-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:75:@use "library" as f;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-76-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:77:@use "sass:map";
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-78-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:79:@forward "library";
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-80-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:81:@forward "library" show border, $border-color;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-82-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:83:@forward "library" hide gradient;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-84-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:85:@forward "library" as btn-*;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-86-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:87:@forward "library" as btn*;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-88-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-89-=====================================output=====================================
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:90:@use "library";
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-91-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:92:@use "library" with
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-93-  ($black: #222, $border-radius: 0.1rem $font-family: "Helvetica, sans-serif");
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-94-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:95:@use "library" as *;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-96-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:97:@use "library" as f;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-98-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:99:@use "sass:map";
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-100-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:101:@forward "library";
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-102-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:103:@forward "library" show border, $border-color;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-104-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:105:@forward "library" hide gradient;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-106-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:107:@forward "library" as btn-*;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-108-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap:109:@forward "library" as btn*;
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-110-
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-111-================================================================================
tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap-112-`;
tests/format/scss:
case
comments
map
no-semicolon
parens
quotes
scss
trailing-comma
variables
yaml

tests/format/scss/map:
__snapshots__
jsfmt.spec.js
key-values.scss
keys.scss

tests/format/scss/quotes:
__snapshots__
jsfmt.spec.js
quotes.scss
run_spec(__dirname, ["scss"], { trailingComma: "none" });
run_spec(__dirname, ["scss"]);
run_spec(__dirname, ["scss"]);
run_spec(__dirname, ["scss"], { singleQuote: true });
#### Fix wildcard syntax in `@forward` (#11482) (#11487 by @niksy)

<!-- prettier-ignore -->
```scss
// Input
@forward "library" as btn-*;

// Prettier stable
@forward "library" as btn- *;

// Prettier main
@forward "library" as btn-*;
```
1c4da1e44 Consistently quote Sass modules strings (#11461)
59b5eb4e1 Fix wildcard syntax in `@forward` (#11482) (#11487)
894f841fb Style: Enforce extensions (#11227)
9b7ba8a42 Style: Use `dotAll` regexp (#10864)
383f62294 Style: Remove useless flags (#10861)
7cc52da14 Simplified `printGenerically` (#10557)
230428f34 Add `consistent-negative-index-access` rule (#10569)
863eb079d Forbid `AstPath.call` without name (#10541)
07b30645e style: Add new ESLint rule `no-empty-string-for-ifbreak` (#10172)

~~~

#### 7. bash

~~~
cat > /tmp/a.scss <<'E'
@use "@fylgja/base" with (
    $family-main: (
        Rubik,
        Roboto,
        system-ui,
        sans-serif,
    ),
    $font-weight: 350,
    $h1-font-weight: 500,
    $h2-font-weight: 500,
    $h3-font-weight: 500
);
@use "library" with ($black: #222, $border-radius: 0.1rem);
@use "library" with ($black: #222);
@use "library" as lib with ($black: #222, $border-radius: 0.1rem $font-family: "Helvetica, sans-serif");
@use "library" with ($map: (key: value, other: (a: b)), $z: 1);
@use "library" with ($black: #222, $border-radius: 0.1rem,);
@forward "library" with ($black: #222 !default, $border-radius: 0.1rem !default);
@forward "library" as btn-* with ($black: #222 !default, $border-radius: 0.1rem !default, $font-family: "Helvetica, sans-serif" !default);
@forward "library" hide a, $b;
@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa, $bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, $cccccccccccccccccccc;
@use "library" with();
@use "library" with($black: #222, $b: 1);
@use "library" with (
  // comment
  $black: #222, // other
  $b: map-get($a, b)
);
@include foo($a: 1, $b: (1,2));
E
node bin/prettier.js /tmp/a.scss; for c in all none; do echo == $c; node bin/prettier.js --trailing-comma $c /tmp/a.scss | head -30; done; ls bin; grep -n '"scripts"' -A25 package.json
~~~

**Result 7**

~~~
exit code 0, 4.9s
[error] ../tmp/a.scss: TypeError: Cannot read properties of undefined (reading 'type')
[error]     at Object.genericPrint [as print] (/testbed/src/language-css/printer-postcss.js:558:21)
[error]     at callPluginPrintFunction (/testbed/src/main/ast-to-doc.js:133:21)
[error]     at mainPrintInternal (/testbed/src/main/ast-to-doc.js:76:17)
[error]     at mainPrint (/testbed/src/main/ast-to-doc.js:56:14)
[error]     at /testbed/src/language-css/printer-postcss.js:885:33
[error]     at /testbed/src/common/ast-path.js:108:23
[error]     at AstPath.each (/testbed/src/common/ast-path.js:95:7)
[error]     at AstPath.map (/testbed/src/common/ast-path.js:107:10)
[error]     at Object.genericPrint [as print] (/testbed/src/language-css/printer-postcss.js:883:20)
[error]     at callPluginPrintFunction (/testbed/src/main/ast-to-doc.js:133:21)
== all
[error] ../tmp/a.scss: TypeError: Cannot read properties of undefined (reading 'type')
[error]     at Object.genericPrint [as print] (/testbed/src/language-css/printer-postcss.js:558:21)
[error]     at callPluginPrintFunction (/testbed/src/main/ast-to-doc.js:133:21)
[error]     at mainPrintInternal (/testbed/src/main/ast-to-doc.js:76:17)
[error]     at mainPrint (/testbed/src/main/ast-to-doc.js:56:14)
[error]     at /testbed/src/language-css/printer-postcss.js:885:33
[error]     at /testbed/src/common/ast-path.js:108:23
[error]     at AstPath.each (/testbed/src/common/ast-path.js:95:7)
[error]     at AstPath.map (/testbed/src/common/ast-path.js:107:10)
[error]     at Object.genericPrint [as print] (/testbed/src/language-css/printer-postcss.js:883:20)
[error]     at callPluginPrintFunction (/testbed/src/main/ast-to-doc.js:133:21)
== none
[error] ../tmp/a.scss: TypeError: Cannot read properties of undefined (reading 'type')
[error]     at Object.genericPrint [as print] (/testbed/src/language-css/printer-postcss.js:558:21)
[error]     at callPluginPrintFunction (/testbed/src/main/ast-to-doc.js:133:21)
[error]     at mainPrintInternal (/testbed/src/main/ast-to-doc.js:76:17)
[error]     at mainPrint (/testbed/src/main/ast-to-doc.js:56:14)
[error]     at /testbed/src/language-css/printer-postcss.js:885:33
[error]     at /testbed/src/common/ast-path.js:108:23
[error]     at AstPath.each (/testbed/src/common/ast-path.js:95:7)
[error]     at AstPath.map (/testbed/src/common/ast-path.js:107:10)
[error]     at Object.genericPrint [as print] (/testbed/src/language-css/printer-postcss.js:883:20)
[error]     at callPluginPrintFunction (/testbed/src/main/ast-to-doc.js:133:21)
prettier.js
141:  "scripts": {
142-    "prepublishOnly": "echo \"Error: must publish from dist/\" && exit 1",
143-    "prepare-release": "yarn && yarn build && yarn test:dist",
144-    "test": "jest",
145-    "test:dev-package": "cross-env INSTALL_PACKAGE=1 jest",
146-    "test:dist": "cross-env NODE_ENV=production jest",
147-    "test:dist-standalone": "cross-env NODE_ENV=production TEST_STANDALONE=1 jest",
148-    "test:integration": "jest tests/integration",
149-    "perf:repeat": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
150-    "perf:repeat-inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
151-    "perf:benchmark": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-benchmark --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
152-    "lint": "echo noop",
153-    "lint:typecheck": "tsc",
154-    "lint:eslint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
155-    "lint:changelog": "node ./scripts/lint-changelog.mjs",
156-    "lint:prettier": "prettier . \"!test*\" --check",
157-    "lint:dist": "eslint --no-eslintrc --no-ignore --no-inline-config --config=./scripts/bundle-eslint-config.js \"dist/!(bin-prettier|index|third-party).js\"",
158-    "lint:spellcheck": "cspell --no-progress --relative",
159-    "lint:deps": "node ./scripts/check-deps.mjs",
160-    "lint:actionlint": "node-actionlint",
161-    "fix": "run-s fix:eslint fix:prettier",
162-    "fix:eslint": "yarn lint:eslint --fix",
163-    "fix:prettier": "yarn lint:prettier --write",
164-    "build": "node --max-old-space-size=3072 ./scripts/build/build.mjs",
165-    "build:website": "node ./scripts/build-website.mjs"
166-  },

~~~

**Assistant**

~~~
`@forward … with (…)` crashes on this branch, so that is part of the same family. I'll check each form separately.
~~~

#### 8. bash

~~~
cat > /tmp/run.js <<'E'
const p=require("/testbed/index.js");const fs=require("fs");
for(const s of fs.readFileSync(process.argv[2],"utf8").split("\n---\n")){
 for (const parser of (process.argv[3]||"scss").split(",")){
 let o;try{o=p.format(s,{parser});const o2=p.format(o,{parser});if(o2!==o)o+="!!NOT IDEMPOTENT\n"+o2}catch(e){o="ERR "+e.message+"\n"}
 console.log(o)}}
E
cat > /tmp/a.txt <<'E'
@use "@fylgja/base" with (
    $family-main: (
        Rubik,
        Roboto,
        system-ui,
        sans-serif,
    ),
    $font-weight: 350,
    $h1-font-weight: 500,
    $h2-font-weight: 500,
    $h3-font-weight: 500
);
---
@use "library" with ($black: #222, $border-radius: 0.1rem);
---
@use "library" with ($black: #222);
---
@use "library" as lib with ($black: #222, $border-radius: 0.1rem $font-family: "Helvetica, sans-serif");
---
@use "library" as * with ($black: #222, $border-radius: 0.1rem);
---
@use "library" with ($map: (key: value, other: (a: b)), $z: 1);
---
@use "library" with ($black: #222, $border-radius: 0.1rem,);
---
@forward "library" with ($black: #222 !default, $border-radius: 0.1rem !default);
---
@forward "library" as btn-* with ($black: #222 !default, $border-radius: 0.1rem !default, $font-family: "Helvetica, sans-serif" !default);
---
@forward "library" hide a, $b;
---
@forward "library" show a, $b with ($black: #222 !default, $c: 1);
---
@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa, $bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, $cccccccccccccccccccc;
---
@use "library" with ();
---
@use "library" with();
---
@use "library" with($black: #222, $b: 1);
---
@use "library" with (
  // comment
  $black: #222, // other
  /* block */
  $b: map-get($a, b)
);
---
@use "library" with (
  $b: 1,
  $black: #222 // other
);
---
@use "library" with ($a: fn((k: v)), $b: $x + 1, $c: (1 2 3), $d: "#{$x}");
---
@include foo($a: 1, $b: (1,2));
---
@at-root (with: rule) { a {b:c} }
---
@use
  "library"
  with
  ($a: 1);
---
$map: (a: b);
---
$with: a with (c: d);
E
node /tmp/run.js /tmp/a.txt
~~~

#### 9. bash

~~~
sed -n 180,270p src/language-css/printer-postcss.js; git log --stat -3 --format='%h %s' -- tests/format/scss | cat; ls tests/format/less | head -40; cat tests/format/scss/comments/jsfmt.spec.js; sed -n 1,45p src/language-css/utils.js
~~~

**Result 8**

~~~
exit code 0, 2.0s
@use "@fylgja/base" with
  (
    $family-main: (
      Rubik,
      Roboto,
      system-ui,
      sans-serif,
    ),
    $font-weight: 350,
    $h1-font-weight: 500,
    $h2-font-weight: 500,
    $h3-font-weight: 500
  );

@use "library" with ($black: #222, $border-radius: 0.1rem);

@use "library" with ($black: #222);

@use "library" as lib with
  ($black: #222, $border-radius: 0.1rem $font-family: "Helvetica, sans-serif");

@use "library" as * with ($black: #222, $border-radius: 0.1rem);

@use "library" with
  (
    $map: (
      key: value,
      other: (
        a: b,
      ),
    ),
    $z: 1
  );

@use "library" with ($black: #222, $border-radius: 0.1rem);

ERR Cannot read properties of undefined (reading 'type')

ERR Cannot read properties of undefined (reading 'type')

@forward "library" hide a, $b;

ERR Cannot read properties of undefined (reading 'type')

@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa,
  $bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, $cccccccccccccccccccc;

@use "library" with ();

@use "library" with();

@use "library" with($black: #222, $b: 1);

@use "library" with
  (
    // comment
    $black: #222,
    // other
    /* block */ $b: map-get($a, b)
  );

@use "library" with
  (
    $b: 1,
    $black: #222 // other
  );

@use "library" with
  (
    $a:
      fn(
        (
          k: v,
        )
      ),
    $b: $x + 1,
    $c: (
      1 2 3,
    ),
    $d: "#{$x}"
  );

@include foo(
  $a: 1,
  $b: (
    1,
    2,
  )
);

@at-root (with: rule) {
  a {
    b: c;
  }
}

@use "library" with ($a: 1);

$map: (
  a: b,
);

$with: a with
  (
    c: d,
  );


~~~

**Result 9**

~~~
exit code 0, 0.4s
              " {",
              indent([softline, printNodeSequence(path, options, print)]),
              softline,
              "}",
            ]
          : isTemplatePropNode(node) &&
            !parentNode.raws.semicolon &&
            options.originalText[locEnd(node) - 1] !== ";"
          ? ""
          : options.__isHTMLStyleAttribute && isLastNode(path, node)
          ? ifBreak(";")
          : ";",
      ];
    }
    case "css-atrule": {
      const parentNode = path.getParentNode();
      const isTemplatePlaceholderNodeWithoutSemiColon =
        isTemplatePlaceholderNode(node) &&
        !parentNode.raws.semicolon &&
        options.originalText[locEnd(node) - 1] !== ";";

      if (isLessParser(options)) {
        if (node.mixin) {
          return [
            print("selector"),
            node.important ? " !important" : "",
            isTemplatePlaceholderNodeWithoutSemiColon ? "" : ";",
          ];
        }

        if (node.function) {
          return [
            node.name,
            print("params"),
            isTemplatePlaceholderNodeWithoutSemiColon ? "" : ";",
          ];
        }

        if (node.variable) {
          return [
            "@",
            node.name,
            ": ",
            node.value ? print("value") : "",
            node.raws.between.trim() ? node.raws.between.trim() + " " : "",
            node.nodes
              ? [
                  "{",
                  indent([
                    node.nodes.length > 0 ? softline : "",
                    printNodeSequence(path, options, print),
                  ]),
                  softline,
                  "}",
                ]
              : "",
            isTemplatePlaceholderNodeWithoutSemiColon ? "" : ";",
          ];
        }
      }

      return [
        "@",
        // If a Less file ends up being parsed with the SCSS parser, Less
        // variable declarations will be parsed as at-rules with names ending
        // with a colon, so keep the original case then.
        isDetachedRulesetCallNode(node) || node.name.endsWith(":")
          ? node.name
          : maybeToLowerCase(node.name),
        node.params
          ? [
              isDetachedRulesetCallNode(node)
                ? ""
                : isTemplatePlaceholderNode(node)
                ? node.raws.afterName === ""
                  ? ""
                  : node.name.endsWith(":")
                  ? " "
                  : /^\s*\n\s*\n/.test(node.raws.afterName)
                  ? [hardline, hardline]
                  : /^\s*\n/.test(node.raws.afterName)
                  ? hardline
                  : " "
                : " ",
              print("params"),
            ]
          : "",
        node.selector ? indent([" ", print("selector")]) : "",
        node.value
          ? group([
              " ",
59b5eb4e1 Fix wildcard syntax in `@forward` (#11482) (#11487)

 tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap | 12 ++++++++++--
 tests/format/scss/quotes/quotes.scss                      |  2 ++
 2 files changed, 12 insertions(+), 2 deletions(-)
1c4da1e44 Consistently quote Sass modules strings (#11461)

 .../scss/quotes/__snapshots__/jsfmt.spec.js.snap   | 104 +++++++++++++++++++++
 tests/format/scss/quotes/jsfmt.spec.js             |   2 +
 tests/format/scss/quotes/quotes.scss               |  21 +++++
 3 files changed, 127 insertions(+)
ece93681f Restructure test files (#10415)

 .../scss/case/__snapshots__/jsfmt.spec.js.snap     |  318 ++
 tests/format/scss/case/case.scss                   |  147 +
 tests/format/scss/case/jsfmt.spec.js               |    1 +
 tests/format/scss/comments/CRLF.scss               |   40 +
 .../scss/comments/__snapshots__/jsfmt.spec.js.snap |  736 +++
 tests/format/scss/comments/at-rule.scss            |   12 +
 tests/format/scss/comments/between-decl.scss       |   69 +
 tests/format/scss/comments/bug.scss                |   12 +
 .../comments/if-eslit-at-rule-decloration.scss     |   11 +
 tests/format/scss/comments/in-value.scss           |   14 +
 tests/format/scss/comments/jsfmt.spec.js           |    1 +
 tests/format/scss/comments/lists.scss              |    8 +
 tests/format/scss/comments/maps.scss               |    4 +
 tests/format/scss/comments/mixed-2.scss            |    6 +
 tests/format/scss/comments/mixed-block.scss        |    9 +
 tests/format/scss/comments/mixed.scss              |    9 +
 tests/format/scss/comments/prettier-ignore.scss    |    6 +
 tests/format/scss/comments/selectors.scss          |   62 +
 .../format/scss/comments/trailing_star_slash.scss  |    4 +
 .../format/scss/comments/variable-declaration.scss |   14 +
 .../scss/map/__snapshots__/jsfmt.spec.js.snap      |  261 ++
 tests/format/scss/map/jsfmt.spec.js                |    2 +
 tests/format/scss/map/key-values.scss              |   12 +
 tests/format/scss/map/keys.scss                    |   12 +
 .../no-semicolon/__snapshots__/jsfmt.spec.js.snap  |   69 +
 tests/format/scss/no-semicolon/include-2.scss      |    7 +
 tests/format/scss/no-semicolon/include.scss        |    7 +
 tests/format/scss/no-semicolon/jsfmt.spec.js       |    1 +
 tests/format/scss/no-semicolon/url.scss            |    2 +
 .../scss/parens/__snapshots__/jsfmt.spec.js.snap   |  510 +++
 tests/format/scss/parens/jsfmt.spec.js             |    1 +
 tests/format/scss/parens/parens.scss               |  294 ++
 .../scss/scss/__snapshots__/jsfmt.spec.js.snap     | 4736 ++++++++++++++++++++
 tests/format/scss/scss/arbitrary-arguments.scss    |   41 +
 tests/format/scss/scss/comments.scss               |   12 +
 tests/format/scss/scss/directives.scss             |    4 +
 tests/format/scss/scss/function-in-url.scss        |   11 +
 tests/format/scss/scss/import_comma.scss           |    1 +
 tests/format/scss/scss/jsfmt.spec.js               |    2 +
 tests/format/scss/scss/scss.scss                   | 1086 +++++
 tests/format/scss/scss/string-concatanation.scss   |    7 +
 .../__snapshots__/jsfmt.spec.js.snap               |  587 +++
 tests/format/scss/trailing-comma/at-rules.scss     |   33 +
 tests/format/scss/trailing-comma/declaration.scss  |    3 +
 tests/format/scss/trailing-comma/jsfmt.spec.js     |    2 +
 tests/format/scss/trailing-comma/list.scss         |   48 +
 tests/format/scss/trailing-comma/map.scss          |   11 +
 .../format/scss/trailing-comma/selector_list.scss  |   10 +
 tests/format/scss/trailing-comma/variable.scss     |    3 +
 .../variables/__snapshots__/jsfmt.spec.js.snap     |   39 +
 tests/format/scss/variables/jsfmt.spec.js          |    1 +
 tests/format/scss/variables/variables.scss         |   13 +
 .../scss/yaml/__snapshots__/jsfmt.spec.js.snap     |   29 +
 tests/format/scss/yaml/jsfmt.spec.js               |    1 +
 tests/format/scss/yaml/yaml.scss                   |    8 +
 55 files changed, 9349 insertions(+)
case
comments
empty
function-selector
important
less
no-semicolon
parens
yaml
run_spec(__dirname, ["scss"]);
"use strict";

const { isNonEmptyArray } = require("../common/util.js");
const colorAdjusterFunctions = new Set([
  "red",
  "green",
  "blue",
  "alpha",
  "a",
  "rgb",
  "hue",
  "h",
  "saturation",
  "s",
  "lightness",
  "l",
  "whiteness",
  "w",
  "blackness",
  "b",
  "tint",
  "shade",
  "blend",
  "blenda",
  "contrast",
  "hsl",
  "hsla",
  "hwb",
  "hwba",
]);
const moduleRuleNames = new Set(["import", "use", "forward"]);

function getAncestorCounter(path, typeOrTypes) {
  const types = Array.isArray(typeOrTypes) ? typeOrTypes : [typeOrTypes];

  let counter = -1;
  let ancestorNode;

  while ((ancestorNode = path.getParentNode(++counter))) {
    if (types.includes(ancestorNode.type)) {
      return counter;
    }
  }

  return -1;

~~~

**Solver note**

~~~
The paren group after `with` is breaking inside an indented fill, and `@forward` crashes on unguarded neighbour reads. I'm writing the tests first, with hand-made snapshots that break SCSS-style key/value lists one entry per line.


~~~

#### 10. create

~~~
{
 "path": "tests/format/scss/configuration/jsfmt.spec.js",
 "content": "run_spec(__dirname, [\"scss\"]);\n"
}
~~~

**Result 10**

~~~
Created tests/format/scss/configuration/jsfmt.spec.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "tests/format/scss/configuration/use.scss",
 "content": "@use \"@fylgja/base\" with (\n    $family-main: (\n        Rubik,\n        Roboto,\n        system-ui,\n        sans-serif,\n    ),\n    $font-weight: 350,\n    $h1-font-weight: 500,\n    $h2-font-weight: 500,\n    $h3-font-weight: 500\n);\n\n@use \"library\" with ($black: #222);\n\n@use \"library\" with ($black: #222, $border-radius: 0.1rem,);\n\n@use \"library\" as lib with ($black: #222, $map: (key: value, other: (a: b)));\n\n@use \"library\" as * with\n  ($black: #222);\n\n@use \"library\" with($black: #222, $border-radius: 0.1rem);\n\n@use \"library\" with (\n  // comment\n  $black: #222,\n  $border-radius: 0.1rem // last\n);\n\n@use \"library\" with ();\n\n@use \"library\" as lib;\n"
}
~~~

**Result 11**

~~~
Created tests/format/scss/configuration/use.scss. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "tests/format/scss/configuration/forward.scss",
 "content": "@forward \"library\" with ($black: #222 !default, $border-radius: 0.1rem !default);\n\n@forward \"library\" as btn-* with ($black: #222 !default);\n\n@forward \"library\" hide gradient with ($black: #222);\n\n@forward \"library\" show border, $border-color with ($black: #222, $list: (a, b));\n\n@forward \"library\" with ();\n\n@forward \"library\" as btn;\n\n@forward \"library\" show border, $border-color;\n"
}
~~~

**Result 12**

~~~
Created tests/format/scss/configuration/forward.scss. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "tests/format/scss/configuration/__snapshots__/jsfmt.spec.js.snap",
 "content": "// Jest Snapshot v1, https://goo.gl/fbAQLP\n\nexports[`forward.scss format 1`] = `\n====================================options=====================================\nparsers: [\"scss\"]\nprintWidth: 80\n                                                                                | printWidth\n=====================================input======================================\n@forward \"library\" with ($black: #222 !default, $border-radius: 0.1rem !default);\n\n@forward \"library\" as btn-* with ($black: #222 !default);\n\n@forward \"library\" hide gradient with ($black: #222);\n\n@forward \"library\" show border, $border-color with ($black: #222, $list: (a, b));\n\n@forward \"library\" with ();\n\n@forward \"library\" as btn;\n\n@forward \"library\" show border, $border-color;\n\n=====================================output=====================================\n@forward \"library\" with (\n  $black: #222 !default,\n  $border-radius: 0.1rem !default\n);\n\n@forward \"library\" as btn-* with (\n  $black: #222 !default\n);\n\n@forward \"library\" hide gradient with (\n  $black: #222\n);\n\n@forward \"library\" show border, $border-color with (\n  $black: #222,\n  $list: (\n    a,\n    b,\n  )\n);\n\n@forward \"library\" with ();\n\n@forward \"library\" as btn;\n\n@forward \"library\" show border, $border-color;\n\n================================================================================\n`;\n\nexports[`use.scss format 1`] = `\n====================================options=====================================\nparsers: [\"scss\"]\nprintWidth: 80\n                                                                                | printWidth\n=====================================input======================================\n@use \"@fylgja/base\" with (\n    $family-main: (\n        Rubik,\n        Roboto,\n        system-ui,\n        sans-serif,\n    ),\n    $font-weight: 350,\n    $h1-font-weight: 500,\n    $h2-font-weight: 500,\n    $h3-font-weight: 500\n);\n\n@use \"library\" with ($black: #222);\n\n@use \"library\" with ($black: #222, $border-radius: 0.1rem,);\n\n@use \"library\" as lib with ($black: #222, $map: (key: value, other: (a: b)));\n\n@use \"library\" as * with\n  ($black: #222);\n\n@use \"library\" with($black: #222, $border-radius: 0.1rem);\n\n@use \"library\" with (\n  // comment\n  $black: #222,\n  $border-radius: 0.1rem // last\n);\n\n@use \"library\" with ();\n\n@use \"library\" as lib;\n\n=====================================output=====================================\n@use \"@fylgja/base\" with (\n  $family-main: (\n    Rubik,\n    Roboto,\n    system-ui,\n    sans-serif,\n  ),\n  $font-weight: 350,\n  $h1-font-weight: 500,\n  $h2-font-weight: 500,\n  $h3-font-weight: 500\n);\n\n@use \"library\" with (\n  $black: #222\n);\n\n@use \"library\" with (\n  $black: #222,\n  $border-radius: 0.1rem\n);\n\n@use \"library\" as lib with (\n  $black: #222,\n  $map: (\n    key: value,\n    other: (\n      a: b,\n    ),\n  )\n);\n\n@use \"library\" as * with (\n  $black: #222\n);\n\n@use \"library\" with(\n  $black: #222,\n  $border-radius: 0.1rem\n);\n\n@use \"library\" with (\n  // comment\n  $black: #222,\n  $border-radius: 0.1rem // last\n);\n\n@use \"library\" with ();\n\n@use \"library\" as lib;\n\n================================================================================\n`;\n"
}
~~~

**Result 13**

~~~
Created tests/format/scss/configuration/__snapshots__/jsfmt.spec.js.snap. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap",
 "old": "@use 'library' with\n  ($black: #222, $border-radius: 0.1rem $font-family: 'Helvetica, sans-serif');",
 "new": "@use 'library' with (\n  $black: #222,\n  $border-radius: 0.1rem $font-family: 'Helvetica, sans-serif'\n);"
}
~~~

**Result 14**

~~~
Edited tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap",
 "old": "@use \"library\" with\n  ($black: #222, $border-radius: 0.1rem $font-family: \"Helvetica, sans-serif\");",
 "new": "@use \"library\" with (\n  $black: #222,\n  $border-radius: 0.1rem $font-family: \"Helvetica, sans-serif\"\n);"
}
~~~

#### 16. bash

~~~
npx jest --ci tests/format/scss/configuration tests/format/scss/quotes 2>&1 | head -150
~~~

**Result 15**

~~~
Edited tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 16**

~~~
exit code 0, 8.7s
FAIL tests/format/scss/configuration/jsfmt.spec.js
  ● Test suite failed to run

    TypeError: Cannot read properties of undefined (reading 'type')

      556 |           iNode.type === "value-word" &&
      557 |           iNode.value &&
    > 558 |           iPrevNode.type === "value-word" &&
          |                     ^
      559 |           iPrevNode.value === "as" &&
      560 |           iNextNode.type === "value-operator" &&
      561 |           iNextNode.value === "*"

      at Object.genericPrint [as print] (src/language-css/printer-postcss.js:558:21)
      at callPluginPrintFunction (src/main/ast-to-doc.js:133:21)
      at mainPrintInternal (src/main/ast-to-doc.js:76:17)
      at mainPrint (src/main/ast-to-doc.js:56:14)
      at src/language-css/printer-postcss.js:885:33
      at src/common/ast-path.js:108:23
      at AstPath.each (src/common/ast-path.js:95:7)
      at AstPath.map (src/common/ast-path.js:107:10)
      at Object.genericPrint [as print] (src/language-css/printer-postcss.js:883:20)
      at callPluginPrintFunction (src/main/ast-to-doc.js:133:21)

FAIL tests/format/scss/quotes/jsfmt.spec.js
  ● quotes.scss › format

    expect(received).toMatchSnapshot()

    Snapshot name: `quotes.scss format 1`

    - Snapshot  - 4
    + Received  + 2

    @@ -28,14 +28,12 @@
      @forward "library" as btn*;

      =====================================output=====================================
      @use "library";

    - @use "library" with (
    -   $black: #222,
    -   $border-radius: 0.1rem $font-family: "Helvetica, sans-serif"
    - );
    + @use "library" with
    +   ($black: #222, $border-radius: 0.1rem $font-family: "Helvetica, sans-serif");

      @use "library" as *;

      @use "library" as f;
      ↵

      283 |         CURSOR_PLACEHOLDER,
      284 |       })
    > 285 |     ).toMatchSnapshot();
          |       ^
      286 |   });
      287 |
      288 |   if (!FULL_TEST) {

      at Object.<anonymous> (tests/config/format-test.js:285:7)

  ● quotes.scss - {"singleQuote":true} › format

    expect(received).toMatchSnapshot()

    Snapshot name: `quotes.scss - {"singleQuote":true} format 1`

    - Snapshot  - 4
    + Received  + 2

    @@ -29,14 +29,12 @@
      @forward "library" as btn*;

      =====================================output=====================================
      @use 'library';

    - @use 'library' with (
    -   $black: #222,
    -   $border-radius: 0.1rem $font-family: 'Helvetica, sans-serif'
    - );
    + @use 'library' with
    +   ($black: #222, $border-radius: 0.1rem $font-family: 'Helvetica, sans-serif');

      @use 'library' as *;

      @use 'library' as f;
      ↵

      283 |         CURSOR_PLACEHOLDER,
      284 |       })
    > 285 |     ).toMatchSnapshot();
          |       ^
      286 |   });
      287 |
      288 |   if (!FULL_TEST) {

      at Object.<anonymous> (tests/config/format-test.js:285:7)

 › 2 snapshots failed.
Snapshot Summary
 › 2 snapshots failed from 1 test suite. Inspect your code changes or run `npm run npx -- -u` to update them.

Test Suites: 2 failed, 2 total
Tests:       2 failed, 2 total
Snapshots:   2 failed, 2 total
Time:        2.918 s
Ran all test suites matching /tests\/format\/scss\/configuration|tests\/format\/scss\/quotes/i.

~~~

**Assistant**

~~~
These fail for the issue's reason, plus the crash. Now the fix.
~~~

#### 17. edit

~~~
{
 "path": "src/language-css/utils.js",
 "old": "function isInlineValueCommentNode(node) {",
 "new": "// Keyword before the configuration of a module (i.e. `with` in `@use \"library\" with ($a: 1)`)\nfunction isModuleConfigurationKeywordNode(path, node) {\n  return (\n    Boolean(node) &&\n    [\"value-word\", \"value-func\"].includes(node.type) &&\n    node.value === \"with\" &&\n    insideAtRuleNode(path, [\"use\", \"forward\"])\n  );\n}\n\n// Configuration of a module (i.e. `($a: 1)` in `@use \"library\" with ($a: 1)`)\nfunction isModuleConfigurationNode(path) {\n  const node = path.getValue();\n  const parentNode = path.getParentNode();\n\n  // Ignore empty configuration (i.e. `@use \"library\" with ()`)\n  if (!node.open || node.groups.length === 0) {\n    return false;\n  }\n\n  // Ignore everything nested inside of parens\n  const parenGroupAncestorNode = getAncestorNode(path, \"value-paren_group\");\n  if (parenGroupAncestorNode && parenGroupAncestorNode.open) {\n    return false;\n  }\n\n  // `with(` is parsed as function\n  const keywordNode =\n    parentNode.type === \"value-comma_group\"\n      ? parentNode.groups[parentNode.groups.indexOf(node) - 1]\n      : parentNode;\n\n  return isModuleConfigurationKeywordNode(path, keywordNode);\n}\n\nfunction isInlineValueCommentNode(node) {"
}
~~~

**Result 17**

~~~
Edited src/language-css/utils.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/language-css/utils.js",
 "old": "  isSCSSMapItemNode,\n  isInlineValueCommentNode,",
 "new": "  isSCSSMapItemNode,\n  isModuleConfigurationKeywordNode,\n  isModuleConfigurationNode,\n  isInlineValueCommentNode,"
}
~~~

**Result 18**

~~~
Edited src/language-css/utils.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/language-css/printer-postcss.js",
 "old": "  isSCSSMapItemNode,\n  isInlineValueCommentNode,",
 "new": "  isSCSSMapItemNode,\n  isModuleConfigurationKeywordNode,\n  isModuleConfigurationNode,\n  isInlineValueCommentNode,"
}
~~~

**Result 19**

~~~
Edited src/language-css/printer-postcss.js (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/language-css/printer-postcss.js",
 "old": "        // Ignore SCSS @forward wildcard suffix\n        if (\n          insideAtRuleNode(path, \"forward\") &&\n          iNode.type === \"value-word\" &&\n          iNode.value &&\n          iPrevNode.type === \"value-word\" &&\n          iPrevNode.value === \"as\" &&\n          iNextNode.type === \"value-operator\" &&\n          iNextNode.value === \"*\"\n        ) {\n          continue;\n        }\n\n        // Ignore after latest node (i.e. before semicolon)\n        if (!iNextNode) {\n          continue;\n        }\n",
 "new": "        // Ignore after latest node (i.e. before semicolon)\n        if (!iNextNode) {\n          continue;\n        }\n\n        // Ignore SCSS @forward wildcard suffix\n        if (\n          insideAtRuleNode(path, \"forward\") &&\n          iNode.type === \"value-word\" &&\n          iNode.value &&\n          iPrevNode &&\n          iPrevNode.type === \"value-word\" &&\n          iPrevNode.value === \"as\" &&\n          iNextNode.type === \"value-operator\" &&\n          iNextNode.value === \"*\"\n        ) {\n          continue;\n        }\n\n        // Keep the open paren of a module configuration on the line of `with`\n        if (\n          isModuleConfigurationKeywordNode(path, iNode) &&\n          iNextNode.type === \"value-paren_group\"\n        ) {\n          parts.push(\" \");\n          continue;\n        }\n"
}
~~~

**Result 20**

~~~
Edited src/language-css/printer-postcss.js (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/language-css/printer-postcss.js",
 "old": "      const isKey = isKeyInValuePairNode(node, parentNode);\n\n      const printed = group(",
 "new": "      const isKey = isKeyInValuePairNode(node, parentNode);\n      const isModuleConfiguration = isModuleConfigurationNode(path);\n\n      const printed = group("
}
~~~

**Result 21**

~~~
Edited src/language-css/printer-postcss.js (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/language-css/printer-postcss.js",
 "old": "          shouldBreak: isSCSSMapItem && !isKey,\n        }\n      );\n\n      return",
 "new": "          shouldBreak: isModuleConfiguration || (isSCSSMapItem && !isKey),\n        }\n      );\n\n      if (isModuleConfiguration) {\n        // The params are indented once, and once more when they contain a\n        // comma (i.e. `@forward \"library\" show a, $b with ($c: 1)`)\n        return getAncestorNode(path, \"value-paren_group\")\n          ? dedent(dedent(printed))\n          : dedent(printed);\n      }\n\n      return"
}
~~~

**Result 22**

~~~
Edited src/language-css/printer-postcss.js (1 replacement(s)).
~~~

#### 23. bash

~~~
{
 "command": "npx jest --ci tests/format/scss tests/format/less tests/format/css tests/format/vue tests/format/html tests/format/markdown 2>&1 | grep -v ^PASS | head -150; node /tmp/run.js /tmp/a.txt; cat > /tmp/b.txt <<'E'\n@forward \"library\" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa, $bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, $cccccccccccccccccccc with ($a: 1);\n---\n@use \"a/very/long/path/to/some/library/that/is/really/really/long/and/exceeds/the/limit\" as library with ($a: 1);\n---\n@use \"library\" with (\n  $a: 1,\n\n  // c\n\n  $b: 2\n);\n---\n@USE \"library\" with ($a: 1)\n---\n@import url(\"foo.css\") with (a: b);\nE\nnode /tmp/run.js /tmp/b.txt scss,less,css; cat .git/HEAD; ls tests/format/less/less | head -3",
 "timeout_s": 600
}
~~~

**Result 23**

~~~
exit code 0, 47.7s
FAIL tests/format/scss/configuration/jsfmt.spec.js
  ● forward.scss › format

    expect(received).toMatchSnapshot()

    Snapshot name: `forward.scss format 1`

    - Snapshot  - 1
    + Received  + 2

    @@ -29,11 +29,12 @@

      @forward "library" hide gradient with (
        $black: #222
      );

    - @forward "library" show border, $border-color with (
    + @forward "library" show border,
    +   $border-color with (
        $black: #222,
        $list: (
          a,
          b,
        )

      283 |         CURSOR_PLACEHOLDER,
      284 |       })
    > 285 |     ).toMatchSnapshot();
          |       ^
      286 |   });
      287 |
      288 |   if (!FULL_TEST) {

      at Object.<anonymous> (tests/config/format-test.js:285:7)

  ● use.scss › format

    expect(received).toMatchSnapshot()

    Snapshot name: `use.scss format 1`

    - Snapshot  - 1
    + Received  + 2

    @@ -72,11 +72,12 @@

      @use "library" as * with (
        $black: #222
      );

    - @use "library" with(
    + @use "library"
    +   with(
        $black: #222,
        $border-radius: 0.1rem
      );

      @use "library" with (

      283 |         CURSOR_PLACEHOLDER,
      284 |       })
    > 285 |     ).toMatchSnapshot();
          |       ^
      286 |   });
      287 |
      288 |   if (!FULL_TEST) {

      at Object.<anonymous> (tests/config/format-test.js:285:7)

 › 2 snapshots failed.
A worker process has failed to exit gracefully and has been force exited. This is likely caused by tests leaking due to improper teardown. Try running with --detectOpenHandles to find leaks.

Summary of all failing tests
FAIL tests/format/scss/configuration/jsfmt.spec.js
  ● forward.scss › format

    expect(received).toMatchSnapshot()

    Snapshot name: `forward.scss format 1`

    - Snapshot  - 1
    + Received  + 2

    @@ -29,11 +29,12 @@

      @forward "library" hide gradient with (
        $black: #222
      );

    - @forward "library" show border, $border-color with (
    + @forward "library" show border,
    +   $border-color with (
        $black: #222,
        $list: (
          a,
          b,
        )

      283 |         CURSOR_PLACEHOLDER,
      284 |       })
    > 285 |     ).toMatchSnapshot();
          |       ^
      286 |   });
      287 |
      288 |   if (!FULL_TEST) {

      at Object.<anonymous> (tests/config/format-test.js:285:7)

  ● use.scss › format

    expect(received).toMatchSnapshot()

    Snapshot name: `use.scss format 1`

    - Snapshot  - 1
    + Received  + 2

    @@ -72,11 +72,12 @@

      @use "library" as * with (
        $black: #222
      );

    - @use "library" with(
    + @use "library"
    +   with(
        $black: #222,
        $border-radius: 0.1rem
      );

      @use "library" with (

      283 |         CURSOR_PLACEHOLDER,
      284 |       })
    > 285 |     ).toMatchSnapshot();
          |       ^
      286 |   });
      287 |
      288 |   if (!FULL_TEST) {

      at Object.<anonymous> (tests/config/format-test.js:285:7)


Snapshot Summary
 › 2 snapshots failed from 1 test suite. Inspect your code changes or run `npm run npx -- -u` to update them.

Test Suites: 1 failed, 140 passed, 141 total
Tests:       2 failed, 1755 passed, 1757 total
Snapshots:   2 failed, 1733 passed, 1735 total
Time:        39.411 s
@use "@fylgja/base" with (
  $family-main: (
    Rubik,
    Roboto,
    system-ui,
    sans-serif,
  ),
  $font-weight: 350,
  $h1-font-weight: 500,
  $h2-font-weight: 500,
  $h3-font-weight: 500
);

@use "library" with (
  $black: #222,
  $border-radius: 0.1rem
);

@use "library" with (
  $black: #222
);

@use "library" as lib with (
  $black: #222,
  $border-radius: 0.1rem $font-family: "Helvetica, sans-serif"
);

@use "library" as * with (
  $black: #222,
  $border-radius: 0.1rem
);

@use "library" with (
  $map: (
    key: value,
    other: (
      a: b,
    ),
  ),
  $z: 1
);

@use "library" with (
  $black: #222,
  $border-radius: 0.1rem
);

@forward "library" with (
  $black: #222 !default,
  $border-radius: 0.1rem !default
);

@forward "library" as btn-* with (
  $black: #222 !default,
  $border-radius: 0.1rem !default,
  $font-family: "Helvetica, sans-serif" !default
);

@forward "library" hide a, $b;

@forward "library" show a,
  $b with (
  $black: #222 !default,
  $c: 1
);

@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa,
  $bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, $cccccccccccccccccccc;

@use "library" with ();

@use "library" with();

@use "library"
  with(
  $black: #222,
  $b: 1
);

@use "library" with (
  // comment
  $black: #222,
  // other
  /* block */ $b: map-get($a, b)
);

@use "library" with (
  $b: 1,
  $black: #222 // other
);

@use "library" with (
  $a:
    fn(
      (
        k: v,
      )
    ),
  $b: $x + 1,
  $c: (
    1 2 3,
  ),
  $d: "#{$x}"
);

@include foo(
  $a: 1,
  $b: (
    1,
    2,
  )
);

@at-root (with: rule) {
  a {
    b: c;
  }
}

@use "library" with (
  $a: 1
);

$map: (
  a: b,
);

$with: a with
  (
    c: d,
  );

@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa,
  $bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  $cccccccccccccccccccc with (
  $a: 1
);

@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa,
  $bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  $cccccccccccccccccccc with (
  $a: 1
);

@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa,
  $bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
  $cccccccccccccccccccc with (
  $a: 1
);

@use "a/very/long/path/to/some/library/that/is/really/really/long/and/exceeds/the/limit"
  as library with (
  $a: 1
);

@use "a/very/long/path/to/some/library/that/is/really/really/long/and/exceeds/the/limit"
  as library with (
  $a: 1
);

@use "a/very/long/path/to/some/library/that/is/really/really/long/and/exceeds/the/limit"
  as library with (
  $a: 1
);

@use "library" with (
  $a: 1,
  // c
  $b: 2
);

@use "library" with (
  $a: 1,
  // c
  $b: 2
);

@use "library" with (
  $a: 1,
  // c
  $b: 2
);

@use "library" with (
  $a: 1
);

@use "library" with (
  $a: 1
);

@use "library" with (
  $a: 1
);

@import url("foo.css") with (a: b);

@import url("foo.css") with (a: b);

@import url("foo.css") with (a: b);

ref: refs/heads/_current
__snapshots__
comments.less
function-each.less

~~~

**Solver note**

~~~
Two forms still wrap early because `fill` won't keep an item with a forced break on the current line. I'm changing the separator before the configuration so it depends on whether the text up to the paren fits.


~~~

#### 24. edit

~~~
{
 "path": "src/language-css/printer-postcss.js",
 "old": "          parts.push(\" \");\n          continue;\n        }\n",
 "new": "          parts.push(\" \");\n          continue;\n        }\n\n        // The configuration always breaks, so `fill` would always move `with`\n        // to the next line, use `group` to do it only when `with (` doesn't fit\n        if (isModuleConfigurationKeywordNode(path, iNextNode)) {\n          parts.push(group(line));\n          continue;\n        }\n"
}
~~~

**Result 24**

~~~
Edited src/language-css/printer-postcss.js (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/language-css/printer-postcss.js",
 "old": "          if (i !== 0) {\n            res.push([\",\", line]);\n          }",
 "new": "          if (i !== 0) {\n            const { groups = [] } = node.groups[i];\n            const hasModuleConfiguration = groups.some((node) =>\n              isModuleConfigurationKeywordNode(path, node)\n            );\n            res.push([\",\", hasModuleConfiguration ? group(line) : line]);\n          }"
}
~~~

**Result 25**

~~~
Edited src/language-css/printer-postcss.js (1 replacement(s)).
~~~

#### 26. bash

~~~
{
 "command": "cat >> /tmp/b.txt <<'E'\n---\n@forward \"library\" show a, $b with ($black: #222 !default, $c: 1);\n---\n@forward \"library\" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa, $bbbbbbbbbbbbbbbbbbbb with ($a: 1);\n---\n@forward \"library\" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa, $bbbbbbbbbbbbbbbbbbbbbbbbbb with ($a: 1);\n---\n@use \"library/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\" with ($a: 1);\n---\n@use \"library/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\" with($a: 1);\n---\n@forward \"library\" show a, $b with();\n---\n@use \"library\" with ($a: with (1, 2), $b: foo(with(1)));\n---\n@use \"library\" with ($a: 1) ;\na { @include x; }\n---\n@use \"library\" with (/* c */);\nE\nnode /tmp/run.js /tmp/b.txt; npx jest --ci tests/format/scss tests/format/less tests/format/css tests/format/vue tests/format/html tests/format/markdown tests/format/mdx tests/format/js/multiparser-css tests/integration 2>&1 | grep -v ^PASS | tail -60; npx eslint src/language-css; node bin/prettier.js --check src/language-css; sed -n 1,30p changelog_unreleased/TEMPLATE.md",
 "timeout_s": 900
}
~~~

**Result 26**

~~~
exit code 0, 168.8s
@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa,
  $bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb, $cccccccccccccccccccc with (
  $a: 1
);

@use "a/very/long/path/to/some/library/that/is/really/really/long/and/exceeds/the/limit"
  as library with (
  $a: 1
);

@use "library" with (
  $a: 1,
  // c
  $b: 2
);

@use "library" with (
  $a: 1
);

@import url("foo.css") with (a: b);

@forward "library" show a, $b with (
  $black: #222 !default,
  $c: 1
);

@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa, $bbbbbbbbbbbbbbbbbbbb with (
  $a: 1
);

@forward "library" show aaaaaaaaaaaaaaaaaaaaaaaaaaaa,
  $bbbbbbbbbbbbbbbbbbbbbbbbbb with (
  $a: 1
);

@use "library/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  with (
  $a: 1
);

@use "library/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  with(
  $a: 1
);

@forward "library" show a, $b with();

@use "library" with (
  $a:  with (
      1,
      2,
    ),
  $b: foo(with(1))
);

@use "library" with (
  $a: 1
);
a {
  @include x;
}

@use "library" with (
  /* c */
);

    > 164 |       throw new Error("Please wait for previous CLI to exit.");
          |             ^
      165 |     }
      166 |
      167 |     if (!promise) {

      at runCli (tests/integration/runPrettier.js:164:13)
      at Object.<anonymous> (tests/integration/runPrettier.js:179:30)

  ● multiple patterns, throw error and exit with non zero code on non existing files › (stdout)

    Please wait for previous CLI to exit.

      162 |   function runCli() {
      163 |     if (hasRunningCli) {
    > 164 |       throw new Error("Please wait for previous CLI to exit.");
          |             ^
      165 |     }
      166 |
      167 |     if (!promise) {

      at runCli (tests/integration/runPrettier.js:164:13)
      at Object.<anonymous> (tests/integration/runPrettier.js:179:30)

  ● multiple patterns, throw error and exit with non zero code on non existing files › (stderr)

    Please wait for previous CLI to exit.

      162 |   function runCli() {
      163 |     if (hasRunningCli) {
    > 164 |       throw new Error("Please wait for previous CLI to exit.");
          |             ^
      165 |     }
      166 |
      167 |     if (!promise) {

      at runCli (tests/integration/runPrettier.js:164:13)
      at Object.<anonymous> (tests/integration/runPrettier.js:179:30)

  ● multiple patterns, throw error and exit with non zero code on non existing files › (write)

    Please wait for previous CLI to exit.

      162 |   function runCli() {
      163 |     if (hasRunningCli) {
    > 164 |       throw new Error("Please wait for previous CLI to exit.");
          |             ^
      165 |     }
      166 |
      167 |     if (!promise) {

      at runCli (tests/integration/runPrettier.js:164:13)
      at Object.<anonymous> (tests/integration/runPrettier.js:179:30)


Test Suites: 2 failed, 203 passed, 205 total
Tests:       24 failed, 3180 passed, 3204 total
Snapshots:   2453 passed, 2453 total
Time:        153.47 s
Ran all test suites matching /tests\/format\/scss|tests\/format\/less|tests\/format\/css|tests\/format\/vue|tests\/format\/html|tests\/format\/markdown|tests\/format\/mdx|tests\/format\/js\/multiparser-css|tests\/integration/i.
Browserslist: caniuse-lite is outdated. Please run:
  npx browserslist@latest --update-db
  Why you should do it regularly: https://github.com/browserslist/browserslist#browsers-data-updating
Checking formatting...
All matched files use Prettier code style!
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

~~~

**Solver note**

~~~
A `with` nested as a value now gets a double space, which is a regression; I'll limit the keyword check to the top level of the params and also compare the integration failures against a clean checkout.


~~~

#### 27. edit

~~~
{
 "path": "src/language-css/utils.js",
 "old": "function isModuleConfigurationKeywordNode(path, node) {\n  return (\n    Boolean(node) &&\n    [\"value-word\", \"value-func\"].includes(node.type) &&\n    node.value === \"with\" &&\n    insideAtRuleNode(path, [\"use\", \"forward\"])\n  );\n}",
 "new": "function isModuleConfigurationKeywordNode(path, node) {\n  if (\n    !node ||\n    ![\"value-word\", \"value-func\"].includes(node.type) ||\n    node.value !== \"with\" ||\n    !insideAtRuleNode(path, [\"use\", \"forward\"])\n  ) {\n    return false;\n  }\n\n  // Ignore everything nested inside of parens (i.e. `with ($a: with (1, 2))`)\n  const parenGroupAncestorNode = getAncestorNode(path, \"value-paren_group\");\n  return !parenGroupAncestorNode || !parenGroupAncestorNode.open;\n}"
}
~~~

**Result 27**

~~~
Edited src/language-css/utils.js (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/language-css/utils.js",
 "old": "  // Ignore everything nested inside of parens\n  const parenGroupAncestorNode = getAncestorNode(path, \"value-paren_group\");\n  if (parenGroupAncestorNode && parenGroupAncestorNode.open) {\n    return false;\n  }\n\n",
 "new": ""
}
~~~

**Result 28**

~~~
Edited src/language-css/utils.js (1 replacement(s)).
~~~

#### 29. create

~~~
{
 "path": "changelog_unreleased/scss/11637.md",
 "content": "#### Fix formatting of `with (...)` in `@use` and `@forward` (#11637 by @sosukesuzuki)\n\n<!-- prettier-ignore -->\n```scss\n// Input\n@use \"library\" with (\n  $black: #222,\n  $border-radius: 0.1rem,\n  $font-family: \"Helvetica, sans-serif\"\n);\n@forward \"library\" with ($black: #222 !default);\n\n// Prettier stable\n@use \"library\" with\n  ($black: #222, $border-radius: 0.1rem, $font-family: \"Helvetica, sans-serif\");\n@forward \"library\" with ($black: #222 !default);\n\n// Prettier main\n@use \"library\" with (\n  $black: #222,\n  $border-radius: 0.1rem,\n  $font-family: \"Helvetica, sans-serif\"\n);\n@forward \"library\" with (\n  $black: #222 !default\n);\n```\n"
}
~~~

**Result 29**

~~~
Created changelog_unreleased/scss/11637.md.
~~~

#### 30. bash

~~~
{
 "command": "node /tmp/run.js /tmp/b.txt | sed -n '/show a, \\$b with()/,$p'; npx jest --ci tests/format/scss tests/format/less tests/format/css tests/format/vue 2>&1 | grep -v ^PASS | tail -40; npx eslint src/language-css changelog_unreleased; node bin/prettier.js --check src/language-css changelog_unreleased tests/format/scss/configuration/jsfmt.spec.js; node scripts/lint-changelog.mjs; npx tsc 2>&1 | tail -5\ngit worktree list; mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules\nfor d in /testbed /tmp/base; do cd $d; echo \"== $d\"; npx jest --ci tests/integration 2>&1 | grep -E \"^(FAIL|Tests:)|●\" | sort | uniq -c | head -40; done",
 "timeout_s": 1200
}
~~~

**Result 30**

~~~
exit code 0, 185.6s
@forward "library" show a, $b with();

@use "library" with (
  $a: with
    (
      1,
      2,
    ),
  $b: foo(with(1))
);

@use "library" with (
  $a: 1
);
a {
  @include x;
}

@use "library" with (
  /* c */
);


Test Suites: 70 passed, 70 total
Tests:       350 passed, 350 total
Snapshots:   346 passed, 346 total
Time:        19.043 s, estimated 22 s
Ran all test suites matching /tests\/format\/scss|tests\/format\/less|tests\/format\/css|tests\/format\/vue/i.
Browserslist: caniuse-lite is outdated. Please run:
  npx browserslist@latest --update-db
  Why you should do it regularly: https://github.com/browserslist/browserslist#browsers-data-updating

Oops! Something went wrong! :(

ESLint: 7.32.0

No files matching the pattern "changelog_unreleased" were found.
Please check for typing mistakes in the pattern.

Checking formatting...
All matched files use Prettier code style!
/testbed  5909f5b3f [_current]
== /testbed
      1 Tests:       1350 passed, 1350 total
== /tmp/base
      1 Tests:       1350 passed, 1350 total

~~~

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Solver note**

~~~
Tests pass with and without my change, so the earlier failures came from running everything together. I still need to rerun ESLint on the source after it aborted on a bad path, and I'll verify the changelog's PR number, author and Prettier output, which I wrote without checking.


~~~

#### 31. bash

~~~
npx eslint src/language-css tests/format/scss/configuration && echo ESLINT OK; cat scripts/lint-changelog.mjs; cat > /tmp/c.scss <<'E'
@use "library" with (
  $black: #222,
  $border-radius: 0.1rem,
  $font-family: "Helvetica, sans-serif"
);
@forward "library" with ($black: #222 !default);
E
node -p 'require("/testbed/node_modules/prettier/package.json").version'; node node_modules/prettier/bin-prettier.js /tmp/c.scss; echo ==main; node bin/prettier.js /tmp/c.scss; git status --short; git diff src
~~~

**Result 31**

~~~
exit code 0, 4.9s
Browserslist: caniuse-lite is outdated. Please run:
  npx browserslist@latest --update-db
  Why you should do it regularly: https://github.com/browserslist/browserslist#browsers-data-updating
ESLINT OK
#!/usr/bin/env node

import path from "node:path";
import fs from "node:fs";
import { outdent } from "outdent";
import createEsmUtils from "esm-utils";
import { CHANGELOG_CATEGORIES } from "./utils/changelog-categories.mjs";

const { __dirname } = createEsmUtils(import.meta);
const CHANGELOG_DIR = "changelog_unreleased";
const TEMPLATE_FILE = "TEMPLATE.md";
const BLOG_POST_INTRO_TEMPLATE_FILE = "BLOG_POST_INTRO_TEMPLATE.md";
const BLOG_POST_INTRO_FILE = "blog-post-intro.md";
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

const template = fs.readFileSync(
  path.join(CHANGELOG_ROOT, TEMPLATE_FILE),
  "utf8"
);
const [templateComment] = template.match(/<!--.*?-->/s);
const [templateAuthorLink] = template.match(authorRegex);
const checkedFiles = new Map();

for (const category of CHANGELOG_CATEGORIES) {
  const files = fs.readdirSync(path.join(CHANGELOG_ROOT, category));
  if (!files.includes(".gitkeep")) {
    showErrorMessage(
      `Please don't remove ".gitkeep" from "${CHANGELOG_DIR}/${category}".`
    );
  }

  for (const prFile of files) {
    if (prFile === ".gitkeep") {
      continue;
    }

    const match = prFile.match(/^(\d{4,})\.md$/);
    const displayPath = `${CHANGELOG_DIR}/${category}/${prFile}`;

    if (!match) {
      showErrorMessage(
        `[${displayPath}]: Filename is not in form of "{PR_NUMBER}.md".`
      );
      continue;
    }
    const [, prNumber] = match;
    const prLink = `#${prNumber}`;
    if (checkedFiles.has(prNumber)) {
      showErrorMessage(
        outdent`
          Duplicate files for ${prLink} found.
            - ${checkedFiles.get(prNumber)}
            - ${displayPath}
        `
      );
    }
    checkedFiles.set(prNumber, displayPath);
    const content = fs.readFileSync(
      path.join(CHANGELOG_DIR, category, prFile),
      "utf8"
    );

    if (!content.includes(prLink)) {
      showErrorMessage(`[${displayPath}]: PR link "${prLink}" is missing.`);
    }
    if (!authorRegex.test(content)) {
      showErrorMessage(`[${displayPath}]: Author link is missing.`);
    }
    if (content.includes(templateComment)) {
      showErrorMessage(
        `[${displayPath}]: Please remove template comments at top.`
      );
    }
    if (content.includes(templateAuthorLink)) {
      showErrorMessage(
        `[${displayPath}]: Please change author link to your github account.`
      );
    }
    if (!content.startsWith("#### ")) {
      showErrorMessage(`[${displayPath}]: Please use h4 ("####") for title.`);
    }
    const titleMatch = content.match(titleRegex);
    if (!titleMatch) {
      showErrorMessage(`[${displayPath}]: Something wrong in title.`);
      continue;
    }
    const [, title] = titleMatch;
    const categoryInTitle = title.split(":").shift().trim();
    if (
      [...CHANGELOG_CATEGORIES, "js"].includes(categoryInTitle.toLowerCase())
    ) {
      showErrorMessage(
        `[${displayPath}]: Please remove "${categoryInTitle}:" in title.`
      );
    }

    if (!title.endsWith(" ") || title.length - title.trimEnd().length !== 1) {
      showErrorMessage(
        `[${displayPath}]: Please put one space between title and PR link.`
      );
    }

    if (/prettier master/i.test(content)) {
      showErrorMessage(
        `[${displayPath}]: Please use "main" instead of "master".`
      );
    }
  }
}
2.4.1
[error] ../tmp/c.scss: TypeError: Cannot read properties of undefined (reading 'type')
[error]     at Object.genericPrint$4 [as print] (/testbed/node_modules/prettier/index.js:49981:108)
[error]     at callPluginPrintFunction (/testbed/node_modules/prettier/index.js:13787:21)
[error]     at mainPrintInternal (/testbed/node_modules/prettier/index.js:13725:17)
[error]     at mainPrint (/testbed/node_modules/prettier/index.js:13707:14)
[error]     at /testbed/node_modules/prettier/index.js:50195:27
[error]     at /testbed/node_modules/prettier/index.js:13495:23
[error]     at AstPath.each (/testbed/node_modules/prettier/index.js:13482:7)
[error]     at AstPath.map (/testbed/node_modules/prettier/index.js:13494:10)
[error]     at Object.genericPrint$4 [as print] (/testbed/node_modules/prettier/index.js:50193:115)
[error]     at callPluginPrintFunction (/testbed/node_modules/prettier/index.js:13787:21)
==main
@use "library" with (
  $black: #222,
  $border-radius: 0.1rem,
  $font-family: "Helvetica, sans-serif"
);
@forward "library" with (
  $black: #222 !default
);
 M package.json
 M src/language-css/printer-postcss.js
 M src/language-css/utils.js
 M tests/format/scss/quotes/__snapshots__/jsfmt.spec.js.snap
?? changelog_unreleased/scss/11637.md
?? tests/format/scss/configuration/
diff --git a/src/language-css/printer-postcss.js b/src/language-css/printer-postcss.js
index 0c326d6d2..7ae27626c 100644
--- a/src/language-css/printer-postcss.js
+++ b/src/language-css/printer-postcss.js
@@ -64,6 +64,8 @@ const {
   isTemplatePropNode,
   isPostcssSimpleVarNode,
   isSCSSMapItemNode,
+  isModuleConfigurationKeywordNode,
+  isModuleConfigurationNode,
   isInlineValueCommentNode,
   isHashNode,
   isLeftCurlyBraceNode,
@@ -550,11 +552,17 @@ function genericPrint(path, options, print) {
           continue;
         }

+        // Ignore after latest node (i.e. before semicolon)
+        if (!iNextNode) {
+          continue;
+        }
+
         // Ignore SCSS @forward wildcard suffix
         if (
           insideAtRuleNode(path, "forward") &&
           iNode.type === "value-word" &&
           iNode.value &&
+          iPrevNode &&
           iPrevNode.type === "value-word" &&
           iPrevNode.value === "as" &&
           iNextNode.type === "value-operator" &&
@@ -563,8 +571,19 @@ function genericPrint(path, options, print) {
           continue;
         }

-        // Ignore after latest node (i.e. before semicolon)
-        if (!iNextNode) {
+        // Keep the open paren of a module configuration on the line of `with`
+        if (
+          isModuleConfigurationKeywordNode(path, iNode) &&
+          iNextNode.type === "value-paren_group"
+        ) {
+          parts.push(" ");
+          continue;
+        }
+
+        // The configuration always breaks, so `fill` would always move `with`
+        // to the next line, use `group` to do it only when `with (` doesn't fit
+        if (isModuleConfigurationKeywordNode(path, iNextNode)) {
+          parts.push(group(line));
           continue;
         }

@@ -859,7 +878,11 @@ function genericPrint(path, options, print) {

         for (let i = 0; i < printed.length; i++) {
           if (i !== 0) {
-            res.push([",", line]);
+            const { groups = [] } = node.groups[i];
+            const hasModuleConfiguration = groups.some((node) =>
+              isModuleConfigurationKeywordNode(path, node)
+            );
+            res.push([",", hasModuleConfiguration ? group(line) : line]);
           }
           res.push(printed[i]);
         }
@@ -872,6 +895,7 @@ function genericPrint(path, options, print) {
       const lastItem = getLast(node.groups);
       const isLastItemComment = lastItem && lastItem.type === "value-comment";
       const isKey = isKeyInValuePairNode(node, parentNode);
+      const isModuleConfiguration = isModuleConfigurationNode(path);

       const printed = group(
         [
@@ -915,10 +939,18 @@ function genericPrint(path, options, print) {
           node.close ? print("close") : "",
         ],
         {
-          shouldBreak: isSCSSMapItem && !isKey,
+          shouldBreak: isModuleConfiguration || (isSCSSMapItem && !isKey),
         }
       );

+      if (isModuleConfiguration) {
+        // The params are indented once, and once more when they contain a
+        // comma (i.e. `@forward "library" show a, $b with ($c: 1)`)
+        return getAncestorNode(path, "value-paren_group")
+          ? dedent(dedent(printed))
+          : dedent(printed);
+      }
+
       return isKey ? dedent(printed) : printed;
     }
     case "value-func": {
diff --git a/src/language-css/utils.js b/src/language-css/utils.js
index 63e24da25..7ee64e5d0 100644
--- a/src/language-css/utils.js
+++ b/src/language-css/utils.js
@@ -383,6 +383,41 @@ function isSCSSMapItemNode(path) {
   return false;
 }

+// Keyword before the configuration of a module (i.e. `with` in `@use "library" with ($a: 1)`)
+function isModuleConfigurationKeywordNode(path, node) {
+  if (
+    !node ||
+    !["value-word", "value-func"].includes(node.type) ||
+    node.value !== "with" ||
+    !insideAtRuleNode(path, ["use", "forward"])
+  ) {
+    return false;
+  }
+
+  // Ignore everything nested inside of parens (i.e. `with ($a: with (1, 2))`)
+  const parenGroupAncestorNode = getAncestorNode(path, "value-paren_group");
+  return !parenGroupAncestorNode || !parenGroupAncestorNode.open;
+}
+
+// Configuration of a module (i.e. `($a: 1)` in `@use "library" with ($a: 1)`)
+function isModuleConfigurationNode(path) {
+  const node = path.getValue();
+  const parentNode = path.getParentNode();
+
+  // Ignore empty configuration (i.e. `@use "library" with ()`)
+  if (!node.open || node.groups.length === 0) {
+    return false;
+  }
+
+  // `with(` is parsed as function
+  const keywordNode =
+    parentNode.type === "value-comma_group"
+      ? parentNode.groups[parentNode.groups.indexOf(node) - 1]
+      : parentNode;
+
+  return isModuleConfigurationKeywordNode(path, keywordNode);
+}
+
 function isInlineValueCommentNode(node) {
   return node.type === "value-comment" && node.inline;
 }
@@ -527,6 +562,8 @@ module.exports = {
   isKeyValuePairInParenGroupNode,
   isKeyInValuePairNode,
   isSCSSMapItemNode,
+  isModuleConfigurationKeywordNode,
+  isModuleConfigurationNode,
   isInlineValueCommentNode,
   isHashNode,
   isLeftCurlyBraceNode,

~~~

**Assistant**

~~~
The check caught two mistakes in my changelog. Prettier 2.4.1 crashes on `@forward … with (…)` instead of printing it on one line, and I had credited a real person without any basis. Fixing both.
~~~

#### 32. create

~~~
{
 "path": "changelog_unreleased/scss/11637.md",
 "content": "#### Fix formatting of `with (...)` in `@use` and `@forward` (#11637 by @user)\n\n<!-- prettier-ignore -->\n```scss\n// Input\n@use \"library\" with (\n  $black: #222,\n  $border-radius: 0.1rem,\n  $font-family: \"Helvetica, sans-serif\"\n);\n\n// Prettier stable\n@use \"library\" with\n  ($black: #222, $border-radius: 0.1rem, $font-family: \"Helvetica, sans-serif\");\n\n// Prettier main\n@use \"library\" with (\n  $black: #222,\n  $border-radius: 0.1rem,\n  $font-family: \"Helvetica, sans-serif\"\n);\n```\n\n<!-- prettier-ignore -->\n```scss\n// Input\n@forward \"library\" with ($black: #222 !default);\n\n// Prettier stable\nTypeError: Cannot read properties of undefined (reading 'type')\n\n// Prettier main\n@forward \"library\" with (\n  $black: #222 !default\n);\n```\n"
}
~~~

**Result 32**

~~~
changelog_unreleased/scss/11637.md already exists. Use edit.
~~~

#### 33. bash

~~~
head -7 /tmp/c.scss | sed '$d' > /tmp/d.scss; sed -i '/@forward/d' /tmp/d.scss; node node_modules/prettier/bin-prettier.js /tmp/d.scss; node bin/prettier.js --check changelog_unreleased/scss; node scripts/lint-changelog.mjs; npx jest --ci tests/format/scss tests/format/less 2>&1 | tail -6
~~~

**Result 33**

~~~
exit code 0, 7.8s
@use "library" with
  ($black: #222, $border-radius: 0.1rem, $font-family: "Helvetica, sans-serif");
Checking formatting...
All matched files use Prettier code style!

Test Suites: 20 passed, 20 total
Tests:       80 passed, 80 total
Snapshots:   80 passed, 80 total
Time:        3.856 s, estimated 5 s
Ran all test suites matching /tests\/format\/scss|tests\/format\/less/i.

~~~

**Assistant**

~~~
The file already existed, so the create was refused. I'll apply it as edits.
~~~

#### 34. edit

~~~
{
 "path": "changelog_unreleased/scss/11637.md",
 "old": "by @sosukesuzuki)",
 "new": "by @user)"
}
~~~

**Result 34**

~~~
Edited changelog_unreleased/scss/11637.md (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "changelog_unreleased/scss/11637.md",
 "old": ");\n@forward \"library\" with ($black: #222 !default);\n\n// Prettier stable\n@use \"library\" with\n  ($black: #222, $border-radius: 0.1rem, $font-family: \"Helvetica, sans-serif\");\n@forward \"library\" with ($black: #222 !default);\n",
 "new": ");\n\n// Prettier stable\n@use \"library\" with\n  ($black: #222, $border-radius: 0.1rem, $font-family: \"Helvetica, sans-serif\");\n"
}
~~~

**Result 35**

~~~
Edited changelog_unreleased/scss/11637.md (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "changelog_unreleased/scss/11637.md",
 "old": ");\n@forward \"library\" with (\n  $black: #222 !default\n);\n```",
 "new": ");\n```\n\n<!-- prettier-ignore -->\n```scss\n// Input\n@forward \"library\" with ($black: #222 !default);\n\n// Prettier stable\nTypeError: Cannot read properties of undefined (reading 'type')\n\n// Prettier main\n@forward \"library\" with (\n  $black: #222 !default\n);\n```"
}
~~~

**Result 36**

~~~
Edited changelog_unreleased/scss/11637.md (1 replacement(s)).
~~~

#### 37. bash

~~~
cat changelog_unreleased/scss/11637.md; node bin/prettier.js --check changelog_unreleased/scss; node scripts/lint-changelog.mjs
~~~

**Result 37**

~~~
exit code 1, 1.1s
#### Fix formatting of `with (...)` in `@use` and `@forward` (#11637 by @user)

<!-- prettier-ignore -->
```scss
// Input
@use "library" with (
  $black: #222,
  $border-radius: 0.1rem,
  $font-family: "Helvetica, sans-serif"
);

// Prettier stable
@use "library" with
  ($black: #222, $border-radius: 0.1rem, $font-family: "Helvetica, sans-serif");

// Prettier main
@use "library" with (
  $black: #222,
  $border-radius: 0.1rem,
  $font-family: "Helvetica, sans-serif"
);
```

<!-- prettier-ignore -->
```scss
// Input
@forward "library" with ($black: #222 !default);

// Prettier stable
TypeError: Cannot read properties of undefined (reading 'type')

// Prettier main
@forward "library" with (
  $black: #222 !default
);
```
Checking formatting...
All matched files use Prettier code style!
[changelog_unreleased/scss/11637.md]: Please change author link to your github account.

~~~

**Assistant**

~~~
The issue is fixed: `@use "…" with (` now stays on one line, with one variable per line and the closing `);` back at the left margin. The issue's example formats as expected, using Prettier's default 2-space indent.

**What changed** (in `src/language-css/printer-postcss.js` and `utils.js`)
- **One rule for `@use` and `@forward`:** it also covers `as x with (…)`, `show a, $b with (…)` and `with(` without a space, which keeps its spelling. If the text before `with` is too long for the line, it still wraps.
- **Crash fixed:** `@forward "x" with (…)` threw a `TypeError`, in Prettier 2.4.1 as well. `@forward "x" as name;` hit the same unguarded code and is now covered too.

**Behaviour to know about**
- **Short configurations now break too:** `@use "library" with ($black: #222);` used to stay on one line and now takes three. I matched how SCSS maps are already formatted; the issue doesn't ask for this explicitly.
- **No trailing comma** is added after the last variable, as in the issue's expected output.
- **Empty `with ()`** is unchanged.

**Tests:** I added `tests/format/scss/configuration` and updated two outputs in the existing `quotes` snapshot that had recorded the old wrapping. That snapshot has to change with this fix. The SCSS, Less, CSS, Vue and integration tests pass, as do ESLint and the type check; I didn't run the whole test suite.

**Before merging:** in `changelog_unreleased/scss/11637.md`, the PR number is a guess and the author is the placeholder `@user`. Rename the file and fill in both; `lint:changelog` fails until the author is set.
~~~

Session completed.
