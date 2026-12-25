# microsoft__vscode-149380

Local evaluation result: resolved.

Submitted patch SHA-256: `ac1a03aec3010b722555e03ec32c2036cf7f079a8bd806f646b1adee2e02827b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /app; git log --oneline | head -3; git status --short | head; cat src/vs/workbench/contrib/debug/node/terminals.ts; grep -rln "prepareCommand\|node/terminals" src extensions --include=*.ts; cat src/vs/workbench/contrib/debug/test/node/terminals.test.ts; ls
~~~

#### 2. bash

~~~
cd /app; git log --oneline -8 -- src/vs/workbench/contrib/debug/node/terminals.ts src/vs/workbench/contrib/debug/test/node/terminals.test.ts; grep -rn "argsCanBeInterpretedByShell" src extensions --include=*.ts --include=*.json| head -30; ls out 2>/dev/null | head; ls node_modules | wc -l; grep -n '"test\|"compile\|"mocha' package.json; ls scripts test/unit
~~~

**Result 1**

~~~
exit code 0, 5.8s
5b8bd1c45ca Revert endpoint back to vortex (#149278)
abc502af60d Don't escape launch config args that are only '<' and '>'. Fix #148887 (#149279)
53ea2732ad7 Merge pull request #149250 from microsoft/alex/stable-148893
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as cp from 'child_process';
import { getDriveLetter } from 'vs/base/common/extpath';
import * as platform from 'vs/base/common/platform';
// import { IProcessTreeNode } from 'windows-process-tree';

function spawnAsPromised(command: string, args: string[]): Promise<string> {
	return new Promise((resolve, reject) => {
		let stdout = '';
		const child = cp.spawn(command, args);
		if (child.pid) {
			child.stdout.on('data', (data: Buffer) => {
				stdout += data.toString();
			});
		}
		child.on('error', err => {
			reject(err);
		});
		child.on('close', code => {
			resolve(stdout);
		});
	});
}

export async function hasChildProcesses(processId: number | undefined): Promise<boolean> {
	if (processId) {

		// if shell has at least one child process, assume that shell is busy
		if (platform.isWindows) {
			const windowsProcessTree = await import('windows-process-tree');
			return new Promise<boolean>(resolve => {
				windowsProcessTree.getProcessTree(processId, processTree => {
					resolve(!!processTree && processTree.children.length > 0);
				});
			});
		} else {
			return spawnAsPromised('/usr/bin/pgrep', ['-lP', String(processId)]).then(stdout => {
				const r = stdout.trim();
				if (r.length === 0 || r.indexOf(' tmux') >= 0) { // ignore 'tmux'; see #43683
					return false;
				} else {
					return true;
				}
			}, error => {
				return true;
			});
		}
	}
	// fall back to safe side
	return Promise.resolve(true);
}

const enum ShellType { cmd, powershell, bash }


export function prepareCommand(shell: string, args: string[], cwd?: string, env?: { [key: string]: string | null }): string {

	shell = shell.trim().toLowerCase();

	// try to determine the shell type
	let shellType;
	if (shell.indexOf('powershell') >= 0 || shell.indexOf('pwsh') >= 0) {
		shellType = ShellType.powershell;
	} else if (shell.indexOf('cmd.exe') >= 0) {
		shellType = ShellType.cmd;
	} else if (shell.indexOf('bash') >= 0) {
		shellType = ShellType.bash;
	} else if (platform.isWindows) {
		shellType = ShellType.cmd; // pick a good default for Windows
	} else {
		shellType = ShellType.bash;	// pick a good default for anything else
	}

	let quote: (s: string) => string;
	// begin command with a space to avoid polluting shell history
	let command = ' ';

	switch (shellType) {

		case ShellType.powershell:

			quote = (s: string) => {
				s = s.replace(/\'/g, '\'\'');
				if (s.length > 0 && s.charAt(s.length - 1) === '\\') {
					return `'${s}\\'`;
				}
				return `'${s}'`;
			};

			if (cwd) {
				const driveLetter = getDriveLetter(cwd);
				if (driveLetter) {
					command += `${driveLetter}:; `;
				}
				command += `cd ${quote(cwd)}; `;
			}
			if (env) {
				for (const key in env) {
					const value = env[key];
					if (value === null) {
						command += `Remove-Item env:${key}; `;
					} else {
						command += `\${env:${key}}='${value}'; `;
					}
				}
			}
			if (args.length > 0) {
				const cmd = quote(args.shift()!);
				command += (cmd[0] === '\'') ? `& ${cmd} ` : `${cmd} `;
				for (const a of args) {
					command += (a === '<' || a === '>') ? a : quote(a);
					command += ' ';
				}
			}
			break;

		case ShellType.cmd:

			quote = (s: string) => {
				s = s.replace(/\"/g, '""');
				s = s.replace(/([><!^&|])/g, '^$1');
				return (' "'.split('').some(char => s.includes(char)) || s.length === 0) ? `"${s}"` : s;
			};

			if (cwd) {
				const driveLetter = getDriveLetter(cwd);
				if (driveLetter) {
					command += `${driveLetter}: && `;
				}
				command += `cd ${quote(cwd)} && `;
			}
			if (env) {
				command += 'cmd /C "';
				for (const key in env) {
					let value = env[key];
					if (value === null) {
						command += `set "${key}=" && `;
					} else {
						value = value.replace(/[&^|<>]/g, s => `^${s}`);
						command += `set "${key}=${value}" && `;
					}
				}
			}
			for (const a of args) {
				command += (a === '<' || a === '>') ? a : quote(a);
				command += ' ';
			}
			if (env) {
				command += '"';
			}
			break;

		case ShellType.bash: {

			quote = (s: string) => {
				s = s.replace(/(["'\\\$!><#()\[\]*&^|])/g, '\\$1');
				return (' ;'.split('').some(char => s.includes(char)) || s.length === 0) ? `"${s}"` : s;
			};

			const hardQuote = (s: string) => {
				return /[^\w@%\/+=,.:^-]/.test(s) ? `'${s.replace(/'/g, '\'\\\'\'')}'` : s;
			};

			if (cwd) {
				command += `cd ${quote(cwd)} ; `;
			}
			if (env) {
				command += '/usr/bin/env';
				for (const key in env) {
					const value = env[key];
					if (value === null) {
						command += ` -u ${hardQuote(key)}`;
					} else {
						command += ` ${hardQuote(`${key}=${value}`)}`;
					}
				}
				command += ' ';
			}
			for (const a of args) {
				command += (a === '<' || a === '>') ? a : quote(a);
				command += ' ';
			}
			break;
		}
	}

	return command;
}
src/vs/workbench/api/node/extHostDebugService.ts
src/vs/workbench/api/test/browser/extHostDocumentData.test.perf-data.ts
src/vs/workbench/contrib/debug/node/terminals.ts
/usr/bin/cat: src/vs/workbench/contrib/debug/test/node/terminals.test.ts: No such file or directory
CONTRIBUTING.md
LICENSE.txt
README.md
SECURITY.md
ThirdPartyNotices.txt
build
cglicenses.json
cgmanifest.json
extensions
gulpfile.js
node_modules
package.json
product.json
remote
resources
scripts
src
test
tsfmt.json
yarn.lock

