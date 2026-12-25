# microsoft__vscode-110094

Local evaluation result: unresolved.

Submitted patch SHA-256: `3307281bef4fbc422bbafa9983bffcdaefcccd0d43d27d25dcbde94f5b5ba67d`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rn -i "autoClosingPair" src/vs --include=*.ts -l; grep -n '"scripts"' -A25 package.json; ls; ls out | head
~~~

#### 2. bash

~~~
cat src/vs/editor/common/controller/cursorTypeOperations.ts | sed -n 420,960p
~~~

**Result 1**

~~~
exit code 0, 0.6s
8c76afad6c Fixes #108160: Handle padding in mouse target computation
9d389f0364 Handle error case for candidate ports Part of microsoft/vscode-remote-release#2776
c6efea07b0 :lipstick:
 M package.json
 M yarn.lock
src/vs/editor/common/modes/languageConfiguration.ts
src/vs/editor/common/modes/supports/characterPair.ts
src/vs/editor/common/modes/languageConfigurationRegistry.ts
src/vs/editor/common/controller/cursorTypeOperations.ts
src/vs/editor/common/controller/cursor.ts
src/vs/editor/common/controller/cursorCommon.ts
src/vs/editor/common/controller/cursorDeleteOperations.ts
src/vs/editor/common/controller/cursorWordOperations.ts
src/vs/editor/contrib/wordOperations/wordOperations.ts
src/vs/editor/contrib/wordOperations/test/wordOperations.test.ts
src/vs/editor/test/browser/controller/cursor.test.ts
src/vs/editor/test/common/modes/supports/characterPair.test.ts
src/vs/editor/test/common/modes/languageConfiguration.test.ts
src/vs/monaco.d.ts
src/vs/vscode.d.ts
src/vs/workbench/api/browser/mainThreadLanguageFeatures.ts
src/vs/workbench/api/common/extHost.protocol.ts
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts
src/vs/workbench/test/browser/api/extHostDocumentData.test.perf-data.ts
11:  "scripts": {
12-    "test": "mocha",
13-    "test-browser": "node test/unit/browser/index.js",
14-    "preinstall": "node build/npm/preinstall.js",
15-    "postinstall": "node build/npm/postinstall.js",
16-    "compile": "gulp compile --max_old_space_size=4095",
17-    "watch": "concurrently \"npm:watch-client\" \"npm:watch-extensions\"",
18-    "watchd": "deemon yarn watch",
19-    "watch-webd": "deemon yarn watch-web",
20-    "kill-watchd": "deemon --kill yarn watch",
21-    "kill-watch-webd": "deemon --kill yarn watch-web",
22-    "restart-watchd": "deemon --restart yarn watch",
23-    "restart-watch-webd": "deemon --restart yarn watch-web",
24-    "watch-client": "gulp watch-client --max_old_space_size=4095",
25-    "watch-clientd": "deemon yarn watch-client",
26-    "kill-watch-clientd": "deemon --kill yarn watch-client",
27-    "watch-extensions": "gulp watch-extensions --max_old_space_size=4095",
28-    "watch-extensionsd": "deemon yarn watch-extensions",
29-    "kill-watch-extensionsd": "deemon --kill yarn watch-extensions",
30-    "mocha": "mocha test/unit/node/all.js --delay",
31-    "precommit": "node build/hygiene.js",
32-    "gulp": "gulp --max_old_space_size=8192",
33-    "electron": "node build/lib/electron",
34-    "7z": "7z",
35-    "update-grammars": "node build/npm/update-all-grammars.js",
36-    "update-localization-extension": "node build/npm/update-localization-extension.js",
CONTRIBUTING.md
LICENSE.txt
README.md
ThirdPartyNotices.txt
azure-pipelines.yml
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

~~~

**Result 2**

~~~
exit code 0, 0.1s
					new Range(range.startLineNumber, 1, range.endLineNumber, range.endColumn),
					config.normalizeIndentation(actualIndentation) + ch,
					false
				);
			} else {
				return TypeOperations._typeCommand(
					new Range(range.startLineNumber, 1, range.endLineNumber, range.endColumn),
					config.normalizeIndentation(actualIndentation) +
					model.getLineContent(range.startLineNumber).substring(firstNonWhitespace - 1, range.startColumn - 1) + ch,
					false
				);
			}
		}

		return null;
	}

	private static _isAutoClosingOvertype(config: CursorConfiguration, model: ITextModel, selections: Selection[], autoClosedCharacters: Range[], ch: string): boolean {
		if (config.autoClosingOvertype === 'never') {
			return false;
		}

		if (!config.autoClosingPairsClose2.has(ch)) {
			return false;
		}

		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];

			if (!selection.isEmpty()) {
				return false;
			}

			const position = selection.getPosition();
			const lineText = model.getLineContent(position.lineNumber);
			const afterCharacter = lineText.charAt(position.column - 1);

			if (afterCharacter !== ch) {
				return false;
			}

			// Do not over-type quotes after a backslash
			const chIsQuote = isQuote(ch);
			const beforeCharacter = position.column > 2 ? lineText.charCodeAt(position.column - 2) : CharCode.Null;
			if (beforeCharacter === CharCode.Backslash && chIsQuote) {
				return false;
			}

			// Must over-type a closing character typed by the editor
			if (config.autoClosingOvertype === 'auto') {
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

	private static _runAutoClosingOvertype(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string): EditOperationResult {
		let commands: ICommand[] = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];
			const position = selection.getPosition();
			const typeSelection = new Range(position.lineNumber, position.column, position.lineNumber, position.column + 1);
			commands[i] = new ReplaceCommand(typeSelection, ch);
		}
		return new EditOperationResult(EditOperationType.Typing, commands, {
			shouldPushStackElementBefore: (prevEditOperationType !== EditOperationType.Typing),
			shouldPushStackElementAfter: false
		});
	}

	private static _autoClosingPairIsSymmetric(autoClosingPair: StandardAutoClosingPairConditional): boolean {
		const { open, close } = autoClosingPair;
		return (open.indexOf(close) >= 0 || close.indexOf(open) >= 0);
	}

	private static _isBeforeClosingBrace(config: CursorConfiguration, autoClosingPair: StandardAutoClosingPairConditional, characterAfter: string) {
		const otherAutoClosingPairs = config.autoClosingPairsClose2.get(characterAfter);
		if (!otherAutoClosingPairs) {
			return false;
		}

		const thisBraceIsSymmetric = TypeOperations._autoClosingPairIsSymmetric(autoClosingPair);
		for (const otherAutoClosingPair of otherAutoClosingPairs) {
			const otherBraceIsSymmetric = TypeOperations._autoClosingPairIsSymmetric(otherAutoClosingPair);
			if (!thisBraceIsSymmetric && otherBraceIsSymmetric) {
				continue;
			}
			return true;
		}

		return false;
	}

	private static _findAutoClosingPairOpen(config: CursorConfiguration, model: ITextModel, positions: Position[], ch: string): StandardAutoClosingPairConditional | null {
		const autoClosingPairCandidates = config.autoClosingPairsOpen2.get(ch);
		if (!autoClosingPairCandidates) {
			return null;
		}

		// Determine which auto-closing pair it is
		let autoClosingPair: StandardAutoClosingPairConditional | null = null;
		for (const autoClosingPairCandidate of autoClosingPairCandidates) {
			if (autoClosingPair === null || autoClosingPairCandidate.open.length > autoClosingPair.open.length) {
				let candidateIsMatch = true;
				for (const position of positions) {
					const relevantText = model.getValueInRange(new Range(position.lineNumber, position.column - autoClosingPairCandidate.open.length + 1, position.lineNumber, position.column));
					if (relevantText + ch !== autoClosingPairCandidate.open) {
						candidateIsMatch = false;
						break;
					}
				}

				if (candidateIsMatch) {
					autoClosingPair = autoClosingPairCandidate;
				}
			}
		}
		return autoClosingPair;
	}

	private static _isAutoClosingOpenCharType(config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string, insertOpenCharacter: boolean): StandardAutoClosingPairConditional | null {
		const chIsQuote = isQuote(ch);
		const autoCloseConfig = chIsQuote ? config.autoClosingQuotes : config.autoClosingBrackets;
		if (autoCloseConfig === 'never') {
			return null;
		}

		const autoClosingPair = this._findAutoClosingPairOpen(config, model, selections.map(s => s.getPosition()), ch);
		if (!autoClosingPair) {
			return null;
		}

		const shouldAutoCloseBefore = chIsQuote ? config.shouldAutoCloseBefore.quote : config.shouldAutoCloseBefore.bracket;

		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];
			if (!selection.isEmpty()) {
				return null;
			}

			const position = selection.getPosition();
			const lineText = model.getLineContent(position.lineNumber);

			// Only consider auto closing the pair if a space follows or if another autoclosed pair follows
			if (lineText.length > position.column - 1) {
				const characterAfter = lineText.charAt(position.column - 1);
				const isBeforeCloseBrace = TypeOperations._isBeforeClosingBrace(config, autoClosingPair, characterAfter);

				if (!isBeforeCloseBrace && !shouldAutoCloseBefore(characterAfter)) {

...[4652 characters omitted]...
e;
	}

	private static _typeInterceptorElectricChar(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ITextModel, selection: Selection, ch: string): EditOperationResult | null {
		if (!config.electricChars.hasOwnProperty(ch) || !selection.isEmpty()) {
			return null;
		}

		let position = selection.getPosition();
		model.forceTokenization(position.lineNumber);
		let lineTokens = model.getLineTokens(position.lineNumber);

		let electricAction: IElectricAction | null;
		try {
			electricAction = LanguageConfigurationRegistry.onElectricCharacter(ch, lineTokens, position.column);
		} catch (e) {
			onUnexpectedError(e);
			return null;
		}

		if (!electricAction) {
			return null;
		}

		if (electricAction.matchOpenBracket) {
			let endColumn = (lineTokens.getLineContent() + ch).lastIndexOf(electricAction.matchOpenBracket) + 1;
			let match = model.findMatchingBracketUp(electricAction.matchOpenBracket, {
				lineNumber: position.lineNumber,
				column: endColumn
			});

			if (match) {
				if (match.startLineNumber === position.lineNumber) {
					// matched something on the same line => no change in indentation
					return null;
				}
				let matchLine = model.getLineContent(match.startLineNumber);
				let matchLineIndentation = strings.getLeadingWhitespace(matchLine);
				let newIndentation = config.normalizeIndentation(matchLineIndentation);

				let lineText = model.getLineContent(position.lineNumber);
				let lineFirstNonBlankColumn = model.getLineFirstNonWhitespaceColumn(position.lineNumber) || position.column;

				let prefix = lineText.substring(lineFirstNonBlankColumn - 1, position.column - 1);
				let typeText = newIndentation + prefix + ch;

				let typeSelection = new Range(position.lineNumber, 1, position.lineNumber, position.column);

				const command = new ReplaceCommand(typeSelection, typeText);
				return new EditOperationResult(EditOperationType.Typing, [command], {
					shouldPushStackElementBefore: false,
					shouldPushStackElementAfter: true
				});
			}
		}

		return null;
	}

	/**
	 * This is very similar with typing, but the character is already in the text buffer!
	 */
	public static compositionEndWithInterceptors(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ITextModel, selectionsWhenCompositionStarted: Selection[] | null, selections: Selection[], autoClosedCharacters: Range[]): EditOperationResult | null {
		if (!selectionsWhenCompositionStarted || Selection.selectionsArrEqual(selectionsWhenCompositionStarted, selections)) {
			// no content was typed
			return null;
		}

		let ch: string | null = null;
		// extract last typed character
		for (const selection of selections) {
			if (!selection.isEmpty()) {
				return null;
			}
			const position = selection.getPosition();
			const currentChar = model.getValueInRange(new Range(position.lineNumber, position.column - 1, position.lineNumber, position.column));
			if (ch === null) {
				ch = currentChar;
			} else if (ch !== currentChar) {
				return null;
			}
		}

		if (!ch) {
			return null;
		}

		if (this._isAutoClosingOvertype(config, model, selections, autoClosedCharacters, ch)) {
			// Unfortunately, the close character is at this point "doubled", so we need to delete it...
			const commands = selections.map(s => new ReplaceCommand(new Range(s.positionLineNumber, s.positionColumn, s.positionLineNumber, s.positionColumn + 1), '', false));
			return new EditOperationResult(EditOperationType.Typing, commands, {
				shouldPushStackElementBefore: true,
				shouldPushStackElementAfter: false
			});
		}

		const autoClosingPairOpenCharType = this._isAutoClosingOpenCharType(config, model, selections, ch, false);
		if (autoClosingPairOpenCharType) {
			return this._runAutoClosingOpenCharType(prevEditOperationType, config, model, selections, ch, false, autoClosingPairOpenCharType);
		}

		return null;
	}

	public static typeWithInterceptors(isDoingComposition: boolean, prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ITextModel, selections: Selection[], autoClosedCharacters: Range[], ch: string): EditOperationResult {

		if (!isDoingComposition && ch === '\n') {
			let commands: ICommand[] = [];
			for (let i = 0, len = selections.length; i < len; i++) {
				commands[i] = TypeOperations._enter(config, model, false, selections[i]);
			}
			return new EditOperationResult(EditOperationType.Typing, commands, {
				shouldPushStackElementBefore: true,
				shouldPushStackElementAfter: false,
			});
		}

		if (!isDoingComposition && this._isAutoIndentType(config, model, selections)) {
			let commands: Array<ICommand | null> = [];
			let autoIndentFails = false;
			for (let i = 0, len = selections.length; i < len; i++) {
				commands[i] = this._runAutoIndentType(config, model, selections[i], ch);
				if (!commands[i]) {
					autoIndentFails = true;
					break;
				}
			}
			if (!autoIndentFails) {
				return new EditOperationResult(EditOperationType.Typing, commands, {
					shouldPushStackElementBefore: true,
					shouldPushStackElementAfter: false,
				});
			}
		}

		if (!isDoingComposition && this._isAutoClosingOvertype(config, model, selections, autoClosedCharacters, ch)) {
			return this._runAutoClosingOvertype(prevEditOperationType, config, model, selections, ch);
		}

		if (!isDoingComposition) {
			const autoClosingPairOpenCharType = this._isAutoClosingOpenCharType(config, model, selections, ch, true);
			if (autoClosingPairOpenCharType) {
				return this._runAutoClosingOpenCharType(prevEditOperationType, config, model, selections, ch, true, autoClosingPairOpenCharType);
			}
		}

		if (this._isSurroundSelectionType(config, model, selections, ch)) {
			return this._runSurroundSelectionType(prevEditOperationType, config, model, selections, ch);
		}

		// Electric characters make sense only when dealing with a single cursor,
		// as multiple cursors typing brackets for example would interfer with bracket matching
		if (!isDoingComposition && this._isTypeInterceptorElectricChar(config, model, selections)) {
			const r = this._typeInterceptorElectricChar(prevEditOperationType, config, model, selections[0], ch);
			if (r) {
				return r;
			}
		}

		// A simple character type
		let commands: ICommand[] = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			commands[i] = new ReplaceCommand(selections[i], ch);
		}
		let shouldPushStackElementBefore = (prevEditOperationType !== EditOperationType.Typing);
		if (ch === ' ') {
			shouldPushStackElementBefore = true;
		}
		return new EditOperationResult(EditOperationType.Typing, commands, {
			shouldPushStackElementBefore: shouldPushStackElementBefore,
			shouldPushStackElementAfter: false
		});
	}

	public static typeWithoutInterceptors(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ITextModel, selections: Selection[], str: string): EditOperationResult {
		let commands: ICommand[] = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			commands[i] = new ReplaceCommand(selections[i], str);
		}
		return new EditOperationResult(EditOperationType.Typing, commands, {
			shouldPushStackElementBefore: (prevEditOperationType !== EditOperationType.Typing),
			shouldPushStackElementAfter: false
		});
	}

	public static lineInsertBefore(config: CursorConfiguration, model: ITextModel | null, selections: Selection[] | null): ICommand[] {
		if (model === null || selections === null) {
			return [];
		}

		let commands: ICommand[] = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			let lineNumber = selections[i].positionLineNumber;

			if (lineNumber === 1) {
				commands[i] = new ReplaceCommandWithoutChangingPosition(new Range(1, 1, 1, 1), '\n');
			} else {
				lineNumber--;
				let column = model.getLineMaxColumn(lineNumber);

				commands[i] = this._enter(config, model, false, new Range(lineNumber, column, lineNumber, column));
			}
		}
		return commands;
	}

	public static lineInsertAfter(config: CursorConfiguration, model: ITextModel | null, selections: Selection[] | null): ICommand[] {
		if (model === null || selections === null) {
			return [];
		}

		let commands: ICommand[] = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			const lineNumber = selections[i].positionLineNumber;
			let column = model.getLineMaxColumn(lineNumber);
			commands[i] = this._enter(config, model, false, new Range(lineNumber, column, lineNumber, column));
		}
		return commands;
	}

	public static lineBreakInsert(config: CursorConfiguration, model: ITextModel, selections: Selection[]): ICommand[] {
		let commands: ICommand[] = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			commands[i] = this._enter(config, model, true, selections[i]);
		}
		return commands;
	}
}

export class TypeWithAutoClosingCommand extends ReplaceCommandWithOffsetCursorState {

	private readonly _openCharacter: string;
	private readonly _closeCharacter: string;
	public closeCharacterRange: Range | null;
	public enclosingRange: Range | null;

