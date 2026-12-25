# microsoft__vscode-168752

Local evaluation result: resolved.

Submitted patch SHA-256: `449d2886afbb832035e1705cc9e256df30346ca4ec6cc44986e0f9d6470e1857`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; grep -rln "computeLinks\|linkComputer\|LinkComputer" src extensions --include=*.ts | grep -v node_modules; cat src/vs/editor/common/modes/linkComputer.ts; cat src/vs/editor/test/common/modes/linkComputer.test.ts; grep -n '"test\|"compile\|"mocha' package.json; ls out | head; ls scripts test/unit
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -8 -- src/vs/editor/common/modes/linkComputer.ts src/vs/editor/test/common/modes/linkComputer.test.ts; grep -rn "http[^ ]*,http\|csv" src --include=*.ts -il | head -20; grep -rn "https\?:" src/vs/workbench/contrib/terminal/browser/links/*.ts | head
~~~

**Result 1**

~~~
exit code 0, 8.2s
f63eaa61fb7 remove font-face from shadow dom css (#168682)
d1f42f4857c remove unused exports/dropdown (#168681)
a9e4a0f0edc Pick up latest markdown-it katex (#168673)
src/vs/editor/browser/services/editorWorkerService.ts
src/vs/editor/common/services/editorSimpleWorker.ts
src/vs/editor/common/languages/linkComputer.ts
src/vs/editor/contrib/links/browser/links.ts
src/vs/editor/test/common/modes/linkComputer.test.ts
src/vs/workbench/api/common/extHostFileSystem.ts
src/vs/workbench/api/test/browser/extHostDocumentData.test.perf-data.ts
src/vs/workbench/contrib/output/browser/outputLinkProvider.ts
src/vs/workbench/contrib/output/common/outputLinkComputer.ts
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts
src/vs/workbench/contrib/terminal/browser/links/terminalUriLinkDetector.ts
src/vs/workbench/contrib/terminal/test/browser/links/terminalUriLinkDetector.test.ts
/usr/bin/cat: src/vs/editor/common/modes/linkComputer.ts: No such file or directory
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
import * as assert from 'assert';
import { ILink } from 'vs/editor/common/languages';
import { ILinkComputerTarget, computeLinks } from 'vs/editor/common/languages/linkComputer';

class SimpleLinkComputerTarget implements ILinkComputerTarget {

	constructor(private _lines: string[]) {
		// Intentional Empty
	}

	public getLineCount(): number {
		return this._lines.length;
	}

	public getLineContent(lineNumber: number): string {
		return this._lines[lineNumber - 1];
	}
}

function myComputeLinks(lines: string[]): ILink[] {
	const target = new SimpleLinkComputerTarget(lines);
	return computeLinks(target);
}

function assertLink(text: string, extractedLink: string): void {
	let startColumn = 0,
		endColumn = 0,
		chr: string,
		i = 0;

	for (i = 0; i < extractedLink.length; i++) {
		chr = extractedLink.charAt(i);
		if (chr !== ' ' && chr !== '\t') {
			startColumn = i + 1;
			break;
		}
	}

	for (i = extractedLink.length - 1; i >= 0; i--) {
		chr = extractedLink.charAt(i);
		if (chr !== ' ' && chr !== '\t') {
			endColumn = i + 2;
			break;
		}
	}

	const r = myComputeLinks([text]);
	assert.deepStrictEqual(r, [{
		range: {
			startLineNumber: 1,
			startColumn: startColumn,
			endLineNumber: 1,
			endColumn: endColumn
		},
		url: extractedLink.substring(startColumn - 1, endColumn - 1)
	}]);
}

suite('Editor Modes - Link Computer', () => {

	test('Null model', () => {
		const r = computeLinks(null);
		assert.deepStrictEqual(r, []);
	});

	test('Parsing', () => {

		assertLink(
			'x = "http://foo.bar";',
			'     http://foo.bar  '
		);

		assertLink(
			'x = (http://foo.bar);',
			'     http://foo.bar  '
		);

		assertLink(
			'x = [http://foo.bar];',
			'     http://foo.bar  '
		);

		assertLink(
			'x = \'http://foo.bar\';',
			'     http://foo.bar  '
		);

		assertLink(
			'x =  http://foo.bar ;',
			'     http://foo.bar  '
		);

		assertLink(
			'x = <http://foo.bar>;',
			'     http://foo.bar  '
		);

		assertLink(
			'x = {http://foo.bar};',
			'     http://foo.bar  '
		);

		assertLink(
			'(see http://foo.bar)',
			'     http://foo.bar  '
		);
		assertLink(
			'[see http://foo.bar]',
			'     http://foo.bar  '
		);
		assertLink(
			'{see http://foo.bar}',
			'     http://foo.bar  '
		);
		assertLink(
			'<see http://foo.bar>',
			'     http://foo.bar  '
		);
		assertLink(
			'<url>http://mylink.com</url>',
			'     http://mylink.com      '
		);
		assertLink(
			'// Click here to learn more. https://go.microsoft.com/fwlink/?LinkID=513275&clcid=0x409',
			'                             https://go.microsoft.com/fwlink/?LinkID=513275&clcid=0x409'
		);
		assertLink(
			'// Click here to learn more. https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx',
			'                             https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx'
		);
		assertLink(
			'// https://github.com/projectkudu/kudu/blob/master/Kudu.Core/Scripts/selectNodeVersion.js',
			'   https://github.com/projectkudu/kudu/blob/master/Kudu.Core/Scripts/selectNodeVersion.js'
		);
		assertLink(
			'<!-- !!! Do not remove !!!   WebContentRef(link:https://go.microsoft.com/fwlink/?LinkId=166007, area:Admin, updated:2015, nextUpdate:2016, tags:SqlServer)   !!! Do not remove !!! -->',
			'                                                https://go.microsoft.com/fwlink/?LinkId=166007                                                                                        '
		);
		assertLink(
			'For instructions, see https://go.microsoft.com/fwlink/?LinkId=166007.</value>',
			'                      https://go.microsoft.com/fwlink/?LinkId=166007         '
		);
		assertLink(
			'For instructions, see https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx.</value>',
			'                      https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx         '
		);
		assertLink(
			'x = "https://en.wikipedia.org/wiki/Zürich";',
			'     https://en.wikipedia.org/wiki/Zürich  '
		);
		assertLink(
			'請參閱 http://go.microsoft.com/fwlink/?LinkId=761051。',
			'    http://go.microsoft.com/fwlink/?LinkId=761051 '
		);
		assertLink(
			'（請參閱 http://go.microsoft.com/fwlink/?LinkId=761051）',
			'     http://go.microsoft.com/fwlink/?LinkId=761051 '
		);

		assertLink(
			'x = "file:///foo.bar";',
			'     file:///foo.bar  '
		);
		assertLink(
			'x = "file://c:/foo.bar";',
			'     file://c:/foo.bar  '
		);

		assertLink(
			'x = "file://shares/foo.bar";',
			'     file://shares/foo.bar  '
		);

		assertLink(
			'x = "file://shäres/foo.bar";',
			'     file://shäres/foo.bar  '
		);
		assertLink(
			'Some text, then http://www.bing.com.',
			'                http://www.bing.com '
		);
		assertLink(
			'let url = `http://***/_api/web/lists/GetByTitle(\'Teambuildingaanvragen\')/items`;',
			'           http://***/_api/web/lists/GetByTitle(\'Teambuildingaanvragen\')/items  '
		);
	});

	test('issue #7855', () => {
		assertLink(
			'7. At this point, ServiceMain has been called.  There is no functionality presently in ServiceMain, but you can consult the [MSDN documentation](https://msdn.microsoft.com/en-us/library/windows/desktop/ms687414(v=vs.85).aspx) to add functionality as desired!',
			'                                                                                                                                                 https://msdn.microsoft.com/en-us/library/windows/desktop/ms687414(v=vs.85).aspx                                  '
		);
	});

	test('issue #62278: "Ctrl + click to follow link" for IPv6 URLs', () => {
		assertLink(
			'let x = "http://[::1]:5000/connect/token"',
			'         http://[::1]:5000/connect/token  '
		);
	});

	test('issue #70254: bold links dont open in markdown file using editor mode with ctrl + click', () => {
		assertLink(
			'2. Navigate to **https://portal.azure.com**',
			'                 https://portal.azure.com  '
		);
	});

	test('issue #86358: URL wrong recognition pattern', () => {
		assertLink(
			'POST|https://portal.azure.com|2019-12-05|',
			'     https://portal.azure.com            '
		);
	});

	test('issue #67022: Space as end of hyperlink isn\'t always good idea', () => {
		assertLink(
			'aa  https://foo.bar/[this is foo site]  aa',
			'    https://foo.bar/[this is foo site]    '
		);
	});

	test('issue #100353: Link detection stops at ＆(double-byte)', () => {
		assertLink(
			'aa  http://tree-mark.chips.jp/レーズン＆ベリーミックス  aa',
			'    http://tree-mark.chips.jp/レーズン＆ベリーミックス    '
		);
	});

	test('issue #121438: Link detection stops at【...】', () => {
		assertLink(
			'aa  https://zh.wikipedia.org/wiki/【我推的孩子】 aa',
			'    https://zh.wikipedia.org/wiki/【我推的孩子】   '
		);
	});

	test('issue #121438: Link detection stops at《...》', () => {
		assertLink(
			'aa  https://zh.wikipedia.org/wiki/《新青年》编辑部旧址 aa',
			'    https://zh.wikipedia.org/wiki/《新青年》编辑部旧址   '
		);
	});

	test('issue #121438: Link detection stops at “...”', () => {
		assertLink(
			'aa  https://zh.wikipedia.org/wiki/“常凯申”误译事件 aa',
			'    https://zh.wikipedia.org/wiki/“常凯申”误译事件   '
		);
	});

	test('issue #150905: Colon after bare hyperlink is treated as its part', () => {
		assertLink(
			'https://site.web/page.html: blah blah blah',
			'https://site.web/page.html                '
		);
	});

	// Removed because of #156875
	// test('issue #151631: Link parsing stoped where comments include a single quote ', () => {
	// 	assertLink(
	// 		`aa https://regexper.com/#%2F''%2F aa`,
	// 		`   https://regexper.com/#%2F''%2F   `,
	// 	);
	// });

	test('issue #156875: Links include quotes ', () => {
		assertLink(
			`"This file has been converted from https://github.com/jeff-hykin/better-c-syntax/blob/master/autogenerated/c.tmLanguage.json",`,
			`                                   https://github.com/jeff-hykin/better-c-syntax/blob/master/autogenerated/c.tmLanguage.json  `,
		);
	});
});
12:    "test": "echo Please run any of the test scripts from the scripts folder.",
13:    "test-browser": "npx playwright install && node test/unit/browser/index.js",
14:    "test-browser-no-install": "node test/unit/browser/index.js",
15:    "test-node": "mocha test/unit/node/index.js --delay --ui=tdd --timeout=5000 --exit",
18:    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
48:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
52:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
53:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
189:    "mocha": "^9.2.2",
190:    "mocha-junit-reporter": "^2.0.0",
191:    "mocha-multi-reporters": "^1.5.1",
/usr/bin/ls: cannot access 'out': No such file or directory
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