~~~

**Result 2**

~~~
exit code 0, 1.4s
abc502af60d Don't escape launch config args that are only '<' and '>'. Fix #148887 (#149279)
1e55117c024 Fix bad regex #145265
d7dbb0b8a20 Also escape pipe character in bash shell. #145265
89d10043719 Fix #145265
fcaeb69ec8e More accurate escaping and quoting for debug commands in terminal. Fix #145265
1755a21efc8 Update windows-process-tree and correct types (#146362)
2a4d3a6ae57 try to get build green
2b27724be08 Override/fix typings in windows-process-tree
1088
12:    "test": "echo Please run any of the test scripts from the scripts folder.",
13:    "test-browser": "npx playwright install && node test/unit/browser/index.js",
14:    "test-browser-no-install": "node test/unit/browser/index.js",
15:    "test-node": "mocha test/unit/node/index.js --delay --ui=tdd --timeout=5000 --exit",
18:    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
48:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
52:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
53:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
183:    "mocha": "^9.2.2",
184:    "mocha-junit-reporter": "^2.0.0",
185:    "mocha-multi-reporters": "^1.5.1",
scripts:
code-cli.bat
code-cli.sh
code-server.bat
code-server.js
code-server.sh
code-web.bat
code-web.js
code-web.sh
code.bat
code.sh
generate-definitelytyped.sh
node-electron.bat
node-electron.sh
npm.bat
npm.sh
test-documentation.bat
test-documentation.sh
test-integration.bat
test-integration.sh
test-remote-integration.bat
test-remote-integration.sh
test-web-integration.bat
test-web-integration.sh
test.bat
test.sh
update-xterm.js
update-xterm.ps1

test/unit:
README.md
assert.js
browser
coverage.js
electron
fullJsonStreamReporter.js
node
reporter.js

~~~

#### 3. bash

~~~
cd /app; for c in abc502af60d 1e55117c024 d7dbb0b8a20 fcaeb69ec8e; do git show $c | head -120; done; ls src/vs/workbench/contrib/debug/test src/vs/workbench/contrib/debug/test/node; grep -n "prepareCommand" -B45 -A25 src/vs/workbench/api/node/extHostDebugService.ts | sed -n 20,200p
~~~

**Result 3**

~~~
exit code 0, 0.8s
commit abc502af60d421df8b987d2291a6bd356785f157
Author: [author removed]
Date:   Wed May 11 11:35:52 2022 -0700

    Don't escape launch config args that are only '<' and '>'. Fix #148887 (#149279)

diff --git a/src/vs/workbench/contrib/debug/node/terminals.ts b/src/vs/workbench/contrib/debug/node/terminals.ts
index 5418d9e8ffc..5390b15a8ec 100644
--- a/src/vs/workbench/contrib/debug/node/terminals.ts
+++ b/src/vs/workbench/contrib/debug/node/terminals.ts
@@ -112,7 +112,8 @@ export function prepareCommand(shell: string, args: string[], cwd?: string, env?
                const cmd = quote(args.shift()!);
                command += (cmd[0] === '\'') ? `& ${cmd} ` : `${cmd} `;
                for (const a of args) {
-					command += `${quote(a)} `;
+					command += (a === '<' || a === '>') ? a : quote(a);
+					command += ' ';
                }
            }
            break;
@@ -145,7 +146,8 @@ export function prepareCommand(shell: string, args: string[], cwd?: string, env?
                }
            }
            for (const a of args) {
-				command += `${quote(a)} `;
+				command += (a === '<' || a === '>') ? a : quote(a);
+				command += ' ';
            }
            if (env) {
                command += '"';
@@ -179,7 +181,8 @@ export function prepareCommand(shell: string, args: string[], cwd?: string, env?
                command += ' ';
            }
            for (const a of args) {
-				command += `${quote(a)} `;
+				command += (a === '<' || a === '>') ? a : quote(a);
+				command += ' ';
            }
            break;
        }
