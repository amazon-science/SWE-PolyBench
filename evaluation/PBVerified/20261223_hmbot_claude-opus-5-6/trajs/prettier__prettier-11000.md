# prettier__prettier-11000

Local evaluation result: resolved.

Submitted patch SHA-256: `8ee44e07a163a4ba1b7bfbe12485738041466e9d9423d3c8b22ffd61bb8b6db1`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; cat src/cli/expand-patterns.js; grep -rn "expand-patterns\|expandPatterns" src tests scripts --include=*.js -l | head; ls changelog_unreleased changelog_unreleased/*; ls tests/integration/__tests__ | head -80
~~~

**Result 1**

~~~
exit code 0, 0.5s
c8133f8af Fix `StringLiteral` print (#10997)
3a7179194 Build(deps): Bump @angular/compiler from 11.2.14 to 12.0.2 (#10995)
f69d14706 Build(deps-dev): Bump execa from 5.0.0 to 5.0.1 (#10993)
 M package.json
"use strict";

const path = require("path");
const { promises: fs } = require("fs");
const fastGlob = require("fast-glob");

/** @typedef {import('./context').Context} Context */

/**
 * @param {Context} context
 */
async function* expandPatterns(context) {
  const cwd = process.cwd();
  const seen = new Set();
  let noResults = true;

  for await (const pathOrError of expandPatternsInternal(context)) {
    noResults = false;
    if (typeof pathOrError !== "string") {
      yield pathOrError;
      continue;
    }

    const relativePath = path.relative(cwd, pathOrError);

    // filter out duplicates
    if (seen.has(relativePath)) {
      continue;
    }

    seen.add(relativePath);
    yield relativePath;
  }

  if (noResults && context.argv["error-on-unmatched-pattern"] !== false) {
    // If there was no files and no other errors, let's yield a general error.
    yield {
      error: `No matching files. Patterns: ${context.filePatterns.join(" ")}`,
    };
  }
}

/**
 * @param {Context} context
 */
async function* expandPatternsInternal(context) {
  // Ignores files in version control systems directories and `node_modules`
  const silentlyIgnoredDirs = [".git", ".svn", ".hg"];
  if (context.argv["with-node-modules"] !== true) {
    silentlyIgnoredDirs.push("node_modules");
  }
  const globOptions = {
    dot: true,
    ignore: silentlyIgnoredDirs.map((dir) => "**/" + dir),
  };

  let supportedFilesGlob;
  const cwd = process.cwd();

  /** @type {Array<{ type: 'file' | 'dir' | 'glob'; glob: string; input: string; }>} */
  const entries = [];

  for (const pattern of context.filePatterns) {
    const absolutePath = path.resolve(cwd, pattern);

    if (containsIgnoredPathSegment(absolutePath, cwd, silentlyIgnoredDirs)) {
      continue;
    }

    const stat = await statSafe(absolutePath);
    if (stat) {
      if (stat.isFile()) {
        entries.push({
          type: "file",
          glob: escapePathForGlob(fixWindowsSlashes(pattern)),
          input: pattern,
        });
      } else if (stat.isDirectory()) {
        entries.push({
          type: "dir",
          glob:
            escapePathForGlob(fixWindowsSlashes(pattern)) +
            "/" +
            getSupportedFilesGlob(),
          input: pattern,
        });
      }
    } else if (pattern[0] === "!") {
      // convert negative patterns to `ignore` entries
      globOptions.ignore.push(fixWindowsSlashes(pattern.slice(1)));
    } else {
      entries.push({
        type: "glob",
        glob: fixWindowsSlashes(pattern),
        input: pattern,
      });
    }
  }

  for (const { type, glob, input } of entries) {
    let result;

    try {
      result = await fastGlob(glob, globOptions);
    } catch ({ message }) {
      /* istanbul ignore next */
      yield { error: `${errorMessages.globError[type]}: ${input}\n${message}` };
      /* istanbul ignore next */
      continue;
    }

    if (result.length === 0) {
      if (context.argv["error-on-unmatched-pattern"] !== false) {
        yield { error: `${errorMessages.emptyResults[type]}: "${input}".` };
      }
    } else {
      yield* sortPaths(result);
    }
  }

  function getSupportedFilesGlob() {
    if (!supportedFilesGlob) {
      const extensions = context.languages.flatMap(
        (lang) => lang.extensions || []
      );
      const filenames = context.languages.flatMap(
        (lang) => lang.filenames || []
      );
      supportedFilesGlob = `**/{${[
        ...extensions.map((ext) => "*" + (ext[0] === "." ? ext : "." + ext)),
        ...filenames,
      ]}}`;
    }
    return supportedFilesGlob;
  }
}

const errorMessages = {
  globError: {
    file: "Unable to resolve file",
    dir: "Unable to expand directory",
    glob: "Unable to expand glob pattern",
  },
  emptyResults: {
    file: "Explicitly specified file was ignored due to negative glob patterns",
    dir: "No supported files were found in the directory",
    glob: "No files matching the pattern were found",
  },
};

/**
 * @param {string} absolutePath
 * @param {string} cwd
 * @param {string[]} ignoredDirectories
 */
function containsIgnoredPathSegment(absolutePath, cwd, ignoredDirectories) {
  return path
    .relative(cwd, absolutePath)
    .split(path.sep)
    .some((dir) => ignoredDirectories.includes(dir));
}

/**
 * @param {string[]} paths
 */