**Result 2**

~~~
exit code 0, 2.4s
a81cd28ea89 Prefer that quotes terminate links in ambiguous cases (#164431)
e777525b335 Allow quotes in links if the link didn't begin with quotes (#153857)
0656d21d119 auto-fixed prefer-const violation
206b8f3cd74 Don't allow links to end with `:` (#151122)
973684056e6 Rename `modes` to `languages`
c3b617f9b05 `let` -> `const`
a704a69394a Enforce that source code uses a small subset of Unicode
38a62d50f64 Removes 《, 》, “ and ” as well, as there are urls using these characters.
src/vs/base/common/mime.ts
src/vs/workbench/services/languageDetection/browser/languageDetectionSimpleWorker.ts

~~~

#### 3. bash

~~~
cd /testbed; cat src/vs/editor/common/languages/linkComputer.ts; git show a81cd28ea89 206b8f3cd74 e777525b335 | head -400
~~~

**Result 3**

~~~
exit code 0, 0.5s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { CharCode } from 'vs/base/common/charCode';
import { CharacterClassifier } from 'vs/editor/common/core/characterClassifier';
import { ILink } from 'vs/editor/common/languages';

export interface ILinkComputerTarget {
	getLineCount(): number;
	getLineContent(lineNumber: number): string;
}

export const enum State {
	Invalid = 0,
	Start = 1,
	H = 2,
	HT = 3,
	HTT = 4,
	HTTP = 5,
	F = 6,
	FI = 7,
	FIL = 8,
	BeforeColon = 9,
	AfterColon = 10,
	AlmostThere = 11,
	End = 12,
	Accept = 13,
	LastKnownState = 14 // marker, custom states may follow
}

export type Edge = [State, number, State];

class Uint8Matrix {

	private readonly _data: Uint8Array;
	public readonly rows: number;
	public readonly cols: number;

	constructor(rows: number, cols: number, defaultValue: number) {
		const data = new Uint8Array(rows * cols);
		for (let i = 0, len = rows * cols; i < len; i++) {
			data[i] = defaultValue;
		}

		this._data = data;
		this.rows = rows;
		this.cols = cols;
	}

	public get(row: number, col: number): number {
		return this._data[row * this.cols + col];
	}

	public set(row: number, col: number, value: number): void {
		this._data[row * this.cols + col] = value;
	}
}

export class StateMachine {

	private readonly _states: Uint8Matrix;
	private readonly _maxCharCode: number;

	constructor(edges: Edge[]) {
		let maxCharCode = 0;
		let maxState = State.Invalid;
		for (let i = 0, len = edges.length; i < len; i++) {
			const [from, chCode, to] = edges[i];
			if (chCode > maxCharCode) {
				maxCharCode = chCode;
			}
			if (from > maxState) {
				maxState = from;
			}
			if (to > maxState) {
				maxState = to;
			}
		}

		maxCharCode++;
		maxState++;

		const states = new Uint8Matrix(maxState, maxCharCode, State.Invalid);
		for (let i = 0, len = edges.length; i < len; i++) {
			const [from, chCode, to] = edges[i];
			states.set(from, chCode, to);
		}

		this._states = states;
		this._maxCharCode = maxCharCode;
	}

	public nextState(currentState: State, chCode: number): State {
		if (chCode < 0 || chCode >= this._maxCharCode) {
			return State.Invalid;
		}
		return this._states.get(currentState, chCode);
	}
}

// State machine for http:// or https:// or file://
let _stateMachine: StateMachine | null = null;
function getStateMachine(): StateMachine {
	if (_stateMachine === null) {
		_stateMachine = new StateMachine([
			[State.Start, CharCode.h, State.H],
			[State.Start, CharCode.H, State.H],
			[State.Start, CharCode.f, State.F],
			[State.Start, CharCode.F, State.F],

			[State.H, CharCode.t, State.HT],
			[State.H, CharCode.T, State.HT],

			[State.HT, CharCode.t, State.HTT],
			[State.HT, CharCode.T, State.HTT],

			[State.HTT, CharCode.p, State.HTTP],
			[State.HTT, CharCode.P, State.HTTP],

			[State.HTTP, CharCode.s, State.BeforeColon],
			[State.HTTP, CharCode.S, State.BeforeColon],
			[State.HTTP, CharCode.Colon, State.AfterColon],

			[State.F, CharCode.i, State.FI],
			[State.F, CharCode.I, State.FI],

			[State.FI, CharCode.l, State.FIL],
			[State.FI, CharCode.L, State.FIL],

			[State.FIL, CharCode.e, State.BeforeColon],
			[State.FIL, CharCode.E, State.BeforeColon],

			[State.BeforeColon, CharCode.Colon, State.AfterColon],

			[State.AfterColon, CharCode.Slash, State.AlmostThere],

			[State.AlmostThere, CharCode.Slash, State.End],
		]);
	}
	return _stateMachine;
}


const enum CharacterClass {
	None = 0,
	ForceTermination = 1,
	CannotEndIn = 2
}

let _classifier: CharacterClassifier<CharacterClass> | null = null;
function getClassifier(): CharacterClassifier<CharacterClass> {
	if (_classifier === null) {
		_classifier = new CharacterClassifier<CharacterClass>(CharacterClass.None);

		// allow-any-unicode-next-line
		const FORCE_TERMINATION_CHARACTERS = ' \t<>\'\"、。｡､，．：；‘〈「『〔（［｛｢｣｝］）〕』」〉’｀～…';
		for (let i = 0; i < FORCE_TERMINATION_CHARACTERS.length; i++) {
			_classifier.set(FORCE_TERMINATION_CHARACTERS.charCodeAt(i), CharacterClass.ForceTermination);
		}

		const CANNOT_END_WITH_CHARACTERS = '.,;:';
		for (let i = 0; i < CANNOT_END_WITH_CHARACTERS.length; i++) {
			_classifier.set(CANNOT_END_WITH_CHARACTERS.charCodeAt(i), CharacterClass.CannotEndIn);
		}
	}
	return _classifier;
}

export class LinkComputer {

	private static _createLink(classifier: CharacterClassifier<CharacterClass>, line: string, lineNumber: number, linkBeginIndex: number, linkEndIndex: number): ILink {
		// Do not allow to end link in certain characters...
		let lastIncludedCharIndex = linkEndIndex - 1;
		do {
			const chCode = line.charCodeAt(lastIncludedCharIndex);
			const chClass = classifier.get(chCode);
			if (chClass !== CharacterClass.CannotEndIn) {
				break;
			}
			lastIncludedCharIndex--;
		} while (lastIncludedCharIndex > linkBeginIndex);

		// Handle links enclosed in parens, square brackets and curlys.
		if (linkBeginIndex > 0) {
			const charCodeBeforeLink = line.charCodeAt(linkBeginIndex - 1);
			const lastCharCodeInLink = line.charCodeAt(lastIncludedCharIndex);

			if (
				(charCodeBeforeLink === CharCode.OpenParen && lastCharCodeInLink === CharCode.CloseParen)
				|| (charCodeBeforeLink === CharCode.OpenSquareBracket && lastCharCodeInLink === CharCode.CloseSquareBracket)
				|| (charCodeBeforeLink === CharCode.OpenCurlyBrace && lastCharCodeInLink === CharCode.CloseCurlyBrace)
			) {
				// Do not end in ) if ( is before the link start
				// Do not end in ] if [ is before the link start
				// Do not end in } if { is before the link start
				lastIncludedCharIndex--;
			}
		}

		return {
			range: {
				startLineNumber: lineNumber,
				startColumn: linkBeginIndex + 1,
				endLineNumber: lineNumber,
				endColumn: lastIncludedCharIndex + 2
...[2109 characters omitted]...
ode === CharCode.DoubleQuote || linkBeginChCode === CharCode.BackTick) {
								chClass = CharacterClass.None;
							} else {
								chClass = CharacterClass.ForceTermination;
							}
							break;
						case CharCode.Asterisk:
							// `*` terminates a link if the link began with `*`
							chClass = (linkBeginChCode === CharCode.Asterisk) ? CharacterClass.ForceTermination : CharacterClass.None;
							break;
						case CharCode.Pipe:
							// `|` terminates a link if the link began with `|`
							chClass = (linkBeginChCode === CharCode.Pipe) ? CharacterClass.ForceTermination : CharacterClass.None;
							break;
						case CharCode.Space:
							// ` ` allow space in between [ and ]
							chClass = (inSquareBrackets ? CharacterClass.None : CharacterClass.ForceTermination);
							break;
						default:
							chClass = classifier.get(chCode);
					}

					// Check if character terminates link
					if (chClass === CharacterClass.ForceTermination) {
						result.push(LinkComputer._createLink(classifier, line, i, linkBeginIndex, j));
						resetStateMachine = true;
					}
				} else if (state === State.End) {

					let chClass: CharacterClass;
					if (chCode === CharCode.OpenSquareBracket) {
						// Allow for the authority part to contain ipv6 addresses which contain [ and ]
						hasOpenSquareBracket = true;
						chClass = CharacterClass.None;
					} else {
						chClass = classifier.get(chCode);
					}

					// Check if character terminates link
					if (chClass === CharacterClass.ForceTermination) {
						resetStateMachine = true;
					} else {
						state = State.Accept;
					}
				} else {
					state = stateMachine.nextState(state, chCode);
					if (state === State.Invalid) {
						resetStateMachine = true;
					}
				}

				if (resetStateMachine) {
					state = State.Start;
					hasOpenParens = false;
					hasOpenSquareBracket = false;
					hasOpenCurlyBracket = false;

					// Record where the link started
					linkBeginIndex = j + 1;
					linkBeginChCode = chCode;
				}

				j++;
			}

			if (state === State.Accept) {
				result.push(LinkComputer._createLink(classifier, line, i, linkBeginIndex, len));
			}

		}

		return result;
	}
}

