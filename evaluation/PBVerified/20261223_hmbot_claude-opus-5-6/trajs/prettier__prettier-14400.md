# prettier__prettier-14400

Local evaluation result: resolved.

Submitted patch SHA-256: `c0f5765b29cac346f530ca5da1bbb7ae99f08ce4f69b8e9ca0cbd9b2097f9402`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; ls; ls src/language-html tests/format/html tests/format/html/svg tests/format/html/svg/*; grep -rn "isScriptLikeTag\|\"script\"\|\"style\"\|svg" src/language-html --include=*.js | head -80; ls changelog_unreleased changelog_unreleased/*
~~~

#### 2. bash

~~~
cat src/language-html/utils/index.js; cat src/language-html/parser-html.js
~~~

#### 3. bash

~~~
cat src/language-html/embed.js src/language-html/embed/*.js 2>/dev/null | head -400; cat src/language-html/print-preprocess.js
~~~

**Result 1**

~~~
exit code 0, 1.0s
6905b39ec Build(deps): Bump qs from 6.5.2 to 6.5.3 in /website (#14603)
a5a1f74d5 Build(deps): Bump minimist from 1.2.5 to 1.2.8 in /website (#14600)
702e7b493 Build(deps): Bump async from 2.6.3 to 2.6.4 in /website (#14601)
 M package.json
CHANGELOG.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
bin
changelog_unreleased
commands.md
cspell.json
docs
index.js
jest.config.mjs
netlify.toml
node_modules
package.json
scripts
src
standalone.js
tests
tsconfig.json
types
website
yarn.lock
tests/format/html/svg/jsfmt.spec.js
tests/format/html/svg/svg.html

src/language-html:
ast.js
clean.js
conditional-comment.js
constants.evaluate.js
embed.js
get-node-content.js
get-visitor-keys.js
index.js
languages.evaluate.js
loc.js
options.js
parser-html.js
pragma.js
print
print-preprocess.js
printer-html.js
syntax-attribute.js
syntax-vue.js
utils
visitor-keys.js

tests/format/html:
attributes
aurelia
basics
bracket-same-line
case
cdata
comments
css
doctype_declarations
front-matter
handlebars-venerable
interpolation
js
magic_comments
multiparser
next_empty_line
pragma
prettier_ignore
script
single-attribute-per-line
srcset
svg
symbol_entities
tags
text
whitespace
yaml

tests/format/html/svg:
__snapshots__
jsfmt.spec.js
svg.html

tests/format/html/svg/__snapshots__:
jsfmt.spec.js.snap
src/language-html/utils/index.js:70:    !isScriptLikeTag(node) &&
src/language-html/utils/index.js:106:function isScriptLikeTag(node) {
src/language-html/utils/index.js:109:    (node.fullName === "script" ||
src/language-html/utils/index.js:110:      node.fullName === "style" ||
src/language-html/utils/index.js:111:      node.fullName === "svg:style" ||
src/language-html/utils/index.js:113:        (node.name === "script" || node.name === "style")))
src/language-html/utils/index.js:118:  return node.children && !isScriptLikeTag(node);
src/language-html/utils/index.js:123:    isScriptLikeTag(node) ||
src/language-html/utils/index.js:171:        isScriptLikeTag(node.parent) ||
src/language-html/utils/index.js:214:      isScriptLikeTag(node.parent) ||
src/language-html/utils/index.js:234:    !isScriptLikeTag(node)
src/language-html/utils/index.js:253:      (["body", "script", "style"].includes(node.name) ||
src/language-html/utils/index.js:322:      return ["script", "select"].includes(node.name);
src/language-html/utils/index.js:373:  if (name !== "script" || Object.hasOwn(attrMap, "src")) {
src/language-html/utils/index.js:406:  if (node.name !== "style") {
src/language-html/utils/index.js:482:  if (node.type === "element" && node.namespace === "svg") {
src/language-html/utils/index.js:483:    if (hasParent(node, (parent) => parent.fullName === "svg:foreignObject")) {
src/language-html/utils/index.js:486:      return node.name === "svg" ? "inline-block" : "block";
src/language-html/utils/index.js:560:const vueRootElementsSet = new Set(["template", "style", "script"]);
src/language-html/utils/index.js:602:    (tagName === "script" && attributeName === "setup") ||
src/language-html/utils/index.js:604:    (tagName === "style" && attributeName === "vars")
src/language-html/utils/index.js:620:  return isVueSfcBlock(node, options) && node.name === "script";
src/language-html/utils/index.js:646:  isScriptLikeTag,
src/language-html/utils/is-unknown-namespace.js:5:    !["html", "svg"].includes(node.namespace)
src/language-html/embed.js:26:  isScriptLikeTag,
src/language-html/embed.js:99:    node.fullName === "style" &&
src/language-html/embed.js:263:      if (isScriptLikeTag(node) || node.type === "interpolation") {
src/language-html/embed.js:300:      if (isScriptLikeTag(node.parent)) {
src/language-html/embed.js:310:              let sourceType = "script";
src/language-html/print/tag.js:251:    node.fullName === "script" &&
src/language-html/print/element.js:15:  isScriptLikeTag,
src/language-html/print/element.js:83:      (isScriptLikeTag(node) || isVueCustomBlock(node, options)) &&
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
13609.md
14216.md

changelog_unreleased/api:
11830.md
12574.md
12740.md
12748.md
13130.md
13201.md
13203.md
13220.md
13250.md
13268.md
13397.md
13532-2.md
14108.md
14212.md
14317.md
14576.md

changelog_unreleased/cli:
11369.md
13204.md
14333.md

changelog_unreleased/css:
13402.md
14208.md
7933.md
9209.md

changelog_unreleased/flow:
13396.md
13687.md
14085.md

changelog_unreleased/graphql:
12835.md

changelog_unreleased/handlebars:

changelog_unreleased/html:
13578.md
7391.md

changelog_unreleased/javascript:
10714.md
13143.md
13340.md
13341.md
13391.md
13410.md
13438.md
13445.md
13532.md
13621.md
13752.md
13771.md
14065.md
14192.md
14314.md
14391.md
14406.md
14409.md

changelog_unreleased/json:

changelog_unreleased/less:
11343.md
14109.md

changelog_unreleased/lwc:

changelog_unreleased/markdown:
11597.md
13590.md

changelog_unreleased/mdx:

changelog_unreleased/misc:

changelog_unreleased/scss:
13487.md

changelog_unreleased/typescript:
13427.md
13608.md
13860.md
14171.md
14402.md

changelog_unreleased/vue:
14401.md
14506.md
14542.md
14557.md
14587.md

changelog_unreleased/yaml:

~~~

**Result 2**

~~~
exit code 0, 0.3s
/**
 * @typedef {import("../../common/ast-path.js").default} AstPath
 */

import isFrontMatter from "../../utils/front-matter/is-front-matter.js";
import inferParser from "../../utils/infer-parser.js";
import { line, hardline, join } from "../../document/builders.js";
import { replaceEndOfLine } from "../../document/utils.js";
import {
  CSS_DISPLAY_TAGS,
  CSS_DISPLAY_DEFAULT,
  CSS_WHITE_SPACE_TAGS,
  CSS_WHITE_SPACE_DEFAULT,
} from "../constants.evaluate.js";
import htmlWhitespaceUtils from "../../utils/html-whitespace-utils.js";
import isUnknownNamespace from "./is-unknown-namespace.js";

const htmlTrimLeadingBlankLines = (string) =>
  string.replaceAll(/^[\t\f\r ]*\n/g, "");
const htmlTrimPreserveIndentation = (string) =>
  htmlTrimLeadingBlankLines(htmlWhitespaceUtils.trimEnd(string));
const getLeadingAndTrailingHtmlWhitespace = (string) => {
  let text = string;
  const leadingWhitespace = htmlWhitespaceUtils.getLeadingWhitespace(text);
  if (leadingWhitespace) {
    text = text.slice(leadingWhitespace.length);
  }
  const trailingWhitespace = htmlWhitespaceUtils.getTrailingWhitespace(text);
  if (trailingWhitespace) {
    text = text.slice(0, -trailingWhitespace.length);
  }

  return {
    leadingWhitespace,
    trailingWhitespace,
    text,
  };
};

function shouldPreserveContent(node, options) {
  // unterminated node in ie conditional comment
  // e.g. <!--[if lt IE 9]><html><![endif]-->
  if (
    node.type === "ieConditionalComment" &&
    node.lastChild &&
    !node.lastChild.isSelfClosing &&
    !node.lastChild.endSourceSpan
  ) {
    return true;
  }

  // incomplete html in ie conditional comment
  // e.g. <!--[if lt IE 9]></div><![endif]-->
  if (node.type === "ieConditionalComment" && !node.complete) {
    return true;
  }

  // TODO: handle non-text children in <pre>
  if (
    isPreLikeNode(node) &&
    node.children.some(
      (child) => child.type !== "text" && child.type !== "interpolation"
    )
  ) {
    return true;
  }

  if (
    isVueNonHtmlBlock(node, options) &&
    !isScriptLikeTag(node) &&
    node.type !== "interpolation"
  ) {
    return true;
  }

  return false;
}

function hasPrettierIgnore(node) {
  /* c8 ignore next 3 */
  if (node.type === "attribute") {
    return false;
  }

  /* c8 ignore next 3 */
  if (!node.parent) {
    return false;
  }

  if (!node.prev) {
    return false;
  }

  return isPrettierIgnore(node.prev);
}

function isPrettierIgnore(node) {
  return node.type === "comment" && node.value.trim() === "prettier-ignore";
}

/** there's no opening/closing tag or it's considered not breakable */
function isTextLikeNode(node) {
  return node.type === "text" || node.type === "comment";
}

function isScriptLikeTag(node) {
  return (
    node.type === "element" &&
    (node.fullName === "script" ||
      node.fullName === "style" ||
      node.fullName === "svg:style" ||
      (isUnknownNamespace(node) &&
        (node.name === "script" || node.name === "style")))
  );
}

function canHaveInterpolation(node) {
  return node.children && !isScriptLikeTag(node);
}

function isWhitespaceSensitiveNode(node) {
  return (
    isScriptLikeTag(node) ||
    node.type === "interpolation" ||
    isIndentationSensitiveNode(node)
  );
}

function isIndentationSensitiveNode(node) {
  return getNodeCssStyleWhiteSpace(node).startsWith("pre");
}

function isLeadingSpaceSensitiveNode(node, options) {
  const isLeadingSpaceSensitive = _isLeadingSpaceSensitiveNode();

  if (
    isLeadingSpaceSensitive &&
    !node.prev &&
    node.parent?.tagDefinition?.ignoreFirstLf
  ) {
    return node.type === "interpolation";
  }

  return isLeadingSpaceSensitive;

  function _isLeadingSpaceSensitiveNode() {
    if (isFrontMatter(node)) {
      return false;
    }

    if (
      (node.type === "text" || node.type === "interpolation") &&
      node.prev &&
      (node.prev.type === "text" || node.prev.type === "interpolation")
    ) {
      return true;
    }

    if (!node.parent || node.parent.cssDisplay === "none") {
      return false;
    }

    if (isPreLikeNode(node.parent)) {
      return true;
    }

    if (
      !node.prev &&
      (node.parent.type === "root" ||
        (isPreLikeNode(node) && node.parent) ||
        isScriptLikeTag(node.parent) ||
        isVueCustomBlock(node.parent, options) ||
        !isFirstChildLeadingSpaceSensitiveCssDisplay(node.parent.cssDisplay))
    ) {
      return false;
    }

    if (
      node.prev &&
      !isNextLeadingSpaceSensitiveCssDisplay(node.prev.cssDisplay)
    ) {
      return false;
    }

    return true;
  }
}

function isTrailingSpaceSensitiveNode(node, options) {
  if (isFrontMatter(node)) {
    return false;
  }

  if (
    (node.type === "text" || node.type === "interpolation") &&
    node.next &&
    (node.next.type === "text" || node.next.type === "interpolation")
  ) {
    return true;
  }

  if (!node.parent || node.parent.cssDisplay === "none") {
    return false;
  }

  if (isPreLikeNode(node.parent)) {
    return true;
  }

  if (
    !node.next &&
    (node.parent.type === "root" ||
      (isPreLikeNode(node) && node.parent) ||
      isScriptLikeTag(node.parent) ||
      isVueCustomBlock(node.parent, options) ||
      !isLastChildTrailingSpaceSensitiveCssDisplay(node.parent.cssDisplay))
  ) {
    return false;
  }

  if (
    node.next &&
    !isPrevTrailingSpaceSensitiveCssDisplay(node.next.cssDisplay)
  ) {
    return false;
  }

  return true;
}