	constructor(selection: Selection, openCharacter: string, insertOpenCharacter: boolean, closeCharacter: string) {
		super(selection, (insertOpenCharacter ? openCharacter : '') + closeCharacter, 0, -closeCharacter.length);
		this._openCharacter = openCharacter;
		this._closeCharacter = closeCharacter;
		this.closeCharacterRange = null;
		this.enclosingRange = null;
	}

	public computeCursorState(model: ITextModel, helper: ICursorStateComputerData): Selection {
		let inverseEditOperations = helper.getInverseEditOperations();
		let range = inverseEditOperations[0].range;
		this.closeCharacterRange = new Range(range.startLineNumber, range.endColumn - this._closeCharacter.length, range.endLineNumber, range.endColumn);
		this.enclosingRange = new Range(range.startLineNumber, range.endColumn - this._openCharacter.length - this._closeCharacter.length, range.endLineNumber, range.endColumn);
		return super.computeCursorState(model, helper);
	}
}

~~~

#### 3. bash

~~~
cat src/vs/editor/common/modes/supports/characterPair.ts; grep -n -i "autoclosing" -r src/vs/editor/common src/vs/workbench/contrib/codeEditor src/vs/workbench/api --include=*.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { IAutoClosingPair, StandardAutoClosingPairConditional, LanguageConfiguration } from 'vs/editor/common/modes/languageConfiguration';
import { ScopedLineTokens } from 'vs/editor/common/modes/supports';

export class CharacterPairSupport {

	static readonly DEFAULT_AUTOCLOSE_BEFORE_LANGUAGE_DEFINED = ';:.,=}])> \n\t';
	static readonly DEFAULT_AUTOCLOSE_BEFORE_WHITESPACE = ' \n\t';

	private readonly _autoClosingPairs: StandardAutoClosingPairConditional[];
	private readonly _surroundingPairs: IAutoClosingPair[];
	private readonly _autoCloseBefore: string;

	constructor(config: LanguageConfiguration) {
		if (config.autoClosingPairs) {
			this._autoClosingPairs = config.autoClosingPairs.map(el => new StandardAutoClosingPairConditional(el));
		} else if (config.brackets) {
			this._autoClosingPairs = config.brackets.map(b => new StandardAutoClosingPairConditional({ open: b[0], close: b[1] }));
		} else {
			this._autoClosingPairs = [];
		}

		if (config.__electricCharacterSupport && config.__electricCharacterSupport.docComment) {
			const docComment = config.__electricCharacterSupport.docComment;
			// IDocComment is legacy, only partially supported
			this._autoClosingPairs.push(new StandardAutoClosingPairConditional({ open: docComment.open, close: docComment.close || '' }));
		}

		this._autoCloseBefore = typeof config.autoCloseBefore === 'string' ? config.autoCloseBefore : CharacterPairSupport.DEFAULT_AUTOCLOSE_BEFORE_LANGUAGE_DEFINED;

		this._surroundingPairs = config.surroundingPairs || this._autoClosingPairs;
	}

	public getAutoClosingPairs(): StandardAutoClosingPairConditional[] {
		return this._autoClosingPairs;
	}

	public getAutoCloseBeforeSet(): string {
		return this._autoCloseBefore;
	}

	public static shouldAutoClosePair(autoClosingPair: StandardAutoClosingPairConditional, context: ScopedLineTokens, column: number): boolean {
		// Always complete on empty line
		if (context.getTokenCount() === 0) {
			return true;
		}

		const tokenIndex = context.findTokenIndexAtOffset(column - 2);
		const standardTokenType = context.getStandardTokenType(tokenIndex);
		return autoClosingPair.isOK(standardTokenType);
	}

