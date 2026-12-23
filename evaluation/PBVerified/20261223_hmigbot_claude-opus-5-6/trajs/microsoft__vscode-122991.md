# microsoft__vscode-122991

Local evaluation result: resolved.

Submitted patch SHA-256: `807a1e0464abbaa7106a02088714a0e7bbb704d4727166f1660c311f13ade520`

## Interrupted work before a clean restart

Discarded at a service interruption, before scoring. No patch from this workspace was selected.

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rniE "emoji|grapheme|getLeftDeleteOffset|prevCharLength|nextCharLength" src/vs --include=*.ts -l | head -50; cat src/vs/editor/common/controller/cursorDeleteOperations.ts; cat src/vs/editor/common/controller/cursorMoveOperations.ts | head -120
~~~

#### 2. bash

~~~
cd /testbed; grep -n "export function\|^class\|^export class\|^export const" src/vs/base/common/strings.ts; ls test/unit out 2>/dev/null | head -30; grep -n '"test\|"compile\|mocha' package.json; grep -rniE "emoji|grapheme|surrogate" src/vs/editor/test src/vs/base/test --include=*.ts | cut -c1-200 | head -50
~~~

**Result 1**

~~~
exit code 0, 1.5s
b023cacd25 push a workaround for #122990
5f697ad80d hot exit - turn progress on shutdown to a modal dialog (#122774)
8b2f0222be Make state service async (#122977)
src/vs/editor/browser/viewParts/viewCursors/viewCursor.ts
src/vs/editor/browser/controller/textAreaHandler.ts
src/vs/editor/browser/controller/textAreaState.ts
src/vs/editor/browser/controller/textAreaInput.ts
src/vs/editor/common/controller/cursor.ts
src/vs/editor/common/controller/cursorCommon.ts
src/vs/editor/common/controller/cursorMoveOperations.ts
src/vs/editor/test/browser/controller/cursor.test.ts
src/vs/editor/test/browser/controller/textAreaState.test.ts
src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts
src/vs/editor/test/common/model/textModelSearch.test.ts
src/vs/editor/test/common/model/model.test.ts
src/vs/base/common/strings.ts
src/vs/base/common/charCode.ts
src/vs/base/common/filters.ts
src/vs/base/test/common/strings.test.ts
src/vs/base/test/common/filters.test.ts
src/vs/workbench/services/untitled/common/untitledTextEditorModel.ts
src/vs/workbench/services/textfile/test/node/encoding/encoding.test.ts
src/vs/workbench/contrib/snippets/test/browser/snippetsService.test.ts
src/vs/workbench/contrib/terminal/common/terminalConfiguration.ts
src/vs/workbench/contrib/terminal/test/browser/links/terminalLinkHelpers.test.ts
src/vs/workbench/test/browser/api/extHostDocumentData.test.perf-data.ts
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as strings from 'vs/base/common/strings';
import { ReplaceCommand } from 'vs/editor/common/commands/replaceCommand';
import { EditorAutoClosingEditStrategy, EditorAutoClosingStrategy } from 'vs/editor/common/config/editorOptions';
import { CursorColumns, CursorConfiguration, EditOperationResult, EditOperationType, ICursorSimpleModel, isQuote } from 'vs/editor/common/controller/cursorCommon';
import { MoveOperations } from 'vs/editor/common/controller/cursorMoveOperations';
import { Range } from 'vs/editor/common/core/range';
import { Selection } from 'vs/editor/common/core/selection';
import { ICommand } from 'vs/editor/common/editorCommon';
import { StandardAutoClosingPairConditional } from 'vs/editor/common/modes/languageConfiguration';
import { Position } from 'vs/editor/common/core/position';

export class DeleteOperations {

	public static deleteRight(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ICursorSimpleModel, selections: Selection[]): [boolean, Array<ICommand | null>] {
		let commands: Array<ICommand | null> = [];
		let shouldPushStackElementBefore = (prevEditOperationType !== EditOperationType.DeletingRight);
		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];

			let deleteSelection: Range = selection;

			if (deleteSelection.isEmpty()) {
				let position = selection.getPosition();
				let rightOfPosition = MoveOperations.right(config, model, position.lineNumber, position.column);
				deleteSelection = new Range(
					rightOfPosition.lineNumber,
					rightOfPosition.column,
					position.lineNumber,
					position.column
				);
			}

			if (deleteSelection.isEmpty()) {
				// Probably at end of file => ignore
				commands[i] = null;
				continue;
			}

			if (deleteSelection.startLineNumber !== deleteSelection.endLineNumber) {
				shouldPushStackElementBefore = true;
			}

			commands[i] = new ReplaceCommand(deleteSelection, '');
		}
		return [shouldPushStackElementBefore, commands];
	}

	public static isAutoClosingPairDelete(
		autoClosingDelete: EditorAutoClosingEditStrategy,
		autoClosingBrackets: EditorAutoClosingStrategy,
		autoClosingQuotes: EditorAutoClosingStrategy,
		autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>,
		model: ICursorSimpleModel,
		selections: Selection[],
		autoClosedCharacters: Range[]
	): boolean {
		if (autoClosingBrackets === 'never' && autoClosingQuotes === 'never') {
			return false;
		}
		if (autoClosingDelete === 'never') {
			return false;
		}

		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];
			const position = selection.getPosition();

			if (!selection.isEmpty()) {
				return false;
			}

			const lineText = model.getLineContent(position.lineNumber);
			if (position.column < 2 || position.column >= lineText.length + 1) {
				return false;
			}
			const character = lineText.charAt(position.column - 2);

			const autoClosingPairCandidates = autoClosingPairsOpen.get(character);
			if (!autoClosingPairCandidates) {
				return false;
			}

			if (isQuote(character)) {
				if (autoClosingQuotes === 'never') {
					return false;
				}
			} else {
				if (autoClosingBrackets === 'never') {
					return false;
				}
			}

			const afterCharacter = lineText.charAt(position.column - 1);

			let foundAutoClosingPair = false;
			for (const autoClosingPairCandidate of autoClosingPairCandidates) {
				if (autoClosingPairCandidate.open === character && autoClosingPairCandidate.close === afterCharacter) {
					foundAutoClosingPair = true;
				}
			}
			if (!foundAutoClosingPair) {
				return false;
			}

			// Must delete the pair only if it was automatically inserted by the editor
			if (autoClosingDelete === 'auto') {
				let found = false;
				for (let j = 0, lenJ = autoClosedCharacters.length; j < lenJ; j++) {
					const autoClosedCharacter = autoClosedCharacters[j];
					if (position.lineNumber === autoClosedCharacter.startLineNumber && position.column === autoClosedCharacter.startColumn) {
						found = true;
						break;
					}
				}
				if (!found) {
					return false;
				}
			}
		}

		return true;
	}

	private static _runAutoClosingPairDelete(config: CursorConfiguration, model: IC
...[1072 characters omitted]...
pe.DeletingLeft);
		for (let i = 0, len = selections.length; i < len; i++) {
			let deleteRange = DeleteOperations.getDeleteRange(selections[i], model, config);

			// Ignore empty delete ranges, as they have no effect
			// They happen if the cursor is at the beginning of the file.
			if (deleteRange.isEmpty()) {
				commands[i] = null;
				continue;
			}

			if (deleteRange.startLineNumber !== deleteRange.endLineNumber) {
				shouldPushStackElementBefore = true;
			}

			commands[i] = new ReplaceCommand(deleteRange, '');
		}
		return [shouldPushStackElementBefore, commands];

	}

	private static getDeleteRange(selection: Selection, model: ICursorSimpleModel, config: CursorConfiguration,): Range {
		if (!selection.isEmpty()) {
			return selection;
		}

		const position = selection.getPosition();

		// Unintend when using tab stops and cursor is within indentation
		if (config.useTabStops && position.column > 1) {
			const lineContent = model.getLineContent(position.lineNumber);

			const firstNonWhitespaceIndex = strings.firstNonWhitespaceIndex(lineContent);
			const lastIndentationColumn = (
				firstNonWhitespaceIndex === -1
					? /* entire string is whitespace */ lineContent.length + 1
					: firstNonWhitespaceIndex + 1
			);

			if (position.column <= lastIndentationColumn) {
				const fromVisibleColumn = CursorColumns.visibleColumnFromColumn2(config, model, position);
				const toVisibleColumn = CursorColumns.prevIndentTabStop(fromVisibleColumn, config.indentSize);
				const toColumn = CursorColumns.columnFromVisibleColumn2(config, model, position.lineNumber, toVisibleColumn);
				return new Range(position.lineNumber, toColumn, position.lineNumber, position.column);
			}
		}

		return Range.fromPositions(DeleteOperations.decreasePositionInModelBy1Column(position, model) || position, position);
	}

	private static decreasePositionInModelBy1Column(position: Position, model: ICursorSimpleModel): Position | undefined {
		if (position.column > 1) {
			return position.delta(0, -1);
		} else if (position.lineNumber > 1) {
			const newLine = position.lineNumber - 1;
			return new Position(newLine, model.getLineMaxColumn(newLine));
		} else {
			return undefined;
		}
	}

	public static cut(config: CursorConfiguration, model: ICursorSimpleModel, selections: Selection[]): EditOperationResult {
		let commands: Array<ICommand | null> = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];

			if (selection.isEmpty()) {
				if (config.emptySelectionClipboard) {
					// This is a full line cut

					let position = selection.getPosition();

					let startLineNumber: number,
						startColumn: number,
						endLineNumber: number,
						endColumn: number;

					if (position.lineNumber < model.getLineCount()) {
						// Cutting a line in the middle of the model
						startLineNumber = position.lineNumber;
						startColumn = 1;
						endLineNumber = position.lineNumber + 1;
						endColumn = 1;
					} else if (position.lineNumber > 1) {
						// Cutting the last line & there are more than 1 lines in the model
						startLineNumber = position.lineNumber - 1;
						startColumn = model.getLineMaxColumn(position.lineNumber - 1);
						endLineNumber = position.lineNumber;
						endColumn = model.getLineMaxColumn(position.lineNumber);
					} else {
						// Cutting the single line that the model contains
						startLineNumber = position.lineNumber;
						startColumn = 1;
						endLineNumber = position.lineNumber;
						endColumn = model.getLineMaxColumn(position.lineNumber);
					}

					let deleteSelection = new Range(
						startLineNumber,
						startColumn,
						endLineNumber,
						endColumn
					);

					if (!deleteSelection.isEmpty()) {
						commands[i] = new ReplaceCommand(deleteSelection, '');
					} else {
						commands[i] = null;
					}
				} else {
					// Cannot cut empty selection
					commands[i] = null;
				}
			} else {
				commands[i] = new ReplaceCommand(selection, '');
			}
		}
		return new EditOperationResult(EditOperationType.Other, commands, {
			shouldPushStackElementBefore: true,
			shouldPushStackElementAfter: true
		});
	}
}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { CursorColumns, CursorConfiguration, ICursorSimpleModel, SingleCursorState } from 'vs/editor/common/controller/cursorCommon';
import { Position } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import * as strings from 'vs/base/common/strings';
import { Constants } from 'vs/base/common/uint';
import { AtomicTabMoveOperations, Direction } from 'vs/editor/common/controller/cursorAtomicMoveOperations';

export class CursorPosition {
	_cursorPositionBrand: void;

	public readonly lineNumber: number;
	public readonly column: number;
	public readonly leftoverVisibleColumns: number;

	constructor(lineNumber: number, column: number, leftoverVisibleColumns: number) {
		this.lineNumber = lineNumber;
		this.column = column;
		this.leftoverVisibleColumns = leftoverVisibleColumns;
	}
}

export class MoveOperations {

	public static leftPosition(model: ICursorSimpleModel, lineNumber: number, column: number): Position {
		if (column > model.getLineMinColumn(lineNumber)) {
			column = column - strings.prevCharLength(model.getLineContent(lineNumber), column - 1);
		} else if (lineNumber > 1) {
			lineNumber = lineNumber - 1;
			column = model.getLineMaxColumn(lineNumber);
		}
		return new Position(lineNumber, column);
	}

	public static leftPositionAtomicSoftTabs(model: ICursorSimpleModel, lineNumber: number, column: number, tabSize: number): Position {
		const minColumn = model.getLineMinColumn(lineNumber);
		const lineContent = model.getLineContent(lineNumber);
		const newPosition = AtomicTabMoveOperations.atomicPosition(lineContent, column - 1, tabSize, Direction.Left);
		if (newPosition === -1 || newPosition + 1 < minColumn) {
			return this.leftPosition(model, lineNumber, column);
		}
		return new Position(lineNumber, newPosition + 1);
	}

	public static left(config: CursorConfiguration, model: ICursorSimpleModel, lineNumber: number, column: number): CursorPosition {
		const pos = config.stickyTabStops
			? MoveOperations.leftPositionAtomicSoftTabs(model, lineNumber, column, config.tabSize)
			: MoveOperations.leftPosition(model, lineNumber, column);
		return new CursorPosition(pos.lineNumber, pos.column, 0);
	}

	public static moveLeft(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, inSelectionMode: boolean, noOfColumns: number): SingleCursorState {
		let lineNumber: number,
			column: number;

		if (cursor.hasSelection() && !inSelectionMode) {
			// If we are in selection mode, move left without selection cancels selection and puts cursor at the beginning of the selection
			lineNumber = cursor.selection.startLineNumber;
			column = cursor.selection.startColumn;
		} else {
			let r = MoveOperations.left(config, model, cursor.position.lineNumber, cursor.position.column - (noOfColumns - 1));
			lineNumber = r.lineNumber;
			column = r.column;
		}

		return cursor.move(inSelectionMode, lineNumber, column, 0);
	}

	public static rightPosition(model: ICursorSimpleModel, lineNumber: number, column: number): Position {
		if (column < model.getLineMaxColumn(lineNumber)) {
			column = column + strings.nextCharLength(model.getLineContent(lineNumber), column - 1);
		} else if (lineNumber < model.getLineCount()) {
			lineNumber = lineNumber + 1;
			column = model.getLineMinColumn(lineNumber);
		}
		return new Position(lineNumber, column);
	}

	public static rightPositionAtomicSoftTabs(model: ICursorSimpleModel, lineNumber: number, column: number, tabSize: number, indentSize: number): Position {
		const lineContent = model.getLineContent(lineNumber);
		const newPosition = AtomicTabMoveOperations.atomicPosition(lineContent, column - 1, tabSize, Direction.Right);
		if (newPosition === -1) {
			return this.rightPosition(model, lineNumber, column);
		}
		return new Position(lineNumber, newPosition + 1);
	}

	public static right(config: CursorConfiguration, model: ICursorSimpleModel, lineNumber: number, column: number): CursorPosition {
		const pos = config.stickyTabStops
			? MoveOperations.rightPositionAtomicSoftTabs(model, lineNumber, column, config.tabSize, config.indentSize)
			: MoveOperations.rightPosition(model, lineNumber, column);
		return new CursorPosition(pos.lineNumber, pos.column, 0);
	}

	public static moveRight(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, inSelectionMode: boolean, noOfColumns: number): SingleCursorState {
		let lineNumber: number,
			column: number;

		if (cursor.hasSelection() && !inSelectionMode) {
			// If we are in selection mode, move right without selection cancels selection and puts cursor at the end of the selection
			lineNumber = cursor.selection.endLineNumber;
			column = cursor.selection.endColumn;
		} else {
			let r = MoveOperations.right(config, model, cursor.position.lineNumber, cursor.position.column + (noOfColumns - 1));
			lineNumber = r.lineNumber;
			column = r.column;
		}

		return cursor.move(inSelectionMode, lineNumber, column, 0);
	}