function sortPaths(paths) {
  return paths.sort((a, b) => a.localeCompare(b));
}

/**
 * Get stats of a given path.
 * @param {string} filePath The path to target file.
 * @returns {Promise<import('fs').Stats | undefined>} The stats.
 */
async function statSafe(filePath) {
  try {
    return await fs.stat(filePath);
  } catch (error) {
    /* istanbul ignore next */
    if (error.code !== "ENOENT") {
      throw error;
    }
  }
}

/**
 * This function should be replaced with `fastGlob.escapePath` when these issues are fixed:
 * - https://github.com/mrmlnc/fast-glob/issues/261
 * - https://github.com/mrmlnc/fast-glob/issues/262
 * @param {string} path
 */
function escapePathForGlob(path) {
  return fastGlob
    .escapePath(
      path.replace(/\\/g, "\0") // Workaround for fast-glob#262 (part 1)
    )
    .replace(/\\!/g, "@(!)") // Workaround for fast-glob#261
    .replace(/\0/g, "@(\\\\)"); // Workaround for fast-glob#262 (part 2)
}

const isWindows = path.sep === "\\";

/**
 * Using backslashes in globs is probably not okay, but not accepting
 * backslashes as path separators on Windows is even more not okay.
 * https://github.com/prettier/prettier/pull/6776#discussion_r380723717
 * https://github.com/mrmlnc/fast-glob#how-to-write-patterns-on-windows
 * @param {string} pattern
 */
function fixWindowsSlashes(pattern) {
  return isWindows ? pattern.replace(/\\/g, "/") : pattern;
}

module.exports = {
  expandPatterns,
  fixWindowsSlashes,
};
src/cli/format.js
src/cli/expand-patterns.js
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
10924.md

changelog_unreleased/css:

changelog_unreleased/flow:

changelog_unreleased/graphql:

changelog_unreleased/handlebars:

changelog_unreleased/html:
10906.md

changelog_unreleased/javascript:
10938.md

changelog_unreleased/json:

changelog_unreleased/less:

changelog_unreleased/lwc:

changelog_unreleased/markdown:

changelog_unreleased/mdx:

changelog_unreleased/scss:

changelog_unreleased/typescript:
10901.md
10916.md
10940.md
10945.md
10949.md
10961.md

changelog_unreleased/vue:

changelog_unreleased/yaml:
10874.md
__snapshots__
arg-parsing.js
bundle.js
check.js
cli.js
config-invalid.js
config-resolution.js
cursor-offset.js
debug-api.js
debug-check.js
debug-print-comments.js
debug-print-doc.js
doc-builders.js
doc-mark-as-root.js
doc-trim.js
doc-utils-clean-doc.js
early-exit.js
error-on-unmatched-pattern.js
file-info.js
format.js
help-options.js
ignore-absolute-path.js
ignore-emoji.js
ignore-in-subdirectories.js
ignore-path.js
ignore-relative-path.js
ignore-unknown.js
ignore-vcs-files.js
infer-parser.js
invalid-ignore.js
line-suffix-boundary.js
list-different.js
load-toml.js
loglevel.js
normalize-doc.js
parser-api.js
patterns-dirs.js
patterns-glob.js
patterns.js
piped-output.js
plugin-default-options.js
plugin-extensions.js
plugin-flush-line-suffix.js
plugin-options-string.js
plugin-options.js
plugin-precedence.js
plugin-preprocess.js
plugin-resolution.js
plugin-virtual-directory.js
resolve-config-file.js
schema.js
skip-folders.js
stdin-filepath.js
support-info.js
syntax-error.js
third-party.js
util-shared.js
with-config-precedence.js
with-node-modules.js
with-parser-inference.js
with-shebang.js
write.js

~~~

#### 2. bash

~~~
cat tests/integration/__tests__/patterns-dirs.js; git log --oneline -8 -- src/cli/expand-patterns.js tests/integration/__tests__/patterns-dirs.js; grep -n '"fast-glob"\|"test\|"jest\|"build' package.json; ls -R tests/integration/cli/patterns-dirs | head -40
~~~

**Result 2**

~~~
exit code 0, 0.2s
"use strict";

const path = require("path");
const fs = require("fs");
const runPrettier = require("../runPrettier");
const { projectRoot } = require("../env");

expect.addSnapshotSerializer(require("../path-serializer"));

// ESLint-like behavior
// https://github.com/prettier/prettier/pull/6639#issuecomment-548949954
//
// 1. `prettier dir1 dir2` – prettify all files with supported extensions inside `dir1` and `dir2`.
//
// 2. `prettier dir1 "dir2/**/*"` – prettify all files with supported extensions inside `dir1`
//     as well as all files matched by the `dir2/**/*` glob.
//     If any of the latter files have unknown extensions – log an error for them. (*)
//
// 3. `prettier non-exists-dir "dir2/**/*""` – log an error that `non-exists-dir` resulted in 0 files
//     and prettify all files matched by the `dir2/**/*` glob.
//     If any of the latter files have unknown extensions – log an error for them. (*)
//     (Note: ESLint just prints an error and doesn't process anything.)
//
// 4. `prettier . "dir2/**/*"` – prettify all files with supported extensions in `.`
//     and all files matched by the `dir2/**/*` glob.
//     If any of the latter files have unknown extensions – log an error for them. (*)
//
// (*) That error ("No parser could be inferred for file") doesn't affect the error code.

