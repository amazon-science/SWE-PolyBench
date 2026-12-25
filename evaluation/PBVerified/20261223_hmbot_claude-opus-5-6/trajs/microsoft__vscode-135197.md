# microsoft__vscode-135197

Local evaluation result: resolved.

Submitted patch SHA-256: `d8d60dbb9ce3645f8352a4fc58c05642b76ad8df61825cb73c640cb6c7e2a99e`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -n "utoClos\|isQuote\|_isAutoClosing" -r src/vs/editor/common/controller/*.ts; grep -n "autoClos\|issue #.*quote\|All of the\|backtick" -i src/vs/editor/test/browser/controller/cursor.test.ts; ls out 2>/dev/null | head; cat package.json | head -40; ls scripts test
~~~

#### 2. bash

~~~
cd /testbed; cat src/vs/editor/common/controller/cursorTypeOperations.ts | sed -n 420,900p; grep -rn '`' extensions/*/language-configuration.json extensions/*/*configuration*.json | sort -u; cat src/vs/editor/common/modes/supports/characterPair.ts
~~~

**Result 1**

~~~
exit code 0, 1.5s
a993ada9300 Merge pull request #103738 from jeanp413:fix-feedback-widget-position
39e0f728feb typo ref #135913
f8fe350a572 Fix #135913
src/vs/editor/common/controller/cursor.ts:12:import { TypeOperations, TypeWithAutoClosingCommand } from 'vs/editor/common/controller/cursorTypeOperations';
src/vs/editor/common/controller/cursor.ts:56:class AutoClosedAction {
src/vs/editor/common/controller/cursor.ts:58:	public static getAllAutoClosedCharacters(autoClosedActions: AutoClosedAction[]): Range[] {
src/vs/editor/common/controller/cursor.ts:59:		let autoClosedCharacters: Range[] = [];
src/vs/editor/common/controller/cursor.ts:60:		for (const autoClosedAction of autoClosedActions) {
src/vs/editor/common/controller/cursor.ts:61:			autoClosedCharacters = autoClosedCharacters.concat(autoClosedAction.getAutoClosedCharactersRanges());
src/vs/editor/common/controller/cursor.ts:63:		return autoClosedCharacters;
src/vs/editor/common/controller/cursor.ts:68:	private _autoClosedCharactersDecorations: string[];
src/vs/editor/common/controller/cursor.ts:69:	private _autoClosedEnclosingDecorations: string[];
src/vs/editor/common/controller/cursor.ts:71:	constructor(model: ITextModel, autoClosedCharactersDecorations: string[], autoClosedEnclosingDecorations: string[]) {
src/vs/editor/common/controller/cursor.ts:73:		this._autoClosedCharactersDecorations = autoClosedCharactersDecorations;
src/vs/editor/common/controller/cursor.ts:74:		this._autoClosedEnclosingDecorations = autoClosedEnclosingDecorations;
src/vs/editor/common/controller/cursor.ts:78:		this._autoClosedCharactersDecorations = this._model.deltaDecorations(this._autoClosedCharactersDecorations, []);
src/vs/editor/common/controller/cursor.ts:79:		this._autoClosedEnclosingDecorations = this._model.deltaDecorations(this._autoClosedEnclosingDecorations, []);
src/vs/editor/common/controller/cursor.ts:82:	public getAutoClosedCharactersRanges(): Range[] {
src/vs/editor/common/controller/cursor.ts:84:		for (let i = 0; i < this._autoClosedCharactersDecorations.length; i++) {
src/vs/editor/common/controller/cursor.ts:85:			const decorationRange = this._model.getDecorationRange(this._autoClosedCharactersDecorations[i]);
src/vs/editor/common/controller/cursor.ts:95:		for (let i = 0; i < this._autoClosedEnclosingDecorations.length; i++) {
src/vs/editor/common/controller/cursor.ts:96:			const decorationRange = this._model.getDecorationRange(this._autoClosedEnclosingDecorations[i]);
src/vs/editor/common/controller/cursor.ts:138:	private _autoClosedActions: AutoClosedAction[];
src/vs/editor/common/controller/cursor.ts:155:		this._autoClosedActions = [];
src/vs/editor/common/controller/cursor.ts:161:		this._autoClosedActions = dispose(this._autoClosedActions);
src/vs/editor/common/controller/cursor.ts:189:	private _validateAutoClosedActions(): void {
src/vs/editor/common/controller/cursor.ts:190:		if (this._autoClosedActions.length > 0) {
src/vs/editor/common/controller/cursor.ts:192:			for (let i = 0; i < this._autoClosedActions.length; i++) {
src/vs/editor/common/controller/cursor.ts:193:				const autoClosedAction = this._autoClosedActions[i];
src/vs/editor/common/controller/cursor.ts:194:				if (!autoClosedAction.isValid(selections)) {
src/vs/editor/common/controller/cursor.ts:195:					autoClosedAction.dispose();
src/vs/editor/common/controller/cursor.ts:196:					this._autoClosedActions.splice(i, 1);
src/vs/editor/common/controller/cursor.ts:230:		this._validateAutoClosedActions();
src/vs/editor/common/controller/cursor.ts:361:				this._validateAutoClosedActions();
src/vs/editor/common/controller/cursor.ts:427:	private _pushAutoClosedAction(autoClosedCharactersRanges: Range[], autoClosedEnclosingRanges: Range[]): void {
src/vs/editor/common/controller/cursor.ts:428:		let autoClosedCharactersDeltaDecorations: IModelDeltaDecoration[] = [];
src/vs/editor/common/controller/cursor.ts:429:		let autoClosedEnclosingDeltaDecorations: IModelDeltaDecoration[] = [];
src/vs/editor/common/controller/cursor.ts:431:		for (let i = 0, len = autoClosedCharactersRanges.length; i < len; i++) {
src/vs/editor/common/controller/cursor.ts:432:			autoClosedCharactersDeltaDecorations.push({
src/vs/editor/common/controller/cursor.ts:433:				range: autoClosedCharactersRanges[i],
src/vs/editor/common/controller/cursor.ts:440:			autoClosedEnclosingDeltaDecorations.push({
src/vs/editor/common/controller/cursor.ts:441:				range: autoClosedEnclosingRanges[i],
src/vs/editor/common/controller/cursor.ts:449:		const autoClosedCharactersDecorations = this._model.deltaDecorations([], autoClosedCharactersDeltaDecorations);
src/vs/editor/common/controller/cursor.ts:450:		const autoClosedEnclosingDecorations = this._model.deltaDecorations([], autoClosedEnclosingDeltaDecorations);
src/vs/editor/common/controller/cursor.ts:451:		this._autoClosedActions.push(new AutoClosedAction(this._model, autoClosedCharactersDecorations, autoClosedEnclosingDecorations));
src/vs/editor/common/controller/cursor.ts:471:			let autoClosedCharactersRanges: Range[] = [];
src/vs/editor/common/controller/cursor.ts:472:			let autoClosedEnclosingRanges: Range[] = [];
src/vs/editor/common/controller/cursor.ts:476:				if (command instanceof TypeWithAutoClosingCommand && command.enclosingRange && command.closeCharacterRange) {
src/vs/editor/common/controller/cursor.ts:477:					autoClosedCharactersRanges.push(command.closeCharacterRange);
src/vs/editor/common/controller/cursor.ts:478:					autoClosedEnclosingRanges.push(command.enclosingRange);
src/vs/editor/common/controller/cursor.ts:482:			if (autoClosedCharactersRanges.length > 0) {
src/vs/editor/common/controller/cursor.ts:483:				this._pushAutoClosedAction(autoClosedCharactersRanges, autoClosedEnclosingRanges);
src/vs/editor/common/controller/cursor.ts:535:	private _findAutoClosingPairs(edits: IIdentifiedSingleEditOperation[]): [number, number][] | null {
src/vs/editor/common/controller/cursor.ts:553:			const autoClosingPairsCandidates = this.context.cursorConfig.autoClosingPairs.
...[19762 characters omitted]...
er/cursorTypeOperations.ts:851:		if (!isDoingComposition && this._isAutoClosingOvertype(config, model, selections, autoClosedCharacters, ch)) {
src/vs/editor/common/controller/cursorTypeOperations.ts:852:			return this._runAutoClosingOvertype(prevEditOperationType, config, model, selections, ch);
src/vs/editor/common/controller/cursorTypeOperations.ts:856:			const autoClosingPairClose = this._getAutoClosingPairClose(config, model, selections, ch, true);
src/vs/editor/common/controller/cursorTypeOperations.ts:857:			if (autoClosingPairClose) {
src/vs/editor/common/controller/cursorTypeOperations.ts:858:				return this._runAutoClosingOpenCharType(prevEditOperationType, config, model, selections, ch, true, autoClosingPairClose);
src/vs/editor/common/controller/cursorTypeOperations.ts:944:export class TypeWithAutoClosingCommand extends ReplaceCommandWithOffsetCursorState {
src/vs/editor/common/controller/cursorWordOperations.ts:8:import { EditorAutoClosingEditStrategy, EditorAutoClosingStrategy } from 'vs/editor/common/config/editorOptions';
src/vs/editor/common/controller/cursorWordOperations.ts:16:import { AutoClosingPairs } from 'vs/editor/common/modes/languageConfiguration';
src/vs/editor/common/controller/cursorWordOperations.ts:55:	autoClosingDelete: EditorAutoClosingEditStrategy;
src/vs/editor/common/controller/cursorWordOperations.ts:56:	autoClosingBrackets: EditorAutoClosingStrategy;
src/vs/editor/common/controller/cursorWordOperations.ts:57:	autoClosingQuotes: EditorAutoClosingStrategy;
src/vs/editor/common/controller/cursorWordOperations.ts:58:	autoClosingPairs: AutoClosingPairs;
src/vs/editor/common/controller/cursorWordOperations.ts:59:	autoClosedCharacters: Range[];
src/vs/editor/common/controller/cursorWordOperations.ts:389:		if (DeleteOperations.isAutoClosingPairDelete(ctx.autoClosingDelete, ctx.autoClosingBrackets, ctx.autoClosingQuotes, ctx.autoClosingPairs.autoClosingPairsOpenByEnd, ctx.model, [ctx.selection], ctx.autoClosedCharacters)) {
1280:			autoClosingPairs: [{ open: '(', close: ')' }]
4807:suite('autoClosingPairs', () => {
4809:	class AutoClosingMode extends MockMode {
4811:		private static readonly _id = 'autoClosingMode';
4814:			super(AutoClosingMode._id);
4816:				autoClosingPairs: [
4832:		public setAutocloseEnabledSet(chars: string) {
4834:				autoCloseBefore: chars,
4835:				autoClosingPairs: [
4882:		let mode = new AutoClosingMode();
4897:			let autoClosePositions = [
4907:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4909:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4911:				for (let column = 1; column < autoCloseColumns.length; column++) {
4913:					if (autoCloseColumns[column] === ColumnType.Special1) {
4925:		let mode = new AutoClosingMode();
4939:				autoClosingBrackets: 'beforeWhitespace'
4943:			let autoClosePositions = [
4953:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4955:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4957:				for (let column = 1; column < autoCloseColumns.length; column++) {
4959:					if (autoCloseColumns[column] === ColumnType.Special1) {
4971:		let mode = new AutoClosingMode();
4978:				autoClosingBrackets: 'beforeWhitespace',
4979:				autoClosingQuotes: 'never'
4983:			let autoClosePositions = [
4986:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4988:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4990:				for (let column = 1; column < autoCloseColumns.length; column++) {
4992:					if (autoCloseColumns[column] === ColumnType.Special1) {
5008:				autoClosingBrackets: 'never',
5009:				autoClosingQuotes: 'beforeWhitespace'
5013:			let autoClosePositions = [
5016:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
5018:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
5020:				for (let column = 1; column < autoCloseColumns.length; column++) {
5022:					if (autoCloseColumns[column] === ColumnType.Special1) {
5035:		let mode = new AutoClosingMode();
5036:		mode.setAutocloseEnabledSet('abc');
5050:				autoClosingBrackets: 'languageDefined'
5054:			let autoClosePositions = [
5064:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
5066:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
5068:				for (let column = 1; column < autoCloseColumns.length; column++) {
5070:					if (autoCloseColumns[column] === ColumnType.Special1) {
5082:		let mode = new AutoClosingMode();
5096:				autoClosingBrackets: 'never',
5097:				autoClosingQuotes: 'never'
5101:			let autoClosePositions = [
5111:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
5113:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
5115:				for (let column = 1; column < autoCloseColumns.length; column++) {
5117:					if (autoCloseColumns[column] === ColumnType.Special1) {
5131:		let mode = new AutoClosingMode();
5224:		let mode = new AutoClosingMode();
5239:			let autoClosePositions = [
5249:			for (let i = 0, len = autoClosePositions.length; i < len; i++) {
5251:				const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
5253:				for (let column = 1; column < autoCloseColumns.length; column++) {
5255:					if (autoCloseColumns[column] === ColumnType.Special1) {
5257:					} else if (autoCloseColumns[column] === ColumnType.Special2) {
5268:	test('multi-character autoclose', () => {
5269:		let mode = new AutoClosingMode();
5290:	test('issue #72177: multi-character autoclose with conflicting patterns', () => {
5291:		const languageId = 'autoClosingModeMultiChar';
5292:		class AutoClosingModeMultiChar extends MockMode {
5296:					autoClosingPairs: [
5306:		const mode = new AutoClosingModeMultiChar();
5328:			assert.strictEqual(model.getLineContent(1), '<@@@@>', `autocloses when before multi-character closing brace`);
5330:			assert.strictEqual(model.getLineContent(1), '<@@()@@>', `autocloses when before multi-character closing brace`);
5341:					autoClosingPairs: [
5381:		let mode = new AutoClosingMode();
5393:	test('issue #25658 - Do not auto-close single/double quotes after word characters', () => {
5394:		let mode = new AutoClosingMode();
5460:		let mode = new AutoClosingMode();
5490:		let mode = new AutoClosingMode();
5511:		let mode = new AutoClosingMode();
5535:		let mode = new AutoClosingMode();
5561:		let mode = new AutoClosingMode();
5595:	test('issue #78527 - does not close quote on odd count', () => {
5596:		let mode = new AutoClosingMode();
5623:	test('issue #85983 - editor.autoClosingBrackets: beforeWhitespace is incorrect for Python', () => {
5629:					autoClosingPairs: [
5669:		let mode = new AutoClosingMode();
5690:	test('issue #78833 - Add config to use old brackets/quotes overtyping', () => {
5691:		let mode = new AutoClosingMode();
5699:				autoClosingOvertype: 'always'
5722:		let mode = new AutoClosingMode();
5742:		let mode = new AutoClosingMode();
5764:		let mode = new AutoClosingMode();
5790:		let mode = new AutoClosingMode();
5819:		let mode = new AutoClosingMode();
5844:	test('issue #26820: auto close quotes when not used as accents', () => {
5845:		let mode = new AutoClosingMode();
5912:		let mode = new AutoClosingMode();
5932:		let mode = new AutoClosingMode();
5953:	test('issue #41825: Special handling of quotes in surrounding pairs', () => {
5991:		let mode = new AutoClosingMode();
{
  "name": "code-oss-dev",
  "version": "1.62.0",
  "distro": "084dcc16aa74953bab0548580b3af2b0f2eb1134",
  "author": {
    "name": "Microsoft Corporation"
  },
  "license": "MIT",
  "main": "./out/main",
  "private": true,
  "scripts": {
    "test": "mocha",
    "test-browser": "node test/unit/browser/index.js",
    "preinstall": "node build/npm/preinstall.js",
    "postinstall": "node build/npm/postinstall.js",
    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
    "watch": "npm-run-all -lp watch-client watch-extensions",
    "watchd": "deemon yarn watch",
    "watch-webd": "deemon yarn watch-web",
    "kill-watchd": "deemon --kill yarn watch",
    "kill-watch-webd": "deemon --kill yarn watch-web",
    "restart-watchd": "deemon --restart yarn watch",
    "restart-watch-webd": "deemon --restart yarn watch-web",
    "watch-client": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-client",
    "watch-clientd": "deemon yarn watch-client",
    "kill-watch-clientd": "deemon --kill yarn watch-client",
    "watch-extensions": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-extensions watch-extension-media",
    "watch-extensionsd": "deemon yarn watch-extensions",
    "kill-watch-extensionsd": "deemon --kill yarn watch-extensions",
    "mocha": "mocha test/unit/node/all.js --delay",
    "precommit": "node build/hygiene.js",
    "gulp": "node --max_old_space_size=8192 ./node_modules/gulp/bin/gulp.js",
    "electron": "node build/lib/electron",
    "7z": "7z",
    "update-grammars": "node build/npm/update-all-grammars.js",
    "update-localization-extension": "node build/npm/update-localization-extension.js",
    "smoketest": "cd test/smoke && yarn compile && node test/index.js",
    "smoketest-no-compile": "cd test/smoke && node test/index.js",
    "download-builtin-extensions": "node build/lib/builtInExtensions.js",
    "download-builtin-extensions-cg": "node build/lib/builtInExtensionsCG.js",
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

test:
README.md
automation
cgmanifest.json
integration
leaks
monaco
smoke
unit

~~~

**Result 2**

~~~
exit code 0, 0.3s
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

		if (!config.autoClosingPairs.autoClosingPairsCloseSingleChar.has(ch)) {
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
		return new EditOperationResult(EditOperationType.TypingOther, commands, {
			shouldPushStackElementBefore: shouldPushStackElementBetween(prevEditOperationType, EditOperationType.TypingOther),
			shouldPushStackElementAfter: false
		});
	}

	private static _isBeforeClosingBrace(config: CursorConfiguration, lineAfter: string) {
		// If the start of lineAfter can be interpretted as both a starting or ending brace, default to returning false
		const nextChar = lineAfter.charAt(0);
		const potentialStartingBraces = config.autoClosingPairs.autoClosingPairsOpenByStart.get(nextChar) || [];
		const potentialClosingBraces = config.autoClosingPairs.autoClosingPairsCloseByStart.get(nextChar) || [];

		const isBeforeStartingBrace = potentialStartingBraces.some(x => lineAfter.startsWith(x.open));
		const isBeforeClosingBrace = potentialClosingBraces.some(x => lineAfter.startsWith(x.close));

		return !isBeforeStartingBrace && isBeforeClosingBrace;
	}

	private static _findAutoClosingPairOpen(config: CursorConfiguration, model: ITextModel, positions: Position[], ch: string): StandardAutoClosingPairConditional | null {
		const autoClosingPairCandidates = config.autoClosingPairs.autoClosingPairsOpenByEnd.get(ch);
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

	private static _findSubAutoClosingPairClose(config: CursorConfiguration, autoClosingPair: StandardAutoClosingPairConditional): string {
		if (autoClosingPair.open.length <= 1) {
			return '';
		}
		const lastChar = autoClosingPair.close.charAt(autoClosingPair.close.length - 1);
		// get candidates with the same last character as close
		const subPairCandidates = config.autoClosingPairs.autoClosingPairsCloseByEnd.get(lastChar) || [];
		let subPairMatch: StandardAutoClosingPairConditional | null = null;
		for (const x of subPairCandidates) {
			if (x.open !== autoClosingPair.open && autoClosingPair.open.includes(x.open) && autoClosingPair.close.endsWith(x.close)) {
				if (!subPairMatch || x.open.length > subPairMatch.open.length) {
					subPairMatch = x;
				}
			}
		}
		if (subPairMatch) {
			return subPairMatch.close;
		} else {
			return '';
		}
	}

	private static _getAutoClosingPairClose(config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string, insertOpenCharacter: boolean): string | null {
		const chIsQuote = isQuote(ch);
		const autoCloseConfig = chIsQuote ? config.autoClosingQuotes : config.autoClosingBrackets;
		if (autoCloseConfig === 'never') {
			return null;
		}

		const autoClosingPair = this._findAutoClosingPairOpen(config, model, selections.map(s => s.getPosition()), ch);
		if (!autoClosingPair) {
			return null;
		}

		const subAutoClosingPairClose = this._findSubAutoClosingPairClose(config, autoClosingPair);
		let isSubAutoClosingPairPresent = true;

		const shouldAutoCloseBefore = chIsQuote ? config.shouldAutoCloseBefore.quote : config.shouldAutoCloseBefore.bracket;

		for (let i = 0, len = selections.length; i < len; i++) {
			const selection = selections[i];
			if (
...[10439 characters omitted]...
eak;
				}
			}
			if (!autoIndentFails) {
				return new EditOperationResult(EditOperationType.TypingOther, commands, {
					shouldPushStackElementBefore: true,
					shouldPushStackElementAfter: false,
				});
			}
		}

		if (!isDoingComposition && this._isAutoClosingOvertype(config, model, selections, autoClosedCharacters, ch)) {
			return this._runAutoClosingOvertype(prevEditOperationType, config, model, selections, ch);
		}

		if (!isDoingComposition) {
			const autoClosingPairClose = this._getAutoClosingPairClose(config, model, selections, ch, true);
			if (autoClosingPairClose) {
				return this._runAutoClosingOpenCharType(prevEditOperationType, config, model, selections, ch, true, autoClosingPairClose);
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

		const opType = getTypingOperation(ch, prevEditOperationType);
		return new EditOperationResult(opType, commands, {
			shouldPushStackElementBefore: shouldPushStackElementBetween(prevEditOperationType, opType),
			shouldPushStackElementAfter: false
		});
	}

	public static typeWithoutInterceptors(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ITextModel, selections: Selection[], str: string): EditOperationResult {
		let commands: ICommand[] = [];
		for (let i = 0, len = selections.length; i < len; i++) {
			commands[i] = new ReplaceCommand(selections[i], str);
		}
		const opType = getTypingOperation(str, prevEditOperationType);
		return new EditOperationResult(opType, commands, {
			shouldPushStackElementBefore: shouldPushStackElementBetween(prevEditOperationType, opType),
			shouldPushStackElementAfter: false
		});
	}

	public static lineInsertBefore(config: CursorConfiguration, model: ITextModel | null, selections: Selection[] | null): ICommand[] {
extensions/cpp/language-configuration.json:26:	"wordPattern": "(-?\\d*\\.\\d\\w*)|([^\\`\\~\\!\\@\\#\\%\\^\\&\\*\\(\\)\\-\\=\\+\\[\\{\\]\\}\\\\\\|\\;\\:\\'\\\"\\,\\.\\<\\>\\/\\?\\s]+)",
extensions/dart/language-configuration.json:17:		{ "open": "`", "close": "`", "notIn": ["string", "comment"] },
extensions/dart/language-configuration.json:27:		["`", "`"]
extensions/go/language-configuration.json:15:		{ "open": "`", "close": "`", "notIn": ["string"]},
extensions/go/language-configuration.json:25:		["`", "`"]
extensions/go/language-configuration.json:28:		"increaseIndentPattern": "^.*(\\bcase\\b.*:|\\bdefault\\b:|(\\b(func|if|else|switch|select|for|struct)\\b.*)?{[^}\"'`]*|\\([^)\"'`]*)$",
extensions/handlebars/language-configuration.json:26:	"wordPattern": "(-?\\d*\\.\\d\\w*)|([^\\`\\~\\!\\@\\$\\^\\&\\*\\(\\)\\=\\+\\[\\{\\]\\}\\\\\\|\\;\\:\\'\\\"\\,\\.\\<\\>\\/\\s]+)",
extensions/html/language-configuration.json:35:	"wordPattern": "(-?\\d*\\.\\d\\w*)|([^\\`\\~\\!\\@\\$\\^\\&\\*\\(\\)\\=\\+\\[\\{\\]\\}\\\\\\|\\;\\:\\'\\\"\\,\\.\\<\\>\\/\\s]+)",
extensions/javascript/javascript-language-configuration.json:18:		{ "open": "`", "close": "`", "notIn": ["string", "comment"] },
extensions/javascript/javascript-language-configuration.json:27:		["`", "`"]
extensions/javascript/javascript-language-configuration.json:29:	"autoCloseBefore": ";:.,=}])>` \n\t",
extensions/json/language-configuration.json:16:		{ "open": "`", "close": "`", "notIn": ["string", "comment"] }
extensions/julia/language-configuration.json:15:		["`", "`"],
extensions/julia/language-configuration.json:23:		["`", "`"]
extensions/julia/language-configuration.json:32:		"increaseIndentPattern": "^(\\s*|.*=\\s*|.*@\\w*\\s*)[\\w\\s]*(?:[\"'`][^\"'`]*[\"'`])*[\\w\\s]*\\b(if|while|for|function|macro|(mutable\\s+)?struct|abstract\\s+type|primitive\\s+type|let|quote|try|begin|.*\\)\\s*do|else|elseif|catch|finally)\\b(?!(?:.*\\bend\\b[^\\]]*)|(?:[^\\[]*\\].*)$).*$",
extensions/markdown-basics/language-configuration.json:41:		["`", "`"],
extensions/perl/perl.language-configuration.json:16:		{ "open": "`", "close": "`", "notIn": ["string"] }
extensions/perl/perl.language-configuration.json:24:		["`", "`"]
extensions/perl/perl6.language-configuration.json:16:		{ "open": "`", "close": "`", "notIn": ["string"] }
extensions/perl/perl6.language-configuration.json:24:		["`", "`"]
extensions/php/language-configuration.json:25:		["`", "`"]
extensions/php/language-configuration.json:37:	"wordPattern": "(-?\\d*\\.\\d\\w*)|([^\\-\\`\\~\\!\\@\\#\\%\\^\\&\\*\\(\\)\\=\\+\\[\\{\\]\\}\\\\\\|\\;\\:\\'\\\"\\,\\.\\<\\>\\/\\?\\s]+)",
extensions/python/language-configuration.json:33:		{ "open": "`", "close": "`", "notIn": ["string"] }
extensions/python/language-configuration.json:41:		["`", "`"]
extensions/ruby/language-configuration.json:17:		{ "open": "`", "close": "`", "notIn": ["string"] }
extensions/ruby/language-configuration.json:25:		["`", "`"]
extensions/shellscript/language-configuration.json:16:		{ "open": "`", "close": "`", "notIn": ["string"] }
extensions/shellscript/language-configuration.json:24:		["`", "`"]
extensions/sql/language-configuration.json:25:		["`", "`"]
extensions/swift/language-configuration.json:17:		{ "open": "`", "close": "`", "notIn": ["string"] }
extensions/swift/language-configuration.json:25:		["`", "`"]
extensions/typescript-basics/language-configuration.json:18:		{ "open": "`", "close": "`", "notIn": ["string", "comment"] },
extensions/typescript-basics/language-configuration.json:27:		["`", "`"],
extensions/typescript-basics/language-configuration.json:30:	"autoCloseBefore": ";:.,=}])>` \n\t",
extensions/typescript-language-features/language-configuration.json:18:		{ "open": "`", "close": "`", "notIn": ["string", "comment"] },
extensions/typescript-language-features/language-configuration.json:27:		["`", "`"]
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { IAutoClosingPair, StandardAutoClosingPairConditional, LanguageConfiguration, CharacterPair } from 'vs/editor/common/modes/languageConfiguration';
import { ScopedLineTokens } from 'vs/editor/common/modes/supports';

export class CharacterPairSupport {

	static readonly DEFAULT_AUTOCLOSE_BEFORE_LANGUAGE_DEFINED = ';:.,=}])> \n\t';
	static readonly DEFAULT_AUTOCLOSE_BEFORE_WHITESPACE = ' \n\t';

	private readonly _autoClosingPairs: StandardAutoClosingPairConditional[];
	private readonly _surroundingPairs: IAutoClosingPair[];
	private readonly _autoCloseBefore: string;
	private readonly _colorizedBracketPairs: CharacterPair[];

	constructor(config: LanguageConfiguration) {
		if (config.autoClosingPairs) {
			this._autoClosingPairs = config.autoClosingPairs.map(el => new StandardAutoClosingPairConditional(el));
		} else if (config.brackets) {
			this._autoClosingPairs = config.brackets.map(b => new StandardAutoClosingPairConditional({ open: b[0], close: b[1] }));
		} else {
			this._autoClosingPairs = [];
		}

		if (config.colorizedBracketPairs) {
			this._colorizedBracketPairs = filterValidBrackets(config.colorizedBracketPairs.map(b => [b[0], b[1]]));
		} else if (config.brackets) {
			this._colorizedBracketPairs = filterValidBrackets(config.brackets
				.map((b) => [b[0], b[1]] as [string, string])
				// Many languages set < ... > as bracket pair, even though they also use it as comparison operator.
				// This leads to problems when colorizing this bracket, so we exclude it by default.
				// Languages can still override this by configuring `colorizedBracketPairs`
				// https://github.com/microsoft/vscode/issues/132476
				.filter((p) => !(p[0] === '<' && p[1] === '>')));
		} else {
			this._colorizedBracketPairs = [];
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

	public getColorizedBrackets(): readonly CharacterPair[] {
		return this._colorizedBracketPairs;
	}
}

function filterValidBrackets(bracketPairs: [string, string][]): [string, string][] {
	return bracketPairs.filter(([open, close]) => open !== '' && close !== '');
}

~~~

#### 3. bash

~~~
cd /testbed; git log --oneline -12 -- src/vs/editor/common/controller/cursorTypeOperations.ts; git log --oneline -8 -- src/vs/editor/common/modes/supports/characterPair.ts; git log --oneline -5 -- extensions/javascript/javascript-language-configuration.json extensions/typescript-basics/language-configuration.json; grep -rn "autoCloseBefore\|shouldAutoClosePair\|autoClosingQuotes" src extensions --include=*.ts --include=*.json | head -60
~~~

**Result 3**

~~~
exit code 0, 3.0s
c2a303c6934 Fixes #89888.
e1f0f8f5139 Add override keyword in codebase (#120755)
20f3ece2e09 Handle input on Android Fixes microsoft/vscode#107524 Fixes microsoft/monaco-editor#48 Fixes microsoft/monaco-editor#528 Fixes microsoft/monaco-editor#562 Fixes microsoft/monaco-editor#563 Fixes microsoft/monaco-editor#1538 Fixes microsoft/monaco-editor#2261 Refs microsoft/vscode#107602
b8aa4141d28 Fixes #111128: Do not touch current line's indentation when pressing Enter
5d2ae44c01c Small style changes
d310cba7315 Handle conflicting multi-char auto closing pairs (fixes #72177)
c2dafddbae5 Add splitLines helper  function (#109869)
838eef73713 fix #86929. Range starts at 1.
e8760a5d6c0 Fix capitalization of GitHub org
fc8805df088 Adopt new APIs (for #103454)
56fcba98e9f Fixes #87614: Ignore composition that doesn't do anything
3f593c95a7d Fixes #90016: Allow quotes to surround selection when using the mac US Intl keyboard layout
665020137a9 Incorporates feedback from PR.
e14fb8f7cfd Allows settings to override language contributed bracket pair configurations.
152413e0a8d Fixes #132476 by not colorizing <...> by default.
9f6e7a7e9f6 Implements language configurable colorizedBracketPairs property.
37981d8fd5d Fixes #79430: Bring all auto-closing logic in one place which can now also handle multi-character auto-closing pairs
c109d319fe5 Second pass converting for index based looping to for-of loops
17454d4e888 Organize imports
8087b0a8d8c Remove use strict directives in main vs code ts files (part 2)
d6b2e78477e Fixes #132847 by configuring ${...} as bracket pair.
2e877e280a7 Fix invalid JSON. (#65447)
30fb7804c9c Auto close <> in js/ts
4dff8da77b0 remove comments for more proper json
1655e6eb230 Same specialization for ts
src/vs/editor/common/config/commonEditorConfig.ts:164:		options.autoClosingQuotes = 'never';
src/vs/editor/common/config/editorOptions.ts:421:	autoClosingQuotes?: EditorAutoClosingStrategy;
src/vs/editor/common/config/editorOptions.ts:4120:	autoClosingQuotes,
src/vs/editor/common/config/editorOptions.ts:4312:	autoClosingQuotes: register(new EditorStringEnumOption(
src/vs/editor/common/config/editorOptions.ts:4313:		EditorOption.autoClosingQuotes, 'autoClosingQuotes',
src/vs/editor/common/config/editorOptions.ts:4319:				nls.localize('editor.autoClosingQuotes.languageDefined', "Use language configurations to determine when to autoclose quotes."),
src/vs/editor/common/config/editorOptions.ts:4320:				nls.localize('editor.autoClosingQuotes.beforeWhitespace', "Autoclose quotes only when the cursor is to the left of whitespace."),
src/vs/editor/common/config/editorOptions.ts:4323:			description: nls.localize('autoClosingQuotes', "Controls whether the editor should automatically close quotes after the user adds an opening quote.")
src/vs/editor/common/standalone/standaloneEnums.ts:178:	autoClosingQuotes = 8,
src/vs/editor/common/modes/languageConfiguration.ts:73:	autoCloseBefore?: string;
src/vs/editor/common/modes/supports/characterPair.ts:16:	private readonly _autoCloseBefore: string;
src/vs/editor/common/modes/supports/characterPair.ts:48:		this._autoCloseBefore = typeof config.autoCloseBefore === 'string' ? config.autoCloseBefore : CharacterPairSupport.DEFAULT_AUTOCLOSE_BEFORE_LANGUAGE_DEFINED;
src/vs/editor/common/modes/supports/characterPair.ts:58:		return this._autoCloseBefore;
src/vs/editor/common/modes/supports/characterPair.ts:61:	public static shouldAutoClosePair(autoClosingPair: StandardAutoClosingPairConditional, context: ScopedLineTokens, column: number): boolean {
src/vs/editor/common/modes/languageConfigurationRegistry.ts:283:	public shouldAutoClosePair(autoClosingPair: StandardAutoClosingPairConditional, context: LineTokens, column: number): boolean {
src/vs/editor/common/modes/languageConfigurationRegistry.ts:285:		return CharacterPairSupport.shouldAutoClosePair(autoClosingPair, scopedLineTokens, column - scopedLineTokens.firstCharOffset);
src/vs/editor/common/modes/languageConfigurationRegistry.ts:871:		autoCloseBefore: undefined,
src/vs/editor/common/modes/languageConfigurationRegistry.ts:885:			autoCloseBefore: entry.autoCloseBefore || result.autoCloseBefore,
src/vs/editor/common/controller/cursorTypeOperations.ts:556:		const autoCloseConfig = chIsQuote ? config.autoClosingQuotes : config.autoClosingBrackets;
src/vs/editor/common/controller/cursorTypeOperations.ts:614:			let shouldAutoClosePair = false;
src/vs/editor/common/controller/cursorTypeOperations.ts:616:				shouldAutoClosePair = LanguageConfigurationRegistry.shouldAutoClosePair(autoClosingPair, lineTokens, insertOpenCharacter ? position.column : position.column - 1);
src/vs/editor/common/controller/cursorTypeOperations.ts:621:			if (!shouldAutoClosePair) {
src/vs/editor/common/controller/cursorCommon.ts:55:const autoCloseBeforeWhitespace = (chr: string) => (chr === ' ' || chr === '\t');
src/vs/editor/common/controller/cursorCommon.ts:74:	public readonly autoClosingQuotes: EditorAutoClosingStrategy;
src/vs/editor/common/controller/cursorCommon.ts:94:			|| e.hasChanged(EditorOption.autoClosingQuotes)
src/vs/editor/common/controller/cursorCommon.ts:128:		this.autoClosingQuotes = options.get(EditorOption.autoClosingQuotes);
src/vs/editor/common/controller/cursorCommon.ts:138:			quote: CursorConfiguration._getShouldAutoClose(languageId, this.autoClosingQuotes),
src/vs/editor/common/controller/cursorCommon.ts:181:				return autoCloseBeforeWhitespace;
src/vs/editor/common/controller/cursorCommon.ts:193:			const autoCloseBeforeSet = LanguageConfigurationRegistry.getAutoCloseBeforeSet(languageId);
src/vs/editor/common/controller/cursorCommon.ts:194:			return c => autoCloseBeforeSet.indexOf(c) !== -1;
src/vs/editor/common/controller/cursorDeleteOperations.ts:56:		autoClosingQuotes: EditorAutoClosingStrategy,
src/vs/editor/common/controller/cursorDeleteOperations.ts:62:		if (autoClosingBrackets === 'never' && autoClosingQuotes === 'never') {
src/vs/editor/common/controller/cursorDeleteOperations.ts:89:				if (autoClosingQuotes === 'never') {
src/vs/editor/common/controller/cursorDeleteOperations.ts:145:		if (this.isAutoClosingPairDelete(config.autoClosingDelete, config.autoClosingBrackets, config.autoClosingQuotes, config.autoClosingPairs.autoClosingPairsOpenByEnd, model, selections, autoClosedCharacters)) {
src/vs/editor/common/controller/cursorWordOperations.ts:57:	autoClosingQuotes: EditorAutoClosingStrategy;
src/vs/editor/common/controller/cursorWordOperations.ts:389:		if (DeleteOperations.isAutoClosingPairDelete(ctx.autoClosingDelete, ctx.autoClosingBrackets, ctx.autoClosingQuotes, ctx.autoClosingPairs.autoClosingPairsOpenByEnd, ctx.model, [ctx.selection], ctx.autoClosedCharacters)) {
src/vs/editor/contrib/wordOperations/wordOperations.ts:341:		const autoClosingQuotes = editor.getOption(EditorOption.autoClosingQuotes);
src/vs/editor/contrib/wordOperations/wordOperations.ts:353:				autoClosingQuotes,
src/vs/editor/test/browser/controller/cursor.test.ts:4834:				autoCloseBefore: chars,
src/vs/editor/test/browser/controller/cursor.test.ts:4979:				autoClosingQuotes: 'never'
src/vs/editor/test/browser/controller/cursor.test.ts:5009:				autoClosingQuotes: 'beforeWhitespace'
src/vs/editor/test/browser/controller/cursor.test.ts:5097:				autoClosingQuotes: 'never'
src/vs/editor/test/common/modes/supports/characterPair.test.ts:65:		return CharacterPairSupport.shouldAutoClosePair(autoClosingPair, createFakeScopedLineTokens(line), column);
src/vs/editor/test/common/modes/supports/characterPair.test.ts:68:	test('shouldAutoClosePair in empty line', () => {
src/vs/editor/test/common/modes/supports/characterPair.test.ts:74:	test('shouldAutoClosePair in not interesting line 1', () => {
src/vs/editor/test/common/modes/supports/characterPair.test.ts:80:	test('shouldAutoClosePair in not interesting line 2', () => {
src/vs/editor/test/common/modes/supports/characterPair.test.ts:86:	test('shouldAutoClosePair in interesting line 1', () => {
src/vs/editor/test/common/modes/supports/characterPair.test.ts:98:	test('shouldAutoClosePair in interesting line 2', () => {
src/vs/editor/test/common/modes/supports/characterPair.test.ts:116:	test('shouldAutoClosePair in interesting line 3', () => {
src/vs/monaco.d.ts:3072:		autoClosingQuotes?: EditorAutoClosingStrategy;
src/vs/monaco.d.ts:4109:		autoClosingQuotes = 8,
src/vs/monaco.d.ts:4243:		autoClosingQuotes: IEditorOption<EditorOption.autoClosingQuotes, 'always' | 'languageDefined' | 'beforeWhitespace' | 'never'>;
src/vs/monaco.d.ts:5561:		autoCloseBefore?: string;
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:55:	autoCloseBefore?: string;
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:373:		const autoCloseBefore = (typeof configuration.autoCloseBefore === 'string' ? configuration.autoCloseBefore : undefined);
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:395:			autoCloseBefore,
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:558:		autoCloseBefore: {
src/vs/workbench/contrib/codeEditor/browser/languageConfigurationExtensionPoint.ts:560:			description: nls.localize('schema.autoCloseBefore', 'Defines what characters must be after the cursor in order for bracket or quote autoclosing to occur when using the \'languageDefined\' autoclosing setting. This is typically the set of characters which can not start an expression.'),
extensions/javascript/javascript-language-configuration.json:29:	"autoCloseBefore": ";:.,=}])>` \n\t",
extensions/typescript-basics/language-configuration.json:30:	"autoCloseBefore": ";:.,=}])>` \n\t",

~~~

#### 4. view

~~~
{
 "path": "src/vs/editor/common/controller/cursorTypeOperations.ts",
 "start": 550,
 "end": 700
}
~~~

**Result 4**

~~~
src/vs/editor/common/controller/cursorTypeOperations.ts, lines 550-700 of 1003
550				return '';
551			}
552		}
553
554		private static _getAutoClosingPairClose(config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string, insertOpenCharacter: boolean): string | null {
555			const chIsQuote = isQuote(ch);
556			const autoCloseConfig = chIsQuote ? config.autoClosingQuotes : config.autoClosingBrackets;
557			if (autoCloseConfig === 'never') {
558				return null;
559			}
560
561			const autoClosingPair = this._findAutoClosingPairOpen(config, model, selections.map(s => s.getPosition()), ch);
562			if (!autoClosingPair) {
563				return null;
564			}
565
566			const subAutoClosingPairClose = this._findSubAutoClosingPairClose(config, autoClosingPair);
567			let isSubAutoClosingPairPresent = true;
568
569			const shouldAutoCloseBefore = chIsQuote ? config.shouldAutoCloseBefore.quote : config.shouldAutoCloseBefore.bracket;
570
571			for (let i = 0, len = selections.length; i < len; i++) {
572				const selection = selections[i];
573				if (!selection.isEmpty()) {
574					return null;
575				}
576
577				const position = selection.getPosition();
578				const lineText = model.getLineContent(position.lineNumber);
579				const lineAfter = lineText.substring(position.column - 1);
580
581				if (!lineAfter.startsWith(subAutoClosingPairClose)) {
582					isSubAutoClosingPairPresent = false;
583				}
584
585				// Only consider auto closing the pair if an allowed character follows or if another autoclosed pair closing brace follows
586				if (lineText.length > position.column - 1) {
587					const characterAfter = lineText.charAt(position.column - 1);
588					const isBeforeCloseBrace = TypeOperations._isBeforeClosingBrace(config, lineAfter);
589
590					if (!isBeforeCloseBrace && !shouldAutoCloseBefore(characterAfter)) {
591						return null;
592					}
593				}
594
595				if (!model.isCheapToTokenize(position.lineNumber)) {
596					// Do not force tokenization
597					return null;
598				}
599
600				// Do not auto-close ' or " after a word character
601				if (autoClosingPair.open.length === 1 && chIsQuote && autoCloseConfig !== 'always') {
602					const wordSeparators = getMapForWordSeparators(config.wordSeparators);
603					if (insertOpenCharacter && position.column > 1 && wordSeparators.get(lineText.charCodeAt(position.column - 2)) === WordCharacterClass.Regular) {
604						return null;
605					}
606					if (!insertOpenCharacter && position.column > 2 && wordSeparators.get(lineText.charCodeAt(position.column - 3)) === WordCharacterClass.Regular) {
607						return null;
608					}
609				}
610
611				model.forceTokenization(position.lineNumber);
612				const lineTokens = model.getLineTokens(position.lineNumber);
613
614				let shouldAutoClosePair = false;
615				try {
616					shouldAutoClosePair = LanguageConfigurationRegistry.shouldAutoClosePair(autoClosingPair, lineTokens, insertOpenCharacter ? position.column : position.column - 1);
617				} catch (e) {
618					onUnexpectedError(e);
619				}
620
621				if (!shouldAutoClosePair) {
622					return null;
623				}
624			}
625
626			if (isSubAutoClosingPairPresent) {
627				return autoClosingPair.close.substring(0, autoClosingPair.close.length - subAutoClosingPairClose.length);
628			} else {
629				return autoClosingPair.close;
630			}
631		}
632
633		private static _runAutoClosingOpenCharType(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string, insertOpenCharacter: boolean, autoClosingPairClose: string): EditOperationResult {
634			let commands: ICommand[] = [];
635			for (let i = 0, len = selections.length; i < len; i++) {
636				const selection = selections[i];
637				commands[i] = new TypeWithAutoClosingCommand(selection, ch, insertOpenCharacter, autoClosingPairClose);
638			}
639			return new EditOperationResult(EditOperationType.TypingOther, commands, {
640				shouldPushStackElementBefore: true,
641				shouldPushStackElementAfter: false
642			});
643		}
644
645		private static _shouldSurroundChar(config: CursorConfiguration, ch: string): boolean {
646			if (isQuote(ch)) {
647				return (config.autoSurround === 'quotes' || config.autoSurround === 'languageDefined');
648			} else {
649				// Character is a bracket
650				return (config.autoSurround === 'brackets' || config.autoSurround === 'languageDefined');
651			}
652		}
653
654		private static _isSurroundSelectionType(config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string): boolean {
655			if (!TypeOperations._shouldSurroundChar(config, ch) || !config.surroundingPairs.hasOwnProperty(ch)) {
656				return false;
657			}
658
659			const isTypingAQuoteCharacter = isQuote(ch);
660
661			for (let i = 0, len = selections.length; i < len; i++) {
662				const selection = selections[i];
663
664				if (selection.isEmpty()) {
665					return false;
666				}
667
668				let selectionContainsOnlyWhitespace = true;
669
670				for (let lineNumber = selection.startLineNumber; lineNumber <= selection.endLineNumber; lineNumber++) {
671					const lineText = model.getLineContent(lineNumber);
672					const startIndex = (lineNumber === selection.startLineNumber ? selection.startColumn - 1 : 0);
673					const endIndex = (lineNumber === selection.endLineNumber ? selection.endColumn - 1 : lineText.length);
674					const selectedText = lineText.substring(startIndex, endIndex);
675					if (/[^ \t]/.test(selectedText)) {
676						// this selected text contains something other than whitespace
677						selectionContainsOnlyWhitespace = false;
678						break;
679					}
680				}
681
682				if (selectionContainsOnlyWhitespace) {
683					return false;
684				}
685
686				if (isTypingAQuoteCharacter && selection.startLineNumber === selection.endLineNumber && selection.startColumn + 1 === selection.endColumn) {
687					const selectionText = model.getValueInRange(selection);
688					if (isQuote(selectionText)) {
689						// Typing a quote character on top of another quote character
690						// => disable surround selection type
691						return false;
692					}
693				}
694			}
695
696			return true;
697		}
698
699		private static _runSurroundSelectionType(prevEditOperationType: EditOperationType, config: CursorConfiguration, model: ITextModel, selections: Selection[], ch: string): EditOperationResult {
700			let commands: ICommand[] = [];
~~~

#### 5. view

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "start": 4800,
 "end": 5080
}
~~~

**Result 5**

~~~
src/vs/editor/test/browser/controller/cursor.test.ts, lines 4800-5080 of 6396
4800				viewModel.type('}', 'keyboard');
4801				assert.deepStrictEqual(model.getLineContent(2), '}');
4802			});
4803			mode.dispose();
4804		});
4805	});
4806
4807	suite('autoClosingPairs', () => {
4808
4809		class AutoClosingMode extends MockMode {
4810
4811			private static readonly _id = 'autoClosingMode';
4812
4813			constructor() {
4814				super(AutoClosingMode._id);
4815				this._register(LanguageConfigurationRegistry.register(this.languageId, {
4816					autoClosingPairs: [
4817						{ open: '{', close: '}' },
4818						{ open: '[', close: ']' },
4819						{ open: '(', close: ')' },
4820						{ open: '\'', close: '\'', notIn: ['string', 'comment'] },
4821						{ open: '\"', close: '\"', notIn: ['string'] },
4822						{ open: '`', close: '`', notIn: ['string', 'comment'] },
4823						{ open: '/**', close: ' */', notIn: ['string'] },
4824						{ open: 'begin', close: 'end', notIn: ['string'] }
4825					],
4826					__electricCharacterSupport: {
4827						docComment: { open: '/**', close: ' */' }
4828					}
4829				}));
4830			}
4831
4832			public setAutocloseEnabledSet(chars: string) {
4833				this._register(LanguageConfigurationRegistry.register(this.languageId, {
4834					autoCloseBefore: chars,
4835					autoClosingPairs: [
4836						{ open: '{', close: '}' },
4837						{ open: '[', close: ']' },
4838						{ open: '(', close: ')' },
4839						{ open: '\'', close: '\'', notIn: ['string', 'comment'] },
4840						{ open: '\"', close: '\"', notIn: ['string'] },
4841						{ open: '`', close: '`', notIn: ['string', 'comment'] },
4842						{ open: '/**', close: ' */', notIn: ['string'] }
4843					],
4844				}));
4845			}
4846		}
4847
4848		const enum ColumnType {
4849			Normal = 0,
4850			Special1 = 1,
4851			Special2 = 2
4852		}
4853
4854		function extractSpecialColumns(maxColumn: number, annotatedLine: string): ColumnType[] {
4855			let result: ColumnType[] = [];
4856			for (let j = 1; j <= maxColumn; j++) {
4857				result[j] = ColumnType.Normal;
4858			}
4859			let column = 1;
4860			for (let j = 0; j < annotatedLine.length; j++) {
4861				if (annotatedLine.charAt(j) === '|') {
4862					result[column] = ColumnType.Special1;
4863				} else if (annotatedLine.charAt(j) === '!') {
4864					result[column] = ColumnType.Special2;
4865				} else {
4866					column++;
4867				}
4868			}
4869			return result;
4870		}
4871
4872		function assertType(editor: ITestCodeEditor, model: TextModel, viewModel: ViewModel, lineNumber: number, column: number, chr: string, expectedInsert: string, message: string): void {
4873			let lineContent = model.getLineContent(lineNumber);
4874			let expected = lineContent.substr(0, column - 1) + expectedInsert + lineContent.substr(column - 1);
4875			moveTo(editor, viewModel, lineNumber, column);
4876			viewModel.type(chr, 'keyboard');
4877			assert.deepStrictEqual(model.getLineContent(lineNumber), expected, message);
4878			model.undo();
4879		}
4880
4881		test('open parens: default', () => {
4882			let mode = new AutoClosingMode();
4883			usingCursor({
4884				text: [
4885					'var a = [];',
4886					'var b = `asd`;',
4887					'var c = \'asd\';',
4888					'var d = "asd";',
4889					'var e = /*3*/	3;',
4890					'var f = /** 3 */3;',
4891					'var g = (3+5);',
4892					'var h = { a: \'value\' };',
4893				],
4894				languageId: mode.languageId
4895			}, (editor, model, viewModel) => {
4896
4897				let autoClosePositions = [
4898					'var| a| |=| [|]|;|',
4899					'var| b| |=| `asd`|;|',
4900					'var| c| |=| \'asd\'|;|',
4901					'var| d| |=| "asd"|;|',
4902					'var| e| |=| /*3*/|	3|;|',
4903					'var| f| |=| /**| 3| */3|;|',
4904					'var| g| |=| (3+5|)|;|',
4905					'var| h| |=| {| a|:| \'value\'| |}|;|',
4906				];
4907				for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4908					const lineNumber = i + 1;
4909					const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4910
4911					for (let column = 1; column < autoCloseColumns.length; column++) {
4912						model.forceTokenization(lineNumber);
4913						if (autoCloseColumns[column] === ColumnType.Special1) {
4914							assertType(editor, model, viewModel, lineNumber, column, '(', '()', `auto closes @ (${lineNumber}, ${column})`);
4915						} else {
4916							assertType(editor, model, viewModel, lineNumber, column, '(', '(', `does not auto close @ (${lineNumber}, ${column})`);
4917						}
4918					}
4919				}
4920			});
4921			mode.dispose();
4922		});
4923
4924		test('open parens: whitespace', () => {
4925			let mode = new AutoClosingMode();
4926			usingCursor({
4927				text: [
4928					'var a = [];',
4929					'var b = `asd`;',
4930					'var c = \'asd\';',
4931					'var d = "asd";',
4932					'var e = /*3*/	3;',
4933					'var f = /** 3 */3;',
4934					'var g = (3+5);',
4935					'var h = { a: \'value\' };',
4936				],
4937				languageId: mode.languageId,
4938				editorOpts: {
4939					autoClosingBrackets: 'beforeWhitespace'
4940				}
4941			}, (editor, model, viewModel) => {
4942
4943				let autoClosePositions = [
4944					'var| a| =| [|];|',
4945					'var| b| =| `asd`;|',
4946					'var| c| =| \'asd\';|',
4947					'var| d| =| "asd";|',
4948					'var| e| =| /*3*/|	3;|',
4949					'var| f| =| /**| 3| */3;|',
4950					'var| g| =| (3+5|);|',
4951					'var| h| =| {| a:| \'value\'| |};|',
4952				];
4953				for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4954					const lineNumber = i + 1;
4955					const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4956
4957					for (let column = 1; column < autoCloseColumns.length; column++) {
4958						model.forceTokenization(lineNumber);
4959						if (autoCloseColumns[column] === ColumnType.Special1) {
4960							assertType(editor, model, viewModel, lineNumber, column, '(', '()', `auto closes @ (${lineNumber}, ${column})`);
4961						} else {
4962							assertType(editor, model, viewModel, lineNumber, column, '(', '(', `does not auto close @ (${lineNumber}, ${column})`);
4963						}
4964					}
4965				}
4966			});
4967			mode.dispose();
4968		});
4969
4970		test('open parens disabled/enabled open quotes enabled/disabled', () => {
4971			let mode = new AutoClosingMode();
4972			usingCursor({
4973				text: [
4974					'var a = [];',
4975				],
4976				languageId: mode.languageId,
4977				editorOpts: {
4978					autoClosingBrackets: 'beforeWhitespace',
4979					autoClosingQuotes: 'never'
4980				}
4981			}, (editor, model, viewModel) => {
4982
4983				let autoClosePositions = [
4984					'var| a| =| [|];|',
4985				];
4986				for (let i = 0, len = autoClosePositions.length; i < len; i++) {
4987					const lineNumber = i + 1;
4988					const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
4989
4990					for (let column = 1; column < autoCloseColumns.length; column++) {
4991						model.forceTokenization(lineNumber);
4992						if (autoCloseColumns[column] === ColumnType.Special1) {
4993							assertType(editor, model, viewModel, lineNumber, column, '(', '()', `auto closes @ (${lineNumber}, ${column})`);
4994						} else {
4995							assertType(editor, model, viewModel, lineNumber, column, '(', '(', `does not auto close @ (${lineNumber}, ${column})`);
4996						}
4997						assertType(editor, model, viewModel, lineNumber, column, '\'', '\'', `does not auto close @ (${lineNumber}, ${column})`);
4998					}
4999				}
5000			});
5001
5002			usingCursor({
5003				text: [
5004					'var b = [];',
5005				],
5006				languageId: mode.languageId,
5007				editorOpts: {
5008					autoClosingBrackets: 'never',
5009					autoClosingQuotes: 'beforeWhitespace'
5010				}
5011			}, (editor, model, viewModel) => {
5012
5013				let autoClosePositions = [
5014					'var b =| [|];|',
5015				];
5016				for (let i = 0, len = autoClosePositions.length; i < len; i++) {
5017					const lineNumber = i + 1;
5018					const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
5019
5020					for (let column = 1; column < autoCloseColumns.length; column++) {
5021						model.forceTokenization(lineNumber);
5022						if (autoCloseColumns[column] === ColumnType.Special1) {
5023							assertType(editor, model, viewModel, lineNumber, column, '\'', '\'\'', `auto closes @ (${lineNumber}, ${column})`);
5024						} else {
5025							assertType(editor, model, viewModel, lineNumber, column, '\'', '\'', `does not auto close @ (${lineNumber}, ${column})`);
5026						}
5027						assertType(editor, model, viewModel, lineNumber, column, '(', '(', `does not auto close @ (${lineNumber}, ${column})`);
5028					}
5029				}
5030			});
5031			mode.dispose();
5032		});
5033
5034		test('configurable open parens', () => {
5035			let mode = new AutoClosingMode();
5036			mode.setAutocloseEnabledSet('abc');
5037			usingCursor({
5038				text: [
5039					'var a = [];',
5040					'var b = `asd`;',
5041					'var c = \'asd\';',
5042					'var d = "asd";',
5043					'var e = /*3*/	3;',
5044					'var f = /** 3 */3;',
5045					'var g = (3+5);',
5046					'var h = { a: \'value\' };',
5047				],
5048				languageId: mode.languageId,
5049				editorOpts: {
5050					autoClosingBrackets: 'languageDefined'
5051				}
5052			}, (editor, model, viewModel) => {
5053
5054				let autoClosePositions = [
5055					'v|ar |a = [|];|',
5056					'v|ar |b = `|asd`;|',
5057					'v|ar |c = \'|asd\';|',
5058					'v|ar d = "|asd";|',
5059					'v|ar e = /*3*/	3;|',
5060					'v|ar f = /** 3| */3;|',
5061					'v|ar g = (3+5|);|',
5062					'v|ar h = { |a: \'v|alue\' |};|',
5063				];
5064				for (let i = 0, len = autoClosePositions.length; i < len; i++) {
5065					const lineNumber = i + 1;
5066					const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
5067
5068					for (let column = 1; column < autoCloseColumns.length; column++) {
5069						model.forceTokenization(lineNumber);
5070						if (autoCloseColumns[column] === ColumnType.Special1) {
5071							assertType(editor, model, viewModel, lineNumber, column, '(', '()', `auto closes @ (${lineNumber}, ${column})`);
5072						} else {
5073							assertType(editor, model, viewModel, lineNumber, column, '(', '(', `does not auto close @ (${lineNumber}, ${column})`);
5074						}
5075					}
5076				}
5077			});
5078			mode.dispose();
5079		});
5080
~~~