/**
 * Returns an array of all links contains in the provided
 * document. *Note* that this operation is computational
 * expensive and should not run in the UI thread.
 */
export function computeLinks(model: ILinkComputerTarget | null): ILink[] {
	if (!model || typeof model.getLineCount !== 'function' || typeof model.getLineContent !== 'function') {
		// Unknown caller!
		return [];
	}
	return LinkComputer.computeLinks(model);
}
commit a81cd28ea892ce689292c5dc50ccdda5a241da2e
Author: [author removed]
Date:   Mon Oct 24 14:10:19 2022 +0200

    Prefer that quotes terminate links in ambiguous cases (#164431)

    Fixes #156875: Prefer that quotes terminate links in ambiguous cases

diff --git a/src/vs/editor/common/languages/linkComputer.ts b/src/vs/editor/common/languages/linkComputer.ts
index e7111b3ba3d..e18c6ee9d49 100644
--- a/src/vs/editor/common/languages/linkComputer.ts
+++ b/src/vs/editor/common/languages/linkComputer.ts
@@ -258,15 +258,19 @@ export class LinkComputer {
                        case CharCode.CloseCurlyBrace:
                            chClass = (hasOpenCurlyBracket ? CharacterClass.None : CharacterClass.ForceTermination);
                            break;
-						/* The following three rules make it that ' or " or ` are allowed inside links if the link didn't begin with them */
+
+						// The following three rules make it that ' or " or ` are allowed inside links
+						// only if the link is wrapped by some other quote character
                        case CharCode.SingleQuote:
-							chClass = (linkBeginChCode === CharCode.SingleQuote ? CharacterClass.ForceTermination : CharacterClass.None);
-							break;
                        case CharCode.DoubleQuote:
-							chClass = (linkBeginChCode === CharCode.DoubleQuote ? CharacterClass.ForceTermination : CharacterClass.None);
-							break;
                        case CharCode.BackTick:
-							chClass = (linkBeginChCode === CharCode.BackTick ? CharacterClass.ForceTermination : CharacterClass.None);
+							if (linkBeginChCode === chCode) {
+								chClass = CharacterClass.ForceTermination;
+							} else if (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.DoubleQuote || linkBeginChCode === CharCode.BackTick) {
+								chClass = CharacterClass.None;
+							} else {
+								chClass = CharacterClass.ForceTermination;
+							}
                            break;
                        case CharCode.Asterisk:
                            // `*` terminates a link if the link began with `*`
diff --git a/src/vs/editor/test/common/modes/linkComputer.test.ts b/src/vs/editor/test/common/modes/linkComputer.test.ts
index 4774a9ec930..4ddf17ba95a 100644
--- a/src/vs/editor/test/common/modes/linkComputer.test.ts
+++ b/src/vs/editor/test/common/modes/linkComputer.test.ts
@@ -259,10 +259,18 @@ suite('Editor Modes - Link Computer', () => {
        );
    });

-	test('issue #151631: Link parsing stoped where comments include a single quote ', () => {
-		assertLink(
-			`aa https://regexper.com/#%2F''%2F aa`,
-			`   https://regexper.com/#%2F''%2F   `,
+	// Removed because of #156875
+	// test('issue #151631: Link parsing stoped where comments include a single quote ', () => {
+	// 	assertLink(
+	// 		`aa https://regexper.com/#%2F''%2F aa`,
+	// 		`   https://regexper.com/#%2F''%2F   `,
+	// 	);
+	// });
+
+	test('issue #156875: Links include quotes ', () => {
+		assertLink(
+			`"This file has been converted from https://github.com/jeff-hykin/better-c-syntax/blob/master/autogenerated/c.tmLanguage.json",`,
+			`                                   https://github.com/jeff-hykin/better-c-syntax/blob/master/autogenerated/c.tmLanguage.json  `,
        );
    });
 });

commit 206b8f3cd7427a47bdb886f4196d7b78674ffbfa
Author: [author removed]
Date:   Thu Jun 2 17:54:02 2022 +0200

    Don't allow links to end with `:` (#151122)

    Fixes #150905: Don't allow links to end with `:`

diff --git a/src/vs/editor/common/languages/linkComputer.ts b/src/vs/editor/common/languages/linkComputer.ts
index 4ca07fe02cf..0ee39a20229 100644
--- a/src/vs/editor/common/languages/linkComputer.ts
+++ b/src/vs/editor/common/languages/linkComputer.ts
@@ -160,7 +160,7 @@ function getClassifier(): CharacterClassifier<CharacterClass> {
            _classifier.set(FORCE_TERMINATION_CHARACTERS.charCodeAt(i), CharacterClass.ForceTermination);
        }

-		const CANNOT_END_WITH_CHARACTERS = '.,;';
+		const CANNOT_END_WITH_CHARACTERS = '.,;:';
        for (let i = 0; i < CANNOT_END_WITH_CHARACTERS.length; i++) {
            _classifier.set(CANNOT_END_WITH_CHARACTERS.charCodeAt(i), CharacterClass.CannotEndIn);
        }
diff --git a/src/vs/editor/test/common/modes/linkComputer.test.ts b/src/vs/editor/test/common/modes/linkComputer.test.ts
index d6036ab2bab..9bc73c08326 100644
--- a/src/vs/editor/test/common/modes/linkComputer.test.ts
+++ b/src/vs/editor/test/common/modes/linkComputer.test.ts
@@ -251,4 +251,11 @@ suite('Editor Modes - Link Computer', () => {
            '    https://zh.wikipedia.org/wiki/“常凯申”误译事件   '
        );
    });
+
+	test('issue #150905: Colon after bare hyperlink is treated as its part', () => {
+		assertLink(
+			'https://site.web/page.html: blah blah blah',
+			'https://site.web/page.html                '
+		);
+	});
 });