function isDanglingSpaceSensitiveNode(node) {
  return (
    isDanglingSpaceSensitiveCssDisplay(node.cssDisplay) &&
    !isScriptLikeTag(node)
  );
}

function forceNextEmptyLine(node) {
  return (
    isFrontMatter(node) ||
    (node.next &&
      node.sourceSpan.end &&
      node.sourceSpan.end.line + 1 < node.next.sourceSpan.start.line)
  );
}

/** firstChild leadingSpaces and lastChild trailingSpaces */
function forceBreakContent(node) {
  return (
    forceBreakChildren(node) ||
    (node.type === "element" &&
      node.children.length > 0 &&

...[11309 characters omitted]...
iler/src/ml_parser/parser.js').ParseTreeResult} ParserTreeResult
 * @typedef {import('angular-html-parser').ParseOptions & {
 *   name: 'html' | 'angular' | 'vue' | 'lwc';
 *   normalizeTagName?: boolean;
 *   normalizeAttributeName?: boolean;
 *   shouldParseAsRawText?: (tagName: string, prefix: string, hasParent: boolean, attrs: Array<{
 *      prefix: string;
 *      name: string;
 *      value?: string;
 *   }>) => boolean;
 * }} ParseOptions
 * @typedef {{filepath?: string}} Options
 */

/**
 * @param {string} input
 * @param {ParseOptions} parseOptions
 * @param {Options} options
 */
function ngHtmlParser(input, parseOptions, options) {
  const {
    name,
    canSelfClose = true,
    normalizeTagName = false,
    normalizeAttributeName = false,
    allowHtmComponentClosingTags = false,
    isTagNameCaseSensitive = false,
    shouldParseAsRawText,
  } = parseOptions;

  let { rootNodes, errors } = parseHtml(input, {
    canSelfClose,
    allowHtmComponentClosingTags,
    isTagNameCaseSensitive,
    getTagContentType: shouldParseAsRawText
      ? (...args) =>
          shouldParseAsRawText(...args) ? TagContentType.RAW_TEXT : undefined
      : undefined,
  });

  if (name === "vue") {
    const isHtml = rootNodes.some(
      (node) =>
        (node.type === "docType" && node.value === "html") ||
        (node.type === "element" && node.name.toLowerCase() === "html")
    );

    // If not Vue SFC, treat as html
    if (isHtml) {
      return ngHtmlParser(input, HTML_PARSE_OPTIONS, options);
    }

    /** @type {ParserTreeResult | undefined} */
    let secondParseResult;
    const getHtmlParseResult = () =>
      (secondParseResult ??= parseHtml(input, {
        canSelfClose,
        allowHtmComponentClosingTags,
        isTagNameCaseSensitive,
      }));

    const getNodeWithSameLocation = (node) =>
      getHtmlParseResult().rootNodes.find(
        ({ startSourceSpan }) =>
          startSourceSpan &&
          startSourceSpan.start.offset === node.startSourceSpan.start.offset
      ) ?? node;
    for (const [index, node] of rootNodes.entries()) {
      const { endSourceSpan, startSourceSpan } = node;
      const isVoidElement = endSourceSpan === null;
      if (isVoidElement) {
        errors = getHtmlParseResult().errors;
        rootNodes[index] = getNodeWithSameLocation(node);
      } else if (shouldParseVueRootNodeAsHtml(node, options)) {
        const error = getHtmlParseResult().errors.find(
          (error) =>
            error.span.start.offset > startSourceSpan.start.offset &&
            error.span.start.offset < endSourceSpan.end.offset
        );
        if (error) {
          throwParseError(error);
        }
        rootNodes[index] = getNodeWithSameLocation(node);
      }
    }
  }

  if (errors.length > 0) {
    throwParseError(errors[0]);
  }

  /**
   * @param {Attribute | Element} node
   */
  const restoreName = (node) => {
    const namespace = node.name.startsWith(":")
      ? node.name.slice(1).split(":")[0]
      : null;
    const rawName = node.nameSpan.toString();
    const hasExplicitNamespace =
      namespace !== null && rawName.startsWith(`${namespace}:`);
    const name = hasExplicitNamespace
      ? rawName.slice(namespace.length + 1)
      : rawName;

    node.name = name;
    node.namespace = namespace;
    node.hasExplicitNamespace = hasExplicitNamespace;
  };

  /**
   * @param {AstNode} node
   */
  const restoreNameAndValue = (node) => {
    switch (node.type) {
      case "element":
        restoreName(node);
        for (const attr of node.attrs) {
          restoreName(attr);
          if (!attr.valueSpan) {
            attr.value = null;
          } else {
            attr.value = attr.valueSpan.toString();
            if (/["']/.test(attr.value[0])) {
              attr.value = attr.value.slice(1, -1);
            }
          }
        }
        break;
      case "comment":
        node.value = node.sourceSpan
          .toString()
          .slice("<!--".length, -"-->".length);
        break;
      case "text":
        node.value = node.sourceSpan.toString();
        break;
      // No default
    }
  };

  const lowerCaseIfFn = (text, fn) => {
    const lowerCasedText = text.toLowerCase();
    return fn(lowerCasedText) ? lowerCasedText : text;
  };
  const normalizeName = (node) => {
    if (node.type === "element") {
      if (
        normalizeTagName &&
        (!node.namespace ||
          node.namespace === node.tagDefinition.implicitNamespacePrefix ||
          isUnknownNamespace(node))
      ) {
        node.name = lowerCaseIfFn(node.name, (lowerCasedName) =>
          HTML_TAGS.has(lowerCasedName)
        );
      }

      if (normalizeAttributeName) {
        for (const attr of node.attrs) {
          if (!attr.namespace) {
            attr.name = lowerCaseIfFn(
              attr.name,
              (lowerCasedAttrName) =>
                HTML_ELEMENT_ATTRIBUTES.has(node.name) &&
                (HTML_ELEMENT_ATTRIBUTES.get("*").has(lowerCasedAttrName) ||
                  HTML_ELEMENT_ATTRIBUTES.get(node.name).has(
                    lowerCasedAttrName
                  ))
            );
          }
        }
      }
    }
  };

  const fixSourceSpan = (node) => {
    if (node.sourceSpan && node.endSourceSpan) {
      node.sourceSpan = new ParseSourceSpan(
        node.sourceSpan.start,
        node.endSourceSpan.end
      );
    }
  };

  /**
   * @param {AstNode} node
   */
  const addTagDefinition = (node) => {
    if (node.type === "element") {
      const tagDefinition = getHtmlTagDefinition(
        isTagNameCaseSensitive ? node.name : node.name.toLowerCase()
      );
      if (
        !node.namespace ||
        node.namespace === tagDefinition.implicitNamespacePrefix ||
        isUnknownNamespace(node)
      ) {
        node.tagDefinition = tagDefinition;
      } else {
        node.tagDefinition = getHtmlTagDefinition(""); // the default one
      }
    }
  };

  visitAll(
    new (class extends RecursiveVisitor {
      visit(node) {
        restoreNameAndValue(node);
        addTagDefinition(node);
        normalizeName(node);
        fixSourceSpan(node);
      }
    })(),
    rootNodes
  );

  return rootNodes;
}

function shouldParseVueRootNodeAsHtml(node, options) {
  if (node.type !== "element" || node.name !== "template") {
    return false;
  }
  const language = node.attrs.find((attr) => attr.name === "lang")?.value;
  return !language || inferParser(options, { language }) === "html";
}

function throwParseError(error) {
  const {
    msg,
    span: { start, end },
  } = error;
  throw createError(msg, {
    loc: {
      start: { line: start.line + 1, column: start.col + 1 },
      end: { line: end.line + 1, column: end.col + 1 },
    },
    cause: error,
  });
}

/**
 * @param {string} text
 * @param {ParseOptions} parseOptions
 * @param {Options} options
 * @param {boolean} shouldParseFrontMatter
 */
function parse(
  text,
  parseOptions,
  options = {},
  shouldParseFrontMatter = true
) {
  const { frontMatter, content } = shouldParseFrontMatter
    ? parseFrontMatter(text)
    : { frontMatter: null, content: text };

  const file = new ParseSourceFile(text, options.filepath);
  const start = new ParseLocation(file, 0, 0, 0);
  const end = start.moveBy(text.length);
  const rawAst = {
    type: "root",
    sourceSpan: new ParseSourceSpan(start, end),
    children: ngHtmlParser(content, parseOptions, options),
  };

  if (frontMatter) {
    const start = new ParseLocation(file, 0, 0, 0);
    const end = start.moveBy(frontMatter.raw.length);
    frontMatter.sourceSpan = new ParseSourceSpan(start, end);
    rawAst.children.unshift(frontMatter);
  }

  const ast = new Node(rawAst);

  const parseSubHtml = (subContent, startSpan) => {
    const { offset } = startSpan;
    const fakeContent = text.slice(0, offset).replaceAll(/[^\n\r]/g, " ");
    const realContent = subContent;
    const subAst = parse(
      fakeContent + realContent,
      parseOptions,
      options,
      false
    );
    // @ts-expect-error
    subAst.sourceSpan = new ParseSourceSpan(
      startSpan,
      // @ts-expect-error
      subAst.children.at(-1).sourceSpan.end
    );
    // @ts-expect-error
    const firstText = subAst.children[0];
    if (firstText.length === offset) {
      /* c8 ignore next */ // @ts-expect-error
      subAst.children.shift();
    } else {
      firstText.sourceSpan = new ParseSourceSpan(
        firstText.sourceSpan.start.moveBy(offset),
        firstText.sourceSpan.end
      );
      firstText.value = firstText.value.slice(offset);
    }
    return subAst;
  };

  ast.walk((node) => {
    if (node.type === "comment") {
      const ieConditionalComment = parseIeConditionalComment(
        node,
        parseSubHtml
      );
      if (ieConditionalComment) {
        node.parent.replaceChild(node, ieConditionalComment);
      }
    }
  });

  return ast;
}

/**
 * @param {ParseOptions} parseOptions
 */
function createParser(parseOptions) {
  return {
    parse: (text, options) => parse(text, parseOptions, options),
    hasPragma,
    astFormat: "html",
    locStart,
    locEnd,
  };
}

/** @type {ParseOptions} */
const HTML_PARSE_OPTIONS = {
  name: "html",
  normalizeTagName: true,
  normalizeAttributeName: true,
  allowHtmComponentClosingTags: true,
};

// HTML
export const html = createParser(HTML_PARSE_OPTIONS);
// Angular
export const angular = createParser({ name: "angular" });
// Vue
export const vue = createParser({
  name: "vue",
  isTagNameCaseSensitive: true,
  shouldParseAsRawText(tagName, prefix, hasParent, attrs) {
    return (
      tagName.toLowerCase() !== "html" &&
      !hasParent &&
      (tagName !== "template" ||
        attrs.some(
          ({ name, value }) =>
            name === "lang" &&
            value !== "html" &&
            value !== "" &&
            value !== undefined
        ))
    );
  },
});
// Lightning Web Components
export const lwc = createParser({ name: "lwc", canSelfClose: false });

~~~

**Result 3**

~~~
exit code 0, 0.2s
import {
  breakParent,
  group,
  hardline,
  indent,
  line,
  fill,
  softline,
} from "../document/builders.js";
import { mapDoc, replaceEndOfLine } from "../document/utils.js";
import printFrontMatter from "../utils/front-matter/print.js";
import {
  printClosingTag,
  printClosingTagSuffix,
  needsToBorrowPrevClosingTagEndMarker,
  printOpeningTagPrefix,
  printOpeningTag,
} from "./print/tag.js";
import { printImgSrcset, printClassNames } from "./syntax-attribute.js";
import {
  printVueFor,
  printVueBindings,
  isVueEventBindingExpression,
} from "./syntax-vue.js";
import {
  isScriptLikeTag,
  isVueNonHtmlBlock,
  inferElementParser,
  htmlTrimPreserveIndentation,
  dedentString,
  isVueSlotAttribute,
  isVueSfcBindingsAttribute,
  getTextValueParts,
  getUnescapedAttributeValue,
} from "./utils/index.js";
import isVueSfcWithTypescriptScript from "./utils/is-vue-sfc-with-typescript-script.js";
import getNodeContent from "./get-node-content.js";

async function printEmbeddedAttributeValue(path, htmlTextToDoc, options) {
  const { node } = path;
  const isKeyMatched = (patterns) =>
    new RegExp(patterns.join("|")).test(node.fullName);

  let shouldHug = false;

  const __onHtmlBindingRoot = (root, options) => {
    const rootNode =
      root.type === "NGRoot"
        ? root.node.type === "NGMicrosyntax" &&
          root.node.body.length === 1 &&
          root.node.body[0].type === "NGMicrosyntaxExpression"
          ? root.node.body[0].expression
          : root.node
        : root.type === "JsExpressionRoot"
        ? root.node
        : root;
    if (
      rootNode &&
      (rootNode.type === "ObjectExpression" ||
        rootNode.type === "ArrayExpression" ||
        ((options.parser === "__vue_expression" ||
          options.parser === "__vue_ts_expression") &&
          (rootNode.type === "TemplateLiteral" ||
            rootNode.type === "StringLiteral")))
    ) {
      shouldHug = true;
    }
  };

  const printHug = (doc) => group(doc);
  const printExpand = (doc, canHaveTrailingWhitespace = true) =>
    group([indent([softline, doc]), canHaveTrailingWhitespace ? softline : ""]);
  const printMaybeHug = (doc) => (shouldHug ? printHug(doc) : printExpand(doc));

  const attributeTextToDoc = (code, opts) =>
    htmlTextToDoc(code, {
      __onHtmlBindingRoot,
      __embeddedInHtml: true,
      ...opts,
    });
  const value = getUnescapedAttributeValue(node);

  if (
    node.fullName === "srcset" &&
    (node.parent.fullName === "img" || node.parent.fullName === "source")
  ) {
    return printExpand(printImgSrcset(value));
  }

  if (
    node.fullName === "class" &&
    !options.parentParser &&
    !value.includes("{{")
  ) {
    return printClassNames(value);
  }

  if (
    node.fullName === "style" &&
    !options.parentParser &&
    !value.includes("{{")
  ) {
    return printExpand(
      await attributeTextToDoc(value, {
        parser: "css",
        __isHTMLStyleAttribute: true,
      })
    );
  }

  if (options.parser === "vue") {
    if (node.fullName === "v-for") {
      return printVueFor(path, attributeTextToDoc, options);
    }

    if (isVueSlotAttribute(node) || isVueSfcBindingsAttribute(node, options)) {
      return printVueBindings(path, attributeTextToDoc, options);
    }

    /**
     *     @click="jsStatement"
     *     @click="jsExpression"
     *     v-on:click="jsStatement"
     *     v-on:click="jsExpression"
     */
    const vueEventBindingPatterns = ["^@", "^v-on:"];
    /**
     *     :class="vueExpression"
     *     v-bind:id="vueExpression"
     */
    const vueExpressionBindingPatterns = ["^:", "^v-bind:"];
    /**
     *     v-if="jsExpression"
     */
    const jsExpressionBindingPatterns = ["^v-"];

    if (isKeyMatched(vueEventBindingPatterns)) {
      const parser = isVueEventBindingExpression(value)
        ? isVueSfcWithTypescriptScript(path, options)
          ? "__ts_expression"
          : "__js_expression"
        : isVueSfcWithTypescriptScript(path, options)
        ? "__vue_ts_event_binding"
        : "__vue_event_binding";
      return printMaybeHug(await attributeTextToDoc(value, { parser }));
    }

    if (isKeyMatched(vueExpressionBindingPatterns)) {
      return printMaybeHug(
        await attributeTextToDoc(value, {
          parser: isVueSfcWithTypescriptScript(path, options)
            ? "__vue_ts_expression"
            : "__vue_expression",
        })
      );
    }

    if (isKeyMatched(jsExpressionBindingPatterns)) {
      return printMaybeHug(
        await attributeTextToDoc(value, {
          parser: isVueSfcWithTypescriptScript(path, options)
            ? "__ts_expression"
            : "__js_expression",
        })
      );
    }
  }

  if (options.parser === "angular") {
    const ngTextToDoc = (code, opts) =>
      // angular does not allow trailing comma
      attributeTextToDoc(code, { ...opts, trailingComma: "none" });

    /**
     *     *directive="angularDirective"
     */
    const ngDirectiveBindingPatterns = ["^\\*"];
    /**
     *     (click)="angularStatement"
     *     on-click="angularStatement"
     */
    const ngStatementBindingPatterns = ["^\\(.+\\)$", "^on-"];
    /**
     *     [target]="angularExpression"
     *     bind-target="angularExpression"
     *     [(target)]="angularExpression"
     *     bindon-target="angularExpression"
     */
    const ngExpressionBindingPatterns = [
      "^\\[.+\\]$",
      "^bind(on)?-",
      // Unofficial rudimentary support for some of the most used directives of AngularJS 1.x
      "^ng-(if|show|hide|class|style)$",
    ];
    /**
     *     i18n="longDescription"
     *     i18n-attr="longDescription"
     */
    const ngI18nPatterns = ["^i18n(-.+)?$"];

    if (isKeyMatched(ngStatementBindingPatterns)) {
      return printMaybeHug(await ngTextToDoc(value, { parser: "__ng_action" }));
    }

    if (isKeyMatched(ngExpressionBindingPatterns)) {
      return printMaybeHug(
        await ngTextToDoc(value, { parser: "__ng_binding" })

...[7060 characters omitted]...
geIfConditionalStartEndCommentIntoElementOpeningTag(
  ast /*, options */
) {
  /**
   *     <!--[if ...]><!--><target><!--<![endif]-->
   */
  const isTarget = (node) =>
    node.type === "element" &&
    node.prev?.type === "ieConditionalStartComment" &&
    node.prev.sourceSpan.end.offset === node.startSourceSpan.start.offset &&
    node.firstChild?.type === "ieConditionalEndComment" &&
    node.firstChild.sourceSpan.start.offset === node.startSourceSpan.end.offset;
  ast.walk((node) => {
    if (node.children) {
      for (let i = 0; i < node.children.length; i++) {
        const child = node.children[i];
        if (!isTarget(child)) {
          continue;
        }

        const ieConditionalStartComment = child.prev;
        const ieConditionalEndComment = child.firstChild;

        // ieConditionalStartComment
        node.removeChild(ieConditionalStartComment);
        i--; // because a node was removed

        const startSourceSpan = new ParseSourceSpan(
          ieConditionalStartComment.sourceSpan.start,
          ieConditionalEndComment.sourceSpan.end
        );
        const sourceSpan = new ParseSourceSpan(
          startSourceSpan.start,
          child.sourceSpan.end
        );

        child.condition = ieConditionalStartComment.condition;
        child.sourceSpan = sourceSpan;
        child.startSourceSpan = startSourceSpan;
        child.removeChild(ieConditionalEndComment);
      }
    }
  });
}

function mergeNodeIntoText(ast, shouldMerge, getValue) {
  ast.walk((node) => {
    if (node.children) {
      for (let i = 0; i < node.children.length; i++) {
        const child = node.children[i];

        if (child.type !== "text" && !shouldMerge(child)) {
          continue;
        }

        if (child.type !== "text") {
          child.type = "text";
          child.value = getValue(child);
        }

        const prevChild = child.prev;
        if (!prevChild || prevChild.type !== "text") {
          continue;
        }

        prevChild.value += child.value;
        prevChild.sourceSpan = new ParseSourceSpan(
          prevChild.sourceSpan.start,
          child.sourceSpan.end
        );

        node.removeChild(child);
        i--; // because a node was removed
      }
    }
  });
}

function mergeCdataIntoText(ast /*, options */) {
  return mergeNodeIntoText(
    ast,
    (node) => node.type === "cdata",
    (node) => `<![CDATA[${node.value}]]>`
  );
}

function mergeSimpleElementIntoText(ast /*, options */) {
  const isSimpleElement = (node) =>
    node.type === "element" &&
    node.attrs.length === 0 &&
    node.children.length === 1 &&
    node.firstChild.type === "text" &&
    !htmlWhitespaceUtils.hasWhitespaceCharacter(node.children[0].value) &&
    !node.firstChild.hasLeadingSpaces &&
    !node.firstChild.hasTrailingSpaces &&
    node.isLeadingSpaceSensitive &&
    !node.hasLeadingSpaces &&
    node.isTrailingSpaceSensitive &&
    !node.hasTrailingSpaces &&
    node.prev?.type === "text" &&
    node.next?.type === "text";
  ast.walk((node) => {
    if (node.children) {
      for (let i = 0; i < node.children.length; i++) {
        const child = node.children[i];
        if (!isSimpleElement(child)) {
          continue;
        }

        const prevChild = child.prev;
        const nextChild = child.next;
        prevChild.value +=
          `<${child.rawName}>` +
          child.firstChild.value +
          `</${child.rawName}>` +
          nextChild.value;
        prevChild.sourceSpan = new ParseSourceSpan(
          prevChild.sourceSpan.start,
          nextChild.sourceSpan.end
        );
        prevChild.isTrailingSpaceSensitive = nextChild.isTrailingSpaceSensitive;
        prevChild.hasTrailingSpaces = nextChild.hasTrailingSpaces;

        node.removeChild(child);
        i--; // because a node was removed
        node.removeChild(nextChild);
      }
    }
  });
}

function extractInterpolation(ast, options) {
  if (options.parser === "html") {
    return;
  }

  const interpolationRegex = /{{(.+?)}}/s;
  ast.walk((node) => {
    if (!canHaveInterpolation(node)) {
      return;
    }

    for (const child of node.children) {
      if (child.type !== "text") {
        continue;
      }

      let startSourceSpan = child.sourceSpan.start;
      let endSourceSpan = null;
      const components = child.value.split(interpolationRegex);
      for (
        let i = 0;
        i < components.length;
        i++, startSourceSpan = endSourceSpan
      ) {
        const value = components[i];

        if (i % 2 === 0) {
          endSourceSpan = startSourceSpan.moveBy(value.length);
          if (value.length > 0) {
            node.insertChildBefore(child, {
              type: "text",
              value,
              sourceSpan: new ParseSourceSpan(startSourceSpan, endSourceSpan),
            });
          }
          continue;
        }

        endSourceSpan = startSourceSpan.moveBy(value.length + 4); // `{{` + `}}`
        node.insertChildBefore(child, {
          type: "interpolation",
          sourceSpan: new ParseSourceSpan(startSourceSpan, endSourceSpan),
          children:
            value.length === 0
              ? []
              : [
                  {
                    type: "text",
                    value,
                    sourceSpan: new ParseSourceSpan(
                      startSourceSpan.moveBy(2),
                      endSourceSpan.moveBy(-2)
                    ),
                  },
                ],
        });
      }

      node.removeChild(child);
    }
  });
}

/**
 * - add `hasLeadingSpaces` field
 * - add `hasTrailingSpaces` field
 * - add `hasDanglingSpaces` field for parent nodes
 * - add `isWhitespaceSensitive`, `isIndentationSensitive` field for text nodes
 * - remove insensitive whitespaces
 */
function extractWhitespaces(ast /*, options*/) {
  ast.walk((node) => {
    if (!node.children) {
      return;
    }

    if (
      node.children.length === 0 ||
      (node.children.length === 1 &&
        node.children[0].type === "text" &&
        htmlWhitespaceUtils.trim(node.children[0].value).length === 0)
    ) {
      node.hasDanglingSpaces = node.children.length > 0;
      node.children = [];
      return;
    }

    const isWhitespaceSensitive = isWhitespaceSensitiveNode(node);
    const isIndentationSensitive = isIndentationSensitiveNode(node);

    if (!isWhitespaceSensitive) {
      for (let i = 0; i < node.children.length; i++) {
        const child = node.children[i];
        if (child.type !== "text") {
          continue;
        }

        const { leadingWhitespace, text, trailingWhitespace } =
          getLeadingAndTrailingHtmlWhitespace(child.value);

        const prevChild = child.prev;
        const nextChild = child.next;

        if (!text) {
          node.removeChild(child);
          i--; // because a node was removed

          if (leadingWhitespace || trailingWhitespace) {
            if (prevChild) {
              prevChild.hasTrailingSpaces = true;
            }
            if (nextChild) {
              nextChild.hasLeadingSpaces = true;
            }
          }
        } else {
          child.value = text;
          child.sourceSpan = new ParseSourceSpan(
            child.sourceSpan.start.moveBy(leadingWhitespace.length),
            child.sourceSpan.end.moveBy(-trailingWhitespace.length)
          );

          if (leadingWhitespace) {
            if (prevChild) {
              prevChild.hasTrailingSpaces = true;
            }
            child.hasLeadingSpaces = true;
          }
          if (trailingWhitespace) {
            child.hasTrailingSpaces = true;
            if (nextChild) {
              nextChild.hasLeadingSpaces = true;
            }
          }
        }
      }
    }

    node.isWhitespaceSensitive = isWhitespaceSensitive;
    node.isIndentationSensitive = isIndentationSensitive;
  });
}

function addIsSelfClosing(ast /*, options */) {
  ast.walk((node) => {
    node.isSelfClosing =
      !node.children ||
      (node.type === "element" &&
        (node.tagDefinition.isVoid ||
          // self-closing
          (node.endSourceSpan &&
            node.startSourceSpan.start === node.endSourceSpan.start &&
            node.startSourceSpan.end === node.endSourceSpan.end)));
  });
}

function addHasHtmComponentClosingTag(ast, options) {
  ast.walk((node) => {
    if (node.type !== "element") {
      return;
    }

    node.hasHtmComponentClosingTag =
      node.endSourceSpan &&
      /^<\s*\/\s*\/\s*>$/.test(
        options.originalText.slice(
          node.endSourceSpan.start.offset,
          node.endSourceSpan.end.offset
        )
      );
  });
}

function addCssDisplay(ast, options) {
  ast.walk((node) => {
    node.cssDisplay = getNodeCssStyleDisplay(node, options);
  });
}

/**
 * - add `isLeadingSpaceSensitive` field
 * - add `isTrailingSpaceSensitive` field
 * - add `isDanglingSpaceSensitive` field for parent nodes
 */
function addIsSpaceSensitive(ast, options) {
  ast.walk((node) => {
    const { children } = node;
    if (!children) {
      return;
    }
    if (children.length === 0) {
      node.isDanglingSpaceSensitive = isDanglingSpaceSensitiveNode(node);
      return;
    }
    for (const child of children) {
      child.isLeadingSpaceSensitive = isLeadingSpaceSensitiveNode(
        child,
        options
      );
      child.isTrailingSpaceSensitive = isTrailingSpaceSensitiveNode(
        child,
        options
      );
    }
    for (let index = 0; index < children.length; index++) {
      const child = children[index];
      child.isLeadingSpaceSensitive =
        index === 0
          ? child.isLeadingSpaceSensitive
          : child.prev.isTrailingSpaceSensitive &&
            child.isLeadingSpaceSensitive;
      child.isTrailingSpaceSensitive =
        index === children.length - 1
          ? child.isTrailingSpaceSensitive
          : child.next.isLeadingSpaceSensitive &&
            child.isTrailingSpaceSensitive;
    }
  });
}

export default preprocess;

~~~

#### 4. bash

~~~
sed -n 240,560p src/language-html/utils/index.js; cat src/language-html/utils/is-unknown-namespace.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
    isFrontMatter(node) ||
    (node.next &&
      node.sourceSpan.end &&
      node.sourceSpan.end.line + 1 < node.next.sourceSpan.start.line)
  );
}

/** firstChild leadingSpaces and lastChild trailingSpaces */
function forceBreakContent(node) {
  return (
    forceBreakChildren(node) ||
    (node.type === "element" &&
      node.children.length > 0 &&
      (["body", "script", "style"].includes(node.name) ||
        node.children.some((child) => hasNonTextChild(child)))) ||
    (node.firstChild &&
      node.firstChild === node.lastChild &&
      node.firstChild.type !== "text" &&
      hasLeadingLineBreak(node.firstChild) &&
      (!node.lastChild.isTrailingSpaceSensitive ||
        hasTrailingLineBreak(node.lastChild)))
  );
}

/** spaces between children */
function forceBreakChildren(node) {
  return (
    node.type === "element" &&
    node.children.length > 0 &&
    (["html", "head", "ul", "ol", "select"].includes(node.name) ||
      (node.cssDisplay.startsWith("table") && node.cssDisplay !== "table-cell"))
  );
}

function preferHardlineAsLeadingSpaces(node) {
  return (
    preferHardlineAsSurroundingSpaces(node) ||
    (node.prev && preferHardlineAsTrailingSpaces(node.prev)) ||
    hasSurroundingLineBreak(node)
  );
}

function preferHardlineAsTrailingSpaces(node) {
  return (
    preferHardlineAsSurroundingSpaces(node) ||
    (node.type === "element" && node.fullName === "br") ||
    hasSurroundingLineBreak(node)
  );
}

function hasSurroundingLineBreak(node) {
  return hasLeadingLineBreak(node) && hasTrailingLineBreak(node);
}

function hasLeadingLineBreak(node) {
  return (
    node.hasLeadingSpaces &&
    (node.prev
      ? node.prev.sourceSpan.end.line < node.sourceSpan.start.line
      : node.parent.type === "root" ||
        node.parent.startSourceSpan.end.line < node.sourceSpan.start.line)
  );
}

function hasTrailingLineBreak(node) {
  return (
    node.hasTrailingSpaces &&
    (node.next
      ? node.next.sourceSpan.start.line > node.sourceSpan.end.line
      : node.parent.type === "root" ||
        (node.parent.endSourceSpan &&
          node.parent.endSourceSpan.start.line > node.sourceSpan.end.line))
  );
}

function preferHardlineAsSurroundingSpaces(node) {
  switch (node.type) {
    case "ieConditionalComment":
    case "comment":
    case "directive":
      return true;
    case "element":
      return ["script", "select"].includes(node.name);
  }
  return false;
}

function getLastDescendant(node) {
  return node.lastChild ? getLastDescendant(node.lastChild) : node;
}

function hasNonTextChild(node) {
  return node.children?.some((child) => child.type !== "text");
}

function inferParserByTypeAttribute(type) {
  if (!type) {
    return;
  }

  switch (type) {
    case "module":
    case "text/javascript":
    case "text/babel":
    case "application/javascript":
      return "babel";

    case "application/x-typescript":
      return "typescript";

    case "text/markdown":
      return "markdown";

    case "text/html":
      return "html";

    case "text/x-handlebars-template":
      return "glimmer";

    default:
      if (
        type.endsWith("json") ||
        type.endsWith("importmap") ||
        type === "speculationrules"
      ) {
        return "json";
      }
  }
}

function inferScriptParser(node, options) {
  const { name, attrMap } = node;

  if (name !== "script" || Object.hasOwn(attrMap, "src")) {
    return;
  }

  const { type, lang } = node.attrMap;

  if (!lang && !type) {
    return "babel";
  }

  return (
    inferParser(options, { language: lang }) ?? inferParserByTypeAttribute(type)
  );
}

function inferVueSfcBlockParser(node, options) {
  if (!isVueNonHtmlBlock(node, options)) {
    return;
  }
  const { attrMap } = node;

  if (Object.hasOwn(attrMap, "src")) {
    return;
  }

  const { type, lang } = attrMap;

  return (
    inferParser(options, { language: lang }) ?? inferParserByTypeAttribute(type)
  );
}

function inferStyleParser(node, options) {
  if (node.name !== "style") {
    return;
  }
  const { lang } = node.attrMap;
  return lang ? inferParser(options, { language: lang }) : "css";
}

function inferElementParser(node, options) {
  return (
    inferScriptParser(node, options) ??
    inferStyleParser(node, options) ??
    inferVueSfcBlockParser(node, options)
  );
}

function isBlockLikeCssDisplay(cssDisplay) {
  return (
    cssDisplay === "block" ||
    cssDisplay === "list-item" ||
    cssDisplay.startsWith("table")
  );
}

function isFirstChildLeadingSpaceSensitiveCssDisplay(cssDisplay) {
  return !isBlockLikeCssDisplay(cssDisplay) && cssDisplay !== "inline-block";
}

function isLastChildTrailingSpaceSensitiveCssDisplay(cssDisplay) {
  return !isBlockLikeCssDisplay(cssDisplay) && cssDisplay !== "inline-block";
}

function isPrevTrailingSpaceSensitiveCssDisplay(cssDisplay) {
  return !isBlockLikeCssDisplay(cssDisplay);
}

function isNextLeadingSpaceSensitiveCssDisplay(cssDisplay) {
  return !isBlockLikeCssDisplay(cssDisplay);
}

function isDanglingSpaceSensitiveCssDisplay(cssDisplay) {
  return !isBlockLikeCssDisplay(cssDisplay) && cssDisplay !== "inline-block";
}

function isPreLikeNode(node) {
  return getNodeCssStyleWhiteSpace(node).startsWith("pre");
}

function hasParent(node, fn) {
  let current = node;

  while (current) {
    if (fn(current)) {
      return true;
    }

    current = current.parent;
  }

  return false;
}

function getNodeCssStyleDisplay(node, options) {
  // Every root block in Vue SFC is a block
  if (isVueSfcBlock(node, options)) {
    return "block";
  }

  if (node.prev?.type === "comment") {
    // <!-- display: block -->
    const match = node.prev.value.match(/^\s*display:\s*([a-z]+)\s*$/);
    if (match) {
      return match[1];
    }
  }

  let isInSvgForeignObject = false;
  if (node.type === "element" && node.namespace === "svg") {
    if (hasParent(node, (parent) => parent.fullName === "svg:foreignObject")) {
      isInSvgForeignObject = true;
    } else {
      return node.name === "svg" ? "inline-block" : "block";
    }
  }

  switch (options.htmlWhitespaceSensitivity) {
    case "strict":
      return "inline";
    case "ignore":
      return "block";
    default:
      return (
        (node.type === "element" &&
          (!node.namespace ||
            isInSvgForeignObject ||
            isUnknownNamespace(node)) &&
          CSS_DISPLAY_TAGS[node.name]) ||
        CSS_DISPLAY_DEFAULT
      );
  }
}

function getNodeCssStyleWhiteSpace(node) {
  return (
    (node.type === "element" &&
      (!node.namespace || isUnknownNamespace(node)) &&
      CSS_WHITE_SPACE_TAGS[node.name]) ||
    CSS_WHITE_SPACE_DEFAULT
  );
}

function getMinIndentation(text) {
  let minIndentation = Number.POSITIVE_INFINITY;

  for (const lineText of text.split("\n")) {
    if (lineText.length === 0) {
      continue;
    }

    const indentation = htmlWhitespaceUtils.getLeadingWhitespaceCount(lineText);
    if (indentation === 0) {
      return 0;
    }

    if (lineText.length === indentation) {
      continue;
    }

    if (indentation < minIndentation) {
      minIndentation = indentation;
    }
  }

  return minIndentation === Number.POSITIVE_INFINITY ? 0 : minIndentation;
}

function dedentString(text, minIndent = getMinIndentation(text)) {
  return minIndent === 0
    ? text
    : text
        .split("\n")
        .map((lineText) => lineText.slice(minIndent))
        .join("\n");
}

function unescapeQuoteEntities(text) {
  return text.replaceAll("&apos;", "'").replaceAll("&quot;", '"');
}

function getUnescapedAttributeValue(node) {
  return unescapeQuoteEntities(node.value);
}

// top-level elements (excluding <template>, <style> and <script>) in Vue SFC are considered custom block
// See https://vue-loader.vuejs.org/spec.html for detail
const vueRootElementsSet = new Set(["template", "style", "script"]);
function isUnknownNamespace(node) {
  return (
    node.type === "element" &&
    !node.hasExplicitNamespace &&
    !["html", "svg"].includes(node.namespace)
  );
}

export default isUnknownNamespace;

~~~

#### 5. bash

~~~
sed -n 225,420p src/language-html/embed.js; cat src/language-html/get-node-content.js src/language-html/ast.js; sed -n 225,290p src/language-html/print/tag.js; cat src/language-html/print/element.js; grep -n "script\|style" src/language-html/constants.evaluate.js src/language-html/clean.js src/main/massage-ast.js
~~~

**Result 5**

~~~
exit code 0, 0.3s
    if (interpolationRegex.test(value)) {
      const parts = [];
      for (const [index, part] of value.split(interpolationRegex).entries()) {
        if (index % 2 === 0) {
          parts.push(replaceEndOfLine(part));
        } else {
          try {
            parts.push(
              group([
                "{{",
                indent([
                  line,
                  await ngTextToDoc(part, {
                    parser: "__ng_interpolation",
                    __isInHtmlInterpolation: true, // to avoid unexpected `}}`
                  }),
                ]),
                line,
                "}}",
              ])
            );
          } catch {
            parts.push("{{", replaceEndOfLine(part), "}}");
          }
        }
      }
      return group(parts);
    }
  }

  return null;
}

function embed(path, options) {
  const { node } = path;

  switch (node.type) {
    case "element":
      if (isScriptLikeTag(node) || node.type === "interpolation") {
        // Fall through to "text"
        return;
      }

      if (!node.isSelfClosing && isVueNonHtmlBlock(node, options)) {
        const parser = inferElementParser(node, options);
        if (!parser) {
          return;
        }

        return async (textToDoc, print) => {
          const content = getNodeContent(node, options);
          let isEmpty = /^\s*$/.test(content);
          let doc = "";
          if (!isEmpty) {
            doc = await textToDoc(htmlTrimPreserveIndentation(content), {
              parser,
              __embeddedInHtml: true,
            });
            isEmpty = doc === "";
          }

          return [
            printOpeningTagPrefix(node, options),
            group(printOpeningTag(path, options, print)),
            isEmpty ? "" : hardline,
            doc,
            isEmpty ? "" : hardline,
            printClosingTag(node, options),
            printClosingTagSuffix(node, options),
          ];
        };
      }
      break;

    case "text":
      if (isScriptLikeTag(node.parent)) {
        const parser = inferElementParser(node.parent, options);
        if (parser) {
          return async (textToDoc) => {
            const value =
              parser === "markdown"
                ? dedentString(node.value.replace(/^[^\S\n]*\n/, ""))
                : node.value;
            const textToDocOptions = { parser, __embeddedInHtml: true };
            if (options.parser === "html" && parser === "babel") {
              let sourceType = "script";
              const { attrMap } = node.parent;
              if (
                attrMap &&
                (attrMap.type === "module" ||
                  (attrMap.type === "text/babel" &&
                    attrMap["data-type"] === "module"))
              ) {
                sourceType = "module";
              }
              textToDocOptions.__babelSourceType = sourceType;
            }

            return [
              breakParent,
              printOpeningTagPrefix(node, options),
              await textToDoc(value, textToDocOptions, {
                stripTrailingHardline: true,
              }),
              printClosingTagSuffix(node, options),
            ];
          };
        }
      } else if (node.parent.type === "interpolation") {
        return async (textToDoc) => {
          const textToDocOptions = {
            __isInHtmlInterpolation: true, // to avoid unexpected `}}`
            __embeddedInHtml: true,
          };
          if (options.parser === "angular") {
            textToDocOptions.parser = "__ng_interpolation";
            textToDocOptions.trailingComma = "none";
          } else if (options.parser === "vue") {
            textToDocOptions.parser = isVueSfcWithTypescriptScript(
              path,
              options
            )
              ? "__vue_ts_expression"
              : "__vue_expression";
          } else {
            textToDocOptions.parser = "__js_expression";
          }

          return [
            indent([line, await textToDoc(node.value, textToDocOptions)]),
            node.parent.next &&
            needsToBorrowPrevClosingTagEndMarker(node.parent.next)
              ? " "
              : line,
          ];
        };
      }
      break;

    case "attribute":
      if (!node.value) {
        break;
      }

      // lit-html: html`<my-element obj=${obj}></my-element>`
      if (
        /^PRETTIER_HTML_PLACEHOLDER_\d+_\d+_IN_JS$/.test(
          options.originalText.slice(
            node.valueSpan.start.offset,
            node.valueSpan.end.offset
          )
        )
      ) {
        return [node.rawName, "=", node.value];
      }

      // lwc: html`<my-element data-for={value}></my-element>`
      if (options.parser === "lwc") {
        const interpolationRegex = /^{.*}$/s;
        if (
          interpolationRegex.test(
            options.originalText.slice(
              node.valueSpan.start.offset,
              node.valueSpan.end.offset
            )
          )
        ) {
          return [node.rawName, "=", node.value];
        }
      }

      return async (textToDoc) => {
        const embeddedAttributeValueDoc = await printEmbeddedAttributeValue(
          path,
          (code, opts) =>
            // strictly prefer single quote to avoid unnecessary html entity escape
            textToDoc(code, {
              __isInHtmlAttribute: true,
              __embeddedInHtml: true,
              ...opts,
            }),
          options
        );
        if (embeddedAttributeValueDoc) {
          return [
            node.rawName,
            '="',
            group(
              mapDoc(embeddedAttributeValueDoc, (doc) =>
                typeof doc === "string" ? doc.replaceAll('"', "&quot;") : doc
              )
            ),
            '"',
          ];
        }
      };
import {
  needsToBorrowParentClosingTagStartMarker,
  printClosingTagStartMarker,
  needsToBorrowLastChildClosingTagEndMarker,
  printClosingTagEndMarker,

...[792 characters omitted]...
etNodeContent;
const NODES_KEYS = {
  attrs: true,
  children: true,
};

const NON_ENUMERABLE_PROPERTIES = new Set(["parent"]);

// TODO: typechecking is problematic for this class because of this issue:
// https://github.com/microsoft/TypeScript/issues/26811

class Node {
  constructor(nodeOrProperties = {}) {
    for (const property of new Set([
      ...NON_ENUMERABLE_PROPERTIES,
      ...Object.keys(nodeOrProperties),
    ])) {
      this.setProperty(property, nodeOrProperties[property]);
    }
  }

  setProperty(property, value) {
    if (this[property] === value) {
      return;
    }

    if (property in NODES_KEYS) {
      value = value.map((node) => this.createChild(node));
    }

    if (!NON_ENUMERABLE_PROPERTIES.has(property)) {
      this[property] = value;
      return;
    }

    Object.defineProperty(this, property, {
      value,
      enumerable: false,
      configurable: true,
    });
  }

  map(fn) {
    /** @type{any} */
    let newNode;

    for (const NODES_KEY in NODES_KEYS) {
      const nodes = this[NODES_KEY];
      if (nodes) {
        const mappedNodes = mapNodesIfChanged(nodes, (node) => node.map(fn));
        if (newNode !== nodes) {
          if (!newNode) {
            // @ts-expect-error
            newNode = new Node({ parent: this.parent });
          }
          newNode.setProperty(NODES_KEY, mappedNodes);
        }
      }
    }

    if (newNode) {
      for (const key in this) {
        if (!(key in NODES_KEYS)) {
          newNode[key] = this[key];
        }
      }
    }

    return fn(newNode || this);
  }

  walk(fn) {
    for (const NODES_KEY in NODES_KEYS) {
      const nodes = this[NODES_KEY];
      if (nodes) {
        for (let i = 0; i < nodes.length; i++) {
          nodes[i].walk(fn);
        }
      }
    }
    fn(this);
  }

  createChild(nodeOrProperties) {
    const node =
      nodeOrProperties instanceof Node
        ? nodeOrProperties.clone()
        : new Node(nodeOrProperties);
    node.setProperty("parent", this);
    return node;
  }

  /**
   * @param {Node} [target]
   * @param {Object} [node]
   */
  insertChildBefore(target, node) {
    // @ts-expect-error
    this.children.splice(
      // @ts-expect-error
      this.children.indexOf(target),
      0,
      this.createChild(node)
    );
  }

  /**
   * @param {Node} [child]
   */
  removeChild(child) {
    // @ts-expect-error
    this.children.splice(this.children.indexOf(child), 1);
  }

  /**
   * @param {Node} [target]
   * @param {Object} [node]
   */
  replaceChild(target, node) {
    // @ts-expect-error
    this.children[this.children.indexOf(target)] = this.createChild(node);
  }

  clone() {
    return new Node(this);
  }

  get firstChild() {
    // @ts-expect-error
    return this.children?.[0];
  }

  get lastChild() {
    // @ts-expect-error
    return this.children?.[this.children.length - 1];
  }

  get prev() {
    // @ts-expect-error
    return this.parent?.children[this.parent.children.indexOf(this) - 1];
  }

  get next() {
    // @ts-expect-error
    return this.parent?.children[this.parent.children.indexOf(this) + 1];
  }

  // for element and attribute
  get rawName() {
    // @ts-expect-error
    return this.hasExplicitNamespace ? this.fullName : this.name;
  }

  get fullName() {
    // @ts-expect-error
    return this.namespace ? this.namespace + ":" + this.name : this.name;
  }

  get attrMap() {
    return Object.fromEntries(
      // @ts-expect-error
      this.attrs.map((attr) => [attr.fullName, attr.value])
    );
  }
}

function mapNodesIfChanged(nodes, fn) {
  const newNodes = nodes.map(fn);
  return newNodes.some((newNode, index) => newNode !== nodes[index])
    ? newNodes
    : nodes;
}

export { Node };
      : "";
  }

  const ignoreAttributeData =
    node.prev?.type === "comment" &&
    getPrettierIgnoreAttributeCommentData(node.prev.value);

  const hasPrettierIgnoreAttribute =
    typeof ignoreAttributeData === "boolean"
      ? () => ignoreAttributeData
      : Array.isArray(ignoreAttributeData)
      ? (attribute) => ignoreAttributeData.includes(attribute.rawName)
      : () => false;

  const printedAttributes = path.map(
    ({ node: attribute }) =>
      hasPrettierIgnoreAttribute(attribute)
        ? replaceEndOfLine(
            options.originalText.slice(locStart(attribute), locEnd(attribute))
          )
        : print(),
    "attrs"
  );

  const forceNotToBreakAttrContent =
    node.type === "element" &&
    node.fullName === "script" &&
    node.attrs.length === 1 &&
    node.attrs[0].fullName === "src" &&
    node.children.length === 0;

  const shouldPrintAttributePerLine =
    options.singleAttributePerLine &&
    node.attrs.length > 1 &&
    !isVueSfcBlock(node, options);
  const attributeLine = shouldPrintAttributePerLine ? hardline : line;

  /** @type {Doc[]} */
  const parts = [
    indent([
      forceNotToBreakAttrContent ? " " : line,
      join(attributeLine, printedAttributes),
    ]),
  ];

  if (
    /**
     *     123<a
     *       attr
     *           ~
     *       >456
     */
    (node.firstChild &&
      needsToBorrowParentOpeningTagEndMarker(node.firstChild)) ||
    /**
     *     <span
     *       >123<meta
     *                ~
     *     /></span>
     */
    (node.isSelfClosing &&
      needsToBorrowLastChildClosingTagEndMarker(node.parent)) ||
    forceNotToBreakAttrContent
  ) {
    parts.push(node.isSelfClosing ? " " : "");
  } else {
import {
  breakParent,
  dedentToRoot,
  group,
  ifBreak,
  indentIfBreak,
  indent,
  line,
  softline,
} from "../../document/builders.js";
import { replaceEndOfLine } from "../../document/utils.js";
import getNodeContent from "../get-node-content.js";
import {
  shouldPreserveContent,
  isScriptLikeTag,
  isVueCustomBlock,
  forceBreakContent,
} from "../utils/index.js";
import {
  printOpeningTagPrefix,
  printOpeningTag,
  printClosingTagSuffix,
  printClosingTag,
  needsToBorrowPrevClosingTagEndMarker,
  needsToBorrowLastChildClosingTagEndMarker,
} from "./tag.js";
import { printChildren } from "./children.js";

function printElement(path, options, print) {
  const { node } = path;

  if (shouldPreserveContent(node, options)) {
    return [
      printOpeningTagPrefix(node, options),
      group(printOpeningTag(path, options, print)),
      replaceEndOfLine(getNodeContent(node, options)),
      ...printClosingTag(node, options),
      printClosingTagSuffix(node, options),
    ];
  }
  /**
   * do not break:
   *
   *     <div>{{
   *         ~
   *       interpolation
   *     }}</div>
   *            ~
   *
   * exception: break if the opening tag breaks
   *
   *     <div
   *       long
   *           ~
   *       >{{
   *         interpolation
   *       }}</div
   *              ~
   *     >
   */
  const shouldHugContent =
    node.children.length === 1 &&
    node.firstChild.type === "interpolation" &&
    node.firstChild.isLeadingSpaceSensitive &&
    !node.firstChild.hasLeadingSpaces &&
    node.lastChild.isTrailingSpaceSensitive &&
    !node.lastChild.hasTrailingSpaces;

  const attrGroupId = Symbol("element-attr-group-id");

  const printTag = (doc) =>
    group([
      group(printOpeningTag(path, options, print), { id: attrGroupId }),
      doc,
      printClosingTag(node, options),
    ]);

  const printChildrenDoc = (childrenDoc) => {
    if (shouldHugContent) {
      return indentIfBreak(childrenDoc, { groupId: attrGroupId });
    }
    if (
      (isScriptLikeTag(node) || isVueCustomBlock(node, options)) &&
      node.parent.type === "root" &&
      options.parser === "vue" &&
      !options.vueIndentScriptAndStyle
    ) {
      return childrenDoc;
    }
    return indent(childrenDoc);
  };

  const printLineBeforeChildren = () => {
    if (shouldHugContent) {
      return ifBreak(softline, "", { groupId: attrGroupId });
    }
    if (
      node.firstChild.hasLeadingSpaces &&
      node.firstChild.isLeadingSpaceSensitive
    ) {
      return line;
    }
    if (
      node.firstChild.type === "text" &&
      node.isWhitespaceSensitive &&
      node.isIndentationSensitive
    ) {
      return dedentToRoot(softline);
    }
    return softline;
  };

  const printLineAfterChildren = () => {
    const needsToBorrow = node.next
      ? needsToBorrowPrevClosingTagEndMarker(node.next)
      : needsToBorrowLastChildClosingTagEndMarker(node.parent);
    if (needsToBorrow) {
      if (
        node.lastChild.hasTrailingSpaces &&
        node.lastChild.isTrailingSpaceSensitive
      ) {
        return " ";
      }
      return "";
    }
    if (shouldHugContent) {
      return ifBreak(softline, "", { groupId: attrGroupId });
    }
    if (
      node.lastChild.hasTrailingSpaces &&
      node.lastChild.isTrailingSpaceSensitive
    ) {
      return line;
    }
    if (
      (node.lastChild.type === "comment" ||
        (node.lastChild.type === "text" &&
          node.isWhitespaceSensitive &&
          node.isIndentationSensitive)) &&
      new RegExp(
        `\\n[\\t ]{${options.tabWidth * (path.ancestors.length - 1)}}$`
      ).test(node.lastChild.value)
    ) {
      return "";
    }
    return softline;
  };

  if (node.children.length === 0) {
    return printTag(
      node.hasDanglingSpaces && node.isDanglingSpaceSensitive ? line : ""
    );
  }

  return printTag([
    forceBreakContent(node) ? breakParent : "",
    printChildrenDoc([
      printLineBeforeChildren(),
      printChildren(path, options, print),
    ]),
    printLineAfterChildren(),
  ]);
}

export { printElement };
src/language-html/constants.evaluate.js:1:import htmlStyles from "html-styles";
src/language-html/constants.evaluate.js:6:      .filter((htmlStyle) => htmlStyle.style[property])
src/language-html/constants.evaluate.js:12:          .map((tagName) => [tagName, htmlStyle.style[property]])
src/language-html/constants.evaluate.js:26:  script: "block",
src/language-html/constants.evaluate.js:29:  // `noscript` is inline
src/language-html/constants.evaluate.js:30:  // noscript: "inline",

~~~

#### 6. bash

~~~
cat tests/format/html/svg/jsfmt.spec.js tests/format/html/svg/svg.html; cat tests/format/html/svg/__snapshots__/*; git log --oneline -S"svg:style" -- src | cat; grep -rlE "<svg" tests/format | head -40; grep -rln "<script" tests/format --include=*.svg; cat changelog_unreleased/html/*.md changelog_unreleased/TEMPLATE.md; grep -rn "<!\[CDATA" tests/format/html tests/format/vue tests/format/angular --include=*.html --include=*.vue | head -20
~~~

**Result 6**

~~~
exit code 0, 1.7s
run_spec(import.meta, ["html"]);
<!DOCTYPE html>
<html>
  <head>
    <title>SVG</title>
  </head>
  <body>
    <svg width="100" height="100">
      <circle cx="50" cy="50" r="40" stroke="green" stroke-width="4" fill="yellow" />
    </svg>
  </body>
</html>

<svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
<defs /> <style >
    polygon { fill: black }

    div {
  color: white;
      font:18px serif;
      height: 100%;
      overflow: auto;
    }
  </style>

 <g>
  <g><polygon points="5,5 195,10 185,185 10,195" />
      <text>    Text</text></g>
  </g>

  <!-- Common use case: embed HTML text into SVG -->
  <foreignObject x="20" y="20" width="160" height="160">
    <!--
      In the context of SVG embeded into HTML, the XHTML namespace could be avoided, but it is mandatory in the context of an SVG document
    -->
    <div xmlns="http://www.w3.org/1999/xhtml">
    <p>
  123
      </p>
      <span>
        123
        </span>
    </div>
  </foreignObject>
</svg>
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`svg.html format 1`] = `
====================================options=====================================
parsers: ["html"]
printWidth: 80
                                                                                | printWidth
=====================================input======================================
<!DOCTYPE html>
<html>
  <head>
    <title>SVG</title>
  </head>
  <body>
    <svg width="100" height="100">
      <circle cx="50" cy="50" r="40" stroke="green" stroke-width="4" fill="yellow" />
    </svg>
  </body>
</html>

<svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
<defs /> <style >
    polygon { fill: black }

    div {
  color: white;
      font:18px serif;
      height: 100%;
      overflow: auto;
    }
  </style>

 <g>
  <g><polygon points="5,5 195,10 185,185 10,195" />
      <text>    Text</text></g>
  </g>

  <!-- Common use case: embed HTML text into SVG -->
  <foreignObject x="20" y="20" width="160" height="160">
    <!--
      In the context of SVG embeded into HTML, the XHTML namespace could be avoided, but it is mandatory in the context of an SVG document
    -->
    <div xmlns="http://www.w3.org/1999/xhtml">
    <p>
  123
      </p>
      <span>
        123
        </span>
    </div>
  </foreignObject>
</svg>

=====================================output=====================================
<!doctype html>
<html>
  <head>
    <title>SVG</title>
  </head>
  <body>
    <svg width="100" height="100">
      <circle
        cx="50"
        cy="50"
        r="40"
        stroke="green"
        stroke-width="4"
        fill="yellow"
      />
    </svg>
  </body>
</html>

<svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
  <defs />
  <style>
    polygon {
      fill: black;
    }

    div {
      color: white;
      font: 18px serif;
      height: 100%;
      overflow: auto;
    }
  </style>

  <g>
    <g>
      <polygon points="5,5 195,10 185,185 10,195" />
      <text>Text</text>
    </g>
  </g>

  <!-- Common use case: embed HTML text into SVG -->
  <foreignObject x="20" y="20" width="160" height="160">
    <!--
      In the context of SVG embeded into HTML, the XHTML namespace could be avoided, but it is mandatory in the context of an SVG document
    -->
    <div xmlns="http://www.w3.org/1999/xhtml">
      <p>123</p>
      <span> 123 </span>
    </div>
  </foreignObject>
</svg>

================================================================================
`;
5e8a4a115 feat: support HTML/Vue/Angular (#5259)
tests/format/html/basics/with-colon.html
tests/format/html/basics/__snapshots__/jsfmt.spec.js.snap
tests/format/html/svg/svg.html
tests/format/html/svg/__snapshots__/jsfmt.spec.js.snap
tests/format/vue/html-vue/__snapshots__/jsfmt.spec.js.snap
tests/format/vue/html-vue/elastic-header.html
#### Update angular-html-parser (#13578 by @thorn0)

Prettier's fork of Angular's HTML parser was synced with the upstream.
#### Print HTML5 `doctype` in lowercase (#7391 by @fisker)

<!-- prettier-ignore -->
```html
<!-- Input -->
<!DocType html>
<html><head></head><body></body></html>

<!-- Prettier stable -->
<!DOCTYPE html>
<html>
  <head></head>
  <body></body>
</html>

<!-- Prettier main -->
<!doctype html>
<html>
  <head></head>
  <body></body>
</html>
```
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
tests/format/html/cdata/example.html:1:<span><![CDATA[<sender>John Smith</sender>]]></span>
tests/format/html/cdata/example.html:3:<span><![CDATA[1]]> a <![CDATA[2]]></span>
tests/format/html/cdata/example.html:4:<span><![CDATA[1]]> <br> <![CDATA[2]]></span>

~~~

#### 7. bash

~~~
mkdir -p /tmp/t; cat > /tmp/t/a.html <<'E'
<svg>
<style>
a{color:red}
</style>
<style><![CDATA[
a{color:red}
]]></style>
<script>
f( {a:1} ) ; if(a<b){ c( ) }
</script>
<script><![CDATA[
f( {a:1} ) ; if(a<b){ c( ) }
]]></script>
<script></script>
<script href="a.js"/>
<script type="module">
import a from "x" ; await  a
</script>
<script type="application/json">{"a":1,
"b":[1]}</script>
<script type="text/unknown">
  foo   bar
     baz
</script>
<svg:script>
f( {a:1} )
</svg:script>
<svg:style>
a{color:red}
</svg:style>
<g><script>f( {a:1} )</script></g>
<text>x <script>f( {a:1} )</script> y</text>
</svg>
E
for p in html vue angular lwc; do echo "== $p"; node bin/prettier.js --parser $p /tmp/t/a.html || node bin/prettier.cjs --parser $p /tmp/t/a.html;done; ls bin; cat package.json | grep -n '"test\|"jest\|"type"\|"build\|"lint'; git diff package.json | head -30
~~~

**Result 7**

~~~
exit code 0, 10.1s
== html
<svg>
  <style>
    a {
      color: red;
    }
  </style>
  <style>
    <![CDATA[
    a{color:red}
    ]]>
  </style>
  <script>
    f( {a:1} ) ; if(a<b){ c( ) }
  </script>
  <script>
    <![CDATA[ f( {a:1} ) ; if(a<b){ c( ) } ]]>
  </script>
  <script></script>
  <script href="a.js" />
  <script type="module">
    import a from "x" ; await a
  </script>
  <script type="application/json">
    {"a":1, "b":[1]}
  </script>
  <script type="text/unknown">
    foo bar baz
  </script>
  <svg:script>
    f( {a:1} )
  </svg:script>
  <svg:style>
    a {
      color: red;
    }
  </svg:style>
  <g>
    <script>
      f( {a:1} )
    </script>
  </g>
  <text>
    x
    <script>
      f( {a:1} )
    </script>
    y
  </text>
</svg>
== vue
<svg>
<style>
a{color:red}
</style>
<style><![CDATA[
a{color:red}
]]></style>
<script>
f( {a:1} ) ; if(a<b){ c( ) }
</script>
<script><![CDATA[
f( {a:1} ) ; if(a<b){ c( ) }
]]></script>
<script></script>
<script href="a.js"/>
<script type="module">
import a from "x" ; await  a
</script>
<script type="application/json">{"a":1,
"b":[1]}</script>
<script type="text/unknown">
  foo   bar
     baz
</script>
<svg:script>
f( {a:1} )
</svg:script>
<svg:style>
a{color:red}
</svg:style>
<g><script>f( {a:1} )</script></g>
<text>x <script>f( {a:1} )</script> y</text>
</svg>
== angular
<svg>
  <style>
    a {
      color: red;
    }
  </style>
  <style>
    <![CDATA[
    a{color:red}
    ]]>
  </style>
  <script>
    f( {a:1} ) ; if(a<b){ c( ) }
  </script>
  <script>
    <![CDATA[ f( {a:1} ) ; if(a<b){ c( ) } ]]>
  </script>
  <script></script>
  <script href="a.js" />
  <script type="module">
    import a from "x" ; await a
  </script>
  <script type="application/json">
    {"a":1, "b":[1]}
  </script>
  <script type="text/unknown">
    foo bar baz
  </script>
  <svg:script>
    f( {a:1} )
  </svg:script>
  <svg:style>
    a {
      color: red;
    }
  </svg:style>
  <g>
    <script>
      f( {a:1} )
    </script>
  </g>
  <text>
    x
    <script>
      f( {a:1} )
    </script>
    y
  </text>
</svg>
== lwc
[error] ../tmp/t/a.html: SyntaxError: Unexpected closing tag ":svg:script". It may happen when the tag has already been closed by another tag. For more info see https://www.w3.org/TR/html5/syntax.html#closing-elements-that-have-implied-end-tags (18:1)
[error]   16 | <script type="module">
[error]   17 | import a from "x" ; await  a
[error] > 18 | </script>
[error]      | ^^^^^^^^^
[error]   19 | <script type="application/json">{"a":1,
[error]   20 | "b":[1]}</script>
[error]   21 | <script type="text/unknown">
[error] ../tmp/t/a.html: SyntaxError: Unexpected closing tag ":svg:script". It may happen when the tag has already been closed by another tag. For more info see https://www.w3.org/TR/html5/syntax.html#closing-elements-that-have-implied-end-tags (18:1)
[error]   16 | <script type="module">
[error]   17 | import a from "x" ; await  a
[error] > 18 | </script>
[error]      | ^^^^^^^^^
[error]   19 | <script type="application/json">{"a":1,
[error]   20 | "b":[1]}</script>
[error]   21 | <script type="text/unknown">
prettier.cjs
prettier.js
10:  "type": "module",
74:    "jest-docblock": "29.4.3",
137:    "jest": "29.5.0",
138:    "jest-light-runner": "0.4.1",
139:    "jest-snapshot-serializer-ansi": "1.0.0",
140:    "jest-snapshot-serializer-raw": "1.2.0",
141:    "jest-watch-typeahead": "2.2.2",
159:    "test": "cross-env NODE_OPTIONS=--experimental-vm-modules jest --runInBand",
160:    "test:dev-package": "cross-env INSTALL_PACKAGE=1 yarn test",
161:    "test:dist": "cross-env NODE_ENV=production yarn test",
162:    "test:dist-standalone": "cross-env TEST_STANDALONE=1 yarn test:dist",
163:    "test:dist-lint": "eslint --no-eslintrc --no-ignore --no-inline-config --config=./scripts/bundle-eslint-config.cjs \"dist/**/*.{js,cjs,mjs}\"",
168:    "lint": "echo noop",
169:    "lint:typecheck": "tsc",
170:    "lint:eslint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
171:    "lint:changelog": "node ./scripts/lint-changelog.mjs",
172:    "lint:prettier": "prettier . \"!test*\" --check",
173:    "lint:spellcheck": "cspell --no-progress --relative --dot --gitignore",
174:    "lint:deps": "node ./scripts/check-deps.mjs",
178:    "build": "node ./scripts/build/build.mjs",
179:    "build:website": "node ./scripts/build-website.mjs"
diff --git a/package.json b/package.json
index c3d075e45..3235a6daa 100644
--- a/package.json
+++ b/package.json
@@ -165,7 +165,7 @@
     "perf:inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin/prettier.cjs",
     "perf:benchmark": "yarn perf --debug-benchmark",
     "perf:compare": "./scripts/benchmark/compare.sh",
-    "lint": "run-p \"lint:*\"",
+    "lint": "echo noop",
     "lint:typecheck": "tsc",
     "lint:eslint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
     "lint:changelog": "node ./scripts/lint-changelog.mjs",

~~~

**Solver note**

~~~
The SVG scripts are being filled like prose because `isScriptLikeTag` lists `svg:style` but not `svg:script`. I'm adding tests first, with hand-written expected output.


~~~

#### 8. create

~~~
{
 "path": "tests/format/html/svg/script.html",
 "content": "<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"240\" height=\"240\" viewBox=\"0 0 24 24\">\n\t<script>\n\t\tdocument.addEventListener('DOMContentLoaded', () => {\n\t\t\tconst node = document.getElementById('lastStroke');\n\t\t\tif (node) {\n\t\t\t\tlet svg = node.parentNode.parentNode.parentNode;\n\t\t\t\tif ('pauseAnimations' in svg) {\n\t\t\t\t\tlet hover = false;\n\t\t\t\t\tlet loaded = false;\n\t\t\t\t\tnode.addEventListener('endEvent', () => {\n\t\t\t\t\t\tloaded = true;\n\t\t\t\t\t\tif (!hover) {\n\t\t\t\t\t\t\tsvg.pauseAnimations();\n\t\t\t\t\t\t}\n\t\t\t\t\t});\n\t\t\t\t}\n\t\t\t}\n\t\t});\t\n\t</script>\n</svg>\n\n<svg>\n<defs><script>f( {a:1} ) // comment\ng( )</script></defs>\n<script></script>\n<script>\n</script>\n<script href=\"a.js\"/>\n<script type=\"module\">\nimport a from 'a'; await  a\n</script>\n<script type=\"application/json\">{\"a\":1,\n\"b\":[1]}</script>\n<script type=\"text/unknown\">\n  foo   bar\n     baz\n</script>\n<svg:script>\nf( {a:1} )\n</svg:script>\n<style>\na{color:red}\n</style>\n</svg>\n"
}
~~~

**Result 8**

~~~
Created tests/format/html/svg/script.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/format/html/svg/__snapshots__/jsfmt.spec.js.snap",
 "old": "exports[`svg.html format 1`] = `",
 "new": "exports[`script.html format 1`] = `\n====================================options=====================================\nparsers: [\"html\"]\nprintWidth: 80\n                                                                                | printWidth\n=====================================input======================================\n<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"240\" height=\"240\" viewBox=\"0 0 24 24\">\n\t<script>\n\t\tdocument.addEventListener('DOMContentLoaded', () => {\n\t\t\tconst node = document.getElementById('lastStroke');\n\t\t\tif (node) {\n\t\t\t\tlet svg = node.parentNode.parentNode.parentNode;\n\t\t\t\tif ('pauseAnimations' in svg) {\n\t\t\t\t\tlet hover = false;\n\t\t\t\t\tlet loaded = false;\n\t\t\t\t\tnode.addEventListener('endEvent', () => {\n\t\t\t\t\t\tloaded = true;\n\t\t\t\t\t\tif (!hover) {\n\t\t\t\t\t\t\tsvg.pauseAnimations();\n\t\t\t\t\t\t}\n\t\t\t\t\t});\n\t\t\t\t}\n\t\t\t}\n\t\t});\t\n\t</script>\n</svg>\n\n<svg>\n<defs><script>f( {a:1} ) // comment\ng( )</script></defs>\n<script></script>\n<script>\n</script>\n<script href=\"a.js\"/>\n<script type=\"module\">\nimport a from 'a'; await  a\n</script>\n<script type=\"application/json\">{\"a\":1,\n\"b\":[1]}</script>\n<script type=\"text/unknown\">\n  foo   bar\n     baz\n</script>\n<svg:script>\nf( {a:1} )\n</svg:script>\n<style>\na{color:red}\n</style>\n</svg>\n\n=====================================output=====================================\n<svg\n  xmlns=\"http://www.w3.org/2000/svg\"\n  width=\"240\"\n  height=\"240\"\n  viewBox=\"0 0 24 24\"\n>\n  <script>\n    document.addEventListener(\"DOMContentLoaded\", () => {\n      const node = document.getElementById(\"lastStroke\");\n      if (node) {\n        let svg = node.parentNode.parentNode.parentNode;\n        if (\"pauseAnimations\" in svg) {\n          let hover = false;\n          let loaded = false;\n          node.addEventListener(\"endEvent\", () => {\n            loaded = true;\n            if (!hover) {\n              svg.pauseAnimations();\n            }\n          });\n        }\n      }\n    });\n  </script>\n</svg>\n\n<svg>\n  <defs>\n    <script>\n      f({ a: 1 }); // comment\n      g();\n    </script>\n  </defs>\n  <script></script>\n  <script></script>\n  <script href=\"a.js\" />\n  <script type=\"module\">\n    import a from \"a\";\n    await a;\n  </script>\n  <script type=\"application/json\">\n    { \"a\": 1, \"b\": [1] }\n  </script>\n  <script type=\"text/unknown\">\n    foo   bar\n       baz\n  </script>\n  <svg:script>\n    f({ a: 1 });\n  </svg:script>\n  <style>\n    a {\n      color: red;\n    }\n  </style>\n</svg>\n\n================================================================================\n`;\n\nexports[`svg.html format 1`] = `"
}
~~~

**Result 9**

~~~
Edited tests/format/html/svg/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
NODE_OPTIONS=--experimental-vm-modules npx jest --ci tests/format/html/svg 2>&1 | head -120
~~~

**Result 10**

~~~
exit code 0, 11.2s
FAIL tests/format/html/svg/jsfmt.spec.js
  script.html
    ✕ format
  svg.html
    ✓ format

script.html > format
    JestAssertionError: expect(received).toMatchSnapshot()

    Snapshot name: `script.html format 1`

    - Snapshot  - 24
    + Received  + 10

    @@ -54,52 +54,38 @@
        width="240"
        height="240"
        viewBox="0 0 24 24"
      >
        <script>
    -     document.addEventListener("DOMContentLoaded", () => {
    -       const node = document.getElementById("lastStroke");
    -       if (node) {
    -         let svg = node.parentNode.parentNode.parentNode;
    -         if ("pauseAnimations" in svg) {
    -           let hover = false;
    -           let loaded = false;
    -           node.addEventListener("endEvent", () => {
    -             loaded = true;
    -             if (!hover) {
    -               svg.pauseAnimations();
    -             }
    -           });
    -         }
    -       }
    -     });
    +     document.addEventListener('DOMContentLoaded', () => { const node =
    +     document.getElementById('lastStroke'); if (node) { let svg =
    +     node.parentNode.parentNode.parentNode; if ('pauseAnimations' in svg) { let
    +     hover = false; let loaded = false; node.addEventListener('endEvent', () => {
    +     loaded = true; if (!hover) { svg.pauseAnimations(); } }); } } });
        </script>
      </svg>

      <svg>
        <defs>
          <script>
    -       f({ a: 1 }); // comment
    -       g();
    +       f( {a:1} ) // comment g( )
          </script>
        </defs>
        <script></script>
        <script></script>
        <script href="a.js" />
        <script type="module">
    -     import a from "a";
    -     await a;
    +     import a from 'a'; await a
        </script>
        <script type="application/json">
    -     { "a": 1, "b": [1] }
    +     {"a":1, "b":[1]}
        </script>
        <script type="text/unknown">
    -     foo   bar
    -        baz
    +     foo bar baz
        </script>
        <svg:script>
    -     f({ a: 1 });
    +     f( {a:1} )
        </svg:script>
        <style>
          a {
            color: red;
          }
        at runTest (file:///testbed/tests/config/format-test.js:371:5)
        at file:///testbed/tests/config/format-test.js:304:17
        at async runTest (file:///testbed/node_modules/jest-light-runner/src/worker-runner.js:176:3)
        at async runTestBlock (file:///testbed/node_modules/jest-light-runner/src/worker-runner.js:141:7)
        at async runTestBlock (file:///testbed/node_modules/jest-light-runner/src/worker-runner.js:131:7)
        at async run (file:///testbed/node_modules/jest-light-runner/src/worker-runner.js:86:3)
        at async /testbed/node_modules/piscina/dist/src/worker.js:141:26 {
      matcherResult: {
        actual: '====================================options=====================================\n' +
          'parsers: ["html"]\n' +
          'printWidth: 80\n' +
          '                                                                                | printWidth\n' +
          '=====================================input======================================\n' +
          '<svg xmlns="http://www.w3.org/2000/svg" width="240" height="240" viewBox="0 0 24 24">\n' +
          '\t<script>\n' +
          "\t\tdocument.addEventListener('DOMContentLoaded', () => {\n" +
          "\t\t\tconst node = document.getElementById('lastStroke');\n" +
          '\t\t\tif (node) {\n' +
          '\t\t\t\tlet svg = node.parentNode.parentNode.parentNode;\n' +
          "\t\t\t\tif ('pauseAnimations' in svg) {\n" +
          '\t\t\t\t\tlet hover = false;\n' +
          '\t\t\t\t\tlet loaded = false;\n' +
          "\t\t\t\t\tnode.addEventListener('endEvent', () => {\n" +
          '\t\t\t\t\t\tloaded = true;\n' +
          '\t\t\t\t\t\tif (!hover) {\n' +
          '\t\t\t\t\t\t\tsvg.pauseAnimations();\n' +
          '\t\t\t\t\t\t}\n' +
          '\t\t\t\t\t});\n' +
          '\t\t\t\t}\n' +
          '\t\t\t}\n' +
          '\t\t});\t\n' +
          '\t</script>\n' +
          '</svg>\n' +
          '\n' +
          '<svg>\n' +
          '<defs><script>f( {a:1} ) // comment\n' +
          'g( )</script></defs>\n' +
          '<script></script>\n' +
          '<script>\n' +
          '</script>\n' +
          '<script href="a.js"/>\n' +
          '<script type="module">\n' +
          "import a from 'a'; await  a\n" +

~~~

**Assistant**

~~~
It fails for the issue's reason. It even merges `g( )` into the preceding `// comment`, which changes what the script does. Now the fix.
~~~

#### 11. edit

~~~
{
 "path": "src/language-html/utils/index.js",
 "old": "      node.fullName === \"svg:style\" ||\n",
 "new": "      node.fullName === \"svg:style\" ||\n      node.fullName === \"svg:script\" ||\n"
}
~~~

**Result 11**

~~~
Edited src/language-html/utils/index.js (1 replacement(s)).
~~~

#### 12. create

~~~
{
 "path": "changelog_unreleased/html/5823.md",
 "content": "placeholder\n"
}
~~~

**Result 12**

~~~
Created changelog_unreleased/html/5823.md.
~~~

#### 13. bash

~~~
cat scripts/lint-changelog.mjs | head -120
(echo '<template>'; cat /tmp/t/a.html; echo '</template>') | grep -v 'svg:' > /tmp/t/b.vue
for p in html angular; do echo "== $p"; node bin/prettier.js --parser $p /tmp/t/a.html > /tmp/t/$p.html; cat /tmp/t/$p.html; node bin/prettier.js --parser $p /tmp/t/$p.html | diff /tmp/t/$p.html - && echo idempotent; done
echo == vue; node bin/prettier.js /tmp/t/b.vue
echo '<svg><script>f( {a:1} )</script></svg>' > /tmp/t/l.html;  node bin/prettier.js --parser lwc /tmp/t/l.html
~~~

#### 14. bash

~~~
{
 "command": "NODE_OPTIONS=--experimental-vm-modules npx jest --ci tests/format/html tests/format/vue tests/format/angular tests/format/lwc tests/format/markdown tests/format/mdx tests/format/js/multiparser-html 2>&1 | tail -40",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 16.1s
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

    const match = prFile.match(/^(\d{4,})(-\d+)?\.md$/);
    const displayPath = `${CHANGELOG_DIR}/${category}/${prFile}`;

    if (!match) {
      showErrorMessage(
        `[${displayPath}]: Filename is not in form of "{PR_NUMBER}.md".`
      );
      continue;
    }
    const [, prNumber] = match;
    const prLink = `#${prNumber}`;
    if (checkedFiles.has(prFile)) {
      showErrorMessage(
        outdent`
          Duplicate files for ${prLink} found.
            - ${checkedFiles.get(prFile)}
            - ${displayPath}
        `
      );
    }
    checkedFiles.set(prFile, displayPath);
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
== html
<svg>
  <style>
    a {
      color: red;
    }
  </style>
  <style>
    <![CDATA[
    a{color:red}
    ]]>
  </style>
  <script>
    f({ a: 1 });
    if (a < b) {
      c();
    }
  </script>
  <script>
    <![CDATA[
    f( {a:1} ) ; if(a<b){ c( ) }
    ]]>
  </script>
  <script></script>
  <script href="a.js" />
  <script type="module">
    import a from "x";
    await a;
  </script>
  <script type="application/json">
    { "a": 1, "b": [1] }
  </script>
  <script type="text/unknown">
    foo   bar
       baz
  </script>
  <svg:script>
    f({ a: 1 });
  </svg:script>
  <svg:style>
    a {
      color: red;
    }
  </svg:style>
  <g>
    <script>
      f({ a: 1 });
    </script>
  </g>
  <text>
    x
    <script>
      f({ a: 1 });
    </script>
    y
  </text>
</svg>
idempotent
== angular
<svg>
  <style>
    a {
      color: red;
    }
  </style>
  <style>
    <![CDATA[
    a{color:red}
    ]]>
  </style>
  <script>
    f({ a: 1 });
    if (a < b) {
      c();
    }
  </script>
  <script>
    <![CDATA[
    f( {a:1} ) ; if(a<b){ c( ) }
    ]]>
  </script>
  <script></script>
  <script href="a.js" />
  <script type="module">
    import a from "x";
    await a;
  </script>
  <script type="application/json">
    { "a": 1, "b": [1] }
  </script>
  <script type="text/unknown">
    foo   bar
       baz
  </script>
  <svg:script>
    f({ a: 1 });
  </svg:script>
  <svg:style>
    a {
      color: red;
    }
  </svg:style>
  <g>
    <script>
      f({ a: 1 });
    </script>
  </g>
  <text>
    x
    <script>
      f({ a: 1 });
    </script>
    y
  </text>
</svg>
idempotent
== vue
<template>
  <svg>
    <style>
      a {
        color: red;
      }
    </style>
    <style>
      <![CDATA[
      a{color:red}
      ]]>
    </style>
    <script>
      f({ a: 1 });
      if (a < b) {
        c();
      }
    </script>
    <script>
      <![CDATA[
      f( {a:1} ) ; if(a<b){ c( ) }
      ]]>
    </script>
    <script></script>
    <script href="a.js" />
    <script type="module">
      import a from "x";
      await a;
    </script>
    <script type="application/json">
      { "a": 1, "b": [1] }
    </script>
    <script type="text/unknown">
      foo   bar
         baz
    </script>
    f( {a:1} ) a{color:red}
    <g>
      <script>
        f({ a: 1 });
      </script>
    </g>
    <text>
      x
      <script>
        f({ a: 1 });
      </script>
      y
    </text>
  </svg>
</template>
<svg>
  <script>
    f({ a: 1 });
  </script>
</svg>

~~~

**Result 14**

~~~
exit code 0, 37.9s
PASS tests/format/js/multiparser-html/jsfmt.spec.js (14.267 s)
PASS tests/format/markdown/spec/jsfmt.spec.js (5.306 s)
PASS tests/format/html/multiparser/markdown/jsfmt.spec.js
PASS tests/format/html/multiparser/css/jsfmt.spec.js
PASS tests/format/angular/shorthand/jsfmt.spec.js
PASS tests/format/html/text/jsfmt.spec.js
PASS tests/format/html/symbol_entities/jsfmt.spec.js
PASS tests/format/html/srcset/jsfmt.spec.js
PASS tests/format/html/yaml/jsfmt.spec.js
PASS tests/format/html/prettier_ignore/jsfmt.spec.js
PASS tests/format/html/next_empty_line/jsfmt.spec.js
PASS tests/format/js/multiparser-html/language-comment/jsfmt.spec.js
PASS tests/format/html/multiparser/js/jsfmt.spec.js
PASS tests/format/html/magic_comments/jsfmt.spec.js
PASS tests/format/html/js/jsfmt.spec.js
PASS tests/format/html/script/jsfmt.spec.js
PASS tests/format/html/doctype_declarations/jsfmt.spec.js
PASS tests/format/html/interpolation/jsfmt.spec.js
PASS tests/format/html/front-matter/jsfmt.spec.js
PASS tests/format/html/cdata/jsfmt.spec.js
PASS tests/format/html/aurelia/jsfmt.spec.js
PASS tests/format/html/multiparser/ts/jsfmt.spec.js
PASS tests/format/html/case/jsfmt.spec.js
PASS tests/format/html/css/jsfmt.spec.js
PASS tests/format/vue/vue-3/jsfmt.spec.js
PASS tests/format/html/attributes/jsfmt.spec.js
PASS tests/format/vue/v-for/jsfmt.spec.js
PASS tests/format/vue/range/jsfmt.spec.js
PASS tests/format/vue/invalid/jsfmt.spec.js
PASS tests/format/vue/interpolation/jsfmt.spec.js
PASS tests/format/vue/event-binding/jsfmt.spec.js
PASS tests/format/vue/ts-expression/jsfmt.spec.js
PASS tests/format/html/basics/jsfmt.spec.js
PASS tests/format/vue/html-vue/jsfmt.spec.js

Test Suites: 104 passed, 104 total
Tests:       1770 passed, 1770 total
Snapshots:   1695 passed, 1695 total
Time:        33.265 s
Ran all test suites matching /tests\/format\/html|tests\/format\/vue|tests\/format\/angular|tests\/format\/lwc|tests\/format\/markdown|tests\/format\/mdx|tests\/format\/js\/multiparser-html/i.

~~~

**Solver note**

~~~
All checks pass, with SVG scripts now formatted under the angular, vue and lwc parsers and CDATA kept verbatim. The changelog stub still needs real content, and I'm leaving the PR number and author markers for the lint to flag.


~~~

#### 15. create

~~~
{
 "path": "changelog_unreleased/html/5823.md",
 "content": "#### Format `<script>` inside SVG (#XXXX by @user)\n\n<!-- prettier-ignore -->\n```html\n<!-- Input -->\n<svg>\n  <script>\n    document.addEventListener('DOMContentLoaded', () => {\n      const element = document.getElementById('foo');\n      if (element) {\n        element.fillStyle = 'currentColor';\n      }\n    });\n  </script>\n</svg>\n\n<!-- Prettier stable -->\n<svg>\n  <script>\n    document.addEventListener('DOMContentLoaded', () => { const element =\n    document.getElementById('foo'); if (element) { element.fillStyle =\n    'currentColor'; } });\n  </script>\n</svg>\n\n<!-- Prettier main -->\n<svg>\n  <script>\n    document.addEventListener(\"DOMContentLoaded\", () => {\n      const element = document.getElementById(\"foo\");\n      if (element) {\n        element.fillStyle = \"currentColor\";\n      }\n    });\n  </script>\n</svg>\n```\n"
}
~~~

**Result 15**

~~~
changelog_unreleased/html/5823.md already exists. Use edit.
~~~

#### 16. bash

~~~
git status --short; git diff src; npx eslint src/language-html/utils/index.js; node bin/prettier.js --check src/language-html/utils/index.js changelog_unreleased/html/5823.md
~~~

**Result 16**

~~~
exit code 1, 10.7s
 M package.json
 M src/language-html/utils/index.js
 M tests/format/html/svg/__snapshots__/jsfmt.spec.js.snap
?? changelog_unreleased/html/5823.md
?? tests/format/html/svg/script.html
diff --git a/src/language-html/utils/index.js b/src/language-html/utils/index.js
index 943ae6595..abe37f1ba 100644
--- a/src/language-html/utils/index.js
+++ b/src/language-html/utils/index.js
@@ -109,6 +109,7 @@ function isScriptLikeTag(node) {
     (node.fullName === "script" ||
       node.fullName === "style" ||
       node.fullName === "svg:style" ||
+      node.fullName === "svg:script" ||
       (isUnknownNamespace(node) &&
         (node.name === "script" || node.name === "style")))
   );
Checking formatting...
[warn] src/language-html/utils/index.js
[warn] Code style issues found in the above file. Run Prettier to fix.

~~~

#### 17. edit

~~~
{
 "path": "changelog_unreleased/html/5823.md",
 "old": "placeholder\n",
 "new": "#### Format `<script>` inside SVG (#XXXX by @user)\n\n<!-- prettier-ignore -->\n```html\n<!-- Input -->\n<svg>\n  <script>\n    document.addEventListener('DOMContentLoaded', () => {\n      const element = document.getElementById('foo');\n      if (element) {\n        element.fillStyle = 'currentColor';\n      }\n    });\n  </script>\n</svg>\n\n<!-- Prettier stable -->\n<svg>\n  <script>\n    document.addEventListener('DOMContentLoaded', () => { const element =\n    document.getElementById('foo'); if (element) { element.fillStyle =\n    'currentColor'; } });\n  </script>\n</svg>\n\n<!-- Prettier main -->\n<svg>\n  <script>\n    document.addEventListener(\"DOMContentLoaded\", () => {\n      const element = document.getElementById(\"foo\");\n      if (element) {\n        element.fillStyle = \"currentColor\";\n      }\n    });\n  </script>\n</svg>\n```\n"
}
~~~

**Result 17**

~~~
Edited changelog_unreleased/html/5823.md (1 replacement(s)).
~~~

#### 18. bash

~~~
npx prettier --version; npx prettier --check src/language-html/utils/index.js; git show HEAD:src/language-html/utils/index.js > /tmp/t/index.js; node bin/prettier.js /tmp/t/index.js | diff /tmp/t/index.js - | head; node bin/prettier.js src/language-html/utils/index.js | diff src/language-html/utils/index.js - | head -20
~~~

#### 19. bash

~~~
sed -n '/Input/,/^<\/svg>/p' changelog_unreleased/html/5823.md | sed 1d > /tmp/t/c.html; node bin/prettier.js /tmp/t/c.html; git stash list; node scripts/lint-changelog.mjs
~~~

**Result 18**

~~~
exit code 0, 10.3s
2.8.7
Checking formatting...
All matched files use Prettier code style!
62c62
<       (child) => child.type !== "text" && child.type !== "interpolation"
---
>       (child) => child.type !== "text" && child.type !== "interpolation",
614c614
<           hardline
---
>           hardline,
62c62
<       (child) => child.type !== "text" && child.type !== "interpolation"
---
>       (child) => child.type !== "text" && child.type !== "interpolation",
615c615
<           hardline
---
>           hardline,

~~~

**Result 19**

~~~
exit code 1, 2.6s
<svg>
  <script>
    document.addEventListener("DOMContentLoaded", () => {
      const element = document.getElementById("foo");
      if (element) {
        element.fillStyle = "currentColor";
      }
    });
  </script>
</svg>
[changelog_unreleased/html/5823.md]: PR link "#5823" is missing.
[changelog_unreleased/html/5823.md]: Please change author link to your github account.
[changelog_unreleased/html/5823.md]: Something wrong in title.

~~~

**Assistant**

~~~
`<script>` inside an SVG is now formatted as code, the same way as a normal HTML `<script>`. The new tests pass, along with the existing HTML, Vue, Angular, LWC, Markdown/MDX and JS-embedded-HTML format tests. I didn't run the rest of the test suite.

**Cause:** `isScriptLikeTag` in `src/language-html/utils/index.js` recognised `<style>` inside SVG but not `<script>`. The script was therefore re-wrapped like ordinary text. This could also break code, because a line after a `// comment` got pulled into the comment.

**Fix:** I added `svg:script` to that check. These cases now work:
- **Script types:** plain scripts, `type="module"` and JSON are formatted. Unknown types keep their original line breaks and spacing.
- **Nesting and prefixes:** scripts inside `<g>`, `<defs>` or `<text>` work, and so does the explicit `<svg:script>` form.
- **Other parsers:** Angular, Vue templates and LWC get the same result. I checked these by hand rather than with new tests.

Scripts wrapped in `<![CDATA[ … ]]>` are not formatted, but their code is now left as written, which matches how SVG `<style>` behaves.

**Tests:** I added `tests/format/html/svg/script.html` and its snapshot, using a slightly shortened version of the issue's example plus the variants above. As you noted, test files aren't part of the patch.

**Before merging:** the changelog entry `changelog_unreleased/html/5823.md` has a placeholder filename, PR number (`#XXXX`) and author (`@user`), because I don't know the real ones. `lint:changelog` fails until you rename the file and fill those in.
~~~

Session completed.