#### 6. view

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "start": 5215,
 "end": 5470
}
~~~

**Result 6**

~~~
src/vs/editor/test/browser/controller/cursor.test.ts, lines 5215-5470 of 6396
5215
5216				// type a `
5217				viewModel.type('`', 'keyboard');
5218				assert.strictEqual(model.getValue(), '(`) a = asd');
5219			});
5220			mode.dispose();
5221		});
5222
5223		test('quote', () => {
5224			let mode = new AutoClosingMode();
5225			usingCursor({
5226				text: [
5227					'var a = [];',
5228					'var b = `asd`;',
5229					'var c = \'asd\';',
5230					'var d = "asd";',
5231					'var e = /*3*/	3;',
5232					'var f = /** 3 */3;',
5233					'var g = (3+5);',
5234					'var h = { a: \'value\' };',
5235				],
5236				languageId: mode.languageId
5237			}, (editor, model, viewModel) => {
5238
5239				let autoClosePositions = [
5240					'var a |=| [|]|;|',
5241					'var b |=| `asd`|;|',
5242					'var c |=| \'asd\'|;|',
5243					'var d |=| "asd"|;|',
5244					'var e |=| /*3*/|	3;|',
5245					'var f |=| /**| 3 */3;|',
5246					'var g |=| (3+5)|;|',
5247					'var h |=| {| a:| \'value\'| |}|;|',
5248				];
5249				for (let i = 0, len = autoClosePositions.length; i < len; i++) {
5250					const lineNumber = i + 1;
5251					const autoCloseColumns = extractSpecialColumns(model.getLineMaxColumn(lineNumber), autoClosePositions[i]);
5252
5253					for (let column = 1; column < autoCloseColumns.length; column++) {
5254						model.forceTokenization(lineNumber);
5255						if (autoCloseColumns[column] === ColumnType.Special1) {
5256							assertType(editor, model, viewModel, lineNumber, column, '\'', '\'\'', `auto closes @ (${lineNumber}, ${column})`);
5257						} else if (autoCloseColumns[column] === ColumnType.Special2) {
5258							assertType(editor, model, viewModel, lineNumber, column, '\'', '', `over types @ (${lineNumber}, ${column})`);
5259						} else {
5260							assertType(editor, model, viewModel, lineNumber, column, '\'', '\'', `does not auto close @ (${lineNumber}, ${column})`);
5261						}
5262					}
5263				}
5264			});
5265			mode.dispose();
5266		});
5267
5268		test('multi-character autoclose', () => {
5269			let mode = new AutoClosingMode();
5270			usingCursor({
5271				text: [
5272					'',
5273				],
5274				languageId: mode.languageId
5275			}, (editor, model, viewModel) => {
5276
5277				model.setValue('begi');
5278				viewModel.setSelections('test', [new Selection(1, 5, 1, 5)]);
5279				viewModel.type('n', 'keyboard');
5280				assert.strictEqual(model.getLineContent(1), 'beginend');
5281
5282				model.setValue('/*');
5283				viewModel.setSelections('test', [new Selection(1, 3, 1, 3)]);
5284				viewModel.type('*', 'keyboard');
5285				assert.strictEqual(model.getLineContent(1), '/** */');
5286			});
5287			mode.dispose();
5288		});
5289
5290		test('issue #72177: multi-character autoclose with conflicting patterns', () => {
5291			const languageId = 'autoClosingModeMultiChar';
5292			class AutoClosingModeMultiChar extends MockMode {
5293				constructor() {
5294					super(languageId);
5295					this._register(LanguageConfigurationRegistry.register(this.languageId, {
5296						autoClosingPairs: [
5297							{ open: '(', close: ')' },
5298							{ open: '(*', close: '*)' },
5299							{ open: '<@', close: '@>' },
5300							{ open: '<@@', close: '@@>' },
5301						],
5302					}));
5303				}
5304			}
5305
5306			const mode = new AutoClosingModeMultiChar();
5307
5308			usingCursor({
5309				text: [
5310					'',
5311				],
5312				languageId: mode.languageId
5313			}, (editor, model, viewModel) => {
5314				viewModel.type('(', 'keyboard');
5315				assert.strictEqual(model.getLineContent(1), '()');
5316				viewModel.type('*', 'keyboard');
5317				assert.strictEqual(model.getLineContent(1), '(**)', `doesn't add entire close when already closed substring is there`);
5318
5319				model.setValue('(');
5320				viewModel.setSelections('test', [new Selection(1, 2, 1, 2)]);
5321				viewModel.type('*', 'keyboard');
5322				assert.strictEqual(model.getLineContent(1), '(**)', `does add entire close if not already there`);
5323
5324				model.setValue('');
5325				viewModel.type('<@', 'keyboard');
5326				assert.strictEqual(model.getLineContent(1), '<@@>');
5327				viewModel.type('@', 'keyboard');
5328				assert.strictEqual(model.getLineContent(1), '<@@@@>', `autocloses when before multi-character closing brace`);
5329				viewModel.type('(', 'keyboard');
5330				assert.strictEqual(model.getLineContent(1), '<@@()@@>', `autocloses when before multi-character closing brace`);
5331			});
5332			mode.dispose();
5333		});
5334
5335		test('issue #55314: Do not auto-close when ending with open', () => {
5336			const languageId = 'myElectricMode';
5337			class ElectricMode extends MockMode {
5338				constructor() {
5339					super(languageId);
5340					this._register(LanguageConfigurationRegistry.register(this.languageId, {
5341						autoClosingPairs: [
5342							{ open: '{', close: '}' },
5343							{ open: '[', close: ']' },
5344							{ open: '(', close: ')' },
5345							{ open: '\'', close: '\'', notIn: ['string', 'comment'] },
5346							{ open: '\"', close: '\"', notIn: ['string'] },
5347							{ open: 'B\"', close: '\"', notIn: ['string', 'comment'] },
5348							{ open: '`', close: '`', notIn: ['string', 'comment'] },
5349							{ open: '/**', close: ' */', notIn: ['string'] }
5350						],
5351					}));
5352				}
5353			}
5354
5355			const mode = new ElectricMode();
5356
5357			usingCursor({
5358				text: [
5359					'little goat',
5360					'little LAMB',
5361					'little sheep',
5362					'Big LAMB'
5363				],
5364				languageId: mode.languageId
5365			}, (editor, model, viewModel) => {
5366				model.forceTokenization(model.getLineCount());
5367				assertType(editor, model, viewModel, 1, 4, '"', '"', `does not double quote when ending with open`);
5368				model.forceTokenization(model.getLineCount());
5369				assertType(editor, model, viewModel, 2, 4, '"', '"', `does not double quote when ending with open`);
5370				model.forceTokenization(model.getLineCount());
5371				assertType(editor, model, viewModel, 3, 4, '"', '"', `does not double quote when ending with open`);
5372				model.forceTokenization(model.getLineCount());
5373				assertType(editor, model, viewModel, 4, 2, '"', '"', `does not double quote when ending with open`);
5374				model.forceTokenization(model.getLineCount());
5375				assertType(editor, model, viewModel, 4, 3, '"', '"', `does not double quote when ending with open`);
5376			});
5377			mode.dispose();
5378		});
5379
5380		test('issue #27937: Trying to add an item to the front of a list is cumbersome', () => {
5381			let mode = new AutoClosingMode();
5382			usingCursor({
5383				text: [
5384					'var arr = ["b", "c"];'
5385				],
5386				languageId: mode.languageId
5387			}, (editor, model, viewModel) => {
5388				assertType(editor, model, viewModel, 1, 12, '"', '"', `does not over type and will not auto close`);
5389			});
5390			mode.dispose();
5391		});
5392
5393		test('issue #25658 - Do not auto-close single/double quotes after word characters', () => {
5394			let mode = new AutoClosingMode();
5395			usingCursor({
5396				text: [
5397					'',
5398				],
5399				languageId: mode.languageId
5400			}, (editor, model, viewModel) => {
5401
5402				function typeCharacters(viewModel: ViewModel, chars: string): void {
5403					for (let i = 0, len = chars.length; i < len; i++) {
5404						viewModel.type(chars[i], 'keyboard');
5405					}
5406				}
5407
5408				// First gif
5409				model.forceTokenization(model.getLineCount());
5410				typeCharacters(viewModel, 'teste1 = teste\' ok');
5411				assert.strictEqual(model.getLineContent(1), 'teste1 = teste\' ok');
5412
5413				viewModel.setSelections('test', [new Selection(1, 1000, 1, 1000)]);
5414				typeCharacters(viewModel, '\n');
5415				model.forceTokenization(model.getLineCount());
5416				typeCharacters(viewModel, 'teste2 = teste \'ok');
5417				assert.strictEqual(model.getLineContent(2), 'teste2 = teste \'ok\'');
5418
5419				viewModel.setSelections('test', [new Selection(2, 1000, 2, 1000)]);
5420				typeCharacters(viewModel, '\n');
5421				model.forceTokenization(model.getLineCount());
5422				typeCharacters(viewModel, 'teste3 = teste" ok');
5423				assert.strictEqual(model.getLineContent(3), 'teste3 = teste" ok');
5424
5425				viewModel.setSelections('test', [new Selection(3, 1000, 3, 1000)]);
5426				typeCharacters(viewModel, '\n');
5427				model.forceTokenization(model.getLineCount());
5428				typeCharacters(viewModel, 'teste4 = teste "ok');
5429				assert.strictEqual(model.getLineContent(4), 'teste4 = teste "ok"');
5430
5431				// Second gif
5432				viewModel.setSelections('test', [new Selection(4, 1000, 4, 1000)]);
5433				typeCharacters(viewModel, '\n');
5434				model.forceTokenization(model.getLineCount());
5435				typeCharacters(viewModel, 'teste \'');
5436				assert.strictEqual(model.getLineContent(5), 'teste \'\'');
5437
5438				viewModel.setSelections('test', [new Selection(5, 1000, 5, 1000)]);
5439				typeCharacters(viewModel, '\n');
5440				model.forceTokenization(model.getLineCount());
5441				typeCharacters(viewModel, 'teste "');
5442				assert.strictEqual(model.getLineContent(6), 'teste ""');
5443
5444				viewModel.setSelections('test', [new Selection(6, 1000, 6, 1000)]);
5445				typeCharacters(viewModel, '\n');
5446				model.forceTokenization(model.getLineCount());
5447				typeCharacters(viewModel, 'teste\'');
5448				assert.strictEqual(model.getLineContent(7), 'teste\'');
5449
5450				viewModel.setSelections('test', [new Selection(7, 1000, 7, 1000)]);
5451				typeCharacters(viewModel, '\n');
5452				model.forceTokenization(model.getLineCount());
5453				typeCharacters(viewModel, 'teste"');
5454				assert.strictEqual(model.getLineContent(8), 'teste"');
5455			});
5456			mode.dispose();
5457		});
5458
5459		test('issue #37315 - overtypes only those characters that it inserted', () => {
5460			let mode = new AutoClosingMode();
5461			usingCursor({
5462				text: [
5463					'',
5464					'y=();'
5465				],
5466				languageId: mode.languageId
5467			}, (editor, model, viewModel) => {
5468				assertCursor(viewModel, new Position(1, 1));
5469
5470				viewModel.type('x=(', 'keyboard');
~~~

#### 7. view

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "start": 5590,
 "end": 6010
}
~~~

**Result 7**

~~~
src/vs/editor/test/browser/controller/cursor.test.ts, lines 5590-6010 of 6396
5590
5591			});
5592			mode.dispose();
5593		});
5594
5595		test('issue #78527 - does not close quote on odd count', () => {
5596			let mode = new AutoClosingMode();
5597			usingCursor({
5598				text: [
5599					'std::cout << \'"\' << entryMap'
5600				],
5601				languageId: mode.languageId
5602			}, (editor, model, viewModel) => {
5603				viewModel.setSelections('test', [new Selection(1, 29, 1, 29)]);
5604
5605				viewModel.type('[', 'keyboard');
5606				assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap[]');
5607
5608				viewModel.type('"', 'keyboard');
5609				assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap[""]');
5610
5611				viewModel.type('a', 'keyboard');
5612				assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap["a"]');
5613
5614				viewModel.type('"', 'keyboard');
5615				assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap["a"]');
5616
5617				viewModel.type(']', 'keyboard');
5618				assert.strictEqual(model.getLineContent(1), 'std::cout << \'"\' << entryMap["a"]');
5619			});
5620			mode.dispose();
5621		});
5622
5623		test('issue #85983 - editor.autoClosingBrackets: beforeWhitespace is incorrect for Python', () => {
5624			const languageId = 'pythonMode';
5625			class PythonMode extends MockMode {
5626				constructor() {
5627					super(languageId);
5628					this._register(LanguageConfigurationRegistry.register(this.languageId, {
5629						autoClosingPairs: [
5630							{ open: '{', close: '}' },
5631							{ open: '[', close: ']' },
5632							{ open: '(', close: ')' },
5633							{ open: '\"', close: '\"', notIn: ['string'] },
5634							{ open: 'r\"', close: '\"', notIn: ['string', 'comment'] },
5635							{ open: 'R\"', close: '\"', notIn: ['string', 'comment'] },
5636							{ open: 'u\"', close: '\"', notIn: ['string', 'comment'] },
5637							{ open: 'U\"', close: '\"', notIn: ['string', 'comment'] },
5638							{ open: 'f\"', close: '\"', notIn: ['string', 'comment'] },
5639							{ open: 'F\"', close: '\"', notIn: ['string', 'comment'] },
5640							{ open: 'b\"', close: '\"', notIn: ['string', 'comment'] },
5641							{ open: 'B\"', close: '\"', notIn: ['string', 'comment'] },
5642							{ open: '\'', close: '\'', notIn: ['string', 'comment'] },
5643							{ open: 'r\'', close: '\'', notIn: ['string', 'comment'] },
5644							{ open: 'R\'', close: '\'', notIn: ['string', 'comment'] },
5645							{ open: 'u\'', close: '\'', notIn: ['string', 'comment'] },
5646							{ open: 'U\'', close: '\'', notIn: ['string', 'comment'] },
5647							{ open: 'f\'', close: '\'', notIn: ['string', 'comment'] },
5648							{ open: 'F\'', close: '\'', notIn: ['string', 'comment'] },
5649							{ open: 'b\'', close: '\'', notIn: ['string', 'comment'] },
5650							{ open: 'B\'', close: '\'', notIn: ['string', 'comment'] },
5651							{ open: '`', close: '`', notIn: ['string'] }
5652						],
5653					}));
5654				}
5655			}
5656			const mode = new PythonMode();
5657			usingCursor({
5658				text: [
5659					'foo\'hello\''
5660				],
5661				languageId: mode.languageId
5662			}, (editor, model, viewModel) => {
5663				assertType(editor, model, viewModel, 1, 4, '(', '(', `does not auto close @ (1, 4)`);
5664			});
5665			mode.dispose();
5666		});
5667
5668		test('issue #78975 - Parentheses swallowing does not work when parentheses are inserted by autocomplete', () => {
5669			let mode = new AutoClosingMode();
5670			usingCursor({
5671				text: [
5672					'<div id'
5673				],
5674				languageId: mode.languageId
5675			}, (editor, model, viewModel) => {
5676				viewModel.setSelections('test', [new Selection(1, 8, 1, 8)]);
5677
5678				viewModel.executeEdits('snippet', [{ range: new Range(1, 6, 1, 8), text: 'id=""' }], () => [new Selection(1, 10, 1, 10)]);
5679				assert.strictEqual(model.getLineContent(1), '<div id=""');
5680
5681				viewModel.type('a', 'keyboard');
5682				assert.strictEqual(model.getLineContent(1), '<div id="a"');
5683
5684				viewModel.type('"', 'keyboard');
5685				assert.strictEqual(model.getLineContent(1), '<div id="a"');
5686			});
5687			mode.dispose();
5688		});
5689
5690		test('issue #78833 - Add config to use old brackets/quotes overtyping', () => {
5691			let mode = new AutoClosingMode();
5692			usingCursor({
5693				text: [
5694					'',
5695					'y=();'
5696				],
5697				languageId: mode.languageId,
5698				editorOpts: {
5699					autoClosingOvertype: 'always'
5700				}
5701			}, (editor, model, viewModel) => {
5702				assertCursor(viewModel, new Position(1, 1));
5703
5704				viewModel.type('x=(', 'keyboard');
5705				assert.strictEqual(model.getLineContent(1), 'x=()');
5706
5707				viewModel.type(')', 'keyboard');
5708				assert.strictEqual(model.getLineContent(1), 'x=()');
5709
5710				viewModel.setSelections('test', [new Selection(1, 4, 1, 4)]);
5711				viewModel.type(')', 'keyboard');
5712				assert.strictEqual(model.getLineContent(1), 'x=()');
5713
5714				viewModel.setSelections('test', [new Selection(2, 4, 2, 4)]);
5715				viewModel.type(')', 'keyboard');
5716				assert.strictEqual(model.getLineContent(2), 'y=();');
5717			});
5718			mode.dispose();
5719		});
5720
5721		test('issue #15825: accents on mac US intl keyboard', () => {
5722			let mode = new AutoClosingMode();
5723			usingCursor({
5724				text: [
5725				],
5726				languageId: mode.languageId
5727			}, (editor, model, viewModel) => {
5728				assertCursor(viewModel, new Position(1, 1));
5729
5730				// Typing ` + e on the mac US intl kb layout
5731				viewModel.startComposition();
5732				viewModel.type('`', 'keyboard');
5733				viewModel.compositionType('è', 1, 0, 0, 'keyboard');
5734				viewModel.endComposition('keyboard');
5735
5736				assert.strictEqual(model.getValue(), 'è');
5737			});
5738			mode.dispose();
5739		});
5740
5741		test('issue #90016: allow accents on mac US intl keyboard to surround selection', () => {
5742			let mode = new AutoClosingMode();
5743			usingCursor({
5744				text: [
5745					'test'
5746				],
5747				languageId: mode.languageId
5748			}, (editor, model, viewModel) => {
5749				viewModel.setSelections('test', [new Selection(1, 1, 1, 5)]);
5750
5751				// Typing ` + e on the mac US intl kb layout
5752				viewModel.startComposition();
5753				viewModel.type('\'', 'keyboard');
5754				viewModel.compositionType('\'', 1, 0, 0, 'keyboard');
5755				viewModel.compositionType('\'', 1, 0, 0, 'keyboard');
5756				viewModel.endComposition('keyboard');
5757
5758				assert.strictEqual(model.getValue(), '\'test\'');
5759			});
5760			mode.dispose();
5761		});
5762
5763		test('issue #53357: Over typing ignores characters after backslash', () => {
5764			let mode = new AutoClosingMode();
5765			usingCursor({
5766				text: [
5767					'console.log();'
5768				],
5769				languageId: mode.languageId
5770			}, (editor, model, viewModel) => {
5771
5772				viewModel.setSelections('test', [new Selection(1, 13, 1, 13)]);
5773
5774				viewModel.type('\'', 'keyboard');
5775				assert.strictEqual(model.getValue(), 'console.log(\'\');');
5776
5777				viewModel.type('it', 'keyboard');
5778				assert.strictEqual(model.getValue(), 'console.log(\'it\');');
5779
5780				viewModel.type('\\', 'keyboard');
5781				assert.strictEqual(model.getValue(), 'console.log(\'it\\\');');
5782
5783				viewModel.type('\'', 'keyboard');
5784				assert.strictEqual(model.getValue(), 'console.log(\'it\\\'\');');
5785			});
5786			mode.dispose();
5787		});
5788
5789		test('issue #84998: Overtyping Brackets doesn\'t work after backslash', () => {
5790			let mode = new AutoClosingMode();
5791			usingCursor({
5792				text: [
5793					''
5794				],
5795				languageId: mode.languageId
5796			}, (editor, model, viewModel) => {
5797
5798				viewModel.setSelections('test', [new Selection(1, 1, 1, 1)]);
5799
5800				viewModel.type('\\', 'keyboard');
5801				assert.strictEqual(model.getValue(), '\\');
5802
5803				viewModel.type('(', 'keyboard');
5804				assert.strictEqual(model.getValue(), '\\()');
5805
5806				viewModel.type('abc', 'keyboard');
5807				assert.strictEqual(model.getValue(), '\\(abc)');
5808
5809				viewModel.type('\\', 'keyboard');
5810				assert.strictEqual(model.getValue(), '\\(abc\\)');
5811
5812				viewModel.type(')', 'keyboard');
5813				assert.strictEqual(model.getValue(), '\\(abc\\)');
5814			});
5815			mode.dispose();
5816		});
5817
5818		test('issue #2773: Accents (´`¨^, others?) are inserted in the wrong position (Mac)', () => {
5819			let mode = new AutoClosingMode();
5820			usingCursor({
5821				text: [
5822					'hello',
5823					'world'
5824				],
5825				languageId: mode.languageId
5826			}, (editor, model, viewModel) => {
5827				assertCursor(viewModel, new Position(1, 1));
5828
5829				// Typing ` and pressing shift+down on the mac US intl kb layout
5830				// Here we're just replaying what the cursor gets
5831				viewModel.startComposition();
5832				viewModel.type('`', 'keyboard');
5833				moveDown(editor, viewModel, true);
5834				viewModel.compositionType('`', 1, 0, 0, 'keyboard');
5835				viewModel.compositionType('`', 1, 0, 0, 'keyboard');
5836				viewModel.endComposition('keyboard');
5837
5838				assert.strictEqual(model.getValue(), '`hello\nworld');
5839				assertCursor(viewModel, new Selection(1, 2, 2, 2));
5840			});
5841			mode.dispose();
5842		});
5843
5844		test('issue #26820: auto close quotes when not used as accents', () => {
5845			let mode = new AutoClosingMode();
5846			usingCursor({
5847				text: [
5848					''
5849				],
5850				languageId: mode.languageId
5851			}, (editor, model, viewModel) => {
5852				assertCursor(viewModel, new Position(1, 1));
5853
5854				// on the mac US intl kb layout
5855
5856				// Typing ' + space
5857				viewModel.startComposition();
5858				viewModel.type('\'', 'keyboard');
5859				viewModel.compositionType('\'', 1, 0, 0, 'keyboard');
5860				viewModel.endComposition('keyboard');
5861				assert.strictEqual(model.getValue(), '\'\'');
5862
5863				// Typing one more ' + space
5864				viewModel.startComposition();
5865				viewModel.type('\'', 'keyboard');
5866				viewModel.compositionType('\'', 1, 0, 0, 'keyboard');
5867				viewModel.endComposition('keyboard');
5868				assert.strictEqual(model.getValue(), '\'\'');
5869
5870				// Typing ' as a closing tag
5871				model.setValue('\'abc');
5872				viewModel.setSelections('test', [new Selection(1, 5, 1, 5)]);
5873				viewModel.startComposition();
5874				viewModel.type('\'', 'keyboard');
5875				viewModel.compositionType('\'', 1, 0, 0, 'keyboard');
5876				viewModel.endComposition('keyboard');
5877
5878				assert.strictEqual(model.getValue(), '\'abc\'');
5879
5880				// quotes before the newly added character are all paired.
5881				model.setValue('\'abc\'def ');
5882				viewModel.setSelections('test', [new Selection(1, 10, 1, 10)]);
5883				viewModel.startComposition();
5884				viewModel.type('\'', 'keyboard');
5885				viewModel.compositionType('\'', 1, 0, 0, 'keyboard');
5886				viewModel.endComposition('keyboard');
5887
5888				assert.strictEqual(model.getValue(), '\'abc\'def \'\'');
5889
5890				// No auto closing if there is non-whitespace character after the cursor
5891				model.setValue('abc');
5892				viewModel.setSelections('test', [new Selection(1, 1, 1, 1)]);
5893				viewModel.startComposition();
5894				viewModel.type('\'', 'keyboard');
5895				viewModel.compositionType('\'', 1, 0, 0, 'keyboard');
5896				viewModel.endComposition('keyboard');
5897
5898				// No auto closing if it's after a word.
5899				model.setValue('abc');
5900				viewModel.setSelections('test', [new Selection(1, 4, 1, 4)]);
5901				viewModel.startComposition();
5902				viewModel.type('\'', 'keyboard');
5903				viewModel.compositionType('\'', 1, 0, 0, 'keyboard');
5904				viewModel.endComposition('keyboard');
5905
5906				assert.strictEqual(model.getValue(), 'abc\'');
5907			});
5908			mode.dispose();
5909		});
5910
5911		test('issue #82701: auto close does not execute when IME is canceled via backspace', () => {
5912			let mode = new AutoClosingMode();
5913			usingCursor({
5914				text: [
5915					'{}'
5916				],
5917				languageId: mode.languageId
5918			}, (editor, model, viewModel) => {
5919				viewModel.setSelections('test', [new Selection(1, 2, 1, 2)]);
5920
5921				// Typing a + backspace
5922				viewModel.startComposition();
5923				viewModel.type('a', 'keyboard');
5924				viewModel.compositionType('', 1, 0, 0, 'keyboard');
5925				viewModel.endComposition('keyboard');
5926				assert.strictEqual(model.getValue(), '{}');
5927			});
5928			mode.dispose();
5929		});
5930
5931		test('issue #20891: All cursors should do the same thing', () => {
5932			let mode = new AutoClosingMode();
5933			usingCursor({
5934				text: [
5935					'var a = asd'
5936				],
5937				languageId: mode.languageId
5938			}, (editor, model, viewModel) => {
5939
5940				viewModel.setSelections('test', [
5941					new Selection(1, 9, 1, 9),
5942					new Selection(1, 12, 1, 12),
5943				]);
5944
5945				// type a `
5946				viewModel.type('`', 'keyboard');
5947
5948				assert.strictEqual(model.getValue(), 'var a = `asd`');
5949			});
5950			mode.dispose();
5951		});
5952
5953		test('issue #41825: Special handling of quotes in surrounding pairs', () => {
5954			const languageId = 'myMode';
5955			class MyMode extends MockMode {
5956				constructor() {
5957					super(languageId);
5958					this._register(LanguageConfigurationRegistry.register(this.languageId, {
5959						surroundingPairs: [
5960							{ open: '"', close: '"' },
5961							{ open: '\'', close: '\'' },
5962						]
5963					}));
5964				}
5965			}
5966
5967			const mode = new MyMode();
5968			const model = createTextModel('var x = \'hi\';', undefined, languageId);
5969
5970			withTestCodeEditor(null, { model: model }, (editor, viewModel) => {
5971				editor.setSelections([
5972					new Selection(1, 9, 1, 10),
5973					new Selection(1, 12, 1, 13)
5974				]);
5975				viewModel.type('"', 'keyboard');
5976				assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'var x = "hi";', 'assert1');
5977
5978				editor.setSelections([
5979					new Selection(1, 9, 1, 10),
5980					new Selection(1, 12, 1, 13)
5981				]);
5982				viewModel.type('\'', 'keyboard');
5983				assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'var x = \'hi\';', 'assert2');
5984			});
5985
5986			model.dispose();
5987			mode.dispose();
5988		});
5989
5990		test('All cursors should do the same thing when deleting left', () => {
5991			let mode = new AutoClosingMode();
5992			let model = createTextModel(
5993				[
5994					'var a = ()'
5995				].join('\n'),
5996				TextModel.DEFAULT_CREATION_OPTIONS,
5997				mode.languageId
5998			);
5999
6000			withTestCodeEditor(null, { model: model }, (editor, viewModel) => {
6001				viewModel.setSelections('test', [
6002					new Selection(1, 4, 1, 4),
6003					new Selection(1, 10, 1, 10),
6004				]);
6005
6006				// delete left
6007				CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);
6008
6009				assert.strictEqual(model.getValue(), 'va a = )');
6010			});
~~~

#### 8. bash

~~~
cd /testbed; cat src/vs/editor/common/modes/languageConfiguration.ts | sed -n 25,330p; cat src/vs/editor/test/common/modes/supports/characterPair.test.ts
~~~

**Result 8**

~~~
exit code 0, 0.2s
 */
export interface LanguageConfiguration {
	/**
	 * The language's comment settings.
	 */
	comments?: CommentRule;
	/**
	 * The language's brackets.
	 * This configuration implicitly affects pressing Enter around these brackets.
	 */
	brackets?: CharacterPair[];
	/**
	 * The language's word definition.
	 * If the language supports Unicode identifiers (e.g. JavaScript), it is preferable
	 * to provide a word definition that uses exclusion of known separators.
	 * e.g.: A regex that matches anything except known separators (and dot is allowed to occur in a floating point number):
	 *   /(-?\d*\.\d\w*)|([^\`\~\!\@\#\%\^\&\*\(\)\-\=\+\[\{\]\}\\\|\;\:\'\"\,\.\<\>\/\?\s]+)/g
	 */
	wordPattern?: RegExp;
	/**
	 * The language's indentation settings.
	 */
	indentationRules?: IndentationRule;
	/**
	 * The language's rules to be evaluated when pressing Enter.
	 */
	onEnterRules?: OnEnterRule[];
	/**
	 * The language's auto closing pairs. The 'close' character is automatically inserted with the
	 * 'open' character is typed. If not set, the configured brackets will be used.
	 */
	autoClosingPairs?: IAutoClosingPairConditional[];
	/**
	 * The language's surrounding pairs. When the 'open' character is typed on a selection, the
	 * selected string is surrounded by the open and close characters. If not set, the autoclosing pairs
	 * settings will be used.
	 */
	surroundingPairs?: IAutoClosingPair[];
	/**
	 * Defines a list of bracket pairs that are colorized depending on their nesting level.
	 * If not set, the configured brackets will be used.
	*/
	colorizedBracketPairs?: CharacterPair[];
	/**
	 * Defines what characters must be after the cursor for bracket or quote autoclosing to occur when using the \'languageDefined\' autoclosing setting.
	 *
	 * This is typically the set of characters which can not start an expression, such as whitespace, closing brackets, non-unary operators, etc.
	 */
	autoCloseBefore?: string;

	/**
	 * The language's folding rules.
	 */
	folding?: FoldingRules;

	/**
	 * **Deprecated** Do not use.
	 *
	 * @deprecated Will be replaced by a better API soon.
	 */
	__electricCharacterSupport?: {
		docComment?: IDocComment;
	};
}

/**
 * @internal
 */
type OrUndefined<T> = { [P in keyof T]: T[P] | undefined };

/**
 * @internal
 */
export type ExplicitLanguageConfiguration = OrUndefined<Required<LanguageConfiguration>>;

/**
 * Describes indentation rules for a language.
 */
export interface IndentationRule {
	/**
	 * If a line matches this pattern, then all the lines after it should be unindented once (until another rule matches).
	 */
	decreaseIndentPattern: RegExp;
	/**
	 * If a line matches this pattern, then all the lines after it should be indented once (until another rule matches).
	 */
	increaseIndentPattern: RegExp;
	/**
	 * If a line matches this pattern, then **only the next line** after it should be indented once.
	 */
	indentNextLinePattern?: RegExp | null;
	/**
	 * If a line matches this pattern, then its indentation should not be changed and it should not be evaluated against the other rules.
	 */
	unIndentedLinePattern?: RegExp | null;

}

/**
 * Describes language specific folding markers such as '#region' and '#endregion'.
 * The start and end regexes will be tested against the contents of all lines and must be designed efficiently:
 * - the regex should start with '^'
 * - regexp flags (i, g) are ignored
 */
export interface FoldingMarkers {
	start: RegExp;
	end: RegExp;
}

/**
 * Describes folding rules for a language.
 */
export interface FoldingRules {
	/**
	 * Used by the indentation based strategy to decide whether empty lines belong to the previous or the next block.
	 * A language adheres to the off-side rule if blocks in that language are expressed by their indentation.
	 * See [wikipedia](https://en.wikipedia.org/wiki/Off-side_rule) for more information.
	 * If not set, `false` is used and empty lines belong to the previous block.
	 */
	offSide?: boolean;

	/**
	 * Region markers used by the language.
	 */
	markers?: FoldingMarkers;
}

/**
 * Describes a rule to be evaluated when pressing Enter.
 */
export interface OnEnterRule {
	/**
	 * This rule will only execute if the text before the cursor matches this regular expression.
	 */
	beforeText: RegExp;
	/**
	 * This rule will only execute if the text after the cursor matches this regular expression.
	 */
	afterText?: RegExp;
	/**
	 * This rule will only execute if the text above the this line matches this regular expression.
	 */
	previousLineText?: RegExp;
	/**
	 * The action to execute.
	 */
	action: EnterAction;
}

/**
 * Definition of documentation comments (e.g. Javadoc/JSdoc)
 */
export interface IDocComment {
	/**
	 * The string that starts a doc comment (e.g. '/**')
	 */
	open: string;
	/**
	 * The string that appears on the last line and closes the doc comment (e.g. ' * /').
	 */
	close?: string;
}

/**
 * A tuple of two characters, like a pair of
 * opening and closing brackets.
 */
export type CharacterPair = [string, string];

export interface IAutoClosingPair {
	open: string;
	close: string;
}

export interface IAutoClosingPairConditional extends IAutoClosingPair {
	notIn?: string[];
}

/**
 * Describes what to do with the indentation when pressing Enter.
 */
export enum IndentAction {
	/**
	 * Insert new line and copy the previous line's indentation.
	 */
	None = 0,
	/**
	 * Insert new line and indent once (relative to the previous line's indentation).
	 */
	Indent = 1,
	/**
	 * Insert two new lines:
	 *  - the first one indented which will hold the cursor
	 *  - the second one at the same indentation level
	 */
	IndentOutdent = 2,
	/**
	 * Insert new line and outdent once (relative to the previous line's indentation).
	 */
	Outdent = 3
}

/**
 * Describes what to do when pressing Enter.
 */
export interface EnterAction {
	/**
	 * Describe what to do with the indentation.
	 */
	indentAction: IndentAction;
	/**
	 * Describes text to be appended after the new line and after the indentation.
...[3811 characters omitted]...
=> {
		let characaterPairSupport = new CharacterPairSupport({ autoClosingPairs: [{ open: 'a', close: 'b' }] });
		assert.deepStrictEqual(characaterPairSupport.getAutoClosingPairs(), [new StandardAutoClosingPairConditional({ open: 'a', close: 'b' })]);
		assert.deepStrictEqual(characaterPairSupport.getSurroundingPairs(), [new StandardAutoClosingPairConditional({ open: 'a', close: 'b' })]);
	});

	test('only empty autoClosingPairs', () => {
		let characaterPairSupport = new CharacterPairSupport({ autoClosingPairs: [] });
		assert.deepStrictEqual(characaterPairSupport.getAutoClosingPairs(), []);
		assert.deepStrictEqual(characaterPairSupport.getSurroundingPairs(), []);
	});

	test('only brackets', () => {
		let characaterPairSupport = new CharacterPairSupport({ brackets: [['a', 'b']] });
		assert.deepStrictEqual(characaterPairSupport.getAutoClosingPairs(), [new StandardAutoClosingPairConditional({ open: 'a', close: 'b' })]);
		assert.deepStrictEqual(characaterPairSupport.getSurroundingPairs(), [new StandardAutoClosingPairConditional({ open: 'a', close: 'b' })]);
	});

	test('only empty brackets', () => {
		let characaterPairSupport = new CharacterPairSupport({ brackets: [] });
		assert.deepStrictEqual(characaterPairSupport.getAutoClosingPairs(), []);
		assert.deepStrictEqual(characaterPairSupport.getSurroundingPairs(), []);
	});

	test('only surroundingPairs', () => {
		let characaterPairSupport = new CharacterPairSupport({ surroundingPairs: [{ open: 'a', close: 'b' }] });
		assert.deepStrictEqual(characaterPairSupport.getAutoClosingPairs(), []);
		assert.deepStrictEqual(characaterPairSupport.getSurroundingPairs(), [{ open: 'a', close: 'b' }]);
	});

	test('only empty surroundingPairs', () => {
		let characaterPairSupport = new CharacterPairSupport({ surroundingPairs: [] });
		assert.deepStrictEqual(characaterPairSupport.getAutoClosingPairs(), []);
		assert.deepStrictEqual(characaterPairSupport.getSurroundingPairs(), []);
	});

	test('brackets is ignored when having autoClosingPairs', () => {
		let characaterPairSupport = new CharacterPairSupport({ autoClosingPairs: [], brackets: [['a', 'b']] });
		assert.deepStrictEqual(characaterPairSupport.getAutoClosingPairs(), []);
		assert.deepStrictEqual(characaterPairSupport.getSurroundingPairs(), []);
	});

	function findAutoClosingPair(characterPairSupport: CharacterPairSupport, character: string): StandardAutoClosingPairConditional | undefined {
		return characterPairSupport.getAutoClosingPairs().find(autoClosingPair => autoClosingPair.open === character);
	}

	function testShouldAutoClose(characterPairSupport: CharacterPairSupport, line: TokenText[], character: string, column: number): boolean {
		const autoClosingPair = findAutoClosingPair(characterPairSupport, character);
		if (!autoClosingPair) {
			return false;
		}
		return CharacterPairSupport.shouldAutoClosePair(autoClosingPair, createFakeScopedLineTokens(line), column);
	}

	test('shouldAutoClosePair in empty line', () => {
		let sup = new CharacterPairSupport({ autoClosingPairs: [{ open: '{', close: '}', notIn: ['string', 'comment'] }] });
		assert.strictEqual(testShouldAutoClose(sup, [], 'a', 1), false);
		assert.strictEqual(testShouldAutoClose(sup, [], '{', 1), true);
	});

	test('shouldAutoClosePair in not interesting line 1', () => {
		let sup = new CharacterPairSupport({ autoClosingPairs: [{ open: '{', close: '}', notIn: ['string', 'comment'] }] });
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'do', type: StandardTokenType.Other }], '{', 3), true);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'do', type: StandardTokenType.Other }], 'a', 3), false);
	});

	test('shouldAutoClosePair in not interesting line 2', () => {
		let sup = new CharacterPairSupport({ autoClosingPairs: [{ open: '{', close: '}' }] });
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'do', type: StandardTokenType.String }], '{', 3), true);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'do', type: StandardTokenType.String }], 'a', 3), false);
	});

	test('shouldAutoClosePair in interesting line 1', () => {
		let sup = new CharacterPairSupport({ autoClosingPairs: [{ open: '{', close: '}', notIn: ['string', 'comment'] }] });
		assert.strictEqual(testShouldAutoClose(sup, [{ text: '"a"', type: StandardTokenType.String }], '{', 1), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: '"a"', type: StandardTokenType.String }], 'a', 1), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: '"a"', type: StandardTokenType.String }], '{', 2), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: '"a"', type: StandardTokenType.String }], 'a', 2), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: '"a"', type: StandardTokenType.String }], '{', 3), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: '"a"', type: StandardTokenType.String }], 'a', 3), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: '"a"', type: StandardTokenType.String }], '{', 4), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: '"a"', type: StandardTokenType.String }], 'a', 4), false);
	});

	test('shouldAutoClosePair in interesting line 2', () => {
		let sup = new CharacterPairSupport({ autoClosingPairs: [{ open: '{', close: '}', notIn: ['string', 'comment'] }] });
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], '{', 1), true);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], 'a', 1), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], '{', 2), true);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], 'a', 2), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], '{', 3), true);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], 'a', 3), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], '{', 4), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], 'a', 4), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], '{', 5), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], 'a', 5), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], '{', 6), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], 'a', 6), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], '{', 7), true);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: 'x=', type: StandardTokenType.Other }, { text: '"a"', type: StandardTokenType.String }, { text: ';', type: StandardTokenType.Other }], 'a', 7), false);
	});

	test('shouldAutoClosePair in interesting line 3', () => {
		let sup = new CharacterPairSupport({ autoClosingPairs: [{ open: '{', close: '}', notIn: ['string', 'comment'] }] });
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], '{', 1), true);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], 'a', 1), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], '{', 2), true);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], 'a', 2), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], '{', 3), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], 'a', 3), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], '{', 4), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], 'a', 4), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], '{', 5), false);
		assert.strictEqual(testShouldAutoClose(sup, [{ text: ' ', type: StandardTokenType.Other }, { text: '//a', type: StandardTokenType.Comment }], 'a', 5), false);
	});

});

~~~

#### 9. bash

~~~
cd /testbed; ls -a | head -80; ls out .build 2>&1 | head; ls test/unit test/unit/node; cat .mocharc* ; ls node_modules/.bin | grep -i "esbuild\|swc\|tsc\|mocha\|ts-node"; git log --oneline -15 --format='%h %ad %s' -- src/vs/editor/test/browser/controller/cursor.test.ts; grep -rn "wordCharacters\|getMapForWordSeparators\|isQuote" src/vs/editor/common/controller/cursorCommon.ts
~~~

**Result 9**

~~~
exit code 0, 1.0s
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
/bin/ls: cannot access 'out': No such file or directory
/bin/ls: cannot access '.build': No such file or directory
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
_mocha
mocha
tsc
11862795ea2 Mon Oct 18 10:29:16 2021 +0200 Remove `LanguageIdentifier` and ensure tests dispose instantiated `LanguagesRegistry` objects
c5867689283 Thu Oct 14 17:22:15 2021 +0200 Add a test for #128602
544620b527e Wed May 12 11:51:46 2021 +0200 Fixes #123178. Sticky tabs no longer applies to leading ws in consecutively wrapped lines.
0a4d4563b8e Mon May 10 12:53:31 2021 +0200 Fixes #105730. Word wrapping did not work well with left/right cursor movement if there is a selection.
a19565da7df Fri May 7 18:07:54 2021 +0200 Merge pull request #122991 from hediet/hediet/fix-99629
c2a303c6934 Wed May 5 20:08:05 2021 +0200 Fixes #89888.
64b687b2488 Wed May 5 10:52:46 2021 +0200 Fixes #99629 by detecting emoji sequences and emoji modifiers on left delete.
3410dd1729f Tue May 4 14:36:44 2021 +0200 Fixes #122914.
6449b6b7253 Fri Apr 30 11:11:18 2021 +0200 Fixes #122714: Guard against negative numbers around indentation
5efebbd4c4c Mon Mar 22 15:52:56 2021 +0100 Fixes #118270: Add new option to control deleting character pairs and delete by default only auto-inserted closing characters
2cd8246a94b Mon Mar 22 12:03:25 2021 +0100 Fixes #118062
20f3ece2e09 Fri Feb 5 13:08:59 2021 +0100 Handle input on Android Fixes microsoft/vscode#107524 Fixes microsoft/monaco-editor#48 Fixes microsoft/monaco-editor#528 Fixes microsoft/monaco-editor#562 Fixes microsoft/monaco-editor#563 Fixes microsoft/monaco-editor#1538 Fixes microsoft/monaco-editor#2261 Refs microsoft/vscode#107602
971fa2cc9c6 Thu Jan 28 14:53:29 2021 +0100 Fixes #115304
ff27ea9437d Wed Jan 27 16:50:11 2021 +0100 Fixes #115148: Indent new line when using `IndentOutdent` and `appendText`
db92af7429d Tue Jan 26 16:56:06 2021 +0100 Fixes #115033: respect indent action when using appendText
423:export function isQuote(ch: string): boolean {

~~~

#### 10. bash

~~~
cd /testbed; cat test/unit/node/all.js; sed -n 1,60p test/unit/README.md; ls build/lib | head -80; ls -d node_modules/{electron,playwright,esbuild,typescript,jsdom,gulp} node_modules/electron/dist ~/.cache/ms-playwright 2>&1; node -v; cat src/tsconfig.json; df -h . /tmp | cat; nproc; free -g
~~~

**Result 10**

~~~
exit code 0, 0.5s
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
asar.js
asar.ts
builtInExtensions.js
builtInExtensions.ts
builtInExtensionsCG.js
builtInExtensionsCG.ts
bundle.js
bundle.ts
compilation.js
compilation.ts
dependencies.js
dependencies.ts
electron.js
electron.ts
eslint
extensions.js
extensions.ts
git.js
git.ts
i18n.js
i18n.resources.json
i18n.ts
layersChecker.js
layersChecker.ts
monaco-api.js
monaco-api.ts
nls.js
nls.ts
node.js
node.ts
optimize.js
optimize.ts
preLaunch.js
preLaunch.ts
reporter.js
reporter.ts
snapshotLoader.js
snapshotLoader.ts
standalone.js
standalone.ts
stats.js
stats.ts
task.js
task.ts
test
treeshaking.js
treeshaking.ts
typings
util.js
util.ts
watch
/bin/ls: cannot access 'node_modules/esbuild': No such file or directory
/bin/ls: cannot access 'node_modules/jsdom': No such file or directory
/root/.cache/ms-playwright
node_modules/electron
node_modules/electron/dist
node_modules/gulp
node_modules/playwright
node_modules/typescript
v14.21.3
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
		"./vs"
	]
}
Filesystem      Size  Used Avail Use% Mounted on
overlay         2.5T  1.5T  873G  63% /
overlay         2.5T  1.5T  873G  63% /
6
              total        used        free      shared  buff/cache   available
Mem:              5           4           0           0           1           1
Swap:             7           0           7

~~~

#### 11. bash

~~~
cd /testbed; cat src/vs/editor/common/modes/supports.ts; grep -n "class StandardAutoClosingPairConditional" -A75 src/vs/editor/common/modes/languageConfiguration.ts; sed -n 270,300p src/vs/editor/common/modes/languageConfigurationRegistry.ts; cat src/vs/editor/common/model/textModelTokens.ts; grep -n "isQuote" -r src/vs --include=*.ts; sed -n 420,430p src/vs/editor/common/controller/cursorCommon.ts
~~~

**Result 11**

~~~
exit code 0, 0.8s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { LineTokens } from 'vs/editor/common/core/lineTokens';
import { StandardTokenType } from 'vs/editor/common/modes';

export function createScopedLineTokens(context: LineTokens, offset: number): ScopedLineTokens {
	let tokenCount = context.getCount();
	let tokenIndex = context.findTokenIndexAtOffset(offset);
	let desiredLanguageId = context.getLanguageId(tokenIndex);

	let lastTokenIndex = tokenIndex;
	while (lastTokenIndex + 1 < tokenCount && context.getLanguageId(lastTokenIndex + 1) === desiredLanguageId) {
		lastTokenIndex++;
	}

	let firstTokenIndex = tokenIndex;
	while (firstTokenIndex > 0 && context.getLanguageId(firstTokenIndex - 1) === desiredLanguageId) {
		firstTokenIndex--;
	}

	return new ScopedLineTokens(
		context,
		desiredLanguageId,
		firstTokenIndex,
		lastTokenIndex + 1,
		context.getStartOffset(firstTokenIndex),
		context.getEndOffset(lastTokenIndex)
	);
}

export class ScopedLineTokens {
	_scopedLineTokensBrand: void = undefined;

	public readonly languageId: string;
	private readonly _actual: LineTokens;
	private readonly _firstTokenIndex: number;
	private readonly _lastTokenIndex: number;
	public readonly firstCharOffset: number;
	private readonly _lastCharOffset: number;

	constructor(
		actual: LineTokens,
		languageId: string,
		firstTokenIndex: number,
		lastTokenIndex: number,
		firstCharOffset: number,
		lastCharOffset: number
	) {
		this._actual = actual;
		this.languageId = languageId;
		this._firstTokenIndex = firstTokenIndex;
		this._lastTokenIndex = lastTokenIndex;
		this.firstCharOffset = firstCharOffset;
		this._lastCharOffset = lastCharOffset;
	}

	public getLineContent(): string {
		const actualLineContent = this._actual.getLineContent();
		return actualLineContent.substring(this.firstCharOffset, this._lastCharOffset);
	}

	public getActualLineContentBefore(offset: number): string {
		const actualLineContent = this._actual.getLineContent();
		return actualLineContent.substring(0, this.firstCharOffset + offset);
	}

	public getTokenCount(): number {
		return this._lastTokenIndex - this._firstTokenIndex;
	}

	public findTokenIndexAtOffset(offset: number): number {
		return this._actual.findTokenIndexAtOffset(offset + this.firstCharOffset) - this._firstTokenIndex;
	}

	public getStandardTokenType(tokenIndex: number): StandardTokenType {
		return this._actual.getStandardTokenType(tokenIndex + this._firstTokenIndex);
	}
}

const enum IgnoreBracketsInTokens {
	value = StandardTokenType.Comment | StandardTokenType.String | StandardTokenType.RegEx
}

export function ignoreBracketsInToken(standardTokenType: StandardTokenType): boolean {
	return (standardTokenType & IgnoreBracketsInTokens.value) !== 0;
}
270:export class StandardAutoClosingPairConditional {
271-	_standardAutoClosingPairConditionalBrand: void = undefined;
272-
273-	readonly open: string;
274-	readonly close: string;
275-	private readonly _standardTokenMask: number;
276-
277-	constructor(source: IAutoClosingPairConditional) {
278-		this.open = source.open;
279-		this.close = source.close;
280-
281-		// initially allowed in all tokens
282-		this._standardTokenMask = 0;
283-
284-		if (Array.isArray(source.notIn)) {
285-			for (let i = 0, len = source.notIn.length; i < len; i++) {
286-				const notIn: string = source.notIn[i];
287-				switch (notIn) {
288-					case 'string':
289-						this._standardTokenMask |= StandardTokenType.String;
290-						break;
291-					case 'comment':
292-						this._standardTokenMask |= StandardTokenType.Comment;
293-						break;
294-					case 'regex':
295-						this._standardTokenMask |= StandardTokenType.RegEx;
296-						break;
297-				}
298-			}
299-		}
300-	}
301-
302-	public isOK(standardToken: StandardTokenType): boolean {
303-		return (this._standardTokenMask & <number>standardToken) === 0;
304-	}
305-}
306-
307-/**
308- * @internal
309- */
310-export class AutoClosingPairs {
311-	// it is useful to be able to get pairs using either end of open and close
312-
313-	/** Key is first character of open */
314-	public readonly autoClosingPairsOpenByStart: Map<string, StandardAutoClosingPairConditional[]>;
315-	/** Key is last character of open */
316-	public readonly autoClosingPairsOpenByEnd: Map<string, StandardAutoClosingPairConditional[]>;
317-	/** Key is first character of close */
318-	public readonly autoClosingPairsCloseByStart: Map<string, StandardAutoClosingPairConditional[]>;
319-	/** Key is last character of close */
320-	public readonly autoClosingPairsCloseByEnd: Map<string, StandardAutoClosingPairConditional[]>;
321-	/** Key is close. Only has pairs that are a single character */
322-	public readonly autoClosingPairsCloseSingleChar: Map<string, StandardAutoClosingPairConditional[]>;
323-
324-	constructor(autoClosingPairs: StandardAutoClosingPairConditional[]) {
325-		this.autoClosingPairsOpenByStart = new Map<string, StandardAutoClosingPairConditional[]>();
326-		this.autoClosingPairsOpenByEnd = new Map<string, StandardAutoClosingPairConditional[]>();
327-		this.autoClosingPairsCloseByStart = new Map<string, StandardAutoClosingPairConditional[]>();
328-		this.autoClosingPairsCloseByEnd = new Map<string, StandardAutoClosingPairConditional[]>();
329-		this.autoClosingPairsCloseSingleChar = new Map<string, StandardAutoClosingPairConditional[]>();
330-		for (const pair of autoClosingPairs) {
331-			appendEntry(this.autoClosingPairsOpenByStart, pair.open.charAt(0), pair);
332-			appendEntry(this.autoClosingPairsOpenByEnd, pair.open.charAt(pair.open.length - 1), pair);
333-			appendEntry(this.autoClosingPairsCloseByStart, pair.close.charAt(0), pair);
334-			appendEntry(this.autoClosingPairsCloseByEnd, pair.c
...[1383841 characters omitted]...
"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAENOTEMPTY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAENOTSOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEOPNOTSUPP","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPFNOSUPPORT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROCLIM","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROTONOSUPPORT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROTOTYPE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEPROVIDERFAILEDINIT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEREFUSED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEREMOTE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAESHUTDOWN","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAESOCKTNOSUPPORT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAESTALE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAETIMEDOUT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAETOOMANYREFS","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEUSERS","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAEWOULDBLOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSANOTINITIALISED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASERVICE_NOT_FOUND","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASYSCALLFAILURE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASYSNOTREADY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSATYPE_NOT_FOUND","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAVERNOTSUPPORTED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"X_OK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"x01","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x02","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x03","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x04","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x05","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x06","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x07","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x08","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x09","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x10","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x11","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x12","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x13","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x14","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x15","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x16","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x17","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x18","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x19","kind":"const","kindModifiers":"","sortText":"4"},{"name":"xdescribe","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"xdgRuntimeDir","kind":"const","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/platform/environment/node/environmentService"},{"name":"xit","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLDocument","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequest","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequestEventTarget","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequestUpload","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLSerializer","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathEvaluator","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathExpression","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathResult","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XSLTProcessor","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"yield","kind":"keyword","kindModifiers":"","sortText":"4"},{"name":"Z_ASCII","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BEST_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BEST_SPEED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BINARY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BLOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BUF_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DATA_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFAULT_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFAULT_STRATEGY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFLATED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_ERRNO","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FILTERED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FINISH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FIXED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FULL_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_HUFFMAN_ONLY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_MEM_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NEED_DICT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NO_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NO_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_OK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_PARTIAL_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_RLE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_STREAM_END","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_STREAM_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_SYNC_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_TEXT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_TREES","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_UNKNOWN","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_VERSION_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"zip","kind":"function","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/base/node/zip"},{"name":"ZipFile","kind":"class","kindModifiers":"export,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/@types/yauzl/index"},{"name":"ZipFile","kind":"class","kindModifiers":"export,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/@types/yazl/index"},{"name":"ZoneWidget","kind":"class","kindModifiers":"abstract,export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/editor/contrib/zoneWidget/zoneWidget"},{"name":"ZoomInAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"},{"name":"ZoomOutAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"},{"name":"ZoomResetAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"}]}}';
	}
}

export function isQuote(ch: string): boolean {
	return (ch === '\'' || ch === '"' || ch === '`');
}

~~~

#### 12. bash

~~~
cd /testbed; grep -n "getLineTokens\|forceTokenization\|isCheapToTokenize\|tokenizeIfCheap\|_tokenization\b\|getLanguageIdAtPosition" -r src/vs/editor/common/model.ts src/vs/editor/common/model/textModel.ts src/vs/editor/common/model/tokensStore.ts; grep -n "getTokens(" -A25 src/vs/editor/common/model/tokensStore.ts; for f in julia markdown-basics php sql go shellscript ruby perl python swift dart; do echo "== $f"; sed -n 1,45p extensions/$f/*language-configuration.json | grep -n '`\|Pairs'; done; grep -n "tokenize2\|tokenizeLine2" -B3 -A40 src/vs/workbench/services/textMate/browser/abstractTextMateService.ts | tail -70; grep -n "wordSeparators\|USUAL_WORD" -r src/vs/editor/common/model/wordHelper.ts; ls extensions/vscode-colorize-tests 2>/dev/null; grep -n "implements ITextModel\|ITextModel = {" -r src/vs | head
~~~

**Result 12**

~~~
exit code 0, 1.0s
src/vs/editor/common/model.ts:916:	forceTokenization(lineNumber: number): void;
src/vs/editor/common/model.ts:923:	tokenizeIfCheap(lineNumber: number): void;
src/vs/editor/common/model.ts:926:	 * Check if calling `forceTokenization` for this `lineNumber` will be cheap (time-wise).
src/vs/editor/common/model.ts:930:	isCheapToTokenize(lineNumber: number): boolean;
src/vs/editor/common/model.ts:934:	 * The tokens might be inaccurate. Use `forceTokenization` to ensure accurate tokens.
src/vs/editor/common/model.ts:937:	getLineTokens(lineNumber: number): LineTokens;
src/vs/editor/common/model.ts:952:	 * The result might be inaccurate. Use `forceTokenization` to ensure accurate tokens.
src/vs/editor/common/model.ts:955:	getLanguageIdAtPosition(lineNumber: number, column: number): string;
src/vs/editor/common/model/textModel.ts:314:	private readonly _tokenization: TextModelTokenization;
src/vs/editor/common/model/textModel.ts:417:		this._tokenization = new TextModelTokenization(this, this._modeService.languageIdCodec);
src/vs/editor/common/model/textModel.ts:433:		this._tokenization.dispose();
src/vs/editor/common/model/textModel.ts:2052:		this._tokenization.tokenizeViewport(startLineNumber, endLineNumber);
src/vs/editor/common/model/textModel.ts:2084:		this._tokenization.reset();
src/vs/editor/common/model/textModel.ts:2087:	public forceTokenization(lineNumber: number): void {
src/vs/editor/common/model/textModel.ts:2092:		this._tokenization.forceTokenization(lineNumber);
src/vs/editor/common/model/textModel.ts:2095:	public isCheapToTokenize(lineNumber: number): boolean {
src/vs/editor/common/model/textModel.ts:2096:		return this._tokenization.isCheapToTokenize(lineNumber);
src/vs/editor/common/model/textModel.ts:2099:	public tokenizeIfCheap(lineNumber: number): void {
src/vs/editor/common/model/textModel.ts:2100:		if (this.isCheapToTokenize(lineNumber)) {
src/vs/editor/common/model/textModel.ts:2101:			this.forceTokenization(lineNumber);
src/vs/editor/common/model/textModel.ts:2105:	public getLineTokens(lineNumber: number): LineTokens {
src/vs/editor/common/model/textModel.ts:2110:		return this._getLineTokens(lineNumber);
src/vs/editor/common/model/textModel.ts:2113:	private _getLineTokens(lineNumber: number): LineTokens {
src/vs/editor/common/model/textModel.ts:2140:	public getLanguageIdAtPosition(lineNumber: number, column: number): string {
src/vs/editor/common/model/textModel.ts:2142:		const lineTokens = this.getLineTokens(position.lineNumber);
src/vs/editor/common/model/textModel.ts:2156:		const lineTokens = this._getLineTokens(position.lineNumber);
src/vs/editor/common/model/textModel.ts:2229:		let lineTokens = this._getLineTokens(position.lineNumber);
src/vs/editor/common/model/textModel.ts:2285:		const lineTokens = this._getLineTokens(lineNumber);
src/vs/editor/common/model/textModel.ts:2416:			const lineTokens = this._getLineTokens(lineNumber);
src/vs/editor/common/model/textModel.ts:2504:			const lineTokens = this._getLineTokens(lineNumber);
src/vs/editor/common/model/textModel.ts:2561:			const lineTokens = this._getLineTokens(lineNumber);
src/vs/editor/common/model/textModel.ts:2639:			const lineTokens = this._getLineTokens(lineNumber);
src/vs/editor/common/model/textModel.ts:2768:			const lineTokens = this._getLineTokens(lineNumber);
src/vs/editor/common/model/tokensStore.ts:190:	public getLineTokens(deltaLine: number): LineTokens2 | null {
src/vs/editor/common/model/tokensStore.ts:580:	public getLineTokens(lineNumber: number): LineTokens2 | null {
src/vs/editor/common/model/tokensStore.ts:582:			return this.tokens.getLineTokens(lineNumber - this.startLineNumber);
src/vs/editor/common/model/tokensStore.ts:990:		const bTokens = pieces[pieceIndex].getLineTokens(lineNumber);
1115:	public getTokens(topLevelLanguageId: string, lineIndex: number, lineText: string): LineTokens {
1116-		let rawLineTokens: Uint32Array | ArrayBuffer | null = null;
1117-		if (lineIndex < this._len) {
1118-			rawLineTokens = this._lineTokens[lineIndex];
1119-		}
1120-
1121-		if (rawLineTokens !== null && rawLineTokens !== EMPTY_LINE_TOKENS) {
1122-			return new LineTokens(toUint32Array(rawLineTokens), lineText, this._languageIdCodec);
1123-		}
1124-
1125-		const lineTokens = new Uint32Array(2);
1126-		lineTokens[0] = lineText.length;
1127-		lineTokens[1] = getDefaultMetadata(this._languageIdCodec.encodeLanguageId(topLevelLanguageId));
1128-		return new LineTokens(lineTokens, lineText, this._languageIdCodec);
1129-	}
1130-
1131-	private static _massageTokens(topLevelLanguageId: LanguageId, lineTextLength: number, _tokens: Uint32Array | ArrayBuffer | null): Uint32Array | ArrayBuffer {
1132-
1133-		const tokens = _tokens ? toUint32Array(_tokens) : null;
1134-
1135-		if (lineTextLength === 0) {
1136-			let hasDifferentLanguageId = false;
1137-			if (tokens && tokens.length > 1) {
1138-				hasDifferentLanguageId = (TokenMetadata.getLanguageId(tokens[1]) !== topLevelLanguageId);
1139-			}
1140-
== julia
11:	"autoClosingPairs": [
15:		["`", "`"],
18:	"surroundingPairs": [
23:		["`", "`"]
32:		"increaseIndentPattern": "^(\\s*|.*=\\s*|.*@\\w*\\s*)[\\w\\s]*(?:[\"'`][^\"'`]*[\"'`])*[\\w\\s]*\\b(if|while|for|function|macro|(mutable\\s+)?struct|abstract\\s+type|primitive\\s+type|let|quote|try|begin|.*\\)\\s*do|else|elseif|catch|finally)\\b(?!(?:.*\\bend\\b[^\\]]*)|(?:[^\\[]*\\].*)$).*$",
== markdown-basics
15:	"colorizedBracketPairs": [
17:	"autoClosingPairs": [
38:	"surroundingPairs": [
41:		["`", "`"],
== php
11:	"autoClosingPairs": [
19:	"surroundingPairs": [
25:		["`", "`"]
37:	"wordPattern": "(-?\\d*\\.\\d\\w*)|([^\\-\\`\\~\\!\\@\\#\\%\\^\\&\\*\\(\\)\\=\\+\\[\\{\\]\\}\\\\\\|\\;\\:\\'\\\"\\,\\.\\<\\>\\/\\?\\s]+)",
== sql
11:	"autoClosingPairs": [
19:	"surroundingPairs": [
25:		["`", "`"]
== go
11:	"autoClosingPairs": [
15:		{ "open": "`", "close": "`", "notIn": ["string"]},
19:	"surroundingPairs": [
25:		["`", "`"]
28:		"increaseIndentPattern": "^.*(\\bcase\\b.*:|\\bdefault\\b:|(\\b(func|if|else|switch|select|for|struct)\\b.*)?{[^}\"'`]*|\\([^)\"'`]*)$",
== shellscript
10:	"autoClosingPairs": [
16:		{ "open": "`", "close": "`", "notIn": ["string"] }
18:	"surroundingPairs": [
24:		["`", "`"]
== ruby
11:	"autoClosingPairs": [
17:		{ "open": "`", "close": "`", "notIn": ["string"] }
19:	"surroundingPairs": [
25:		["`", "`"]
== perl
10:	"autoClosingPairs": [
16:		{ "open": "`", "close": "`", "notIn": ["string"] }
18:	"surroundingPairs": [
24:		["`", "`"]
42:	"autoClosingPairs": [
== python
11:	"autoClosingPairs": [
33:		{ "open": "`", "close": "`", "notIn": ["string"] }
35:	"surroundingPairs": [
41:		["`", "`"]
== swift
11:	"autoClosingPairs": [
17:		{ "open": "`", "close": "`", "notIn": ["string"] }
19:	"surroundingPairs": [
25:		["`", "`"]
== dart
11:	"autoClosingPairs": [
17:		{ "open": "`", "close": "`", "notIn": ["string", "comment"] },
20:	"surroundingPairs": [
27:		["`", "`"]
447-		throw new Error('Not supported!');
448-	}
449-
450:	tokenize2(line: string, hasEOL: boolean, state: StackElement, offsetDelta: number): TokenizationResult2 {
451-		if (offsetDelta !== 0) {
452-			throw new Error('Unexpected: offsetDelta should be 0.');
453-		}
454-
455-		// Do not attempt to tokenize if a line is too long
456-		if (line.length >= this._maxTokenizationLineLength) {
457-			return nullTokenize2(this._encodedLanguageId, line, state, offsetDelta);
458-		}
459-
460:		return this._actual.tokenize2(line, state);
461-	}
462-}
463-
464-class TMTokenization extends Disposable {
465-
466-	private readonly _grammar: IGrammar;
467-	private readonly _containsEmbeddedLanguages: boolean;
468-	private readonly _seenLanguages: boolean[];
469-	private readonly _initialState: StackElement;
470-
471-	private readonly _onDidEncounterLanguage: Emitter<LanguageId> = this._register(new Emitter<LanguageId>());
472-	public readonly onDidEncounterLanguage: Event<LanguageId> = this._onDidEncounterLanguage.event;
473-
474-	constructor(grammar: IGrammar, initialState: StackElement, containsEmbeddedLanguages: boolean) {
475-		super();
476-		this._grammar = grammar;
477-		this._initialState = initialState;
478-		this._containsEmbeddedLanguages = containsEmbeddedLanguages;
479-		this._seenLanguages = [];
480-	}
481-
482-	public getInitialState(): IState {
483-		return this._initialState;
484-	}
485-
486:	public tokenize2(line: string, state: StackElement): TokenizationResult2 {
487:		let textMateResult = this._grammar.tokenizeLine2(line, state);
488-
489-		if (this._containsEmbeddedLanguages) {
490-			let seenLanguages = this._seenLanguages;
491-			let tokens = textMateResult.tokens;
492-
493-			// Must check if any of the embedded languages was hit
494-			for (let i = 0, len = (tokens.length >>> 1); i < len; i++) {
495-				let metadata = tokens[(i << 1) + 1];
496-				let languageId = TokenMetadata.getLanguageId(metadata);
497-
498-				if (!seenLanguages[languageId]) {
499-					seenLanguages[languageId] = true;
500-					this._onDidEncounterLanguage.fire(languageId);
501-				}
502-			}
503-		}
504-
505-		let endState: StackElement;
506-		// try to save an object if possible
507-		if (state.equals(textMateResult.ruleStack)) {
508-			endState = state;
509-		} else {
510-			endState = textMateResult.ruleStack;
511-
512-		}
513-
514-		return new TokenizationResult2(textMateResult.tokens, endState);
515-	}
516-}
8:export const USUAL_WORD_SEPARATORS = '`~!@#$%^&*()-=+[{]}\\|;:\'",.<>/?';
19:	for (const sep of USUAL_WORD_SEPARATORS) {
media
node_modules
package.json
producticons
src
test
tsconfig.json
yarn.lock
src/vs/editor/standalone/browser/simpleServices.ts:115:export class SimpleEditorModelResolverService implements ITextModelService {
src/vs/workbench/services/textmodelResolver/common/textModelResolverService.ts:172:export class TextModelResolverService extends Disposable implements ITextModelService {
src/vs/workbench/contrib/bulkEdit/browser/preview/bulkEditPreview.ts:351:export class BulkEditPreviewProvider implements ITextModelContentProvider {
src/vs/workbench/contrib/files/browser/fileActions.ts:753:class ClipboardContentProvider implements ITextModelContentProvider {
src/vs/workbench/contrib/files/common/files.ts:128:export class TextFileContentProvider extends Disposable implements ITextModelContentProvider {
src/vs/workbench/contrib/userDataSync/browser/userDataSync.ts:1286:class UserDataRemoteContentProvider implements ITextModelContentProvider {
src/vs/workbench/contrib/notebook/browser/notebook.contribution.ts:233:class CellContentProvider implements ITextModelContentProvider {
src/vs/workbench/contrib/performance/browser/perfviewEditor.ts:78:class PerfModelContentProvider implements ITextModelContentProvider {
src/vs/workbench/contrib/welcome/walkThrough/common/walkThroughContentProvider.ts:42:export class WalkThroughSnippetContentProvider implements ITextModelContentProvider, IWorkbenchContribution {
src/vs/workbench/contrib/search/browser/replaceService.ts:40:export class ReplacePreviewContentProvider implements ITextModelContentProvider, IWorkbenchContribution {

~~~

#### 13. bash

~~~
cd /testbed; cat src/vs/editor/common/model/textModelTokens.ts | sed -n 1,620p; sed -n 1130,1165p src/vs/editor/common/model/tokensStore.ts
~~~

**Result 13**

~~~
exit code 0, 0.3s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as arrays from 'vs/base/common/arrays';
import { onUnexpectedError } from 'vs/base/common/errors';
import { LineTokens } from 'vs/editor/common/core/lineTokens';
import { Position } from 'vs/editor/common/core/position';
import { IRange } from 'vs/editor/common/core/range';
import { TokenizationResult2 } from 'vs/editor/common/core/token';
import { ILanguageIdCodec, IState, ITokenizationSupport, TokenizationRegistry } from 'vs/editor/common/modes';
import { nullTokenize2 } from 'vs/editor/common/modes/nullMode';
import { TextModel } from 'vs/editor/common/model/textModel';
import { Disposable } from 'vs/base/common/lifecycle';
import { StopWatch } from 'vs/base/common/stopwatch';
import { MultilineTokensBuilder, countEOL } from 'vs/editor/common/model/tokensStore';
import * as platform from 'vs/base/common/platform';

const enum Constants {
	CHEAP_TOKENIZATION_LENGTH_LIMIT = 2048
}

export class TokenizationStateStore {
	private _beginState: (IState | null)[];
	private _valid: boolean[];
	private _len: number;
	private _invalidLineStartIndex: number;

	constructor() {
		this._beginState = [];
		this._valid = [];
		this._len = 0;
		this._invalidLineStartIndex = 0;
	}

	private _reset(initialState: IState | null): void {
		this._beginState = [];
		this._valid = [];
		this._len = 0;
		this._invalidLineStartIndex = 0;

		if (initialState) {
			this._setBeginState(0, initialState);
		}
	}

	public flush(initialState: IState | null): void {
		this._reset(initialState);
	}

	public get invalidLineStartIndex() {
		return this._invalidLineStartIndex;
	}

	private _invalidateLine(lineIndex: number): void {
		if (lineIndex < this._len) {
			this._valid[lineIndex] = false;
		}

		if (lineIndex < this._invalidLineStartIndex) {
			this._invalidLineStartIndex = lineIndex;
		}
	}

	private _isValid(lineIndex: number): boolean {
		if (lineIndex < this._len) {
			return this._valid[lineIndex];
		}
		return false;
	}

	public getBeginState(lineIndex: number): IState | null {
		if (lineIndex < this._len) {
			return this._beginState[lineIndex];
		}
		return null;
	}

	private _ensureLine(lineIndex: number): void {
		while (lineIndex >= this._len) {
			this._beginState[this._len] = null;
			this._valid[this._len] = false;
			this._len++;
		}
	}

	private _deleteLines(start: number, deleteCount: number): void {
		if (deleteCount === 0) {
			return;
		}
		if (start + deleteCount > this._len) {
			deleteCount = this._len - start;
		}
		this._beginState.splice(start, deleteCount);
		this._valid.splice(start, deleteCount);
		this._len -= deleteCount;
	}

	private _insertLines(insertIndex: number, insertCount: number): void {
		if (insertCount === 0) {
			return;
		}
		const beginState: (IState | null)[] = [];
		const valid: boolean[] = [];
		for (let i = 0; i < insertCount; i++) {
			beginState[i] = null;
			valid[i] = false;
		}
		this._beginState = arrays.arrayInsert(this._beginState, insertIndex, beginState);
		this._valid = arrays.arrayInsert(this._valid, insertIndex, valid);
		this._len += insertCount;
	}

	private _setValid(lineIndex: number, valid: boolean): void {
		this._ensureLine(lineIndex);
		this._valid[lineIndex] = valid;
	}

	private _setBeginState(lineIndex: number, beginState: IState | null): void {
		this._ensureLine(lineIndex);
		this._beginState[lineIndex] = beginState;
	}

	public setEndState(linesLength: number, lineIndex: number, endState: IState): void {
		this._setValid(lineIndex, true);
		this._invalidLineStartIndex = lineIndex + 1;

		// Check if this was the last line
		if (lineIndex === linesLength - 1) {
			return;
		}

		// Check if the end state has changed
		const previousEndState = this.getBeginState(lineIndex + 1);
		if (previousEndState === null || !endState.equals(previousEndState)) {
			this._setBeginState(lineIndex + 1, endState);
			this._invalidateLine(lineIndex + 1);
			return;
		}

		// Perhaps we can skip tokenizing some lines...
		let i = lineIndex + 1;
		while (i < linesLength) {
			if (!this._isValid(i)) {
				break;
			}
			i++;
		}
		this._invalidLineStartIndex = i;
	}

	public setFakeTokens(lineIndex: number): void {
		this._setValid(lineIndex, false);
	}

	//#region Editing

	public applyEdits(range: IRange, eolCount: number): void {
		const deletingLinesCnt = range.endLineNumber - range.startLineNumber;
		const insertingLinesCnt = eolCount;
		const editingLinesCnt = Math.min(deletingLinesCnt, insertingLinesCnt);

		for (let j = editingLinesCnt; j >= 0; j--) {
			this._invalidateLine(range.startLineNumber + j - 1);
		}

		this._acceptDeleteRange(range);
		this._acceptInsertText(new Position(range.startLineNumber, range.startColumn), eolCount);
	}

	private _acceptDeleteRange(range: IRange): void {

		const firstLineIndex = range.startLineNumber - 1;
		if (firstLineIndex >= this._len) {
			return;
		}

		this._deleteLines(range.startLineNumber, range.endLineNumber - range.startLineNumber);
	}

	private _acceptInsertText(position: Position, eolCount: number): void {

		const lineIndex = position.lineNumber - 1;
		if (lineIndex >= this._len) {
			return;
		}

		this._insertLines(position.lineNumber, eolCount);
	}

	//#endregion
}

export class TextModelTokenization extends Disposable {

	private readonly _tokenizationStateStore: TokenizationStateStore;
	private _isDisposed: boolean;
	private _tokenizationSupport: ITokenizationSupport | null;

	constructor(
		private readonly _textModel: TextModel,
		private readonly _languageIdCodec: ILanguageIdCodec
	) {
		super();
		this._isDisposed = false;
		this._tokenizationStateStore = new TokenizationStateStore();
		this._tokenizationSupport = null;

		this._register(TokenizationRegistry.onDidChange((e) => {
			const languageId = this._textModel.getLanguageId();
			if (e.changedLanguages.indexOf(languageId) === -1) {
				return;
			}

			this._resetTokenizationState();
			this._textModel.clearTokens();
		}));

		this._register(this._textModel.onDidChangeContentFast((e) => {
			if (e.isFlush) {
				this._resetTokenizationState();
				return;
			}
			for (let i = 0, len = e.changes.length; i < len; i++) {
				const change = e.changes[i];
				const [eolCount] = countEOL(change.text);
				this._tokenizationStateStore.applyEdits(change.range, eolCount);
			}

			this._beginBackgroundTokenization();
		}));

		this._register(this._textModel.onDidChangeAttached(() => {
			this._beginBackgroundTokenization();
		}));

		this._register(this._textModel.onDidChangeLanguage(() => {
			this._resetTokenizationState();
			this._textModel.clearTokens();
		}));

		this._resetTokenizationState();
	}

	public override dispose(): void {
		this._isDisposed = true;
		super.dispose();
	}

	private _resetTokenizationState(): void {
		const [tokenizationSupport, initialState] = initializeTokenization(this._textModel);
		this._tokenizationSupport = tokenizationSupport;
		this._tokenizationStateStore.flush(initialState);
		this._beginBackgroundTokenization();
	}

	private _beginBackgroundTokenization(): void {
		if (this._textModel.isAttachedToEditor() && this._hasLinesToTokenize()) {
			platform.setImmediate(() => {
				if (this._isDisposed) {
					// disposed in the meantime
					return;
				}
				this._revalidateTokensNow();
			});
		}
	}

	private _revalidateTokensNow(): void {
		const textModelLastLineNumber = this._textModel.getLineCount();

		const MAX_ALLOWED_TIME = 1;
		const builder = new MultilineTokensBuilder();
		const sw = StopWatch.create(false);
		let tokenizedLineNumber = -1;

		while (this._hasLinesToTokenize()) {
			if (sw.elapsed() > MAX_ALLOWED_TIME) {
				// Stop if MAX_ALLOWED_TIME is reached
				break;
			}

			tokenizedLineNumber = this._tokenizeOneInvalidLine(builder);

			if (tokenizedLineNumber >= textModelLastLineNumber) {
				break;
			}
		}

		this._beginBackgroundTokenization();
		this._textModel.setTokens(builder.tokens, !this._hasLinesToTokenize());
	}

	public tokenizeViewport(startLineNumber: number, endLineNumber: number): void {
		const builder = new MultilineTokensBuilder();
		this._tokenizeViewport(builder, startLineNumber, endLineNumber);
		this._textModel.setTokens(builder.tokens, !this._hasLinesToTokenize());
	}

	public reset(): void {
		this._resetTokenizationState();
		this._textModel.clearTokens();
	}

	public forceTokenization(lineNumber: number): void {
		const builder = new MultilineTokensBuilder();
		this._updateTokensUntilLine(builder, lineNumber);
		this._textModel.setTokens(builder.tokens, !this._hasLinesToTokenize());
	}

	public isCheapToTokenize(lineNumber: number): boolean {
		if (!this._tokenizationSupport) {
			return true;
		}

		const firstInvalidLineNumber = this._tokenizationStateStore.invalidLineStartIndex + 1;
		if (lineNumber > firstInvalidLineNumber) {
			return false;
		}

		if (lineNumber < firstInvalidLineNumber) {
			return true;
		}

		if (this._textModel.getLineLength(lineNumber) < Constants.CHEAP_TOKENIZATION_LENGTH_LIMIT) {
			return true;
		}

		return false;
	}

	private _hasLinesToTokenize(): boolean {
		if (!this._tokenizationSupport) {
			return false;
		}
		return (this._tokenizationStateStore.invalidLineStartIndex < this._textModel.getLineCount());
	}

	private _tokenizeOneInvalidLine(builder: MultilineTokensBuilder): number {
		if (!this._hasLinesToTokenize()) {
			return this._textModel.getLineCount() + 1;
		}
		const lineNumber = this._tokenizationStateStore.invalidLineStartIndex + 1;
		this._updateTokensUntilLine(builder, lineNumber);
		return lineNumber;
	}

	private _updateTokensUntilLine(builder: MultilineTokensBuilder, lineNumber: number): void {
		if (!this._tokenizationSupport) {
			return;
		}
		const languageId = this._textModel.getLanguageId();
		const linesLength = this._textModel.getLineCount();
		const endLineIndex = lineNumber - 1;

		// Validate all states up to and including endLineIndex
		for (let lineIndex = this._tokenizationStateStore.invalidLineStartIndex; lineIndex <= endLineIndex; lineIndex++) {
			const text = this._textModel.getLineContent(lineIndex + 1);
			const lineStartState = this._tokenizationStateStore.getBeginState(lineIndex);

			const r = safeTokenize(this._languageIdCodec, languageId, this._tokenizationSupport, text, true, lineStartState!);
			builder.add(lineIndex + 1, r.tokens);
			this._tokenizationStateStore.setEndState(linesLength, lineIndex, r.endState);
			lineIndex = this._tokenizationStateStore.invalidLineStartIndex - 1; // -1 because the outer loop increments it
		}
	}

	private _tokenizeViewport(builder: MultilineTokensBuilder, startLineNumber: number, endLineNumber: number): void {
		if (!this._tokenizationSupport) {
			// nothing to do
			return;
		}

		if (endLineNumber <= this._tokenizationStateStore.invalidLineStartIndex) {
			// nothing to do
			return;
		}

		if (startLineNumber <= this._tokenizationStateStore.invalidLineStartIndex) {
			// tokenization has reached the viewport start...
			this._updateTokensUntilLine(builder, endLineNumber);
			return;
		}

		let nonWhitespaceColumn = this._textModel.getLineFirstNonWhitespaceColumn(startLineNumber);
		const fakeLines: string[] = [];
		let initialState: IState | null = null;
		for (let i = startLineNumber - 1; nonWhitespaceColumn > 1 && i >= 1; i--) {
			const newNonWhitespaceIndex = this._textModel.getLineFirstNonWhitespaceColumn(i);

			if (newNonWhitespaceIndex === 0) {
				continue;
			}

			if (newNonWhitespaceIndex < nonWhitespaceColumn) {
				initialState = this._tokenizationStateStore.getBeginState(i - 1);
				if (initialState) {
					break;
				}
				fakeLines.push(this._textModel.getLineContent(i));
				nonWhitespaceColumn = newNonWhitespaceIndex;
			}
		}

		if (!initialState) {
			initialState = this._tokenizationSupport.getInitialState();
		}

		const languageId = this._textModel.getLanguageId();
		let state = initialState;
		for (let i = fakeLines.length - 1; i >= 0; i--) {
			const r = safeTokenize(this._languageIdCodec, languageId, this._tokenizationSupport, fakeLines[i], false, state);
			state = r.endState;
		}

		for (let lineNumber = startLineNumber; lineNumber <= endLineNumber; lineNumber++) {
			const text = this._textModel.getLineContent(lineNumber);
			const r = safeTokenize(this._languageIdCodec, languageId, this._tokenizationSupport, text, true, state);
			builder.add(lineNumber, r.tokens);
			this._tokenizationStateStore.setFakeTokens(lineNumber - 1);
			state = r.endState;
		}
	}
}

function initializeTokenization(textModel: TextModel): [ITokenizationSupport | null, IState | null] {
	const languageId = textModel.getLanguageId();
	let tokenizationSupport = (
		textModel.isTooLargeForTokenization()
			? null
			: TokenizationRegistry.get(languageId)
	);
	let initialState: IState | null = null;
	if (tokenizationSupport) {
		try {
			initialState = tokenizationSupport.getInitialState();
		} catch (e) {
			onUnexpectedError(e);
			tokenizationSupport = null;
		}
	}
	return [tokenizationSupport, initialState];
}

function safeTokenize(languageIdCodec: ILanguageIdCodec, languageId: string, tokenizationSupport: ITokenizationSupport | null, text: string, hasEOL: boolean, state: IState): TokenizationResult2 {
	let r: TokenizationResult2 | null = null;

	if (tokenizationSupport) {
		try {
			r = tokenizationSupport.tokenize2(text, hasEOL, state.clone(), 0);
		} catch (e) {
			onUnexpectedError(e);
		}
	}

	if (!r) {
		r = nullTokenize2(languageIdCodec.encodeLanguageId(languageId), text, state, 0);
	}

	LineTokens.convertToEndOffset(r.tokens, text.length);
	return r;
}

	private static _massageTokens(topLevelLanguageId: LanguageId, lineTextLength: number, _tokens: Uint32Array | ArrayBuffer | null): Uint32Array | ArrayBuffer {

		const tokens = _tokens ? toUint32Array(_tokens) : null;

		if (lineTextLength === 0) {
			let hasDifferentLanguageId = false;
			if (tokens && tokens.length > 1) {
				hasDifferentLanguageId = (TokenMetadata.getLanguageId(tokens[1]) !== topLevelLanguageId);
			}

			if (!hasDifferentLanguageId) {
				return EMPTY_LINE_TOKENS;
			}
		}

		if (!tokens || tokens.length === 0) {
			const tokens = new Uint32Array(2);
			tokens[0] = lineTextLength;
			tokens[1] = getDefaultMetadata(topLevelLanguageId);
			return tokens.buffer;
		}

		// Ensure the last token covers the end of the text
		tokens[tokens.length - 2] = lineTextLength;

		if (tokens.byteOffset === 0 && tokens.byteLength === tokens.buffer.byteLength) {
			// Store directly the ArrayBuffer pointer to save an object
			return tokens.buffer;
		}
		return tokens;
	}

	private _ensureLine(lineIndex: number): void {
		while (lineIndex >= this._len) {
			this._lineTokens[this._len] = null;

~~~

#### 14. bash

~~~
cd /testbed; sed -n 2040,2170p src/vs/editor/common/model/textModel.ts; sed -n 880,960p src/vs/editor/common/model.ts; sed -n 1,60p src/vs/editor/test/browser/controller/cursor.test.ts; grep -n "TokenizationRegistry\|tokenize2" src/vs/editor/test/browser/controller/cursor.test.ts; grep -n "forceTokenization\|isCheapToTokenize" src/vs/monaco.d.ts; cat .gitignore; ls -a / /root | head -60; cat build/lib/compilation.js | sed -n 1,75p
~~~

**Result 14**

~~~
exit code 0, 0.4s
		const changedRange = this._tokens2.setPartial(range, tokens);

		this._emitModelTokensChangedEvent({
			tokenizationSupportChanged: false,
			semanticTokensApplied: true,
			ranges: [{ fromLineNumber: changedRange.startLineNumber, toLineNumber: changedRange.endLineNumber }]
		});
	}

	public tokenizeViewport(startLineNumber: number, endLineNumber: number): void {
		startLineNumber = Math.max(1, startLineNumber);
		endLineNumber = Math.min(this._buffer.getLineCount(), endLineNumber);
		this._tokenization.tokenizeViewport(startLineNumber, endLineNumber);
	}

	public clearTokens(): void {
		this._tokens.flush();
		this._emitModelTokensChangedEvent({
			tokenizationSupportChanged: true,
			semanticTokensApplied: false,
			ranges: [{
				fromLineNumber: 1,
				toLineNumber: this._buffer.getLineCount()
			}]
		});
	}

	public clearSemanticTokens(): void {
		this._tokens2.flush();

		this._emitModelTokensChangedEvent({
			tokenizationSupportChanged: false,
			semanticTokensApplied: false,
			ranges: [{ fromLineNumber: 1, toLineNumber: this.getLineCount() }]
		});
	}

	private _emitModelTokensChangedEvent(e: IModelTokensChangedEvent): void {
		if (!this._isDisposing) {
			this._onDidChangeTokens.fire(e);
		}
	}

	public resetTokenization(): void {
		this._tokenization.reset();
	}

	public forceTokenization(lineNumber: number): void {
		if (lineNumber < 1 || lineNumber > this.getLineCount()) {
			throw new Error('Illegal value for lineNumber');
		}

		this._tokenization.forceTokenization(lineNumber);
	}

	public isCheapToTokenize(lineNumber: number): boolean {
		return this._tokenization.isCheapToTokenize(lineNumber);
	}

	public tokenizeIfCheap(lineNumber: number): void {
		if (this.isCheapToTokenize(lineNumber)) {
			this.forceTokenization(lineNumber);
		}
	}

	public getLineTokens(lineNumber: number): LineTokens {
		if (lineNumber < 1 || lineNumber > this.getLineCount()) {
			throw new Error('Illegal value for lineNumber');
		}

		return this._getLineTokens(lineNumber);
	}

	private _getLineTokens(lineNumber: number): LineTokens {
		const lineText = this.getLineContent(lineNumber);
		const syntacticTokens = this._tokens.getTokens(this._languageId, lineNumber - 1, lineText);
		return this._tokens2.addSemanticTokens(lineNumber, syntacticTokens);
	}

	public getLanguageId(): string {
		return this._languageId;
	}

	public setMode(languageId: string): void {
		if (this._languageId === languageId) {
			// There's nothing to do
			return;
		}

		let e: IModelLanguageChangedEvent = {
			oldLanguage: this._languageId,
			newLanguage: languageId
		};

		this._languageId = languageId;

		this._onDidChangeLanguage.fire(e);
		this._onDidChangeLanguageConfiguration.fire({});
	}

	public getLanguageIdAtPosition(lineNumber: number, column: number): string {
		const position = this.validatePosition(new Position(lineNumber, column));
		const lineTokens = this.getLineTokens(position.lineNumber);
		return lineTokens.getLanguageId(lineTokens.findTokenIndexAtOffset(position.column - 1));
	}

	private getLanguageConfiguration(languageId: string): ResolvedLanguageConfiguration {
		return this._languageConfigurationService.getLanguageConfiguration(languageId);
	}

	// Having tokens allows implementing additional helper methods

	public getWordAtPosition(_position: IPosition): model.IWordAtPosition | null {
		this._assertNotDisposed();
		const position = this.validatePosition(_position);
		const lineContent = this.getLineContent(position.lineNumber);
		const lineTokens = this._getLineTokens(position.lineNumber);
		const tokenIndex = lineTokens.findTokenIndexAtOffset(position.column - 1);

		// (1). First try checking right biased word
		const [rbStartOffset, rbEndOffset] = TextModel._findLanguageBoundaries(lineTokens, tokenIndex);
		const rightBiasedWord = getWordAtText(
			position.column,
			this.getLanguageConfiguration(lineTokens.getLanguageId(tokenIndex)).getWordDefinition(),
			lineContent.substring(rbStartOffset, rbEndOffset),
			rbStartOffset
		);
		// Make sure the result touches the original passed in position
		if (rightBiasedWord && rightBiasedWord.startColumn <= _position.column && _position.column <= rightBiasedWord.endColumn) {
			return rightBiasedWord;
		}

	/**
	 * @internal
	 */
	setTokens(tokens: MultilineTokens[]): void;

	/**
	 * @internal
	 */
	setSemanticTokens(tokens: MultilineTokens2[] | null, isComplete: boolean): void;

	/**
	 * @internal
	 */
	setPartialSemanticTokens(range: Range, tokens: MultilineTokens2[] | null): void;

	/**
	 * @internal
	 */
	hasCompleteSemanticTokens(): boolean;

	/**
	 * @internal
	 */
	hasSomeSemanticTokens(): boolean;

	/**
	 * Flush all tokenization state.
	 * @internal
	 */
	resetTokenization(): void;

	/**
	 * Force tokenization information for `lineNumber` to be accurate.
	 * @internal
	 */
	forceTokenization(lineNumber: number): void;

	/**
	 * If it is cheap, force tokenization information for `lineNumber` to be accurate.
	 * This is based on a heuristic.
	 * @internal
	 */
	tokenizeIfCheap(lineNumber: number): void;

	/**
	 * Check if calling `forceTokenization` for this `lineNumber` will be cheap (time-wise).
	 * This is based on a heuristic.
	 * @internal
	 */
	isCheapToTokenize(lineNumber: number): boolean;

	/**
	 * Get the tokens for the line `lineNumber`.
	 * The tokens might be inaccurate. Use `forceTokenization` to ensure accurate tokens.
	 * @internal
	 */
	getLineTokens(lineNumber: number): LineTokens;

	/**
	 * Get the language associated with this model.
	 */
	getLanguageId(): string;

	/**
	 * Set the current language mode associated with the model.
	 * @internal
	 */
	setMode(languageId: string): void;

	/**
	 * Returns the real (inner-most) language mode at a given position.
	 * The result might be inaccurate. Use `forceTokenization` to ensure accurate tokens.
	 * @internal
	 */
	getLanguageIdAtPosition(lineNumber: number, column: number): string;

	/**
	 * Get the word under or besides `position`.
	 * @param position The position to look for a word.
	 * @return The word under or besides `position`. Might be null.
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
import { IState, ITokenizationSupport, TokenizationRegistry } from 'vs/editor/common/modes';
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
17:import { IState, ITokenizationSupport, TokenizationRegistry } from 'vs/editor/common/modes';
2444:			tokenize2: (line: string, hasEOL: boolean, state: IState): TokenizationResult2 => {
2450:		const languageRegistration = TokenizationRegistry.register(LANGUAGE_ID, tokenizationSupport);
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

/root:
.
..
.bashrc
.cache
.config
.gitconfig
.gnupg
.npm
.profile
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
'use strict';
Object.defineProperty(exports, "__esModule", { value: true });
exports.watchTask = exports.compileTask = void 0;
const es = require("event-stream");
const fs = require("fs");
const gulp = require("gulp");
const path = require("path");
const monacodts = require("./monaco-api");
const nls = require("./nls");
const reporter_1 = require("./reporter");
const util = require("./util");
const fancyLog = require("fancy-log");
const ansiColors = require("ansi-colors");
const os = require("os");
const watch = require('./watch');
const reporter = (0, reporter_1.createReporter)();
function getTypeScriptCompilerOptions(src) {
    const rootDir = path.join(__dirname, `../../${src}`);
    let options = {};
    options.verbose = false;
    options.sourceMap = true;
    if (process.env['VSCODE_NO_SOURCEMAP']) { // To be used by developers in a hurry
        options.sourceMap = false;
    }
    options.rootDir = rootDir;
    options.baseUrl = rootDir;
    options.sourceRoot = util.toFileUri(rootDir);
    options.newLine = /\r\n/.test(fs.readFileSync(__filename, 'utf8')) ? 0 : 1;
    return options;
}
function createCompile(src, build, emitError) {
    const tsb = require('gulp-tsb');
    const sourcemaps = require('gulp-sourcemaps');
    const projectPath = path.join(__dirname, '../../', src, 'tsconfig.json');
    const overrideOptions = Object.assign(Object.assign({}, getTypeScriptCompilerOptions(src)), { inlineSources: Boolean(build) });
    if (!build) {
        overrideOptions.inlineSourceMap = true;
    }
    const compilation = tsb.create(projectPath, overrideOptions, false, err => reporter(err));
    function pipeline(token) {
        const bom = require('gulp-bom');
        const utf8Filter = util.filter(data => /(\/|\\)test(\/|\\).*utf8/.test(data.path));
        const tsFilter = util.filter(data => /\.ts$/.test(data.path));
        const noDeclarationsFilter = util.filter(data => !(/\.d\.ts$/.test(data.path)));
        const input = es.through();
        const output = input
            .pipe(utf8Filter)
            .pipe(bom()) // this is required to preserve BOM in test files that loose it otherwise
            .pipe(utf8Filter.restore)
            .pipe(tsFilter)
            .pipe(util.loadSourcemaps())
            .pipe(compilation(token))
            .pipe(noDeclarationsFilter)
            .pipe(build ? nls.nls() : es.through())
            .pipe(noDeclarationsFilter.restore)
            .pipe(sourcemaps.write('.', {
            addComment: false,
            includeContent: !!build,
            sourceRoot: overrideOptions.sourceRoot
        }))
            .pipe(tsFilter.restore)
            .pipe(reporter.end(!!emitError));
        return es.duplex(input, output);
    }
    pipeline.tsProjectSrc = () => {
        return compilation.src({ base: src });
    };
    return pipeline;
}
function compileTask(src, out, build) {
    return function () {

~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/w && cat > /tmp/w/build.js <<'EOF'\n// transpile src -> /tmp/w/repo/out\nconst ts=require('/testbed/node_modules/typescript');const fs=require('fs'),path=require('path');\nconst cfg=ts.readConfigFile('/testbed/src/tsconfig.base.json',ts.sys.readFile).config.compilerOptions;\nconst co=ts.convertCompilerOptionsFromJson({...cfg,target:'es2020',module:'amd',removeComments:false,preserveConstEnums:true,isolatedModules:true},'/testbed/src').options;\nconst out='/tmp/w/repo/out';let n=0;\nfunction walk(d){for(const e of fs.readdirSync(d,{withFileTypes:true})){const p=path.join(d,e.name),o=path.join(out,path.relative('/testbed/src',p));\n if(e.isDirectory())walk(p);\n else{const t=o.replace(/\\.ts$/,'.js');if(e.name.endsWith('.d.ts'))continue;\n if(fs.existsSync(t)&&fs.statSync(t).mtimeMs>fs.statSync(p).mtimeMs)continue;\n fs.mkdirSync(path.dirname(o),{recursive:true});\n if(e.name.endsWith('.ts')){fs.writeFileSync(t,ts.transpileModule(fs.readFileSync(p,'utf8'),{compilerOptions:co,fileName:p}).outputText);n++}else fs.copyFileSync(p,o)}}}\nwalk('/testbed/src');console.log('transpiled',n);\nEOF\nmkdir -p /tmp/w/repo; ln -sfn /testbed/node_modules /tmp/w/repo/node_modules; cp -r test /tmp/w/repo/test; ln -sfn /testbed/src /tmp/w/repo/src; cp package.json product.json /tmp/w/repo/\ntime node /tmp/w/build.js && cd /tmp/w/repo && npx mocha test/unit/node/all.js --delay --ui tdd --run src/vs/editor/test/browser/controller/cursor.test.ts 2>&1 | tail -40; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 132.6s
transpiled 2844

real	2m6.125s
user	2m43.703s
sys	0m4.330s
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes =>
vs/editor/common/modes/languageFeatureRegistry =>
vs/base/common/event =>
vs/base/common/lifecycle =>
require =>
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

#### 16. bash

~~~
cd /testbed; sed -n 5,30p extensions/julia/language-configuration.json; sed -n 5,20p extensions/json/language-configuration.json; sed -n 2415,2480p src/vs/editor/test/browser/controller/cursor.test.ts; tail -60 src/vs/editor/test/browser/controller/cursor.test.ts; git log --oneline -5 -- extensions/julia/language-configuration.json; ls node_modules | grep -i "textmate\|onig"; ls extensions/javascript/syntaxes extensions/julia/syntaxes; grep -n "class TestCodeEditor\|usingCursor" -A12 src/vs/editor/test/browser/controller/cursor.test.ts | sed -n 1,30p
~~~

**Result 16**

~~~
exit code 0, 4.2s
	},
	"brackets": [
		["{", "}"],
		["[", "]"],
		["(", ")"]
	],
	"autoClosingPairs": [
		["{", "}"],
		["[", "]"],
		["(", ")"],
		["`", "`"],
		{ "open": "\"", "close": "\"", "notIn": ["string", "comment"] }
	],
	"surroundingPairs": [
		["{", "}"],
		["[", "]"],
		["(", ")"],
		["\"", "\""],
		["`", "`"]
	],
	"folding": {
		"markers": {
			"start": "^\\s*#region",
			"end": "^\\s*#endregion"
		}
	},
	},
	"brackets": [
		["{", "}"],
		["[", "]"]
	],
	"autoClosingPairs": [
		{ "open": "{", "close": "}", "notIn": ["string"] },
		{ "open": "[", "close": "]", "notIn": ["string"] },
		{ "open": "(", "close": ")", "notIn": ["string"] },
		{ "open": "'", "close": "'", "notIn": ["string"] },
		{ "open": "\"", "close": "\"", "notIn": ["string", "comment"] },
		{ "open": "`", "close": "`", "notIn": ["string", "comment"] }
	],
	"wordPattern": "(\"(?:[^\\\\\\\"]*(?:\\\\.)?)*\"?)|[^\\s{}\\[\\],:]+",
	"indentationRules": {
		"increaseIndentPattern": "({+(?=([^\"]*\"[^\"]*\")*[^\"}]*$))|(\\[+(?=([^\"]*\"[^\"]*\")*[^\"\\]]*$))",
		});
	});

	test('issue #44805: Should not be able to undo in readonly editor', () => {
		let model = createTextModel(
			[
				''
			].join('\n')
		);

		withTestCodeEditor(null, { readOnly: true, model: model }, (editor, viewModel) => {
			model.pushEditOperations([new Selection(1, 1, 1, 1)], [{
				range: new Range(1, 1, 1, 1),
				text: 'Hello world!'
			}], () => [new Selection(1, 1, 1, 1)]);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'Hello world!');

			CoreEditingCommands.Undo.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'Hello world!');
		});

		model.dispose();
	});

	test('issue #46314: ViewModel is out of sync with Model!', () => {

		const tokenizationSupport: ITokenizationSupport = {
			getInitialState: () => NULL_STATE,
			tokenize: undefined!,
			tokenize2: (line: string, hasEOL: boolean, state: IState): TokenizationResult2 => {
				return new TokenizationResult2(new Uint32Array(0), state);
			}
		};

		const LANGUAGE_ID = 'modelModeTest1';
		const languageRegistration = TokenizationRegistry.register(LANGUAGE_ID, tokenizationSupport);
		let model = createTextModel('Just text', undefined, LANGUAGE_ID);

		withTestCodeEditor(null, { model: model }, (editor1, cursor1) => {
			withTestCodeEditor(null, { model: model }, (editor2, cursor2) => {

				editor1.onDidChangeCursorPosition(() => {
					model.tokenizeIfCheap(1);
				});

				model.applyEdits([{ range: new Range(1, 1, 1, 1), text: '-' }]);
			});
		});

		languageRegistration.dispose();
		model.dispose();
	});

	test('issue #37967: problem replacing consecutive characters', () => {
		let model = createTextModel(
			[
				'const a = "foo";',
				'const b = ""'
			].join('\n')
		);

		withTestCodeEditor(null, { multiCursorMergeOverlapping: false, model: model }, (editor, viewModel) => {
			editor.setSelections([
				new Selection(1, 12, 1, 12),
				new Selection(1, 16, 1, 16),
				new Selection(2, 12, 2, 12),
			[
				''
			].join('\n'),
			{
				insertSpaces: false,
			}
		);

		withTestCodeEditor(null, { model: model }, (editor, viewModel) => {
			viewModel.type('a', 'keyboard');
			viewModel.type('b', 'keyboard');
			viewModel.type(' ', 'keyboard');
			viewModel.type(' ', 'keyboard');
			viewModel.type('c', 'keyboard');
			viewModel.type('d', 'keyboard');

			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'ab  cd', 'assert1');

			CoreEditingCommands.Undo.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'ab  ', 'assert2');

			CoreEditingCommands.Undo.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'ab', 'assert3');

			CoreEditingCommands.Undo.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), '', 'assert4');
		});

		model.dispose();
	});

	test('there is no undo stop after a single whitespace', () => {
		let model = createTextModel(
			[
				''
			].join('\n'),
			{
				insertSpaces: false,
			}
		);

		withTestCodeEditor(null, { model: model }, (editor, viewModel) => {
			viewModel.type('a', 'keyboard');
			viewModel.type('b', 'keyboard');
			viewModel.type(' ', 'keyboard');
			viewModel.type('c', 'keyboard');
			viewModel.type('d', 'keyboard');

			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'ab cd', 'assert1');

			CoreEditingCommands.Undo.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), 'ab', 'assert3');

			CoreEditingCommands.Undo.runEditorCommand(null, editor, null);
			assert.strictEqual(model.getValue(EndOfLinePreference.LF), '', 'assert4');
		});

		model.dispose();
	});
});
c18378655bd Add Julia indentation rules
b0ac7e40bbd add Julia grammar
vscode-oniguruma
vscode-textmate
extensions/javascript/syntaxes:
JavaScript.tmLanguage.json
JavaScriptReact.tmLanguage.json
Readme.md
Regular Expressions (JavaScript).tmLanguage

extensions/julia/syntaxes:
julia.tmLanguage.json
1653:		usingCursor({
1654-			text: [
1655-				'hello'
1656-			],
1657-			languageId: mode.languageId
1658-		}, (editor, model, viewModel) => {
1659-			moveTo(editor, viewModel, 1, 3, false);
1660-			moveTo(editor, viewModel, 1, 5, true);
1661-			assertCursor(viewModel, new Selection(1, 3, 1, 5));
1662-
1663-			viewModel.type('(', 'keyboard');
1664-			assertCursor(viewModel, new Selection(1, 4, 1, 6));
1665-
--
1698:		usingCursor({
1699-			text: [
1700-				'line1',
1701-				'line2'
1702-			],
1703-		}, (editor, model, viewModel) => {
1704-			moveTo(editor, viewModel, 2, 1, false);
1705-			moveTo(editor, viewModel, 2, 6, true);
1706-
1707-			viewModel.paste('line1\n', true);
1708-
1709-			assert.strictEqual(model.getLineContent(1), 'line1');
1710-			assert.strictEqual(model.getLineContent(2), 'line1');
--
1716:		usingCursor({
1717-			text: [

~~~

#### 17. bash

~~~
cat > /tmp/w/tm.js <<'EOF'
const R='/testbed/node_modules/';const vt=require(R+'vscode-textmate'),on=require(R+'vscode-oniguruma'),fs=require('fs');
(async()=>{await on.loadWASM(fs.readFileSync(R+'vscode-oniguruma/release/onig.wasm').buffer.slice(0)).catch(async e=>{const b=fs.readFileSync(R+'vscode-oniguruma/release/onig.wasm');await on.loadWASM(b.buffer.slice(b.byteOffset,b.byteOffset+b.length))});
const E='/testbed/extensions/';const map={'source.js':'javascript/syntaxes/JavaScript.tmLanguage.json','source.julia':'julia/syntaxes/julia.tmLanguage.json','source.yaml':'yaml/syntaxes/yaml.tmLanguage.json','source.shell':'shellscript/syntaxes/shell-unix-bash.tmLanguage.json','text.html.derivative':'html/syntaxes/html-derivative.tmLanguage.json','text.html.basic':'html/syntaxes/html.tmLanguage.json','source.go':'go/syntaxes/go.tmLanguage.json'};
const reg=new vt.Registry({onigLib:Promise.resolve({createOnigScanner:p=>new on.OnigScanner(p),createOnigString:s=>new on.OnigString(s)}),loadGrammar:async s=>map[s]?vt.parseRawGrammar(fs.readFileSync(E+map[s],'utf8'),'x.json'):null});
const T=['Other','Comment','String','','RegEx'];
for(const [s,lines] of [['source.js',['const Button = styled.button|']],['source.js',['const Button = styled.button`','  color: green;','|']],['source.js',['const t2 = `something ${t1}|']],['source.js',['const t2 = `something ${fn|}`']],['source.js',['/*','|']],['source.julia',['a = foo|']],['source.julia',['`ls foo|']],['source.julia',['`ls','|']],['source.yaml',['key: |']],['source.yaml',['- |']],['source.shell',['echo |']],['source.shell',['A=|']],['text.html.derivative',['<div id=|']],['source.go',['x := `a','|']]]){
 const g=await reg.loadGrammar(s);
 for(const ch of ['A',' ']){let st=vt.INITIAL,out;for(const l of lines){const i=l.indexOf('|');const t=i<0?l:l.replace('|',ch);const r=g.tokenizeLine2(t,st);st=r.ruleStack;if(i>=0){let m;for(let k=0;k<r.tokens.length;k+=2)if(r.tokens[k]<=i)m=r.tokens[k+1];out=T[(m>>>8)&7]}}
 console.log(s,JSON.stringify(lines),JSON.stringify(ch),out)}}
})().catch(e=>console.log(e));
EOF
node /tmp/w/tm.js
~~~

**Result 17**

~~~
exit code 0, 2.2s
source.js ["const Button = styled.button|"] "A" Other
source.js ["const Button = styled.button|"] " " Other
source.js ["const Button = styled.button`","  color: green;","|"] "A" String
source.js ["const Button = styled.button`","  color: green;","|"] " " String
source.js ["const t2 = `something ${t1}|"] "A" String
source.js ["const t2 = `something ${t1}|"] " " String
source.js ["const t2 = `something ${fn|}`"] "A" Other
source.js ["const t2 = `something ${fn|}`"] " " Other
source.js ["/*","|"] "A" Comment
source.js ["/*","|"] " " Comment
source.julia ["a = foo|"] "A" Other
source.julia ["a = foo|"] " " Other
source.julia ["`ls foo|"] "A" String
source.julia ["`ls foo|"] " " String
source.julia ["`ls","|"] "A" String
source.julia ["`ls","|"] " " String
source.yaml ["key: |"] "A" String
source.yaml ["key: |"] " " Other
source.yaml ["- |"] "A" String
source.yaml ["- |"] " " Other
source.shell ["echo |"] "A" Other
source.shell ["echo |"] " " Other
source.shell ["A=|"] "A" Other
source.shell ["A=|"] " " Other
text.html.derivative ["<div id=|"] "A" String
text.html.derivative ["<div id=|"] " " Other
source.go ["x := `a","|"] "A" String
source.go ["x := `a","|"] " " String

~~~

#### 18. bash

~~~
cd /testbed; grep -n "function usingCursor" -B12 -A25 src/vs/editor/test/browser/controller/cursor.test.ts; tail -5 <(sed -n 5990,6060p src/vs/editor/test/browser/controller/cursor.test.ts); sed -n 6010,6050p src/vs/editor/test/browser/controller/cursor.test.ts; cat src/vs/editor/test/common/mocks/mockMode.ts | head -30; grep -n "TOKEN_TYPE_OFFSET\|enum StandardTokenType" -A6 src/vs/editor/common/modes.ts; grep -rln "forceTokenization" src/vs --include=*.ts; ls src/vs/editor/test/common/model | head -50
~~~

**Result 18**

~~~
exit code 0, 1.7s
4529-		latexMode.dispose();
4530-		model.dispose();
4531-	});
4532-});
4533-
4534-interface ICursorOpts {
4535-	text: string[];
4536-	languageId?: string | null;
4537-	modelOpts?: IRelaxedTextModelCreationOptions;
4538-	editorOpts?: IEditorOptions;
4539-}
4540-
4541:function usingCursor(opts: ICursorOpts, callback: (editor: ITestCodeEditor, model: TextModel, viewModel: ViewModel) => void): void {
4542-	const model = createTextModel(opts.text.join('\n'), opts.modelOpts, opts.languageId);
4543-	const editorOptions: TestCodeEditorCreationOptions = opts.editorOpts || {};
4544-	editorOptions.model = model;
4545-	withTestCodeEditor(null, editorOptions, (editor, viewModel) => {
4546-		callback(editor, model, viewModel);
4547-	});
4548-	model.dispose();
4549-}
4550-
4551-class ElectricCharMode extends MockMode {
4552-
4553-	private static readonly _id = 'electricCharMode';
4554-
4555-	constructor() {
4556-		super(ElectricCharMode._id);
4557-		this._register(LanguageConfigurationRegistry.register(this.languageId, {
4558-			__electricCharacterSupport: {
4559-				docComment: { open: '/**', close: ' */' }
4560-			},
4561-			brackets: [
4562-				['{', '}'],
4563-				['[', ']'],
4564-				['(', ')']
4565-			]
4566-		}));
			viewModel.setSelections('test', [new Selection(1, 3, 1, 3)]);
			viewModel.type('first', 'keyboard');
			assert.strictEqual(model.getLineContent(1), 'A first line');
			assertCursor(viewModel, new Selection(1, 8, 1, 8));

		});
		model.dispose();
		mode.dispose();
	});

	test('issue #7100: Mouse word selection is strange when non-word character is at the end of line', () => {
		let model = createTextModel(
			[
				'before.a',
				'before',
				'hello:',
				'there:',
				'this is strange:',
				'here',
				'it',
				'is',
			].join('\n')
		);

		withTestCodeEditor(null, { model: model }, (editor, viewModel) => {
			CoreNavigationCommands.WordSelect.runEditorCommand(null, editor, {
				position: new Position(3, 7)
			});
			assertCursor(viewModel, new Selection(3, 7, 3, 7));

			CoreNavigationCommands.WordSelectDrag.runEditorCommand(null, editor, {
				position: new Position(4, 7)
			});
			assertCursor(viewModel, new Selection(3, 7, 4, 7));
		});

		model.dispose();
	});
});