	public getSurroundingPairs(): IAutoClosingPair[] {
		return this._surroundingPairs;
	}
}
src/vs/editor/common/config/commonEditorConfig.ts:161:	const autoClosingBrackets = options.autoClosingBrackets;
src/vs/editor/common/config/commonEditorConfig.ts:162:	if (<any>autoClosingBrackets === false) {
src/vs/editor/common/config/commonEditorConfig.ts:163:		options.autoClosingBrackets = 'never';
src/vs/editor/common/config/commonEditorConfig.ts:164:		options.autoClosingQuotes = 'never';
src/vs/editor/common/config/editorOptions.ts:21:export type EditorAutoClosingStrategy = 'always' | 'languageDefined' | 'beforeWhitespace' | 'never';
src/vs/editor/common/config/editorOptions.ts:31:export type EditorAutoClosingOvertypeStrategy = 'always' | 'auto' | 'never';
src/vs/editor/common/config/editorOptions.ts:403:	autoClosingBrackets?: EditorAutoClosingStrategy;
src/vs/editor/common/config/editorOptions.ts:408:	autoClosingQuotes?: EditorAutoClosingStrategy;
src/vs/editor/common/config/editorOptions.ts:412:	autoClosingOvertype?: EditorAutoClosingOvertypeStrategy;
src/vs/editor/common/config/editorOptions.ts:3623:	autoClosingBrackets,
src/vs/editor/common/config/editorOptions.ts:3624:	autoClosingOvertype,
src/vs/editor/common/config/editorOptions.ts:3625:	autoClosingQuotes,
src/vs/editor/common/config/editorOptions.ts:3783:	autoClosingBrackets: register(new EditorStringEnumOption(
src/vs/editor/common/config/editorOptions.ts:3784:		EditorOption.autoClosingBrackets, 'autoClosingBrackets',
src/vs/editor/common/config/editorOptions.ts:3790:				nls.localize('editor.autoClosingBrackets.languageDefined', "Use language configurations to determine when to autoclose brackets."),
src/vs/editor/common/config/editorOptions.ts:3791:				nls.localize('editor.autoClosingBrackets.beforeWhitespace', "Autoclose brackets only when the cursor is to the left of whitespace."),
src/vs/editor/common/config/editorOptions.ts:3794:			description: nls.localize('autoClosingBrackets', "Controls whether the editor should automatically close brackets after the user adds an opening bracket.")
src/vs/editor/common/config/editorOptions.ts:3797:	autoClosingOvertype: register(new EditorStringEnumOption(
src/vs/editor/common/config/editorOptions.ts:3798:		EditorOption.autoClosingOvertype, 'autoClosingOvertype',
src/vs/editor/common/config/editorOptions.ts:3804:				nls.localize('editor.autoClosingOvertype.auto', "Type over closing quotes or brackets only if they were automatically inserted."),
src/vs/editor/common/config/editorOptions.ts:3807:			description: nls.localize('autoClosingOvertype', "Controls whether the editor should type over closing quotes or brackets.")
src/vs/editor/common/config/editorOptions.ts:3810:	autoClosingQuotes: register(new EditorStringEnumOption(
src/vs/editor/common/config/editorOptions.ts:3811:		EditorOption.autoClosingQuotes, 'autoClosingQuotes',
src/vs/editor/common/config/editorOptions.ts:3817:				nls.localize('editor.autoClosingQuotes.languageDefined', "Use language configurations to determine when to autoclose quotes."),
src/vs/editor/common/config/editorOptions.ts:3818:				nls.localize('editor.autoClosingQuotes.beforeWhitespace', "Autoclose quotes only when the cursor is to the left of whitespace."),
src/vs/editor/common/config/editorOptions.ts:3821:			description: nls.localize('autoClosingQuotes', "Controls whether the editor should automatically close quotes after the user adds an opening quote.")
src/vs/editor/common/standalone/standaloneEnums.
...[15327 characters omitted]...
ntroller/cursorCommon.ts:95:			|| e.hasChanged(EditorOption.autoClosingOvertype)
src/vs/editor/common/controller/cursorCommon.ts:125:		this.autoClosingBrackets = options.get(EditorOption.autoClosingBrackets);
src/vs/editor/common/controller/cursorCommon.ts:126:		this.autoClosingQuotes = options.get(EditorOption.autoClosingQuotes);
src/vs/editor/common/controller/cursorCommon.ts:127:		this.autoClosingOvertype = options.get(EditorOption.autoClosingOvertype);
src/vs/editor/common/controller/cursorCommon.ts:135:			quote: CursorConfiguration._getShouldAutoClose(languageIdentifier, this.autoClosingQuotes),
src/vs/editor/common/controller/cursorCommon.ts:136:			bracket: CursorConfiguration._getShouldAutoClose(languageIdentifier, this.autoClosingBrackets)
src/vs/editor/common/controller/cursorCommon.ts:139:		const autoClosingPairs = LanguageConfigurationRegistry.getAutoClosingPairs(languageIdentifier.id);
src/vs/editor/common/controller/cursorCommon.ts:140:		this.autoClosingPairsOpen2 = autoClosingPairs.autoClosingPairsOpen;
src/vs/editor/common/controller/cursorCommon.ts:141:		this.autoClosingPairsClose2 = autoClosingPairs.autoClosingPairsClose;
src/vs/editor/common/controller/cursorCommon.ts:177:	private static _getShouldAutoClose(languageIdentifier: LanguageIdentifier, autoCloseConfig: EditorAutoClosingStrategy): (ch: string) => boolean {
src/vs/editor/common/controller/cursorCommon.ts:200:	private static _getSurroundingPairs(languageIdentifier: LanguageIdentifier): IAutoClosingPair[] | null {
src/vs/editor/common/controller/cursorDeleteOperations.ts:8:import { EditorAutoClosingStrategy } from 'vs/editor/common/config/editorOptions';
src/vs/editor/common/controller/cursorDeleteOperations.ts:14:import { StandardAutoClosingPairConditional } from 'vs/editor/common/modes/languageConfiguration';
src/vs/editor/common/controller/cursorDeleteOperations.ts:52:	public static isAutoClosingPairDelete(
src/vs/editor/common/controller/cursorDeleteOperations.ts:53:		autoClosingBrackets: EditorAutoClosingStrategy,
src/vs/editor/common/controller/cursorDeleteOperations.ts:54:		autoClosingQuotes: EditorAutoClosingStrategy,
src/vs/editor/common/controller/cursorDeleteOperations.ts:55:		autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>,
src/vs/editor/common/controller/cursorDeleteOperations.ts:59:		if (autoClosingBrackets === 'never' && autoClosingQuotes === 'never') {
src/vs/editor/common/controller/cursorDeleteOperations.ts:77:			const autoClosingPairCandidates = autoClosingPairsOpen.get(character);
src/vs/editor/common/controller/cursorDeleteOperations.ts:78:			if (!autoClosingPairCandidates) {
src/vs/editor/common/controller/cursorDeleteOperations.ts:83:				if (autoClosingQuotes === 'never') {
src/vs/editor/common/controller/cursorDeleteOperations.ts:87:				if (autoClosingBrackets === 'never') {
src/vs/editor/common/controller/cursorDeleteOperations.ts:94:			let foundAutoClosingPair = false;
src/vs/editor/common/controller/cursorDeleteOperations.ts:95:			for (const autoClosingPairCandidate of autoClosingPairCandidates) {
src/vs/editor/common/controller/cursorDeleteOperations.ts:96:				if (autoClosingPairCandidate.open === character && autoClosingPairCandidate.close === afterCharacter) {
src/vs/editor/common/controller/cursorDeleteOperations.ts:97:					foundAutoClosingPair = true;
src/vs/editor/common/controller/cursorDeleteOperations.ts:100:			if (!foundAutoClosingPair) {
src/vs/editor/common/controller/cursorDeleteOperations.ts:108:	private static _runAutoClosingPairDelete(config: CursorConfiguration, model: ICursorSimpleModel, selections: Selection[]): [boolean, ICommand[]] {
src/vs/editor/common/controller/cursorDeleteOperations.ts:125:		if (this.isAutoClosingPairDelete(config.autoClosingBrackets, config.autoClosingQuotes, config.autoClosingPairsOpen2, model, selections)) {
src/vs/editor/common/controller/cursorDeleteOperations.ts:126:			return this._runAutoClosingPairDelete(config, model, selections);
src/vs/editor/common/controller/cursorWordOperations.ts:8:import { EditorAutoClosingStrategy } from 'vs/editor/common/config/editorOptions';
src/vs/editor/common/controller/cursorWordOperations.ts:16:import { AutoClosingPairs } from 'vs/editor/common/modes/languageConfiguration';
src/vs/editor/common/controller/cursorWordOperations.ts:55:	autoClosingBrackets: EditorAutoClosingStrategy;
src/vs/editor/common/controller/cursorWordOperations.ts:56:	autoClosingQuotes: EditorAutoClosingStrategy;
src/vs/editor/common/controller/cursorWordOperations.ts:57:	autoClosingPairs: AutoClosingPairs;
src/vs/editor/common/controller/cursorWordOperations.ts:387:		if (DeleteOperations.isAutoClosingPairDelete(ctx.autoClosingBrackets, ctx.autoClosingQuotes, ctx.autoClosingPairs.autoClosingPairsOpen, ctx.model, [ctx.selection])) {
src/vs/workbench/contrib/codeEditor/browser/suggestEnabledInput/suggestEnabledInput.ts:319:		autoClosingBrackets: 'never'
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:12:import { CharacterPair, CommentRule, FoldingRules, IAutoClosingPair, IAutoClosingPairConditional, IndentationRule, LanguageConfiguration } from 'vs/editor/common/modes/languageConfiguration';
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:37:	autoClosingPairs?: Array<CharacterPair | IAutoClosingPairConditional>;
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:38:	surroundingPairs?: Array<CharacterPair | IAutoClosingPair>;
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:171:	private _extractValidAutoClosingPairs(languageIdentifier: LanguageIdentifier, configuration: ILanguageConfiguration): IAutoClosingPairConditional[] | null {
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:172:		const source = configuration.autoClosingPairs;
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:177:			console.warn(`[${languageIdentifier.language}]: language configuration: expected \`autoClosingPairs\` to be an array.`);
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:181:		let result: IAutoClosingPairConditional[] | null = null;
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:186:					console.warn(`[${languageIdentifier.language}]: language configuration: expected \`autoClosingPairs[${i}]\` to be an array of two strings or an object.`);
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:193:					console.warn(`[${languageIdentifier.language}]: language configuration: expected \`autoClosingPairs[${i}]\` to be an array of two strings or an object.`);
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:197:					console.warn(`[${languageIdentifier.language}]: language configuration: expected \`autoClosingPairs[${i}].open\` to be a string.`);
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:201:					console.warn(`[${languageIdentifier.language}]: language configuration: expected \`autoClosingPairs[${i}].close\` to be a string.`);
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:206:						console.warn(`[${languageIdentifier.language}]: language configuration: expected \`autoClosingPairs[${i}].notIn\` to be a string array.`);
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:217:	private _extractValidSurroundingPairs(languageIdentifier: LanguageIdentifier, configuration: ILanguageConfiguration): IAutoClosingPair[] | null {
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:227:		let result: IAutoClosingPair[] | null = null;
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:257:	// private _mapCharacterPairs(pairs: Array<CharacterPair | IAutoClosingPairConditional>): IAutoClosingPairConditional[] {
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:262:	// 		return <IAutoClosingPairConditional>pair;
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:280:		const autoClosingPairs = this._extractValidAutoClosingPairs(languageIdentifier, configuration);
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:281:		if (autoClosingPairs) {
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:282:			richEditConfig.autoClosingPairs = autoClosingPairs;
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:373:		autoClosingPairs: [['(', ')'], ['[', ']'], ['{', '}']],
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:428:		autoClosingPairs: {
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:430:			description: nls.localize('schema.autoClosingPairs', 'Defines the bracket pairs. When a opening bracket is entered, the closing bracket is inserted automatically.'),
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:446:							description: nls.localize('schema.autoClosingPairs.notIn', 'Defines a list of scopes where the auto pairs are disabled.'),
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:457:			description: nls.localize('schema.autoCloseBefore', 'Defines what characters must be after the cursor in order for bracket or quote autoclosing to occur when using the \'languageDefined\' autoclosing setting. This is typically the set of characters which can not start an expression.'),
src/vs/workbench/api/browser/mainThreadLanguageFeatures.ts:683:			autoClosingPairs: undefined,
src/vs/workbench/api/browser/mainThreadLanguageFeatures.ts:690:			configuration.autoClosingPairs = _configuration.__characterPairSupport.autoClosingPairs;
src/vs/workbench/api/common/extHost.protocol.ts:351:		autoClosingPairs: {

~~~

#### 4. bash

~~~
sed -n 505,680p src/vs/editor/common/controller/cursorTypeOperations.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s

	private static _isBeforeClosingBrace(config: CursorConfiguration, autoClosingPair: StandardAutoClosingPairConditional, characterAfter: string) {
		const otherAutoClosingPairs = config.autoClosingPairsClose2.get(characterAfter);
		if (!otherAutoClosingPairs) {
			return false;
		}

		const thisBraceIsSymmetric = TypeOperations._autoClosingPairIsSymmetric(autoClosingPair);
		for (const otherAutoClosingPair of otherAutoClosingPairs) {
			const otherBraceIsSymmetric = TypeOperations._autoClosingPairIsSymmetric(otherAutoClosingPair);
			if (!thisBraceIsSymmetric && otherBraceIsSymmetric) {
				continue;
			}
			return true;
		}

		return false;
	}

	private static _findAutoClosingPairOpen(config: CursorConfiguration, model: ITextModel, positions: Position[], ch: string): StandardAutoClosingPairConditional | null {
		const autoClosingPairCandidates = config.autoClosingPairsOpen2.get(ch);
		if (!autoClosingPairCandidates) {
			return null;
		}

		// Determine which auto-closing pair it is
		let autoClosingPair: StandardAutoClosingPairConditional | null = null;
		for (const autoClosingPairCandidate of autoClosingPairCandidates) {
			if (autoClosingPair === null || autoClosingPairCandidate.open.length > autoClosingPair.open.length) {
				let candidateIsMatch = true;
				for (const position of positions) {
					const relevantText = model.getValueInRange(new Range(position.lineNumber, position.column - autoClosingPairCandidate.open.length + 1, position.lineNumber, position.column));
					if (relevantText + ch !== autoClosingPairCandidate.open) {
						candidateIsMatch = false;
						break;
					}
				}

				if (candidateIsMatch) {
					autoClosingPair = autoClosingPairCandidate;
				}
			}
		}
		return autoClosingPair;
	}

	private static _isAutoClosingOpenCharType(config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string, insertOpenCharacter: boolean): StandardAutoClosingPairConditional | null {
		const chIsQuote = isQuote(ch);
		const autoCloseConfig = chIsQuote ? config.autoClosingQuotes : config.autoClosingBrackets;
		if (autoCloseConfig === 'never') {
			return null;
		}

		const autoClosingPair = this._findAutoClosingPairOpen(config, model, selections.map(s => s.getPosition()), ch);
		if (!autoClosingPair) {
			return null;
		}

		const shouldAutoCloseBefore = chIsQuote ? config.shouldAutoCloseBefore.quote : config.shouldAutoCloseBefore.bracket;

		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];
			if (!selection.isEmpty()) {
				return null;
			}

			const position = selection.getPosition();
			const lineText = model.getLineContent(position.lineNumber);

			// Only consider auto closing the pair if a space follows or if another autoclosed pair follows
			if (lineText.length > position.column - 1) {
				const characterAfter = lineText.charAt(position.column - 1);
				const isBeforeCloseBrace = TypeOperations._isBeforeClosingBrace(config, autoClosingPair, characterAfter);

				if (!isBeforeCloseBrace && !shouldAutoCloseBefore(characterAfter)) {
					return null;
				}
			}

			if (!model.isCheapToTokenize(position.lineNumber)) {
				// Do not force tokenization
				return null;
			}

			// Do not auto-close ' or " after a word character
			if (autoClosingPair.open.length === 1 && chIsQuote && autoCloseConfig !== 'always') {
				const wordSeparators = getMapForWordSeparators(config.wordSeparators);
				if (insertOpenCharacter && position.column > 1 && wordSeparators.get(lineText.charCodeAt(position.column - 2)) === WordCharacterClass.Regular) {
					return null;
				}
				if (!insertOpenCharacter && position.column > 2 && wordSeparators.get(lineText.charCodeAt(position.column - 3)) === WordCharacterClass.Regular) {
					return null;
				}
			}

			model.forceTokenization(position.lineNumber);
			const lineTokens = model.getLineTokens(position.lineNumber);

			let shouldAutoClosePair = false;
			try {
				shouldAutoClosePair = LanguageConfigurationRegistry.shouldAutoClosePair(autoClosingPair, lineTokens, insertOpenCharacter ? position.column : position.column - 1);
			} catch (e) {
				onUnexpectedError(e);
			}

			if (!shouldAutoClosePair) {
				return null;
			}
		}

		return autoClosingPair;
	}

	private static _runAutoClosingOpenCharType(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string, insertOpenCharacter: boolean, autoClosingPair: StandardAutoClosingPairConditional): EditOperationResult {
		let commands: ICommand[] = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];
			commands[i] = new TypeWithAutoClosingCommand(selection, ch, insertOpenCharacter, autoClosingPair.close);
		}
		return new EditOperationResult(EditOperationType.Typing, commands, {
			shouldPushStackElementBefore: true,
			shouldPushStackElementAfter: false
		});
	}

	private static _shouldSurroundChar(config: CursorConfiguration, ch: string): boolean {
		if (isQuote(ch)) {
			return (config.autoSurround === 'quotes' || config.autoSurround === 'languageDefined');
		} else {
			// Character is a bracket
			return (config.autoSurround === 'brackets' || config.autoSurround === 'languageDefined');
		}
	}

	private static _isSurroundSelectionType(config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string): boolean {
		if (!TypeOperations._shouldSurroundChar(config, ch) || !config.surroundingPairs.hasOwnProperty(ch)) {
			return false;
		}

		const isTypingAQuoteCharacter = isQuote(ch);

		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];

			if (selection.isEmpty()) {
				return false;
			}

			let selectionContainsOnlyWhitespace = true;

			for (let lineNumber = selection.startLineNumber; lineNumber <= selection.endLineNumber; lineNumber++) {
				const lineText = model.getLineContent(lineNumber);
				const startIndex = (lineNumber === selection.startLineNumber ? selection.startColumn - 1 : 0);
				const endIndex = (lineNumber === selection.endLineNumber ? selection.endColumn - 1 : lineText.length);
				const selectedText = lineText.substring(startIndex, endIndex);
				if (/[^ \t]/.test(selectedText)) {
					// this selected text contains something other than whitespace
					selectionContainsOnlyWhitespace = false;
					break;
				}
			}

			if (selectionContainsOnlyWhitespace) {
				return false;
			}

			if (isTypingAQuoteCharacter && selection.startLineNumber === selection.endLineNumber && selection.startColumn + 1 === selection.endColumn) {
				const selectionText = model.getValueInRange(selection);
				if (isQuote(selectionText)) {
					// Typing a quote character on top of another quote character
					// => disable surround selection type
					return false;
				}
			}
		}


~~~

#### 5. bash

~~~
grep -n "utoClosingPair" src/vs/editor/common/modes/languageConfigurationRegistry.ts; sed -n 225,400p src/vs/editor/common/modes/languageConfiguration.ts; sed -n 40,150p src/vs/editor/common/controller/cursorDeleteOperations.ts; grep -rn "autoClosingPairsOpen\|autoClosingPairsClose\|TypeWithAutoClosingCommand\|class AutoClosingPairs\|new AutoClosingPairs" src --include=*.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s
14:import { EnterAction, FoldingRules, IAutoClosingPair, IndentAction, IndentationRule, LanguageConfiguration, StandardAutoClosingPairConditional, CompleteEnterAction, AutoClosingPairs } from 'vs/editor/common/modes/languageConfiguration';
118:			autoClosingPairs: (prev ? current.autoClosingPairs || prev.autoClosingPairs : current.autoClosingPairs),
238:	public getAutoClosingPairs(languageId: LanguageId): AutoClosingPairs {
240:		return new AutoClosingPairs(characterPairSupport ? characterPairSupport.getAutoClosingPairs() : []);
251:	public getSurroundingPairs(languageId: LanguageId): IAutoClosingPair[] {
259:	public shouldAutoClosePair(autoClosingPair: StandardAutoClosingPairConditional, context: LineTokens, column: number): boolean {
261:		return CharacterPairSupport.shouldAutoClosePair(autoClosingPair, scopedLineTokens, column - scopedLineTokens.firstCharOffset);
	/**
	 * Describes the number of characters to remove from the new line's indentation.
	 */
	removeText?: number;
}

/**
 * @internal
 */
export interface CompleteEnterAction {
	/**
	 * Describe what to do with the indentation.
	 */
	indentAction: IndentAction;
	/**
	 * Describes text to be appended after the new line and after the indentation.
	 */
	appendText: string;
	/**
	 * Describes the number of characters to remove from the new line's indentation.
	 */
	removeText: number;
	/**
	 * The line's indentation minus removeText
	 */
	indentation: string;
}

/**
 * @internal
 */
export class StandardAutoClosingPairConditional {
	_standardAutoClosingPairConditionalBrand: void;

	readonly open: string;
	readonly close: string;
	private readonly _standardTokenMask: number;

	constructor(source: IAutoClosingPairConditional) {
		this.open = source.open;
		this.close = source.close;

		// initially allowed in all tokens
		this._standardTokenMask = 0;

		if (Array.isArray(source.notIn)) {
			for (let i = 0, len = source.notIn.length; i < len; i++) {
				const notIn: string = source.notIn[i];
				switch (notIn) {
					case 'string':
						this._standardTokenMask |= StandardTokenType.String;
						break;
					case 'comment':
						this._standardTokenMask |= StandardTokenType.Comment;
						break;
					case 'regex':
						this._standardTokenMask |= StandardTokenType.RegEx;
						break;
				}
			}
		}
	}

	public isOK(standardToken: StandardTokenType): boolean {
		return (this._standardTokenMask & <number>standardToken) === 0;
	}
}

/**
 * @internal
 */
export class AutoClosingPairs {

	public readonly autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>;
	public readonly autoClosingPairsClose: Map<string, StandardAutoClosingPairConditional[]>;

	constructor(autoClosingPairs: StandardAutoClosingPairConditional[]) {
		this.autoClosingPairsOpen = new Map<string, StandardAutoClosingPairConditional[]>();
		this.autoClosingPairsClose = new Map<string, StandardAutoClosingPairConditional[]>();
		for (const pair of autoClosingPairs) {
			appendEntry(this.autoClosingPairsOpen, pair.open.charAt(pair.open.length - 1), pair);
			if (pair.close.length === 1) {
				appendEntry(this.autoClosingPairsClose, pair.close, pair);
			}
		}
	}
}

function appendEntry<K, V>(target: Map<K, V[]>, key: K, value: V): void {
	if (target.has(key)) {
		target.get(key)!.push(value);
	} else {
		target.set(key, [value]);
	}
}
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
		autoClosingBrackets: EditorAutoClosingStrategy,
		autoClosingQuotes: EditorAutoClosingStrategy,
		autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>,
		model: ICursorSimpleModel,
		selections: Selection[]
	): boolean {
		if (autoClosingBrackets === 'never' && autoClosingQuotes === 'never') {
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

	public static deleteLeft(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ICursorSimpleModel, selections: Selection[]): [boolean, Array<ICommand | null>] {

		if (this.isAutoClosingPairDelete(config.autoClosingBrackets, config.autoClosingQuotes, config.autoClosingPairsOpen2, model, selections)) {
			return this._runAutoClosingPairDelete(config, m
...[1371713 characters omitted]...
sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAENOTCONN","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAENOTEMPTY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAENOTSOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEOPNOTSUPP","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPFNOSUPPORT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROCLIM","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROTONOSUPPORT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROTOTYPE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROVIDERFAILEDINIT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEREFUSED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEREMOTE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAESHUTDOWN","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAESOCKTNOSUPPORT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAESTALE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAETIMEDOUT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAETOOMANYREFS","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEUSERS","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEWOULDBLOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSANOTINITIALISED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASERVICE_NOT_FOUND","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASYSCALLFAILURE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASYSNOTREADY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSATYPE_NOT_FOUND","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAVERNOTSUPPORTED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"X_OK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"x01","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x02","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x03","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x04","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x05","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x06","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x07","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x08","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x09","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x10","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x11","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x12","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x13","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x14","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x15","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x16","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x17","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x18","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x19","kind":"const","kindModifiers":"","sortText":"4"},{"name":"xdescribe","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"xdgRuntimeDir","kind":"const","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/platform/environment/node/environmentService"},{"name":"xit","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLDocument","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequest","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequestEventTarget","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequestUpload","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLSerializer","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathEvaluator","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathExpression","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathResult","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XSLTProcessor","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"yield","kind":"keyword","kindModifiers":"","sortText":"4"},{"name":"Z_ASCII","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BEST_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BEST_SPEED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BINARY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BLOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BUF_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DATA_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFAULT_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFAULT_STRATEGY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFLATED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_ERRNO","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FILTERED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FINISH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FIXED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FULL_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_HUFFMAN_ONLY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_MEM_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NEED_DICT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NO_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NO_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_OK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_PARTIAL_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_RLE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_STREAM_END","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_STREAM_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_SYNC_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_TEXT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_TREES","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_UNKNOWN","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_VERSION_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"zip","kind":"function","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/base/node/zip"},{"name":"ZipFile","kind":"class","kindModifiers":"export,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/@types/yauzl/index"},{"name":"ZipFile","kind":"class","kindModifiers":"export,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/@types/yazl/index"},{"name":"ZoneWidget","kind":"class","kindModifiers":"abstract,export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/editor/contrib/zoneWidget/zoneWidget"},{"name":"ZoomInAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"},{"name":"ZoomOutAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"},{"name":"ZoomResetAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"}]}}';

~~~

#### 6. bash

~~~
grep -n "utoClosing\|utoclosing\|autoClos\|suite(\|function \|issue #.*pair" src/vs/editor/test/browser/controller/cursor.test.ts | sed -n 1,200p; git log --oneline -8 -- src/vs/editor/common/controller/cursorTypeOperations.ts
~~~

**Result 6**

~~~
exit code 0, 0.3s
30:function moveTo(editor: ITestCodeEditor, viewModel: ViewModel, lineNumber: number, column: number, inSelectionMode: boolean = false) {
42:function moveLeft(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
50:function moveRight(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
58:function moveDown(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
66:function moveUp(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
74:function moveToBeginningOfLine(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
82:function moveToEndOfLine(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
90:function moveToBeginningOfBuffer(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
98:function moveToEndOfBuffer(editor: ITestCodeEditor, viewModel: ViewModel, inSelectionMode: boolean = false) {
106:function assertCursor(viewModel: ViewModel, what: Position | Selection | Selection[]): void {
121:suite('Editor Controller - Cursor', () => {
162:	function runTest(callback: (editor: ITestCodeEditor, viewModel: ViewModel) => void): void {
1265:			autoClosingPairs: [{ open: '(', close: ')' }]
1296:suite('Editor Controller - Regression tests', () => {
1490:				'     function baz() {'
1501:			assert.equal(model.getLineContent(1), '    function baz() {');
1553:				'function baz() {',
1554:				'\tfunction hello() { // something here',
1641:				'function baz() {',
1655:			assert.equal(model.getLineContent(1), 'function baz(;');
1925:				'function a() {',
1972:			function assertWordRight(col: number, expectedCol: number) {
2102:	test('issue #23913: Greater than 1000+ multi cursor typing replacement text appears inverted, lines begin to drop off selection', function () {
2531:suite('Editor Controller - Cursor Configuration', () => {
2721:				'function foo (params: string) {}'
2728:			assert.equal(model.getLineContent(1), 'function foo (params: string) {');
2748:			assert.equal(model.getLineContent(1), 'function foo(params: string) {');
2856:				'    function f() {',
2869:				'    function f() {',
2879:				'    function f() {',
2895:				'    function f() {',
2909:				'    function f() {',
3101:suite('Editor Controller - Indentation Rules', () => {
3578:				'function baz() {',
3601:				'function baz() {',
3664:				'function baz() {',
3665:				'\tfunction hello() { // something here',
3692:				'\tfunction baz() {',
3693:				'\t\tfunction hello() { // something here',
3720:				'\tfunction baz() {',
3721:				'\t\tfunction hello() { // something here',
3747:				'\tfunction baz() {',
3748:				'\t\tfunction hello() { // something here',
3774:				'\tfunction baz() {',
3775:				'\t\tfunction hello() { // something here',
4145:function usingCursor(opts: ICursorOpts, callback: (editor: ITestCodeEditor, model: TextModel, viewModel: ViewModel) => void): void {
4173:suite('ElectricCharacter', () => {
4410:suite('autoClosingPairs', () => {
4412:	class AutoClosingMode extends MockMode {
4414:		private static readonly _id = new LanguageIdentifier('autoClosingMode', 5);
4417:			super(AutoClosingMode._id);
4419:				autoClosingPairs: [
4437:				autoCloseBefore: chars,
4438:				autoClosingPairs: [
4457:	function extractSpecialColumns(maxColumn: number, annotatedLine: string): ColumnType[] {
4475:	function assertType(editor: ITestCodeEditor, model: TextModel, viewModel: ViewModel, lineNumber: number, column: number, chr: string, expectedInsert: string, message: string): void {
4485:		let mode = new AutoClosingMode();
4500:			let autoClosePositions = [
4510:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4512:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4514:				for (let column = 1; column < autoCloseColumns.length; column++) {
4516:					if (autoCloseColumns[column] === ColumnType.Special1) {
4528:		let mode = new AutoClosingMode();
4542:				autoClosingBrackets: 'beforeWhitespace'
4546:			let autoClosePositions = [
4556:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4558:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4560:				for (let column = 1; column < autoCloseColumns.length; column++) {
4562:					if (autoCloseColumns[column] === ColumnType.Special1) {
4574:		let mode = new AutoClosingMode();
4581:				autoClosingBrackets: 'beforeWhitespace',
4582:				autoClosingQuotes: 'never'
4586:			let autoClosePositions = [
4589:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4591:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4593:				for (let column = 1; column < autoCloseColumns.length; column++) {
4595:					if (autoCloseColumns[column] === ColumnType.Special1) {
4611:				autoClosingBrackets: 'never',
4612:				autoClosingQuotes: 'beforeWhitespace'
4616:			let autoClosePositions = [
4619:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4621:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4623:				for (let column = 1; column < autoCloseColumns.length; column++) {
4625:					if (autoCloseColumns[column] === ColumnType.Special1) {
4638:		let mode = new AutoClosingMode();
4653:				autoClosingBrackets: 'languageDefined'
4657:			let autoClosePositions = [
4667:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4669:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4671:				for (let column = 1; column < autoCloseColumns.length; column++) {
4673:					if (autoCloseColumns[column] === ColumnType.Special1) {
4685:		let mode = new AutoClosingMode();
4699:				autoClosingBrackets: 'never',
4700:				autoClosingQuotes: 'never'
4704:			let autoClosePositions = [
4714:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4716:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4718:				for (let column = 1; column < autoCloseColumns.length; column++) {
4720:					if (autoCloseColumns[column] === ColumnType.Special1) {
4734:		let mode = new AutoClosingMode();
4827:		let mode = new AutoClosingMode();
4842:			let autoClosePositions = [
4852:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4854:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4856:				for (let column = 1; column < autoCloseColumns.length; column++) {
4858:					if (autoCloseColumns[column] === ColumnType.Special1) {
4860:					} else if (autoCloseColumns[column] === ColumnType.Special2) {
4872:		let mode = new AutoClosingMode();
4899:					autoClosingPairs: [
4939:		let mode = new AutoClosingMode();
4952:		let mode = new AutoClosingMode();
4960:			function typeCharacters(viewModel: ViewModel, chars: string): void {
5018:		let mode = new AutoClosingMode();
5048:		let mode = new AutoClosingMode();
5069:		let mode = new AutoClosingMode();
5093:		let mode = new AutoClosingMode();
5119:		let mode = new AutoClosingMode();
5146:	test('issue #85983 - editor.autoClosingBrackets: beforeWhitespace is incorrect for Python', () => {
5152:					autoClosingPairs: [
5192:		let mode = new AutoClosingMode();
5214:		let mode = new AutoClosingMode();
5222:				autoClosingOvertype: 'always'
5245:		let mode = new AutoClosingMode();
5265:		let mode = new AutoClosingMode();
5287:		let mode = new AutoClosingMode();
5313:		let mode = new AutoClosingMode();
5342:		let mode = new AutoClosingMode();
5368:		let mode = new AutoClosingMode();
5435:		let mode = new AutoClosingMode();
5455:		let mode = new AutoClosingMode();
5476:	test('issue #41825: Special handling of quotes in surrounding pairs', () => {
5514:		let mode = new AutoClosingMode();
5566:suite('Undo stops', () => {
c2dafddbae Add splitLines helper  function (#109869)
838eef7371 fix #86929. Range starts at 1.
e8760a5d6c Fix capitalization of GitHub org
fc8805df08 Adopt new APIs (for #103454)
56fcba98e9 Fixes #87614: Ignore composition that doesn't do anything
3f593c95a7 Fixes #90016: Allow quotes to surround selection when using the mac US Intl keyboard layout
1d93480508 Fixes #88012: consider pairs like (r',') to be symmetric
7cfc194352 Fixes #85712

~~~

#### 7. bash

~~~
cat test/unit/README.md; ls test/unit test/unit/node; cat .mocharc* test/mocha.opts 2>/dev/null; git diff package.json; ls / /testbed -a | head -60; ls node_modules/.bin | grep -i "mocha\|tsc\|ts-node\|esbuild\|gulp"
~~~

**Result 7**

~~~
exit code 0, 0.2s
# Unit Tests

## Run (inside Electron)

	./scripts/test.[sh|bat]

All unit tests are run inside a electron-browser environment which access to DOM and Nodejs api. This is the closest to the environment in which VS Code itself ships. Notes:

- use the `--debug` to see an electron window with dev tools which allows for debugging
- to run only a subset of tests use the `--run` or `--glob` options

For instance, `./scripts/test.sh --debug --glob **/extHost*.test.js` runs all tests from `extHost`-files and enables you to debug them.

## Run (inside browser)

	yarn test-browser --browser webkit --browser chromium

Unit tests from layers `common` and `browser` are run inside `chromium`, `webkit`, and (soon’ish) `firefox` (using playwright). This complements our electron-based unit test runner and adds more coverage of supported platforms. Notes:

- these tests are part of the continuous build, that means you might have test failures that only happen with webkit on _windows_ or _chromium_ on linux
- you can run these tests locally via yarn `test-browser --browser chromium --browser webkit`
- to debug, open  `<vscode>/test/unit/browser/renderer.html` inside a browser and use the `?m=<amd_module>`-query to specify what AMD module to load, e.g `file://[redacted-home]/Code/vscode/test/unit/browser/renderer.html?m=vs/base/test/common/strings.test` runs all tests from `strings.test.ts`
- to run only a subset of tests use the `--run` or `--glob` options

## Run (with node)

	yarn run mocha --run src/vs/editor/test/browser/controller/cursor.test.ts


## Coverage

The following command will create a `coverage` folder at the root of the workspace:

**OS X and Linux**

	./scripts/test.sh --coverage

**Windows**

	scripts\test --coverage
test/unit:
README.md
assert.js
browser
coverage.js
electron
node

test/unit/node:
all.js
browser.js
css.mock.js
index.html
--ui tdd
--timeout 10000diff --git a/package.json b/package.json
index 8c5cac6956..1ca3c0fecb 100644
--- a/package.json
+++ b/package.json
@@ -120,7 +120,7 @@
     "file-loader": "^4.2.0",
     "glob": "^5.0.13",
     "gulp": "^4.0.0",
-    "gulp-atom-electron": "^1.22.0",
+    "gulp-atom-electron": "1.30.1",
     "gulp-azure-storage": "^0.10.0",
     "gulp-buffer": "0.0.2",
     "gulp-concat": "^2.6.1",
/:
.
..
.dockerenv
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

/testbed:
.
..
.devcontainer
.editorconfig
.eslintignore
.eslintrc.json
.git
.gitattributes
.github
.gitignore
.mailmap
.mention-bot
.vscode
.yarnrc
CONTRIBUTING.md
LICENSE.txt
README.md
ThirdPartyNotices.txt
azure-pipelines.yml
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
_mocha
gulp
mocha
tsc

~~~

#### 8. bash

~~~
grep -n "autoClosedAction\|_autoClosedActions\|AutoClosedAction\|closeCharacterRange\|enclosingRange\|autoClosed" src/vs/editor/common/controller/cursor.ts; sed -n 120,215p src/vs/editor/common/controller/cursor.ts
~~~

**Result 8**

~~~
exit code 0, 0.2s
56:class AutoClosedAction {
58:	public static getAllAutoClosedCharacters(autoClosedActions: AutoClosedAction[]): Range[] {
59:		let autoClosedCharacters: Range[] = [];
60:		for (const autoClosedAction of autoClosedActions) {
61:			autoClosedCharacters = autoClosedCharacters.concat(autoClosedAction.getAutoClosedCharactersRanges());
63:		return autoClosedCharacters;
68:	private _autoClosedCharactersDecorations: string[];
69:	private _autoClosedEnclosingDecorations: string[];
71:	constructor(model: ITextModel, autoClosedCharactersDecorations: string[], autoClosedEnclosingDecorations: string[]) {
73:		this._autoClosedCharactersDecorations = autoClosedCharactersDecorations;
74:		this._autoClosedEnclosingDecorations = autoClosedEnclosingDecorations;
78:		this._autoClosedCharactersDecorations = this._model.deltaDecorations(this._autoClosedCharactersDecorations, []);
79:		this._autoClosedEnclosingDecorations = this._model.deltaDecorations(this._autoClosedEnclosingDecorations, []);
84:		for (let i = 0; i < this._autoClosedCharactersDecorations.length; i++) {
85:			const decorationRange = this._model.getDecorationRange(this._autoClosedCharactersDecorations[i]);
94:		let enclosingRanges: Range[] = [];
95:		for (let i = 0; i < this._autoClosedEnclosingDecorations.length; i++) {
96:			const decorationRange = this._model.getDecorationRange(this._autoClosedEnclosingDecorations[i]);
98:				enclosingRanges.push(decorationRange);
105:		enclosingRanges.sort(Range.compareRangesUsingStarts);
110:			if (i >= enclosingRanges.length) {
113:			if (!enclosingRanges[i].strictContainsRange(selections[i])) {
138:	private _autoClosedActions: AutoClosedAction[];
155:		this._autoClosedActions = [];
161:		this._autoClosedActions = dispose(this._autoClosedActions);
189:	private _validateAutoClosedActions(): void {
190:		if (this._autoClosedActions.length > 0) {
192:			for (let i = 0; i < this._autoClosedActions.length; i++) {
193:				const autoClosedAction = this._autoClosedActions[i];
194:				if (!autoClosedAction.isValid(selections)) {
195:					autoClosedAction.dispose();
196:					this._autoClosedActions.splice(i, 1);
230:		this._validateAutoClosedActions();
345:			this._validateAutoClosedActions();
410:	private _pushAutoClosedAction(autoClosedCharactersRanges: Range[], autoClosedEnclosingRanges: Range[]): void {
411:		let autoClosedCharactersDeltaDecorations: IModelDeltaDecoration[] = [];
412:		let autoClosedEnclosingDeltaDecorations: IModelDeltaDecoration[] = [];
414:		for (let i = 0, len = autoClosedCharactersRanges.length; i < len; i++) {
415:			autoClosedCharactersDeltaDecorations.push({
416:				range: autoClosedCharactersRanges[i],
422:			autoClosedEnclosingDeltaDecorations.push({
423:				range: autoClosedEnclosingRanges[i],
430:		const autoClosedCharactersDecorations = this._model.deltaDecorations([], autoClosedCharactersDeltaDecorations);
431:		const autoClosedEnclosingDecorations = this._model.deltaDecorations([], autoClosedEnclosingDeltaDecorations);
432:		this._autoClosedActions.push(new AutoClosedAction(this._model, autoClosedCharactersDecorations, autoClosedEnclosingDecorations));
452:			let autoClosedCharactersRanges: Range[] = [];
453:			let autoClosedEnclosingRanges: Range[] = [];
457:				if (command instanceof TypeWithAutoClosingCommand && command.enclosingRange && command.closeCharacterRange) {
458:					autoClosedCharactersRanges.push(command.closeCharacterRange);
459:					autoClosedEnclosingRanges.push(command.enclosingRange);
463:			if (autoClosedCharactersRanges.length > 0) {
464:				this._pushAutoClosedAction(autoClosedCharactersRanges, autoClosedEnclosingRanges);
561:		let autoClosedCharactersRanges: Range[] = [];
562:		let autoClosedEnclosingRanges: Range[] = [];
572:					autoClosedCharactersRanges.push(new Range(lineNumber, closeCharIndex + 1, lineNumber, closeCharIndex + 2));
573:					autoClosedEnclosingRanges.push(new Range(lineNumber, openCharIndex + 1, lineNumber, closeCharIndex + 2));
589:		if (autoClosedCharactersRanges.length > 0) {
590:			this._pushAutoClosedAction(autoClosedCharactersRanges, autoClosedEnclosingRanges);
613:		this._validateAutoClosedActions();
631:				const autoClosedCharacters = AutoClosedAction.getAllAutoClosedCharacters(this._autoClosedActions);
632:				this._executeEditOperation(TypeOperations.compositionEndWithInterceptors(this._prevEditOperationType, this.context.cursorConfig, this._model, this._selectionsWhenCompositionStarted, this.getSelections(), autoClosedCharacters));
650:					const autoClosedCharacters = AutoClosedAction.getAllAutoClosedCharacters(this._autoClosedActions);
651:					this._executeEditOperation(TypeOperations.typeWithInterceptors(this._isDoingComposition, this._prevEditOperationType, this.context.cursorConfig, this._model, this.getSelections(), autoClosedCharacters, chr));
}

export class Cursor extends Disposable {

	public static readonly MAX_CURSOR_COUNT = 10000;

	private readonly _model: ITextModel;
	private _knownModelVersionId: number;
	private readonly _viewModel: ICursorSimpleModel;
	private readonly _coordinatesConverter: ICoordinatesConverter;
	public context: CursorContext;
	private _cursors: CursorCollection;

	private _hasFocus: boolean;
	private _isHandling: boolean;
	private _isDoingComposition: boolean;
	private _selectionsWhenCompositionStarted: Selection[] | null;
	private _columnSelectData: IColumnSelectData | null;
	private _autoClosedActions: AutoClosedAction[];
	private _prevEditOperationType: EditOperationType;

	constructor(model: ITextModel, viewModel: ICursorSimpleModel, coordinatesConverter: ICoordinatesConverter, cursorConfig: CursorConfiguration) {
		super();
		this._model = model;
		this._knownModelVersionId = this._model.getVersionId();
		this._viewModel = viewModel;
		this._coordinatesConverter = coordinatesConverter;
		this.context = new CursorContext(this._model, this._coordinatesConverter, cursorConfig);
		this._cursors = new CursorCollection(this.context);

		this._hasFocus = false;
		this._isHandling = false;
		this._isDoingComposition = false;
		this._selectionsWhenCompositionStarted = null;
		this._columnSelectData = null;
		this._autoClosedActions = [];
		this._prevEditOperationType = EditOperationType.Other;
	}

	public dispose(): void {
		this._cursors.dispose();
		this._autoClosedActions = dispose(this._autoClosedActions);
		super.dispose();
	}

	public updateConfiguration(cursorConfig: CursorConfiguration): void {
		this.context = new CursorContext(this._model, this._coordinatesConverter, cursorConfig);
		this._cursors.updateContext(this.context);
	}

	public onLineMappingChanged(eventsCollector: ViewModelEventsCollector): void {
		if (this._knownModelVersionId !== this._model.getVersionId()) {
			// There are model change events that I didn't yet receive.
			//
			// This can happen when editing the model, and the view model receives the change events first,
			// and the view model emits line mapping changed events, all before the cursor gets a chance to
			// recover from markers.
			//
			// The model change listener above will be called soon and we'll ensure a valid cursor state there.
			return;
		}
		// Ensure valid state
		this.setStates(eventsCollector, 'viewModel', CursorChangeReason.NotSet, this.getCursorStates());
	}

	public setHasFocus(hasFocus: boolean): void {
		this._hasFocus = hasFocus;
	}

	private _validateAutoClosedActions(): void {
		if (this._autoClosedActions.length > 0) {
			let selections: Range[] = this._cursors.getSelections();
			for (let i = 0; i < this._autoClosedActions.length; i++) {
				const autoClosedAction = this._autoClosedActions[i];
				if (!autoClosedAction.isValid(selections)) {
					autoClosedAction.dispose();
					this._autoClosedActions.splice(i, 1);
					i--;
				}
			}
		}
	}

	// ------ some getters/setters

	public getPrimaryCursorState(): CursorState {
		return this._cursors.getPrimaryCursor();
	}

	public getLastAddedCursorIndex(): number {
		return this._cursors.getLastAddedCursorIndex();
	}

	public getCursorStates(): CursorState[] {
		return this._cursors.getAll();
	}

~~~

#### 9. bash

~~~
sed -n 4405,4482p src/vs/editor/test/browser/controller/cursor.test.ts; sed -n 4825,5185p src/vs/editor/test/browser/controller/cursor.test.ts
~~~

**Result 9**

~~~
exit code 0, 0.2s
		});
		mode.dispose();
	});
});

suite('autoClosingPairs', () => {

	class AutoClosingMode extends MockMode {

		private static readonly _id = new LanguageIdentifier('autoClosingMode', 5);

		constructor() {
			super(AutoClosingMode._id);
			this._register(LanguageConfigurationRegistry.register(this.getLanguageIdentifier(), {
				autoClosingPairs: [
					{ open: '{', close: '}' },
					{ open: '[', close: ']' },
					{ open: '(', close: ')' },
					{ open: '\'', close: '\'', notIn: ['string', 'comment'] },
					{ open: '\"', close: '\"', notIn: ['string'] },
					{ open: '`', close: '`', notIn: ['string', 'comment'] },
					{ open: '/**', close: ' */', notIn: ['string'] },
					{ open: 'begin', close: 'end', notIn: ['string'] }
				],
				__electricCharacterSupport: {
					docComment: { open: '/**', close: ' */' }
				}
			}));
		}

		public setAutocloseEnabledSet(chars: string) {
			this._register(LanguageConfigurationRegistry.register(this.getLanguageIdentifier(), {
				autoCloseBefore: chars,
				autoClosingPairs: [
					{ open: '{', close: '}' },
					{ open: '[', close: ']' },
					{ open: '(', close: ')' },
					{ open: '\'', close: '\'', notIn: ['string', 'comment'] },
					{ open: '\"', close: '\"', notIn: ['string'] },
					{ open: '`', close: '`', notIn: ['string', 'comment'] },
					{ open: '/**', close: ' */', notIn: ['string'] }
				],
			}));
		}
	}

	const enum ColumnType {
		Normal = 0,
		Special1 = 1,
		Special2 = 2
	}

	function extractSpecialColumns(maxColumn: number, annotatedLine: string): ColumnType[] {
		let result: ColumnType[] = [];
		for (let j = 1; j <= maxColumn; j++) {
			result[j] = ColumnType.Normal;
		}
		let column = 1;
		for (let j = 0; j < annotatedLine.length; j++) {
			if (annotatedLine.charAt(j) === '|') {
				result[column] = ColumnType.Special1;
			} else if (annotatedLine.charAt(j) === '!') {
				result[column] = ColumnType.Special2;
			} else {
				column++;
			}
		}
		return result;
	}

	function assertType(editor: ITestCodeEditor, model: TextModel, viewModel: ViewModel, lineNumber: number, column: number, chr: string, expectedInsert: string, message: string): void {
		let lineContent = model.getLineContent(lineNumber);
		let expected = lineContent.substr(0, column - 1) + expectedInsert + lineContent.substr(column - 1);
		moveTo(editor, viewModel, lineNumber, column);
		viewModel.type(chr, 'keyboard');
		assert.deepEqual(model.getLineContent(lineNumber), expected, message);
		model.undo();
	}

	test('quote', () => {
		let mode = new AutoClosingMode();
		usingCursor({
			text: [
				'var a = [];',
				'var b = `asd`;',
				'var c = \'asd\';',
				'var d = "asd";',
				'var e = /*3*/	3;',
				'var f = /** 3 */3;',
				'var g = (3+5);',
				'var h = { a: \'value\' };',
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {

			let autoClosePositions = [
				'var a |=| [|]|;|',
				'var b |=| |`asd`|;|',
				'var c |=| |\'asd\'|;|',
				'var d |=| |"asd"|;|',
				'var e |=| /*3*/|	3;|',
				'var f |=| /**| 3 */3;|',
				'var g |=| (3+5)|;|',
				'var h |=| {| a:| |\'value\'| |}|;|',
			];
			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
				const lineNumber = i + 1;
				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);

				for (let column = 1; column < autoCloseColumns.length; column++) {
					model.forceTokenization(lineNumber);
					if (autoCloseColumns[column] === ColumnType.Special1) {
						assertType(editor, model, viewModel, lineNumber, column, '\'', '\'\'', `auto closes @ (${lineNumber}, ${column})`);
					} else if (autoCloseColumns[column] === ColumnType.Special2) {
						assertType(editor, model, viewModel, lineNumber, column, '\'', '', `over types @ (${lineNumber}, ${column})`);
					} else {
						assertType(editor, model, viewModel, lineNumber, column, '\'', '\'', `does not auto close @ (${lineNumber}, ${column})`);
					}
				}
			}
		});
		mode.dispose();
	});

	test('multi-character autoclose', () => {
		let mode = new AutoClosingMode();
		usingCursor({
			text: [
				'',
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {

			model.setValue('begi');
			viewModel.setSelections('test', [new Selection(1, 5, 1, 5)]);
			viewModel.type('n', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'beginend');

			model.setValue('/*');
			viewModel.setSelections('test', [new Selection(1, 3, 1, 3)]);
			viewModel.type('*', 'keyboard');
			assert.strictEqual(model.getLineContent(1), '/** */');
		});
		mode.dispose();
	});

	test('issue #55314: Do not auto-close when ending with open', () => {
		const languageId = new LanguageIdentifier('myElectricMode', 5);
		class ElectricMode extends MockMode {
			constructor() {
				super(languageId);
				this._register(LanguageConfigurationRegistry.register(this.getLanguageIdentifier(), {
					autoClosingPairs: [
						{ open: '{', close: '}' },
						{ open: '[', close: ']' },
						{ open: '(', close: ')' },
						{ open: '\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: '\"', close: '\"', notIn: ['string'] },
						{ open: 'B\"', close: '\"', notIn: ['string', 'comment'] },
						{ open: '`', close: '`', notIn: ['string', 'comment'] },
						{ open: '/**', close: ' */', notIn: ['string'] }
					],
				}));
			}
		}

		const mode = new ElectricMode();

		usingCursor({
			text: [
				'little goat',
				'little LAMB',
				'little sheep',
				'Big LAMB'
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {
			model.forceTokenization(model.getLineCount());
			assertType(editor, model, viewModel, 1, 4, '"', '"', `does not double quote when ending with open`);
			model.forceTokenization(model.getLineCount());
			assertType(editor, model, viewModel, 2, 4, '"', '"', `does not double quote when ending with open`);
			model.forceTokenization(model.getLineCount());
			assertType(editor, model, viewModel, 3, 4, '"', '"', `does not double quote when ending with open`);
			model.forceTokenization(model.getLineCount());
			assertType(editor, model, viewModel, 4, 2, '"', '"', `does not double quote when ending with open`);
			model.forceTokenization(model.getLineCount());
			assertType(editor, model, viewModel, 4, 3, '"', '"', `does not double quote when ending with open`);
		});
		mode.dispose();
	});

	test('issue #27937: Trying to add an item to the front of a list is cumbersome', () => {
		let mode = new AutoClosingMode();
		usingCursor({
			text: [
				'var arr = ["b", "c"];'
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {
			assertType(editor, model, viewModel, 1, 12, '"', '""', `does not over type and will auto close`);
		});
		mode.dispose();
	});

	test('issue #25658 - Do not auto-close single/double quotes after word characters', () => {
		let mode = new AutoClosingMode();
		usingCursor({
			text: [
				'',
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {

			function typeCharacters(viewModel: ViewModel, chars: string): void {
				for (let i = 0, len = chars.length; i < len; i++) {
					viewModel.type(chars[i], 'keyboard');
				}
			}

			// First gif
			model.forceTokenization(model.getLineCount());
			typeCharacters(viewModel, 'teste1 = teste\' ok');
			assert.equal(model.getLineContent(1), 'teste1 = teste\' ok');

			viewModel.setSelections('test', [new Selection(1, 1000, 1, 1000)]);
			typeCharacters(viewModel, '\n');
			model.forceTokenization(model.getLineCount());
			typeCharacters(viewModel, 'teste2 = teste \'ok');
			assert.equal(model.getLineContent(2), 'teste2 = teste \'ok\'');

			viewModel.setSelections('test', [new Selection(2, 1000, 2, 1000)]);
			typeCharacters(viewModel, '\n');
			model.forceTokenization(model.getLineCount());
			typeCharacters(viewModel, 'teste3 = teste" ok');
			assert.equal(model.getLineContent(3), 'teste3 = teste" ok');

			viewModel.setSelections('test', [new Selection(3, 1000, 3, 1000)]);
			typeCharacters(viewModel, '\n');
			model.forceTokenization(model.getLineCount());
			typeCharacters(viewModel, 'teste4 = teste "ok');
			assert.equal(model.getLineContent(4), 'teste4 = teste "ok"');

			// Second gif
			viewModel.setSelections('test', [new Selection(4, 1000, 4, 1000)]);
			typeCharacters(viewModel, '\n');
			model.forceTokenization(model.getLineCount());
			typeCharacters(viewModel, 'teste \'');
			assert.equal(model.getLineContent(5), 'teste \'\'');

			viewModel.setSelections('test', [new Selection(5, 1000, 5, 1000)]);
			typeCharacters(viewModel, '\n');
			model.forceTokenization(model.getLineCount());
			typeCharacters(viewModel, 'teste "');
			assert.equal(model.getLineContent(6), 'teste ""');

			viewModel.setSelections('test', [new Selection(6, 1000, 6, 1000)]);
			typeCharacters(viewModel, '\n');
			model.forceTokenization(model.getLineCount());
			typeCharacters(viewModel, 'teste\'');
			assert.equal(model.getLineContent(7), 'teste\'');

			viewModel.setSelections('test', [new Selection(7, 1000, 7, 1000)]);
			typeCharacters(viewModel, '\n');
			model.forceTokenization(model.getLineCount());
			typeCharacters(viewModel, 'teste"');
			assert.equal(model.getLineContent(8), 'teste"');
		});
		mode.dispose();
	});

	test('issue #37315 - overtypes only those characters that it inserted', () => {
		let mode = new AutoClosingMode();
		usingCursor({
			text: [
				'',
				'y=();'
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {
			assertCursor(viewModel, new Position(1, 1));

			viewModel.type('x=(', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=()');

			viewModel.type('asd', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=(asd)');

			// overtype!
			viewModel.type(')', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=(asd)');

			// do not overtype!
			viewModel.setSelections('test', [new Selection(2, 4, 2, 4)]);
			viewModel.type(')', 'keyboard');
			assert.strictEqual(model.getLineContent(2), 'y=());');

		});
		mode.dispose();
	});

	test('issue #37315 - stops overtyping once cursor leaves area', () => {
		let mode = new AutoClosingMode();
		usingCursor({
			text: [
				'',
				'y=();'
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {
			assertCursor(viewModel, new Position(1, 1));

			viewModel.type('x=(', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=()');

			viewModel.setSelections('test', [new Selection(1, 5, 1, 5)]);
			viewModel.type(')', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=())');
		});
		mode.dispose();
	});

	test('issue #37315 - it overtypes only once', () => {
		let mode = new AutoClosingMode();
		usingCursor({
			text: [
				'',
				'y=();'
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {
			assertCursor(viewModel, new Position(1, 1));

			viewModel.type('x=(', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=()');

			viewModel.type(')', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=()');

			viewModel.setSelections('test', [new Selection(1, 4, 1, 4)]);
			viewModel.type(')', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=())');
		});
		mode.dispose();
	});

	test('issue #37315 - it can remember multiple auto-closed instances', () => {
		let mode = new AutoClosingMode();
		usingCursor({
			text: [
				'',
				'y=();'
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {
			assertCursor(viewModel, new Position(1, 1));

			viewModel.type('x=(', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=()');

			viewModel.type('(', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=(())');

			viewModel.type(')', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=(())');

			viewModel.type(')', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'x=(())');
		});
		mode.dispose();
	});

	test('issue #78527 - does not close quote on odd count', () => {
		let mode = new AutoClosingMode();
		usingCursor({
			text: [
				'std::cout << \'"\' << entryMap'
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {
			viewModel.setSelections('test', [new Selection(1, 29, 1, 29)]);

			viewModel.type('[', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap[]');

			viewModel.type('"', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap[""]');

			viewModel.type('a', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap["a"]');

			viewModel.type('"', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap["a"]');

			viewModel.type(']', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap["a"]');
		});
		mode.dispose();
	});

	test('issue #85983 - editor.autoClosingBrackets: beforeWhitespace is incorrect for Python', () => {
		const languageId = new LanguageIdentifier('pythonMode', 5);
		class PythonMode extends MockMode {
			constructor() {
				super(languageId);
				this._register(LanguageConfigurationRegistry.register(this.getLanguageIdentifier(), {
					autoClosingPairs: [
						{ open: '{', close: '}' },
						{ open: '[', close: ']' },
						{ open: '(', close: ')' },
						{ open: '\"', close: '\"', notIn: ['string'] },
						{ open: 'r\"', close: '\"', notIn: ['string', 'comment'] },
						{ open: 'R\"', close: '\"', notIn: ['string', 'comment'] },
						{ open: 'u\"', close: '\"', notIn: ['string', 'comment'] },
						{ open: 'U\"', close: '\"', notIn: ['string', 'comment'] },
						{ open: 'f\"', close: '\"', notIn: ['string', 'comment'] },
						{ open: 'F\"', close: '\"', notIn: ['string', 'comment'] },
						{ open: 'b\"', close: '\"', notIn: ['string', 'comment'] },
						{ open: 'B\"', close: '\"', notIn: ['string', 'comment'] },
						{ open: '\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: 'r\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: 'R\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: 'u\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: 'U\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: 'f\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: 'F\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: 'b\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: 'B\'', close: '\'', notIn: ['string', 'comment'] },
						{ open: '`', close: '`', notIn: ['string'] }
					],
				}));
			}
		}
		const mode = new PythonMode();
		usingCursor({
			text: [
				'foo\'hello\''
			],
			languageIdentifier: mode.getLanguageIdentifier()
		}, (editor, model, viewModel) => {

~~~

#### 10. bash

~~~
grep -rn "autoClosingPairsOpen\|autoClosingPairsClose\|new AutoClosingPairs" src/vs/editor --include=*.ts; for f in extensions/*/*language-configuration.json; do node -e '
const s=require("fs").readFileSync(process.argv[1],"utf8");const m=s.match(/"autoClosingPairs"[\s\S]*?\n\t?( {2,4})?\]/);if(m){const l=m[0].split("\n").filter(x=>/"close"\s*:\s*"(\\?.){2,}"|\[\s*"[^"]*"\s*,\s*"[^"]{2,}"/.test(x)&&!/"close"\s*:\s*"(\\.|.)"/.test(x));if(l.length)console.log(process.argv[1],l.join(" "))}' $f; done
~~~

#### 11. bash

~~~
sed -n 50,120p test/unit/node/all.js; cat src/tsconfig.json; grep -n "^/\?out\|out" .gitignore; node -v; nproc
~~~

**Result 10**

~~~
exit code 0, 8.8s
src/vs/editor/common/modes/languageConfiguration.ts:298:	public readonly autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>;
src/vs/editor/common/modes/languageConfiguration.ts:299:	public readonly autoClosingPairsClose: Map<string, StandardAutoClosingPairConditional[]>;
src/vs/editor/common/modes/languageConfiguration.ts:302:		this.autoClosingPairsOpen = new Map<string, StandardAutoClosingPairConditional[]>();
src/vs/editor/common/modes/languageConfiguration.ts:303:		this.autoClosingPairsClose = new Map<string, StandardAutoClosingPairConditional[]>();
src/vs/editor/common/modes/languageConfiguration.ts:305:			appendEntry(this.autoClosingPairsOpen, pair.open.charAt(pair.open.length - 1), pair);
src/vs/editor/common/modes/languageConfiguration.ts:307:				appendEntry(this.autoClosingPairsClose, pair.close, pair);
src/vs/editor/common/modes/languageConfigurationRegistry.ts:240:		return new AutoClosingPairs(characterPairSupport ? characterPairSupport.getAutoClosingPairs() : []);
src/vs/editor/common/controller/cursorTypeOperations.ts:442:		if (!config.autoClosingPairsClose2.has(ch)) {
src/vs/editor/common/controller/cursorTypeOperations.ts:507:		const otherAutoClosingPairs = config.autoClosingPairsClose2.get(characterAfter);
src/vs/editor/common/controller/cursorTypeOperations.ts:525:		const autoClosingPairCandidates = config.autoClosingPairsOpen2.get(ch);
src/vs/editor/common/controller/cursor.ts:534:			const autoClosingPairsCandidates = this.context.cursorConfig.autoClosingPairsClose2.get(closeChar);
src/vs/editor/common/controller/cursorCommon.ts:78:	public readonly autoClosingPairsOpen2: Map<string, StandardAutoClosingPairConditional[]>;
src/vs/editor/common/controller/cursorCommon.ts:79:	public readonly autoClosingPairsClose2: Map<string, StandardAutoClosingPairConditional[]>;
src/vs/editor/common/controller/cursorCommon.ts:140:		this.autoClosingPairsOpen2 = autoClosingPairs.autoClosingPairsOpen;
src/vs/editor/common/controller/cursorCommon.ts:141:		this.autoClosingPairsClose2 = autoClosingPairs.autoClosingPairsClose;
src/vs/editor/common/controller/cursorDeleteOperations.ts:55:		autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>,
src/vs/editor/common/controller/cursorDeleteOperations.ts:77:			const autoClosingPairCandidates = autoClosingPairsOpen.get(character);
src/vs/editor/common/controller/cursorDeleteOperations.ts:125:		if (this.isAutoClosingPairDelete(config.autoClosingBrackets, config.autoClosingQuotes, config.autoClosingPairsOpen2, model, selections)) {
src/vs/editor/common/controller/cursorWordOperations.ts:387:		if (DeleteOperations.isAutoClosingPairDelete(ctx.autoClosingBrackets, ctx.autoClosingQuotes, ctx.autoClosingPairs.autoClosingPairsOpen, ctx.model, [ctx.selection])) {
extensions/html/language-configuration.json 		{ "open": "<!--", "close": "-->", "notIn": [ "comment", "string" ]}
extensions/java/language-configuration.json 		{ "open": "/**", "close": " */", "notIn": ["string"] }
extensions/javascript/javascript-language-configuration.json 		{ "open": "/**", "close": " */", "notIn": ["string"] }
extensions/javascript/tags-language-configuration.json 		{ "open": "/**", "close": " */", "notIn": ["string"] }
extensions/php/language-configuration.json 		{ "open": "/**", "close": " */", "notIn": ["string"] }
extensions/powershell/language-configuration.json 		{ "open": "@'", "close": "\n'@", "notIn": ["string", "comment"]}, 		{ "open": "@\"", "close": "\n\"@", "notIn": ["string", "comment"]}, 		["<#", "#>"]
extensions/typescript-basics/language-configuration.json 		{ "open": "/**", "close": " */", "notIn": ["string"] }
extensions/typescript-language-features/language-configuration.json 		{ "open": "/**", "close": " */", "notIn": ["string"] }
extensions/xml/xml.language-configuration.json 		{ "open": "<!--", "close": "-->", "notIn": [ "comment", "string" ]}, 		{ "open": "<![CDATA[", "close": "]]>", "notIn": [ "comment", "string" ]}

~~~

**Result 11**

~~~
exit code 0, 0.3s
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
			"trusted-types"
		],
		"plugins": [
			{
				// the path is relative to TS server, "../../" points to the root dir
				"name": "../../node_modules/tsec/lib/tsec_lib/language_service_plugin.js"
			}
		]
	},
	"include": [
		"./typings",
		"./vs"
	]
}
8:out/
9:out-build/
10:out-editor/
11:out-editor-src/
12:out-editor-build/
13:out-editor-esm/
14:out-editor-esm-bundle/
15:out-editor-min/
16:out-monaco-editor-core/
17:out-vscode/
18:out-vscode-min/
19:out-vscode-reh/
20:out-vscode-reh-min/
21:out-vscode-reh-pkg/
22:out-vscode-reh-web/
23:out-vscode-reh-web-min/
24:out-vscode-reh-web-pkg/
25:out-vscode-web/
26:out-vscode-web-min/
27:out-vscode-web-pkg/
v12.22.12
6

~~~

#### 12. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\ttest('issue #55314: Do not auto-close when ending with open', () => {",
 "new": "\tsuite('issue #72177: multi-character autoclose with conflicting patterns', () => {\n\n\t\tconst languageIdentifier = new LanguageIdentifier('autoClosingModeMultiChar', 5);\n\n\t\tfunction withPairs(autoClosingPairs: IAutoClosingPairConditional[], callback: (editor: ITestCodeEditor, model: TextModel, viewModel: ViewModel) => void, editorOpts?: IEditorOptions): void {\n\t\t\tclass AutoClosingModeMultiChar extends MockMode {\n\t\t\t\tconstructor() {\n\t\t\t\t\tsuper(languageIdentifier);\n\t\t\t\t\tthis._register(LanguageConfigurationRegistry.register(this.getLanguageIdentifier(), { autoClosingPairs }));\n\t\t\t\t}\n\t\t\t}\n\t\t\tconst mode = new AutoClosingModeMultiChar();\n\t\t\tusingCursor({ text: [''], languageIdentifier: mode.getLanguageIdentifier(), editorOpts }, callback);\n\t\t\tmode.dispose();\n\t\t}\n\n\t\tfunction assertTyping(model: TextModel, viewModel: ViewModel, steps: [string, string][]): void {\n\t\t\tfor (const [text, expected] of steps) {\n\t\t\t\tviewModel.type(text, 'keyboard');\n\t\t\t\tassert.strictEqual(model.getLineContent(1), expected, `after typing ${text}`);\n\t\t\t}\n\t\t}\n\n\t\tconst issuePairs: IAutoClosingPairConditional[] = [\n\t\t\t{ open: '(', close: ')' },\n\t\t\t{ open: '(*', close: '*)', notIn: ['string'] },\n\t\t];\n\n\t\ttest('only adds what is missing from the longer close', () => {\n\t\t\twithPairs(issuePairs, (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['(', '()'], ['*', '(**)'], ['a', '(*a*)']]);\n\t\t\t\tassertCursor(viewModel, new Position(1, 4));\n\t\t\t});\n\t\t});\n\n\t\ttest('does not depend on the order of the pairs', () => {\n\t\t\twithPairs(issuePairs.slice(0).reverse(), (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['(', '()'], ['*', '(**)']]);\n\t\t\t});\n\t\t});\n\n\t\ttest('works with autoClosingBrackets: beforeWhitespace', () => {\n\t\t\twithPairs(issuePairs, (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['(', '()'], ['*', '(**)']]);\n\t\t\t}, { autoClosingBrackets: 'beforeWhitespace' });\n\t\t});\n\n\t\ttest('adds the entire close when the shorter close is not there', () => {\n\t\t\twithPairs(issuePairs, (editor, model, viewModel) => {\n\t\t\t\tmodel.setValue('(');\n\t\t\t\tviewModel.setSelections('test', [new Selection(1, 2, 1, 2)]);\n\t\t\t\tassertTyping(model, viewModel, [['*', '(**)']]);\n\t\t\t});\n\t\t});\n\n\t\ttest('nested in another pair', () => {\n\t\t\twithPairs(issuePairs, (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['(', '()'], ['(', '(())'], ['*', '((**))']]);\n\t\t\t});\n\t\t});\n\n\t\ttest('multiple cursors', () => {\n\t\t\twithPairs(issuePairs, (editor, model, viewModel) => {\n\t\t\t\tmodel.setValue('()\\n(');\n\t\t\t\tviewModel.setSelections('test', [new Selection(1, 2, 1, 2), new Selection(2, 2, 2, 2)]);\n\t\t\t\tviewModel.type('*', 'keyboard');\n\t\t\t\tassert.strictEqual(model.getValue(), '(**)\\n(**)');\n\t\t\t});\n\t\t});\n\n\t\ttest('longer close that does not end with the shorter close', () => {\n\t\t\twithPairs([{ open: '(', close: ')' }, { open: '(*', close: '*' }], (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['(', '()'], ['*', '(**)']]);\n\t\t\t});\n\t\t});\n\n\t\ttest('unrelated pair with the same end of close', () => {\n\t\t\twithPairs([{ open: '(', close: ')' }, { open: '$*', close: '*)' }], (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['(', '()'], ['$', '($)'], ['*', '($**))']]);\n\t\t\t});\n\t\t});\n\n\t\ttest('longer pair repeating the shorter one', () => {\n\t\t\twithPairs([{ open: '{', close: '}' }, { open: '{{', close: '}}' }], (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['{', '{}'], ['{', '{{}}'], ['a', '{{a}}']]);\n\t\t\t});\n\t\t});\n\n\t\ttest('shorter pair was opened several characters before', () => {\n\t\t\twithPairs([{ open: '<', close: '>' }, { open: '<!--', close: '-->' }], (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['<', '<>'], ['!', '<!>'], ['-', '<!->'], ['-', '<!---->']]);\n\t\t\t});\n\t\t});\n\n\t\ttest('shorter pair is multi-character', () => {\n\t\t\twithPairs([\n\t\t\t\t{ open: '(', close: ')' },\n\t\t\t\t{ open: '<@', close: '@>' },\n\t\t\t\t{ open: '<@@', close: '@@>' },\n\t\t\t\t{ open: '<@@@', close: '@@@>' },\n\t\t\t], (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['<', '<'], ['@', '<@@>'], ['@', '<@@@@>'], ['@', '<@@@@@@>'], ['(', '<@@@()@@@>']]);\n\t\t\t});\n\t\t});\n\n\t\ttest('multi-character word close must match a whole word', () => {\n\t\t\twithPairs([{ open: '(', close: ')' }, { open: 'begin', close: 'end' }], (editor, model, viewModel) => {\n\t\t\t\tassertTyping(model, viewModel, [['begin', 'beginend'], ['(', 'begin()end']]);\n\t\t\t\tmodel.setValue('endpoint');\n\t\t\t\tviewModel.setSelections('test', [new Selection(1, 1, 1, 1)]);\n\t\t\t\tassertTyping(model, viewModel, [['(', '(endpoint']]);\n\t\t\t});\n\t\t});\n\t});\n\n\ttest('issue #55314: Do not auto-close when ending with open', () => {"
}
~~~

**Result 12**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
sed -n 1,30p src/vs/editor/test/browser/controller/cursor.test.ts; sed -n 4135,4172p src/vs/editor/test/browser/controller/cursor.test.ts; sed -n 60,145p src/vs/editor/common/controller/cursorCommon.ts; sed -n 515,600p src/vs/editor/common/controller/cursor.ts
~~~

**Result 13**

~~~
exit code 0, 0.2s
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
	});
});

interface ICursorOpts {
	text: string[];
	languageIdentifier?: LanguageIdentifier | null;
	modelOpts?: IRelaxedTextModelCreationOptions;
	editorOpts?: IEditorOptions;
}

function usingCursor(opts: ICursorOpts, callback: (editor: ITestCodeEditor, model: TextModel, viewModel: ViewModel) => void): void {
	const model = createTextModel(opts.text.join('\n'), opts.modelOpts, opts.languageIdentifier);
	const editorOptions: TestCodeEditorCreationOptions = opts.editorOpts || {};
	editorOptions.model = model;
	withTestCodeEditor(null, editorOptions, (editor, viewModel) => {
		callback(editor, model, viewModel);
	});
}

class ElectricCharMode extends MockMode {

	private static readonly _id = new LanguageIdentifier('electricCharMode', 3);

	constructor() {
		super(ElectricCharMode._id);
		this._register(LanguageConfigurationRegistry.register(this.getLanguageIdentifier(), {
			__electricCharacterSupport: {
				docComment: { open: '/**', close: ' */' }
			},
			brackets: [
				['{', '}'],
				['[', ']'],
				['(', ')']
			]
		}));
	}
}


	public readonly readOnly: boolean;
	public readonly tabSize: number;
	public readonly indentSize: number;
	public readonly insertSpaces: boolean;
	public readonly pageSize: number;
	public readonly lineHeight: number;
	public readonly useTabStops: boolean;
	public readonly wordSeparators: string;
	public readonly emptySelectionClipboard: boolean;
	public readonly copyWithSyntaxHighlighting: boolean;
	public readonly multiCursorMergeOverlapping: boolean;
	public readonly multiCursorPaste: 'spread' | 'full';
	public readonly autoClosingBrackets: EditorAutoClosingStrategy;
	public readonly autoClosingQuotes: EditorAutoClosingStrategy;
	public readonly autoClosingOvertype: EditorAutoClosingOvertypeStrategy;
	public readonly autoSurround: EditorAutoSurroundStrategy;
	public readonly autoIndent: EditorAutoIndentStrategy;
	public readonly autoClosingPairsOpen2: Map<string, StandardAutoClosingPairConditional[]>;
	public readonly autoClosingPairsClose2: Map<string, StandardAutoClosingPairConditional[]>;
	public readonly surroundingPairs: CharacterMap;
	public readonly shouldAutoCloseBefore: { quote: (ch: string) => boolean, bracket: (ch: string) => boolean };

	private readonly _languageIdentifier: LanguageIdentifier;
	private _electricChars: { [key: string]: boolean; } | null;

	public static shouldRecreate(e: ConfigurationChangedEvent): boolean {
		return (
			e.hasChanged(EditorOption.layoutInfo)
			|| e.hasChanged(EditorOption.wordSeparators)
			|| e.hasChanged(EditorOption.emptySelectionClipboard)
			|| e.hasChanged(EditorOption.multiCursorMergeOverlapping)
			|| e.hasChanged(EditorOption.multiCursorPaste)
			|| e.hasChanged(EditorOption.autoClosingBrackets)
			|| e.hasChanged(EditorOption.autoClosingQuotes)
			|| e.hasChanged(EditorOption.autoClosingOvertype)
			|| e.hasChanged(EditorOption.autoSurround)
			|| e.hasChanged(EditorOption.useTabStops)
			|| e.hasChanged(EditorOption.lineHeight)
			|| e.hasChanged(EditorOption.readOnly)
		);
	}

	constructor(
		languageIdentifier: LanguageIdentifier,
		modelOptions: TextModelResolvedOptions,
		configuration: IConfiguration
	) {
		this._languageIdentifier = languageIdentifier;

		const options = configuration.options;
		const layoutInfo = options.get(EditorOption.layoutInfo);

		this.readOnly = options.get(EditorOption.readOnly);
		this.tabSize = modelOptions.tabSize;
		this.indentSize = modelOptions.indentSize;
		this.insertSpaces = modelOptions.insertSpaces;
		this.lineHeight = options.get(EditorOption.lineHeight);
		this.pageSize = Math.max(1, Math.floor(layoutInfo.height / this.lineHeight) - 2);
		this.useTabStops = options.get(EditorOption.useTabStops);
		this.wordSeparators = options.get(EditorOption.wordSeparators);
		this.emptySelectionClipboard = options.get(EditorOption.emptySelectionClipboard);
		this.copyWithSyntaxHighlighting = options.get(EditorOption.copyWithSyntaxHighlighting);
		this.multiCursorMergeOverlapping = options.get(EditorOption.multiCursorMergeOverlapping);
		this.multiCursorPaste = options.get(EditorOption.multiCursorPaste);
		this.autoClosingBrackets = options.get(EditorOption.autoClosingBrackets);
		this.autoClosingQuotes = options.get(EditorOption.autoClosingQuotes);
		this.autoClosingOvertype = options.get(EditorOption.autoClosingOvertype);
		this.autoSurround = options.get(EditorOption.autoSurround);
		this.autoIndent = options.get(EditorOption.autoIndent);

		this.surroundingPairs = {};
		this._electricChars = null;

		this.shouldAutoCloseBefore = {
			quote: CursorConfiguration._getShouldAutoClose(languageIdentifier, this.autoClosingQuotes),
			bracket: CursorConfiguration._getShouldAutoClose(languageIdentifier, this.autoClosingBrackets)
		};

		const autoClosingPairs = LanguageConfigurationRegistry.getAutoClosingPairs(languageIdentifier.id);
		this.autoClosingPairsOpen2 = autoClosingPairs.autoClosingPairsOpen;
		this.autoClosingPairsClose2 = autoClosingPairs.autoClosingPairsClose;

		let surroundingPairs = CursorConfiguration._getSurroundingPairs(languageIdentifier);
		if (surroundingPairs) {
			for (const pair of surroundingPairs) {

	private _findAutoClosingPairs(edits: IIdentifiedSingleEditOperation[]): [number, number][] | null {
		if (!edits.length) {
			return null;
		}

		let indices: [number, number][] = [];
		for (let i = 0, len = edits.length; i < len; i++) {
			const edit = edits[i];
			if (!edit.text || edit.text.indexOf('\n') >= 0) {
				return null;
			}

			const m = edit.text.match(/([)\]}>'"`])([^)\]}>'"`]*)$/);
			if (!m) {
				return null;
			}
			const closeChar = m[1];

			const autoClosingPairsCandidates = this.context.cursorConfig.autoClosingPairsClose2.get(closeChar);
			if (!autoClosingPairsCandidates || autoClosingPairsCandidates.length !== 1) {
				return null;
			}

			const openChar = autoClosingPairsCandidates[0].open;
			const closeCharIndex = edit.text.length - m[2].length - 1;
			const openCharIndex = edit.text.lastIndexOf(openChar, closeCharIndex - 1);
			if (openCharIndex === -1) {
				return null;
			}

			indices.push([openCharIndex, closeCharIndex]);
		}

		return indices;
	}

	public executeEdits(eventsCollector: ViewModelEventsCollector, source: string | null | undefined, edits: IIdentifiedSingleEditOperation[], cursorStateComputer: ICursorStateComputer): void {
		let autoClosingIndices: [number, number][] | null = null;
		if (source === 'snippet') {
			autoClosingIndices = this._findAutoClosingPairs(edits);
		}

		if (autoClosingIndices) {
			edits[0]._isTracked = true;
		}
		let autoClosedCharactersRanges: Range[] = [];
		let autoClosedEnclosingRanges: Range[] = [];
		const selections = this._model.pushEditOperations(this.getSelections(), edits, (undoEdits) => {
			if (autoClosingIndices) {
				for (let i = 0, len = autoClosingIndices.length; i < len; i++) {
					const [openCharInnerIndex, closeCharInnerIndex] = autoClosingIndices[i];
					const undoEdit = undoEdits[i];
					const lineNumber = undoEdit.range.startLineNumber;
					const openCharIndex = undoEdit.range.startColumn - 1 + openCharInnerIndex;
					const closeCharIndex = undoEdit.range.startColumn - 1 + closeCharInnerIndex;

					autoClosedCharactersRanges.push(new Range(lineNumber, closeCharIndex + 1, lineNumber, closeCharIndex + 2));
					autoClosedEnclosingRanges.push(new Range(lineNumber, openCharIndex + 1, lineNumber, closeCharIndex + 2));
				}
			}
			const selections = cursorStateComputer(undoEdits);
			if (selections) {
				// Don't recover the selection from markers because
				// we know what it should be.
				this._isHandling = true;
			}

			return selections;
		});
		if (selections) {
			this._isHandling = false;
			this.setSelections(eventsCollector, source, selections);
		}
		if (autoClosedCharactersRanges.length > 0) {
			this._pushAutoClosedAction(autoClosedCharactersRanges, autoClosedEnclosingRanges);
		}
	}

	private _executeEdit(callback: () => void, eventsCollector: ViewModelEventsCollector, source: string | null | undefined, cursorChangeReason: CursorChangeReason = CursorChangeReason.NotSet): void {
		if (this.context.cursorConfig.readOnly) {
			// we cannot edit when read only...
			return;
		}

		const oldState = new CursorModelState(this._model, this);

~~~

#### 14. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "import { IndentAction, IndentationRule } from",
 "new": "import { IAutoClosingPairConditional, IndentAction, IndentationRule } from"
}
~~~

**Result 14**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "(time node --max_old_space_size=6000 node_modules/.bin/gulp compile-client) 2>&1 | tail -20; yarn -s mocha --run src/vs/editor/test/browser/controller/cursor.test.ts 2>&1 | grep -v \"✓\" | head -150",
 "timeout_s": 1500
}
~~~

**Result 15**

~~~
exit code 0, 127.4s
{"type":"warning","data":"You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries."}
[16:53:47] Using gulpfile /testbed/gulpfile.js
[16:53:47] Starting 'compile-client'...
[16:53:47] Starting clean-out ...
[16:53:47] Finished clean-out after 3 ms
[16:53:47] Starting compile-client ...
[16:53:49] Starting compilation...
[16:55:43] Finished compilation with 0 errors after 114342 ms
[16:55:43] Finished compile-client after 116719 ms
[16:55:43] Finished 'compile-client' after 1.93 min

real	2m1.684s
user	2m27.724s
sys	0m6.144s
warning You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries.


  Editor Controller - Cursor

  Editor Controller - Regression tests

  Editor Controller - Cursor Configuration

  Editor Controller - Indentation Rules

  ElectricCharacter

  autoClosingPairs
    issue #72177: multi-character autoclose with conflicting patterns

      1) only adds what is missing from the longer close

      2) does not depend on the order of the pairs

      3) works with autoClosingBrackets: beforeWhitespace

      4) nested in another pair

      5) multiple cursors

      6) longer pair repeating the shorter one

      7) shorter pair was opened several characters before

      8) shorter pair is multi-character

      9) multi-character word close must match a whole word

  Undo stops

  Errors


  221 passing (2s)
  9 failing

  1) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns only adds what is missing from the longer close:

      AssertionError [ERR_ASSERTION]: after typing *
      + expected - actual

      -(**))
      +(**)

      at assertTyping (out/vs/editor/test/browser/controller/cursor.test.js:4107:28)
      at out/vs/editor/test/browser/controller/cursor.test.js:4116:21
      at out/vs/editor/test/browser/controller/cursor.test.js:3405:13
      at Object.withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:59:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3404:26)
      at withPairs (out/vs/editor/test/browser/controller/cursor.test.js:4101:17)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4115:17)
      at processImmediate (internal/timers.js:461:21)

  2) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns does not depend on the order of the pairs:

      AssertionError [ERR_ASSERTION]: after typing *
      + expected - actual

      -(**))
      +(**)

      at assertTyping (out/vs/editor/test/browser/controller/cursor.test.js:4107:28)
      at out/vs/editor/test/browser/controller/cursor.test.js:4122:21
      at out/vs/editor/test/browser/controller/cursor.test.js:3405:13
      at Object.withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:59:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3404:26)
      at withPairs (out/vs/editor/test/browser/controller/cursor.test.js:4101:17)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4121:17)
      at processImmediate (internal/timers.js:461:21)

  3) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns works with autoClosingBrackets: beforeWhitespace:

      AssertionError [ERR_ASSERTION]: after typing *
      + expected - actual

      -(**))
      +(**)

      at assertTyping (out/vs/editor/test/browser/controller/cursor.test.js:4107:28)
      at withPairs.autoClosingBrackets (out/vs/editor/test/browser/controller/cursor.test.js:4127:21)
      at out/vs/editor/test/browser/controller/cursor.test.js:3405:13
      at Object.withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:59:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3404:26)
      at withPairs (out/vs/editor/test/browser/controller/cursor.test.js:4101:17)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4126:17)
      at processImmediate (internal/timers.js:461:21)

  4) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns nested in another pair:

      AssertionError [ERR_ASSERTION]: after typing *
      + expected - actual

      -((**)))
      +((**))

      at assertTyping (out/vs/editor/test/browser/controller/cursor.test.js:4107:28)
      at out/vs/editor/test/browser/controller/cursor.test.js:4139:21
      at out/vs/editor/test/browser/controller/cursor.test.js:3405:13
      at Object.withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:59:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3404:26)
      at withPairs (out/vs/editor/test/browser/controller/cursor.test.js:4101:17)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4138:17)
      at processImmediate (internal/timers.js:461:21)

  5) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns multiple cursors:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
+ actual - expected

+ '(**))\n(**)'
- '(**)\n(**)'
       ^
      + expected - actual

      -(**))
      +(**)
       (**)

      at out/vs/editor/test/browser/controller/cursor.test.js:4147:28
      at out/vs/editor/test/browser/controller/cursor.test.js:3405:13
      at Object.withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:59:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3404:26)
      at withPairs (out/vs/editor/test/browser/controller/cursor.test.js:4101:17)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4143:17)
      at processImmediate (internal/timers.js:461:21)

  6) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns longer pair repeating the shorter one:

      AssertionError [ERR_ASSERTION]: after typing {
      + expected - actual

      -{{}}}
      +{{}}

      at assertTyping (out/vs/editor/test/browser/controller/cursor.test.js:4107:28)
      at out/vs/editor/test/browser/controller/cursor.test.js:4162:21
      at out/vs/editor/test/browser/controller/cursor.test.js:3405:13
      at Object.withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:59:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3404:26)
      at withPairs (out/vs/editor/test/browser/controller/cursor.test.js:4101:17)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4161:17)
      at processImmediate (internal/timers.js:461:21)

  7) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns shorter pair was opened several characters before:

      AssertionError [ERR_ASSERTION]: after typing -
      + expected - actual

      -<!---->>
      +<!---->

      at assertTyping (out/vs/editor/test/browser/controller/cursor.test.js:4107:28)
      at out/vs/editor/test/browser/controller/cursor.test.js:4167:21

~~~

#### 16. edit

~~~
{
 "path": "src/vs/editor/common/modes/languageConfiguration.ts",
 "old": "\tpublic readonly autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>;\n\tpublic readonly autoClosingPairsClose: Map<string, StandardAutoClosingPairConditional[]>;\n\n\tconstructor(autoClosingPairs: StandardAutoClosingPairConditional[]) {\n\t\tthis.autoClosingPairsOpen = new Map<string, StandardAutoClosingPairConditional[]>();\n\t\tthis.autoClosingPairsClose = new Map<string, StandardAutoClosingPairConditional[]>();\n\t\tfor (const pair of autoClosingPairs) {\n\t\t\tappendEntry(this.autoClosingPairsOpen, pair.open.charAt(pair.open.length - 1), pair);\n\t\t\tif (pair.close.length === 1) {\n\t\t\t\tappendEntry(this.autoClosingPairsClose, pair.close, pair);\n\t\t\t}\n\t\t}",
 "new": "\t/** Key is the last character of `open` */\n\tpublic readonly autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>;\n\t/** Key is `close`, contains only pairs with a single character `close` */\n\tpublic readonly autoClosingPairsClose: Map<string, StandardAutoClosingPairConditional[]>;\n\t/** Key is the first character of `close`, contains all pairs with a non-empty `close` */\n\tpublic readonly autoClosingPairsCloseByStart: Map<string, StandardAutoClosingPairConditional[]>;\n\n\tconstructor(autoClosingPairs: StandardAutoClosingPairConditional[]) {\n\t\tthis.autoClosingPairsOpen = new Map<string, StandardAutoClosingPairConditional[]>();\n\t\tthis.autoClosingPairsClose = new Map<string, StandardAutoClosingPairConditional[]>();\n\t\tthis.autoClosingPairsCloseByStart = new Map<string, StandardAutoClosingPairConditional[]>();\n\t\tfor (const pair of autoClosingPairs) {\n\t\t\tappendEntry(this.autoClosingPairsOpen, pair.open.charAt(pair.open.length - 1), pair);\n\t\t\tif (pair.close.length === 1) {\n\t\t\t\tappendEntry(this.autoClosingPairsClose, pair.close, pair);\n\t\t\t}\n\t\t\tif (pair.close.length > 0) {\n\t\t\t\tappendEntry(this.autoClosingPairsCloseByStart, pair.close.charAt(0), pair);\n\t\t\t}\n\t\t}"
}
~~~

**Result 16**

~~~
Edited src/vs/editor/common/modes/languageConfiguration.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorCommon.ts",
 "old": "\tpublic readonly autoClosingPairsClose2: Map<string, StandardAutoClosingPairConditional[]>;\n",
 "new": "\tpublic readonly autoClosingPairsClose2: Map<string, StandardAutoClosingPairConditional[]>;\n\tpublic readonly autoClosingPairsCloseByStart: Map<string, StandardAutoClosingPairConditional[]>;\n"
}
~~~

**Result 17**

~~~
Edited src/vs/editor/common/controller/cursorCommon.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorCommon.ts",
 "old": "\t\tthis.autoClosingPairsClose2 = autoClosingPairs.autoClosingPairsClose;\n",
 "new": "\t\tthis.autoClosingPairsClose2 = autoClosingPairs.autoClosingPairsClose;\n\t\tthis.autoClosingPairsCloseByStart = autoClosingPairs.autoClosingPairsCloseByStart;\n"
}
~~~

**Result 18**

~~~
Edited src/vs/editor/common/controller/cursorCommon.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorTypeOperations.ts",
 "old": "\tprivate static _isBeforeClosingBrace(config: CursorConfiguration, autoClosingPair: StandardAutoClosingPairConditional, characterAfter: string) {\n\t\tconst otherAutoClosingPairs = config.autoClosingPairsClose2.get(characterAfter);\n\t\tif (!otherAutoClosingPairs) {\n\t\t\treturn false;\n\t\t}\n\n\t\tconst thisBraceIsSymmetric",
 "new": "\t/**\n\t * Find all the auto closing pairs whose `close` is at the start of `lineAfter`.\n\t */\n\tprivate static _findAutoClosingPairsClosingAt(config: CursorConfiguration, lineAfter: string): StandardAutoClosingPairConditional[] {\n\t\tconst candidates = config.autoClosingPairsCloseByStart.get(lineAfter.charAt(0)) || [];\n\t\treturn candidates.filter(({ close }) => {\n\t\t\tif (!lineAfter.startsWith(close)) {\n\t\t\t\treturn false;\n\t\t\t}\n\t\t\t// A close like `end` must not match the beginning of a longer word like `endpoint`\n\t\t\treturn !(/\\w$/.test(close) && /^\\w/.test(lineAfter.substr(close.length)));\n\t\t});\n\t}\n\n\t/**\n\t * Compute the text to insert after the cursor in order to close `autoClosingPair`.\n\t *\n\t * When typing the last character of `(*`, the pair `(` `)` might have already been auto closed. In that case,\n\t * the text after the cursor already contains the end of `*)`, so only the missing part should be inserted.\n\t */\n\tprivate static _getMissingClose(config: CursorConfiguration, autoClosingPair: StandardAutoClosingPairConditional, lineAfter: string): string {\n\t\tconst { open, close } = autoClosingPair;\n\t\tconst openBeforeTyping = open.substr(0, open.length - 1);\n\n\t\tlet existingCloseLength = 0;\n\t\tfor (const otherPair of this._findAutoClosingPairsClosingAt(config, lineAfter)) {\n\t\t\tif (openBeforeTyping.includes(otherPair.open) && close.endsWith(otherPair.close)) {\n\t\t\t\texistingCloseLength = Math.max(existingCloseLength, otherPair.close.length);\n\t\t\t}\n\t\t}\n\t\treturn close.substr(0, close.length - existingCloseLength);\n\t}\n\n\tprivate static _isBeforeClosingBrace(config: CursorConfiguration, autoClosingPair: StandardAutoClosingPairConditional, lineAfter: string) {\n\t\tconst otherAutoClosingPairs = this._findAutoClosingPairsClosingAt(config, lineAfter);\n\n\t\tconst thisBraceIsSymmetric"
}
~~~

**Result 19**

~~~
Edited src/vs/editor/common/controller/cursorTypeOperations.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorTypeOperations.ts",
 "old": "\t\t\t\tconst isBeforeCloseBrace = TypeOperations._isBeforeClosingBrace(config, autoClosingPair, characterAfter);",
 "new": "\t\t\t\tconst isBeforeCloseBrace = TypeOperations._isBeforeClosingBrace(config, autoClosingPair, lineText.substr(position.column - 1));"
}
~~~

**Result 20**

~~~
Edited src/vs/editor/common/controller/cursorTypeOperations.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorTypeOperations.ts",
 "old": "\t\t\tcommands[i] = new TypeWithAutoClosingCommand(selection, ch, insertOpenCharacter, autoClosingPair.close);",
 "new": "\t\t\tconst position = selection.getPosition();\n\t\t\tconst lineAfter = model.getLineContent(position.lineNumber).substr(position.column - 1);\n\t\t\tcommands[i] = new TypeWithAutoClosingCommand(selection, ch, insertOpenCharacter, this._getMissingClose(config, autoClosingPair, lineAfter));"
}
~~~

**Result 21**

~~~
Edited src/vs/editor/common/controller/cursorTypeOperations.ts (1 replacement(s)).
~~~

#### 22. bash

~~~
{
 "command": "node --max_old_space_size=6000 node_modules/.bin/gulp compile-client 2>&1 | grep -i \"error\\|Finished\"; for t in src/vs/editor/test/browser/controller/cursor.test.ts src/vs/editor/contrib/wordOperations/test/wordOperations.test.ts src/vs/editor/test/common/modes/supports/characterPair.test.ts src/vs/editor/test/common/modes/languageConfiguration.test.ts src/vs/editor/contrib/snippet/test/snippetController2.test.ts; do yarn -s mocha --run $t 2>&1 | grep -v \"✓\" | grep -A60 \"passing\"; done; node_modules/.bin/eslint src/vs/editor/common/controller/cursor*.ts src/vs/editor/common/modes/languageConfiguration.ts src/vs/editor/test/browser/controller/cursor.test.ts | tail; git status --short",
 "timeout_s": 1500
}
~~~

**Result 22**

~~~
exit code 0, 244.4s
[16:56:24] Finished clean-out after 551 ms
[17:00:04] Finished compilation with 0 errors after 215631 ms
[17:00:04] Finished compile-client after 220028 ms
[17:00:04] Finished 'compile-client' after 3.67 min
  228 passing (1s)
  2 failing

  1) autoClosingPairs configurable open parens:

      AssertionError [ERR_ASSERTION]: does not auto close @ (6, 14)
      + expected - actual

      -var f = /** 3() */3;
      +var f = /** 3( */3;

      at assertType (out/vs/editor/test/browser/controller/cursor.test.js:3713:20)
      at out/vs/editor/test/browser/controller/cursor.test.js:3899:29
      at out/vs/editor/test/browser/controller/cursor.test.js:3405:13
      at Object.withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:59:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3404:26)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:3864:13)
      at processImmediate (internal/timers.js:461:21)

  2) autoClosingPairs quote:

      AssertionError [ERR_ASSERTION]: does not auto close @ (1, 5)
      + expected - actual

      -var ''a = [];
      +var 'a = [];

      at assertType (out/vs/editor/test/browser/controller/cursor.test.js:3713:20)
      at out/vs/editor/test/browser/controller/cursor.test.js:4065:29
      at out/vs/editor/test/browser/controller/cursor.test.js:3405:13
      at Object.withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:59:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3404:26)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4030:13)
      at processImmediate (internal/timers.js:461:21)



  43 passing (128ms)

  14 passing (8ms)

  11 passing (6ms)

  27 passing (108ms)

  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-no-unexternalized-strings' was not found    code-no-unexternalized-strings
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering
  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns

✖ 84 problems (84 errors, 0 warnings)

 M package.json
 M src/vs/editor/common/controller/cursorCommon.ts
 M src/vs/editor/common/controller/cursorTypeOperations.ts
 M src/vs/editor/common/modes/languageConfiguration.ts
 M src/vs/editor/test/browser/controller/cursor.test.ts
 M yarn.lock

~~~

**Solver note**

~~~
The real cause is the `configurable open parens` failure, since a close like ` */` begins with whitespace and `autoCloseBefore` should govern that. The `quote` failure looks like a side effect of the first test aborting before cleanup, so I'm keeping whitespace out of the closing-brace check.


~~~

#### 23. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorTypeOperations.ts",
 "old": "\t\tconst otherAutoClosingPairs = this._findAutoClosingPairsClosingAt(config, lineAfter);\n\n\t\tconst thisBraceIsSymmetric",
 "new": "\t\tif (/^\\s/.test(lineAfter)) {\n\t\t\t// A close like ` */` begins with whitespace, but it is up to `autoCloseBefore` to allow auto closing before whitespace\n\t\t\treturn false;\n\t\t}\n\n\t\tconst otherAutoClosingPairs = this._findAutoClosingPairsClosingAt(config, lineAfter);\n\t\tconst thisBraceIsSymmetric"
}
~~~

**Result 23**

~~~
Edited src/vs/editor/common/controller/cursorTypeOperations.ts (1 replacement(s)).
~~~

#### 24. bash

~~~
{
 "command": "node --max_old_space_size=6000 node_modules/.bin/gulp compile-client 2>&1 | grep -i \"error\\|Finished\"; yarn -s mocha --run src/vs/editor/test/browser/controller/cursor.test.ts 2>&1 | grep -A60 \"passing\"; yarn -s mocha --runGlob \"vs/editor/**/*.test.js\" 2>&1 | grep -A60 \" passing\" | head -80; node_modules/.bin/eslint --rulesdir build/lib/eslint src/vs/editor/common/controller/cursor*.ts src/vs/editor/common/modes/languageConfiguration.ts src/vs/editor/test/browser/controller/cursor.test.ts | tail; rm -rf out; git status --short; git diff -- src/vs/editor/common",
 "timeout_s": 1800
}
~~~

**Result 24**

~~~
exit code 0, 345.0s
[17:00:41] Finished clean-out after 399 ms
[17:05:53] Finished compilation with 0 errors after 307510 ms
[17:05:53] Finished compile-client after 311893 ms
[17:05:53] Finished 'compile-client' after 5.2 min
  230 passing (3s)

  1991 passing (10s)
  8 failing

  1) SuggestController postfix completion reports incorrect position #86984:
     TypeError: Cannot read property 'toggle' of undefined
      at Sash.onOrthogonalStartSashEnablementChange (out/vs/base/browser/ui/sash/sash.js:285:31)
      at Sash.set orthogonalStartSash [as orthogonalStartSash] (out/vs/base/browser/ui/sash/sash.js:105:22)
      at new Sash (out/vs/base/browser/ui/sash/sash.js:72:38)
      at new ResizableHTMLElement (out/vs/editor/contrib/suggest/resizable.js:20:30)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:81:28)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:88:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:59:31)
      at out/vs/editor/contrib/suggest/suggestController.js:83:59
      at IdleValue._executor (out/vs/base/common/async.js:673:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:690:22)
      at out/vs/editor/contrib/suggest/suggestController.js:151:29
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel.trigger (out/vs/editor/contrib/suggest/suggestModel.js:310:32)
      at SuggestController.triggerSuggest (out/vs/editor/contrib/suggest/suggestController.js:347:28)
      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:62:24)
      at processImmediate (internal/timers.js:461:21)

  2) SuggestController use additionalTextEdits sync when possible:
     TypeError: Cannot read property 'toggle' of undefined
      at Sash.onOrthogonalStartSashEnablementChange (out/vs/base/browser/ui/sash/sash.js:285:31)
      at Sash.set orthogonalStartSash [as orthogonalStartSash] (out/vs/base/browser/ui/sash/sash.js:105:22)
      at new Sash (out/vs/base/browser/ui/sash/sash.js:72:38)
      at new ResizableHTMLElement (out/vs/editor/contrib/suggest/resizable.js:20:30)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:81:28)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:88:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:59:31)
      at out/vs/editor/contrib/suggest/suggestController.js:83:59
      at IdleValue._executor (out/vs/base/common/async.js:673:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:690:22)
      at out/vs/editor/contrib/suggest/suggestController.js:151:29
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel.trigger (out/vs/editor/contrib/suggest/suggestModel.js:310:32)
      at SuggestController.triggerSuggest (out/vs/editor/contrib/suggest/suggestController.js:347:28)
      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:94:24)
      at processImmediate (internal/timers.js:461:21)

  3) SuggestController resolve additionalTextEdits async when needed:
     TypeError: Cannot read property 'toggle' of undefined
      at Sash.onOrthogonalStartSashEnablementChange (out/vs/base/browser/ui/sash/sash.js:285:31)
      at Sash.set orthogonalStartSash [as orthogonalStartSash] (out/vs/base/browser/ui/sash/sash.js:105:22)
      at new Sash (out/vs/base/browser/ui/sash/sash.js:72:38)
      at new ResizableHTMLElement (out/vs/editor/contrib/suggest/resizable.js:20:30)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:81:28)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:88:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:59:31)
      at out/vs/editor/contrib/suggest/suggestController.js:83:59
      at IdleValue._executor (out/vs/base/common/async.js:673:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:690:22)
      at out/vs/editor/contrib/suggest/suggestController.js:151:29
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel.trigger (out/vs/editor/contrib/suggest/suggestModel.js:310:32)
      at SuggestController.triggerSuggest (out/vs/editor/contrib/suggest/suggestController.js:347:28)
      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:131:24)
      at processImmediate (internal/timers.js:461:21)

  4) SuggestController resolve additionalTextEdits async when needed (typing):
 M package.json
 M src/vs/editor/common/controller/cursorCommon.ts
 M src/vs/editor/common/controller/cursorTypeOperations.ts
 M src/vs/editor/common/modes/languageConfiguration.ts
 M src/vs/editor/test/browser/controller/cursor.test.ts
 M yarn.lock
diff --git a/src/vs/editor/common/controller/cursorCommon.ts b/src/vs/editor/common/controller/cursorCommon.ts
index 92d36e239a..48a6d307d9 100644
--- a/src/vs/editor/common/controller/cursorCommon.ts
+++ b/src/vs/editor/common/controller/cursorCommon.ts
@@ -77,6 +77,7 @@ export class CursorConfiguration {
    public readonly autoIndent: EditorAutoIndentStrategy;
    public readonly autoClosingPairsOpen2: Map<string, StandardAutoClosingPairConditional[]>;
    public readonly autoClosingPairsClose2: Map<string, StandardAutoClosingPairConditional[]>;
+	public readonly autoClosingPairsCloseByStart: Map<string, StandardAutoClosingPairConditional[]>;
    public readonly surroundingPairs: CharacterMap;
    public readonly shouldAutoCloseBefore: { quote: (ch: string) => boolean, bracket: (ch: string) => boolean };

@@ -139,6 +140,7 @@ export class CursorConfiguration {
        const autoClosingPairs = LanguageConfigurationRegistry.getAutoClosingPairs(languageIdentifier.id);
        this.autoClosingPairsOpen2 = autoClosingPairs.autoClosingPairsOpen;
        this.autoClosingPairsClose2 = autoClosingPairs.autoClosingPairsClose;
+		this.autoClosingPairsCloseByStart = autoClosingPairs.autoClosingPairsCloseByStart;

        let surroundingPairs = CursorConfiguration._getSurroundingPairs(languageIdentifier);
        if (surroundingPairs) {
diff --git a/src/vs/editor/common/controller/cursorTypeOperations.ts b/src/vs/editor/common/controller/cursorTypeOperations.ts
index cf538a8338..b508ba8aad 100644
--- a/src/vs/editor/common/controller/cursorTypeOperations.ts
+++ b/src/vs/editor/common/controller/cursorTypeOperations.ts
@@ -503,12 +503,46 @@ export class TypeOperations {
        return (open.indexOf(close) >= 0 || close.indexOf(open) >= 0);
    }

-	private static _isBeforeClosingBrace(config: CursorConfiguration, autoClosingPair: StandardAutoClosingPairConditional, characterAfter: string) {
-		const otherAutoClosingPairs = config.autoClosingPairsClose2.get(characterAfter);
-		if (!otherAutoClosingPairs) {
+	/**
+	 * Find all the auto closing pairs whose `close` is at the start of `lineAfter`.
+	 */
+	private static _findAutoClosingPairsClosingAt(config: CursorConfiguration, lineAfter: string): StandardAutoClosingPairConditional[] {
+		const candidates = config.autoClosingPairsCloseByStart.get(lineAfter.charAt(0)) || [];
+		return candidates.filter(({ close }) => {
+			if (!lineAfter.startsWith(close)) {
+				return false;
+			}
+			// A close like `end` must not match the beginning of a longer word like `endpoint`
+			return !(/\w$/.test(close) && /^\w/.test(lineAfter.substr(close.length)));
+		});
+	}
+
+	/**
+	 * Compute the text to insert after the cursor in order to close `autoClosingPair`.
+	 *
+	 * When typing the last character of `(*`, the pair `(` `)` might have already been auto closed. In that case,
+	 * the text after the cursor already contains the end of `*)`, so only the missing part should be inserted.
+	 */
+	private static _getMissingClose(config: CursorConfiguration, autoClosingPair: StandardAutoClosingPairConditional, lineAfter: string): string {
+		const { open, close } = autoClosingPair;
+		const openBeforeTyping = open.substr(0, open.length - 1);
+
+		let existingCloseLength = 0;
+		for (const otherPair of this._findAutoClosingPairsClosingAt(config, lineAfter)) {
+			if (openBeforeTyping.includes(otherPair.open) && close.endsWith(otherPair.close)) {
+				existingCloseLength = Math.max(existingCloseLength, otherPair.close.length);
+			}
+		}
+		return close.substr(0, close.length - existingCloseLength);
+	}
+
+	private static _isBeforeClosingBrace(config: CursorConfiguration, autoClosingPair: StandardAutoClosingPairConditional, lineAfter: string) {
+		if (/^\s/.test(lineAfter)) {
+			// A close like ` */` begins with whitespace, but it is up to `autoCloseBefore` to allow auto closing before whitespace
            return false;
        }

+		const otherAutoClosingPairs = this._findAutoClosingPairsClosingAt(config, lineAfter);
        const thisBraceIsSymmetric = TypeOperations._autoClosingPairIsSymmetric(autoClosingPair);
        for (const otherAutoClosingPair of otherAutoClosingPairs) {
            const otherBraceIsSymmetric = TypeOperations._autoClosingPairIsSymmetric(otherAutoClosingPair);
@@ -574,7 +608,7 @@ export class TypeOperations {
            // Only consider auto closing the pair if a space follows or if another autoclosed pair follows
            if (lineText.length > position.column - 1) {
                const characterAfter = lineText.charAt(position.column - 1);
-				const isBeforeCloseBrace = TypeOperations._isBeforeClosingBrace(config, autoClosingPair, characterAfter);
+				const isBeforeCloseBrace = TypeOperations._isBeforeClosingBrace(config, autoClosingPair, lineText.substr(position.column - 1));

                if (!isBeforeCloseBrace && !shouldAutoCloseBefore(characterAfter)) {
                    return null;
@@ -619,7 +653,9 @@ export class TypeOperations {
        let commands: ICommand[] = [];
        for (let i = 0, len = selections.length; i < len; i++) {
            const selection = selections[i];
-			commands[i] = new TypeWithAutoClosingCommand(selection, ch, insertOpenCharacter, autoClosingPair.close);
+			const position = selection.getPosition();
+			const lineAfter = model.getLineContent(position.lineNumber).substr(position.column - 1);
+			commands[i] = new TypeWithAutoClosingCommand(selection, ch, insertOpenCharacter, this._getMissingClose(config, autoClosingPair, lineAfter));
        }
        return new EditOperationResult(EditOperationType.Typing, commands, {
            shouldPushStackElementBefore: true,
diff --git a/src/vs/editor/common/modes/languageConfiguration.ts b/src/vs/editor/common/modes/languageConfiguration.ts
index 295fbdc01d..cf865cf7e3 100644
--- a/src/vs/editor/common/modes/languageConfiguration.ts
+++ b/src/vs/editor/common/modes/languageConfiguration.ts
@@ -295,17 +295,25 @@ export class StandardAutoClosingPairConditional {
  */
 export class AutoClosingPairs {

+	/** Key is the last character of `open` */
    public readonly autoClosingPairsOpen: Map<string, StandardAutoClosingPairConditional[]>;
+	/** Key is `close`, contains only pairs with a single character `close` */
    public readonly autoClosingPairsClose: Map<string, StandardAutoClosingPairConditional[]>;
+	/** Key is the first character of `close`, contains all pairs with a non-empty `close` */
+	public readonly autoClosingPairsCloseByStart: Map<string, StandardAutoClosingPairConditional[]>;

    constructor(autoClosingPairs: StandardAutoClosingPairConditional[]) {
        this.autoClosingPairsOpen = new Map<string, StandardAutoClosingPairConditional[]>();
        this.autoClosingPairsClose = new Map<string, StandardAutoClosingPairConditional[]>();
+		this.autoClosingPairsCloseByStart = new Map<string, StandardAutoClosingPairConditional[]>();
        for (const pair of autoClosingPairs) {
            appendEntry(this.autoClosingPairsOpen, pair.open.charAt(pair.open.length - 1), pair);
            if (pair.close.length === 1) {
                appendEntry(this.autoClosingPairsClose, pair.close, pair);
            }
+			if (pair.close.length > 0) {
+				appendEntry(this.autoClosingPairsCloseByStart, pair.close.charAt(0), pair);
+			}
        }
    }
 }

~~~

**Assistant**

~~~
Eight failures in the wider editor run were cut off in that output, so I'll check what each one is, with and without my change, using a fast transpile.
~~~

#### 25. bash

~~~
{
 "command": "cat > /tmp/t.js <<'E'\nconst ts=require('/testbed/node_modules/typescript'),fs=require('fs'),p=require('path');\nconst co=ts.convertCompilerOptionsFromJson(Object.assign({},ts.readConfigFile('src/tsconfig.base.json',f=>fs.readFileSync(f,'utf8')).config.compilerOptions,{target:'es2017',preserveConstEnums:true}),'src').options;\n(function w(d){for(const e of fs.readdirSync(d,{withFileTypes:true})){const s=p.join(d,e.name),o='out'+s.slice(3);if(e.isDirectory()){fs.mkdirSync(o,{recursive:true});w(s)}else if(/\\.d\\.ts$/.test(s));else if(/\\.tsx?$/.test(s))fs.writeFileSync(o.replace(/\\.tsx?$/,'.js'),ts.transpileModule(fs.readFileSync(s,'utf8'),{compilerOptions:co,fileName:s}).outputText);else fs.copyFileSync(s,o)}})('src');\nE\nrun(){ yarn -s mocha --runGlob \"vs/editor/**/*.test.js\" > /tmp/$1.log 2>&1; grep -E \"passing|failing\" /tmp/$1.log; sed -n '/ failing/,$p' /tmp/$1.log | grep -E \"^  [0-9]+\\) |^ +[A-Za-z]*Error\"; }\nmkdir -p out && node /tmp/t.js && echo \"== with change\" && run a\nfor f in controller/cursorCommon controller/cursorTypeOperations modes/languageConfiguration; do git show HEAD:src/vs/editor/common/$f.ts > /tmp/x.ts; node -e '\nconst ts=require(\"/testbed/node_modules/typescript\"),fs=require(\"fs\");fs.writeFileSync(process.argv[1],ts.transpileModule(fs.readFileSync(\"/tmp/x.ts\",\"utf8\"),{compilerOptions:{target:\"es2017\",module:\"amd\",experimentalDecorators:true,preserveConstEnums:true}}).outputText)' out/vs/editor/common/$f.js; done\necho \"== without change\"; run b\nrm -rf out /tmp/t.js /tmp/x.ts /tmp/a.log /tmp/b.log; git status --short",
 "timeout_s": 900
}
~~~

**Result 25**

~~~
exit code 0, 143.4s
== with change
  1991 passing (8s)
  8 failing
  1) SuggestController postfix completion reports incorrect position #86984:
     TypeError: Cannot read property 'toggle' of undefined
  2) SuggestController use additionalTextEdits sync when possible:
     TypeError: Cannot read property 'toggle' of undefined
  3) SuggestController resolve additionalTextEdits async when needed:
     TypeError: Cannot read property 'toggle' of undefined
  4) SuggestController resolve additionalTextEdits async when needed (typing):
     TypeError: Cannot read property 'toggle' of undefined
  5) SuggestController resolve additionalTextEdits async when needed (simple conflict):
     TypeError: Cannot read property 'toggle' of undefined
  6) SuggestController resolve additionalTextEdits async when needed (conflict):
     TypeError: Cannot read property 'toggle' of undefined
  7) SuggestController resolve additionalTextEdits async when needed (cancel):
     TypeError: Cannot read property 'toggle' of undefined
  8) Errors should not have unexpected errors in tests:
      AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:
== without change
  1982 passing (7s)
  17 failing
  1) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns only adds what is missing from the longer close:
      AssertionError [ERR_ASSERTION]: after typing *
  2) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns does not depend on the order of the pairs:
      AssertionError [ERR_ASSERTION]: after typing *
  3) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns works with autoClosingBrackets: beforeWhitespace:
      AssertionError [ERR_ASSERTION]: after typing *
  4) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns nested in another pair:
      AssertionError [ERR_ASSERTION]: after typing *
  5) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns multiple cursors:
      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
  6) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns longer pair repeating the shorter one:
      AssertionError [ERR_ASSERTION]: after typing {
  7) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns shorter pair was opened several characters before:
      AssertionError [ERR_ASSERTION]: after typing -
  8) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns shorter pair is multi-character:
      AssertionError [ERR_ASSERTION]: after typing @
  9) autoClosingPairs issue #72177: multi-character autoclose with conflicting patterns multi-character word close must match a whole word:
      AssertionError [ERR_ASSERTION]: after typing (
  10) SuggestController postfix completion reports incorrect position #86984:
     TypeError: Cannot read property 'toggle' of undefined
  11) SuggestController use additionalTextEdits sync when possible:
     TypeError: Cannot read property 'toggle' of undefined
  12) SuggestController resolve additionalTextEdits async when needed:
     TypeError: Cannot read property 'toggle' of undefined
  13) SuggestController resolve additionalTextEdits async when needed (typing):
     TypeError: Cannot read property 'toggle' of undefined
  14) SuggestController resolve additionalTextEdits async when needed (simple conflict):
     TypeError: Cannot read property 'toggle' of undefined
  15) SuggestController resolve additionalTextEdits async when needed (conflict):
     TypeError: Cannot read property 'toggle' of undefined
  16) SuggestController resolve additionalTextEdits async when needed (cancel):
     TypeError: Cannot read property 'toggle' of undefined
  17) Errors should not have unexpected errors in tests:
      AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:
 M package.json
 M src/vs/editor/common/controller/cursorCommon.ts
 M src/vs/editor/common/controller/cursorTypeOperations.ts
 M src/vs/editor/common/modes/languageConfiguration.ts
 M src/vs/editor/test/browser/controller/cursor.test.ts
 M yarn.lock

~~~

**Assistant**

~~~
With the issue's configuration, typing `(` gives `()` and then `*` now gives `(**)` instead of `(**))`.

**The fix** (mainly in `cursorTypeOperations.ts`)
- **Only the missing part is inserted.** When you finish a longer opener like `(*`, the editor checks whether a shorter pair opened inside it has already put its close after the cursor. If so, it adds only what's missing. If the `)` isn't there, you get the whole `*)`.
- **It works for any overlapping pairs.** This includes `{`/`{{`, `<`/`<!--` and `<@`/`<@@`, in any order in the config. Each cursor is handled separately.
- **Multi-character closes now count as a closing bracket after the cursor.** Before, only single-character closes did, so typing the second `@` in `<@|@>` (cursor at `|`) would not auto close. Two limits apply:
  - A word close such as `end` doesn't match inside `endpoint`.
  - `autoCloseBefore` still decides what happens before whitespace.

This needed one extra internal lookup in `languageConfiguration.ts` and `cursorCommon.ts`. No public types changed, so the `.d.ts` files are untouched.

**Tests:** I added 12 cases to `cursor.test.ts`; 9 failed before the fix, and all 230 tests in that file now pass. The full client compile has no errors. In the wider editor suite, 8 tests fail with or without my change: 7 `SuggestController` tests and the "unexpected errors" check. I couldn't get a clean lint result because the project's custom ESLint rules didn't load on the first try, and the second run printed nothing I could confirm.

**Not changed**
- **Typing over a multi-character close:** typing `*)` yourself in front of an auto-inserted `*)` still adds a second one.
- **Shorter close not at the end of the longer one:** if a language pairs `[` with `]` and also `<![CDATA[` with `]]>`, you still get an extra `]`. Fixing that would mean replacing text after the cursor, not just adding to it.
~~~

Session completed.
