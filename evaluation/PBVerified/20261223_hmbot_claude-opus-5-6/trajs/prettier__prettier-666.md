# prettier__prettier-666

Local evaluation result: unresolved.

Submitted patch SHA-256: `09ed30c835c10832c04cfe7b811467c3e0881f0a6c254e6d76bcabf3fcda6cad`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json; ls; ls tests | grep -i -E "comment|condit|tern"; ls tests/comments tests/conditional tests/ternaries 2>/dev/null; cat src/comments.js
~~~

**Result 1**

~~~
exit code 0, 0.6s
6632b95 Preserve blank lines inside of objects (#606)
0287cad Run prettier 0.16.0 on the codebase (#631)
4a00bc3 Put short elements at right of single binary expression on same line (#605)
cda7650 Do not indent binary expressions inside of if (#604)
97fd8a8 Log filename with [update] or [ignore] flags during `--write` process. (#584)
 M package.json
 M yarn.lock
{
  "name": "prettier",
  "version": "0.16.0",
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
    "chalk": "1.1.3",
    "esutils": "2.0.2",
    "flow-parser": "0.38.0",
    "get-stdin": "5.0.1",
    "glob": "7.1.1",
    "jest-validate": "18.2.0",
    "minimist": "1.2.0"
  },
  "devDependencies": {
    "diff": "3.2.0",
    "jest": "18.0.0",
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
CHANGELOG.md
LICENSE
README.md
Rationale.md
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
comments
flow_comments
ternaries
tests/comments:
__snapshots__
blank.js
dangling.js
first-line.js
if.js
issues.js
jsfmt.spec.js
jsx.js
preserve-new-line-last.js
try.js

tests/ternaries:
__snapshots__
jsfmt.spec.js
test.js
var assert = require("assert");
var types = require("ast-types");
var n = types.namedTypes;
var isArray = types.builtInTypes.array;
var isObject = types.builtInTypes.object;
var docBuilders = require("./doc-builders");
var fromString = docBuilders.fromString;
var concat = docBuilders.concat;
var hardline = docBuilders.hardline;
var breakParent = docBuilders.breakParent;
var indent = docBuilders.indent;
var lineSuffix = docBuilders.lineSuffix;
var util = require("./util");
var comparePos = util.comparePos;
var childNodesCacheKey = Symbol("child-nodes");
var locStart = util.locStart;
var locEnd = util.locEnd;

// TODO Move a non-caching implementation of this function into ast-types,
// and implement a caching wrapper function here.
function getSortedChildNodes(node, text, resultArray) {
  if (!node) {
    return;
  }

  // The loc checks below are sensitive to some of the problems that
  // are fixed by this utility function.
  util.fixFaultyLocations(node, text);

  if (resultArray) {
    if (n.Node.check(node) && node.type !== "EmptyStatement") {
      // This reverse insertion sort almost always takes constant
      // time because we almost always (maybe always?) append the
      // nodes in order anyway.
      for (var i = resultArray.length - 1; i >= 0; --i) {
        if (locEnd(resultArray[i]) - locStart(node) <= 0) {
          break;
        }
      }
      resultArray.splice(i + 1, 0, node);
      return;
    }
  } else if (node[childNodesCacheKey]) {
    return node[childNodesCacheKey];
  }

  var names;
  if (isArray.check(node)) {
    names = Object.keys(node);
  } else if (isObject.check(node)) {
    names = types.getFieldNames(node);
  } else {
    return;
  }

  if (!resultArray) {
    Object.defineProperty(node, childNodesCacheKey, {
      value: resultArray = [],
      enumerable: false
    });
  }

  for (var i = 0, nameCount = names.length; i < nameCount; ++i) {
    getSortedChildNodes(node[names[i]], text, resultArray);
  }

  return resultArray;
}

// As efficiently as possible, decorate the comment object with
// .precedingNode, .enclosingNode, and/or .followingNode properties, at
// least one of which is guaranteed to be defined.
function decorateComment(node, comment, text) {
  var childNodes = getSortedChildNodes(node, text);
  var precedingNode, followingNode;
  // Time to dust off the old binary search robes and wizard hat.
  var left = 0, right = childNodes.length;
  while (left < right) {
    var middle = left + right >> 1;
    var child = childNodes[middle];

    if (
      locStart(child) - locStart(comment) <= 0 &&
        locEnd(comment) - locEnd(child) <= 0
    ) {
      // The comment is completely contained by this child node.
      comment.enclosingNode = child;

      decorateComment(child, comment, text);
      return; // Abandon the binary search at this level.
    }

    if (locEnd(child) - locStart(comment) <= 0) {
      // This child node falls completely before the comment.
      // Because we will never consider this node or any nodes
      // before it again, this node must be the closest preceding
      // node we have encountered so far.
      precedingNode = child;
      left = middle + 1;
      continue;
    }

    if (locEnd(comment) - locStart(child) <= 0) {
      // This child node falls completely after the comment.
      // Because we will never consider this node or any nodes after
      // it again, this node must be the closest following node we
      // have encountered so far.
      followingNode = child;
      right = middle;
      continue;
    }

    throw new Error("Comment location overlaps with node location");
  }

  if (precedingNode) {
    comment.precedingNode = precedingNode;
  }

  if (fol
...[1352 characters omitted]...
line(text, locEnd(comment))) {
      // There is content before this comment on the same line, but
      // none after it, so prefer a trailing comment of the previous node.
      if (precedingNode) {
        addTrailingComment(precedingNode, comment);
      } else if (followingNode) {
        addLeadingComment(followingNode, comment);
      } else if (enclosingNode) {
        addDanglingComment(enclosingNode, comment);
      } else {
        // There are no nodes, let's attach it to the root of the ast
        addDanglingComment(ast, comment);
      }
    } else {
      // Otherwise, text exists both before and after the comment on
      // the same line. If there is both a preceding and following
      // node, use a tie-breaking algorithm to determine if it should
      // be attached to the next or previous node. In the last case,
      // simply attach the right node;
      if (precedingNode && followingNode) {
        const tieCount = tiesToBreak.length;
        if (tieCount > 0) {
          var lastTie = tiesToBreak[tieCount - 1];
          if (lastTie.followingNode !== comment.followingNode) {
            breakTies(tiesToBreak, text);
          }
        }
        tiesToBreak.push(comment);
      } else if (precedingNode) {
        addTrailingComment(precedingNode, comment);
      } else if (followingNode) {
        addLeadingComment(followingNode, comment);
      } else if (enclosingNode) {
        addDanglingComment(enclosingNode, comment);
      } else {
        // There are no nodes, let's attach it to the root of the ast
        addDanglingComment(ast, comment);
      }
    }
  });

  breakTies(tiesToBreak, text);

  comments.forEach(function(comment) {
    // These node references were useful for breaking ties, but we
    // don't need them anymore, and they create cycles in the AST that
    // may lead to infinite recursion if we don't delete them here.
    delete comment.precedingNode;
    delete comment.enclosingNode;
    delete comment.followingNode;
  });
}

function breakTies(tiesToBreak, text) {
  var tieCount = tiesToBreak.length;
  if (tieCount === 0) {
    return;
  }

  var precedingNode = tiesToBreak[0].precedingNode;
  var followingNode = tiesToBreak[0].followingNode;
  var gapEndPos = locStart(followingNode);

  // Iterate backwards through tiesToBreak, examining the gaps
  // between the tied comments. In order to qualify as leading, a
  // comment must be separated from followingNode by an unbroken series of
  // whitespace-only gaps (or other comments).
  for (
    var indexOfFirstLeadingComment = tieCount;
    indexOfFirstLeadingComment > 0;
    --indexOfFirstLeadingComment
  ) {
    var comment = tiesToBreak[indexOfFirstLeadingComment - 1];
    assert.strictEqual(comment.precedingNode, precedingNode);
    assert.strictEqual(comment.followingNode, followingNode);

    var gap = text.slice(locEnd(comment), gapEndPos);
    if (/\S/.test(gap)) {
      // The gap string contained something other than whitespace.
      break;
    }

    gapEndPos = locStart(comment);
  }

  tiesToBreak.forEach(function(comment, i) {
    if (i < indexOfFirstLeadingComment) {
      addTrailingComment(precedingNode, comment);
    } else {
      addLeadingComment(followingNode, comment);
    }
  });

  tiesToBreak.length = 0;
}

function addCommentHelper(node, comment) {
  var comments = node.comments || (node.comments = []);
  comments.push(comment);
}

function addLeadingComment(node, comment) {
  comment.leading = true;
  comment.trailing = false;
  addCommentHelper(node, comment);
}

function addDanglingComment(node, comment) {
  comment.leading = false;
  comment.trailing = false;
  addCommentHelper(node, comment);
}

function addTrailingComment(node, comment) {
  comment.leading = false;
  comment.trailing = true;
  addCommentHelper(node, comment);
}

function addBlockStatementFirstComment(node, comment) {
  if (node.body.length === 0) {
    addDanglingComment(node, comment);
  } else {
    addLeadingComment(node.body[0], comment);
  }
}

function addBlockOrNotComment(node, comment) {
  if (node.type === "BlockStatement") {
    addBlockStatementFirstComment(node, comment);
  } else {
    addLeadingComment(node, comment);
  }
}

// There are often comments before the else clause of if statements like
//
//   if (1) { ... }
//   // comment
//   else { ... }
//
// They are being attached as leading comments of the BlockExpression which
// is not well printed. What we want is to instead move the comment inside
// of the block and make it leadingComment of the first element of the block
// or dangling comment of the block if there is nothing inside
//
//   if (1) { ... }
//   else {
//     // comment
//     ...
//   }
function handleIfStatementComments(enclosingNode, followingNode, comment) {
  if (
    !enclosingNode || enclosingNode.type !== "IfStatement" || !followingNode
  ) {
    return false;
  }

  if (followingNode.type === "BlockStatement") {
    addBlockStatementFirstComment(followingNode, comment);
    return true;
  }

  if (followingNode.type === "IfStatement") {
    addBlockOrNotComment(followingNode.consequent, comment);
    return true;
  }

  return false;
}

// Same as IfStatement but for TryStatement
function handleTryStatementComments(enclosingNode, followingNode, comment) {
  if (
    !enclosingNode || enclosingNode.type !== "TryStatement" || !followingNode
  ) {
    return false;
  }

  if (followingNode.type === "BlockStatement") {
    addBlockStatementFirstComment(followingNode, comment);
    return true;
  }

  if (followingNode.type === "TryStatement") {
    addBlockOrNotComment(followingNode.finalizer, comment);
    return true;
  }

  if (followingNode.type === "CatchClause") {
    addBlockOrNotComment(followingNode.body, comment);
    return true;
  }

  return false;
}

function handleMemberExpressionComment(enclosingNode, followingNode, comment) {
  if (
    enclosingNode &&
      enclosingNode.type === "MemberExpression" &&
      followingNode &&
      followingNode.type === "Identifier"
  ) {
    addLeadingComment(enclosingNode, comment);
    return true;
  }

  return false;
}

function printComment(commentPath) {
  const comment = commentPath.getValue();

  switch (comment.type) {
    case "CommentBlock":
    case "Block":
      return "/*" + comment.value + "*/";
    case "CommentLine":
    case "Line":
      return "//" + comment.value;
    default:
      throw new Error("Not a comment: " + JSON.stringify(comment));
  }
}

function printLeadingComment(commentPath, print, options) {
  const comment = commentPath.getValue();
  const contents = printComment(commentPath);
  const text = options.originalText;
  const isBlock = comment.type === "Block" || comment.type === "CommentBlock";

  // Leading block comments should see if they need to stay on the
  // same line or not.
  if (isBlock) {
    return concat([
      contents,
      util.hasNewline(options.originalText, locEnd(comment)) ? hardline : " "
    ]);
  }

  return concat([contents, hardline]);
}

function printTrailingComment(commentPath, print, options, parentNode) {
  const comment = commentPath.getValue();
  const contents = printComment(commentPath);
  const isBlock = comment.type === "Block" || comment.type === "CommentBlock";

  if (
    util.hasNewline(options.originalText, locStart(comment), {
      backwards: true
    })
  ) {
    // This allows comments at the end of nested structures:
    // {
    //   x: 1,
    //   y: 2
    //   // A comment
    // }
    // Those kinds of comments are almost always leading comments, but
    // here it doesn't go "outside" the block and turns it into a
    // trailing comment for `2`. We can simulate the above by checking
    // if this a comment on its own line; normal trailing comments are
    // always at the end of another expression.

    const isLineBeforeEmpty = util.isPreviousLineEmpty(
      options.originalText,
      comment
    );

    return concat([hardline, isLineBeforeEmpty ? hardline : "", contents]);
  } else if (isBlock) {
    // Trailing block comments never need a newline
    return concat([" ", contents]);
  }

  return concat([lineSuffix(" " + contents), !isBlock ? breakParent : ""]);
}

function printDanglingComments(path, options, noIndent) {
  const text = options.originalText;
  const parts = [];
  const node = path.getValue();

  if (!node || !node.comments) {
    return "";
  }

  path.each(
    commentPath => {
      const comment = commentPath.getValue();
      if (!comment.leading && !comment.trailing) {
        if (util.hasNewline(text, locStart(comment), { backwards: true })) {
          parts.push(hardline);
        }
        parts.push(printComment(commentPath));
      }
    },
    "comments"
  );

  if (!noIndent) {
    return indent(options.tabWidth, concat(parts));
  }
  return concat(parts);
}

function printComments(path, print, options) {
  var value = path.getValue();
  var parent = path.getParentNode();
  var printed = print(path);
  var comments = n.Node.check(value) && types.getFieldValue(value, "comments");

  if (!comments || comments.length === 0) {
    return printed;
  }

  var leadingParts = [];
  var trailingParts = [printed];

  path.each(
    function(commentPath) {
      var comment = commentPath.getValue();
      var leading = types.getFieldValue(comment, "leading");
      var trailing = types.getFieldValue(comment, "trailing");

      if (leading) {
        leadingParts.push(printLeadingComment(commentPath, print, options));

        const text = options.originalText;
        if (
          util.hasNewline(text, util.skipNewline(text, util.locEnd(comment)))
        ) {
          leadingParts.push(hardline);
        }
      } else if (trailing) {
        trailingParts.push(
          printTrailingComment(commentPath, print, options, parent)
        );
      }
    },
    "comments"
  );

  return concat(leadingParts.concat(trailingParts));
}

module.exports = { attach, printComments, printDanglingComments };

~~~

#### 2. bash

~~~
cat tests_config/run_spec.js; grep -n "ConditionalExpression" -r src | head -40; cat tests/conditional/* tests/conditional/__snapshots__/* 2>/dev/null; git log --oneline -15 -- src/comments.js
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
src/printer.js:812:    case "ConditionalExpression":
src/printer.js:1156:          (n.expression.type === "ConditionalExpression" ||
src/printer.js:2514:    ConditionalExpression: true,
src/fast-path.js:221:        node.type === "ConditionalExpression" ||
src/fast-path.js:372:        case "ConditionalExpression":
src/fast-path.js:411:    case "ConditionalExpression":
src/fast-path.js:427:        case "ConditionalExpression":
src/fast-path.js:444:        case "ConditionalExpression":
src/fast-path.js:481:        case "ConditionalExpression":
src/fast-path.js:603:    if (n.ConditionalExpression.check(parent) && childName === "test") {
0287cad Run prettier 0.16.0 on the codebase (#631)
a051545 Preserve empty line before last comment (#594)
b42e865 Print dangling on ast on all the paths
153bf4c Remove first line special case (#597)
df831d7 Fix files with only comments on the flow parser (#598)
c07329b Do not attach comments to EmptyStatement (#599)
fb9629c Better support try/catch comments (#607)
3b66af3 Remove the concept of globalPrecedingNode (#561)
b7103dd Run prettier on 0.15.0 (#558)
5042168 Make comments inside of MemberExpression look good (#556)
e56fd38 Make comments between if & else to look good (#544)
c34013b Run prettier on 0.13.0 (#497)
32059f6 Proper support for dangling comments (#492)
956779e Preserve empty line after comment (#493)
eaddd4b Refactor comment algorithm and improve newline/spaces detection (fixes #483, #275, #135, #78, #36) (#482)

~~~

#### 3. bash

~~~
sed -n 120,190p src/comments.js; sed -n 805,840p src/printer.js; cat src/util.js; ls tests/comments/__snapshots__ tests/ternaries/__snapshots__; cat tests/ternaries/test.js tests/ternaries/jsfmt.spec.js tests/comments/jsfmt.spec.js tests/comments/if.js tests/comments/try.js; git show --stat fb9629c e56fd38 5042168 | cat
~~~

**Result 3**

~~~
exit code 0, 0.4s
  if (followingNode) {
    comment.followingNode = followingNode;
  }
}

function attach(comments, ast, text) {
  if (!isArray.check(comments)) {
    return;
  }

  var tiesToBreak = [];

  comments.forEach(function(comment) {
    decorateComment(ast, comment, text);

    const precedingNode = comment.precedingNode;
    const enclosingNode = comment.enclosingNode;
    const followingNode = comment.followingNode;

    if (util.hasNewline(text, locStart(comment), { backwards: true })) {
      // If a comment exists on its own line, prefer a leading comment.
      // We also need to check if it's the first line of the file.
      if (
        handleMemberExpressionComment(enclosingNode, followingNode, comment) ||
          handleIfStatementComments(enclosingNode, followingNode, comment) ||
          handleTryStatementComments(enclosingNode, followingNode, comment)
      ) {
        // We're good
      } else if (followingNode) {
        // Always a leading comment.
        addLeadingComment(followingNode, comment);
      } else if (precedingNode) {
        addTrailingComment(precedingNode, comment);
      } else if (enclosingNode) {
        addDanglingComment(enclosingNode, comment);
      } else {
        // There are no nodes, let's attach it to the root of the ast
        addDanglingComment(ast, comment);
      }
    } else if (util.hasNewline(text, locEnd(comment))) {
      // There is content before this comment on the same line, but
      // none after it, so prefer a trailing comment of the previous node.
      if (precedingNode) {
        addTrailingComment(precedingNode, comment);
      } else if (followingNode) {
        addLeadingComment(followingNode, comment);
      } else if (enclosingNode) {
        addDanglingComment(enclosingNode, comment);
      } else {
        // There are no nodes, let's attach it to the root of the ast
        addDanglingComment(ast, comment);
      }
    } else {
      // Otherwise, text exists both before and after the comment on
      // the same line. If there is both a preceding and following
      // node, use a tie-breaking algorithm to determine if it should
      // be attached to the next or previous node. In the last case,
      // simply attach the right node;
      if (precedingNode && followingNode) {
        const tieCount = tiesToBreak.length;
        if (tieCount > 0) {
          var lastTie = tiesToBreak[tieCount - 1];
          if (lastTie.followingNode !== comment.followingNode) {
            breakTies(tiesToBreak, text);
          }
        }
        tiesToBreak.push(comment);
      } else if (precedingNode) {
        addTrailingComment(precedingNode, comment);
      } else if (followingNode) {
        addLeadingComment(followingNode, comment);
      return concat(parts);
    case "UpdateExpression":
      parts.push(path.call(print, "argument"), n.operator);

      if (n.prefix) parts.reverse();

      return concat(parts);
    case "ConditionalExpression":
      return group(
        concat([
          path.call(print, "test"),
          indent(
            options.tabWidth,
            concat([
              line,
              "? ",
              indent(2, path.call(print, "consequent")),
              line,
              ": ",
              indent(2, path.call(print, "alternate"))
            ])
          )
        ])
      );
    case "NewExpression":
      parts.push("new ", path.call(print, "callee"));

      var args = n.arguments;

      if (args) {
        parts.push(printArgumentsList(path, options, print));
      }

      return concat(parts);
    case "VariableDeclaration":
      var printed = path.map(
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
  if (node)
    switch (node.type) {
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

function skip(chars) {
  return (text, index, opts) => {
    const backwards = opts && opts.backwards;

    // Allow `skip` functions to be threaded together without having
    // to check for failures (did someone say monads?).
    if (index === false) {
      return false;
    }

    const length = text.length;
    let cursor = index;
    while (cursor >= 0 && cursor < length) {
      const c = text.charAt(cursor);
      if (chars instanceof RegExp) {
        if (!chars.test(c)) {
          return cursor;
        }
      } else if (chars.indexOf(c) === -1) {
        return cursor;
      }

      backwards ? cursor-- : cursor++;
    }

    if (cursor === -1 || cursor === length) {
      // If we reached the beginning or end of the file, return the
      // out-of-bounds cursor. It's up to the caller to handle this
      // correctly. We don't want to indicate `false` though if it
      // actually skipped valid characters.
      return cursor;
    }
    return false;
  };
}

const skipWhitespace = skip(/\s/);
const skipSpaces = skip(" \t");
const skipToLineEnd = skip(",; \t");
const skipEverythingButNewLine = skip(/[^\r\n]/);

function skipInlineComment(text, index) {
  if (index === false) {
    return false;
  }

  if (text.charAt(index) === "/" && text.charAt(index + 1) === "*") {
    for (var i = index + 2; i < text.length; ++i) {
      if (text.charAt(i) === "*" && text.charAt(i + 1) === "/") {
        return i + 2;
      }
    }
  }
  return index;
}

function skipTrailingComment(text, index) {
  if (index === false) {
    return false;
  }

  if (text.charAt(index) === "/" && text.charAt(index + 1) === "/") {
    return skipEverythingButNewLine(text, index);
  }
  return index;
}

// This one doesn't use the above helper function because it wants to
// test \r\n in order and `skip` doesn't support ordering and we only
// want to skip one newline. It's simple to implement.
function skipNewline(text, index, opts) {
  const backwards = opts && opts.backwards;
  if (index === false) {
    return false;
  } else if (backwards) {
    if (text.charAt(index) === "\n") {
      return index - 1;
    }
    if (text.charAt(index - 1) === "\r" && text.charAt(index) === "\n") {
      return index - 2;
    }
  } else {
    if (text.charAt(index) === "\n") {
      return index + 1;
    }
    if (text.charAt(index) === "\r" && text.charAt(index + 1) === "\n") {
      return index + 2;
    }
  }

  return index;
}

function hasNewline(text, index, opts) {
  opts = opts || {};
  const idx = skipSpaces(text, opts.backwards ? index - 1 : index, opts);
  const idx2 = skipNewline(text, idx, opts);
  return idx !== idx2;
}

function hasNewlineInRange(text, start, end) {
  for (var i = start; i < end; ++i) {
    if (text.charAt(i) === "\n") {
      return true;
    }
  }
  return false;
}

// Note: this function doesn't ignore leading comments unlike isNextLineEmpty
function isPreviousLineEmpty(text, node) {
  let idx = locStart(node) - 1;
  idx = skipSpaces(text, idx, {backwards: true});
  idx = skipNewline(text, idx, {backwards: true});
  return hasNewline(text, idx, {backwards: true});
}

function isNextLineEmpty(text, node) {
  let oldIdx = null;
  let idx = locEnd(node);
  idx = skipToLineEnd(text, idx);
  while (idx !== oldIdx) {
    // We need to skip all the potential trailing inline comments
    oldIdx = idx;
    idx = skipInlineComment(text, idx);
    idx = skipSpaces(text, idx);
  }
  idx = skipTrailingComment(text, idx);
  idx = skipNewline(text, idx);
  return hasNewline(text, idx);
}

function hasSpaces(text, index, opts) {
  opts = opts || {};
  const idx = skipSpaces(text, opts.backwards ? index - 1 : index, opts);
  return idx !== index;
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
  ["||"],
  ["&&"],
  ["|"],
  ["^"],
  ["&"],
  ["==", "===", "!=", "!=="],
  ["<", ">", "<=", ">=", "in", "instanceof"],
  [">>", "<<", ">>>"],
  ["+", "-"],
  ["*", "/", "%", "**"]
].forEach(function(tier, i) {
  tier.forEach(function(op) {
    PRECEDENCE[op] = i;
  });
});

function getPrecedence(op) {
  return PRECEDENCE[op];
}

module.exports = {
  comparePos,
  getPrecedence,
  fixFaultyLocations,
  isExportDeclaration,
  getParentExportDeclaration,
  getLast,
  skipWhitespace,
  skipSpaces,
  skipNewline,
  isNextLineEmpty,
  isPreviousLineEmpty,
  hasNewline,
  hasNewlineInRange,
  hasSpaces,
  locStart,
  locEnd,
  setLocStart,
  setLocEnd,
  htmlEscapeInsideDoubleQuote,
  htmlEscapeInsideAngleBracket
};
tests/comments/__snapshots__:
jsfmt.spec.js.snap

tests/ternaries/__snapshots__:
jsfmt.spec.js.snap
const obj0 = conditionIsTruthy ? shortThing : otherShortThing

const obj1 = conditionIsTruthy ? { some: 'long', object: 'with', lots: 'of', stuff } : shortThing

const obj2 = conditionIsTruthy ? shortThing : { some: 'long', object: 'with', lots: 'of', stuff }

const obj3 = conditionIsTruthy ? { some: 'eeeeeeeeeeeeven looooooooooooooooooooooooooooooonger', object: 'with', lots: 'of', stuff } : shortThing

const obj4 = conditionIsTruthy ? shortThing : { some: 'eeeeeeeeeeeeven looooooooooooooooooooooooooooooonger', object: 'with', lots: 'of', stuff }

const obj5 = conditionIsTruthy ? { some: 'long', object: 'with', lots: 'of', stuff } : { some: 'eeeeeeeeeeeeven looooooooooooooooooooooooooooooonger', object: 'with', lots: 'of', stuff }
run_spec(__dirname);
run_spec(__dirname, { tabWidth: 4 });
run_spec(__dirname);
run_spec(__dirname, {parser: 'babylon'});
if (1)
// comment
{
  false
}
// comment
else if (2)
  true
// multi
// ple
// lines
else if (3)
  // existing comment
  true
// okay?
else if (4) {
  // empty with existing comment
}
// comment
else {
}
// comment 1
try {
  // comment 2
}
// comment 3
catch(e) {
  // comment 4
}
// comment 5
finally // comment 6
{
  // comment 7
}
commit fb9629ca7f8b38d794fb1c0a4641a10f94de3bb0
Author: [author removed]
Date:   Sat Feb 4 18:25:29 2017 -0800

    Better support try/catch comments (#607)

    Uses the same technique as for if/then/else. Added a helper function to make it easier.

    Fixes #601

 src/comments.js                                 | 43 ++++++++++++++++---
 tests/comments/__snapshots__/jsfmt.spec.js.snap | 56 +++++++++++++++++++++++++
 tests/comments/try.js                           | 13 ++++++
 3 files changed, 106 insertions(+), 6 deletions(-)

commit e56fd38604013fed3deb33fe997ed5362d02dbc3
Author: [author removed]
Date:   Wed Feb 1 16:23:49 2017 -0800

    Make comments between if & else to look good (#544)

    While trying to figure out how to handle both MemberExpression comments and IfStatement comments, I ended up doing this one as well... Sorry @yamafaktory :(

    The logic is a bit annoying but works.

    Fixes #487

 src/comments.js                                 | 50 ++++++++++++-
 tests/comments/__snapshots__/jsfmt.spec.js.snap | 98 +++++++++++++++++++++++--
 tests/comments/if.js                            | 21 ++++++
 3 files changed, 162 insertions(+), 7 deletions(-)

commit 5042168df675f568adf71ec2a43824e6bb7661fa
Author: [author removed]
Date:   Wed Feb 1 16:26:55 2017 -0800

    Make comments inside of MemberExpression look good (#556)

    This is using the same technique as #544 and will conflict with it when we try to merge both :)

    Fixes #200

 src/comments.js                                 | 16 ++++++++++++++--
 tests/comments/__snapshots__/jsfmt.spec.js.snap | 24 ++++++++++++------------
 2 files changed, 26 insertions(+), 14 deletions(-)

~~~

#### 4. bash

~~~
npx jest 2>&1 | tail -30; cat src/parser.js; grep -rn -B3 -A3 -E "^\s*[?:] *(//|/\*)|[?:] *(//|/\*).*$" tests --include=*.js -l | head -50; grep -n "indent = \|function indent" -A12 src/doc-builders.js; sed -n 590,625p src/fast-path.js
~~~

#### 5. bash

~~~
mkdir -p /tmp/t; cat > /tmp/t/run.js <<'E'
const p=require("/testbed");
const F="function (v, colors) {\n return util.inspect(v, void 0, void 0, colors);\n}";
const cases=[
"var inspect = (4 === util.inspect.length ?\n  // node <= 0.8.x\n  "+F+" :\n  // node > 0.8.x\n  "+F+"\n);",
"var inspect = 4 === util.inspect.length\n  ? // node <= 0.8.x\n    ("+F+")\n  : // node > 0.8.x\n    ("+F+");",
"const x = test\n  // one\n  ? a\n  // two\n  : b;",
"const x = test // one\n  ? a // two\n  : b; // three",
"const x = test\n  ? a\n  : b\n  // end\n  ;",
"const x = test ? /* a */ a : /* b */ b;",
"const x = test /* a */ ? a /* b */ : b;",
"const x = test ?\n  /* a */\n  a :\n  /* b */\n  b;",
"const x = test\n  /* a */\n  ? a\n  /* b */\n  : b;",
"const x = test\n  ? /* a */\n    a\n  : /* b */\n    b;",
"const x = test\n ? // one\n // two\n a\n : // three\n // four\n b;",
"const x = test\n ? // one\n\n a\n : // three\n\n b;",
"const x = t1\n ? // one\n a\n : // two\n t2\n ? // three\n b\n : // four\n c;",
"const x = t1\n ? // one\n {a: 1}\n : // two\n [1,2];",
"const x = // zero\n test ? a : b;",
"const x = test ? // it's ? : here\n a : // why?\n b;",
"foo(test ? // one\n a : // two\n b);",
"const x = a.b ? /* one */ // two\n a : b;",
"const x = (test // one\n) ? (a // two\n) : b;",
];
for(const parser of (process.argv[2]||"babylon,flow").split(",")){ console.log("=====",parser);
cases.forEach((c,i)=>{const o=p.format(c,{parser}); let q; try{q=p.format(o,{parser})}catch(e){q="ERR "+e.message} let r=q; try{r=p.format(q,{parser})}catch(e){}
console.log("#"+i+(q===o?" stable":" UNSTABLE")+"\n"+o+(q===o?"":"--2nd\n"+q+(r===q?"":"--3rd\n"+r)))});}
E
node /tmp/t/run.js babylon; node /tmp/t/run.js flow | md5sum;  node /tmp/t/run.js babylon|md5sum
~~~

**Result 4**

~~~
exit code 0, 24.5s
 PASS  tests/flow/shape/jsfmt.spec.js
 PASS  tests/flow/strict/jsfmt.spec.js
 PASS  tests/flow/taint/jsfmt.spec.js
 PASS  tests/flow/issues-11/jsfmt.spec.js
 PASS  tests/flow/config_all_false/jsfmt.spec.js
 PASS  tests/flow/class_subtyping/jsfmt.spec.js
 PASS  tests/flow/annot/any/jsfmt.spec.js
 PASS  tests/flow/refi/jsfmt.spec.js
 PASS  tests/flow/auxiliary/lib/jsfmt.spec.js
 PASS  tests/flow/import_type/jsfmt.spec.js
 PASS  tests/flow/annot/jsfmt.spec.js
 PASS  tests/flow/auxiliary/jsfmt.spec.js
 PASS  tests/flow/lib_interfaces/declarations/jsfmt.spec.js
 PASS  tests/line/jsfmt.spec.js
 PASS  tests/flow/symlink/jsfmt.spec.js
 PASS  tests/flow/disjoint-union-perf/jsfmt.spec.js
 PASS  tests/flow/switch/jsfmt.spec.js
 PASS  tests/while/jsfmt.spec.js
 PASS  tests/break-calls/jsfmt.spec.js
 PASS  tests/flow_method/jsfmt.spec.js
 PASS  tests/switch/jsfmt.spec.js
 PASS  tests/jsx-stateless-arrow-fn/jsfmt.spec.js
 PASS  tests/jsx/jsfmt.spec.js
 PASS  tests/flow/union-intersection/jsfmt.spec.js

Test Suites: 429 passed, 429 total
Tests:       1205 passed, 1205 total
Snapshots:   1205 passed, 1205 total
Time:        20.446s
Ran all test suites.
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
tests/flow/import_type/import_type.js
tests/flow/disjoint-union-perf/emit.js
tests/flow/refi/switch.js
tests/flow/declare_export/ES6_Default_NamedClass1.js
tests/flow/type_param_variance2/libs/Promise.js
tests/flow/arraylib/array_lib.js
tests/flow/fetch/fetch.js
tests/flow/fetch/request.js
tests/flow/es6modules/ES6_Default_NamedClass1.js
tests/flow/promises/covariance.js
tests/flow/dom/URL.js
tests/flow/closure/cond_havoc.js
tests/flow/node_tests/url/url.js
tests/last_argument_expansion/arrow.js
28:function indent(n, contents) {
29-  assertDoc(contents);
30-
31-  return { type: "indent", contents, n };
32-}
33-
34-function group(contents, opts) {
35-  opts = opts || {};
36-
37-  assertDoc(contents);
38-
39-  return {
40-    type: "group",
      continue;
    }

    if (n.CallExpression.check(parent) && childName === "callee") {
      assert.strictEqual(parent.callee, child);
      continue;
    }

    if (n.MemberExpression.check(parent) && childName === "object") {
      assert.strictEqual(parent.object, child);
      continue;
    }

    if (n.ConditionalExpression.check(parent) && childName === "test") {
      assert.strictEqual(parent.test, child);
      continue;
    }

    if (isBinary(parent) && childName === "left") {
      assert.strictEqual(parent.left, child);
      continue;
    }

    if (
      n.UnaryExpression.check(parent) &&
        !parent.prefix &&
        childName === "argument"
    ) {
      assert.strictEqual(parent.argument, child);
      continue;
    }

    return false;
  }

  return true;

~~~

**Result 5**

~~~
exit code 0, 3.5s
===== babylon
#0 UNSTABLE
var inspect = 4 === util.inspect.length
  ? // node <= 0.8.x
    (function(v, colors) {
      return util.inspect(v, void 0, void 0, colors);
    })
  : // node > 0.8.x
    (function(v, colors) {
      return util.inspect(v, void 0, void 0, colors);
    });
--2nd
var inspect = 4 === util.inspect.length // node <= 0.8.x
  ? (function(v, colors) {
      return util.inspect(v, void 0, void 0, colors);
    }) // node > 0.8.x
  : (function(v, colors) {
      return util.inspect(v, void 0, void 0, colors);
    });

#1 stable
var inspect = 4 === util.inspect.length // node <= 0.8.x
  ? (function(v, colors) {
      return util.inspect(v, void 0, void 0, colors);
    }) // node > 0.8.x
  : (function(v, colors) {
      return util.inspect(v, void 0, void 0, colors);
    });

#2 UNSTABLE
const x = test
  ? // one
    a
  : // two
    b;
--2nd
const x = test // one
  ? a // two
  : b;

#3 stable
const x = test // one
  ? a // two
  : b; // three

#4 UNSTABLE
const x = test ? a : b
// end;
--2nd
const x = test ? a : b;
// end;

#5 stable
const x = test ? /* a */ a : /* b */ b;

#6 stable
const x = test /* a */ ? a /* b */ : b;

#7 UNSTABLE
const x = test
  ? /* a */
    a
  : /* b */
    b;
--2nd
const x = test /* a */ ? a /* b */ : b;

#8 UNSTABLE
const x = test
  ? /* a */
    a
  : /* b */
    b;
--2nd
const x = test /* a */ ? a /* b */ : b;

#9 stable
const x = test /* a */ ? a /* b */ : b;

#10 UNSTABLE
const x = test // one
  ? // two
    a // three
  : // four
    b;
--2nd
const x = test // one // two
  ? a // three // four
  : b;

#11 stable
const x = test // one
  ? a // three
  : b;

#12 stable
const x = t1 // one
  ? a // two
  : t2 // three
      ? b // four
      : c;

#13 stable
const x = t1 // one
  ? { a: 1 } // two
  : [1, 2];

#14 stable
const x = test ? a : b; // zero

#15 stable
const x = test // it's ? : here
  ? a // why?
  : b;

#16 stable
foo(
  test // one
    ? a // two
    : b
);

#17 stable
const x = a.b /* one */ // two
  ? a
  : b;

#18 stable
const x = test // one
  ? a // two
  : b;

4cc4940bce8fdce099ca9ba65fa1ea3a  -
6930703fe4777ba3d6344bbfc951e48b  -

~~~

**Solver note**

~~~
A comment ending its line gets attached as a trailing comment of the previous node, even after `?` or `:`, which is why the second pass moves it. I'm writing tests in `tests/comments` that run both parsers first.


~~~

#### 6. bash

~~~
cd tests/comments/__snapshots__; grep -n "^exports" *.snap; grep -n 'exports\[`test try.js 1' -B4 -A32 *.snap; cat -A ../jsfmt.spec.js
~~~

**Result 6**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 0.2s
1:exports[`test blank.js 1`] = `
16:exports[`test blank.js 2`] = `
31:exports[`test dangling.js 1`] = `
54:exports[`test dangling.js 2`] = `
77:exports[`test first-line.js 1`] = `
86:exports[`test first-line.js 2`] = `
95:exports[`test if.js 1`] = `
139:exports[`test if.js 2`] = `
183:exports[`test issues.js 1`] = `
412:exports[`test issues.js 2`] = `
641:exports[`test jsx.js 1`] = `
719:exports[`test jsx.js 2`] = `
797:exports[`test preserve-new-line-last.js 1`] = `
821:exports[`test preserve-new-line-last.js 2`] = `
845:exports[`test try.js 1`] = `
873:exports[`test try.js 2`] = `
841-}
842-"
843-`;
844-
845:exports[`test try.js 1`] = `
846-"// comment 1
847-try {
848-  // comment 2
849-}
850-// comment 3
851-catch(e) {
852-  // comment 4
853-}
854-// comment 5
855-finally // comment 6
856-{
857-  // comment 7
858-}
859-~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
860-// comment 1
861-try {
862-  // comment 2
863-} catch (e) {
864-  // comment 3
865-  // comment 4
866-} finally { // comment 6
867-  // comment 5
868-  // comment 7
869-}
870-"
871-`;
872-
873-exports[`test try.js 2`] = `
874-"// comment 1
875-try {
876-  // comment 2
877-}
run_spec(__dirname);$
run_spec(__dirname, {parser: 'babylon'});$

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 7. create

~~~
{
 "path": "tests/comments/ternary.js",
 "content": "var inspect = (4 === util.inspect.length ?\n  // node <= 0.8.x\n  function (v, colors) {\n    return util.inspect(v, void 0, void 0, colors);\n  } :\n  // node > 0.8.x\n  function (v, colors) {\n    return util.inspect(v, { colors: colors });\n  }\n);\n\nvar inspect = 4 === util.inspect.length\n  ? // node <= 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, void 0, void 0, colors);\n    })\n  : // node > 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, { colors: colors });\n    });\n\nconst beforeOperator = test\n  // one\n  ? a\n  // two\n  : b;\n\nconst endOfLine = test // one\n  ? a // two\n  : b; // three\n\nconst several = test\n  ? // one\n    // two ? :\n    a\n  : /* three */ // four\n    b;\n\nconst block = test\n  ? /* one */\n    a\n  : /* two */\n    b;\n\nconst inline = test ? /* one */ a : /* two */ b;\n\nconst inlineBeforeOperator = test /* one */ ? a /* two */ : b;\n\nconst inlineParens = test ? /* one */ (function() {}) : /* two */ (b);\n\nconst commentWithOperators = test /* ? */ // why? a : b\n  ? a\n  : b;\n\nconst nested = test1\n  ? // one\n    a\n  : // two\n    test2\n      ? // three\n        b\n      : // four\n        c;\n"
}
~~~

**Result 7**

~~~
Created tests/comments/ternary.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
The snapshots are written by hand from the expected behaviour: a comment stays on its own side of the operator, and formatted output is unchanged by a second pass.
~~~

#### 8. edit

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
 "path": "tests/comments/__snapshots__/jsfmt.spec.js.snap",
 "old": "exports[`test try.js 1`] = `\n",
 "new": "exports[`test ternary.js 1`] = `\n\"var inspect = (4 === util.inspect.length ?\n  // node <= 0.8.x\n  function (v, colors) {\n    return util.inspect(v, void 0, void 0, colors);\n  } :\n  // node > 0.8.x\n  function (v, colors) {\n    return util.inspect(v, { colors: colors });\n  }\n);\n\nvar inspect = 4 === util.inspect.length\n  ? // node <= 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, void 0, void 0, colors);\n    })\n  : // node > 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, { colors: colors });\n    });\n\nconst beforeOperator = test\n  // one\n  ? a\n  // two\n  : b;\n\nconst endOfLine = test // one\n  ? a // two\n  : b; // three\n\nconst several = test\n  ? // one\n    // two ? :\n    a\n  : /* three */ // four\n    b;\n\nconst block = test\n  ? /* one */\n    a\n  : /* two */\n    b;\n\nconst inline = test ? /* one */ a : /* two */ b;\n\nconst inlineBeforeOperator = test /* one */ ? a /* two */ : b;\n\nconst inlineParens = test ? /* one */ (function() {}) : /* two */ (b);\n\nconst commentWithOperators = test /* ? */ // why? a : b\n  ? a\n  : b;\n\nconst nested = test1\n  ? // one\n    a\n  : // two\n    test2\n      ? // three\n        b\n      : // four\n        c;\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nvar inspect = 4 === util.inspect.length\n  ? // node <= 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, void 0, void 0, colors);\n    })\n  : // node > 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, { colors: colors });\n    });\n\nvar inspect = 4 === util.inspect.length\n  ? // node <= 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, void 0, void 0, colors);\n    })\n  : // node > 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, { colors: colors });\n    });\n\nconst beforeOperator = test\n  ? // one\n    a\n  : // two\n    b;\n\nconst endOfLine = test // one\n  ? a // two\n  : b; // three\n\nconst several = test\n  ? // one\n    // two ? :\n    a\n  : /* three */ // four\n    b;\n\nconst block = test\n  ? /* one */\n    a\n  : /* two */\n    b;\n\nconst inline = test ? /* one */ a : /* two */ b;\n\nconst inlineBeforeOperator = test /* one */ ? a /* two */ : b;\n\nconst inlineParens = test ? /* one */ (function() {}) : /* two */ b;\n\nconst commentWithOperators = test /* ? */ // why? a : b\n  ? a\n  : b;\n\nconst nested = test1\n  ? // one\n    a\n  : // two\n    test2\n      ? // three\n        b\n      : // four\n        c;\n\"\n`;\n\nexports[`test ternary.js 2`] = `\n\"var inspect = (4 === util.inspect.length ?\n  // node <= 0.8.x\n  function (v, colors) {\n    return util.inspect(v, void 0, void 0, colors);\n  } :\n  // node > 0.8.x\n  function (v, colors) {\n    return util.inspect(v, { colors: colors });\n  }\n);\n\nvar inspect = 4 === util.inspect.length\n  ? // node <= 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, void 0, void 0, colors);\n    })\n  : // node > 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, { colors: colors });\n    });\n\nconst beforeOperator = test\n  // one\n  ? a\n  // two\n  : b;\n\nconst endOfLine = test // one\n  ? a // two\n  : b; // three\n\nconst several = test\n  ? // one\n    // two ? :\n    a\n  : /* three */ // four\n    b;\n\nconst block = test\n  ? /* one */\n    a\n  : /* two */\n    b;\n\nconst inline = test ? /* one */ a : /* two */ b;\n\nconst inlineBeforeOperator = test /* one */ ? a /* two */ : b;\n\nconst inlineParens = test ? /* one */ (function() {}) : /* two */ (b);\n\nconst commentWithOperators = test /* ? */ // why? a : b\n  ? a\n  : b;\n\nconst nested = test1\n  ? // one\n    a\n  : // two\n    test2\n      ? // three\n        b\n      : // four\n        c;\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\nvar inspect = 4 === util.inspect.length\n  ? // node <= 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, void 0, void 0, colors);\n    })\n  : // node > 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, { colors: colors });\n    });\n\nvar inspect = 4 === util.inspect.length\n  ? // node <= 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, void 0, void 0, colors);\n    })\n  : // node > 0.8.x\n    (function(v, colors) {\n      return util.inspect(v, { colors: colors });\n    });\n\nconst beforeOperator = test\n  ? // one\n    a\n  : // two\n    b;\n\nconst endOfLine = test // one\n  ? a // two\n  : b; // three\n\nconst several = test\n  ? // one\n    // two ? :\n    a\n  : /* three */ // four\n    b;\n\nconst block = test\n  ? /* one */\n    a\n  : /* two */\n    b;\n\nconst inline = test ? /* one */ a : /* two */ b;\n\nconst inlineBeforeOperator = test /* one */ ? a /* two */ : b;\n\nconst inlineParens = test ? /* one */ (function() {}) : /* two */ b;\n\nconst commentWithOperators = test /* ? */ // why? a : b\n  ? a\n  : b;\n\nconst nested = test1\n  ? // one\n    a\n  : // two\n    test2\n      ? // three\n        b\n      : // four\n        c;\n\"\n`;\n\nexports[`test try.js 1`] = `\n"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 9. bash

~~~
CI=true npx jest --ci tests/comments/ 2>&1 | head -120; git status --short
~~~

**Result 8**

~~~
Edited tests/comments/__snapshots__/jsfmt.spec.js.snap (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
exit code 0, 11.5s
Unrecognized options: ci
 PASS  tests/flow/union/jsfmt.spec.js
 PASS  tests/flow/union-intersection/jsfmt.spec.js
 PASS  tests/flow/union_new/jsfmt.spec.js
 PASS  tests/flow/refinements/jsfmt.spec.js
 PASS  tests/flow/refi/jsfmt.spec.js
 PASS  tests/flow/es6modules/jsfmt.spec.js
 PASS  tests/flow/dom/jsfmt.spec.js
 FAIL  tests/comments/jsfmt.spec.js
  ● ternary.js

    expect(value).toMatchSnapshot()

    Received value does not match stored snapshot 1.

    - Snapshot
    + Received

    @@ -70,17 +70,15 @@
       : // node > 0.8.x
         (function(v, colors) {
           return util.inspect(v, { colors: colors });
         });

    -var inspect = 4 === util.inspect.length
    -  ? // node <= 0.8.x
    -    (function(v, colors) {
    +var inspect = 4 === util.inspect.length // node <= 0.8.x
    +  ? (function(v, colors) {
           return util.inspect(v, void 0, void 0, colors);
    -    })
    -  : // node > 0.8.x
    -    (function(v, colors) {
    +    }) // node > 0.8.x
    +  : (function(v, colors) {
           return util.inspect(v, { colors: colors });
         });

     const beforeOperator = test
       ? // one
    @@ -90,38 +88,28 @@

     const endOfLine = test // one
       ? a // two
       : b; // three

    -const several = test
    -  ? // one
    -    // two ? :
    -    a
    -  : /* three */ // four
    -    b;
    +const several = test // one
    +  ? // two ? :
    +    a /* three */ // four
    +  : b;

    -const block = test
    -  ? /* one */
    -    a
    -  : /* two */
    -    b;
    +const block = test /* one */ ? a /* two */ : b;

     const inline = test ? /* one */ a : /* two */ b;

     const inlineBeforeOperator = test /* one */ ? a /* two */ : b;

    -const inlineParens = test ? /* one */ (function() {}) : /* two */ b;
    +const inlineParens = test /* one */ ? (function() {}) /* two */ : b;

     const commentWithOperators = test /* ? */ // why? a : b
       ? a
       : b;

    -const nested = test1
    -  ? // one
    -    a
    -  : // two
    -    test2
    -      ? // three
    -        b
    -      : // four
    -        c;
    +const nested = test1 // one
    +  ? a // two
    +  : test2 // three
    +      ? b // four
    +      : c;
     "

      at Object.<anonymous> (tests_config/run_spec.js:30:59)

  ● ternary.js

    expect(value).toMatchSnapshot()

    Received value does not match stored snapshot 2.

    - Snapshot
    + Received

    @@ -70,17 +70,15 @@
       : // node > 0.8.x
         (function(v, colors) {
           return util.inspect(v, { colors: colors });
         });

    -var inspect = 4 === util.inspect.length
    -  ? // node <= 0.8.x
    -    (function(v, colors) {
    +var inspect = 4 === util.inspect.length // node <= 0.8.x
    +  ? (function(v, colors) {
           return util.inspect(v, void 0, void 0, colors);
    -    })
    -  : // node > 0.8.x
    -    (function(v, colors) {
    +    }) // node > 0.8.x
    +  : (function(v, colors) {
           return util.inspect(v, { colors: colors });
 M package.json
 M tests/comments/__snapshots__/jsfmt.spec.js.snap
 M yarn.lock
?? tests/comments/ternary.js

~~~

**Assistant**

~~~
They fail for the issue's reason, and the cases that must stay the same already pass. Now the fix, as one rule applied wherever the comment sits on its line.
~~~

#### 10. edit

~~~
{
 "path": "src/comments.js",
 "old": "    if (util.hasNewline(text, locStart(comment), { backwards: true })) {\n      // If a comment exists",
 "new": "    if (\n      handleConditionalExpressionComments(\n        enclosingNode,\n        precedingNode,\n        followingNode,\n        comment,\n        text\n      )\n    ) {\n      // We're good\n    } else if (\n      util.hasNewline(text, locStart(comment), { backwards: true })\n    ) {\n      // If a comment exists"
}
~~~

**Result 10**

~~~
Edited src/comments.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/comments.js",
 "old": "function printComment(commentPath) {",
 "new": "// Comments after the `?` or `:` of a ternary describe the branch that follows\n//\n//   test\n//     ? // comment\n//       a\n//     : /* comment */ b;\n//\n// no matter how they are placed on their line. Comments before the operator\n// are left to the general algorithm.\nfunction handleConditionalExpressionComments(\n  enclosingNode,\n  precedingNode,\n  followingNode,\n  comment,\n  text\n) {\n  if (\n    !enclosingNode ||\n      enclosingNode.type !== \"ConditionalExpression\" ||\n      !precedingNode ||\n      !followingNode\n  ) {\n    return false;\n  }\n\n  // Apart from other comments, only parentheses and the operator can be found\n  // between two children of a ternary.\n  const textBeforeComment = text\n    .slice(locEnd(precedingNode), locStart(comment))\n    .replace(/\\/\\*[\\s\\S]*?\\*\\/|\\/\\/.*/g, \"\");\n\n  if (/[?:]/.test(textBeforeComment)) {\n    addLeadingComment(followingNode, comment);\n    return true;\n  }\n\n  return false;\n}\n\nfunction printComment(commentPath) {"
}
~~~

**Result 11**

~~~
Edited src/comments.js (1 replacement(s)).
~~~

#### 12. bash

~~~
CI=true npx jest 2>&1 | grep -v PASS | tail -60; node /tmp/t/run.js babylon | tail -n +22; node /tmp/t/run.js babylon,flow | grep UNST; git status --short; git diff package.json | head -30
~~~

**Result 12**

~~~
exit code 0, 28.0s

Test Suites: 429 passed, 429 total
Tests:       1207 passed, 1207 total
Snapshots:   1207 passed, 1207 total
Time:        21.683s
Ran all test suites.
    });

#2 stable
const x = test
  ? // one
    a
  : // two
    b;

#3 stable
const x = test // one
  ? a // two
  : b; // three

#4 UNSTABLE
const x = test ? a : b
// end;
--2nd
const x = test ? a : b;
// end;

#5 stable
const x = test ? /* a */ a : /* b */ b;

#6 stable
const x = test /* a */ ? a /* b */ : b;

#7 stable
const x = test
  ? /* a */
    a
  : /* b */
    b;

#8 stable
const x = test
  ? /* a */
    a
  : /* b */
    b;

#9 stable
const x = test
  ? /* a */
    a
  : /* b */
    b;

#10 stable
const x = test
  ? // one
    // two
    a
  : // three
    // four
    b;

#11 stable
const x = test
  ? // one

    a
  : // three

    b;

#12 stable
const x = t1
  ? // one
    a
  : // two
    t2
      ? // three
        b
      : // four
        c;

#13 stable
const x = t1
  ? // one
    { a: 1 }
  : // two
    [1, 2];

#14 stable
const x = test ? a : b; // zero

#15 stable
const x = test
  ? // it's ? : here
    a
  : // why?
    b;

#16 stable
foo(
  test
    ? // one
      a
    : // two
      b
);

#17 stable
const x = a.b
  ? /* one */ // two
    a
  : b;

#18 stable
const x = test // one
  ? a // two
  : b;

#4 UNSTABLE
#4 UNSTABLE
 M package.json
 M src/comments.js
 M tests/comments/__snapshots__/jsfmt.spec.js.snap
 M yarn.lock
?? tests/comments/ternary.js
diff --git a/package.json b/package.json
index 9e3cde5..ad7e7be 100644
--- a/package.json
+++ b/package.json
@@ -28,6 +28,7 @@
     "minimist": "1.2.0"
   },
   "devDependencies": {
+    "diff": "3.2.0",
     "jest": "18.0.0",
     "rollup": "0.41.1",
     "rollup-plugin-commonjs": "7.0.0",
@@ -35,15 +36,15 @@
     "rollup-plugin-node-builtins": "2.0.0",
     "rollup-plugin-node-globals": "1.1.0",
     "rollup-plugin-node-resolve": "2.0.0",
-    "rollup-plugin-real-babili": "1.0.0-alpha3",
-    "diff": "3.2.0"
+    "rollup-plugin-real-babili": "1.0.0-alpha3"
   },
   "scripts": {
     "test": "jest",
     "format": "./bin/prettier.js --write",
     "format:single": "npm run format -- src/printer.js",
     "format:all": "npm run format -- index.js src/*.js bin/*.js",
-    "build:docs": "rollup -c docs/rollup.config.js"
+    "build:docs": "rollup -c docs/rollup.config.js",
+    "lint": "echo noop"
   },
   "jest": {

~~~

**Assistant**

~~~
Comments in ternaries are now stable: the issue's example gives the first output it shows, and formatting that output again leaves it unchanged. The full test suite passes, and the new tests cover both the flow and babylon parsers.

**Cause:** a comment at the end of a line was always attached to the code before it. Prettier itself prints ternary comments right after `?` or `:`, so on the second pass each comment moved back onto the test or the previous branch.

**Fix (`src/comments.js`):** a comment that comes after `?` or `:` now always belongs to the branch that follows it. This holds for:
- line and block comments
- several comments in a row
- nested ternaries
- branches wrapped in parentheses

Comments before the operator are handled as before, so `test // one` followed by `? a // two` keeps its layout.

**Behaviour change:** code already written as `? // comment` with the branch on the next line now stays that way, instead of having the comment moved up a line.

**Tests:** I added `tests/comments/ternary.js` and its snapshots, with the issue's input, its formatted output and the cases above.

**Not fixed:** I noticed a separate bug with a comment on its own line between the end of a statement and its semicolon. For example, `const x = test ? a : b`, then `// end`, then `;` prints as `// end;`, so the semicolon ends up inside the comment. It behaved this way before my change.
~~~

Session completed.
