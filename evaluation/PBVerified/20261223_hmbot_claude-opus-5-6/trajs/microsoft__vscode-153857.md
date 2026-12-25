# microsoft__vscode-153857

Local evaluation result: resolved.

Submitted patch SHA-256: `79b8fd4f71e398cd891a6c5d95ab9e2f9e154dc6d4e9c0d0d8db0ae3b1ad2c84`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; cat src/vs/editor/common/languages/linkComputer.ts; grep -rln "linkComputer\|computeLinks" src extensions --include=*.ts
~~~

#### 2. bash

~~~
cd /testbed; cat src/vs/editor/test/common/modes/linkComputer.test.ts; ls; ls out | head; ls scripts test/unit; git log --oneline -- src/vs/editor/common/languages/linkComputer.ts src/vs/editor/common/modes/linkComputer.ts | head -20
~~~

**Result 1**

~~~
exit code 0, 3.3s
88ffbc7a7a8 add `task.showDecorations` setting (#153851)
14a015aef64 Store authentication session ID as machine specific data (#153846)
f24d09f05a9 testing: fix layout issues for long test labels (#153838)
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

export class Uint8Matrix {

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
						/* The following three rules make it that ' or " or ` are allowed inside links if the link began with a different one */
						case CharCode.SingleQuote:
							chClass = (linkBeginChCode === CharCode.DoubleQuote || linkBeginChCode === CharCode.BackTick) ? CharacterClass.None : CharacterClass.ForceTermination;
							break;
						case CharCode.DoubleQuote:
							chClass = (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.BackTick) ? CharacterClass.None : CharacterClass.ForceTermination;
							break;
						case CharCode.BackTick:
							chClass = (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.DoubleQuote) ? CharacterClass.None : CharacterClass.ForceTermination;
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
src/vs/editor/browser/services/editorWorkerService.ts
src/vs/editor/common/services/editorSimpleWorker.ts
src/vs/editor/common/languages/linkComputer.ts
src/vs/editor/contrib/links/browser/links.ts
src/vs/editor/test/common/modes/linkComputer.test.ts
src/vs/workbench/api/common/extHostFileSystem.ts
src/vs/workbench/api/test/browser/extHostDocumentData.test.perf-data.ts
src/vs/workbench/contrib/output/browser/outputLinkProvider.ts
src/vs/workbench/contrib/output/common/outputLinkComputer.ts
src/vs/workbench/contrib/terminal/browser/links/terminalUriLinkDetector.ts
src/vs/workbench/contrib/terminal/test/browser/links/terminalUriLinkDetector.test.ts
extensions/markdown-language-features/src/languageFeatures/documentLinks.ts
extensions/markdown-language-features/src/languageFeatures/references.ts

~~~

**Result 2**

~~~
exit code 0, 3.8s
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
});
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
206b8f3cd74 Don't allow links to end with `:` (#151122)
973684056e6 Rename `modes` to `languages`
c3b617f9b05 `let` -> `const`
a704a69394a Enforce that source code uses a small subset of Unicode
38a62d50f64 Removes 《, 》, “ and ” as well, as there are urls using these characters.
6cde59f25bc Fixes #121438 by removing special case for certain bracket that would terminate detection.
9043c26bcbd Fixes #100353
5bcfb8e8976  Fixes #67022: Do not terminate at space when in square brackets
951202baa7f Fixes #86358
b5652be1d78 Have `*` terminate a link only when the character before the link is also a `*`
3c51e4bce5c Set astrisk as a delimiter for URIs
1f01e888f2f debt - Avoid Number.MIN_VALUE and Number.MAX_VALUE
013501950e7 Auto marking private fields readonly  in vs/editor
2fe87d6b79b More strict null checks (#60565)
4ac76090d48 use state machine for link detection, #62800
61feb91ec79 Do not terminate link if `[` occurs in the authority section of URLs (allow for ipv6 authorities)
bddb39d5d78 Fix #62278: IPv6 links support
17454d4e888 Organize imports
ffbe67fef40 Annotate a few more null assignments
0318e90c937 Add null type annotations for the common `x: T = null` pattern

~~~

#### 3. bash

~~~
cd /testbed; cat src/vs/workbench/contrib/terminal/test/browser/links/terminalUriLinkDetector.test.ts src/vs/workbench/contrib/terminal/browser/links/terminalUriLinkDetector.ts; grep -n "LinkComputer\|computeLinks" -r src/vs/workbench/api/common/extHostFileSystem.ts src/vs/workbench/contrib/output src/vs/editor/common/services/editorSimpleWorker.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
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

		instantiationService.stub(IConfigurationService, configurationService);

		xterm = new Terminal({ cols: 80, rows: 30 });
		detector = instantiationService.createInstance(TerminalUriLinkDetector, xterm, resolveLinkForTest);
	});

	async function assertLink(
		type: TerminalBuiltinLinkType,
		text: string,
		expected: (Pick<ITerminalSimpleLink, 'text'> & { range: [number, number][] })[]
	) {
		await assertLinkHelper(text, expected, detector, type);
	}

	const linkComputerCases: [TerminalBuiltinLinkType, string, (Pick<ITerminalSimpleLink, 'text'> & { range: [number, number][] })[]][] = [
		[TerminalBuiltinLinkType.Url, 'x = "http://foo.bar";', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, 'x = (http://foo.bar);', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, 'x = \'http://foo.bar\';', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, 'x =  http://foo.bar ;', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, 'x = <http://foo.bar>;', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, 'x = {http://foo.bar};', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, '(see http://foo.bar)', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, '[see http://foo.bar]', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, '{see http://foo.bar}', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, '<see http://foo.bar>', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, '<url>http://foo.bar</url>', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]],
		[TerminalBuiltinLinkType.Url, '// Click here to learn more. https://go.microsoft.com/fwlink/?LinkID=513275&clcid=0x409', [{ range: [[30, 1], [7, 2]], text: 'https://go.microsoft.com/fwlink/?LinkID=513275&clcid=0x409' }]],
		[TerminalBuiltinLinkType.Url, '// Click here to learn more. https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx', [{ range: [[30, 1], [28, 2]], text: 'https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx' }]],
		[TerminalBuiltinLinkType.Url, '// https://github.com/projectkudu/kudu/blob/master/Kudu.Core/Scripts/selectNodeVersion.js', [{ range: [[4, 1], [9, 2]], text: 'https://github.com/projectkudu/kudu/blob/master/Kudu.Core/Scripts/selectNodeVersion.js' }]],
		[TerminalBuiltinLinkType.Url, '<!-- !!! Do not remove !!!   WebContentRef(link:https://go.microsoft.com/fwlink/?LinkId=166007, area:Admin, updated:2015, nextUpdate:2016, tags:SqlServer)   !!! Do not remove !!! -->', [{ range: [[49, 1], [14, 2]], text: 'https://go.microsoft.com/fwlink/?LinkId=166007' }]],
		[TerminalBuiltinLinkType.Url, 'For instructions, see https://go.microsoft.com/fwlink/?LinkId=166007.</value>', [{ range: [[23, 1], [68, 1]], text: 'https://go.microsoft.com/fwlink/?LinkId=166007' }]],
		[TerminalBuiltinLinkType.Url, 'For instructions, see https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx.</value>', [{ range: [[23, 1], [21, 2]], text: 'https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx' }]],
		[TerminalBuiltinLinkType.Url, 'x = "https://en.wikipedia.org/wiki/Zürich";', [{ range: [[6, 1], [41, 1]], text: 'https://en.wikipedia.org/wiki/Zürich' }]],
		[TerminalBuiltinLinkType.Url, '請參閱 http://go.microsoft.com/fwlink/?LinkId=761051。', [{ range: [[8, 1], [53, 1]], text: 'http://go.microsoft.com/fwlink/?LinkId=761051' }]],
		[TerminalBuiltinLinkType.Url, '（請參閱 http://go.microsoft.com/fwlink/?LinkId=761051）', [{ range: [[10, 1], [55, 1]], text: 'http://go.microsoft.com/fwlink/?LinkId=761051' }]],
		[TerminalBuiltinLinkType.LocalFile, 'x = "file:///foo.bar";', [{ range: [[6, 1], [20, 1]], text: 'file:///foo.bar' }]],
		[TerminalBuiltinLinkType.LocalFile, 'x = "file://c:/foo.bar";', [{ range: [[6, 1], [22, 1]], text: 'file://c:/foo.bar' }]],
		[TerminalBuiltinLinkType.LocalFile, 'x = "file://shares/foo.bar";', [{ range: [[6, 1], [26, 1]], text: 'file://shares/foo.bar' }]],
		[TerminalBuiltinLinkType.LocalFile, 'x = "file://shäres/foo.bar";', [{ range: [[6, 1], [26, 1]], text: 'file://shäres/foo.bar' }]],
		[TerminalBuiltinLinkType.Url, 'Some text, then http://www.bing.com.', [{ range: [[17, 1], [35, 1]], text: 'http://www.bing.com' }]],
		[TerminalBuiltinLinkType.Url, 'let url = `http://***/_api/web/lists/GetByTitle(\'Teambuildingaanvragen\')/items`;', [{ range:
...[5789 characters omitted]...
ies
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
src/vs/workbench/api/common/extHostFileSystem.ts:14:import { State, StateMachine, LinkComputer, Edge } from 'vs/editor/common/languages/linkComputer';
src/vs/workbench/api/common/extHostFileSystem.ts:93:		const links = LinkComputer.computeLinks({
src/vs/workbench/contrib/output/browser/outputLinkProvider.ts:13:import { ICreateData, OutputLinkComputer } from 'vs/workbench/contrib/output/common/outputLinkComputer';
src/vs/workbench/contrib/output/browser/outputLinkProvider.ts:22:	private worker?: MonacoWebWorker<OutputLinkComputer>;
src/vs/workbench/contrib/output/browser/outputLinkProvider.ts:66:	private getOrCreateWorker(): MonacoWebWorker<OutputLinkComputer> {
src/vs/workbench/contrib/output/browser/outputLinkProvider.ts:74:			this.worker = createWebWorker<OutputLinkComputer>(this.modelService, this.languageConfigurationService, {
src/vs/workbench/contrib/output/browser/outputLinkProvider.ts:75:				moduleId: 'vs/workbench/contrib/output/common/outputLinkComputer',
src/vs/workbench/contrib/output/browser/outputLinkProvider.ts:77:				label: 'outputLinkComputer'
src/vs/workbench/contrib/output/browser/outputLinkProvider.ts:87:		return linkComputer.computeLinks(modelUri.toString());
src/vs/workbench/contrib/output/common/outputLinkComputer.ts:24:export class OutputLinkComputer {
src/vs/workbench/contrib/output/common/outputLinkComputer.ts:41:			const patterns = OutputLinkComputer.createPatterns(workspaceFolder);
src/vs/workbench/contrib/output/common/outputLinkComputer.ts:52:	computeLinks(uri: string): ILink[] {
src/vs/workbench/contrib/output/common/outputLinkComputer.ts:74:				links.push(...OutputLinkComputer.detectLinks(lines[i], i + 1, folderPatterns, resourceCreator));
src/vs/workbench/contrib/output/common/outputLinkComputer.ts:182:export function create(ctx: IWorkerContext, createData: ICreateData): OutputLinkComputer {
src/vs/workbench/contrib/output/common/outputLinkComputer.ts:183:	return new OutputLinkComputer(ctx, createData);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:9:import { OutputLinkComputer } from 'vs/workbench/contrib/output/common/outputLinkComputer';
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:26:		const patterns = OutputLinkComputer.createPatterns(rootFolder);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:31:		let result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:36:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:44:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:52:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:59:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:67:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:75:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:83:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:89:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:97:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:104:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:112:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:120:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:128:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:136:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:143:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:151:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:159:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:167:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:174:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:182:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:189:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:197:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:205:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:213:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:220:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:228:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:235:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:243:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:251:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:259:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:264:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:269:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:277:		result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:288:		const patterns = OutputLinkComputer.createPatterns(rootFolder);
src/vs/workbench/contrib/output/test/browser/outputLinkProvider.test.ts:293:		const result = OutputLinkComputer.detectLinks(line, 1, patterns, contextService);
src/vs/editor/common/services/editorSimpleWorker.ts:18:import { ILinkComputerTarget, computeLinks } from 'vs/editor/common/languages/linkComputer';
src/vs/editor/common/services/editorSimpleWorker.ts:57:export interface ICommonModel extends ILinkComputerTarget, IMirrorModel {
src/vs/editor/common/services/editorSimpleWorker.ts:527:	public async computeLinks(modelUrl: string): Promise<ILink[] | null> {
src/vs/editor/common/services/editorSimpleWorker.ts:533:		return computeLinks(model);

~~~

#### 4. bash

~~~
cd /testbed; cat test/unit/README.md; grep -n '"scripts"' -A45 package.json; sed -n 1,140p test/unit/node/index.js; git log -S"are allowed inside links" --format='%h %s' -- src/vs/editor/common; ls node_modules/.bin | grep -i "mocha\|tsc\|esbuild\|swc\|electron\|ts-node"; git status --short | head; ls -a | head -40; ls node_modules/playwright* -d; ls ~/.cache 2>/dev/null
~~~

#### 5. bash

~~~
cd /testbed; for c in $(git log -S"CharCode.SingleQuote" --format=%h -- src/vs/editor/common/languages/linkComputer.ts src/vs/editor/common/modes/linkComputer.ts); do git show $c --stat --format='%h %ad %s%n%b' | head -20; done; git show 206b8f3cd74 --stat
~~~

**Result 4**

~~~
exit code 0, 13.4s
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
11:  "scripts": {
12-    "test": "echo Please run any of the test scripts from the scripts folder.",
13-    "test-browser": "npx playwright install && node test/unit/browser/index.js",
14-    "test-browser-no-install": "node test/unit/browser/index.js",
15-    "test-node": "mocha test/unit/node/index.js --delay --ui=tdd --timeout=5000 --exit",
16-    "preinstall": "node build/npm/preinstall.js",
17-    "postinstall": "node build/npm/postinstall.js",
18-    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
19-    "watch": "npm-run-all -lp watch-client watch-extensions",
20-    "watchd": "deemon yarn watch",
21-    "watch-webd": "deemon yarn watch-web",
22-    "kill-watchd": "deemon --kill yarn watch",
23-    "kill-watch-webd": "deemon --kill yarn watch-web",
24-    "restart-watchd": "deemon --restart yarn watch",
25-    "restart-watch-webd": "deemon --restart yarn watch-web",
26-    "watch-client": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-client",
27-    "watch-clientd": "deemon yarn watch-client",
28-    "kill-watch-clientd": "deemon --kill yarn watch-client",
29-    "watch-extensions": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-extensions watch-extension-media",
30-    "watch-extensionsd": "deemon yarn watch-extensions",
31-    "kill-watch-extensionsd": "deemon --kill yarn watch-extensions",
32-    "precommit": "node build/hygiene.js",
33-    "gulp": "node --max_old_space_size=8192 ./node_modules/gulp/bin/gulp.js",
34-    "electron": "node build/lib/electron",
35-    "7z": "7z",
36-    "update-grammars": "node build/npm/update-all-grammars.mjs",
37-    "update-localization-extension": "node build/npm/update-localization-extension.js",
38-    "smoketest": "node build/lib/preLaunch.js && cd test/smoke && yarn compile && node test/index.js",
39-    "smoketest-no-compile": "cd test/smoke && node test/index.js",
40-    "download-builtin-extensions": "node build/lib/builtInExtensions.js",
41-    "download-builtin-extensions-cg": "node build/lib/builtInExtensionsCG.js",
42-    "monaco-compile-check": "tsc -p src/tsconfig.monaco.json --noEmit",
43-    "tsec-compile-check": "node node_modules/tsec/bin/tsec -p src/tsconfig.tsec.json",
44-    "vscode-dts-compile-check": "tsc -p src/tsconfig.vscode-dts.json && tsc -p src/tsconfig.vscode-proposed-dts.json",
45-    "valid-layers-check": "node build/lib/layersChecker.js",
46-    "update-distro": "node build/npm/update-distro.mjs",
47-    "web": "echo 'yarn web' is replaced by './scripts/code-server' or './scripts/code-web'",
48-    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
49-    "watch-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-web",
50-    "eslint": "node build/eslint",
51-    "playwright-install": "node build/azure-pipelines/common/installPlaywright.js",
52-    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
53-    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
54-    "minify-vscode": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode",
55-    "minify-vscode-reh": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode-reh",
56-    "minify-vscode-reh-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode-reh-web",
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

		return uri.replace(/#/g, '%23');
	}

	const loaderConfig = {
		nodeRequire: require,
		nodeMain: __filename,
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

					return test.replace(/(\.js)|(\.d\.ts)|(\.js\.map)$/, '');
				});
				loader(modulesToLoad, () => cb(null), cb);
			};

			glob(argv.runGlob, { cwd: src }, function (err, files) { doRun(files); });
		};
	} else if (argv.run) {
c016d86b21a Fixes #17939: URLs with parens not recognized as full URL
_mocha
electron
mocha
tsc
.
..
.devcontainer
.editorconfig
.eslintignore
.eslintrc.json
.git
.git-blame-ignore
.gitattributes
.github
.gitignore
.lsifrc.json
.mailmap
.mention-bot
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
node_modules/playwright
node_modules/playwright-core
electron
esbuild
ms-playwright
node-gyp
pip
pypoetry
rosetta
uv
yarn

~~~

**Result 5**

~~~
exit code 0, 2.8s
c016d86b21a Tue Jan 24 15:44:44 2017 +0100 Fixes #17939: URLs with parens not recognized as full URL


 src/vs/editor/common/modes/linkComputer.ts         | 47 ++++++++++++++--------
 .../editor/test/common/modes/linkComputer.test.ts  |  4 ++
 2 files changed, 35 insertions(+), 16 deletions(-)
commit 206b8f3cd7427a47bdb886f4196d7b78674ffbfa
Author: [author removed]
Date:   Thu Jun 2 17:54:02 2022 +0200

    Don't allow links to end with `:` (#151122)

    Fixes #150905: Don't allow links to end with `:`

 src/vs/editor/common/languages/linkComputer.ts       | 2 +-
 src/vs/editor/test/common/modes/linkComputer.test.ts | 7 +++++++
 2 files changed, 8 insertions(+), 1 deletion(-)

~~~

**Assistant**

~~~
Tests first. The contract I'm using is that a quote belongs to a bare link unless it closes a quote opened before the link. Wrapped links stay as they are.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/src/vs/editor/test/common/modes/linkComputer.test.ts",
 "old": "\t\t\t'https://site.web/page.html                '\n\t\t);\n\t});\n",
 "new": "\t\t\t'https://site.web/page.html                '\n\t\t);\n\t});\n\n\ttest('issue #151631: Link parsing stoped where comments include a single quote', () => {\n\t\tassertLink(\n\t\t\t`https://regexper.com/#%2F''%2F`,\n\t\t\t`https://regexper.com/#%2F''%2F`\n\t\t);\n\t\tassertLink(\n\t\t\t`aa https://regexper.com/#%2F''%2F aa`,\n\t\t\t`   https://regexper.com/#%2F''%2F   `\n\t\t);\n\t\tassertLink(\n\t\t\t`// https://regexper.com/#%2F''%2F`,\n\t\t\t`   https://regexper.com/#%2F''%2F`\n\t\t);\n\t\tassertLink(\n\t\t\t`/* https://regexper.com/#%2F''%2F */`,\n\t\t\t`   https://regexper.com/#%2F''%2F   `\n\t\t);\n\t\tassertLink(\n\t\t\t`<!-- https://regexper.com/#%2F''%2F -->`,\n\t\t\t`     https://regexper.com/#%2F''%2F    `\n\t\t);\n\t\tassertLink(\n\t\t\t`(https://regexper.com/#%2F''%2F)`,\n\t\t\t` https://regexper.com/#%2F''%2F `\n\t\t);\n\t\tassertLink(\n\t\t\t`// don't use https://regexper.com/#%2F''%2F`,\n\t\t\t`             https://regexper.com/#%2F''%2F`\n\t\t);\n\t});\n\n\ttest('issue #151631: other quotes inside bare links', () => {\n\t\tassertLink(\n\t\t\t`aa https://foo.bar/it's/baz aa`,\n\t\t\t`   https://foo.bar/it's/baz   `\n\t\t);\n\t\tassertLink(\n\t\t\t`aa https://foo.bar/\"\"/baz aa`,\n\t\t\t`   https://foo.bar/\"\"/baz   `\n\t\t);\n\t\tassertLink(\n\t\t\t'aa https://foo.bar/``/baz aa',\n\t\t\t'   https://foo.bar/``/baz   '\n\t\t);\n\t\tassertLink(\n\t\t\t`aa https://foo.bar/?q=\"baz\" aa`,\n\t\t\t`   https://foo.bar/?q=\"baz\"   `\n\t\t);\n\t\tassertLink(\n\t\t\t`\"aa\" https://foo.bar/\"\"/baz aa`,\n\t\t\t`     https://foo.bar/\"\"/baz   `\n\t\t);\n\t});\n\n\ttest('issue #151631: quotes around a link still terminate it', () => {\n\t\tfor (const quote of [`'`, `\"`, '`']) {\n\t\t\t// directly around the link\n\t\t\tassertLink(\n\t\t\t\t`x = ${quote}http://foo.bar${quote},y`,\n\t\t\t\t`     http://foo.bar   `\n\t\t\t);\n\t\t\t// around text that contains the link\n\t\t\tassertLink(\n\t\t\t\t`x = ${quote}see http://foo.bar${quote},y`,\n\t\t\t\t`         http://foo.bar   `\n\t\t\t);\n\t\t\t// opened on a previous line\n\t\t\tassertLink(\n\t\t\t\t`see http://foo.bar${quote};`,\n\t\t\t\t`    http://foo.bar  `\n\t\t\t);\n\t\t\tassertLink(\n\t\t\t\t`see http://foo.bar.${quote}${quote}${quote}`,\n\t\t\t\t`    http://foo.bar    `\n\t\t\t);\n\t\t}\n\t\t// a different quote is allowed when the link is wrapped\n\t\tassertLink(\n\t\t\t`x = \"http://foo.bar/'baz'\";`,\n\t\t\t`     http://foo.bar/'baz'  `\n\t\t);\n\t\tassertLink(\n\t\t\t`\"it's at http://foo.bar\",y`,\n\t\t\t`         http://foo.bar   `\n\t\t);\n\t});\n"
}
~~~

**Result 6**

~~~
Edited /testbed/src/vs/editor/test/common/modes/linkComputer.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "mkdir -p /tmp/r/test /tmp/r/out/vs; cd /testbed; cat src/tsconfig.json src/tsconfig.base.json\ncp -r test/unit /tmp/r/test/; ln -sfn /testbed/node_modules /tmp/r/node_modules; ln -sfn /testbed/remote /tmp/r/remote; cp package.json /tmp/r/; cp src/vs/loader.js /tmp/r/out/vs/\ncat > /tmp/r/run.sh <<'E'\ncd /testbed\ncat > /tmp/r/tsconfig.json <<'J'\n{\"extends\":\"/testbed/src/tsconfig.json\",\"compilerOptions\":{\"outDir\":\"/tmp/r/out\",\"rootDir\":\"/testbed/src\",\"baseUrl\":\"/testbed/src\",\"sourceMap\":false,\"declaration\":false,\"typeRoots\":[\"/testbed/node_modules/@types\"]},\"include\":[\"/testbed/src/typings\",\"/testbed/src/vs/editor/test/common/modes/linkComputer.test.ts\"],\"exclude\":[]}\nJ\nnode --max_old_space_size=4095 node_modules/.bin/tsc -p /tmp/r/tsconfig.json | head -20\ncd /tmp/r && node node_modules/.bin/mocha test/unit/node/index.js --delay --ui=tdd --exit --run src/vs/editor/test/common/modes/linkComputer.test.ts 2>&1 | head -120\nE\nnode -v; time bash /tmp/r/run.sh; grep -n \"issue #\" src/vs/workbench/contrib/terminal/test/browser/links/*Uri*.ts; ls ~/.cache/ms-playwright ~/.cache/electron",
 "timeout_s": 600
}
~~~

**Result 7**

~~~
exit code 0, 26.5s
{
	"extends": "./tsconfig.base.json",
	"compilerOptions": {
		"removeComments": false,
		"preserveConstEnums": true,
		"sourceMap": false,
		"outDir": "../out/vs",
		"target": "es2020",
		"types": [
			"keytar",
			"mocha",
			"semver",
			"sinon",
			"winreg",
			"trusted-types",
			"wicg-file-system-access"
		],
		"plugins": [
			{
				"name": "tsec",
				"exemptionConfig": "./tsec.exemptions.json"
			}
		]
	},
	"include": [
		"./typings",
		"./vs",
		"vscode-dts/vscode.proposed.*.d.ts",
		"vscode-dts/vscode.d.ts"
	]
}
{
	"compilerOptions": {
		"module": "amd",
		"moduleResolution": "node",
		"experimentalDecorators": true,
		"noImplicitReturns": true,
		"noImplicitOverride": true,
		"noUnusedLocals": true,
		"allowUnreachableCode": false,
		"strict": true,
		"exactOptionalPropertyTypes": false,
		"useUnknownInCatchVariables": false,
		"forceConsistentCasingInFileNames": true,
		"baseUrl": ".",
		"paths": {
			"vs/*": [
				"./vs/*"
			]
		},
		"lib": [
			"ES2016",
			"ES2017.Object",
			"ES2017.String",
			"ES2017.Intl",
			"ES2017.TypedArrays",
			"ES2018.AsyncIterable",
			"ES2018.AsyncGenerator",
			"ES2018.Promise",
			"ES2018.Regexp",
			"ES2018.Intl",
			"ES2019.Array",
			"ES2019.Object",
			"ES2019.String",
			"ES2019.Symbol",
			"ES2020.BigInt",
			"ES2020.Promise",
			"ES2020.String",
			"ES2020.Symbol.WellKnown",
			"ES2020.Intl",
			"DOM",
			"DOM.Iterable",
			"WebWorker.ImportScripts"
		]
	}
}
v16.20.2
src/vs/editor/test/common/modes/linkComputer.test.ts(5,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/nls.ts(159,41): error TS2503: Cannot find namespace 'AMDLoader'.
src/vs/nls.ts(159,75): error TS2503: Cannot find namespace 'AMDLoader'.
src/vs/nls.ts(159,114): error TS2503: Cannot find namespace 'AMDLoader'.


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
    1) issue #151631: Link parsing stoped where comments include a single quote
    2) issue #151631: other quotes inside bare links
    ✔ issue #151631: quotes around a link still terminate it

  Errors
    ✔ should not have unexpected errors in tests


  14 passing (89ms)
  2 failing

  1) Editor Modes - Link Computer
       issue #151631: Link parsing stoped where comments include a single quote:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
    {
      range: {
+       endColumn: 26,
-       endColumn: 31,
        endLineNumber: 1,
        startColumn: 1,
        startLineNumber: 1
      },
+     url: 'https://regexper.com/#%2F'
-     url: "https://regexper.com/#%2F''%2F"
    }
  ]
      + expected - actual

       [
         {
           "range": {
      -      "endColumn": 26
      +      "endColumn": 31
             "endLineNumber": 1
             "startColumn": 1
             "startLineNumber": 1
           }
      -    "url": "https://regexper.com/#%2F"
      +    "url": "https://regexper.com/#%2F''%2F"
         }
       ]

      at assertLink (out/vs/editor/test/common/modes/linkComputer.test.js:37:16)
      at Context.<anonymous> (out/vs/editor/test/common/modes/linkComputer.test.js:112:13)
      at processImmediate (node:internal/timers:466:21)

  2) Editor Modes - Link Computer
       issue #151631: other quotes inside bare links:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
    {
      range: {
+       endColumn: 22,
-       endColumn: 28,
        endLineNumber: 1,
        startColumn: 4,
        startLineNumber: 1
      },
+     url: 'https://foo.bar/it'
-     url: "https://foo.bar/it's/baz"
    }
  ]
      + expected - actual

       [
         {
           "range": {
      -      "endColumn": 22
      +      "endColumn": 28
             "endLineNumber": 1
             "startColumn": 4
             "startLineNumber": 1
           }
      -    "url": "https://foo.bar/it"
      +    "url": "https://foo.bar/it's/baz"
         }
       ]

      at assertLink (out/vs/editor/test/common/modes/linkComputer.test.js:37:16)
      at Context.<anonymous> (out/vs/editor/test/common/modes/linkComputer.test.js:121:13)
      at processImmediate (node:internal/timers:466:21)




real	0m25.905s
user	0m33.809s
sys	0m1.896s
/root/.cache/electron:
6e2b7866abc5ebab695766afaa24f30771713bad68e1b6cf6e9f4230559275af

/root/.cache/ms-playwright:
chromium-956323
ffmpeg-1007
firefox-1313
webkit-1596

~~~

**Assistant**

~~~
Each new case fails for the issue's reason, and the "must stay" cases already pass. Now the fix.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/languages/linkComputer.ts",
 "old": "export class LinkComputer {\n\n\tprivate static _createLink(classifier: CharacterClassifier<CharacterClass>, line: string, lineNumber: number, linkBeginIndex: number, linkEndIndex: number): ILink {\n\t\t// Do not allow to end link in certain characters...\n\t\tlet lastIncludedCharIndex = linkEndIndex - 1;\n\t\tdo {\n\t\t\tconst chCode = line.charCodeAt(lastIncludedCharIndex);\n\t\t\tconst chClass = classifier.get(chCode);\n\t\t\tif (chClass !== CharacterClass.CannotEndIn) {\n\t\t\t\tbreak;\n\t\t\t}\n\t\t\tlastIncludedCharIndex--;\n\t\t} while (lastIncludedCharIndex > linkBeginIndex);",
 "new": "/**\n * A bit set of quote characters.\n */\nconst enum Quotes {\n\tNone = 0,\n\tSingle = 1,\n\tDouble = 2,\n\tBackTick = 4\n}\n\nfunction toQuote(chCode: number): Quotes {\n\tswitch (chCode) {\n\t\tcase CharCode.SingleQuote: return Quotes.Single;\n\t\tcase CharCode.DoubleQuote: return Quotes.Double;\n\t\tcase CharCode.BackTick: return Quotes.BackTick;\n\t\tdefault: return Quotes.None;\n\t}\n}\n\nfunction isAsciiLetterOrDigit(chCode: number): boolean {\n\treturn (chCode >= CharCode.a && chCode <= CharCode.z)\n\t\t|| (chCode >= CharCode.A && chCode <= CharCode.Z)\n\t\t|| (chCode >= CharCode.Digit0 && chCode <= CharCode.Digit9);\n}\n\n/**\n * Returns the quote at `index`, if any. A `'` inside a word (e.g. `don't`) is an apostrophe and not a quote.\n */\nfunction getQuoteAt(line: string, index: number): Quotes {\n\tconst quote = toQuote(line.charCodeAt(index));\n\tif (quote === Quotes.Single && isAsciiLetterOrDigit(line.charCodeAt(index - 1)) && isAsciiLetterOrDigit(line.charCodeAt(index + 1))) {\n\t\treturn Quotes.None;\n\t}\n\treturn quote;\n}\n\nexport class LinkComputer {\n\n\tprivate static _createLink(classifier: CharacterClassifier<CharacterClass>, line: string, lineNumber: number, linkBeginIndex: number, linkEndIndex: number): ILink {\n\t\t// Quotes that have no counterpart inside the link. If the link is directly wrapped\n\t\t// in quotes, the wrapping quote has already terminated it and all others belong to it.\n\t\tlet unpairedQuotes = Quotes.None;\n\t\tif (toQuote(line.charCodeAt(linkBeginIndex - 1)) === Quotes.None) {\n\t\t\tfor (let i = linkBeginIndex; i < linkEndIndex; i++) {\n\t\t\t\tunpairedQuotes ^= getQuoteAt(line, i);\n\t\t\t}\n\t\t}\n\n\t\t// Do not allow to end link in certain characters or in an unpaired quote...\n\t\tlet lastIncludedCharIndex = linkEndIndex - 1;\n\t\tdo {\n\t\t\tconst chCode = line.charCodeAt(lastIncludedCharIndex);\n\t\t\tconst chClass = classifier.get(chCode);\n\t\t\tif (chClass !== CharacterClass.CannotEndIn && (unpairedQuotes & toQuote(chCode)) === 0) {\n\t\t\t\tbreak;\n\t\t\t}\n\t\t\tlastIncludedCharIndex--;\n\t\t} while (lastIncludedCharIndex > linkBeginIndex);"
}
~~~

**Result 8**

~~~
Edited /testbed/src/vs/editor/common/languages/linkComputer.ts (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/languages/linkComputer.ts",
 "old": "\t\t\tlet hasOpenCurlyBracket = false;\n\n\t\t\twhile (j < len) {\n\n\t\t\t\tlet resetStateMachine = false;\n\t\t\t\tconst chCode = line.charCodeAt(j);\n",
 "new": "\t\t\tlet hasOpenCurlyBracket = false;\n\t\t\tlet openQuotes = Quotes.None;\n\t\t\tlet openQuotesBeforeLink = Quotes.None;\n\n\t\t\twhile (j < len) {\n\n\t\t\t\tlet resetStateMachine = false;\n\t\t\t\tconst chCode = line.charCodeAt(j);\n\t\t\t\tconst quote = getQuoteAt(line, j);\n\t\t\t\topenQuotes ^= quote;\n"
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
 "old": "\t\t\t\t\t\t/* The following three rules make it that ' or \" or ` are allowed inside links if the link began with a different one */\n\t\t\t\t\t\tcase CharCode.SingleQuote:\n\t\t\t\t\t\t\tchClass = (linkBeginChCode === CharCode.DoubleQuote || linkBeginChCode === CharCode.BackTick) ? CharacterClass.None : CharacterClass.ForceTermination;\n\t\t\t\t\t\t\tbreak;\n\t\t\t\t\t\tcase CharCode.DoubleQuote:\n\t\t\t\t\t\t\tchClass = (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.BackTick) ? CharacterClass.None : CharacterClass.ForceTermination;\n\t\t\t\t\t\t\tbreak;\n\t\t\t\t\t\tcase CharCode.BackTick:\n\t\t\t\t\t\t\tchClass = (linkBeginChCode === CharCode.SingleQuote || linkBeginChCode === CharCode.DoubleQuote) ? CharacterClass.None : CharacterClass.ForceTermination;\n\t\t\t\t\t\t\tbreak;",
 "new": "\t\t\t\t\t\tcase CharCode.SingleQuote:\n\t\t\t\t\t\tcase CharCode.DoubleQuote:\n\t\t\t\t\t\tcase CharCode.BackTick:\n\t\t\t\t\t\t\t// ' or \" or ` are allowed inside links, unless they close a quote that was opened before the link\n\t\t\t\t\t\t\tif (toQuote(linkBeginChCode) !== Quotes.None) {\n\t\t\t\t\t\t\t\t// the link is directly wrapped in quotes, only the same quote closes it\n\t\t\t\t\t\t\t\tchClass = (linkBeginChCode === chCode) ? CharacterClass.ForceTermination : CharacterClass.None;\n\t\t\t\t\t\t\t} else {\n\t\t\t\t\t\t\t\tchClass = (openQuotesBeforeLink & quote) ? CharacterClass.ForceTermination : CharacterClass.None;\n\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\tbreak;"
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
 "old": "\t\t\t\t\tlinkBeginChCode = chCode;\n\t\t\t\t}",
 "new": "\t\t\t\t\tlinkBeginChCode = chCode;\n\t\t\t\t\topenQuotesBeforeLink = openQuotes;\n\t\t\t\t}"
}
~~~

**Result 11**

~~~
Edited /testbed/src/vs/editor/common/languages/linkComputer.ts (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "bash /tmp/r/run.sh; cd /testbed; node_modules/.bin/eslint --version; node build/eslint 2>&1 | tail -5 & cd /testbed\nsed -n 1,60p src/vs/workbench/contrib/terminal/test/browser/links/linkTestUtils.ts\ncat > /tmp/r/term.js <<'E'\n// run the terminal detector's cases (text -> expected url) through computeLinks\nconst fs=require('fs'),ts=require('/testbed/node_modules/typescript');\nconst src=fs.readFileSync('/testbed/src/vs/workbench/contrib/terminal/test/browser/links/terminalUriLinkDetector.test.ts','utf8');\nconst loader=require('/tmp/r/out/vs/loader');loader.config({nodeRequire:require,baseUrl:'file:///tmp/r/out'});\nloader(['vs/editor/common/languages/linkComputer'],m=>{\n let n=0,bad=0;const run=(t,e)=>{n++;const r=m.computeLinks({getLineCount:()=>1,getLineContent:()=>t}).map(l=>l.url);if(JSON.stringify(r)!==JSON.stringify(e)){bad++;console.log('DIFF',t,r,e)}};\n const lit=/\\[TerminalBuiltinLinkType\\.\\w+, ('(?:\\\\.|[^'\\\\])*'), (\\[\\{.*\\}\\])\\]/g;let x;\n while(x=lit.exec(src))run(eval(x[1]),eval(x[2]).map(o=>o.text));\n console.log(n,'cases',bad,'diffs');\n const l='see http://a.b/'+`'x\"`.repeat(500000);console.time('1.5MB');m.computeLinks({getLineCount:()=>1,getLineContent:()=>l});console.timeEnd('1.5MB');\n});\nE\nnode /tmp/r/term.js; wait",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 336.9s
src/vs/editor/test/common/modes/linkComputer.test.ts(5,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/nls.ts(159,41): error TS2503: Cannot find namespace 'AMDLoader'.
src/vs/nls.ts(159,75): error TS2503: Cannot find namespace 'AMDLoader'.
src/vs/nls.ts(159,114): error TS2503: Cannot find namespace 'AMDLoader'.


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
    ✔ issue #151631: Link parsing stoped where comments include a single quote
    ✔ issue #151631: other quotes inside bare links
    ✔ issue #151631: quotes around a link still terminate it

  Errors
    ✔ should not have unexpected errors in tests


  16 passing (58ms)

v8.7.0
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { deepStrictEqual } from 'assert';
import { ITerminalLinkDetector, ITerminalSimpleLink, ResolvedLink, TerminalLinkType } from 'vs/workbench/contrib/terminal/browser/links/links';
import { URI } from 'vs/base/common/uri';
import { IBufferLine } from 'xterm';
import { Schemas } from 'vs/base/common/network';

export async function assertLinkHelper(
	text: string,
	expected: (Pick<ITerminalSimpleLink, 'text'> & { range: [number, number][] })[],
	detector: ITerminalLinkDetector,
	expectedType: TerminalLinkType
) {
	detector.xterm.reset();

	// Write the text and wait for the parser to finish
	await new Promise<void>(r => detector.xterm.write(text, r));

	// Ensure all links are provided
	const lines: IBufferLine[] = [];
	for (let i = 0; i < detector.xterm.buffer.active.cursorY + 1; i++) {
		lines.push(detector.xterm.buffer.active.getLine(i)!);
	}

	const actualLinks = (await detector.detect(lines, 0, detector.xterm.buffer.active.cursorY)).map(e => {
		return {
			text: e.text,
			type: expectedType,
			bufferRange: e.bufferRange
		};
	});
	const expectedLinks = expected.map(e => {
		return {
			type: expectedType,
			text: e.text,
			bufferRange: {
				start: { x: e.range[0][0], y: e.range[0][1] },
				end: { x: e.range[1][0], y: e.range[1][1] },
			}
		};
	});
	deepStrictEqual(actualLinks, expectedLinks);
}

export async function resolveLinkForTest(link: string, uri?: URI): Promise<ResolvedLink | undefined> {
	return {
		link,
		uri: URI.from({ scheme: Schemas.file, path: link }),
		isDirectory: false,
	};
}
31 cases 0 diffs
1.5MB: 303.492ms

~~~

#### 13. bash

~~~
rm -rf /tmp/r; cd /testbed; git status --short; git diff --stat
~~~

**Result 13**

~~~
exit code 0, 2.6s
 M src/vs/editor/common/languages/linkComputer.ts
 M src/vs/editor/test/common/modes/linkComputer.test.ts
 src/vs/editor/common/languages/linkComputer.ts     | 67 +++++++++++++++--
 .../editor/test/common/modes/linkComputer.test.ts  | 87 ++++++++++++++++++++++
 2 files changed, 146 insertions(+), 8 deletions(-)

~~~

**Assistant**

~~~
Links in plain text, including comments, no longer stop at a quote. `https://regexper.com/#%2F''%2F` is now detected in full.

**Cause:** `computeLinks` ended a link at any `'`, `"` or `` ` `` unless a different quote character came directly before the link. A link after a space, as in a comment, was cut at its first quote.

**Fix** (in `src/vs/editor/common/languages/linkComputer.ts`): the same rule now covers all three quote characters. A quote belongs to the link unless it closes one opened earlier on the line.
- **Text in quotes:** `"see http://foo.bar",y` still stops at the closing quote.
- **Apostrophes:** the one in `don't` is not counted as an opening quote.
- **Trailing quotes:** an unmatched quote at the end is dropped, for example when a multi-line string closes with `` http://foo.bar`; `` or `"""`.
- **Links directly inside quotes:** these work as before.

No public types or `.d.ts` files needed changing.

**Tests:** I added cases to `linkComputer.test.ts` for the issue's link in several comment styles, the other quote characters, and the behaviour that must stay the same. The new cases for the bug failed before the fix, and the whole file passes now. ESLint reported nothing.

The terminal uses the same link code, but I didn't run its browser test suite. Instead I ran 31 of its test inputs through the new code, and the detected URLs all matched.

The type-check of this test file and its imports reported no errors in the changed code. It did report four about missing `assert` and `AMDLoader` type declarations, which come from my temporary config leaving those types out.

**Remaining limitation:** quotes are tracked one line at a time. If a string opened on an earlier line closes right after a link and more text follows with no space, as in `https://foo.bar",b`, that text is included in the link.
~~~

Session completed.