commit e777525b335574013467199121c79d98f012c39c
Author: [author removed]
Date:   Thu Jun 30 22:19:00 2022 +0200

    Allow quotes in links if the link didn't begin with quotes (#153857)

    Fixes #151631: Allow quotes in links if the link didn't begin with quotes

diff --git a/src/vs/editor/common/languages/linkComputer.ts b/src/vs/editor/common/languages/linkComputer.ts
index 0ee39a20229..e7111b3ba3d 100644
--- a/src/vs/editor/common/languages/linkComputer.ts
+++ b/src/vs/editor/common/languages/linkComputer.ts
@@ -258,15 +258,15 @@ export class LinkComputer {
                        case CharCode.CloseCurlyBrace:
                            chClass = (hasOpenCurlyBracket ? CharacterClass.None : CharacterClass.ForceTermination);
                            break;
-						/* The following three rules make it that ' or " or ` are allowed inside links if the link began with a different one */
+						/* The following three rules make it that ' or " or ` are allowed inside links if the link didn't begin with them */
                        case CharCode.SingleQuote:
-							chClass = (linkBeginChCode === CharCode.DoubleQuote || linkBeginChCode === CharCode.BackTick) ? CharacterClass.None : CharacterClass.ForceTermination;
+							chClass = (linkBeginChCode === CharCode.SingleQuote ? CharacterClass.ForceTermination : CharacterClass.None);
                            break;
                        case CharCode.DoubleQuote:
-							chClass = (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.BackTick) ? CharacterClass.None : CharacterClass.ForceTermination;
+							chClass = (linkBeginChCode === CharCode.DoubleQuote ? CharacterClass.ForceTermination : CharacterClass.None);
                            break;
                        case CharCode.BackTick:
-							chClass = (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.DoubleQuote) ? CharacterClass.None : CharacterClass.ForceTermination;
+							chClass = (linkBeginChCode === CharCode.BackTick ? CharacterClass.ForceTermination : CharacterClass.None);
                            break;
                        case CharCode.Asterisk:
                            // `*` terminates a link if the link began with `*`
diff --git a/src/vs/editor/test/common/modes/linkComputer.test.ts b/src/vs/editor/test/common/modes/linkComputer.test.ts
index 8fc6d1e76c0..4774a9ec930 100644
--- a/src/vs/editor/test/common/modes/linkComputer.test.ts
+++ b/src/vs/editor/test/common/modes/linkComputer.test.ts
@@ -258,4 +258,11 @@ suite('Editor Modes - Link Computer', () => {
            'https://site.web/page.html                '
        );
    });
+
+	test('issue #151631: Link parsing stoped where comments include a single quote ', () => {
+		assertLink(
+			`aa https://regexper.com/#%2F''%2F aa`,
+			`   https://regexper.com/#%2F''%2F   `,
+		);
+	});
 });

~~~

#### 4. bash

~~~
cd /testbed; cat src/vs/workbench/contrib/terminal/browser/links/terminalUriLinkDetector.ts src/vs/workbench/contrib/terminal/test/browser/links/terminalUriLinkDetector.test.ts; ls -a | head -60; ls node_modules/.bin | grep -i "esbuild\|swc\|ts-node\|tsc\|mocha"; sed -n 1,140p test/unit/node/index.js; grep -rn "https\?://[^ '\"\`]*,[^ '\"\`]" src --include=*.test.ts | cut -c1-250 | head -20
~~~

**Result 4**

~~~
exit code 0, 0.8s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { Schemas } from 'vs/base/common/network';
import { URI } from 'vs/base/common/uri';
import { ILinkComputerTarget, LinkComputer } from 'vs/editor/common/languages/linkComputer';
import { IUriIdentityService } from 'vs/platform/uriIdentity/common/uriIdentity';
import { IWorkspaceContextService } from 'vs/platform/workspace/common/workspace';
import { ITerminalLinkDetector, ITerminalSimpleLink, ResolvedLink, TerminalBuiltinLinkType } from 'vs/workbench/contrib/terminal/browser/links/links';
import { convertLinkRangeToBuffer, getXtermLineContent } from 'vs/workbench/contrib/terminal/browser/links/terminalLinkHelpers';
import { IBufferLine, Terminal } from 'xterm';

const enum Constants {
	/**
	 * The maximum number of links in a line to resolve against the file system. This limit is put
	 * in place to avoid sending excessive data when remote connections are in place.
	 */
	MaxResolvedLinksInLine = 10
}

export class TerminalUriLinkDetector implements ITerminalLinkDetector {
	static id = 'uri';

	// 2048 is the maximum URL length
	readonly maxLinkLength = 2048;

	constructor(
		readonly xterm: Terminal,
		private readonly _resolvePath: (link: string, uri?: URI) => Promise<ResolvedLink>,
		@IUriIdentityService private readonly _uriIdentityService: IUriIdentityService,
		@IWorkspaceContextService private readonly _workspaceContextService: IWorkspaceContextService
	) {
	}

	async detect(lines: IBufferLine[], startLine: number, endLine: number): Promise<ITerminalSimpleLink[]> {
		const links: ITerminalSimpleLink[] = [];

		const linkComputerTarget = new TerminalLinkAdapter(this.xterm, startLine, endLine);
		const computedLinks = LinkComputer.computeLinks(linkComputerTarget);

		let resolvedLinkCount = 0;
		for (const computedLink of computedLinks) {
			const bufferRange = convertLinkRangeToBuffer(lines, this.xterm.cols, computedLink.range, startLine);

			// Check if the link is within the mouse position
			const uri = computedLink.url
				? (typeof computedLink.url === 'string' ? URI.parse(this._excludeLineAndColSuffix(computedLink.url)) : computedLink.url)
				: undefined;

			if (!uri) {
				continue;
			}

			const text = computedLink.url?.toString() || '';

			// Don't try resolve any links of excessive length
			if (text.length > this.maxLinkLength) {
				continue;
			}

			// Handle non-file scheme links
			if (uri.scheme !== Schemas.file) {
				links.push({
					text,
					uri,
					bufferRange,
					type: TerminalBuiltinLinkType.Url
				});
				continue;
			}

			// Filter out URI with unrecognized authorities
			if (uri.authority.length !== 2 && uri.authority.endsWith(':')) {
				continue;
			}

			const linkStat = await this._resolvePath(text, uri);

			// Create the link if validated
			if (linkStat) {
				let type: TerminalBuiltinLinkType;
				if (linkStat.isDirectory) {
					if (this._isDirectoryInsideWorkspace(linkStat.uri)) {
						type = TerminalBuiltinLinkType.LocalFolderInWorkspace;
					} else {
						type = TerminalBuiltinLinkType.LocalFolderOutsideWorkspace;
					}
				} else {
					type = TerminalBuiltinLinkType.LocalFile;
				}
				links.push({
					// Use computedLink.url if it's a string to retain the line/col suffix
					text: typeof computedLink.url === 'string' ? computedLink.url : linkStat.link,
					uri: linkStat.uri,
					bufferRange,
					type
				});

				// Stop early if too many links exist in the line
				if (++resolvedLinkCount >= Constants.MaxResolvedLinksInLine) {
					break;
				}
			}
		}

		return links;
	}