suite('Undo stops', () => {

	test('there is an undo stop between typing and deleting left', () => {
		let model = createTextModel(
			[
				'A  line',
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { Event } from 'vs/base/common/event';
import { Disposable } from 'vs/base/common/lifecycle';
import { ModesRegistry } from 'vs/editor/common/modes/modesRegistry';
import { ILanguageSelection } from 'vs/editor/common/services/modeService';

export class MockMode extends Disposable {
	constructor(
		public readonly languageId: string
	) {
		super();
		this._register(ModesRegistry.registerLanguage({ id: languageId }));
	}
}

export class StaticLanguageSelector implements ILanguageSelection {
	readonly onDidChange: Event<string> = Event.None;
	constructor(public readonly languageId: string) { }
}
58:export const enum StandardTokenType {
59-	Other = 0,
60-	Comment = 1,
61-	String = 2,
62-	RegEx = 4
63-}
64-
--
105:	TOKEN_TYPE_OFFSET = 8,
106-	FONT_STYLE_OFFSET = 11,
107-	FOREGROUND_OFFSET = 14,
108-	BACKGROUND_OFFSET = 23
109-}
110-
111-/**
--
121:		return (metadata & MetadataConsts.TOKEN_TYPE_MASK) >>> MetadataConsts.TOKEN_TYPE_OFFSET;
122-	}
123-
124-	public static getFontStyle(metadata: number): FontStyle {
125-		return (metadata & MetadataConsts.FONT_STYLE_MASK) >>> MetadataConsts.FONT_STYLE_OFFSET;
126-	}
127-
src/vs/editor/standalone/browser/colorizer.ts
src/vs/editor/common/model/textModelTokens.ts
src/vs/editor/common/model/textModel.ts
src/vs/editor/common/modes/languageConfigurationRegistry.ts
src/vs/editor/common/controller/cursorTypeOperations.ts
src/vs/editor/common/model.ts
src/vs/editor/contrib/tokenization/tokenization.ts
src/vs/editor/contrib/indentation/indentation.ts
src/vs/editor/test/browser/testCommand.ts
src/vs/editor/test/browser/controller/cursor.test.ts
src/vs/editor/test/common/model/textModelWithTokens.test.ts
src/vs/editor/test/common/model/bracketPairColorizer/tokenizer.test.ts
src/vs/editor/test/common/model/model.modes.test.ts
src/vs/editor/test/common/viewModel/splitLinesCollection.test.ts
src/vs/workbench/services/preferences/common/preferencesModels.ts
src/vs/workbench/contrib/debug/browser/debugEditorContribution.ts
benchmark
bracketPairColorizer
editStack.test.ts
editableTextModel.test.ts
editableTextModelAuto.test.ts
editableTextModelTestUtils.ts
intervalTree.test.ts
linesTextBuffer
model.line.test.ts
model.modes.test.ts
model.test.ts
modelDecorations.test.ts
modelEditOperation.test.ts
modelInjectedText.test.ts
pieceTreeTextBuffer
textChange.test.ts
textModel.test.ts
textModelSearch.test.ts
textModelWithTokens.test.ts
tokensStore.test.ts

~~~

#### 19. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\ttest('issue #37315 - overtypes only those characters that it inserted', () => {",
 "new": "\t/**\n\t * Registers a tokenizer which understands (multi-line) template literals, their\n\t * `${...}` expressions, single-line quoted strings and (multi-line) block comments.\n\t */\n\tfunction registerTemplateLiteralTokenizer(languageId: string): IDisposable {\n\t\tclass TemplateState implements IState {\n\t\t\tconstructor(public readonly open: '' | '`' | '/*') { }\n\t\t\tclone(): IState { return this; }\n\t\t\tequals(other: IState): boolean { return other instanceof TemplateState && other.open === this.open; }\n\t\t}\n\t\treturn TokenizationRegistry.register(languageId, {\n\t\t\tgetInitialState: () => new TemplateState(''),\n\t\t\ttokenize: undefined!,\n\t\t\ttokenize2: (line: string, hasEOL: boolean, _state: IState): TokenizationResult2 => {\n\t\t\t\tlet open: string = (_state as TemplateState).open;\n\t\t\t\tlet inExpression = false;\n\t\t\t\tconst tokens: number[] = [];\n\t\t\t\tconst push = (offset: number, type: StandardTokenType) => tokens.push(offset, type << MetadataConsts.TOKEN_TYPE_OFFSET);\n\t\t\t\tfor (let i = 0; i < line.length; i++) {\n\t\t\t\t\tif (open === '') {\n\t\t\t\t\t\tif (line.substr(i, 2) === '/*') {\n\t\t\t\t\t\t\topen = '/*';\n\t\t\t\t\t\t\tpush(i, StandardTokenType.Comment);\n\t\t\t\t\t\t} else if (isQuoteCharacter(line[i])) {\n\t\t\t\t\t\t\topen = line[i];\n\t\t\t\t\t\t\tpush(i, StandardTokenType.String);\n\t\t\t\t\t\t} else {\n\t\t\t\t\t\t\tpush(i, StandardTokenType.Other);\n\t\t\t\t\t\t}\n\t\t\t\t\t} else if (open === '/*') {\n\t\t\t\t\t\tpush(i, StandardTokenType.Comment);\n\t\t\t\t\t\tif (line.substr(i - 1, 2) === '*/') {\n\t\t\t\t\t\t\topen = '';\n\t\t\t\t\t\t}\n\t\t\t\t\t} else if (inExpression) {\n\t\t\t\t\t\tpush(i, StandardTokenType.Other);\n\t\t\t\t\t\tinExpression = (line[i] !== '}');\n\t\t\t\t\t} else if (open === '`' && line.substr(i, 2) === '${') {\n\t\t\t\t\t\tinExpression = true;\n\t\t\t\t\t\tpush(i, StandardTokenType.Other);\n\t\t\t\t\t} else {\n\t\t\t\t\t\tpush(i, StandardTokenType.String);\n\t\t\t\t\t\tif (line[i] === open) {\n\t\t\t\t\t\t\topen = '';\n\t\t\t\t\t\t}\n\t\t\t\t\t}\n\t\t\t\t}\n\t\t\t\tif (line.length === 0) {\n\t\t\t\t\tpush(0, open === '/*' ? StandardTokenType.Comment : open === '`' ? StandardTokenType.String : StandardTokenType.Other);\n\t\t\t\t}\n\t\t\t\treturn new TokenizationResult2(new Uint32Array(tokens), new TemplateState(open === '`' || open === '/*' ? open : ''));\n\t\t\t}\n\t\t});\n\t}\n\n\tfunction isQuoteCharacter(chr: string): boolean {\n\t\treturn chr === '\\'' || chr === '\"' || chr === '`';\n\t}\n\n\tfunction typeUsingComposition(viewModel: ViewModel, chr: string): void {\n\t\tviewModel.startComposition();\n\t\tviewModel.type(chr, 'keyboard');\n\t\tviewModel.compositionType(chr, 1, 0, 0, 'keyboard');\n\t\tviewModel.endComposition('keyboard');\n\t}\n\n\ttest('issue #61070: backtick should auto-close after a word character', () => {\n\t\tlet mode = new AutoClosingMode();\n\t\tusingCursor({\n\t\t\ttext: [\n\t\t\t\t'const Button = styled.button',\n\t\t\t\t'const markup = highlight;'\n\t\t\t],\n\t\t\tlanguageId: mode.languageId\n\t\t}, (editor, model, viewModel) => {\n\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tassertType(editor, model, viewModel, 1, 29, '`', '``', 'auto closes ` after a word');\n\t\t\tassertType(editor, model, viewModel, 2, 25, '`', '``', 'auto closes ` after a word and before ;');\n\t\t\tassertType(editor, model, viewModel, 1, 26, '`', '`', 'does not auto close ` inside a word');\n\t\t\tassertType(editor, model, viewModel, 1, 29, '\\'', '\\'', 'does not auto close \\' after a word');\n\t\t\tassertType(editor, model, viewModel, 1, 29, '\"', '\"', 'does not auto close \" after a word');\n\n\t\t\tmoveTo(editor, viewModel, 1, 29);\n\t\t\tviewModel.type('`', 'keyboard');\n\t\t\tassert.strictEqual(model.getLineContent(1), 'const Button = styled.button``');\n\t\t\tassertCursor(viewModel, new Position(1, 30));\n\t\t\tviewModel.type('a', 'keyboard');\n\t\t\tviewModel.type('`', 'keyboard');\n\t\t\tassert.strictEqual(model.getLineContent(1), 'const Button = styled.button`a`');\n\t\t\tassertCursor(viewModel, new Position(1, 32));\n\t\t});\n\t\tmode.dispose();\n\t});\n\n\ttest('issue #61070: backtick should auto-close after a word character (composition)', () => {\n\t\tlet mode = new AutoClosingMode();\n\t\tusingCursor({\n\t\t\ttext: ['styled.button'],\n\t\t\tlanguageId: mode.languageId\n\t\t}, (editor, model, viewModel) => {\n\t\t\tmoveTo(editor, viewModel, 1, 14);\n\t\t\ttypeUsingComposition(viewModel, '`');\n\t\t\tassert.strictEqual(model.getValue(), 'styled.button``');\n\t\t\tassertCursor(viewModel, new Position(1, 15));\n\n\t\t\tmodel.setValue('styled.button');\n\t\t\tmoveTo(editor, viewModel, 1, 14);\n\t\t\ttypeUsingComposition(viewModel, '\"');\n\t\t\tassert.strictEqual(model.getValue(), 'styled.button\"');\n\t\t});\n\t\tmode.dispose();\n\t});\n\n\ttest('issue #61070: backtick after a word character respects editor.autoClosingQuotes', () => {\n\t\tlet mode = new AutoClosingMode();\n\t\tconst testCases: [EditorAutoClosingStrategy, string, string][] = [\n\t\t\t['always', '``', '``'],\n\t\t\t['languageDefined', '``', '``'],\n\t\t\t['beforeWhitespace', '``', '`'],\n\t\t\t['never', '`', '`'],\n\t\t];\n\t\tfor (const [autoClosingQuotes, atLineEnd, beforeSemicolon] of testCases) {\n\t\t\tusingCursor({\n\t\t\t\ttext: ['tag', 'tag;'],\n\t\t\t\tlanguageId: mode.languageId,\n\t\t\t\teditorOpts: { autoClosingQuotes }\n\t\t\t}, (editor, model, viewModel) => {\n\t\t\t\tassertType(editor, model, viewModel, 1, 4, '`', atLineEnd, `${autoClosingQuotes} at line end`);\n\t\t\t\tassertType(editor, model, viewModel, 2, 4, '`', beforeSemicolon, `${autoClosingQuotes} before ;`);\n\t\t\t});\n\t\t}\n\t\tmode.dispose();\n\t});\n\n\ttest('issue #61070: quotes should not auto-close when closing a multi-line literal', () => {\n\t\tlet mode = new AutoClosingMode();\n\t\tconst tokenization = registerTemplateLiteralTokenizer(mode.languageId);\n\t\tusingCursor({\n\t\t\ttext: [\n\t\t\t\t'const Button = styled.button`',\n\t\t\t\t'  background: papayawhip;',\n\t\t\t\t'  color: green;',\n\t\t\t\t''\n\t\t\t],\n\t\t\tlanguageId: mode.languageId\n\t\t}, (editor, model, viewModel) => {\n\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tassertType(editor, model, viewModel, 4, 1, '`', '`', 'closes on an empty line');\n\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tassertType(editor, model, viewModel, 3, 1, '`', '`', 'closes at the start of a line');\n\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tassertType(editor, model, viewModel, 3, 16, '`', '`', 'closes at the end of a line');\n\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tassertType(editor, model, viewModel, 4, 1, '\\'', '\\'', '\\' is not auto closed in strings');\n\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tassertType(editor, model, viewModel, 4, 1, '\"', '\"', '\" is not auto closed in strings');\n\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tassertType(editor, model, viewModel, 4, 1, '(', '()', '( is auto closed in strings');\n\n\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tmoveTo(editor, viewModel, 4, 1);\n\t\t\ttypeUsingComposition(viewModel, '`');\n\t\t\tassert.strictEqual(model.getLineContent(4), '`', 'closes using composition');\n\t\t});\n\n\t\t// the literal is closed or was never opened\n\t\tusingCursor({\n\t\t\ttext: [\n\t\t\t\t'const Button = styled.button`',\n\t\t\t\t'`;',\n\t\t\t\t'',\n\t\t\t\t'/*',\n\t\t\t\t'',\n\t\t\t\t'*/',\n\t\t\t\t''\n\t\t\t],\n\t\t\tlanguageId: mode.languageId\n\t\t}, (editor, model, viewModel) => {\n\t\t\tfor (const [lineNumber, chr, expected] of <[number, string, string][]>[\n\t\t\t\t[3, '`', '``'], [3, '\\'', '\\'\\''], [3, '\"', '\"\"'],\n\t\t\t\t[5, '`', '`'], [5, '\\'', '\\''], [5, '\"', '\"\"'],\n\t\t\t\t[7, '`', '``']\n\t\t\t]) {\n\t\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\t\tassertType(editor, model, viewModel, lineNumber, 1, chr, expected, `${chr} on line ${lineNumber}`);\n\t\t\t}\n\t\t});\n\t\ttokenization.dispose();\n\t\tmode.dispose();\n\t});\n\n\ttest('issue #61070: quotes should not auto-close when closing a literal ending in an expression', () => {\n\t\tlet mode = new AutoClosingMode();\n\t\tconst tokenization = registerTemplateLiteralTokenizer(mode.languageId);\n\t\tusingCursor({\n\t\t\ttext: [\n\t\t\t\t'const t2 = `something ${t1}',\n\t\t\t],\n\t\t\tlanguageId: mode.languageId\n\t\t}, (editor, model, viewModel) => {\n\t\t\tmodel.forceTokenization(1);\n\t\t\tassertType(editor, model, viewModel, 1, 28, '`', '`', 'closes the literal');\n\t\t\tmodel.forceTokenization(1);\n\t\t\tassertType(editor, model, viewModel, 1, 27, '`', '``', 'opens a nested literal');\n\n\t\t\tmodel.forceTokenization(1);\n\t\t\tmoveTo(editor, viewModel, 1, 28);\n\t\t\ttypeUsingComposition(viewModel, '`');\n\t\t\tassert.strictEqual(model.getValue(), 'const t2 = `something ${t1}`');\n\t\t});\n\t\ttokenization.dispose();\n\t\tmode.dispose();\n\t});\n\n\ttest('issue #37315 - overtypes only those characters that it inserted', () => {"
}
~~~

**Result 19**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
cd /testbed; python3 - <<'EOF' 2>/dev/null || true
EOF
cat > /tmp/w/tsconfig.json <<'EOF'
{"extends":"/testbed/src/tsconfig.json","compilerOptions":{"outDir":"/tmp/w/repo/out","rootDir":"/testbed/src","baseUrl":"/testbed/src","typeRoots":["/testbed/node_modules/@types"],"plugins":[],"incremental":true,"tsBuildInfoFile":"/tmp/w/info","types":["keytar","mocha","semver","sinon","winreg","trusted-types","wicg-file-system-access"]},
"include":["/testbed/src/typings","/testbed/src/vs/editor/**/*.ts","/testbed/src/vs/monaco.d.ts"]}
EOF
echo ok
~~~

**Result 20**

~~~
exit code 0, 0.6s
ok

~~~

#### 21. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "import { IState, ITokenizationSupport, TokenizationRegistry } from 'vs/editor/common/modes';",
 "new": "import { IState, ITokenizationSupport, MetadataConsts, StandardTokenType, TokenizationRegistry } from 'vs/editor/common/modes';"
}
~~~

**Result 21**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "import * as assert from 'assert';\nimport { CoreEditingCommands, CoreNavigationCommands } from 'vs/editor/browser/controller/coreCommands';\nimport { IEditorOptions } from 'vs/editor/common/config/editorOptions';",
 "new": "import * as assert from 'assert';\nimport { IDisposable } from 'vs/base/common/lifecycle';\nimport { CoreEditingCommands, CoreNavigationCommands } from 'vs/editor/browser/controller/coreCommands';\nimport { EditorAutoClosingStrategy, IEditorOptions } from 'vs/editor/common/config/editorOptions';"
}
~~~

**Result 22**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; time node --max_old_space_size=4500 node_modules/typescript/bin/tsc -p /tmp/w/tsconfig.json | head -30; cat > /tmp/w/t.sh <<'EOF'\ncd /tmp/w/repo; NODE_PRESERVE_SYMLINKS=1 node_modules/.bin/mocha test/unit/node/all.js --delay --ui tdd \"$@\" 2>&1 | tail -${N:-120}\nEOF\nbash /tmp/w/t.sh --run src/vs/editor/test/browser/controller/cursor.test.ts; git status --short",
 "timeout_s": 900
}
~~~

**Result 23**

~~~
exit code 0, 75.2s
src/vs/base/test/common/timeTravelScheduler.ts(259,27): error TS7017: Element implicitly has an 'any' type because type 'typeof globalThis' has no index signature.
src/vs/base/test/common/timeTravelScheduler.ts(260,29): error TS7017: Element implicitly has an 'any' type because type 'typeof globalThis' has no index signature.
src/vs/editor/contrib/bracketMatching/test/bracketMatching.test.ts(5,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/codeAction/test/codeAction.test.ts(5,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/codeAction/test/codeActionKeybindingResolver.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/codeAction/test/codeActionModel.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/comment/test/lineCommentCommand.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/cursorUndo/test/cursorUndo.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/documentSymbols/test/outlineModel.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/find/test/find.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/find/test/findController.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/find/test/findModel.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/find/test/replacePattern.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/folding/test/foldingModel.test.ts(5,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/folding/test/foldingRanges.test.ts(6,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`
src/vs/editor/contrib/folding/test/hiddenRangeModel.test.ts(5,25): error TS7016: Could not find a declaration file for module 'assert'. '/testbed/node_modules/assert/assert.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/assert` if it exists or add a new declaration (.d.ts) file containing `declare module 'assert';`

real	1m11.373s
user	1m28.172s
sys	0m3.035s
    5) issue #26820: auto close quotes when not used as accents
    ✓ issue #82701: auto close does not execute when IME is canceled via backspace
    ✓ issue #20891: All cursors should do the same thing
    ✓ issue #41825: Special handling of quotes in surrounding pairs
    ✓ All cursors should do the same thing when deleting left
    ✓ issue #7100: Mouse word selection is strange when non-word character is at the end of line

  Undo stops
    ✓ there is an undo stop between typing and deleting left
    ✓ there is an undo stop between typing and deleting right
    ✓ there is an undo stop between deleting left and typing
    ✓ there is an undo stop between deleting left and deleting right
    ✓ there is an undo stop between deleting right and typing
    ✓ there is an undo stop between deleting right and deleting left
    ✓ inserts undo stop when typing space
    ✓ can undo typing and EOL change in one undo stop
    ✓ issue #93585: Undo multi cursor edit corrupts document
    ✓ there is a single undo stop for consecutive whitespaces
    ✓ there is no undo stop after a single whitespace

  Errors
    ✓ should not have unexpected errors in tests


  236 passing (2s)
  5 failing

  1) autoClosingPairs
       issue #61070: backtick should auto-close after a word character:

      AssertionError [ERR_ASSERTION]: auto closes ` after a word
      + expected - actual

      -const Button = styled.button`
      +const Button = styled.button``

      at assertType (out/vs/editor/test/browser/controller/cursor.test.js:4023:20)
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:4632:17
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:3714:13
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3713:49)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4624:13)
      at processImmediate (internal/timers.js:464:21)

  2) autoClosingPairs
       issue #61070: backtick should auto-close after a word character (composition):

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
+ actual - expected

+ 'styled.button`'
- 'styled.button``'
                 ^
      + expected - actual

      -styled.button`
      +styled.button``

      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:4656:24
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:3714:13
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3713:49)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4650:13)
      at processImmediate (internal/timers.js:464:21)

  3) autoClosingPairs
       issue #61070: backtick after a word character respects editor.autoClosingQuotes:

      AssertionError [ERR_ASSERTION]: languageDefined at line end
      + expected - actual

      -tag`
      +tag``

      at assertType (out/vs/editor/test/browser/controller/cursor.test.js:4023:20)
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:4679:21
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:3714:13
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3713:49)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4674:17)
      at processImmediate (internal/timers.js:464:21)

  4) autoClosingPairs
       issue #61070: quotes should not auto-close when closing a literal ending in an expression:

      AssertionError [ERR_ASSERTION]: closes the literal
      + expected - actual

      -const t2 = `something ${t1}``
      +const t2 = `something ${t1}`

      at assertType (out/vs/editor/test/browser/controller/cursor.test.js:4023:20)
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:4749:17
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:3714:13
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3713:49)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4742:13)
      at processImmediate (internal/timers.js:464:21)

  5) autoClosingPairs
       issue #26820: auto close quotes when not used as accents:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

"'" !== "''"

      + expected - actual

      -'
      +''

      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:5096:24
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:3714:13
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3713:49)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:5083:13)
      at processImmediate (internal/timers.js:464:21)



 M src/vs/editor/test/browser/controller/cursor.test.ts

~~~

#### 24. bash

~~~
cd /testbed; grep -rn "encodeLanguageId" src/vs/editor --include=*.ts | head -40; cat src/vs/editor/test/common/editorTestUtils.ts | sed -n 1,140p; sed -n 70,150p src/vs/editor/test/browser/testCodeEditor.ts
~~~

**Result 24**

~~~
exit code 0, 0.6s
src/vs/editor/standalone/browser/inspectTokens/inspectTokens.ts:138:	const encodedLanguageId = languageIdCodec.encodeLanguageId(languageId);
src/vs/editor/standalone/browser/standaloneLanguages.ts:44:	return modeService.languageIdCodec.encodeLanguageId(languageId);
src/vs/editor/standalone/browser/standaloneLanguages.ts:164:		const languageId = languageIdCodec.encodeLanguageId(this._languageId);
src/vs/editor/standalone/common/monarch/monarchLexer.ts:307:		this._currentLanguageId = this._modeService.languageIdCodec.encodeLanguageId(languageId);
src/vs/editor/standalone/test/browser/standaloneLanguages.test.ts:135:		const encodedLanguageId = modeService.languageIdCodec.encodeLanguageId(languageId);
src/vs/editor/common/services/semanticTokensProviderStyling.ts:32:		const encodedLanguageId = this._modeService.languageIdCodec.encodeLanguageId(languageId);
src/vs/editor/common/services/languagesRegistry.ts:56:	public encodeLanguageId(languageId: string): LanguageId {
src/vs/editor/common/model/tokensStore.ts:1127:		lineTokens[1] = getDefaultMetadata(this._languageIdCodec.encodeLanguageId(topLevelLanguageId));
src/vs/editor/common/model/tokensStore.ts:1194:		const tokens = TokensStore._massageTokens(this._languageIdCodec.encodeLanguageId(topLevelLanguageId), lineTextLength, _tokens);
src/vs/editor/common/model/textModelTokens.ts:458:		r = nullTokenize2(languageIdCodec.encodeLanguageId(languageId), text, state, 0);
src/vs/editor/common/modes.ts:176:	encodeLanguageId(languageId: string): LanguageId;
src/vs/editor/contrib/comment/test/lineCommentCommand.test.ts:1098:					const encodedLanguageId = modeService.languageIdCodec.encodeLanguageId(languageId);
src/vs/editor/contrib/suggest/test/suggestModel.test.ts:87:						const encodedLanguageId = modeService.languageIdCodec.encodeLanguageId(languageId);
src/vs/editor/test/common/model/textModelWithTokens.test.ts:356:		const encodedMode1 = languageIdCodec!.encodeLanguageId(mode1);
src/vs/editor/test/common/model/textModelWithTokens.test.ts:357:		const encodedMode2 = languageIdCodec!.encodeLanguageId(mode2);
src/vs/editor/test/common/model/textModelWithTokens.test.ts:456:		const encodedMode = languageIdCodec!.encodeLanguageId(mode);
src/vs/editor/test/common/model/textModelWithTokens.test.ts:674:		const encodedInnerMode = languageIdCodec.encodeLanguageId(innerMode);
src/vs/editor/test/common/model/bracketPairColorizer/tokenizer.test.ts:26:		const encodedMode1 = modeService.languageIdCodec.encodeLanguageId(mode1);
src/vs/editor/test/common/model/model.test.ts:402:						const encodedLanguageId = languageIdCodec.encodeLanguageId(languageId);
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { DisposableStore, IDisposable, toDisposable } from 'vs/base/common/lifecycle';
import { URI } from 'vs/base/common/uri';
import { BracketPairColorizationOptions, DefaultEndOfLine, ITextBufferFactory, ITextModelCreationOptions } from 'vs/editor/common/model';
import { TextModel } from 'vs/editor/common/model/textModel';
import { ILanguageConfigurationService } from 'vs/editor/common/modes/languageConfigurationRegistry';
import { IModeService } from 'vs/editor/common/services/modeService';
import { ModeServiceImpl } from 'vs/editor/common/services/modeServiceImpl';
import { ITextResourcePropertiesService } from 'vs/editor/common/services/textResourceConfigurationService';
import { TestLanguageConfigurationService } from 'vs/editor/test/common/modes/testLanguageConfigurationService';
import { IConfigurationService } from 'vs/platform/configuration/common/configuration';
import { TestConfigurationService } from 'vs/platform/configuration/test/common/testConfigurationService';
import { IDialogService } from 'vs/platform/dialogs/common/dialogs';
import { TestDialogService } from 'vs/platform/dialogs/test/common/testDialogService';
import { SyncDescriptor } from 'vs/platform/instantiation/common/descriptors';
import { IInstantiationService, ServiceIdentifier } from 'vs/platform/instantiation/common/instantiation';
import { ServiceCollection } from 'vs/platform/instantiation/common/serviceCollection';
import { ILogService, NullLogService } from 'vs/platform/log/common/log';
import { INotificationService } from 'vs/platform/notification/common/notification';
import { TestNotificationService } from 'vs/platform/notification/test/common/testNotificationService';
import { IThemeService } from 'vs/platform/theme/common/themeService';
import { TestThemeService } from 'vs/platform/theme/test/common/testThemeService';
import { IUndoRedoService } from 'vs/platform/undoRedo/common/undoRedo';
import { UndoRedoService } from 'vs/platform/undoRedo/common/undoRedoService';
import { TestTextResourcePropertiesService } from 'vs/editor/test/common/services/testTextResourcePropertiesService';
import { IModelService } from 'vs/editor/common/services/modelService';
import { ModelServiceImpl } from 'vs/editor/common/services/modelServiceImpl';
import { TestInstantiationService } from 'vs/platform/instantiation/test/common/instantiationServiceMock';

class TestTextModel extends TextModel {
	public registerDisposable(disposable: IDisposable): void {
		this._register(disposable);
	}
}

export function withEditorModel(text: string[], callback: (model: TextModel) => void): void {
	let model = createTextModel(text.join('\n'));
	callback(model);
	model.dispose();
}

export interface IRelaxedTextModelCreationOptions {
	tabSize?: number;
	indentSize?: number;
	insertSpaces?: boolean;
	detectIndentation?: boolean;
	trimAutoWhitespace?: boolean;
	defaultEOL?: DefaultEndOfLine;
	isForSimpleWidget?: boolean;
	largeFileOptimizations?: boolean;
	bracketColorizationOptions?: BracketPairColorizationOptions;
}

function resolveOptions(_options: IRelaxedTextModelCreationOptions): ITextModelCreationOptions {
	return {
		tabSize: (typeof _options.tabSize === 'undefined' ? TextModel.DEFAULT_CREATION_OPTIONS.tabSize : _options.tabSize),
		indentSize: (typeof _options.indentSize === 'undefined' ? TextModel.DEFAULT_CREATION_OPTIONS.indentSize : _options.indentSize),
		insertSpaces: (typeof _options.insertSpaces === 'undefined' ? TextModel.DEFAULT_CREATION_OPTIONS.insertSpaces : _options.insertSpaces),
		detectIndentation: (typeof _options.detectIndentation === 'undefined' ? TextModel.DEFAULT_CREATION_OPTIONS.detectIndentation : _options.detectIndentation),
		trimAutoWhitespace: (typeof _options.trimAutoWhitespace === 'undefined' ? TextModel.DEFAULT_CREATION_OPTIONS.trimAutoWhitespace : _options.trimAutoWhitespace),
		defaultEOL: (typeof _options.defaultEOL === 'undefined' ? TextModel.DEFAULT_CREATION_OPTIONS.defaultEOL : _options.defaultEOL),
		isForSimpleWidget: (typeof _options.isForSimpleWidget === 'undefined' ? TextModel.DEFAULT_CREATION_OPTIONS.isForSimpleWidget : _options.isForSimpleWidget),
		largeFileOptimizations: (typeof _options.largeFileOptimizations === 'undefined' ? TextModel.DEFAULT_CREATION_OPTIONS.largeFileOptimizations : _options.largeFileOptimizations),
		bracketPairColorizationOptions: (typeof _options.bracketColorizationOptions === 'undefined' ? TextModel.DEFAULT_CREATION_OPTIONS.bracketPairColorizationOptions : _options.bracketColorizationOptions),
	};
}

export function createTextModel(text: string | ITextBufferFactory, _options: IRelaxedTextModelCreationOptions = TextModel.DEFAULT_CREATION_OPTIONS, languageId: string | null = null, uri: URI | null = null): TextModel {
	const [instantiationService, disposables] = createModelServices();
	const model = createTextModel2(instantiationService, text, _options, languageId, uri);
	model.registerDisposable(disposables);
	return model;
}

export function createTextModel2(instantiationService: IInstantiationService, text: string | ITextBufferFactory, _options: IRelaxedTextModelCreationOptions = TextModel.DEFAULT_CREATION_OPTIONS, languageId: string | null = null, uri: URI | null = null): TestTextModel {
	const options = resolveOptions(_options);
	return instantiationService.createInstance(TestTextModel, text, options, languageId, uri);
}

export function createModelServices(services: ServiceCollection = new ServiceCollection()): [TestInstantiationService, DisposableStore] {
	const serviceIdentifiers: ServiceIdentifier<any>[] = [];
	const define = <T>(id: ServiceIdentifier<T>, ctor: new (...args: any[]) => T) => {
		if (!services.has(id)) {
			services.set(id, new SyncDescriptor(ctor));
		}
		serviceIdentifiers.push(id);
	};

	define(INotificationService, TestNotificationService);
	define(IDialogService, TestDialogService);
	define(IUndoRedoService, UndoRedoService);
	define(IModeService, ModeServiceImpl);
	define(ILanguageConfigurationService, TestLanguageConfigurationService);
	define(IConfigurationService, TestConfigurationService);
	define(ITextResourcePropertiesService, TestTextResourcePropertiesService);
	define(IThemeService, TestThemeService);
	define(ILogService, NullLogService);
	define(IModelService, ModelServiceImpl);

	const instantiationService = new TestInstantiationService(services);
	const disposables = new DisposableStore();
	disposables.add(toDisposable(() => {
		for (const id of serviceIdentifiers) {
			const instanceOrDescriptor = services.get(id);
			if (typeof instanceOrDescriptor.dispose === 'function') {
				instanceOrDescriptor.dispose();
			}
		}
	}));
	return [instantiationService, disposables];
}
	}
	//#endregion

	//#region Testing utils
	public getViewModel(): ViewModel | undefined {
		return this._modelData ? this._modelData.viewModel : undefined;
	}
	public registerAndInstantiateContribution<T extends IEditorContribution, Services extends BrandedService[]>(id: string, ctor: new (editor: ICodeEditor, ...services: Services) => T): T {
		const r: T = this._instantiationService.createInstance(ctor as IEditorContributionCtor, this);
		this._contributions[id] = r;
		return r;
	}
	public registerDisposable(disposable: IDisposable): void {
		this._register(disposable);
	}
}

class TestCodeEditorWithAutoModelDisposal extends TestCodeEditor {
	public override dispose() {
		super.dispose();
		if (this._modelData) {
			this._modelData.model.dispose();
		}
	}
}

class TestEditorDomElement {
	parentElement: IContextKeyServiceTarget | null = null;
	setAttribute(attr: string, value: string): void { }
	removeAttribute(attr: string): void { }
	hasAttribute(attr: string): boolean { return false; }
	getAttribute(attr: string): string | undefined { return undefined; }
	addEventListener(event: string): void { }
	removeEventListener(event: string): void { }
}

export interface TestCodeEditorCreationOptions extends editorOptions.IEditorOptions {
	/**
	 * The initial model associated with this code editor.
	 */
	model?: ITextModel;
	serviceCollection?: ServiceCollection;
	/**
	 * If the editor has text focus.
	 * Defaults to true.
	 */
	hasTextFocus?: boolean;
}

export function withTestCodeEditor(text: string | string[] | ITextBufferFactory | null, options: TestCodeEditorCreationOptions, callback: (editor: ITestCodeEditor, viewModel: ViewModel) => void): void {
	const [instantiationService, disposables] = createTestCodeEditorServices(options.serviceCollection);
	delete options.serviceCollection;

	// create a model if necessary
	if (!options.model) {
		if (Array.isArray(text)) {
			options.model = disposables.add(createTextModel2(instantiationService, text.join('\n')));
		} else if (text !== null) {
			options.model = disposables.add(createTextModel2(instantiationService, text));
		}
	}

	const editor = disposables.add(doCreateTestCodeEditor(instantiationService, options));
	const viewModel = editor.getViewModel()!;
	viewModel.setHasFocus(true);
	callback(<ITestCodeEditor>editor, editor.getViewModel()!);

	disposables.dispose();
}

export async function withAsyncTestCodeEditor(text: string | string[] | ITextBufferFactory | null, options: TestCodeEditorCreationOptions, callback: (editor: ITestCodeEditor, viewModel: ViewModel, instantiationService: IInstantiationService) => Promise<void>): Promise<void> {
	const [instantiationService, disposables] = createTestCodeEditorServices(options.serviceCollection);
	delete options.serviceCollection;

	// create a model if necessary
	if (!options.model) {
		if (Array.isArray(text)) {
			options.model = disposables.add(createTextModel2(instantiationService, text.join('\n')));
		} else if (text !== null) {
			options.model = disposables.add(createTextModel2(instantiationService, text));
		}

~~~

#### 25. bash

~~~
cd /testbed; grep -n "getMetadata\|getStandardTokenType" src/vs/editor/common/core/lineTokens.ts; cat > /tmp/w/x <<'EOF'
EOF
grep -n "registerTemplateLiteralTokenizer\|tokenization.dispose\|languageId: mode.languageId$" src/vs/editor/test/browser/controller/cursor.test.ts | awk -F: '$1>5455 && $1<5720'
~~~

**Result 25**

~~~
exit code 0, 0.3s
88:	public getMetadata(tokenIndex: number): number {
99:	public getStandardTokenType(tokenIndex: number): StandardTokenType {
5464:	function registerTemplateLiteralTokenizer(languageId: string): IDisposable {
5533:			languageId: mode.languageId
5558:			languageId: mode.languageId
5596:		const tokenization = registerTemplateLiteralTokenizer(mode.languageId);
5604:			languageId: mode.languageId
5636:			languageId: mode.languageId
5647:		tokenization.dispose();
5653:		const tokenization = registerTemplateLiteralTokenizer(mode.languageId);
5658:			languageId: mode.languageId
5670:		tokenization.dispose();
5681:			languageId: mode.languageId
5711:			languageId: mode.languageId

~~~

#### 26. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\tfunction registerTemplateLiteralTokenizer(languageId: string): IDisposable {",
 "new": "\tfunction registerTemplateLiteralTokenizer(model: TextModel): IDisposable {\n\t\tconst encodedLanguageId = TokenMetadata.getLanguageId(model.getLineTokens(1).getMetadata(0));"
}
~~~

**Result 26**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\t\treturn TokenizationRegistry.register(languageId, {\n\t\t\tgetInitialState: () => new TemplateState(''),",
 "new": "\t\treturn TokenizationRegistry.register(model.getLanguageId(), {\n\t\t\tgetInitialState: () => new TemplateState(''),"
}
~~~

**Result 27**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "tokens.push(offset, type << MetadataConsts.TOKEN_TYPE_OFFSET);",
 "new": "tokens.push(offset, ((type << MetadataConsts.TOKEN_TYPE_OFFSET) | encodedLanguageId) >>> 0);"
}
~~~

**Result 28**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "MetadataConsts, StandardTokenType, TokenizationRegistry }",
 "new": "MetadataConsts, StandardTokenType, TokenizationRegistry, TokenMetadata }"
}
~~~

**Result 29**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\t\tconst tokenization = registerTemplateLiteralTokenizer(mode.languageId);\n",
 "new": "",
 "replace_all": true
}
~~~

**Result 30**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 31. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\t\ttokenization.dispose();\n",
 "new": "",
 "replace_all": true
}
~~~

**Result 31**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tassertType(editor, model, viewModel, 4, 1, '`', '`', 'closes on an empty line');",
 "new": "\t\t\tdisposables.add(registerTemplateLiteralTokenizer(model));\n\t\t\tmodel.forceTokenization(model.getLineCount());\n\t\t\tassertType(editor, model, viewModel, 4, 1, '`', '`', 'closes on an empty line');"
}
~~~

**Result 32**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\t\t\tfor (const [lineNumber, chr, expected] of <",
 "new": "\t\t\tdisposables.add(registerTemplateLiteralTokenizer(model));\n\t\t\tfor (const [lineNumber, chr, expected] of <"
}
~~~

**Result 33**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 34. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\t\t\tmodel.forceTokenization(1);\n\t\t\tassertType(editor, model, viewModel, 1, 28, '`', '`', 'closes the literal');",
 "new": "\t\t\tdisposables.add(registerTemplateLiteralTokenizer(model));\n\t\t\tmodel.forceTokenization(1);\n\t\t\tassertType(editor, model, viewModel, 1, 28, '`', '`', 'closes the literal');"
}
~~~

**Result 34**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 35. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "\t/**\n\t * Registers a tokenizer which",
 "new": "\tconst disposables = new DisposableStore();\n\tteardown(() => disposables.clear());\n\n\t/**\n\t * Registers a tokenizer which"
}
~~~

**Result 35**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 36. edit

~~~
{
 "path": "src/vs/editor/test/browser/controller/cursor.test.ts",
 "old": "import { IDisposable } from",
 "new": "import { DisposableStore, IDisposable } from"
}
~~~

**Result 36**

~~~
Edited src/vs/editor/test/browser/controller/cursor.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/w/c.sh <<'EOF'\ncd /testbed; node --max_old_space_size=4500 node_modules/typescript/bin/tsc -p /tmp/w/tsconfig.json | grep error | grep -v \"TS7016\\|globalThis\"\nEOF\nbash /tmp/w/c.sh;  N=70 bash /tmp/w/t.sh --run src/vs/editor/test/browser/controller/cursor.test.ts",
 "timeout_s": 900
}
~~~

**Result 37**

~~~
exit code 0, 16.5s
src/vs/editor/test/common/model/benchmark/benchmarkUtils.ts(12,15): error TS2591: Cannot find name 'process'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
src/vs/editor/test/common/model/benchmark/benchmarkUtils.ts(14,14): error TS2591: Cannot find name 'process'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
src/vs/editor/test/common/model/benchmark/benchmarkUtils.ts(63,18): error TS2591: Cannot find name 'process'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
src/vs/editor/test/common/model/benchmark/benchmarkUtils.ts(65,17): error TS2591: Cannot find name 'process'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
src/vs/editor/test/common/model/benchmark/operations.benchmark.ts(33,16): error TS2591: Cannot find name 'Buffer'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
src/vs/editor/test/common/model/benchmark/searchNReplace.benchmark.ts(22,16): error TS2591: Cannot find name 'Buffer'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
src/vs/editor/test/common/services/editorSimpleWorker.test.ts(169,23): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/editorSimpleWorker.test.ts(170,30): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/editorSimpleWorker.test.ts(171,23): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(452,115): error TS2366: Function lacks ending return statement and return type does not include 'undefined'.
src/vs/editor/test/common/services/modelService.test.ts(539,14): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(540,31): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(540,31): error TS2345: Argument of type 'SemanticTokens | SemanticTokensEdits | null' is not assignable to parameter of type 'SemanticTokens | SemanticTokensEdits'.
src/vs/editor/test/common/services/modelService.test.ts(541,14): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(541,14): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(542,33): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(542,33): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(542,47): error TS2339: Property 'data' does not exist on type 'SemanticTokens | SemanticTokensEdits'.
src/vs/editor/test/common/services/modelService.test.ts(544,27): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(547,56): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(547,73): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(547,73): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(547,73): error TS2345: Argument of type 'string | undefined' is not assignable to parameter of type 'string | null'.
src/vs/editor/test/common/services/modelService.test.ts(549,14): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(550,31): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(550,31): error TS2345: Argument of type 'SemanticTokens | SemanticTokensEdits | null' is not assignable to parameter of type 'SemanticTokens | SemanticTokensEdits'.
src/vs/editor/test/common/services/modelService.test.ts(551,15): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(551,15): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(552,33): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(552,33): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/services/modelService.test.ts(552,47): error TS2339: Property 'data' does not exist on type 'SemanticTokens | SemanticTokensEdits'.
src/vs/editor/test/common/services/modelService.test.ts(554,27): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/viewModel/splitLinesCollection.test.ts(394,38): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/viewModel/splitLinesCollection.test.ts(395,40): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/viewModel/splitLinesCollection.test.ts(396,40): error TS2531: Object is possibly 'null'.
src/vs/editor/test/common/viewModel/splitLinesCollection.test.ts(397,39): error TS2531: Object is possibly 'null'.
src/vs/editor/test/node/classification/typescript.test.ts(8,21): error TS2307: Cannot find module 'fs' or its corresponding type declarations.
+ actual - expected

+ 'styled.button`'
- 'styled.button``'
                 ^
      + expected - actual

      -styled.button`
      +styled.button``

      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:4659:24
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:3714:13
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3713:49)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4653:13)
      at processImmediate (internal/timers.js:464:21)

  3) autoClosingPairs
       issue #61070: backtick after a word character respects editor.autoClosingQuotes:

      AssertionError [ERR_ASSERTION]: languageDefined at line end
      + expected - actual

      -tag`
      +tag``

      at assertType (out/vs/editor/test/browser/controller/cursor.test.js:4023:20)
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:4682:21
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:3714:13
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3713:49)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4677:17)
      at processImmediate (internal/timers.js:464:21)

  4) autoClosingPairs
       issue #61070: quotes should not auto-close when closing a multi-line literal:

      AssertionError [ERR_ASSERTION]: closes on an empty line
      + expected - actual

      -``
      +`

      at assertType (out/vs/editor/test/browser/controller/cursor.test.js:4023:20)
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:4701:17
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:3714:13
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3713:49)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4690:13)
      at processImmediate (internal/timers.js:464:21)

  5) autoClosingPairs
       issue #61070: quotes should not auto-close when closing a literal ending in an expression:

      AssertionError [ERR_ASSERTION]: closes the literal
      + expected - actual

      -const t2 = `something ${t1}``
      +const t2 = `something ${t1}`

      at assertType (out/vs/editor/test/browser/controller/cursor.test.js:4023:20)
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:4752:17
      at /tmp/w/repo/out/vs/editor/test/browser/controller/cursor.test.js:3714:13
      at withTestCodeEditor (out/vs/editor/test/browser/testCodeEditor.js:77:9)
      at usingCursor (out/vs/editor/test/browser/controller/cursor.test.js:3713:49)
      at Context.<anonymous> (out/vs/editor/test/browser/controller/cursor.test.js:4744:13)
      at processImmediate (internal/timers.js:464:21)