testPatterns("1", ["dir1", "dir2"]);
testPatterns("1a - with *.foo plugin", [
  "dir1",
  "dir2",
  "--plugin=../../plugins/extensions/plugin",
]);
testPatterns("1b - special characters in dir name", ["dir1", "!dir"], {
  stdout: expect.stringMatching(/!dir[/\\]a\.js/),
});
testPatterns("1c", ["dir1", "empty"], { status: 2 });

testPatterns("2", ["dir1", "dir2/**/*"], { status: 1 });

testPatterns("3", ["nonexistent-dir", "dir2/**/*"], { status: 2 });

testPatterns("4", [".", "dir2/**/*"], { status: 1 });

describe("Negative patterns", () => {
  testPatterns("1", ["dir1", "!dir1/nested1"]);
  testPatterns("1a", ["dir1", "!dir1/nested1/*"]);
  testPatterns("2", [".", "!dir1/nested1"]);
  testPatterns("3", [".", "!dir1/nested1/an1.js"]);
  testPatterns("4", ["!nonexistent-dir1 !nonexistent-dir2"], { status: 2 });
  testPatterns("with explicit files", ["dir1/a1.js", "dir2/a2.js", "!dir1/*"], {
    status: 2,
  });
});

testPatterns("Exclude yarn.lock when expanding directories", ["."], {
  stdout: expect.not.stringContaining("yarn.lock"),
});

const uppercaseRocksPlugin = path.join(
  projectRoot,
  "tests/config/prettier-plugins/prettier-plugin-uppercase-rocks"
);
describe("plugins `.`", () => {
  runPrettier("cli/dirs/plugins", [
    ".",
    "-l",
    "--plugin",
    uppercaseRocksPlugin,
  ]).test({
    write: [],
    stderr: "",
    status: 1,
  });
});
describe("plugins `*`", () => {
  runPrettier("cli/dirs/plugins", [
    "*",
    "-l",
    "--plugin",
    uppercaseRocksPlugin,
  ]).test({
    write: [],
    status: 1,
  });
});

if (path.sep === "/") {
  // Don't use snapshots in these tests as they're conditionally executed on non-Windows only.

  const base = path.resolve(__dirname, "../cli/patterns-dirs");

  describe("Backslashes in names", () => {
    // We can't commit these dirs without causing problems on Windows.

    beforeAll(() => {
      fs.mkdirSync(path.resolve(base, "test-a\\"));
      fs.writeFileSync(path.resolve(base, "test-a\\", "test.js"), "x");
      fs.mkdirSync(path.resolve(base, "test-b\\?"));
      fs.writeFileSync(path.resolve(base, "test-b\\?", "test.js"), "x");
    });

    afterAll(() => {
      fs.unlinkSync(path.resolve(base, "test-a\\", "test.js"));
      fs.rmdirSync(path.resolve(base, "test-a\\"));
      fs.unlinkSync(path.resolve(base, "test-b\\?", "test.js"));
      fs.rmdirSync(path.resolve(base, "test-b\\?"));
    });

    testPatterns("", ["test-a\\/test.js"], { stdout: "test-a\\/test.js\n" });
    testPatterns("", ["test-a\\"], { stdout: "test-a\\/test.js\n" });
    testPatterns("", ["test-a*/*"], { stdout: "test-a\\/test.js\n" });

    testPatterns("", ["test-b\\?/test.js"], { stdout: "test-b\\?/test.js\n" });
    testPatterns("", ["test-b\\?"], { stdout: "test-b\\?/test.js\n" });
    testPatterns("", ["test-b*/*"], { stdout: "test-b\\?/test.js\n" });
  });
}