	private _isDirectoryInsideWorkspace(uri: URI) {
		const folders = this._workspaceContextService.getWorkspace().folders;
		for (let i = 0; i < folders.length; i++) {
			if (this._uriIdentityService.extUri.isEqualOrParent(uri, folders[i].uri)) {
				return true;
			}
		}
		return false;
	}

	private _excludeLineAndColSuffix(path: string): string {
		return path.replace(/:\d+(:\d+)?$/, '');
	}
}

class TerminalLinkAdapter implements ILinkComputerTarget {
	constructor(
		private _xterm: Terminal,
		private _lineStart: number,
		private _lineEnd: number
	) { }

	getLineCount(): number {
		return 1;
	}

	getLineContent(): string {
		return getXtermLineContent(this._xterm.buffer.active, this._lineStart, this._lineEnd, this._xterm.cols);
	}
}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { IConfigurationService } from 'vs/platform/configuration/common/configuration';
import { TestConfigurationService } from 'vs/platform/configuration/test/common/testConfigurationService';
import { TestInstantiationService } from 'vs/platform/instantiation/test/common/instantiationServiceMock';
import { ITerminalSimpleLink, TerminalBuiltinLinkType } from 'vs/workbench/contrib/terminal/browser/links/links';
import { TerminalUriLinkDetector } from 'vs/workbench/contrib/terminal/browser/links/terminalUriLinkDetector';
import { assertLinkHelper, resolveLinkForTest } from 'vs/workbench/contrib/terminal/test/browser/links/linkTestUtils';
import { Terminal } from 'xterm';