	public static down(config: CursorConfiguration, model: ICursorSimpleModel, lineNumber: number, column: number, leftoverVisibleColumns: number, count: number, allowMoveOnLastLine: boolean): CursorPosition {
		const currentVisibleColumn = CursorColumns.visibleColumnFromColumn(model.getLineContent(lineNumber), column, config.tabSize) + leftoverVisibleColumns;
		const lineCount = model.getLineCount();
		const wasOnLastPosition = (lineNumber === lineCount && column === model.getLineMaxColumn(lineNumber));


~~~

**Result 2**

~~~
exit code 0, 0.3s
9:export function isFalsyOrWhitespace(str: string | undefined): boolean {
24:export function format(value: string, ...args: any[]): string {
40:export function escape(html: string): string {
54:export function escapeRegExpCharacters(value: string): string {
61:export function count(value: string, character: string): number {
72:export function truncate(value: string, maxLength: number, suffix = '…'): string {
85:export function trim(haystack: string, needle: string = ' '): string {
95:export function ltrim(haystack: string, needle: string): string {
118:export function rtrim(haystack: string, needle: string): string {
147:export function convertSimple2RegExpPattern(pattern: string): string {
151:export function stripWildcards(pattern: string): string {
163:export function createRegExp(searchString: string, isRegex: boolean, options: RegExpOptions = {}): RegExp {
195:export function regExpLeadsToEndlessLoop(regexp: RegExp): boolean {
208:export function regExpContainsBackreference(regexpValue: string): boolean {
212:export function regExpFlags(regexp: RegExp): string {
219:export function splitLines(str: string): string[] {
227:export function firstNonWhitespaceIndex(str: string): number {
241:export function getLeadingWhitespace(str: string, start: number = 0, end: number = str.length): string {
255:export function lastNonWhitespaceIndex(str: string, startIndex: number = str.length - 1): number {
265:export function compare(a: string, b: string): number {
275:export function compareSubstring(a: string, b: string, aStart: number = 0, aEnd: number = a.length, bStart: number = 0, bEnd: number = b.length): number {
295:export function compareIgnoreCase(a: string, b: string): number {
299:export function compareSubstringIgnoreCase(a: string, b: string, aStart: number = 0, aEnd: number = a.length, bStart: number = 0, bEnd: number = b.length): number {
340:export function isLowerAsciiLetter(code: number): boolean {
344:export function isUpperAsciiLetter(code: number): boolean {
352:export function equalsIgnoreCase(a: string, b: string): boolean {
384:export function startsWithIgnoreCase(str: string, candidate: string): boolean {
396:export function commonPrefixLength(a: string, b: string): number {
413:export function commonSuffixLength(a: string, b: string): number {
433:export function isHighSurrogate(charCode: number): boolean {
440:export function isLowSurrogate(charCode: number): boolean {
447:export function computeCodePoint(highSurrogate: number, lowSurrogate: number): number {
454:export function getNextCodePoint(str: string, len: number, offset: number): number {
479:export function nextCharLength(str: string, offset: number): number {
501:export function prevCharLength(str: string, offset: number): number {
559:export function getCharContainingOffset(str: string, offset: number): [number, number] {
570:export function encodeUTF8(str: string): Uint8Array {
625:export function decodeUTF8(buffer: Uint8Array): string {
687:export function containsRTL(str: string): boolean {
696:export function containsEmoji(str: string): boolean {
704:export function isBasicASCII(str: string): boolean {
708:export const UNUSUAL_LINE_TERMINATORS = /[\u2028\u2029]/; // LINE SEPARATOR (LS) or PARAGRAPH SEPARATOR (PS)
712:export function containsUnusualLineTerminators(str: string): boolean {
716:export function containsFullWidthCharacter(str: string): boolean {
725:export function isFullWidthCharacter(charCode: number): boolean {
776:export function isEmojiImprecise(x: number): boolean {
790:export function lcut(text: string, n: number) {
815:export function removeAnsiEscapeCodes(str: string): string {
827:export const UTF8_BOM_CHARACTER = String.fromCharCode(CharCode.UTF8_BOM);
829:export function startsWithUTF8BOM(str: string): boolean {
833:export function stripUTF8BOM(str: string): string {
841:export function fuzzyContains(target: string, query: string): boolean {
869:export function containsUppercaseCharacter(target: string, ignoreEscapedChars = false): boolean {
881:export function uppercaseFirstLetter(str: string): string {
885:export function getNLines(str: string, n = 1): string {
910:export function singleLetterHash(n: number): string {
924:export function getGraphemeBreakType(codePoint: number): GraphemeBreakType {
929:export function breakBetweenGraphemeBreakType(breakTypeA: GraphemeBreakType, breakTypeB: GraphemeBreakType): boolean {
1009:export const enum GraphemeBreakType {
1027:class GraphemeBreakTree {
test/unit:
README.md
assert.js
browser
coverage.js
electron
fullJsonStreamReporter.js
node
12:    "test": "mocha",
13:    "test-browser": "node test/unit/browser/index.js",
16:    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
33:    "mocha": "mocha test/unit/node/all.js --delay",
49:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
53:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
54:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
107:    "@types/mocha": "^8.2.0",
176:    "mocha": "^8.2.1",
177:    "mocha-junit-reporter": "^2.0.0",
178:    "mocha-multi-reporters": "^1.5.1",
src/vs/editor/test/browser/controller/cursor.test.ts:256:	test('move left with surrogate pair', () => {
src/vs/editor/test/browser/controller/cursor.test.ts:303:	test('move right with surrogate pair', () => {
src/vs/editor/test/browser/controller/cursor.test.ts:879:	test('grapheme breaking', () => {
src/vs/editor/test/browser/controller/cursor.test.ts:1916:	test('issue #12950: Cannot Double Click To Insert Emoji Using OSX Emoji Panel', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:126:	function testDeduceInput(prevState: TextAreaState | null, value: string, selectionStart: number, selectionEnd: number, couldBeEmojiInpu
src/vs/editor/test/browser/controller/textAreaState.test.ts:135:		let actual = TextAreaState.deduceInput(prevState, newState, couldBeEmojiInput);
src/vs/editor/test/browser/controller/textAreaState.test.ts:437:	test('issue #4271 (example 1) - When inserting an emoji on OSX, it is placed two spaces left of the cursor', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:438:		// The OSX emoji inserter inserts emojis at random positions in the text, unrelated to where the cursor is.
src/vs/editor/test/browser/controller/textAreaState.test.ts:467:	test('issue #4271 (example 2) - When inserting an emoji on OSX, it is placed two spaces left of the cursor', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:468:		// The OSX emoji inserter inserts emojis at random positions in the text, unrelated to where the cursor is.
src/vs/editor/test/browser/controller/textAreaState.test.ts:481:	test('issue #4271 (example 3) - When inserting an emoji on OSX, it is placed two spaces left of the cursor', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:482:		// The OSX emoji inserter inserts emojis at random positions in the text, unrelated to where the cursor is.
src/vs/editor/test/browser/controller/textAreaState.test.ts:495:	// an example of an emoji missed by the regex but which has the FE0F variant 16 hint
src/vs/editor/test/browser/controller/textAreaState.test.ts:496:	test('issue #4271 (example 4) - When inserting an emoji on OSX, it is placed two spaces left of the cursor', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:497:		// The OSX emoji inserter inserts emojis at random positions in the text, unrelated to where the cursor is.
src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts:644:	test('issue #20624: Unaligned surrogate pairs are corrupted at multiples of 50 columns', () => {
src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts:1600:	test('issue #37208: Collapsing bullet point containing emoji in Markdown document results in [??] character', () => {
src/vs/editor/test/common/model/textModel.test.ts:692:	test('validatePosition around high-low surrogate pairs 1', () => {
src/vs/editor/test/common/model/textModel.test.ts:719:	test('validatePosition around high-low surrogate pairs 2', () => {
src/vs/editor/test/common/model/textModel.test.ts:765:	test('validateRange around high-low surrogate pairs 1', () => {
src/vs/editor/test/common/model/textModel.test.ts:793:	test('validateRange around high-low surrogate pairs 2', () => {
src/vs/editor/test/common/model/textModelSearch.test.ts:785:	test('issue #100134. Zero-length matches should properly step over surrogate pairs', () => {
src/vs/editor/test/common/model/textModelSearch.test.ts:786:		// 1[Laptop]1 - there shoud be no matches inside of [Laptop] emoji
src/vs/editor/test/common/model/textModelSearch.test.ts:796:		// 1[Hacker Cat]1 = 1[Cat Face][ZWJ][Laptop]1 - there shoud be matches between emoji and ZWJ
src/vs/editor/test/common/model/textModelSearch.test.ts:797:		// there shoud be no matches inside of [Cat Face] and [Laptop] emoji
src/vs/editor/test/common/model/editableTextModel.test.ts:118:	test('high-low surrogates 1', () => {
src/vs/editor/test/common/model/editableTextModel.test.ts:136:	test('high-low surrogates 2', () => {
src/vs/editor/test/common/model/editableTextModel.test.ts:154:	test('high-low surrogates 3', () => {
src/vs/editor/test/common/model/editableTextModel.test.ts:172:	test('high-low surrogates 4', () => {
src/vs/editor/test/common/model/model.test.ts:467:	test('issue #61296: VS code freezes when editing CSS file with emoji', () => {
src/vs/editor/test/common/viewModel/monospaceLineBreaksComputer.test.ts:272:	test('issue #75494: surrogate pairs', () => {
src/vs/editor/test/common/viewModel/monospaceLineBreaksComputer.test.ts:277:	test('issue #75494: surrogate pairs overrun 1', () => {
src/vs/editor/test/common/viewModel/monospaceLineBreaksComputer.test.ts:282:	test('issue #75494: surrogate pairs overrun 2', () => {
src/vs/base/test/common/strings.test.ts:200:	test('containsEmoji', () => {
src/vs/base/test/common/strings.test.ts:201:		assert.strictEqual(strings.containsEmoji('a'), false);
src/vs/base/test/common/strings.test.ts:202:		assert.strictEqual(strings.containsEmoji(''), false);
src/vs/base/test/common/strings.test.ts:203:		assert.strictEqual(strings.containsEmoji(strings.UTF8_BOM_CHARACTER + 'a'), false);
src/vs/base/test/common/strings.test.ts:204:		assert.strictEqual(strings.containsEmoji('hello world!'), false);
src/vs/base/test/common/strings.test.ts:205:		assert.strictEqual(strings.containsEmoji('هناك حقيقة مثبتة منذ زمن طويل'), false);
src/vs/base/test/common/strings.test.ts:206:		assert.strictEqual(strings.containsEmoji('זוהי עובדה מבוססת שדעתו'), false);
src/vs/base/test/common/strings.test.ts:208:		assert.strictEqual(strings.containsEmoji('a📚📚b'), true);
src/vs/base/test/common/strings.test.ts:209:		assert.strictEqual(strings.containsEmoji('1F600 # 😀 grinning face'), true);
src/vs/base/test/common/strings.test.ts:210:		assert.strictEqual(strings.containsEmoji('1F47E # 👾 alien monster'), true);
src/vs/base/test/common/strings.test.ts:211:		assert.strictEqual(strings.containsEmoji('1F467 1F3FD # 👧🏽 girl: medium skin tone'), true);
src/vs/base/test/common/strings.test.ts:212:		assert.strictEqual(strings.containsEmoji('26EA # ⛪ church'), true);
src/vs/base/test/common/strings.test.ts:213:		assert.strictEqual(strings.containsEmoji('231B # ⌛ hourglass'), true);
src/vs/base/test/common/strings.test.ts:214:		assert.strictEqual(strings.containsEmoji('2702 # ✂ scissors'), true);
src/vs/base/test/common/strings.test.ts:215:		assert.strictEqual(strings.containsEmoji('1F1F7 1F1F4  # 🇷🇴 Romania'), true);
src/vs/base/test/common/strings.test.ts:218:	test('issue #115221: isEmojiImprecise misses ⭐', () => {
src/vs/base/test/common/strings.test.ts:220:		assert.strictEqual(strings.isEmojiImprecise(codePoint), true);

~~~

#### 3. bash

~~~
cd /testbed; sed -n 425,570p src/vs/base/common/strings.ts; sed -n 690,790p src/vs/base/common/strings.ts; sed -n 915,1110p src/vs/base/common/strings.ts | cut -c1-300; git log --format='%h %ad %s' -S'decreasePositionInModelBy1Column' -- src/vs/editor | head; git log --format='%h %ad %s' -5 -- src/vs/editor/common/controller/cursorDeleteOperations.ts; ls out | head; ls
~~~

#### 4. bash

~~~
cd /testbed; sed -n 1,60p src/vs/editor/test/browser/controller/cursor.test.ts; sed -n 870,960p src/vs/editor/test/browser/controller/cursor.test.ts; grep -n "DeleteLeft\|deleteLeft" src/vs/editor/test/browser/controller/cursor.test.ts; grep -n "test(\|^import" src/vs/base/test/common/strings.test.ts; tail -60 src/vs/base/test/common/strings.test.ts; grep -rn "#122914\|122914" src/vs | head; cat test/unit/node/all.js | head -60; grep -rnE "deleteLeft|DeleteOperations\.|prevCharLength|nextCharLength|getCharContainingOffset|breakBetweenGrapheme" src/vs --include=*.ts | grep -v "/test/" | cut -c1-220
~~~

**Result 3**

~~~
exit code 0, 5.2s
	}

	return len;
}

/**
 * See http://en.wikipedia.org/wiki/Surrogate_pair
 */
export function isHighSurrogate(charCode: number): boolean {
	return (0xD800 <= charCode && charCode <= 0xDBFF);
}

/**
 * See http://en.wikipedia.org/wiki/Surrogate_pair
 */
export function isLowSurrogate(charCode: number): boolean {
	return (0xDC00 <= charCode && charCode <= 0xDFFF);
}

/**
 * See http://en.wikipedia.org/wiki/Surrogate_pair
 */
export function computeCodePoint(highSurrogate: number, lowSurrogate: number): number {
	return ((highSurrogate - 0xD800) << 10) + (lowSurrogate - 0xDC00) + 0x10000;
}

/**
 * get the code point that begins at offset `offset`
 */
export function getNextCodePoint(str: string, len: number, offset: number): number {
	const charCode = str.charCodeAt(offset);
	if (isHighSurrogate(charCode) && offset + 1 < len) {
		const nextCharCode = str.charCodeAt(offset + 1);
		if (isLowSurrogate(nextCharCode)) {
			return computeCodePoint(charCode, nextCharCode);
		}
	}
	return charCode;
}

/**
 * get the code point that ends right before offset `offset`
 */
function getPrevCodePoint(str: string, offset: number): number {
	const charCode = str.charCodeAt(offset - 1);
	if (isLowSurrogate(charCode) && offset > 1) {
		const prevCharCode = str.charCodeAt(offset - 2);
		if (isHighSurrogate(prevCharCode)) {
			return computeCodePoint(prevCharCode, charCode);
		}
	}
	return charCode;
}

export function nextCharLength(str: string, offset: number): number {
	const graphemeBreakTree = GraphemeBreakTree.getInstance();
	const initialOffset = offset;
	const len = str.length;

	const initialCodePoint = getNextCodePoint(str, len, offset);
	offset += (initialCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);

	let graphemeBreakType = graphemeBreakTree.getGraphemeBreakType(initialCodePoint);
	while (offset < len) {
		const nextCodePoint = getNextCodePoint(str, len, offset);
		const nextGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(nextCodePoint);
		if (breakBetweenGraphemeBreakType(graphemeBreakType, nextGraphemeBreakType)) {
			break;
		}
		offset += (nextCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
		graphemeBreakType = nextGraphemeBreakType;
	}

	return (offset - initialOffset);
}

export function prevCharLength(str: string, offset: number): number {
	const graphemeBreakTree = GraphemeBreakTree.getInstance();
	const initialOffset = offset;

	const initialCodePoint = getPrevCodePoint(str, offset);
	offset -= (initialCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);

	let graphemeBreakType = graphemeBreakTree.getGraphemeBreakType(initialCodePoint);
	while (offset > 0) {
		const prevCodePoint = getPrevCodePoint(str, offset);
		const prevGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(prevCodePoint);
		if (breakBetweenGraphemeBreakType(prevGraphemeBreakType, graphemeBreakType)) {
			break;
		}
		offset -= (prevCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
		graphemeBreakType = prevGraphemeBreakType;
	}

	return (initialOffset - offset);
}

function _getCharContainingOffset(str: string, offset: number): [number, number] {
	const graphemeBreakTree = GraphemeBreakTree.getInstance();
	const len = str.length;
	const initialOffset = offset;
	const initialCodePoint = getNextCodePoint(str, len, offset);
	const initialGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(initialCodePoint);
	offset += (initialCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);

	// extend to the right
	let graphemeBreakType = initialGraphemeBreakType;
	while (offset < len) {
		const nextCodePoint = getNextCodePoint(str, len, offset);
		const nextGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(nextCodePoint);
		if (breakBetweenGraphemeBreakType(graphemeBreakType, nextGraphemeBreakType)) {
			break;
		}
		offset += (nextCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
		graphemeBreakType = nextGraphemeBreakType;
	}
	const endOffset = offset;

	// extend to the left
	offset = initialOffset;
	graphemeBreakType = initialGraphemeBreakType;
	while (offset > 0) {
		const prevCodePoint = getPrevCodePoint(str, offset);
		const prevGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(prevCodePoint);
		if (breakBetweenGraphemeBreakType(prevGraphemeBreakType, graphemeBreakType)) {
			break;
		}
		offset -= (prevCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
		graphemeBreakType = prevGraphemeBreakType;
	}

	return [offset, endOffset];
}

export function getCharContainingOffset(str: string, offset: number): [number, number] {
	if (offset > 0 && isLowSurrogate(str.charCodeAt(offset))) {
		return _getCharContainingOffset(str, offset - 1);
	}
	return _getCharContainingOffset(str, offset);
}

/**
 * A manual encoding of `str` to UTF8.
 * Use only in environments which do not offer native conversion methods!
 */
export function encodeUTF8(str: string): Uint8Array {

/**
 * Generated using https://github.com/alexdima/unicode-utils/blob/master/generate-emoji-test.js
 */
const CONTAINS_EMOJI = /(?:[\u231A\u231B\u23F0\u23F3\u2600-\u27BF\u2B50\u2B55]|\uD83C[\uDDE6-\uDDFF\uDF00-\uDFFF]|\uD83D[\uDC00-\uDE4F\uDE80-\uDEFC\uDFE0-\uDFEB]|\uD83E[\uDD00-\uDDFF\uDE70-\uDED6])/;

export function containsEmoji(str: string): boolean {
	return CONTAINS_EMOJI.test(str);
}

const IS_BASIC_ASCII = /^[\t\n\r\x20-\x7E]*$/;
/**
 * Returns true if `str` contains only basic ASCII characters in the range 32 - 126 (including 32 and 126) or \n, \r, \t
 */
export function isBasicASCII(str: string): boolean {
	return IS_BASIC_ASCII.test(str);
}

export const UNUSUAL_LINE_TERMINATORS = /[\u2028\u2029]/; // LINE SEPARATOR (LS) or PARAGRAPH SEPARATOR (PS)
/**
 * Returns true if `str` contains unusual line terminators, like LS or PS
 */
export function containsUnusualLineTerminators(str: string): boolean {
	return UNUSUAL_LINE_TERMINATORS.test(str);
}

export function containsFullWidthCharacter(str: string): boolean {
	for (let i = 0, len = str.length; i < len; i++) {
		if (isFullWidthCharacter(str.charCodeAt(i))) {
			return true;
		}
	}
	return false;
}

export function isFullWidthCharacter(charCode: number): boolean {
	// Do a cheap trick to better support wrapping of wide characters, treat them as 2 columns
	// http://jrgraphix.net/research/unicode_blocks.php
	//          2E80 — 2EFF   CJK Radicals Supplement
	//          2F00 — 2FDF   Kangxi Radicals
	//          2FF0 — 2FFF   Ideographic Description Characters
	//          3000 — 303F   CJK Symbols and Punctuation
	//          3040 — 309F   Hiragana
	//          30A0 — 30FF   Katakana
	//          3100 — 312F   Bopomofo
	//          3130 — 318F   Hangul Compatibility Jamo
	//          3190 — 319F   Kanbun
	//          31A0 — 31BF   Bopomofo Extended
	//          31F0 — 31FF   Katakana Phonetic Extensions
	//          3200 — 32FF   Enclosed CJK Letters and Months
	//          3300 — 33FF   CJK Compatibility
	//          3400 — 4DBF   CJK Unified Ideographs Extension A
	//          4DC0 — 4DFF   Yijing Hexagram Symbols
	//          4E00 — 9FFF   CJK Unified Ideographs
	//          A000 — A48F   Yi Syllables
	//          A490 — A4CF   Yi Radicals
	//          AC00 — D7AF   Hangul Syllables
	// [IGNORE] D800 — DB7F   High Surrogates
	// [IGNORE] DB80 — DBFF   High Private Use Surrogates
	// [IGNORE] DC00 — DFFF   Low Surrogates
	// [IGNORE] E000 — F8FF   Private Use Area
	//          F900 — FAFF   CJK Compatibility Ideographs
	// [IGNORE] FB00 — FB4F   Alphabetic Presentation Forms
	// [IGNORE] FB50 — FDFF   Arabic Presentation Forms-A
	// [IGNORE] FE00 — FE0F   Variation Selectors
	// [IGNORE] FE20 — FE2F   Combining Half Marks
	// [IGNORE] FE30 — FE4F   CJK Compatibility Forms
	// [IGNORE] FE50 — FE6F   Small Form Variants
	// [IGNORE] FE70 — FEFF   Arabic Presentation Forms-B
	//          FF00 — FFEF   Halfwidth and Fullwidth Forms
	//               [https://en.wikipedia.org/wiki/Halfwidth_and_fullwidth_forms]
	//               of which FF01 - FF5E fullwidth ASCII of 21 to 7E
	// [IGNORE]    and FF65 - FFDC halfwidth of Katakana and Hangul
	// [IGNORE] FFF0 — FFFF   Specials
	charCode = +charCode; // @perf
	return (
		(charCode >= 0x2E80 && charCode <= 0xD7AF)
		|| (charCode >= 0xF900 && charCode <= 0xFAFF)
		|| (charCode >= 0xFF01 && charCode <= 0xFF5E)
	);
}

/**
 * A fast function (therefore imprecise) to check if code points are emojis.
 * Generated using https://github.com/alexdima/unicode-utils/blob/master/generate-emoji-test.js
 */
export function isEmojiImprecise(x: number): boolean {
	return (
		(x >= 0x1F1E6 && x <= 0x1F1FF) || (x === 8986) || (x === 8987) || (x === 9200)
		|| (x === 9203) || (x >= 9728 && x <= 10175) || (x === 11088) || (x === 11093)
		|| (x >= 127744 && x <= 128591) || (x >= 128640 && x <= 128764)
		|| (x >= 128992 && x <= 129003) || (x >= 129280 && x <= 129535)
		|| (x >= 129648 && x <= 129750)
	);
}

/**
 * Given a string and a max length returns a shorted version. Shorting
 * happens at favorable positions - such as whitespace or punctuation characters.
 */
export function lcut(text: string, n: number) {
	if (n < LETTERS_CNT) {
		return String.fromCharCode(CharCode.a + n);
	}

	return String.fromCharCode(CharCode.A + n - LETTERS_CNT);
}

//#region Unicode Grapheme Break

export function getGraphemeBreakType(codePoint: number): GraphemeBreakType {
	const graphemeBreakTree = GraphemeBreakTree.getInstance();
	return graphemeBreakTree.getGraphemeBreakType(codePoint);
}

export function breakBetweenGraphemeBreakType(breakTypeA: GraphemeBreakType, breakTypeB: GraphemeBreakType): boolean {
	// http://www.unicode.org/reports/tr29/#Grapheme_Cluster_Boundary_Rules

	// !!! Let's make the common case a bit faster
	if (breakTypeA === GraphemeBreakType.Other) {
		// see https://www.unicode.org/Public/13.0.0/ucd/auxiliary/GraphemeBreakTest-13.0.0d10.html#table
		return (breakTypeB !== GraphemeBreakType.Extend && breakTypeB !== GraphemeBreakType.SpacingMark);
	}

	// Do not break between a CR and LF. Otherwise, break before and after controls.
	// GB3                                        CR × LF
	// GB4                       (Control | CR | LF) ÷
	// GB5                                           ÷ (Control | CR | LF)
	if (breakTypeA === GraphemeBreakType.CR) {
		if (breakTypeB === GraphemeBreakType.LF) {
			return false; // GB3
		}
	}
	if (breakTypeA === GraphemeBreakType.Control || breakTypeA === GraphemeBreakType.CR || breakTypeA === GraphemeBreakType.LF) {
		return true; // GB4
	}
	if (breakTypeB === GraphemeBreakType.Control || breakTypeB === GraphemeBreakType.CR || breakTypeB === GraphemeBreakType.LF) {
		return true; // GB5
	}

	// Do not break Hangul syllable sequences.
	// GB6                                         L × (L | V | LV | LVT)
	// GB7                                  (LV | V) × (V | T)
	// GB8                                 (LVT | T) × T
	if (breakTypeA === GraphemeBreakType.L) {
		if (breakTypeB === GraphemeBreakType.L || breakTypeB === GraphemeBreakType.V || breakTypeB === GraphemeBreakType.LV || breakTypeB === GraphemeBreakType.LVT) {
			return false; // GB6
		}
	}
	if (breakTypeA === GraphemeBreakType.LV || breakTypeA === GraphemeBreakType.V) {
		if (breakTypeB === GraphemeBreakType.V || breakTypeB === GraphemeBreakType.T) {
			return false; // GB7
		}
	}
	if (breakTypeA === GraphemeBreakType.LVT || breakTypeA === GraphemeBreakType.T) {
		if (breakTypeB === GraphemeBreakType.T) {
			return false; // GB8
		}
	}

	// Do not break before extending characters or ZWJ.
	// GB9                                           × (Extend | ZWJ)
	if (breakTypeB === GraphemeBreakType.Extend || breakTypeB === GraphemeBreakType.ZWJ) {
		return false; // GB9
	}

	// The GB9a and GB9b rules only apply to extended grapheme clusters:
	// Do not break before SpacingMarks, or after Prepend characters.
	// GB9a                                          × SpacingMark
	// GB9b                                  Prepend ×
	if (breakTypeB === GraphemeBreakType.SpacingMark) {
		return false; // GB9a
	}
	if (breakTypeA === GraphemeBreakType.Prepend) {
		return false; // GB9b
	}

	// Do not break within emoji modifier sequences or emoji zwj sequences.
	// GB11    \p{Extended_Pictographic} Extend* ZWJ × \p{Extended_Pictographic}
	if (breakTypeA === GraphemeBreakType.ZWJ && breakTypeB === GraphemeBreakType.Extended_Pictographic) {
		// Note: we are not implementing the rule entirely here to avoid introducing states
		return false; // GB11
	}

	// GB12                          sot (RI RI)* RI × RI
	// GB13                        [^RI] (RI RI)* RI × RI
	if (breakTypeA === GraphemeBreakType.Regional_Indicator && breakTypeB === GraphemeBreakType.Regional_Indicator) {
		// Note: we are not implementing the rule entirely here to avoid introducing states
		return false; // GB12 & GB13
	}

	// GB999                                     Any ÷ Any
	return true;
}

export const enum GraphemeBreakType {
	Other = 0,
	Prepend = 1,
	CR = 2,
	LF = 3,
	Control = 4,
	Extend = 5,
	Regional_Indicator = 6,
	SpacingMark = 7,
	L = 8,
	V = 9,
	T = 10,
	LV = 11,
	LVT = 12,
	ZWJ = 13,
	Extended_Pictographic = 14
}

class GraphemeBreakTree {

	private static _INSTANCE: GraphemeBreakTree | null = null;
	public static getInstance(): GraphemeBreakTree {
		if (!GraphemeBreakTree._INSTANCE) {
			GraphemeBreakTree._INSTANCE = new GraphemeBreakTree();
		}
		return GraphemeBreakTree._INSTANCE;
	}

	private readonly _data: number[];

	constructor() {
		this._data = getGraphemeBreakRawData();
	}

	public getGraphemeBreakType(codePoint: number): GraphemeBreakType {
		// !!! Let's make 7bit ASCII a bit faster: 0..31
		if (codePoint < 32) {
			if (codePoint === CharCode.LineFeed) {
				return GraphemeBreakType.LF;
			}
			if (codePoint === CharCode.CarriageReturn) {
				return GraphemeBreakType.CR;
			}
			return GraphemeBreakType.Control;
		}
		// !!! Let's make 7bit ASCII a bit faster: 32..126
		if (codePoint < 127) {
			return GraphemeBreakType.Other;
		}

		const data = this._data;
		const nodeCount = data.length / 3;
		let nodeIndex = 1;
		while (nodeIndex <= nodeCount) {
			if (codePoint < data[3 * nodeIndex]) {
				// go left
				nodeIndex = 2 * nodeIndex;
			} else if (codePoint > data[3 * nodeIndex + 1]) {
				// go right
				nodeIndex = 2 * nodeIndex + 1;
			} else {
				// hit
				return data[3 * nodeIndex + 2];
			}
		}

		return GraphemeBreakType.Other;
	}
}

function getGraphemeBreakRawData(): number[] {
	// generated using https://github.com/alexdima/unicode-utils/blob/master/generate-grapheme-break.js
	return JSON.parse('[0,0,0,51592,51592,11,44424,44424,11,72251,72254,5,7150,7150,7,48008,48008,11,55176,55176,11,128420,128420,14,3276,3277,5,9979,9980,14,46216,46216,11,49800,49800,11,53384,53384,11,70726,70726,5,122915,122916,5,129320,129327,14,2558,2558,5,5906,5908,5,9762,9763,14,43360,43388,8,45
}

//#endregion
3410dd1729 Tue May 4 14:36:44 2021 +0200 Fixes #122914.
3768c69aae Tue May 4 15:11:40 2021 +0200 Extract nested functions.
3410dd1729 Tue May 4 14:36:44 2021 +0200 Fixes #122914.
5efebbd4c4 Mon Mar 22 15:52:56 2021 +0100 Fixes #118270: Add new option to control deleting character pairs and delete by default only auto-inserted closing characters
d310cba731 Fri Nov 13 11:52:21 2020 +0100 Handle conflicting multi-char auto closing pairs (fixes #72177)
4a9caecfb8 Tue Sep 22 12:52:17 2020 +0200 Fixes #91855
/bin/ls: cannot access 'out': No such file or directory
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

**Result 4**

~~~
exit code 0, 0.7s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import { CoreEditingCommands, CoreNavigationCommands } from 'vs/editor/browser/controller/coreCommands';
import { IEditorOptions } from 'vs/editor/common/config/editorOptions';
import { EditOperation } from 'vs/editor/common/core/editOperation';
import { Position } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import { Selection } from 'vs/editor/common/core/selection';
import { TokenizationResult2 } from 'vs/editor/common/core/token';
import { ICommand, ICursorStateComputerData, IEditOperationBuilder } from 'vs/editor/common/editorCommon';
import { EndOfLinePreference, EndOfLineSequence, ITextModel } from 'vs/editor/common/model';
import { TextModel } from 'vs/editor/common/model/textModel';
import { IState, ITokenizationSupport, LanguageIdentifier, TokenizationRegistry } from 'vs/editor/common/modes';
import { IndentAction, IndentationRule } from 'vs/editor/common/modes/languageConfiguration';
import { LanguageConfigurationRegistry } from 'vs/editor/common/modes/languageConfigurationRegistry';
import { NULL_STATE } from 'vs/editor/common/modes/nullMode';
import { withTestCodeEditor, TestCodeEditorCreationOptions, ITestCodeEditor } from 'vs/editor/test/browser/testCodeEditor';
import { IRelaxedTextModelCreationOptions, createTextModel } from 'vs/editor/test/common/editorTestUtils';
import { MockMode } from 'vs/editor/test/common/mocks/mockMode';
import { javascriptOnEnterRules } from 'vs/editor/test/common/modes/supports/javascriptOnEnterRules';
import { ViewModel } from 'vs/editor/common/viewModel/viewModelImpl';
import { OutgoingViewModelEventKind } from 'vs/editor/common/viewModel/viewModelEventDispatcher';

// --------- utils

function moveTo(editor: ITestCodeEditor, viewModel: ViewModel, lineNumber: number, column: number, inSelectionMode: boolean = false) {
	if (inSelectionMode) {
		CoreNavigationCommands.MoveToSelect.runCoreEditorCommand(viewModel, {
			position: new Position(lineNumber, column)
		});
	} else {
		CoreNavigationCommands.MoveTo.runCoreEditorCommand(viewModel, {
			position: new Position(lineNumber, column)
		});
	}
}

function moveLeft(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
	if (inSelectionMode) {
		CoreNavigationCommands.CursorLeftSelect.runCoreEditorCommand(viewModel, {});
	} else {
		CoreNavigationCommands.CursorLeft.runCoreEditorCommand(viewModel, {});
	}
}

function moveRight(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
	if (inSelectionMode) {
		CoreNavigationCommands.CursorRightSelect.runCoreEditorCommand(viewModel, {});
	} else {
		CoreNavigationCommands.CursorRight.runCoreEditorCommand(viewModel, {});
	}
}

function moveDown(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
	if (inSelectionMode) {
		CoreNavigationCommands.CursorDownSelect.runCoreEditorCommand(viewModel, {});
				new Selection(3, 3, 3, 6),
				new Selection(4, 4, 4, 4),
			];

			assertCursor(viewModel, expectedSelections);

		});
	});

	test('grapheme breaking', () => {
		withTestCodeEditor([
			'abcabc',
			'ãããããã',
			'辻󠄀辻󠄀辻󠄀',
			'பு',
		], {}, (editor, viewModel) => {

			viewModel.setSelections('test', [new Selection(2, 1, 2, 1)]);
			moveRight(editor, viewModel);
			assertCursor(viewModel, new Position(2, 3));
			moveLeft(editor, viewModel);
			assertCursor(viewModel, new Position(2, 1));

			viewModel.setSelections('test', [new Selection(3, 1, 3, 1)]);
			moveRight(editor, viewModel);
			assertCursor(viewModel, new Position(3, 4));
			moveLeft(editor, viewModel);
			assertCursor(viewModel, new Position(3, 1));

			viewModel.setSelections('test', [new Selection(4, 1, 4, 1)]);
			moveRight(editor, viewModel);
			assertCursor(viewModel, new Position(4, 3));
			moveLeft(editor, viewModel);
			assertCursor(viewModel, new Position(4, 1));

			viewModel.setSelections('test', [new Selection(1, 3, 1, 3)]);
			moveDown(editor, viewModel);
			assertCursor(viewModel, new Position(2, 5));
			moveDown(editor, viewModel);
			assertCursor(viewModel, new Position(3, 4));
			moveUp(editor, viewModel);
			assertCursor(viewModel, new Position(2, 5));
			moveUp(editor, viewModel);
			assertCursor(viewModel, new Position(1, 3));

		});
	});

	test('issue #4905 - column select is biased to the right', () => {
		withTestCodeEditor([
			'var gulp = require("gulp");',
			'var path = require("path");',
			'var rimraf = require("rimraf");',
			'var isarray = require("isarray");',
			'var merge = require("merge-stream");',
			'var concat = require("gulp-concat");',
			'var newer = require("gulp-newer");',
		].join('\n'), {}, (editor, viewModel) => {
			moveTo(editor, viewModel, 1, 4, false);
			assertCursor(viewModel, new Position(1, 4));

			CoreNavigationCommands.ColumnSelect.runCoreEditorCommand(viewModel, {
				position: new Position(4, 1),
				viewPosition: new Position(4, 1),
				mouseColumn: 1,
				doColumnSelect: true
			});

			assertCursor(viewModel, [
				new Selection(1, 4, 1, 1),
				new Selection(2, 4, 2, 1),
				new Selection(3, 4, 3, 1),
				new Selection(4, 4, 4, 1),
			]);
		});
	});

	test('issue #20087: column select with mouse', () => {
		withTestCodeEditor([
			'<property id="SomeThing" key="SomeKey" value="000"/>',
			'<property id="SomeThing" key="SomeKey" value="000"/>',
			'<property id="SomeThing" Key="SomeKey" value="000"/>',
			'<property id="SomeThing" key="SomeKey" value="000"/>',
			'<property id="SomeThing" key="SoMEKEy" value="000"/>',
			'<property id="SomeThing" key="SomeKey" value="000"/>',
			'<property id="SomeThing" key="SomeKey
...[5642 characters omitted]...
ort * as strings from 'vs/base/common/strings';
9:	test('equalsIgnoreCase', () => {
21:	test('beginsWithIgnoreCase', () => {
47:	test('compareIgnoreCase', () => {
84:	test('compareIgnoreCase (substring)', () => {
105:	test('format', () => {
116:	test('lcut', () => {
128:	test('escape', () => {
136:	test('ltrim', () => {
149:	test('rtrim', () => {
162:	test('trim', () => {
170:	test('trimWhitespace', () => {
179:	test('lastNonWhitespaceIndex', () => {
190:	test('containsRTL', () => {
200:	test('containsEmoji', () => {
218:	test('issue #115221: isEmojiImprecise misses ⭐', () => {
223:	test('isBasicASCII', () => {
248:	test('createRegExp', () => {
275:	test('regExpContainsBackreference', () => {
291:	test('getLeadingWhitespace', () => {
303:	test('fuzzyContains', () => {
314:	test('startsWithUTF8BOM', () => {
323:	test('stripUTF8BOM', () => {
331:	test('containsUppercaseCharacter', () => {
352:	test('containsUppercaseCharacter (ignoreEscapedChars)', () => {
364:	test('uppercaseFirstLetter', () => {
376:	test('getNLines', () => {
388:	test('encodeUTF8', function () {
422:	test('getGraphemeBreakType', () => {
426:	test('truncate', () => {
		].forEach(([inStr, result]) => {
			assert.strictEqual(strings.uppercaseFirstLetter(inStr), result, `Wrong result for ${inStr}`);
		});
	});

	test('getNLines', () => {
		assert.strictEqual(strings.getNLines('', 5), '');
		assert.strictEqual(strings.getNLines('foo', 5), 'foo');
		assert.strictEqual(strings.getNLines('foo\nbar', 5), 'foo\nbar');
		assert.strictEqual(strings.getNLines('foo\nbar', 2), 'foo\nbar');

		assert.strictEqual(strings.getNLines('foo\nbar', 1), 'foo');
		assert.strictEqual(strings.getNLines('foo\nbar'), 'foo');
		assert.strictEqual(strings.getNLines('foo\nbar\nsomething', 2), 'foo\nbar');
		assert.strictEqual(strings.getNLines('foo', 0), '');
	});

	test('encodeUTF8', function () {
		function assertEncodeUTF8(str: string, expected: number[]): void {
			const actual = strings.encodeUTF8(str);
			const actualArr: number[] = [];
			for (let offset = 0; offset < actual.byteLength; offset++) {
				actualArr[offset] = actual[offset];
			}
			assert.deepStrictEqual(actualArr, expected);
		}

		function assertDecodeUTF8(data: number[], expected: string): void {
			const actual = strings.decodeUTF8(new Uint8Array(data));
			assert.deepStrictEqual(actual, expected);
		}

		function assertEncodeDecodeUTF8(str: string, buff: number[]): void {
			assertEncodeUTF8(str, buff);
			assertDecodeUTF8(buff, str);
		}

		assertEncodeDecodeUTF8('\u0000', [0]);
		assertEncodeDecodeUTF8('!', [33]);
		assertEncodeDecodeUTF8('\u007F', [127]);
		assertEncodeDecodeUTF8('\u0080', [194, 128]);
		assertEncodeDecodeUTF8('Ɲ', [198, 157]);
		assertEncodeDecodeUTF8('\u07FF', [223, 191]);
		assertEncodeDecodeUTF8('\u0800', [224, 160, 128]);
		assertEncodeDecodeUTF8('ஂ', [224, 174, 130]);
		assertEncodeDecodeUTF8('\uffff', [239, 191, 191]);
		assertEncodeDecodeUTF8('\u10000', [225, 128, 128, 48]);
		assertEncodeDecodeUTF8('🧝', [240, 159, 167, 157]);

	});

	test('getGraphemeBreakType', () => {
		assert.strictEqual(strings.getGraphemeBreakType(0xBC1), strings.GraphemeBreakType.SpacingMark);
	});

	test('truncate', () => {
		assert.strictEqual('hello world', strings.truncate('hello world', 100));
		assert.strictEqual('hello…', strings.truncate('hello world', 5));
	});
});
src/vs/editor/test/browser/controller/cursor.test.ts:2612:	test('issue #122914: Left delete behavior in some languages is changed (useTabStops: false)', () => {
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
src/vs/editor/browser/viewParts/viewCursors/viewCursor.ts:135:					const nextCharLength = strings.nextCharLength(lineContent, this._position.column - 1);
src/vs/editor/browser/viewParts/viewCursors/viewCursor.ts:136:					textContent = lineContent.substr(this._position.column - 1, nextCharLength);
src/vs/editor/browser/viewParts/viewCursors/viewCursor.ts:153:		const nextCharLength = strings.nextCharLength(lineContent, this._position.column - 1);
src/vs/editor/browser/viewParts/viewCursors/viewCursor.ts:154:		const visibleRangeForCharacter = ctx.linesVisibleRangesForRange(new Range(this._position.lineNumber, this._position.column, this._position.lineNumber, this.
src/vs/editor/browser/viewParts/viewCursors/viewCursor.ts:172:			textContent = lineContent.substr(this._position.column - 1, nextCharLength);
src/vs/editor/browser/controller/coreCommands.ts:1812:				id: 'deleteLeft',
src/vs/editor/browser/controller/coreCommands.ts:1825:			const [shouldPushStackElementBefore, commands] = DeleteOperations.deleteLeft(viewModel.getPrevEditOperationType(), viewModel.cursorConfig, viewModel.model, viewMod
src/vs/editor/browser/controller/coreCommands.ts:1849:			const [shouldPushStackElementBefore, commands] = DeleteOperations.deleteRight(viewModel.getPrevEditOperationType(), viewModel.cursorConfig, viewModel.model, viewMo
src/vs/editor/common/controller/cursor.ts:649:					const charLength = strings.nextCharLength(text, offset);
src/vs/editor/common/controller/cursor.ts:690:			this._executeEditOperation(DeleteOperations.cut(this.context.cursorConfig, this._model, this.getSelections()));
src/vs/editor/common/controller/cursorCommon.ts:437:					if (strings.breakBetweenGraphemeBreakType(graphemeBreakType, nextGraphemeBreakType)) {
src/vs/editor/common/controller/cursorCommon.ts:499:					if (strings.breakBetweenGraphemeBreakType(graphemeBreakType, nextGraphemeBreakType)) {
src/vs/editor/common/controller/cursorDeleteOperations.ts:144:	public static deleteLeft(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ICursorSimpleModel, selections: Selection[], autoClose
src/vs/editor/common/controller/cursorDeleteOperations.ts:152:			let deleteRange = DeleteOperations.getDeleteRange(selections[i], model, config);
src/vs/editor/common/controller/cursorDeleteOperations.ts:197:		return Range.fromPositions(DeleteOperations.decreasePositionInModelBy1Column(position, model) || position, position);
src/vs/editor/common/controller/cursorWordOperations.ts:389:		if (DeleteOperations.isAutoClosingPairDelete(ctx.autoClosingDelete, ctx.autoClosingBrackets, ctx.autoClosingQuotes, ctx.autoClosingPairs.autoClosingPairsOpenB
src/vs/editor/common/controller/cursorMoveOperations.ts:31:			column = column - strings.prevCharLength(model.getLineContent(lineNumber), column - 1);
src/vs/editor/common/controller/cursorMoveOperations.ts:75:			column = column + strings.nextCharLength(model.getLineContent(lineNumber), column - 1);
src/vs/editor/contrib/suggest/suggestModel.ts:291:			|| (e.source !== 'keyboard' && e.source !== 'deleteLeft')
src/vs/base/common/strings.ts:479:export function nextCharLength(str: string, offset: number): number {
src/vs/base/common/strings.ts:491:		if (breakBetweenGraphemeBreakType(graphemeBreakType, nextGraphemeBreakType)) {
src/vs/base/common/strings.ts:501:export function prevCharLength(str: string, offset: number): number {
src/vs/base/common/strings.ts:512:		if (breakBetweenGraphemeBreakType(prevGraphemeBreakType, graphemeBreakType)) {
src/vs/base/common/strings.ts:522:function _getCharContainingOffset(str: string, offset: number): [number, number] {
src/vs/base/common/strings.ts:535:		if (breakBetweenGraphemeBreakType(graphemeBreakType, nextGraphemeBreakType)) {
src/vs/base/common/strings.ts:549:		if (breakBetweenGraphemeBreakType(prevGraphemeBreakType, graphemeBreakType)) {
src/vs/base/common/strings.ts:559:export function getCharContainingOffset(str: string, offset: number): [number, number] {
src/vs/base/common/strings.ts:561:		return _getCharContainingOffset(str, offset - 1);
src/vs/base/common/strings.ts:563:	return _getCharContainingOffset(str, offset);
src/vs/base/common/strings.ts:929:export function breakBetweenGraphemeBreakType(breakTypeA: GraphemeBreakType, breakTypeB: GraphemeBreakType): boolean {
src/vs/workbench/services/untitled/common/untitledTextEditorModel.ts:26:import { getCharContainingOffset } from 'vs/base/common/strings';
src/vs/workbench/services/untitled/common/untitledTextEditorModel.ts:408:		firstLineText = firstLineText.substr(0, getCharContainingOffset(						// finally cap at FIRST_LINE_NAME_MAX_LENGTH (grapheme aware #111235)

~~~

#### 5. bash

~~~
cd /testbed; sed -n 2590,2650p src/vs/editor/test/browser/controller/cursor.test.ts; git check-ignore out; cat src/tsconfig.json src/tsconfig.base.json; ls node_modules/.bin | grep -E "tsc|esbuild|swc|mocha"; sed -n 60,190p test/unit/node/all.js; node -v; git show 3410dd1729 --stat | cat; sed -n 180,200p src/vs/editor/common/controller/cursorDeleteOperations.ts
~~~

**Result 5**

~~~
exit code 0, 0.3s
			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สวัสด');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สวัส');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สวั');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สว');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'ส');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), '');
		});

		model.dispose();
	});

	test('issue #122914: Left delete behavior in some languages is changed (useTabStops: false)', () => {
		let model = createTextModel(
			[
				'สวัสดี'
			].join('\n')
		);

		withTestCodeEditor(null, { model: model, useTabStops: false }, (editor, viewModel) => {
			editor.setSelections([
				new Selection(1, 7, 1, 7)
			]);

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สวัสด');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สวัส');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สวั');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สว');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'ส');

			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), '');
		});

		model.dispose();
	});
});

suite('Editor Controller - Cursor Configuration', () => {

	test('Cursor honors insertSpaces configuration on new line', () => {
		usingCursor({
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
		"forceConsistentCasingInFileNames": true,
		"baseUrl": ".",
		"paths": {
			"vs/*": [
				"./vs/*"
			]
		},
		"lib": [
			"ES2015",
			"ES2016.Array.Include",
			"ES2017.String",
			"ES2018.Promise",
			"DOM",
			"DOM.Iterable",
			"WebWorker.ImportScripts"
		]
	}
}
_mocha
mocha
tsc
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
		didErr = didErr || !!data;
		write.apply(process.stderr, arguments);
	};

	let loadFunc = null;

	if (argv.runGlob) {
		loadFunc = (cb) => {
			const doRun = tests => {
				const modulesToLoad = tests.map(test => {
					if (path.isAbsolute(test)) {
						test = path.relative(src, path.resolve(test));
					}

					return test.replace(/(\.js)|(\.d\.ts)|(\.js\.map)$/, '');
				});
				define(modulesToLoad, () => cb(null), cb);
			};

			glob(argv.runGlob, { cwd: src }, function (err, files) { doRun(files); });
		};
	} else if (argv.run) {
		const tests = (typeof argv.run === 'string') ? [argv.run] : argv.run;
		const modulesToLoad = tests.map(function (test) {
			test = test.replace(/^src/, 'out');
			test = test.replace(/\.ts$/, '.js');
			return path.relative(src, path.resolve(test)).replace(/(\.js)|(\.js\.map)$/, '').replace(/\\/g, '/');
		});
		loadFunc = (cb) => {
			define(modulesToLoad, () => cb(null), cb);
		};
	} else {
		loadFunc = (cb) => {
			glob(TEST_GLOB, { cwd: src }, function (err, files) {
				const modulesToLoad = files.map(function (file) {
					return file.replace(/\.js$/, '');
				});
				define(modulesToLoad, function () { cb(null); }, cb);
			});
		};
	}

	loadFunc(function (err) {
		if (err) {
			console.error(err);
			return process.exit(1);
		}

		process.stderr.write = write;

		if (!argv.run && !argv.runGlob) {
			// set up last test
			suite('Loader', function () {
				test('should not explode while loading', function () {
					assert.ok(!didErr, 'should not explode while loading');
				});
			});
		}

		// report failing test for every unexpected error during any of the tests
		let unexpectedErrors = [];
		suite('Errors', function () {
			test('should not have unexpected errors in tests', function () {
				if (unexpectedErrors.length) {
					unexpectedErrors.forEach(function (stack) {
						console.error('');
						console.error(stack);
					});

					assert.ok(false);
				}
			});
		});

		// replace the default unexpected error handler to be useful during tests
		loader(['vs/base/common/errors'], function (errors) {
			errors.setUnexpectedErrorHandler(function (err) {
				const stack = (err && err.stack) || (new Error().stack);
				unexpectedErrors.push((err && err.message ? err.message : err) + '\n' + stack);
			});

			// fire up mocha
			run();
		});
	});
}

if (process.argv.some(function (a) { return /^--browser/.test(a); })) {
	require('./browser');
} else {
	main();
}
v14.21.3
commit 3410dd1729f17f358dee89f0d65de120236c725a
Author: [author removed]
Date:   Tue May 4 14:36:44 2021 +0200

    Fixes #122914.

 .../common/controller/cursorDeleteOperations.ts    | 87 ++++++++++++----------
 .../editor/test/browser/controller/cursor.test.ts  | 34 +++++++++
 2 files changed, 82 insertions(+), 39 deletions(-)
			const lineContent = model.getLineContent(position.lineNumber);

			const firstNonWhitespaceIndex = strings.firstNonWhitespaceIndex(lineContent);
			const lastIndentationColumn = (
				firstNonWhitespaceIndex === -1
					? /* entire string is whitespace */ lineContent.length + 1
					: firstNonWhitespaceIndex + 1
			);

			if (position.column <= lastIndentationColumn) {
				const fromVisibleColumn = CursorColumns.visibleColumnFromColumn2(config, model, position);
				const toVisibleColumn = CursorColumns.prevIndentTabStop(fromVisibleColumn, config.indentSize);
				const toColumn = CursorColumns.columnFromVisibleColumn2(config, model, position.lineNumber, toVisibleColumn);
				return new Range(position.lineNumber, toColumn, position.lineNumber, position.column);
			}
		}

		return Range.fromPositions(DeleteOperations.decreasePositionInModelBy1Column(position, model) || position, position);
	}

	private static decreasePositionInModelBy1Column(position: Position, model: ICursorSimpleModel): Position | undefined {

~~~

#### 6. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\t\tmodel.dispose();\n\t});\n});\n\nsuite('Editor Controller - Cursor Configuration', () => {\n",
 "new": "\t\tmodel.dispose();\n\t});\n\n\tsuite('issue #99629: Emoji modifiers in text treated separately when using backspace', () => {\n\n\t\t/**\n\t\t * Puts the cursor at the end of `states[0]` and checks that each `deleteLeft` leads to the next state.\n\t\t */\n\t\tfunction testDeleteLeft(...states: string[]): void {\n\t\t\tfor (const useTabStops of [true, false]) {\n\t\t\t\tconst model = createTextModel(states[0]);\n\t\t\t\twithTestCodeEditor(null, { model: model, useTabStops }, (editor, viewModel) => {\n\t\t\t\t\tconst end = model.getFullModelRange().getEndPosition();\n\t\t\t\t\teditor.setSelections([Selection.fromPositions(end)]);\n\t\t\t\t\tfor (const expected of states.slice(1)) {\n\t\t\t\t\t\tCoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);\n\t\t\t\t\t\tassert.strictEqual(model.getValue(EndOfLinePreference.LF), expected);\n\t\t\t\t\t}\n\t\t\t\t});\n\t\t\t\tmodel.dispose();\n\t\t\t}\n\t\t}\n\n\t\ttest('modifier sequence', () => {\n\t\t\ttestDeleteLeft('👶🏾', '');\n\t\t\ttestDeleteLeft('a👶🏾👶🏻', 'a👶🏾', 'a', '');\n\t\t\ttestDeleteLeft('x\\n👶🏾', 'x\\n', 'x');\n\t\t\ttestDeleteLeft('☝🏽', '');\n\t\t});\n\n\t\ttest('presentation sequence', () => {\n\t\t\ttestDeleteLeft('a⚠\\uFE0F', 'a');\n\t\t\ttestDeleteLeft('a⚠\\uFE0E', 'a');\n\t\t\ttestDeleteLeft('a©\\uFE0F', 'a');\n\t\t});\n\n\t\ttest('keycap sequence', () => {\n\t\t\ttestDeleteLeft('a1\\uFE0F\\u20E3', 'a');\n\t\t\ttestDeleteLeft('a#\\u20E3', 'a');\n\t\t});\n\n\t\ttest('flag and tag sequences', () => {\n\t\t\ttestDeleteLeft('a🇷🇴🇩🇪', 'a🇷🇴', 'a');\n\t\t\ttestDeleteLeft('🇷🇴🇩', '🇷🇴', '');\n\t\t\t// flag of England\n\t\t\ttestDeleteLeft('a🏴\\u{E0067}\\u{E0062}\\u{E0065}\\u{E006E}\\u{E0067}\\u{E007F}', 'a');\n\t\t});\n\n\t\ttest('ZWJ sequence', () => {\n\t\t\ttestDeleteLeft(\n\t\t\t\t'👨\\u200D👩🏽\\u200D👧\\u200D👦',\n\t\t\t\t'👨\\u200D👩🏽\\u200D👧',\n\t\t\t\t'👨\\u200D👩🏽',\n\t\t\t\t'👨',\n\t\t\t\t''\n\t\t\t);\n\t\t\ttestDeleteLeft('🏳\\uFE0F\\u200D🌈', '🏳\\uFE0F', '');\n\t\t});\n\n\t\ttest('other text is still deleted by code point', () => {\n\t\t\ttestDeleteLeft('', '');\n\t\t\ttestDeleteLeft('ab', 'a', '', '');\n\t\t\ttestDeleteLeft('a👶', 'a');\n\t\t\ttestDeleteLeft('𠮷𠮷', '𠮷', '');\n\t\t\ttestDeleteLeft('12', '1');\n\t\t\t// no emoji in front of the modifier, selector, keycap or ZWJ\n\t\t\ttestDeleteLeft('🏾', '');\n\t\t\ttestDeleteLeft('a🏾', 'a');\n\t\t\ttestDeleteLeft('\\uFE0F', '');\n\t\t\ttestDeleteLeft('辻\\u{E0100}', '辻', '');\n\t\t\ttestDeleteLeft('a\\u20E3', 'a');\n\t\t\ttestDeleteLeft('a\\u200D👶', 'a\\u200D', 'a');\n\t\t\ttestDeleteLeft('a\\u0303', 'a', '');\n\t\t});\n\t});\n});\n\nsuite('Editor Controller - Cursor Configuration', () => {\n"
}
~~~

**Result 6**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "/tmp/transpile.js",
 "content": "// Transpiles src/**/*.ts to out/ without type checking and copies the .js files.\nconst root = process.argv[2];\nconst ts = require(root + '/node_modules/typescript');\nconst fs = require('fs');\nconst path = require('path');\n(function walk(dir) {\n\tfor (const entry of fs.readdirSync(dir, { withFileTypes: true })) {\n\t\tconst file = path.join(dir, entry.name);\n\t\tif (entry.isDirectory()) {\n\t\t\twalk(file);\n\t\t\tcontinue;\n\t\t}\n\t\tconst target = path.join(root, 'out', path.relative(path.join(root, 'src'), file)).replace(/\\.ts$/, '.js');\n\t\tif (/\\.d\\.ts$/.test(file) || !/\\.(ts|js|json)$/.test(file)) {\n\t\t\tcontinue;\n\t\t}\n\t\tif (fs.existsSync(target) && fs.statSync(target).mtimeMs > fs.statSync(file).mtimeMs) {\n\t\t\tcontinue;\n\t\t}\n\t\tlet content = fs.readFileSync(file, 'utf8');\n\t\tif (/\\.ts$/.test(file)) {\n\t\t\tcontent = ts.transpileModule(content, { compilerOptions: { module: ts.ModuleKind.AMD, target: ts.ScriptTarget.ES2017, experimentalDecorators: true, preserveConstEnums: true } }).outputText;\n\t\t}\n\t\tfs.mkdirSync(path.dirname(target), { recursive: true });\n\t\tfs.writeFileSync(target, content);\n\t}\n})(path.join(root, 'src'));\n"
}
~~~

**Result 7**

~~~
Created /tmp/transpile.js.
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; grep -n out .gitignore; node /tmp/transpile.js /testbed && git status --short | head; npx mocha test/unit/node/all.js --delay --run src/vs/editor/test/browser/controller/cursor.test.ts 2>&1 | tail -150 | cut -c1-200",
 "timeout_s": 600
}
~~~

**Result 8**

~~~
exit code 0, 66.3s
8:/out*/
9:/extensions/**/out/
 M src/vs/editor/test/browser/controller/cursor.test.ts
There is a dependency cycle between 'vs/editor/common/modes' and 'vs/editor/common/modes/tokenizationRegistry'. The cyclic path follows:
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes
There is a dependency cycle between 'vs/editor/common/viewLayout/lineDecorations' and 'vs/editor/common/viewLayout/viewLineRenderer'. The cyclic path follows:
vs/editor/common/viewLayout/lineDecorations =>
vs/editor/common/viewLayout/viewLineRenderer =>
vs/editor/common/viewLayout/lineDecorations
The factory method of "vs/editor/test/browser/controller/cursor.test" has thrown an exception
ReferenceError: suite is not defined
    at Object.<anonymous> (/testbed/out/vs/editor/test/browser/controller/cursor.test.js:100:5)
    at Function.Module._safeInvokeFunction (/testbed/out/vs/loader.js:1111:45)
    at Function.Module._invokeFactory (/testbed/out/vs/loader.js:1130:29)
    at Module.complete (/testbed/out/vs/loader.js:1143:36)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1769:20)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._resolve (/testbed/out/vs/loader.js:1729:22)
    at ModuleManager.defineModule (/testbed/out/vs/loader.js:1372:18)
    at ModuleManager._onLoad (/testbed/out/vs/loader.js:1452:22)
    at Object.callback (/testbed/out/vs/loader.js:1633:31)
    at OnlyOnceScriptLoader.triggerCallback (/testbed/out/vs/loader.js:613:36)
    at /testbed/out/vs/loader.js:607:90
    at NodeScriptLoader._createAndEvalScript (/testbed/out/vs/loader.js:866:17)
    at /testbed/out/vs/loader.js:845:40
    at FSReqCallback.readFileAfterClose [as oncomplete] (internal/fs/read_file_context.js:71:3) {
  phase: 'factory',
  moduleId: 'vs/editor/test/browser/controller/cursor.test'
}
The factory method of "===anonymous1===" has thrown an exception
ReferenceError: suite is not defined
    at /testbed/test/unit/node/all.js:142:3
    at Object.<anonymous> (/testbed/test/unit/node/all.js:110:32)
    at Function.Module._safeInvokeFunction (/testbed/out/vs/loader.js:1111:45)
    at Function.Module._invokeFactory (/testbed/out/vs/loader.js:1130:29)
    at Module.complete (/testbed/out/vs/loader.js:1143:36)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1769:20)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1781:30)
    at ModuleManager._resolve (/testbed/out/vs/loader.js:1729:22)
    at ModuleManager.defineModule (/testbed/out/vs/loader.js:1372:18)
    at ModuleManager._onLoad (/testbed/out/vs/loader.js:1452:22)
    at Object.callback (/testbed/out/vs/loader.js:1633:31)
    at OnlyOnceScriptLoader.triggerCallback (/testbed/out/vs/loader.js:613:36)
    at /testbed/out/vs/loader.js:607:90
    at NodeScriptLoader._createAndEvalScript (/testbed/out/vs/loader.js:866:17)
    at /testbed/out/vs/loader.js:845:40
    at FSReqCallback.readFileAfterClose [as oncomplete] (internal/fs/read_file_context.js:71:3) {
  phase: 'factory',
  moduleId: '===anonymous1==='
}

~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; npx mocha test/unit/node/all.js --ui tdd --delay --run src/vs/editor/test/browser/controller/cursor.test.ts 2>&1 | grep -A150 \"passing\" | cut -c1-160",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 3.7s
  229 passing (2s)
  5 failing

  1) Editor Controller - Regression tests
       issue #99629: Emoji modifiers in text treated separately when using backspace
         modifier sequence:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

'👶' !== ''

      + expected - actual

      -👶

      at /testbed/out/vs/editor/test/browser/controller/cursor.test.js:2192:36
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:72:9)
      at testDeleteLeft (out/vs/editor/test/browser/controller/cursor.test.js:2187:61)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:2199:17)
      at processImmediate (internal/timers.js:464:21)

  2) Editor Controller - Regression tests
       issue #99629: Emoji modifiers in text treated separately when using backspace
         presentation sequence:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

'a⚠' !== 'a'

      + expected - actual

      -a⚠
      +a

      at /testbed/out/vs/editor/test/browser/controller/cursor.test.js:2192:36
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:72:9)
      at testDeleteLeft (out/vs/editor/test/browser/controller/cursor.test.js:2187:61)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:2205:17)
      at processImmediate (internal/timers.js:464:21)

  3) Editor Controller - Regression tests
       issue #99629: Emoji modifiers in text treated separately when using backspace
         keycap sequence:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

'a1️' !== 'a'

      + expected - actual

      -a1️
      +a

      at /testbed/out/vs/editor/test/browser/controller/cursor.test.js:2192:36
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:72:9)
      at testDeleteLeft (out/vs/editor/test/browser/controller/cursor.test.js:2187:61)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:2210:17)
      at processImmediate (internal/timers.js:464:21)

  4) Editor Controller - Regression tests
       issue #99629: Emoji modifiers in text treated separately when using backspace
         flag and tag sequences:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
+ actual - expected

+ 'a🇷🇴🇩'
- 'a🇷🇴'
        ^
      + expected - actual

      -a🇷🇴🇩
      +a🇷🇴

      at /testbed/out/vs/editor/test/browser/controller/cursor.test.js:2192:36
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:72:9)
      at testDeleteLeft (out/vs/editor/test/browser/controller/cursor.test.js:2187:61)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:2214:17)
      at processImmediate (internal/timers.js:464:21)

  5) Editor Controller - Regression tests
       issue #99629: Emoji modifiers in text treated separately when using backspace
         ZWJ sequence:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
+ actual - expected

+ '👨‍👩🏽‍👧‍'
- '👨‍👩🏽‍👧'
             ^
      + expected - actual

      -👨‍👩🏽‍👧‍
      +👨‍👩🏽‍👧

      at /testbed/out/vs/editor/test/browser/controller/cursor.test.js:2192:36
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:72:9)
      at testDeleteLeft (out/vs/editor/test/browser/controller/cursor.test.js:2187:61)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:2220:17)
      at processImmediate (internal/timers.js:464:21)




~~~

**Assistant**

~~~
The failures are the ones the issue describes, and the unchanged-behaviour case already passes. Next is the fix.
~~~

#### 10. edit

~~~
{
 "path": "src/vs/base/common/strings.ts",
 "old": "function _getCharContainingOffset(",
 "new": "/**\n * Computes the offset after deleting to the left of `offset` (i.e. pressing backspace).\n *\n * An emoji is deleted together with everything that modifies it. In a ZWJ sequence, only the last\n * emoji and the ZWJ that joins it are deleted. All other text is deleted by code point, even inside\n * of a grapheme cluster, such that e.g. a combining mark can be deleted separately from its base.\n */\nexport function getLeftDeleteOffset(str: string, offset: number): number {\n\tif (offset <= 0) {\n\t\treturn 0;\n\t}\n\n\tconst emojiOffset = getPrevEmojiOffset(str, offset);\n\tif (emojiOffset === undefined) {\n\t\treturn offset - codePointLength(getPrevCodePoint(str, offset));\n\t}\n\n\tif (emojiOffset > 0 && str.charCodeAt(emojiOffset - 1) === EmojiCodePoint.ZWJ && getPrevEmojiOffset(str, emojiOffset - 1) !== undefined) {\n\t\t// do not leave a dangling ZWJ behind\n\t\treturn emojiOffset - 1;\n\t}\n\treturn emojiOffset;\n}\n\nconst enum EmojiCodePoint {\n\tZWJ = 0x200D,\n\tCombiningEnclosingKeycap = 0x20E3,\n\tTextVariationSelector = 0xFE0E,\n\tEmojiVariationSelector = 0xFE0F,\n\tFirstModifier = 0x1F3FB,\n\tLastModifier = 0x1F3FF,\n\tFirstTag = 0xE0020,\n\tLastTag = 0xE007F\n}\n\nfunction codePointLength(codePoint: number): number {\n\treturn (codePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);\n}\n\n/**\n * Returns the offset at which the emoji that ends right before `offset` begins,\n * or `undefined` if there is no such emoji. Does not look across a ZWJ.\n * See https://www.unicode.org/reports/tr51/#EBNF_and_Regex\n */\nfunction getPrevEmojiOffset(str: string, offset: number): number | undefined {\n\tlet isKeycap = false;\n\n\twhile (offset > 0) {\n\t\tconst codePoint = getPrevCodePoint(str, offset);\n\t\toffset -= codePointLength(codePoint);\n\n\t\tif (isEmojiSuffix(codePoint)) {\n\t\t\tisKeycap = isKeycap || codePoint === EmojiCodePoint.CombiningEnclosingKeycap;\n\t\t\tcontinue;\n\t\t}\n\n\t\tconst graphemeBreakType = getGraphemeBreakType(codePoint);\n\t\tif (graphemeBreakType === GraphemeBreakType.Extended_Pictographic) {\n\t\t\treturn offset;\n\t\t}\n\t\tif (graphemeBreakType === GraphemeBreakType.Regional_Indicator) {\n\t\t\treturn getPrevFlagOffset(str, offset);\n\t\t}\n\t\tif (isKeycap && isKeycapBase(codePoint)) {\n\t\t\treturn offset;\n\t\t}\n\t\treturn undefined;\n\t}\n\n\treturn undefined;\n}\n\n/**\n * Regional indicators form flags in pairs, counted from the first one.\n * @param offset The offset at which the last regional indicator begins.\n */\nfunction getPrevFlagOffset(str: string, offset: number): number {\n\tlet precedingCount = 0;\n\tfor (let i = offset; i > 0; i -= 2 /* all regional indicators are surrogate pairs */) {\n\t\tif (getGraphemeBreakType(getPrevCodePoint(str, i)) !== GraphemeBreakType.Regional_Indicator) {\n\t\t\tbreak;\n\t\t}\n\t\tprecedingCount++;\n\t}\n\treturn (precedingCount % 2 === 1 ? offset - 2 : offset);\n}\n\nfunction isEmojiSuffix(codePoint: number): boolean {\n\treturn (\n\t\tcodePoint === EmojiCodePoint.TextVariationSelector\n\t\t|| codePoint === EmojiCodePoint.EmojiVariationSelector\n\t\t|| codePoint === EmojiCodePoint.CombiningEnclosingKeycap\n\t\t|| (codePoint >= EmojiCodePoint.FirstModifier && codePoint <= EmojiCodePoint.LastModifier)\n\t\t|| (codePoint >= EmojiCodePoint.FirstTag && codePoint <= EmojiCodePoint.LastTag)\n\t);\n}\n\nfunction isKeycapBase(codePoint: number): boolean {\n\treturn (codePoint >= CharCode.Digit0 && codePoint <= CharCode.Digit9) || codePoint === CharCode.Hash || codePoint === CharCode.Asterisk;\n}\n\nfunction _getCharContainingOffset("
}
~~~

**Result 10**

~~~
Edited src/vs/base/common/strings.ts (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorDeleteOperations.ts",
 "old": "DeleteOperations.decreasePositionInModelBy1Column(position, model) || position, position);\n\t}\n\n\tprivate static decreasePositionInModelBy1Column(position: Position, model: ICursorSimpleModel): Position | undefined {\n\t\tif (position.column > 1) {\n\t\t\treturn position.delta(0, -1);",
 "new": "DeleteOperations.getPositionAfterDeleteLeft(position, model) || position, position);\n\t}\n\n\tprivate static getPositionAfterDeleteLeft(position: Position, model: ICursorSimpleModel): Position | undefined {\n\t\tif (position.column > 1) {\n\t\t\tconst offset = strings.getLeftDeleteOffset(model.getLineContent(position.lineNumber), position.column - 1);\n\t\t\treturn position.with(undefined, offset + 1);"
}
~~~

**Result 11**

~~~
Edited src/vs/editor/common/controller/cursorDeleteOperations.ts (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; grep -n \"Hash\\b\\|Asterisk\\|Digit0\\|Digit9\" src/vs/base/common/charCode.ts; node /tmp/transpile.js /testbed; for f in editor/test/browser/controller/cursor.test.ts base/test/common/strings.test.ts editor/contrib/wordOperations/test/wordOperations.test.ts editor/contrib/linesOperations/test/linesOperations.test.ts editor/contrib/snippet/test/snippetController2.test.ts editor/contrib/suggest/test/suggestModel.test.ts; do npx mocha test/unit/node/all.js --ui tdd --delay --run src/vs/$f 2>&1 | grep -A60 \"passing\" | cut -c1-160; done; time node --max_old_space_size=4095 node_modules/.bin/tsc -p src/tsconfig.json --noEmit | head -20; npx eslint src/vs/base/common/strings.ts src/vs/editor/common/controller/cursorDeleteOperations.ts src/vs/editor/test/browser/controller/cursor.test.ts | tail -20",
 "timeout_s": 1200
}
~~~

**Result 12**

~~~
exit code 0, 97.0s
42:	Hash = 35,
70:	Asterisk = 42,
92:	Digit0 = 48,
101:	Digit9 = 57,
317:	U_Combining_Asterisk_Below = 0x0359,							//	U+0359	Combining Asterisk Below
  234 passing (2s)

  30 passing (25ms)

  50 passing (218ms)

  38 passing (237ms)

  27 passing (172ms)

  19 passing (220ms)


real	1m22.442s
user	1m38.494s
sys	0m3.609s
/testbed/src/vs/editor/common/controller/cursorDeleteOperations.ts
  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-no-unexternalized-strings' was not found    code-no-unexternalized-strings
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering
  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns

/testbed/src/vs/editor/test/browser/controller/cursor.test.ts
  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-no-unexternalized-strings' was not found    code-no-unexternalized-strings
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering
  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns

✖ 21 problems (21 errors, 0 warnings)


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

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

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
Upstream connection failed (HTTP 502).
~~~

Session interrupted (HTTP 502).

### Retry after connection failure

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rniE "emoji|grapheme|getLeftDeleteOffset|prevCharLength|nextCharLength" src/vs --include=*.ts -l | head -50; cat src/vs/editor/common/controller/cursorDeleteOperations.ts; grep -n '"' package.json | head -60
~~~

**Result 1**

~~~
exit code 0, 0.8s
b023cacd25 push a workaround for #122990
5f697ad80d hot exit - turn progress on shutdown to a modal dialog (#122774)
8b2f0222be Make state service async (#122977)
src/vs/editor/browser/viewParts/viewCursors/viewCursor.ts
src/vs/editor/browser/controller/textAreaHandler.ts
src/vs/editor/browser/controller/textAreaState.ts
src/vs/editor/browser/controller/textAreaInput.ts
src/vs/editor/common/controller/cursor.ts
src/vs/editor/common/controller/cursorCommon.ts
src/vs/editor/common/controller/cursorMoveOperations.ts
src/vs/editor/test/browser/controller/cursor.test.ts
src/vs/editor/test/browser/controller/textAreaState.test.ts
src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts
src/vs/editor/test/common/model/textModelSearch.test.ts
src/vs/editor/test/common/model/model.test.ts
src/vs/base/common/strings.ts
src/vs/base/common/charCode.ts
src/vs/base/common/filters.ts
src/vs/base/test/common/strings.test.ts
src/vs/base/test/common/filters.test.ts
src/vs/workbench/services/untitled/common/untitledTextEditorModel.ts
src/vs/workbench/services/textfile/test/node/encoding/encoding.test.ts
src/vs/workbench/contrib/snippets/test/browser/snippetsService.test.ts
src/vs/workbench/contrib/terminal/common/terminalConfiguration.ts
src/vs/workbench/contrib/terminal/test/browser/links/terminalLinkHelpers.test.ts
src/vs/workbench/test/browser/api/extHostDocumentData.test.perf-data.ts
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as strings from 'vs/base/common/strings';
import { ReplaceCommand } from 'vs/editor/common/commands/replaceCommand';
import { EditorAutoClosingEditStrategy, EditorAutoClosingStrategy } from 'vs/editor/common/config/editorOptions';
import { CursorColumns, CursorConfiguration, EditOperationResult, EditOperationType, ICursorSimpleModel, isQuote } from 'vs/editor/common/controller/cursorCommon';
import { MoveOperations } from 'vs/editor/common/controller/cursorMoveOperations';
import { Range } from 'vs/editor/common/core/range';
import { Selection } from 'vs/editor/common/core/selection';
import { ICommand } from 'vs/editor/common/editorCommon';
import { StandardAutoClosingPairConditional } from 'vs/editor/common/modes/languageConfiguration';
import { Position } from 'vs/editor/common/core/position';

export class DeleteOperations {

	public static deleteRight(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ICursorSimpleModel, selections: Selection[]): [boolean, Array<ICommand | null>] {
		let commands: Array<ICommand | null> = [];
		let shouldPushStackElementBefore = (prevEditOperationType !== EditOperationType.DeletingRight);
		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];

			let deleteSelection: Range = selection;

			if (deleteSelection.isEmpty()) {
				let position = selection.getPosition();
				let rightOfPosition = MoveOperations.right(config, model, position.lineNumber, position.column);
				deleteSelection = new Range(
					rightOfPosition.lineNumber,
					rightOfPosition.column,
					position.lineNumber,
					position.column
				);
			}

			if (deleteSelection.isEmpty()) {
				// Probably at end of file => ignore
				commands[i] = null;
				continue;
			}

			if (deleteSelection.startLineNumber !== deleteSelection.endLineNumber) {
				shouldPushStackElementBefore = true;
			}

			commands[i] = new ReplaceCommand(deleteSelection, '');
		}
		return [shouldPushStackElementBefore, commands];
	}

	public static isAutoClosingPairDelete(
		autoClosingDelete: EditorAutoClosingEditStrategy,
		autoClosingBrackets: EditorAutoClosingStrategy,
		autoClosingQuotes: EditorAutoClosingStrategy,
		autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>,
		model: ICursorSimpleModel,
		selections: Selection[],
		autoClosedCharacters: Range[]
	): boolean {
		if (autoClosingBrackets === 'never' && autoClosingQuotes === 'never') {
			return false;
		}
		if (autoClosingDelete === 'never') {
			return false;
		}

		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];
			const position = selection.getPosition();

			if (!selection.isEmpty()) {
				return false;
			}

			const lineText = model.getLineContent(position.lineNumber);
			if (position.column < 2 || position.column >= lineText.length + 1) {
				return false;
			}
			const character = lineText.charAt(position.column - 2);

			const autoClosingPairCandidates = autoClosingPairsOpen.get(character);
			if (!autoClosingPairCandidates) {
				return false;
			}

			if (isQuote(character)) {
				if (autoClosingQuotes === 'never') {
					return false;
				}
			} else {
				if (autoClosingBrackets === 'never') {
					return false;
				}
			}

			const afterCharacter = lineText.charAt(position.column - 1);

			let foundAutoClosingPair = false;
			for (const autoClosingPairCandidate of autoClosingPairCandidates) {
				if (autoClosingPairCandidate.open === character && autoClosingPairCandidate.close === afterCharacter) {
					foundAutoClosingPair = true;
				}
			}
			if (!foundAutoClosingPair) {
				return false;
			}

			// Must delete the pair only if it was automatically inserted by the editor
			if (autoClosingDelete === 'auto') {
				let found = false;
				for (let j = 0, lenJ = autoClosedCharacters.length; j < lenJ; j++) {
					const autoClosedCharacter = autoClosedCharacters[j];
					if (position.lineNumber === autoClosedCharacter.startLineNumber && position.column === autoClosedCharacter.startColumn) {
						found = true;
						break;
					}
				}
				if (!found) {
					return false;
				}
			}
		}

		return true;
	}

	private static _runAutoClosingPairDelete(config: CursorConfiguration, model: ICursorSimpleModel, selections: Selection[]): [boolean, ICommand[]] {
		let commands: ICommand[] = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			const position = selections[i].getPosition();
			const deleteSelection = new Range(
				position.lineNumber,
				position.column - 1,
				position.lineNumber,
				position.column + 1
			);
			commands[i] = new ReplaceCommand(deleteSelection, '');
		}
		return [true, commands];
	}

	public static deleteLeft(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ICursorSimpleModel, selections: Selection[], autoClosedCharacters: Range[]): [boolean, Array<ICommand | null>] {
		if (this.isAutoClosingPairDelete(config.autoClosingDelete, config.autoClosingBrackets, config.autoClosingQuotes, config.autoClosingPairs.autoClosingPairsOpenByEnd, model, selections, autoClosedCharacters)) {
			return this._runAutoClosingPairDelete(config, model, selections);
		}

		const commands: Array<ICommand | null> = [];
		let shouldPushStackElementBefore = (prevEditOperationType !== EditOperationType.DeletingLeft);
		for (let i = 0, len = selections.length; i < len; i++) {
			let deleteRange = DeleteOperations.getDeleteRange(selections[i], model, config);

			// Ignore empty delete ranges, as they have no effect
			// They happen if the cursor is at the beginning of the file.
			if (deleteRange.isEmpty()) {
				commands[i] = null;
				continue;
			}

			if (deleteRange.startLineNumber !== deleteRange.endLineNumber) {
				shouldPushStackElementBefore = true;
			}

			commands[i] = new ReplaceCommand(deleteRange, '');
		}
		return [shouldPushStackElementBefore, commands];

	}

	private static getDeleteRange(selection: Selection, model: ICursorSimpleModel, config: CursorConfiguration,): Range {
		if (!selection.isEmpty()) {
			return selection;
		}

		const position = selection.getPosition();

		// Unintend when using tab stops and cursor is within indentation
		if (config.useTabStops && position.column > 1) {
			const lineContent = model.getLineContent(position.lineNumber);

			const firstNonWhitespaceIndex = strings.firstNonWhitespaceIndex(lineContent);
			const lastIndentationColumn = (
				firstNonWhitespaceIndex === -1
					? /* entire string is whitespace */ lineContent.length + 1
					: firstNonWhitespaceIndex + 1
			);

			if (position.column <= lastIndentationColumn) {
				const fromVisibleColumn = CursorColumns.visibleColumnFromColumn2(config, model, position);
				const toVisibleColumn = CursorColumns.prevIndentTabStop(fromVisibleColumn, config.indentSize);
				const toColumn = CursorColumns.columnFromVisibleColumn2(config, model, position.lineNumber, toVisibleColumn);
				return new Range(position.lineNumber, toColumn, position.lineNumber, position.column);
			}
		}

		return Range.fromPositions(DeleteOperations.decreasePositionInModelBy1Column(position, model) || position, position);
	}

	private static decreasePositionInModelBy1Column(position: Position, model: ICursorSimpleModel): Position | undefined {
		if (position.column > 1) {
			return position.delta(0, -1);
		} else if (position.lineNumber > 1) {
			const newLine = position.lineNumber - 1;
			return new Position(newLine, model.getLineMaxColumn(newLine));
		} else {
			return undefined;
		}
	}

	public static cut(config: CursorConfiguration, model: ICursorSimpleModel, selections: Selection[]): EditOperationResult {
		let commands: Array<ICommand | null> = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];

			if (selection.isEmpty()) {
				if (config.emptySelectionClipboard) {
					// This is a full line cut

					let position = selection.getPosition();

					let startLineNumber: number,
						startColumn: number,
						endLineNumber: number,
						endColumn: number;

					if (position.lineNumber < model.getLineCount()) {
						// Cutting a line in the middle of the model
						startLineNumber = position.lineNumber;
						startColumn = 1;
						endLineNumber = position.lineNumber + 1;
						endColumn = 1;
					} else if (position.lineNumber > 1) {
						// Cutting the last line & there are more than 1 lines in the model
						startLineNumber = position.lineNumber - 1;
						startColumn = model.getLineMaxColumn(position.lineNumber - 1);
						endLineNumber = position.lineNumber;
						endColumn = model.getLineMaxColumn(position.lineNumber);
					} else {
						// Cutting the single line that the model contains
						startLineNumber = position.lineNumber;
						startColumn = 1;
						endLineNumber = position.lineNumber;
						endColumn = model.getLineMaxColumn(position.lineNumber);
					}

					let deleteSelection = new Range(
						startLineNumber,
						startColumn,
						endLineNumber,
						endColumn
					);

					if (!deleteSelection.isEmpty()) {
						commands[i] = new ReplaceCommand(deleteSelection, '');
					} else {
						commands[i] = null;
					}
				} else {
					// Cannot cut empty selection
					commands[i] = null;
				}
			} else {
				commands[i] = new ReplaceCommand(selection, '');
			}
		}
		return new EditOperationResult(EditOperationType.Other, commands, {
			shouldPushStackElementBefore: true,
			shouldPushStackElementAfter: true
		});
	}
}
2:  "name": "code-oss-dev",
3:  "version": "1.57.0",
4:  "distro": "295947422e138a150d3fe7de5c2347039fea9540",
5:  "author": {
6:    "name": "Microsoft Corporation"
8:  "license": "MIT",
9:  "main": "./out/main",
10:  "private": true,
11:  "scripts": {
12:    "test": "mocha",
13:    "test-browser": "node test/unit/browser/index.js",
14:    "preinstall": "node build/npm/preinstall.js",
15:    "postinstall": "node build/npm/postinstall.js",
16:    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
17:    "watch": "npm-run-all -lp watch-client watch-extensions watch-extension-media",
18:    "watchd": "deemon yarn watch",
19:    "watch-webd": "deemon yarn watch-web",
20:    "kill-watchd": "deemon --kill yarn watch",
21:    "kill-watch-webd": "deemon --kill yarn watch-web",
22:    "restart-watchd": "deemon --restart yarn watch",
23:    "restart-watch-webd": "deemon --restart yarn watch-web",
24:    "watch-client": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-client",
25:    "watch-clientd": "deemon yarn watch-client",
26:    "kill-watch-clientd": "deemon --kill yarn watch-client",
27:    "watch-extensions": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-extensions",
28:    "watch-extension-media": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-extension-media",
29:    "watch-extensionsd": "deemon yarn watch-extensions",
30:    "kill-watch-extensionsd": "deemon --kill yarn watch-extensions",
31:    "watch-extension-mediad": "deemon yarn watch-extension-media",
32:    "kill-watch-extension-mediad": "deemon --kill yarn watch-extension-media",
33:    "mocha": "mocha test/unit/node/all.js --delay",
34:    "precommit": "node build/hygiene.js",
35:    "gulp": "node --max_old_space_size=8192 ./node_modules/gulp/bin/gulp.js",
36:    "electron": "node build/lib/electron",
37:    "7z": "7z",
38:    "update-grammars": "node build/npm/update-all-grammars.js",
39:    "update-localization-extension": "node build/npm/update-localization-extension.js",
40:    "smoketest": "cd test/smoke && yarn compile && node test/index.js",
41:    "smoketest-no-compile": "cd test/smoke && node test/index.js",
42:    "download-builtin-extensions": "node build/lib/builtInExtensions.js",
43:    "download-builtin-extensions-cg": "node build/lib/builtInExtensionsCG.js",
44:    "monaco-compile-check": "tsc -p src/tsconfig.monaco.json --noEmit",
45:    "tsec-compile-check": "node node_modules/tsec/bin/tsec -p src/tsconfig.tsec.json",
46:    "valid-layers-check": "node build/lib/layersChecker.js",
47:    "update-distro": "node build/npm/update-distro.js",
48:    "web": "node resources/web/code-web.js",
49:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
50:    "watch-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-web",
51:    "eslint": "node build/eslint",
52:    "playwright-install": "node build/azure-pipelines/common/installPlaywright.js",
53:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
54:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
55:    "minify-vscode": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode",
56:    "minify-vscode-reh": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode-reh",
57:    "minify-vscode-reh-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode-reh-web",
58:    "hygiene": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js hygiene",
59:    "core-ci": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js core-ci",
60:    "extensions-ci": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js extensions-ci"
62:  "dependencies": {
63:    "applicationinsights": "1.0.8",

~~~

#### 2. bash

~~~
cat src/vs/editor/common/controller/cursorMoveOperations.ts | head -120; grep -n "export function\|GraphemeBreak" src/vs/base/common/strings.ts; grep -rniE "emoji|1F3F|surrogate|19390|grapheme" src/vs/editor/test src/vs/base/test/common/strings.test.ts src/vs/editor/contrib --include=*.ts | cut -c1-220 | head -60
~~~

**Result 2**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { CursorColumns, CursorConfiguration, ICursorSimpleModel, SingleCursorState } from 'vs/editor/common/controller/cursorCommon';
import { Position } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import * as strings from 'vs/base/common/strings';
import { Constants } from 'vs/base/common/uint';
import { AtomicTabMoveOperations, Direction } from 'vs/editor/common/controller/cursorAtomicMoveOperations';

export class CursorPosition {
	_cursorPositionBrand: void;

	public readonly lineNumber: number;
	public readonly column: number;
	public readonly leftoverVisibleColumns: number;

	constructor(lineNumber: number, column: number, leftoverVisibleColumns: number) {
		this.lineNumber = lineNumber;
		this.column = column;
		this.leftoverVisibleColumns = leftoverVisibleColumns;
	}
}

export class MoveOperations {

	public static leftPosition(model: ICursorSimpleModel, lineNumber: number, column: number): Position {
		if (column > model.getLineMinColumn(lineNumber)) {
			column = column - strings.prevCharLength(model.getLineContent(lineNumber), column - 1);
		} else if (lineNumber > 1) {
			lineNumber = lineNumber - 1;
			column = model.getLineMaxColumn(lineNumber);
		}
		return new Position(lineNumber, column);
	}

	public static leftPositionAtomicSoftTabs(model: ICursorSimpleModel, lineNumber: number, column: number, tabSize: number): Position {
		const minColumn = model.getLineMinColumn(lineNumber);
		const lineContent = model.getLineContent(lineNumber);
		const newPosition = AtomicTabMoveOperations.atomicPosition(lineContent, column - 1, tabSize, Direction.Left);
		if (newPosition === -1 || newPosition + 1 < minColumn) {
			return this.leftPosition(model, lineNumber, column);
		}
		return new Position(lineNumber, newPosition + 1);
	}

	public static left(config: CursorConfiguration, model: ICursorSimpleModel, lineNumber: number, column: number): CursorPosition {
		const pos = config.stickyTabStops
			? MoveOperations.leftPositionAtomicSoftTabs(model, lineNumber, column, config.tabSize)
			: MoveOperations.leftPosition(model, lineNumber, column);
		return new CursorPosition(pos.lineNumber, pos.column, 0);
	}

	public static moveLeft(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, inSelectionMode: boolean, noOfColumns: number): SingleCursorState {
		let lineNumber: number,
			column: number;

		if (cursor.hasSelection() && !inSelectionMode) {
			// If we are in selection mode, move left without selection cancels selection and puts cursor at the beginning of the selection
			lineNumber = cursor.selection.startLineNumber;
			column = cursor.selection.startColumn;
		} else {
			let r = MoveOperations.left(config, model, cursor.position.lineNumber, cursor.position.column - (noOfColumns - 1));
			lineNumber = r.lineNumber;
			column = r.column;
		}

		return cursor.move(inSelectionMode, lineNumber, column, 0);
	}

	public static rightPosition(model: ICursorSimpleModel, lineNumber: number, column: number): Position {
		if (column < model.getLineMaxColumn(lineNumber)) {
			column = column + strings.nextCharLength(model.getLineContent(lineNumber), column - 1);
		} else if (lineNumber < model.getLineCount()) {
			lineNumber = lineNumber + 1;
			column = model.getLineMinColumn(lineNumber);
		}
		return new Position(lineNumber, column);
	}

	public static rightPositionAtomicSoftTabs(model: ICursorSimpleModel, lineNumber: number, column: number, tabSize: number, indentSize: number): Position {
		const lineContent = model.getLineContent(lineNumber);
		const newPosition = AtomicTabMoveOperations.atomicPosition(lineContent, column - 1, tabSize, Direction.Right);
		if (newPosition === -1) {
			return this.rightPosition(model, lineNumber, column);
		}
		return new Position(lineNumber, newPosition + 1);
	}

	public static right(config: CursorConfiguration, model: ICursorSimpleModel, lineNumber: number, column: number): CursorPosition {
		const pos = config.stickyTabStops
			? MoveOperations.rightPositionAtomicSoftTabs(model, lineNumber, column, config.tabSize, config.indentSize)
			: MoveOperations.rightPosition(model, lineNumber, column);
		return new CursorPosition(pos.lineNumber, pos.column, 0);
	}

	public static moveRight(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, inSelectionMode: boolean, noOfColumns: number): SingleCursorState {
		let lineNumber: number,
			column: number;

		if (cursor.hasSelection() && !inSelectionMode) {
			// If we are in selection mode, move right without selection cancels selection and puts cursor at the end of the selection
			lineNumber = cursor.selection.endLineNumber;
			column = cursor.selection.endColumn;
		} else {
			let r = MoveOperations.right(config, model, cursor.position.lineNumber, cursor.position.column + (noOfColumns - 1));
			lineNumber = r.lineNumber;
			column = r.column;
		}

		return cursor.move(inSelectionMode, lineNumber, column, 0);
	}

	public static down(config: CursorConfiguration, model: ICursorSimpleModel, lineNumber: number, column: number, leftoverVisibleColumns: number, count: number, allowMoveOnLastLine: boolean): CursorPosition {
		const currentVisibleColumn = CursorColumns.visibleColumnFromColumn(model.getLineContent(lineNumber), column, config.tabSize) + leftoverVisibleColumns;
		const lineCount = model.getLineCount();
		const wasOnLastPosition = (lineNumber === lineCount && column === model.getLineMaxColumn(lineNumber));

9:export function isFalsyOrWhitespace(str: string | undefined): boolean {
24:export function format(value: string, ...args: any[]): string {
40:export functio
...[5172 characters omitted]...
rstLetter(str: string): string {
885:export function getNLines(str: string, n = 1): string {
910:export function singleLetterHash(n: number): string {
924:export function getGraphemeBreakType(codePoint: number): GraphemeBreakType {
925:	const graphemeBreakTree = GraphemeBreakTree.getInstance();
926:	return graphemeBreakTree.getGraphemeBreakType(codePoint);
929:export function breakBetweenGraphemeBreakType(breakTypeA: GraphemeBreakType, breakTypeB: GraphemeBreakType): boolean {
933:	if (breakTypeA === GraphemeBreakType.Other) {
934:		// see https://www.unicode.org/Public/13.0.0/ucd/auxiliary/GraphemeBreakTest-13.0.0d10.html#table
935:		return (breakTypeB !== GraphemeBreakType.Extend && breakTypeB !== GraphemeBreakType.SpacingMark);
942:	if (breakTypeA === GraphemeBreakType.CR) {
943:		if (breakTypeB === GraphemeBreakType.LF) {
947:	if (breakTypeA === GraphemeBreakType.Control || breakTypeA === GraphemeBreakType.CR || breakTypeA === GraphemeBreakType.LF) {
950:	if (breakTypeB === GraphemeBreakType.Control || breakTypeB === GraphemeBreakType.CR || breakTypeB === GraphemeBreakType.LF) {
958:	if (breakTypeA === GraphemeBreakType.L) {
959:		if (breakTypeB === GraphemeBreakType.L || breakTypeB === GraphemeBreakType.V || breakTypeB === GraphemeBreakType.LV || breakTypeB === GraphemeBreakType.LVT) {
963:	if (breakTypeA === GraphemeBreakType.LV || breakTypeA === GraphemeBreakType.V) {
964:		if (breakTypeB === GraphemeBreakType.V || breakTypeB === GraphemeBreakType.T) {
968:	if (breakTypeA === GraphemeBreakType.LVT || breakTypeA === GraphemeBreakType.T) {
969:		if (breakTypeB === GraphemeBreakType.T) {
976:	if (breakTypeB === GraphemeBreakType.Extend || breakTypeB === GraphemeBreakType.ZWJ) {
984:	if (breakTypeB === GraphemeBreakType.SpacingMark) {
987:	if (breakTypeA === GraphemeBreakType.Prepend) {
993:	if (breakTypeA === GraphemeBreakType.ZWJ && breakTypeB === GraphemeBreakType.Extended_Pictographic) {
1000:	if (breakTypeA === GraphemeBreakType.Regional_Indicator && breakTypeB === GraphemeBreakType.Regional_Indicator) {
1009:export const enum GraphemeBreakType {
1027:class GraphemeBreakTree {
1029:	private static _INSTANCE: GraphemeBreakTree | null = null;
1030:	public static getInstance(): GraphemeBreakTree {
1031:		if (!GraphemeBreakTree._INSTANCE) {
1032:			GraphemeBreakTree._INSTANCE = new GraphemeBreakTree();
1034:		return GraphemeBreakTree._INSTANCE;
1040:		this._data = getGraphemeBreakRawData();
1043:	public getGraphemeBreakType(codePoint: number): GraphemeBreakType {
1047:				return GraphemeBreakType.LF;
1050:				return GraphemeBreakType.CR;
1052:			return GraphemeBreakType.Control;
1056:			return GraphemeBreakType.Other;
1075:		return GraphemeBreakType.Other;
1079:function getGraphemeBreakRawData(): number[] {
src/vs/editor/test/browser/controller/cursor.test.ts:256:	test('move left with surrogate pair', () => {
src/vs/editor/test/browser/controller/cursor.test.ts:303:	test('move right with surrogate pair', () => {
src/vs/editor/test/browser/controller/cursor.test.ts:879:	test('grapheme breaking', () => {
src/vs/editor/test/browser/controller/cursor.test.ts:1916:	test('issue #12950: Cannot Double Click To Insert Emoji Using OSX Emoji Panel', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:126:	function testDeduceInput(prevState: TextAreaState | null, value: string, selectionStart: number, selectionEnd: number, couldBeEmojiInput: boolean, expected
src/vs/editor/test/browser/controller/textAreaState.test.ts:135:		let actual = TextAreaState.deduceInput(prevState, newState, couldBeEmojiInput);
src/vs/editor/test/browser/controller/textAreaState.test.ts:437:	test('issue #4271 (example 1) - When inserting an emoji on OSX, it is placed two spaces left of the cursor', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:438:		// The OSX emoji inserter inserts emojis at random positions in the text, unrelated to where the cursor is.
src/vs/editor/test/browser/controller/textAreaState.test.ts:467:	test('issue #4271 (example 2) - When inserting an emoji on OSX, it is placed two spaces left of the cursor', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:468:		// The OSX emoji inserter inserts emojis at random positions in the text, unrelated to where the cursor is.
src/vs/editor/test/browser/controller/textAreaState.test.ts:481:	test('issue #4271 (example 3) - When inserting an emoji on OSX, it is placed two spaces left of the cursor', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:482:		// The OSX emoji inserter inserts emojis at random positions in the text, unrelated to where the cursor is.
src/vs/editor/test/browser/controller/textAreaState.test.ts:495:	// an example of an emoji missed by the regex but which has the FE0F variant 16 hint
src/vs/editor/test/browser/controller/textAreaState.test.ts:496:	test('issue #4271 (example 4) - When inserting an emoji on OSX, it is placed two spaces left of the cursor', () => {
src/vs/editor/test/browser/controller/textAreaState.test.ts:497:		// The OSX emoji inserter inserts emojis at random positions in the text, unrelated to where the cursor is.
src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts:644:	test('issue #20624: Unaligned surrogate pairs are corrupted at multiples of 50 columns', () => {
src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts:1600:	test('issue #37208: Collapsing bullet point containing emoji in Markdown document results in [??] character', () => {
src/vs/editor/test/common/model/textModel.test.ts:692:	test('validatePosition around high-low surrogate pairs 1', () => {
src/vs/editor/test/common/model/textModel.test.ts:719:	test('validatePosition around high-low surrogate pairs 2', () => {
src/vs/editor/test/common/model/textModel.test.ts:765:	test('validateRange around high-low surrogate pairs 1', () => {
src/vs/editor/test/common/model/textModel.test.ts:793:	test('validateRange around high-low surrogate pairs 2', () => {
src/vs/editor/test/common/model/textModelSearch.test.ts:785:	test('issue #100134. Zero-length matches should properly step over surrogate pairs', () => {
src/vs/editor/test/common/model/textModelSearch.test.ts:786:		// 1[Laptop]1 - there shoud be no matches inside of [Laptop] emoji
src/vs/editor/test/common/model/textModelSearch.test.ts:796:		// 1[Hacker Cat]1 = 1[Cat Face][ZWJ][Laptop]1 - there shoud be matches between emoji and ZWJ
src/vs/editor/test/common/model/textModelSearch.test.ts:797:		// there shoud be no matches inside of [Cat Face] and [Laptop] emoji
src/vs/editor/test/common/model/editableTextModel.test.ts:118:	test('high-low surrogates 1', () => {
src/vs/editor/test/common/model/editableTextModel.test.ts:136:	test('high-low surrogates 2', () => {
src/vs/editor/test/common/model/editableTextModel.test.ts:154:	test('high-low surrogates 3', () => {
src/vs/editor/test/common/model/editableTextModel.test.ts:172:	test('high-low surrogates 4', () => {
src/vs/editor/test/common/model/model.test.ts:467:	test('issue #61296: VS code freezes when editing CSS file with emoji', () => {
src/vs/editor/test/common/viewModel/monospaceLineBreaksComputer.test.ts:272:	test('issue #75494: surrogate pairs', () => {
src/vs/editor/test/common/viewModel/monospaceLineBreaksComputer.test.ts:277:	test('issue #75494: surrogate pairs overrun 1', () => {
src/vs/editor/test/common/viewModel/monospaceLineBreaksComputer.test.ts:282:	test('issue #75494: surrogate pairs overrun 2', () => {
src/vs/base/test/common/strings.test.ts:200:	test('containsEmoji', () => {
src/vs/base/test/common/strings.test.ts:201:		assert.strictEqual(strings.containsEmoji('a'), false);
src/vs/base/test/common/strings.test.ts:202:		assert.strictEqual(strings.containsEmoji(''), false);
src/vs/base/test/common/strings.test.ts:203:		assert.strictEqual(strings.containsEmoji(strings.UTF8_BOM_CHARACTER + 'a'), false);
src/vs/base/test/common/strings.test.ts:204:		assert.strictEqual(strings.containsEmoji('hello world!'), false);
src/vs/base/test/common/strings.test.ts:205:		assert.strictEqual(strings.containsEmoji('هناك حقيقة مثبتة منذ زمن طويل'), false);
src/vs/base/test/common/strings.test.ts:206:		assert.strictEqual(strings.containsEmoji('זוהי עובדה מבוססת שדעתו'), false);
src/vs/base/test/common/strings.test.ts:208:		assert.strictEqual(strings.containsEmoji('a📚📚b'), true);
src/vs/base/test/common/strings.test.ts:209:		assert.strictEqual(strings.containsEmoji('1F600 # 😀 grinning face'), true);
src/vs/base/test/common/strings.test.ts:210:		assert.strictEqual(strings.containsEmoji('1F47E # 👾 alien monster'), true);
src/vs/base/test/common/strings.test.ts:211:		assert.strictEqual(strings.containsEmoji('1F467 1F3FD # 👧🏽 girl: medium skin tone'), true);
src/vs/base/test/common/strings.test.ts:212:		assert.strictEqual(strings.containsEmoji('26EA # ⛪ church'), true);
src/vs/base/test/common/strings.test.ts:213:		assert.strictEqual(strings.containsEmoji('231B # ⌛ hourglass'), true);
src/vs/base/test/common/strings.test.ts:214:		assert.strictEqual(strings.containsEmoji('2702 # ✂ scissors'), true);
src/vs/base/test/common/strings.test.ts:215:		assert.strictEqual(strings.containsEmoji('1F1F7 1F1F4  # 🇷🇴 Romania'), true);
src/vs/base/test/common/strings.test.ts:218:	test('issue #115221: isEmojiImprecise misses ⭐', () => {
src/vs/base/test/common/strings.test.ts:220:		assert.strictEqual(strings.isEmojiImprecise(codePoint), true);
src/vs/base/test/common/strings.test.ts:422:	test('getGraphemeBreakType', () => {
src/vs/base/test/common/strings.test.ts:423:		assert.strictEqual(strings.getGraphemeBreakType(0xBC1), strings.GraphemeBreakType.SpacingMark);
src/vs/editor/contrib/suggest/suggestModel.ts:23:import { isLowSurrogate, isHighSurrogate, getLeadingWhitespace } from 'vs/base/common/strings';
src/vs/editor/contrib/suggest/suggestModel.ts:224:			if (isLowSurrogate(text.charCodeAt(text.length - 1))) {
src/vs/editor/contrib/suggest/suggestModel.ts:225:				if (isHighSurrogate(text.charCodeAt(text.length - 2))) {

~~~

#### 3. bash

~~~
git log --oneline -8 -- src/vs/editor/common/controller/cursorDeleteOperations.ts; git log --oneline -8 -S'decreasePositionInModelBy1Column'; git log --oneline -5 -S'122914'; grep -n "122914\|deleteLeft\|DeleteLeft" -r src/vs/editor src/vs/workbench --include=*.ts | cut -c1-200; grep -n "" src/vs/base/common/strings.ts | sed -n '265,480p'
~~~

#### 4. bash

~~~
sed -n 480,720p src/vs/base/common/strings.ts | cut -c1-400; sed -n 915,1080p src/vs/base/common/strings.ts; sed -n 415,440p src/vs/base/test/common/strings.test.ts; sed -n 870,925p src/vs/editor/test/browser/controller/cursor.test.ts; ls; ls out | head; ls test/unit; cat .mocharc* test/mocha* 2>/dev/null
~~~

#### 5. bash

~~~
grep -n "122914" -A45 src/vs/editor/test/browser/controller/cursor.test.ts; grep -n "isEmojiImprecise\|getNextCodePoint\|getPrevCodePoint\|prevCharLength" -r src/vs --include=*.ts
~~~

**Result 3**

~~~
exit code 0, 28.0s
3768c69aae Extract nested functions.
3410dd1729 Fixes #122914.
5efebbd4c4 Fixes #118270: Add new option to control deleting character pairs and delete by default only auto-inserted closing characters
d310cba731 Handle conflicting multi-char auto closing pairs (fixes #72177)
4a9caecfb8 Fixes #91855
37981d8fd5 Fixes #79430: Bring all auto-closing logic in one place which can now also handle multi-character auto-closing pairs
b164459bf8 Tweaks for #62079
5f70fddbfa Add editor.indentSize option
3410dd1729 Fixes #122914.
3410dd1729 Fixes #122914.
src/vs/editor/browser/controller/coreCommands.ts:1809:	export const DeleteLeft: EditorCommand = registerEditorCommand(new class extends CoreEditingCommand {
src/vs/editor/browser/controller/coreCommands.ts:1812:				id: 'deleteLeft',
src/vs/editor/browser/controller/coreCommands.ts:1825:			const [shouldPushStackElementBefore, commands] = DeleteOperations.deleteLeft(viewModel.getPrevEditOperationType(), viewModel.cursorConfig, view
src/vs/editor/common/controller/cursorDeleteOperations.ts:144:	public static deleteLeft(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ICursorSimpleModel, selections: Se
src/vs/editor/contrib/linkedEditing/test/linkedEditing.test..ts:356:		await editor.trigger('keyboard', 'deleteLeft', {});
src/vs/editor/contrib/linkedEditing/test/linkedEditing.test..ts:362:		await editor.trigger('keyboard', 'deleteLeft', {});
src/vs/editor/contrib/linkedEditing/test/linkedEditing.test..ts:413:		await editor.trigger('keyboard', 'deleteLeft', {});
src/vs/editor/contrib/linkedEditing/test/linkedEditing.test..ts:420:		await editor.trigger('keyboard', 'deleteLeft', {});
src/vs/editor/contrib/suggest/suggestModel.ts:291:			|| (e.source !== 'keyboard' && e.source !== 'deleteLeft')
src/vs/editor/contrib/suggest/test/suggestModel.test.ts:648:				CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:1362:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:1365:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:1368:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:1371:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:1667:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2464:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2590:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2593:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2596:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2599:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2602:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2605:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2612:	test('issue #122914: Left delete behavior in some languages is changed (useTabStops: false)', () => {
src/vs/editor/test/browser/controller/cursor.test.ts:2624:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2627:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2630:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2633:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2636:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:2639:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:3079:			// DeleteLeft removes just one whitespace
src/vs/editor/test/browser/controller/cursor.test.ts:3081:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:3098:			// DeleteLeft does not remove tab size, because some text exists before
src/vs/editor/test/browser/controller/cursor.test.ts:3100:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:3103:			// DeleteLeft removes tab size = 4
src/vs/editor/test/browser/controller/cursor.test.ts:3105:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:3108:			// DeleteLeft removes tab size = 4
src/vs/editor/test/browser/controller/cursor.test.ts:3109:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:3112:			// Undo DeleteLeft - get us back to original indentation
src/vs/editor/test/browser/controller/cursor.test.ts:3118:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:3121:			// DeleteLeft stops at tab stops even in mixed whitespace case
src/vs/editor/test/browser/controller/cursor.test.ts:3123:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:3126:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/
...[1374 characters omitted]...
wser/controller/cursor.test.ts:3192:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:3195:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5403:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5404:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5405:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5409:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5414:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5833:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5885:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5886:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5939:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5940:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5941:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5942:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5943:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5944:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5945:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5973:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5974:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5975:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5976:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5977:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5978:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:5979:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:6049:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:6050:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:6051:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:6052:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:6053:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
src/vs/editor/test/browser/controller/cursor.test.ts:6054:			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
265:export function compare(a: string, b: string): number {
266:	if (a < b) {
267:		return -1;
268:	} else if (a > b) {
269:		return 1;
270:	} else {
271:		return 0;
272:	}
273:}
274:
275:export function compareSubstring(a: string, b: string, aStart: number = 0, aEnd: number = a.length, bStart: number = 0, bEnd: number = b.length): number {
276:	for (; aStart < aEnd && bStart < bEnd; aStart++, bStart++) {
277:		let codeA = a.charCodeAt(aStart);
278:		let codeB = b.charCodeAt(bStart);
279:		if (codeA < codeB) {
280:			return -1;
281:		} else if (codeA > codeB) {
282:			return 1;
283:		}
284:	}
285:	const aLen = aEnd - aStart;
286:	const bLen = bEnd - bStart;
287:	if (aLen < bLen) {
288:		return -1;
289:	} else if (aLen > bLen) {
290:		return 1;
291:	}
292:	return 0;
293:}
294:
295:export function compareIgnoreCase(a: string, b: string): number {
296:	return compareSubstringIgnoreCase(a, b, 0, a.length, 0, b.length);
297:}
298:
299:export function compareSubstringIgnoreCase(a: string, b: string, aStart: number = 0, aEnd: number = a.length, bStart: number = 0, bEnd: number = b.length): number {
300:
301:	for (; aStart < aEnd && bStart < bEnd; aStart++, bStart++) {
302:
303:		let codeA = a.charCodeAt(aStart);
304:		let codeB = b.charCodeAt(bStart);
305:
306:		if (codeA === codeB) {
307:			// equal
308:			continue;
309:		}
310:
311:		const diff = codeA - codeB;
312:		if (diff === 32 && isUpperAsciiLetter(codeB)) { //codeB =[65-90] && codeA =[97-122]
313:			continue;
314:
315:		} else if (diff === -32 && isUpperAsciiLetter(codeA)) {  //codeB =[97-122] && codeA =[65-90]
316:			continue;
317:		}
318:
319:		if (isLowerAsciiLetter(codeA) && isLowerAsciiLetter(codeB)) {
320:			//
321:			return diff;
322:
323:		} else {
324:			return compareSubstring(a.toLowerCase(), b.toLowerCase(), aStart, aEnd, bStart, bEnd);
325:		}
326:	}
327:
328:	const aLen = aEnd - aStart;
329:	const bLen = bEnd - bStart;
330:
331:	if (aLen < bLen) {
332:		return -1;
333:	} else if (aLen > bLen) {
334:		return 1;
335:	}
336:
337:	return 0;
338:}
339:
340:export function isLowerAsciiLetter(code: number): boolean {
341:	return code >= CharCode.a && code <= CharCode.z;
342:}
343:
344:export function isUpperAsciiLetter(code: number): boolean {
345:	return code >= CharCode.A && code <= CharCode.Z;
346:}
347:
348:function isAsciiLetter(code: number): boolean {
349:	return isLowerAsciiLetter(code) || isUpperAsciiLetter(code);
350:}
351:
352:export function equalsIgnoreCase(a: string, b: string): boolean {
353:	return a.length === b.length && doEqualsIgnoreCase(a, b);
354:}
355:
356:function doEqualsIgnoreCase(a: string, b: string, stopAt = a.length): boolean {
357:	for (let i = 0; i < stopAt; i++) {
358:		const codeA = a.charCodeAt(i);
359:		const codeB = b.charCodeAt(i);
360:
361:		if (codeA === codeB) {
362:			continue;
363:		}
364:
365:		// a-z A-Z
366:		if (isAsciiLetter(codeA) && isAsciiLetter(codeB)) {
367:			const diff = Math.abs(codeA - codeB);
368:			if (diff !== 0 && diff !== 32) {
369:				return false;
370:			}
371:		}
372:
373:		// Any other charcode
374:		else {
375:			if (String.fromCharCode(codeA).toLowerCase() !== String.fromCharCode(codeB).toLowerCase()) {
376:				return false;
377:			}
378:		}
379:	}
380:
381:	return true;
382:}
383:
384:export function startsWithIgnoreCase(str: string, candidate: string): boolean {
385:	const candidateLength = candidate.length;
386:	if (candidate.length > str.length) {
387:		return false;
388:	}
389:
390:	return doEqualsIgnoreCase(str, candidate, candidateLength);
391:}
392:
393:/**
394: * @returns the length of the common prefix of the two strings.
395: */
396:export function commonPrefixLength(a: string, b: string): number {
397:
398:	let i: number,
399:		len = Math.min(a.length, b.length);
400:
401:	for (i = 0; i < len; i++) {
402:		if (a.charCodeAt(i) !== b.charCodeAt(i)) {
403:			return i;
404:		}
405:	}
406:
407:	return len;
408:}
409:
410:/**
411: * @returns the length of the common suffix of the two strings.
412: */
413:export function commonSuffixLength(a: string, b: string): number {
414:
415:	let i: number,
416:		len = Math.min(a.length, b.length);
417:
418:	const aLastIndex = a.length - 1;
419:	const bLastIndex = b.length - 1;
420:
421:	for (i = 0; i < len; i++) {
422:		if (a.charCodeAt(aLastIndex - i) !== b.charCodeAt(bLastIndex - i)) {
423:			return i;
424:		}
425:	}
426:
427:	return len;
428:}
429:
430:/**
431: * See http://en.wikipedia.org/wiki/Surrogate_pair
432: */
433:export function isHighSurrogate(charCode: number): boolean {
434:	return (0xD800 <= charCode && charCode <= 0xDBFF);
435:}
436:
437:/**
438: * See http://en.wikipedia.org/wiki/Surrogate_pair
439: */
440:export function isLowSurrogate(charCode: number): boolean {
441:	return (0xDC00 <= charCode && charCode <= 0xDFFF);
442:}
443:
444:/**
445: * See http://en.wikipedia.org/wiki/Surrogate_pair
446: */
447:export function computeCodePoint(highSurrogate: number, lowSurrogate: number): number {
448:	return ((highSurrogate - 0xD800) << 10) + (lowSurrogate - 0xDC00) + 0x10000;
449:}
450:
451:/**
452: * get the code point that begins at offset `offset`
453: */
454:export function getNextCodePoint(str: string, len: number, offset: number): number {
455:	const charCode = str.charCodeAt(offset);
456:	if (isHighSurrogate(charCode) && offset + 1 < len) {
457:		const nextCharCode = str.charCodeAt(offset + 1);
458:		if (isLowSurrogate(nextCharCode)) {
459:			return computeCodePoint(charCode, nextCharCode);
460:		}
461:	}
462:	return charCode;
463:}
464:
465:/**
466: * get the code point that ends right before offset `offset`
467: */
468:function getPrevCodePoint(str: string, offset: number): number {
469:	const charCode = str.charCodeAt(offset - 1);
470:	if (isLowSurrogate(charCode) && offset > 1) {
471:		const prevCharCode = str.charCodeAt(offset - 2);
472:		if (isHighSurrogate(prevCharCode)) {
473:			return computeCodePoint(prevCharCode, charCode);
474:		}
475:	}
476:	return charCode;
477:}
478:
479:export function nextCharLength(str: string, offset: number): number {
480:	const graphemeBreakTree = GraphemeBreakTree.getInstance();

~~~

**Result 4**

~~~
exit code 1, 0.2s
	const graphemeBreakTree = GraphemeBreakTree.getInstance();
	const initialOffset = offset;
	const len = str.length;

	const initialCodePoint = getNextCodePoint(str, len, offset);
	offset += (initialCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);

	let graphemeBreakType = graphemeBreakTree.getGraphemeBreakType(initialCodePoint);
	while (offset < len) {
		const nextCodePoint = getNextCodePoint(str, len, offset);
		const nextGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(nextCodePoint);
		if (breakBetweenGraphemeBreakType(graphemeBreakType, nextGraphemeBreakType)) {
			break;
		}
		offset += (nextCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
		graphemeBreakType = nextGraphemeBreakType;
	}

	return (offset - initialOffset);
}

export function prevCharLength(str: string, offset: number): number {
	const graphemeBreakTree = GraphemeBreakTree.getInstance();
	const initialOffset = offset;

	const initialCodePoint = getPrevCodePoint(str, offset);
	offset -= (initialCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);

	let graphemeBreakType = graphemeBreakTree.getGraphemeBreakType(initialCodePoint);
	while (offset > 0) {
		const prevCodePoint = getPrevCodePoint(str, offset);
		const prevGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(prevCodePoint);
		if (breakBetweenGraphemeBreakType(prevGraphemeBreakType, graphemeBreakType)) {
			break;
		}
		offset -= (prevCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
		graphemeBreakType = prevGraphemeBreakType;
	}

	return (initialOffset - offset);
}

function _getCharContainingOffset(str: string, offset: number): [number, number] {
	const graphemeBreakTree = GraphemeBreakTree.getInstance();
	const len = str.length;
	const initialOffset = offset;
	const initialCodePoint = getNextCodePoint(str, len, offset);
	const initialGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(initialCodePoint);
	offset += (initialCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);

	// extend to the right
	let graphemeBreakType = initialGraphemeBreakType;
	while (offset < len) {
		const nextCodePoint = getNextCodePoint(str, len, offset);
		const nextGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(nextCodePoint);
		if (breakBetweenGraphemeBreakType(graphemeBreakType, nextGraphemeBreakType)) {
			break;
		}
		offset += (nextCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
		graphemeBreakType = nextGraphemeBreakType;
	}
	const endOffset = offset;

	// extend to the left
	offset = initialOffset;
	graphemeBreakType = initialGraphemeBreakType;
	while (offset > 0) {
		const prevCodePoint = getPrevCodePoint(str, offset);
		const prevGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(prevCodePoint);
		if (breakBetweenGraphemeBreakType(prevGraphemeBreakType, graphemeBreakType)) {
			break;
		}
		offset -= (prevCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
		graphemeBreakType = prevGraphemeBreakType;
	}

	return [offset, endOffset];
}

export function getCharContainingOffset(str: string, offset: number): [number, number] {
	if (offset > 0 && isLowSurrogate(str.charCodeAt(offset))) {
		return _getCharContainingOffset(str, offset - 1);
	}
	return _getCharContainingOffset(str, offset);
}

/**
 * A manual encoding of `str` to UTF8.
 * Use only in environments which do not offer native conversion methods!
 */
export function encodeUTF8(str: string): Uint8Array {
	const strLen = str.length;

	// See https://en.wikipedia.org/wiki/UTF-8

	// first loop to establish needed buffer size
	let neededSize = 0;
	let strOffset = 0;
	while (strOffset < strLen) {
		const codePoint = getNextCodePoint(str, strLen, strOffset);
		strOffset += (codePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);

		if (codePoint < 0x0080) {
			neededSize += 1;
		} else if (codePoint < 0x0800) {
			neededSize += 2;
		} else if (codePoint < 0x10000) {
			neededSize += 3;
		} else {
			neededSize += 4;
		}
	}

	// second loop to actually encode
	const arr = new Uint8Array(neededSize);
	strOffset = 0;
	let arrOffset = 0;
	while (strOffset < strLen) {
		const codePoint = getNextCodePoint(str, strLen, strOffset);
		strOffset += (codePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);

		if (codePoint < 0x0080) {
			arr[arrOffset++] = codePoint;
		} else if (codePoint < 0x0800) {
			arr[arrOffset++] = 0b11000000 | ((codePoint & 0b00000000000000000000011111000000) >>> 6);
			arr[arrOffset++] = 0b10000000 | ((codePoint & 0b00000000000000000000000000111111) >>> 0);
		} else if (codePoint < 0x10000) {
			arr[arrOffset++] = 0b11100000 | ((codePoint & 0b00000000000000001111000000000000) >>> 12);
			arr[arrOffset++] = 0b10000000 | ((codePoint & 0b00000000000000000000111111000000) >>> 6);
			arr[arrOffset++] = 0b10000000 | ((codePoint & 0b00000000000000000000000000111111) >>> 0);
		} else {
			arr[arrOffset++] = 0b11110000 | ((codePoint & 0b00000000000111000000000000000000) >>> 18);
			arr[arrOffset++] = 0b10000000 | ((codePoint & 0b00000000000000111111000000000000) >>> 12);
			arr[arrOffset++] = 0b10000000 | ((codePoint & 0b00000000000000000000111111000000) >>> 6);
			arr[arrOffset++] = 0b10000000 | ((codePoint & 0b00000000000000000000000000111111) >>> 0);
		}
	}

	return arr;
}

/**
 * A manual decoding of a UTF8 string.
 * Use only in environments which do not offer native conversion methods!
 */
export function decodeUTF8(buffer: Uint8Array): string {
	// https://en.wikipedia.org/wiki/UTF-8

	const len = buffer.byteLength;
	const result: string[] = [];
	let offset = 0;
	while (offset < len) {
		const v0 = buffer[offset];
		let codePoint: number;
		if (v0 >= 0b11110000 && offset + 3 < len) {
			// 4 bytes
			codePoint = (
				(((buffer[offset++] & 0b00000111) << 18) >>> 0)
				| (((buffer[offset++] & 0b00111111) << 12) >>> 0)
				| (((buffer[offset++] & 0b00111111) << 6) >>> 0)
				| (((buffer[offset++] & 0b00111111) << 0) >>> 0)
			);
		} e
...[1014 characters omitted]...
2));
		} else {
			// illegal code point
			result.push(String.fromCharCode(0xFFFD));
		}
	}

	return result.join('');
}

/**
 * Generated using https://github.com/alexdima/unicode-utils/blob/master/generate-rtl-test.js
 */
const CONTAINS_RTL = /(?:[\u05BE\u05C0\u05C3\u05C6\u05D0-\u05F4\u0608\u060B\u060D\u061B-\u064A\u066D-\u066F\u0671-\u06D5\u06E5\u06E6\u06EE\u06EF\u06FA-\u0710\u0712-\u072F\u074D-\u07A5\u07B1-\u07EA\u07F4\u07F5\u07FA-\u0815\u081A\u0824\u0828\u0830-\u0858\u085E-\u08BD\u200F\uFB1D\uFB1F-\uFB28\uFB2A-\uFD3D\uFD50-\uFDFC\uFE70-\uFEFC]|\uD802[\uDC00-\uDD1B\uDD20-\uDE00\uDE10-\uDE33\uDE40-\uDEE4\uDEEB-\uD

/**
 * Returns true if `str` contains any Unicode character that is classified as "R" or "AL".
 */
export function containsRTL(str: string): boolean {
	return CONTAINS_RTL.test(str);
}

/**
 * Generated using https://github.com/alexdima/unicode-utils/blob/master/generate-emoji-test.js
 */
const CONTAINS_EMOJI = /(?:[\u231A\u231B\u23F0\u23F3\u2600-\u27BF\u2B50\u2B55]|\uD83C[\uDDE6-\uDDFF\uDF00-\uDFFF]|\uD83D[\uDC00-\uDE4F\uDE80-\uDEFC\uDFE0-\uDFEB]|\uD83E[\uDD00-\uDDFF\uDE70-\uDED6])/;

export function containsEmoji(str: string): boolean {
	return CONTAINS_EMOJI.test(str);
}

const IS_BASIC_ASCII = /^[\t\n\r\x20-\x7E]*$/;
/**
 * Returns true if `str` contains only basic ASCII characters in the range 32 - 126 (including 32 and 126) or \n, \r, \t
 */
export function isBasicASCII(str: string): boolean {
	return IS_BASIC_ASCII.test(str);
}

export const UNUSUAL_LINE_TERMINATORS = /[\u2028\u2029]/; // LINE SEPARATOR (LS) or PARAGRAPH SEPARATOR (PS)
/**
 * Returns true if `str` contains unusual line terminators, like LS or PS
 */
export function containsUnusualLineTerminators(str: string): boolean {
	return UNUSUAL_LINE_TERMINATORS.test(str);
}

export function containsFullWidthCharacter(str: string): boolean {
	for (let i = 0, len = str.length; i < len; i++) {
		if (isFullWidthCharacter(str.charCodeAt(i))) {
			return true;
		}
	if (n < LETTERS_CNT) {
		return String.fromCharCode(CharCode.a + n);
	}

	return String.fromCharCode(CharCode.A + n - LETTERS_CNT);
}

//#region Unicode Grapheme Break

export function getGraphemeBreakType(codePoint: number): GraphemeBreakType {
	const graphemeBreakTree = GraphemeBreakTree.getInstance();
	return graphemeBreakTree.getGraphemeBreakType(codePoint);
}

export function breakBetweenGraphemeBreakType(breakTypeA: GraphemeBreakType, breakTypeB: GraphemeBreakType): boolean {
	// http://www.unicode.org/reports/tr29/#Grapheme_Cluster_Boundary_Rules

	// !!! Let's make the common case a bit faster
	if (breakTypeA === GraphemeBreakType.Other) {
		// see https://www.unicode.org/Public/13.0.0/ucd/auxiliary/GraphemeBreakTest-13.0.0d10.html#table
		return (breakTypeB !== GraphemeBreakType.Extend && breakTypeB !== GraphemeBreakType.SpacingMark);
	}

	// Do not break between a CR and LF. Otherwise, break before and after controls.
	// GB3                                        CR × LF
	// GB4                       (Control | CR | LF) ÷
	// GB5                                           ÷ (Control | CR | LF)
	if (breakTypeA === GraphemeBreakType.CR) {
		if (breakTypeB === GraphemeBreakType.LF) {
			return false; // GB3
		}
	}
	if (breakTypeA === GraphemeBreakType.Control || breakTypeA === GraphemeBreakType.CR || breakTypeA === GraphemeBreakType.LF) {
		return true; // GB4
	}
	if (breakTypeB === GraphemeBreakType.Control || breakTypeB === GraphemeBreakType.CR || breakTypeB === GraphemeBreakType.LF) {
		return true; // GB5
	}

	// Do not break Hangul syllable sequences.
	// GB6                                         L × (L | V | LV | LVT)
	// GB7                                  (LV | V) × (V | T)
	// GB8                                 (LVT | T) × T
	if (breakTypeA === GraphemeBreakType.L) {
		if (breakTypeB === GraphemeBreakType.L || breakTypeB === GraphemeBreakType.V || breakTypeB === GraphemeBreakType.LV || breakTypeB === GraphemeBreakType.LVT) {
			return false; // GB6
		}
	}
	if (breakTypeA === GraphemeBreakType.LV || breakTypeA === GraphemeBreakType.V) {
		if (breakTypeB === GraphemeBreakType.V || breakTypeB === GraphemeBreakType.T) {
			return false; // GB7
		}
	}
	if (breakTypeA === GraphemeBreakType.LVT || breakTypeA === GraphemeBreakType.T) {
		if (breakTypeB === GraphemeBreakType.T) {
			return false; // GB8
		}
	}

	// Do not break before extending characters or ZWJ.
	// GB9                                           × (Extend | ZWJ)
	if (breakTypeB === GraphemeBreakType.Extend || breakTypeB === GraphemeBreakType.ZWJ) {
		return false; // GB9
	}

	// The GB9a and GB9b rules only apply to extended grapheme clusters:
	// Do not break before SpacingMarks, or after Prepend characters.
	// GB9a                                          × SpacingMark
	// GB9b                                  Prepend ×
	if (breakTypeB === GraphemeBreakType.SpacingMark) {
		return false; // GB9a
	}
	if (breakTypeA === GraphemeBreakType.Prepend) {
		return false; // GB9b
	}

	// Do not break within emoji modifier sequences or emoji zwj sequences.
	// GB11    \p{Extended_Pictographic} Extend* ZWJ × \p{Extended_Pictographic}
	if (breakTypeA === GraphemeBreakType.ZWJ && breakTypeB === GraphemeBreakType.Extended_Pictographic) {
		// Note: we are not implementing the rule entirely here to avoid introducing states
		return false; // GB11
	}

	// GB12                          sot (RI RI)* RI × RI
	// GB13                        [^RI] (RI RI)* RI × RI
	if (breakTypeA === GraphemeBreakType.Regional_Indicator && breakTypeB === GraphemeBreakType.Regional_Indicator) {
		// Note: we are not implementing the rule entirely here to avoid introducing states
		return false; // GB12 & GB13
	}

	// GB999                                     Any ÷ Any
	return true;
}

export const enum GraphemeBreakType {
	Other = 0,
	Prepend = 1,
	CR = 2,
	LF = 3,
	Control = 4,
	Extend = 5,
	Regional_Indicator = 6,
	SpacingMark = 7,
	L = 8,
	V = 9,
	T = 10,
	LV = 11,
	LVT = 12,
	ZWJ = 13,
	Extended_Pictographic = 14
}

class GraphemeBreakTree {

	private static _INSTANCE: GraphemeBreakTree | null = null;
	public static getInstance(): GraphemeBreakTree {
		if (!GraphemeBreakTree._INSTANCE) {
			GraphemeBreakTree._INSTANCE = new GraphemeBreakTree();
		}
		return GraphemeBreakTree._INSTANCE;
	}

	private readonly _data: number[];

	constructor() {
		this._data = getGraphemeBreakRawData();
	}

	public getGraphemeBreakType(codePoint: number): GraphemeBreakType {
		// !!! Let's make 7bit ASCII a bit faster: 0..31
		if (codePoint < 32) {
			if (codePoint === CharCode.LineFeed) {
				return GraphemeBreakType.LF;
			}
			if (codePoint === CharCode.CarriageReturn) {
				return GraphemeBreakType.CR;
			}
			return GraphemeBreakType.Control;
		}
		// !!! Let's make 7bit ASCII a bit faster: 32..126
		if (codePoint < 127) {
			return GraphemeBreakType.Other;
		}

		const data = this._data;
		const nodeCount = data.length / 3;
		let nodeIndex = 1;
		while (nodeIndex <= nodeCount) {
			if (codePoint < data[3 * nodeIndex]) {
				// go left
				nodeIndex = 2 * nodeIndex;
			} else if (codePoint > data[3 * nodeIndex + 1]) {
				// go right
				nodeIndex = 2 * nodeIndex + 1;
			} else {
				// hit
				return data[3 * nodeIndex + 2];
			}
		}

		return GraphemeBreakType.Other;
	}
}

function getGraphemeBreakRawData(): number[] {
	// generated using https://github.com/alexdima/unicode-utils/blob/master/generate-grapheme-break.js
		assertEncodeDecodeUTF8('ஂ', [224, 174, 130]);
		assertEncodeDecodeUTF8('\uffff', [239, 191, 191]);
		assertEncodeDecodeUTF8('\u10000', [225, 128, 128, 48]);
		assertEncodeDecodeUTF8('🧝', [240, 159, 167, 157]);

	});

	test('getGraphemeBreakType', () => {
		assert.strictEqual(strings.getGraphemeBreakType(0xBC1), strings.GraphemeBreakType.SpacingMark);
	});

	test('truncate', () => {
		assert.strictEqual('hello world', strings.truncate('hello world', 100));
		assert.strictEqual('hello…', strings.truncate('hello world', 5));
	});
});
				new Selection(3, 3, 3, 6),
				new Selection(4, 4, 4, 4),
			];

			assertCursor(viewModel, expectedSelections);

		});
	});

	test('grapheme breaking', () => {
		withTestCodeEditor([
			'abcabc',
			'ãããããã',
			'辻󠄀辻󠄀辻󠄀',
			'பு',
		], {}, (editor, viewModel) => {

			viewModel.setSelections('test', [new Selection(2, 1, 2, 1)]);
			moveRight(editor, viewModel);
			assertCursor(viewModel, new Position(2, 3));
			moveLeft(editor, viewModel);
			assertCursor(viewModel, new Position(2, 1));

			viewModel.setSelections('test', [new Selection(3, 1, 3, 1)]);
			moveRight(editor, viewModel);
			assertCursor(viewModel, new Position(3, 4));
			moveLeft(editor, viewModel);
			assertCursor(viewModel, new Position(3, 1));

			viewModel.setSelections('test', [new Selection(4, 1, 4, 1)]);
			moveRight(editor, viewModel);
			assertCursor(viewModel, new Position(4, 3));
			moveLeft(editor, viewModel);
			assertCursor(viewModel, new Position(4, 1));

			viewModel.setSelections('test', [new Selection(1, 3, 1, 3)]);
			moveDown(editor, viewModel);
			assertCursor(viewModel, new Position(2, 5));
			moveDown(editor, viewModel);
			assertCursor(viewModel, new Position(3, 4));
			moveUp(editor, viewModel);
			assertCursor(viewModel, new Position(2, 5));
			moveUp(editor, viewModel);
			assertCursor(viewModel, new Position(1, 3));

		});
	});

	test('issue #4905 - column select is biased to the right', () => {
		withTestCodeEditor([
			'var gulp = require("gulp");',
			'var path = require("path");',
			'var rimraf = require("rimraf");',
			'var isarray = require("isarray");',
			'var merge = require("merge-stream");',
			'var concat = require("gulp-concat");',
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
/bin/ls: cannot access 'out': No such file or directory
README.md
assert.js
browser
coverage.js
electron
fullJsonStreamReporter.js
node

~~~

**Result 5**

~~~
exit code 0, 0.2s
2612:	test('issue #122914: Left delete behavior in some languages is changed (useTabStops: false)', () => {
2613-		let model = createTextModel(
2614-			[
2615-				'สวัสดี'
2616-			].join('\n')
2617-		);
2618-
2619-		withTestCodeEditor(null, { model: model, useTabStops: false }, (editor, viewModel) => {
2620-			editor.setSelections([
2621-				new Selection(1, 7, 1, 7)
2622-			]);
2623-
2624-			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
2625-			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สวัสด');
2626-
2627-			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
2628-			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สวัส');
2629-
2630-			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
2631-			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สวั');
2632-
2633-			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
2634-			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'สว');
2635-
2636-			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
2637-			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'ส');
2638-
2639-			CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
2640-			assert.strictEqual(model.getValue(EndOfLinePreference.LF), '');
2641-		});
2642-
2643-		model.dispose();
2644-	});
2645-});
2646-
2647-suite('Editor Controller - Cursor Configuration', () => {
2648-
2649-	test('Cursor honors insertSpaces configuration on new line', () => {
2650-		usingCursor({
2651-			text: [
2652-				'    \tMy First Line\t ',
2653-				'\tMy Second Line',
2654-				'    Third Line',
2655-				'',
2656-				'1'
2657-			]
src/vs/editor/common/model/textModelSearch.ts:552:					if (strings.getNextCodePoint(text, textLength, this._searchRegex.lastIndex) > 0xFFFF) {
src/vs/editor/common/controller/cursorCommon.ts:427:			const codePoint = strings.getNextCodePoint(lineContent, endOffset, i);
src/vs/editor/common/controller/cursorCommon.ts:435:					const nextCodePoint = strings.getNextCodePoint(lineContent, endOffset, i);
src/vs/editor/common/controller/cursorCommon.ts:443:				if (strings.isFullWidthCharacter(codePoint) || strings.isEmojiImprecise(codePoint)) {
src/vs/editor/common/controller/cursorCommon.ts:460:			const codePoint = strings.getNextCodePoint(lineContent, endOffset, i);
src/vs/editor/common/controller/cursorCommon.ts:488:			const codePoint = strings.getNextCodePoint(lineContent, lineLength, i);
src/vs/editor/common/controller/cursorCommon.ts:497:					const nextCodePoint = strings.getNextCodePoint(lineContent, lineLength, i);
src/vs/editor/common/controller/cursorCommon.ts:505:				if (strings.isFullWidthCharacter(codePoint) || strings.isEmojiImprecise(codePoint)) {
src/vs/editor/common/controller/cursorMoveOperations.ts:31:			column = column - strings.prevCharLength(model.getLineContent(lineNumber), column - 1);
src/vs/base/common/strings.ts:454:export function getNextCodePoint(str: string, len: number, offset: number): number {
src/vs/base/common/strings.ts:468:function getPrevCodePoint(str: string, offset: number): number {
src/vs/base/common/strings.ts:484:	const initialCodePoint = getNextCodePoint(str, len, offset);
src/vs/base/common/strings.ts:489:		const nextCodePoint = getNextCodePoint(str, len, offset);
src/vs/base/common/strings.ts:501:export function prevCharLength(str: string, offset: number): number {
src/vs/base/common/strings.ts:505:	const initialCodePoint = getPrevCodePoint(str, offset);
src/vs/base/common/strings.ts:510:		const prevCodePoint = getPrevCodePoint(str, offset);
src/vs/base/common/strings.ts:526:	const initialCodePoint = getNextCodePoint(str, len, offset);
src/vs/base/common/strings.ts:533:		const nextCodePoint = getNextCodePoint(str, len, offset);
src/vs/base/common/strings.ts:547:		const prevCodePoint = getPrevCodePoint(str, offset);
src/vs/base/common/strings.ts:579:		const codePoint = getNextCodePoint(str, strLen, strOffset);
src/vs/base/common/strings.ts:598:		const codePoint = getNextCodePoint(str, strLen, strOffset);
src/vs/base/common/strings.ts:776:export function isEmojiImprecise(x: number): boolean {
src/vs/base/common/filters.ts:479:			if (strings.isEmojiImprecise(code)) {
src/vs/base/test/common/strings.test.ts:218:	test('issue #115221: isEmojiImprecise misses ⭐', () => {
src/vs/base/test/common/strings.test.ts:219:		const codePoint = strings.getNextCodePoint('⭐', '⭐'.length, 0);
src/vs/base/test/common/strings.test.ts:220:		assert.strictEqual(strings.isEmojiImprecise(codePoint), true);
src/vs/workbench/test/browser/api/extHostDocumentData.test.perf-data.ts:6:export const _$_$_expensive = '{"seq":0,"type":"response","command":"completionInfo","request_seq":956,"success":true,"body":{"isGlobalCompletion":true,"isMemberCompletion":false,"isNewIdentifierLocation":false,"entries":[{"name":"__dirname","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"__filename","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"_getInstrumentationKey","kind":"method","kindModifiers":"private,static,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/applicationinsights/out/Library/Config"},{"name":"_util","kind":"module","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/platform/instantiation/common/instantiation"},{"name":"$","kind":"function","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/base/browser/dom"},{"name":"abort","kind":"method","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"process"},{"name":"AbortController","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"AbortSignal","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"AbstractCaseAction","kind":"class","kindModifiers":"abstract,export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/editor/contrib/line
...[1365867 characters omitted]...
sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAENOTCONN","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAENOTEMPTY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAENOTSOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEOPNOTSUPP","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPFNOSUPPORT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROCLIM","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROTONOSUPPORT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROTOTYPE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROVIDERFAILEDINIT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEREFUSED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEREMOTE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAESHUTDOWN","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAESOCKTNOSUPPORT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAESTALE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAETIMEDOUT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAETOOMANYREFS","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEUSERS","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEWOULDBLOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSANOTINITIALISED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASERVICE_NOT_FOUND","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASYSCALLFAILURE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASYSNOTREADY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSATYPE_NOT_FOUND","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAVERNOTSUPPORTED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"X_OK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"x01","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x02","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x03","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x04","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x05","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x06","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x07","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x08","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x09","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x10","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x11","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x12","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x13","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x14","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x15","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x16","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x17","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x18","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x19","kind":"const","kindModifiers":"","sortText":"4"},{"name":"xdescribe","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"xdgRuntimeDir","kind":"const","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/platform/environment/node/environmentService"},{"name":"xit","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLDocument","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequest","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequestEventTarget","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequestUpload","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLSerializer","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathEvaluator","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathExpression","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathResult","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XSLTProcessor","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"yield","kind":"keyword","kindModifiers":"","sortText":"4"},{"name":"Z_ASCII","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BEST_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BEST_SPEED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BINARY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BLOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BUF_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DATA_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFAULT_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFAULT_STRATEGY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFLATED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_ERRNO","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FILTERED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FINISH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FIXED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FULL_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_HUFFMAN_ONLY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_MEM_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NEED_DICT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NO_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NO_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_OK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_PARTIAL_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_RLE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_STREAM_END","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_STREAM_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_SYNC_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_TEXT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_TREES","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_UNKNOWN","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_VERSION_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"zip","kind":"function","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/base/node/zip"},{"name":"ZipFile","kind":"class","kindModifiers":"export,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/@types/yauzl/index"},{"name":"ZipFile","kind":"class","kindModifiers":"export,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/@types/yazl/index"},{"name":"ZoneWidget","kind":"class","kindModifiers":"abstract,export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/editor/contrib/zoneWidget/zoneWidget"},{"name":"ZoomInAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"},{"name":"ZoomOutAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"},{"name":"ZoomResetAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"}]}}';

~~~

#### 6. bash

~~~
git show 3410dd1729 --stat | head -20; sed -n 770,800p src/vs/base/common/strings.ts; tail -12 src/vs/base/common/strings.ts | cut -c1-200; sed -n 1,140p test/unit/node/all.js; ls test/unit/node; cat .gitignore; cat src/tsconfig.json | head -30; ls node_modules/.bin | grep -iE "mocha|tsc|esbuild|swc|electron|gulp"; which node; node -v; ls / /tmp
~~~

**Result 6**

~~~
exit code 0, 0.3s
commit 3410dd1729f17f358dee89f0d65de120236c725a
Author: [author removed]
Date:   Tue May 4 14:36:44 2021 +0200

    Fixes #122914.

 .../common/controller/cursorDeleteOperations.ts    | 87 ++++++++++++----------
 .../editor/test/browser/controller/cursor.test.ts  | 34 +++++++++
 2 files changed, 82 insertions(+), 39 deletions(-)
}

/**
 * A fast function (therefore imprecise) to check if code points are emojis.
 * Generated using https://github.com/alexdima/unicode-utils/blob/master/generate-emoji-test.js
 */
export function isEmojiImprecise(x: number): boolean {
	return (
		(x >= 0x1F1E6 && x <= 0x1F1FF) || (x === 8986) || (x === 8987) || (x === 9200)
		|| (x === 9203) || (x >= 9728 && x <= 10175) || (x === 11088) || (x === 11093)
		|| (x >= 127744 && x <= 128591) || (x >= 128640 && x <= 128764)
		|| (x >= 128992 && x <= 129003) || (x >= 129280 && x <= 129535)
		|| (x >= 129648 && x <= 129750)
	);
}

/**
 * Given a string and a max length returns a shorted version. Shorting
 * happens at favorable positions - such as whitespace or punctuation characters.
 */
export function lcut(text: string, n: number) {
	if (text.length < n) {
		return text;
	}

	const re = /\b/g;
	let i = 0;
	while (re.test(text)) {
		if (text.length - re.lastIndex < n) {
			break;
		}
		}

		return GraphemeBreakType.Other;
	}
}

function getGraphemeBreakRawData(): number[] {
	// generated using https://github.com/alexdima/unicode-utils/blob/master/generate-grapheme-break.js
	return JSON.parse('[0,0,0,51592,51592,11,44424,44424,11,72251,72254,5,7150,7150,7,48008,48008,11,55176,55176,11,128420,128420,14,3276,3277,5,9979,9980,14,46216,46216,11,49800,49800,11,53384,53384,11,
}

//#endregion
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
		didErr = didErr || !!data;
		write.apply(process.stderr, arguments);
	};

	let loadFunc = null;

	if (argv.runGlob) {
		loadFunc = (cb) => {
			const doRun = tests => {
				const modulesToLoad = tests.map(test => {
					if (path.isAbsolute(test)) {
						test = path.relative(src, path.resolve(test));
					}

					return test.replace(/(\.js)|(\.d\.ts)|(\.js\.map)$/, '');
				});
				define(modulesToLoad, () => cb(null), cb);
			};

			glob(argv.runGlob, { cwd: src }, function (err, files) { doRun(files); });
		};
	} else if (argv.run) {
		const tests = (typeof argv.run === 'string') ? [argv.run] : argv.run;
		const modulesToLoad = tests.map(function (test) {
			test = test.replace(/^src/, 'out');
			test = test.replace(/\.ts$/, '.js');
			return path.relative(src, path.resolve(test)).replace(/(\.js)|(\.js\.map)$/, '').replace(/\\/g, '/');
		});
		loadFunc = (cb) => {
			define(modulesToLoad, () => cb(null), cb);
		};
	} else {
		loadFunc = (cb) => {
			glob(TEST_GLOB, { cwd: src }, function (err, files) {
				const modulesToLoad = files.map(function (file) {
					return file.replace(/\.js$/, '');
				});
				define(modulesToLoad, function () { cb(null); }, cb);
			});
		};
	}

	loadFunc(function (err) {
		if (err) {
			console.error(err);
			return process.exit(1);
		}

		process.stderr.write = write;

		if (!argv.run && !argv.runGlob) {
			// set up last test
			suite('Loader', function () {
				test('should not explode while loading', function () {
					assert.ok(!didErr, 'should not explode while loading');
				});
			});
		}

		// report failing test for every unexpected error during any of the tests
all.js
browser.js
css.mock.js
index.html
.DS_Store
.cache
npm-debug.log
Thumbs.db
node_modules/
.build/
extensions/**/dist/
/out*/
/extensions/**/out/
src/vs/server
resources/server
build/node_modules
coverage/
test_data/
test-results/
yarn-error.log
vscode.lsif
vscode.db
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
_mocha
electron
gulp
mocha
tsc
/usr/local/bin/node
v14.21.3
/:
bin
boot
dev
etc
home
lib
lib64
media
mnt
opt
proc
root
run
sbin
srv
sys
testbed
tmp
usr
var

/tmp:
core-js-banners
hmig.idx
v8-compile-cache-0
vscode-ripgrep-cache-1.11.2
vscode-ripgrep-cache-1.11.3
yarn--1756363423448-0.21061548564400123
yarn--1756363492501-0.8717277703140387
yarn--1756363492501-0.9400286522621415
yarn--1756363492660-0.6355591707423829
yarn--1756363495896-0.8442992003266037
yarn--1756363513448-0.025696116753184395
yarn--1756363513448-0.07627424533007465
yarn--1756363513448-0.1548884850463752
yarn--1756363513448-0.9186663852553607
yarn--1756363513448-0.9874045745604108

~~~

#### 7. bash

~~~
grep -n "prevEditOperationType\|column - 1\|column - 2" src/vs/editor/common/controller/cursorWordOperations.ts | head -40; cat src/vs/base/common/uint.ts | tail -40; node -e "
const s=require('fs').readFileSync('src/vs/base/common/strings.ts','utf8');const m=s.match(/return JSON.parse\('(\[.*?\])'\)/);const d=JSON.parse(m[1]);
const t=c=>{for(let i=3;i+2<d.length;i+=3)if(c>=d[i]&&c<=d[i+1])return d[i+2];return 0};
for(const c of [0xa9,0x26a0,0x2764,0x2640,0x1f476,0x1f3fe,0x1f3fb,0xfe0f,0x20e3,0x200d,0xe0067,0xe007f,0x1f3f4,0x1f1e6,0x31,0x203c,0x2194,0x1faf6,0x261d])console.log(c.toString(16),t(c))"
~~~

**Result 7**

~~~
exit code 0, 0.4s
76:		for (let chIndex = position.column - 2; chIndex >= 0; chIndex--) {
132:		for (let chIndex = position.column - 1; chIndex < len; chIndex++) {
239:		for (let column = position.column - 1; column > 1; column--) {
240:			const left = lineContent.charCodeAt(column - 2);
241:			const right = lineContent.charCodeAt(column - 1);
342:			const left = lineContent.charCodeAt(column - 2);
343:			const right = lineContent.charCodeAt(column - 1);
371:		const startIndex = position.column - 2;
391:			return new Range(position.lineNumber, position.column - 1, position.lineNumber, position.column + 1);
472:		let leftIndex = Math.max(position.column - 2, 0);
478:		let rightIndex = Math.min(position.column - 1, lineContentLength - 1);
582:		const startIndex = position.column - 1;
684:		if (prevWord && prevWord.wordType === WordType.Regular && prevWord.start <= position.column - 1 && position.column - 1 <= prevWord.end) {
688:		if (nextWord && nextWord.wordType === WordType.Regular && nextWord.start <= position.column - 1 && position.column - 1 <= nextWord.end) {
704:			if (prevWord && prevWord.wordType === WordType.Regular && prevWord.start <= position.column - 1 && position.column - 1 <= prevWord.end) {
708:			} else if (nextWord && nextWord.wordType === WordType.Regular && nextWord.start <= position.column - 1 && position.column - 1 <= nextWord.end) {
734:		if (prevWord && prevWord.wordType === WordType.Regular && prevWord.start < position.column - 1 && position.column - 1 < prevWord.end) {
738:		} else if (nextWord && nextWord.wordType === WordType.Regular && nextWord.start < position.column - 1 && position.column - 1 < nextWord.end) {
	 */
	MIN_SAFE_SMALL_INTEGER = -(1 << 30),

	/**
	 * Max unsigned integer that fits on 8 bits.
	 */
	MAX_UINT_8 = 255, // 2^8 - 1

	/**
	 * Max unsigned integer that fits on 16 bits.
	 */
	MAX_UINT_16 = 65535, // 2^16 - 1

	/**
	 * Max unsigned integer that fits on 32 bits.
	 */
	MAX_UINT_32 = 4294967295, // 2^32 - 1

	UNICODE_SUPPLEMENTARY_PLANE_BEGIN = 0x010000
}

export function toUint8(v: number): number {
	if (v < 0) {
		return 0;
	}
	if (v > Constants.MAX_UINT_8) {
		return Constants.MAX_UINT_8;
	}
	return v | 0;
}

export function toUint32(v: number): number {
	if (v < 0) {
		return 0;
	}
	if (v > Constants.MAX_UINT_32) {
		return Constants.MAX_UINT_32;
	}
	return v | 0;
}
a9 14
26a0 14
2764 14
2640 14
1f476 14
1f3fe 5
1f3fb 5
fe0f 5
20e3 5
200d 13
e0067 5
e007f 5
1f3f4 14
1f1e6 6
31 0
203c 14
2194 14
1faf6 14
261d 14

~~~

**Assistant**

~~~
The rule is clear, and the grapheme data already classifies every code point it needs. I'll write the tests first.
~~~

#### 8. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\t\t\tCoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);\n\t\t\tassert.strictEqual(model.getValue(EndOfLinePreference.LF), '');\n\t\t});\n\n\t\tmodel.dispose();\n\t});\n});\n\nsuite('Editor Controller - Cursor Configuration', () => {\n",
 "new": "\t\t\tCoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);\n\t\t\tassert.strictEqual(model.getValue(EndOfLinePreference.LF), '');\n\t\t});\n\n\t\tmodel.dispose();\n\t});\n\n\t/**\n\t * Places the cursor at the end of `text` and asserts the text after each successive left delete.\n\t */\n\tfunction assertLeftDeletes(text: string, expected: string[]): void {\n\t\tfor (const useTabStops of [false, true]) {\n\t\t\tconst model = createTextModel(text);\n\t\t\twithTestCodeEditor(null, { model: model, useTabStops }, (editor, viewModel) => {\n\t\t\t\tconst column = model.getLineMaxColumn(1);\n\t\t\t\teditor.setSelections([new Selection(1, column, 1, column)]);\n\n\t\t\t\tconst actual = expected.map(() => {\n\t\t\t\t\tCoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);\n\t\t\t\t\treturn model.getValue(EndOfLinePreference.LF);\n\t\t\t\t});\n\t\t\t\tassert.deepStrictEqual(actual, expected);\n\t\t\t});\n\t\t\tmodel.dispose();\n\t\t}\n\t}\n\n\ttest('issue #99629: Emoji modifiers in text treated separately when using backspace', () => {\n\t\tassertLeftDeletes('👶🏾', ['']);\n\t\tassertLeftDeletes('a👶🏾👶🏻', ['a👶🏾', 'a', '']);\n\t});\n\n\ttest('issue #99629: Emoji modifiers in text treated separately when using backspace (variation selector, keycap, tags)', () => {\n\t\tassertLeftDeletes('a\\u26A0\\uFE0F', ['a', '']); // warning sign\n\t\tassertLeftDeletes('a\\u00A9\\uFE0F', ['a', '']); // copyright\n\t\tassertLeftDeletes('a1\\uFE0F\\u20E3', ['a', '']); // keycap 1\n\t\tassertLeftDeletes('a#\\uFE0F\\u20E3', ['a', '']); // keycap #\n\t\tassertLeftDeletes('a\\u{1F3F4}\\u{E0067}\\u{E0062}\\u{E0065}\\u{E006E}\\u{E0067}\\u{E007F}', ['a', '']); // flag of England\n\t});\n\n\ttest('issue #99629: Emoji modifiers in text treated separately when using backspace (ZWJ sequence)', () => {\n\t\tassertLeftDeletes('👨‍👩🏽‍👧‍👦', ['👨‍👩🏽‍👧', '👨‍👩🏽', '👨', '']);\n\t\tassertLeftDeletes('a\\u2764\\uFE0F\\u200D\\u{1F525}', ['a\\u2764\\uFE0F', 'a', '']); // heart on fire\n\t});\n\n\ttest('issue #99629: left delete outside of emoji sequences removes a single code point', () => {\n\t\tassertLeftDeletes('a👶', ['a', '']);\n\t\tassertLeftDeletes('👶a', ['👶', '']);\n\t\tassertLeftDeletes('a🏾', ['a', '']); // modifier without an emoji\n\t\tassertLeftDeletes('🏾', ['']);\n\t\tassertLeftDeletes('\\uFE0F', ['']);\n\t\tassertLeftDeletes('a\\uFE0F', ['a', '']);\n\t\tassertLeftDeletes('1\\uFE0F', ['1', '']);\n\t\tassertLeftDeletes('a\\u0301', ['a', '']);\n\t\tassertLeftDeletes('辻󠄀', ['辻', '']);\n\t\tassertLeftDeletes('a\\u200D👩', ['a\\u200D', 'a', '']); // ZWJ does not join two emojis\n\t\tassertLeftDeletes('👩\\u200D', ['👩', '']);\n\t});\n\n\ttest('issue #99629: left delete of emoji modifier sequences with multiple cursors', () => {\n\t\tconst model = createTextModel('👶🏾x\\ny👶🏾');\n\t\twithTestCodeEditor(null, { model: model }, (editor, viewModel) => {\n\t\t\teditor.setSelections([new Selection(1, 5, 1, 5), new Selection(2, 6, 2, 6)]);\n\t\t\tCoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);\n\t\t\tassert.strictEqual(model.getValue(EndOfLinePreference.LF), 'x\\ny');\n\t\t});\n\t\tmodel.dispose();\n\t});\n});\n\nsuite('Editor Controller - Cursor Configuration', () => {\n"
}
~~~

**Result 8**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cat scripts/test.sh | tail -40; ls .build 2>&1; time node --max_old_space_size=4095 node_modules/.bin/tsc -p src/tsconfig.json --outDir out/vs 2>&1 | tail; ls out out/vs | head -30; cp src/vs/loader.js out/vs/ 2>/dev/null; node_modules/.bin/mocha test/unit/node/all.js --delay --ui tdd --run src/vs/editor/test/browser/controller/cursor.test.ts 2>&1 | tail -150",
 "timeout_s": 900
}
~~~

**Result 9**

~~~
exit code 0, 63.4s

if [[ "$OSTYPE" == "darwin"* ]]; then
	realpath() { [[ $1 = /* ]] && echo "$1" || echo "$PWD/${1#./}"; }
	ROOT=$(dirname $(dirname $(realpath "$0")))
else
	ROOT=$(dirname $(dirname $(readlink -f $0)))
	# --disable-setuid-sandbox: setuid sandboxes requires root and is used in containers so we disable this
	# --disable-dev-shm-usage --use-gl=swiftshader: when run on docker containers where size of /dev/shm
	# partition < 64MB which causes OOM failure for chromium compositor that uses the partition for shared memory
	LINUX_EXTRA_ARGS="--disable-setuid-sandbox --disable-dev-shm-usage --use-gl=swiftshader"
fi

cd $ROOT

if [[ "$OSTYPE" == "darwin"* ]]; then
	NAME=`node -p "require('./product.json').nameLong"`
	CODE="./.build/electron/$NAME.app/Contents/MacOS/Electron"
else
	NAME=`node -p "require('./product.json').applicationName"`
	CODE=".build/electron/$NAME"
fi

# Node modules
test -d node_modules || yarn

# Get electron
yarn electron

# Unit Tests
if [[ "$OSTYPE" == "darwin"* ]]; then
	cd $ROOT ; ulimit -n 4096 ; \
		ELECTRON_ENABLE_LOGGING=1 \
		"$CODE" \
		test/unit/electron/index.js "$@"
else
	cd $ROOT ; \
		ELECTRON_ENABLE_LOGGING=1 \
		"$CODE" \
		test/unit/electron/index.js $LINUX_EXTRA_ARGS "$@"
fi
/bin/ls: cannot access '.build': No such file or directory

real	1m1.798s
user	1m14.708s
sys	0m4.104s
out:
vs

out/vs:
base
code
editor
nls.mock.js
platform
workbench
[Error: ENOENT: no such file or directory, open '/testbed/out/vs/nls.js'] {
  errno: -2,
  code: 'ENOENT',
  syscall: 'open',
  path: '/testbed/out/vs/nls.js',
  phase: 'loading',
  moduleId: 'vs/nls',
  neededBy: [ 'vs/editor/browser/controller/coreCommands' ]
}

~~~

**Assistant**

~~~
Type-check is clean; the raw JS files just need copying into the (gitignored) build output.
~~~

#### 10. bash

~~~
{
 "command": "cd src && find vs -name '*.js' -not -path '*/test/*' | cpio -pdm ../out 2>/dev/null || (find vs -name '*.js' | tar cf - -T - | tar xf - -C ../out); cd ..; node_modules/.bin/mocha test/unit/node/all.js --delay --ui tdd --run src/vs/editor/test/browser/controller/cursor.test.ts 2>&1 | grep -v \"✓\" | tail -170",
 "timeout_s": 600
}
~~~

**Result 10**

~~~
exit code 0, 2.2s


  Editor Controller - Cursor

  Editor Controller - Regression tests
    1) issue #99629: Emoji modifiers in text treated separately when using backspace
    2) issue #99629: Emoji modifiers in text treated separately when using backspace (variation selector, keycap, tags)
    3) issue #99629: Emoji modifiers in text treated separately when using backspace (ZWJ sequence)
    4) issue #99629: left delete of emoji modifier sequences with multiple cursors

  Editor Controller - Cursor Configuration

  Editor Controller - Indentation Rules

  ElectricCharacter

  autoClosingPairs

  Undo stops

  Errors


  229 passing (1s)
  4 failing

  1) Editor Controller - Regression tests
       issue #99629: Emoji modifiers in text treated separately when using backspace:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
+   '👶'
-   ''
  ]
      + expected - actual

       [
      -  "👶"
      +  ""
       ]

      at /testbed/out/vs/editor/test/browser/controller/cursor.test.js:2193:28
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:72:9)
      at assertLeftDeletes (out/vs/editor/test/browser/controller/cursor.test.js:2186:57)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:2199:13)
      at processImmediate (internal/timers.js:464:21)

  2) Editor Controller - Regression tests
       issue #99629: Emoji modifiers in text treated separately when using backspace (variation selector, keycap, tags):

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
+   'a⚠',
+   'a'
-   'a',
-   ''
  ]
      + expected - actual

       [
      -  "a⚠"
         "a"
      +  ""
       ]

      at /testbed/out/vs/editor/test/browser/controller/cursor.test.js:2193:28
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:72:9)
      at assertLeftDeletes (out/vs/editor/test/browser/controller/cursor.test.js:2186:57)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:2203:13)
      at processImmediate (internal/timers.js:464:21)

  3) Editor Controller - Regression tests
       issue #99629: Emoji modifiers in text treated separately when using backspace (ZWJ sequence):

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
+   '👨‍👩🏽‍👧‍',
+   '👨‍👩🏽‍👧',
+   '👨‍👩🏽‍',
+   '👨‍👩🏽'
-   '👨‍👩🏽‍👧',
-   '👨‍👩🏽',
-   '👨',
-   ''
  ]
      + expected - actual

       [
      -  "👨‍👩🏽‍👧‍"
         "👨‍👩🏽‍👧"
      -  "👨‍👩🏽‍"
         "👨‍👩🏽"
      +  "👨"
      +  ""
       ]

      at /testbed/out/vs/editor/test/browser/controller/cursor.test.js:2193:28
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:72:9)
      at assertLeftDeletes (out/vs/editor/test/browser/controller/cursor.test.js:2186:57)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:2210:13)
      at processImmediate (internal/timers.js:464:21)

  4) Editor Controller - Regression tests
       issue #99629: left delete of emoji modifier sequences with multiple cursors:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
+ actual - expected

+ '👶x\ny👶'
- 'x\ny'
      + expected - actual

      -👶x
      -y👶
      +x
      +y

      at /testbed/out/vs/editor/test/browser/controller/cursor.test.js:2231:24
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:72:9)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:2228:53)
      at processImmediate (internal/timers.js:464:21)




~~~

**Assistant**

~~~
They fail for the issue's reason, and the cases that must not change already pass. Now the fix.
~~~

#### 11. edit

~~~
{
 "path": "src/vs/base/common/strings.ts",
 "old": "\treturn _getCharContainingOffset(str, offset);\n}\n\n/**\n * A manual encoding",
 "new": "\treturn _getCharContainingOffset(str, offset);\n}\n\n/**\n * Computes the offset after performing a left delete at `offset` in `str`.\n *\n * An emoji is deleted together with its modifiers. In emoji ZWJ sequences, only the last emoji\n * is deleted (together with the ZWJ that joins it). In all other cases, a single code point is deleted.\n */\nexport function getLeftDeleteOffset(offset: number, str: string): number {\n\tif (offset <= 0) {\n\t\treturn 0;\n\t}\n\n\tconst emojiOffset = getOffsetBeforeEmoji(offset, str);\n\tif (emojiOffset === undefined) {\n\t\treturn offset - getCodePointLength(getPrevCodePoint(str, offset));\n\t}\n\n\tif (emojiOffset > 0 && getPrevCodePoint(str, emojiOffset) === CodePoint.ZWJ) {\n\t\tconst zwjOffset = emojiOffset - 1;\n\t\tif (getOffsetBeforeEmoji(zwjOffset, str) !== undefined) {\n\t\t\t// The ZWJ joins two emojis\n\t\t\treturn zwjOffset;\n\t\t}\n\t}\n\n\treturn emojiOffset;\n}\n\n/**\n * Returns the start offset of the emoji (including its modifiers) that ends right before `offset`,\n * or `undefined` if there is no such emoji. ZWJ sequences are not considered to be a single emoji.\n *\n * See `zwj_element` in https://www.unicode.org/reports/tr51/#EBNF_and_Regex\n */\nfunction getOffsetBeforeEmoji(offset: number, str: string): number | undefined {\n\tlet hasKeycap = false;\n\twhile (offset > 0) {\n\t\tconst codePoint = getPrevCodePoint(str, offset);\n\t\toffset -= getCodePointLength(codePoint);\n\n\t\tif (isEmojiModification(codePoint)) {\n\t\t\thasKeycap = hasKeycap || codePoint === CodePoint.EnclosingKeycap;\n\t\t\tcontinue;\n\t\t}\n\n\t\tconst isEmojiBase = (\n\t\t\tgetGraphemeBreakType(codePoint) === GraphemeBreakType.Extended_Pictographic\n\t\t\t|| (hasKeycap && isKeycapBase(codePoint))\n\t\t);\n\t\treturn isEmojiBase ? offset : undefined;\n\t}\n\treturn undefined;\n}\n\nfunction getCodePointLength(codePoint: number): number {\n\treturn codePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1;\n}\n\n/**\n * See `emoji_modification` in https://www.unicode.org/reports/tr51/#EBNF_and_Regex\n */\nfunction isEmojiModification(codePoint: number): boolean {\n\treturn (\n\t\t(codePoint >= 0x1F3FB && codePoint <= 0x1F3FF) // Fitzpatrick skin type modifiers\n\t\t|| codePoint === CodePoint.EmojiVariationSelector\n\t\t|| codePoint === CodePoint.EnclosingKeycap\n\t\t|| (codePoint >= 0xE0020 && codePoint <= 0xE007F) // tags, e.g. in the flag of England\n\t);\n}\n\nfunction isKeycapBase(codePoint: number): boolean {\n\treturn (\n\t\t(codePoint >= CharCode.Digit0 && codePoint <= CharCode.Digit9)\n\t\t|| codePoint === CharCode.Hash\n\t\t|| codePoint === CharCode.Asterisk\n\t);\n}\n\nconst enum CodePoint {\n\tZWJ = 0x200D,\n\tEnclosingKeycap = 0x20E3,\n\tEmojiVariationSelector = 0xFE0F\n}\n\n/**\n * A manual encoding"
}
~~~

**Result 11**

~~~
Edited src/vs/base/common/strings.ts (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorDeleteOperations.ts",
 "old": "\t\treturn Range.fromPositions(DeleteOperations.decreasePositionInModelBy1Column(position, model) || position, position);\n\t}\n\n\tprivate static decreasePositionInModelBy1Column(position: Position, model: ICursorSimpleModel): Position | undefined {\n\t\tif (position.column > 1) {\n\t\t\treturn position.delta(0, -1);\n\t\t} else if (position.lineNumber > 1) {\n\t\t\tconst newLine = position.lineNumber - 1;\n\t\t\treturn new Position(newLine, model.getLineMaxColumn(newLine));\n\t\t} else {\n\t\t\treturn undefined;\n\t\t}\n\t}",
 "new": "\t\treturn Range.fromPositions(DeleteOperations.getPositionAfterDeleteLeft(position, model), position);\n\t}\n\n\tprivate static getPositionAfterDeleteLeft(position: Position, model: ICursorSimpleModel): Position {\n\t\tif (position.column > 1) {\n\t\t\tconst offset = strings.getLeftDeleteOffset(position.column - 1, model.getLineContent(position.lineNumber));\n\t\t\treturn position.with(undefined, offset + 1);\n\t\t} else if (position.lineNumber > 1) {\n\t\t\tconst newLine = position.lineNumber - 1;\n\t\t\treturn new Position(newLine, model.getLineMaxColumn(newLine));\n\t\t} else {\n\t\t\treturn position;\n\t\t}\n\t}"
}
~~~

**Result 12**

~~~
Edited src/vs/editor/common/controller/cursorDeleteOperations.ts (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "node --max_old_space_size=4095 node_modules/.bin/tsc -p src/tsconfig.json --outDir out/vs 2>&1 | tail\nfor f in src/vs/editor/test/browser/controller/cursor.test.ts src/vs/base/test/common/strings.test.ts src/vs/editor/contrib/suggest/test/suggestModel.test.ts src/vs/editor/contrib/wordOperations/test/wordOperations.test.ts src/vs/editor/contrib/multicursor/test/multicursor.test.ts; do node_modules/.bin/mocha test/unit/node/all.js --delay --ui tdd --run $f 2>&1 | grep -v \"✓\" | tail -25; done\nnode_modules/.bin/eslint -c .eslintrc.json --rulesdir ./build/lib/eslint src/vs/base/common/strings.ts src/vs/editor/common/controller/cursorDeleteOperations.ts src/vs/editor/test/browser/controller/cursor.test.ts\nnode_modules/.bin/tsc -p src/tsconfig.monaco.json --noEmit | tail -5\nrm -rf out; git status --short",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 140.2s


  Editor Controller - Cursor

  Editor Controller - Regression tests

  Editor Controller - Cursor Configuration

  Editor Controller - Indentation Rules

  ElectricCharacter

  autoClosingPairs

  Undo stops

  Errors


  233 passing (1s)



  Strings

  Errors


  30 passing (15ms)



  SuggestModel - Context

  SuggestModel - TriggerAndCancelOracle

  Errors


  19 passing (162ms)



  WordOperations

  Errors


  50 passing (148ms)



  Multicursor

  Multicursor selection
    Find state disassociation

  Errors


  17 passing (57ms)

 M src/vs/base/common/strings.ts
 M src/vs/editor/common/controller/cursorDeleteOperations.ts
 M src/vs/editor/test/browser/controller/cursor.test.ts

~~~

**Assistant**

~~~
Backspace now removes an emoji together with its modifiers, so `👶🏾` is deleted in one press instead of leaving `👶`. The new tests and the related existing ones pass (cursor, strings, suggest, word operations and multicursor). The type checks, including Monaco's, and eslint are clean. I didn't run the full test suite.

**The fix**
- `strings.ts` has a new `getLeftDeleteOffset` function that works out where a backspace should stop, based on the emoji structure defined in UTS #51.
- `DeleteOperations.deleteLeft` in `cursorDeleteOperations.ts` now uses it instead of always stepping back one column.

**What one backspace removes**

| Text before the cursor | Removed |
|---|---|
| Emoji with a skin tone, e.g. `👶🏾` | The whole emoji |
| Emoji with a variation selector (`⚠️`), keycap (`1️⃣`) or tags (flag of England) | The whole emoji |
| Several emoji joined into one, e.g. `👨‍👩🏽‍👧‍👦` | The last person and the invisible joiner before it, giving `👨‍👩🏽‍👧`, then `👨‍👩🏽`, then `👨` |
| Anything else, e.g. Thai text, combining accents or a stray modifier | One code point, as before |

Two behaviours to know about:
- **Joined emoji:** the text the issue quotes only covers modifier sequences, so removing these one person at a time was my choice. It fits the recent #122914 fix, which made backspace delete in smaller steps than the cursor moves.
- **Country flags:** a flag made of two letter symbols, like `🇩🇪`, still takes two backspaces. That is a different kind of sequence, so I left it alone.

I added tests to `cursor.test.ts` for the issue's example, the other emoji types above, multiple cursors and the cases that must not change.
~~~

Session completed.
