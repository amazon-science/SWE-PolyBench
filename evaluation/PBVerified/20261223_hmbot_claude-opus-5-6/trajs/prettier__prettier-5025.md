# prettier__prettier-5025

Local evaluation result: unresolved.

Submitted patch SHA-256: `73df92e49a8c0a8700f8851669109c92365e13d4735a422b391d2147a91000f9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -n -i "footnote" -r src/language-markdown | head -40; grep -n -A45 'case "footnoteDefinition"' src/language-markdown/printer-markdown.js; ls tests | grep -i -E "markdown|footnote"; ls tests/markdown_footnote*; cat tests/markdown_footnoteDef*/*.md tests/markdown_footnoteDef*/jsfmt.spec.js; cat tests/markdown_footnoteDef*/__snapshots__/*
~~~

**Result 1**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 0.4s
93e8b153 verify the precedingNode type when handling import declaration comments (#5016)
8779937a Bugfix/ Leave Dangle Comments in NewExpression (#5017)
58d34bb8 refactor: language extend (#4994)
 M package.json
src/language-markdown/parser-markdown.js:35:            footnotes: true,
src/language-markdown/printer-markdown.js:29:const SIBLING_NODE_TYPES = ["listItem", "definition", "footnoteDefinition"];
src/language-markdown/printer-markdown.js:41:  "footnote",
src/language-markdown/printer-markdown.js:42:  "footnoteReference",
src/language-markdown/printer-markdown.js:342:    case "footnote":
src/language-markdown/printer-markdown.js:344:    case "footnoteReference":
src/language-markdown/printer-markdown.js:346:    case "footnoteDefinition": {
src/language-markdown/printer-markdown.js:363:            nextNode && nextNode.type === "footnoteDefinition" ? softline : ""
346:    case "footnoteDefinition": {
347-      const nextNode = path.getParentNode().children[path.getName() + 1];
348-      return concat([
349-        "[^",
350-        node.identifier,
351-        "]: ",
352-        group(
353-          concat([
354-            align(
355-              " ".repeat(options.tabWidth),
356-              printChildren(path, options, print, {
357-                processor: (childPath, index) =>
358-                  index === 0
359-                    ? group(concat([softline, softline, childPath.call(print)]))
360-                    : childPath.call(print)
361-              })
362-            ),
363-            nextNode && nextNode.type === "footnoteDefinition" ? softline : ""
364-          ])
365-        )
366-      ]);
367-    }
368-    case "table":
369-      return printTable(path, options, print);
370-    case "tableCell":
371-      return printChildren(path, options, print);
372-    case "break":
373-      return /\s/.test(options.originalText[node.position.start.offset])
374-        ? concat(["  ", markAsRoot(literalline)])
375-        : concat(["\\", hardline]);
376-    case "liquidNode":
377-      return replaceNewlinesWith(node.value, hardline);
378-    // MDX
379-    case "importExport":
380-    case "jsx":
381-      return node.value; // fallback to the original text if multiparser failed
382-
383-    case "tableRow": // handled in "table"
384-    case "listItem": // handled in "list"
385-    default:
386-      throw new Error(`Unknown markdown type ${JSON.stringify(node.type)}`);
387-  }
388-}
389-
390-function printListItem(path, options, print, listPrefix) {
391-  const node = path.getValue();
markdown
markdown_blockquote
markdown_break
markdown_code
markdown_definition
markdown_delete
markdown_emphasis
markdown_footnote
markdown_footnoteDefinition
markdown_footnoteReference
markdown_heading
markdown_html
markdown_ignore
markdown_image
markdown_imageReference
markdown_indentation
markdown_inlineCode
markdown_jsx_semi
markdown_link
markdown_linkReference
markdown_liquid
markdown_list
markdown_paragraph
markdown_spec
markdown_splitCjkText
markdown_strong
markdown_table
markdown_thematicBreak
markdown_toml
markdown_word
markdown_yaml
multiparser_js_markdown
multiparser_markdown_css
multiparser_markdown_js
multiparser_markdown_json
tests/markdown_footnote:
__snapshots__
jsfmt.spec.js
simple.md

tests/markdown_footnoteDefinition:
__snapshots__
jsfmt.spec.js
long.md
multiline.md
sibling.md
simple.md

tests/markdown_footnoteReference:
__snapshots__
jsfmt.spec.js
simple.md
[^hello]: this is a long long long long long long long long long long long long long paragraph.
[^fn1]:

    > ```rs
    > fn main() {
    >     println!("this is some Rust!");
    > }
    > ```

[^fn2]: Here is a footnote which includes code.

    ```rs
    fn main() {
        println!("this is some Rust!");
    }
    ```

[^fn2]: Here is a footnote which includes code. Here is a footnote which includes code. Here is a footnote which includes code.

    ```rs
    fn main() {
        println!("this is some Rust!");
    }
    ```
[^a]: a
[^a]: a
[^a]: a
[^a]: > 123
[^a]: a
[^a]: > 123
[^a]: a
[^a]: a
[^a]: a

---

[^a]: a
[^a]: a
[^a]: a
[^a]: > 123\
      > 456
[^a]: a
[^a]: > 123\
      > 456
[^a]: a
[^a]: a
[^a]: a
[^hello]: world
run_spec(__dirname, ["markdown"], { proseWrap: "always" });
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`long.md - markdown-verify 1`] = `
[^hello]: this is a long long long long long long long long long long long long long paragraph.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
[^hello]:

  this is a long long long long long long long long long long long long long
  paragraph.

`;

exports[`multiline.md - markdown-verify 1`] = `
[^fn1]:

    > \`\`\`rs
    > fn main() {
    >     println!("this is some Rust!");
    > }
    > \`\`\`

[^fn2]: Here is a footnote which includes code.

    \`\`\`rs
    fn main() {
        println!("this is some Rust!");
    }
    \`\`\`

[^fn2]: Here is a footnote which includes code. Here is a footnote which includes code. Here is a footnote which includes code.

    \`\`\`rs
    fn main() {
        println!("this is some Rust!");
    }
    \`\`\`
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
[^fn1]:

  > \`\`\`rs
  > fn main() {
  >     println!("this is some Rust!");
  > }
  > \`\`\`

[^fn2]: Here is a footnote which includes code.

  \`\`\`rs
  fn main() {
      println!("this is some Rust!");
  }
  \`\`\`

[^fn2]:

  Here is a footnote which includes code. Here is a footnote which includes
  code. Here is a footnote which includes code.

  \`\`\`rs
  fn main() {
      println!("this is some Rust!");
  }
  \`\`\`

`;

exports[`sibling.md - markdown-verify 1`] = `
[^a]: a
[^a]: a
[^a]: a
[^a]: > 123
[^a]: a
[^a]: > 123
[^a]: a
[^a]: a
[^a]: a

---

[^a]: a
[^a]: a
[^a]: a
[^a]: > 123\\
      > 456
[^a]: a
[^a]: > 123\\
      > 456
[^a]: a
[^a]: a
[^a]: a
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
[^a]: a
[^a]: a
[^a]: a
[^a]: > 123
[^a]: a
[^a]: > 123
[^a]: a
[^a]: a
[^a]: a

---

[^a]: a
[^a]: a
[^a]: a
[^a]:

  > 123\\
  > 456

[^a]: a
[^a]:

  > 123\\
  > 456

[^a]: a
[^a]: a
[^a]: a

`;

exports[`simple.md - markdown-verify 1`] = `
[^hello]: world
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
[^hello]: world

`;

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 2. bash

~~~
cat package.json | grep -n -A40 '"scripts"'; git log --oneline -8 -- tests/markdown_footnoteDefinition src/language-markdown/printer-markdown.js; ls; head -60 CHANGELOG.unreleased.md 2>/dev/null; grep -rn "\[^[^]]*\]:" tests --include=*.md | grep -v "\[[^^]" | head -40
~~~

**Result 2**