~~~

#### 38. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorTypeOperations.ts",
 "old": "\t\t\t// Do not auto-close ' or \" after a word character\n\t\t\tif (autoClosingPair.open.length === 1 && chIsQuote && autoCloseConfig !== 'always') {",
 "new": "\t\t\t// Do not auto-close ' or \" after a word character (` is fine, e.g. tagged template literals)\n\t\t\tif (autoClosingPair.open.length === 1 && (ch === '\\'' || ch === '\"') && autoCloseConfig !== 'always') {"
}
~~~

**Result 38**

~~~
Edited src/vs/editor/common/controller/cursorTypeOperations.ts (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "src/vs/editor/common/controller/cursorTypeOperations.ts",
 "old": "\t\t\tif (!shouldAutoClosePair) {\n\t\t\t\treturn null;\n\t\t\t}\n\t\t}",
 "new": "\t\t\tif (!shouldAutoClosePair) {\n\t\t\t\treturn null;\n\t\t\t}\n\n\t\t\t// The token before the cursor cannot always tell if `ch` would end a previously started string,\n\t\t\t// e.g. on an empty line of a multi-line string or after `${...}`. That is why we ask the tokenizer\n\t\t\t// in which kind of token we would be if a space was typed instead of `ch`. A space is used because\n\t\t\t// it never starts an unquoted string, like other characters would do in e.g. YAML or HTML attributes.\n\t\t\tconst chColumn = insertOpenCharacter ? position.column : position.column - 1;\n\t\t\tif (!autoClosingPair.isOK(model.getTokenTypeIfInsertingCharacter(position.lineNumber, chColumn, ' '))) {\n\t\t\t\treturn null;\n\t\t\t}\n\t\t}"
}
~~~

