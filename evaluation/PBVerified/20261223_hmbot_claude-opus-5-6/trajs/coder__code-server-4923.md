# coder__code-server-4923

Local evaluation result: unresolved.

Submitted patch SHA-256: `bb6c8fe5823b11a885a5c9b15840bf63dc391f73450c2505ba19a88912859ae9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rn "socket" src test/unit docs --include=*.ts --include=*.md -il; cat src/node/app.ts; cat test/unit/node/app.test.ts; grep -n '"test\|"lint\|"build' package.json; ls test test/unit test/unit/node
~~~

**Result 1**

~~~
exit code 0, 0.5s
78658f1c refactor: remove folder/workspace from vsCodeCliArgs (#4932)
b0181120 chore(deps): update actions/download-artifact action to v3 (#4937)
0e78a147 feat: github-auth flag (#4926)
 D .dockerignore
src/node/wsRouter.ts
src/node/util.ts
src/node/entry.ts
src/node/routes/index.ts
src/node/routes/pathProxy.ts
src/node/routes/vscode.ts
src/node/routes/errors.ts
src/node/main.ts
src/node/socket.ts
src/node/app.ts
src/node/http.ts
src/node/plugin.ts
src/node/cli.ts
src/node/coder_cloud.ts
test/unit/node/routes/health.test.ts
test/unit/node/socket.test.ts
test/unit/node/app.test.ts
test/unit/node/cli.test.ts
test/unit/node/plugin.test.ts
docs/FAQ.md
docs/README.md
docs/ipad.md
docs/guide.md
docs/CONTRIBUTING.md
docs/requirements.md
import { logger } from "@coder/logger"
import compression from "compression"
import express, { Express } from "express"
import { promises as fs } from "fs"
import http from "http"
import * as httpolyglot from "httpolyglot"
import { Disposable } from "../common/emitter"
import * as util from "../common/util"
import { DefaultedArgs } from "./cli"
import { disposer } from "./http"
import { isNodeJSErrnoException } from "./util"
import { handleUpgrade } from "./wsRouter"

type ListenOptions = Pick<DefaultedArgs, "socket" | "port" | "host">

export interface App extends Disposable {
  /** Handles regular HTTP requests. */
  router: Express
  /** Handles websocket requests. */
  wsRouter: Express
  /** The underlying HTTP server. */
  server: http.Server
}

const listen = (server: http.Server, { host, port, socket }: ListenOptions) => {
  return new Promise<void>(async (resolve, reject) => {
    server.on("error", reject)

    const onListen = () => {
      // Promise resolved earlier so this is an unrelated error.
      server.off("error", reject)
      server.on("error", (err) => util.logError(logger, "http server error", err))

      resolve()
    }

    if (socket) {
      try {
        await fs.unlink(socket)
      } catch (error: any) {
        handleArgsSocketCatchError(error)
      }

      server.listen(socket, onListen)
    } else {
      // [] is the correct format when using :: but Node errors with them.
      server.listen(port, host.replace(/^\[|\]$/g, ""), onListen)
    }
  })
}

/**
 * Create an Express app and an HTTP/S server to serve it.
 */
export const createApp = async (args: DefaultedArgs): Promise<App> => {
  const router = express()
  router.use(compression())

  const server = args.cert
    ? httpolyglot.createServer(
        {
          cert: args.cert && (await fs.readFile(args.cert.value)),
          key: args["cert-key"] && (await fs.readFile(args["cert-key"])),
        },
        router,
      )
    : http.createServer(router)

  const dispose = disposer(server)

  await listen(server, args)

  const wsRouter = express()
  handleUpgrade(wsRouter, server)

  return { router, wsRouter, server, dispose }
}

/**
 * Get the address of a server as a string (protocol *is* included) while
 * ensuring there is one (will throw if there isn't).
 *
 * The address might be a URL or it might be a pipe or socket path.
 */
export const ensureAddress = (server: http.Server, protocol: string): URL | string => {
  const addr = server.address()

  if (!addr) {
    throw new Error("Server has no address")
  }

  if (typeof addr !== "string") {
    return new URL(`${protocol}://${addr.address}:${addr.port}`)
  }

  // If this is a string then it is a pipe or Unix socket.
  return addr
}

/**
 * Handles error events from the server.
 *
 * If the outlying Promise didn't resolve
 * then we reject with the error.
 *
 * Otherwise, we log the error.
 *
 * We extracted into a function so that we could
 * test this logic more easily.
 */
export const handleServerError = (resolved: boolean, err: Error, reject: (err: Error) => void) => {
  // Promise didn't resolve earlier so this means it's an error
  // that occurs before the server can successfully listen.
  // Possibly triggered by listening on an invalid port or socket.
  if (!resolved) {
    reject(err)
  } else {
    // Promise resolved earlier so this is an unrelated error.
    util.logError(logger, "http server error", err)
  }
}

/**
 * Handles the error that occurs in the catch block
 * after we try fs.unlink(args.socket).
 *
 * We extracted into a function so that we could
 * test this logic more easily.
 */
export const handleArgsSocketCatchError = (error: any) => {
  if (!isNodeJSErrnoException(error) || error.code !== "ENOENT") {
    logger.error(error.message ? error.message : error)
  }
}
import { logger } from "@coder/logger"
import { promises } from "fs"
import * as http from "http"
import * as https from "https"
import * as path from "path"
import { createApp, ensureAddress, handleArgsSocketCatchError, handleServerError } from "../../../src/node/app"
import { OptionalString, setDefaults } from "../../../src/node/cli"
import { generateCertificate } from "../../../src/node/util"
import { clean, mockLogger, getAvailablePort, tmpdir } from "../../utils/helpers"

describe("createApp", () => {
  let unlinkSpy: jest.SpyInstance
  let port: number
  let tmpDirPath: string
  let tmpFilePath: string

  beforeAll(async () => {
    mockLogger()

    const testName = "unlink-socket"
    await clean(testName)
    tmpDirPath = await tmpdir(testName)
    tmpFilePath = path.join(tmpDirPath, "unlink-socket-file")
  })

  beforeEach(async () => {
    // NOTE:@jsjoeio
    // Be mindful when spying.
    // You can't spy on fs functions if you do import * as fs
    // You have to import individually, like we do here with promises
    // then you can spy on those modules methods, like unlink.
    // See: https://github.com/aelbore/esbuild-jest/issues/26#issuecomment-893763840
    unlinkSpy = jest.spyOn(promises, "unlink")
    port = await getAvailablePort()
  })

  afterEach(() => {
    jest.clearAllMocks()
  })

  it("should return an Express app, a WebSockets Express app and an http server", async () => {
    const defaultArgs = await setDefaults({
      port,
    })
    const app = await createApp(defaultArgs)

    // This doesn't check much, but it's a good sanity check
    // to ensure we actually get back values from createApp
    expect(app.router).not.toBeNull()
    expect(app.wsRouter).not.toBeNull()
    expect(app.server).toBeInstanceOf(http.Server)

    // Cleanup
    app.dispose()
  })

  it("should handle error events on the server", async () => {
    const defaultArgs = await setDefaults({
      port,
    })

    const app = await createApp(defaultArgs)

    const testError = new Error("Test error")
    // We can easily test how the server handles errors
    // By emitting an error event
    // Ref: https://stackoverflow.com/a/33872506/3015595
    app.server.emit("error", testError)
    expect(logger.error).toHaveBeenCalledTimes(1)
    expect(logger.error).toHaveBeenCalledWith(`http server error: ${testError.message} ${testError.stack}`)

    // Cleanup
    app.dispose()
  })

  it("should reject errors that happen before the server can listen", async () => {
    // We listen on an invalid port
    // causing the app to reject the Promise called at startup
    const port = 2
    const defaultArgs = await setDefaults({
      port,
    })

    async function masterBall() {
      const app = await createApp(defaultArgs)

      const testError = new Error("Test error")

      app.server.emit("error", testError)

      // Cleanup
      app.dispose()
    }

    expect(() => masterBall()).rejects.toThrow(`listen EACCES: permission denied 127.0.0.1:${port}`)
  })

  it("should unlink a socket before listening on the socket", async () => {
    await promises.writeFile(tmpFilePath, "")
    const defaultArgs = await setDefaults({
      socket: tmpFilePath,
    })

    const app = await createApp(defaultArgs)

    expect(unlinkSpy).toHaveBeenCalledTimes(1)
    app.dispose()
  })

  it("should create an https server if args.cert exists", async () => {
    const testCertificate = await generateCertificate("localhost")
    const cert = new OptionalString(testCertificate.cert)
    const defaultArgs = await setDefaults({
      port,
      cert,
      ["cert-key"]: testCertificate.certKey,
    })
    const app = await createApp(defaultArgs)

    // This doesn't check much, but it's a good sanity check
    // to ensure we actually get an https.Server
    expect(app.server).toBeInstanceOf(https.Server)

    // Cleanup
    app.dispose()
  })
})

describe("ensureAddress", () => {
  let mockServer: http.Server

  beforeEach(() => {
    mockServer = http.createServer()
  })

  afterEach(() => {
    mockServer.close()
  })

  it("should throw and error if no address", () => {
    expect(() => ensureAddress(mockServer, "http")).toThrow("Server has no address")
  })
  it("should return the address if it exists", async () => {
    mockServer.address = () => "http://localhost:8080/"
    const address = ensureAddress(mockServer, "http")
    expect(address.toString()).toBe(`http://localhost:8080/`)
  })
})

describe("handleServerError", () => {
  beforeAll(() => {
    mockLogger()
  })

  afterEach(() => {
    jest.clearAllMocks()
  })

  it("should call reject if resolved is false", async () => {
    const resolved = false
    const reject = jest.fn((err: Error) => undefined)
    const error = new Error("handleServerError Error")

    handleServerError(resolved, error, reject)

    expect(reject).toHaveBeenCalledTimes(1)
    expect(reject).toHaveBeenCalledWith(error)
  })

  it("should log an error if resolved is true", async () => {
    const resolved = true
    const reject = jest.fn((err: Error) => undefined)
    const error = new Error("handleServerError Error")

    handleServerError(resolved, error, reject)

    expect(logger.error).toHaveBeenCalledTimes(1)
    expect(logger.error).toHaveBeenCalledWith(`http server error: ${error.message} ${error.stack}`)
  })
})