~~~
exit code 0, 0.3s
110:  "scripts": {
111-    "prepublishOnly": "echo \"Error: must publish from dist/\" && exit 1",
112-    "prepare-release": "yarn && yarn build && yarn test:dist",
113-    "test": "jest",
114-    "test:dist": "node ./scripts/test-dist.js",
115-    "test-integration": "jest tests_integration",
116-    "perf-repeat": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
117-    "perf-repeat-inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
118-    "perf-benchmark": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-benchmark --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
119-    "lint": "echo noop",
120-    "lint-docs": "prettylint {.,docs,website,website/blog}/*.md",
121-    "build": "node --max-old-space-size=2048 ./scripts/build/build.js",
122-    "build-docs": "node ./scripts/build-docs.js",
123-    "check-deps": "node ./scripts/check-deps.js"
124-  }
125-}
1790211f feat: support MDX (#4975)
556fb3e6 feat(markdown): only align lists if they're already aligned (#4893)
51b7c02e Upgrade jest to 22 (#4782)
99c4e41f feat: format yaml front matter (#4773)
b67fa907 fix(markdown): preserve email autolink (#4740)
35a42bef fix(markdown): better handling for trailing spaces (#4593)
e74e6565 fix(markdown): respect blank line between block htmls (#4609)
b0cb63a7 Use destructuring for imports (#4554)
CHANGELOG.md
CONTRIBUTING.md
LICENSE
README.md
bin
commands.md
docs
index.js
jest.config.js
node_modules
package.json
scripts
src
standalone.js
tests
tests_config
tests_integration
website
yarn.lock
tests/markdown_footnoteDefinition/multiline.md:1:[^fn1]:
tests/markdown_footnoteDefinition/multiline.md:9:[^fn2]: Here is a footnote which includes code.
tests/markdown_footnoteDefinition/multiline.md:17:[^fn2]: Here is a footnote which includes code. Here is a footnote which includes code. Here is a footnote which includes code.
tests/markdown_footnoteDefinition/simple.md:1:[^hello]: world
tests/markdown_footnoteDefinition/long.md:1:[^hello]: this is a long long long long long long long long long long long long long paragraph.
tests/markdown_footnoteDefinition/sibling.md:1:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:2:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:3:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:4:[^a]: > 123
tests/markdown_footnoteDefinition/sibling.md:5:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:6:[^a]: > 123
tests/markdown_footnoteDefinition/sibling.md:7:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:8:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:9:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:13:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:14:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:15:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:16:[^a]: > 123\
tests/markdown_footnoteDefinition/sibling.md:18:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:19:[^a]: > 123\
tests/markdown_footnoteDefinition/sibling.md:21:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:22:[^a]: a
tests/markdown_footnoteDefinition/sibling.md:23:[^a]: a

~~~

#### 3. bash

~~~
sed -n 1,345p src/language-markdown/printer-markdown.js
~~~

**Result 3**

~~~
exit code 0, 0.1s
"use strict";

const privateUtil = require("../common/util");
const embed = require("./embed");
const pragma = require("./pragma");
const {
  builders: {
    concat,
    join,
    line,
    literalline,
    markAsRoot,
    hardline,
    softline,
    fill,
    align,
    indent,
    group
  },
  utils: { mapDoc },
  printer: { printDocToString }
} = require("../doc");
const { getOrderedListItemInfo } = require("./utils");

const TRAILING_HARDLINE_NODES = ["importExport"];

const SINGLE_LINE_NODE_TYPES = ["heading", "tableCell", "link"];

const SIBLING_NODE_TYPES = ["listItem", "definition", "footnoteDefinition"];

const INLINE_NODE_TYPES = [
  "liquidNode",
  "inlineCode",
  "emphasis",
  "strong",
  "delete",
  "link",
  "linkReference",
  "image",
  "imageReference",
  "footnote",
  "footnoteReference",
  "sentence",
  "whitespace",
  "word",
  "break"
];

const INLINE_NODE_WRAPPER_TYPES = INLINE_NODE_TYPES.concat([
  "tableCell",
  "paragraph",
  "heading"
]);

function genericPrint(path, options, print) {
  const node = path.getValue();

  if (shouldRemainTheSameContent(path)) {
    return concat(
      privateUtil
        .splitText(
          options.originalText.slice(
            node.position.start.offset,
            node.position.end.offset
          ),
          options
        )
        .map(
          node =>
            node.type === "word"
              ? node.value
              : node.value === ""
                ? ""
                : printLine(path, node.value, options)
        )
    );
  }

  switch (node.type) {
    case "root":
      if (node.children.length === 0) {
        return "";
      }
      return concat([
        normalizeDoc(printRoot(path, options, print)),
        TRAILING_HARDLINE_NODES.indexOf(getLastDescendantNode(node).type) === -1
          ? hardline
          : ""
      ]);
    case "paragraph":
      return printChildren(path, options, print, {
        postprocessor: fill
      });
    case "sentence":
      return printChildren(path, options, print);
    case "word":
      return node.value
        .replace(/[*]/g, "\\*") // escape all `*`
        .replace(
          new RegExp(
            [
              `(^|[${privateUtil.punctuationCharRange}])(_+)`,
              `(_+)([${privateUtil.punctuationCharRange}]|$)`
            ].join("|"),
            "g"
          ),
          (_, text1, underscore1, underscore2, text2) =>
            (underscore1
              ? `${text1}${underscore1}`
              : `${underscore2}${text2}`
            ).replace(/_/g, "\\_")
        ); // escape all `_` except concating with non-punctuation, e.g. `1_2_3` is not considered emphasis
    case "whitespace": {
      const parentNode = path.getParentNode();
      const index = parentNode.children.indexOf(node);
      const nextNode = parentNode.children[index + 1];

      const proseWrap =
        // leading char that may cause different syntax
        nextNode && /^>|^([-+*]|#{1,6}|[0-9]+[.)])$/.test(nextNode.value)
          ? "never"
          : options.proseWrap;

      return printLine(path, node.value, { proseWrap });
    }
    case "emphasis": {
      const parentNode = path.getParentNode();
      const index = parentNode.children.indexOf(node);
      const prevNode = parentNode.children[index - 1];
      const nextNode = parentNode.children[index + 1];
      const hasPrevOrNextWord = // `1*2*3` is considered emphais but `1_2_3` is not
        (prevNode &&
          prevNode.type === "sentence" &&
          prevNode.children.length > 0 &&
          privateUtil.getLast(prevNode.children).type === "word" &&
          !privateUtil.getLast(prevNode.children).hasTrailingPunctuation) ||
        (nextNode &&
          nextNode.type === "sentence" &&
          nextNode.children.length > 0 &&
          nextNode.children[0].type === "word" &&
          !nextNode.children[0].hasLeadingPunctuation);
      const style =
        hasPrevOrNextWord || getAncestorNode(path, "emphasis") ? "*" : "_";
      return concat([style, printChildren(path, options, print), style]);
    }
    case "strong":
      return concat(["**", printChildren(path, options, print), "**"]);
    case "delete":
      return concat(["~~", printChildren(path, options, print), "~~"]);
    case "inlineCode": {
      const backtickCount = privateUtil.getMaxContinuousCount(node.value, "`");
      const style = backtickCount === 1 ? "``" : "`";
      const gap = backtickCount ? " " : "";
      return concat([style, gap, node.value, gap, style]);
    }
    case "link":
      switch (options.originalText[node.position.start.offset]) {
        case "<": {
          const mailto = "mailto:";
          const url =
            // <[email removed]> is parsed as { url: "mailto:[email removed]" }
            node.url.startsWith(mailto) &&
            options.originalText.slice(
              node.position.start.offset + 1,
              node.position.start.offset + 1 + mailto.length
            ) !== mailto
              ? node.url.slice(mailto.length)
              : node.url;
          return concat(["<", url, ">"]);
        }
        case "[":
          return concat([
            "[",
            printChildren(path, options, print),
            "](",
            printUrl(node.url, ")"),
            printTitle(node.title, options),
            ")"
          ]);
        default:
          return options.originalText.slice(
            node.position.start.offset,
            node.position.end.offset
          );
      }
    case "image":
      return concat([
        "![",
        node.alt || "",
        "](",
        printUrl(node.url, ")"),
        printTitle(node.title, options),
        ")"
      ]);
    case "blockquote":
      return concat(["> ", align("> ", printChildren(path, options, print))]);
    case "heading":
      return concat([
        "#".repeat(node.depth) + " ",
        printChildren(path, options, print)
      ]);
    case "code": {
      if (node.isIndented) {
        // indented code block
        const alignment = " ".repeat(4);
        return align(
          alignment,
          concat([alignment, join(hardline, node.value.split("\n"))])
        );
      }

      // fenced code block
      const styleUnit = options.__inJsTemplate ? "~" : "`";
      const style = styleUnit.repeat(
        Math.max(
          3,
          privateUtil.getMaxContinuousCount(node.value, styleUnit) + 1
        )
      );
      return concat([
        style,
        node.lang || "",
        hardline,
        join(hardline, node.value.split("\n")),
        hardline,
        style
      ]);
    }
    case "yaml":
    case "toml":
      return options.originalText.slice(
        node.position.start.offset,
        node.position.end.offset
      );
    case "html": {
      const parentNode = path.getParentNode();
      const value =
        parentNode.type === "root" &&
        privateUtil.getLast(parentNode.children) === node
          ? node.value.trimRight()
          : node.value;
      const isHtmlComment = /^<!--[\s\S]*-->$/.test(value);
      return replaceNewlinesWith(
        value,
        isHtmlComment ? hardline : markAsRoot(literalline)
      );
    }
    case "list": {
      const nthSiblingIndex = getNthListSiblingIndex(
        node,
        path.getParentNode()
      );

      const isGitDiffFriendlyOrderedList =
        node.ordered &&
        node.children.length > 1 &&
        +getOrderedListItemInfo(node.children[1], options.originalText)
          .numberText === 1;

      return printChildren(path, options, print, {
        processor: (childPath, index) => {
          const prefix = getPrefix();
          return concat([
            prefix,
            align(
              " ".repeat(prefix.length),
              printListItem(childPath, options, print, prefix)
            )
          ]);

          function getPrefix() {
            const rawPrefix = node.ordered
              ? (index === 0
                  ? node.start
                  : isGitDiffFriendlyOrderedList
                    ? 1
                    : node.start + index) +
                (nthSiblingIndex % 2 === 0 ? ". " : ") ")
              : nthSiblingIndex % 2 === 0
                ? "- "
                : "* ";

            return node.isAligned ||
              /* workaround for https://github.com/remarkjs/remark/issues/315 */ node.hasIndentedCodeblock
              ? alignListPrefix(rawPrefix, options)
              : rawPrefix;
          }
        }
      });
    }
    case "thematicBreak": {
      const counter = getAncestorCounter(path, "list");
      if (counter === -1) {
        return "---";
      }
      const nthSiblingIndex = getNthListSiblingIndex(
        path.getParentNode(counter),
        path.getParentNode(counter + 1)
      );
      return nthSiblingIndex % 2 === 0 ? "***" : "---";
    }
    case "linkReference":
      return concat([
        "[",
        printChildren(path, options, print),
        "]",
        node.referenceType === "full"
          ? concat(["[", node.identifier, "]"])
          : node.referenceType === "collapsed"
            ? "[]"
            : ""
      ]);
    case "imageReference":
      switch (node.referenceType) {
        case "full":
          return concat(["![", node.alt || "", "][", node.identifier, "]"]);
        default:
          return concat([
            "![",
            node.alt,
            "]",
            node.referenceType === "collapsed" ? "[]" : ""
          ]);
      }
    case "definition": {
      const lineOrSpace = options.proseWrap === "always" ? line : " ";
      return group(
        concat([
          concat(["[", node.identifier, "]:"]),
          indent(
            concat([
              lineOrSpace,
              printUrl(node.url),
              node.title === null
                ? ""
                : concat([lineOrSpace, printTitle(node.title, options, false)])
            ])
          )
        ])
      );
    }
    case "footnote":
      return concat(["[^", printChildren(path, options, print), "]"]);
    case "footnoteReference":
      return concat(["[^", node.identifier, "]"]);

~~~

#### 4. bash

~~~
sed -n 388,900p src/language-markdown/printer-markdown.js; cat src/doc/doc-utils.js; cat tests/markdown_long*/jsfmt.spec.js tests/markdown_{list,paragraph,table}/jsfmt.spec.js; cat tests_config/run_spec.js; grep -rn "proseWrap" tests --include=jsfmt.spec.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
}

function printListItem(path, options, print, listPrefix) {
  const node = path.getValue();
  const prefix = node.checked === null ? "" : node.checked ? "[x] " : "[ ] ";
  return concat([
    prefix,
    printChildren(path, options, print, {
      processor: (childPath, index) => {
        if (index === 0 && childPath.getValue().type !== "list") {
          return align(" ".repeat(prefix.length), childPath.call(print));
        }

        const alignment = " ".repeat(
          clamp(options.tabWidth - listPrefix.length, 0, 3) // 4+ will cause indented code block
        );
        return concat([alignment, align(alignment, childPath.call(print))]);
      }
    })
  ]);
}

function alignListPrefix(prefix, options) {
  const additionalSpaces = getAdditionalSpaces();
  return (
    prefix +
    " ".repeat(
      additionalSpaces >= 4 ? 0 : additionalSpaces // 4+ will cause indented code block
    )
  );

  function getAdditionalSpaces() {
    const restSpaces = prefix.length % options.tabWidth;
    return restSpaces === 0 ? 0 : options.tabWidth - restSpaces;
  }
}

function getNthListSiblingIndex(node, parentNode) {
  return getNthSiblingIndex(
    node,
    parentNode,
    siblingNode => siblingNode.ordered === node.ordered
  );
}

function replaceNewlinesWith(str, doc) {
  return join(doc, str.split("\n"));
}

function getNthSiblingIndex(node, parentNode, condition) {
  condition = condition || (() => true);

  let index = -1;

  for (const childNode of parentNode.children) {
    if (childNode.type === node.type && condition(childNode)) {
      index++;
    } else {
      index = -1;
    }

    if (childNode === node) {
      return index;
    }
  }
}

function getAncestorCounter(path, typeOrTypes) {
  const types = [].concat(typeOrTypes);

  let counter = -1;
  let ancestorNode;

  while ((ancestorNode = path.getParentNode(++counter))) {
    if (types.indexOf(ancestorNode.type) !== -1) {
      return counter;
    }
  }

  return -1;
}

function getAncestorNode(path, typeOrTypes) {
  const counter = getAncestorCounter(path, typeOrTypes);
  return counter === -1 ? null : path.getParentNode(counter);
}

function printLine(path, value, options) {
  if (options.proseWrap === "preserve" && value === "\n") {
    return hardline;
  }

  const isBreakable =
    options.proseWrap === "always" &&
    !getAncestorNode(path, SINGLE_LINE_NODE_TYPES);
  return value !== ""
    ? isBreakable
      ? line
      : " "
    : isBreakable
      ? softline
      : "";
}

function printTable(path, options, print) {
  const node = path.getValue();
  const contents = []; // { [rowIndex: number]: { [columnIndex: number]: string } }

  path.map(rowPath => {
    const rowContents = [];

    rowPath.map(cellPath => {
      rowContents.push(
        printDocToString(cellPath.call(print), options).formatted
      );
    }, "children");

    contents.push(rowContents);
  }, "children");

  const columnMaxWidths = contents.reduce(
    (currentWidths, rowContents) =>
      currentWidths.map((width, columnIndex) =>
        Math.max(width, privateUtil.getStringWidth(rowContents[columnIndex]))
      ),
    contents[0].map(() => 3) // minimum width = 3 (---, :--, :-:, --:)
  );

  return join(hardline, [
    printRow(contents[0]),
    printSeparator(),
    join(hardline, contents.slice(1).map(printRow))
  ]);

  function printSeparator() {
    return concat([
      "| ",
      join(
        " | ",
        columnMaxWidths.map((width, index) => {
          switch (node.align[index]) {
            case "left":
              return ":" + "-".repeat(width - 1);
            case "right":
              return "-".repeat(width - 1) + ":";
            case "center":
              return ":" + "-".repeat(width - 2) + ":";
            default:
              return "-".repeat(width);
          }
        })
      ),
      " |"
    ]);
  }

  function printRow(rowContents) {
    return concat([
      "| ",
      join(
        " | ",
        rowContents.map((rowContent, columnIndex) => {
          switch (node.align[columnIndex]) {
            case "right":
              return alignRight(rowContent, columnMaxWidths[columnIndex]);
            case "center":
              return alignCenter(rowContent, columnMaxWidths[columnIndex]);
            default:
              return alignLeft(rowContent, columnMaxWidths[columnIndex]);
          }
        })
      ),
      " |"
    ]);
  }

  function alignLeft(text, width) {
    return concat([text, " ".repeat(width - privateUtil.getStringWidth(text))]);
  }

  function alignRight(text, width) {
    return concat([" ".repeat(width - privateUtil.getStringWidth(text)), text]);
  }

  function alignCenter(text, width) {
    const spaces = width - privateUtil.getStringWidth(text);
    const left = Math.floor(spaces / 2);
    const right = spaces - left;
    return concat([" ".repeat(left), text, " ".repeat(right)]);
  }
}

function printRoot(path, options, print) {
  /** @typedef {{ index: number, offset: number }} IgnorePosition */
  /** @type {Array<{start: IgnorePosition, end: IgnorePosition}>} */
  const ignoreRanges = [];

  /** @type {IgnorePosition | null} */
  let ignoreStart = null;

  const children = path.getValue().children;
  children.forEach((childNode, index) => {
    switch (isPrettierIgnore(childNode)) {
      case "start":
        if (ignoreStart === null) {
          ignoreStart = { index, offset: childNode.position.end.offset };
        }
        break;
      case "end":
        if (ignoreStart !== null) {
          ignoreRanges.push({
            start: ignoreStart,
            end: { index, offset: childNode.position.start.offset }
          });
          ignoreStart = null;
        }
        break;
      default:
        // do nothing
        break;
    }
  });

  return printChildren(path, options, print, {
    processor: (childPath, index) => {
      if (ignoreRanges.length !== 0) {
        const ignoreRange = ignoreRanges[0];

        if (index === ignoreRange.start.index) {
...[12072 characters omitted]...
t" &&
    doc.parts.length === 2 &&
    doc.parts[1].type === "concat" &&
    doc.parts[1].parts.length === 2 &&
    doc.parts[1].parts[0].hard &&
    doc.parts[1].parts[1].type === "break-parent"
  ) {
    return doc.parts[0];
  }
  return doc;
}

module.exports = {
  isEmpty,
  willBreak,
  isLineNext,
  traverseDoc,
  mapDoc,
  propagateBreaks,
  removeLines,
  stripTrailingHardline
};
/usr/bin/cat: 'tests/markdown_long*/jsfmt.spec.js': No such file or directory
run_spec(__dirname, ["markdown"], { proseWrap: "always" });
run_spec(__dirname, ["markdown"], { proseWrap: "always", tabWidth: 4 });
run_spec(__dirname, ["markdown"], { proseWrap: "always", tabWidth: 999 });
run_spec(__dirname, ["markdown"], { proseWrap: "always", tabWidth: 0 });
run_spec(__dirname, ["markdown"], { proseWrap: "always" });
run_spec(__dirname, ["markdown"], { proseWrap: "never" });
run_spec(__dirname, ["markdown"], { proseWrap: "preserve" });
run_spec(__dirname, ["markdown"], { proseWrap: "always" });
"use strict";

const fs = require("fs");
const extname = require("path").extname;

const AST_COMPARE = process.env["AST_COMPARE"];
const TEST_STANDALONE = process.env["TEST_STANDALONE"];

const prettier = !TEST_STANDALONE
  ? require("prettier/local")
  : require("prettier/standalone");

function run_spec(dirname, parsers, options) {
  /* instabul ignore if */
  if (!parsers || !parsers.length) {
    throw new Error(`No parsers were specified for ${dirname}`);
  }

  fs.readdirSync(dirname).forEach(filename => {
    // We need to have a skipped test with the same name of the snapshots,
    // so Jest doesn't mark them as obsolete.
    if (TEST_STANDALONE && parsers.some(skipStandalone)) {
      parsers.forEach(parser =>
        test.skip(`${filename} - ${parser}-verify`, () => {})
      );
      return;
    }

    const path = dirname + "/" + filename;
    if (
      extname(filename) !== ".snap" &&
      fs.lstatSync(path).isFile() &&
      filename[0] !== "." &&
      filename !== "jsfmt.spec.js"
    ) {
      let rangeStart = 0;
      let rangeEnd = Infinity;
      let cursorOffset;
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

      const input = source.replace("<|>", (match, offset) => {
        cursorOffset = offset;
        return "";
      });

      const mergedOptions = Object.assign(mergeDefaultOptions(options || {}), {
        parser: parsers[0],
        rangeStart,
        rangeEnd,
        cursorOffset
      });
      const output = prettyprint(input, path, mergedOptions);
      test(`${filename} - ${mergedOptions.parser}-verify`, () => {
        expect(
          raw(source + "~".repeat(mergedOptions.printWidth) + "\n" + output)
        ).toMatchSnapshot();
      });

      parsers.slice(1).forEach(parser => {
        const verifyOptions = Object.assign({}, mergedOptions, { parser });
        test(`${filename} - ${parser}-verify`, () => {
          const verifyOutput = prettyprint(input, path, verifyOptions);
          expect(output).toEqual(verifyOutput);
        });
      });

      if (AST_COMPARE) {
        test(`${path} parse`, () => {
          const compareOptions = Object.assign({}, mergedOptions);
          delete compareOptions.cursorOffset;
          const astMassaged = parse(input, compareOptions);
          let ppastMassaged = undefined;

          expect(() => {
            ppastMassaged = parse(
              prettyprint(input, path, compareOptions),
              compareOptions
            );
          }).not.toThrow();

          expect(ppastMassaged).toBeDefined();
          if (!astMassaged.errors || astMassaged.errors.length === 0) {
            expect(astMassaged).toEqual(ppastMassaged);
          }
        });
      }
    }
  });
}

global.run_spec = run_spec;

function parse(string, opts) {
  return prettier.__debug.parse(string, opts, /* massage */ true).ast;
}

function prettyprint(src, filename, options) {
  const result = prettier.formatWithCursor(
    src,
    Object.assign(
      {
        filepath: filename
      },
      options
    )
  );
  if (options.cursorOffset >= 0) {
    result.formatted =
      result.formatted.slice(0, result.cursorOffset) +
      "<|>" +
      result.formatted.slice(result.cursorOffset);
  }
  return result.formatted;
}

function read(filename) {
  return fs.readFileSync(filename, "utf8");
}

function skipStandalone(parser) {
  return new Set(["parse5"]).has(parser);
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
tests/markdown_html/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/yaml_block_literal/jsfmt.spec.js:2:run_spec(__dirname, ["yaml"], { proseWrap: "always" });
tests/yaml_quote/jsfmt.spec.js:3:run_spec(__dirname, ["yaml"], { proseWrap: "never" });
tests/yaml_quote/jsfmt.spec.js:4:run_spec(__dirname, ["yaml"], { proseWrap: "always" });
tests/yaml_block_folded/jsfmt.spec.js:2:run_spec(__dirname, ["yaml"], { proseWrap: "always" });
tests/markdown_liquid/jsfmt.spec.js:2:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_spec/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_thematicBreak/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_word/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_indentation/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always", useTabs: true });
tests/markdown_linkReference/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_linkReference/jsfmt.spec.js:2:run_spec(__dirname, ["markdown"], { proseWrap: "never" });
tests/markdown_link/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_link/jsfmt.spec.js:2:run_spec(__dirname, ["markdown"], { proseWrap: "always", singleQuote: true });
tests/markdown_emphasis/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_footnoteDefinition/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_footnote/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_inlineCode/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_splitCjkText/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_break/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_toml/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_blockquote/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_image/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_yaml/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/multiparser_js_markdown/jsfmt.spec.js:1:run_spec(__dirname, ["babylon"], { proseWrap: "always" });
tests/yaml_plain/jsfmt.spec.js:2:run_spec(__dirname, ["yaml"], { proseWrap: "never" });
tests/yaml_plain/jsfmt.spec.js:3:run_spec(__dirname, ["yaml"], { proseWrap: "always" });
tests/markdown/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown/jsfmt.spec.js:2:run_spec(__dirname, ["markdown"], { proseWrap: "always", singleQuote: true });
tests/markdown_paragraph/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_paragraph/jsfmt.spec.js:2:run_spec(__dirname, ["markdown"], { proseWrap: "never" });
tests/markdown_paragraph/jsfmt.spec.js:3:run_spec(__dirname, ["markdown"], { proseWrap: "preserve" });
tests/markdown_delete/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/yaml_spec/jsfmt.spec.js:2:run_spec(__dirname, ["yaml"], { proseWrap: "always" });
tests/markdown_jsx_semi/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { semi: true, proseWrap: "always" });
tests/markdown_jsx_semi/jsfmt.spec.js:2:run_spec(__dirname, ["markdown"], { semi: false, proseWrap: "always" });
tests/markdown_table/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_code/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_strong/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_definition/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_ignore/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_list/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_list/jsfmt.spec.js:2:run_spec(__dirname, ["markdown"], { proseWrap: "always", tabWidth: 4 });
tests/markdown_list/jsfmt.spec.js:3:run_spec(__dirname, ["markdown"], { proseWrap: "always", tabWidth: 999 });
tests/markdown_list/jsfmt.spec.js:4:run_spec(__dirname, ["markdown"], { proseWrap: "always", tabWidth: 0 });
tests/markdown_footnoteReference/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_heading/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });
tests/markdown_imageReference/jsfmt.spec.js:1:run_spec(__dirname, ["markdown"], { proseWrap: "always" });

~~~

#### 5. bash

~~~
sed -n 1,175p src/doc/doc-utils.js; grep -rn "\[^" tests/markdown/*.md | grep -v "\](" | head; sed -n 1,40p tests/markdown_paragraph/__snapshots__/*; git log --stat -3 --format=%s -- tests/markdown_footnoteDefinition
~~~

**Result 5**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 0.2s
"use strict";

// Using a unique object to compare by reference.
const traverseDocOnExitStackMarker = {};

function traverseDoc(doc, onEnter, onExit, shouldTraverseConditionalGroups) {
  const docsStack = [doc];

  while (docsStack.length !== 0) {
    const doc = docsStack.pop();

    if (doc === traverseDocOnExitStackMarker) {
      onExit(docsStack.pop());
      continue;
    }

    let shouldRecurse = true;
    if (onEnter) {
      if (onEnter(doc) === false) {
        shouldRecurse = false;
      }
    }

    if (onExit) {
      docsStack.push(doc);
      docsStack.push(traverseDocOnExitStackMarker);
    }

    if (shouldRecurse) {
      // When there are multiple parts to process,
      // the parts need to be pushed onto the stack in reverse order,
      // so that they are processed in the original order
      // when the stack is popped.
      if (doc.type === "concat" || doc.type === "fill") {
        for (let ic = doc.parts.length, i = ic - 1; i >= 0; --i) {
          docsStack.push(doc.parts[i]);
        }
      } else if (doc.type === "if-break") {
        if (doc.flatContents) {
          docsStack.push(doc.flatContents);
        }
        if (doc.breakContents) {
          docsStack.push(doc.breakContents);
        }
      } else if (doc.type === "group" && doc.expandedStates) {
        if (shouldTraverseConditionalGroups) {
          for (let ic = doc.expandedStates.length, i = ic - 1; i >= 0; --i) {
            docsStack.push(doc.expandedStates[i]);
          }
        } else {
          docsStack.push(doc.contents);
        }
      } else if (doc.contents) {
        docsStack.push(doc.contents);
      }
    }
  }
}

function mapDoc(doc, cb) {
  if (doc.type === "concat" || doc.type === "fill") {
    const parts = doc.parts.map(part => mapDoc(part, cb));
    return cb(Object.assign({}, doc, { parts }));
  } else if (doc.type === "if-break") {
    const breakContents = doc.breakContents && mapDoc(doc.breakContents, cb);
    const flatContents = doc.flatContents && mapDoc(doc.flatContents, cb);
    return cb(Object.assign({}, doc, { breakContents, flatContents }));
  } else if (doc.contents) {
    const contents = mapDoc(doc.contents, cb);
    return cb(Object.assign({}, doc, { contents }));
  }
  return cb(doc);
}

function findInDoc(doc, fn, defaultValue) {
  let result = defaultValue;
  let hasStopped = false;
  function findInDocOnEnterFn(doc) {
    const maybeResult = fn(doc);
    if (maybeResult !== undefined) {
      hasStopped = true;
      result = maybeResult;
    }
    if (hasStopped) {
      return false;
    }
  }
  traverseDoc(doc, findInDocOnEnterFn);
  return result;
}

function isEmpty(n) {
  return typeof n === "string" && n.length === 0;
}

function isLineNextFn(doc) {
  if (typeof doc === "string") {
    return false;
  }
  if (doc.type === "line") {
    return true;
  }
}

function isLineNext(doc) {
  return findInDoc(doc, isLineNextFn, false);
}

function willBreakFn(doc) {
  if (doc.type === "group" && doc.break) {
    return true;
  }
  if (doc.type === "line" && doc.hard) {
    return true;
  }
  if (doc.type === "break-parent") {
    return true;
  }
}

function willBreak(doc) {
  return findInDoc(doc, willBreakFn, false);
}

function breakParentGroup(groupStack) {
  if (groupStack.length > 0) {
    const parentGroup = groupStack[groupStack.length - 1];
    // Breaks are not propagated through conditional groups because
    // the user is expected to manually handle what breaks.
    if (!parentGroup.expandedStates) {
      parentGroup.break = true;
    }
  }
  return null;
}

function propagateBreaks(doc) {
  const alreadyVisitedSet = new Set();
  const groupStack = [];
  function propagateBreaksOnEnterFn(doc) {
    if (doc.type === "break-parent") {
      breakParentGroup(groupStack);
    }
    if (doc.type === "group") {
      groupStack.push(doc);
      if (alreadyVisitedSet.has(doc)) {
        return false;
      }
      alreadyVisitedSet.add(doc);
    }
  }
  function propagateBreaksOnExitFn(doc) {
    if (doc.type === "group") {
      const group = groupStack.pop();
      if (group.break) {
        breakParentGroup(groupStack);
      }
    }
  }
  traverseDoc(
    doc,
    propagateBreaksOnEnterFn,
    propagateBreaksOnExitFn,
    /* shouldTraverseConditionalGroups */ true
  );
}

function removeLinesFn(doc) {
  // Force this doc into flat mode by statically converting all
  // lines into spaces (or soft lines into nothing). Hard lines
  // should still output because there's too great of a chance
  // of breaking existing assumptions otherwise.
  if (doc.type === "line" && !doc.hard) {
    return doc.soft ? "" : " ";
  } else if (doc.type === "if-break") {
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`cjk.md - markdown-verify 1`] = `
這是一段很長很長很長很長很長很長很長很長很長很長很長很長很長很長很長很長很長很長很長的段落

這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！這是一個English混合著中文的一段Paragraph！

全　　形　空白全　　形　空白全　　形　空白全　　形　空白全　　形　空白全　　形　空白全　　形　空白全　　形　空白

This ia an english paragraph with a CJK quote "中文".

This ia an english paragraph with a CJK quote “中文“.

扩展运算符（spread）是三个点（\`...\`）。

::: warning 注意
该网站在国外无法访问，故以下演示无效
:::
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
這是一段很長很長很長很長很長很長很長很長很長很長很長很長很長很長很長很長很長很長
很長的段落

這是一個 English 混合著中文的一段 Paragraph！這是一個 English 混合著中文的一段
Paragraph！這是一個 English 混合著中文的一段 Paragraph！這是一個 English 混合著
中文的一段 Paragraph！這是一個 English 混合著中文的一段 Paragraph！這是一個
English 混合著中文的一段 Paragraph！這是一個 English 混合著中文的一段
Paragraph！這是一個 English 混合著中文的一段 Paragraph！這是一個 English 混合著
中文的一段 Paragraph！這是一個 English 混合著中文的一段 Paragraph！這是一個
English 混合著中文的一段 Paragraph！這是一個 English 混合著中文的一段
Paragraph！這是一個 English 混合著中文的一段 Paragraph！這是一個 English 混合著
中文的一段 Paragraph！這是一個 English 混合著中文的一段 Paragraph！這是一個
English 混合著中文的一段 Paragraph！

全　　形　空白全　　形　空白全　　形　空白全　　形　空白全　　形　空白
全　　形　空白全　　形　空白全　　形　空白

This ia an english paragraph with a CJK quote "中文".

This ia an english paragraph with a CJK quote “中文“.

Upgrade jest to 22 (#4782)

 .../markdown_footnoteDefinition/__snapshots__/jsfmt.spec.js.snap  | 8 ++++----
 1 file changed, 4 insertions(+), 4 deletions(-)
fix(markdown): print multiline content correctly in footnoteDefinition (#3787)

 .../__snapshots__/jsfmt.spec.js.snap               | 116 ++++++++++++++++++++-
 tests/markdown_footnoteDefinition/multiline.md     |  23 ++++
 tests/markdown_footnoteDefinition/sibling.md       |  23 ++++
 3 files changed, 161 insertions(+), 1 deletion(-)
feat(markdown): add `proseWrap: "preserve"` option (#3340)

 tests/markdown_footnoteDefinition/jsfmt.spec.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 6. bash

~~~
cat > /tmp/t.js <<'E'
const p=require("/testbed");
const L="long ".repeat(18)+"end";
const c={
 long:`[^a]: ${L}`, sib:`[^a]: ${L}\n[^b]: b\n[^c]: ${L}\n\ntext`, multi:`[^a]: ${L}\n\n    second ${L}\n\n[^b]: b`,
 quote:`[^a]: > ${L}`, list:`[^a]: - ${L}`, heading:`[^a]: # ${L}`, url:`[^a]: https://example.com/${"x".repeat(90)}`,
 twoline:`[^a]: one\n    two`, code:"[^a]: `x\n    "+L.replace(/ /g,"_")+"`", empty:"[^a]:", emptysib:"[^a]:\n[^b]: b", html:`[^a]: <div>\n    x</div>`, nest:`> [^a]: ${L}`, li:`- [^a]: ${L}`,brk:`[^a]: a\\\n    b`,fmt:`[^a]: **${L}** [${L}](x) \`${L}\``, table:"[^a]: | a | b |\n    |--|--|\n    | 1 | 2 |"};
for(const k in c)for(const w of ["preserve","never","always"]){const f=s=>p.format(s,{parser:"markdown",proseWrap:w});const o=f(c[k]);console.log("##",k,w,f(o)===o?"":"UNSTABLE");console.log(o.replace(/ $/gm,"·"))}
E
node /tmp/t.js | tee /tmp/before.txt
~~~

**Result 6**

~~~
exit code 0, 1.0s
## long preserve
[^a]:

  long long long long long long long long long long long long long long long long long long end

## long never
[^a]:

  long long long long long long long long long long long long long long long long long long end

## long always
[^a]:

  long long long long long long long long long long long long long long long
  long long long end

## sib preserve
[^a]:

  long long long long long long long long long long long long long long long long long long end

[^b]: b
[^c]:

  long long long long long long long long long long long long long long long long long long end

text

## sib never
[^a]:

  long long long long long long long long long long long long long long long long long long end

[^b]: b
[^c]:

  long long long long long long long long long long long long long long long long long long end

text

## sib always
[^a]:

  long long long long long long long long long long long long long long long
  long long long end

[^b]: b
[^c]:

  long long long long long long long long long long long long long long long
  long long long end

text

## multi preserve
[^a]:

  long long long long long long long long long long long long long long long long long long end

  second long long long long long long long long long long long long long long long long long long end

[^b]: b

## multi never
[^a]:

  long long long long long long long long long long long long long long long long long long end

  second long long long long long long long long long long long long long long long long long long end

[^b]: b

## multi always
[^a]:

  long long long long long long long long long long long long long long long
  long long long end

  second long long long long long long long long long long long long long long
  long long long long end

[^b]: b

## quote preserve
[^a]:

  > long long long long long long long long long long long long long long long long long long end

## quote never
[^a]:

  > long long long long long long long long long long long long long long long long long long end

## quote always
[^a]:

  > long long long long long long long long long long long long long long long
  > long long long end

## list preserve
[^a]:

  - long long long long long long long long long long long long long long long long long long end

## list never
[^a]:

  - long long long long long long long long long long long long long long long long long long end

## list always
[^a]:

  - long long long long long long long long long long long long long long long
    long long long end

## heading preserve
[^a]:

  # long long long long long long long long long long long long long long long long long long end

## heading never
[^a]:

  # long long long long long long long long long long long long long long long long long long end

## heading always
[^a]:

  # long long long long long long long long long long long long long long long long long long end

## url preserve
[^a]:

  https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

## url never
[^a]:

  https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

## url always
[^a]:

  https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

## twoline preserve
[^a]:

  one
  two

## twoline never
[^a]: one two

## twoline always
[^a]: one two

## code preserve
[^a]:

  `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`

## code never
[^a]:

  `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`

## code always
[^a]:

  `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`

## empty preserve
[^a]:

## empty never
[^a]:

## empty always
[^a]:

## emptysib preserve
[^a]:
[^b]: b

## emptysib never
[^a]:
[^b]: b

## emptysib always
[^a]:
[^b]: b

## html preserve UNSTABLE
[^a]:

  <div>
  x</div>

## html never UNSTABLE
[^a]:

  <div>
  x</div>

## html always UNSTABLE
[^a]:

  <div>
  x</div>

## nest preserve
> [^a]: long long long long long long long long long long long long long long long long long long end

## nest never
> [^a]: long long long long long long long long long long long long long long long long long long end

## nest always
> [^a]: long long long long long long long long long long long long long long
> long long long long end

## li preserve
- [^a]: long long long long long long long long long long long long long long long long long long end

## li never
- [^a]: long long long long long long long long long long long long long long long long long long end

## li always
- [^a]: long long long long long long long long long long long long long long
  long long long long end

## brk preserve UNSTABLE
[^a]:

  a\
  b

## brk never UNSTABLE
[^a]:

  a\
  b

## brk always UNSTABLE
[^a]:

  a\
  b

## fmt preserve
[^a]:

  **long long long long long long long long long long long long long long long long long long end** [long long long long long long long long long long long long long long long long long long end](x) `long long long long long long long long long long long long long long long long long long end`

## fmt never
[^a]:

  **long long long long long long long long long long long long long long long long long long end** [long long long long long long long long long long long long long long long long long long end](x) `long long long long long long long long long long long long long long long long long long end`

## fmt always
[^a]:

  **long long long long long long long long long long long long long long long
  long long long end**
  [long long long long long long long long long long long long long long long long long long end](x)
  `long long long long long long long long long long long long long long long long long long end`

## table preserve
[^a]:

  | a   | b   |
  | --- | --- |
  | 1   | 2   |

## table never
[^a]:

  | a   | b   |
  | --- | --- |
  | 1   | 2   |

## table always
[^a]:

  | a   | b   |
  | --- | --- |
  | 1   | 2   |

(node:199) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)

~~~

#### 7. create

~~~
{
 "path": "tests/markdown_footnoteDefinition_long/jsfmt.spec.js",
 "content": "run_spec(__dirname, [\"markdown\"], { proseWrap: \"preserve\" });\nrun_spec(__dirname, [\"markdown\"], { proseWrap: \"never\" });\n"
}
~~~

**Result 7**

~~~
Created tests/markdown_footnoteDefinition_long/jsfmt.spec.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "tests/markdown_footnoteDefinition_long/issue.md",
 "content": "The eRegulations platform, which originated at CFPB is being used by other Federal agencies [^1] and continues to be improved based on public feedback; [^1]\n\n[^1]: The Bureau of Alcohol, Tobacco, Firearms, and Explosives (ATF) has adopted a beta version of “eRegulations,” accessible at <a href=\"https://atf-eregs.18f.gov/\">https://atf-eregs.18f.gov/</a>.\n"
}
~~~

**Result 8**

~~~
Created tests/markdown_footnoteDefinition_long/issue.md. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "tests/markdown_footnoteDefinition_long/sibling.md",
 "content": "[^a]: this is a long long long long long long long long long long long long long paragraph.\n[^b]: b\n[^c]: > this is a long long long long long long long long long long long long long blockquote.\n[^d]: https://example.com/a-long-long-long-long-long-long-long-long-long-long-long-long-long-url\n[^e]: e\n"
}
~~~

**Result 9**

~~~
Created tests/markdown_footnoteDefinition_long/sibling.md. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "tests/markdown_footnoteDefinition_long/multiline.md",
 "content": "[^a]: this is a long long long long long long long long long long long long long paragraph.\n\n    this is another paragraph.\n\n[^b]: > 123\n      >\n      > 456\n"
}
~~~

**Result 10**

~~~
Created tests/markdown_footnoteDefinition_long/multiline.md. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
 "path": "tests/markdown_footnoteDefinition_long/__snapshots__/jsfmt.spec.js.snap",
 "content": "// Jest Snapshot v1, https://goo.gl/fbAQLP\n\nexports[`issue.md - markdown-verify 1`] = `\nThe eRegulations platform, which originated at CFPB is being used by other Federal agencies [^1] and continues to be improved based on public feedback; [^1]\n\n[^1]: The Bureau of Alcohol, Tobacco, Firearms, and Explosives (ATF) has adopted a beta version of “eRegulations,” accessible at <a href=\"https://atf-eregs.18f.gov/\">https://atf-eregs.18f.gov/</a>.\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nThe eRegulations platform, which originated at CFPB is being used by other Federal agencies [^1] and continues to be improved based on public feedback; [^1]\n\n[^1]: The Bureau of Alcohol, Tobacco, Firearms, and Explosives (ATF) has adopted a beta version of “eRegulations,” accessible at <a href=\"https://atf-eregs.18f.gov/\">https://atf-eregs.18f.gov/</a>.\n\n`;\n\nexports[`issue.md - markdown-verify 2`] = `\nThe eRegulations platform, which originated at CFPB is being used by other Federal agencies [^1] and continues to be improved based on public feedback; [^1]\n\n[^1]: The Bureau of Alcohol, Tobacco, Firearms, and Explosives (ATF) has adopted a beta version of “eRegulations,” accessible at <a href=\"https://atf-eregs.18f.gov/\">https://atf-eregs.18f.gov/</a>.\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nThe eRegulations platform, which originated at CFPB is being used by other Federal agencies [^1] and continues to be improved based on public feedback; [^1]\n\n[^1]: The Bureau of Alcohol, Tobacco, Firearms, and Explosives (ATF) has adopted a beta version of “eRegulations,” accessible at <a href=\"https://atf-eregs.18f.gov/\">https://atf-eregs.18f.gov/</a>.\n\n`;\n\nexports[`multiline.md - markdown-verify 1`] = `\n[^a]: this is a long long long long long long long long long long long long long paragraph.\n\n    this is another paragraph.\n\n[^b]: > 123\n      >\n      > 456\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\n[^a]: this is a long long long long long long long long long long long long long paragraph.\n\n  this is another paragraph.\n\n[^b]:\n\n  > 123\n  >\n  > 456\n\n`;\n\nexports[`multiline.md - markdown-verify 2`] = `\n[^a]: this is a long long long long long long long long long long long long long paragraph.\n\n    this is another paragraph.\n\n[^b]: > 123\n      >\n      > 456\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\n[^a]: this is a long long long long long long long long long long long long long paragraph.\n\n  this is another paragraph.\n\n[^b]:\n\n  > 123\n  >\n  > 456\n\n`;\n\nexports[`sibling.md - markdown-verify 1`] = `\n[^a]: this is a long long long long long long long long long long long long long paragraph.\n[^b]: b\n[^c]: > this is a long long long long long long long long long long long long long blockquote.\n[^d]: https://example.com/a-long-long-long-long-long-long-long-long-long-long-long-long-long-url\n[^e]: e\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\n[^a]: this is a long long long long long long long long long long long long long paragraph.\n[^b]: b\n[^c]: > this is a long long long long long long long long long long long long long blockquote.\n[^d]: https://example.com/a-long-long-long-long-long-long-long-long-long-long-long-long-long-url\n[^e]: e\n\n`;\n\nexports[`sibling.md - markdown-verify 2`] = `\n[^a]: this is a long long long long long long long long long long long long long paragraph.\n[^b]: b\n[^c]: > this is a long long long long long long long long long long long long long blockquote.\n[^d]: https://example.com/a-long-long-long-long-long-long-long-long-long-long-long-long-long-url\n[^e]: e\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\n[^a]: this is a long long long long long long long long long long long long long paragraph.\n[^b]: b\n[^c]: > this is a long long long long long long long long long long long long long blockquote.\n[^d]: https://example.com/a-long-long-long-long-long-long-long-long-long-long-long-long-long-url\n[^e]: e\n\n`;\n"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 12. bash

~~~
npx jest --ci tests/markdown_footnoteDefinition 2>&1 | grep -E "✓|✕|^Tests|●" ; grep -rn "isLineNext" src | head
~~~

**Result 11**

~~~
Created tests/markdown_footnoteDefinition_long/__snapshots__/jsfmt.spec.js.snap. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 12**

~~~
exit code 0, 3.4s
  ● issue.md - markdown-verify
  ● multiline.md - markdown-verify
  ● sibling.md - markdown-verify
  ● issue.md - markdown-verify
  ● multiline.md - markdown-verify
  ● sibling.md - markdown-verify
Tests:       6 failed, 4 passed, 10 total
src/language-js/printer-estree.js:57:  utils: { willBreak, isLineNext, isEmpty, removeLines },
src/language-js/printer-estree.js:5006:    (isLineNext(getLast(children)) || isEmpty(getLast(children)))
src/language-js/printer-estree.js:5014:    (isLineNext(children[0]) || isEmpty(children[0])) &&
src/language-js/printer-estree.js:5015:    (isLineNext(children[1]) || isEmpty(children[1]))
src/doc/doc-utils.js:96:function isLineNextFn(doc) {
src/doc/doc-utils.js:105:function isLineNext(doc) {
src/doc/doc-utils.js:106:  return findInDoc(doc, isLineNextFn, false);
src/doc/doc-utils.js:203:  isLineNext,

~~~

#### 13. edit

~~~
{
 "path": "src/language-markdown/printer-markdown.js",
 "old": "      const nextNode = path.getParentNode().children[path.getName() + 1];\n      return concat([\n        \"[^\",\n        node.identifier,\n        \"]: \",\n        group(\n          concat([\n            align(\n              \" \".repeat(options.tabWidth),\n              printChildren(path, options, print, {\n                processor: (childPath, index) =>\n                  index === 0\n                    ? group(concat([softline, softline, childPath.call(print)]))\n                    : childPath.call(print)\n              })\n            ),\n            nextNode && nextNode.type === \"footnoteDefinition\" ? softline : \"\"\n          ])\n        )\n      ]);",
 "new": "      const nextNode = path.getParentNode().children[path.getName() + 1];\n      const printedChildren = printChildren(path, options, print, {\n        processor: (childPath, index) => {\n          const printedChild = childPath.call(print);\n          // content that always stays on a single line should be kept next to\n          // the label no matter how long it is\n          return index === 0 && isLineNext(printedChild)\n            ? group(concat([softline, softline, printedChild]))\n            : printedChild;\n        }\n      });\n      return concat([\n        \"[^\",\n        node.identifier,\n        \"]: \",\n        group(\n          concat([\n            align(\" \".repeat(options.tabWidth), printedChildren),\n            nextNode &&\n            nextNode.type === \"footnoteDefinition\" &&\n            isLineNext(printedChildren)\n              ? softline\n              : \"\"\n          ])\n        )\n      ]);"
}
~~~

**Result 13**

~~~
Edited src/language-markdown/printer-markdown.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/language-markdown/printer-markdown.js",
 "old": "  utils: { mapDoc },",
 "new": "  utils: { isLineNext, mapDoc },"
}
~~~

**Result 14**

~~~
Edited src/language-markdown/printer-markdown.js (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "node /tmp/t.js > /tmp/after.txt 2>/dev/null; diff /tmp/before.txt /tmp/after.txt; npx jest --ci 2>&1 | grep -E \"✕|^Tests|●|^Test Suites|^Snap\" ; node bin/prettier.js -l src/language-markdown/printer-markdown.js; npx eslint src/language-markdown; git status --short",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 35.9s
2,4c2
< [^a]:
<
<   long long long long long long long long long long long long long long long long long long end
---
> [^a]: long long long long long long long long long long long long long long long long long long end
7,9c5
< [^a]:
<
<   long long long long long long long long long long long long long long long long long long end
---
> [^a]: long long long long long long long long long long long long long long long long long long end
12,14c8
< [^a]:
<
<   long long long long long long long long long long long long long long long
---
> [^a]: long long long long long long long long long long long long long long long
18,21c12
< [^a]:
<
<   long long long long long long long long long long long long long long long long long long end
<
---
> [^a]: long long long long long long long long long long long long long long long long long long end
23,25c14
< [^c]:
<
<   long long long long long long long long long long long long long long long long long long end
---
> [^c]: long long long long long long long long long long long long long long long long long long end
30,33c19
< [^a]:
<
<   long long long long long long long long long long long long long long long long long long end
<
---
> [^a]: long long long long long long long long long long long long long long long long long long end
35,37c21
< [^c]:
<
<   long long long long long long long long long long long long long long long long long long end
---
> [^c]: long long long long long long long long long long long long long long long long long long end
42,44c26
< [^a]:
<
<   long long long long long long long long long long long long long long long
---
> [^a]: long long long long long long long long long long long long long long long
46d27
<
48,50c29
< [^c]:
<
<   long long long long long long long long long long long long long long long
---
> [^c]: long long long long long long long long long long long long long long long
56,58c35
< [^a]:
<
<   long long long long long long long long long long long long long long long long long long end
---
> [^a]: long long long long long long long long long long long long long long long long long long end
61d37
<
65,67c41
< [^a]:
<
<   long long long long long long long long long long long long long long long long long long end
---
> [^a]: long long long long long long long long long long long long long long long long long long end
70d43
<
74,76c47
< [^a]:
<
<   long long long long long long long long long long long long long long long
---
> [^a]: long long long long long long long long long long long long long long long
81d51
<
85,87c55
< [^a]:
<
<   > long long long long long long long long long long long long long long long long long long end
---
> [^a]: > long long long long long long long long long long long long long long long long long long end
90,92c58
< [^a]:
<
<   > long long long long long long long long long long long long long long long long long long end
---
> [^a]: > long long long long long long long long long long long long long long long long long long end
95,98c61,62
< [^a]:
<
<   > long long long long long long long long long long long long long long long
<   > long long long end
---
> [^a]: > long long long long long long long long long long long long long long
>   > long long long long end
101,103c65
< [^a]:
<
<   - long long long long long long long long long long long long long long long long long long end
---
> [^a]: - long long long long long long long long long long long long long long long long long long end
106,108c68
< [^a]:
<
<   - long long long long long long long long long long long long long long long long long long end
---
> [^a]: - long long long long long long long long long long long long long long long long long long end
111,114c71,72
< [^a]:
<
<   - long long long long long long long long long long long long long long long
<     long long long end
---
> [^a]: - long long long long long long long long long long long long long long
>     long long long long end
117,119c75
< [^a]:
<
<   # long long long long long long long long long long long long long long long long long long end
---
> [^a]: # long long long long long long long long long long long long long long long long long long end
122,124c78
< [^a]:
<
<   # long long long long long long long long long long long long long long long long long long end
---
> [^a]: # long long long long long long long long long long long long long long long long long long end
127,129c81
< [^a]:
<
<   # long long long long long long long long long long long long long long long long long long end
---
> [^a]: # long long long long long long long long long long long long long long long long long long end
132,134c84
< [^a]:
<
<   https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
---
> [^a]: https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
137,139c87
< [^a]:
<
<   https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
---
> [^a]: https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
142,144c90
< [^a]:
<
<   https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
---
> [^a]: https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
147,149c93
< [^a]:
<
<   one
---
> [^a]: one
159,161c103
< [^a]:
<
<   `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`
---
> [^a]: `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`
164,166c106
< [^a]:
<
<   `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`
---
> [^a]: `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`
169,171c109
< [^a]:
<
<   `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`
---
> [^a]: `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`
195,197c133
< [^a]:
<
<   <div>
---
> [^a]: <div>
201,203c137
< [^a]:
<
<   <div>
---
> [^a]: <div>
207,209c141
< [^a]:
<
<   <div>
---
> [^a]: <div>
233,235c165
< [^a]:
<
<   a\
---
> [^a]: a\
239,241c169
< [^a]:
<
<   a\
---
> [^a]: a\
245,247c173
< [^a]:
<
<   a\
---
> [^a]: a\
251,253c177
< [^a]:
<
<   **long long long long long long long long long long long long long long long long long long end** [long long long long long long long long long long long long long long long long long long end](x) `long long long long long long long long long long long long long long long long long long end`
---
> [^a]: **long long long long long long long long long long long long long long long long long long end** [long long long long long long long long long long long long long long long long long long end](x) `long long long long long long long long long long long long long long long long long long end`
256,258c180
< [^a]:
<
<   **long long long long long long long long long long long long long long long long long long end** [long long long long long long long long long long long long long long long long long long end](x) `long long long long long long long long long long long long long long long long long long end`
---
> [^a]: **long long long long long long long long long long long long long long long long long long end** [long long long long long long long long long long long long long long long long long long end](x) `long long long long long long long long long long long long long long long long long long end`
261,264c183,184
< [^a]:
<
<   **long long long long long long long long long long long long long long long
<   long long long end**
---
> [^a]: **long long long long long long long long long long long long long long
>   long long long long end**
269,271c189
< [^a]:
<
<   | a   | b   |
---
> [^a]: | a   | b   |
276,278c194
< [^a]:
<
<   | a   | b   |
---
> [^a]: | a   | b   |
283,285c199
< [^a]:
<
<   | a   | b   |
---
> [^a]: | a   | b   |
  ● multiline.md - markdown-verify
  ● multiline.md - markdown-verify
  ● long.md - markdown-verify
  ● multiline.md - markdown-verify
  ● sibling.md - markdown-verify
  ● multiline.md - markdown-verify
  ● multiline.md - markdown-verify
  ● long.md - markdown-verify
  ● multiline.md - markdown-verify
  ● sibling.md - markdown-verify
Snapshot Summary
Test Suites: 2 failed, 877 passed, 879 total
Tests:       5 failed, 5315 passed, 5320 total
Snapshots:   5 failed, 4281 passed, 4286 total
(node:562) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
 M package.json
 M src/language-markdown/printer-markdown.js
?? tests/markdown_footnoteDefinition_long/

~~~

**Assistant**

~~~
`isLineNext` only checks whether the document *starts* with a line: it stops at the first string. I need a "contains any line" check instead.
~~~

#### 16. edit

~~~
{
 "path": "src/doc/doc-utils.js",
 "old": "function breakParentGroup(",
 "new": "function canBreakFn(doc) {\n  if (doc.type === \"line\") {\n    return true;\n  }\n}\n\n// Whether the doc contains any line, i.e. it may be printed on multiple lines.\nfunction canBreak(doc) {\n  return findInDoc(doc, canBreakFn, false);\n}\n\nfunction breakParentGroup("
}
~~~

**Result 16**

~~~
Edited src/doc/doc-utils.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/doc/doc-utils.js",
 "old": "  willBreak,\n  isLineNext,",
 "new": "  willBreak,\n  canBreak,\n  isLineNext,"
}
~~~

**Result 17**

~~~
Edited src/doc/doc-utils.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/language-markdown/printer-markdown.js",
 "old": "isLineNext",
 "new": "canBreak",
 "replace_all": true
}
~~~

**Result 18**

~~~
Edited src/language-markdown/printer-markdown.js (3 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "node /tmp/t.js > /tmp/after.txt 2>/dev/null; diff /tmp/before.txt /tmp/after.txt | grep -v '^<'; npx jest --ci 2>&1 | grep -E \"✕|^Tests|●|^Test Suites|^Snap\" ; node bin/prettier.js -l src/language-markdown/printer-markdown.js src/doc/doc-utils.js; npx eslint src/language-markdown src/doc; git diff src; grep -rn \"willBreak\" docs commands.md src/doc/*.js | head",
 "timeout_s": 900
}
~~~

**Result 19**

~~~
exit code 0, 37.1s
2,4c2
---
> [^a]: long long long long long long long long long long long long long long long long long long end
7,9c5
---
> [^a]: long long long long long long long long long long long long long long long long long long end
18,21c14
---
> [^a]: long long long long long long long long long long long long long long long long long long end
23,25c16
---
> [^c]: long long long long long long long long long long long long long long long long long long end
30,33c21
---
> [^a]: long long long long long long long long long long long long long long long long long long end
35,37c23
---
> [^c]: long long long long long long long long long long long long long long long long long long end
56,58c42
---
> [^a]: long long long long long long long long long long long long long long long long long long end
65,67c49
---
> [^a]: long long long long long long long long long long long long long long long long long long end
85,87c67
---
> [^a]: > long long long long long long long long long long long long long long long long long long end
90,92c70
---
> [^a]: > long long long long long long long long long long long long long long long long long long end
101,103c79
---
> [^a]: - long long long long long long long long long long long long long long long long long long end
106,108c82
---
> [^a]: - long long long long long long long long long long long long long long long long long long end
117,119c91
---
> [^a]: # long long long long long long long long long long long long long long long long long long end
122,124c94
---
> [^a]: # long long long long long long long long long long long long long long long long long long end
127,129c97
---
> [^a]: # long long long long long long long long long long long long long long long long long long end
132,134c100
---
> [^a]: https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
137,139c103
---
> [^a]: https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
142,144c106
---
> [^a]: https://example.com/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
159,161c121
---
> [^a]: `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`
164,166c124
---
> [^a]: `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`
169,171c127
---
> [^a]: `x long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_long_end`
251,253c207
---
> [^a]: **long long long long long long long long long long long long long long long long long long end** [long long long long long long long long long long long long long long long long long long end](x) `long long long long long long long long long long long long long long long long long long end`
256,258c210
---
> [^a]: **long long long long long long long long long long long long long long long long long long end** [long long long long long long long long long long long long long long long long long long end](x) `long long long long long long long long long long long long long long long long long long end`
Test Suites: 879 passed, 879 total
Tests:       5320 passed, 5320 total
Snapshots:   4286 passed, 4286 total
(node:781) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
diff --git a/src/doc/doc-utils.js b/src/doc/doc-utils.js
index dce0b4f7..8921e6bc 100644
--- a/src/doc/doc-utils.js
+++ b/src/doc/doc-utils.js
@@ -122,6 +122,17 @@ function willBreak(doc) {
   return findInDoc(doc, willBreakFn, false);
 }

+function canBreakFn(doc) {
+  if (doc.type === "line") {
+    return true;
+  }
+}
+
+// Whether the doc contains any line, i.e. it may be printed on multiple lines.
+function canBreak(doc) {
+  return findInDoc(doc, canBreakFn, false);
+}
+
 function breakParentGroup(groupStack) {
   if (groupStack.length > 0) {
     const parentGroup = groupStack[groupStack.length - 1];
@@ -200,6 +211,7 @@ function stripTrailingHardline(doc) {
 module.exports = {
   isEmpty,
   willBreak,
+  canBreak,
   isLineNext,
   traverseDoc,
   mapDoc,
diff --git a/src/language-markdown/printer-markdown.js b/src/language-markdown/printer-markdown.js
index b6e66b2f..674d4674 100644
--- a/src/language-markdown/printer-markdown.js
+++ b/src/language-markdown/printer-markdown.js
@@ -17,7 +17,7 @@ const {
     indent,
     group
   },
-  utils: { mapDoc },
+  utils: { canBreak, mapDoc },
   printer: { printDocToString }
 } = require("../doc");
 const { getOrderedListItemInfo } = require("./utils");
@@ -345,22 +345,28 @@ function genericPrint(path, options, print) {
       return concat(["[^", node.identifier, "]"]);
     case "footnoteDefinition": {
       const nextNode = path.getParentNode().children[path.getName() + 1];
+      const printedChildren = printChildren(path, options, print, {
+        processor: (childPath, index) => {
+          const printedChild = childPath.call(print);
+          // content that always stays on a single line should be kept next to
+          // the label no matter how long it is
+          return index === 0 && canBreak(printedChild)
+            ? group(concat([softline, softline, printedChild]))
+            : printedChild;
+        }
+      });
       return concat([
         "[^",
         node.identifier,
         "]: ",
         group(
           concat([
-            align(
-              " ".repeat(options.tabWidth),
-              printChildren(path, options, print, {
-                processor: (childPath, index) =>
-                  index === 0
-                    ? group(concat([softline, softline, childPath.call(print)]))
-                    : childPath.call(print)
-              })
-            ),
-            nextNode && nextNode.type === "footnoteDefinition" ? softline : ""
+            align(" ".repeat(options.tabWidth), printedChildren),
+            nextNode &&
+            nextNode.type === "footnoteDefinition" &&
+            canBreak(printedChildren)
+              ? softline
+              : ""
           ])
         )
       ]);
src/doc/doc-utils.js:109:function willBreakFn(doc) {
src/doc/doc-utils.js:121:function willBreak(doc) {
src/doc/doc-utils.js:122:  return findInDoc(doc, willBreakFn, false);
src/doc/doc-utils.js:213:  willBreak,

~~~

**Assistant**

~~~
Long single-line footnotes now stay on the same line as their `[^1]:` label, and the issue's example comes out exactly as the reporter expected. The full test suite passes (879 suites), including the existing footnote snapshots unchanged.

**Cause:** the footnote printer moved the text to a new line whenever it was wider than the print width, even if that text could never be wrapped.

**Fix:** in `src/language-markdown/printer-markdown.js`, the text only moves below the label when it can take up more than one line. The same check stops a blank line from being added between neighbouring footnotes. It uses a small new helper, `canBreak`, in `src/doc/doc-utils.js`.

**What changes:**
- **`proseWrap: "preserve"` (the default) and `"never"`:** long one-line text, quotes, list items, headings and URLs all stay beside the label. This also applies when more paragraphs or code follow in the same footnote.
- **`proseWrap: "always"`:** only text that can't be wrapped, such as a bare long URL, now stays beside the label.

**What stays the same:** content that really spans several lines still starts below the label. That includes long prose under `"always"`, which the existing snapshots require. So kramdown users who set `"always"` will still see the original problem for long footnotes.

I added tests in `tests/markdown_footnoteDefinition_long/`, covering the issue's example, neighbouring footnotes and multi-paragraph footnotes under both `"preserve"` and `"never"`.
~~~

Session completed.