**Result 39**

~~~
Edited src/vs/editor/common/controller/cursorTypeOperations.ts (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "src/vs/editor/common/model.ts",
 "old": "\tgetLineTokens(lineNumber: number): LineTokens;\n\n\t/**\n\t * Get the language associated",
 "new": "\tgetLineTokens(lineNumber: number): LineTokens;\n\n\t/**\n\t * Returns the standard token type of `character` if it were to be inserted at the given position.\n\t * The model is not changed. This forces the tokenization of `lineNumber`.\n\t * @internal\n\t */\n\tgetTokenTypeIfInsertingCharacter(lineNumber: number, column: number, character: string): StandardTokenType;\n\n\t/**\n\t * Get the language associated"
}
~~~

**Result 40**

~~~
Edited src/vs/editor/common/model.ts (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "src/vs/editor/common/model/textModel.ts",
 "old": "\tprivate _getLineTokens(lineNumber: number): LineTokens {",
 "new": "\tpublic getTokenTypeIfInsertingCharacter(lineNumber: number, column: number, character: string): StandardTokenType {\n\t\tconst position = this.validatePosition(new Position(lineNumber, column));\n\t\treturn this._tokenization.getTokenTypeIfInsertingCharacter(position, character);\n\t}\n\n\tprivate _getLineTokens(lineNumber: number): LineTokens {"
}
~~~