suite('Workbench - TerminalUriLinkDetector', () => {
	let configurationService: TestConfigurationService;
	let detector: TerminalUriLinkDetector;
	let xterm: Terminal;

	setup(() => {
		const instantiationService = new TestInstantiationService();
		configurationService = new TestConfigurationService();

		instantiationService.stub(IConfigurationServi
...[2958 characters omitted]...
/fwlink/?LinkId=166007.</value>', [{ range: [[23, 1], [68, 1]], text: 'https://go.microsoft.com/fwlink/?LinkId=166007' }]],
		[TerminalBuiltinLinkType.Url, 'For instructions, see https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx.</value>', [{ range: [[23, 1], [21, 2]], text: 'https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx' }]],
		[TerminalBuiltinLinkType.Url, 'x = "https://en.wikipedia.org/wiki/Zürich";', [{ range: [[6, 1], [41, 1]], text: 'https://en.wikipedia.org/wiki/Zürich' }]],
		[TerminalBuiltinLinkType.Url, '請參閱 http://go.microsoft.com/fwlink/?LinkId=761051。', [{ range: [[8, 1], [53, 1]], text: 'http://go.microsoft.com/fwlink/?LinkId=761051' }]],
		[TerminalBuiltinLinkType.Url, '（請參閱 http://go.microsoft.com/fwlink/?LinkId=761051）', [{ range: [[10, 1], [55, 1]], text: 'http://go.microsoft.com/fwlink/?LinkId=761051' }]],
		[TerminalBuiltinLinkType.LocalFile, 'x = "file:///foo.bar";', [{ range: [[6, 1], [20, 1]], text: 'file:///foo.bar' }]],
		[TerminalBuiltinLinkType.LocalFile, 'x = "file://c:/foo.bar";', [{ range: [[6, 1], [22, 1]], text: 'file://c:/foo.bar' }]],
		[TerminalBuiltinLinkType.LocalFile, 'x = "file://shares/foo.bar";', [{ range: [[6, 1], [26, 1]], text: 'file://shares/foo.bar' }]],
		[TerminalBuiltinLinkType.LocalFile, 'x = "file://shäres/foo.bar";', [{ range: [[6, 1], [26, 1]], text: 'file://shäres/foo.bar' }]],
		[TerminalBuiltinLinkType.Url, 'Some text, then http://www.bing.com.', [{ range: [[17, 1], [35, 1]], text: 'http://www.bing.com' }]],
		[TerminalBuiltinLinkType.Url, 'let url = `http://***/_api/web/lists/GetByTitle(\'Teambuildingaanvragen\')/items`;', [{ range: [[12, 1], [78, 1]], text: 'http://***/_api/web/lists/GetByTitle(\'Teambuildingaanvragen\')/items' }]],
		[TerminalBuiltinLinkType.Url, '7. At this point, ServiceMain has been called.  There is no functionality presently in ServiceMain, but you can consult the [MSDN documentation](https://msdn.microsoft.com/en-us/library/windows/desktop/ms687414(v=vs.85).aspx) to add functionality as desired!', [{ range: [[66, 2], [64, 3]], text: 'https://msdn.microsoft.com/en-us/library/windows/desktop/ms687414(v=vs.85).aspx' }]],
		[TerminalBuiltinLinkType.Url, 'let x = "http://[::1]:5000/connect/token"', [{ range: [[10, 1], [40, 1]], text: 'http://[::1]:5000/connect/token' }]],
		[TerminalBuiltinLinkType.Url, '2. Navigate to **https://portal.azure.com**', [{ range: [[18, 1], [41, 1]], text: 'https://portal.azure.com' }]],
		[TerminalBuiltinLinkType.Url, 'POST|https://portal.azure.com|2019-12-05|', [{ range: [[6, 1], [29, 1]], text: 'https://portal.azure.com' }]],
		[TerminalBuiltinLinkType.Url, 'aa  https://foo.bar/[this is foo site]  aa', [{ range: [[5, 1], [38, 1]], text: 'https://foo.bar/[this is foo site]' }]]
	];
	for (const c of linkComputerCases) {
		test('link computer case: `' + c[1] + '`', async () => {
			await assertLink(c[0], c[1], c[2]);
		});
	}

	test('should support multiple link results', async () => {
		await assertLink(TerminalBuiltinLinkType.Url, 'http://foo.bar http://bar.foo', [
			{ range: [[1, 1], [14, 1]], text: 'http://foo.bar' },
			{ range: [[16, 1], [29, 1]], text: 'http://bar.foo' }
		]);
	});
	test('should detect file:// links with :line suffix', async () => {
		await assertLink(TerminalBuiltinLinkType.LocalFile, 'file:///c:/folder/file:23', [
			{ range: [[1, 1], [25, 1]], text: 'file:///c:/folder/file:23' }
		]);
	});
	test('should detect file:// links with :line:col suffix', async () => {
		await assertLink(TerminalBuiltinLinkType.LocalFile, 'file:///c:/folder/file:23:10', [
			{ range: [[1, 1], [28, 1]], text: 'file:///c:/folder/file:23:10' }
		]);
	});
	test('should filter out https:// link that exceed 4096 characters', async () => {
		// 8 + 200 * 10 = 2008 characters
		await assertLink(TerminalBuiltinLinkType.Url, `https://${'foobarbaz/'.repeat(200)}`, [{
			range: [[1, 1], [8, 26]],
			text: `https://${'foobarbaz/'.repeat(200)}`
		}]);
		// 8 + 450 * 10 = 4508 characters
		await assertLink(TerminalBuiltinLinkType.Url, `https://${'foobarbaz/'.repeat(450)}`, []);
	});
	test('should filter out file:// links that exceed 4096 characters', async () => {
		// 8 + 200 * 10 = 2008 characters
		await assertLink(TerminalBuiltinLinkType.LocalFile, `file:///${'foobarbaz/'.repeat(200)}`, [{
			text: `file:///${'foobarbaz/'.repeat(200)}`,
			range: [[1, 1], [8, 26]]
		}]);
		// 8 + 450 * 10 = 4508 characters
		await assertLink(TerminalBuiltinLinkType.LocalFile, `file:///${'foobarbaz/'.repeat(450)}`, []);
	});
});
.
..
.devcontainer
.editorconfig
.eslintignore
.eslintplugin
.eslintrc.json
.git
.git-blame-ignore
.gitattributes
.github
.gitignore
.lsifrc.json
.mailmap
.mention-bot
.nvmrc
.vscode
.yarnrc
CONTRIBUTING.md
LICENSE.txt
README.md
SECURITY.md
ThirdPartyNotices.txt
build
cglicenses.json
cgmanifest.json
cli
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
_mocha
mocha
swc
swcx
ts-node
ts-node-cwd
ts-node-esm
ts-node-script
ts-node-transpile-only
tsc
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

	// VSCODE_GLOBALS: node_modules
	globalThis._VSCODE_NODE_MODULES = new Proxy(Object.create(null), { get: (_target, mod) => require(String(mod)) });

	// VSCODE_GLOBALS: package/product.json
	globalThis._VSCODE_PRODUCT_JSON = require(`${REPO_ROOT}/product.json`);
	globalThis._VSCODE_PACKAGE_JSON = require(`${REPO_ROOT}/package.json`);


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

		return uri.replace(/#/g, '%23');
	}

	const loaderConfig = {
		nodeRequire: require,
		baseUrl: fileUriFromPath(src, { isWindows: process.platform === 'win32' }),
		catchError: true
	};

	if (argv.coverage) {
		coverage.initialize(loaderConfig);

		process.on('exit', function (code) {
			if (code !== 0) {
				return;
			}
			coverage.createReport(argv.run || argv.runGlob);
		});
	}

	loader.config(loaderConfig);

	let didErr = false;
	const write = process.stderr.write;
	process.stderr.write = function (...args) {
		didErr = didErr || !!args[0];
		return write.apply(process.stderr, args);
	};

	/** @type { (callback:(err:any)=>void)=>void } */
	let loadFunc = null;

	if (argv.runGlob) {
		loadFunc = (cb) => {
			const doRun = /** @param {string[]} tests */(tests) => {
				const modulesToLoad = tests.map(test => {
					if (path.isAbsolute(test)) {
						test = path.relative(src, path.resolve(test));
					}

src/vs/base/test/browser/markdownRenderer.test.ts:57:			const result: HTMLElement = renderMarkdown({ value: `![image](http://example.com/cat.gif|height=200,width=100 'caption')` }).element;

~~~

**Assistant**

~~~
The rule belongs in the shared `LinkComputer`. I'll look at the truncated middle of it, then write the tests first.
~~~

#### 5. bash

~~~
cd /testbed; sed -n 205,275p src/vs/editor/common/languages/linkComputer.ts; tail -12 src/vs/editor/test/common/modes/linkComputer.test.ts; git status --short; node -v
~~~

#### 6. create

~~~
{
 "path": "/tmp/hook/hook.js",
 "content": "// Resolves 'vs/...' to /testbed/src and transpiles TypeScript on the fly.\nconst Module = require('module');\nconst fs = require('fs');\nconst ts = require('/testbed/node_modules/typescript');\nconst orig = Module._resolveFilename;\nModule._resolveFilename = function (request, ...rest) {\n\tif (request.startsWith('vs/')) {\n\t\trequest = '/testbed/src/' + request;\n\t}\n\treturn orig.call(this, request, ...rest);\n};\nrequire.extensions['.ts'] = (module, filename) => {\n\tconst out = ts.transpileModule(fs.readFileSync(filename, 'utf8'), {\n\t\tfileName: filename,\n\t\tcompilerOptions: { module: ts.ModuleKind.CommonJS, target: ts.ScriptTarget.ES2020, isolatedModules: true, experimentalDecorators: true, useDefineForClassFields: false }\n\t});\n\tmodule._compile(out.outputText, filename);\n};\n"
}
~~~

**Result 5**

~~~
exit code 0, 4.0s
				startColumn: linkBeginIndex + 1,
				endLineNumber: lineNumber,
				endColumn: lastIncludedCharIndex + 2
			},
			url: line.substring(linkBeginIndex, lastIncludedCharIndex + 1)
		};
	}

	public static computeLinks(model: ILinkComputerTarget, stateMachine: StateMachine = getStateMachine()): ILink[] {
		const classifier = getClassifier();

		const result: ILink[] = [];
		for (let i = 1, lineCount = model.getLineCount(); i <= lineCount; i++) {
			const line = model.getLineContent(i);
			const len = line.length;

			let j = 0;
			let linkBeginIndex = 0;
			let linkBeginChCode = 0;
			let state = State.Start;
			let hasOpenParens = false;
			let hasOpenSquareBracket = false;
			let inSquareBrackets = false;
			let hasOpenCurlyBracket = false;

			while (j < len) {

				let resetStateMachine = false;
				const chCode = line.charCodeAt(j);

				if (state === State.Accept) {
					let chClass: CharacterClass;
					switch (chCode) {
						case CharCode.OpenParen:
							hasOpenParens = true;
							chClass = CharacterClass.None;
							break;
						case CharCode.CloseParen:
							chClass = (hasOpenParens ? CharacterClass.None : CharacterClass.ForceTermination);
							break;
						case CharCode.OpenSquareBracket:
							inSquareBrackets = true;
							hasOpenSquareBracket = true;
							chClass = CharacterClass.None;
							break;
						case CharCode.CloseSquareBracket:
							inSquareBrackets = false;
							chClass = (hasOpenSquareBracket ? CharacterClass.None : CharacterClass.ForceTermination);
							break;
						case CharCode.OpenCurlyBrace:
							hasOpenCurlyBracket = true;
							chClass = CharacterClass.None;
							break;
						case CharCode.CloseCurlyBrace:
							chClass = (hasOpenCurlyBracket ? CharacterClass.None : CharacterClass.ForceTermination);
							break;

						// The following three rules make it that ' or " or ` are allowed inside links
						// only if the link is wrapped by some other quote character
						case CharCode.SingleQuote:
						case CharCode.DoubleQuote:
						case CharCode.BackTick:
							if (linkBeginChCode === chCode) {
								chClass = CharacterClass.ForceTermination;
							} else if (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.DoubleQuote || linkBeginChCode === CharCode.BackTick) {
								chClass = CharacterClass.None;
							} else {
								chClass = CharacterClass.ForceTermination;
							}
							break;
						case CharCode.Asterisk:
	// 		`aa https://regexper.com/#%2F''%2F aa`,
	// 		`   https://regexper.com/#%2F''%2F   `,
	// 	);
	// });

	test('issue #156875: Links include quotes ', () => {
		assertLink(
			`"This file has been converted from https://github.com/jeff-hykin/better-c-syntax/blob/master/autogenerated/c.tmLanguage.json",`,
			`                                   https://github.com/jeff-hykin/better-c-syntax/blob/master/autogenerated/c.tmLanguage.json  `,
		);
	});
});
v16.20.2

~~~

**Result 6**

~~~
Created /tmp/hook/hook.js.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/src/vs/editor/test/common/modes/linkComputer.test.ts",
 "old": "\t\t\t`                                   https://github.com/jeff-hykin/better-c-syntax/blob/master/autogenerated/c.tmLanguage.json  `,\n\t\t);\n\t});\n",
 "new": "\t\t\t`                                   https://github.com/jeff-hykin/better-c-syntax/blob/master/autogenerated/c.tmLanguage.json  `,\n\t\t);\n\t});\n\n\tsuite('URLs in CSV document not split by field', () => {\n\n\t\tfunction assertLinks(lines: string[], expected: string[]): void {\n\t\t\tconst links = myComputeLinks(lines);\n\t\t\tassert.deepStrictEqual(links.map(l => l.url), expected);\n\t\t\tfor (const { range, url } of links) {\n\t\t\t\tassert.strictEqual(lines[range.startLineNumber - 1].substring(range.startColumn - 1, range.endColumn - 1), url);\n\t\t\t}\n\t\t}\n\n\t\ttest('issue example', () => {\n\t\t\tassertLinks([\n\t\t\t\t'https://apod.nasa.gov/apod/ap170720.html,IC 1396: Emission Nebula in Cepheus,https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco1024.jpg,https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco.jpg',\n\t\t\t\t'https://apod.nasa.gov/apod/ap180402.html,\"Moons, Rings, Shadows, Clouds: Saturn (Cassini)\",https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg,https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg',\n\t\t\t], [\n\t\t\t\t'https://apod.nasa.gov/apod/ap170720.html',\n\t\t\t\t'https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco1024.jpg',\n\t\t\t\t'https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco.jpg',\n\t\t\t\t'https://apod.nasa.gov/apod/ap180402.html',\n\t\t\t\t'https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg',\n\t\t\t\t'https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg',\n\t\t\t]);\n\t\t});\n\n\t\ttest('all schemes, empty fields and trailing commas', () => {\n\t\t\tassertLinks(['http://a.com,https://b.com,file:///c.txt,d'], ['http://a.com', 'https://b.com', 'file:///c.txt']);\n\t\t\tassertLinks(['http://a.com,,https://b.com,'], ['http://a.com', 'https://b.com']);\n\t\t\tassertLinks(['http://a.com.,b'], ['http://a.com']);\n\t\t\tassertLinks(['http://,https://b.com'], ['https://b.com']);\n\t\t});\n\n\t\ttest('quoted fields', () => {\n\t\t\tassertLinks(['\"http://a.com\",\"https://b.com\",c'], ['http://a.com', 'https://b.com']);\n\t\t\t// a comma inside a quoted field is not a separator\n\t\t\tfor (const quote of ['\"', '\\'', '`']) {\n\t\t\t\tassertLinks([`${quote}https://a.com/@47.3,8.5,15z${quote},https://b.com,c`], ['https://a.com/@47.3,8.5,15z', 'https://b.com']);\n\t\t\t\tassertLinks([`${quote}https://a.com,${quote}`], ['https://a.com']);\n\t\t\t}\n\t\t});\n\n\t\ttest('brackets opened before the comma do not affect the next link', () => {\n\t\t\tassertLinks(['https://a.com/[x,https://b.com c'], ['https://a.com/[x', 'https://b.com']);\n\t\t});\n\t});\n"
}
~~~

#### 8. bash

~~~
cd /testbed; node_modules/.bin/mocha --ui tdd -r /tmp/hook/hook.js src/vs/editor/test/common/modes/linkComputer.test.ts 2>&1 | head -120
~~~

**Result 7**

~~~
Edited /testbed/src/vs/editor/test/common/modes/linkComputer.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
exit code 0, 7.5s


  Editor Modes - Link Computer
    ✔ Null model
    ✔ Parsing
    ✔ issue #7855
    ✔ issue #62278: "Ctrl + click to follow link" for IPv6 URLs
    ✔ issue #70254: bold links dont open in markdown file using editor mode with ctrl + click
    ✔ issue #86358: URL wrong recognition pattern
    ✔ issue #67022: Space as end of hyperlink isn't always good idea
    ✔ issue #100353: Link detection stops at ＆(double-byte)
    ✔ issue #121438: Link detection stops at【...】
    ✔ issue #121438: Link detection stops at《...》
    ✔ issue #121438: Link detection stops at “...”
    ✔ issue #150905: Colon after bare hyperlink is treated as its part
    ✔ issue #156875: Links include quotes
    URLs in CSV document not split by field
      1) issue example
      2) all schemes, empty fields and trailing commas
      3) quoted fields
      4) brackets opened before the comma do not affect the next link


  13 passing (137ms)
  4 failing

  1) Editor Modes - Link Computer
       URLs in CSV document not split by field
         issue example:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
+   'https://apod.nasa.gov/apod/ap170720.html,IC',
+   'https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco1024.jpg,https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco.jpg',
+   'https://apod.nasa.gov/apod/ap180402.html',
+   'https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg,https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg'
-   'https://apod.nasa.gov/apod/ap170720.html',
-   'https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco1024.jpg',
-   'https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco.jpg',
-   'https://apod.nasa.gov/apod/ap180402.html',
-   'https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg',
-   'https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg'
  ]
      + expected - actual

       [
      -  "https://apod.nasa.gov/apod/ap170720.html,IC"
      -  "https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco1024.jpg,https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco.jpg"
      +  "https://apod.nasa.gov/apod/ap170720.html"
      +  "https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco1024.jpg"
      +  "https://apod.nasa.gov/apod/image/1707/MOSAIC_IC1396_HaSHO_blanco.jpg"
         "https://apod.nasa.gov/apod/ap180402.html"
      -  "https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg,https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg"
      +  "https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg"
      +  "https://apod.nasa.gov/apod/image/1804/SaturnRingsMoons_Cassini_967.jpg"
       ]

      at assertLinks (src/vs/editor/test/common/modes/linkComputer.test.ts:129:20)
      at Context.<anonymous> (src/vs/editor/test/common/modes/linkComputer.test.ts:135:13)
      at processImmediate (node:internal/timers:466:21)

  2) Editor Modes - Link Computer
       URLs in CSV document not split by field
         all schemes, empty fields and trailing commas:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
