# microsoft__vscode-135805

Local evaluation result: resolved.

Submitted patch SHA-256: `e153213986aefbd63390a8c3a9a59fcdbdd5603be00aa2e8a243e7bcc1db6fda`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rniE "addCursor(Down|Up)|cursorColumnSelect|InsertCursor(Above|Below)" src --include=*.ts -l; grep -n "\"test\|mocha" package.json; ls out 2>/dev/null | head
~~~

#### 2. bash

~~~
cd /testbed; cat src/vs/editor/contrib/multicursor/multicursor.ts | head -200; cat src/vs/editor/contrib/multicursor/test/multicursor.test.ts | head -80; grep -n "addCursor" -B3 -A40 src/vs/editor/common/controller/cursorMoveCommands.ts | head -120
~~~

**Result 1**

~~~
exit code 0, 1.6s
7d8f55ebb1b Merge pull request #135698 from thebinarysearchtree/TitleCaseAction
5baf3ab1570 Merge remote-tracking branch 'origin/main' into pr/thebinarysearchtree/135698
8eae60df6d9 Merge pull request #135197 from thebinarysearchtree/Tagged-templates
src/vs/editor/browser/controller/coreCommands.ts
src/vs/editor/common/viewModel/viewModelImpl.ts
src/vs/editor/common/viewModel/viewModel.ts
src/vs/editor/common/controller/cursor.ts
src/vs/editor/common/controller/cursorMoveCommands.ts
src/vs/editor/contrib/multicursor/multicursor.ts
src/vs/editor/contrib/multicursor/test/multicursor.test.ts
src/vs/editor/test/browser/controller/cursor.test.ts
src/vs/workbench/contrib/codeEditor/browser/toggleColumnSelection.ts
src/vs/workbench/contrib/welcome/walkThrough/browser/editor/vs_code_editor_walkthrough.ts
src/vs/workbench/test/browser/api/extHostDocumentData.test.perf-data.ts
12:    "test": "mocha",
13:    "test-browser": "node test/unit/browser/index.js",
30:    "mocha": "mocha test/unit/node/all.js --delay",
110:    "@types/mocha": "^8.2.0",
181:    "mocha": "^8.2.1",
182:    "mocha-junit-reporter": "^2.0.0",
183:    "mocha-multi-reporters": "^1.5.1",

~~~

**Result 2**

~~~
exit code 0, 0.4s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { status } from 'vs/base/browser/ui/aria/aria';
import { RunOnceScheduler } from 'vs/base/common/async';
import { KeyChord, KeyCode, KeyMod } from 'vs/base/common/keyCodes';
import { Disposable, DisposableStore } from 'vs/base/common/lifecycle';
import { Constants } from 'vs/base/common/uint';
import { ICodeEditor } from 'vs/editor/browser/editorBrowser';
import { EditorAction, registerEditorAction, registerEditorContribution, ServicesAccessor } from 'vs/editor/browser/editorExtensions';
import { EditorOption } from 'vs/editor/common/config/editorOptions';
import { CursorState } from 'vs/editor/common/controller/cursorCommon';
import { CursorChangeReason, ICursorSelectionChangedEvent } from 'vs/editor/common/controller/cursorEvents';
import { CursorMoveCommands } from 'vs/editor/common/controller/cursorMoveCommands';
import { Range } from 'vs/editor/common/core/range';
import { Selection } from 'vs/editor/common/core/selection';
import { IEditorContribution, ScrollType } from 'vs/editor/common/editorCommon';
import { EditorContextKeys } from 'vs/editor/common/editorContextKeys';
import { FindMatch, ITextModel, OverviewRulerLane, TrackedRangeStickiness, MinimapPosition } from 'vs/editor/common/model';
import { ModelDecorationOptions } from 'vs/editor/common/model/textModel';
import { DocumentHighlightProviderRegistry } from 'vs/editor/common/modes';
import { CommonFindController } from 'vs/editor/contrib/find/findController';
import { FindOptionOverride, INewFindReplaceState } from 'vs/editor/contrib/find/findState';
import * as nls from 'vs/nls';
import { MenuId } from 'vs/platform/actions/common/actions';
import { ContextKeyExpr } from 'vs/platform/contextkey/common/contextkey';
import { KeybindingWeight } from 'vs/platform/keybinding/common/keybindingsRegistry';
import { overviewRulerSelectionHighlightForeground, minimapSelectionOccurrenceHighlight } from 'vs/platform/theme/common/colorRegistry';
import { themeColorFromId } from 'vs/platform/theme/common/themeService';

function announceCursorChange(previousCursorState: CursorState[], cursorState: CursorState[]): void {
	const cursorDiff = cursorState.filter(cs => !previousCursorState.find(pcs => pcs.equals(cs)));
	if (cursorDiff.length >= 1) {
		const cursorPositions = cursorDiff.map(cs => `line ${cs.viewState.position.lineNumber} column ${cs.viewState.position.column}`).join(', ');
		const msg = cursorDiff.length === 1 ? nls.localize('cursorAdded', "Cursor added: {0}", cursorPositions) : nls.localize('cursorsAdded', "Cursors added: {0}", cursorPositions);
		status(msg);
	}
}

export class InsertCursorAbove extends EditorAction {

	constructor() {
		super({
			id: 'editor.action.insertCursorAbove',
			label: nls.localize('mutlicursor.insertAbove', "Add Cursor Above"),
			alias: 'Add Cursor Above',
			precondition: undefined,
			kbOpts: {
				kbExpr: EditorContextKeys.editorTextFocus,
				primary: KeyMod.CtrlCmd | KeyMod.Alt | KeyCode.UpArrow,
				linux: {
					primary: KeyMod.Shift | KeyMod.Alt | KeyCode.UpArrow,
					secondary: [KeyMod.CtrlCmd | KeyMod.Shift | KeyCode.UpArrow]
				},
				weight: KeybindingWeight.EditorContrib
			},
			menuOpts: {
				menuId: MenuId.MenubarSelectionMenu,
				group: '3_multi',
				title: nls.localize({ key: 'miInsertCursorAbove', comment: ['&& denotes a mnemonic'] }, "&&Add Cursor Above"),
				order: 2
			}
		});
	}

	public run(accessor: ServicesAccessor, editor: ICodeEditor, args: any): void {
		if (!editor.hasModel()) {
			return;
		}

		const useLogicalLine = (args && args.logicalLine === true);
		const viewModel = editor._getViewModel();

		if (viewModel.cursorConfig.readOnly) {
			return;
		}

		viewModel.pushStackElement();
		const previousCursorState = viewModel.getCursorStates();
		viewModel.setCursorStates(
			args.source,
			CursorChangeReason.Explicit,
			CursorMoveCommands.addCursorUp(viewModel, previousCursorState, useLogicalLine)
		);
		viewModel.revealTopMostCursor(args.source);
		announceCursorChange(previousCursorState, viewModel.getCursorStates());
	}
}

export class InsertCursorBelow extends EditorAction {

	constructor() {
		super({
			id: 'editor.action.insertCursorBelow',
			label: nls.localize('mutlicursor.insertBelow', "Add Cursor Below"),
			alias: 'Add Cursor Below',
			precondition: undefined,
			kbOpts: {
				kbExpr: EditorContextKeys.editorTextFocus,
				primary: KeyMod.CtrlCmd | KeyMod.Alt | KeyCode.DownArrow,
				linux: {
					primary: KeyMod.Shift | KeyMod.Alt | KeyCode.DownArrow,
					secondary: [KeyMod.CtrlCmd | KeyMod.Shift | KeyCode.DownArrow]
				},
				weight: KeybindingWeight.EditorContrib
			},
			menuOpts: {
				menuId: MenuId.MenubarSelectionMenu,
				group: '3_multi',
				title: nls.localize({ key: 'miInsertCursorBelow', comment: ['&& denotes a mnemonic'] }, "A&&dd Cursor Below"),
				order: 3
			}
		});
	}

	public run(accessor: ServicesAccessor, editor: ICodeEditor, args: any): void {
		if (!editor.hasModel()) {
			return;
		}

		const useLogicalLine = (args && args.logicalLine === true);
		const viewModel = editor._getViewModel();

		if (viewModel.cursorConfig.readOnly) {
			return;
		}

		viewModel.pushStackElement();
		const previousCursorState = viewModel.getCursorStates();
		viewModel.setCursorStates(
			args.source,
			CursorChangeReason.Explicit,
			CursorMoveCommands.addCursorDown(viewModel, previousCursorState, useLogicalLine)
		);
		viewModel.revealBottomMostCursor(args.source);
		announceCursorChange(previousCursorState, viewModel.getCursorStates());
	}
}

class InsertCursorAtEndOfEachLineSelected extends EditorAction {

	constructor() {
		super({
			id: 'editor.action.insertCursorAtEndOfEachLineSelected',
			label: nls.localize('mutlicursor.insertAtEndOfEachLineSelected', "Add Cursors to Line Ends"),
			alias: 'Add Cursors to Line Ends',
			precondition: undefined,
			kbOpts: {
				kbExpr: EditorContextKeys.editorTextFocus,
				primary: KeyMod.Shift | KeyMod.Alt | KeyCode.KeyI,
				weight: KeybindingWeight.EditorContrib
			},
			menuOpts: {
				menuId: MenuId.MenubarSelectionMenu,
				group: '3_multi',
				title: nls.localize({ key: 'miInsertCursorAtEndOfEachLineSelected', comment: ['&& denotes a mnemonic'] }, "Add C&&ursors to Line Ends"),
				order: 4
			}
		});
	}

