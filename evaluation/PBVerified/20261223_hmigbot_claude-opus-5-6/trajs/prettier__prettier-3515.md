# prettier__prettier-3515

Local evaluation result: resolved.

Submitted patch SHA-256: `10766b0362ccb497ce145fcedc7ded4b5824c02a2f77c7214f1540340272ed4f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; cat package.json | grep -n -A30 '"scripts"'; ls . src src/cli tests_integration tests_integration/__tests__; cat src/cli/util.js src/cli/logger.js src/cli/index.js bin/prettier.js; grep -rn "console\.\|process.stdout\|logger" src bin --include=*.js | grep -v "^src/cli/util.js"
~~~

**Result 1**

~~~
exit code 0, 0.3s
d1c97b36 Convert eslint config and users/languages/editors files to YAML (#3516)
56948a95 Add Troops to Users (#3505)
5e81e756 Add plugin:prettier/recommended (#3508)
86:  "scripts": {
87-    "prepublishOnly": "echo \"Error: must publish from dist/\" && exit 1",
88-    "prepare-release": "yarn && yarn build && yarn test:dist",
89-    "test": "jest",
90-    "test:dist": "cross-env NODE_ENV=production yarn test",
91-    "test-integration": "jest tests_integration",
92-    "lint": "echo noop",
93-    "lint-docs": "prettylint {.,docs,website}/*.md",
94-    "build": "node ./scripts/build/build.js",
95-    "build-docs": "node ./scripts/build/build-docs.js",
96-    "check-deps": "node ./scripts/check-deps.js"
97-  }
98-}
/usr/bin/ls: cannot access 'src/cli': No such file or directory
.:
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
tests
tests_config
tests_integration
website
yarn.lock

src:
clean-ast.js
cli-constant.js
cli-logger.js
cli-util.js
cli-validator.js
cli.js
comments.js
deprecated.js
doc-builders.js
doc-debug.js
doc-printer.js
doc-utils.js
errors.js
fast-path.js
multiparser.js
options.js
parser-babylon.js
parser-create-error.js
parser-flow.js
parser-graphql.js
parser-include-shebang.js
parser-markdown.js
parser-parse5.js
parser-postcss.js
parser-typescript.js
parser.js
printer-graphql.js
printer-htmlparser2.js
printer-markdown.js
printer-postcss.js
printer.js
resolve-config-editorconfig.js
resolve-config.js
support.js
third-party.js
util.js

tests_integration:
__tests__
cli
custom-parsers
path-serializer.js
runPrettier.js

tests_integration/__tests__:
__snapshots__
arg-parsing.js
config-invalid.js
config-resolution.js
cursor-offset.js
debug-check.js
debug-print-doc.js
early-exit.js
ignore-absolute-path.js
ignore-path.js
ignore-relative-path.js
invalid-ignore.js
list-different.js
loglevel.js
multiple-patterns.js
parser-api.js
piped-output.js
skip-folders.js
stdin-filepath.js
support-info.js
syntax-error.js
with-config-precedence.js
with-node-modules.js
with-parser-inference.js
with-shebang.js
write.js
/usr/bin/cat: src/cli/util.js: No such file or directory
/usr/bin/cat: src/cli/logger.js: No such file or directory
/usr/bin/cat: src/cli/index.js: No such file or directory
#!/usr/bin/env node

"use strict";

require("../src/cli").run(process.argv.slice(2));
src/cli-validator.js:4:const logger = require("./cli-logger");
src/cli-validator.js:8:    logger.error("Cannot use --write and --debug-check together.");
src/cli-validator.js:13:    logger.error("Cannot use --find-config-path with multiple files");
src/cli-logger.js:11:function createLogger(loggerName, color) {
src/cli-logger.js:12:  const prefix = `[${chalk[color](loggerName)}] `;
src/cli-logger.js:14:    if (shouldLog(loggerName)) {
src/cli-logger.js:15:      console.error(message.replace(/^/gm, prefix).replace(/[\t ]+$/gm, ""));
src/cli-logger.js:20:function shouldLog(loggerName) {
src/cli-logger.js:29:      if (loggerName === "debug") {
src/cli-logger.js:34:      if (loggerName === "warn") {
src/cli-logger.js:39:      return loggerName === "error";
src/cli.js:9:const logger = require("./cli-logger");
src/cli.js:14:  process.env[logger.ENV_LOG_LEVEL] =
src/cli.js:19:  logger.debug(`normalized argv: ${JSON.stringify(argv)}`);
src/cli.js:27:    console.log(prettier.version);
src/cli.js:32:    console.log(
src/cli.js:41:    console.log(
src/cli.js:59:    console.log(util.createUsage());
src/options.js:69:    console.warn(
src/options.js:79:    console.warn(
src/options.js:89:    console.warn(
src/cli-util.js:21:const logger = require("./cli-logger");
src/cli-util.js:58:  // `console.error`. That includes the stack trace (if any), and shows a nice
src/cli-util.js:62:    logger.error(`${filename}: ${String(error)}`);
src/cli-util.js:64:    logger.error(String(error));
src/cli-util.js:68:    logger.error(`${filename}: ${error.message}`);
src/cli-util.js:70:    logger.error(filename + ": " + (error.stack || error));
src/cli-util.js:80:    console.log(path.relative(process.cwd(), configFile));
src/cli-util.js:87:  // Don't use `console.log` here since it adds an extra newline at the end.
src/cli-util.js:88:  process.stdout.write(result.formatted);
src/cli-util.js:104:      console.log(filename);
src/cli-util.js:152:      logger.debug("'--no-config' option found, skip loading config file.");
src/cli-util.js:156:    logger.debug(
src/cli-util.js:166:    logger.debug("loaded options `" + JSON.stringify(options) + "`");
src/cli-util.js:169:    logger.error("Invalid configuration file: " + error.message);
src/cli-util.js:185:  logger.debug(
src/cli-util.js:224:    logger.error(error.toString());
src/cli-util.js:264:      logger.error(`Unable to read ${ignoreFilePath}: ` + readError.message);
src/cli-util.js:288:      logger.error(`No matching files. Patterns tried: ${patterns.join(" ")}`);
src/cli-util.js:298:    logger.error(
src/cli-util.js:308:    if (argv["write"] && process.stdout.isTTY) {
src/cli-util.js:309:      // Don't use `console.log` here since we need to replace this line.
src/cli-util.js:310:      process.stdout.write(filename);
src/cli-util.js:318:      process.stdout.write("\n");
src/cli-util.js:320:      logger.error(`Unable to read file: ${filename}\n${error.message}`);
src/cli-util.js:342:      process.stdout.write("\n");
src/cli-util.js:349:      if (process.stdout.isTTY) {
src/cli-util.js:351:        readline.clearLine(process.stdout, 0);
src/cli-util.js:352:        readline.cursorTo(process.stdout, 0, null);
src/cli-util.js:359:          console.log(`${chalk.grey(filename)} ${Date.now() - start}ms`);
src/cli-util.js:363:          console.log(filename);
src/cli-util.js:365:          console.log(`${filename} ${Date.now() - start}ms`);
src/cli-util.js:371:          logger.error(`Unable to write file: ${filename}\n${error.message}`);
src/cli-util.js:378:        console.log(output);
src/cli-util.js:508:    logger.warn(
src/cli-util.js:515:  logger.warn(`Unknown option name "${optionName}"`);
src/cli-util.js:601:    options.warning === false ? () => {} : logger.warn.bind(logger);
src/cli-util.js:664:      logger.error(error.message);
src/parser-typescript.js:44:    // Override logger function with noop,
src/parser-typescript.js:46:    loggerFn: () => {}

~~~

#### 2. bash

~~~
cat tests_integration/runPrettier.js tests_integration/__tests__/loglevel.js tests_integration/__tests__/write.js tests_integration/__tests__/__snapshots__/write.js.snap; grep -rn -i "loglevel" --include=*.js --include=*.md --include=*.snap . --exclude-dir=node_modules --exclude-dir=dist | grep -v "^./website/versioned" | head -60
~~~

**Result 2**

~~~
exit code 0, 0.2s
"use strict";

const fs = require("fs");
const path = require("path");
const stripAnsi = require("strip-ansi");
const ENV_LOG_LEVEL = require("../src/cli-logger").ENV_LOG_LEVEL;

const isProduction = process.env.NODE_ENV === "production";
const prettierCli = isProduction ? "../dist/bin/prettier" : "../bin/prettier";
const thirdParty = isProduction ? "../dist/third-party" : "../src/third-party";

function runPrettier(dir, args, options) {
  args = args || [];
  options = options || {};

  let status;
  let stdout = "";
  let stderr = "";

  jest.spyOn(process, "exit").mockImplementation(exitCode => {
    if (status === undefined) {
      status = exitCode || 0;
    }
  });

  jest
    .spyOn(process.stdout, "write")
    .mockImplementation(text => appendStdout(text));

  jest
    .spyOn(process.stderr, "write")
    .mockImplementation(text => appendStderr(text));

  jest
    .spyOn(console, "log")
    .mockImplementation(text => appendStdout(text + "\n"));

  jest
    .spyOn(console, "warn")
    .mockImplementation(text => appendStderr(text + "\n"));

  jest
    .spyOn(console, "error")
    .mockImplementation(text => appendStderr(text + "\n"));

  jest.spyOn(Date, "now").mockImplementation(() => 0);

  const write = [];

  jest.spyOn(fs, "writeFileSync").mockImplementation((filename, content) => {
    write.push({ filename, content });
  });

  const originalCwd = process.cwd();
  const originalArgv = process.argv;
  const originalExitCode = process.exitCode;
  const originalStdinIsTTY = process.stdin.isTTY;
  const originalStdoutIsTTY = process.stdout.isTTY;
  const originalEnvLogLevel = process.env[ENV_LOG_LEVEL];

  process.chdir(normalizeDir(dir));
  process.stdin.isTTY = !!options.isTTY;
  process.stdout.isTTY = !!options.stdoutIsTTY;
  process.argv = ["path/to/node", "path/to/prettier/bin"].concat(args);

  jest.resetModules();

  // We cannot use `jest.setMock("get-stream", impl)` here, because in the
  // production build everything is bundled into one file so there is no
  // "get-stream" module to mock.
  jest.spyOn(require(thirdParty), "getStream").mockImplementation(() => ({
    then: handler => handler(options.input || "")
  }));
  jest
    .spyOn(require(thirdParty), "cosmiconfig")
    .mockImplementation((moduleName, options) =>
      require("cosmiconfig")(
        moduleName,
        Object.assign({}, options, { stopDir: __dirname })
      )
    );

  try {
    require(prettierCli);
    status = (status === undefined ? process.exitCode : status) || 0;
  } catch (error) {
    status = 1;
    stderr += error.message;
  } finally {
    process.chdir(originalCwd);
    process.argv = originalArgv;
    process.exitCode = originalExitCode;
    process.stdin.isTTY = originalStdinIsTTY;
    process.stdout.isTTY = originalStdoutIsTTY;
    process.env[ENV_LOG_LEVEL] = originalEnvLogLevel;
    jest.restoreAllMocks();
  }

  const result = { status, stdout, stderr, write };

  const testResult = testOptions => {
    testOptions = testOptions || {};

    Object.keys(result).forEach(name => {
      test(`(${name})`, () => {
        const value =
          typeof result[name] === "string"
            ? stripAnsi(result[name])
            : result[name];
        if (name in testOptions) {
          if (name === "status" && testOptions[name] === "non-zero") {
            expect(value).not.toEqual(0);
          } else {
            expect(value).toEqual(testOptions[name]);
          }
        } else {
          expect(value).toMatchSnapshot();
        }
      });
    });

    return result;
  };

  return Object.assign({ test: testResult }, result);

  function appendStdout(text) {
    if (status === undefined) {
      stdout += text;
    }
  }
  function appendStderr(text) {
    if (status === undefined) {
      stderr += text;
    }
  }
}

function normalizeDir(dir) {
  const isRelative = dir[0] !== "/";
  return isRelative ? path.resolve(__dirname, dir) : dir;
}

module.exports = runPrettier;
"use strict";

const runPrettier = require("../runPrettier");

test("do not show logs with --loglevel silent", () => {
  runPrettierWithLogLevel("silent", null);
});

test("do not show warnings with --loglevel error", () => {
  runPrettierWithLogLevel("error", ["[error]"]);
});

test("show errors and warnings with --loglevel warn", () => {
  runPrettierWithLogLevel("warn", ["[error]", "[warn]"]);
});

test("show all logs with --loglevel debug", () => {
  runPrettierWithLogLevel("debug", ["[error]", "[warn]", "[debug]"]);
});

function runPrettierWithLogLevel(logLevel, patterns) {
  const result = runPrettier("cli/loglevel", [
    "--loglevel",
    logLevel,
    "--unknown-option",
    "--parser",
    "unknown-parser",
    "not-found.js"
  ]);

  expect(result).not.toEqual(0);

  if (patterns) {
    patterns.forEach(pattern => {
      expect(result.stderr).toMatch(pattern);
    });
  } else {
    expect(result.stderr).toMatch(/^\s*$/);
  }
}
"use strict";

const runPrettier = require("../runPrettier");

describe("write file with --write + unformatted file", () => {
  runPrettier("cli/write", ["--write", "unformatted.js"]).test({
    status: 0
  });
});

describe("do not write file with --write + formatted file", () => {
  runPrettier("cli/write", ["--write", "formatted.js"]).test({
    write: [],
    status: 0
  });
});

describe("do not write file with --write + invalid file", () => {
  runPrettier("cli/write", ["--write", "invalid.js"]).test({
    write: [],
    status: "non-zero"
  });
});
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`do not write file with --write + formatted file (stderr) 1`] = `""`;

exports[`do not write file with --write + formatted file (stdout) 1`] = `
"formatted.js 0ms
"
`;

exports[`do not write file with --write + invalid file (stderr) 1`] = `
"[error] invalid.js: SyntaxError: Unexpected token, expected \\";\\" (1:6)
[error] > 1 | this is invalid!
[error]     |      ^
"
`;

exports[`do not write file with --write + invalid file (stdout) 1`] = `
"
"
`;

exports[`write file with --write + unformatted file (stderr) 1`] = `""`;

exports[`write file with --write + unformatted file (stdout) 1`] = `
"unformatted.js 0ms
"
`;

exports[`write file with --write + unformatted file (write) 1`] = `
Array [
  Object {
    "content": "var x = 1;
",
    "filename": "unformatted.js",
  },
]
`;
./src/cli-logger.js:21:  const logLevel = process.env[ENV_LOG_LEVEL];
./src/cli-logger.js:23:  switch (logLevel) {
./src/cli.js:15:    rawArgv["loglevel"] || constant.detailedOptionMap["loglevel"].default;
./src/cli-constant.js:214:  loglevel: {
./tests_integration/runPrettier.js:59:  const originalEnvLogLevel = process.env[ENV_LOG_LEVEL];
./tests_integration/runPrettier.js:95:    process.env[ENV_LOG_LEVEL] = originalEnvLogLevel;
./tests_integration/__tests__/__snapshots__/early-exit.js.snap:189:exports[`show detailed usage with --help loglevel (stderr) 1`] = `""`;
./tests_integration/__tests__/__snapshots__/early-exit.js.snap:191:exports[`show detailed usage with --help loglevel (stdout) 1`] = `
./tests_integration/__tests__/__snapshots__/early-exit.js.snap:192:"--loglevel <silent|error|warn|debug>
./tests_integration/__tests__/__snapshots__/early-exit.js.snap:207:exports[`show detailed usage with --help loglevel (write) 1`] = `Array []`;
./tests_integration/__tests__/__snapshots__/early-exit.js.snap:577:  --loglevel <silent|error|warn|debug>
./tests_integration/__tests__/__snapshots__/early-exit.js.snap:716:  --loglevel <silent|error|warn|debug>
./tests_integration/__tests__/loglevel.js:5:test("do not show logs with --loglevel silent", () => {
./tests_integration/__tests__/loglevel.js:6:  runPrettierWithLogLevel("silent", null);
./tests_integration/__tests__/loglevel.js:9:test("do not show warnings with --loglevel error", () => {
./tests_integration/__tests__/loglevel.js:10:  runPrettierWithLogLevel("error", ["[error]"]);
./tests_integration/__tests__/loglevel.js:13:test("show errors and warnings with --loglevel warn", () => {
./tests_integration/__tests__/loglevel.js:14:  runPrettierWithLogLevel("warn", ["[error]", "[warn]"]);
./tests_integration/__tests__/loglevel.js:17:test("show all logs with --loglevel debug", () => {
./tests_integration/__tests__/loglevel.js:18:  runPrettierWithLogLevel("debug", ["[error]", "[warn]", "[debug]"]);
./tests_integration/__tests__/loglevel.js:21:function runPrettierWithLogLevel(logLevel, patterns) {
./tests_integration/__tests__/loglevel.js:22:  const result = runPrettier("cli/loglevel", [
./tests_integration/__tests__/loglevel.js:23:    "--loglevel",
./tests_integration/__tests__/loglevel.js:24:    logLevel,

~~~

#### 3. bash

~~~
cat src/cli-logger.js src/cli.js; sed -n 45,110p src/cli-util.js; sed -n 205,390p src/cli-util.js; sed -n 195,235p src/cli-constant.js; sed -n 185,210p tests_integration/__tests__/__snapshots__/early-exit.js.snap; grep -n -B3 -A14 -i "write\|list-different" docs/cli.md; ls tests_integration/cli/write tests_integration/cli/list-different; cat tests_integration/__tests__/list-different.js tests_integration/__tests__/__snapshots__/list-different.js.snap; grep -rn '"--write"\|"-l"' tests_integration/__tests__/*.js; grep -n '^    "chalk\|^    "readline' package.json; git log --oneline -- src/cli-logger.js
~~~

**Result 3**

~~~
exit code 0, 0.3s
"use strict";

const ENV_LOG_LEVEL = "PRETTIER_LOG_LEVEL";

const chalk = require("chalk");

const warn = createLogger("warn", "yellow");
const error = createLogger("error", "red");
const debug = createLogger("debug", "blue");

function createLogger(loggerName, color) {
  const prefix = `[${chalk[color](loggerName)}] `;
  return function(message) {
    if (shouldLog(loggerName)) {
      console.error(message.replace(/^/gm, prefix).replace(/[\t ]+$/gm, ""));
    }
  };
}

function shouldLog(loggerName) {
  const logLevel = process.env[ENV_LOG_LEVEL];

  switch (logLevel) {
    case "silent":
      return false;
    default:
      return true;
    case "debug":
      if (loggerName === "debug") {
        return true;
      }
    // fall through
    case "warn":
      if (loggerName === "warn") {
        return true;
      }
    // fall through
    case "error":
      return loggerName === "error";
  }
}

module.exports = {
  warn,
  error,
  debug,
  ENV_LOG_LEVEL
};
"use strict";

const minimist = require("minimist");

const prettier = eval("require")("../index");
const constant = require("./cli-constant");
const util = require("./cli-util");
const validator = require("./cli-validator");
const logger = require("./cli-logger");

function run(args) {
  const rawArgv = minimist(args, constant.minimistOptions);

  process.env[logger.ENV_LOG_LEVEL] =
    rawArgv["loglevel"] || constant.detailedOptionMap["loglevel"].default;

  const argv = util.normalizeConfig("cli", rawArgv);

  logger.debug(`normalized argv: ${JSON.stringify(argv)}`);

  argv.__args = args;
  argv.__filePatterns = argv["_"];

  validator.validateArgv(argv);

  if (argv["version"]) {
    console.log(prettier.version);
    process.exit(0);
  }

  if (argv["help"] !== undefined) {
    console.log(
      typeof argv["help"] === "string" && argv["help"] !== ""
        ? util.createDetailedUsage(argv["help"])
        : util.createUsage()
    );
    process.exit(0);
  }

  if (argv["support-info"]) {
    console.log(
      prettier.format(JSON.stringify(prettier.getSupportInfo()), {
        parser: "json"
      })
    );
    process.exit(0);
  }

  const hasFilePatterns = argv.__filePatterns.length !== 0;
  const useStdin = argv["stdin"] || (!hasFilePatterns && !process.stdin.isTTY);

  if (argv["find-config-path"]) {
    util.logResolvedConfigPathOrDie(argv["find-config-path"]);
  } else if (useStdin) {
    util.formatStdin(argv);
  } else if (hasFilePatterns) {
    util.formatFiles(argv);
  } else {
    console.log(util.createUsage());
    process.exit(1);
  }
}

module.exports = {
  run
};
function diff(a, b) {
  return require("diff").createTwoFilesPatch("", "", a, b, "", "", {
    context: 2
  });
}

function handleError(filename, error) {
  const isParseError = Boolean(error && error.loc);
  const isValidationError = /Validation Error/.test(error && error.message);

  // For parse errors and validation errors, we only want to show the error
  // message formatted in a nice way. `String(error)` takes care of that. Other
  // (unexpected) errors are passed as-is as a separate argument to
  // `console.error`. That includes the stack trace (if any), and shows a nice
  // `util.inspect` of throws things that aren't `Error` objects. (The Flow
  // parser has mistakenly thrown arrays sometimes.)
  if (isParseError) {
    logger.error(`${filename}: ${String(error)}`);
  } else if (isValidationError || error instanceof errors.ConfigError) {
    logger.error(String(error));
    // If validation fails for one file, it will fail for all of them.
    process.exit(1);
  } else if (error instanceof errors.DebugError) {
    logger.error(`${filename}: ${error.message}`);
  } else {
    logger.error(filename + ": " + (error.stack || error));
  }

  // Don't exit the process if one file failed
  process.exitCode = 2;
}

function logResolvedConfigPathOrDie(filePath) {
  const configFile = resolver.resolveConfigFile.sync(filePath);
  if (configFile) {
    console.log(path.relative(process.cwd(), configFile));
  } else {
    process.exit(1);
  }
}

function writeOutput(result, options) {
  // Don't use `console.log` here since it adds an extra newline at the end.
  process.stdout.write(result.formatted);

  if (options.cursorOffset >= 0) {
    process.stderr.write(result.cursorOffset + "\n");
  }
}

function listDifferent(argv, input, options, filename) {
  if (!argv["list-different"]) {
    return;
  }

  options = Object.assign({}, options, { filepath: filename });

  if (!prettier.check(input, options)) {
    if (!argv["write"]) {
      console.log(filename);
    }
    process.exitCode = 1;
  }

  return true;
}
          )
        })
      ),
      { warning: false }
    )
  );
}

function applyConfigPrecedence(argv, options) {
  try {
    switch (argv["config-precedence"]) {
      case "cli-override":
        return parseArgsToOptions(argv, options);
      case "file-override":
        return Object.assign({}, parseArgsToOptions(argv), options);
      case "prefer-file":
        return options || parseArgsToOptions(argv);
    }
  } catch (error) {
    logger.error(error.toString());
    process.exit(2);
  }
}

function formatStdin(argv) {
  const filepath = argv["stdin-filepath"]
    ? path.resolve(process.cwd(), argv["stdin-filepath"])
    : process.cwd();

  const ignorer = createIgnorer(argv);
  const relativeFilepath = path.relative(process.cwd(), filepath);

  if (relativeFilepath && ignorer.filter([relativeFilepath]).length === 0) {
    return;
  }

  thirdParty.getStream(process.stdin).then(input => {
    const options = getOptionsForFile(argv, filepath);

    if (listDifferent(argv, input, options, "(stdin)")) {
      return;
    }

    try {
      writeOutput(format(argv, input, options), options);
    } catch (error) {
      handleError("stdin", error);
    }
  });
}

function createIgnorer(argv) {
  const ignoreFilePath = path.resolve(argv["ignore-path"]);
  let ignoreText = "";

  try {
    ignoreText = fs.readFileSync(ignoreFile
...[1547 characters omitted]...
t;
    try {
      input = fs.readFileSync(filename, "utf8");
    } catch (error) {
      // Add newline to split errors from filename line.
      process.stdout.write("\n");

      logger.error(`Unable to read file: ${filename}\n${error.message}`);
      // Don't exit the process if one file failed
      process.exitCode = 2;
      return;
    }

    listDifferent(argv, input, options, filename);

    const start = Date.now();

    let result;
    let output;

    try {
      result = format(
        argv,
        input,
        Object.assign({}, options, { filepath: filename })
      );
      output = result.formatted;
    } catch (error) {
      // Add newline to split errors from filename line.
      process.stdout.write("\n");

      handleError(filename, error);
      return;
    }

    if (argv["write"]) {
      if (process.stdout.isTTY) {
        // Remove previously printed filename to log it with duration.
        readline.clearLine(process.stdout, 0);
        readline.cursorTo(process.stdout, 0, null);
      }

      // Don't write the file if it won't change in order not to invalidate
      // mtime based caches.
      if (output === input) {
        if (!argv["list-different"]) {
          console.log(`${chalk.grey(filename)} ${Date.now() - start}ms`);
        }
      } else {
        if (argv["list-different"]) {
          console.log(filename);
        } else {
          console.log(`${filename} ${Date.now() - start}ms`);
        }

        try {
          fs.writeFileSync(filename, output, "utf8");
        } catch (error) {
          logger.error(`Unable to write file: ${filename}\n${error.message}`);
          // Don't exit the process if one file failed
          process.exitCode = 2;
        }
      }
    } else if (argv["debug-check"]) {
      if (output) {
        console.log(output);
      } else {
        process.exitCode = 2;
      }
    } else if (!argv["list-different"]) {
      writeOutput(result, options);
    }
  });
}

function getOptionsWithOpposites(options) {
  // Add --no-foo after --foo.
  const optionsWithOpposites = options.map(option => [
    type: "boolean",
    forwardToApi: true,
    description: dedent(`
      Insert @format pragma into file's first docblock comment.
    `)
  },
  "jsx-bracket-same-line": {
    type: "boolean",
    category: CATEGORY_FORMAT,
    forwardToApi: true,
    description: "Put > on the last line instead of at a new line."
  },
  "list-different": {
    type: "boolean",
    category: CATEGORY_OUTPUT,
    alias: "l",
    description:
      "Print the names of files that are different from Prettier's formatting."
  },
  loglevel: {
    type: "choice",
    description: "What level of logs to report.",
    default: "warn",
    choices: ["silent", "error", "warn", "debug"]
  },
  parser: {
    type: "choice",
    category: CATEGORY_FORMAT,
    forwardToApi: true,
    exception: value => typeof value === "string", // Allow path to a parser module.
    choices: [
      "flow",
      "babylon",
      "typescript",
      "css",
      { value: "postcss", deprecated: true, redirect: "css" },
      "less",
      "scss",
      "json",
      "graphql",
      "markdown"
`;

exports[`show detailed usage with --help list-different (write) 1`] = `Array []`;

exports[`show detailed usage with --help loglevel (stderr) 1`] = `""`;

exports[`show detailed usage with --help loglevel (stdout) 1`] = `
"--loglevel <silent|error|warn|debug>

  What level of logs to report.

Valid options:

  silent
  error
  warn
  debug

Default: warn
"
`;

exports[`show detailed usage with --help loglevel (write) 1`] = `Array []`;

exports[`show detailed usage with --help no-bracket-spacing (stderr) 1`] = `""`;

5-
6-Run Prettier through the CLI with this script. Run it without any arguments to see the [options](options.md).
7-
8:To format a file in-place, use `--write`. You may want to consider committing your code before doing that, just in case.
9-
10-```bash
11-prettier [opts] [filename ...]
12-```
13-
14-In practice, this may look something like:
15-
16-```bash
17:prettier --single-quote --trailing-comma es5 --write "{app,__{tests,mocks}__}/**/*.js"
18-```
19-
20-Don't forget the quotes around the globs! The quotes make sure that Prettier expands the globs rather than your shell, for cross-platform usage. The [glob syntax from the glob module](https://github.com/isaacs/node-glob/blob/master/README.md#glob-primer) is used.
21-
22-Prettier CLI will ignore files located in `node_modules` directory. To opt-out from this behavior use `--with-node-modules` flag.
23-
24-## `--debug-check`
25-
26:If you're worried that Prettier will change the correctness of your code, add `--debug-check` to the command. This will cause Prettier to print an error message if it detects that code correctness might have changed. Note that `--write` cannot be used with `--debug-check`.
27-
28-## `--find-config-path` and `--config`
29-
30-If you are repeatedly formatting individual files with `prettier`, you will incur a small performance cost when prettier attempts to look up a [configuration file](configuration.md). In order to skip this, you may ask prettier to find the config file once, and re-use it later on.
31-
32-```bash
33-prettier --find-config-path ./my/file.js
34-./my/.prettierrc
35-```
36-
37-This will provide you with a path to the configuration file, which you can pass to `--config`:
38-
39-```bash
40:prettier --config ./my/.prettierrc --write ./my/file.js
41-```
42-
43-You can also use `--config` if your configuration file lives somewhere where prettier cannot find it, such as a `config/` directory.
44-
45-If you don't have a configuration file, or want to ignore it if it does exist, you can pass `--no-config` instead.
46-
47-## `--ignore-path`
48-
49-Path to a file containing patterns that describe files to ignore. By default, prettier looks for `./.prettierignore`.
50-
51-## `--require-pragma`
52-
53-Require a special comment, called a pragma, to be present in the file's first docblock comment in order for prettier to format it.
54-
--
64-
65-Insert a `@format` pragma to the top of formatted files when pragma is absent. Works well when used in tandem with `--require-pragma`.
66-
67:## `--list-different`
68-
69:Another useful flag is `--list-different` (or `-l`) which prints the filenames of files that are different from Prettier formatting. If there are differences the script errors out, which is useful in a CI scenario.
70-
71-```bash
72:prettier --single-quote --list-different "src/**/*.js"
73-```
74-
75-## `--no-config`
76-
77-Do not look for a configuration file. The default settings will be used.
78-
79-## `--config-precedence`
80-
81-Defines how config file should be evaluated in combination of CLI options.
82-
83-**cli-override (default)**
84-
85-CLI options take precedence over config file
86-
--
102-
103-Prettier CLI will ignore files located in `node_modules` directory. To opt-out from this behavior use `--with-node-modules` flag.
104-
105:## `--write`
106-
107:This rewrites all processed files in place. This is comparable to the `eslint --fix` workflow.
/usr/bin/ls: cannot access 'tests_integration/cli/list-different': No such file or directory
tests_integration/cli/write:
formatted.js
invalid.js
unformatted.js
"use strict";

const runPrettier = require("../runPrettier");

describe("checks stdin with --list-different", () => {
  runPrettier("cli/with-shebang", ["--list-different"], {
    input: "0"
  }).test({
    stdout: "(stdin)\n",
    stderr: "",
    status: "non-zero"
  });
});
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`checks stdin with --list-different (write) 1`] = `Array []`;
tests_integration/__tests__/early-exit.js:54:  runPrettier("cli", ["--write", "--debug-check"]).test({
tests_integration/__tests__/ignore-absolute-path.js:11:    "-l"
tests_integration/__tests__/ignore-path.js:10:    "-l"
tests_integration/__tests__/ignore-path.js:17:  runPrettier("cli/ignore-path", ["**/*.js", "-l"]).test({
tests_integration/__tests__/ignore-relative-path.js:14:    "-l"
tests_integration/__tests__/multiple-patterns.js:11:    "-l"
tests_integration/__tests__/multiple-patterns.js:21:    "-l"
tests_integration/__tests__/multiple-patterns.js:31:    "-l"
tests_integration/__tests__/multiple-patterns.js:38:  runPrettier("cli/multiple-patterns", ["**/*.js", "!directory/**", "-l"]).test(
tests_integration/__tests__/multiple-patterns.js:49:    "-l"
tests_integration/__tests__/multiple-patterns.js:59:    "-l",
tests_integration/__tests__/multiple-patterns.js:76:    "-l"
tests_integration/__tests__/piped-output.js:8:    ["--write", "--list-different", "--no-color", "unformatted.js"],
tests_integration/__tests__/piped-output.js:16:    ["--write", "--list-different", "--no-color", "unformatted.js"],
tests_integration/__tests__/piped-output.js:29:    ["--write", "--list-different", "--no-color", "formatted.js"],
tests_integration/__tests__/piped-output.js:37:    ["--write", "--list-different", "--no-color", "formatted.js"],
tests_integration/__tests__/skip-folders.js:8:  runPrettier("cli/skip-folders", ["**/*", "-l"]).test({
tests_integration/__tests__/skip-folders.js:20:    "-l"
tests_integration/__tests__/with-node-modules.js:8:  runPrettier("cli/with-node-modules", ["**/*.js", "-l"]).test({
tests_integration/__tests__/with-node-modules.js:14:  runPrettier("cli/with-node-modules", ["./**/*.js", "-l"]).test({
tests_integration/__tests__/with-node-modules.js:22:    "-l",
tests_integration/__tests__/with-node-modules.js:34:    "-l"
tests_integration/__tests__/with-node-modules.js:45:    "-l",
tests_integration/__tests__/write.js:6:  runPrettier("cli/write", ["--write", "unformatted.js"]).test({
tests_integration/__tests__/write.js:12:  runPrettier("cli/write", ["--write", "formatted.js"]).test({
tests_integration/__tests__/write.js:19:  runPrettier("cli/write", ["--write", "invalid.js"]).test({
20:    "chalk": "2.1.0",
2ef879f2 feat(cli): add `--loglevel` option (#2992)

~~~

**Assistant**

~~~
Filenames printed during `--write` bypass `cli-logger`. I'll add the tests first, starting with a look at the TTY tests.
~~~

#### 4. bash

~~~
cat tests_integration/__tests__/piped-output.js tests_integration/__tests__/__snapshots__/piped-output.js.snap; sed -n 270,330p src/cli-util.js; sed -n 85,125p docs/cli.md; ls tests_integration/cli/loglevel; head -20 CHANGELOG.md
~~~

**Result 4**

~~~
exit code 0, 0.3s
"use strict";

const runPrettier = require("../runPrettier");

describe("output with --list-different + unformatted differs when piped", () => {
  const result0 = runPrettier(
    "cli/write",
    ["--write", "--list-different", "--no-color", "unformatted.js"],
    { stdoutIsTTY: true }
  ).test({
    status: 1
  });

  const result1 = runPrettier(
    "cli/write",
    ["--write", "--list-different", "--no-color", "unformatted.js"],
    { stdoutIsTTY: false }
  ).test({
    status: 1
  });

  expect(result0.stdout.length).toBeGreaterThan(result1.stdout.length);
  expect(result0.write).toEqual(result1.write);
});

describe("no file diffs with --list-different + formatted file", () => {
  const result0 = runPrettier(
    "cli/write",
    ["--write", "--list-different", "--no-color", "formatted.js"],
    { stdoutIsTTY: true }
  ).test({
    status: 0
  });

  const result1 = runPrettier(
    "cli/write",
    ["--write", "--list-different", "--no-color", "formatted.js"],
    { stdoutIsTTY: false }
  ).test({
    status: 0
  });

  expect(result0.stdout).not.toEqual(result1.stdout);
  expect(result0.stdout.length).toBeGreaterThan(result1.stdout.length);
  expect(result0.write).toEqual(result1.write);
});
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`no file diffs with --list-different + formatted file (stderr) 1`] = `""`;

exports[`no file diffs with --list-different + formatted file (stderr) 2`] = `""`;

exports[`no file diffs with --list-different + formatted file (stdout) 1`] = `"formatted.js"`;

exports[`no file diffs with --list-different + formatted file (stdout) 2`] = `""`;

exports[`no file diffs with --list-different + formatted file (write) 1`] = `Array []`;

exports[`no file diffs with --list-different + formatted file (write) 2`] = `Array []`;

exports[`output with --list-different + unformatted differs when piped (stderr) 1`] = `""`;

exports[`output with --list-different + unformatted differs when piped (stderr) 2`] = `""`;

exports[`output with --list-different + unformatted differs when piped (stdout) 1`] = `
"unformatted.jsunformatted.js
"
`;

exports[`output with --list-different + unformatted differs when piped (stdout) 2`] = `
"unformatted.js
"
`;

exports[`output with --list-different + unformatted differs when piped (write) 1`] = `
Array [
  Object {
    "content": "var x = 1;
",
    "filename": "unformatted.js",
  },
]
`;

exports[`output with --list-different + unformatted differs when piped (write) 2`] = `
Array [
  Object {
    "content": "var x = 1;
",
    "filename": "unformatted.js",
  },
]
`;
}

function eachFilename(argv, patterns, callback) {
  const ignoreNodeModules = argv["with-node-modules"] === false;
  // The ignorer will be used to filter file paths after the glob is checked,
  // before any files are actually read
  const ignorer = createIgnorer(argv);

  if (ignoreNodeModules) {
    patterns = patterns.concat(["!**/node_modules/**", "!./node_modules/**"]);
  }

  try {
    const filePaths = globby
      .sync(patterns, { dot: true, nodir: true })
      .map(filePath => path.relative(process.cwd(), filePath));

    if (filePaths.length === 0) {
      logger.error(`No matching files. Patterns tried: ${patterns.join(" ")}`);
      process.exitCode = 2;
      return;
    }
    ignorer
      .filter(filePaths)
      .forEach(filePath =>
        callback(filePath, getOptionsForFile(argv, filePath))
      );
  } catch (error) {
    logger.error(
      `Unable to expand glob patterns: ${patterns.join(" ")}\n${error.message}`
    );
    // Don't exit the process if one pattern failed
    process.exitCode = 2;
  }
}

function formatFiles(argv) {
  eachFilename(argv, argv.__filePatterns, (filename, options) => {
    if (argv["write"] && process.stdout.isTTY) {
      // Don't use `console.log` here since we need to replace this line.
      process.stdout.write(filename);
    }

    let input;
    try {
      input = fs.readFileSync(filename, "utf8");
    } catch (error) {
      // Add newline to split errors from filename line.
      process.stdout.write("\n");

      logger.error(`Unable to read file: ${filename}\n${error.message}`);
      // Don't exit the process if one file failed
      process.exitCode = 2;
      return;
    }

    listDifferent(argv, input, options, filename);

    const start = Date.now();

    let result;
CLI options take precedence over config file

**file-override**

Config file take precedence over CLI options

**prefer-file**

If a config file is found will evaluate it and ignore other CLI options. If no config file is found CLI options will evaluate as normal.

This option adds support to editor integrations where users define their default configuration but want to respect project specific configuration.

## `--no-editorconfig`

Don't take .editorconfig into account when parsing configuration. See the [`prettier.resolveConfig` docs](./api.md) for details.

## `--with-node-modules`

Prettier CLI will ignore files located in `node_modules` directory. To opt-out from this behavior use `--with-node-modules` flag.

## `--write`

This rewrites all processed files in place. This is comparable to the `eslint --fix` workflow.
# 1.9.2

[link](https://github.com/prettier/prettier/compare/1.9.1...1.9.2)

* Fixed trailing comma not being printed in function calls if the last arg was an arrow (#3428 by duailibe)
* Ignore whitespace after the `/**` in docblocks (#3430 by duailibe)
* Fixed a bug where `get` and `set` class properties arrows would print an unnecessary semicolon with `--no-semi` (#3434 by duailibe)
* Fixed a bug for missing `.editorconfig` files (#3439 by josephfrazier)
* Fix comments being moved in class methods and object properties with the babylon parser (#3441 by duailibe)
* Better printing of member chains with a TSNonNullExpression (`!` character) (#3442 by duailibe)
* Fix missing commas in object properties when a `pretter-ignore` comment is present (#3448 by duailibe)
* Fix printing union types inside a function param type (#3446 by duailibe)
* Fix closing parens on multi-line intersection/union type (#3436 by josephfrazier)
* Don't break single argument destructuring arguments (for arrays and with simple default values) (#3443 by duailibe)

# 1.9.1

[link](https://github.com/prettier/prettier/compare/1.9.0...1.9.1)

* Fixed a bug of comments with JSX fragments being duplicated in output (#3398 by duailibe)

~~~

#### 5. edit

~~~
{
 "path": "tests_integration/__tests__/loglevel.js",
 "old": "function runPrettierWithLogLevel(",
 "new": "[\"silent\", \"error\"].forEach(logLevel => {\n  [false, true].forEach(stdoutIsTTY => {\n    const suffix = `--loglevel ${logLevel} (stdout.isTTY: ${stdoutIsTTY})`;\n\n    describe(`--write does not log filenames with ${suffix}`, () => {\n      runPrettier(\n        \"cli/write\",\n        [\"--loglevel\", logLevel, \"--write\", \"unformatted.js\"],\n        { stdoutIsTTY }\n      ).test({\n        stdout: \"\",\n        stderr: \"\",\n        status: 0,\n        write: [{ filename: \"unformatted.js\", content: \"var x = 1;\\n\" }]\n      });\n\n      runPrettier(\n        \"cli/write\",\n        [\"--loglevel\", logLevel, \"--write\", \"formatted.js\"],\n        { stdoutIsTTY }\n      ).test({ stdout: \"\", stderr: \"\", status: 0, write: [] });\n    });\n\n    test(`--write --list-different does not log filenames with ${suffix}`, () => {\n      const result = runPrettier(\n        \"cli/write\",\n        [\"--loglevel\", logLevel, \"--write\", \"-l\", \"unformatted.js\"],\n        { stdoutIsTTY }\n      );\n      expect(result.stdout).toBe(\"\");\n      expect(result.status).toBe(1);\n      expect(result.write).toHaveLength(1);\n    });\n\n    test(`--write does not print a blank line for invalid files with ${suffix}`, () => {\n      const result = runPrettier(\n        \"cli/write\",\n        [\"--loglevel\", logLevel, \"--write\", \"invalid.js\"],\n        { stdoutIsTTY }\n      );\n      expect(result.stdout).toBe(\"\");\n      expect(result.stderr).toMatch(\n        logLevel === \"silent\" ? /^$/ : /invalid\\.js: SyntaxError/\n      );\n      expect(result.status).toBe(2);\n    });\n  });\n});\n\n[\"warn\", \"debug\"].forEach(logLevel => {\n  test(`--write logs filenames with --loglevel ${logLevel}`, () => {\n    const result = runPrettier(\"cli/write\", [\n      \"--loglevel\",\n      logLevel,\n      \"--write\",\n      \"unformatted.js\"\n    ]);\n    expect(result.stdout).toBe(\"unformatted.js 0ms\\n\");\n    expect(result.write).toHaveLength(1);\n  });\n});\n\ntest(\"--loglevel silent does not hide formatted output\", () => {\n  const result = runPrettier(\"cli/write\", [\n    \"--loglevel\",\n    \"silent\",\n    \"unformatted.js\"\n  ]);\n  expect(result.stdout).toBe(\"var x = 1;\\n\");\n});\n\nfunction runPrettierWithLogLevel("
}
~~~

**Result 5**

~~~
Edited tests_integration/__tests__/loglevel.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
sleep 1; npx jest tests_integration/__tests__/loglevel.js 2>&1 | grep -E "✓|✕|^Tests|rror" | head -80
~~~

**Result 6**

~~~
exit code 0, 6.4s
  ✓ do not show logs with --loglevel silent (19ms)
  ✓ do not show warnings with --loglevel error (18ms)
  ✓ show errors and warnings with --loglevel warn (28ms)
  ✓ show all logs with --loglevel debug (19ms)
  ✕ --write --list-different does not log filenames with --loglevel silent (stdout.isTTY: false) (30ms)
  ✕ --write does not print a blank line for invalid files with --loglevel silent (stdout.isTTY: false) (28ms)
  ✕ --write --list-different does not log filenames with --loglevel silent (stdout.isTTY: true) (19ms)
  ✕ --write does not print a blank line for invalid files with --loglevel silent (stdout.isTTY: true) (14ms)
  ✕ --write --list-different does not log filenames with --loglevel error (stdout.isTTY: false) (20ms)
  ✕ --write does not print a blank line for invalid files with --loglevel error (stdout.isTTY: false) (16ms)
  ✕ --write --list-different does not log filenames with --loglevel error (stdout.isTTY: true) (30ms)
  ✕ --write does not print a blank line for invalid files with --loglevel error (stdout.isTTY: true) (42ms)
  ✓ --write logs filenames with --loglevel warn (14ms)
  ✓ --write logs filenames with --loglevel debug (12ms)
  ✓ --loglevel silent does not hide formatted output (10ms)
    ✓ (status) (2ms)
    ✕ (stdout) (4ms)
    ✓ (stderr) (1ms)
    ✓ (write) (1ms)
    ✓ (status) (2ms)
    ✕ (stdout) (2ms)
    ✓ (stderr)
    ✓ (write)
    ✓ (status) (1ms)
    ✕ (stdout) (1ms)
    ✓ (stderr)
    ✓ (write)
    ✓ (status)
    ✕ (stdout) (1ms)
    ✓ (stderr)
    ✓ (write)
  --write does not log filenames with --loglevel error (stdout.isTTY: false)
    ✓ (status) (1ms)
    ✕ (stdout) (1ms)
    ✓ (stderr)
    ✓ (write)
    ✓ (status) (1ms)
    ✕ (stdout) (1ms)
    ✓ (stderr)
    ✓ (write) (1ms)
  --write does not log filenames with --loglevel error (stdout.isTTY: true)
    ✓ (status) (1ms)
    ✕ (stdout) (1ms)
    ✓ (stderr)
    ✓ (write) (1ms)
    ✓ (status)
    ✕ (stdout)
    ✓ (stderr)
    ✓ (write) (1ms)
  ● --write does not log filenames with --loglevel error (stdout.isTTY: false) › (stdout)
  ● --write does not log filenames with --loglevel error (stdout.isTTY: false) › (stdout)
  ● --write --list-different does not log filenames with --loglevel error (stdout.isTTY: false)
  ● --write does not print a blank line for invalid files with --loglevel error (stdout.isTTY: false)
  ● --write does not log filenames with --loglevel error (stdout.isTTY: true) › (stdout)
  ● --write does not log filenames with --loglevel error (stdout.isTTY: true) › (stdout)
  ● --write --list-different does not log filenames with --loglevel error (stdout.isTTY: true)
  ● --write does not print a blank line for invalid files with --loglevel error (stdout.isTTY: true)
Tests:       16 failed, 31 passed, 47 total

~~~

**Assistant**

~~~
The failures are the expected ones, and the cases that must not change already pass. Now the fix: a `log` channel on stdout that goes through the same level check.
~~~

#### 7. edit

~~~
{
 "path": "src/cli-logger.js",
 "old": "function shouldLog(loggerName) {",
 "new": "// Informational messages (e.g. the names of written files). They go to stdout\n// without a prefix, and are shown whenever warnings are.\nfunction log(message, options) {\n  if (shouldLog(\"log\")) {\n    const newline = options && options.newline === false ? \"\" : \"\\n\";\n    process.stdout.write(message + newline);\n  }\n}\n\nfunction shouldLog(loggerName) {"
}
~~~

**Result 7**

~~~
Edited src/cli-logger.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "src/cli-logger.js",
 "old": "      if (loggerName === \"warn\") {",
 "new": "      if (loggerName === \"warn\" || loggerName === \"log\") {"
}
~~~

**Result 8**

~~~
Edited src/cli-logger.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "src/cli-logger.js",
 "old": "  debug,\n  ENV_LOG_LEVEL",
 "new": "  debug,\n  log,\n  shouldLog,\n  ENV_LOG_LEVEL"
}
~~~

**Result 9**

~~~
Edited src/cli-logger.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "src/cli-util.js",
 "old": "      // Don't use `console.log` here since we need to replace this line.\n      process.stdout.write(filename);",
 "new": "      // Don't add a newline here since we need to replace this line.\n      logger.log(filename, { newline: false });"
}
~~~

**Result 10**

~~~
Edited src/cli-util.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/cli-util.js",
 "old": "      process.stdout.write(\"\\n\");",
 "new": "      logger.log(\"\");",
 "replace_all": true
}
~~~

**Result 11**

~~~
Edited src/cli-util.js (2 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/cli-util.js",
 "old": "      if (process.stdout.isTTY) {\n        // Remove",
 "new": "      if (process.stdout.isTTY && logger.shouldLog(\"log\")) {\n        // Remove"
}
~~~

**Result 12**

~~~
Edited src/cli-util.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/cli-util.js",
 "old": "          console.log(`${chalk.grey(filename)} ${Date.now() - start}ms`);",
 "new": "          logger.log(`${chalk.grey(filename)} ${Date.now() - start}ms`);"
}
~~~

**Result 13**

~~~
Edited src/cli-util.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/cli-util.js",
 "old": "          console.log(filename);\n        } else {\n          console.log(`${filename} ${Date.now() - start}ms`);",
 "new": "          logger.log(filename);\n        } else {\n          logger.log(`${filename} ${Date.now() - start}ms`);"
}
~~~

**Result 14**

~~~
Edited src/cli-util.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "docs/cli.md",
 "old": "This rewrites all processed files in place. This is comparable to the `eslint --fix` workflow.",
 "new": "This rewrites all processed files in place. This is comparable to the `eslint --fix` workflow.\n\nThe name of each processed file is printed along with the time it took. Use `--loglevel error` to only print errors, or `--loglevel silent` to print nothing."
}
~~~

**Result 15**

~~~
Edited docs/cli.md (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "sleep 2; git diff src docs; npx jest 2>&1 | grep -vE \"^PASS|✓\" | tail -40; npx eslint src tests_integration/__tests__/loglevel.js | tail; mkdir -p /tmp/t && for l in silent error warn; do echo 'var x  = 1' > /tmp/t/a.js; echo \"== $l\"; script -qc \"node bin/prettier.js --loglevel $l --write /tmp/t/a.js\" /dev/null | cat -v; cat /tmp/t/a.js; done; git status --short",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
exit code 0, 46.7s
diff --git a/docs/cli.md b/docs/cli.md
index 16345cf8..e50a24ab 100644
--- a/docs/cli.md
+++ b/docs/cli.md
@@ -105,3 +105,5 @@ Prettier CLI will ignore files located in `node_modules` directory. To opt-out f
 ## `--write`

 This rewrites all processed files in place. This is comparable to the `eslint --fix` workflow.
+
+The name of each processed file is printed along with the time it took. Use `--loglevel error` to only print errors, or `--loglevel silent` to print nothing.
diff --git a/src/cli-logger.js b/src/cli-logger.js
index 5a390d23..71f6bb62 100644
--- a/src/cli-logger.js
+++ b/src/cli-logger.js
@@ -17,6 +17,15 @@ function createLogger(loggerName, color) {
   };
 }

+// Informational messages (e.g. the names of written files). They go to stdout
+// without a prefix, and are shown whenever warnings are.
+function log(message, options) {
+  if (shouldLog("log")) {
+    const newline = options && options.newline === false ? "" : "\n";
+    process.stdout.write(message + newline);
+  }
+}
+
 function shouldLog(loggerName) {
   const logLevel = process.env[ENV_LOG_LEVEL];

@@ -31,7 +40,7 @@ function shouldLog(loggerName) {
       }
     // fall through
     case "warn":
-      if (loggerName === "warn") {
+      if (loggerName === "warn" || loggerName === "log") {
         return true;
       }
     // fall through
@@ -44,5 +53,7 @@ module.exports = {
   warn,
   error,
   debug,
+  log,
+  shouldLog,
   ENV_LOG_LEVEL
 };
diff --git a/src/cli-util.js b/src/cli-util.js
index 27c0494d..d772aabe 100644
--- a/src/cli-util.js
+++ b/src/cli-util.js
@@ -306,8 +306,8 @@ function eachFilename(argv, patterns, callback) {
 function formatFiles(argv) {
   eachFilename(argv, argv.__filePatterns, (filename, options) => {
     if (argv["write"] && process.stdout.isTTY) {
-      // Don't use `console.log` here since we need to replace this line.
-      process.stdout.write(filename);
+      // Don't add a newline here since we need to replace this line.
+      logger.log(filename, { newline: false });
     }

     let input;
@@ -315,7 +315,7 @@ function formatFiles(argv) {
       input = fs.readFileSync(filename, "utf8");
     } catch (error) {
       // Add newline to split errors from filename line.
-      process.stdout.write("\n");
+      logger.log("");

       logger.error(`Unable to read file: ${filename}\n${error.message}`);
       // Don't exit the process if one file failed
@@ -339,14 +339,14 @@ function formatFiles(argv) {
       output = result.formatted;
     } catch (error) {
       // Add newline to split errors from filename line.
-      process.stdout.write("\n");
+      logger.log("");

       handleError(filename, error);
       return;
     }

     if (argv["write"]) {
-      if (process.stdout.isTTY) {
+      if (process.stdout.isTTY && logger.shouldLog("log")) {
         // Remove previously printed filename to log it with duration.
         readline.clearLine(process.stdout, 0);
         readline.cursorTo(process.stdout, 0, null);
@@ -356,13 +356,13 @@ function formatFiles(argv) {
       // mtime based caches.
       if (output === input) {
         if (!argv["list-different"]) {
-          console.log(`${chalk.grey(filename)} ${Date.now() - start}ms`);
+          logger.log(`${chalk.grey(filename)} ${Date.now() - start}ms`);
         }
       } else {
         if (argv["list-different"]) {
-          console.log(filename);
+          logger.log(filename);
         } else {
-          console.log(`${filename} ${Date.now() - start}ms`);
+          logger.log(`${filename} ${Date.now() - start}ms`);
         }

         try {

Test Suites: 796 passed, 796 total
Tests:       3809 passed, 3809 total
Snapshots:   3075 passed, 3075 total
Time:        32.379s
Ran all test suites.
== silent
var x = 1;
== error
var x = 1;
== warn
../tmp/t/a.js^[[2K^[[1G../tmp/t/a.js 48ms^M
var x = 1;
 M docs/cli.md
 M package.json
 M src/cli-logger.js
 M src/cli-util.js
 M tests_integration/__tests__/loglevel.js

~~~

**Assistant**

~~~
Everything passes, but `package.json` shows as modified and I didn't edit it, so I'm checking that.
~~~

#### 17. bash

~~~
git diff package.json; ls -l --time-sort=yes package.json src/cli-logger.js 2>/dev/null || ls -lt --full-time package.json src/cli-logger.js; date; rm -rf /tmp/t
~~~

**Result 17**

~~~
exit code 0, 0.4s
diff --git a/package.json b/package.json
index f8b388af..cb8da8f1 100644
--- a/package.json
+++ b/package.json
@@ -89,7 +89,7 @@
     "test": "jest",
     "test:dist": "cross-env NODE_ENV=production yarn test",
     "test-integration": "jest tests_integration",
-    "lint": "cross-env EFF_NO_LINK_RULES=true eslint . --format node_modules/eslint-friendly-formatter",
+    "lint": "echo noop",
     "lint-docs": "prettylint {.,docs,website}/*.md",
     "build": "node ./scripts/build/build.js",
     "build-docs": "node ./scripts/build/build-docs.js",
-rw-rw-r-- 1 root root 1342 2026-12-22 12:01:39.605397576 +0000 src/cli-logger.js
-rw-rw-r-- 1 root root 2892 2025-08-28 01:53:26.000000000 +0000 package.json
Tue Dec 22 12:02:38 UTC 2026

~~~

**Assistant**

~~~
`--write` now respects `--loglevel`. `prettier --loglevel silent --write test.js` rewrites the file and prints nothing. The full test suite passes, and I also ran the real CLI in a simulated terminal to confirm. I didn't build or test the `dist` version.

**The fix:** the filename and duration lines were printed directly to stdout, skipping the log-level check. In `src/cli-logger.js` I added a `log` channel that applies the check, and `src/cli-util.js` now uses it for everything `--write` reports.

**What each level does with `--write`:**

| Level | Output |
|---|---|
| `silent` | nothing |
| `error` | errors only, no filenames |
| `warn` (default) and `debug` | filenames and durations, as before |

- **Terminal output:** at `silent` and `error`, the temporary filename line and the codes that clear it are also gone. So is the blank line before an error, including when you run without `--write`.
- **`--write --list-different`:** this follows the same rule, so filenames are hidden at `silent` and `error`. The exit code still tells you whether files differed.
- **Unchanged:** formatted code printed without `--write`, and `--list-different` on its own, still print at every level because that output is what you asked for.

I added tests for these cases to `tests_integration/__tests__/loglevel.js` and a short note to the `--write` section of `docs/cli.md`.

`package.json` shows as modified in git because its `lint` script is set to `echo noop`. That was there before I started, and I left it alone.
~~~

Session completed.