+   'http://a.com,https://b.com,file:///c.txt,d'
-   'http://a.com',
-   'https://b.com',
-   'file:///c.txt'
  ]
      + expected - actual

       [
      -  "http://a.com,https://b.com,file:///c.txt,d"
      +  "http://a.com"
      +  "https://b.com"
      +  "file:///c.txt"
       ]

      at assertLinks (src/vs/editor/test/common/modes/linkComputer.test.ts:129:20)
      at Context.<anonymous> (src/vs/editor/test/common/modes/linkComputer.test.ts:148:13)
      at processImmediate (node:internal/timers:466:21)

  3) Editor Modes - Link Computer
       URLs in CSV document not split by field
         quoted fields:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
    'https://a.com/@47.3,8.5,15z',
+   'https://b.com,c'
-   'https://b.com'
  ]
      + expected - actual

       [
         "https://a.com/@47.3,8.5,15z"
      -  "https://b.com,c"
      +  "https://b.com"
       ]

      at assertLinks (src/vs/editor/test/common/modes/linkComputer.test.ts:129:20)
      at Context.<anonymous> (src/vs/editor/test/common/modes/linkComputer.test.ts:157:17)
      at processImmediate (node:internal/timers:466:21)

  4) Editor Modes - Link Computer
       URLs in CSV document not split by field
         brackets opened before the comma do not affect the next link:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected


~~~

**Assistant**

~~~
The failures are the ones the issue describes. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/languages/linkComputer.ts",
 "old": "\t\t\t\t\t\tcase CharCode.Asterisk:\n\t\t\t\t\t\t\t// `*` terminates",
 "new": "\t\t\t\t\t\tcase CharCode.Comma:\n\t\t\t\t\t\t\t// `,` terminates a link (e.g. fields in a CSV document), unless the link is wrapped in quotes\n\t\t\t\t\t\t\tchClass = (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.DoubleQuote || linkBeginChCode === CharCode.BackTick) ? CharacterClass.None : CharacterClass.ForceTermination;\n\t\t\t\t\t\t\tbreak;\n\t\t\t\t\t\tcase CharCode.Asterisk:\n\t\t\t\t\t\t\t// `*` terminates"
}
~~~

**Result 9**

~~~
Edited /testbed/src/vs/editor/common/languages/linkComputer.ts (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/languages/linkComputer.ts",
 "old": "\t\t\t\t\t\thasOpenSquareBracket = true;\n\t\t\t\t\t\tchClass = CharacterClass.None;\n\t\t\t\t\t} else {",
 "new": "\t\t\t\t\t\thasOpenSquareBracket = true;\n\t\t\t\t\t\tchClass = CharacterClass.None;\n\t\t\t\t\t} else if (chCode === CharCode.Comma) {\n\t\t\t\t\t\t// There is nothing between `://` and `,`, so this is not a link\n\t\t\t\t\t\tchClass = CharacterClass.ForceTermination;\n\t\t\t\t\t} else {"
}
~~~

**Result 10**