**Result 41**

~~~
Edited src/vs/editor/common/model/textModel.ts (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "src/vs/editor/common/model/textModelTokens.ts",
 "old": "\tpublic isCheapToTokenize(lineNumber: number): boolean {",
 "new": "\tpublic getTokenTypeIfInsertingCharacter(position: Position, character: string): StandardTokenType {\n\t\tif (!this._tokenizationSupport) {\n\t\t\treturn StandardTokenType.Other;\n\t\t}\n\n\t\tthis.forceTokenization(position.lineNumber);\n\t\tconst lineStartState = this._tokenizationStateStore.getBeginState(position.lineNumber - 1);\n\t\tif (!lineStartState) {\n\t\t\treturn StandardTokenType.Other;\n\t\t}\n\n\t\t// Tokenize the line as if `character` was inserted\n\t\tconst lineContent = this._textModel.getLineContent(position.lineNumber);\n\t\tconst offset = position.column - 1;\n\t\tconst text = lineContent.substring(0, offset) + character + lineContent.substring(offset);\n\t\tconst r = safeTokenize(this._languageIdCodec, this._textModel.getLanguageId(), this._tokenizationSupport, text, true, lineStartState);\n\t\tconst lineTokens = new LineTokens(r.tokens, text, this._languageIdCodec);\n\t\tif (lineTokens.getCount() === 0) {\n\t\t\treturn StandardTokenType.Other;\n\t\t}\n\n\t\treturn lineTokens.getStandardTokenType(lineTokens.findTokenIndexAtOffset(offset));\n\t}\n\n\tpublic isCheapToTokenize(lineNumber: number): boolean {"
}
~~~