function testPatterns(namePrefix, cliArgs, expected = {}) {
  const testName =
    (namePrefix ? namePrefix + ": " : "") +
    "prettier " +
    cliArgs
      .map((arg) => (/^[\w./=-]+$/.test(arg) ? arg : `'${arg}'`))
      .join(" ");

  describe(testName, () => {
    runPrettier("cli/patterns-dirs", [...cliArgs, "-l"]).test({
      write: [],
      ...(!("status" in expected) && { stderr: "", status: 1 }),
      ...expected,
    });
  });
}
e16135030 Use fsPromises in CLI (#10852)
98abb990c Use `Object.fromEntries()`, `Array#flat()` and `Array#flatMap()` (#10853)
6e7142254 Use async APIs in CLI (#10841)
164a6e235 Switch CLI to async (#10804)
ece93681f Restructure test files (#10415)
2245e9390 Don't skip file paths contains special words like `constructor` (#10256)
3d9f10230 Add CLI option to prevent errors on unmatched patterns (#10058)
89e5751b4 Use `Object.{entries,values}` if possible (#10131)
43:    "fast-glob": "3.2.5",
55:    "jest-docblock": "27.0.1",
120:    "jest": "27.0.3",
121:    "jest-snapshot-serializer-ansi": "1.0.0",
122:    "jest-snapshot-serializer-raw": "1.2.0",
123:    "jest-watch-typeahead": "0.6.4",
141:    "test": "jest",
142:    "test:dev-package": "cross-env INSTALL_PACKAGE=1 jest",
143:    "test:dist": "cross-env NODE_ENV=production jest",
144:    "test:dist-standalone": "cross-env NODE_ENV=production TEST_STANDALONE=1 jest",
145:    "test:integration": "jest tests/integration",
160:    "build": "node --max-old-space-size=3072 ./scripts/build/build.mjs",
161:    "build-docs": "node ./scripts/build-docs.mjs"
tests/integration/cli/patterns-dirs:
!dir
dir1
dir2
empty
yarn.lock

tests/integration/cli/patterns-dirs/!dir:
a.js

tests/integration/cli/patterns-dirs/dir1:
a1.foo
a1.js
b1.js
nested1

tests/integration/cli/patterns-dirs/dir1/nested1:
an1.css
an1.js
bn1.js

tests/integration/cli/patterns-dirs/dir2:
a2.foo
a2.js
b2.js
nested2
node-shebang

tests/integration/cli/patterns-dirs/dir2/nested2:
an2.js
bn2.js

tests/integration/cli/patterns-dirs/empty:

~~~

#### 3. bash

~~~
{
 "command": "git diff package.json | head -30; cat changelog_unreleased/cli/10924.md changelog_unreleased/TEMPLATE.md; cat tests/integration/__tests__/with-node-modules.js tests/integration/__tests__/error-on-unmatched-pattern.js; grep -n \"dir\" docs/cli.md | head -30\nP=$PWD/bin/prettier.js; cd tests/integration/cli/patterns-dirs\nt(){ echo \"== $*\"; node $P -l \"$@\" 2>&1 | tr '\\n' ' '; echo; }\nfor a in dir1 dir1/ dir1// ./dir1/ .//dir1 .//./dir1/ ./ .// dir1/../dir2/ dir2/.. $PWD/dir1/ $PWD//dir1 '!dir/' empty/ dir1/a1.js .//dir1/a1.js dir1//a1.js dir2/../dir1/a1.js dir1/a1.js/ nope/ 'dir1//*.js' './dir1/*.js' $PWD/dir1/a1.js; do t \"$a\"; done\nt dir1 '!dir1/nested1/'; t dir1 '!./dir1/nested1'; t ./dir1 '!dir1/nested1'; t dir1 '!dir1/nested1'; t dir1/ dir1\ncd dir2; for a in .. ../ ./.. ../dir1/ ../dir1 ; do t $a; done\ncd ../../with-node-modules; ls -a; t ../with-node-modules; t $PWD; cd ../patterns-dirs; t ../with-node-modules; t $PWD/../with-node-modules; t ../with-node-modules/node_modules/",
 "timeout_s": 200
}
~~~

#### 4. bash

~~~
cat > /tmp/g.js <<'E'
const fg=require("/testbed/node_modules/fast-glob");
process.chdir("/testbed/tests/integration/cli/patterns-dirs");
const o={dot:true,ignore:["**/node_modules"]};
for(const p of ["../with-node-modules/**/*.js","/testbed/tests/integration/cli/with-node-modules/**/*.js","./dir1/**/*.js"]) console.log(p,fg.sync(p,o));
E
node /tmp/g.js
~~~

**Result 3**

~~~
exit code 0, 22.2s
diff --git a/package.json b/package.json
index c693094d1..e882b5c63 100644
--- a/package.json
+++ b/package.json
@@ -146,7 +146,7 @@
     "perf:repeat": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
     "perf:repeat-inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
     "perf:benchmark": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-benchmark --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
-    "lint": "run-p lint:*",
+    "lint": "echo noop",
     "lint:typecheck": "tsc",
     "lint:eslint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
     "lint:changelog": "node ./scripts/lint-changelog.mjs",
#### Infer parser for `.stylelintrc` (#10924 by @SevenOutman)

A `.stylelintrc` file (without extension) is handled using `json` and `yaml` parsers.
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
"use strict";

const runPrettier = require("../runPrettier");

expect.addSnapshotSerializer(require("../path-serializer"));

describe("ignores node_modules by default", () => {
  runPrettier("cli/with-node-modules", ["**/*.js", "-l"]).test({
    status: 1,
  });
});

describe("ignores node_modules by with ./**/*.js", () => {
  runPrettier("cli/with-node-modules", ["./**/*.js", "-l"]).test({
    status: 1,
  });
});

describe("doesn't ignore node_modules with --with-node-modules flag", () => {
  runPrettier("cli/with-node-modules", [
    "**/*.js",
    "-l",
    "--with-node-modules",
  ]).test({
    status: 1,
  });
});

describe("ignores node_modules by default for file list", () => {
  runPrettier("cli/with-node-modules", [
    "node_modules/node-module.js",
    "not_node_modules/file.js",
    "nested/node_modules/node-module.js",
    "regular-module.js",
    "-l",
  ]).test({
    status: 1,
  });
});

describe("doesn't ignore node_modules with --with-node-modules flag for file list", () => {
  runPrettier("cli/with-node-modules", [
    "node_modules/node-module.js",
    "not_node_modules/file.js",
    "nested/node_modules/node-module.js",
    "regular-module.js",
    "-l",
    "--with-node-modules",
  ]).test({
    status: 1,
  });
});
"use strict";

const runPrettier = require("../runPrettier");

describe("no error on unmatched pattern", () => {
  runPrettier("cli/error-on-unmatched-pattern", [
    "--no-error-on-unmatched-pattern",
    "**/*.js",
  ]).test({
    status: 0,
  });
});

describe("error on unmatched pattern", () => {
  runPrettier("cli/error-on-unmatched-pattern", ["**/*.toml"]).test({
    status: 2,
  });
});

describe("no error on unmatched pattern when 2nd glob has no match", () => {
  runPrettier("cli/error-on-unmatched-pattern", [
    "--no-error-on-unmatched-pattern",
    "**/*.{json,js,yml}",
    "**/*.toml",
  ]).test({
    status: 0,
  });
});

describe("error on unmatched pattern when 2nd glob has no match", () => {
  runPrettier("cli/error-on-unmatched-pattern", [
    "**/*.{json,js,yml}",
    "**/*.toml",
  ]).test({
    status: 2,
  });
});
9:prettier [options] [file/dir/glob ...]
22:This command formats all files supported by Prettier in the current directory and its subdirectories.
42:- If the path points to an existing directory, Prettier CLI recursively finds supported files in that directory. This resolution process is based on file extensions and well-known file names that Prettier and its [plugins](plugins.md) associate with supported languages.
46:Prettier CLI will ignore files located in `node_modules` directory. To opt out from this behavior, use `--with-node-modules` flag.
48:To escape special characters in globs, one of the two escaping syntaxes can be used: `prettier "\[my-dir]/*.js"` or `prettier "[[]my-dir]/*.js"`. Both match all JS files in a directory named `[my-dir]`, however the latter syntax is preferable as the former doesn’t work on Windows, where backslashes are treated as path separators.
109:You can also use `--config` if your configuration file lives somewhere where Prettier cannot find it, such as a `config/` directory.
155:Prettier CLI will ignore files located in `node_modules` directory. To opt out from this behavior, use `--with-node-modules` flag.
== dir1
dir1/a1.js dir1/b1.js dir1/nested1/an1.css dir1/nested1/an1.js dir1/nested1/bn1.js
== dir1/
[error] No supported files were found in the directory: "dir1/".
== dir1//
[error] No supported files were found in the directory: "dir1//".
== ./dir1/
[error] No supported files were found in the directory: "./dir1/".
== .//dir1
dir1/a1.js dir1/b1.js dir1/nested1/an1.css dir1/nested1/an1.js dir1/nested1/bn1.js
== .//./dir1/
[error] No supported files were found in the directory: ".//./dir1/".
== ./
[error] No supported files were found in the directory: "./".
== .//
[error] No supported files were found in the directory: ".//".
== dir1/../dir2/
[error] No supported files were found in the directory: "dir1/../dir2/".
== dir2/..
!dir/a.js dir1/a1.js dir1/b1.js dir1/nested1/an1.css dir1/nested1/an1.js dir1/nested1/bn1.js dir2/a2.js dir2/b2.js dir2/nested2/an2.js dir2/nested2/bn2.js
== /testbed/tests/integration/cli/patterns-dirs/dir1/
[error] No supported files were found in the directory: "/testbed/tests/integration/cli/patterns-dirs/dir1/".
== /testbed/tests/integration/cli/patterns-dirs//dir1
dir1/a1.js dir1/b1.js dir1/nested1/an1.css dir1/nested1/an1.js dir1/nested1/bn1.js
== !dir/
[error] No supported files were found in the directory: "!dir/".
== empty/
[error] No supported files were found in the directory: "empty/".
== dir1/a1.js
dir1/a1.js
== .//dir1/a1.js
dir1/a1.js
== dir1//a1.js
dir1/a1.js
== dir2/../dir1/a1.js
dir1/a1.js
== dir1/a1.js/
dir1/a1.js
== nope/
[error] No files matching the pattern were found: "nope/".
== dir1//*.js
[error] No files matching the pattern were found: "dir1//*.js".
== ./dir1/*.js
dir1/a1.js dir1/b1.js
== /testbed/tests/integration/cli/patterns-dirs/dir1/a1.js
dir1/a1.js
== dir1 !dir1/nested1/
dir1/a1.js dir1/b1.js dir1/nested1/an1.css dir1/nested1/an1.js dir1/nested1/bn1.js
== dir1 !./dir1/nested1
dir1/a1.js dir1/b1.js
== ./dir1 !dir1/nested1
dir1/a1.js dir1/b1.js
== dir1 !dir1/nested1
dir1/a1.js dir1/b1.js
== dir1/ dir1
[error] No supported files were found in the directory: "dir1/". dir1/a1.js dir1/b1.js dir1/nested1/an1.css dir1/nested1/an1.js dir1/nested1/bn1.js
== ..
../!dir/a.js ../dir1/a1.js ../dir1/b1.js ../dir1/nested1/an1.css ../dir1/nested1/an1.js ../dir1/nested1/bn1.js a2.js b2.js nested2/an2.js nested2/bn2.js
== ../
[error] No supported files were found in the directory: "../".
== ./..
../!dir/a.js ../dir1/a1.js ../dir1/b1.js ../dir1/nested1/an1.css ../dir1/nested1/an1.js ../dir1/nested1/bn1.js a2.js b2.js nested2/an2.js nested2/bn2.js
== ../dir1/
[error] No supported files were found in the directory: "../dir1/".
== ../dir1
../dir1/a1.js ../dir1/b1.js ../dir1/nested1/an1.css ../dir1/nested1/an1.js ../dir1/nested1/bn1.js
.
..
nested
node_modules
not_node_modules
regular-module.js
== ../with-node-modules
not_node_modules/file.js regular-module.js
== /testbed/tests/integration/cli/with-node-modules
not_node_modules/file.js regular-module.js
== ../with-node-modules
../with-node-modules/not_node_modules/file.js ../with-node-modules/regular-module.js
== /testbed/tests/integration/cli/patterns-dirs/../with-node-modules
../with-node-modules/not_node_modules/file.js ../with-node-modules/regular-module.js
== ../with-node-modules/node_modules/
[error] No matching files. Patterns: ../with-node-modules/node_modules/

~~~

**Result 4**

~~~
exit code 0, 0.4s
../with-node-modules/**/*.js [
  '../with-node-modules/regular-module.js',
  '../with-node-modules/node_modules/node-module.js',
  '../with-node-modules/not_node_modules/file.js',
  '../with-node-modules/nested/node_modules/node-module.js'
]
/testbed/tests/integration/cli/with-node-modules/**/*.js [
  '/testbed/tests/integration/cli/with-node-modules/regular-module.js',
  '/testbed/tests/integration/cli/with-node-modules/not_node_modules/file.js'
]
./dir1/**/*.js [
  './dir1/a1.js',
  './dir1/b1.js',
  './dir1/nested1/an1.js',
  './dir1/nested1/bn1.js'
]

~~~

**Assistant**

~~~
Every directory argument with a trailing slash fails, not just `dir/`. The files and other path forms I tried work. I'll add the tests before changing the source.
~~~

#### 5. edit

~~~
{
 "path": "tests/integration/__tests__/patterns-dirs.js",
 "old": "testPatterns(\"Exclude yarn.lock when expanding directories\", [\".\"], {",
 "new": "describe(\"Trailing slash\", () => {\n  const dir1Files = [\n    \"dir1/a1.js\",\n    \"dir1/b1.js\",\n    \"dir1/nested1/an1.css\",\n    \"dir1/nested1/an1.js\",\n    \"dir1/nested1/bn1.js\",\n  ];\n  const dir2Files = [\n    \"dir2/a2.js\",\n    \"dir2/b2.js\",\n    \"dir2/nested2/an2.js\",\n    \"dir2/nested2/bn2.js\",\n  ];\n  const allFiles = [\"!dir/a.js\", ...dir1Files, ...dir2Files];\n  const list = (files) => ({ stdout: files.join(\"\\n\") + \"\\n\" });\n\n  testPatterns(\"1\", [\"dir1/\"], list(dir1Files));\n  testPatterns(\"2\", [\"dir1//\"], list(dir1Files));\n  testPatterns(\"3\", [\"./dir1/\"], list(dir1Files));\n  testPatterns(\"4\", [\".//dir1/\"], list(dir1Files));\n  testPatterns(\"5\", [\".//./dir1/\"], list(dir1Files));\n  testPatterns(\"6\", [\"dir1/nested1/\"], list(dir1Files.slice(2)));\n  testPatterns(\"7\", [\"dir1//nested1/\"], list(dir1Files.slice(2)));\n  testPatterns(\"8\", [\"dir1/../dir2/\"], list(dir2Files));\n  testPatterns(\"9\", [\"dir1/\", \"dir2/\"], list([...dir1Files, ...dir2Files]));\n  testPatterns(\"no duplicates\", [\"dir1/\", \"dir1\"], list(dir1Files));\n  testPatterns(\"current dir\", [\"./\"], list(allFiles));\n  testPatterns(\"current dir\", [\".//\"], list(allFiles));\n  testPatterns(\"special characters\", [\"!dir/\"], list([\"!dir/a.js\"]));\n  testPatterns(\n    \"with negative pattern\",\n    [\"dir1/\", \"!dir1/nested1\"],\n    list(dir1Files.slice(0, 2))\n  );\n  testPatterns(\"empty dir\", [\"empty/\"], {\n    status: 2,\n    stdout: \"\",\n    stderr:\n      '[error] No supported files were found in the directory: \"empty/\".\\n',\n  });\n  testPatterns(\"nonexistent dir\", [\"nonexistent-dir/\"], {\n    status: 2,\n    stdout: \"\",\n    stderr:\n      '[error] No files matching the pattern were found: \"nonexistent-dir/\".\\n',\n  });\n\n  describe(\"absolute path\", () => {\n    runPrettier(\"cli/patterns-dirs\", [\n      path.resolve(__dirname, \"../cli/patterns-dirs/dir1\") + path.sep,\n      \"-l\",\n    ]).test({ write: [], stderr: \"\", status: 1, ...list(dir1Files) });\n  });\n\n  for (const pattern of [\"../dir1/\", \".././dir1/\"]) {\n    describe(`from a sibling directory: prettier ${pattern}`, () => {\n      runPrettier(\"cli/patterns-dirs/dir2\", [pattern, \"-l\"]).test({\n        write: [],\n        stderr: \"\",\n        status: 1,\n        ...list(dir1Files.map((file) => `../${file}`)),\n      });\n    });\n  }\n\n  for (const pattern of [\"../\", \"./../\"]) {\n    describe(`parent directory: prettier ${pattern}`, () => {\n      runPrettier(\"cli/patterns-dirs/dir2\", [pattern, \"-l\"]).test({\n        write: [],\n        stderr: \"\",\n        status: 1,\n        ...list([\n          \"../!dir/a.js\",\n          ...dir1Files.map((file) => `../${file}`),\n          ...dir2Files.map((file) => file.slice(\"dir2/\".length)),\n        ]),\n      });\n    });\n  }\n});\n\ntestPatterns(\"Exclude yarn.lock when expanding directories\", [\".\"], {"
}
~~~

**Result 5**

~~~
Edited tests/integration/__tests__/patterns-dirs.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "tests/integration/__tests__/patterns-dirs.js",
 "old": "    testPatterns(\"\", [\"test-a*/*\"], { stdout: \"test-a\\\\/test.js\\n\" });",
 "new": "    testPatterns(\"\", [\"test-a\\\\/\"], { stdout: \"test-a\\\\/test.js\\n\" });\n    testPatterns(\"\", [\"test-a*/*\"], { stdout: \"test-a\\\\/test.js\\n\" });"
}
~~~

**Result 6**

~~~
Edited tests/integration/__tests__/patterns-dirs.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "npx jest tests/integration/__tests__/patterns-dirs.js --ci 2>&1 | grep -E \"●|^Tests|^Snap\" | sort -u | head -80",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 0, 10.4s
  ● Backslashes in names › prettier 'test-a\/' › (status)
  ● Backslashes in names › prettier 'test-a\/' › (stderr)
  ● Backslashes in names › prettier 'test-a\/' › (stdout)
  ● Trailing slash › 1: prettier dir1/ › (status)
  ● Trailing slash › 1: prettier dir1/ › (stderr)
  ● Trailing slash › 1: prettier dir1/ › (stdout)
  ● Trailing slash › 2: prettier dir1// › (status)
  ● Trailing slash › 2: prettier dir1// › (stderr)
  ● Trailing slash › 2: prettier dir1// › (stdout)
  ● Trailing slash › 3: prettier ./dir1/ › (status)
  ● Trailing slash › 3: prettier ./dir1/ › (stderr)
  ● Trailing slash › 3: prettier ./dir1/ › (stdout)
  ● Trailing slash › 4: prettier .//dir1/ › (status)
  ● Trailing slash › 4: prettier .//dir1/ › (stderr)
  ● Trailing slash › 4: prettier .//dir1/ › (stdout)
  ● Trailing slash › 5: prettier .//./dir1/ › (status)
  ● Trailing slash › 5: prettier .//./dir1/ › (stderr)
  ● Trailing slash › 5: prettier .//./dir1/ › (stdout)
  ● Trailing slash › 6: prettier dir1/nested1/ › (status)
  ● Trailing slash › 6: prettier dir1/nested1/ › (stderr)
  ● Trailing slash › 6: prettier dir1/nested1/ › (stdout)
  ● Trailing slash › 7: prettier dir1//nested1/ › (status)
  ● Trailing slash › 7: prettier dir1//nested1/ › (stderr)
  ● Trailing slash › 7: prettier dir1//nested1/ › (stdout)
  ● Trailing slash › 8: prettier dir1/../dir2/ › (status)
  ● Trailing slash › 8: prettier dir1/../dir2/ › (stderr)
  ● Trailing slash › 8: prettier dir1/../dir2/ › (stdout)
  ● Trailing slash › 9: prettier dir1/ dir2/ › (status)
  ● Trailing slash › 9: prettier dir1/ dir2/ › (stderr)
  ● Trailing slash › 9: prettier dir1/ dir2/ › (stdout)
  ● Trailing slash › absolute path › (status)
  ● Trailing slash › absolute path › (stderr)
  ● Trailing slash › absolute path › (stdout)
  ● Trailing slash › current dir: prettier ./ › (status)
  ● Trailing slash › current dir: prettier ./ › (stderr)
  ● Trailing slash › current dir: prettier ./ › (stdout)
  ● Trailing slash › current dir: prettier .// › (status)
  ● Trailing slash › current dir: prettier .// › (stderr)
  ● Trailing slash › current dir: prettier .// › (stdout)
  ● Trailing slash › from a sibling directory: prettier .././dir1/ › (status)
  ● Trailing slash › from a sibling directory: prettier .././dir1/ › (stderr)
  ● Trailing slash › from a sibling directory: prettier .././dir1/ › (stdout)
  ● Trailing slash › from a sibling directory: prettier ../dir1/ › (status)
  ● Trailing slash › from a sibling directory: prettier ../dir1/ › (stderr)
  ● Trailing slash › from a sibling directory: prettier ../dir1/ › (stdout)
  ● Trailing slash › no duplicates: prettier dir1/ dir1 › (status)
  ● Trailing slash › no duplicates: prettier dir1/ dir1 › (stderr)
  ● Trailing slash › parent directory: prettier ../ › (status)
  ● Trailing slash › parent directory: prettier ../ › (stderr)
  ● Trailing slash › parent directory: prettier ../ › (stdout)
  ● Trailing slash › parent directory: prettier ./../ › (status)
  ● Trailing slash › parent directory: prettier ./../ › (stderr)
  ● Trailing slash › parent directory: prettier ./../ › (stdout)
  ● Trailing slash › special characters: prettier '!dir/' › (status)
  ● Trailing slash › special characters: prettier '!dir/' › (stderr)
  ● Trailing slash › special characters: prettier '!dir/' › (stdout)
  ● Trailing slash › with negative pattern: prettier dir1/ '!dir1/nested1' › (status)
  ● Trailing slash › with negative pattern: prettier dir1/ '!dir1/nested1' › (stderr)
  ● Trailing slash › with negative pattern: prettier dir1/ '!dir1/nested1' › (stdout)
Snapshots:   21 passed, 21 total
Tests:       59 failed, 117 passed, 176 total

~~~

**Assistant**

~~~
They fail for the reason in the issue: the glob becomes `dir//**/…`. The empty and nonexistent directory cases already pass, as they should. Now the fix.
~~~

#### 8. edit

~~~
{
 "path": "src/cli/expand-patterns.js",
 "old": "        entries.push({\n          type: \"dir\",\n          glob:\n            escapePathForGlob(fixWindowsSlashes(pattern)) +\n            \"/\" +\n            getSupportedFilesGlob(),\n          input: pattern,\n        });",
 "new": "        // Remove trailing slashes, `fast-glob` can't find files with patterns like `dir//**/*`\n        const directory = fixWindowsSlashes(pattern).replace(/\\/+$/, \"\");\n        entries.push({\n          type: \"dir\",\n          glob: `${escapePathForGlob(directory)}/${getSupportedFilesGlob()}`,\n          input: pattern,\n        });"
}
~~~

**Result 8**

~~~
Edited src/cli/expand-patterns.js (1 replacement(s)).
~~~

#### 9. create

~~~
{
 "path": "changelog_unreleased/cli/11000.md",
 "content": "#### Fix error when a directory is passed with a trailing slash (#11000 by @fisker)\n\n<!-- prettier-ignore -->\n```console\n# Prettier stable\n$ prettier code/\n[error] No supported files were found in the directory: \"code/\".\n\n# Prettier main\n$ prettier code/\n# Formats all supported files in `code`\n```\n"
}
~~~

**Result 9**

~~~
Created changelog_unreleased/cli/11000.md.
~~~

#### 10. bash

~~~
{
 "command": "npx jest tests/integration --ci 2>&1 | grep -E \"●|^Tests|^Snap|^FAIL\" | sort -u | head -60; npx eslint src/cli/expand-patterns.js tests/integration/__tests__/patterns-dirs.js; node bin/prettier.js --check src/cli tests/integration/__tests__/patterns-dirs.js changelog_unreleased/cli/; node scripts/lint-changelog.mjs; mkdir -p /tmp/w && cd /tmp/w && node -e '\nconst fg=require(\"/testbed/node_modules/fast-glob\");console.log(fg.sync(\"/*/w*\",{onlyFiles:false}).slice(0,3))'; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 10**

~~~
exit code 0, 36.7s
Snapshots:   684 passed, 684 total
Tests:       1390 passed, 1390 total
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
Checking formatting...
All matched files use Prettier code style!
[ '/bin/w', '/bin/wall', '/bin/watch' ]
 M package.json
 M src/cli/expand-patterns.js
 M tests/integration/__tests__/patterns-dirs.js
?? changelog_unreleased/cli/11000.md

~~~

**Assistant**

~~~
The changelog entry names an author and PR number I don't actually know, so I'll swap the author for the template's placeholder.
~~~

#### 11. edit

~~~
{
 "path": "changelog_unreleased/cli/11000.md",
 "old": "by @fisker)",
 "new": "by @user)"
}
~~~

**Result 11**

~~~
Edited changelog_unreleased/cli/11000.md (1 replacement(s)).
~~~

#### 12. bash

~~~
node scripts/lint-changelog.mjs; echo $?; git diff src
~~~

**Result 12**

~~~
exit code 0, 0.6s
[changelog_unreleased/cli/11000.md]: Please change author link to your github account.
1
diff --git a/src/cli/expand-patterns.js b/src/cli/expand-patterns.js
index 8e2e4d729..ce9679a33 100644
--- a/src/cli/expand-patterns.js
+++ b/src/cli/expand-patterns.js
@@ -76,12 +76,11 @@ async function* expandPatternsInternal(context) {
           input: pattern,
         });
       } else if (stat.isDirectory()) {
+        // Remove trailing slashes, `fast-glob` can't find files with patterns like `dir//**/*`
+        const directory = fixWindowsSlashes(pattern).replace(/\/+$/, "");
         entries.push({
           type: "dir",
-          glob:
-            escapePathForGlob(fixWindowsSlashes(pattern)) +
-            "/" +
-            getSupportedFilesGlob(),
+          glob: `${escapePathForGlob(directory)}/${getSupportedFilesGlob()}`,
           input: pattern,
         });
       }

~~~

**Assistant**

~~~
`prettier code/` now formats the directory's files, exactly as `prettier code` does. All 1,390 integration tests pass, but I couldn't check it on Windows. You also need to fill in the changelog entry before merging.

**Cause:** for a directory, the CLI built its search pattern by adding `/` plus the file pattern to whatever you typed. `code/` became `code//**/…`, which `fast-glob` can't match.

**Fix:** `src/cli/expand-patterns.js` now removes any trailing slashes from a directory argument first. This covers `dir//`, `./`, `../`, absolute paths and names with special characters such as `!dir/`. Error messages still show the path as you typed it.

**Tests:** I added cases for these forms to `tests/integration/__tests__/patterns-dirs.js`, and they failed before the fix. They also check that empty and nonexistent directories still give the same errors as before.

**Changelog entry:** `changelog_unreleased/cli/11000.md` has a made-up PR number and the placeholder author `@user`. `lint:changelog` will fail until you put in the real author; update the PR number in both the filename and the title too.

**Not changed:** an exclusion with a trailing slash, such as `"!dir1/nested1/"`, still excludes nothing, while `"!dir1/nested1"` works. I left it because exclusions are glob patterns, and stripping the slash would change what something like `!dir1/*/` means.
~~~

Session completed.
