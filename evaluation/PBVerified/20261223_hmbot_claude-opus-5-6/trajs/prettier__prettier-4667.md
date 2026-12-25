# prettier__prettier-4667

Local evaluation result: resolved.

Submitted patch SHA-256: `40c3936d5b31a7636f27a1e9cf8f768392d3a50b3c3c6471220fe53d4a56a894`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json | head -120; grep -rniE "pluginSearchDir|plugin-search-dir" --include=* -r . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=dist -l | head -50
~~~

**Result 1**

~~~
exit code 0, 0.4s
4a163194 Travis - Allow failures in Node 6 (#4690)
f6890bd0 feat(css): support pragma (#4688)
78ac2299 Transpile webpack generated bundles (#4689)
88be12ca Allow `originalText` to be passed to `formatAST()` (#4677)
f0907a04 chore(rollup): Refactor native shims plugin
 M package.json
{
  "name": "prettier",
  "version": "1.13.5",
  "description": "Prettier is an opinionated code formatter",
  "bin": {
    "prettier": "./bin/prettier.js"
  },
  "repository": "prettier/prettier",
  "homepage": "https://prettier.io",
  "author": "James Long",
  "license": "MIT",
  "main": "./index.js",
  "engines": {
    "node": ">=6"
  },
  "dependencies": {
    "@babel/code-frame": "7.0.0-beta.49",
    "@babel/parser": "7.0.0-beta.49",
    "@glimmer/syntax": "0.30.3",
    "camelcase": "4.1.0",
    "chalk": "2.1.0",
    "cjk-regex": "1.0.2",
    "cosmiconfig": "3.1.0",
    "dashify": "0.2.2",
    "dedent": "0.7.0",
    "diff": "3.2.0",
    "editorconfig": "0.15.0",
    "editorconfig-to-prettier": "0.0.6",
    "emoji-regex": "6.5.1",
    "escape-string-regexp": "1.0.5",
    "esutils": "2.0.2",
    "find-parent-dir": "0.3.0",
    "find-project-root": "1.1.1",
    "flow-parser": "0.74.0",
    "get-stream": "3.0.0",
    "globby": "6.1.0",
    "graphql": "0.13.2",
    "html-tag-names": "1.1.2",
    "ignore": "3.3.7",
    "jest-docblock": "22.2.2",
    "json-stable-stringify": "1.0.1",
    "leven": "2.1.0",
    "lodash.uniqby": "4.7.0",
    "mem": "1.1.0",
    "minimatch": "3.0.4",
    "minimist": "1.2.0",
    "parse5": "3.0.3",
    "postcss-less": "1.1.5",
    "postcss-media-query-parser": "0.2.3",
    "postcss-scss": "1.0.5",
    "postcss-selector-parser": "2.2.3",
    "postcss-values-parser": "1.5.0",
    "remark-parse": "5.0.0",
    "resolve": "1.5.0",
    "semver": "5.4.1",
    "string-width": "2.1.1",
    "typescript": "3.0.0-dev.20180602",
    "typescript-eslint-parser": "16.0.0",
    "unicode-regex": "1.0.1",
    "unified": "6.1.6"
  },
  "devDependencies": {
    "@babel/cli": "7.0.0-beta.49",
    "@babel/core": "7.0.0-beta.49",
    "@babel/preset-env": "7.0.0-beta.49",
    "babel-loader": "8.0.0-beta.3",
    "builtin-modules": "2.0.0",
    "codecov": "2.2.0",
    "cross-env": "5.0.5",
    "eslint": "4.18.2",
    "eslint-config-prettier": "2.9.0",
    "eslint-friendly-formatter": "3.0.0",
    "eslint-plugin-import": "2.9.0",
    "eslint-plugin-prettier": "2.6.0",
    "eslint-plugin-react": "7.7.0",
    "jest": "21.1.0",
    "mkdirp": "0.5.1",
    "prettier": "1.13.5",
    "prettylint": "1.0.0",
    "rimraf": "2.6.2",
    "rollup": "0.47.6",
    "rollup-plugin-babel": "4.0.0-beta.4",
    "rollup-plugin-commonjs": "8.2.6",
    "rollup-plugin-json": "2.1.1",
    "rollup-plugin-node-builtins": "2.0.0",
    "rollup-plugin-node-globals": "1.1.0",
    "rollup-plugin-node-resolve": "2.0.0",
    "rollup-plugin-replace": "1.2.1",
    "rollup-plugin-uglify": "3.0.0",
    "shelljs": "0.8.1",
    "snapshot-diff": "0.2.2",
    "strip-ansi": "4.0.0",
    "tempy": "0.2.1",
    "webpack": "3.12.0"
  },
  "scripts": {
    "prepublishOnly": "echo \"Error: must publish from dist/\" && exit 1",
    "prepare-release": "yarn && yarn build && yarn test:dist",
    "test": "jest",
    "test:dist": "node ./scripts/test-dist.js",
    "test-integration": "jest tests_integration",
    "lint": "echo noop",
    "lint-docs": "prettylint {.,docs,website,website/blog}/*.md",
    "build": "node ./scripts/build/build.js",
    "build-docs": "node ./scripts/build-docs.js",
    "check-deps": "node ./scripts/check-deps.js"
  }
}
./src/cli/util.js
./src/main/core-options.js
./src/common/load-plugins.js
./docs/plugins.md
./index.js
./tests_integration/__tests__/file-info.js
./tests_integration/__tests__/plugin-resolution.js
./tests_integration/__tests__/__snapshots__/support-info.js.snap
./tests_integration/__tests__/__snapshots__/help-options.js.snap
./tests_integration/__tests__/__snapshots__/schema.js.snap
./tests_integration/__tests__/__snapshots__/early-exit.js.snap
./tests_integration/__tests__/__snapshots__/file-info.js.snap
./tests_integration/__tests__/early-exit.js
./website/blog/2018-05-27-1.13.0.md

~~~

#### 2. bash

~~~
cat src/config/resolve-config.js src/common/load-plugins.js src/index.js; ls tests_integration tests_integration/__tests__ tests_integration/plugins tests_integration/plugins/*
~~~

**Result 2**

~~~
exit code 0, 0.2s
"use strict";

const thirdParty = require("../common/third-party");
const minimatch = require("minimatch");
const path = require("path");
const mem = require("mem");

const resolveEditorConfig = require("./resolve-config-editorconfig");

const getExplorerMemoized = mem(opts =>
  thirdParty.cosmiconfig("prettier", {
    sync: opts.sync,
    cache: opts.cache,
    rcExtensions: true,
    transform: result => {
      if (result && result.config) {
        delete result.config.$schema;
      }
      return result;
    }
  })
);

/** @param {{ cache: boolean, sync: boolean }} opts */
function getLoadFunction(opts) {
  // Normalize opts before passing to a memoized function
  opts = Object.assign({ sync: false, cache: false }, opts);
  return getExplorerMemoized(opts).load;
}

function _resolveConfig(filePath, opts, sync) {
  opts = Object.assign({ useCache: true }, opts);
  const loadOpts = {
    cache: !!opts.useCache,
    sync: !!sync,
    editorconfig: !!opts.editorconfig
  };
  const load = getLoadFunction(loadOpts);
  const loadEditorConfig = resolveEditorConfig.getLoadFunction(loadOpts);
  const arr = [load, loadEditorConfig].map(l => l(filePath, opts.config));

  const unwrapAndMerge = arr => {
    const result = arr[0];
    const editorConfigured = arr[1];
    const merged = Object.assign(
      {},
      editorConfigured,
      mergeOverrides(Object.assign({}, result), filePath)
    );

    if (!result && !editorConfigured) {
      return null;
    }

    return merged;
  };

  if (loadOpts.sync) {
    return unwrapAndMerge(arr);
  }

  return Promise.all(arr).then(unwrapAndMerge);
}

const resolveConfig = (filePath, opts) => _resolveConfig(filePath, opts, false);

resolveConfig.sync = (filePath, opts) => _resolveConfig(filePath, opts, true);

function clearCache() {
  mem.clear(getExplorerMemoized);
  resolveEditorConfig.clearCache();
}

function resolveConfigFile(filePath) {
  const load = getLoadFunction({ sync: false });
  return load(filePath).then(result => {
    return result ? result.filepath : null;
  });
}

resolveConfigFile.sync = filePath => {
  const load = getLoadFunction({ sync: true });
  const result = load(filePath);
  return result ? result.filepath : null;
};

function mergeOverrides(configResult, filePath) {
  const options = Object.assign({}, configResult.config);
  if (filePath && options.overrides) {
    const relativeFilePath = path.relative(
      path.dirname(configResult.filepath),
      filePath
    );
    for (const override of options.overrides) {
      if (
        pathMatchesGlobs(
          relativeFilePath,
          override.files,
          override.excludeFiles
        )
      ) {
        Object.assign(options, override.options);
      }
    }
  }

  delete options.overrides;
  return options;
}

// Based on eslint: https://github.com/eslint/eslint/blob/master/lib/config/config-ops.js
function pathMatchesGlobs(filePath, patterns, excludedPatterns) {
  const patternList = [].concat(patterns);
  const excludedPatternList = [].concat(excludedPatterns || []);
  const opts = { matchBase: true };

  return (
    patternList.some(pattern => minimatch(filePath, pattern, opts)) &&
    !excludedPatternList.some(excludedPattern =>
      minimatch(filePath, excludedPattern, opts)
    )
  );
}

module.exports = {
  resolveConfig,
  resolveConfigFile,
  clearCache
};
"use strict";

const uniqBy = require("lodash.uniqby");
const fs = require("fs");
const globby = require("globby");
const path = require("path");
const resolve = require("resolve");
const thirdParty = require("./third-party");
const internalPlugins = require("./internal-plugins");

function loadPlugins(plugins, pluginSearchDirs) {
  if (!plugins) {
    plugins = [];
  }

  if (!pluginSearchDirs) {
    pluginSearchDirs = [];
  }
  // unless pluginSearchDirs are provided, auto-load plugins from node_modules that are parent to Prettier
  if (!pluginSearchDirs.length) {
    const autoLoadDir = thirdParty.findParentDir(
      thirdParty.findParentDir(__dirname, "prettier"),
      "node_modules"
    );
    if (autoLoadDir) {
      pluginSearchDirs = [autoLoadDir];
    }
  }

  const externalManualLoadPluginInfos = plugins.map(pluginName => {
    let requirePath;
    try {
      // try local files
      requirePath = resolve.sync(path.resolve(process.cwd(), pluginName));
    } catch (e) {
      // try node modules
      requirePath = resolve.sync(pluginName, { basedir: process.cwd() });
    }
    return {
      name: pluginName,
      requirePath
    };
  });

  const externalAutoLoadPluginInfos = pluginSearchDirs
    .map(pluginSearchDir => {
      const resolvedPluginSearchDir = path.resolve(
        process.cwd(),
        pluginSearchDir
      );

      if (!isDirectory(resolvedPluginSearchDir)) {
        throw new Error(
          `${pluginSearchDir} does not exist or is not a directory`
        );
      }

      const nodeModulesDir = path.resolve(
        resolvedPluginSearchDir,
        "node_modules"
      );

      return findPluginsInNodeModules(nodeModulesDir).map(pluginName => ({
        name: pluginName,
        requirePath: resolve.sync(pluginName, {
          basedir: resolvedPluginSearchDir
        })
      }));
    })
    .reduce((a, b) => a.concat(b), []);

  const externalPlugins = uniqBy(
    externalManualLoadPluginInfos.concat(externalAutoLoadPluginInfos),
    "requirePath"
  ).map(externalPluginInfo =>
    Object.assign(
      { name: externalPluginInfo.name },
      eval("require")(externalPluginInfo.requirePath)
    )
  );

  return internalPlugins.concat(externalPlugins);
}

function findPluginsInNodeModules(nodeModulesDir) {
  const pluginPackageJsonPaths = globby.sync(
    ["prettier-plugin-*/package.json", "@prettier/plugin-*/package.json"],
    { cwd: nodeModulesDir }
  );
  return pluginPackageJsonPaths.map(path.dirname);
}

function isDirectory(dir) {
  try {
    return fs.statSync(dir).isDirectory();
  } catch (e) {
    return false;
  }
}
module.exports = loadPlugins;
/usr/bin/cat: src/index.js: No such file or directory
tests_integration:
__tests__
cli
custom-parsers
path-serializer.js
plugins
runPrettier.js

tests_integration/__tests__:
__snapshots__
arg-parsing.js
config-invalid.js
config-resolution.js
cursor-offset.js
debug-check.js
debug-print-doc.js
deprecated-parser.js
early-exit.js
file-info.js
help-options.js
ignore-absolute-path.js
ignore-path.js
ignore-relative-path.js
infer-parser.js
invalid-ignore.js
list-different.js
loglevel.js
multiple-patterns.js
parser-api.js
piped-output.js
plugin-default-options.js
plugin-extensions.js
plugin-options.js
plugin-precedence.js
plugin-preprocess.js
plugin-resolution.js
schema.js
skip-folders.js
stdin-filepath.js
support-info.js
syntax-error.js
util-shared.js
with-config-precedence.js
with-node-modules.js
with-parser-inference.js
with-shebang.js
write.js

tests_integration/plugins:
automatic
bespoke
defaultOptions
extensions
options
preprocess

tests_integration/plugins/automatic:
file.txt
node_modules
package.json

tests_integration/plugins/bespoke:
node_modules

tests_integration/plugins/defaultOptions:
config.json
plugin.js

tests_integration/plugins/extensions:
file.foo
plugin.js

tests_integration/plugins/options:
config.json
plugin.js

tests_integration/plugins/preprocess:
file.foo
plugin.js

~~~

#### 3. bash

~~~
cat src/cli/util.js; cat docs/plugins.md | head -60; grep -n -i -B3 -A25 "relative\|overrides" docs/configuration.md | head -150
~~~

**Result 3**

~~~
exit code 0, 0.2s
"use strict";

const path = require("path");
const camelCase = require("camelcase");
const dashify = require("dashify");
const fs = require("fs");
const globby = require("globby");
const chalk = require("chalk");
const readline = require("readline");
const leven = require("leven");
const stringify = require("json-stable-stringify");

const minimist = require("./minimist");
const prettier = require("../../index");
const createIgnorer = require("../common/create-ignorer");
const errors = require("../common/errors");
const constant = require("./constant");
const coreOptions = require("../main/core-options");
const optionsModule = require("../main/options");
const optionsNormalizer = require("../main/options-normalizer");
const thirdParty = require("../common/third-party");
const arrayify = require("../utils/arrayify");

const OPTION_USAGE_THRESHOLD = 25;
const CHOICE_USAGE_MARGIN = 3;
const CHOICE_USAGE_INDENTATION = 2;

function getOptions(argv, detailedOptions) {
  return detailedOptions.filter(option => option.forwardToApi).reduce(
    (current, option) =>
      Object.assign(current, {
        [option.forwardToApi]: argv[option.name]
      }),
    {}
  );
}

function cliifyOptions(object, apiDetailedOptionMap) {
  return Object.keys(object || {}).reduce((output, key) => {
    const apiOption = apiDetailedOptionMap[key];
    const cliKey = apiOption ? apiOption.name : key;

    output[dashify(cliKey)] = object[key];
    return output;
  }, {});
}

function diff(a, b) {
  return require("diff").createTwoFilesPatch("", "", a, b, "", "", {
    context: 2
  });
}

function handleError(context, filename, error) {
  if (error instanceof errors.UndefinedParserError) {
    if (context.argv["write"] && process.stdout.isTTY) {
      readline.clearLine(process.stdout, 0);
      readline.cursorTo(process.stdout, 0, null);
    }
    if (!context.argv["list-different"]) {
      process.exitCode = 2;
    }
    context.logger.error(error.message);
    return;
  }

  if (context.argv["write"]) {
    // Add newline to split errors from filename line.
    process.stdout.write("\n");
  }

  const isParseError = Boolean(error && error.loc);
  const isValidationError = /Validation Error/.test(error && error.message);

  // For parse errors and validation errors, we only want to show the error
  // message formatted in a nice way. `String(error)` takes care of that. Other
  // (unexpected) errors are passed as-is as a separate argument to
  // `console.error`. That includes the stack trace (if any), and shows a nice
  // `util.inspect` of throws things that aren't `Error` objects. (The Flow
  // parser has mistakenly thrown arrays sometimes.)
  if (isParseError) {
    context.logger.error(`${filename}: ${String(error)}`);
  } else if (isValidationError || error instanceof errors.ConfigError) {
    context.logger.error(String(error));
    // If validation fails for one file, it will fail for all of them.
    process.exit(1);
  } else if (error instanceof errors.DebugError) {
    context.logger.error(`${filename}: ${error.message}`);
  } else {
    context.logger.error(filename + ": " + (error.stack || error));
  }

  // Don't exit the process if one file failed
  process.exitCode = 2;
}

function logResolvedConfigPathOrDie(context) {
  const configFile = prettier.resolveConfigFile.sync(
    context.argv["find-config-path"]
  );
  if (configFile) {
    context.logger.log(path.relative(process.cwd(), configFile));
  } else {
    process.exit(1);
  }
}

function logFileInfoOrDie(context) {
  const options = {
    ignorePath: context.argv["ignore-path"],
    withNodeModules: context.argv["with-node-modules"],
    plugins: context.argv["plugin"],
    pluginSearchDirs: context.argv["plugin-search-dir"]
  };
  context.logger.log(
    prettier.format(
      stringify(prettier.getFileInfo.sync(context.argv["file-info"], options)),
      { parser: "json" }
    )
  );
}

function writeOutput(context, result, options) {
  // Don't use `console.log` here since it adds an extra newline at the end.
  process.stdout.write(
    context.argv["debug-check"] ? result.filepath : result.formatted
  );

  if (options && options.cursorOffset >= 0) {
    process.stderr.write(result.cursorOffset + "\n");
  }
}

function listDifferent(context, input, options, filename) {
  if (!context.argv["list-different"]) {
    return;
  }

  try {
    if (!options.filepath && !options.parser) {
      throw new errors.UndefinedParserError(
        "No parser and no file path given, couldn't infer a parser."
      );
    }
    if (!prettier.check(input, options)) {
      if (!context.argv["write"]) {
        context.logger.log(filename);
      }
      process.exitCode = 1;
    }
  } catch (error) {
    context.logger.error(error.message);
  }

  return true;
}

function format(context, input, opt) {
  if (!opt.parser && !opt.filepath) {
    throw new errors.UndefinedParserError(
      "No parser and no file path given, couldn't infer a parser."
    );
  }

  if (context.argv["debug-print-doc"]) {
    const doc = prettier.__debug.printToDoc(input, opt);
    return { formatted: prettier.__debug.formatDoc(doc) };
  }

  if (context.argv["debug-check"]) {
    const pp = prettier.format(input, opt);
    const pppp = prettier.format(pp, opt);
    if (pp !== pppp) {
      throw new errors.DebugError(
        "prettier(input) !== prettier(prettier(input))\n" + diff(pp, pppp)
      );
    } else {
      const stringify = obj => JSON.stringify(obj, null, 2);
      const ast = stringify(
        prettier.__debug.parse(input, opt, /* massage */ true).ast
      );
      const past = stringify(
        prettier.__debug.parse(pp, opt, /* massage */ true).ast
      );

      if (ast !== past) {
        const MAX_AST_SIZE = 2097152; // 2MB
        const astDiff =
          ast.length > MAX_AST_SIZE || past.length > MAX_AST_SIZE
            ? "AST diff too large to render"
            : diff(ast, past);
        throw new errors.DebugError(
          "ast(input) !== ast
...[15624 characters omitted]...
rue;
        }
      // fall through
      case "error":
        return loggerName === "error";
    }
  }
}

function normalizeDetailedOption(name, option) {
  return Object.assign({ category: coreOptions.CATEGORY_OTHER }, option, {
    choices:
      option.choices &&
      option.choices.map(choice => {
        const newChoice = Object.assign(
          { description: "", deprecated: false },
          typeof choice === "object" ? choice : { value: choice }
        );
        if (newChoice.value === true) {
          newChoice.value = ""; // backward compability for original boolean option
        }
        return newChoice;
      })
  });
}

function normalizeDetailedOptionMap(detailedOptionMap) {
  return Object.keys(detailedOptionMap)
    .sort()
    .reduce((normalized, name) => {
      const option = detailedOptionMap[name];
      return Object.assign(normalized, {
        [name]: normalizeDetailedOption(name, option)
      });
    }, {});
}

function createMinimistOptions(detailedOptions) {
  return {
    boolean: detailedOptions
      .filter(option => option.type === "boolean")
      .map(option => option.name),
    string: detailedOptions
      .filter(option => option.type !== "boolean")
      .map(option => option.name),
    default: detailedOptions
      .filter(option => !option.deprecated)
      .filter(
        option =>
          !option.forwardToApi ||
          option.name === "plugin" ||
          option.name === "plugin-search-dir"
      )
      .filter(option => option.default !== undefined)
      .reduce(
        (current, option) =>
          Object.assign({ [option.name]: option.default }, current),
        {}
      ),
    alias: detailedOptions
      .filter(option => option.alias !== undefined)
      .reduce(
        (current, option) =>
          Object.assign({ [option.name]: option.alias }, current),
        {}
      )
  };
}

function createApiDetailedOptionMap(detailedOptions) {
  return detailedOptions.reduce(
    (current, option) =>
      option.forwardToApi && option.forwardToApi !== option.name
        ? Object.assign(current, { [option.forwardToApi]: option })
        : current,
    {}
  );
}

function createDetailedOptionMap(supportOptions) {
  return supportOptions.reduce((reduced, option) => {
    const newOption = Object.assign({}, option, {
      name: option.cliName || dashify(option.name),
      description: option.cliDescription || option.description,
      category: option.cliCategory || coreOptions.CATEGORY_FORMAT,
      forwardToApi: option.name
    });

    if (option.deprecated) {
      delete newOption.forwardToApi;
      delete newOption.description;
      delete newOption.oppositeDescription;
      newOption.deprecated = true;
    }

    return Object.assign(reduced, { [newOption.name]: newOption });
  }, {});
}

//-----------------------------context-util-start-------------------------------
/**
 * @typedef {Object} Context
 * @property logger
 * @property args
 * @property argv
 * @property filePatterns
 * @property supportOptions
 * @property detailedOptions
 * @property detailedOptionMap
 * @property apiDefaultOptions
 */
function createContext(args) {
  const context = { args };

  updateContextArgv(context);
  normalizeContextArgv(context, ["loglevel", "plugin", "plugin-search-dir"]);

  context.logger = createLogger(context.argv["loglevel"]);

  updateContextArgv(
    context,
    context.argv["plugin"],
    context.argv["plugin-search-dir"]
  );

  return context;
}

function initContext(context) {
  // split into 2 step so that we could wrap this in a `try..catch` in cli/index.js
  normalizeContextArgv(context);
}

function updateContextOptions(context, plugins, pluginSearchDirs) {
  const supportOptions = prettier.getSupportInfo(null, {
    showDeprecated: true,
    showUnreleased: true,
    showInternal: true,
    plugins,
    pluginSearchDirs
  }).options;

  const detailedOptionMap = normalizeDetailedOptionMap(
    Object.assign({}, createDetailedOptionMap(supportOptions), constant.options)
  );

  const detailedOptions = arrayify(detailedOptionMap, "name");

  const apiDefaultOptions = supportOptions
    .filter(optionInfo => !optionInfo.deprecated)
    .reduce(
      (reduced, optionInfo) =>
        Object.assign(reduced, { [optionInfo.name]: optionInfo.default }),
      Object.assign({}, optionsModule.hiddenDefaults)
    );

  context.supportOptions = supportOptions;
  context.detailedOptions = detailedOptions;
  context.detailedOptionMap = detailedOptionMap;
  context.apiDefaultOptions = apiDefaultOptions;
}

function pushContextPlugins(context, plugins, pluginSearchDirs) {
  context._supportOptions = context.supportOptions;
  context._detailedOptions = context.detailedOptions;
  context._detailedOptionMap = context.detailedOptionMap;
  context._apiDefaultOptions = context.apiDefaultOptions;
  updateContextOptions(context, plugins, pluginSearchDirs);
}

function popContextPlugins(context) {
  context.supportOptions = context._supportOptions;
  context.detailedOptions = context._detailedOptions;
  context.detailedOptionMap = context._detailedOptionMap;
  context.apiDefaultOptions = context._apiDefaultOptions;
}

function updateContextArgv(context, plugins, pluginSearchDirs) {
  pushContextPlugins(context, plugins, pluginSearchDirs);

  const minimistOptions = createMinimistOptions(context.detailedOptions);
  const argv = minimist(context.args, minimistOptions);

  context.argv = argv;
  context.filePatterns = argv["_"];
}

function normalizeContextArgv(context, keys) {
  const detailedOptions = !keys
    ? context.detailedOptions
    : context.detailedOptions.filter(
        option => keys.indexOf(option.name) !== -1
      );
  const argv = !keys ? context.argv : pick(context.argv, keys);

  context.argv = optionsNormalizer.normalizeCliOptions(argv, detailedOptions, {
    logger: context.logger
  });
}
//------------------------------context-util-end--------------------------------

module.exports = {
  createContext,
  createDetailedOptionMap,
  createDetailedUsage,
  createUsage,
  format,
  formatFiles,
  formatStdin,
  initContext,
  logResolvedConfigPathOrDie,
  logFileInfoOrDie,
  normalizeDetailedOptionMap
};
---
id: plugins
title: Plugins (Beta)
---

## IN BETA

> The plugin API is in a **beta** state as of Prettier 1.10 and the API may change in the next release!

Plugins are ways of adding new languages to Prettier. Prettier's own implementations of all languages are expressed using the plugin API. The core `prettier` package contains JavaScript and other web-focused languages built in. For additional languages you'll need to install a plugin.

## Using Plugins

Plugins are automatically loaded if you have them installed in the same `node_modules` directory where `prettier` is located. Plugin package names must start with `@prettier/plugin-` or `prettier-plugin-` to be registered.

When plugins cannot be found automatically, you can load them with:

- The [CLI](./cli.md), via the `--plugin` and `--plugin-search-dir`:

  ```bash
  prettier --write main.foo --plugin-search-dir=./dir-with-plugins --plugin=./foo-plugin
  ```

  > Tip: You can set `--plugin` or `--plugin-search-dir` options multiple times.

- Or the [API](./api.md), via the `plugins` and `pluginSearchDirs` options:

  ```js
  prettier.format("code", {
    parser: "foo",
    pluginSearchDirs: ["./dir-with-plugins"],
    plugins: ["./foo-plugin"]
  });
  ```

Prettier expects each of `pluginSearchDirs` to contain `node_modules` subdirectory, where `@prettier/plugin-*` and `prettier-plugin-*` will be searched. For instance, this can be your project directory or the location of global npm modules.

Providing at least one path to `--plugin-search-dir`/`pluginSearchDirs` turns off plugin autoloading in the default directory (i.e. `node_modules` above `prettier` binary).

## Official Plugins

- [`@prettier/plugin-python`](https://github.com/prettier/plugin-python)
- [`@prettier/plugin-php`](https://github.com/prettier/plugin-php)
- [`@prettier/plugin-swift`](https://github.com/prettier/plugin-swift)

## Community Plugins

- [`prettier-plugin-elm`](https://github.com/gicentre/prettier-plugin-elm) by [**@giCentre**](https://github.com/gicentre)
- [`prettier-plugin-java`](https://github.com/thorbenvh8/prettier-java) by [**@thorbenvh8**](https://github.com/thorbenvh8)
- [`prettier-plugin-pg`](https://github.com/benjie/prettier-plugin-pg) by [**@benjie**](https://github.com/benjie)
- [`prettier-plugin-ruby`](https://github.com/iamsolankiamit/prettier-ruby) by [**@iamsolankiamit**](https://github.com/iamsolankiamit)

## Developing Plugins

Prettier plugins are regular JavaScript modules with five exports:

- `languages`
- `parsers`
- `printers`
- `options`
42-parser: flow
43-```
44-
45:## Configuration Overrides
46-
47-Prettier borrows eslint's [override format](http://eslint.org/docs/user-guide/configuring#example-configuration). This allows you to apply configuration to specific files.
48-
49-JSON:
50-
51-```json
52-{
53-  "semi": false,
54:  "overrides": [
55-    {
56-      "files": "*.test.js",
57-      "options": {
58-        "semi": true
59-      }
60-    }
61-  ]
62-}
63-```
64-
65-YAML:
66-
67-```yaml
68-semi: false
69:overrides:
70-- files: "*.test.js"
71-  options:
72-    semi: true
73-```
74-
75-`files` is required for each override, and may be a string or array of strings. `excludeFiles` may be optionally provided to exclude files for a given rule, and may also be a string or array of strings.
76-
77-To get prettier to format its own `.prettierrc` file, you can do:
78-
79-```json
80-{
81:  "overrides": [
82-    {
83-      "files": ".prettierrc",
84-      "options": { "parser": "json" }
85-    }
86-  ]
87-}
88-```
89-
90-For more information on how to use the CLI to locate a file, see the [CLI](cli.md) section.
91-
92-## Configuration Schema
93-
94-If you'd like a JSON schema to validate your configuration, one is available here: http://json.schemastore.org/prettierrc.

~~~

#### 4. bash

~~~
grep -n "function getOptionsOrDie" src/cli/util.js; sed -n 235,400p src/cli/util.js; cat index.js; cat src/main/options-normalizer.js; grep -n -B3 -A22 'plugins: {\|pluginSearchDirs: {' src/main/core-options.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
206:function getOptionsOrDie(context, filePath) {
  const options = getOptionsOrDie(context, filepath);

  const hasPlugins = options && options.plugins;
  if (hasPlugins) {
    pushContextPlugins(context, options.plugins);
  }

  const appliedOptions = Object.assign(
    { filepath },
    applyConfigPrecedence(
      context,
      options &&
        optionsNormalizer.normalizeApiOptions(options, context.supportOptions, {
          logger: context.logger
        })
    )
  );

  context.logger.debug(
    `applied config-precedence (${context.argv["config-precedence"]}): ` +
      `${JSON.stringify(appliedOptions)}`
  );

  if (hasPlugins) {
    popContextPlugins(context);
  }

  return appliedOptions;
}

function parseArgsToOptions(context, overrideDefaults) {
  const minimistOptions = createMinimistOptions(context.detailedOptions);
  const apiDetailedOptionMap = createApiDetailedOptionMap(
    context.detailedOptions
  );
  return getOptions(
    optionsNormalizer.normalizeCliOptions(
      minimist(
        context.args,
        Object.assign({
          string: minimistOptions.string,
          boolean: minimistOptions.boolean,
          default: cliifyOptions(overrideDefaults, apiDetailedOptionMap)
        })
      ),
      context.detailedOptions,
      { logger: false }
    ),
    context.detailedOptions
  );
}

function applyConfigPrecedence(context, options) {
  try {
    switch (context.argv["config-precedence"]) {
      case "cli-override":
        return parseArgsToOptions(context, options);
      case "file-override":
        return Object.assign({}, parseArgsToOptions(context), options);
      case "prefer-file":
        return options || parseArgsToOptions(context);
    }
  } catch (error) {
    context.logger.error(error.toString());
    process.exit(2);
  }
}

function formatStdin(context) {
  const filepath = context.argv["stdin-filepath"]
    ? path.resolve(process.cwd(), context.argv["stdin-filepath"])
    : process.cwd();

  const ignorer = createIgnorerFromContextOrDie(context);
  const relativeFilepath = path.relative(process.cwd(), filepath);

  thirdParty.getStream(process.stdin).then(input => {
    if (relativeFilepath && ignorer.filter([relativeFilepath]).length === 0) {
      writeOutput(context, { formatted: input });
      return;
    }

    const options = getOptionsForFile(context, filepath);

    try {
      if (listDifferent(context, input, options, "(stdin)")) {
        return;
      }

      writeOutput(context, format(context, input, options), options);
    } catch (error) {
      handleError(context, "stdin", error);
    }
  });
}

function createIgnorerFromContextOrDie(context) {
  try {
    return createIgnorer.sync(
      context.argv["ignore-path"],
      context.argv["with-node-modules"]
    );
  } catch (e) {
    context.logger.error(e.message);
    process.exit(2);
  }
}

function eachFilename(context, patterns, callback) {
  const ignoreNodeModules = context.argv["with-node-modules"] !== true;
  if (ignoreNodeModules) {
    patterns = patterns.concat(["!**/node_modules/**", "!./node_modules/**"]);
  }

  try {
    const filePaths = globby
      .sync(patterns, { dot: true, nodir: true })
      .map(filePath => path.relative(process.cwd(), filePath));

    if (filePaths.length === 0) {
      context.logger.error(
        `No matching files. Patterns tried: ${patterns.join(" ")}`
      );
      process.exitCode = 2;
      return;
    }
    filePaths.forEach(filePath =>
      callback(
        filePath,
        Object.assign(getOptionsForFile(context, filePath), {
          filepath: filePath
        })
      )
    );
  } catch (error) {
    context.logger.error(
      `Unable to expand glob patterns: ${patterns.join(" ")}\n${error.message}`
    );
    // Don't exit the process if one pattern failed
    process.exitCode = 2;
  }
}

function formatFiles(context) {
  // The ignorer will be used to filter file paths after the glob is checked,
  // before any files are actually written
  const ignorer = createIgnorerFromContextOrDie(context);

  eachFilename(context, context.filePatterns, (filename, options) => {
    const fileIgnored = ignorer.filter([filename]).length === 0;
    if (
      fileIgnored &&
      (context.argv["debug-check"] ||
        context.argv["write"] ||
        context.argv["list-different"])
    ) {
      return;
    }

    if (context.argv["write"] && process.stdout.isTTY) {
      // Don't use `console.log` here since we need to replace this line.
      context.logger.log(filename, { newline: false });
    }

    let input;
    try {
"use strict";

const version = require("./package.json").version;

const core = require("./src/main/core");
const getSupportInfo = require("./src/main/support").getSupportInfo;
const getFileInfo = require("./src/common/get-file-info");
const sharedUtil = require("./src/common/util-shared");
const loadPlugins = require("./src/common/load-plugins");

const config = require("./src/config/resolve-config");

const doc = require("./src/doc");

// Luckily `opts` is always the 2nd argument
function _withPlugins(fn) {
  return function() {
    const args = Array.from(arguments);
    const opts = args[1] || {};
    args[1] = Object.assign({}, opts, {
      plugins: loadPlugins(opts.plugins, opts.pluginSearchDirs)
    });
    return fn.apply(null, args);
  };
}

function withPlugins(fn) {
  const resultingFn = _withPlugins(fn);
  if (fn.sync) {
    resultingFn.sync = _withPlugins(fn.sync);
  }
  return resultingFn;
}

const formatWithCursor = withPlugins(core.formatWithCursor);

module.exports = {
  formatWithCursor,

  format(text, opts) {
    return formatWithCursor(text, opts).formatted;
  },

  check: function(text, opts) {
    const formatted = formatWithCursor(text, opts).formatted;
    return formatted === text;
  },

  doc,

  resolveConfig: config.resolveConfig,
  resolveConfigFile: config.resolveConfigFile,
  clearConfigCache: config.clearCache,

  getFileInfo: withPlugins(getFileInfo),
  getSupportInfo: withPlugins(getSupportInfo),

  version,

  util: sharedUtil,

  /* istanbul ignore next */
  __debug: {
    parse: withPlugins(core.parse),
    formatAST: withPlugins(core.formatAST),
    formatDoc: withPlugins(core.formatDoc),
    printToDoc: withPlugins(core.printToDoc),
    printDocToString: withPlugins(core.printDocToString)
  }
};
"use strict";

const leven = require("leven");
const validator = require("./options-validator");
const descriptors = require("./options-descriptor");

function normalizeOptions(options, optionInfos, opts) {
  opts = opts || {};
  const logger =
    opts.logger === false
      ? { warn() {} }
      : opts.logger !== undefined
        ? opts.logger
        : console;
  const descriptor = opts.descriptor || descriptors.apiDescriptor;
  const passThrough = opts.passThrough || [];

  const optionInfoMap = optionInfos.reduce(
    (reduced, optionInfo) =>
      Object.assign(reduced, { [optionInfo.name]: optionInfo }),
    {}
  );
  const normalizedOptions = Object.keys(options).reduce((newOptions, key) => {
    const optionInfo = optionInfoMap[key];

    let optionName = key;
    let optionValue = options[key];

    if (!optionInfo) {
      if (passThrough === true || passThrough.indexOf(optionName) !== -1) {
        newOptions[optionName] = optionValue;
      } else {
        logger.warn(
          createUnknownOptionMessage(
            optionName,
            optionValue,
            optionInfos,
            descriptor
          )
        );
      }
      return newOptions;
    }

    if (!optionInfo.deprecated) {
      optionValue = normalizeOption(optionValue, optionInfo);
    } else if (typeof optionInfo.redirect === "string") {
      logger.warn(createRedirectOptionMessage(optionInfo, descriptor));
      optionName = optionInfo.redirect;
    } else if (optionValue) {
      logger.warn(createRedirectOptionMessage(optionInfo, descriptor));
      optionValue = optionInfo.redirect.value;
      optionName = optionInfo.redirect.option;
    }

    if (optionInfo.choices) {
      const choiceInfo = optionInfo.choices.find(
        choice => choice.value === optionValue
      );
      if (choiceInfo && choiceInfo.deprecated) {
        logger.warn(
          createRedirectChoiceMessage(optionInfo, choiceInfo, descriptor)
        );
        optionValue = choiceInfo.redirect;
      }
    }

    if (optionInfo.array && !Array.isArray(optionValue)) {
      optionValue = [optionValue];
    }

    if (optionValue !== optionInfo.default) {
      validator.validateOption(optionValue, optionInfoMap[optionName], {
        descriptor
      });
    }

    newOptions[optionName] = optionValue;
    return newOptions;
  }, {});

  return normalizedOptions;
}

function normalizeOption(option, optionInfo) {
  return optionInfo.type === "int" ? Number(option) : option;
}

function createUnknownOptionMessage(key, value, optionInfos, descriptor) {
  const messages = [`Ignored unknown option ${descriptor(key, value)}.`];

  const suggestedOptionInfo = optionInfos.find(
    optionInfo => leven(optionInfo.name, key) < 3
  );
  if (suggestedOptionInfo) {
    messages.push(`Did you mean ${JSON.stringify(suggestedOptionInfo.name)}?`);
  }

  return messages.join(" ");
}

function createRedirectOptionMessage(optionInfo, descriptor) {
  return `${descriptor(
    optionInfo.name
  )} is deprecated. Prettier now treats it as ${
    typeof optionInfo.redirect === "string"
      ? descriptor(optionInfo.redirect)
      : descriptor(optionInfo.redirect.option, optionInfo.redirect.value)
  }.`;
}

function createRedirectChoiceMessage(optionInfo, choiceInfo, descriptor) {
  return `${descriptor(
    optionInfo.name,
    choiceInfo.value
  )} is deprecated. Prettier now treats it as ${descriptor(
    optionInfo.name,
    choiceInfo.redirect
  )}.`;
}

function normalizeApiOptions(options, optionInfos, opts) {
  return normalizeOptions(
    options,
    optionInfos,
    Object.assign({ descriptor: descriptors.apiDescriptor }, opts)
  );
}

function normalizeCliOptions(options, optionInfos, opts) {
  const args = options["_"] || [];

  const newOptions = normalizeOptions(
    Object.keys(options).reduce(
      (reduced, key) =>
        Object.assign(
          reduced,
          key.length === 1 // omit alias
            ? null
            : { [key]: options[key] }
        ),
      {}
    ),
    optionInfos,
    Object.assign({ descriptor: descriptors.cliDescriptor }, opts)
  );
  newOptions["_"] = args;

  return newOptions;
}

module.exports = {
  normalizeApiOptions,
  normalizeCliOptions
};
118-      { value: "vue", since: "1.10.0", description: "Vue" }
119-    ]
120-  },
121:  plugins: {
122-    since: "1.10.0",
123-    type: "path",
124-    array: true,
125-    default: [{ value: [] }],
126-    category: CATEGORY_GLOBAL,
127-    description:
128-      "Add a plugin. Multiple plugins can be passed as separate `--plugin`s.",
129-    exception: value => typeof value === "string" || typeof value === "object",
130-    cliName: "plugin",
131-    cliCategory: CATEGORY_CONFIG
132-  },
133:  pluginSearchDirs: {
134-    since: "1.13.0",
135-    type: "path",
136-    array: true,
137-    default: [{ value: [] }],
138-    category: CATEGORY_GLOBAL,
139-    description: dedent`
140-      Custom directory that contains prettier plugins in node_modules subdirectory.
141-      Overrides default behavior when plugins are searched relatively to the location of Prettier.
142-      Multiple values are accepted.
143-    `,
144-    exception: value => typeof value === "string" || typeof value === "object",
145-    cliName: "plugin-search-dir",
146-    cliCategory: CATEGORY_CONFIG
147-  },
148-  printWidth: {
149-    since: "0.0.0",
150-    category: CATEGORY_GLOBAL,
151-    type: "int",
152-    default: 80,
153-    description: "The line length where Prettier will try wrap.",
154-    range: { start: 0, end: Infinity, step: 1 }
155-  },

~~~

#### 5. bash

~~~
cat tests_integration/__tests__/plugin-resolution.js tests_integration/__tests__/config-resolution.js; cat tests_integration/runPrettier.js; cat tests_integration/__tests__/plugin-options.js; find tests_integration/plugins tests_integration/cli/config -type f; git log --format='%h %s' -8 -- src/config/resolve-config.js; cat CHANGELOG* | head -20; ls
~~~

**Result 5**

~~~
exit code 0, 0.3s
"use strict";

const runPrettier = require("../runPrettier");
const EOL = "\n";

describe("automatically loads 'prettier-plugin-*'", () => {
  runPrettier("plugins/automatic", ["file.txt", "--parser=foo"]).test({
    stdout: "foo+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("automatically loads '@prettier/plugin-*'", () => {
  runPrettier("plugins/automatic", ["file.txt", "--parser=bar"]).test({
    stdout: "bar+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("automatically loads 'prettier-plugin-*' from --plugin-search-dir (same as autoload dir)", () => {
  runPrettier("plugins/automatic", [
    "file.txt",
    "--parser=foo",
    "--plugin-search-dir=."
  ]).test({
    stdout: "foo+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("automatically loads '@prettier/plugin-*' from --plugin-search-dir (same as autoload dir)", () => {
  runPrettier("plugins/automatic", [
    "file.txt",
    "--parser=bar",
    "--plugin-search-dir=."
  ]).test({
    stdout: "bar+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("automatically loads 'prettier-plugin-*' from --plugin-search-dir (different to autoload dir)", () => {
  runPrettier("plugins", [
    "automatic/file.txt",
    "--parser=foo",
    "--plugin-search-dir=automatic"
  ]).test({
    stdout: "foo+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("automatically loads '@prettier/plugin-*' from --plugin-search-dir (different to autoload dir)", () => {
  runPrettier("plugins", [
    "automatic/file.txt",
    "--parser=bar",
    "--plugin-search-dir=automatic"
  ]).test({
    stdout: "bar+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("does not crash when --plugin-search-dir does not contain node_modules", () => {
  runPrettier("plugins/extensions", [
    "file.foo",
    "--plugin=./plugin",
    "--plugin-search-dir=."
  ]).test({
    stdout: "!contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("crashes when one of --plugin-search-dir does not exist", () => {
  runPrettier("plugins/automatic", [
    "file.txt",
    "--parser=foo",
    "--plugin-search-dir=non-existing-dir",
    "--plugin-search-dir=."
  ]).test({
    stdout: "",
    stderr: "non-existing-dir does not exist or is not a directory",
    status: 1,
    write: []
  });
});

describe("loads --plugin by its relative path", () => {
  runPrettier("plugins", [
    "automatic/file.txt",
    "--parser=bar",
    "--plugin=./automatic/node_modules/prettier-plugin-bar/index.js"
  ]).test({
    stdout: "bar+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("loads --plugin by its relative path without leading ./", () => {
  runPrettier("plugins", [
    "automatic/file.txt",
    "--parser=bar",
    "--plugin=automatic/node_modules/prettier-plugin-bar/index.js"
  ]).test({
    stdout: "bar+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("loads --plugin by relative path to its directory (assuming index.js)", () => {
  runPrettier("plugins", [
    "automatic/file.txt",
    "--parser=bar",
    "--plugin=./automatic/node_modules/prettier-plugin-bar"
  ]).test({
    stdout: "bar+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("loads --plugin by relative path to its directory without leading ./ (assuming index.js)", () => {
  runPrettier("plugins", [
    "automatic/file.txt",
    "--parser=bar",
    "--plugin=automatic/node_modules/prettier-plugin-bar"
  ]).test({
    stdout: "bar+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});

describe("loads --plugin by bespoke plugin name (assuming it is installed in cwd)", () => {
  runPrettier("plugins/bespoke", [
    "../automatic/file.txt",
    "--parser=bespoke",
    "--plugin=@company/prettier-plugin-bespoke"
  ]).test({
    stdout: "bespoke+contents" + EOL,
    stderr: "",
    status: 0,
    write: []
  });
});
"use strict";

const path = require("path");

const runPrettier = require("../runPrettier");
const prettier = require("prettier/local");

expect.addSnapshotSerializer(require("../path-serializer"));

describe("resolves configuration from external files", () => {
  runPrettier("cli/config/", ["**/*.js"]).test({
    status: 0
  });
});

describe("resolves configuration from external files and overrides by extname", () => {
  runPrettier("cli/config/", ["**/*.ts"]).test({
    status: 0
  });
});

describe("accepts configuration from --config", () => {
  runPrettier("cli/config/", ["--config", ".prettierrc", "./js/file.js"]).test({
    status: 0
  });
});

describe("resolves configuration file with --find-config-path file", () => {
  runPrettier("cli/config/", ["--find-config-path", "no-config/file.js"]).test({
    status: 0
  });
});

describe("resolves json configuration file with --find-config-path file", () => {
  runPrettier("cli/config/", ["--find-config-path", "rc-json/file.js"]).test({
    status: 0
  });
});

describe("resolves yaml configuration file with --find-config-path file", () => {
  runPrettier("cli/config/", ["--find-config-path", "rc-yaml/file.js"]).test({
    status: 0
  });
});

describe("prints nothing when no file found with --find-config-path", () => {
  runPrettier("cli/config/", ["--find-config-path", ".."]).test({
    stdout: "",
    status: 1
  });
});

describe("CLI overrides take precedence", () => {
  runPrettier("cli/config/", ["--print-width", "1", "**/*.js"]).test({
    status: 0
  });
});

test("API resolveConfig with no args", () => {
  return prettier.resolveConfig().then(result => {
    expect(result).toBeNull();
  });
});

test("API resolveConfig.sync with no args", () => {
  expect(prettier.resolveConfig.sync()).toBeNull();
});

test("API resolveConfig with file arg", () => {
  const file = path.resolve(path.join(__dirname, "../cli/config/js/file.js"));
  return pr
...[3515 characters omitted]...
= path.join(__dirname, "../cli/config/filepath/subfolder/file.js");
  expect(prettier.resolveConfig.sync(file)).toMatchObject({
    tabWidth: 6
  });
});

test("API resolveConfig removes $schema option", () => {
  const file = path.resolve(
    path.join(__dirname, "../cli/config/$schema/index.js")
  );
  return prettier.resolveConfig(file).then(result => {
    expect(result).toEqual({
      tabWidth: 42
    });
  });
});

test("API resolveConfig.sync removes $schema option", () => {
  const file = path.resolve(
    path.join(__dirname, "../cli/config/$schema/index.js")
  );
  expect(prettier.resolveConfig.sync(file)).toEqual({
    tabWidth: 42
  });
});
"use strict";

const fs = require("fs");
const path = require("path");
const stripAnsi = require("strip-ansi");

const isProduction = process.env.NODE_ENV === "production";
const prettierRootDir = isProduction ? process.env.PRETTIER_DIR : "../";
const prettierPkg = require(path.join(prettierRootDir, "package.json"));
const prettierCli = path.join(prettierRootDir, prettierPkg.bin.prettier);

const thirdParty = isProduction
  ? path.join(prettierRootDir, "./third-party")
  : path.join(prettierRootDir, "./src/common/third-party");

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
  jest
    .spyOn(require(thirdParty), "findParentDir")
    .mockImplementation(() => process.cwd());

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
const snapshotDiff = require("snapshot-diff");

describe("show external options with `--help`", () => {
  const originalStdout = runPrettier("plugins/options", ["--help"]).stdout;
  const pluggedStdout = runPrettier("plugins/options", [
    "--help",
    "--plugin=./plugin"
  ]).stdout;
  expect(snapshotDiff(originalStdout, pluggedStdout)).toMatchSnapshot();
});

describe("show detailed external option with `--help foo-option`", () => {
  runPrettier("plugins/options", [
    "--plugin=./plugin",
    "--help",
    "foo-option"
  ]).test({
    status: 0
  });
});

describe("external options from CLI should work", () => {
  runPrettier(
    "plugins/options",
    [
      "--plugin=./plugin",
      "--stdin-filepath",
      "example.foo",
      "--foo-option",
      "baz"
    ],
    { input: "hello-world" }
  ).test({
    stdout: "foo:baz",
    stderr: "",
    status: 0,
    write: []
  });
});

describe("external options from config file should work", () => {
  runPrettier(
    "plugins/options",
    ["--config=./config.json", "--stdin-filepath", "example.foo"],
    { input: "hello-world" }
  ).test({
    stdout: "foo:baz",
    stderr: "",
    status: 0,
    write: []
  });
});
tests_integration/plugins/automatic/node_modules/prettier-plugin-bar/index.js
tests_integration/plugins/automatic/node_modules/prettier-plugin-bar/package.json
tests_integration/plugins/automatic/node_modules/@prettier/plugin-foo/index.js
tests_integration/plugins/automatic/node_modules/@prettier/plugin-foo/package.json
tests_integration/plugins/automatic/package.json
tests_integration/plugins/automatic/file.txt
tests_integration/plugins/options/plugin.js
tests_integration/plugins/options/config.json
tests_integration/plugins/defaultOptions/.config.json.swp
tests_integration/plugins/defaultOptions/plugin.js
tests_integration/plugins/defaultOptions/config.json
tests_integration/plugins/preprocess/plugin.js
tests_integration/plugins/preprocess/file.foo
tests_integration/plugins/extensions/plugin.js
tests_integration/plugins/extensions/file.foo
tests_integration/plugins/bespoke/node_modules/@company/prettier-plugin-bespoke/main.js
tests_integration/plugins/bespoke/node_modules/@company/prettier-plugin-bespoke/package.json
tests_integration/cli/config/editorconfig/file.js
tests_integration/cli/config/editorconfig/repo-root/file.js
tests_integration/cli/config/editorconfig/repo-root/.hg
tests_integration/cli/config/editorconfig/lib/file.js
tests_integration/cli/config/editorconfig/lib/indent_size=tab.js
tests_integration/cli/config/editorconfig/.editorconfig
tests_integration/cli/config/$schema/index.js
tests_integration/cli/config/$schema/.prettierrc
tests_integration/cli/config/jest/.prettierrc
tests_integration/cli/config/jest/Component.js
tests_integration/cli/config/jest/__best-tests__/file.js
tests_integration/cli/config/jest/Component.test.js
tests_integration/cli/config/package/file.ts
tests_integration/cli/config/package/file.js
tests_integration/cli/config/package/.editorconfig
tests_integration/cli/config/package/package.json
tests_integration/cli/config/rc-yaml/file.js
tests_integration/cli/config/rc-yaml/.prettierrc.yaml
tests_integration/cli/config/rc-json/file.js
tests_integration/cli/config/rc-json/.prettierrc.json
tests_integration/cli/config/.prettierrc
tests_integration/cli/config/js/file.js
tests_integration/cli/config/js/prettier.config.js
tests_integration/cli/config/js/.editorconfig
tests_integration/cli/config/invalid/option/configPrecedence
tests_integration/cli/config/invalid/option/kebab-case
tests_integration/cli/config/invalid/option/int
tests_integration/cli/config/invalid/option/unknown
tests_integration/cli/config/invalid/option/trailingComma
tests_integration/cli/config/invalid/file/.prettierrc
tests_integration/cli/config/invalid/folder/.prettierrc/placeholder
tests_integration/cli/config/filepath/subfolder/file.js
tests_integration/cli/config/filepath/.prettierrc
tests_integration/cli/config/no-config/file.ts
tests_integration/cli/config/no-config/file.js
4c9d4061 Prettier Plugin API (#3536)
# 1.13.5

[link](https://github.com/prettier/prettier/compare/1.13.4...1.13.5)

- Better handling of trailing spaces in Markdown ([#4593](https://github.com/prettier/prettier/pull/4593))
- Fix empty file error in JSON and GraphQL ([#4553](https://github.com/prettier/prettier/pull/4553))
- Preserve decorator on TypeScript interfaces ([#4632](https://github.com/prettier/prettier/pull/4632))
- Inline \_ or $ in the root of a method chain ([#4621](https://github.com/prettier/prettier/pull/4621))

# 1.13.4

[link](https://github.com/prettier/prettier/compare/1.13.3...1.13.4)

- Fix a regression when printing graphql-in-js ([#4616](https://github.com/prettier/prettier/pull/4616))

# 1.13.3

[link](https://github.com/prettier/prettier/compare/1.13.2...1.13.3)

- Fix a regression when printing `hasOwnProperty` and other functions in `Object`'s prototype ([#4603](https://github.com/prettier/prettier/pull/4603))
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

~~~

#### 6. bash

~~~
cat src/config/resolve-config-editorconfig.js src/common/third-party.js jest.config.js src/common/get-file-info.js src/main/options.js; cat tests_integration/__tests__/__snapshots__/schema.js.snap | grep -n -A12 plugin; sed -n 1,60p docs/configuration.md; grep -n -A25 "resolveConfig" docs/api.md; grep -rn "plugin" docs/options.md docs/cli.md
~~~

**Result 6**

~~~
exit code 0, 0.2s
"use strict";

const path = require("path");

const editorconfig = require("editorconfig");
const mem = require("mem");
const editorConfigToPrettier = require("editorconfig-to-prettier");
const findProjectRoot = require("find-project-root");

const maybeParse = (filePath, config, parse) => {
  const root = findProjectRoot(path.dirname(path.resolve(filePath)));
  return filePath && parse(filePath, { root });
};

const editorconfigAsyncNoCache = (filePath, config) => {
  return Promise.resolve(maybeParse(filePath, config, editorconfig.parse)).then(
    editorConfigToPrettier
  );
};
const editorconfigAsyncWithCache = mem(editorconfigAsyncNoCache);

const editorconfigSyncNoCache = (filePath, config) => {
  return editorConfigToPrettier(
    maybeParse(filePath, config, editorconfig.parseSync)
  );
};
const editorconfigSyncWithCache = mem(editorconfigSyncNoCache);

function getLoadFunction(opts) {
  if (!opts.editorconfig) {
    return () => null;
  }

  if (opts.sync) {
    return opts.cache ? editorconfigSyncWithCache : editorconfigSyncNoCache;
  }

  return opts.cache ? editorconfigAsyncWithCache : editorconfigAsyncNoCache;
}

function clearCache() {
  mem.clear(editorconfigSyncWithCache);
  mem.clear(editorconfigAsyncWithCache);
}

module.exports = {
  getLoadFunction,
  clearCache
};
"use strict";

const getStream = require("get-stream");
const cosmiconfig = require("cosmiconfig");
const findParentDir = require("find-parent-dir").sync;

module.exports = {
  getStream,
  cosmiconfig,
  findParentDir
};
"use strict";

const ENABLE_COVERAGE = !!process.env.CI;

const requiresPrettierInternals = [
  "tests_integration/__tests__/util-shared.js",
  "tests_integration/__tests__/help-options.js"
];

const semver = require("semver");
const isOldNode = semver.parse(process.version).major <= 4;

module.exports = {
  setupFiles: ["<rootDir>/tests_config/run_spec.js"],
  snapshotSerializers: ["<rootDir>/tests_config/raw-serializer.js"],
  testRegex: "jsfmt\\.spec\\.js$|__tests__/.*\\.js$",
  testPathIgnorePatterns: ["tests/new_react", "tests/more_react"].concat(
    isOldNode ? requiresPrettierInternals : []
  ),
  collectCoverage: ENABLE_COVERAGE,
  collectCoverageFrom: ["src/**/*.js", "index.js", "!<rootDir>/node_modules/"],
  coveragePathIgnorePatterns: [
    "<rootDir>/standalone.js",
    "<rootDir>/src/doc/doc-debug.js",
    "<rootDir>/src/main/massage-ast.js"
  ],
  moduleNameMapper: {
    // Jest wires `fs` to `graceful-fs`, which causes a memory leak when
    // `graceful-fs` does `require('fs')`.
    // Ref: https://github.com/facebook/jest/issues/2179#issuecomment-355231418
    // If this is removed, see also scripts/build/build.js.
    "graceful-fs": "<rootDir>/tests_config/fs.js",

    "prettier/local": "<rootDir>/tests_config/require_prettier.js",
    "prettier/standalone": "<rootDir>/tests_config/require_standalone.js"
  },
  transform: {}
};
"use strict";

const createIgnorer = require("./create-ignorer");
const options = require("../main/options");

/**
 * @typedef {{ ignorePath?: string, withNodeModules?: boolean, plugins: object }} FileInfoOptions
 * @typedef {{ ignored: boolean, inferredParser: string | null }} FileInfoResult
 */

/**
 * @param {string} filePath
 * @param {FileInfoOptions} opts
 * @returns {Promise<FileInfoResult>}
 *
 * Please note that prettier.getFileInfo() expects opts.plugins to be an array of paths,
 * not an object. A transformation from this array to an object is automatically done
 * internally by the method wrapper. See withPlugins() in index.js.
 */
function getFileInfo(filePath, opts) {
  return createIgnorer(opts.ignorePath, opts.withNodeModules).then(ignorer =>
    _getFileInfo(ignorer, filePath, opts.plugins)
  );
}

/**
 * @param {string} filePath
 * @param {FileInfoOptions} opts
 * @returns {FileInfoResult}
 */
getFileInfo.sync = function(filePath, opts) {
  const ignorer = createIgnorer.sync(opts.ignorePath, opts.withNodeModules);
  return _getFileInfo(ignorer, filePath, opts.plugins);
};

function _getFileInfo(ignorer, filePath, plugins) {
  const ignored = ignorer.ignores(filePath);
  const inferredParser = options.inferParser(filePath, plugins) || null;

  return {
    ignored,
    inferredParser
  };
}

module.exports = getFileInfo;
"use strict";

const path = require("path");
const UndefinedParserError = require("../common/errors").UndefinedParserError;
const getSupportInfo = require("../main/support").getSupportInfo;
const normalizer = require("./options-normalizer");
const resolveParser = require("./parser").resolveParser;

const hiddenDefaults = {
  astFormat: "estree",
  printer: {},
  originalText: undefined,
  locStart: null,
  locEnd: null
};

// Copy options and fill in default values.
function normalize(options, opts) {
  opts = opts || {};

  const rawOptions = Object.assign({}, options);

  const supportOptions = getSupportInfo(null, {
    plugins: options.plugins,
    showUnreleased: true,
    showDeprecated: true
  }).options;
  const defaults = supportOptions.reduce(
    (reduced, optionInfo) =>
      Object.assign(reduced, { [optionInfo.name]: optionInfo.default }),
    Object.assign({}, hiddenDefaults)
  );

  if (!rawOptions.parser) {
    if (!rawOptions.filepath) {
      const logger = opts.logger || console;
      logger.warn(
        "No parser and no filepath given, using 'babylon' the parser now " +
          "but this will throw an error in the future. " +
          "Please specify a parser or a filepath so one can be inferred."
      );
      rawOptions.parser = "babylon";
    } else {
      rawOptions.parser = inferParser(rawOptions.filepath, rawOptions.plugins);
      if (!rawOptions.parser) {
        throw new UndefinedParserError(
          `No parser could be inferred for file: ${rawOptions.filepath}`
        );
      }
    }
  }

  const parser = resolveParser(
    normalizer.normalizeApiOptions(
      rawOptions,
      [supportOptions.find(x => x.name === "parser")],
      { passThrough: true, logger: false }
    )
  );
  rawOptions.astFormat = parser.astFormat;
  rawOptions.locEnd = parser.locEnd;
  rawOptions.locStart = parser.locStart;

  const plugin = getPlugin(rawOptions);
  rawOptions.printer = plugin.printers[rawOptions.astFormat];

  const pluginDefaults = supportOptions
    .filter(
      optionInfo =>
        optionInfo.pluginDefaults && optionInfo.pluginDefaults[plugin.name]
    )
    .reduce(
      (reduced, optionInfo) =>
        Object.assign(reduced, {
          [optionInfo.name]: optionInfo.pluginDefaults[plugin.name]
        }),
      {}
    );

  const mixedDefaults = Object.assign({}, defaults, pluginDefaults);

  Object.keys(mixedDefaults).forEach(k => {
    if (rawOptions[k] == null) {
      rawOptions[k] = mixedDefaults[k];
    }
  });

  if (rawOptions.parser === "json") {
    rawOptions.trailingComma = "none";
  }

  return normalizer.normalizeApiOptions(
    rawOptions,
    supportOptions,
    Object.assign({ passThrough: Object.keys(hiddenDefaults) }, opts)
  );
}

function getPlugin(options) {
  const astFormat = options.astFormat;

  if (!astFormat) {
    throw new Error("getPlugin() requires astFormat to be set");
  }
  const printerPlugin = options.plugins.find(
    plugin => plugin.printers && plugin.printers[astFormat]
  );
  if (!printerPlugin) {
    throw new Error(`Couldn't find plugin for AST format "${astFormat}"`);
  }

  return printerPlugin;
}

function inferParser(filepath, plugins) {
  const extension = path.extname(filepath);
  const filename = path.basename(filepath).toLowerCase();

  const language = getSupportInfo(null, {
    plugins
  }).languages.find(
    language =>
      language.since !== null &&
      ((language.extensions && language.extensions.indexOf(extension) > -1) ||
        (language.filenames &&
          language.filenames.find(name => name.toLowerCase() === filename)))
  );

  return language && language.parsers[0];
}

module.exports = { normalize, hiddenDefaults, inferParser };
139:        "pluginSearchDirs": Object {
140-          "default": Array [],
141:          "description": "Custom directory that contains prettier plugins in node_modules subdirectory.
142:Overrides default behavior when plugins are searched relatively to the location of Prettier.
143-Multiple values are accepted.",
144-          "items": Object {
145-            "type": "string",
146-          },
147-          "type": "array",
148-        },
149:        "plugins": Object {
150-          "default": Array [],
151:          "description": "Add a plugin. Multiple plugins can be passed as separate \`--plugin\`s.",
152-          "items": Object {
153-            "type": "string",
154-          },
155-          "type": "array",
156-        },
157-        "printWidth": Object {
158-          "default": 80,
159-          "description": "The line length where Prettier will try wrap.",
160-          "type": "integer",
161-        },
162-        "proseWrap": Object {
163-          "default": "preserve",
---
id: configuration
title: Configuration File
---

Prettier uses [cosmiconfig](https://github.com/davidtheclark/cosmiconfig) for configuration file support. This means you can configure prettier via:

- A `.prettierrc` file, written in YAML or JSON, with optional extensions: `.yaml/.yml/.json/.js`.
- A `prettier.config.js` file that exports an object.
- A `"prettier"` key in your `package.json` file.

The configuration file will be resolved starting from the location of the file being formatted, and searching up the file tree until a config file is (or isn't) found.

The options to the configuration file are the same as the [API options](options.md).

## Basic Configuration

JSON:

```json
{
  "printWidth": 100,
  "parser": "flow"
}
```

JS:

```js
// .prettierrc.js
module.exports = {
  printWidth: 100,
  parser: "flow"
};
```

YAML:

```yaml
# .prettierrc
printWidth: 100
parser: flow
```

## Configuration Overrides

Prettier borrows eslint's [override format](http://eslint.org/docs/user-guide/configuring#example-configuration). This allows you to apply configuration to specific files.

JSON:

```json
{
  "semi": false,
  "overrides": [
    {
      "files": "*.test.js",
      "options": {
        "semi": true
      }
    }
34:## `prettier.resolveConfig(filePath [, options])`
35-
36:`resolveConfig` can be used to resolve configuration for a given source file, passing its path as the first argument. The config search will start at the file path and continue to search up the directory (you can use `process.cwd()` to start searching from the current directory). Or you can pass directly the path of the config file as `options.config` if you don't wish to search for it. A promise is returned which will resolve to:
37-
38-- An options object, providing a [config file](configuration.md) was found.
39-- `null`, if no file was found.
40-
41-The promise will be rejected if there was an error parsing the configuration file.
42-
43-If `options.useCache` is `false`, all caching will be bypassed.
44-
45-```js
46-const text = fs.readFileSync(filePath, "utf8");
47:prettier.resolveConfig(filePath).then(options => {
48-  const formatted = prettier.format(text, options);
49-});
50-```
51-
52-If `options.editorconfig` is `true` and an [`.editorconfig` file](http://editorconfig.org/) is in your project, Prettier will parse it and convert its properties to the corresponding prettier configuration. This configuration will be overridden by `.prettierrc`, etc. Currently, the following EditorConfig properties are supported:
53-
54-- `indent_style`
55-- `indent_size`/`tab_width`
56-- `max_line_length`
57-
58:Use `prettier.resolveConfig.sync(filePath [, options])` if you'd like to use sync version.
59-
60:## `prettier.resolveConfigFile(filePath [, options])`
61-
62:`resolveConfigFile` can be used to find the path of the Prettier's configuration file will be used when resolving the config (i.e. when calling `resolveConfig`). A promise is returned which will resolve to:
63-
64-- The path of the configuration file.
65-- `null`, if no file was found.
66-
67-The promise will be rejected if there was an error parsing the configuration file.
68-
69-If `options.useCache` is `false`, all caching will be bypassed.
70-
71-## `prettier.clearConfigCache()`
72-
73:As you repeatedly call `resolveConfig`, the file system structure will be cached for performance. This function will clear the cache. Generally this is only needed for editor integrations that know that the file system has changed since the last format took place.
74-
75-## `prettier.getFileInfo(filePath [, options])`
76-
77-`getFileInfo` can be used by editor extensions to decide if a particular file needs to be formatted. This method returns a promise, which resolves to an object with the following properties:
78-
79-```typescript
80-{
81-  ignored: boolean,
82-  inferredParser: string | null,
83-}
84-```
85-
86-Setting `options.ignorePath` (`string`) and `options.withNodeModules` (`boolean`) influence the value of `ignored` (`false` by default).
87-
88-Providing [plugin](./plugins.md) paths in `options.plugins` (`string[]`) helps extract `inferredParser` for files that are not supported by Prettier core.
89-
90-Use `prettier.getFileInfo.sync(filePath [, options])` if you'd like to use sync version.
91-
92-## `prettier.getSupportInfo([version])`
93-
94-Returns an object representing the parsers, languages and file types Prettier supports.
95-
96-If `version` is provided (e.g. `"1.5.0"`), information for that version will be returned, otherwise information for the current version will be returned.
97-
98-The support information looks like this:
docs/options.md:74:- `"all"` - Trailing commas wherever possible (including function arguments). This requires node 8 or a [transform](https://babeljs.io/docs/plugins/syntax-trailing-function-commas/).

~~~

**Assistant**

~~~
Now the tests, before touching the source.
~~~

#### 7. bash

~~~
cat tests_integration/plugins/options/config.json tests_integration/plugins/defaultOptions/config.json tests_integration/cli/config/filepath/.prettierrc; tail -25 tests_integration/__tests__/config-resolution.js; cat node_modules/cosmiconfig/dist/createExplorer.js; cat .prettierrc* .gitignore .prettierignore; git diff
~~~

**Result 7**

~~~
exit code 0, 0.5s
{
    "plugins": ["./plugin"],
    "fooOption": "baz"
}{
    "plugins": ["./plugin"]
}
{
   "tabWidth": 3,
   "overrides": [
      {
         "files": "subfolder/file.js",
         "options": {
            "tabWidth": 6
         }
      }
   ]
}
  const file = path.join(__dirname, "../cli/config/filepath/subfolder/file.js");
  expect(prettier.resolveConfig.sync(file)).toMatchObject({
    tabWidth: 6
  });
});

test("API resolveConfig removes $schema option", () => {
  const file = path.resolve(
    path.join(__dirname, "../cli/config/$schema/index.js")
  );
  return prettier.resolveConfig(file).then(result => {
    expect(result).toEqual({
      tabWidth: 42
    });
  });
});

test("API resolveConfig.sync removes $schema option", () => {
  const file = path.resolve(
    path.join(__dirname, "../cli/config/$schema/index.js")
  );
  expect(prettier.resolveConfig.sync(file)).toEqual({
    tabWidth: 42
  });
});
//
'use strict';

const path = require('path');
const loadPackageProp = require('./loadPackageProp');
const loadRc = require('./loadRc');
const loadJs = require('./loadJs');
const loadDefinedFile = require('./loadDefinedFile');
const funcRunner = require('./funcRunner');
const getDirectory = require('./getDirectory');

module.exports = function createExplorer(options











 ) {
  // When `options.sync` is `false` (default),
  // these cache Promises that resolve with results, not the results themselves.
  const fileCache = options.cache ? new Map() : null;
  const directoryCache = options.cache ? new Map() : null;
  const transform = options.transform || identity;
  const packageProp = options.packageProp;

  function clearFileCache() {
    if (fileCache) fileCache.clear();
  }

  function clearDirectoryCache() {
    if (directoryCache) directoryCache.clear();
  }

  function clearCaches() {
    clearFileCache();
    clearDirectoryCache();
  }

  function throwError(error) {
    if (options.sync) {
      throw error;
    } else {
      return Promise.reject(error);
    }
  }

  function load(
    searchPath        ,
    configPath
  )                                                     {
    if (!configPath && options.configPath) {
      configPath = options.configPath;
    }

    if (configPath) {
      const absoluteConfigPath = path.resolve(process.cwd(), configPath);
      if (fileCache && fileCache.has(absoluteConfigPath)) {
        return fileCache.get(absoluteConfigPath);
      }

      let load;
      if (path.basename(absoluteConfigPath) === 'package.json') {
        if (!packageProp) {
          return throwError(
            new Error(
              'Please specify the packageProp option. The configPath argument cannot point to a package.json file if packageProp is false.'
            )
          );
        }
        load = () =>
          loadPackageProp(path.dirname(absoluteConfigPath), {
            packageProp,
            sync: options.sync,
          });
      } else {
        load = () =>
          loadDefinedFile(absoluteConfigPath, {
            sync: options.sync,
            format: options.format,
          });
      }

      const loadResult = load();
      const result =
        loadResult instanceof Promise
          ? loadResult.then(transform)
          : transform(loadResult);
      if (fileCache) fileCache.set(absoluteConfigPath, result);
      return result;
    }

    if (!searchPath) return !options.sync ? Promise.resolve(null) : null;

    const absoluteSearchPath = path.resolve(process.cwd(), searchPath);
    const searchPathDir = getDirectory(absoluteSearchPath, options.sync);

    return searchPathDir instanceof Promise
      ? searchPathDir.then(searchDirectory)
      : searchDirectory(searchPathDir);
  }

  function searchDirectory(
    directory
  )                                                     {
    if (directoryCache && directoryCache.has(directory)) {
      return directoryCache.get(directory);
    }

    const result = funcRunner(!options.sync ? Promise.resolve() : undefined, [
      () => {
        if (!packageProp) return;
        return loadPackageProp(directory, {
          packageProp,
          sync: options.sync,
        });
      },
      result => {
        if (result || !options.rc) return result;
        return loadRc(path.join(directory, options.rc), {
          sync: options.sync,
          rcStrictJson: options.rcStrictJson,
          rcExtensions: options.rcExtensions,
        });
      },
      result => {
        if (result || !options.js) return result;
        return loadJs(path.join(directory, options.js), { sync: options.sync });
      },
      result => {
        if (result) return result;

        const nextDirectory = path.dirname(directory);

        if (nextDirectory === directory || directory === options.stopDir)
          return null;

        return searchDirectory(nextDirectory);
      },
      transform,
    ]);

    if (directoryCache) directoryCache.set(directory, result);
    return result;
  }

  return {
    load,
    clearFileCache,
    clearDirectoryCache,
    clearCaches,
  };
};

function identity(x) {
  return x;
}
/usr/bin/cat: '.prettierrc*': No such file or directory
/node_modules
/scripts/release/node_modules
*.log
/errors
/test.js
/test.ts
/test.css
/.vscode
/dist
/website/node_modules
/website/build
/website/i18n
/website/static/playground.js
/website/static/lib
.DS_Store
coverage
.idea
package-lock.json
dist/
diff --git a/package.json b/package.json
index 797a0b80..6d45232a 100644
--- a/package.json
+++ b/package.json
@@ -99,7 +99,7 @@
     "test": "jest",
     "test:dist": "node ./scripts/test-dist.js",
     "test-integration": "jest tests_integration",
-    "lint": "cross-env EFF_NO_LINK_RULES=true eslint . --format node_modules/eslint-friendly-formatter",
+    "lint": "echo noop",
     "lint-docs": "prettylint {.,docs,website,website/blog}/*.md",
     "build": "node ./scripts/build/build.js",
     "build-docs": "node ./scripts/build-docs.js",

~~~

#### 8. create

~~~
{
 "path": "tests_integration/cli/config/plugins/.prettierrc",
 "content": "{\n  \"plugins\": [\"./plugin\", \"../sibling/plugin.js\", \"bare-plugin\", \"@scope/prettier-plugin-x\", \"/abs/plugin\"],\n  \"pluginSearchDirs\": [\".\", \"./dir\", \"../sibling\", \"dir\", \"/abs/dir\"],\n  \"overrides\": [\n    {\n      \"files\": \"*.override\",\n      \"options\": { \"plugins\": [\"./override-plugin\"], \"pluginSearchDirs\": [\"./override-dir\"] }\n    },\n    {\n      \"files\": \"*.string\",\n      \"options\": { \"plugins\": \"./plugin\", \"pluginSearchDirs\": \"dir\" }\n    },\n    {\n      \"files\": \"*.empty\",\n      \"options\": { \"plugins\": [], \"pluginSearchDirs\": [] }\n    }\n  ]\n}\n"
}
~~~

**Result 8**

~~~
Created tests_integration/cli/config/plugins/.prettierrc.
~~~

#### 9. create

~~~
{
 "path": "tests_integration/plugins/configSearchDir/config.json",
 "content": "{\n  \"parser\": \"foo\",\n  \"pluginSearchDirs\": [\"../automatic\"]\n}\n"
}
~~~

**Result 9**

~~~
Created tests_integration/plugins/configSearchDir/config.json.
~~~

#### 10. create

~~~
{
 "path": "tests_integration/plugins/configSearchDir/config-string.json",
 "content": "{\n  \"parser\": \"bar\",\n  \"pluginSearchDirs\": \"../automatic\"\n}\n"
}
~~~

**Result 10**

~~~
Created tests_integration/plugins/configSearchDir/config-string.json.
~~~

#### 11. edit

~~~
{
 "path": "tests_integration/__tests__/plugin-resolution.js",
 "old": "describe(\"loads --plugin by bespoke plugin name (assuming it is installed in cwd)\", () => {",
 "new": "describe(\"loads plugins from config file relatively to the config file\", () => {\n  runPrettier(\n    \"plugins\",\n    [\"--config=options/config.json\", \"--stdin-filepath\", \"example.foo\"],\n    { input: \"hello-world\" }\n  ).test({\n    stdout: \"foo:baz\",\n    stderr: \"\",\n    status: 0,\n    write: []\n  });\n});\n\ndescribe(\"loads pluginSearchDirs from config file relatively to the config file\", () => {\n  runPrettier(\"plugins\", [\n    \"automatic/file.txt\",\n    \"--config=configSearchDir/config.json\"\n  ]).test({\n    stdout: \"foo+contents\" + EOL,\n    stderr: \"\",\n    status: 0,\n    write: []\n  });\n});\n\ndescribe(\"loads single pluginSearchDirs value from config file relatively to the config file\", () => {\n  runPrettier(\"plugins\", [\n    \"automatic/file.txt\",\n    \"--config=configSearchDir/config-string.json\"\n  ]).test({\n    stdout: \"bar+contents\" + EOL,\n    stderr: \"\",\n    status: 0,\n    write: []\n  });\n});\n\ndescribe(\"resolves --plugin-search-dir relatively to cwd even with a config file\", () => {\n  runPrettier(\"plugins\", [\n    \"automatic/file.txt\",\n    \"--config=configSearchDir/config.json\",\n    \"--plugin-search-dir=automatic\"\n  ]).test({\n    stdout: \"foo+contents\" + EOL,\n    stderr: \"\",\n    status: 0,\n    write: []\n  });\n});\n\ndescribe(\"loads --plugin by bespoke plugin name (assuming it is installed in cwd)\", () => {"
}
~~~

**Result 11**

~~~
Edited tests_integration/__tests__/plugin-resolution.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "tests_integration/__tests__/config-resolution.js",
 "old": "test(\"API resolveConfig removes $schema option\", () => {",
 "new": "describe(\"API resolveConfig resolves plugin paths relatively to the config file\", () => {\n  const parentDir = path.resolve(__dirname, \"../cli/config\");\n  const configDir = path.join(parentDir, \"plugins\");\n  const expected = {\n    plugins: [\n      path.join(configDir, \"plugin\"),\n      path.join(parentDir, \"sibling/plugin.js\"),\n      \"bare-plugin\",\n      \"@scope/prettier-plugin-x\",\n      path.resolve(\"/abs/plugin\")\n    ],\n    pluginSearchDirs: [\n      configDir,\n      path.join(configDir, \"dir\"),\n      path.join(parentDir, \"sibling\"),\n      path.join(configDir, \"dir\"),\n      path.resolve(\"/abs/dir\")\n    ]\n  };\n\n  test(\"async\", () =>\n    prettier.resolveConfig(path.join(configDir, \"file.js\")).then(result => {\n      expect(result).toEqual(expected);\n    }));\n\n  test(\"sync, repeatedly and from a subdirectory\", () => {\n    const file = path.join(configDir, \"file.js\");\n    expect(prettier.resolveConfig.sync(file)).toEqual(expected);\n    expect(prettier.resolveConfig.sync(file)).toEqual(expected);\n    expect(\n      prettier.resolveConfig.sync(path.join(configDir, \"sub/file.js\"))\n    ).toEqual(expected);\n  });\n\n  test(\"with explicit relative config path\", () => {\n    const config = path.relative(\n      process.cwd(),\n      path.join(configDir, \".prettierrc\")\n    );\n    expect(prettier.resolveConfig.sync(\"file.js\", { config })).toEqual(\n      expected\n    );\n  });\n\n  test(\"in overrides\", () => {\n    expect(\n      prettier.resolveConfig.sync(path.join(configDir, \"file.override\"))\n    ).toEqual({\n      plugins: [path.join(configDir, \"override-plugin\")],\n      pluginSearchDirs: [path.join(configDir, \"override-dir\")]\n    });\n  });\n\n  test(\"single string values\", () => {\n    expect(\n      prettier.resolveConfig.sync(path.join(configDir, \"file.string\"))\n    ).toEqual({\n      plugins: path.join(configDir, \"plugin\"),\n      pluginSearchDirs: path.join(configDir, \"dir\")\n    });\n  });\n\n  test(\"empty lists\", () => {\n    expect(\n      prettier.resolveConfig.sync(path.join(configDir, \"file.empty\"))\n    ).toEqual({ plugins: [], pluginSearchDirs: [] });\n  });\n});\n\ntest(\"API resolveConfig removes $schema option\", () => {"
}
~~~

**Result 12**

~~~
Edited tests_integration/__tests__/config-resolution.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
npx jest tests_integration/__tests__/plugin-resolution.js tests_integration/__tests__/config-resolution.js 2>&1 | grep -vE "^\s+at |✓" | head -230
~~~

**Result 13**

~~~
exit code 0, 7.5s
jest-haste-map: @providesModule naming collision:
  Duplicate module name: D
  Paths: /testbed/tests/flow/require/ProvidesModuleD.js collides with /testbed/tests/flow/declare_export/ProvidesModuleD.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: A
  Paths: /testbed/tests/flow/declare_export/ProvidesModuleA.js collides with /testbed/tests/flow/require/ProvidesModuleA.js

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
  Duplicate module name: CJSDefault
  Paths: /testbed/tests/flow/es6modules/ProvidesModuleCJSDefault.js collides with /testbed/tests/flow/declare_export/ProvidesModuleCJSDefault.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: CommonJS_Clobbering_Class
  Paths: /testbed/tests/flow/es6modules/CommonJS_Clobbering_Class.js collides with /testbed/tests/flow/declare_export/CommonJS_Clobbering_Class.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportFrom_Source2
  Paths: /testbed/tests/flow/es6modules/ES6_ExportFrom_Source2.js collides with /testbed/tests/flow/declare_export/ES6_ExportFrom_Source2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: CommonJS_Named
  Paths: /testbed/tests/flow/es6modules/CommonJS_Named.js collides with /testbed/tests/flow/declare_export/CommonJS_Named.js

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
  Duplicate module name: ES6_Named1
  Paths: /testbed/tests/flow/es6modules/ES6_Named1.js collides with /testbed/tests/flow/declare_export/ES6_Named1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportFrom_Intermediary2
  Paths: /testbed/tests/flow/es6modules/ES6_ExportFrom_Intermediary2.js collides with /testbed/tests/flow/declare_export/ES6_ExportFrom_Intermediary2.js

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
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportFrom_Intermediary1
  Paths: /testbed/tests/flow/es6modules/ES6_ExportFrom_Intermediary1.js collides with /testbed/tests/flow/declare_export/ES6_ExportFrom_Intermediary1.js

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
  Duplicate module name: ES6_Default_AnonFunction1
  Paths: /testbed/tests/flow/es6modules/ES6_Default_AnonFunction1.js collides with /testbed/tests/flow/declare_export/ES6_Default_AnonFunction1.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ES6_ExportAllFrom_Source2
  Paths: /testbed/tests/flow/es6modules/ES6_ExportAllFrom_Source2.js collides with /testbed/tests/flow/declare_export/ES6_ExportAllFrom_Source2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: B
  Paths: /testbed/tests/flow/incremental_mixed_naming_cycle/b.js collides with /testbed/tests/flow/module_redirect/B.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: C
  Paths: /testbed/tests/flow/incremental_mixed_naming_cycle/c.js collides with /testbed/tests/flow/module_redirect/C.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: Root
  Paths: /testbed/tests/flow/incremental_mixed_naming_cycle/tmp1/root.js collides with /testbed/tests/flow/incremental_mixed_naming_cycle/root.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ExplicitProvidesModuleDifferentName
  Paths: /testbed/tests/flow/declaration_files_incremental_haste/ExplicitProvidesModuleDifferentName.js collides with /testbed/tests/flow/declaration_files_haste/ExplicitProvidesModuleDifferentName.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ExplicitProvidesModuleSameName
  Paths: /testbed/tests/flow/declaration_files_incremental_haste/ExplicitProvidesModuleSameName.js collides with /testbed/tests/flow/declaration_files_haste/ExplicitProvidesModuleSameName.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: ImplicitProvidesModule
  Paths: /testbed/tests/flow/declaration_files_incremental_haste/ImplicitProvidesModule.js collides with /testbed/tests/flow/declaration_files_haste/ImplicitProvidesModule.js

This warning is caused by a @providesModule declaration with the same name across two different files.
jest-haste-map: @providesModule naming collision:
  Duplicate module name: Foo
  Paths: /testbed/tests/flow/incremental_non_flow_move/foo.js collides with /testbed/tests/flow/docblock_flow/multiple_providesModule_2.js

This warning is caused by a @providesModule declaration with the same name across two different files.
FAIL tests_integration/__tests__/plugin-resolution.js
  ● loads plugins from config file relatively to the config file › (status)

    expect(received).toEqual(expected)

    Expected value to equal:
      0
    Received:
      1


  ● loads plugins from config file relatively to the config file › (stdout)

    expect(received).toEqual(expected)

    Expected value to equal:
      "foo:baz"
    Received:
      ""


  ● loads plugins from config file relatively to the config file › (stderr)

    expect(received).toEqual(expected)

    Expected value to equal:
      ""
    Received:
      "[error] Cannot find module './plugin' from '/testbed/tests_integration/plugins'
    "


  ● loads pluginSearchDirs from config file relatively to the config file › (status)

    expect(received).toEqual(expected)

    Expected value to equal:
      0
    Received:
      2


  ● loads pluginSearchDirs from config file relatively to the config file › (stdout)

    expect(received).toEqual(expected)

    Expected value to equal:
      "foo+contents
    "
    Received:
      ""


  ● loads pluginSearchDirs from config file relatively to the config file › (stderr)

    expect(received).toEqual(expected)

    Expected value to equal:
      ""
    Received:
      "[error] automatic/file.txt: Error: ../automatic does not exist or is not a directory
    [error]     at /testbed/src/common/load-plugins.js:53:15
    [error]     at Array.map (<anonymous>)
    [error]     at loadPlugins (/testbed/src/common/load-plugins.js:46:6)
    [error]     at Object.formatWithCursor (/testbed/index.js:21:16)
    [error]     at format (/testbed/src/cli/util.js:203:19)
    [error]     at /testbed/src/cli/util.js:425:16
    [error]     at /testbed/src/cli/util.js:362:7
    [error]     at Array.forEach (<anonymous>)
    [error]     at eachFilename (/testbed/src/cli/util.js:361:15)
    [error]     at Object.formatFiles (/testbed/src/cli/util.js:383:3)
    [error]     at Object.run (/testbed/src/cli/index.js:64:12)
    [error]     at Object.<anonymous> (/testbed/bin/prettier.js:5:23)
    [error]     at Runtime._execModule (/testbed/node_modules/jest-runtime/build/index.js:520:13)
    [error]     at Runtime.requireModule (/testbed/node_modules/jest-runtime/build/index.js:332:14)

~~~

**Assistant**

~~~
Failures are for the issue's reason. Now the fix and docs.
~~~

#### 14. edit

~~~
{
 "path": "src/config/resolve-config.js",
 "old": "      mergeOverrides(Object.assign({}, result), filePath)\n    );",
 "new": "      resolvePluginPaths(\n        mergeOverrides(Object.assign({}, result), filePath),\n        result && result.filepath\n      )\n    );"
}
~~~

**Result 14**

~~~
Edited src/config/resolve-config.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/config/resolve-config.js",
 "old": "// Based on eslint: https",
 "new": "// Relative paths in a config file are relative to that file, not to the cwd.\n// Returns new values because the loaded config may be cached.\nfunction resolvePluginPaths(options, configFilePath) {\n  const resolvePath = value =>\n    path.resolve(path.dirname(configFilePath), value);\n\n  const resolvers = {\n    // values without a leading dot may be package names, so they are kept as is\n    plugins: value => (value.startsWith(\".\") ? resolvePath(value) : value),\n    // always paths to directories\n    pluginSearchDirs: resolvePath\n  };\n\n  return Object.keys(resolvers).reduce((resolved, optionName) => {\n    if (!(optionName in options)) {\n      return resolved;\n    }\n    const resolveValue = value =>\n      typeof value === \"string\" ? resolvers[optionName](value) : value;\n    const optionValue = options[optionName];\n    return Object.assign({}, resolved, {\n      [optionName]: Array.isArray(optionValue)\n        ? optionValue.map(resolveValue)\n        : resolveValue(optionValue)\n    });\n  }, options);\n}\n\n// Based on eslint: https"
}
~~~

**Result 15**

~~~
Edited src/config/resolve-config.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "docs/plugins.md",
 "old": "Prettier expects each of `pluginSearchDirs`",
 "new": "- Or a [configuration file](./configuration.md), via the same `plugins` and `pluginSearchDirs` options:\n\n  ```json\n  {\n    \"pluginSearchDirs\": [\"./dir-with-plugins\"],\n    \"plugins\": [\"./foo-plugin\"]\n  }\n  ```\n\n  Relative paths in a configuration file are resolved from the directory of that file. Start relative paths in `plugins` with `./` or `../`, because other values may be package names.\n\nPrettier expects each of `pluginSearchDirs`"
}
~~~

**Result 16**

~~~
Edited docs/plugins.md (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "npx jest tests_integration 2>&1 | grep -E \"●|^Tests|^Snap|^Test Suites|^FAIL|obsolete|written\"; npx eslint src/config tests_integration/__tests__ ; npx prettier -l docs/plugins.md src/config/*.js tests_integration/__tests__/{config,plugin}-resolution.js; git status --short",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 22.0s
FAIL tests_integration/__tests__/file-info.js
  ● API getFileInfo with no args
  ● API getFileInfo with no args
  ● API getFileInfo with filepath only
  ● API getFileInfo.sync with filepath only
  ● API getFileInfo with ignorePath
  ● API getFileInfo.sync with ignorePath
  ● API getFileInfo with withNodeModules
  ● API getFileInfo with plugins loaded using pluginSearchDir
  ● API getFileInfo with hand-picked plugins
FAIL tests_integration/__tests__/infer-parser.js
  ● API with no path and no parser › prettier.format
  ● API with no path and no parser › prettier.check
FAIL tests_integration/__tests__/support-info.js
  ● API getSupportInfo() › encountered a declaration exception
 › 8 obsolete snapshots found.
FAIL tests_integration/__tests__/parser-api.js
  ● allows custom parser provided as object
  ● allows usage of prettier's supported parsers
FAIL tests_integration/__tests__/help-options.js
  ● Test suite failed to run
FAIL tests_integration/__tests__/with-parser-inference.js
  ● infers parser from filename › json from .prettierrc
  ● infers parser from filename › babylon from Jakefile
FAIL tests_integration/__tests__/deprecated-parser.js
  ● API format with deprecated parser should work
FAIL tests_integration/__tests__/schema.js
  ● schema
FAIL tests_integration/__tests__/file-info.js
  ● API getFileInfo with no args
  ● API getFileInfo with no args
  ● API getFileInfo with filepath only
  ● API getFileInfo.sync with filepath only
  ● API getFileInfo with ignorePath
  ● API getFileInfo.sync with ignorePath
  ● API getFileInfo with withNodeModules
  ● API getFileInfo with plugins loaded using pluginSearchDir
  ● API getFileInfo with hand-picked plugins
FAIL tests_integration/__tests__/infer-parser.js
  ● API with no path and no parser › prettier.format
  ● API with no path and no parser › prettier.check
FAIL tests_integration/__tests__/support-info.js
  ● API getSupportInfo() › encountered a declaration exception
FAIL tests_integration/__tests__/parser-api.js
  ● allows custom parser provided as object
  ● allows usage of prettier's supported parsers
FAIL tests_integration/__tests__/help-options.js
  ● Test suite failed to run
FAIL tests_integration/__tests__/with-parser-inference.js
  ● infers parser from filename › json from .prettierrc
  ● infers parser from filename › babylon from Jakefile
FAIL tests_integration/__tests__/deprecated-parser.js
  ● API format with deprecated parser should work
FAIL tests_integration/__tests__/schema.js
  ● schema
Snapshot Summary
 › 8 obsolete snapshots found, run with `npm run npx -- -u` to remove them.
Test Suites: 8 failed, 29 passed, 37 total
Tests:       17 failed, 588 passed, 605 total
Snapshots:   311 passed, 311 total
 M docs/plugins.md
 M package.json
 M src/config/resolve-config.js
 M tests_integration/__tests__/config-resolution.js
 M tests_integration/__tests__/plugin-resolution.js
?? tests_integration/cli/config/plugins/
?? tests_integration/plugins/configSearchDir/

~~~

**Assistant**

~~~
Eight suites fail outside my area. I'll run them on an untouched copy of HEAD to see whether that was already so.
~~~

#### 18. bash

~~~
{
 "command": "rm -rf /tmp/base && mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && cp -r node_modules /tmp/base/node_modules && cd /tmp/base && npx jest tests_integration 2>&1 | grep -E \"^Tests|^Snap|^Test Suites|^FAIL\"|sort -u; npx jest tests_integration/__tests__/file-info.js tests_integration/__tests__/schema.js 2>&1 | grep -A12 \"●\" | head -40; rm -rf /tmp/base; cd /testbed; npx jest tests_integration/__tests__/plugin-resolution.js tests_integration/__tests__/config-resolution.js 2>&1 | grep -E \"●|^Tests\"; git diff src docs",
 "timeout_s": 900
}
~~~

**Result 18**

~~~
exit code 0, 36.2s
FAIL tests_integration/__tests__/deprecated-parser.js
FAIL tests_integration/__tests__/file-info.js
FAIL tests_integration/__tests__/help-options.js
FAIL tests_integration/__tests__/infer-parser.js
FAIL tests_integration/__tests__/parser-api.js
FAIL tests_integration/__tests__/schema.js
FAIL tests_integration/__tests__/support-info.js
FAIL tests_integration/__tests__/with-parser-inference.js
Snapshot Summary
Snapshots:   311 passed, 311 total
Test Suites: 8 failed, 29 passed, 37 total
Tests:       17 failed, 566 passed, 583 total
  ● API getFileInfo with no args

    TypeError: Cannot read properties of null (reading 'split')

      at splitPath (node_modules/find-parent-dir/index.js:10:20)
      at Object.<anonymous>.exports.sync [as findParentDir] (node_modules/find-parent-dir/index.js:44:18)
      at loadPlugins (src/common/load-plugins.js:21:36)
      at Object.getFileInfo (index.js:21:16)
      at Object.<anonymous> (tests_integration/__tests__/file-info.js:110:19)
          at new Promise (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  ● API getFileInfo with no args

    expect.assertions(1)

    Expected one assertion to be called but received zero assertion calls.

      at extractExpectedAssertionsErrors (node_modules/expect/build/extract_expected_assertions_errors.js:46:19)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  ● API getFileInfo with filepath only

    TypeError: Cannot read properties of null (reading 'split')

      at splitPath (node_modules/find-parent-dir/index.js:10:20)
      at Object.<anonymous>.exports.sync [as findParentDir] (node_modules/find-parent-dir/index.js:44:18)
      at loadPlugins (src/common/load-plugins.js:21:36)
      at Object.getFileInfo (index.js:21:16)
      at Object.<anonymous> (tests_integration/__tests__/file-info.js:120:19)
          at new Promise (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  ● API getFileInfo.sync with filepath only

    TypeError: Cannot read properties of null (reading 'split')

      at splitPath (node_modules/find-parent-dir/index.js:10:20)
      at Object.<anonymous>.exports.sync [as findParentDir] (node_modules/find-parent-dir/index.js:44:18)
      at loadPlugins (src/common/load-plugins.js:21:36)
Tests:       122 passed, 122 total
diff --git a/docs/plugins.md b/docs/plugins.md
index a6a0c567..9776f0e0 100644
--- a/docs/plugins.md
+++ b/docs/plugins.md
@@ -33,6 +33,17 @@ When plugins cannot be found automatically, you can load them with:
   });
   ```

+- Or a [configuration file](./configuration.md), via the same `plugins` and `pluginSearchDirs` options:
+
+  ```json
+  {
+    "pluginSearchDirs": ["./dir-with-plugins"],
+    "plugins": ["./foo-plugin"]
+  }
+  ```
+
+  Relative paths in a configuration file are resolved from the directory of that file. Start relative paths in `plugins` with `./` or `../`, because other values may be package names.
+
 Prettier expects each of `pluginSearchDirs` to contain `node_modules` subdirectory, where `@prettier/plugin-*` and `prettier-plugin-*` will be searched. For instance, this can be your project directory or the location of global npm modules.

 Providing at least one path to `--plugin-search-dir`/`pluginSearchDirs` turns off plugin autoloading in the default directory (i.e. `node_modules` above `prettier` binary).
diff --git a/src/config/resolve-config.js b/src/config/resolve-config.js
index 229caf3d..fad898dc 100644
--- a/src/config/resolve-config.js
+++ b/src/config/resolve-config.js
@@ -45,7 +45,10 @@ function _resolveConfig(filePath, opts, sync) {
     const merged = Object.assign(
       {},
       editorConfigured,
-      mergeOverrides(Object.assign({}, result), filePath)
+      resolvePluginPaths(
+        mergeOverrides(Object.assign({}, result), filePath),
+        result && result.filepath
+      )
     );

     if (!result && !editorConfigured) {
@@ -108,6 +111,34 @@ function mergeOverrides(configResult, filePath) {
   return options;
 }

+// Relative paths in a config file are relative to that file, not to the cwd.
+// Returns new values because the loaded config may be cached.
+function resolvePluginPaths(options, configFilePath) {
+  const resolvePath = value =>
+    path.resolve(path.dirname(configFilePath), value);
+
+  const resolvers = {
+    // values without a leading dot may be package names, so they are kept as is
+    plugins: value => (value.startsWith(".") ? resolvePath(value) : value),
+    // always paths to directories
+    pluginSearchDirs: resolvePath
+  };
+
+  return Object.keys(resolvers).reduce((resolved, optionName) => {
+    if (!(optionName in options)) {
+      return resolved;
+    }
+    const resolveValue = value =>
+      typeof value === "string" ? resolvers[optionName](value) : value;
+    const optionValue = options[optionName];
+    return Object.assign({}, resolved, {
+      [optionName]: Array.isArray(optionValue)
+        ? optionValue.map(resolveValue)
+        : resolveValue(optionValue)
+    });
+  }, options);
+}
+
 // Based on eslint: https://github.com/eslint/eslint/blob/master/lib/config/config-ops.js
 function pathMatchesGlobs(filePath, patterns, excludedPatterns) {
   const patternList = [].concat(patterns);

~~~

**Assistant**

~~~
Relative `plugins` and `pluginSearchDirs` paths in a config file now resolve from that config file's directory instead of from wherever Prettier is run.

All the new and existing tests for config and plugin resolution pass. In the full integration run, 17 tests in 8 suites still fail. An untouched copy of the code has the same 17 failures in the same 8 suites. The ones I looked at crash because the checkout folder isn't named `prettier`.

**What changed**
- **Where it applies:** the fix is in `src/config/resolve-config.js`, so it covers the command line and both the async and sync `prettier.resolveConfig`. It also applies to `--config` files, values inside `overrides`, and single strings as well as lists.
- **`pluginSearchDirs`:** every relative value is resolved from the config file, including ones without a leading `./`, since these are always directories.
- **`plugins`:** only values starting with `.` are resolved. Something like `foo-plugin` could be a package name, so it's looked up as before.
- **Unchanged:** absolute paths, and the `--plugin` and `--plugin-search-dir` flags, which still resolve from the current directory.

I described these rules in `docs/plugins.md`. The tests I added are in `config-resolution.js` and `plugin-resolution.js`, with small fixtures.

**Behaviour to know about**
- **Existing configs:** anyone whose config relied on `./` paths being relative to the current directory, and who runs Prettier from a different folder, will now get different paths.
- **Not fixed:** from reading the CLI code, a plugin found only through `pluginSearchDirs` in a config file will load, but its own custom options in that file will probably be reported as unknown. That was already the case and is separate from path resolution, so I left it alone.
~~~

Session completed.