	private getCursorsForSelection(selection: Selection, model: ITextModel, result: Selection[]): void {
		if (selection.isEmpty()) {
			return;
		}

		for (let i = selection.startLineNumber; i < selection.endLineNumber; i++) {
			let currentLineMaxColumn = model.getLineMaxColumn(i);
			result.push(new Selection(i, currentLineMaxColumn, i, currentLineMaxColumn));
		}
		if (selection.endColumn > 1) {
			result.push(new Selection(selection.endLineNumber, selection.endColumn, selection.endLineNumber, selection.endColumn));
		}
	}

	public run(accessor: ServicesAccessor, editor: ICodeEditor): void {
		if (!editor.hasModel()) {
			return;
		}

		const model = editor.getModel();
		const selections = editor.getSelections();
		const viewModel = editor._getViewModel();
		const previousCursorState = viewModel.getCursorStates();
		let newSelections: Selection[] = [];
		selections.forEach((sel) => this.getCursorsForSelection(sel, model, newSelections));

		if (newSelections.length > 0) {
			editor.setSelections(newSelections);
		}
		announceCursorChange(previousCursorState, viewModel.getCursorStates());
	}
}

class InsertCursorAtEndOfLineSelected extends EditorAction {

	constructor() {
		super({
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
import * as assert from 'assert';
import { Event } from 'vs/base/common/event';
import { Range } from 'vs/editor/common/core/range';
import { Selection } from 'vs/editor/common/core/selection';
import { Handler } from 'vs/editor/common/editorCommon';
import { EndOfLineSequence } from 'vs/editor/common/model';
import { CommonFindController } from 'vs/editor/contrib/find/findController';
import { AddSelectionToNextFindMatchAction, InsertCursorAbove, InsertCursorBelow, MultiCursorSelectionController, SelectHighlightsAction } from 'vs/editor/contrib/multicursor/multicursor';
import { ITestCodeEditor, withTestCodeEditor } from 'vs/editor/test/browser/testCodeEditor';
import { ServiceCollection } from 'vs/platform/instantiation/common/serviceCollection';
import { IStorageService } from 'vs/platform/storage/common/storage';

suite('Multicursor', () => {

	test('issue #2205: Multi-cursor pastes in reverse order', () => {
		withTestCodeEditor([
			'abc',
			'def'
		], {}, (editor, viewModel) => {
			let addCursorUpAction = new InsertCursorAbove();

			editor.setSelection(new Selection(2, 1, 2, 1));
			addCursorUpAction.run(null!, editor, {});
			assert.strictEqual(viewModel.getSelections().length, 2);

			editor.trigger('test', Handler.Paste, {
				text: '1\n2',
				multicursorText: [
					'1',
					'2'
				]
			});

			assert.strictEqual(editor.getModel()!.getLineContent(1), '1abc');
			assert.strictEqual(editor.getModel()!.getLineContent(2), '2def');
		});
	});

	test('issue #1336: Insert cursor below on last line adds a cursor to the end of the current line', () => {
		withTestCodeEditor([
			'abc'
		], {}, (editor, viewModel) => {
			let addCursorDownAction = new InsertCursorBelow();
			addCursorDownAction.run(null!, editor, {});
			assert.strictEqual(viewModel.getSelections().length, 1);
		});
	});

});

function fromRange(rng: Range): number[] {
	return [rng.startLineNumber, rng.startColumn, rng.endLineNumber, rng.endColumn];
}

suite('Multicursor selection', () => {
	let queryState: { [key: string]: any; } = {};
	let serviceCollection = new ServiceCollection();
	serviceCollection.set(IStorageService, {
		_serviceBrand: undefined,
		onDidChangeValue: Event.None,
		onDidChangeTarget: Event.None,
		onWillSaveState: Event.None,
		get: (key: string) => queryState[key],
		getBoolean: (key: string) => !!queryState[key],
		getNumber: (key: string) => undefined!,
		store: (key: string, value: any) => { queryState[key] = value; return Promise.resolve(); },
		remove: (key) => undefined,
		logStorage: () => undefined,
		migrate: (toWorkspace) => Promise.resolve(undefined),
		flush: () => Promise.resolve(undefined),
		isNew: () => true,
		keys: () => []
	} as IStorageService);

	test('issue #8817: Cursor position changes when you cancel multicursor', () => {
		withTestCodeEditor([
14-
15-export class CursorMoveCommands {
16-
17:	public static addCursorDown(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {
18-		let result: PartialCursorState[] = [], resultLen = 0;
19-		for (let i = 0, len = cursors.length; i < len; i++) {
20-			const cursor = cursors[i];
21-			result[resultLen++] = new CursorState(cursor.modelState, cursor.viewState);
22-			if (useLogicalLine) {
23-				result[resultLen++] = CursorState.fromModelState(MoveOperations.translateDown(viewModel.cursorConfig, viewModel.model, cursor.modelState));
24-			} else {
25-				result[resultLen++] = CursorState.fromViewState(MoveOperations.translateDown(viewModel.cursorConfig, viewModel, cursor.viewState));
26-			}
27-		}
28-		return result;
29-	}
30-
31:	public static addCursorUp(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {
32-		let result: PartialCursorState[] = [], resultLen = 0;
33-		for (let i = 0, len = cursors.length; i < len; i++) {
34-			const cursor = cursors[i];
35-			result[resultLen++] = new CursorState(cursor.modelState, cursor.viewState);
36-			if (useLogicalLine) {
37-				result[resultLen++] = CursorState.fromModelState(MoveOperations.translateUp(viewModel.cursorConfig, viewModel.model, cursor.modelState));
38-			} else {
39-				result[resultLen++] = CursorState.fromViewState(MoveOperations.translateUp(viewModel.cursorConfig, viewModel, cursor.viewState));
40-			}
41-		}
42-		return result;
43-	}
44-
45-	public static moveToBeginningOfLine(viewModel: IViewModel, cursors: CursorState[], inSelectionMode: boolean): PartialCursorState[] {
46-		let result: PartialCursorState[] = [];
47-		for (let i = 0, len = cursors.length; i < len; i++) {
48-			const cursor = cursors[i];
49-			result[i] = this._moveToLineStart(viewModel, cursor, inSelectionMode);
50-		}
51-
52-		return result;
53-	}
54-
55-	private static _moveToLineStart(viewModel: IViewModel, cursor: CursorState, inSelectionMode: boolean): PartialCursorState {
56-		const currentViewStateColumn = cursor.viewState.position.column;
57-		const currentModelStateColumn = cursor.modelState.position.column;
58-		const isFirstLineOfWrappedLine = currentViewStateColumn === currentModelStateColumn;
59-
60-		const currentViewStatelineNumber = cursor.viewState.position.lineNumber;
61-		const firstNonBlankColumn = viewModel.getLineFirstNonWhitespaceColumn(currentViewStatelineNumber);
62-		const isBeginningOfViewLine = currentViewStateColumn === firstNonBlankColumn;
63-
64-		if (!isFirstLineOfWrappedLine && !isBeginningOfViewLine) {
65-			return this._moveToLineStartByView(viewModel, cursor, inSelectionMode);
66-		} else {
67-			return this._moveToLineStartByModel(viewModel, cursor, inSelectionMode);
68-		}
69-	}
70-
71-	private static _moveToLineStartByView(viewModel: IViewModel, cursor: CursorState, inSelectionMode: boolean): PartialCursorState {

~~~

#### 3. bash

~~~
cd /testbed; grep -rnE "addCursor(Down|Up)|logicalLine|insertCursor(Above|Below)" src extensions --include=*.ts --include=*.json --include=*.md | grep -v perf-data; cat src/vs/editor/common/controller/cursorMoveOperations.ts | sed -n 130,290p; sed -n 80,140p src/vs/editor/contrib/multicursor/test/multicursor.test.ts
~~~

**Result 3**

~~~
exit code 0, 1.8s
src/vs/editor/common/controller/cursorMoveCommands.ts:17:	public static addCursorDown(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {
src/vs/editor/common/controller/cursorMoveCommands.ts:31:	public static addCursorUp(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {
src/vs/editor/contrib/multicursor/multicursor.ts:46:			id: 'editor.action.insertCursorAbove',
src/vs/editor/contrib/multicursor/multicursor.ts:73:		const useLogicalLine = (args && args.logicalLine === true);
src/vs/editor/contrib/multicursor/multicursor.ts:85:			CursorMoveCommands.addCursorUp(viewModel, previousCursorState, useLogicalLine)
src/vs/editor/contrib/multicursor/multicursor.ts:96:			id: 'editor.action.insertCursorBelow',
src/vs/editor/contrib/multicursor/multicursor.ts:123:		const useLogicalLine = (args && args.logicalLine === true);
src/vs/editor/contrib/multicursor/multicursor.ts:135:			CursorMoveCommands.addCursorDown(viewModel, previousCursorState, useLogicalLine)
src/vs/editor/contrib/multicursor/test/multicursor.test.ts:24:			let addCursorUpAction = new InsertCursorAbove();
src/vs/editor/contrib/multicursor/test/multicursor.test.ts:27:			addCursorUpAction.run(null!, editor, {});
src/vs/editor/contrib/multicursor/test/multicursor.test.ts:47:			let addCursorDownAction = new InsertCursorBelow();
src/vs/editor/contrib/multicursor/test/multicursor.test.ts:48:			addCursorDownAction.run(null!, editor, {});
src/vs/workbench/contrib/welcome/walkThrough/browser/editor/vs_code_editor_walkthrough.ts:32:2. Add a cursor - press kb(editor.action.insertCursorAbove) to add a new cursor above, or kb(editor.action.insertCursorBelow) to add a new cursor below. You can also use your mouse with <span class="shortcut"><span class="multi-cursor-modifier"></span>+Click</span> to add a cursor anywhere.
	public static right(config: CursorConfiguration, model: ICursorSimpleModel, position: Position): CursorPosition {
		const pos = config.stickyTabStops
			? MoveOperations.rightPositionAtomicSoftTabs(model, position.lineNumber, position.column, config.tabSize, config.indentSize)
			: MoveOperations.rightPosition(model, position.lineNumber, position.column);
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
			const pos = cursor.position.delta(undefined, noOfColumns - 1);
			const normalizedPos = model.normalizePosition(MoveOperations.clipPositionColumn(pos, model), PositionAffinity.Right);
			const r = MoveOperations.right(config, model, normalizedPos);
			lineNumber = r.lineNumber;
			column = r.column;
		}

		return cursor.move(inSelectionMode, lineNumber, column, 0);
	}

	public static vertical(config: CursorConfiguration, model: ICursorSimpleModel, lineNumber: number, column: number, leftoverVisibleColumns: number, newLineNumber: number, allowMoveOnEdgeLine: boolean): CursorPosition {
		const currentVisibleColumn = CursorColumns.visibleColumnFromColumn(model.getLineContent(lineNumber), column, config.tabSize) + leftoverVisibleColumns;
		const lineCount = model.getLineCount();
		const wasOnFirstPosition = (lineNumber === 1 && column === 1);
		const wasOnLastPosition = (lineNumber === lineCount && column === model.getLineMaxColumn(lineNumber));
		const wasAtEdgePosition = (newLineNumber < lineNumber ? wasOnFirstPosition : wasOnLastPosition);

		lineNumber = newLineNumber;
		if (lineNumber < 1) {
			lineNumber = 1;
			if (allowMoveOnEdgeLine) {
				column = model.getLineMinColumn(lineNumber);
			} else {
				column = Math.min(model.getLineMaxColumn(lineNumber), column);
			}
		} else if (lineNumber > lineCount) {
			lineNumber = lineCount;
			if (allowMoveOnEdgeLine) {
				column = model.getLineMaxColumn(lineNumber);
			} else {
				column = Math.min(model.getLineMaxColumn(lineNumber), column);
			}
		} else {
			column = CursorColumns.columnFromVisibleColumn2(config, model, lineNumber, currentVisibleColumn);
		}

		if (wasAtEdgePosition) {
			leftoverVisibleColumns = 0;
		} else {
			leftoverVisibleColumns = currentVisibleColumn - CursorColumns.visibleColumnFromColumn(model.getLineContent(lineNumber), column, config.tabSize);
		}

		return new CursorPosition(lineNumber, column, leftoverVisibleColumns);
	}

	public static down(config: CursorConfiguration, model: ICursorSimpleModel, lineNumber: number, column: number, leftoverVisibleColumns: number, count: number, allowMoveOnLastLine: boolean): CursorPosition {
		return this.vertical(config, model, lineNumber, column, leftoverVisibleColumns, lineNumber + count, allowMoveOnLastLine);
	}

	public static moveDown(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, inSelectionMode: boolean, linesCount: number): SingleCursorState {
		let lineNumber: number,
			column: number;

		if (cursor.hasSelection() && !inSelectionMode) {
			// If we are in selection mode, move down acts relative to the end of selection
			lineNumber = cursor.selection.endLineNumber;
			column = cursor.selection.endColumn;
		} else {
			lineNumber = cursor.position.lineNumber;
			column = cursor.position.column;
		}

		let r = MoveOperations.down(config, model, lineNumber, column, cursor.leftoverVisibleColumns, linesCount, true);

		return cursor.move(inSelectionMode, r.lineNumber, r.column, r.leftoverVisibleColumns);
	}

	public static translateDown(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState): SingleCursorState {
		let selection = cursor.selection;

		let selectionStart = MoveOperations.down(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, 1, false);
		let position = MoveOperations.down(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, 1, false);

		return new SingleCursorState(
			new Range(selectionStart.lineNumber, selectionStart.column, selectionStart.lineNumber, selectionStart.column),
			selectionStart.leftoverVisibleColumns,
			new Position(position.lineNumber, position.column),
			position.leftoverVisibleColumns
		);
	}

	public static up(config: CursorConfiguration, model: ICursorSimpleModel, lineNumber: number, column: number, leftoverVisibleColumns: number, count: number, allowMoveOnFirstLine: boolean): CursorPosition {
		return this.vertical(config, model, lineNumber, column, leftoverVisibleColumns, lineNumber - count, allowMoveOnFirstLine);
	}

	public static moveUp(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, inSelectionMode: boolean, linesCount: number): SingleCursorState {
		let lineNumber: number,
			column: number;

		if (cursor.hasSelection() && !inSelectionMode) {
			// If we are in selection mode, move up acts relative to the beginning of selection
			lineNumber = cursor.selection.startLineNumber;
			column = cursor.selection.startColumn;
		} else {
			lineNumber = cursor.position.lineNumber;
			column = cursor.position.column;
		}

		let r = MoveOperations.up(config, model, lineNumber, column, cursor.leftoverVisibleColumns, linesCount, true);

		return cursor.move(inSelectionMode, r.lineNumber, r.column, r.leftoverVisibleColumns);
	}

	public static translateUp(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState): SingleCursorState {

		let selection = cursor.selection;

		let selectionStart = MoveOperations.up(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, 1, false);
		let position = MoveOperations.up(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, 1, false);

		return new SingleCursorState(
			new Range(selectionStart.lineNumber, selectionStart.column, selectionStart.lineNumber, selectionStart.column),
			selectionStart.leftoverVisibleColumns,
			new Position(position.lineNumber, position.column),
			position.leftoverVisibleColumns
		);
	}

	private static _isBlankLine(model: ICursorSimpleModel, lineNumber: number): boolean {
		if (model.getLineFirstNonWhitespaceColumn(lineNumber) === 0) {
			// empty or contains only whitespace
			return true;
		}
		return false;
	}

	public static moveToPrevBlankLine(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, inSelectionMode: boolean): SingleCursorState {
		let lineNumber = cursor.position.lineNumber;

		// If our current line is blank, move to the previous non-blank line
		while (lineNumber > 1 && this._isBlankLine(model, lineNumber)) {
			lineNumber--;
		}

		// Find the previous blank line
		while (lineNumber > 1 && !this._isBlankLine(model, lineNumber)) {
			lineNumber--;
		}

		return cursor.move(inSelectionMode, lineNumber, model.getLineMinColumn(lineNumber), 0);
	}

	public static moveToNextBlankLine(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, inSelectionMode: boolean): SingleCursorState {
		const lineCount = model.getLineCount();
		let lineNumber = cursor.position.lineNumber;
		withTestCodeEditor([
			'var x = (3 * 5)',
			'var y = (3 * 5)',
			'var z = (3 * 5)',
		], { serviceCollection: serviceCollection }, (editor) => {

			let findController = editor.registerAndInstantiateContribution(CommonFindController.ID, CommonFindController);
			let multiCursorSelectController = editor.registerAndInstantiateContribution(MultiCursorSelectionController.ID, MultiCursorSelectionController);
			let selectHighlightsAction = new SelectHighlightsAction();

			editor.setSelection(new Selection(2, 9, 2, 16));

			selectHighlightsAction.run(null!, editor);
			assert.deepStrictEqual(editor.getSelections()!.map(fromRange), [
				[2, 9, 2, 16],
				[1, 9, 1, 16],
				[3, 9, 3, 16],
			]);

			editor.trigger('test', 'removeSecondaryCursors', null);

			assert.deepStrictEqual(fromRange(editor.getSelection()!), [2, 9, 2, 16]);

			multiCursorSelectController.dispose();
			findController.dispose();
		});
	});

	test('issue #5400: "Select All Occurrences of Find Match" does not select all if find uses regex', () => {
		withTestCodeEditor([
			'something',
			'someething',
			'someeething',
			'nothing'
		], { serviceCollection: serviceCollection }, (editor) => {

			let findController = editor.registerAndInstantiateContribution(CommonFindController.ID, CommonFindController);
			let multiCursorSelectController = editor.registerAndInstantiateContribution(MultiCursorSelectionController.ID, MultiCursorSelectionController);
			let selectHighlightsAction = new SelectHighlightsAction();

			editor.setSelection(new Selection(1, 1, 1, 1));
			findController.getState().change({ searchString: 'some+thing', isRegex: true, isRevealed: true }, false);

			selectHighlightsAction.run(null!, editor);
			assert.deepStrictEqual(editor.getSelections()!.map(fromRange), [
				[1, 1, 1, 10],
				[2, 1, 2, 11],
				[3, 1, 3, 12],
			]);

			assert.strictEqual(findController.getState().searchString, 'some+thing');

			multiCursorSelectController.dispose();
			findController.dispose();
		});
	});

	test('AddSelectionToNextFindMatchAction can work with multiline', () => {
		withTestCodeEditor([
			'',
			'qwe',

~~~

#### 4. bash

~~~
cd /testbed; git log --oneline -S"logicalLine" -- src/vs/editor | cat; grep -n "class CursorState\b" -A60 src/vs/editor/common/controller/cursorCommon.ts; cat src/vs/editor/common/controller/oneCursor.ts | sed -n 60,160p; ls; ls test/unit test/unit/node; cat .mocharc* ; grep -n '"compile\|"watch\|gulp' package.json; grep -n "modelPositionIsVisible\|getHiddenAreas\|setHiddenAreas\|getModelLineViewLineCount" -r src/vs/editor/common/viewModel/*.ts; grep -rn "setHiddenAreas" src/vs/editor --include=*.test.ts | head
~~~

**Result 4**

~~~
exit code 0, 5.4s
517049f0b98 Add `logicalLine` argument to `mutlicursor.insertBelow` and `mutlicursor.insertAbove`
c39db8fe0e5 updated logical line logic
356:export class CursorState {
357-	_cursorStateBrand: void = undefined;
358-
359-	public static fromModelState(modelState: SingleCursorState): PartialModelCursorState {
360-		return new PartialModelCursorState(modelState);
361-	}
362-
363-	public static fromViewState(viewState: SingleCursorState): PartialViewCursorState {
364-		return new PartialViewCursorState(viewState);
365-	}
366-
367-	public static fromModelSelection(modelSelection: ISelection): PartialModelCursorState {
368-		const selectionStartLineNumber = modelSelection.selectionStartLineNumber;
369-		const selectionStartColumn = modelSelection.selectionStartColumn;
370-		const positionLineNumber = modelSelection.positionLineNumber;
371-		const positionColumn = modelSelection.positionColumn;
372-		const modelState = new SingleCursorState(
373-			new Range(selectionStartLineNumber, selectionStartColumn, selectionStartLineNumber, selectionStartColumn), 0,
374-			new Position(positionLineNumber, positionColumn), 0
375-		);
376-		return CursorState.fromModelState(modelState);
377-	}
378-
379-	public static fromModelSelections(modelSelections: readonly ISelection[]): PartialModelCursorState[] {
380-		let states: PartialModelCursorState[] = [];
381-		for (let i = 0, len = modelSelections.length; i < len; i++) {
382-			states[i] = this.fromModelSelection(modelSelections[i]);
383-		}
384-		return states;
385-	}
386-
387-	readonly modelState: SingleCursorState;
388-	readonly viewState: SingleCursorState;
389-
390-	constructor(modelState: SingleCursorState, viewState: SingleCursorState) {
391-		this.modelState = modelState;
392-		this.viewState = viewState;
393-	}
394-
395-	public equals(other: CursorState): boolean {
396-		return (this.viewState.equals(other.viewState) && this.modelState.equals(other.modelState));
397-	}
398-}
399-
400-export class EditOperationResult {
401-	_editOperationResultBrand: void = undefined;
402-
403-	readonly type: EditOperationType;
404-	readonly commands: Array<ICommand | null>;
405-	readonly shouldPushStackElementBefore: boolean;
406-	readonly shouldPushStackElementAfter: boolean;
407-
408-	constructor(
409-		type: EditOperationType,
410-		commands: Array<ICommand | null>,
411-		opts: {
412-			shouldPushStackElementBefore: boolean;
413-			shouldPushStackElementAfter: boolean;
414-		}
415-	) {
416-		this.type = type;
	public asCursorState(): CursorState {
		return new CursorState(this.modelState, this.viewState);
	}

	public readSelectionFromMarkers(context: CursorContext): Selection {
		const range = context.model._getTrackedRange(this._selTrackedRange!)!;
		if (this.modelState.selection.getDirection() === SelectionDirection.LTR) {
			return new Selection(range.startLineNumber, range.startColumn, range.endLineNumber, range.endColumn);
		}
		return new Selection(range.endLineNumber, range.endColumn, range.startLineNumber, range.startColumn);
	}

	public ensureValidState(context: CursorContext): void {
		this._setState(context, this.modelState, this.viewState);
	}

	public setState(context: CursorContext, modelState: SingleCursorState | null, viewState: SingleCursorState | null): void {
		this._setState(context, modelState, viewState);
	}

	private static _validatePositionWithCache(viewModel: ICursorSimpleModel, position: Position, cacheInput: Position, cacheOutput: Position): Position {
		if (position.equals(cacheInput)) {
			return cacheOutput;
		}
		return viewModel.normalizePosition(position, PositionAffinity.None);
	}

	private static _validateViewState(viewModel: ICursorSimpleModel, viewState: SingleCursorState): SingleCursorState {
		const position = viewState.position;
		const sStartPosition = viewState.selectionStart.getStartPosition();
		const sEndPosition = viewState.selectionStart.getEndPosition();

		const validPosition = viewModel.normalizePosition(position, PositionAffinity.None);
		const validSStartPosition = this._validatePositionWithCache(viewModel, sStartPosition, position, validPosition);
		const validSEndPosition = this._validatePositionWithCache(viewModel, sEndPosition, sStartPosition, validSStartPosition);

		if (position.equals(validPosition) && sStartPosition.equals(validSStartPosition) && sEndPosition.equals(validSEndPosition)) {
			// fast path: the state is valid
			return viewState;
		}

		return new SingleCursorState(
			Range.fromPositions(validSStartPosition, validSEndPosition),
			viewState.selectionStartLeftoverVisibleColumns + sStartPosition.column - validSStartPosition.column,
			validPosition,
			viewState.leftoverVisibleColumns + position.column - validPosition.column,
		);
	}

	private _setState(context: CursorContext, modelState: SingleCursorState | null, viewState: SingleCursorState | null): void {
		if (viewState) {
			viewState = Cursor._validateViewState(context.viewModel, viewState);
		}

		if (!modelState) {
			if (!viewState) {
				return;
			}
			// We only have the view state => compute the model state
			const selectionStart = context.model.validateRange(
				context.coordinatesConverter.convertViewRangeToModelRange(viewState.selectionStart)
			);

			const position = context.model.validatePosition(
				context.coordinatesConverter.convertViewPositionToModelPosition(viewState.position)
			);

			modelState = new SingleCursorState(selectionStart, viewState.selectionStartLeftoverVisibleColumns, position, viewState.leftoverVisibleColumns);
		} else {
			// Validate new model state
			const selectionStart = context.model.validateRange(modelState.selectionStart);
			const selectionStartLeftoverVisibleColumns = modelState.selectionStart.equalsRange(selectionStart) ? modelState.selectionStartLeftoverVisibleColumns : 0;

			const position = context.model.validatePosition(
				modelState.position
			);
			const leftoverVisibleColumns = modelState.position.equals(position) ? modelState.leftoverVisibleColumns : 0;

			modelState = new SingleCursorState(selectionStart, selectionStartLeftoverVisibleColumns, position, leftoverVisibleColumns);
		}

		if (!viewState) {
			// We only have the model state => compute the view state
			const viewSelectionStart1 = context.coordinatesConverter.convertModelPositionToViewPosition(new Position(modelState.selectionStart.startLineNumber, modelState.selectionStart.startColumn));
			const viewSelectionStart2 = context.coordinatesConverter.convertModelPositionToViewPosition(new Position(modelState.selectionStart.endLineNumber, modelState.selectionStart.endColumn));
			const viewSelectionStart = new Range(viewSelectionStart1.lineNumber, viewSelectionStart1.column, viewSelectionStart2.lineNumber, viewSelectionStart2.column);
			const viewPosition = context.coordinatesConverter.convertModelPositionToViewPosition(modelState.position);
			viewState = new SingleCursorState(viewSelectionStart, modelState.selectionStartLeftoverVisibleColumns, viewPosition, modelState.leftoverVisibleColumns);
		} else {
			// Validate new view state
			const viewSelectionStart = context.coordinatesConverter.validateViewRange(viewState.selectionStart, modelState.selectionStart);
			const viewPosition = context.coordinatesConverter.validateViewPosition(viewState.position, modelState.position);
			viewState = new SingleCursorState(viewSelectionStart, modelState.selectionStartLeftoverVisibleColumns, viewPosition, modelState.leftoverVisibleColumns);
		}

		this.modelState = modelState;
		this.viewState = viewState;

		this._updateTrackedRange(context);
	}
}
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
test/unit:
README.md
assert.js
browser
coverage.js
electron
fullJsonStreamReporter.js
node
reporter.js

test/unit/node:
all.js
browser.js
css.mock.js
index.html
/bin/cat: '.mocharc*': No such file or directory
16:    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
17:    "watch": "npm-run-all -lp watch-client watch-extensions",
18:    "watchd": "deemon yarn watch",
19:    "watch-webd": "deemon yarn watch-web",
24:    "watch-client": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-client",
25:    "watch-clientd": "deemon yarn watch-client",
27:    "watch-extensions": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-extensions watch-extension-media",
28:    "watch-extensionsd": "deemon yarn watch-extensions",
32:    "gulp": "node --max_old_space_size=8192 ./node_modules/gulp/bin/gulp.js",
47:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
48:    "watch-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-web",
51:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
52:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
53:    "minify-vscode": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode",
54:    "minify-vscode-reh": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode-reh",
55:    "minify-vscode-reh-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode-reh-web",
56:    "hygiene": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js hygiene",
57:    "core-ci": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js core-ci",
58:    "extensions-ci": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js extensions-ci"
106:    "@types/gulp-postcss": "^8.0.0",
144:    "gulp": "^4.0.0",
145:    "gulp-atom-electron": "1.32.0",
146:    "gulp-azure-storage": "^0.11.1",
147:    "gulp-bom": "^3.0.0",
148:    "gulp-buffer": "0.0.2",
149:    "gulp-concat": "^2.6.1",
150:    "gulp-eslint": "^5.0.0",
151:    "gulp-filter": "^5.1.0",
152:    "gulp-flatmap": "^1.0.2",
153:    "gulp-gunzip": "^1.0.0",
154:    "gulp-gzip": "^1.4.2",
155:    "gulp-json-editor": "^2.5.0",
156:    "gulp-plumber": "^1.2.0",
157:    "gulp-postcss": "^9.0.0",
158:    "gulp-remote-retry-src": "^0.6.0",
159:    "gulp-rename": "^1.2.0",
160:    "gulp-replace": "^0.5.4",
161:    "gulp-shell": "^0.6.5",
162:    "gulp-sourcemaps": "^3.0.0",
163:    "gulp-tsb": "4.0.6",
164:    "gulp-untar": "^0.0.7",
165:    "gulp-vinyl-zip": "^2.1.2",
src/vs/editor/common/viewModel/splitLinesCollection.ts:59:	getHiddenAreas(): Range[];
src/vs/editor/common/viewModel/splitLinesCollection.ts:60:	setHiddenAreas(_ranges: Range[]): boolean;
src/vs/editor/common/viewModel/splitLinesCollection.ts:128:	public modelPositionIsVisible(modelPosition: Position): boolean {
src/vs/editor/common/viewModel/splitLinesCollection.ts:129:		return this._lines.modelPositionIsVisible(modelPosition.lineNumber, modelPosition.column);
src/vs/editor/common/viewModel/splitLinesCollection.ts:132:	public getModelLineViewLineCount(modelLineNumber: number): number {
src/vs/editor/common/viewModel/splitLinesCollection.ts:133:		return this._lines.getModelLineViewLineCount(modelLineNumber);
src/vs/editor/common/viewModel/splitLinesCollection.ts:272:		this._constructLines(/*resetHiddenAreas*/true, null);
src/vs/editor/common/viewModel/splitLinesCollection.ts:283:	private _constructLines(resetHiddenAreas: boolean, previousLineBreaks: ((LineBreakData | null)[]) | null): void {
src/vs/editor/common/viewModel/splitLinesCollection.ts:286:		if (resetHiddenAreas) {
src/vs/editor/common/viewModel/splitLinesCollection.ts:330:	public getHiddenAreas(): Range[] {
src/vs/editor/common/viewModel/splitLinesCollection.ts:361:	public setHiddenAreas(_ranges: Range[]): boolean {
src/vs/editor/common/viewModel/splitLinesCollection.ts:431:			this.setHiddenAreas([]);
src/vs/editor/common/viewModel/splitLinesCollection.ts:437:	public modelPositionIsVisible(modelLineNumber: number, _modelColumn: number): boolean {
src/vs/editor/common/viewModel/splitLinesCollection.ts:445:	public getModelLineViewLineCount(modelLineNumber: number): number {
src/vs/editor/common/viewModel/splitLinesCollection.ts:459:		this._constructLines(/*resetHiddenAreas*/false, null);
src/vs/editor/common/viewModel/splitLinesCollection.ts:488:		this._constructLines(/*resetHiddenAreas*/false, previousLineBreaks);
src/vs/editor/common/viewModel/splitLinesCollection.ts:503:		this._constructLines(/*resetHiddenAreas*/true, null);
src/vs/editor/common/viewModel/splitLinesCollection.ts:529:		// cannot use this.getHiddenAreas() because those decorations have already seen the effect of this model change
src/vs/editor/common/viewModel/splitLinesCollection.ts:608:			this.setHiddenAreas([]);
src/vs/editor/common/viewModel/splitLinesCollection.ts:1685:	public modelPositionIsVisible(modelPosition: Position): boolean {
src/vs/editor/common/viewModel/splitLinesCollection.ts:1694:	public getModelLineViewLineCount(modelLineNumber: number): number {
src/vs/editor/common/viewModel/splitLinesCollection.ts:1718:	public getHiddenAreas(): Range[] {
src/vs/editor/common/viewModel/splitLinesCollection.ts:1722:	public setHiddenAreas(_ranges: Range[]): boolean {
src/vs/editor/common/viewModel/viewModel.ts:90:	modelPositionIsVisible(modelPosition: Position): boolean;
src/vs/editor/common/viewModel/viewModel.ts:91:	getModelLineViewLineCount(modelLineNumber: number): number;
src/vs/editor/common/viewModel/viewModelImpl.ts:453:	public setHiddenAreas(ranges: Range[]): void {
src/vs/editor/common/viewModel/viewModelImpl.ts:457:			lineMappingChanged = this._lines.setHiddenAreas(ranges);
src/vs/editor/common/viewModel/viewModelImpl.ts:498:		const hiddenAreas = this._lines.getHiddenAreas();
src/vs/editor/test/common/viewModel/viewModelImpl.test.ts:90:			viewModel.setHiddenAreas([new Range(1, 1, 3, 1)]);
src/vs/editor/test/common/viewModel/viewModelImpl.test.ts:107:			viewModel.setHiddenAreas([new Range(1, 1, 1, 1)]);
src/vs/editor/test/common/viewModel/viewModelImpl.test.ts:282:				viewModel.setHiddenAreas([
src/vs/editor/test/common/viewModel/splitLinesCollection.test.ts:214:			linesCollection.setHiddenAreas([
src/vs/editor/test/common/viewModel/splitLinesCollection.test.ts:546:			splitLinesCollection.setHiddenAreas([new Range(2, 1, 4, 1)]);
src/vs/editor/test/common/viewModel/splitLinesCollection.test.ts:716:			splitLinesCollection.setHiddenAreas([new Range(2, 1, 4, 1)]);

~~~

**Solver note**

~~~
The editor's undocumented `logicalLine: true` argument already does what the issue asks, but the default is view lines, and logical movement ignores folded lines. I'm writing tests for both before touching the source.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/src/vs/editor/contrib/multicursor/test/multicursor.test.ts",
 "old": "\t\t\taddCursorDownAction.run(null!, editor, {});\n\t\t\tassert.strictEqual(viewModel.getSelections().length, 1);\n\t\t});\n\t});\n\n});",
 "new": "\t\t\taddCursorDownAction.run(null!, editor, {});\n\t\t\tassert.strictEqual(viewModel.getSelections().length, 1);\n\t\t});\n\t});\n\n\tconst wrappedText = ['a'.repeat(20), 'a'.repeat(20)];\n\tconst wrapOptions = { wordWrap: 'wordWrapColumn', wordWrapColumn: 10 } as const;\n\n\ttest('issue #26393: Multiple cursors + Word wrap', () => {\n\t\twithTestCodeEditor(wrappedText, wrapOptions, (editor, viewModel) => {\n\t\t\tnew InsertCursorBelow().run(null!, editor, {});\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[1, 1, 1, 1], [2, 1, 2, 1]]);\n\t\t\tassert.deepStrictEqual(viewModel.getCursorStates().map(s => s.viewState.position.lineNumber), [1, 3]);\n\t\t});\n\t});\n\n\ttest('issue #26393: insert cursor above with word wrap', () => {\n\t\twithTestCodeEditor(wrappedText, wrapOptions, (editor, viewModel) => {\n\t\t\teditor.setSelection(new Selection(2, 15, 2, 15));\n\t\t\tnew InsertCursorAbove().run(null!, editor, {});\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[2, 15, 2, 15], [1, 15, 1, 15]]);\n\t\t\tassert.deepStrictEqual(viewModel.getCursorStates().map(s => s.viewState.position.lineNumber), [4, 2]);\n\t\t});\n\t});\n\n\ttest('issue #26393: selections, and first/last wrapped line', () => {\n\t\twithTestCodeEditor(wrappedText, wrapOptions, (editor, viewModel) => {\n\t\t\teditor.setSelection(new Selection(1, 3, 1, 5));\n\t\t\tnew InsertCursorAbove().run(null!, editor, {});\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[1, 3, 1, 5]]);\n\t\t\tnew InsertCursorBelow().run(null!, editor, {});\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[1, 3, 1, 5], [2, 3, 2, 5]]);\n\t\t\tnew InsertCursorBelow().run(null!, editor, {});\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[1, 3, 1, 5], [2, 3, 2, 5]]);\n\t\t});\n\t});\n\n\ttest('issue #26393: `logicalLine` argument', () => {\n\t\twithTestCodeEditor(wrappedText, wrapOptions, (editor, viewModel) => {\n\t\t\tnew InsertCursorBelow().run(null!, editor, { logicalLine: false });\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[1, 1, 1, 1], [1, 11, 1, 11]]);\n\n\t\t\teditor.setSelection(new Selection(2, 11, 2, 11));\n\t\t\tnew InsertCursorAbove().run(null!, editor, { logicalLine: false });\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[2, 11, 2, 11], [2, 1, 2, 1]]);\n\n\t\t\teditor.setSelection(new Selection(1, 1, 1, 1));\n\t\t\tnew InsertCursorBelow().run(null!, editor, { logicalLine: true });\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[1, 1, 1, 1], [2, 1, 2, 1]]);\n\t\t});\n\t});\n\n\ttest('insert cursor above/below skips folded lines', () => {\n\t\twithTestCodeEditor(['line1', 'line2', 'line3', 'line4', 'line5', 'line6'], {}, (editor, viewModel) => {\n\t\t\tviewModel.setHiddenAreas([new Range(2, 1, 3, 1), new Range(6, 1, 6, 1)]);\n\n\t\t\teditor.setSelection(new Selection(1, 3, 1, 3));\n\t\t\tnew InsertCursorBelow().run(null!, editor, {});\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[1, 3, 1, 3], [4, 3, 4, 3]]);\n\n\t\t\teditor.setSelection(new Selection(4, 3, 4, 3));\n\t\t\tnew InsertCursorAbove().run(null!, editor, {});\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[4, 3, 4, 3], [1, 3, 1, 3]]);\n\n\t\t\t// only folded lines below\n\t\t\teditor.setSelection(new Selection(5, 3, 5, 3));\n\t\t\tnew InsertCursorBelow().run(null!, editor, {});\n\t\t\tassert.deepStrictEqual(viewModel.getSelections().map(fromRange), [[5, 3, 5, 3]]);\n\t\t});\n\t});\n\n});"
}
~~~

**Result 5**

~~~
Edited /testbed/src/vs/editor/contrib/multicursor/test/multicursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; cat test/unit/node/all.js | head -110; cat test/unit/README.md; cat .gitignore; ls node_modules/.bin | grep -E "tsc|esbuild|swc|electron|playwright"; ls -d out* .build 2>&1; grep -n "ICursorSimpleModel" -A14 src/vs/editor/common/controller/cursorCommon.ts | head -30; sed -n 1,16p src/vs/editor/common/controller/cursorMoveCommands.ts; node -v; nproc; free -g | head -2
~~~

**Result 6**

~~~
exit code 0, 0.6s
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
- to debug, open `<vscode>/test/unit/browser/renderer.html` inside a browser and use the `?m=<amd_module>`-query to specify what AMD module to load, e.g `file://[redacted-home]/Code/vscode/test/unit/browser/renderer.html?m=vs/base/test/common/strings.test` runs all tests from `strings.test.ts`
- to run only a subset of tests use the `--run` or `--glob` options

**Note**: you can enable verbose logging of playwright library by setting a `DEBUG` environment variable before running the tests (https://playwright.dev/docs/debug#verbose-api-logs)

## Run (with node)

    yarn run mocha --ui tdd --run src/vs/editor/test/browser/controller/cursor.test.ts

## Coverage

The following command will create a `coverage` folder at the root of the workspace:

**OS X and Linux**

    ./scripts/test.sh --coverage

**Windows**

    scripts\test --coverage
.DS_Store
.cache
npm-debug.log
Thumbs.db
node_modules/
.build/
extensions/**/dist/
/out*/
/extensions/**/out/
build/node_modules
coverage/
test_data/
test-results/
yarn-error.log
vscode.lsif
vscode.db
/.profile-oss
electron
playwright
tsc
/bin/ls: cannot access 'out*': No such file or directory
/bin/ls: cannot access '.build': No such file or directory
214:export interface ICursorSimpleModel {
215-	getLineCount(): number;
216-	getLineContent(lineNumber: number): string;
217-	getLineMinColumn(lineNumber: number): number;
218-	getLineMaxColumn(lineNumber: number): number;
219-	getLineFirstNonWhitespaceColumn(lineNumber: number): number;
220-	getLineLastNonWhitespaceColumn(lineNumber: number): number;
221-	normalizePosition(position: Position, affinity: PositionAffinity): Position;
222-
223-	/**
224-	 * Gets the column at which indentation stops at a given line.
225-	 * @internal
226-	 */
227-	getLineIndentColumn(lineNumber: number): number;
228-}
--
322:	public readonly viewModel: ICursorSimpleModel;
323-	public readonly coordinatesConverter: ICoordinatesConverter;
324-	public readonly cursorConfig: CursorConfiguration;
325-
326:	constructor(model: ITextModel, viewModel: ICursorSimpleModel, coordinatesConverter: ICoordinatesConverter, cursorConfig: CursorConfiguration) {
327-		this.model = model;
328-		this.viewModel = viewModel;
329-		this.coordinatesConverter = coordinatesConverter;
330-		this.cursorConfig = cursorConfig;
331-	}
332-}
333-
334-export class PartialModelCursorState {
335-	readonly modelState: SingleCursorState;
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as types from 'vs/base/common/types';
import { CursorState, ICursorSimpleModel, PartialCursorState, SingleCursorState } from 'vs/editor/common/controller/cursorCommon';
import { MoveOperations } from 'vs/editor/common/controller/cursorMoveOperations';
import { WordOperations } from 'vs/editor/common/controller/cursorWordOperations';
import { IPosition, Position } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import { ICommandHandlerDescription } from 'vs/platform/commands/common/commands';
import { IViewModel } from 'vs/editor/common/viewModel/viewModel';

export class CursorMoveCommands {

v14.21.3
6
              total        used        free      shared  buff/cache   available
Mem:              5           3           0           0           2           2

~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; cat src/tsconfig.base.json; cat > /tmp/tp.js <<'E'\nconst ts=require('/testbed/node_modules/typescript'),fs=require('fs'),p=require('path');\nconst o={module:ts.ModuleKind.AMD,target:ts.ScriptTarget.ES2020,experimentalDecorators:true,preserveConstEnums:true,importsNotUsedAsValues:0,removeComments:false,useDefineForClassFields:false};\nconst one=f=>{const d=f.replace('/testbed/src','/testbed/out');fs.mkdirSync(p.dirname(d),{recursive:true});\n if(/\\.d\\.ts$/.test(f))return; if(/\\.ts$/.test(f))fs.writeFileSync(d.replace(/ts$/,'js'),ts.transpileModule(fs.readFileSync(f,'utf8'),{compilerOptions:o,fileName:f}).outputText); else fs.copyFileSync(f,d)};\nconst walk=d=>{for(const e of fs.readdirSync(d,{withFileTypes:true})){const f=p.join(d,e.name);e.isDirectory()?walk(f):one(f)}};\nprocess.argv.length>2?process.argv.slice(2).forEach(f=>one(p.resolve(f))):walk('/testbed/src');\nE\ntime node /tmp/tp.js && npx mocha test/unit/node/all.js --delay --ui tdd --run src/vs/editor/contrib/multicursor/test/multicursor.test.ts 2>&1 | tail -90",
 "timeout_s": 900
}
~~~

**Result 7**

~~~
exit code 0, 160.0s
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

real	2m38.030s
user	3m5.932s
sys	0m5.777s
There is a dependency cycle between 'vs/editor/common/modes' and 'vs/editor/common/modes/tokenizationRegistry'. The cyclic path follows:
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes
The factory method of "vs/editor/common/modes/supports" has thrown an exception
ReferenceError: modes_1 is not defined
    at /testbed/out/vs/editor/common/modes/supports.js:55:66
    at Object.<anonymous> (/testbed/out/vs/editor/common/modes/supports.js:56:7)
    at Function.Module._safeInvokeFunction (/testbed/out/vs/loader.js:1160:45)
    at Function.Module._invokeFactory (/testbed/out/vs/loader.js:1179:29)
    at Module.complete (/testbed/out/vs/loader.js:1192:36)
    at ModuleManager._onModuleComplete (/testbed/out/vs/loader.js:1818:20)
    at ModuleManager._resolve (/testbed/out/vs/loader.js:1778:22)
    at ModuleManager.defineModule (/testbed/out/vs/loader.js:1421:18)
    at ModuleManager._onLoad (/testbed/out/vs/loader.js:1501:22)
    at Object.callback (/testbed/out/vs/loader.js:1682:31)
    at OnlyOnceScriptLoader.triggerCallback (/testbed/out/vs/loader.js:625:36)
    at /testbed/out/vs/loader.js:619:90
    at NodeScriptLoader._createAndEvalScript (/testbed/out/vs/loader.js:915:17)
    at /testbed/out/vs/loader.js:894:40
    at FSReqCallback.readFileAfterClose [as oncomplete] (internal/fs/read_file_context.js:71:3) {
  phase: 'factory',
  moduleId: 'vs/editor/common/modes/supports'
}
There is a dependency cycle between 'vs/editor/common/model/textModel' and 'vs/editor/common/model/bracketPairs/bracketPairsImpl'. The cyclic path follows:
vs/editor/common/model/textModel =>
vs/editor/common/model/bracketPairs/bracketPairsImpl =>
vs/editor/common/model/textModel
There is a dependency cycle between 'vs/base/common/uri' and 'vs/base/common/marshalling'. The cyclic path follows:
vs/base/common/uri =>
vs/base/common/marshalling =>
vs/base/common/uri
There is a dependency cycle between 'vs/editor/common/viewLayout/lineDecorations' and 'vs/editor/common/viewLayout/viewLineRenderer'. The cyclic path follows:
vs/editor/common/viewLayout/lineDecorations =>
vs/editor/common/viewLayout/viewLineRenderer =>
vs/editor/common/viewLayout/lineDecorations

~~~

**Assistant**

~~~
Per-file transpiling can't inline const enums. A real `tsc` run over just this test's import graph fixes that and also type-checks it.
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/tsconfig.json <<'E'\n{\"extends\":\"/testbed/src/tsconfig.base.json\",\"compilerOptions\":{\"baseUrl\":\"/testbed/src\",\"paths\":{\"vs/*\":[\"./vs/*\"]},\"target\":\"es2020\",\"outDir\":\"/testbed/out\",\"rootDir\":\"/testbed/src\",\"preserveConstEnums\":true,\"useDefineForClassFields\":false,\"typeRoots\":[\"/testbed/node_modules/@types\"],\"types\":[\"keytar\",\"mocha\",\"semver\",\"sinon\",\"winreg\",\"trusted-types\",\"wicg-file-system-access\"],\"skipLibCheck\":true,\"incremental\":true,\"tsBuildInfoFile\":\"/tmp/b.info\"},\n\"files\":[\"/testbed/src/vs/editor/contrib/multicursor/test/multicursor.test.ts\",\"/testbed/src/vs/editor/test/browser/controller/cursor.test.ts\",\"/testbed/src/vs/editor/test/browser/controller/cursorMoveCommand.test.ts\"],\"include\":[\"/testbed/src/typings/*.d.ts\",\"/testbed/src/vs/*.d.ts\"]}\nE\ntime node --max-old-space-size=4000 node_modules/.bin/tsc -p /tmp/tsconfig.json | tail -20\nnpx mocha test/unit/node/all.js --delay --ui tdd --run src/vs/editor/contrib/multicursor/test/multicursor.test.ts 2>&1 | grep -v \"cycle\\|=>\" | tail -110",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
exit code 0, 50.9s
src/vs/editor/contrib/multicursor/test/multicursor.test.ts(5,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/test/browser/controller/cursor.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/test/browser/controller/cursorMoveCommand.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`

real	0m46.658s
user	0m57.612s
sys	0m2.037s
    ]
  ]
      + expected - actual

           1
           1
         ]
         [
      +    2
           1
      -    11
      +    2
           1
      -    11
         ]
       ]

      at /testbed/out/vs/editor/contrib/multicursor/test/multicursor.test.js:39:24
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at Context.<anonymous> (out/vs/editor/contrib/multicursor/test/multicursor.test.js:37:53)
      at processImmediate (internal/timers.js:464:21)

  2) Multicursor
       issue #26393: insert cursor above with word wrap:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected ... Lines skipped

  [
    [
...
    ],
    [
+     2,
+     5,
+     2,
+     5
-     1,
-     15,
-     1,
-     15
    ]
  ]
      + expected - actual

           2
           15
         ]
         [
      -    2
      -    5
      -    2
      -    5
      +    1
      +    15
      +    1
      +    15
         ]
       ]

      at /testbed/out/vs/editor/contrib/multicursor/test/multicursor.test.js:47:24
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at Context.<anonymous> (out/vs/editor/contrib/multicursor/test/multicursor.test.js:44:53)
      at processImmediate (internal/timers.js:464:21)

  3) Multicursor
       issue #26393: selections, and first/last wrapped line:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected ... Lines skipped

  [
    [
...
    ],
    [
+     1,
+     13,
+     1,
+     15
-     2,
-     3,
-     2,
-     5
    ]
  ]
      + expected - actual

           1
           5
         ]
         [
      -    1
      -    13
      -    1
      -    15
      +    2
      +    3
      +    2
      +    5
         ]
       ]

      at /testbed/out/vs/editor/contrib/multicursor/test/multicursor.test.js:57:24
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at Context.<anonymous> (out/vs/editor/contrib/multicursor/test/multicursor.test.js:52:53)
      at processImmediate (internal/timers.js:464:21)




~~~

**Assistant**

~~~
Failures are for the issue's reason: three wrap tests fail on the default, while the folding and explicit-argument tests already pass. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/src/vs/editor/contrib/multicursor/multicursor.ts",
 "old": "\t\tconst useLogicalLine = (args && args.logicalLine === true);",
 "new": "\t\t// Move by model lines unless view (wrapped) lines are explicitly requested\n\t\tconst useLogicalLine = !(args && args.logicalLine === false);",
 "replace_all": true
}
~~~

**Result 9**

~~~
Edited /testbed/src/vs/editor/contrib/multicursor/multicursor.ts (2 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/controller/cursorMoveCommands.ts",
 "old": "MoveOperations.translateDown(viewModel.cursorConfig, viewModel.model, cursor.modelState));",
 "new": "MoveOperations.translateDown(viewModel.cursorConfig, viewModel.model, cursor.modelState, isVisibleLine));"
}
~~~

**Result 10**

~~~
Edited /testbed/src/vs/editor/common/controller/cursorMoveCommands.ts (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/controller/cursorMoveCommands.ts",
 "old": "MoveOperations.translateUp(viewModel.cursorConfig, viewModel.model, cursor.modelState));",
 "new": "MoveOperations.translateUp(viewModel.cursorConfig, viewModel.model, cursor.modelState, isVisibleLine));"
}
~~~

**Result 11**

~~~
Edited /testbed/src/vs/editor/common/controller/cursorMoveCommands.ts (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/controller/cursorMoveCommands.ts",
 "old": "\tpublic static addCursorDown(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {\n",
 "new": "\tpublic static addCursorDown(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {\n\t\tconst isVisibleLine = (lineNumber: number) => viewModel.coordinatesConverter.modelPositionIsVisible(new Position(lineNumber, 1));\n"
}
~~~

**Result 12**

~~~
Edited /testbed/src/vs/editor/common/controller/cursorMoveCommands.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/controller/cursorMoveCommands.ts",
 "old": "\tpublic static addCursorUp(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {\n",
 "new": "\tpublic static addCursorUp(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {\n\t\tconst isVisibleLine = (lineNumber: number) => viewModel.coordinatesConverter.modelPositionIsVisible(new Position(lineNumber, 1));\n"
}
~~~

**Result 13**

~~~
Edited /testbed/src/vs/editor/common/controller/cursorMoveCommands.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/controller/cursorMoveOperations.ts",
 "old": "\tpublic static translateDown(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState): SingleCursorState {\n\t\tlet selection = cursor.selection;\n\n\t\tlet selectionStart = MoveOperations.down(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, 1, false);\n\t\tlet position = MoveOperations.down(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, 1, false);\n",
 "new": "\t/**\n\t * Returns how many lines away the next visible line is, or 0 if there is none in that direction.\n\t */\n\tprivate static _distanceToVisibleLine(model: ICursorSimpleModel, lineNumber: number, direction: 1 | -1, isVisibleLine: (lineNumber: number) => boolean): number {\n\t\tconst lineCount = model.getLineCount();\n\t\tfor (let candidate = lineNumber + direction; candidate >= 1 && candidate <= lineCount; candidate += direction) {\n\t\t\tif (isVisibleLine(candidate)) {\n\t\t\t\treturn Math.abs(candidate - lineNumber);\n\t\t\t}\n\t\t}\n\t\treturn 0;\n\t}\n\n\tpublic static translateDown(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, isVisibleLine: (lineNumber: number) => boolean = () => true): SingleCursorState {\n\t\tlet selection = cursor.selection;\n\n\t\tconst selectionStartDistance = this._distanceToVisibleLine(model, selection.selectionStartLineNumber, 1, isVisibleLine);\n\t\tconst positionDistance = this._distanceToVisibleLine(model, selection.positionLineNumber, 1, isVisibleLine);\n\t\tlet selectionStart = MoveOperations.down(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, selectionStartDistance, false);\n\t\tlet position = MoveOperations.down(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, positionDistance, false);\n"
}
~~~

**Result 14**

~~~
Edited /testbed/src/vs/editor/common/controller/cursorMoveOperations.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/vs/editor/common/controller/cursorMoveOperations.ts",
 "old": "\tpublic static translateUp(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState): SingleCursorState {\n\n\t\tlet selection = cursor.selection;\n\n\t\tlet selectionStart = MoveOperations.up(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, 1, false);\n\t\tlet position = MoveOperations.up(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, 1, false);\n",
 "new": "\tpublic static translateUp(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, isVisibleLine: (lineNumber: number) => boolean = () => true): SingleCursorState {\n\n\t\tlet selection = cursor.selection;\n\n\t\tconst selectionStartDistance = this._distanceToVisibleLine(model, selection.selectionStartLineNumber, -1, isVisibleLine);\n\t\tconst positionDistance = this._distanceToVisibleLine(model, selection.positionLineNumber, -1, isVisibleLine);\n\t\tlet selectionStart = MoveOperations.up(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, selectionStartDistance, false);\n\t\tlet position = MoveOperations.up(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, positionDistance, false);\n"
}
~~~

**Result 15**

~~~
Edited /testbed/src/vs/editor/common/controller/cursorMoveOperations.ts (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; node --max-old-space-size=4000 node_modules/.bin/tsc -p /tmp/tsconfig.json | grep error\nfor t in contrib/multicursor/test/multicursor test/browser/controller/cursor test/browser/controller/cursorMoveCommand; do npx mocha test/unit/node/all.js --delay --ui tdd --run src/vs/editor/$t.test.ts 2>&1 | grep -v \"cycle\\|=>\" | grep -A40 \"passing\"; done\nrm -rf out /tmp/b.info /tmp/tp.js /tmp/tsconfig.json; git status --short; git diff -- src/vs/editor/common src/vs/editor/contrib/multicursor/multicursor.ts | cat",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
exit code 0, 32.5s
src/vs/editor/contrib/multicursor/test/multicursor.test.ts(5,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
src/vs/editor/test/browser/controller/cursor.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
src/vs/editor/test/browser/controller/cursorMoveCommand.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  22 passing (177ms)

  237 passing (3s)

  48 passing (167ms)

 M src/vs/editor/common/controller/cursorMoveCommands.ts
 M src/vs/editor/common/controller/cursorMoveOperations.ts
 M src/vs/editor/contrib/multicursor/multicursor.ts
 M src/vs/editor/contrib/multicursor/test/multicursor.test.ts
diff --git a/src/vs/editor/common/controller/cursorMoveCommands.ts b/src/vs/editor/common/controller/cursorMoveCommands.ts
index 6dee5be5e5b..bd7d08eee58 100644
--- a/src/vs/editor/common/controller/cursorMoveCommands.ts
+++ b/src/vs/editor/common/controller/cursorMoveCommands.ts
@@ -15,12 +15,13 @@ import { IViewModel } from 'vs/editor/common/viewModel/viewModel';
 export class CursorMoveCommands {

    public static addCursorDown(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {
+		const isVisibleLine = (lineNumber: number) => viewModel.coordinatesConverter.modelPositionIsVisible(new Position(lineNumber, 1));
        let result: PartialCursorState[] = [], resultLen = 0;
        for (let i = 0, len = cursors.length; i < len; i++) {
            const cursor = cursors[i];
            result[resultLen++] = new CursorState(cursor.modelState, cursor.viewState);
            if (useLogicalLine) {
-				result[resultLen++] = CursorState.fromModelState(MoveOperations.translateDown(viewModel.cursorConfig, viewModel.model, cursor.modelState));
+				result[resultLen++] = CursorState.fromModelState(MoveOperations.translateDown(viewModel.cursorConfig, viewModel.model, cursor.modelState, isVisibleLine));
            } else {
                result[resultLen++] = CursorState.fromViewState(MoveOperations.translateDown(viewModel.cursorConfig, viewModel, cursor.viewState));
            }
@@ -29,12 +30,13 @@ export class CursorMoveCommands {
    }

    public static addCursorUp(viewModel: IViewModel, cursors: CursorState[], useLogicalLine: boolean): PartialCursorState[] {
+		const isVisibleLine = (lineNumber: number) => viewModel.coordinatesConverter.modelPositionIsVisible(new Position(lineNumber, 1));
        let result: PartialCursorState[] = [], resultLen = 0;
        for (let i = 0, len = cursors.length; i < len; i++) {
            const cursor = cursors[i];
            result[resultLen++] = new CursorState(cursor.modelState, cursor.viewState);
            if (useLogicalLine) {
-				result[resultLen++] = CursorState.fromModelState(MoveOperations.translateUp(viewModel.cursorConfig, viewModel.model, cursor.modelState));
+				result[resultLen++] = CursorState.fromModelState(MoveOperations.translateUp(viewModel.cursorConfig, viewModel.model, cursor.modelState, isVisibleLine));
            } else {
                result[resultLen++] = CursorState.fromViewState(MoveOperations.translateUp(viewModel.cursorConfig, viewModel, cursor.viewState));
            }
diff --git a/src/vs/editor/common/controller/cursorMoveOperations.ts b/src/vs/editor/common/controller/cursorMoveOperations.ts
index 781cf7f53be..70c3a2c5a31 100644
--- a/src/vs/editor/common/controller/cursorMoveOperations.ts
+++ b/src/vs/editor/common/controller/cursorMoveOperations.ts
@@ -210,11 +210,26 @@ export class MoveOperations {
        return cursor.move(inSelectionMode, r.lineNumber, r.column, r.leftoverVisibleColumns);
    }

-	public static translateDown(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState): SingleCursorState {
+	/**
+	 * Returns how many lines away the next visible line is, or 0 if there is none in that direction.
+	 */
+	private static _distanceToVisibleLine(model: ICursorSimpleModel, lineNumber: number, direction: 1 | -1, isVisibleLine: (lineNumber: number) => boolean): number {
+		const lineCount = model.getLineCount();
+		for (let candidate = lineNumber + direction; candidate >= 1 && candidate <= lineCount; candidate += direction) {
+			if (isVisibleLine(candidate)) {
+				return Math.abs(candidate - lineNumber);
+			}
+		}
+		return 0;
+	}
+
+	public static translateDown(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, isVisibleLine: (lineNumber: number) => boolean = () => true): SingleCursorState {
        let selection = cursor.selection;

-		let selectionStart = MoveOperations.down(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, 1, false);
-		let position = MoveOperations.down(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, 1, false);
+		const selectionStartDistance = this._distanceToVisibleLine(model, selection.selectionStartLineNumber, 1, isVisibleLine);
+		const positionDistance = this._distanceToVisibleLine(model, selection.positionLineNumber, 1, isVisibleLine);
+		let selectionStart = MoveOperations.down(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, selectionStartDistance, false);
+		let position = MoveOperations.down(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, positionDistance, false);

        return new SingleCursorState(
            new Range(selectionStart.lineNumber, selectionStart.column, selectionStart.lineNumber, selectionStart.column),
@@ -246,12 +261,14 @@ export class MoveOperations {
        return cursor.move(inSelectionMode, r.lineNumber, r.column, r.leftoverVisibleColumns);
    }

-	public static translateUp(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState): SingleCursorState {
+	public static translateUp(config: CursorConfiguration, model: ICursorSimpleModel, cursor: SingleCursorState, isVisibleLine: (lineNumber: number) => boolean = () => true): SingleCursorState {

        let selection = cursor.selection;

-		let selectionStart = MoveOperations.up(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, 1, false);
-		let position = MoveOperations.up(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, 1, false);
+		const selectionStartDistance = this._distanceToVisibleLine(model, selection.selectionStartLineNumber, -1, isVisibleLine);
+		const positionDistance = this._distanceToVisibleLine(model, selection.positionLineNumber, -1, isVisibleLine);
+		let selectionStart = MoveOperations.up(config, model, selection.selectionStartLineNumber, selection.selectionStartColumn, cursor.selectionStartLeftoverVisibleColumns, selectionStartDistance, false);
+		let position = MoveOperations.up(config, model, selection.positionLineNumber, selection.positionColumn, cursor.leftoverVisibleColumns, positionDistance, false);

        return new SingleCursorState(
            new Range(selectionStart.lineNumber, selectionStart.column, selectionStart.lineNumber, selectionStart.column),
diff --git a/src/vs/editor/contrib/multicursor/multicursor.ts b/src/vs/editor/contrib/multicursor/multicursor.ts
index 3d6e21879cc..7dfce24bbdc 100644
--- a/src/vs/editor/contrib/multicursor/multicursor.ts
+++ b/src/vs/editor/contrib/multicursor/multicursor.ts
@@ -70,7 +70,8 @@ export class InsertCursorAbove extends EditorAction {
            return;
        }

-		const useLogicalLine = (args && args.logicalLine === true);
+		// Move by model lines unless view (wrapped) lines are explicitly requested
+		const useLogicalLine = !(args && args.logicalLine === false);
        const viewModel = editor._getViewModel();

        if (viewModel.cursorConfig.readOnly) {
@@ -120,7 +121,8 @@ export class InsertCursorBelow extends EditorAction {
            return;
        }

-		const useLogicalLine = (args && args.logicalLine === true);
+		// Move by model lines unless view (wrapped) lines are explicitly requested
+		const useLogicalLine = !(args && args.logicalLine === false);
        const viewModel = editor._getViewModel();

        if (viewModel.cursorConfig.readOnly) {

~~~

**Assistant**

~~~
**Add Cursor Above** and **Add Cursor Below** now add the new cursor on the next real line at the same column. Before, with word wrap on, the cursor went to the next wrapped segment of the same line. The multicursor, cursor and cursor-move test files all pass. A `tsc` check of the code those tests import shows no errors in the changed source. It only reports missing type declarations for `assert`, in the test files.

- **New default:** the commands already had a `logicalLine` argument that did this, but it was off unless you set it. It is now on by default (`multicursor.ts`).
- **Getting the old behaviour back:** bind the command with `"args": { "logicalLine": false }`. There is no new `editor.*` setting.
- **Folded code:** moving by real lines would have put cursors inside folded regions, so the commands now skip hidden lines. If only folded lines remain in that direction, no cursor is added. This is in `cursorMoveOperations.ts` and `cursorMoveCommands.ts`.

I added tests to `multicursor.test.ts` for adding above and below with wrapping, selections, the first and last line, both `logicalLine` values, and folding. The three that check the new wrapping default failed before the fix.

Column selection (the `cursorColumnSelect…` commands) still works on wrapped lines. I read the issue as being about the add-cursor commands, but I couldn't view the GIFs to confirm that.
~~~

Session completed.