describe("handleArgsSocketCatchError", () => {
  beforeAll(() => {
    mockLogger()
  })

  afterEach(() => {
    jest.clearAllMocks()
  })

  it("should log an error if its not an NodeJS.ErrnoException", () => {
    const error = new Error()

    handleArgsSocketCatchError(error)

    expect(logger.error).toHaveBeenCalledTimes(1)
    expect(logger.error).toHaveBeenCalledWith(error)
  })

  it("should log an error if its not an NodeJS.ErrnoException (and the error has a message)", () => {
    const errorMessage = "handleArgsSocketCatchError Error"
    const error = new Error(errorMessage)

    handleArgsSocketCatchError(error)

    expect(logger.error).toHaveBeenCalledTimes(1)
    expect(logger.error).toHaveBeenCalledWith(errorMessage)
  })

  it("should not log an error if its a iNodeJS.ErrnoException", () => {
    const error: NodeJS.ErrnoException = new Error()
    error.code = "ENOENT"

    handleArgsSocketCatchError(error)

    expect(logger.error).toHaveBeenCalledTimes(0)
  })

  it("should log an error if the code is not ENOENT (and the error has a message)", () => {
    const errorMessage = "no access"
    const error: NodeJS.ErrnoException = new Error()
    error.code = "EACCESS"
    error.message = errorMessage

    handleArgsSocketCatchError(error)

    expect(logger.error).toHaveBeenCalledTimes(1)
    expect(logger.error).toHaveBeenCalledWith(errorMessage)
  })

  it("should log an error if the code is not ENOENT", () => {
    const error: NodeJS.ErrnoException = new Error()
    error.code = "EACCESS"

    handleArgsSocketCatchError(error)

    expect(logger.error).toHaveBeenCalledTimes(1)
    expect(logger.error).toHaveBeenCalledWith(error)
  })
})
13:    "build": "./ci/build/build-code-server.sh",
14:    "build:vscode": "./ci/build/build-vscode.sh",
20:    "test:e2e": "VSCODE_IPC_HOOK_CLI= ./ci/dev/test-e2e.sh",
21:    "test:standalone-release": "./ci/build/test-standalone-release.sh",
22:    "test:unit": "./ci/dev/test-unit.sh --forceExit --detectOpenHandles",
23:    "test:scripts": "./ci/dev/test-scripts.sh",
29:    "lint": "./ci/dev/lint.sh",
30:    "test": "echo 'Run yarn test:unit or yarn test:e2e' && exit 1",
127:    "testEnvironment": "node",
128:    "testPathIgnorePatterns": [
133:      "test/e2e"
test:
e2e
node_modules
package.json
playwright.config.ts
scripts
tsconfig.json
unit
utils
yarn.lock

test/unit:
common
helpers.test.ts
node

test/unit/node:
app.test.ts
cli.test.ts
constants.test.ts
http.test.ts
plugin.test.ts
proxy.test.ts
routes
settings.test.ts
socket.test.ts
test-plugin
update.test.ts
util.test.ts

~~~

#### 2. bash

~~~
cd /testbed; cat src/node/cli.ts; grep -rn -i "socket" test/unit/node/cli.test.ts test/unit/node/util.test.ts docs CHANGELOG.md src/node/main.ts src/node/entry.ts src/node/util.ts src/node/wrapper.ts
~~~

**Result 2**

~~~
exit code 0, 0.1s
import { field, Level, logger } from "@coder/logger"
import { promises as fs } from "fs"
import yaml from "js-yaml"
import * as os from "os"
import * as path from "path"
import { canConnect, generateCertificate, generatePassword, humanPath, paths, isNodeJSErrnoException } from "./util"

const DEFAULT_SOCKET_PATH = path.join(os.tmpdir(), "vscode-ipc")

export enum Feature {
  // No current experimental features!
  Placeholder = "placeholder",
}

export enum AuthType {
  Password = "password",
  None = "none",
}

export class Optional<T> {
  public constructor(public readonly value?: T) {}
}

export enum LogLevel {
  Trace = "trace",
  Debug = "debug",
  Info = "info",
  Warn = "warn",
  Error = "error",
}

export class OptionalString extends Optional<string> {}

/**
 * Arguments that the user explicitly provided on the command line.  All
 * arguments must be optional.
 *
 * For arguments with defaults see DefaultedArgs.
 */
export interface UserProvidedArgs {
  config?: string
  auth?: AuthType
  password?: string
  "hashed-password"?: string
  cert?: OptionalString
  "cert-host"?: string
  "cert-key"?: string
  "disable-update-check"?: boolean
  enable?: string[]
  help?: boolean
  host?: string
  locale?: string
  port?: number
  json?: boolean
  log?: LogLevel
  open?: boolean
  "bind-addr"?: string
  socket?: string
  version?: boolean
  "proxy-domain"?: string[]
  "reuse-window"?: boolean
  "new-window"?: boolean
  "ignore-last-opened"?: boolean
  link?: OptionalString
  verbose?: boolean
  /* Positional arguments. */
  _?: string[]

  // VS Code flags.
  "disable-telemetry"?: boolean
  force?: boolean
  "user-data-dir"?: string
  "enable-proposed-api"?: string[]
  "extensions-dir"?: string
  "builtin-extensions-dir"?: string
  "install-extension"?: string[]
  "uninstall-extension"?: string[]
  "list-extensions"?: boolean
  "locate-extension"?: string[]
  "show-versions"?: boolean
  category?: string
  "github-auth"?: string
}

interface Option<T> {
  type: T
  /**
   * Short flag for the option.
   */
  short?: string
  /**
   * Whether the option is a path and should be resolved.
   */
  path?: boolean
  /**
   * Description of the option. Leave blank to hide the option.
   */
  description?: string

  /**
   * If marked as deprecated, the option is marked as deprecated in help.
   */
  deprecated?: boolean
}

type OptionType<T> = T extends boolean
  ? "boolean"
  : T extends OptionalString
  ? typeof OptionalString
  : T extends LogLevel
  ? typeof LogLevel
  : T extends AuthType
  ? typeof AuthType
  : T extends number
  ? "number"
  : T extends string
  ? "string"
  : T extends string[]
  ? "string[]"
  : "unknown"

type Options<T> = {
  [P in keyof T]: Option<OptionType<T[P]>>
}

const options: Options<Required<UserProvidedArgs>> = {
  auth: { type: AuthType, description: "The type of authentication to use." },
  password: {
    type: "string",
    description: "The password for password authentication (can only be passed in via $PASSWORD or the config file).",
  },
  "hashed-password": {
    type: "string",
    description:
      "The password hashed with argon2 for password authentication (can only be passed in via $HASHED_PASSWORD or the config file). \n" +
      "Takes precedence over 'password'.",
  },
  cert: {
    type: OptionalString,
    path: true,
    description: "Path to certificate. A self signed certificate is generated if none is provided.",
  },
  "cert-host": {
    type: "string",
    description: "Hostname to use when generating a self signed certificate.",
  },
  "cert-key": { type: "string", path: true, description: "Path to certificate key when using non-generated cert." },
  "disable-telemetry": { type: "boolean", description: "Disable telemetry." },
  "disable-update-check": {
    type: "boolean",
    description:
      "Disable update check. Without this flag, code-server checks every 6 hours against the latest github release and \n" +
      "then notifies you once every week that a new release is available.",
  },
  // --enable can be used to enable experimental features. These features
  // provide no guarantees.
  enable: { type: "string[]" },
  help: { type: "boolean", short: "h", description: "Show this output." },
  json: { type: "boolean" },
  locale: { type: "string" }, // The preferred way to set the locale is via the UI.
  open: { type: "boolean", description: "Open in browser on startup. Does not work remotely." },

  "bind-addr": {
    type: "string",
    description: "Address to bind to in host:port. You can also use $PORT to override the port.",
  },

  config: {
    type: "string",
    description: "Path to yaml config file. Every flag maps directly to a key in the config file.",
  },

  // These two have been deprecated by bindAddr.
  host: { type: "string", description: "" },
  port: { type: "number", description: "" },

  socket: { type: "string", path: true, description: "Path to a socket (bind-addr will be ignored)." },
  version: { type: "boolean", short: "v", description: "Display version information." },
  _: { type: "string[]" },

  "user-data-dir": { type: "string", path: true, description: "Path to the user data directory." },
  "extensions-dir": { type: "string", path: true, description: "Path to the extensions directory." },
  "builtin-extensions-dir": { type: "string", path: true },
  "list-extensions": { type: "boolean", description: "List installed VS Code extensions." },
  force: { type: "boolean", description: "Avoid prompts when installing VS Code extensions." },
  "locate-extension": { type: "string[]" },
  category: { type: "string" },
  "install-extension": {
    type: "string[]",
    description:
      "Install or update a VS Code extension by id or vsix. The identifier of an extension is `${publisher}.${name}`.\n" +
      "To install a specific version provide `@${version}`. For example: 'vscode.csharp@1.2.3'.",
  },
  "enable-proposed-api": {
    type: "string[]",
    description:
      "Enable proposed API featur
...[11495 characters omitted]...
ad of $CODE_SERVER_CONFIG or the default.
 */
export async function readConfigFile(configPath?: string): Promise<ConfigArgs> {
  if (!configPath) {
    configPath = process.env.CODE_SERVER_CONFIG
    if (!configPath) {
      configPath = path.join(paths.config, "config.yaml")
    }
  }

  await fs.mkdir(path.dirname(configPath), { recursive: true })

  try {
    const generatedPassword = await generatePassword()
    await fs.writeFile(configPath, defaultConfigFile(generatedPassword), {
      flag: "wx", // wx means to fail if the path exists.
    })
    logger.info(`Wrote default config file to ${humanPath(os.homedir(), configPath)}`)
  } catch (error: any) {
    // EEXIST is fine; we don't want to overwrite existing configurations.
    if (error.code !== "EEXIST") {
      throw error
    }
  }

  const configFile = await fs.readFile(configPath, "utf8")
  return parseConfigFile(configFile, configPath)
}

/**
 * parseConfigFile parses configFile into ConfigArgs.
 * configPath is used as the filename in error messages
 */
export function parseConfigFile(configFile: string, configPath: string): ConfigArgs {
  if (!configFile) {
    return { config: configPath }
  }

  const config = yaml.load(configFile, {
    filename: configPath,
  })
  if (!config || typeof config === "string") {
    throw new Error(`invalid config: ${config}`)
  }

  // We convert the config file into a set of flags.
  // This is a temporary measure until we add a proper CLI library.
  const configFileArgv = Object.entries(config).map(([optName, opt]) => {
    if (opt === true) {
      return `--${optName}`
    }
    return `--${optName}=${opt}`
  })
  const args = parse(configFileArgv, {
    configFile: configPath,
  })
  return {
    ...args,
    config: configPath,
  }
}

function parseBindAddr(bindAddr: string): Addr {
  const u = new URL(`http://${bindAddr}`)
  return {
    host: u.hostname,
    // With the http scheme 80 will be dropped so assume it's 80 if missing.
    // This means --bind-addr <addr> without a port will default to 80 as well
    // and not the code-server default.
    port: u.port ? parseInt(u.port, 10) : 80,
  }
}

interface Addr {
  host: string
  port: number
}

/**
 * This function creates the bind address
 * using the CLI args.
 */
export function bindAddrFromArgs(addr: Addr, args: UserProvidedArgs): Addr {
  addr = { ...addr }
  if (args["bind-addr"]) {
    addr = parseBindAddr(args["bind-addr"])
  }
  if (args.host) {
    addr.host = args.host
  }

  if (process.env.PORT) {
    addr.port = parseInt(process.env.PORT, 10)
  }
  if (args.port !== undefined) {
    addr.port = args.port
  }
  return addr
}

function bindAddrFromAllSources(...argsConfig: UserProvidedArgs[]): Addr {
  let addr: Addr = {
    host: "localhost",
    port: 8080,
  }

  for (const args of argsConfig) {
    addr = bindAddrFromArgs(addr, args)
  }

  return addr
}

/**
 * Reads the socketPath based on path passed in.
 *
 * The one usually passed in is the DEFAULT_SOCKET_PATH.
 *
 * If it can't read the path, it throws an error and returns undefined.
 */
export async function readSocketPath(path: string): Promise<string | undefined> {
  try {
    return await fs.readFile(path, "utf8")
  } catch (error) {
    // If it doesn't exist, we don't care.
    // But if it fails for some reason, we should throw.
    // We want to surface that to the user.
    if (!isNodeJSErrnoException(error) || error.code !== "ENOENT") {
      throw error
    }
  }
  return undefined
}

/**
 * Determine if it looks like the user is trying to open a file or folder in an
 * existing instance. The arguments here should be the arguments the user
 * explicitly passed on the command line, *NOT DEFAULTS* or the configuration.
 */
export const shouldOpenInExistingInstance = async (args: UserProvidedArgs): Promise<string | undefined> => {
  // Always use the existing instance if we're running from VS Code's terminal.
  if (process.env.VSCODE_IPC_HOOK_CLI) {
    logger.debug("Found VSCODE_IPC_HOOK_CLI")
    return process.env.VSCODE_IPC_HOOK_CLI
  }

  // If these flags are set then assume the user is trying to open in an
  // existing instance since these flags have no effect otherwise.
  const openInFlagCount = ["reuse-window", "new-window"].reduce((prev, cur) => {
    return args[cur as keyof UserProvidedArgs] ? prev + 1 : prev
  }, 0)
  if (openInFlagCount > 0) {
    logger.debug("Found --reuse-window or --new-window")
    return readSocketPath(DEFAULT_SOCKET_PATH)
  }

  // It's possible the user is trying to spawn another instance of code-server.
  // 1. Check if any unrelated flags are set (this should only run when
  //    code-server is invoked exactly like this: `code-server my-file`).
  // 2. That a file or directory was passed.
  // 3. That the socket is active.
  if (Object.keys(args).length === 1 && typeof args._ !== "undefined" && args._.length > 0) {
    const socketPath = await readSocketPath(DEFAULT_SOCKET_PATH)
    if (socketPath && (await canConnect(socketPath))) {
      logger.debug("Found existing code-server socket")
      return socketPath
    }
  }

  return undefined
}

/**
 * Convert our arguments to VS Code server arguments.
 */
export const toVsCodeArgs = async (args: DefaultedArgs): Promise<CodeServerLib.ServerParsedArgs> => {
  return {
    "connection-token": "0000",
    ...args,
    "accept-server-license-terms": true,
    /** Type casting. */
    help: !!args.help,
    version: !!args.version,
    port: args.port?.toString(),
  }
}
test/unit/node/cli.test.ts:11:  readSocketPath,
test/unit/node/cli.test.ts:74:          "--socket=mumble",
test/unit/node/cli.test.ts:112:      socket: path.resolve("mumble"),
test/unit/node/cli.test.ts:229:    expect(() => parse(["--socket", "--socket-path-value"])).toThrowError(/--socket requires a value/)
test/unit/node/cli.test.ts:231:    expect(parse(["--socket", "./--socket-path-value"])).toEqual({
test/unit/node/cli.test.ts:232:      socket: path.resolve("--socket-path-value"),
test/unit/node/cli.test.ts:234:    expect(() => parse(["--cert", "--socket-path-value"])).toThrowError(/Unknown option --socket-path-value/)
test/unit/node/cli.test.ts:272:    const args = parse("--cert test --cert-key test --socket test --host 0.0.0.0 --port 8888 --link test".split(" "))
test/unit/node/cli.test.ts:284:      socket: undefined,
test/unit/node/cli.test.ts:450:  it("should use existing if no unrelated flags are set, has positional, and socket is active", async () => {
test/unit/node/cli.test.ts:458:    const socketPath = path.join(testDir, "socket")
test/unit/node/cli.test.ts:459:    await fs.writeFile(vscodeIpcPath, socketPath)
test/unit/node/cli.test.ts:468:      server.listen(socketPath)
test/unit/node/cli.test.ts:471:    expect(await shouldOpenInExistingInstance(args)).toStrictEqual(socketPath)
test/unit/node/cli.test.ts:672:describe("readSocketPath", () => {
test/unit/node/cli.test.ts:673:  const fileContents = "readSocketPath file contents"
test/unit/node/cli.test.ts:677:  const testName = "readSocketPath"
test/unit/node/cli.test.ts:684:    tmpFilePath = path.join(tmpDirPath, "readSocketPath.txt")
test/unit/node/cli.test.ts:692:    expect(() => readSocketPath(tmpDirPath)).rejects.toThrow("EISDIR")
test/unit/node/cli.test.ts:696:    const socketPath = await readSocketPath(path.join(tmpDirPath, "not-a-file"))
test/unit/node/cli.test.ts:697:    expect(socketPath).toBeUndefined()
test/unit/node/cli.test.ts:700:    const contents = await readSocketPath(tmpFilePath)
test/unit/node/cli.test.ts:704:    const contents1 = await readSocketPath(tmpFilePath)
test/unit/node/cli.test.ts:705:    const contents2 = await readSocketPath(tmpFilePath)
docs/FAQ.md:347:If you'd like to access Docker inside of code-server, mount the Docker socket in
docs/README.md:25:**TL;DR:** Linux machine with WebSockets enabled, 1 GB RAM, and 2 CPUs
docs/ipad.md:160:enable WebSocket connections).
docs/ipad.md:197:not allow WebSockets connections.
docs/guide.md:61:> To work properly, your environment should have WebSockets enabled, which
docs/guide.md:264:support TLS 1.3 for web sockets at the time of writing. If this is the case you
docs/guide.md:351:via `$PUBLIC_URL` and webpack via `$WDS_SOCKET_PATH`:
docs/guide.md:355:  WDS_SOCKET_PATH=$PUBLIC_URL/sockjs-node \
docs/CONTRIBUTING.md:258:- Allowing socket changes by adding `setSocket` in [`src/vs/base/parts/ipc/common/ipc.net.ts`](../vendor/modules/code-oss-dev/src/vs/base/parts/ipc/common/ipc.net.ts)
docs/CONTRIBUTING.md:266:- Added connection type to WebSocket query parameters in [`src/vs/platform/remote/common/remoteAgentConnection.ts`](../vendor/modules/code-oss-dev/src/vs/platform/remote/common/remoteAgentConnection.ts)
docs/CONTRIBUTING.md:286:- Socket/Authority-related fixes (for remote proxying etc.):
docs/CONTRIBUTING.md:288:  - [`src/vs/platform/remote/browser/browserSocketFactory.ts`](../vendor/modules/code-oss-dev/src/vs/platform/remote/browser/browserSocketFactory.ts)
docs/requirements.md:16:Your environment must have WebSockets enabled, since code-server uses WebSockets
CHANGELOG.md:51:- Web socket compression has been made the default (when supported). This means
src/node/main.ts:46:export const openInExistingInstance = async (args: DefaultedArgs, socketPath: string): Promise<void> => {
src/node/main.ts:75:      socketPath,
src/node/entry.ts:54:  const socketPath = await shouldOpenInExistingInstance(cliArgs)
src/node/entry.ts:55:  if (socketPath) {
src/node/entry.ts:57:    return openInExistingInstance(args, socketPath)
src/node/util.ts:392:    throw new Error("Cannot open socket paths")
src/node/util.ts:394:  // Web sockets do not seem to work if browsing with 0.0.0.0.
src/node/util.ts:443: * Return a promise that resolves with whether the socket path is active.
src/node/util.ts:447:    const socket = net.connect(path)
src/node/util.ts:448:    socket.once("error", () => resolve(false))
src/node/util.ts:449:    socket.once("connect", () => {
src/node/util.ts:450:      socket.destroy()

~~~

#### 3. bash

~~~
cd /testbed; sed -n 235,480p src/node/cli.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s

export const optionDescriptions = (): string[] => {
  const entries = Object.entries(options).filter(([, v]) => !!v.description)
  const widths = entries.reduce(
    (prev, [k, v]) => ({
      long: k.length > prev.long ? k.length : prev.long,
      short: v.short && v.short.length > prev.short ? v.short.length : prev.short,
    }),
    { short: 0, long: 0 },
  )
  return entries.map(([k, v]) => {
    const help = `${" ".repeat(widths.short - (v.short ? v.short.length : 0))}${v.short ? `-${v.short}` : " "} --${k} `
    return (
      help +
      v.description
        ?.trim()
        .split(/\n/)
        .map((line, i) => {
          line = line.trim()
          if (i === 0) {
            return " ".repeat(widths.long - k.length) + (v.deprecated ? "(deprecated) " : "") + line
          }
          return " ".repeat(widths.long + widths.short + 6) + line
        })
        .join("\n") +
      (typeof v.type === "object" ? ` [${Object.values(v.type).join(", ")}]` : "")
    )
  })
}

export function splitOnFirstEquals(str: string): string[] {
  // we use regex instead of "=" to ensure we split at the first
  // "=" and return the following substring with it
  // important for the hashed-password which looks like this
  // $argon2i$v=19$m=4096,t=3,p=1$0qR/o+0t00hsbJFQCKSfdQ$oFcM4rL6o+B7oxpuA4qlXubypbBPsf+8L531U7P9HYY
  // 2 means return two items
  // Source: https://stackoverflow.com/a/4607799/3015595
  // We use the ? to say the the substr after the = is optional
  const split = str.split(/=(.+)?/, 2)

  return split
}

/**
 * Parse arguments into UserProvidedArgs.  This should not go beyond checking
 * that arguments are valid types and have values when required.
 */
export const parse = (
  argv: string[],
  opts?: {
    configFile?: string
  },
): UserProvidedArgs => {
  const error = (msg: string): Error => {
    if (opts?.configFile) {
      msg = `error reading ${opts.configFile}: ${msg}`
    }

    return new Error(msg)
  }

  const args: UserProvidedArgs = {}
  let ended = false

  for (let i = 0; i < argv.length; ++i) {
    const arg = argv[i]

    // -- signals the end of option parsing.
    if (!ended && arg === "--") {
      ended = true
      continue
    }

    // Options start with a dash and require a value if non-boolean.
    if (!ended && arg.startsWith("-")) {
      let key: keyof UserProvidedArgs | undefined
      let value: string | undefined
      if (arg.startsWith("--")) {
        const split = splitOnFirstEquals(arg.replace(/^--/, ""))
        key = split[0] as keyof UserProvidedArgs
        value = split[1]
      } else {
        const short = arg.replace(/^-/, "")
        const pair = Object.entries(options).find(([, v]) => v.short === short)
        if (pair) {
          key = pair[0] as keyof UserProvidedArgs
        }
      }

      if (!key || !options[key]) {
        throw error(`Unknown option ${arg}`)
      }

      if (key === "password" && !opts?.configFile) {
        throw new Error("--password can only be set in the config file or passed in via $PASSWORD")
      }

      if (key === "hashed-password" && !opts?.configFile) {
        throw new Error("--hashed-password can only be set in the config file or passed in via $HASHED_PASSWORD")
      }

      if (key === "github-auth" && !opts?.configFile) {
        throw new Error("--github-auth can only be set in the config file or passed in via $GITHUB_TOKEN")
      }

      const option = options[key]
      if (option.type === "boolean") {
        ;(args[key] as boolean) = true
        continue
      }

      // Might already have a value if it was the --long=value format.
      if (typeof value === "undefined") {
        // A value is only valid if it doesn't look like an option.
        value = argv[i + 1] && !argv[i + 1].startsWith("-") ? argv[++i] : undefined
      }

      if (!value && option.type === OptionalString) {
        ;(args[key] as OptionalString) = new OptionalString(value)
        continue
      } else if (!value) {
        throw error(`--${key} requires a value`)
      }

      if (option.type === OptionalString && value === "false") {
        continue
      }

      if (option.path) {
        value = path.resolve(value)
      }

      switch (option.type) {
        case "string":
          ;(args[key] as string) = value
          break
        case "string[]":
          if (!args[key]) {
            ;(args[key] as string[]) = []
          }
          ;(args[key] as string[]).push(value)
          break
        case "number":
          ;(args[key] as number) = parseInt(value, 10)
          if (isNaN(args[key] as number)) {
            throw error(`--${key} must be a number`)
          }
          break
        case OptionalString:
          ;(args[key] as OptionalString) = new OptionalString(value)
          break
        default: {
          if (!Object.values(option.type).includes(value)) {
            throw error(`--${key} valid values: [${Object.values(option.type).join(", ")}]`)
          }
          ;(args[key] as string) = value
          break
        }
      }

      continue
    }

    // Everything else goes into _.
    if (typeof args._ === "undefined") {
      args._ = []
    }

    args._.push(arg)
  }

  // If a cert was provided a key must also be provided.
  if (args.cert && args.cert.value && !args["cert-key"]) {
    throw new Error("--cert-key is missing")
  }

  logger.debug(() => [
    `parsed ${opts?.configFile ? "config" : "command line"}`,
    field("args", {
      ...args,
      password: args.password ? "<redacted>" : undefined,
      "hashed-password": args["hashed-password"] ? "<redacted>" : undefined,
      "github-auth": args["github-auth"] ? "<redacted>" : undefined,
    }),
  ])

  return args
}

/**
 * User-provided arguments with defaults.  The distinction between user-provided
 * args and defaulted args exists so we can tell the difference between end
 * values and what the user actually provided on the command line.
 */
export interface DefaultedArgs extends ConfigArgs {
  auth: AuthType
  cert?: {
    value: string
  }
  host: string
  port: number
  "proxy-domain": string[]
  verbose: boolean
  usingEnvPassword: boolean
  usingEnvHashedPassword: boolean
  "extensions-dir": string
  "user-data-dir": string
  /* Positional arguments. */
  _: string[]
}

/**
 * Take CLI and config arguments (optional) and return a single set of arguments
 * with the defaults set. Arguments from the CLI are prioritized over config
 * arguments.
 */
export async function setDefaults(cliArgs: UserProvidedArgs, configArgs?: ConfigArgs): Promise<DefaultedArgs> {
  const args = Object.assign({}, configArgs || {}, cliArgs)

  if (!args["user-data-dir"]) {
    args["user-data-dir"] = paths.data
  }

  if (!args["extensions-dir"]) {
    args["extensions-dir"] = path.join(args["user-data-dir"], "extensions")
  }

  // --verbose takes priority over --log and --log takes priority over the
  // environment variable.
  if (args.verbose) {
    args.log = LogLevel.Trace
  } else if (
    !args.log &&
    process.env.LOG_LEVEL &&
    Object.values(LogLevel).includes(process.env.LOG_LEVEL as LogLevel)
  ) {
    args.log = process.env.LOG_LEVEL as LogLevel
  }

  // Sync --log, --verbose, the environment variable, and logger level.
  if (args.log) {
    process.env.LOG_LEVEL = args.log
  }
  switch (args.log) {
    case LogLevel.Trace:
      logger.level = Level.Trace

~~~

#### 4. bash

~~~
cd /testbed; sed -n 480,560p src/node/cli.ts; cat src/node/entry.ts; sed -n 85,180p src/node/main.ts; grep -n "disposer" -A40 src/node/http.ts | head -70; grep -n "dispose\|exit\|SIG" src/node/wrapper.ts
~~~

**Result 4**

~~~
exit code 0, 0.3s
      logger.level = Level.Trace
      args.verbose = true
      break
    case LogLevel.Debug:
      logger.level = Level.Debug
      args.verbose = false
      break
    case LogLevel.Info:
      logger.level = Level.Info
      args.verbose = false
      break
    case LogLevel.Warn:
      logger.level = Level.Warning
      args.verbose = false
      break
    case LogLevel.Error:
      logger.level = Level.Error
      args.verbose = false
      break
  }

  // Default to using a password.
  if (!args.auth) {
    args.auth = AuthType.Password
  }

  const addr = bindAddrFromAllSources(configArgs || {}, cliArgs)
  args.host = addr.host
  args.port = addr.port

  // If we're being exposed to the cloud, we listen on a random address and
  // disable auth.
  if (args.link) {
    args.host = "localhost"
    args.port = 0
    args.socket = undefined
    args.cert = undefined
    args.auth = AuthType.None
  }

  if (args.cert && !args.cert.value) {
    const { cert, certKey } = await generateCertificate(args["cert-host"] || "localhost")
    args.cert = {
      value: cert,
    }
    args["cert-key"] = certKey
  }

  let usingEnvPassword = !!process.env.PASSWORD
  if (process.env.PASSWORD) {
    args.password = process.env.PASSWORD
  }

  const usingEnvHashedPassword = !!process.env.HASHED_PASSWORD
  if (process.env.HASHED_PASSWORD) {
    args["hashed-password"] = process.env.HASHED_PASSWORD
    usingEnvPassword = false
  }

  if (process.env.GITHUB_TOKEN) {
    args["github-auth"] = process.env.GITHUB_TOKEN
  }

  // Ensure they're not readable by child processes.
  delete process.env.PASSWORD
  delete process.env.HASHED_PASSWORD
  delete process.env.GITHUB_TOKEN

  // Filter duplicate proxy domains and remove any leading `*.`.
  const proxyDomains = new Set((args["proxy-domain"] || []).map((d) => d.replace(/^\*\./, "")))
  args["proxy-domain"] = Array.from(proxyDomains)

  if (typeof args._ === "undefined") {
    args._ = []
  }

  return {
    ...args,
    usingEnvPassword,
    usingEnvHashedPassword,
  } as DefaultedArgs // TODO: Technically no guarantee this is fulfilled.
import { logger } from "@coder/logger"
import { optionDescriptions, parse, readConfigFile, setDefaults, shouldOpenInExistingInstance } from "./cli"
import { getVersionString, getVersionJsonString } from "./constants"
import { openInExistingInstance, runCodeServer, runVsCodeCli, shouldSpawnCliProcess } from "./main"
import { isChild, wrapper } from "./wrapper"

async function entry(): Promise<void> {
  // There's no need to check flags like --help or to spawn in an existing
  // instance for the child process because these would have already happened in
  // the parent and the child wouldn't have been spawned. We also get the
  // arguments from the parent so we don't have to parse twice and to account
  // for environment manipulation (like how PASSWORD gets removed to avoid
  // leaking to child processes).
  if (isChild(wrapper)) {
    const args = await wrapper.handshake()
    wrapper.preventExit()
    const server = await runCodeServer(args)
    wrapper.onDispose(() => server.dispose())
    return
  }

  const cliArgs = parse(process.argv.slice(2))
  const configArgs = await readConfigFile(cliArgs.config)
  const args = await setDefaults(cliArgs, configArgs)

  if (args.help) {
    console.log("code-server", getVersionString())
    console.log("")
    console.log(`Usage: code-server [options] [path]`)
    console.log(`    - Opening a directory: code-server ./path/to/your/project`)
    console.log(`    - Opening a saved workspace: code-server ./path/to/your/project.code-workspace`)
    console.log("")
    console.log("Options")
    optionDescriptions().forEach((description) => {
      console.log("", description)
    })
    return
  }

  if (args.version) {
    if (args.json) {
      console.log(getVersionJsonString())
    } else {
      console.log(getVersionString())
    }
    return
  }

  if (shouldSpawnCliProcess(args)) {
    logger.debug("Found VS Code arguments; spawning VS Code CLI")
    return runVsCodeCli(args)
  }

  const socketPath = await shouldOpenInExistingInstance(cliArgs)
  if (socketPath) {
    logger.debug("Trying to open in existing instance")
    return openInExistingInstance(args, socketPath)
  }

  return wrapper.start(args)
}

entry().catch((error) => {
  logger.error(error.message)
  wrapper.exit(error)
})
  })
  vscode.write(JSON.stringify(pipeArgs))
  vscode.end()
}

export const runCodeServer = async (
  args: DefaultedArgs,
): Promise<{ dispose: Disposable["dispose"]; server: http.Server }> => {
  logger.info(`code-server ${version} ${commit}`)

  logger.info(`Using user-data-dir ${humanPath(os.homedir(), args["user-data-dir"])}`)
  logger.trace(`Using extensions-dir ${humanPath(os.homedir(), args["extensions-dir"])}`)

  if (args.auth === AuthType.Password && !args.password && !args["hashed-password"]) {
    throw new Error(
      "Please pass in a password via the config file or environment variable ($PASSWORD or $HASHED_PASSWORD)",
    )
  }

  const app = await createApp(args)
  const protocol = args.cert ? "https" : "http"
  const serverAddress = ensureAddress(app.server, protocol)
  const disposeRoutes = await register(app, args)

  logger.info(`Using config file ${humanPath(os.homedir(), args.config)}`)
  logger.info(
    `${protocol.toUpperCase()} server listening on ${serverAddress.toString()} ${
      args.link ? "(randomized by --link)" : ""
    }`,
  )

  if (args.auth === AuthType.Password) {
    logger.info("  - Authentication is enabled")
    if (args.usingEnvPassword) {
      logger.info("    - Using password from $PASSWORD")
    } else if (args.usingEnvHashedPassword) {
      logger.info("    - Using password from $HASHED_PASSWORD")
    } else {
      logger.info(`    - Using password from ${humanPath(os.homedir(), args.config)}`)
    }
  } else {
    logger.info(`  - Authentication is disabled ${args.link ? "(disabled by --link)" : ""}`)
  }

  if (args.cert) {
    logger.info(`  - Using certificate for HTTPS: ${humanPath(os.homedir(), args.cert.value)}`)
  } else {
    logger.info(`  - Not serving HTTPS ${args.link ? "(disabled by --link)" : ""}`)
  }

  if (args["proxy-domain"].length > 0) {
    logger.info(`  - ${plural(args["proxy-domain"].length, "Proxying the following domain")}:`)
    args["proxy-domain"].forEach((domain) => logger.info(`    - *.${domain}`))
  }

  if (args.link) {
    await coderCloudBind(serverAddress, args.link.value)
    logger.info("  - Connected to cloud agent")
  }

  if (args.enable && args.enable.length > 0) {
    logger.info("Enabling the following experimental features:")
    args.enable.forEach((feature) => {
      if (Object.values(Feature).includes(feature as Feature)) {
        logger.info(`  - "${feature}"`)
      } else {
        logger.error(`  X "${feature}" (unknown feature)`)
      }
    })
    // TODO: Could be nice to add wrapping to the logger?
    logger.info(
      "  The code-server project does not provide stability guarantees or commit to fixing bugs relating to these experimental features. When filing bug reports, please ensure that you can reproduce the bug with all experimental features turned off.",
    )
  }

  if (args.open) {
    try {
      await open(serverAddress)
      logger.info(`Opened ${serverAddress}`)
    } catch (error) {
      logger.error("Failed to open", field("address", serverAddress.toString()), field("error", error))
    }
  }

  return {
    server: app.server,
    dispose: async () => {
      disposeRoutes()
      await app.dispose()
    },
  }
}
229:export function disposer(server: http.Server): Disposable["dispose"] {
230-  const sockets = new Set<net.Socket>()
231-  let cleanupTimeout: undefined | NodeJS.Timeout
232-
233-  server.on("connection", (socket) => {
234-    sockets.add(socket)
235-
236-    socket.on("close", () => {
237-      sockets.delete(socket)
238-
239-      if (cleanupTimeout && sockets.size === 0) {
240-        clearTimeout(cleanupTimeout)
241-        cleanupTimeout = undefined
242-      }
243-    })
244-  })
245-
246-  return () => {
247-    return new Promise<void>((resolve, reject) => {
248:      // The whole reason we need this disposer is because close will not
249-      // actually close anything; it only prevents future connections then waits
250-      // until everything is closed.
251-      server.close((err) => {
252-        if (err) {
253-          return reject(err)
254-        }
255-
256-        resolve()
257-      })
258-
259-      // If there are sockets remaining we might need to force close them or
260-      // this promise might never resolve.
261-      if (sockets.size > 0) {
262-        // Give sockets a chance to close up shop.
263-        cleanupTimeout = setTimeout(() => {
264-          cleanupTimeout = undefined
265-
266-          for (const socket of sockets.values()) {
267-            console.warn("a socket was left hanging")
268-            socket.destroy()
269-          }
270-        }, 1000)
271-      }
272-    })
273-  }
274-}
275-
276-/**
277- * Get the options for setting a cookie.  The options must be identical for
278- * setting and unsetting cookies otherwise they are considered separate.
279- */
280-export const getCookieOptions = (req: express.Request): express.CookieOptions => {
281-  // Normally we set paths relatively.  However browsers do not appear to allow
282-  // cookies to be set relatively which means we need an absolute path.  We
283-  // cannot be guaranteed we know the path since a reverse proxy might have
284-  // rewritten it.  That means we need to get the path from the frontend.
285-
286-  // The reason we need to set the path (as opposed to defaulting to /) is to
287-  // avoid code-server instances on different sub-paths clobbering each other or
288-  // from accessing each other's tokens (and to prevent other services from
13: * exits, or times out.
26:      proc.off("exit", onExit)
43:      reject(new Error(`exited unexpectedly with code ${code}`))
56:    // anything. It does have `exit` but the types aren't working.
58:    ;(proc as cp.ChildProcess).on("exit", onExit)
88: * Wrapper around a process that tries to gracefully exit when a process exits
89: * and provides a way to prevent `process.exit`.
93:   * Emit this to trigger a graceful exit.
98:   * Emitted when the process is about to be disposed.
108:    process.on("SIGINT", () => this._onDispose.emit("SIGINT"))
109:    process.on("SIGTERM", () => this._onDispose.emit("SIGTERM"))
110:    process.on("exit", () => this._onDispose.emit(undefined))
116:      // Try waiting for other handlers to run first then exit.
118:      wait.then(() => this.exit(0))
119:      setTimeout(() => this.exit(0), 5000)
124:   * Ensure control over when the process exits.
127:    ;(process.exit as any) = (code?: number) => {
128:      this.logger.warn(`process.exit() was prevented: ${code || "unknown code"}.`)
132:  private readonly processExit: (code?: number) => never = process.exit
135:   * Will always exit even if normal exit is being prevented.
137:  public exit(error?: number | ProcessError): never {
206: * with it. Will relaunch the child if it receives a SIGUSR1 or is asked to by
207: * the child. If the child otherwise exits the parent will also exit.
225:    process.on("SIGUSR1", async () => {
226:      this.logger.info("Received SIGUSR1; hotswapping")
237:    this.onDispose(() => this.disposeChild())
253:  private async disposeChild(): Promise<void> {
259:      // Wait for the child to exit otherwise its output will be lost which can
261:      await new Promise((r) => child!.on("exit", r))
266:    this.disposeChild()
272:      this.exit(typeof error.code === "number" ? error.code : 1)
303:    child.once("exit", (code) => {
304:      this.logger.debug(`inner process ${child.pid} exited unexpectedly`)
305:      this.exit(code || 0)
361:  process.stdout.on("error", () => wrapper.exit())

~~~

#### 5. bash

~~~
cd /testbed; sed -n 40,300p test/unit/node/cli.test.ts; cat ci/dev/test-unit.sh; head -45 CHANGELOG.md; git log --oneline -8 -- src/node/cli.ts; git show --stat 0e78a147 | cat; grep -rn "github-auth\|cert-key" docs ci src typings --include=* -r | grep -v node_modules; id; grep -n "^import\|exec\|promisify" src/node/util.ts; cat test/utils/integration.ts
~~~

**Result 5**

~~~
exit code 0, 0.3s
    console.log = jest.fn()
  })

  it("should parse nothing", async () => {
    expect(parse([])).toStrictEqual({})
  })

  it("should parse all available options", async () => {
    expect(
      parse(
        [
          ["--enable", "feature1"],
          ["--enable", "feature2"],

          "--bind-addr=192.169.0.1:8080",

          ["--auth", "none"],

          ["--extensions-dir", "path/to/ext/dir"],

          ["--builtin-extensions-dir", "path/to/builtin/ext/dir"],

          "1",
          "--verbose",
          "2",

          ["--locale", "ja"],

          ["--log", "error"],

          "--help",

          "--open",

          "--socket=mumble",

          "3",

          ["--user-data-dir", "path/to/user/dir"],

          ["--cert=path/to/cert", "--cert-key", "path/to/cert/key"],

          "--version",

          "--json",

          "--port=8081",

          ["--host", "0.0.0.0"],
          "4",
          "--",
          "--5",
        ].flat(),
      ),
    ).toEqual({
      _: ["1", "2", "3", "4", "--5"],
      auth: "none",
      "builtin-extensions-dir": path.resolve("path/to/builtin/ext/dir"),
      "extensions-dir": path.resolve("path/to/ext/dir"),
      "user-data-dir": path.resolve("path/to/user/dir"),
      "cert-key": path.resolve("path/to/cert/key"),
      cert: {
        value: path.resolve("path/to/cert"),
      },
      enable: ["feature1", "feature2"],
      help: true,
      host: "0.0.0.0",
      json: true,
      locale: "ja",
      log: "error",
      open: true,
      port: 8081,
      socket: path.resolve("mumble"),
      verbose: true,
      version: true,
      "bind-addr": "192.169.0.1:8080",
    })
  })

  it("should work with short options", async () => {
    expect(parse(["-vvv", "-v"])).toEqual({
      verbose: true,
      version: true,
    })
  })

  it("should use log level env var", async () => {
    const args = parse([])
    expect(args).toEqual({})

    process.env.LOG_LEVEL = "debug"
    const defaults = await setDefaults(args)
    expect(defaults).toStrictEqual({
      ...defaults,
      log: "debug",
      verbose: false,
    })
    expect(process.env.LOG_LEVEL).toEqual("debug")
    expect(logger.level).toEqual(Level.Debug)

    process.env.LOG_LEVEL = "trace"
    const updated = await setDefaults(args)
    expect(updated).toStrictEqual({
      ...updated,
      log: "trace",
      verbose: true,
    })
    expect(process.env.LOG_LEVEL).toEqual("trace")
    expect(logger.level).toEqual(Level.Trace)
  })

  it("should prefer --log to env var and --verbose to --log", async () => {
    let args = parse(["--log", "info"])
    expect(args).toEqual({
      log: "info",
    })

    process.env.LOG_LEVEL = "debug"
    const defaults = await setDefaults(args)
    expect(defaults).toEqual({
      ...defaults,
      log: "info",
      verbose: false,
    })
    expect(process.env.LOG_LEVEL).toEqual("info")
    expect(logger.level).toEqual(Level.Info)

    process.env.LOG_LEVEL = "trace"
    const updated = await setDefaults(args)
    expect(updated).toEqual({
      ...defaults,
      log: "info",
      verbose: false,
    })
    expect(process.env.LOG_LEVEL).toEqual("info")
    expect(logger.level).toEqual(Level.Info)

    args = parse(["--log", "info", "--verbose"])
    expect(args).toEqual({
      log: "info",
      verbose: true,
    })

    process.env.LOG_LEVEL = "warn"
    const updatedAgain = await setDefaults(args)
    expect(updatedAgain).toEqual({
      ...defaults,
      log: "trace",
      verbose: true,
    })
    expect(process.env.LOG_LEVEL).toEqual("trace")
    expect(logger.level).toEqual(Level.Trace)
  })

  it("should ignore invalid log level env var", async () => {
    process.env.LOG_LEVEL = "bogus"
    const defaults = await setDefaults(parse([]))
    expect(defaults).toEqual({
      ...defaults,
    })
  })

  it("should error if value isn't provided", () => {
    expect(() => parse(["--auth"])).toThrowError(/--auth requires a value/)
    expect(() => parse(["--auth=", "--log=debug"])).toThrowError(/--auth requires a value/)
    expect(() => parse(["--auth", "--log"])).toThrowError(/--auth requires a value/)
    expect(() => parse(["--auth", "--invalid"])).toThrowError(/--auth requires a value/)
    expect(() => parse(["--bind-addr"])).toThrowError(/--bind-addr requires a value/)
  })

  it("should error if value is invalid", () => {
    expect(() => parse(["--port", "foo"])).toThrowError(/--port must be a number/)
    expect(() => parse(["--auth", "invalid"])).toThrowError(/--auth valid values: \[password, none\]/)
    expect(() => parse(["--log", "invalid"])).toThrowError(/--log valid values: \[trace, debug, info, warn, error\]/)
  })

  it("should error if the option doesn't exist", () => {
    expect(() => parse(["--foo"])).toThrowError(/Unknown option --foo/)
  })

  it("should not error if the value is optional", async () => {
    expect(parse(["--cert"])).toEqual({
      cert: {
        value: undefined,
      },
    })
  })

  it("should not allow option-like values", () => {
    expect(() => parse(["--socket", "--socket-path-value"])).toThrowError(/--socket requires a value/)
    // If you actually had a path like this you would do this instead:
    expect(parse(["--socket", "./--socket-path-value"])).toEqual({
      socket: path.resolve("--socket-path-value"),
    })
    expect(() => parse(["--cert", "--socket-path-value"])).toThrowError(/Unknown option --socket-path-value/)
  })

  it("should allow positional arguments before options", async () => {
    expect(parse(["test", "--auth", "none"])).toEqual({
      _: ["test"],
      auth: "none",
    })
  })

  it("should support repeatable flags", async () => {
    expect(parse(["--proxy-domain", "*.coder.com"])).toEqual({
      "proxy-domain": ["*.coder.com"],
    })
    expect(parse(["--proxy-domain", "*.coder.com", "--proxy-domain", "test.com"])).toEqual({
      "proxy-domain": ["*.coder.com", "test.com"],
    })
  })

  it("should enforce cert-key with cert value or otherwise generate one", async () => {
    const args = parse(["--cert"])
    expect(args).toEqual({
      cert: {
        value: undefined,
      },
    })
    expect(() => parse(["--cert", "test"])).toThrowError(/--cert-key is missing/)
    const defaultArgs = await setDefaults(args)
    expect(defaultArgs).toEqual({
      ...defaults,
      cert: {
        value: path.join(paths.data, "localhost.crt"),
      },
      "cert-key": path.join(paths.data, "localhost.key"),
    })
  })

  it("should override with --link", async () => {
    const args = parse("--cert test --cert-key test --socket test --host 0.0.0.0 --port 8888 --link test".split(" "))
    const defaultArgs = await setDefaults(args)
    expect(defaultArgs).toEqual({
      ...defaults,
      auth: "none",
      host: "localhost",
      link: {
        value: "test",
      },
      port: 0,
      cert: undefined,
      "cert-key": path.resolve("test"),
      socket: undefined,
    })
  })

  it("should use env var password", async () => {
    process.env.PASSWORD = "test"
    const args = parse([])
    expect(args).toEqual({})

    const defaultArgs = await setDefaults(args)
    expect(defaultArgs).toEqual({
      ...defaults,
      password: "test",
      usingEnvPassword: true,
    })
  })

#!/usr/bin/env bash
set -euo pipefail

main() {
  cd "$(dirname "$0")/../.."

  source ./ci/lib.sh

  echo "Building test plugin"
  pushd test/unit/node/test-plugin
  make -s out/index.js
  popd

  # Our code imports from `out` in order to work during development but if you
  # have only built for production you will have not have this directory.  In
  # that case symlink `out` to a production build directory.
  local vscode="vendor/modules/code-oss-dev"
  local link="$vscode/out"
  local target="out-build"
  if [[ ! -e $link ]] && [[ -d $vscode/$target ]]; then
    ln -s "$target" "$link"
  fi

  # We must keep jest in a sub-directory. See ../../test/package.json for more
  # information. We must also run it from the root otherwise coverage will not
  # include our source files.
  CS_DISABLE_PLUGINS=true ./test/node_modules/.bin/jest "$@"
}

main "$@"
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- Example:

## [9.99.999] - 9090-09-09

VS Code v99.99.999

### Changed
### Added
### Deprecated
### Removed
### Fixed
### Security

-->

## [Unreleased](https://github.com/coder/code-server/releases)

VS Code v0.00.0

### Changed

- Add here

## [4.0.2](https://github.com/coder/code-server/releases/tag/v4.0.2) - 2022-01-27

VS Code v1.63.0

### Fixed

- Unset the `BROWSER` environment variable. This fixes applications that hard
  exit when trying to spawn the helper script `BROWSER` points to because the
  file is missing. While we do include the script now we are leaving the
  variable omitted because the script does not work yet.

## [4.0.1](https://github.com/coder/code-server/releases/tag/v4.0.1) - 2022-01-04

VS Code v1.63.0

78658f1c refactor: remove folder/workspace from vsCodeCliArgs (#4932)
0e78a147 feat: github-auth flag (#4926)
10f57bac docs: Update some more links (#4806)
f04fcf2d chore: update vscode (#4680)
9e583fa5 Add separate function for VS Code arguments (#4599)
6a2740f5 chore: add deprecation notice for --link (#4562)
0a072f75 feat(testing): refactor humanPath and add tests (#4511)
1b60ef41 Use upstream server (#4414)
commit 0e78a147b6135bf1725c952cb2e0277344c26161
Author: [author removed]
Date:   Wed Mar 2 14:02:51 2022 -0600

    feat: github-auth flag (#4926)

    * feat: github-auth flag

    This will allow injecting credentials into code-server if you already
    have them.

    * Update Code

    Contains the GitHub auth changes.

    * Add e2e test for GitHub token

 src/node/cli.ts                | 21 ++++++++++++++++++++-
 test/e2e/baseFixture.ts        |  3 ++-
 test/e2e/codeServer.test.ts    |  2 +-
 test/e2e/extensions.test.ts    |  7 +++++--
 test/e2e/github.test.ts        | 38 ++++++++++++++++++++++++++++++++++++++
 test/e2e/globalSetup.test.ts   |  2 +-
 test/e2e/login.test.ts         |  2 +-
 test/e2e/logout.test.ts        |  2 +-
 test/e2e/models/CodeServer.ts  | 32 +++++++++++++++++++++++++++++---
 test/e2e/openHelpAbout.test.ts |  2 +-
 test/e2e/terminal.test.ts      |  2 +-
 test/unit/node/cli.test.ts     | 24 ++++++++++++++++++++++++
 vendor/package.json            |  2 +-
 vendor/yarn.lock               |  4 ++--
 14 files changed, 127 insertions(+), 16 deletions(-)
docs/guide.md:258:certificate to code-server via the `cert` and `cert-key` config fields.
docs/guide.md:282:  path to the key with `--cert-key`
docs/CONTRIBUTING.md:277:  - Use our own server for GitHub authentication in [`extensions/github-authentication/src/githubServer.ts`](../vendor/modules/code-oss-dev/extensions/github-authentication/src/githubServer.ts)
src/node/app.ts:63:          key: args["cert-key"] && (await fs.readFile(args["cert-key"])),
src/node/cli.ts:47:  "cert-key"?: string
src/node/cli.ts:82:  "github-auth"?: string
src/node/cli.ts:147:  "cert-key": { type: "string", path: true, description: "Path to certificate key when using non-generated cert." },
src/node/cli.ts:201:  "github-auth": {
src/node/cli.ts:336:      if (key === "github-auth" && !opts?.configFile) {
src/node/cli.ts:337:        throw new Error("--github-auth can only be set in the config file or passed in via $GITHUB_TOKEN")
src/node/cli.ts:407:  if (args.cert && args.cert.value && !args["cert-key"]) {
src/node/cli.ts:408:    throw new Error("--cert-key is missing")
src/node/cli.ts:417:      "github-auth": args["github-auth"] ? "<redacted>" : undefined,
src/node/cli.ts:525:    args["cert-key"] = certKey
src/node/cli.ts:540:    args["github-auth"] = process.env.GITHUB_TOKEN
uid=0(root) gid=0(root) groups=0(root)
1:import * as argon2 from "argon2"
2:import * as cp from "child_process"
3:import * as crypto from "crypto"
4:import envPaths from "env-paths"
5:import { promises as fs } from "fs"
6:import * as net from "net"
7:import * as os from "os"
8:import * as path from "path"
9:import safeCompare from "safe-compare"
10:import * as util from "util"
11:import xdgBasedir from "xdg-basedir"
12:import { vsRootPath } from "./constants"
151:  await util.promisify(crypto.randomFill)(buffer)
import { promises as fs } from "fs"
import * as path from "path"
import { parse, parseConfigFile, setDefaults } from "../../src/node/cli"
import { runCodeServer } from "../../src/node/main"
import { workspaceDir } from "./constants"
import { tmpdir } from "./helpers"
import * as httpserver from "./httpserver"

export async function setup(argv: string[], configFile?: string): Promise<httpserver.HttpServer> {
  // This will be used as the data directory to ensure instances do not bleed
  // into each other.
  const dir = await tmpdir(workspaceDir)

  // VS Code complains if the logs dir is missing which spams the output.
  // TODO: Does that mean we are not creating it when we should be?
  await fs.mkdir(path.join(dir, "logs"))

  const cliArgs = parse([
    `--config=${path.join(dir, "config.yaml")}`,
    `--user-data-dir=${dir}`,
    "--bind-addr=localhost:0",
    "--log=warn",
    ...argv,
  ])
  const configArgs = parseConfigFile(configFile || "", "test/integration.ts")
  const args = await setDefaults(cliArgs, configArgs)

  const server = await runCodeServer(args)

  return new httpserver.HttpServer(server)
}

~~~

**Assistant**

~~~
The server code already unlinks a stale socket on start, so I'll pin the shutdown cleanup with a test. The missing part is permissions and ownership. I'm writing the tests first.
~~~

#### 6. bash

~~~
cd /testbed; grep '"version"' node_modules/js-yaml/package.json; node -v; node -e 'console.log(require("js-yaml").load("a: 0770\nb: 770\nc: \"0770\""))'; getent group daemon; getent passwd daemon; grep -n "parseConfigFile\|configFile" test/unit/node/cli.test.ts; sed -n 1,40p test/unit/node/cli.test.ts; sed -n 300,400p test/unit/node/cli.test.ts
~~~

**Result 6**

~~~
exit code 0, 0.5s
  "version": "4.1.0",
v14.21.3
{ a: 770, b: 770, c: '0770' }
daemon:x:1:
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
375:        configFile: "/pathtoconfig",
389:        configFile: fakePath,
import { Level, logger } from "@coder/logger"
import { promises as fs } from "fs"
import * as net from "net"
import * as os from "os"
import * as path from "path"
import {
  UserProvidedArgs,
  bindAddrFromArgs,
  defaultConfigFile,
  parse,
  readSocketPath,
  setDefaults,
  shouldOpenInExistingInstance,
  splitOnFirstEquals,
  toVsCodeArgs,
} from "../../../src/node/cli"
import { shouldSpawnCliProcess } from "../../../src/node/main"
import { generatePassword, paths } from "../../../src/node/util"
import { clean, useEnv, tmpdir } from "../../utils/helpers"

// The parser should not set any defaults so the caller can determine what
// values the user actually set. These are only set after explicitly calling
// `setDefaults`.
const defaults = {
  auth: "password",
  host: "localhost",
  port: 8080,
  "proxy-domain": [],
  usingEnvPassword: false,
  usingEnvHashedPassword: false,
  "extensions-dir": path.join(paths.data, "extensions"),
  "user-data-dir": paths.data,
  _: [],
}

describe("parser", () => {
  beforeEach(() => {
    delete process.env.LOG_LEVEL
    delete process.env.PASSWORD
    console.log = jest.fn()

  it("should use env var hashed password", async () => {
    process.env.HASHED_PASSWORD =
      "$argon2i$v=19$m=4096,t=3,p=1$0qR/o+0t00hsbJFQCKSfdQ$oFcM4rL6o+B7oxpuA4qlXubypbBPsf+8L531U7P9HYY" // test
    const args = parse([])
    expect(args).toEqual({})

    const defaultArgs = await setDefaults(args)
    expect(defaultArgs).toEqual({
      ...defaults,
      "hashed-password":
        "$argon2i$v=19$m=4096,t=3,p=1$0qR/o+0t00hsbJFQCKSfdQ$oFcM4rL6o+B7oxpuA4qlXubypbBPsf+8L531U7P9HYY",
      usingEnvHashedPassword: true,
    })
  })

  it("should use env var github token", async () => {
    process.env.GITHUB_TOKEN = "ga-foo"
    const args = parse([])
    expect(args).toEqual({})

    const defaultArgs = await setDefaults(args)
    expect(defaultArgs).toEqual({
      ...defaults,
      "github-auth": "ga-foo",
    })
    expect(process.env.GITHUB_TOKEN).toBe(undefined)
  })

  it("should error if password passed in", () => {
    expect(() => parse(["--password", "supersecret123"])).toThrowError(
      "--password can only be set in the config file or passed in via $PASSWORD",
    )
  })

  it("should error if hashed-password passed in", () => {
    expect(() => parse(["--hashed-password", "fdas423fs8a"])).toThrowError(
      "--hashed-password can only be set in the config file or passed in via $HASHED_PASSWORD",
    )
  })

  it("should error if github-auth passed in", () => {
    expect(() => parse(["--github-auth", "fdas423fs8a"])).toThrowError(
      "--github-auth can only be set in the config file or passed in via $GITHUB_TOKEN",
    )
  })

  it("should filter proxy domains", async () => {
    const args = parse(["--proxy-domain", "*.coder.com", "--proxy-domain", "coder.com", "--proxy-domain", "coder.org"])
    expect(args).toEqual({
      "proxy-domain": ["*.coder.com", "coder.com", "coder.org"],
    })

    const defaultArgs = await setDefaults(args)
    expect(defaultArgs).toEqual({
      ...defaults,
      "proxy-domain": ["coder.com", "coder.org"],
    })
  })
  it("should allow '=,$/' in strings", async () => {
    const args = parse([
      "--disable-update-check",
      "$argon2i$v=19$m=4096,t=3,p=1$0qr/o+0t00hsbjfqcksfdq$ofcm4rl6o+b7oxpua4qlxubypbbpsf+8l531u7p9hyy",
    ])
    expect(args).toEqual({
      "disable-update-check": true,
      _: ["$argon2i$v=19$m=4096,t=3,p=1$0qr/o+0t00hsbjfqcksfdq$ofcm4rl6o+b7oxpua4qlxubypbbpsf+8l531u7p9hyy"],
    })
  })
  it("should parse options with double-dash and multiple equal signs ", async () => {
    const args = parse(
      [
        "--hashed-password=$argon2i$v=19$m=4096,t=3,p=1$0qr/o+0t00hsbjfqcksfdq$ofcm4rl6o+b7oxpua4qlxubypbbpsf+8l531u7p9hyy",
      ],
      {
        configFile: "/pathtoconfig",
      },
    )
    expect(args).toEqual({
      "hashed-password":
        "$argon2i$v=19$m=4096,t=3,p=1$0qr/o+0t00hsbjfqcksfdq$ofcm4rl6o+b7oxpua4qlxubypbbpsf+8l531u7p9hyy",
    })
  })
  it("should throw an error for invalid config values", async () => {
    const fakePath = "/fake-config-path"
    const expectedErrMsg = `error reading ${fakePath}: `

    expect(() =>
      parse(["--foo"], {
        configFile: fakePath,
      }),
    ).toThrowError(expectedErrMsg)
  })
  it("should ignore optional strings set to false", async () => {
    expect(parse(["--cert=false"])).toEqual({})
  })
  it("should use last flag", async () => {
    expect(parse(["--port", "8081", "--port", "8082"])).toEqual({
      port: 8082,
    })
  })

~~~

#### 7. edit

~~~
{
 "path": "/testbed/test/unit/node/app.test.ts",
 "old": "  it(\"should create an https server if args.cert exists\", async () => {",
 "new": "  it(\"should remove the socket when disposed\", async () => {\n    const defaultArgs = await setDefaults({\n      socket: tmpFilePath,\n    })\n\n    const app = await createApp(defaultArgs)\n    expect((await promises.stat(tmpFilePath)).isSocket()).toBe(true)\n\n    await app.dispose()\n    await expect(promises.stat(tmpFilePath)).rejects.toThrow(\"ENOENT\")\n  })\n\n  it.each([\n    [\"777\", 0o777],\n    [\"0770\", 0o770],\n    [\"600\", 0o600],\n  ])(\"should change the file mode of a socket to %s\", async (mode, expected) => {\n    const defaultArgs = await setDefaults({\n      socket: tmpFilePath,\n      \"socket-mode\": mode,\n    })\n\n    const app = await createApp(defaultArgs)\n\n    expect((await promises.stat(tmpFilePath)).mode & 0o777).toBe(expected)\n    await app.dispose()\n  })\n\n  // Only root can give files away.\n  const itRoot = process.getuid && process.getuid() === 0 ? it : it.skip\n  itRoot.each([\n    [\"user and group\", { \"socket-user\": \"1\", \"socket-group\": \"2\" }, 1, 2],\n    [\"only user\", { \"socket-user\": \"1\" }, 1, undefined],\n    [\"only group\", { \"socket-group\": \"2\" }, undefined, 2],\n    [\"user by name\", { \"socket-user\": \"daemon\" }, 1, undefined],\n    [\"group by name\", { \"socket-group\": \"daemon\" }, undefined, 1],\n  ])(\"should change the owner of a socket (%s)\", async (_, ownership, uid, gid) => {\n    const defaultArgs = await setDefaults({\n      socket: tmpFilePath,\n      \"socket-mode\": \"0770\",\n      ...ownership,\n    })\n\n    const app = await createApp(defaultArgs)\n\n    const stat = await promises.stat(tmpFilePath)\n    expect(stat.uid).toBe(uid ?? process.getuid())\n    expect(stat.gid).toBe(gid ?? process.getgid())\n    expect(stat.mode & 0o777).toBe(0o770)\n    await app.dispose()\n  })\n\n  it(\"should reject and clean up if the socket permissions cannot be set\", async () => {\n    const defaultArgs = await setDefaults({\n      socket: tmpFilePath,\n      \"socket-group\": \"no-such-group-exists\",\n    })\n\n    await expect(createApp(defaultArgs)).rejects.toThrow(\"no-such-group-exists\")\n    await expect(promises.stat(tmpFilePath)).rejects.toThrow(\"ENOENT\")\n  })\n\n  it(\"should ignore socket permissions without a socket\", async () => {\n    const defaultArgs = await setDefaults({\n      port,\n      \"socket-mode\": \"0770\",\n      \"socket-group\": \"no-such-group-exists\",\n    })\n\n    const app = await createApp(defaultArgs)\n    expect(app.server.listening).toBe(true)\n    await app.dispose()\n  })\n\n  it(\"should create an https server if args.cert exists\", async () => {"
}
~~~

**Result 7**

~~~
Edited /testbed/test/unit/node/app.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Transport notice**

~~~
Connection lost during response.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/test/unit/node/cli.test.ts",
 "old": "  it(\"should use last flag\", async () => {",
 "new": "  it(\"should parse socket permission flags\", async () => {\n    expect(\n      parse([\"--socket=mumble\", \"--socket-mode\", \"0770\", \"--socket-user=user\", \"--socket-group\", \"group\"]),\n    ).toEqual({\n      socket: path.resolve(\"mumble\"),\n      \"socket-mode\": \"0770\",\n      \"socket-user\": \"user\",\n      \"socket-group\": \"group\",\n    })\n    expect(parse([\"--socket-mode=777\"])).toEqual({ \"socket-mode\": \"777\" })\n    expect(() => parse([\"--socket-mode\"])).toThrowError(/--socket-mode requires a value/)\n    expect(() => parse([\"--socket-user\"])).toThrowError(/--socket-user requires a value/)\n    expect(() => parse([\"--socket-group\"])).toThrowError(/--socket-group requires a value/)\n  })\n\n  it.each([\"rwx\", \"888\", \"0799\", \"77\", \"77777\"])(\"should error if socket mode is invalid (%s)\", (mode) => {\n    expect(() => parse([\"--socket-mode\", mode])).toThrowError(/--socket-mode must be an octal file mode/)\n  })\n\n  it(\"should error if the mode in --socket is invalid\", () => {\n    expect(() => parse([\"--socket\", \"/tmp/a.sock,0999\"])).toThrowError(/--socket-mode must be an octal file mode/)\n  })\n\n  it.each([\n    [\n      \"/var/run/code-server.sock,0770,user,group\",\n      { \"socket-mode\": \"0770\", \"socket-user\": \"user\", \"socket-group\": \"group\" },\n    ],\n    [\"/var/run/code-server.sock,0770,,group\", { \"socket-mode\": \"0770\", \"socket-group\": \"group\" }],\n    [\"/var/run/code-server.sock,0770,user\", { \"socket-mode\": \"0770\", \"socket-user\": \"user\" }],\n    [\"/var/run/code-server.sock,0770\", { \"socket-mode\": \"0770\" }],\n    [\"/var/run/code-server.sock,,user,group\", { \"socket-user\": \"user\", \"socket-group\": \"group\" }],\n    [\"/var/run/code-server.sock,0770,1000,1001\", { \"socket-mode\": \"0770\", \"socket-user\": \"1000\", \"socket-group\": \"1001\" }],\n    [\"/var/run/code-server.sock\", {}],\n  ])(\"should parse permissions in --socket %s\", (value, permissions) => {\n    const expected = { socket: path.resolve(\"/var/run/code-server.sock\"), ...permissions }\n    expect(parse([\"--socket\", value])).toEqual(expected)\n    expect(parse([`--socket=${value}`])).toEqual(expected)\n    expect(parseConfigFile(`socket: ${value}`, \"/config\")).toEqual({ ...expected, config: \"/config\" })\n  })\n\n  it.each([\"/tmp/a,b.sock\", \"/tmp/a,b/c.sock\", \"/tmp/a,0770/c.sock\"])(\n    \"should keep commas that belong to the socket path (%s)\",\n    (value) => {\n      expect(parse([\"--socket\", value])).toEqual({ socket: path.resolve(value) })\n      expect(parse([\"--socket\", `${value},0770`])).toEqual({ socket: path.resolve(value), \"socket-mode\": \"0770\" })\n    },\n  )\n\n  it(\"should use last flag\", async () => {"
}
~~~

**Result 8**

~~~
Edited /testbed/test/unit/node/cli.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/test/unit/node/cli.test.ts",
 "old": "  parse,\n  readSocketPath,",
 "new": "  parse,\n  parseConfigFile,\n  readSocketPath,"
}
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; for f in app cli; do CS_DISABLE_PLUGINS=true ./test/node_modules/.bin/jest test/unit/node/$f.test.ts --coverage=false --forceExit 2>&1 | grep -E \"✓|✕|^Tests|rror\" | head -120; done",
 "timeout_s": 200
}
~~~

**Result 9**

~~~
Edited /testbed/test/unit/node/cli.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 10**

~~~
exit code 0, 29.2s
    test/unit/node/app.test.ts:129:7 - error TS2345: Argument of type '{ socket: string; "socket-mode": string; }' is not assignable to parameter of type 'UserProvidedArgs'.
    test/unit/node/app.test.ts:149:7 - error TS2345: Argument of type '{ "socket-user": string; "socket-group": string; socket: string; "socket-mode": string; } | { "socket-user": string; socket: string; "socket-mode": string; } | { "socket-group": string; socket: string; "socket-mode": string; }' is not assignable to parameter of type 'UserProvidedArgs'.
    test/unit/node/app.test.ts:165:7 - error TS2345: Argument of type '{ socket: string; "socket-group": string; }' is not assignable to parameter of type 'UserProvidedArgs'.
    test/unit/node/app.test.ts:175:7 - error TS2345: Argument of type '{ port: number; "socket-mode": string; "socket-group": string; }' is not assignable to parameter of type 'UserProvidedArgs'.
Tests:       0 total
    ✓ should parse nothing (5 ms)
    ✓ should parse all available options (5 ms)
    ✓ should work with short options (1 ms)
    ✓ should use log level env var (2 ms)
    ✓ should prefer --log to env var and --verbose to --log (7 ms)
    ✓ should ignore invalid log level env var (1 ms)
    ✓ should error if value isn't provided (92 ms)
    ✓ should error if value is invalid (3 ms)
    ✓ should error if the option doesn't exist (1 ms)
    ✓ should not error if the value is optional
    ✓ should not allow option-like values (2 ms)
    ✓ should allow positional arguments before options (1 ms)
    ✓ should support repeatable flags (1 ms)
    ✓ should enforce cert-key with cert value or otherwise generate one (575 ms)
    ✓ should override with --link (2 ms)
    ✓ should use env var password (1 ms)
    ✓ should use env var hashed password (2 ms)
    ✓ should use env var github token (3 ms)
    ✓ should error if password passed in (3 ms)
    ✓ should error if hashed-password passed in (1 ms)
    ✓ should error if github-auth passed in (2 ms)
    ✓ should filter proxy domains (2 ms)
    ✓ should allow '=,$/' in strings (1 ms)
    ✓ should parse options with double-dash and multiple equal signs
    ✓ should throw an error for invalid config values (1 ms)
    ✓ should ignore optional strings set to false
    ✕ should parse socket permission flags (1 ms)
    ✕ should error if socket mode is invalid (rwx) (53 ms)
    ✕ should error if socket mode is invalid (888) (5 ms)
    ✕ should error if socket mode is invalid (0799) (3 ms)
    ✕ should error if socket mode is invalid (77) (3 ms)
    ✕ should error if socket mode is invalid (77777) (2 ms)
    ✕ should error if the mode in --socket is invalid (1 ms)
    ✕ should parse permissions in --socket /var/run/code-server.sock,0770,user,group (5 ms)
    ✕ should parse permissions in --socket /var/run/code-server.sock,0770,,group (1 ms)
    ✕ should parse permissions in --socket /var/run/code-server.sock,0770,user (1 ms)
    ✕ should parse permissions in --socket /var/run/code-server.sock,0770 (1 ms)
    ✕ should parse permissions in --socket /var/run/code-server.sock,,user,group
    ✕ should parse permissions in --socket /var/run/code-server.sock,0770,1000,1001 (11 ms)
    ✓ should parse permissions in --socket /var/run/code-server.sock (6 ms)
    ✕ should keep commas that belong to the socket path (/tmp/a,b.sock) (2 ms)
    ✕ should keep commas that belong to the socket path (/tmp/a,b/c.sock) (1 ms)
    ✕ should keep commas that belong to the socket path (/tmp/a,0770/c.sock) (1 ms)
    ✓ should use last flag (1 ms)
    ✓ should use existing if inside code-server (1 ms)
    ✓ should use existing if --reuse-window is set (3 ms)
    ✓ should use existing if --new-window is set (2 ms)
    ✓ should use existing if no unrelated flags are set, has positional, and socket is active (18 ms)
    ✓ should split on the first equals (1 ms)
    ✓ should split on first equals regardless of multiple equals signs
    ✓ should always return the first element before an equals
    ✓ should return false if no 'extension' related args passed in
    ✓ should return true if 'list-extensions' passed in
    ✓ should return true if 'install-extension' passed in
    ✓ should return true if 'uninstall-extension' passed in
    ✓ should return the bind address (1 ms)
    ✓ should use the bind-address if set in args (3 ms)
    ✓ should use the host if set in args
    ✓ should use process.env.PORT if set
    ✓ should set port if in args (1 ms)
    ✓ should use the args.port over process.env.PORT if both set
    ✓ should return the default config file as a string (7 ms)
    ✓ should throw an error if it can't read the file (3 ms)
    ✓ should return undefined if it can't read the file (3 ms)
    ✓ should return the file contents (2 ms)
    ✓ should return the same file contents for two different calls (2 ms)
    ✓ should convert empty args (1 ms)
    ✓ should ignore regular file (2 ms)
    > 293 |     return new Error(msg)
      at error (src/node/cli.ts:293:12)
  ● parser › should error if socket mode is invalid (rwx)
    expect(received).toThrowError(expected)
        > 293 |     return new Error(msg)
      at error (src/node/cli.ts:293:12)
      at Object.throwingMatcher [as toThrowError] (test/node_modules/expect/build/index.js:382:21)
  ● parser › should error if socket mode is invalid (888)
    expect(received).toThrowError(expected)
        > 293 |     return new Error(msg)
      at error (src/node/cli.ts:293:12)
      at Object.throwingMatcher [as toThrowError] (test/node_modules/expect/build/index.js:382:21)
  ● parser › should error if socket mode is invalid (0799)
    expect(received).toThrowError(expected)
        > 293 |     return new Error(msg)
      at error (src/node/cli.ts:293:12)
      at Object.throwingMatcher [as toThrowError] (test/node_modules/expect/build/index.js:382:21)
  ● parser › should error if socket mode is invalid (77)
    expect(received).toThrowError(expected)
        > 293 |     return new Error(msg)
      at error (src/node/cli.ts:293:12)
      at Object.throwingMatcher [as toThrowError] (test/node_modules/expect/build/index.js:382:21)
  ● parser › should error if socket mode is invalid (77777)
    expect(received).toThrowError(expected)
        > 293 |     return new Error(msg)
      at error (src/node/cli.ts:293:12)
      at Object.throwingMatcher [as toThrowError] (test/node_modules/expect/build/index.js:382:21)
  ● parser › should error if the mode in --socket is invalid
    expect(received).toThrowError(expected)
      416 |   it("should error if the mode in --socket is invalid", () => {
    > 417 |     expect(() => parse(["--socket", "/tmp/a.sock,0999"])).toThrowError(/--socket-mode must be an octal file mode/)
Tests:       16 failed, 52 passed, 68 total

~~~

**Assistant**

~~~
The failures are for the issue's reason. Now the implementation.
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/node/cli.ts",
 "old": "  socket?: string\n  version?: boolean",
 "new": "  socket?: string\n  \"socket-mode\"?: string\n  \"socket-user\"?: string\n  \"socket-group\"?: string\n  version?: boolean"
}
~~~

**Result 11**

~~~
Edited /testbed/src/node/cli.ts (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/node/cli.ts",
 "old": "  socket: { type: \"string\", path: true, description: \"Path to a socket (bind-addr will be ignored).\" },\n",
 "new": "  socket: {\n    type: \"string\",\n    path: true,\n    description:\n      \"Path to a socket (bind-addr will be ignored). Permissions can be appended as `path,mode,user,group`.\\n\" +\n      \"For example: '/var/run/code-server.sock,0770,,www-data'.\",\n  },\n  \"socket-mode\": { type: \"string\", description: \"Octal file mode of the socket. For example: '0770'.\" },\n  \"socket-user\": { type: \"string\", description: \"Name or id of the user that should own the socket.\" },\n  \"socket-group\": { type: \"string\", description: \"Name or id of the group that should own the socket.\" },\n"
}
~~~

**Result 12**

~~~
Edited /testbed/src/node/cli.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/node/cli.ts",
 "old": "/**\n * Parse arguments into UserProvidedArgs.  This should not go beyond checking",
 "new": "/**\n * Split `path[,mode[,user[,group]]]` into the individual socket arguments.\n * Fields that are empty or missing are omitted.\n *\n * Commas are valid in paths so they only separate permissions when what follows\n * is numeric (the mode) or empty (to skip the mode).\n */\nfunction splitSocket(value: string): Pick<UserProvidedArgs, \"socket-mode\" | \"socket-user\" | \"socket-group\"> & {\n  socket: string\n} {\n  const match = value.match(/^(.+?),(?=.)(\\d*)(?:,([^,/]*))?(?:,([^,/]*))?$/)\n  if (!match) {\n    return { socket: value }\n  }\n  const [, socket, mode, user, group] = match\n  return {\n    socket,\n    ...(mode && { \"socket-mode\": mode }),\n    ...(user && { \"socket-user\": user }),\n    ...(group && { \"socket-group\": group }),\n  }\n}\n\n/**\n * Parse arguments into UserProvidedArgs.  This should not go beyond checking"
}
~~~

**Result 13**

~~~
Edited /testbed/src/node/cli.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/node/cli.ts",
 "old": "      if (option.path) {\n        value = path.resolve(value)\n      }\n",
 "new": "      if (key === \"socket\") {\n        const { socket, ...permissions } = splitSocket(value)\n        value = socket\n        Object.assign(args, permissions)\n      }\n\n      if (option.path) {\n        value = path.resolve(value)\n      }\n"
}
~~~

**Result 14**

~~~
Edited /testbed/src/node/cli.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/node/cli.ts",
 "old": "  // If a cert was provided a key must also be provided.",
 "new": "  if (args[\"socket-mode\"] && !/^[0-7]{3,4}$/.test(args[\"socket-mode\"])) {\n    throw error(\"--socket-mode must be an octal file mode (for example 0770)\")\n  }\n\n  // If a cert was provided a key must also be provided."
}
~~~

**Result 15**

~~~
Edited /testbed/src/node/cli.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/node/app.ts",
 "old": "type ListenOptions = Pick<DefaultedArgs, \"socket\" | \"port\" | \"host\">\n",
 "new": "type SocketPermissions = Pick<DefaultedArgs, \"socket-mode\" | \"socket-user\" | \"socket-group\">\ntype ListenOptions = Pick<DefaultedArgs, \"socket\" | \"port\" | \"host\"> & SocketPermissions\n"
}
~~~

**Result 16**

~~~
Edited /testbed/src/node/app.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/node/app.ts",
 "old": "const listen = (server: http.Server, { host, port, socket }: ListenOptions) => {\n  return new Promise<void>(async (resolve, reject) => {",
 "new": "/**\n * Apply the requested owner and mode to a socket.  Anything that was not\n * requested is left as is.\n */\nconst setSocketPermissions = async (\n  socket: string,\n  { \"socket-mode\": mode, \"socket-user\": user, \"socket-group\": group }: SocketPermissions,\n): Promise<void> => {\n  if (user || group) {\n    // Node can only change ownership by numeric id so use chown, which also\n    // resolves names.\n    const owner = `${user || \"\"}${group ? `:${group}` : \"\"}`\n    await promisify(cp.execFile)(\"chown\", [\"--\", owner, socket])\n  }\n  // This comes last so the new mode never applies to the previous owner.\n  if (mode) {\n    await fs.chmod(socket, mode)\n  }\n}\n\nconst listen = async (server: http.Server, options: ListenOptions): Promise<void> => {\n  const { host, port, socket } = options\n\n  await new Promise<void>(async (resolve, reject) => {"
}
~~~

**Result 17**

~~~
Edited /testbed/src/node/app.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/node/app.ts",
 "old": "      server.listen(port, host.replace(/^\\[|\\]$/g, \"\"), onListen)\n    }\n  })\n}",
 "new": "      server.listen(port, host.replace(/^\\[|\\]$/g, \"\"), onListen)\n    }\n  })\n\n  if (socket) {\n    try {\n      await setSocketPermissions(socket, options)\n    } catch (error) {\n      // Do not keep serving on a socket with the wrong permissions.  Closing\n      // also removes the socket.\n      server.close()\n      throw error\n    }\n  }\n}"
}
~~~

**Result 18**

~~~
Edited /testbed/src/node/app.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/node/app.ts",
 "old": "import compression from \"compression\"\nimport express, { Express } from \"express\"\nimport { promises as fs } from \"fs\"\nimport http from \"http\"\nimport * as httpolyglot from \"httpolyglot\"\n",
 "new": "import * as cp from \"child_process\"\nimport compression from \"compression\"\nimport express, { Express } from \"express\"\nimport { promises as fs } from \"fs\"\nimport http from \"http\"\nimport * as httpolyglot from \"httpolyglot\"\nimport { promisify } from \"util\"\n"
}
~~~

**Result 19**

~~~
Edited /testbed/src/node/app.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/CHANGELOG.md",
 "old": "### Changed\n\n- Add here\n\n## [4.0.2]",
 "new": "### Changed\n\n- Add here\n\n### Added\n\n- Added `--socket-mode`, `--socket-user`, and `--socket-group` to set the\n  permissions of the socket created by `--socket`. They can also be given\n  together with the path: `--socket path,mode,user,group`.\n\n## [4.0.2]"
}
~~~

**Result 20**

~~~
Edited /testbed/CHANGELOG.md (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; for f in app cli; do CS_DISABLE_PLUGINS=true ./test/node_modules/.bin/jest test/unit/node/$f.test.ts --coverage=false --forceExit 2>&1 | grep -E \"✕|socket|^Tests|rror|●\" | head -60; done; git stash list; npx tsc --noEmit -p . 2>&1 | head; npx eslint src/node/app.ts src/node/cli.ts test/unit/node/{app,cli}.test.ts; npx prettier --check src/node/app.ts src/node/cli.ts CHANGELOG.md test/unit/node/{app,cli}.test.ts",
 "timeout_s": 300
}
~~~

**Result 21**

~~~
exit code 1, 38.6s
    ✓ should handle error events on the server (20 ms)
    ✓ should reject errors that happen before the server can listen (2 ms)
    ✕ should unlink a socket before listening on the socket (9 ms)
    ✓ should remove the socket when disposed (2 ms)
    ✓ should change the file mode of a socket to 777 (1 ms)
    ✓ should change the file mode of a socket to 0770 (2 ms)
    ✓ should change the file mode of a socket to 600 (1 ms)
    ✓ should change the owner of a socket (user and group) (43 ms)
    ✓ should change the owner of a socket (only user) (26 ms)
    ✓ should change the owner of a socket (only group) (31 ms)
    ✓ should change the owner of a socket (user by name) (31 ms)
    ✓ should change the owner of a socket (group by name) (30 ms)
    ✓ should reject and clean up if the socket permissions cannot be set (28 ms)
    ✓ should ignore socket permissions without a socket (2 ms)
    ✓ should throw and error if no address (4 ms)
  handleServerError
    ✓ should log an error if resolved is true (1 ms)
  handleArgsSocketCatchError
    ✓ should log an error if its not an NodeJS.ErrnoException
    ✓ should log an error if its not an NodeJS.ErrnoException (and the error has a message)
    ✓ should not log an error if its a iNodeJS.ErrnoException (1 ms)
    ✓ should log an error if the code is not ENOENT (and the error has a message)
    ✓ should log an error if the code is not ENOENT
  ● createApp › should unlink a socket before listening on the socket
      98 |   it("should unlink a socket before listening on the socket", async () => {
Tests:       1 failed, 24 passed, 25 total
    ✓ should error if value isn't provided (67 ms)
    ✓ should error if value is invalid (6 ms)
    ✓ should error if the option doesn't exist (1 ms)
    ✓ should not error if the value is optional (1 ms)
    ✓ should error if password passed in (1 ms)
    ✓ should error if hashed-password passed in
    ✓ should error if github-auth passed in (1 ms)
    ✓ should throw an error for invalid config values (1 ms)
    ✓ should parse socket permission flags (3 ms)
    ✓ should error if socket mode is invalid (rwx) (1 ms)
    ✓ should error if socket mode is invalid (888) (1 ms)
    ✓ should error if socket mode is invalid (0799)
    ✓ should error if socket mode is invalid (77) (1 ms)
    ✓ should error if socket mode is invalid (77777)
    ✓ should error if the mode in --socket is invalid
    ✓ should parse permissions in --socket /var/run/code-server.sock,0770,user,group (5 ms)
    ✓ should parse permissions in --socket /var/run/code-server.sock,0770,,group (1 ms)
    ✓ should parse permissions in --socket /var/run/code-server.sock,0770,user (1 ms)
    ✓ should parse permissions in --socket /var/run/code-server.sock,0770 (1 ms)
    ✓ should parse permissions in --socket /var/run/code-server.sock,,user,group (1 ms)
    ✓ should parse permissions in --socket /var/run/code-server.sock,0770,1000,1001 (1 ms)
    ✓ should parse permissions in --socket /var/run/code-server.sock (1 ms)
    ✓ should keep commas that belong to the socket path (/tmp/a,b.sock)
    ✓ should keep commas that belong to the socket path (/tmp/a,b/c.sock)
    ✓ should keep commas that belong to the socket path (/tmp/a,0770/c.sock) (1 ms)
    ✓ should use existing if no unrelated flags are set, has positional, and socket is active (15 ms)
    ✓ should throw an error if it can't read the file (2 ms)
Tests:       68 passed, 68 total

/testbed/test/unit/node/cli.test.ts
  429:6  error  Replace `"/var/run/code-server.sock,0770,1000,1001",·{·"socket-mode":·"0770",·"socket-user":·"1000",·"socket-group":·"1001"·}` with `⏎······"/var/run/code-server.sock,0770,1000,1001",⏎······{·"socket-mode":·"0770",·"socket-user":·"1000",·"socket-group":·"1001"·},⏎····`  prettier/prettier

✖ 1 problem (1 error, 0 warnings)
  1 error and 0 warnings potentially fixable with the `--fix` option.

Checking formatting...
[warn] test/unit/node/cli.test.ts
[warn] Code style issues found in the above file(s). Forgot to run Prettier?

~~~

**Assistant**

~~~
One existing test (`should unlink a socket…`) fails. I need to know whether I caused it.
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; J=\"./test/node_modules/.bin/jest test/unit/node/app.test.ts --coverage=false --forceExit\"; export CS_DISABLE_PLUGINS=true; $J 2>&1 | grep -A25 \"●.*unlink a socket\" | head -40\nrm -rf /tmp/base; mkdir /tmp/base; git diff > /tmp/base/p.diff\n# baseline in a copy\ncp -r src test package.json tsconfig.json typings /tmp/base/ 2>/dev/null; ln -s /testbed/node_modules /tmp/base/node_modules; ln -s /testbed/vendor /tmp/base/vendor\ncd /tmp/base; for f in src/node/app.ts src/node/cli.ts test/unit/node/app.test.ts test/unit/node/cli.test.ts; do git -C /testbed show HEAD:$f > $f; done\n$J 2>&1 | grep -E \"✕|✓|^Tests|Expected|Received\"",
 "timeout_s": 200
}
~~~

#### 23. edit

~~~
{
 "path": "/testbed/test/unit/node/cli.test.ts",
 "old": "    [\"/var/run/code-server.sock,0770,1000,1001\", { \"socket-mode\": \"0770\", \"socket-user\": \"1000\", \"socket-group\": \"1001\" }],",
 "new": "    [\n      \"/var/run/code-server.sock,0770,1000,1001\",\n      { \"socket-mode\": \"0770\", \"socket-user\": \"1000\", \"socket-group\": \"1001\" },\n    ],"
}
~~~

**Result 22**

~~~
exit code 0, 41.6s
  ● createApp › should unlink a socket before listening on the socket

    expect(received).rejects.toThrow()

    Received promise resolved instead of rejected
    Resolved to value: undefined

      93 |     }
      94 |
    > 95 |     expect(() => masterBall()).rejects.toThrow(`listen EACCES: permission denied 127.0.0.1:${port}`)
         |     ^
      96 |   })
      97 |
      98 |   it("should unlink a socket before listening on the socket", async () => {

      at expect (test/node_modules/expect/build/index.js:178:15)
      at test/unit/node/app.test.ts:95:5
      at fulfilled (test/unit/node/app.test.ts:24:58)

Test Suites: 1 failed, 1 total
Tests:       1 failed, 24 passed, 25 total
Snapshots:   0 total
Time:        2.736 s
Ran all test suites matching /test\/unit\/node\/app.test.ts/i.
Force exiting Jest: Have you considered using `--detectOpenHandles` to detect async operations that kept running after all tests finished?
    ✓ should return an Express app, a WebSockets Express app and an http server (22 ms)
    ✓ should handle error events on the server (25 ms)
    ✓ should reject errors that happen before the server can listen (3 ms)
    ✕ should unlink a socket before listening on the socket (7 ms)
    ✓ should create an https server if args.cert exists (26 ms)
    ✓ should throw and error if no address (4 ms)
    ✓ should return the address if it exists
    ✓ should call reject if resolved is false (1 ms)
    ✓ should log an error if resolved is true (1 ms)
    ✓ should log an error if its not an NodeJS.ErrnoException
    ✓ should log an error if its not an NodeJS.ErrnoException (and the error has a message) (1 ms)
    ✓ should not log an error if its a iNodeJS.ErrnoException
    ✓ should log an error if the code is not ENOENT (and the error has a message)
    ✓ should log an error if the code is not ENOENT (1 ms)
    Received promise resolved instead of rejected
Tests:       1 failed, 13 passed, 14 total

~~~

**Result 23**

~~~
Edited /testbed/test/unit/node/cli.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Solver note**

~~~
That test failure isn't from my changes: it also fails on the unmodified code, since root in the container can bind port 2. Next I'll run the remaining unit tests, formatting, and a real start with SIGTERM and SIGKILL/restart.


~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; npx prettier --check test/unit/node/{app,cli}.test.ts; npx tsc --noEmit -p . && echo tsc ok\nCS_DISABLE_PLUGINS=true ./test/node_modules/.bin/jest test/unit --coverage=false --forceExit 2>&1 | grep -E \"✕|^(PASS|FAIL|Tests)|●\"\nrm -rf /tmp/run; mkdir /tmp/run; npx tsc -p . --outDir /tmp/run/out; cp package.json /tmp/run; ln -s /testbed/node_modules /tmp/run/node_modules; ln -s /testbed/vendor /tmp/run/vendor; ls /tmp/run/out | head\ncd /tmp/run; E=$(find out -name entry.js | head -1)\nrun(){ PASSWORD=x node $E --config /tmp/run/c.yaml --user-data-dir /tmp/run/d --socket /tmp/run/s.sock,0770,,daemon >log 2>&1 & P=$!; sleep 5; ls -l s.sock; }\nrun; kill -TERM $P; sleep 2; ls s.sock; tail -5 log\nrun; pkill -KILL -f entry.js; sleep 1; ls s.sock; run; kill -TERM $P; sleep 2; ls s.sock; tail -5 log\nnode $E --help | grep -A2 socket\nrm -rf /tmp/run /tmp/base; cd /testbed; git status --short | grep -v dockerignore; git diff src",
 "timeout_s": 500
}
~~~

**Result 24**

~~~
exit code 137 (killed, probably out of memory), 115.4s
Checking formatting...
All matched files use Prettier code style!
tsc ok
PASS test/unit/node/constants.test.ts (28.223 s)
PASS test/unit/node/socket.test.ts (29.963 s)
PASS test/unit/node/update.test.ts (31.097 s)
PASS test/unit/node/util.test.ts (34.252 s)
FAIL test/unit/node/app.test.ts (34.833 s)
  ● createApp › should unlink a socket before listening on the socket
PASS test/unit/common/emitter.test.ts
PASS test/unit/node/settings.test.ts
FAIL test/unit/node/routes/vscode.test.ts (38.501 s)
  ● vscode › should load all route variations
  ● vscode › should redirect to the passed in workspace using human-readable query
  ● vscode › should redirect to the passed in folder using human-readable query
  ● vscode › should redirect to last query folder/workspace
  ● vscode › should do nothing when nothing is passed in
  ● vscode › should not redirect when last opened is ignored
PASS test/unit/node/proxy.test.ts (38.752 s)
PASS test/unit/node/http.test.ts
PASS test/unit/node/routes/login.test.ts (9.326 s)
PASS test/unit/helpers.test.ts
PASS test/unit/node/routes/health.test.ts
PASS test/unit/common/http.test.ts
PASS test/unit/node/routes/static.test.ts (6.951 s)
PASS test/unit/node/routes/errors.test.ts
FAIL test/unit/node/plugin.test.ts (15.111 s)
  ● Console
  ● plugin › /api/applications
  ● plugin › /test-plugin/test-app
  ● plugin › /test-plugin/test-app (websocket)
  ● plugin › /test-plugin/test-app (websocket)
  ● plugin › /test-plugin/error
PASS test/unit/common/util.test.ts (18.19 s)
PASS test/unit/node/cli.test.ts (8.22 s)
Tests:       11 failed, 216 passed, 227 total
common
node
srwxrwx--- 1 root daemon 0 Dec 23 06:05 s.sock
/bin/ls: cannot access 's.sock': No such file or directory
[2026-12-23T06:05:04.050Z] info  Using config file /tmp/run/c.yaml
[2026-12-23T06:05:04.051Z] info  HTTP server listening on /tmp/run/s.sock
[2026-12-23T06:05:04.051Z] info    - Authentication is enabled
[2026-12-23T06:05:04.051Z] info      - Using password from $PASSWORD
[2026-12-23T06:05:04.051Z] info    - Not serving HTTPS
srwxrwx--- 1 root daemon 0 Dec 23 06:05 s.sock

~~~

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Solver note**

~~~
The exit 137 was not an out-of-memory kill; my `pkill -f entry.js` matched its own shell. I'll redo the kill and restart by PID, and run the `vscode` and `plugin` suites on the unmodified copy to see whether those failures predate my changes.


~~~

#### 25. bash

~~~
{
 "command": "cd /tmp/run || exit 1; ps -eo pid,args | grep \"[e]ntry.js\"\nE=$(find out -name entry.js | head -1)\nfor p in $(pgrep -x node); do tr '\\0' ' ' </proc/$p/cmdline | grep -q \"/tmp/run/s.sock\" && kill -KILL $p; done; sleep 1\necho \"after SIGKILL:\"; ls -l s.sock\nPASSWORD=x node $E --config /tmp/run/c.yaml --user-data-dir /tmp/run/d --socket /tmp/run/s.sock,0770,,daemon >log 2>&1 & P=$!\nsleep 6; cd /tmp/run; echo \"after restart:\"; ls -l s.sock; cat log; kill -TERM $P; sleep 2; echo \"after SIGTERM:\"; ls s.sock\nnode $(find out -name entry.js | head -1) --config /tmp/run/c.yaml --help | grep -A1 -e --socket",
 "timeout_s": 90
}
~~~

#### 26. bash

~~~
{
 "command": "cd /tmp/base && grep -c socket-mode src/node/cli.ts src/node/app.ts; CS_DISABLE_PLUGINS=true ./test/node_modules/.bin/jest test/unit/node/plugin.test.ts test/unit/node/routes/vscode.test.ts --coverage=false --forceExit 2>&1 | grep -E \"✕|^(PASS|FAIL|Tests)|Cannot find|ENOENT\" | sort | uniq -c",
 "timeout_s": 200
}
~~~

#### 27. bash

~~~
cd /testbed; git status --short; git diff src CHANGELOG.md
~~~

**Result 25**

~~~
exit code 0, 14.3s
   1249 /usr/bin/timeout -k 5 110 bash -c  limit=$1 idle=$2 note=/tmp/.hmig_stopped_$$ watch() {   local me=$BASHPID start=$SECONDS used=() n=0 all list left now k v pid   descendants() {  # every process of the command, without this watcher     local s line rest parent grew=1; all=" $$ "     while [ $grew = 1 ]; do       grew=0       for s in /proc/[0-9]*/stat; do         read -r line < "$s" || continue         pid=${line%% *} rest=${line##*) }; rest=${rest#* } parent=${rest%% *}         [ "$pid" = "$me" ] && continue         case "$all" in *" $pid "*) continue ;; esac         case "$all" in *" $parent "*) all="$all$pid "; grew=1 ;; esac       done     done     all=${all#" $$ "}   }   programs() {  # those that are neither shells nor filters; everything when there are only such     local name; list=; descendants     for pid in $all; do       read -r name < "/proc/$pid/comm" || continue       case "$name" in         bash|sh|dash|timeout|time|tail|head|grep|egrep|sed|awk|gawk|mawk|cat|tee|sort|uniq|wc|cut|tr|xargs) ;;         *) list="$list $pid" ;;       esac     done     [ -n "$list" ] || list=$all   }   while left=$((limit - SECONDS + start)); sleep $((left > 5 ? 5 : left > 0 ? left : 1)); do     if [ $((SECONDS - start)) -ge "$limit" ]; then       echo limit >> "$note"; programs; kill -TERM $list; sleep 2       descendants; kill -TERM $all; sleep 3; descendants; kill -KILL $all; return     fi     now=     while read -r k v; do [ "$k" = usage_usec ] && now=$v && break; done < /sys/fs/cgroup/cpu.stat     [ -n "$now" ] || continue     used[n]=$now; n=$((n + 1))     if [ $((n * 5)) -gt "$idle" ] && [ $((now - used[n - 1 - idle / 5])) -lt $((idle * 10000)) ]; then  # under 1%       echo idle >> "$note"; programs; kill -TERM $list; sleep 2; kill -KILL $list; used=() n=0     fi   done } watch > /dev/null 2>&1 < /dev/null & watcher=$! exec 3>&2 2> /dev/null  # bash's own "Terminated" lines bash -c "$3" 2>&3 3>&-; code=$? kill $watcher [ -s "$note" ] || exit $code read -r why < "$note"; rm -f "$note" if [ "$why" = idle ]; then   echo; echo "[harness] Stopped a program that had gone idle: for $idle s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again." else   echo; echo "[harness] Stopped at the time limit of $limit s." fi exit 124  hmig 90 60 cd /tmp/run || exit 1; ps -eo pid,args | grep "[e]ntry.js" E=$(find out -name entry.js | head -1) for p in $(pgrep -x node); do tr '\0' ' ' </proc/$p/cmdline | grep -q "/tmp/run/s.sock" && kill -KILL $p; done; sleep 1 echo "after SIGKILL:"; ls -l s.sock PASSWORD=x node $E --config /tmp/run/c.yaml --user-data-dir /tmp/run/d --socket /tmp/run/s.sock,0770,,daemon >log 2>&1 & P=$! sleep 6; cd /tmp/run; echo "after restart:"; ls -l s.sock; cat log; kill -TERM $P; sleep 2; echo "after SIGTERM:"; ls s.sock node $(find out -name entry.js | head -1) --config /tmp/run/c.yaml --help | grep -A1 -e --socket
   1255 /bin/bash -c  limit=$1 idle=$2 note=/tmp/.hmig_stopped_$$ watch() {   local me=$BASHPID start=$SECONDS used=() n=0 all list left now k v pid   descendants() {  # every process of the command, without this watcher     local s line rest parent grew=1; all=" $$ "     while [ $grew = 1 ]; do       grew=0       for s in /proc/[0-9]*/stat; do         read -r line < "$s" || continue         pid=${line%% *} rest=${line##*) }; rest=${rest#* } parent=${rest%% *}         [ "$pid" = "$me" ] && continue         case "$all" in *" $pid "*) continue ;; esac         case "$all" in *" $parent "*) all="$all$pid "; grew=1 ;; esac       done     done     all=${all#" $$ "}   }   programs() {  # those that are neither shells nor filters; everything when there are only such     local name; list=; descendants     for pid in $all; do       read -r name < "/proc/$pid/comm" || continue       case "$name" in         bash|sh|dash|timeout|time|tail|head|grep|egrep|sed|awk|gawk|mawk|cat|tee|sort|uniq|wc|cut|tr|xargs) ;;         *) list="$list $pid" ;;       esac     done     [ -n "$list" ] || list=$all   }   while left=$((limit - SECONDS + start)); sleep $((left > 5 ? 5 : left > 0 ? left : 1)); do     if [ $((SECONDS - start)) -ge "$limit" ]; then       echo limit >> "$note"; programs; kill -TERM $list; sleep 2       descendants; kill -TERM $all; sleep 3; descendants; kill -KILL $all; return     fi     now=     while read -r k v; do [ "$k" = usage_usec ] && now=$v && break; done < /sys/fs/cgroup/cpu.stat     [ -n "$now" ] || continue     used[n]=$now; n=$((n + 1))     if [ $((n * 5)) -gt "$idle" ] && [ $((now - used[n - 1 - idle / 5])) -lt $((idle * 10000)) ]; then  # under 1%       echo idle >> "$note"; programs; kill -TERM $list; sleep 2; kill -KILL $list; used=() n=0     fi   done } watch > /dev/null 2>&1 < /dev/null & watcher=$! exec 3>&2 2> /dev/null  # bash's own "Terminated" lines bash -c "$3" 2>&3 3>&-; code=$? kill $watcher [ -s "$note" ] || exit $code read -r why < "$note"; rm -f "$note" if [ "$why" = idle ]; then   echo; echo "[harness] Stopped a program that had gone idle: for $idle s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again." else   echo; echo "[harness] Stopped at the time limit of $limit s." fi exit 124  hmig 90 60 cd /tmp/run || exit 1; ps -eo pid,args | grep "[e]ntry.js" E=$(find out -name entry.js | head -1) for p in $(pgrep -x node); do tr '\0' ' ' </proc/$p/cmdline | grep -q "/tmp/run/s.sock" && kill -KILL $p; done; sleep 1 echo "after SIGKILL:"; ls -l s.sock PASSWORD=x node $E --config /tmp/run/c.yaml --user-data-dir /tmp/run/d --socket /tmp/run/s.sock,0770,,daemon >log 2>&1 & P=$! sleep 6; cd /tmp/run; echo "after restart:"; ls -l s.sock; cat log; kill -TERM $P; sleep 2; echo "after SIGTERM:"; ls s.sock node $(find out -name entry.js | head -1) --config /tmp/run/c.yaml --help | grep -A1 -e --socket
   1256 /bin/bash -c  limit=$1 idle=$2 note=/tmp/.hmig_stopped_$$ watch() {   local me=$BASHPID start=$SECONDS used=() n=0 all list left now k v pid   descendants() {  # every process of the command, without this watcher     local s line rest parent grew=1; all=" $$ "     while [ $grew = 1 ]; do       grew=0       for s in /proc/[0-9]*/stat; do         read -r line < "$s" || continue         pid=${line%% *} rest=${line##*) }; rest=${rest#* } parent=${rest%% *}         [ "$pid" = "$me" ] && continue         case "$all" in *" $pid "*) continue ;; esac         case "$all" in *" $parent "*) all="$all$pid "; grew=1 ;; esac       done     done     all=${all#" $$ "}   }   programs() {  # those that are neither shells nor filters; everything when there are only such     local name; list=; descendants     for pid in $all; do       read -r name < "/proc/$pid/comm" || continue       case "$name" in         bash|sh|dash|timeout|time|tail|head|grep|egrep|sed|awk|gawk|mawk|cat|tee|sort|uniq|wc|cut|tr|xargs) ;;         *) list="$list $pid" ;;       esac     done     [ -n "$list" ] || list=$all   }   while left=$((limit - SECONDS + start)); sleep $((left > 5 ? 5 : left > 0 ? left : 1)); do     if [ $((SECONDS - start)) -ge "$limit" ]; then       echo limit >> "$note"; programs; kill -TERM $list; sleep 2       descendants; kill -TERM $all; sleep 3; descendants; kill -KILL $all; return     fi     now=     while read -r k v; do [ "$k" = usage_usec ] && now=$v && break; done < /sys/fs/cgroup/cpu.stat     [ -n "$now" ] || continue     used[n]=$now; n=$((n + 1))     if [ $((n * 5)) -gt "$idle" ] && [ $((now - used[n - 1 - idle / 5])) -lt $((idle * 10000)) ]; then  # under 1%       echo idle >> "$note"; programs; kill -TERM $list; sleep 2; kill -KILL $list; used=() n=0     fi   done } watch > /dev/null 2>&1 < /dev/null & watcher=$! exec 3>&2 2> /dev/null  # bash's own "Terminated" lines bash -c "$3" 2>&3 3>&-; code=$? kill $watcher [ -s "$note" ] || exit $code read -r why < "$note"; rm -f "$note" if [ "$why" = idle ]; then   echo; echo "[harness] Stopped a program that had gone idle: for $idle s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again." else   echo; echo "[harness] Stopped at the time limit of $limit s." fi exit 124  hmig 90 60 cd /tmp/run || exit 1; ps -eo pid,args | grep "[e]ntry.js" E=$(find out -name entry.js | head -1) for p in $(pgrep -x node); do tr '\0' ' ' </proc/$p/cmdline | grep -q "/tmp/run/s.sock" && kill -KILL $p; done; sleep 1 echo "after SIGKILL:"; ls -l s.sock PASSWORD=x node $E --config /tmp/run/c.yaml --user-data-dir /tmp/run/d --socket /tmp/run/s.sock,0770,,daemon >log 2>&1 & P=$! sleep 6; cd /tmp/run; echo "after restart:"; ls -l s.sock; cat log; kill -TERM $P; sleep 2; echo "after SIGTERM:"; ls s.sock node $(find out -name entry.js | head -1) --config /tmp/run/c.yaml --help | grep -A1 -e --socket
   1257 /bin/bash -c cd /tmp/run || exit 1; ps -eo pid,args | grep "[e]ntry.js" E=$(find out -name entry.js | head -1) for p in $(pgrep -x node); do tr '\0' ' ' </proc/$p/cmdline | grep -q "/tmp/run/s.sock" && kill -KILL $p; done; sleep 1 echo "after SIGKILL:"; ls -l s.sock PASSWORD=x node $E --config /tmp/run/c.yaml --user-data-dir /tmp/run/d --socket /tmp/run/s.sock,0770,,daemon >log 2>&1 & P=$! sleep 6; cd /tmp/run; echo "after restart:"; ls -l s.sock; cat log; kill -TERM $P; sleep 2; echo "after SIGTERM:"; ls s.sock node $(find out -name entry.js | head -1) --config /tmp/run/c.yaml --help | grep -A1 -e --socket
after SIGKILL:
srwxrwx--- 1 root daemon 0 Dec 23 06:05 s.sock
after restart:
srwxrwx--- 1 root daemon 0 Dec 23 07:40 s.sock
[2026-12-23T07:40:20.887Z] info  code-server 4.0.2 development
[2026-12-23T07:40:20.897Z] info  Using user-data-dir /tmp/run/d
[2026-12-23T07:40:21.055Z] info  Using config file /tmp/run/c.yaml
[2026-12-23T07:40:21.055Z] info  HTTP server listening on /tmp/run/s.sock
[2026-12-23T07:40:21.055Z] info    - Authentication is enabled
[2026-12-23T07:40:21.055Z] info      - Using password from $PASSWORD
[2026-12-23T07:40:21.055Z] info    - Not serving HTTPS
after SIGTERM:
/bin/ls: cannot access 's.sock': No such file or directory
      --socket               Path to a socket (bind-addr will be ignored). Permissions can be appended as `path,mode,user,group`.
                             For example: '/var/run/code-server.sock,0770,,www-data'.
      --socket-mode          Octal file mode of the socket. For example: '0770'.
      --socket-user          Name or id of the user that should own the socket.
      --socket-group         Name or id of the group that should own the socket.
   -v --version              Display version information.

~~~

**Result 26**

~~~
exit code 0, 37.9s
src/node/cli.ts:0
src/node/app.ts:0
      1       [2026-12-23T07:41:01.363Z] warn  pluginapi failed to load plugin: Error: Cannot find module '/tmp/base/test/unit/node/test-plugin' from 'src/node/plugin.ts'
      1 FAIL test/unit/node/plugin.test.ts (20.555 s)
      1 FAIL test/unit/node/routes/vscode.test.ts (20.127 s)
      1 Tests:       10 failed, 10 total

~~~

**Result 27**

~~~
exit code 0, 0.7s
 D .dockerignore
 M CHANGELOG.md
 M src/node/app.ts
 M src/node/cli.ts
 M test/unit/node/app.test.ts
 M test/unit/node/cli.test.ts
diff --git a/CHANGELOG.md b/CHANGELOG.md
index 9c4d25b7..2337bbd8 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -28,6 +28,12 @@ VS Code v0.00.0

 - Add here

+### Added
+
+- Added `--socket-mode`, `--socket-user`, and `--socket-group` to set the
+  permissions of the socket created by `--socket`. They can also be given
+  together with the path: `--socket path,mode,user,group`.
+
 ## [4.0.2](https://github.com/coder/code-server/releases/tag/v4.0.2) - 2022-01-27

 VS Code v1.63.0
diff --git a/src/node/app.ts b/src/node/app.ts
index 13871355..0116daff 100644
--- a/src/node/app.ts
+++ b/src/node/app.ts
@@ -1,9 +1,11 @@
 import { logger } from "@coder/logger"
+import * as cp from "child_process"
 import compression from "compression"
 import express, { Express } from "express"
 import { promises as fs } from "fs"
 import http from "http"
 import * as httpolyglot from "httpolyglot"
+import { promisify } from "util"
 import { Disposable } from "../common/emitter"
 import * as util from "../common/util"
 import { DefaultedArgs } from "./cli"
@@ -11,7 +13,8 @@ import { disposer } from "./http"
 import { isNodeJSErrnoException } from "./util"
 import { handleUpgrade } from "./wsRouter"

-type ListenOptions = Pick<DefaultedArgs, "socket" | "port" | "host">
+type SocketPermissions = Pick<DefaultedArgs, "socket-mode" | "socket-user" | "socket-group">
+type ListenOptions = Pick<DefaultedArgs, "socket" | "port" | "host"> & SocketPermissions

 export interface App extends Disposable {
   /** Handles regular HTTP requests. */
@@ -22,8 +25,30 @@ export interface App extends Disposable {
   server: http.Server
 }

-const listen = (server: http.Server, { host, port, socket }: ListenOptions) => {
-  return new Promise<void>(async (resolve, reject) => {
+/**
+ * Apply the requested owner and mode to a socket.  Anything that was not
+ * requested is left as is.
+ */
+const setSocketPermissions = async (
+  socket: string,
+  { "socket-mode": mode, "socket-user": user, "socket-group": group }: SocketPermissions,
+): Promise<void> => {
+  if (user || group) {
+    // Node can only change ownership by numeric id so use chown, which also
+    // resolves names.
+    const owner = `${user || ""}${group ? `:${group}` : ""}`
+    await promisify(cp.execFile)("chown", ["--", owner, socket])
+  }
+  // This comes last so the new mode never applies to the previous owner.
+  if (mode) {
+    await fs.chmod(socket, mode)
+  }
+}
+
+const listen = async (server: http.Server, options: ListenOptions): Promise<void> => {
+  const { host, port, socket } = options
+
+  await new Promise<void>(async (resolve, reject) => {
     server.on("error", reject)

     const onListen = () => {
@@ -47,6 +72,17 @@ const listen = (server: http.Server, { host, port, socket }: ListenOptions) => {
       server.listen(port, host.replace(/^\[|\]$/g, ""), onListen)
     }
   })
+
+  if (socket) {
+    try {
+      await setSocketPermissions(socket, options)
+    } catch (error) {
+      // Do not keep serving on a socket with the wrong permissions.  Closing
+      // also removes the socket.
+      server.close()
+      throw error
+    }
+  }
 }

 /**
diff --git a/src/node/cli.ts b/src/node/cli.ts
index 9928db1c..add85907 100644
--- a/src/node/cli.ts
+++ b/src/node/cli.ts
@@ -56,6 +56,9 @@ export interface UserProvidedArgs {
   open?: boolean
   "bind-addr"?: string
   socket?: string
+  "socket-mode"?: string
+  "socket-user"?: string
+  "socket-group"?: string
   version?: boolean
   "proxy-domain"?: string[]
   "reuse-window"?: boolean
@@ -174,7 +177,16 @@ const options: Options<Required<UserProvidedArgs>> = {
   host: { type: "string", description: "" },
   port: { type: "number", description: "" },

-  socket: { type: "string", path: true, description: "Path to a socket (bind-addr will be ignored)." },
+  socket: {
+    type: "string",
+    path: true,
+    description:
+      "Path to a socket (bind-addr will be ignored). Permissions can be appended as `path,mode,user,group`.\n" +
+      "For example: '/var/run/code-server.sock,0770,,www-data'.",
+  },
+  "socket-mode": { type: "string", description: "Octal file mode of the socket. For example: '0770'." },
+  "socket-user": { type: "string", description: "Name or id of the user that should own the socket." },
+  "socket-group": { type: "string", description: "Name or id of the group that should own the socket." },
   version: { type: "boolean", short: "v", description: "Display version information." },
   _: { type: "string[]" },

@@ -275,6 +287,29 @@ export function splitOnFirstEquals(str: string): string[] {
   return split
 }

+/**
+ * Split `path[,mode[,user[,group]]]` into the individual socket arguments.
+ * Fields that are empty or missing are omitted.
+ *
+ * Commas are valid in paths so they only separate permissions when what follows
+ * is numeric (the mode) or empty (to skip the mode).
+ */
+function splitSocket(value: string): Pick<UserProvidedArgs, "socket-mode" | "socket-user" | "socket-group"> & {
+  socket: string
+} {
+  const match = value.match(/^(.+?),(?=.)(\d*)(?:,([^,/]*))?(?:,([^,/]*))?$/)
+  if (!match) {
+    return { socket: value }
+  }
+  const [, socket, mode, user, group] = match
+  return {
+    socket,
+    ...(mode && { "socket-mode": mode }),
+    ...(user && { "socket-user": user }),
+    ...(group && { "socket-group": group }),
+  }
+}
+
 /**
  * Parse arguments into UserProvidedArgs.  This should not go beyond checking
  * that arguments are valid types and have values when required.
@@ -360,6 +395,12 @@ export const parse = (
         continue
       }

+      if (key === "socket") {
+        const { socket, ...permissions } = splitSocket(value)
+        value = socket
+        Object.assign(args, permissions)
+      }
+
       if (option.path) {
         value = path.resolve(value)
       }
@@ -403,6 +444,10 @@ export const parse = (
     args._.push(arg)
   }

+  if (args["socket-mode"] && !/^[0-7]{3,4}$/.test(args["socket-mode"])) {
+    throw error("--socket-mode must be an octal file mode (for example 0770)")
+  }
+
   // If a cert was provided a key must also be provided.
   if (args.cert && args.cert.value && !args["cert-key"]) {
     throw new Error("--cert-key is missing")

~~~

#### 28. bash

~~~
rm -rf /tmp/run /tmp/base; pgrep -ax node; ls /tmp | head
~~~

**Result 28**

~~~
exit code 0, 1.5s
code-server
core-js-banners
hmig.idx
jest_0
root
v8-compile-cache-0
vscode-ipc
vscode-ripgrep-cache-1.12.1
yarn--1757708796739-0.3157482201764681
yarn--1757708796740-0.5313318533760814

~~~

**Assistant**

~~~
You can now set the socket's mode, user and group, using either the syntax from the issue or separate flags. The new tests pass, and it worked when I ran code-server for real.

**Setting permissions**
- `--socket /var/run/code-server.sock,0770,user,group` works as written in the issue, and any field can be left empty, e.g. `…,0770,,group`.
- `--socket-mode`, `--socket-user` and `--socket-group` do the same thing separately. They also work as config file keys, like every other flag.
- User and group can be names or numeric ids. Names are resolved by the system's `chown` command.
- Existing paths that contain commas, such as `/tmp/a,b.sock`, still work.
- An invalid mode such as `0999` gives a clear error. If the permissions can't be applied, code-server refuses to start and removes the socket.

**Leftover sockets**
- This needed no source change: the current code already removes the socket on shutdown and clears a stale one on start.
- I confirmed it by stopping code-server normally, and by force-killing and restarting it. I also added a test for removal on shutdown.

**Tests**
- Type-check, lint and formatting are clean for the changed source.
- In the full unit run, 216 tests passed and 11 failed. The same 11 fail without my change:
  - **`plugin.test.ts` and `vscode.test.ts` (10 failures):** every test in both files fails on the original code too. The plugin log shows the test plugin can't be loaded.
  - **`app.test.ts` (1 failure):** a test expects port 2 to be refused, but the container runs as root, which is allowed to use it.

Changing the socket's user normally requires running as root. A regular user can only set the group to one they belong to, which covers sharing a group with the web server.

The changes are in `src/node/cli.ts` and `src/node/app.ts`, plus a changelog entry.
~~~

Session completed.
