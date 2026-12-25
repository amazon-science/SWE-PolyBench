# microsoft__vscode-123294

Local evaluation result: resolved.

Submitted patch SHA-256: `89e54ad8d851a5838a962308b83aca5c2a336d8c044f1901ff18e0b6ef2d0e3b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; grep -rnl "【\|\\\\u3010" src extensions --include=*.ts | head -20; cat src/vs/editor/common/languages/linkComputer.ts; ls out | head; grep -n '"test\|"compile\|"mocha' package.json
~~~

#### 2. bash

~~~
cd /testbed; cat src/vs/editor/test/common/modes/linkComputer.test.ts; git log --oneline -- src/vs/editor/common/languages/linkComputer.ts src/vs/editor/common/modes/linkComputer.ts src/vs/editor/test/common/modes/linkComputer.test.ts | head -20
~~~

**Result 1**

~~~
exit code 0, 1.3s
133ae5ecee8 explorer - consolidate upload/download code and provide a "Upload..." action (web)
2a824d80cc2 editors - adopt working copy handler for files
dc8155a3bee editors - adopt working copy handler for untitled
src/vs/editor/common/config/editorOptions.ts
src/vs/editor/common/modes/linkComputer.ts
src/vs/monaco.d.ts
src/vs/workbench/services/keybinding/browser/keyboardLayouts/zh-hans.darwin.ts
extensions/markdown-language-features/src/slugify.ts
/bin/cat: src/vs/editor/common/languages/linkComputer.ts: No such file or directory
/bin/ls: cannot access 'out': No such file or directory
12:    "test": "mocha",
13:    "test-browser": "node test/unit/browser/index.js",
16:    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
30:    "mocha": "mocha test/unit/node/all.js --delay",
46:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
50:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
51:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
173:    "mocha": "^8.2.1",
174:    "mocha-junit-reporter": "^2.0.0",
175:    "mocha-multi-reporters": "^1.5.1",

~~~

**Result 2**

~~~
exit code 0, 0.8s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
import * as assert from 'assert';
import { ILink } from 'vs/editor/common/modes';
import { ILinkComputerTarget, computeLinks } from 'vs/editor/common/modes/linkComputer';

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
	let target = new SimpleLinkComputerTarget(lines);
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

	let r = myComputeLinks([text]);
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
		let r = computeLinks(null);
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
});
990906a1655 Adopt strict assertions
9043c26bcbd Fixes #100353
5bcfb8e8976  Fixes #67022: Do not terminate at space when in square brackets
951202baa7f Fixes #86358
b5652be1d78 Have `*` terminate a link only when the character before the link is also a `*`
3375a209855 Fix tests for linkComputer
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
d4edb9abcc2 Remove use strict directives in main VS Code src (part 3)
7ebea5fba06 Remove "use strict" directives in tests
8745c1f89ac Debt: var -> let
3c8c302553d Fixes #7855: Improve link detection when link is encosed in parens, square brackets or curlys.

~~~

#### 3. bash

~~~
cd /testbed; cat src/vs/editor/common/modes/linkComputer.ts; git show 9043c26bcbd 5bcfb8e8976 | head -200; git log --oneline -S'「' -- src/vs/editor/common/modes/linkComputer.ts; cat .mocharc* test/unit/README.md | head -60; ls
~~~

**Result 3**

~~~
exit code 0, 1.0s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { CharCode } from 'vs/base/common/charCode';
import { CharacterClassifier } from 'vs/editor/common/core/characterClassifier';
import { ILink } from 'vs/editor/common/modes';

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
			let [from, chCode, to] = edges[i];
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

		let states = new Uint8Matrix(maxState, maxCharCode, State.Invalid);
		for (let i = 0, len = edges.length; i < len; i++) {
			let [from, chCode, to] = edges[i];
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

		const FORCE_TERMINATION_CHARACTERS = ' \t<>\'\"、。｡､，．：；‘“〈《「『【〔（［｛｢｣｝］）〕】』」》〉”’｀～…';
		for (let i = 0; i < FORCE_TERMINATION_CHARACTERS.length; i++) {
			_classifier.set(FORCE_TERMINATION_CHARACTERS.charCodeAt(i), CharacterClass.ForceTermination);
		}

		const CANNOT_END_WITH_CHARACTERS = '.,;';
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
			url: line.substring(l
...[870 characters omitted]...
lass = CharacterClass.None;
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
commit 9043c26bcbdb254e81114ed539bf6353a024f235
Author: [author removed]
Date:   Sun Jun 28 13:48:23 2020 +0200

    Fixes #100353

diff --git a/src/vs/editor/common/modes/linkComputer.ts b/src/vs/editor/common/modes/linkComputer.ts
index f3097d5f6f4..c0ca979fb9b 100644
--- a/src/vs/editor/common/modes/linkComputer.ts
+++ b/src/vs/editor/common/modes/linkComputer.ts
@@ -154,7 +154,7 @@ function getClassifier(): CharacterClassifier<CharacterClass> {
    if (_classifier === null) {
        _classifier = new CharacterClassifier<CharacterClass>(CharacterClass.None);

-		const FORCE_TERMINATION_CHARACTERS = ' \t<>\'\"、。｡､，．：；？！＠＃＄％＆＊‘“〈《「『【〔（［｛｢｣｝］）〕】』」》〉”’｀～…';
+		const FORCE_TERMINATION_CHARACTERS = ' \t<>\'\"、。｡､，．：；‘“〈《「『【〔（［｛｢｣｝］）〕】』」》〉”’｀～…';
        for (let i = 0; i < FORCE_TERMINATION_CHARACTERS.length; i++) {
            _classifier.set(FORCE_TERMINATION_CHARACTERS.charCodeAt(i), CharacterClass.ForceTermination);
        }
diff --git a/src/vs/editor/test/common/modes/linkComputer.test.ts b/src/vs/editor/test/common/modes/linkComputer.test.ts
index 9ed515c2a2e..9cf9ca77c2f 100644
--- a/src/vs/editor/test/common/modes/linkComputer.test.ts
+++ b/src/vs/editor/test/common/modes/linkComputer.test.ts
@@ -223,4 +223,11 @@ suite('Editor Modes - Link Computer', () => {
            '    https://foo.bar/[this is foo site]    '
        );
    });
+
+	test('issue #100353: Link detection stops at ＆(double-byte)', () => {
+		assertLink(
+			'aa  http://tree-mark.chips.jp/レーズン＆ベリーミックス  aa',
+			'    http://tree-mark.chips.jp/レーズン＆ベリーミックス    '
+		);
+	});
 });

commit 5bcfb8e897669f0069c73c69506d6371dd7ae3d8
Author: [author removed]
Date:   Tue Feb 4 22:05:52 2020 +0100

     Fixes #67022: Do not terminate at space when in square brackets

diff --git a/src/vs/editor/common/modes/linkComputer.ts b/src/vs/editor/common/modes/linkComputer.ts
index 0b70ffe5ef4..f3097d5f6f4 100644
--- a/src/vs/editor/common/modes/linkComputer.ts
+++ b/src/vs/editor/common/modes/linkComputer.ts
@@ -223,6 +223,7 @@ export class LinkComputer {
            let state = State.Start;
            let hasOpenParens = false;
            let hasOpenSquareBracket = false;
+			let inSquareBrackets = false;
            let hasOpenCurlyBracket = false;

            while (j < len) {
@@ -241,10 +242,12 @@ export class LinkComputer {
                            chClass = (hasOpenParens ? CharacterClass.None : CharacterClass.ForceTermination);
                            break;
                        case CharCode.OpenSquareBracket:
+							inSquareBrackets = true;
                            hasOpenSquareBracket = true;
                            chClass = CharacterClass.None;
                            break;
                        case CharCode.CloseSquareBracket:
+							inSquareBrackets = false;
                            chClass = (hasOpenSquareBracket ? CharacterClass.None : CharacterClass.ForceTermination);
                            break;
                        case CharCode.OpenCurlyBrace:
@@ -272,6 +275,10 @@ export class LinkComputer {
                            // `|` terminates a link if the link began with `|`
                            chClass = (linkBeginChCode === CharCode.Pipe) ? CharacterClass.ForceTermination : CharacterClass.None;
                            break;
+						case CharCode.Space:
+							// ` ` allow space in between [ and ]
+							chClass = (inSquareBrackets ? CharacterClass.None : CharacterClass.ForceTermination);
+							break;
                        default:
                            chClass = classifier.get(chCode);
                    }
diff --git a/src/vs/editor/test/common/modes/linkComputer.test.ts b/src/vs/editor/test/common/modes/linkComputer.test.ts
index 1e07c4e310a..9ed515c2a2e 100644
--- a/src/vs/editor/test/common/modes/linkComputer.test.ts
+++ b/src/vs/editor/test/common/modes/linkComputer.test.ts
@@ -216,4 +216,11 @@ suite('Editor Modes - Link Computer', () => {
            '     https://portal.azure.com            '
        );
    });
+
+	test('issue #67022: Space as end of hyperlink isn\'t always good idea', () => {
+		assertLink(
+			'aa  https://foo.bar/[this is foo site]  aa',
+			'    https://foo.bar/[this is foo site]    '
+		);
+	});
 });
7018ffce0bf Implement CharacterClassifier to handle special non-ASCII characters
/bin/cat: '.mocharc*': No such file or directory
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

Unit tests from layers `common` and `browser` are run inside `chromium`, `webkit`, and (soon’ish) `firefox` (using playwright). This complements our electron-based unit test runner and adds more coverage of supported platforms. Notes:

- these tests are part of the continuous build, that means you might have test failures that only happen with webkit on _windows_ or _chromium_ on linux
- you can run these tests locally via yarn `test-browser --browser chromium --browser webkit`
- to debug, open  `<vscode>/test/unit/browser/renderer.html` inside a browser and use the `?m=<amd_module>`-query to specify what AMD module to load, e.g `file://[redacted-home]/Code/vscode/test/unit/browser/renderer.html?m=vs/base/test/common/strings.test` runs all tests from `strings.test.ts`
- to run only a subset of tests use the `--run` or `--glob` options