commit 1e55117c0247a11952a2dca4ba10176831b09f1c
Author: [author removed]
Date:   Thu Apr 21 09:56:20 2022 -0700

    Fix bad regex #145265

diff --git a/src/vs/workbench/contrib/debug/node/terminals.ts b/src/vs/workbench/contrib/debug/node/terminals.ts
index d4338a5c04c..5418d9e8ffc 100644
--- a/src/vs/workbench/contrib/debug/node/terminals.ts
+++ b/src/vs/workbench/contrib/debug/node/terminals.ts
@@ -139,7 +139,7 @@ export function prepareCommand(shell: string, args: string[], cwd?: string, env?
                    if (value === null) {
                        command += `set "${key}=" && `;
                    } else {
-						value = value.replace(/[^&|<>]/g, s => `^${s}`);
+						value = value.replace(/[&^|<>]/g, s => `^${s}`);
                        command += `set "${key}=${value}" && `;
                    }
                }
commit d7dbb0b8a2071de5b76ae6e18961bc6ef475aea1
Author: [author removed]
Date:   Wed Apr 20 11:08:51 2022 -0700

    Also escape pipe character in bash shell. #145265

diff --git a/src/vs/workbench/contrib/debug/node/terminals.ts b/src/vs/workbench/contrib/debug/node/terminals.ts
index b6c3ced13c5..d4338a5c04c 100644
--- a/src/vs/workbench/contrib/debug/node/terminals.ts
+++ b/src/vs/workbench/contrib/debug/node/terminals.ts
@@ -121,7 +121,7 @@ export function prepareCommand(shell: string, args: string[], cwd?: string, env?

            quote = (s: string) => {
                s = s.replace(/\"/g, '""');
-				s = s.replace(/([><!^&\|])/g, '^$1');
+				s = s.replace(/([><!^&|])/g, '^$1');
                return (' "'.split('').some(char => s.includes(char)) || s.length === 0) ? `"${s}"` : s;
            };

@@ -139,7 +139,7 @@ export function prepareCommand(shell: string, args: string[], cwd?: string, env?
                    if (value === null) {
                        command += `set "${key}=" && `;
                    } else {
-						value = value.replace(/[\^\&\|\<\>]/g, s => `^${s}`);
+						value = value.replace(/[^&|<>]/g, s => `^${s}`);
                        command += `set "${key}=${value}" && `;
                    }
                }
@@ -155,7 +155,7 @@ export function prepareCommand(shell: string, args: string[], cwd?: string, env?
        case ShellType.bash: {

            quote = (s: string) => {
-				s = s.replace(/(["'\\\$!><#()\[\]*&^])/g, '\\$1');
+				s = s.replace(/(["'\\\$!><#()\[\]*&^|])/g, '\\$1');
                return (' ;'.split('').some(char => s.includes(char)) || s.length === 0) ? `"${s}"` : s;
            };

commit fcaeb69ec8e96057423f7dadd52e116e29b80cae
Author: [author removed]
Date:   Mon Apr 11 20:25:17 2022 -0700

    More accurate escaping and quoting for debug commands in terminal. Fix #145265

diff --git a/src/vs/workbench/contrib/debug/node/terminals.ts b/src/vs/workbench/contrib/debug/node/terminals.ts
index c27c88f27a6..5f89e708bc7 100644
--- a/src/vs/workbench/contrib/debug/node/terminals.ts
+++ b/src/vs/workbench/contrib/debug/node/terminals.ts
@@ -121,7 +121,7 @@ export function prepareCommand(shell: string, args: string[], cwd?: string, env?

            quote = (s: string) => {
                s = s.replace(/\"/g, '""');
-				return (s.indexOf(' ') >= 0 || s.indexOf('"') >= 0 || s.length === 0) ? `"${s}"` : s;
+				return (' "><!^&'.split('').some(char => s.includes(char)) || s.length === 0) ? `"${s}"` : s;
            };

            if (cwd) {
@@ -154,8 +154,8 @@ export function prepareCommand(shell: string, args: string[], cwd?: string, env?
        case ShellType.bash: {

            quote = (s: string) => {
-				s = s.replace(/(["'\\\$])/g, '\\$1');
-				return (s.indexOf(' ') >= 0 || s.indexOf(';') >= 0 || s.length === 0) ? `"${s}"` : s;
+				s = s.replace(/(["'\\\$!><#()\[\]*&^])/g, '\\$1');
+				return (' ;'.split('').some(char => s.includes(char)) || s.length === 0) ? `"${s}"` : s;
            };

            const hardQuote = (s: string) => {
src/vs/workbench/contrib/debug/test:
browser
node

src/vs/workbench/contrib/debug/test/node:
debugger.test.ts
streamDebugAdapter.test.ts
20-import { IExtHostVariableResolverProvider } from 'vs/workbench/api/common/extHostVariableResolverService';
21-import { IExtHostWorkspace } from 'vs/workbench/api/common/extHostWorkspace';
22-import { AbstractDebugAdapter } from 'vs/workbench/contrib/debug/common/abstractDebugAdapter';
23-import { IAdapterDescriptor } from 'vs/workbench/contrib/debug/common/debug';
24-import { ExecutableDebugAdapter, NamedPipeDebugAdapter, SocketDebugAdapter } from 'vs/workbench/contrib/debug/node/debugAdapter';
25:import { hasChildProcesses, prepareCommand } from 'vs/workbench/contrib/debug/node/terminals';
26-import { ExtensionDescriptionRegistry } from 'vs/workbench/services/extensions/common/extensionDescriptionRegistry';
27-import type * as vscode from 'vscode';
28-import { ExtHostConfigProvider, IExtHostConfiguration } from '../common/extHostConfiguration';
29-
30-export class ExtHostDebugService extends ExtHostDebugServiceBase {
31-
32-	override readonly _serviceBrand: undefined;
33-
34-	private _integratedTerminalInstances = new DebugTerminalCollection();
35-	private _terminalDisposedListener: IDisposable | undefined;
36-
37-	constructor(
38-		@IExtHostRpcService extHostRpcService: IExtHostRpcService,
39-		@IExtHostWorkspace workspaceService: IExtHostWorkspace,
40-		@IExtHostExtensionService extensionService: IExtHostExtensionService,
41-		@IExtHostConfiguration configurationService: IExtHostConfiguration,
42-		@IExtHostTerminalService private _terminalService: IExtHostTerminalService,
43-		@IExtHostEditorTabs editorTabs: IExtHostEditorTabs,
44-		@IExtHostVariableResolverProvider variableResolver: IExtHostVariableResolverProvider,
45-	) {
46-		super(extHostRpcService, workspaceService, extensionService, configurationService, editorTabs, variableResolver);
47-	}
48-
49-	protected override createDebugAdapter(adapter: IAdapterDescriptor, session: ExtHostDebugSession): AbstractDebugAdapter | undefined {
50-		switch (adapter.type) {
--
92-
93-			let cwdForPrepareCommand: string | undefined;
94-			let giveShellTimeToInitialize = false;
95-
96-			if (!terminal) {
97-				const options: vscode.TerminalOptions = {
98-					shellPath: shell,
99-					shellArgs: shellArgs,
100-					cwd: args.cwd,
101-					name: terminalName,
102-					iconPath: new ThemeIcon('debug'),
103-				};
104-				giveShellTimeToInitialize = true;
105-				terminal = this._terminalService.createTerminalFromOptions(options, {
106-					isFeatureTerminal: true,
107-					useShellEnvironment: true
108-				});
109-				this._integratedTerminalInstances.insert(terminal, shellConfig);
110-
111-			} else {
112-				cwdForPrepareCommand = args.cwd;
113-			}
114-
115-			terminal.show(true);
116-
117-			const shellProcessId = await terminal.processId;
118-
119-			if (giveShellTimeToInitialize) {
120-				// give a new terminal some time to initialize the shell
121-				await new Promise(resolve => setTimeout(resolve, 1000));
122-			} else {
123-				if (configProvider.getConfiguration('debug.terminal').get<boolean>('clearBeforeReusing')) {
124-					// clear terminal before reusing it
125-					if (shell.indexOf('powershell') >= 0 || shell.indexOf('pwsh') >= 0 || shell.indexOf('cmd.exe') >= 0) {
126-						terminal.sendText('cls');
127-					} else if (shell.indexOf('bash') >= 0) {
128-						terminal.sendText('clear');
129-					} else if (platform.isWindows) {
130-						terminal.sendText('cls');
131-					} else {
132-						terminal.sendText('clear');
133-					}
134-				}
135-			}
136-
137:			const command = prepareCommand(shell, args.args, cwdForPrepareCommand, args.env);
138-			terminal.sendText(command);
139-
140-			// Mark terminal as unused when its session ends, see #112055
141-			const sessionListener = this.onDidTerminateDebugSession(s => {
142-				if (s.id === sessionId) {
143-					this._integratedTerminalInstances.free(terminal!);
144-					sessionListener.dispose();
145-				}
146-			});
147-
148-			return shellProcessId;
149-
150-		} else if (args.kind === 'external') {
151-			return runInExternalTerminal(args, await this._configurationService.getConfigProvider());
152-		}
153-		return super.$runInTerminal(args, sessionId);
154-	}
155-}
156-
157-let externalTerminalService: IExternalTerminalService | undefined = undefined;
158-
159-export function runInExternalTerminal(args: DebugProtocol.RunInTerminalRequestArguments, configProvider: ExtHostConfigProvider): Promise<number | undefined> {
160-	if (!externalTerminalService) {
161-		if (platform.isWindows) {
162-			externalTerminalService = new WindowsExternalTerminalService();

~~~

#### 4. bash

~~~
cd /app; cat test/unit/node/index.js | head -90; cat test/unit/README.md; grep -n "transpile" -r package.json gulpfile.js build/gulpfile.js build/lib/compilation.js | head; ls node_modules/.bin | grep -i "tsc\|mocha\|esbuild\|swc"; which bash zsh dash; grep -rn "runInTerminal" extensions --include=*.ts -l; git log -S"runInTerminal" --oneline -- src/vs/workbench/contrib/debug/test extensions/vscode-api-tests | head; head -20 src/vs/workbench/contrib/debug/test/node/*.test.ts
~~~

**Result 4**

~~~
exit code 0, 10.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

//@ts-check
'use strict';

process.env.MOCHA_COLORS = '1'; // Force colors (note that this must come before any mocha imports)

const assert = require('assert');
const mocha = require('mocha');
const path = require('path');
const fs = require('fs');
const glob = require('glob');
const minimatch = require('minimatch');
const coverage = require('../coverage');
const optimist = require('optimist')
	.usage('Run the Code tests. All mocha options apply.')
	.describe('build', 'Run from out-build').boolean('build')
	.describe('run', 'Run a single file').string('run')
	.describe('coverage', 'Generate a coverage report').boolean('coverage')
	.alias('h', 'help').boolean('h')
	.describe('h', 'Show help');


const TEST_GLOB = '**/test/**/*.test.js';

const excludeGlobs = [
	'**/{browser,electron-sandbox,electron-browser,electron-main}/**/*.test.js',
	'**/vs/platform/environment/test/node/nativeModules.test.js', // native modules are compiled against Electron and this test would fail with node.js
	'**/vs/base/parts/storage/test/node/storage.test.js', // same as above, due to direct dependency to sqlite native module
	'**/vs/workbench/contrib/testing/test/**' // flaky (https://github.com/microsoft/vscode/issues/137853)
];

/**
 * @type {{ build: boolean; run: string; runGlob: string; coverage: boolean; help: boolean; }}
 */
const argv = optimist.argv;

if (argv.help) {
	optimist.showHelp();
	process.exit(1);
}

const REPO_ROOT = path.join(__dirname, '../../../');
const out = argv.build ? 'out-build' : 'out';
const loader = require(`../../../${out}/vs/loader`);
const src = path.join(REPO_ROOT, out);

const majorRequiredNodeVersion = `v${/^target\s+"([^"]+)"$/m.exec(fs.readFileSync(path.join(REPO_ROOT, 'remote', '.yarnrc'), 'utf8'))[1]}`.substring(0, 3);
const currentMajorNodeVersion = process.version.substring(0, 3);
if (majorRequiredNodeVersion !== currentMajorNodeVersion) {
	console.error(`node.js unit tests require a major node.js version of ${majorRequiredNodeVersion} (your version is: ${currentMajorNodeVersion})`);
	process.exit(1);
}

function main() {
	process.on('uncaughtException', function (e) {
		console.error(e.stack || e);
	});

	/**
	 * @param {string} path
	 * @param {{ isWindows?: boolean, scheme?: string, fallbackAuthority?: string }} config
	 * @returns {string}
	 */
	function fileUriFromPath(path, config) {

		// Since we are building a URI, we normalize any backslash
		// to slashes and we ensure that the path begins with a '/'.
		let pathName = path.replace(/\\/g, '/');
		if (pathName.length > 0 && pathName.charAt(0) !== '/') {
			pathName = `/${pathName}`;
		}

		/** @type {string} */
		let uri;

		// Windows: in order to support UNC paths (which start with '//')
		// that have their own authority, we do not use the provided authority
		// but rather preserve it.
		if (config.isWindows && pathName.startsWith('//')) {
			uri = encodeURI(`${config.scheme || 'file'}:${pathName}`);
		}

		// Otherwise we optionally add the provided authority if specified
		else {
			uri = encodeURI(`${config.scheme || 'file'}://${config.fallbackAuthority || ''}${pathName}`);
		}
# Unit Tests

## Run (inside Electron)

    ./scripts/test.[sh|bat]

All unit tests are run inside a electron-browser environment which access to DOM and Nodejs api. This is the closest to the environment in which VS Code itself ships. Notes:

- use the `--debug` to see an electron window with dev tools which allows for debugging
- to run only a subset of tests use the `--run` or `--glob` options
- use `yarn watch` to automatically compile changes

For instance, `./scripts/test.sh --debug --glob **/extHost*.test.js` runs all tests from `extHost`-files and enables you to debug them.

## Run (inside browser)

    yarn test-browser --browser webkit --browser chromium

Unit tests from layers `common` and `browser` are run inside `chromium`, `webkit`, and (soon'ish) `firefox` (using playwright). This complements our electron-based unit test runner and adds more coverage of supported platforms. Notes:

- these tests are part of the continuous build, that means you might have test failures that only happen with webkit on _windows_ or _chromium_ on linux
- you can run these tests locally via yarn `test-browser --browser chromium --browser webkit`
- to debug, open `<vscode>/test/unit/browser/renderer.html` inside a browser and use the `?m=<amd_module>`-query to specify what AMD module to load, e.g `file://[redacted-home]/Code/vscode/test/unit/browser/renderer.html?m=vs/base/test/common/strings.test` runs all tests from `strings.test.ts`
- to run only a subset of tests use the `--run` or `--glob` options

**Note**: you can enable verbose logging of playwright library by setting a `DEBUG` environment variable before running the tests (https://playwright.dev/docs/debug#verbose-api-logs)

## Run (with node)

    yarn run mocha --ui tdd --run src/vs/editor/test/browser/controller/cursor.test.ts

## Coverage

The following command will create a `coverage` folder in the `.build` folder at the root of the workspace:

**OS X and Linux**

    ./scripts/test.sh --coverage

**Windows**

    scripts\test --coverage
_mocha
mocha
tsc
/usr/bin/bash
/usr/bin/dash
extensions/debug-server-ready/src/extension.ts
1c741ecc641 Move web playground code into its own extension (#92672)
5c372215d57 add mock debug to web sample
==> src/vs/workbench/contrib/debug/test/node/debugger.test.ts <==
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import { join, normalize } from 'vs/base/common/path';
import * as platform from 'vs/base/common/platform';
import { IDebugAdapterExecutable, IConfig, IDebugSession, IAdapterManager } from 'vs/workbench/contrib/debug/common/debug';
import { Debugger } from 'vs/workbench/contrib/debug/common/debugger';
import { TestConfigurationService } from 'vs/platform/configuration/test/common/testConfigurationService';
import { URI } from 'vs/base/common/uri';
import { ExecutableDebugAdapter } from 'vs/workbench/contrib/debug/node/debugAdapter';
import { TestTextResourcePropertiesService } from 'vs/editor/test/common/services/testTextResourcePropertiesService';
import { ExtensionIdentifier, IExtensionDescription, TargetPlatform } from 'vs/platform/extensions/common/extensions';


suite('Debug - Debugger', () => {
	let _debugger: Debugger;


==> src/vs/workbench/contrib/debug/test/node/streamDebugAdapter.test.ts <==
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import * as crypto from 'crypto';
import * as net from 'net';
import * as platform from 'vs/base/common/platform';
import { tmpdir } from 'os';
import { join } from 'vs/base/common/path';
import * as ports from 'vs/base/node/ports';
import { SocketDebugAdapter, NamedPipeDebugAdapter, StreamDebugAdapter } from 'vs/workbench/contrib/debug/node/debugAdapter';


function sendInitializeRequest(debugAdapter: StreamDebugAdapter): Promise<DebugProtocol.Response> {
	return new Promise((resolve, reject) => {
		debugAdapter.sendRequest('initialize', { adapterID: 'test' }, (result) => {
			resolve(result);
		});

~~~

**Assistant**

~~~
The bash branch backslash-escapes an arg and then also wraps it in double quotes. That double-escapes it. I'll write the tests first, including a round trip through a real bash.
~~~

#### 5. create

~~~
{
 "path": "/app/src/vs/workbench/contrib/debug/test/node/terminals.test.ts",
 "content": "/*---------------------------------------------------------------------------------------------\n *  Copyright (c) Microsoft Corporation. All rights reserved.\n *  Licensed under the MIT License. See License.txt in the project root for license information.\n *--------------------------------------------------------------------------------------------*/\n\nimport * as assert from 'assert';\nimport * as cp from 'child_process';\nimport * as platform from 'vs/base/common/platform';\nimport { prepareCommand } from 'vs/workbench/contrib/debug/node/terminals';\n\nsuite('Debug - prepareCommand', () => {\n\n\ttest('bash', () => {\n\t\tassert.strictEqual(prepareCommand('bash', ['hello', 'world', '--flag=true']).trim(), 'hello world --flag=true');\n\t\tassert.strictEqual(prepareCommand('bash', ['{$} (']).trim(), '{\\\\$}\\\\ \\\\(');\n\t\tassert.strictEqual(prepareCommand('bash', ['node', 'a;b', 'a b']).trim(), 'node a\\\\;b a\\\\ b');\n\t\tassert.strictEqual(prepareCommand('bash', ['node', '']).trim(), 'node \"\"');\n\t});\n\n\ttest('bash - only a lone > or < is a redirection', () => {\n\t\tassert.strictEqual(prepareCommand('bash', ['node', '>', '> hello.txt']).trim(), 'node > \\\\>\\\\ hello.txt');\n\t\tassert.strictEqual(prepareCommand('bash', ['arg1', '>', '> hello.txt', '<', '<input.in']).trim(), 'arg1 > \\\\>\\\\ hello.txt < \\\\<input.in');\n\t});\n\n\ttest('bash - cwd and env', () => {\n\t\tassert.strictEqual(prepareCommand('bash', ['node', 'a b'], '/x (y)', { A: '> b', B: null }).trim(), `cd /x\\\\ \\\\(y\\\\) ; /usr/bin/env 'A=> b' -u B node a\\\\ b`);\n\t});\n\n\t(platform.isWindows ? test.skip : test)('bash - args arrive unchanged', () => {\n\t\tconst args = [\n\t\t\t'plain', '', ' ', ' space arg ', '> hello.txt', '<input.in', 'a;b', 'a; b', `it's`, `it's \"quoted\" text`,\n\t\t\t'$HOME', '$HOME dir', '`echo x`', '`echo x` y', 'back\\\\slash', 'back \\\\ slash', 'trailing \\\\', '(a) [b] #c & d | e ^ f',\n\t\t\t'# comment', '/* ', '/*', '/bi?', '/bi? x', 'hey!', 'hey! you',\n\t\t\t'{\"a\": 1, \"b\": 2}', '{a,b}', '{a, b}', '{1..3} x', '{a{b,c}} d', '{} x', 'a\\tb', 'line 1\\nline 2', 'line1\\nline2'\n\t\t];\n\t\tconst command = prepareCommand('bash', ['printf', '%s\\\\0', ...args]);\n\t\tconst stdout = cp.execFileSync('/bin/bash', ['-c', command], { encoding: 'utf8' });\n\t\tassert.deepStrictEqual(stdout.split('\\0').slice(0, -1), args);\n\t});\n\n\ttest('cmd', () => {\n\t\tassert.strictEqual(prepareCommand('cmd.exe', ['hello', 'world', '--flag=true', ' space arg ', '']).trim(), 'hello world --flag=true \" space arg \" \"\"');\n\t\tassert.strictEqual(prepareCommand('cmd.exe', ['node', '>', '> hello.txt', '<', '<input.in'], undefined, {}).trim(), 'cmd /C \"node > \"^> hello.txt\" < ^<input.in \"');\n\t});\n\n\ttest('powershell', () => {\n\t\tassert.strictEqual(prepareCommand('powershell', ['hello', 'world', ' space arg ', `it's`, '']).trim(), `& 'hello' 'world' ' space arg ' 'it''s' ''`);\n\t\tassert.strictEqual(prepareCommand('powershell', ['arg1', '>', '> hello.txt', '<', '<input.in']).trim(), `& 'arg1' > '> hello.txt' < '<input.in'`);\n\t});\n});\n"
}
~~~

**Result 5**

~~~
Created /app/src/vs/workbench/contrib/debug/test/node/terminals.test.ts. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
{
 "command": "mkdir -p /tmp/t && cat > /tmp/t/run.sh <<'E'\ncd /app\nrm -rf /tmp/t/out\nnode_modules/.bin/tsc --outDir /tmp/t/out --rootDir src --baseUrl src --module commonjs --target es2020 --experimentalDecorators --strict --skipLibCheck --moduleResolution node --types node,mocha --lib ES2020,DOM src/vs/workbench/contrib/debug/test/node/terminals.test.ts src/typings/*.d.ts | head -20\nNODE_PATH=/tmp/t/out:/app/node_modules node_modules/.bin/mocha --ui tdd /tmp/t/out/vs/workbench/contrib/debug/test/node/terminals.test.js\nE\nbash /tmp/t/run.sh",
 "timeout_s": 300
}
~~~

**Result 6**

~~~
exit code 4, 16.1s
src/vs/base/common/lazy.ts(46,5): error TS2322: Type 'unknown' is not assignable to type 'Error | undefined'.


  Debug - prepareCommand
    1) bash
    2) bash - only a lone > or < is a redirection
    3) bash - cwd and env
/bin/bash: line 3: line2: command not found
    4) bash - args arrive unchanged
    ✔ cmd
    ✔ powershell


  2 passing (462ms)
  4 failing

  1) Debug - prepareCommand
       bash:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
+ actual - expected

+ '"{\\$} \\("'
- '{\\$}\\ \\('
      + expected - actual

      -"{\$} \("
      +{\$}\ \(

      at Context.<anonymous> (/tmp/t/out/vs/workbench/contrib/debug/test/node/terminals.test.js:14:16)
      at processImmediate (node:internal/timers:466:21)

  2) Debug - prepareCommand
       bash - only a lone > or < is a redirection:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
+ actual - expected

+ 'node > "\\> hello.txt"'
- 'node > \\>\\ hello.txt'
          ^
      + expected - actual

      -node > "\> hello.txt"
      +node > \>\ hello.txt

      at Context.<anonymous> (/tmp/t/out/vs/workbench/contrib/debug/test/node/terminals.test.js:19:16)
      at processImmediate (node:internal/timers:466:21)

  3) Debug - prepareCommand
       bash - cwd and env:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
+ actual - expected

+ `cd "/x \\(y\\)" ; /usr/bin/env 'A=> b' -u B node "a b"`
- "cd /x\\ \\(y\\) ; /usr/bin/env 'A=> b' -u B node a\\ b"
      + expected - actual

      -cd "/x \(y\)" ; /usr/bin/env 'A=> b' -u B node "a b"
      +cd /x\ \(y\) ; /usr/bin/env 'A=> b' -u B node a\ b

      at Context.<anonymous> (/tmp/t/out/vs/workbench/contrib/debug/test/node/terminals.test.js:23:16)
      at processImmediate (node:internal/timers:466:21)

  4) Debug - prepareCommand
       bash - args arrive unchanged:
     Error: Command failed: /bin/bash -c  printf %s\\0 plain "" " " " space arg " "\> hello.txt" \<input.in "a;b" "a; b" it\'s "it\'s \"quoted\" text" \$HOME "\$HOME dir" "`echo x`" "`echo x` y" back\\slash "back \\ slash" "trailing \\" "\(a\) \[b\] \#c \& d \| e \^ f" "\# comment" "/\* " /\* /bi? "/bi? x" hey\! "hey\! you" "{\"a\": 1, \"b\": 2}" {a,b} "{a, b}" "{1..3} x" "{a{b,c}} d" "{} x" a	b "line 1
line 2" line1
line2
/bin/bash: line 3: line2: command not found

      at checkExecSyncError (node:child_process:861:11)
      at Object.execFileSync (node:child_process:896:15)
      at Context.<anonymous> (/tmp/t/out/vs/workbench/contrib/debug/test/node/terminals.test.js:33:27)




~~~

#### 7. edit

~~~
{
 "path": "/app/src/vs/workbench/contrib/debug/node/terminals.ts",
 "old": "\t\t\t\ts = s.replace(/([\"'\\\\\\$!><#()\\[\\]*&^|])/g, '\\\\$1');\n\t\t\t\treturn (' ;'.split('').some(char => s.includes(char)) || s.length === 0) ? `\"${s}\"` : s;\n\t\t\t};",
 "new": "\t\t\t\t// Only escape with backslashes and never wrap the result in double quotes:\n\t\t\t\t// inside of double quotes, most backslashes are taken literally.\n\t\t\t\ts = s.replace(/([\"'\\\\\\$!><#()\\[\\]*?&^|;` \\t])/g, '\\\\$1');\n\t\t\t\ts = s.replace(/\\{(?=[^]*(,|\\.\\.))/g, '\\\\{'); // brace expansion: {a,b} or {1..3}\n\t\t\t\ts = s.replace(/[\\r\\n]+/g, `'$&'`); // a backslash would remove the line break\n\t\t\t\treturn s.length === 0 ? `\"\"` : s;\n\t\t\t};"
}
~~~

**Result 7**

~~~
Edited /app/src/vs/workbench/contrib/debug/node/terminals.ts (1 replacement(s)).
~~~

#### 8. bash

~~~
{
 "command": "bash /tmp/t/run.sh; cd /app; node_modules/.bin/eslint src/vs/workbench/contrib/debug/node/terminals.ts src/vs/workbench/contrib/debug/test/node/terminals.test.ts 2>&1 | tail\n# issue example end to end\nnode -e '\nconst {prepareCommand:p}=require(\"module\").createRequire(\"/tmp/t/out/\")(\"/tmp/t/out/vs/workbench/contrib/debug/node/terminals.js\");\nrequire(\"fs\").mkdirSync(\"/tmp/t/w\",{recursive:true});\nrequire(\"child_process\").execFileSync(\"bash\",[\"-c\",p(\"bash\",[\"echo\",\"hi\",\">\",\"> hello.txt\"])],{cwd:\"/tmp/t/w\"})'; NODE_PATH=/tmp/t/out ls /tmp/t/w; git status --short\n(time timeout 280 node --max_old_space_size=6000 node_modules/.bin/tsc -p src/tsconfig.json --noEmit) 2>&1 | tail",
 "timeout_s": 400
}
~~~

**Result 8**

~~~
exit code 0, 294.2s
src/vs/base/common/lazy.ts(46,5): error TS2322: Type 'unknown' is not assignable to type 'Error | undefined'.


  Debug - prepareCommand
    ✔ bash
    ✔ bash - only a lone > or < is a redirection
    ✔ bash - cwd and env
    ✔ bash - args arrive unchanged (46ms)
    ✔ cmd
    ✔ powershell


  6 passing (68ms)

  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns
  1:1  error  Definition for rule 'code-no-test-only' was not found                 code-no-test-only
  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering

✖ 16 problems (16 errors, 0 warnings)

node:internal/modules/cjs/loader:1031
  throw err;
  ^

Error: Cannot find module 'vs/base/common/extpath'
Require stack:
- /tmp/t/out/vs/workbench/contrib/debug/node/terminals.js
- /tmp/t/out/noop.js
    at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1028:15)
    at Function.Module._load (node:internal/modules/cjs/loader:873:27)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at Object.<anonymous> (/tmp/t/out/vs/workbench/contrib/debug/node/terminals.js:9:19)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Object.Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19) {
  code: 'MODULE_NOT_FOUND',
  requireStack: [
    '/tmp/t/out/vs/workbench/contrib/debug/node/terminals.js',
    '/tmp/t/out/noop.js'
  ]
}
/usr/bin/ls: cannot access '/tmp/t/w': No such file or directory
 M src/vs/workbench/contrib/debug/node/terminals.ts
?? src/vs/workbench/contrib/debug/test/node/terminals.test.ts

real	4m40.348s
user	4m20.447s
sys	0m12.480s

~~~

**Assistant**

~~~
The tests pass, but the end-to-end check needs `NODE_PATH` set, and the project type-check hit my timeout. I'll rerun both.
~~~

#### 9. bash

~~~
{
 "command": "cd /app; NODE_PATH=/tmp/t/out node -e '\nconst {prepareCommand:p}=require(\"/tmp/t/out/vs/workbench/contrib/debug/node/terminals.js\");\nrequire(\"fs\").mkdirSync(\"/tmp/t/w\",{recursive:true});\nrequire(\"child_process\").execFileSync(\"bash\",[\"-c\",p(\"bash\",[\"echo\",\"hi\",\">\",\"> hello.txt\"])],{cwd:\"/tmp/t/w\"})'; ls -Q /tmp/t/w\ntime timeout 1100 node --max_old_space_size=6000 node_modules/.bin/tsc -p src/tsconfig.json --noEmit > /tmp/t/tsc.log 2>&1; echo rc=$?; tail -5 /tmp/t/tsc.log; git status --short",
 "timeout_s": 1200
}
~~~

**Result 9**

~~~
exit code 0, 159.3s
"> hello.txt"

real	2m37.001s
user	3m1.148s
sys	0m8.021s
rc=0
 M src/vs/workbench/contrib/debug/node/terminals.ts
?? src/vs/workbench/contrib/debug/test/node/terminals.test.ts

~~~

**Assistant**

~~~
The launch config from the issue now creates `> hello.txt`, with no stray backslash. I confirmed this by running the generated command, with `echo hi` standing in for node, through a real bash. My new tests and the type-check of `src` pass; I didn't run the rest of the test suite.

**Cause:** for bash-type shells, `prepareCommand` in `src/vs/workbench/contrib/debug/node/terminals.ts` escaped special characters with backslashes. If the arg contained a space or `;`, it also wrapped it in double quotes. Inside double quotes bash keeps most of those backslashes, so they ended up in the arg.

**Fix:** bash args are now only backslash-escaped, never also wrapped in quotes. That includes spaces, tabs and `;`. An empty arg is still `""`, and a lone `>` or `<` is still a redirection. The same escaping applies to the `cd` path.

Without the double quotes, a few things needed their own handling:
- **Line breaks** are put in single quotes, so a multi-line arg doesn't run as several commands.
- **Brace patterns** such as `{a,b}`, `{1..3}` or JSON args are escaped so bash doesn't expand them.
- **Backticks and `?`** are now escaped too. Before, a backtick arg was run as a command.

**Behaviour change:** an arg like `~/my dir` now expands to the home folder, as `~/dir` already did. Previously the quotes kept the `~` literal.

**Tests:** I added `src/vs/workbench/contrib/debug/test/node/terminals.test.ts`. It covers the issue's example, bash, cmd and PowerShell output, and a check that about 30 awkward args pass through real bash unchanged.

**Not changed:** I left cmd.exe alone. If a debug adapter sends no `env` at all, `> hello.txt` becomes `"^> hello.txt"`, and cmd would probably keep the `^`. I couldn't check that without Windows, so it's worth a look there.
~~~

Session completed.