**Result 42**

~~~
Edited src/vs/editor/common/model/textModelTokens.ts (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "src/vs/editor/common/model/textModelTokens.ts",
 "old": "ITokenizationSupport, TokenizationRegistry }",
 "new": "ITokenizationSupport, StandardTokenType, TokenizationRegistry }"
}
~~~

**Result 43**

~~~
Edited src/vs/editor/common/model/textModelTokens.ts (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "extensions/julia/language-configuration.json",
 "old": "\t\t[\"(\", \")\"],\n\t\t[\"`\", \"`\"],\n\t\t{ \"open\"",
 "new": "\t\t[\"(\", \")\"],\n\t\t{ \"open\": \"`\", \"close\": \"`\", \"notIn\": [\"string\", \"comment\"] },\n\t\t{ \"open\""
}
~~~

**Result 44**

~~~
Edited extensions/julia/language-configuration.json (1 replacement(s)).
~~~

#### 45. bash

~~~
cd /testbed; grep -n "modes'" src/vs/editor/common/model.ts src/vs/editor/common/model/textModel.ts; grep -n "StandardTokenType" src/vs/editor/common/model/textModel.ts src/vs/editor/common/model.ts
~~~

**Result 45**

~~~
exit code 0, 0.2s
src/vs/editor/common/model.ts:16:import { FormattingOptions } from 'vs/editor/common/modes';
src/vs/editor/common/model/textModel.ts:27:import { FormattingOptions } from 'vs/editor/common/modes';
src/vs/editor/common/model/textModel.ts:2113:	public getTokenTypeIfInsertingCharacter(lineNumber: number, column: number, character: string): StandardTokenType {
src/vs/editor/common/model/textModel.ts:2266:			if (ignoreBracketsInToken(lineTokens.getStandardTokenType(i)) || lineTokens.getLanguageId(i) !== currentLanguageId) {
src/vs/editor/common/model/textModel.ts:2279:			if (ignoreBracketsInToken(lineTokens.getStandardTokenType(i)) || lineTokens.getLanguageId(i) !== currentLanguageId) {
src/vs/editor/common/model/textModel.ts:2300:		if (currentModeBrackets && !ignoreBracketsInToken(lineTokens.getStandardTokenType(tokenIndex))) {
src/vs/editor/common/model/textModel.ts:2340:			if (prevModeBrackets && !ignoreBracketsInToken(lineTokens.getStandardTokenType(prevTokenIndex))) {
src/vs/editor/common/model/textModel.ts:2436:				const searchInToken = (lineTokens.getLanguageId(tokenIndex) === languageId && !ignoreBracketsInToken(lineTokens.getStandardTokenType(tokenIndex)));
src/vs/editor/common/model/textModel.ts:2524:				const searchInToken = (lineTokens.getLanguageId(tokenIndex) === languageId && !ignoreBracketsInToken(lineTokens.getStandardTokenType(tokenIndex)));
src/vs/editor/common/model/textModel.ts:2601:				const searchInToken = (!!modeBrackets && !ignoreBracketsInToken(lineTokens.getStandardTokenType(tokenIndex)));
src/vs/editor/common/model/textModel.ts:2679:				const searchInToken = (!!modeBrackets && !ignoreBracketsInToken(lineTokens.getStandardTokenType(tokenIndex)));
src/vs/editor/common/model/textModel.ts:2810:				const searchInToken = (!!modeBrackets && !ignoreBracketsInToken(lineTokens.getStandardTokenType(tokenIndex)));
src/vs/editor/common/model.ts:944:	getTokenTypeIfInsertingCharacter(lineNumber: number, column: number, character: string): StandardTokenType;

~~~

#### 46. edit

~~~
{
 "path": "src/vs/editor/common/model.ts",
 "old": "import { FormattingOptions } from",
 "new": "import { FormattingOptions, StandardTokenType } from"
}
~~~

**Result 46**

~~~
Edited src/vs/editor/common/model.ts (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "src/vs/editor/common/model/textModel.ts",
 "old": "import { FormattingOptions } from",
 "new": "import { FormattingOptions, StandardTokenType } from"
}
~~~

**Result 47**

~~~
Edited src/vs/editor/common/model/textModel.ts (1 replacement(s)).
~~~

#### 48. bash

~~~
{
 "command": "bash /tmp/w/c.sh | grep -v \"/test/\"; N=30 bash /tmp/w/t.sh --run src/vs/editor/test/browser/controller/cursor.test.ts; N=60 bash /tmp/w/t.sh --runGlob '**/editor/**/{model,controller,modes,tokenization,suggest,wordOperations,snippet,comment,indentation,linesOperations,bracketMatching}/**/*.test.js' | grep -v ✓; cd /testbed; time node --max_old_space_size=4500 node_modules/typescript/bin/tsc -p src/tsconfig.json --noEmit | head -20; node_modules/.bin/eslint --rulesdir build/lib/eslint --ext .ts src/vs/editor/common/model.ts src/vs/editor/common/model/textModel.ts src/vs/editor/common/model/textModelTokens.ts src/vs/editor/common/controller/cursorTypeOperations.ts src/vs/editor/test/browser/controller/cursor.test.ts; git status --short; git diff -- . ':!*.test.ts'",
 "timeout_s": 1500
}
~~~

**Result 48**

~~~
exit code 0, 96.3s
    ✓ issue #90016: allow accents on mac US intl keyboard to surround selection
    ✓ issue #53357: Over typing ignores characters after backslash
    ✓ issue #84998: Overtyping Brackets doesn't work after backslash
    ✓ issue #2773: Accents (´`¨^, others?) are inserted in the wrong position (Mac)
    ✓ issue #26820: auto close quotes when not used as accents
    ✓ issue #82701: auto close does not execute when IME is canceled via backspace
    ✓ issue #20891: All cursors should do the same thing
    ✓ issue #41825: Special handling of quotes in surrounding pairs
    ✓ All cursors should do the same thing when deleting left
    ✓ issue #7100: Mouse word selection is strange when non-word character is at the end of line

  Undo stops
    ✓ there is an undo stop between typing and deleting left
    ✓ there is an undo stop between typing and deleting right
    ✓ there is an undo stop between deleting left and typing
    ✓ there is an undo stop between deleting left and deleting right
    ✓ there is an undo stop between deleting right and typing
    ✓ there is an undo stop between deleting right and deleting left
    ✓ inserts undo stop when typing space
    ✓ can undo typing and EOL change in one undo stop
    ✓ issue #93585: Undo multi cursor edit corrupts document
    ✓ there is a single undo stop for consecutive whitespaces
    ✓ there is no undo stop after a single whitespace

  Errors
    ✓ should not have unexpected errors in tests


  241 passing (1s)

      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:226:24)
      at processImmediate (internal/timers.js:464:21)

  6) SuggestController
       resolve additionalTextEdits async when needed (conflict):
     TypeError: result.append is not a function
      at _$ (out/vs/base/browser/dom.js:880:16)
      at $ (out/vs/base/browser/dom.js:884:16)
      at new Sash (out/vs/base/browser/ui/sash/sash.js:131:64)
      at new ResizableHTMLElement (out/vs/editor/contrib/suggest/resizable.js:20:30)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:84:28)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:89:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:60:31)
      at /tmp/w/repo/out/vs/editor/contrib/suggest/suggestController.js:84:59
      at IdleValue._executor (out/vs/base/common/async.js:834:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:851:22)
      at /tmp/w/repo/out/vs/editor/contrib/suggest/suggestController.js:151:29
      at Emitter.fire (out/vs/base/common/event.js:435:38)
      at SuggestModel.trigger (out/vs/editor/contrib/suggest/suggestModel.js:361:32)
      at SuggestController.triggerSuggest (out/vs/editor/contrib/suggest/suggestController.js:355:28)
      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:268:24)
      at processImmediate (internal/timers.js:464:21)

  7) SuggestController
       resolve additionalTextEdits async when needed (cancel):
     TypeError: result.append is not a function
      at _$ (out/vs/base/browser/dom.js:880:16)
      at $ (out/vs/base/browser/dom.js:884:16)
      at new Sash (out/vs/base/browser/ui/sash/sash.js:131:64)
      at new ResizableHTMLElement (out/vs/editor/contrib/suggest/resizable.js:20:30)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:84:28)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:89:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:60:31)
      at /tmp/w/repo/out/vs/editor/contrib/suggest/suggestController.js:84:59
      at IdleValue._executor (out/vs/base/common/async.js:834:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:851:22)
      at /tmp/w/repo/out/vs/editor/contrib/suggest/suggestController.js:151:29
      at Emitter.fire (out/vs/base/common/event.js:435:38)
      at SuggestModel.trigger (out/vs/editor/contrib/suggest/suggestModel.js:361:32)
      at SuggestController.triggerSuggest (out/vs/editor/contrib/suggest/suggestController.js:355:28)
      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:317:24)
      at processImmediate (internal/timers.js:464:21)

  8) Errors
       should not have unexpected errors in tests:

      AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:

  assert.ok(false)

      + expected - actual

      -false
      +true

      at Context.<anonymous> (test/unit/node/all.js:150:13)
      at processImmediate (internal/timers.js:464:21)