~~~
Edited /testbed/src/vs/editor/common/languages/linkComputer.ts (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/languages/linkComputer.ts",
 "old": "\t\t\t\t\thasOpenSquareBracket = false;\n\t\t\t\t\thasOpenCurlyBracket = false;",
 "new": "\t\t\t\t\thasOpenSquareBracket = false;\n\t\t\t\t\tinSquareBrackets = false;\n\t\t\t\t\thasOpenCurlyBracket = false;"
}
~~~

**Result 11**

~~~
Edited /testbed/src/vs/editor/common/languages/linkComputer.ts (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; node_modules/.bin/mocha --ui tdd -r /tmp/hook/hook.js src/vs/editor/test/common/modes/linkComputer.test.ts 2>&1 | tail -40\ngrep -n \"computeLinks\\|uri = URI\\|https\\?://.*,http\" -r src/vs/workbench/api/test/browser/extHostDocumentData.test.perf-data.ts | cut -c1-150 | head\nnode_modules/.bin/tsc --noEmit -p src/tsconfig.json 2>&1 | grep -i \"linkComputer\"; echo tsc done\nnode_modules/.bin/mocha --ui tdd -r /tmp/hook/hook.js src/vs/workbench/contrib/terminal/test/browser/links/terminalUriLinkDetector.test.ts 2>&1 | tail -15; git diff src/vs/editor/common; git status --short",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 414.3s


  Editor Modes - Link Computer
    ✔ Null model
    ✔ Parsing
    ✔ issue #7855
    ✔ issue #62278: "Ctrl + click to follow link" for IPv6 URLs
    ✔ issue #70254: bold links dont open in markdown file using editor mode with ctrl + click
    ✔ issue #86358: URL wrong recognition pattern
    ✔ issue #67022: Space as end of hyperlink isn't always good idea
    ✔ issue #100353: Link detection stops at ＆(double-byte)
    ✔ issue #121438: Link detection stops at【...】
    ✔ issue #121438: Link detection stops at《...》
    ✔ issue #121438: Link detection stops at “...”
    ✔ issue #150905: Colon after bare hyperlink is treated as its part
    ✔ issue #156875: Links include quotes
    URLs in CSV document not split by field
      ✔ issue example
      ✔ all schemes, empty fields and trailing commas
      ✔ quoted fields
      ✔ brackets opened before the comma do not affect the next link


  17 passing (112ms)

6:export const _$_$_expensive = '{"seq":0,"type":"response","command":"completionInfo","request_seq":956,"success":true,"body":{"isGlobalCompletion":t
tsc done
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at Object.<anonymous> (/testbed/src/vs/workbench/contrib/terminal/test/browser/links/terminalUriLinkDetector.test.ts:13:17)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Object.require.extensions..ts (/tmp/hook/hook.js:17:9)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/nodejs/esm-utils.js:60:20)
    at async Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/nodejs/esm-utils.js:103:20)
    at async singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:3)
    at async Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:374:5)
diff --git a/src/vs/editor/common/languages/linkComputer.ts b/src/vs/editor/common/languages/linkComputer.ts
index 52f4eaee2fb..1b97bfcd8c4 100644
--- a/src/vs/editor/common/languages/linkComputer.ts
+++ b/src/vs/editor/common/languages/linkComputer.ts
@@ -272,6 +272,10 @@ export class LinkComputer {
                                chClass = CharacterClass.ForceTermination;
                            }
                            break;
+						case CharCode.Comma:
+							// `,` terminates a link (e.g. fields in a CSV document), unless the link is wrapped in quotes
+							chClass = (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.DoubleQuote || linkBeginChCode === CharCode.BackTick) ? CharacterClass.None : CharacterClass.ForceTermination;
+							break;
                        case CharCode.Asterisk:
                            // `*` terminates a link if the link began with `*`
                            chClass = (linkBeginChCode === CharCode.Asterisk) ? CharacterClass.ForceTermination : CharacterClass.None;
@@ -300,6 +304,9 @@ export class LinkComputer {
                        // Allow for the authority part to contain ipv6 addresses which contain [ and ]
                        hasOpenSquareBracket = true;
                        chClass = CharacterClass.None;
+					} else if (chCode === CharCode.Comma) {
+						// There is nothing between `://` and `,`, so this is not a link
+						chClass = CharacterClass.ForceTermination;
                    } else {
                        chClass = classifier.get(chCode);
                    }
@@ -321,6 +328,7 @@ export class LinkComputer {
                    state = State.Start;
                    hasOpenParens = false;
                    hasOpenSquareBracket = false;
+					inSquareBrackets = false;
                    hasOpenCurlyBracket = false;

                    // Record where the link started
 M src/vs/editor/common/languages/linkComputer.ts
 M src/vs/editor/test/common/modes/linkComputer.test.ts

~~~

**Assistant**

~~~
The full type-check printed only filtered output, so I'm checking the changed files directly to be sure it really ran. I'm also looking at why the terminal test failed to load.
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/hook/tsconfig.json <<'E'\n{\"extends\":\"/testbed/src/tsconfig.json\",\"compilerOptions\":{\"noEmit\":true,\"baseUrl\":\"/testbed/src\",\"typeRoots\":[\"/testbed/node_modules/@types\"],\"types\":[\"mocha\",\"node\"],\"skipLibCheck\":true},\"include\":[],\"files\":[\"/testbed/src/vs/editor/test/common/modes/linkComputer.test.ts\"]}\nE\nnode_modules/.bin/tsc -p /tmp/hook/tsconfig.json > /tmp/hook/o; echo \"tsc exit $?\"; grep -c . /tmp/hook/o; head -5 /tmp/hook/o; grep linkComputer /tmp/hook/o\nnode_modules/.bin/mocha --ui tdd -r /tmp/hook/hook.js src/vs/workbench/contrib/terminal/test/browser/links/terminalUriLinkDetector.test.ts 2>&1 | head -8; git status --short",
 "timeout_s": 600
}
~~~

**Result 13**

~~~
exit code 0, 43.7s
tsc exit 2
9
src/vs/base/common/async.ts(124,50): error TS2304: Cannot find name 'Thenable'.
src/vs/base/common/dataTransfer.ts(18,14): error TS2304: Cannot find name 'Thenable'.
src/vs/base/common/network.ts(200,40): error TS2345: Argument of type 'NodeRequire' is not assignable to parameter of type '{ toUrl(moduleId: string): string; }'.
  Property 'toUrl' is missing in type 'NodeRequire' but required in type '{ toUrl(moduleId: string): string; }'.
src/vs/base/common/network.ts(247,40): error TS2345: Argument of type 'NodeRequire' is not assignable to parameter of type '{ toUrl(moduleId: string): string; }'.

ReferenceError: self is not defined
    at Object.<anonymous> (/testbed/node_modules/xterm/lib/xterm.js:1:224)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Object.Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
 M src/vs/editor/common/languages/linkComputer.ts
 M src/vs/editor/test/common/modes/linkComputer.test.ts

~~~

**Assistant**

~~~
Automatic link detection now closes a URL at a comma, so both CSV rows from the issue give six separate, correct links. The link tests pass, both the existing ones and the new ones.

**The change, in `src/vs/editor/common/languages/linkComputer.ts`:**
- **Commas end links:** an unquoted `,` now ends a link, and a URL in the next field is detected separately.
- **Quoted URLs keep their commas:** if a link starts right after `"`, `'` or `` ` ``, commas inside it stay part of the link. `"https://a.com/@47.3,8.5,15z"` is still one link, which matches how CSV quoting works.
- **Empty URLs are skipped:** `http://,https://b.com` now gives only `https://b.com`.
- **Brackets don't carry over:** an unclosed `[` in one URL no longer lets the next URL on that line include spaces.

**Behaviour to know about:** the detector doesn't know the file's language, so this applies to every file type and to web links in the terminal, not just CSV. An unquoted URL that really contains a comma, such as a pasted map link, is now cut at the first one. That follows the issue's proposal.

**Testing:** I added tests to `linkComputer.test.ts` for the issue's rows, `http`/`https`/`file` links, empty fields, trailing commas, quoted fields and brackets.
- **Type-check:** it reports no errors in the two files I changed. A narrower check of just those files showed errors in other files such as `async.ts` and `network.ts`; the ones I looked at come from my temporary setup lacking VS Code's own type declarations.
- **Not run:** the terminal link tests need a browser environment, so they couldn't load here. The terminal uses the same detector, so run `terminalUriLinkDetector.test.ts` in your CI.
~~~

Session completed.