## Run (with node)

	yarn run mocha --ui tdd --run src/vs/editor/test/browser/controller/cursor.test.ts


## Coverage

The following command will create a `coverage` folder at the root of the workspace:

**OS X and Linux**

	./scripts/test.sh --coverage

**Windows**

	scripts\test --coverage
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

#### 4. bash

~~~
cd /testbed; grep -rn "terminalLink\|_strictUnixPath\|computeLinks" src/vs --include=*.ts -il | head -20; grep -rn "http.*wikipedia\|【\|（" src/vs/workbench/contrib/terminal src/vs/workbench/contrib/debug --include=*.ts | head
~~~

**Result 4**

~~~
exit code 0, 0.3s
src/vs/editor/common/services/editorSimpleWorker.ts
src/vs/editor/common/services/editorWorkerServiceImpl.ts
src/vs/editor/common/modes/linkComputer.ts
src/vs/editor/test/common/modes/linkComputer.test.ts
src/vs/vscode.d.ts
src/vs/workbench/api/browser/mainThreadTerminalService.ts
src/vs/workbench/api/common/extHostFileSystem.ts
src/vs/workbench/api/common/extHostTerminalService.ts
src/vs/workbench/api/common/extHost.api.impl.ts
src/vs/workbench/api/common/extHost.protocol.ts
src/vs/workbench/contrib/output/common/outputLinkComputer.ts
src/vs/workbench/contrib/output/common/outputLinkProvider.ts
src/vs/workbench/contrib/terminal/browser/terminal.ts
src/vs/workbench/contrib/terminal/browser/terminalInstance.ts
src/vs/workbench/contrib/terminal/browser/links/terminalLinkManager.ts
src/vs/workbench/contrib/terminal/browser/links/terminalProtocolLinkProvider.ts
src/vs/workbench/contrib/terminal/browser/links/terminalBaseLinkProvider.ts
src/vs/workbench/contrib/terminal/browser/links/terminalWordLinkProvider.ts
src/vs/workbench/contrib/terminal/browser/links/terminalValidatedLocalLinkProvider.ts
src/vs/workbench/contrib/terminal/browser/links/terminalExternalLinkProviderAdapter.ts
src/vs/workbench/contrib/terminal/test/browser/links/terminalProtocolLinkProvider.test.ts:64:		await assertLink('x = "https://en.wikipedia.org/wiki/Zürich";', [{ range: [[6, 1], [41, 1]], text: 'https://en.wikipedia.org/wiki/Zürich' }]);
src/vs/workbench/contrib/terminal/test/browser/links/terminalProtocolLinkProvider.test.ts:66:		await assertLink('（請參閱 http://go.microsoft.com/fwlink/?LinkId=761051）', [{ range: [[10, 1], [55, 1]], text: 'http://go.microsoft.com/fwlink/?LinkId=761051' }]);
src/vs/workbench/contrib/debug/browser/debugANSIHandling.ts:34:		// See http://ascii-table.com/ansi-escape-sequences.php & https://en.wikipedia.org/wiki/ANSI_escape_code
src/vs/workbench/contrib/debug/browser/debugANSIHandling.ts:155:	 * @see {@link https://en.wikipedia.org/wiki/ANSI_escape_code#SGR }
src/vs/workbench/contrib/debug/browser/debugANSIHandling.ts:308:	 * @see {@link https://en.wikipedia.org/wiki/ANSI_escape_code#24-bit }
src/vs/workbench/contrib/debug/browser/debugANSIHandling.ts:327:	 * @see {@link https://en.wikipedia.org/wiki/ANSI_escape_code#8-bit }
src/vs/workbench/contrib/debug/browser/debugANSIHandling.ts:441: * @see {@link https://en.wikipedia.org/wiki/ANSI_escape_code#8-bit } for info.

~~~

**Solver note**

~~~
Both the editor and the terminal rely on `LinkComputer`, and the existing tests need an unmatched `）` to end a link, so I'll write tests first that keep balanced brackets inside a URL, such as `【http://foo.bar】`.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/src/vs/editor/test/common/modes/linkComputer.test.ts",
 "old": "\t\t\t'    http://tree-mark.chips.jp/レーズン＆ベリーミックス    '\n\t\t);\n\t});\n",
 "new": "\t\t\t'    http://tree-mark.chips.jp/レーズン＆ベリーミックス    '\n\t\t);\n\t});\n\n\ttest('issue #121438: Link detection stops at 【...】', () => {\n\t\tassertLink(\n\t\t\t'https://zh.wikipedia.org/wiki/【我推的孩子】',\n\t\t\t'https://zh.wikipedia.org/wiki/【我推的孩子】'\n\t\t);\n\t\tassertLink(\n\t\t\t'aa  https://zh.wikipedia.org/wiki/【我推的孩子】 aa',\n\t\t\t'    https://zh.wikipedia.org/wiki/【我推的孩子】   '\n\t\t);\n\t\tassertLink(\n\t\t\t'https://zh.wikipedia.org/wiki/新加坡',\n\t\t\t'https://zh.wikipedia.org/wiki/新加坡'\n\t\t);\n\t});\n\n\ttest('issue #121438: Link detection stops at other full width brackets and quotes', () => {\n\t\tfor (const [open, close] of ['‘’', '“”', '〈〉', '《》', '「」', '『』', '【】', '〔〕', '（）', '［］', '｛｝', '｢｣']) {\n\t\t\t// a pair inside the link is part of the link\n\t\t\tassertLink(\n\t\t\t\t`aa  https://foo.bar/${open}新青年${close}编辑部 aa`,\n\t\t\t\t`    https://foo.bar/${open}新青年${close}编辑部   `\n\t\t\t);\n\t\t\tassertLink(\n\t\t\t\t`aa  https://foo.bar/${open}a${close}b${open}c${close}。aa`,\n\t\t\t\t`    https://foo.bar/${open}a${close}b${open}c${close}   `\n\t\t\t);\n\t\t\t// a pair around the link is not\n\t\t\tassertLink(\n\t\t\t\t`${open}https://foo.bar/a${close}aa`,\n\t\t\t\t` https://foo.bar/a   `\n\t\t\t);\n\t\t\tassertLink(\n\t\t\t\t`${open}https://foo.bar/${open}a${close}${close}aa`,\n\t\t\t\t` https://foo.bar/${open}a${close}   `\n\t\t\t);\n\t\t\t// an unmatched character terminates the link\n\t\t\tassertLink(\n\t\t\t\t`https://foo.bar/a${open}b`,\n\t\t\t\t`https://foo.bar/a  `\n\t\t\t);\n\t\t\tassertLink(\n\t\t\t\t`https://foo.bar/a${open}b c${close}`,\n\t\t\t\t`https://foo.bar/a     `\n\t\t\t);\n\t\t\tassertLink(\n\t\t\t\t`https://foo.bar/a${close}b`,\n\t\t\t\t`https://foo.bar/a  `\n\t\t\t);\n\t\t}\n\t});\n\n\ttest('issue #121438: nested full width brackets', () => {\n\t\tassertLink(\n\t\t\t'aa  https://foo.bar/《a【b】c》d aa',\n\t\t\t'    https://foo.bar/《a【b】c》d   '\n\t\t);\n\t\tassertLink(\n\t\t\t'aa  https://foo.bar/《a【b》c aa',\n\t\t\t'    https://foo.bar/         '\n\t\t);\n\t});\n"
}
~~~

**Result 5**

~~~
Edited /testbed/src/vs/editor/test/common/modes/linkComputer.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; cat test/unit/node/all.js | head -80; ls scripts test/unit test/unit/node; sed -n 1,75p src/vs/workbench/contrib/terminal/test/browser/links/terminalProtocolLinkProvider.test.ts; git status --short; grep -rn "FORCE_TERMINATION" src extensions --include=*.ts -l; cat src/tsconfig.json; git check-ignore out; node -v
~~~

**Result 6**

~~~
exit code 0, 1.0s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

/*eslint-env mocha*/
/*global define,run*/

const assert = require('assert');
const path = require('path');
const glob = require('glob');
const jsdom = require('jsdom-no-contextify');
const TEST_GLOB = '**/test/**/*.test.js';
const coverage = require('../coverage');

const optimist = require('optimist')
	.usage('Run the Code tests. All mocha options apply.')
	.describe('build', 'Run from out-build').boolean('build')
	.describe('run', 'Run a single file').string('run')
	.describe('coverage', 'Generate a coverage report').boolean('coverage')
	.describe('browser', 'Run tests in a browser').boolean('browser')
	.alias('h', 'help').boolean('h')
	.describe('h', 'Show help');

const argv = optimist.argv;

if (argv.help) {
	optimist.showHelp();
	process.exit(1);
}

const REPO_ROOT = path.join(__dirname, '../../../');
const out = argv.build ? 'out-build' : 'out';
const loader = require(`../../../${out}/vs/loader`);
const src = path.join(REPO_ROOT, out);

function main() {
	process.on('uncaughtException', function (e) {
		console.error(e.stack || e);
	});

	const loaderConfig = {
		nodeRequire: require,
		nodeMain: __filename,
		baseUrl: path.join(REPO_ROOT, 'src'),
		paths: {
			'vs/css': '../test/unit/node/css.mock',
			'vs': `../${out}/vs`,
			'lib': `../${out}/lib`,
			'bootstrap-fork': `../${out}/bootstrap-fork`
		},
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

	global.define = loader;
	global.document = jsdom.jsdom('<!doctype html><html><body></body></html>');
	global.self = global.window = global.document.parentWindow;

	global.Element = global.window.Element;
	global.HTMLElement = global.window.HTMLElement;
	global.Node = global.window.Node;
	global.navigator = global.window.navigator;
	global.XMLHttpRequest = global.window.XMLHttpRequest;

	let didErr = false;
	const write = process.stderr.write;
	process.stderr.write = function (data) {
scripts:
code-cli.bat
code-cli.sh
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
test.bat
test.sh

test/unit:
README.md
assert.js
browser
coverage.js
electron
fullJsonStreamReporter.js
node

test/unit/node:
all.js
browser.js
css.mock.js
index.html
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import { TerminalProtocolLinkProvider } from 'vs/workbench/contrib/terminal/browser/links/terminalProtocolLinkProvider';
import { Terminal, ILink } from 'xterm';
import { TestInstantiationService } from 'vs/platform/instantiation/test/common/instantiationServiceMock';
import { TestConfigurationService } from 'vs/platform/configuration/test/common/testConfigurationService';
import { IConfigurationService } from 'vs/platform/configuration/common/configuration';

suite('Workbench - TerminalWebLinkProvider', () => {
	let instantiationService: TestInstantiationService;

	setup(() => {
		instantiationService = new TestInstantiationService();
		instantiationService.stub(IConfigurationService, TestConfigurationService);
	});

	async function assertLink(text: string, expected: { text: string, range: [number, number][] }[]) {
		const xterm = new Terminal();
		const provider = instantiationService.createInstance(TerminalProtocolLinkProvider, xterm, () => { }, () => { });

		// Write the text and wait for the parser to finish
		await new Promise<void>(r => xterm.write(text, r));

		// Ensure all links are provided
		const links = (await new Promise<ILink[] | undefined>(r => provider.provideLinks(1, r)))!;
		assert.strictEqual(links.length, expected.length);
		const actual = links.map(e => ({
			text: e.text,
			range: e.range
		}));
		const expectedVerbose = expected.map(e => ({
			text: e.text,
			range: {
				start: { x: e.range[0][0], y: e.range[0][1] },
				end: { x: e.range[1][0], y: e.range[1][1] },
			}
		}));
		assert.deepStrictEqual(actual, expectedVerbose);
	}

	// These tests are based on LinkComputer.test.ts
	test('LinkComputer cases', async () => {
		await assertLink('x = "http://foo.bar";', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('x = (http://foo.bar);', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('x = \'http://foo.bar\';', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('x =  http://foo.bar ;', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('x = <http://foo.bar>;', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('x = {http://foo.bar};', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('(see http://foo.bar)', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('[see http://foo.bar]', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('{see http://foo.bar}', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('<see http://foo.bar>', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('<url>http://foo.bar</url>', [{ range: [[6, 1], [19, 1]], text: 'http://foo.bar' }]);
		await assertLink('// Click here to learn more. https://go.microsoft.com/fwlink/?LinkID=513275&clcid=0x409', [{ range: [[30, 1], [7, 2]], text: 'https://go.microsoft.com/fwlink/?LinkID=513275&clcid=0x409' }]);
		await assertLink('// Click here to learn more. https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx', [{ range: [[30, 1], [28, 2]], text: 'https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx' }]);
		await assertLink('// https://github.com/projectkudu/kudu/blob/master/Kudu.Core/Scripts/selectNodeVersion.js', [{ range: [[4, 1], [9, 2]], text: 'https://github.com/projectkudu/kudu/blob/master/Kudu.Core/Scripts/selectNodeVersion.js' }]);
		await assertLink('<!-- !!! Do not remove !!!   WebContentRef(link:https://go.microsoft.com/fwlink/?LinkId=166007, area:Admin, updated:2015, nextUpdate:2016, tags:SqlServer)   !!! Do not remove !!! -->', [{ range: [[49, 1], [14, 2]], text: 'https://go.microsoft.com/fwlink/?LinkId=166007' }]);
		await assertLink('For instructions, see https://go.microsoft.com/fwlink/?LinkId=166007.</value>', [{ range: [[23, 1], [68, 1]], text: 'https://go.microsoft.com/fwlink/?LinkId=166007' }]);
		await assertLink('For instructions, see https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx.</value>', [{ range: [[23, 1], [21, 2]], text: 'https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx' }]);
		await assertLink('x = "https://en.wikipedia.org/wiki/Zürich";', [{ range: [[6, 1], [41, 1]], text: 'https://en.wikipedia.org/wiki/Zürich' }]);
		await assertLink('請參閱 http://go.microsoft.com/fwlink/?LinkId=761051。', [{ range: [[8, 1], [53, 1]], text: 'http://go.microsoft.com/fwlink/?LinkId=761051' }]);
		await assertLink('（請參閱 http://go.microsoft.com/fwlink/?LinkId=761051）', [{ range: [[10, 1], [55, 1]], text: 'http://go.microsoft.com/fwlink/?LinkId=761051' }]);
		await assertLink('x = "file:///foo.bar";', [{ range: [[6, 1], [20, 1]], text: 'file:///foo.bar' }]);
		await assertLink('x = "file://c:/foo.bar";', [{ range: [[6, 1], [22, 1]], text: 'file://c:/foo.bar' }]);
		await assertLink('x = "file://shares/foo.bar";', [{ range: [[6, 1], [26, 1]], text: 'file://shares/foo.bar' }]);
		await assertLink('x = "file://shäres/foo.bar";', [{ range: [[6, 1], [26, 1]], text: 'file://shäres/foo.bar' }]);
		await assertLink('Some text, then http://www.bing.com.', [{ range: [[17, 1], [35, 1]], text: 'http://www.bing.com' }]);
		await assertLink('let url = `http://***/_api/web/lists/GetByTitle(\'Teambuildingaanvragen\')/items`;', [{ range: [[12, 1], [78, 1]], text: 'http://***/_api/web/lists/GetByTitle(\'Teambuildingaanvragen\')/items' }]);
		await assertLink('7. At this point, ServiceMain has been called.  There is no functionality presently in ServiceMain, but you can consult the [MSDN documentation](https://msdn.microsoft.com/en-us/library/windows/desktop/ms687414(v=vs.85).aspx) to add functionality as desired!', [{ range: [[66, 2], [64, 3]], text: 'https://msdn.microsoft.com/en-us/library/windows/desktop/ms687414(v=vs.85).aspx' }]);
		await assertLink('let x = "http://[::1]:5000/connect/token"', [{ range: [[10, 1], [40, 1]], text: 'http://[::1]:5000/connect/token' }]);
		await assertLink('2. Navigate to **https://portal.azure.com**', [{ range: [[18, 1], [41, 1]], text: 'https://portal.azure.com' }]);
 M src/vs/editor/test/common/modes/linkComputer.test.ts
src/vs/editor/common/modes/linkComputer.ts
{
	"extends": "./tsconfig.base.json",
	"compilerOptions": {
		"removeComments": false,
		"preserveConstEnums": true,
		"sourceMap": false,
		"outDir": "../out/vs",
		"target": "es2017",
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
		"./vs"
	]
}
v14.21.3

~~~

**Assistant**

~~~
Dropping the crossed-brackets case: neither the issue nor the sibling behaviour supports a specific result. Next I'll build into a temp directory and run the tests against the unchanged source.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/src/vs/editor/test/common/modes/linkComputer.test.ts",
 "old": "\t\tassertLink(\n\t\t\t'aa  https://foo.bar/《a【b》c aa',\n\t\t\t'    https://foo.bar/         '\n\t\t);\n",
 "new": ""
}
~~~

**Result 7**

~~~
Edited /testbed/src/vs/editor/test/common/modes/linkComputer.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/tmp/lc/run.sh",
 "content": "#!/bin/bash\n# Type-checks and compiles the link computer and its tests into /tmp/lc/out, then runs the given tests\ncd /testbed\nrm -rf /tmp/lc/out\nnode --max_old_space_size=4095 node_modules/typescript/bin/tsc -p /tmp/lc/tsconfig.json\necho \"tsc exit $?\"\ncat > /tmp/lc/main.js <<'EOF'\nconst loader = require('/testbed/src/vs/loader.js');\nloader.config({ nodeRequire: require, nodeMain: __filename, baseUrl: '/tmp/lc/out', catchError: false });\nloader(['vs/editor/test/common/modes/linkComputer.test'], () => run(), e => { console.error(e); process.exit(1); });\nEOF\nnode node_modules/mocha/bin/mocha --ui tdd --delay /tmp/lc/main.js\n"
}
~~~

**Result 8**

~~~
Created /tmp/lc/run.sh.
~~~

#### 9. create

~~~
{
 "path": "/tmp/lc/tsconfig.json",
 "content": "{\n\t\"extends\": \"/testbed/src/tsconfig.json\",\n\t\"compilerOptions\": {\n\t\t\"outDir\": \"/tmp/lc/out\",\n\t\t\"rootDir\": \"/testbed/src\",\n\t\t\"baseUrl\": \"/testbed/src\",\n\t\t\"typeRoots\": [\"/testbed/node_modules/@types\"],\n\t\t\"plugins\": []\n\t},\n\t\"include\": [\"/testbed/src/typings\"],\n\t\"files\": [\"/testbed/src/vs/editor/test/common/modes/linkComputer.test.ts\"]\n}\n"
}
~~~

**Result 9**

~~~
Created /tmp/lc/tsconfig.json.
~~~

#### 10. bash

~~~
{
 "command": "bash /tmp/lc/run.sh 2>&1 | tail -80",
 "timeout_s": 600
}
~~~

**Result 10**

~~~
exit code 0, 11.3s
  2) Editor Modes - Link Computer
       issue #121438: Link detection stops at other full width brackets and quotes:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
    {
      range: {
+       endColumn: 21,
-       endColumn: 29,
        endLineNumber: 1,
        startColumn: 5,
        startLineNumber: 1
      },
+     url: 'https://foo.bar/'
-     url: 'https://foo.bar/‘新青年’编辑部'
    }
  ]
      + expected - actual

       [
         {
           "range": {
      -      "endColumn": 21
      +      "endColumn": 29
             "endLineNumber": 1
             "startColumn": 5
             "startLineNumber": 1
           }
      -    "url": "https://foo.bar/"
      +    "url": "https://foo.bar/‘新青年’编辑部"
         }
       ]

      at assertLink (/tmp/lc/out/vs/editor/test/common/modes/linkComputer.test.js:37:16)
      at Context.<anonymous> (/tmp/lc/out/vs/editor/test/common/modes/linkComputer.test.js:107:17)
      at processImmediate (internal/timers.js:464:21)

  3) Editor Modes - Link Computer
       issue #121438: nested full width brackets:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
    {
      range: {
+       endColumn: 21,
-       endColumn: 29,
        endLineNumber: 1,
        startColumn: 5,
        startLineNumber: 1
      },
+     url: 'https://foo.bar/'
-     url: 'https://foo.bar/《a【b】c》d'
    }
  ]
      + expected - actual

       [
         {
           "range": {
      -      "endColumn": 21
      +      "endColumn": 29
             "endLineNumber": 1
             "startColumn": 5
             "startLineNumber": 1
           }
      -    "url": "https://foo.bar/"
      +    "url": "https://foo.bar/《a【b】c》d"
         }
       ]

      at assertLink (/tmp/lc/out/vs/editor/test/common/modes/linkComputer.test.js:37:16)
      at Context.<anonymous> (/tmp/lc/out/vs/editor/test/common/modes/linkComputer.test.js:119:13)
      at processImmediate (internal/timers.js:464:21)




~~~

**Assistant**

~~~
The new tests fail for the issue's reason. Now the fix.
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/modes/linkComputer.ts",
 "old": "\treturn _classifier;\n}\n\nexport class LinkComputer {\n",
 "new": "\treturn _classifier;\n}\n\nlet _wideBrackets: Map<number, number> | null = null;\n/**\n * Maps the opening non-ASCII brackets and quotes to their closing counterpart.\n */\nfunction getWideBrackets(): Map<number, number> {\n\tif (_wideBrackets === null) {\n\t\t_wideBrackets = new Map<number, number>();\n\n\t\tconst WIDE_BRACKET_PAIRS = '‘’“”〈〉《》「」『』【】〔〕（）［］｛｝｢｣';\n\t\tfor (let i = 0; i < WIDE_BRACKET_PAIRS.length; i += 2) {\n\t\t\t_wideBrackets.set(WIDE_BRACKET_PAIRS.charCodeAt(i), WIDE_BRACKET_PAIRS.charCodeAt(i + 1));\n\t\t}\n\t}\n\treturn _wideBrackets;\n}\n\nexport class LinkComputer {\n\n\t/**\n\t * Returns the index of the character closing the non-ASCII bracket at `openIndex`, or -1 if there\n\t * is no such bracket at `openIndex` or if a link would terminate before reaching its closing character.\n\t */\n\tprivate static _findClosingWideBracket(classifier: CharacterClassifier<CharacterClass>, line: string, openIndex: number): number {\n\t\tconst wideBrackets = getWideBrackets();\n\t\tconst expectedClosing: number[] = [];\n\t\tfor (let i = openIndex; i < line.length; i++) {\n\t\t\tconst chCode = line.charCodeAt(i);\n\t\t\tconst closingChCode = wideBrackets.get(chCode);\n\t\t\tif (closingChCode !== undefined) {\n\t\t\t\texpectedClosing.push(closingChCode);\n\t\t\t} else if (expectedClosing.length > 0 && chCode === expectedClosing[expectedClosing.length - 1]) {\n\t\t\t\texpectedClosing.pop();\n\t\t\t} else if (classifier.get(chCode) === CharacterClass.ForceTermination) {\n\t\t\t\treturn -1;\n\t\t\t}\n\t\t\tif (expectedClosing.length === 0) {\n\t\t\t\treturn (i > openIndex ? i : -1);\n\t\t\t}\n\t\t}\n\t\treturn -1;\n\t}\n"
}
~~~

**Result 11**

~~~
Edited /testbed/src/vs/editor/common/modes/linkComputer.ts (1 replacement(s)).
~~~

#### 12. bash

~~~
cd /testbed; grep -n "public static computeLinks" -A35 src/vs/editor/common/modes/linkComputer.ts; grep -n "resetStateMachine) {" -A12 src/vs/editor/common/modes/linkComputer.ts
~~~

**Result 12**

~~~
exit code 0, 0.2s
252:	public static computeLinks(model: ILinkComputerTarget, stateMachine: StateMachine = getStateMachine()): ILink[] {
253-		const classifier = getClassifier();
254-
255-		let result: ILink[] = [];
256-		for (let i = 1, lineCount = model.getLineCount(); i <= lineCount; i++) {
257-			const line = model.getLineContent(i);
258-			const len = line.length;
259-
260-			let j = 0;
261-			let linkBeginIndex = 0;
262-			let linkBeginChCode = 0;
263-			let state = State.Start;
264-			let hasOpenParens = false;
265-			let hasOpenSquareBracket = false;
266-			let inSquareBrackets = false;
267-			let hasOpenCurlyBracket = false;
268-
269-			while (j < len) {
270-
271-				let resetStateMachine = false;
272-				const chCode = line.charCodeAt(j);
273-
274-				if (state === State.Accept) {
275-					let chClass: CharacterClass;
276-					switch (chCode) {
277-						case CharCode.OpenParen:
278-							hasOpenParens = true;
279-							chClass = CharacterClass.None;
280-							break;
281-						case CharCode.CloseParen:
282-							chClass = (hasOpenParens ? CharacterClass.None : CharacterClass.ForceTermination);
283-							break;
284-						case CharCode.OpenSquareBracket:
285-							inSquareBrackets = true;
286-							hasOpenSquareBracket = true;
287-							chClass = CharacterClass.None;
355:				if (resetStateMachine) {
356-					state = State.Start;
357-					hasOpenParens = false;
358-					hasOpenSquareBracket = false;
359-					hasOpenCurlyBracket = false;
360-
361-					// Record where the link started
362-					linkBeginIndex = j + 1;
363-					linkBeginChCode = chCode;
364-				}
365-
366-				j++;
367-			}

~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/modes/linkComputer.ts",
 "old": "\t\t\tlet hasOpenCurlyBracket = false;\n\n\t\t\twhile (j < len) {",
 "new": "\t\t\tlet hasOpenCurlyBracket = false;\n\t\t\tlet wideBracketEndIndex = -1;\n\n\t\t\twhile (j < len) {"
}
~~~

**Result 13**

~~~
Edited /testbed/src/vs/editor/common/modes/linkComputer.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/modes/linkComputer.ts",
 "old": "\t\t\t\t\t\tdefault:\n\t\t\t\t\t\t\tchClass = classifier.get(chCode);\n\t\t\t\t\t}\n",
 "new": "\t\t\t\t\t\tdefault:\n\t\t\t\t\t\t\tchClass = classifier.get(chCode);\n\t\t\t\t\t\t\tif (chClass === CharacterClass.ForceTermination) {\n\t\t\t\t\t\t\t\t// Non-ASCII brackets and quotes are allowed inside links if they come in pairs, e.g. 【...】\n\t\t\t\t\t\t\t\tif (j > wideBracketEndIndex) {\n\t\t\t\t\t\t\t\t\twideBracketEndIndex = LinkComputer._findClosingWideBracket(classifier, line, j);\n\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t\tif (j <= wideBracketEndIndex) {\n\t\t\t\t\t\t\t\t\tchClass = CharacterClass.None;\n\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t}\n\t\t\t\t\t}\n"
}
~~~

**Result 14**

~~~
Edited /testbed/src/vs/editor/common/modes/linkComputer.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/modes/linkComputer.ts",
 "old": "\t\t\t\t\thasOpenCurlyBracket = false;\n\n\t\t\t\t\t// Record",
 "new": "\t\t\t\t\thasOpenCurlyBracket = false;\n\t\t\t\t\twideBracketEndIndex = -1;\n\n\t\t\t\t\t// Record"
}
~~~

**Result 15**

~~~
Edited /testbed/src/vs/editor/common/modes/linkComputer.ts (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "bash /tmp/lc/run.sh 2>&1 | tail -60; cd /testbed; node_modules/.bin/eslint src/vs/editor/common/modes/linkComputer.ts src/vs/editor/test/common/modes/linkComputer.test.ts 2>&1 | tail; git status --short; git diff src/vs/editor/common",
 "timeout_s": 600
}
~~~

**Result 16**

~~~
exit code 0, 21.5s
node_modules/@types/wicg-file-system-access/index.d.ts(117,13): error TS2583: Cannot find name 'AsyncIterableIterator'. Do you need to change your target library? Try changing the 'lib' compiler option to 'es2018' or later.
node_modules/@types/wicg-file-system-access/index.d.ts(118,15): error TS2583: Cannot find name 'AsyncIterableIterator'. Do you need to change your target library? Try changing the 'lib' compiler option to 'es2018' or later.
node_modules/@types/wicg-file-system-access/index.d.ts(119,16): error TS2583: Cannot find name 'AsyncIterableIterator'. Do you need to change your target library? Try changing the 'lib' compiler option to 'es2018' or later.
node_modules/@types/wicg-file-system-access/index.d.ts(120,5): error TS1166: A computed property name in a class property declaration must have a simple literal type or a 'unique symbol' type.
node_modules/@types/wicg-file-system-access/index.d.ts(120,13): error TS2339: Property 'asyncIterator' does not exist on type 'SymbolConstructor'.
src/vs/editor/test/common/modes/linkComputer.test.ts(5,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
tsc exit 2


  Editor Modes - Link Computer
    ✓ Null model
    ✓ Parsing
    ✓ issue #7855
    ✓ issue #62278: "Ctrl + click to follow link" for IPv6 URLs
    ✓ issue #70254: bold links dont open in markdown file using editor mode with ctrl + click
    ✓ issue #86358: URL wrong recognition pattern
    ✓ issue #67022: Space as end of hyperlink isn't always good idea
    ✓ issue #100353: Link detection stops at ＆(double-byte)
    ✓ issue #121438: Link detection stops at 【...】
    ✓ issue #121438: Link detection stops at other full width brackets and quotes
    ✓ issue #121438: nested full width brackets


  11 passing (16ms)

  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-no-unexternalized-strings' was not found    code-no-unexternalized-strings
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering
  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns

✖ 14 problems (14 errors, 0 warnings)

 M src/vs/editor/common/modes/linkComputer.ts
 M src/vs/editor/test/common/modes/linkComputer.test.ts
diff --git a/src/vs/editor/common/modes/linkComputer.ts b/src/vs/editor/common/modes/linkComputer.ts
index c0ca979fb9b..beb2798f3da 100644
--- a/src/vs/editor/common/modes/linkComputer.ts
+++ b/src/vs/editor/common/modes/linkComputer.ts
@@ -167,8 +167,48 @@ function getClassifier(): CharacterClassifier<CharacterClass> {
    return _classifier;
 }

+let _wideBrackets: Map<number, number> | null = null;
+/**
+ * Maps the opening non-ASCII brackets and quotes to their closing counterpart.
+ */
+function getWideBrackets(): Map<number, number> {
+	if (_wideBrackets === null) {
+		_wideBrackets = new Map<number, number>();
+
+		const WIDE_BRACKET_PAIRS = '‘’“”〈〉《》「」『』【】〔〕（）［］｛｝｢｣';
+		for (let i = 0; i < WIDE_BRACKET_PAIRS.length; i += 2) {
+			_wideBrackets.set(WIDE_BRACKET_PAIRS.charCodeAt(i), WIDE_BRACKET_PAIRS.charCodeAt(i + 1));
+		}
+	}
+	return _wideBrackets;
+}
+
 export class LinkComputer {

+	/**
+	 * Returns the index of the character closing the non-ASCII bracket at `openIndex`, or -1 if there
+	 * is no such bracket at `openIndex` or if a link would terminate before reaching its closing character.
+	 */
+	private static _findClosingWideBracket(classifier: CharacterClassifier<CharacterClass>, line: string, openIndex: number): number {
+		const wideBrackets = getWideBrackets();
+		const expectedClosing: number[] = [];
+		for (let i = openIndex; i < line.length; i++) {
+			const chCode = line.charCodeAt(i);
+			const closingChCode = wideBrackets.get(chCode);
+			if (closingChCode !== undefined) {
+				expectedClosing.push(closingChCode);
+			} else if (expectedClosing.length > 0 && chCode === expectedClosing[expectedClosing.length - 1]) {
+				expectedClosing.pop();
+			} else if (classifier.get(chCode) === CharacterClass.ForceTermination) {
+				return -1;
+			}
+			if (expectedClosing.length === 0) {
+				return (i > openIndex ? i : -1);
+			}
+		}
+		return -1;
+	}
+
    private static _createLink(classifier: CharacterClassifier<CharacterClass>, line: string, lineNumber: number, linkBeginIndex: number, linkEndIndex: number): ILink {
        // Do not allow to end link in certain characters...
        let lastIncludedCharIndex = linkEndIndex - 1;
@@ -225,6 +265,7 @@ export class LinkComputer {
            let hasOpenSquareBracket = false;
            let inSquareBrackets = false;
            let hasOpenCurlyBracket = false;
+			let wideBracketEndIndex = -1;

            while (j < len) {

@@ -281,6 +322,15 @@ export class LinkComputer {
                            break;
                        default:
                            chClass = classifier.get(chCode);
+							if (chClass === CharacterClass.ForceTermination) {
+								// Non-ASCII brackets and quotes are allowed inside links if they come in pairs, e.g. 【...】
+								if (j > wideBracketEndIndex) {
+									wideBracketEndIndex = LinkComputer._findClosingWideBracket(classifier, line, j);
+								}
+								if (j <= wideBracketEndIndex) {
+									chClass = CharacterClass.None;
+								}
+							}
                    }

                    // Check if character terminates link
@@ -317,6 +367,7 @@ export class LinkComputer {
                    hasOpenParens = false;
                    hasOpenSquareBracket = false;
                    hasOpenCurlyBracket = false;
+					wideBracketEndIndex = -1;

                    // Record where the link started
                    linkBeginIndex = j + 1;

~~~

**Assistant**

~~~
VS Code now recognises the whole of `https://zh.wikipedia.org/wiki/【我推的孩子】` as one link. The fix is in `src/vs/editor/common/modes/linkComputer.ts`; no public types or `.d.ts` files needed to change.

**Cause:** the link detector treated `【`, `】` and similar full-width brackets and quotes as characters that always end a URL.

**Fix:** a matched pair inside a URL now counts as part of it, as already happens with `(…)`, `[…]` and `{…}`. This covers `‘’ “” 〈〉 《》 「」 『』 【】 〔〕 （） ［］ ｛｝ ｢｣`, including nested pairs. These cases behave as before:
- **Pair around a URL:** in `【http://foo.bar】`, the brackets still stay out of the link.
- **Unmatched bracket:** it still ends the link, including when a space or `。` comes before the closing one.

**Side effect:** text in full-width brackets written directly after a URL with no space, such as `http://foo.bar（说明）`, is now included in the link. ASCII parentheses already do this. If you'd rather limit the change, remove pairs from `WIDE_BRACKET_PAIRS`.

**Tests:** I added cases to `linkComputer.test.ts` for the issue's two URLs, every bracket pair, and nesting. The bracket cases failed before the fix, and all 11 tests in the file pass now.

**Not fully checked:**
- **Terminal:** it uses the same link detector, so it should pick up the fix, but I didn't run its tests.
- **Type-check:** my temporary single-file setup reported no errors in `linkComputer.ts`. It did report errors about missing type definitions for `assert` and in the third-party `wicg-file-system-access` types.
- **ESLint:** it gave no useful result, because the repo's custom rules weren't loaded in my run.
~~~

Session completed.