real	0m51.660s
user	1m4.131s
sys	0m2.248s
 M extensions/julia/language-configuration.json
 M src/vs/editor/common/controller/cursorTypeOperations.ts
 M src/vs/editor/common/model.ts
 M src/vs/editor/common/model/textModel.ts
 M src/vs/editor/common/model/textModelTokens.ts
 M src/vs/editor/test/browser/controller/cursor.test.ts
diff --git a/extensions/julia/language-configuration.json b/extensions/julia/language-configuration.json
index 1fa88a486da..a4486b604b1 100644
--- a/extensions/julia/language-configuration.json
+++ b/extensions/julia/language-configuration.json
@@ -12,7 +12,7 @@
        ["{", "}"],
        ["[", "]"],
        ["(", ")"],
-		["`", "`"],
+		{ "open": "`", "close": "`", "notIn": ["string", "comment"] },
        { "open": "\"", "close": "\"", "notIn": ["string", "comment"] }
    ],
    "surroundingPairs": [
diff --git a/src/vs/editor/common/controller/cursorTypeOperations.ts b/src/vs/editor/common/controller/cursorTypeOperations.ts
index 3f2e81ed0e1..b2308682883 100644
--- a/src/vs/editor/common/controller/cursorTypeOperations.ts
+++ b/src/vs/editor/common/controller/cursorTypeOperations.ts
@@ -597,8 +597,8 @@ export class TypeOperations {
                return null;
            }

-			// Do not auto-close ' or " after a word character
-			if (autoClosingPair.open.length === 1 && chIsQuote && autoCloseConfig !== 'always') {
+			// Do not auto-close ' or " after a word character (` is fine, e.g. tagged template literals)
+			if (autoClosingPair.open.length === 1 && (ch === '\'' || ch === '"') && autoCloseConfig !== 'always') {
                const wordSeparators = getMapForWordSeparators(config.wordSeparators);
                if (insertOpenCharacter && position.column > 1 && wordSeparators.get(lineText.charCodeAt(position.column - 2)) === WordCharacterClass.Regular) {
                    return null;
@@ -621,6 +621,15 @@ export class TypeOperations {
            if (!shouldAutoClosePair) {
                return null;
            }
+
+			// The token before the cursor cannot always tell if `ch` would end a previously started string,
+			// e.g. on an empty line of a multi-line string or after `${...}`. That is why we ask the tokenizer
+			// in which kind of token we would be if a space was typed instead of `ch`. A space is used because
+			// it never starts an unquoted string, like other characters would do in e.g. YAML or HTML attributes.
+			const chColumn = insertOpenCharacter ? position.column : position.column - 1;
+			if (!autoClosingPair.isOK(model.getTokenTypeIfInsertingCharacter(position.lineNumber, chColumn, ' '))) {
+				return null;
+			}
        }

        if (isSubAutoClosingPairPresent) {
diff --git a/src/vs/editor/common/model.ts b/src/vs/editor/common/model.ts
index 0f12fbe999a..ab40faf1541 100644
--- a/src/vs/editor/common/model.ts
+++ b/src/vs/editor/common/model.ts
@@ -13,7 +13,7 @@ import { IRange, Range } from 'vs/editor/common/core/range';
 import { Selection } from 'vs/editor/common/core/selection';
 import { IModelContentChange, IModelContentChangedEvent, IModelDecorationsChangedEvent, IModelLanguageChangedEvent, IModelLanguageConfigurationChangedEvent, IModelOptionsChangedEvent, IModelTokensChangedEvent, ModelInjectedTextChangedEvent, ModelRawContentChangedEvent } from 'vs/editor/common/model/textModelEvents';
 import { SearchData } from 'vs/editor/common/model/textModelSearch';
-import { FormattingOptions } from 'vs/editor/common/modes';
+import { FormattingOptions, StandardTokenType } from 'vs/editor/common/modes';
 import { ThemeColor } from 'vs/platform/theme/common/themeService';
 import { MultilineTokens, MultilineTokens2 } from 'vs/editor/common/model/tokensStore';
 import { TextChange } from 'vs/editor/common/model/textChange';
@@ -936,6 +936,13 @@ export interface ITextModel {
     */
    getLineTokens(lineNumber: number): LineTokens;

+	/**
+	 * Returns the standard token type of `character` if it were to be inserted at the given position.
+	 * The model is not changed. This forces the tokenization of `lineNumber`.
+	 * @internal
+	 */
+	getTokenTypeIfInsertingCharacter(lineNumber: number, column: number, character: string): StandardTokenType;
+
    /**
     * Get the language associated with this model.
     */
diff --git a/src/vs/editor/common/model/textModel.ts b/src/vs/editor/common/model/textModel.ts
index 51b7208cdb8..207e2ad969a 100644
--- a/src/vs/editor/common/model/textModel.ts
+++ b/src/vs/editor/common/model/textModel.ts
@@ -24,7 +24,7 @@ import { IModelContentChangedEvent, IModelDecorationsChangedEvent, IModelLanguag
 import { SearchData, SearchParams, TextModelSearch } from 'vs/editor/common/model/textModelSearch';
 import { TextModelTokenization } from 'vs/editor/common/model/textModelTokens';
 import { getWordAtText } from 'vs/editor/common/model/wordHelper';
-import { FormattingOptions } from 'vs/editor/common/modes';
+import { FormattingOptions, StandardTokenType } from 'vs/editor/common/modes';
 import { ILanguageConfigurationService, ResolvedLanguageConfiguration } from 'vs/editor/common/modes/languageConfigurationRegistry';
 import { NULL_MODE_ID } from 'vs/editor/common/modes/nullMode';
 import { ignoreBracketsInToken } from 'vs/editor/common/modes/supports';
@@ -2110,6 +2110,11 @@ export class TextModel extends Disposable implements model.ITextModel, IDecorati
        return this._getLineTokens(lineNumber);
    }

+	public getTokenTypeIfInsertingCharacter(lineNumber: number, column: number, character: string): StandardTokenType {
+		const position = this.validatePosition(new Position(lineNumber, column));
+		return this._tokenization.getTokenTypeIfInsertingCharacter(position, character);
+	}
+
    private _getLineTokens(lineNumber: number): LineTokens {
        const lineText = this.getLineContent(lineNumber);
        const syntacticTokens = this._tokens.getTokens(this._languageId, lineNumber - 1, lineText);
diff --git a/src/vs/editor/common/model/textModelTokens.ts b/src/vs/editor/common/model/textModelTokens.ts
index 04aa75a2096..0874ecf8829 100644
--- a/src/vs/editor/common/model/textModelTokens.ts
+++ b/src/vs/editor/common/model/textModelTokens.ts
@@ -9,7 +9,7 @@ import { LineTokens } from 'vs/editor/common/core/lineTokens';
 import { Position } from 'vs/editor/common/core/position';
 import { IRange } from 'vs/editor/common/core/range';
 import { TokenizationResult2 } from 'vs/editor/common/core/token';
-import { ILanguageIdCodec, IState, ITokenizationSupport, TokenizationRegistry } from 'vs/editor/common/modes';
+import { ILanguageIdCodec, IState, ITokenizationSupport, StandardTokenType, TokenizationRegistry } from 'vs/editor/common/modes';
 import { nullTokenize2 } from 'vs/editor/common/modes/nullMode';
 import { TextModel } from 'vs/editor/common/model/textModel';
 import { Disposable } from 'vs/base/common/lifecycle';
@@ -309,6 +309,30 @@ export class TextModelTokenization extends Disposable {
        this._textModel.setTokens(builder.tokens, !this._hasLinesToTokenize());
    }

+	public getTokenTypeIfInsertingCharacter(position: Position, character: string): StandardTokenType {
+		if (!this._tokenizationSupport) {
+			return StandardTokenType.Other;
+		}
+
+		this.forceTokenization(position.lineNumber);
+		const lineStartState = this._tokenizationStateStore.getBeginState(position.lineNumber - 1);
+		if (!lineStartState) {
+			return StandardTokenType.Other;
+		}
+
+		// Tokenize the line as if `character` was inserted
+		const lineContent = this._textModel.getLineContent(position.lineNumber);
+		const offset = position.column - 1;
+		const text = lineContent.substring(0, offset) + character + lineContent.substring(offset);
+		const r = safeTokenize(this._languageIdCodec, this._textModel.getLanguageId(), this._tokenizationSupport, text, true, lineStartState);
+		const lineTokens = new LineTokens(r.tokens, text, this._languageIdCodec);
+		if (lineTokens.getCount() === 0) {
+			return StandardTokenType.Other;
+		}
+
+		return lineTokens.getStandardTokenType(lineTokens.findTokenIndexAtOffset(offset));
+	}
+
    public isCheapToTokenize(lineNumber: number): boolean {
        if (!this._tokenizationSupport) {
            return true;

~~~

#### 49. bash

~~~
{
 "command": "N=2000 bash /tmp/w/t.sh --runGlob '**/editor/**/{model,controller,modes,tokenization,suggest,wordOperations,snippet,comment,indentation,linesOperations,bracketMatching}/**/*.test.js' > /tmp/w/o; grep -n \"passing\\|failing\" /tmp/w/o; sed -n '/failing/,$p' /tmp/w/o | grep -A3 \"^  [0-9])\" ; grep -n \"Error:\" /tmp/w/o | sort -k2 | awk -F: '{$1=\"\";print}' | sort | uniq -c\n# baseline with unmodified sources\nmkdir -p /tmp/w/base && cd /testbed && cp -r /tmp/w/repo/out /tmp/w/out_new\ncat > /tmp/w/b.js <<'EOF'\nconst ts=require('/testbed/node_modules/typescript'),cp=require('child_process'),fs=require('fs');\nfor(const f of ['common/controller/cursorTypeOperations','common/model','common/model/textModel','common/model/textModelTokens']){const s=cp.execSync('git -C /testbed show HEAD:src/vs/editor/'+f+'.ts').toString();\nfs.writeFileSync('/tmp/w/repo/out/vs/editor/'+f+'.js',ts.transpileModule(s,{compilerOptions:{target:'es2020',module:'amd',experimentalDecorators:true}}).outputText)}\nEOF\nnode /tmp/w/b.js; N=2000 bash /tmp/w/t.sh --runGlob '**/editor/**/{model,controller,modes,tokenization,suggest,wordOperations,snippet,comment,indentation,linesOperations,bracketMatching}/**/*.test.js' > /tmp/w/o2;  grep \"passing\\|failing\" /tmp/w/o2; sed -n '/failing/,$p' /tmp/w/o2 | grep -A1 \"^  [0-9]*)\"; rm -rf /tmp/w; cd /testbed; git status --short",
 "timeout_s": 600
}
~~~

**Result 49**

~~~
exit code 0, 14.1s
1840:  1348 passing (3s)
1842:  8 failing
  1) SuggestController
       postfix completion reports incorrect position #86984:
     TypeError: result.append is not a function
      at _$ (out/vs/base/browser/dom.js:880:16)
--
  2) SuggestController
       use additionalTextEdits sync when possible:
     TypeError: result.append is not a function
      at _$ (out/vs/base/browser/dom.js:880:16)
--
  3) SuggestController
       resolve additionalTextEdits async when needed:
     TypeError: result.append is not a function
      at _$ (out/vs/base/browser/dom.js:880:16)
--
  4) SuggestController
       resolve additionalTextEdits async when needed (typing):
     TypeError: result.append is not a function
      at _$ (out/vs/base/browser/dom.js:880:16)
--
  5) SuggestController
       resolve additionalTextEdits async when needed (simple conflict):
     TypeError: result.append is not a function
      at _$ (out/vs/base/browser/dom.js:880:16)
--
  6) SuggestController
       resolve additionalTextEdits async when needed (conflict):
     TypeError: result.append is not a function
      at _$ (out/vs/base/browser/dom.js:880:16)
--
  7) SuggestController
       resolve additionalTextEdits async when needed (cancel):
     TypeError: result.append is not a function
      at _$ (out/vs/base/browser/dom.js:880:16)
--
  8) Errors
       should not have unexpected errors in tests:

      AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:
      7       TypeError  result.append is not a function
      1      ✓ microsoft/monaco-editor#122  Unhandled Exception  TypeError  Unable to get property 'replace' of undefined or null reference
      1      ✓ microsoft/monaco-editor#133  Error  Cannot read property 'modeId' of undefined
     21  TypeError  result.append is not a function
  1343 passing (5s)
  13 failing
  1) autoClosingPairs
       issue #61070: backtick should auto-close after a word character:
--
  2) autoClosingPairs
       issue #61070: backtick should auto-close after a word character (composition):
--
  3) autoClosingPairs
       issue #61070: backtick after a word character respects editor.autoClosingQuotes:
--
  4) autoClosingPairs
       issue #61070: quotes should not auto-close when closing a multi-line literal:
--
  5) autoClosingPairs
       issue #61070: quotes should not auto-close when closing a literal ending in an expression:
--
  6) SuggestController
       postfix completion reports incorrect position #86984:
--
  7) SuggestController
       use additionalTextEdits sync when possible:
--
  8) SuggestController
       resolve additionalTextEdits async when needed:
--
  9) SuggestController
       resolve additionalTextEdits async when needed (typing):
--
  10) SuggestController
       resolve additionalTextEdits async when needed (simple conflict):
--
  11) SuggestController
       resolve additionalTextEdits async when needed (conflict):
--
  12) SuggestController
       resolve additionalTextEdits async when needed (cancel):
--
  13) Errors
       should not have unexpected errors in tests:
 M extensions/julia/language-configuration.json
 M src/vs/editor/common/controller/cursorTypeOperations.ts
 M src/vs/editor/common/model.ts
 M src/vs/editor/common/model/textModel.ts
 M src/vs/editor/common/model/textModelTokens.ts
 M src/vs/editor/test/browser/controller/cursor.test.ts

~~~

**Assistant**

~~~
I fixed both problems from the issue. Typing a backtick after `styled.button` now inserts the closing one, with the cursor in between. Typing the closing backtick of a multi-line literal now inserts just that one.

**What was wrong and what changed**
- **Backtick after a word:** the editor doesn't auto-close quotes after a word character, and that rule wrongly included backticks. It now covers only `'` and `"` (in `cursorTypeOperations.ts`).
- **Doubled closing backtick:** on an empty line, or right after `${...}`, the editor couldn't tell it was still inside a string. It now asks the tokenizer whether a space typed at that spot would be inside a string or comment, and skips auto-closing if the language's settings say so. I used a space because a letter would count as the start of an unquoted string in places like YAML values and HTML attributes, which would have stopped quotes auto-closing there.
- **Supporting method:** that check is a new internal method on the text model, `getTokenTypeIfInsertingCharacter`. It is marked `@internal`, so I left `monaco.d.ts` unchanged.
- **Julia:** its backtick pair had no "not in strings or comments" setting, unlike the other built-in languages. Without that, this change would have made closing a Julia backtick string insert two, so I added it.

**Behaviour to know about:** the new check applies to every language and to any auto-closing pair marked as not allowed in strings or comments. For example, typing `'` on an empty line inside a template literal no longer inserts a pair, which matches how non-empty lines already behaved.

**Tests**
- I added five tests to `cursor.test.ts`: the issue's examples, accent-key (composition) input, each `autoClosingQuotes` setting, multi-line literals and literals ending in `${...}`. All five failed before the fix, and the whole file now passes (241 tests).
- In a wider set of editor tests, 8 fail with or without my change. Seven are `SuggestController` tests that hit a missing DOM function in the Node test setup, and the eighth is the general "unexpected errors" check.
- The full `src` type-check and lint on the changed TypeScript files are clean.
- I checked the space-based approach against the real JavaScript, Julia, YAML, shell, HTML and Go grammars, but haven't tried it in a running VS Code window.
~~~

Session completed.
