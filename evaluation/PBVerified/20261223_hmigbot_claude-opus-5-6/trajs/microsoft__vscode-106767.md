# microsoft__vscode-106767

Local evaluation result: resolved.

Submitted patch SHA-256: `54cd4e36961794eba6dd435267777c6bc3a50831241867810f7a64898a9dd0a9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; ls src/vs/editor/contrib/suggest src/vs/editor/contrib/suggest/test; cat src/vs/editor/contrib/suggest/suggestModel.ts
~~~

#### 2. bash

~~~
cat src/vs/editor/contrib/suggest/completionModel.ts; cat src/vs/editor/contrib/suggest/test/suggestModel.test.ts; grep -n '"scripts"' -A40 package.json; ls test/unit out 2>/dev/null | head -30
~~~

**Result 1**

~~~
exit code 0, 0.7s
8ce35fa28d Merge pull request #106726 from microsoft/sandy081/fixUserDataInitFreeze
6f56451b59 remove perf markups for user data init
eba27a041d Accept suggestion
 M package.json
 M yarn.lock
?? package-lock.json
src/vs/editor/contrib/suggest:
completionModel.ts
media
suggest.ts
suggestAlternatives.ts
suggestCommitCharacters.ts
suggestController.ts
suggestMemory.ts
suggestModel.ts
suggestOvertypingCapturer.ts
suggestWidget.ts
test
wordContextKey.ts
wordDistance.ts

src/vs/editor/contrib/suggest/test:
completionModel.test.ts
suggest.test.ts
suggestController.test.ts
suggestMemory.test.ts
suggestModel.test.ts
wordDistance.test.ts
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { isNonEmptyArray } from 'vs/base/common/arrays';
import { TimeoutTimer } from 'vs/base/common/async';
import { onUnexpectedError } from 'vs/base/common/errors';
import { Emitter, Event } from 'vs/base/common/event';
import { IDisposable, dispose, DisposableStore } from 'vs/base/common/lifecycle';
import { ICodeEditor } from 'vs/editor/browser/editorBrowser';
import { CursorChangeReason, ICursorSelectionChangedEvent } from 'vs/editor/common/controller/cursorEvents';
import { Position, IPosition } from 'vs/editor/common/core/position';
import { Selection } from 'vs/editor/common/core/selection';
import { ITextModel, IWordAtPosition } from 'vs/editor/common/model';
import { CompletionItemProvider, StandardTokenType, CompletionContext, CompletionProviderRegistry, CompletionTriggerKind, CompletionItemKind } from 'vs/editor/common/modes';
import { CompletionModel } from './completionModel';
import { CompletionItem, getSuggestionComparator, provideSuggestionItems, getSnippetSuggestSupport, SnippetSortOrder, CompletionOptions } from './suggest';
import { SnippetController2 } from 'vs/editor/contrib/snippet/snippetController2';
import { CancellationTokenSource } from 'vs/base/common/cancellation';
import { IEditorWorkerService } from 'vs/editor/common/services/editorWorkerService';
import { WordDistance } from 'vs/editor/contrib/suggest/wordDistance';
import { EditorOption } from 'vs/editor/common/config/editorOptions';
import { isLowSurrogate, isHighSurrogate } from 'vs/base/common/strings';
import { IClipboardService } from 'vs/platform/clipboard/common/clipboardService';

export interface ICancelEvent {
	readonly retrigger: boolean;
}

export interface ITriggerEvent {
	readonly auto: boolean;
	readonly shy: boolean;
	readonly position: IPosition;
}

export interface ISuggestEvent {
	readonly completionModel: CompletionModel;
	readonly isFrozen: boolean;
	readonly auto: boolean;
	readonly shy: boolean;
}

export interface SuggestTriggerContext {
	readonly auto: boolean;
	readonly shy: boolean;
	readonly triggerCharacter?: string;
}

export class LineContext {

	static shouldAutoTrigger(editor: ICodeEditor): boolean {
		if (!editor.hasModel()) {
			return false;
		}
		const model = editor.getModel();
		const pos = editor.getPosition();
		model.tokenizeIfCheap(pos.lineNumber);

		const word = model.getWordAtPosition(pos);
		if (!word) {
			return false;
		}
		if (word.endColumn !== pos.column) {
			return false;
		}
		if (!isNaN(Number(word.word))) {
			return false;
		}
		return true;
	}

	readonly lineNumber: number;
	readonly column: number;
	readonly leadingLineContent: string;
	readonly leadingWord: IWordAtPosition;
	readonly auto: boolean;
	readonly shy: boolean;

	constructor(model: ITextModel, position: Position, auto: boolean, shy: boolean) {
		this.leadingLineContent = model.getLineContent(position.lineNumber).substr(0, position.column - 1);
		this.leadingWord = model.getWordUntilPosition(position);
		this.lineNumber = position.lineNumber;
		this.column = position.column;
		this.auto = auto;
		this.shy = shy;
	}
}

export const enum State {
	Idle = 0,
	Manual = 1,
	Auto = 2
}

export class SuggestModel implements IDisposable {

	private readonly _toDispose = new DisposableStore();
	private _quickSuggestDelay: number = 10;
	private readonly _triggerCharacterListener = new DisposableStore();
	private readonly _triggerQuickSuggest = new TimeoutTimer();
	private _state: State = State.Idle;

	private _requestToken?: CancellationTokenSource;
	private _context?: LineContext;
	private _currentSelection: Selection;

	private _completionModel: CompletionModel | undefined;
	private readonly _completionDisposables = new DisposableStore();
	private readonly _onDidCancel = new Emitter<ICancelEvent>();
	private readonly _onDidTrigger = new Emitter<ITriggerEvent>();
	private readonly _onDidSuggest = new Emitter<ISuggestEvent>();

	readonly onDidCancel: Event<ICancelEvent> = this._onDidCancel.event;
	readonly onDidTrigger: Event<ITriggerEvent> = this._onDidTrigger.event;
	readonly onDidSuggest: Event<ISuggestEvent> = this._onDidSuggest.event;

	constructor(
		private readonly _editor: ICodeEditor,
		private readonly _editorWorkerService: IEditorWorkerService,
		private readonly _clipboardService: IClipboardService
	) {
		this._currentSelection = this._editor.getSelection() || new Selection(1, 1, 1, 1);

		// wire up various listeners
		this._toDispose.add(this._editor.onDidChangeModel(() => {
			this._updateTriggerCharacters();
			this.cancel();
		}));
		this._toDispose.add(this._editor.onDidChangeModelLanguage(() => {
			this._updateTriggerCharacters();
			this.cancel();
		}));
		this._toDispose.add(this._editor.onDidChangeConfiguration(() => {
			this._updateTriggerCharacters();
			this._updateQuickSuggest();
		}));
		this._toDispose.add(CompletionProviderRegistry.onDidChange(() => {
			this._updateTriggerCharacters();
			this._updateActiveSuggestSession();
		}));
		this._toDispose.add(this._editor.onDidChangeCursorSelectio
...[6011 characters omitted]...
(pos.column - 1 - 1, 0)));
					const inValidScope = quickSuggestions.other && tokenType === StandardTokenType.Other
						|| quickSuggestions.comments && tokenType === StandardTokenType.Comment
						|| quickSuggestions.strings && tokenType === StandardTokenType.String;

					if (!inValidScope) {
						return;
					}
				}

				// we made it till here -> trigger now
				this.trigger({ auto: true, shy: false });

			}, this._quickSuggestDelay);

		}
	}

	private _refilterCompletionItems(): void {
		// Re-filter suggestions. This MUST run async because filtering/scoring
		// uses the model content AND the cursor position. The latter is NOT
		// updated when the document has changed (the event which drives this method)
		// and therefore a little pause (next mirco task) is needed. See:
		// https://stackoverflow.com/questions/25915634/difference-between-microtask-and-macrotask-within-an-event-loop-context#25933985
		Promise.resolve().then(() => {
			if (this._state === State.Idle) {
				return;
			}
			if (!this._editor.hasModel()) {
				return;
			}
			const model = this._editor.getModel();
			const position = this._editor.getPosition();
			const ctx = new LineContext(model, position, this._state === State.Auto, false);
			this._onNewContext(ctx);
		});
	}

	trigger(context: SuggestTriggerContext, retrigger: boolean = false, onlyFrom?: Set<CompletionItemProvider>, existingItems?: CompletionItem[]): void {
		if (!this._editor.hasModel()) {
			return;
		}

		const model = this._editor.getModel();
		const auto = context.auto;
		const ctx = new LineContext(model, this._editor.getPosition(), auto, context.shy);

		// Cancel previous requests, change state & update UI
		this.cancel(retrigger);
		this._state = auto ? State.Auto : State.Manual;
		this._onDidTrigger.fire({ auto, shy: context.shy, position: this._editor.getPosition() });

		// Capture context when request was sent
		this._context = ctx;

		// Build context for request
		let suggestCtx: CompletionContext;
		if (context.triggerCharacter) {
			suggestCtx = {
				triggerKind: CompletionTriggerKind.TriggerCharacter,
				triggerCharacter: context.triggerCharacter
			};
		} else if (onlyFrom && onlyFrom.size > 0) {
			suggestCtx = { triggerKind: CompletionTriggerKind.TriggerForIncompleteCompletions };
		} else {
			suggestCtx = { triggerKind: CompletionTriggerKind.Invoke };
		}

		this._requestToken = new CancellationTokenSource();

		// kind filter and snippet sort rules
		const snippetSuggestions = this._editor.getOption(EditorOption.snippetSuggestions);
		let snippetSortOrder = SnippetSortOrder.Inline;
		switch (snippetSuggestions) {
			case 'top':
				snippetSortOrder = SnippetSortOrder.Top;
				break;
			// 	↓ that's the default anyways...
			// case 'inline':
			// 	snippetSortOrder = SnippetSortOrder.Inline;
			// 	break;
			case 'bottom':
				snippetSortOrder = SnippetSortOrder.Bottom;
				break;
		}

		let itemKindFilter = SuggestModel._createItemKindFilter(this._editor);
		let wordDistance = WordDistance.create(this._editorWorkerService, this._editor);

		let completions = provideSuggestionItems(
			model,
			this._editor.getPosition(),
			new CompletionOptions(snippetSortOrder, itemKindFilter, onlyFrom),
			suggestCtx,
			this._requestToken.token
		);

		Promise.all([completions, wordDistance]).then(async ([completions, wordDistance]) => {

			dispose(this._requestToken);

			if (this._state === State.Idle) {
				return;
			}

			if (!this._editor.hasModel()) {
				return;
			}

			let clipboardText: string | undefined;
			if (completions.needsClipboard || isNonEmptyArray(existingItems)) {
				clipboardText = await this._clipboardService.readText();
			}

			const model = this._editor.getModel();
			let items = completions.items;

			if (isNonEmptyArray(existingItems)) {
				const cmpFn = getSuggestionComparator(snippetSortOrder);
				items = items.concat(existingItems).sort(cmpFn);
			}

			const ctx = new LineContext(model, this._editor.getPosition(), auto, context.shy);
			this._completionModel = new CompletionModel(items, this._context!.column, {
				leadingLineContent: ctx.leadingLineContent,
				characterCountDelta: ctx.column - this._context!.column
			},
				wordDistance,
				this._editor.getOption(EditorOption.suggest),
				this._editor.getOption(EditorOption.snippetSuggestions),
				clipboardText
			);

			// store containers so that they can be disposed later
			this._completionDisposables.add(completions.dispoables);

			this._onNewContext(ctx);

		}).catch(onUnexpectedError);
	}

	private static _createItemKindFilter(editor: ICodeEditor): Set<CompletionItemKind> {
		// kind filter and snippet sort rules
		const result = new Set<CompletionItemKind>();

		// snippet setting
		const snippetSuggestions = editor.getOption(EditorOption.snippetSuggestions);
		if (snippetSuggestions === 'none') {
			result.add(CompletionItemKind.Snippet);
		}

		// type setting
		const suggestOptions = editor.getOption(EditorOption.suggest);
		if (!suggestOptions.showMethods) { result.add(CompletionItemKind.Method); }
		if (!suggestOptions.showFunctions) { result.add(CompletionItemKind.Function); }
		if (!suggestOptions.showConstructors) { result.add(CompletionItemKind.Constructor); }
		if (!suggestOptions.showFields) { result.add(CompletionItemKind.Field); }
		if (!suggestOptions.showVariables) { result.add(CompletionItemKind.Variable); }
		if (!suggestOptions.showClasses) { result.add(CompletionItemKind.Class); }
		if (!suggestOptions.showStructs) { result.add(CompletionItemKind.Struct); }
		if (!suggestOptions.showInterfaces) { result.add(CompletionItemKind.Interface); }
		if (!suggestOptions.showModules) { result.add(CompletionItemKind.Module); }
		if (!suggestOptions.showProperties) { result.add(CompletionItemKind.Property); }
		if (!suggestOptions.showEvents) { result.add(CompletionItemKind.Event); }
		if (!suggestOptions.showOperators) { result.add(CompletionItemKind.Operator); }
		if (!suggestOptions.showUnits) { result.add(CompletionItemKind.Unit); }
		if (!suggestOptions.showValues) { result.add(CompletionItemKind.Value); }
		if (!suggestOptions.showConstants) { result.add(CompletionItemKind.Constant); }
		if (!suggestOptions.showEnums) { result.add(CompletionItemKind.Enum); }
		if (!suggestOptions.showEnumMembers) { result.add(CompletionItemKind.EnumMember); }
		if (!suggestOptions.showKeywords) { result.add(CompletionItemKind.Keyword); }
		if (!suggestOptions.showWords) { result.add(CompletionItemKind.Text); }
		if (!suggestOptions.showColors) { result.add(CompletionItemKind.Color); }
		if (!suggestOptions.showFiles) { result.add(CompletionItemKind.File); }
		if (!suggestOptions.showReferences) { result.add(CompletionItemKind.Reference); }
		if (!suggestOptions.showColors) { result.add(CompletionItemKind.Customcolor); }
		if (!suggestOptions.showFolders) { result.add(CompletionItemKind.Folder); }
		if (!suggestOptions.showTypeParameters) { result.add(CompletionItemKind.TypeParameter); }
		if (!suggestOptions.showSnippets) { result.add(CompletionItemKind.Snippet); }
		if (!suggestOptions.showUsers) { result.add(CompletionItemKind.User); }
		if (!suggestOptions.showIssues) { result.add(CompletionItemKind.Issue); }

		return result;
	}

	private _onNewContext(ctx: LineContext): void {

		if (!this._context) {
			// happens when 24x7 IntelliSense is enabled and still in its delay
			return;
		}

		if (ctx.lineNumber !== this._context.lineNumber) {
			// e.g. happens when pressing Enter while IntelliSense is computed
			this.cancel();
			return;
		}

		if (ctx.leadingWord.startColumn < this._context.leadingWord.startColumn) {
			// happens when the current word gets outdented
			this.cancel();
			return;
		}

		if (ctx.column < this._context.column) {
			// typed -> moved cursor LEFT -> retrigger if still on a word
			if (ctx.leadingWord.word) {
				this.trigger({ auto: this._context.auto, shy: false }, true);
			} else {
				this.cancel();
			}
			return;
		}

		if (!this._completionModel) {
			// happens when IntelliSense is not yet computed
			return;
		}

		if (ctx.leadingWord.word.length !== 0 && ctx.leadingWord.startColumn > this._context.leadingWord.startColumn) {
			// started a new word while IntelliSense shows -> retrigger
			this.trigger({ auto: this._context.auto, shy: false }, true);
			return;
		}

		if (ctx.column > this._context.column && this._completionModel.incomplete.size > 0 && ctx.leadingWord.word.length !== 0) {
			// typed -> moved cursor RIGHT & incomple model & still on a word -> retrigger
			const { incomplete } = this._completionModel;
			const adopted = this._completionModel.adopt(incomplete);
			this.trigger({ auto: this._state === State.Auto, shy: false }, true, incomplete, adopted);

		} else {
			// typed -> moved cursor RIGHT -> update UI
			let oldLineContext = this._completionModel.lineContext;
			let isFrozen = false;

			this._completionModel.lineContext = {
				leadingLineContent: ctx.leadingLineContent,
				characterCountDelta: ctx.column - this._context.column
			};

			if (this._completionModel.items.length === 0) {

				if (LineContext.shouldAutoTrigger(this._editor) && this._context.leadingWord.endColumn < ctx.leadingWord.startColumn) {
					// retrigger when heading into a new word
					this.trigger({ auto: this._context.auto, shy: false }, true);
					return;
				}

				if (!this._context.auto) {
					// freeze when IntelliSense was manually requested
					this._completionModel.lineContext = oldLineContext;
					isFrozen = this._completionModel.items.length > 0;

					if (isFrozen && ctx.leadingWord.word.length === 0) {
						// there were results before but now there aren't
						// and also we are not on a word anymore -> cancel
						this.cancel();
						return;
					}

				} else {
					// nothing left
					this.cancel();
					return;
				}
			}

			this._onDidSuggest.fire({
				completionModel: this._completionModel,
				auto: this._context.auto,
				shy: this._context.shy,
				isFrozen,
			});
		}
	}
}

~~~

**Result 2**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { fuzzyScore, fuzzyScoreGracefulAggressive, FuzzyScorer, FuzzyScore, anyScore } from 'vs/base/common/filters';
import { CompletionItemProvider, CompletionItemKind } from 'vs/editor/common/modes';
import { CompletionItem } from './suggest';
import { InternalSuggestOptions } from 'vs/editor/common/config/editorOptions';
import { WordDistance } from 'vs/editor/contrib/suggest/wordDistance';
import { CharCode } from 'vs/base/common/charCode';
import { compareIgnoreCase } from 'vs/base/common/strings';

type StrictCompletionItem = Required<CompletionItem>;

/* __GDPR__FRAGMENT__
	"ICompletionStats" : {
		"suggestionCount" : { "classification": "SystemMetaData", "purpose": "FeatureInsight", "isMeasurement": true },
		"snippetCount": { "classification": "SystemMetaData", "purpose": "FeatureInsight", "isMeasurement": true },
		"textCount": { "classification": "SystemMetaData", "purpose": "FeatureInsight", "isMeasurement": true }
	}
*/
// __GDPR__TODO__: This is a dynamically extensible structure which can not be declared statically.
export interface ICompletionStats {
	suggestionCount: number;
	snippetCount: number;
	textCount: number;
	[name: string]: any;
}

export class LineContext {
	constructor(
		readonly leadingLineContent: string,
		readonly characterCountDelta: number,
	) { }
}

const enum Refilter {
	Nothing = 0,
	All = 1,
	Incr = 2
}

/**
 * Sorted, filtered completion view model
 * */
export class CompletionModel {

	private readonly _items: CompletionItem[];
	private readonly _column: number;
	private readonly _wordDistance: WordDistance;
	private readonly _options: InternalSuggestOptions;
	private readonly _snippetCompareFn = CompletionModel._compareCompletionItems;

	private _lineContext: LineContext;
	private _refilterKind: Refilter;
	private _filteredItems?: StrictCompletionItem[];
	private _isIncomplete?: Set<CompletionItemProvider>;
	private _stats?: ICompletionStats;

	constructor(
		items: CompletionItem[],
		column: number,
		lineContext: LineContext,
		wordDistance: WordDistance,
		options: InternalSuggestOptions,
		snippetSuggestions: 'top' | 'bottom' | 'inline' | 'none',
		readonly clipboardText: string | undefined
	) {
		this._items = items;
		this._column = column;
		this._wordDistance = wordDistance;
		this._options = options;
		this._refilterKind = Refilter.All;
		this._lineContext = lineContext;

		if (snippetSuggestions === 'top') {
			this._snippetCompareFn = CompletionModel._compareCompletionItemsSnippetsUp;
		} else if (snippetSuggestions === 'bottom') {
			this._snippetCompareFn = CompletionModel._compareCompletionItemsSnippetsDown;
		}
	}

	get lineContext(): LineContext {
		return this._lineContext;
	}

	set lineContext(value: LineContext) {
		if (this._lineContext.leadingLineContent !== value.leadingLineContent
			|| this._lineContext.characterCountDelta !== value.characterCountDelta
		) {
			this._refilterKind = this._lineContext.characterCountDelta < value.characterCountDelta && this._filteredItems ? Refilter.Incr : Refilter.All;
			this._lineContext = value;
		}
	}

	get items(): CompletionItem[] {
		this._ensureCachedState();
		return this._filteredItems!;
	}

	get incomplete(): Set<CompletionItemProvider> {
		this._ensureCachedState();
		return this._isIncomplete!;
	}

	adopt(except: Set<CompletionItemProvider>): CompletionItem[] {
		let res: CompletionItem[] = [];
		for (let i = 0; i < this._items.length;) {
			if (!except.has(this._items[i].provider)) {
				res.push(this._items[i]);

				// unordered removed
				this._items[i] = this._items[this._items.length - 1];
				this._items.pop();
			} else {
				// continue with next item
				i++;
			}
		}
		this._refilterKind = Refilter.All;
		return res;
	}

	get stats(): ICompletionStats {
		this._ensureCachedState();
		return this._stats!;
	}

	private _ensureCachedState(): void {
		if (this._refilterKind !== Refilter.Nothing) {
			this._createCachedState();
		}
	}

	private _createCachedState(): void {

		this._isIncomplete = new Set();
		this._stats = { suggestionCount: 0, snippetCount: 0, textCount: 0 };

		const { leadingLineContent, characterCountDelta } = this._lineContext;
		let word = '';
		let wordLow = '';

		// incrementally filter less
		const source = this._refilterKind === Refilter.All ? this._items : this._filteredItems!;
		const target: StrictCompletionItem[] = [];

		// picks a score function based on the number of
		// items that we have to score/filter and based on the
		// user-configuration
		const scoreFn: FuzzyScorer = (!this._options.filterGraceful || source.length > 2000) ? fuzzyScore : fuzzyScoreGracefulAggressive;

		for (let i = 0; i < source.length; i++) {

			const item = source[i];

			if (item.isInvalid) {
				continue; // SKIP invalid items
			}

			// collect those supports that signaled having
			// an incomplete result
			if (item.container.incomplete) {
				this._isIncomplete.add(item.provider);
			}

			// 'word' is that remainder of the current line that we
			// filter and score against. In theory each suggestion uses a
			// different word, but in practice not - that's why we cache
			const overwriteBefore = item.position.column - item.editStart.column;
			const wordLen = overwriteBefore + characterCountDelta - (item.position.column - this._column);
			if (word.length !== wordLen) {
				word = wordLen === 0 ? '' : leadingLineContent.slice(-wordLen);
				wordLow = word.toLowerCase();
			}

			// remember the word against which this item was
			// scored
			item.word = word;

			if (wordLen === 0) {
				// when there is nothing to score against, don't
				// event try to do. Use a const rank and rely on
				// the
...[23487 characters omitted]...
hOracle((model, editor) => {

			return assertEvent(model.onDidSuggest, () => {
				editor.setPosition({ lineNumber: 1, column: 1 });
				editor.trigger('keyboard', Handler.Type, { text: 'a' });
			}, event => {
				assert.equal(event.completionModel.items.length, 1);
				assert.equal(event.completionModel.items[0].completion.label, 'abc');

				return assertEvent(model.onDidSuggest, () => {
					editor.executeEdits('test', [EditOperation.replace(new Range(1, 1, 1, 2), 'ä')]);

				}, event => {
					// suggest model changed to äbc
					assert.equal(event.completionModel.items.length, 1);
					assert.equal(event.completionModel.items[0].completion.label, 'äbc');

				});
			});
		});
	});

	test('Backspace should not always cancel code completion, #36491', function () {
		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, alwaysSomethingSupport));

		return withOracle(async (model, editor) => {
			await assertEvent(model.onDidSuggest, () => {
				editor.setPosition({ lineNumber: 1, column: 4 });
				editor.trigger('keyboard', Handler.Type, { text: 'd' });

			}, event => {
				assert.equal(event.auto, true);
				assert.equal(event.completionModel.items.length, 1);
				const [first] = event.completionModel.items;

				assert.equal(first.provider, alwaysSomethingSupport);
			});

			await assertEvent(model.onDidSuggest, () => {
				CoreEditingCommands.DeleteLeft.runEditorCommand(null, editor, null);

			}, event => {
				assert.equal(event.auto, true);
				assert.equal(event.completionModel.items.length, 1);
				const [first] = event.completionModel.items;

				assert.equal(first.provider, alwaysSomethingSupport);
			});
		});
	});

	test('Text changes for completion CodeAction are affected by the completion #39893', function () {
		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, {
			provideCompletionItems(doc, pos): CompletionList {
				return {
					incomplete: true,
					suggestions: [{
						label: 'bar',
						kind: CompletionItemKind.Property,
						insertText: 'bar',
						range: Range.fromPositions(pos.delta(0, -2), pos),
						additionalTextEdits: [{
							text: ', bar',
							range: { startLineNumber: 1, endLineNumber: 1, startColumn: 17, endColumn: 17 }
						}]
					}]
				};
			}
		}));

		model.setValue('ba; import { foo } from "./b"');

		return withOracle(async (sugget, editor) => {
			class TestCtrl extends SuggestController {
				_insertSuggestion(item: ISelectedSuggestion, flags: number = 0) {
					super._insertSuggestion(item, flags);
				}
			}
			const ctrl = <TestCtrl>editor.registerAndInstantiateContribution(TestCtrl.ID, TestCtrl);
			editor.registerAndInstantiateContribution(SnippetController2.ID, SnippetController2);

			await assertEvent(sugget.onDidSuggest, () => {
				editor.setPosition({ lineNumber: 1, column: 3 });
				sugget.trigger({ auto: false, shy: false });
			}, event => {

				assert.equal(event.completionModel.items.length, 1);
				const [first] = event.completionModel.items;
				assert.equal(first.completion.label, 'bar');

				ctrl._insertSuggestion({ item: first, index: 0, model: event.completionModel });
			});

			assert.equal(
				model.getValue(),
				'bar; import { foo, bar } from "./b"'
			);
		});
	});

	test('Completion unexpectedly triggers on second keypress of an edit group in a snippet #43523', function () {

		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, alwaysSomethingSupport));

		return withOracle((model, editor) => {
			return assertEvent(model.onDidSuggest, () => {
				editor.setValue('d');
				editor.setSelection(new Selection(1, 1, 1, 2));
				editor.trigger('keyboard', Handler.Type, { text: 'e' });

			}, event => {
				assert.equal(event.auto, true);
				assert.equal(event.completionModel.items.length, 1);
				const [first] = event.completionModel.items;

				assert.equal(first.provider, alwaysSomethingSupport);
			});
		});
	});


	test('Fails to render completion details #47988', function () {

		let disposeA = 0;
		let disposeB = 0;

		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, {
			provideCompletionItems(doc, pos) {
				return {
					incomplete: true,
					suggestions: [{
						kind: CompletionItemKind.Folder,
						label: 'CompleteNot',
						insertText: 'Incomplete',
						sortText: 'a',
						range: getDefaultSuggestRange(doc, pos)
					}],
					dispose() { disposeA += 1; }
				};
			}
		}));
		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, {
			provideCompletionItems(doc, pos) {
				return {
					incomplete: false,
					suggestions: [{
						kind: CompletionItemKind.Folder,
						label: 'Complete',
						insertText: 'Complete',
						sortText: 'z',
						range: getDefaultSuggestRange(doc, pos)
					}],
					dispose() { disposeB += 1; }
				};
			},
			resolveCompletionItem(item) {
				return item;
			},
		}));

		return withOracle(async (model, editor) => {

			await assertEvent(model.onDidSuggest, () => {
				editor.setValue('');
				editor.setSelection(new Selection(1, 1, 1, 1));
				editor.trigger('keyboard', Handler.Type, { text: 'c' });

			}, event => {
				assert.equal(event.auto, true);
				assert.equal(event.completionModel.items.length, 2);
				assert.equal(disposeA, 0);
				assert.equal(disposeB, 0);
			});

			await assertEvent(model.onDidSuggest, () => {
				editor.trigger('keyboard', Handler.Type, { text: 'o' });
			}, event => {
				assert.equal(event.auto, true);
				assert.equal(event.completionModel.items.length, 2);

				// clean up
				model.clear();
				assert.equal(disposeA, 2); // provide got called two times!
				assert.equal(disposeB, 1);
			});

		});
	});


	test('Trigger (full) completions when (incomplete) completions are already active #99504', function () {

		let countA = 0;
		let countB = 0;

		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, {
			provideCompletionItems(doc, pos) {
				countA += 1;
				return {
					incomplete: false, // doesn't matter if incomplete or not
					suggestions: [{
						kind: CompletionItemKind.Class,
						label: 'Z aaa',
						insertText: 'Z aaa',
						range: new Range(1, 1, pos.lineNumber, pos.column)
					}],
				};
			}
		}));
		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, {
			provideCompletionItems(doc, pos) {
				countB += 1;
				return {
					incomplete: false,
					suggestions: [{
						kind: CompletionItemKind.Folder,
						label: 'aaa',
						insertText: 'aaa',
						range: getDefaultSuggestRange(doc, pos)
					}],
				};
			},
		}));

		return withOracle(async (model, editor) => {

			await assertEvent(model.onDidSuggest, () => {
				editor.setValue('');
				editor.setSelection(new Selection(1, 1, 1, 1));
				editor.trigger('keyboard', Handler.Type, { text: 'Z' });

			}, event => {
				assert.equal(event.auto, true);
				assert.equal(event.completionModel.items.length, 1);
				assert.equal(event.completionModel.items[0].textLabel, 'Z aaa');
			});

			await assertEvent(model.onDidSuggest, () => {
				// started another word: Z a|
				// item should be: Z aaa, aaa
				editor.trigger('keyboard', Handler.Type, { text: ' a' });
			}, event => {
				assert.equal(event.auto, true);
				assert.equal(event.completionModel.items.length, 2);
				assert.equal(event.completionModel.items[0].textLabel, 'Z aaa');
				assert.equal(event.completionModel.items[1].textLabel, 'aaa');

				assert.equal(countA, 2); // should we keep the suggestions from the "active" provider?
				assert.equal(countB, 2);
			});
		});
	});
});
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
31-    "precommit": "node build/gulpfile.hygiene.js",
32-    "gulp": "gulp --max_old_space_size=8192",
33-    "electron": "node build/lib/electron",
34-    "7z": "7z",
35-    "update-grammars": "node build/npm/update-all-grammars.js",
36-    "update-localization-extension": "node build/npm/update-localization-extension.js",
37-    "smoketest": "cd test/smoke && node test/index.js",
38-    "download-builtin-extensions": "node build/lib/builtInExtensions.js",
39-    "monaco-compile-check": "tsc -p src/tsconfig.monaco.json --noEmit",
40-    "tsec-compile-check": "node_modules/tsec/bin/tsec -p src/tsconfig.json --noEmit",
41-    "valid-layers-check": "node build/lib/layersChecker.js",
42-    "strict-function-types-watch": "tsc --watch -p src/tsconfig.json --noEmit --strictFunctionTypes",
43-    "update-distro": "node build/npm/update-distro.js",
44-    "web": "node resources/web/code-web.js",
45-    "compile-web": "gulp compile-web --max_old_space_size=4095",
46-    "watch-web": "gulp watch-web --max_old_space_size=4095",
47-    "eslint": "eslint -c .eslintrc.json --rulesdir ./build/lib/eslint --ext .ts --ext .js ./src/vs ./extensions"
48-  },
49-  "dependencies": {
50-    "applicationinsights": "1.0.8",
51-    "chokidar": "3.2.3",
test/unit:
README.md
assert.js
browser
coverage.js
electron
node

~~~

**Assistant**

~~~
The output got truncated, so I'm reading the missing parts plus the history of this branch and its test.
~~~

#### 3. bash

~~~
sed -n 140,335p src/vs/editor/contrib/suggest/suggestModel.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
			this._updateActiveSuggestSession();
		}));
		this._toDispose.add(this._editor.onDidChangeCursorSelection(e => {
			this._onCursorChange(e);
		}));

		let editorIsComposing = false;
		this._toDispose.add(this._editor.onDidCompositionStart(() => {
			editorIsComposing = true;
		}));
		this._toDispose.add(this._editor.onDidCompositionEnd(() => {
			// refilter when composition ends
			editorIsComposing = false;
			this._refilterCompletionItems();
		}));
		this._toDispose.add(this._editor.onDidChangeModelContent(() => {
			// only filter completions when the editor isn't
			// composing a character, e.g. ¨ + u makes ü but just
			// ¨ cannot be used for filtering
			if (!editorIsComposing) {
				this._refilterCompletionItems();
			}
		}));

		this._updateTriggerCharacters();
		this._updateQuickSuggest();
	}

	dispose(): void {
		dispose(this._triggerCharacterListener);
		dispose([this._onDidCancel, this._onDidSuggest, this._onDidTrigger, this._triggerQuickSuggest]);
		this._toDispose.dispose();
		this._completionDisposables.dispose();
		this.cancel();
	}

	// --- handle configuration & precondition changes

	private _updateQuickSuggest(): void {
		this._quickSuggestDelay = this._editor.getOption(EditorOption.quickSuggestionsDelay);

		if (isNaN(this._quickSuggestDelay) || (!this._quickSuggestDelay && this._quickSuggestDelay !== 0) || this._quickSuggestDelay < 0) {
			this._quickSuggestDelay = 10;
		}
	}

	private _updateTriggerCharacters(): void {
		this._triggerCharacterListener.clear();

		if (this._editor.getOption(EditorOption.readOnly)
			|| !this._editor.hasModel()
			|| !this._editor.getOption(EditorOption.suggestOnTriggerCharacters)) {

			return;
		}

		const supportsByTriggerCharacter = new Map<string, Set<CompletionItemProvider>>();
		for (const support of CompletionProviderRegistry.all(this._editor.getModel())) {
			for (const ch of support.triggerCharacters || []) {
				let set = supportsByTriggerCharacter.get(ch);
				if (!set) {
					set = new Set();
					set.add(getSnippetSuggestSupport());
					supportsByTriggerCharacter.set(ch, set);
				}
				set.add(support);
			}
		}


		const checkTriggerCharacter = (text?: string) => {

			if (!text) {
				// came here from the compositionEnd-event
				const position = this._editor.getPosition()!;
				const model = this._editor.getModel()!;
				text = model.getLineContent(position.lineNumber).substr(0, position.column - 1);
			}

			let lastChar = '';
			if (isLowSurrogate(text.charCodeAt(text.length - 1))) {
				if (isHighSurrogate(text.charCodeAt(text.length - 2))) {
					lastChar = text.substr(text.length - 2);
				}
			} else {
				lastChar = text.charAt(text.length - 1);
			}

			const supports = supportsByTriggerCharacter.get(lastChar);
			if (supports) {
				// keep existing items that where not computed by the
				// supports/providers that want to trigger now
				const items = this._completionModel?.adopt(supports);
				this.trigger({ auto: true, shy: false, triggerCharacter: lastChar }, Boolean(this._completionModel), supports, items);
			}
		};

		this._triggerCharacterListener.add(this._editor.onDidType(checkTriggerCharacter));
		this._triggerCharacterListener.add(this._editor.onDidCompositionEnd(checkTriggerCharacter));
	}

	// --- trigger/retrigger/cancel suggest

	get state(): State {
		return this._state;
	}

	cancel(retrigger: boolean = false): void {
		if (this._state !== State.Idle) {
			this._triggerQuickSuggest.cancel();
			if (this._requestToken) {
				this._requestToken.cancel();
				this._requestToken = undefined;
			}
			this._state = State.Idle;
			this._completionModel = undefined;
			this._context = undefined;
			this._onDidCancel.fire({ retrigger });
		}
	}

	clear() {
		this._completionDisposables.clear();
	}

	private _updateActiveSuggestSession(): void {
		if (this._state !== State.Idle) {
			if (!this._editor.hasModel() || !CompletionProviderRegistry.has(this._editor.getModel())) {
				this.cancel();
			} else {
				this.trigger({ auto: this._state === State.Auto, shy: false }, true);
			}
		}
	}

	private _onCursorChange(e: ICursorSelectionChangedEvent): void {

		if (!this._editor.hasModel()) {
			return;
		}

		const model = this._editor.getModel();
		const prevSelection = this._currentSelection;
		this._currentSelection = this._editor.getSelection();

		if (!e.selection.isEmpty()
			|| e.reason !== CursorChangeReason.NotSet
			|| (e.source !== 'keyboard' && e.source !== 'deleteLeft')
		) {
			// Early exit if nothing needs to be done!
			// Leave some form of early exit check here if you wish to continue being a cursor position change listener ;)
			this.cancel();
			return;
		}

		if (!CompletionProviderRegistry.has(model)) {
			return;
		}

		if (this._state === State.Idle) {

			if (this._editor.getOption(EditorOption.quickSuggestions) === false) {
				// not enabled
				return;
			}

			if (!prevSelection.containsRange(this._currentSelection) && !prevSelection.getEndPosition().isBeforeOrEqual(this._currentSelection.getPosition())) {
				// cursor didn't move RIGHT
				return;
			}

			if (this._editor.getOption(EditorOption.suggest).snippetsPreventQuickSuggestions && SnippetController2.get(this._editor).isInSnippet()) {
				// no quick suggestion when in snippet mode
				return;
			}

			this.cancel();

			this._triggerQuickSuggest.cancelAndSet(() => {
				if (this._state !== State.Idle) {
					return;
				}
				if (!LineContext.shouldAutoTrigger(this._editor)) {
					return;
				}
				if (!this._editor.hasModel()) {
					return;
				}
				const model = this._editor.getModel();
				const pos = this._editor.getPosition();
				// validate enabled now
				const quickSuggestions = this._editor.getOption(EditorOption.quickSuggestions);
				if (quickSuggestions === false) {
					return;
				} else if (quickSuggestions === true) {
					// all good

~~~

#### 4. bash

~~~
cat src/vs/editor/contrib/suggest/suggest.ts | sed -n 1,330p
~~~

**Result 4**

~~~
exit code 0, 0.1s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { onUnexpectedExternalError, canceled, isPromiseCanceledError } from 'vs/base/common/errors';
import { IEditorContribution } from 'vs/editor/common/editorCommon';
import { ITextModel } from 'vs/editor/common/model';
import { registerDefaultLanguageCommand } from 'vs/editor/browser/editorExtensions';
import * as modes from 'vs/editor/common/modes';
import { Position, IPosition } from 'vs/editor/common/core/position';
import { RawContextKey } from 'vs/platform/contextkey/common/contextkey';
import { ICodeEditor } from 'vs/editor/browser/editorBrowser';
import { CancellationToken } from 'vs/base/common/cancellation';
import { Range } from 'vs/editor/common/core/range';
import { FuzzyScore } from 'vs/base/common/filters';
import { isDisposable, DisposableStore, IDisposable } from 'vs/base/common/lifecycle';
import { MenuId } from 'vs/platform/actions/common/actions';
import { SnippetParser } from 'vs/editor/contrib/snippet/snippetParser';

export const Context = {
	Visible: new RawContextKey<boolean>('suggestWidgetVisible', false),
	DetailsVisible: new RawContextKey<boolean>('suggestWidgetDetailsVisible', false),
	MultipleSuggestions: new RawContextKey<boolean>('suggestWidgetMultipleSuggestions', false),
	MakesTextEdit: new RawContextKey('suggestionMakesTextEdit', true),
	AcceptSuggestionsOnEnter: new RawContextKey<boolean>('acceptSuggestionOnEnter', true),
	HasInsertAndReplaceRange: new RawContextKey('suggestionHasInsertAndReplaceRange', false),
	CanResolve: new RawContextKey('suggestionCanResolve', false),
};

export const suggestWidgetStatusbarMenu = new MenuId('suggestWidgetStatusBar');

export class CompletionItem {

	_brand!: 'ISuggestionItem';

	//
	readonly editStart: IPosition;
	readonly editInsertEnd: IPosition;
	readonly editReplaceEnd: IPosition;

	//
	readonly textLabel: string;

	// perf
	readonly labelLow: string;
	readonly sortTextLow?: string;
	readonly filterTextLow?: string;

	// validation
	readonly isInvalid: boolean = false;

	// sorting, filtering
	score: FuzzyScore = FuzzyScore.Default;
	distance: number = 0;
	idx?: number;
	word?: string;

	// resolving
	private _isResolved?: boolean;
	private _resolveCache?: Promise<void>;

	constructor(
		readonly position: IPosition,
		readonly completion: modes.CompletionItem,
		readonly container: modes.CompletionList,
		readonly provider: modes.CompletionItemProvider,
	) {
		this.textLabel = typeof completion.label === 'string'
			? completion.label
			: completion.label.name;

		// ensure lower-variants (perf)
		this.labelLow = this.textLabel.toLowerCase();

		// validate label
		this.isInvalid = !this.textLabel;

		this.sortTextLow = completion.sortText && completion.sortText.toLowerCase();
		this.filterTextLow = completion.filterText && completion.filterText.toLowerCase();

		// normalize ranges
		if (Range.isIRange(completion.range)) {
			this.editStart = new Position(completion.range.startLineNumber, completion.range.startColumn);
			this.editInsertEnd = new Position(completion.range.endLineNumber, completion.range.endColumn);
			this.editReplaceEnd = new Position(completion.range.endLineNumber, completion.range.endColumn);

			// validate range
			this.isInvalid = this.isInvalid
				|| Range.spansMultipleLines(completion.range) || completion.range.startLineNumber !== position.lineNumber;

		} else {
			this.editStart = new Position(completion.range.insert.startLineNumber, completion.range.insert.startColumn);
			this.editInsertEnd = new Position(completion.range.insert.endLineNumber, completion.range.insert.endColumn);
			this.editReplaceEnd = new Position(completion.range.replace.endLineNumber, completion.range.replace.endColumn);

			// validate ranges
			this.isInvalid = this.isInvalid
				|| Range.spansMultipleLines(completion.range.insert) || Range.spansMultipleLines(completion.range.replace)
				|| completion.range.insert.startLineNumber !== position.lineNumber || completion.range.replace.startLineNumber !== position.lineNumber
				|| completion.range.insert.startColumn !== completion.range.replace.startColumn;
		}

		// create the suggestion resolver
		if (typeof provider.resolveCompletionItem !== 'function') {
			this._resolveCache = Promise.resolve();
			this._isResolved = true;
		}
	}

	// ---- resolving

	get isResolved(): boolean {
		return !!this._isResolved;
	}

	async resolve(token: CancellationToken) {
		if (!this._resolveCache) {
			const sub = token.onCancellationRequested(() => {
				this._resolveCache = undefined;
				this._isResolved = false;
			});
			this._resolveCache = Promise.resolve(this.provider.resolveCompletionItem!(this.completion, token)).then(value => {
				Object.assign(this.completion, value);
				this._isResolved = true;
				sub.dispose();
			}, err => {
				if (isPromiseCanceledError(err)) {
					// the IPC queue will reject the request with the
					// cancellation error -> reset cached
					this._resolveCache = undefined;
					this._isResolved = false;
				}
			});
		}
		return this._resolveCache;
	}
}

export const enum SnippetSortOrder {
	Top, Inline, Bottom
}

export class CompletionOptions {

	static readonly default = new CompletionOptions();

	constructor(
		readonly snippetSortOrder = SnippetSortOrder.Bottom,
		readonly kindFilter = new Set<modes.CompletionItemKind>(),
		readonly providerFilter = new Set<modes.CompletionItemProvider>(),
	) { }
}

let _snippetSuggestSupport: modes.CompletionItemProvider;

export function getSnippetSuggestSupport(): modes.CompletionItemProvider {
	return _snippetSuggestSupport;
}

export function setSnippetSuggestSupport(support: modes.CompletionItemProvider): modes.CompletionItemProvider {
	const old = _snippetSuggestSupport;
	_snippetSuggestSupport = support;
	return old;
}

class CompletionItemModel {
	constructor(
		readonly items: CompletionItem[],
		readonly needsClipboard: boolean,
		readonly dispoables: IDisposable,
	) { }
}

export async function provideSuggestionItems(
	model: ITextModel,
	position: Position,
	options: CompletionOptions = CompletionOptions.default,
	context: modes.CompletionContext = { triggerKind: modes.CompletionTriggerKind.Invoke },
	token: CancellationToken = CancellationToken.None
): Promise<CompletionItemModel> {

	// const t1 = Date.now();
	position = position.clone();

	const word = model.getWordAtPosition(position);
	const defaultReplaceRange = word ? new Range(position.lineNumber, word.startColumn, position.lineNumber, word.endColumn) : Range.fromPositions(position);
	const defaultRange = { replace: defaultReplaceRange, insert: defaultReplaceRange.setEndPosition(position.lineNumber, position.column) };

	const result: CompletionItem[] = [];
	const disposables = new DisposableStore();
	let needsClipboard = false;

	const onCompletionList = (provider: modes.CompletionItemProvider, container: modes.CompletionList | null | undefined) => {
		if (!container) {
			return;
		}
		for (let suggestion of container.suggestions) {
			if (!options.kindFilter.has(suggestion.kind)) {
				// fill in default range when missing
				if (!suggestion.range) {
					suggestion.range = defaultRange;
				}
				// fill in default sortText when missing
				if (!suggestion.sortText) {
					suggestion.sortText = typeof suggestion.label === 'string' ? suggestion.label : suggestion.label.name;
				}
				if (!needsClipboard && suggestion.insertTextRules && suggestion.insertTextRules & modes.CompletionItemInsertTextRule.InsertAsSnippet) {
					needsClipboard = SnippetParser.guessNeedsClipboard(suggestion.insertText);
				}
				result.push(new CompletionItem(position, suggestion, container, provider));
			}
		}
		if (isDisposable(container)) {
			disposables.add(container);
		}
	};

	// ask for snippets in parallel to asking "real" providers. Only do something if configured to
	// do so - no snippet filter, no special-providers-only request
	const snippetCompletions = (async () => {
		if (!_snippetSuggestSupport || options.kindFilter.has(modes.CompletionItemKind.Snippet)) {
			return;
		}
		if (options.providerFilter.size > 0 && !options.providerFilter.has(_snippetSuggestSupport)) {
			return;
		}
		const list = await _snippetSuggestSupport.provideCompletionItems(model, position, context, token);
		onCompletionList(_snippetSuggestSupport, list);
	})();

	// add suggestions from contributed providers - providers are ordered in groups of
	// equal score and once a group produces a result the process stops
	// get provider groups, always add snippet suggestion provider
	for (let providerGroup of modes.CompletionProviderRegistry.orderedGroups(model)) {

		// for each support in the group ask for suggestions
		let lenBefore = result.length;

		await Promise.all(providerGroup.map(async provider => {
			if (options.providerFilter.size > 0 && !options.providerFilter.has(provider)) {
				return;
			}
			try {
				const list = await provider.provideCompletionItems(model, position, context, token);
				onCompletionList(provider, list);
			} catch (err) {
				onUnexpectedExternalError(err);
			}
		}));

		if (lenBefore !== result.length || token.isCancellationRequested) {
			break;
		}
	}

	await snippetCompletions;

	if (token.isCancellationRequested) {
		disposables.dispose();
		return Promise.reject<any>(canceled());
	}
	// console.log(`${result.length} items AFTER ${Date.now() - t1}ms`);
	return new CompletionItemModel(
		result.sort(getSuggestionComparator(options.snippetSortOrder)),
		needsClipboard,
		disposables
	);
}


function defaultComparator(a: CompletionItem, b: CompletionItem): number {
	// check with 'sortText'
	if (a.sortTextLow && b.sortTextLow) {
		if (a.sortTextLow < b.sortTextLow) {
			return -1;
		} else if (a.sortTextLow > b.sortTextLow) {
			return 1;
		}
	}
	// check with 'label'
	if (a.completion.label < b.completion.label) {
		return -1;
	} else if (a.completion.label > b.completion.label) {
		return 1;
	}
	// check with 'type'
	return a.completion.kind - b.completion.kind;
}

function snippetUpComparator(a: CompletionItem, b: CompletionItem): number {
	if (a.completion.kind !== b.completion.kind) {
		if (a.completion.kind === modes.CompletionItemKind.Snippet) {
			return -1;
		} else if (b.completion.kind === modes.CompletionItemKind.Snippet) {
			return 1;
		}
	}
	return defaultComparator(a, b);
}

function snippetDownComparator(a: CompletionItem, b: CompletionItem): number {
	if (a.completion.kind !== b.completion.kind) {
		if (a.completion.kind === modes.CompletionItemKind.Snippet) {
			return 1;
		} else if (b.completion.kind === modes.CompletionItemKind.Snippet) {
			return -1;
		}
	}
	return defaultComparator(a, b);
}

interface Comparator<T> { (a: T, b: T): number; }
const _snippetComparators = new Map<SnippetSortOrder, Comparator<CompletionItem>>();
_snippetComparators.set(SnippetSortOrder.Top, snippetUpComparator);
_snippetComparators.set(SnippetSortOrder.Bottom, snippetDownComparator);
_snippetComparators.set(SnippetSortOrder.Inline, defaultComparator);

export function getSuggestionComparator(snippetConfig: SnippetSortOrder): (a: CompletionItem, b: CompletionItem) => number {
	return _snippetComparators.get(snippetConfig)!;
}

registerDefaultLanguageCommand('_executeCompletionItemProvider', async (model, position, args) => {

	const result: modes.CompletionList = {
		incomplete: false,
		suggestions: []
	};

	const resolving: Promise<any>[] = [];

~~~

#### 5. bash

~~~
git log --format='%h %ad %s' --date=short -12 -- src/vs/editor/contrib/suggest/suggestModel.ts; for t in '#99504' 'started a new word while'; do git log --format='== %h %s' -S"$t" -p -- src/vs/editor/contrib/suggest | head -230; done; sed -n 150,330p src/vs/editor/contrib/suggest/completionModel.ts
~~~

#### 6. bash

~~~
sed -n 1,330p src/vs/editor/contrib/suggest/test/suggestModel.test.ts
~~~

#### 7. bash

~~~
ls; ls out* .build 2>/dev/null | head; cat test/unit/README.md; cat test/unit/node/all.js | head -120; ls node_modules/.bin | grep -iE 'tsc|mocha|gulp|electron|playwright'; node -v; grep -rn "_completionModel\|\.adopt(\|new CompletionModel(" src/vs --include=*.ts -l
~~~

**Result 5**

~~~
exit code 0, 2.6s
37ebb445e2 2020-08-11 re-trigger completions when typing into a new word, https://github.com/microsoft/vscode/issues/99504
f0aedc6541 2020-08-11 add skipped test for https://github.com/microsoft/vscode/issues/99504
e6488d3e82 2020-07-14 fix https://github.com/microsoft/vscode/issues/102330
72d14ad2fb 2020-06-08 refactor suggest land to read clipboard async and only when needed, https://github.com/microsoft/vscode/issues/98497
e246aa4a52 2020-04-01 fix https://github.com/microsoft/vscode/issues/93842
803b811ae8 2020-01-23 :lipstick:
1d99c020db 2020-01-22 Fixes #88567: Have the onCompositionStart and onCompositionEnd be fired after the fact
687853ecc6 2019-12-09 fix  #86276
0fd9a2ebb3 2019-10-31 change settings names to suggest.showXYZ #83537
7af9255d0b 2019-09-06 More editor options adoption
2adf01f2af 2019-09-05 Convert more editor options
802826e02a 2019-09-03 Move more editor options
== f0aedc6541 add skipped test for https://github.com/microsoft/vscode/issues/99504

diff --git a/src/vs/editor/contrib/suggest/test/suggestModel.test.ts b/src/vs/editor/contrib/suggest/test/suggestModel.test.ts
index 8c75309d28..a17c34495b 100644
--- a/src/vs/editor/contrib/suggest/test/suggestModel.test.ts
+++ b/src/vs/editor/contrib/suggest/test/suggestModel.test.ts
@@ -791,4 +791,61 @@ suite('SuggestModel - TriggerAndCancelOracle', function () {

        });
    });
+
+
+	test('Trigger (full) completions when (incomplete) completions are already active #99504', function () {
+		this.skip();
+
+		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, {
+			provideCompletionItems(doc, pos) {
+				return {
+					incomplete: true,
+					suggestions: [{
+						kind: CompletionItemKind.Class,
+						label: 'Z aaa',
+						insertText: 'Z aaa',
+						range: new Range(1, 1, pos.lineNumber, pos.column)
+					}],
+				};
+			}
+		}));
+		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, {
+			provideCompletionItems(doc, pos) {
+				return {
+					incomplete: false,
+					suggestions: [{
+						kind: CompletionItemKind.Folder,
+						label: 'aaa',
+						insertText: 'aaa',
+						range: getDefaultSuggestRange(doc, pos)
+					}],
+				};
+			},
+		}));
+
+		return withOracle(async (model, editor) => {
+
+			await assertEvent(model.onDidSuggest, () => {
+				editor.setValue('');
+				editor.setSelection(new Selection(1, 1, 1, 1));
+				editor.trigger('keyboard', Handler.Type, { text: 'Z' });
+
+			}, event => {
+				assert.equal(event.auto, true);
+				assert.equal(event.completionModel.items.length, 1);
+				assert.equal(event.completionModel.items[0].textLabel, 'Z aaa');
+			});
+
+			await assertEvent(model.onDidSuggest, () => {
+				// started another word: Z a|
+				// item should be: Z aaa, aaa
+				editor.trigger('keyboard', Handler.Type, { text: ' a' });
+			}, event => {
+				assert.equal(event.auto, true);
+				assert.equal(event.completionModel.items.length, 2);
+				assert.equal(event.completionModel.items[0].textLabel, 'Z aaa');
+				assert.equal(event.completionModel.items[1].textLabel, 'aaa');
+			});
+		});
+	});
 });
== 37ebb445e2 re-trigger completions when typing into a new word, https://github.com/microsoft/vscode/issues/99504

diff --git a/src/vs/editor/contrib/suggest/suggestModel.ts b/src/vs/editor/contrib/suggest/suggestModel.ts
index 4a37a44683..bb4f269ece 100644
--- a/src/vs/editor/contrib/suggest/suggestModel.ts
+++ b/src/vs/editor/contrib/suggest/suggestModel.ts
@@ -556,6 +556,12 @@ export class SuggestModel implements IDisposable {
            return;
        }

+		if (ctx.leadingWord.word.length !== 0 && ctx.leadingWord.startColumn > this._context.leadingWord.startColumn) {
+			// started a new word while IntelliSense shows -> retrigger
+			this.trigger({ auto: this._context.auto, shy: false }, true);
+			return;
+		}
+
        if (ctx.column > this._context.column && this._completionModel.incomplete.size > 0 && ctx.leadingWord.word.length !== 0) {
            // typed -> moved cursor RIGHT & incomple model & still on a word -> retrigger
            const { incomplete } = this._completionModel;
		// items that we have to score/filter and based on the
		// user-configuration
		const scoreFn: FuzzyScorer = (!this._options.filterGraceful || source.length > 2000) ? fuzzyScore : fuzzyScoreGracefulAggressive;

		for (let i = 0; i < source.length; i++) {

			const item = source[i];

			if (item.isInvalid) {
				continue; // SKIP invalid items
			}

			// collect those supports that signaled having
			// an incomplete result
			if (item.container.incomplete) {
				this._isIncomplete.add(item.provider);
			}

			// 'word' is that remainder of the current line that we
			// filter and score against. In theory each suggestion uses a
			// different word, but in practice not - that's why we cache
			const overwriteBefore = item.position.column - item.editStart.column;
			const wordLen = overwriteBefore + characterCountDelta - (item.position.column - this._column);
			if (word.length !== wordLen) {
				word = wordLen === 0 ? '' : leadingLineContent.slice(-wordLen);
				wordLow = word.toLowerCase();
			}

			// remember the word against which this item was
			// scored
			item.word = word;

			if (wordLen === 0) {
				// when there is nothing to score against, don't
				// event try to do. Use a const rank and rely on
				// the fallback-sort using the initial sort order.
				// use a score of `-100` because that is out of the
				// bound of values `fuzzyScore` will return
				item.score = FuzzyScore.Default;

			} else {
				// skip word characters that are whitespace until
				// we have hit the replace range (overwriteBefore)
				let wordPos = 0;
				while (wordPos < overwriteBefore) {
					const ch = word.charCodeAt(wordPos);
					if (ch === CharCode.Space || ch === CharCode.Tab) {
						wordPos += 1;
					} else {
						break;
					}
				}

				const textLabel = typeof item.completion.label === 'string' ? item.completion.label : item.completion.label.name;
				if (wordPos >= wordLen) {
					// the wordPos at which scoring starts is the whole word
					// and therefore the same rules as not having a word apply
					item.score = FuzzyScore.Default;

				} else if (typeof item.completion.filterText === 'string') {
					// when there is a `filterText` it must match the `word`.
					// if it matches we check with the label to compute highlights
					// and if that doesn't yield a result we have no highlights,
					// despite having the match
					let match = scoreFn(word, wordLow, wordPos, item.completion.filterText, item.filterTextLow!, 0, false);
					if (!match) {
						continue; // NO match
					}
					if (compareIgnoreCase(item.completion.filterText, textLabel) === 0) {
						// filterText and label are actually the same -> use good highlights
						item.score = match;
					} else {
						// re-run the scorer on the label in the hope of a result BUT use the rank
						// of the filterText-match
						item.score = anyScore(word, wordLow, wordPos, textLabel, item.labelLow, 0);
						item.score[0] = match[0]; // use score from filterText
					}

				} else {
					// by default match `word` against the `label`
					let match = scoreFn(word, wordLow, wordPos, textLabel, item.labelLow, 0, false);
					if (!match) {
						continue; // NO match
					}
					item.score = match;
				}
			}

			item.idx = i;
			item.distance = this._wordDistance.distance(item.position, item.completion);
			target.push(item as StrictCompletionItem);

			// update stats
			this._stats.suggestionCount++;
			switch (item.completion.kind) {
				case CompletionItemKind.Snippet: this._stats.snippetCount++; break;
				case CompletionItemKind.Text: this._stats.textCount++; break;
			}
		}

		this._filteredItems = target.sort(this._snippetCompareFn);
		this._refilterKind = Refilter.Nothing;
	}

	private static _compareCompletionItems(a: StrictCompletionItem, b: StrictCompletionItem): number {
		if (a.score[0] > b.score[0]) {
			return -1;
		} else if (a.score[0] < b.score[0]) {
			return 1;
		} else if (a.distance < b.distance) {
			return -1;
		} else if (a.distance > b.distance) {
			return 1;
		} else if (a.idx < b.idx) {
			return -1;
		} else if (a.idx > b.idx) {
			return 1;
		} else {
			return 0;
		}
	}

	private static _compareCompletionItemsSnippetsDown(a: StrictCompletionItem, b: StrictCompletionItem): number {
		if (a.completion.kind !== b.completion.kind) {
			if (a.completion.kind === CompletionItemKind.Snippet) {
				return 1;
			} else if (b.completion.kind === CompletionItemKind.Snippet) {
				return -1;
			}
		}
		return CompletionModel._compareCompletionItems(a, b);
	}

	private static _compareCompletionItemsSnippetsUp(a: StrictCompletionItem, b: StrictCompletionItem): number {
		if (a.completion.kind !== b.completion.kind) {
			if (a.completion.kind === CompletionItemKind.Snippet) {
				return -1;
			} else if (b.completion.kind === CompletionItemKind.Snippet) {
				return 1;
			}
		}
		return CompletionModel._compareCompletionItems(a, b);
	}
}

~~~

**Result 6**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
import * as assert from 'assert';
import { Event } from 'vs/base/common/event';
import { Disposable, IDisposable, dispose } from 'vs/base/common/lifecycle';
import { URI } from 'vs/base/common/uri';
import { CoreEditingCommands } from 'vs/editor/browser/controller/coreCommands';
import { EditOperation } from 'vs/editor/common/core/editOperation';
import { Range } from 'vs/editor/common/core/range';
import { Position } from 'vs/editor/common/core/position';
import { Selection } from 'vs/editor/common/core/selection';
import { TokenizationResult2 } from 'vs/editor/common/core/token';
import { Handler } from 'vs/editor/common/editorCommon';
import { TextModel } from 'vs/editor/common/model/textModel';
import { IState, CompletionList, CompletionItemProvider, LanguageIdentifier, MetadataConsts, CompletionProviderRegistry, CompletionTriggerKind, TokenizationRegistry, CompletionItemKind } from 'vs/editor/common/modes';
import { LanguageConfigurationRegistry } from 'vs/editor/common/modes/languageConfigurationRegistry';
import { NULL_STATE } from 'vs/editor/common/modes/nullMode';
import { SnippetController2 } from 'vs/editor/contrib/snippet/snippetController2';
import { SuggestController } from 'vs/editor/contrib/suggest/suggestController';
import { LineContext, SuggestModel } from 'vs/editor/contrib/suggest/suggestModel';
import { ISelectedSuggestion } from 'vs/editor/contrib/suggest/suggestWidget';
import { ITestCodeEditor, createTestCodeEditor } from 'vs/editor/test/browser/testCodeEditor';
import { MockMode } from 'vs/editor/test/common/mocks/mockMode';
import { ServiceCollection } from 'vs/platform/instantiation/common/serviceCollection';
import { IStorageService, InMemoryStorageService } from 'vs/platform/storage/common/storage';
import { ITelemetryService } from 'vs/platform/telemetry/common/telemetry';
import { NullTelemetryService } from 'vs/platform/telemetry/common/telemetryUtils';
import { IEditorWorkerService } from 'vs/editor/common/services/editorWorkerService';
import { ISuggestMemoryService } from 'vs/editor/contrib/suggest/suggestMemory';
import { ITextModel } from 'vs/editor/common/model';
import { IKeybindingService } from 'vs/platform/keybinding/common/keybinding';
import { MockKeybindingService } from 'vs/platform/keybinding/test/common/mockKeybindingService';
import { createTextModel } from 'vs/editor/test/common/editorTestUtils';
import { IClipboardService } from 'vs/platform/clipboard/common/clipboardService';
import { mock } from 'vs/base/test/common/mock';


function createMockEditor(model: TextModel): ITestCodeEditor {
	let editor = createTestCodeEditor({
		model: model,
		serviceCollection: new ServiceCollection(
			[ITelemetryService, NullTelemetryService],
			[IStorageService, new InMemoryStorageService()],
			[IKeybindingService, new MockKeybindingService()],
			[ISuggestMemoryService, new class implements ISuggestMemoryService {
				declare readonly _serviceBrand: undefined;
				memorize(): void {
				}
				select(): number {
					return -1;
				}
			}],
		),
	});
	editor.registerAndInstantiateContribution(SnippetController2.ID, SnippetController2);
	return editor;
}

suite('SuggestModel - Context', function () {
	const OUTER_LANGUAGE_ID = new LanguageIdentifier('outerMode', 3);
	const INNER_LANGUAGE_ID = new LanguageIdentifier('innerMode', 4);

	class OuterMode extends MockMode {
		constructor() {
			super(OUTER_LANGUAGE_ID);
			this._register(LanguageConfigurationRegistry.register(this.getLanguageIdentifier(), {}));

			this._register(TokenizationRegistry.register(this.getLanguageIdentifier().language, {
				getInitialState: (): IState => NULL_STATE,
				tokenize: undefined!,
				tokenize2: (line: string, state: IState): TokenizationResult2 => {
					const tokensArr: number[] = [];
					let prevLanguageId: LanguageIdentifier | undefined = undefined;
					for (let i = 0; i < line.length; i++) {
						const languageId = (line.charAt(i) === 'x' ? INNER_LANGUAGE_ID : OUTER_LANGUAGE_ID);
						if (prevLanguageId !== languageId) {
							tokensArr.push(i);
							tokensArr.push((languageId.id << MetadataConsts.LANGUAGEID_OFFSET));
						}
						prevLanguageId = languageId;
					}

					const tokens = new Uint32Array(tokensArr.length);
					for (let i = 0; i < tokens.length; i++) {
						tokens[i] = tokensArr[i];
					}
					return new TokenizationResult2(tokens, state);
				}
			}));
		}
	}

	class InnerMode extends MockMode {
		constructor() {
			super(INNER_LANGUAGE_ID);
			this._register(LanguageConfigurationRegistry.register(this.getLanguageIdentifier(), {}));
		}
	}

	const assertAutoTrigger = (model: TextModel, offset: number, expected: boolean, message?: string): void => {
		const pos = model.getPositionAt(offset);
		const editor = createMockEditor(model);
		editor.setPosition(pos);
		assert.equal(LineContext.shouldAutoTrigger(editor), expected, message);
		editor.dispose();
	};

	let disposables: Disposable[] = [];

	setup(() => {
		disposables = [];
	});

	teardown(function () {
		dispose(disposables);
		disposables = [];
	});

	test('Context - shouldAutoTrigger', function () {
		const model = createTextModel('Das Pferd frisst keinen Gurkensalat - Philipp Reis 1861.\nWer hat\'s erfunden?');
		disposables.push(model);

		assertAutoTrigger(model, 3, true, 'end of word, Das|');
		assertAutoTrigger(model, 4, false, 'no word Das |');
		assertAutoTrigger(model, 1, false, 'middle of word D|as');
		assertAutoTrigger(model, 55, false, 'number, 1861|');
	});

	test('shouldAutoTrigger at embedded language boundaries', () => {
		const outerMode = new OuterMode();
		const innerMode = new InnerMode();
		disposables.push(outerMode, innerMode);

		const model = createTextModel('a<xx>a<x>', undefined, outerMode.getLanguageIdentifier());
		disposables.push(model);

		assertAutoTrigger(model, 1, true, 'a|<x — should trigger at end of word');
		assertAutoTrigger(model, 2, false, 'a<|x — should NOT trigger at start of word');
		assertAutoTrigger(model, 3, false, 'a<x|x —  should NOT trigger in middle of word');
		assertAutoTrigger(model, 4, true, 'a<xx|> — should trigger at boundary between languages');
		assertAutoTrigger(model, 5, false, 'a<xx>|a — should NOT trigger at start of word');
		assertAutoTrigger(model, 6, true, 'a<xx>a|< — should trigger at end of word');
		assertAutoTrigger(model, 8, true, 'a<xx>a<x|> — should trigger at end of word at boundary');
	});
});

suite('SuggestModel - TriggerAndCancelOracle', function () {


	function getDefaultSuggestRange(model: ITextModel, position: Position) {
		const wordUntil = model.getWordUntilPosition(position);
		return new Range(position.lineNumber, wordUntil.startColumn, position.lineNumber, wordUntil.endColumn);
	}

	const alwaysEmptySupport: CompletionItemProvider = {
		provideCompletionItems(doc, pos): CompletionList {
			return {
				incomplete: false,
				suggestions: []
			};
		}
	};

	const alwaysSomethingSupport: CompletionItemProvider = {
		provideCompletionItems(doc, pos): CompletionList {
			return {
				incomplete: false,
				suggestions: [{
					label: doc.getWordUntilPosition(pos).word,
					kind: CompletionItemKind.Property,
					insertText: 'foofoo',
					range: getDefaultSuggestRange(doc, pos)
				}]
			};
		}
	};

	let disposables: IDisposable[] = [];
	let model: TextModel;

	setup(function () {
		disposables = dispose(disposables);
		model = createTextModel('abc def', undefined, undefined, URI.parse('test:somefile.ttt'));
		disposables.push(model);
	});

	function withOracle(callback: (model: SuggestModel, editor: ITestCodeEditor) => any): Promise<any> {

		return new Promise((resolve, reject) => {
			const editor = createMockEditor(model);
			const oracle = new SuggestModel(
				editor,
				new class extends mock<IEditorWorkerService>() {
					computeWordRanges() {
						return Promise.resolve({});
					}
				},
				new class extends mock<IClipboardService>() {
					readText() {
						return Promise.resolve('CLIPPY');
					}
				}
			);
			disposables.push(oracle, editor);

			try {
				resolve(callback(oracle, editor));
			} catch (err) {
				reject(err);
			}
		});
	}

	function assertEvent<E>(event: Event<E>, action: () => any, assert: (e: E) => any) {
		return new Promise((resolve, reject) => {
			const sub = event(e => {
				sub.dispose();
				try {
					resolve(assert(e));
				} catch (err) {
					reject(err);
				}
			});
			try {
				action();
			} catch (err) {
				sub.dispose();
				reject(err);
			}
		});
	}

	test('events - cancel/trigger', function () {
		return withOracle(model => {

			return Promise.all([

				assertEvent(model.onDidTrigger, function () {
					model.trigger({ auto: true, shy: false });
				}, function (event) {
					assert.equal(event.auto, true);

					return assertEvent(model.onDidCancel, function () {
						model.cancel();
					}, function (event) {
						assert.equal(event.retrigger, false);
					});
				}),

				assertEvent(model.onDidTrigger, function () {
					model.trigger({ auto: true, shy: false });
				}, function (event) {
					assert.equal(event.auto, true);
				}),

				assertEvent(model.onDidTrigger, function () {
					model.trigger({ auto: false, shy: false });
				}, function (event) {
					assert.equal(event.auto, false);
				})
			]);
		});
	});


	test('events - suggest/empty', function () {

		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, alwaysEmptySupport));

		return withOracle(model => {
			return Promise.all([
				assertEvent(model.onDidCancel, function () {
					model.trigger({ auto: true, shy: false });
				}, function (event) {
					assert.equal(event.retrigger, false);
				}),
				assertEvent(model.onDidSuggest, function () {
					model.trigger({ auto: false, shy: false });
				}, function (event) {
					assert.equal(event.auto, false);
					assert.equal(event.isFrozen, false);
					assert.equal(event.completionModel.items.length, 0);
				})
			]);
		});
	});

	test('trigger - on type', function () {

		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, alwaysSomethingSupport));

		return withOracle((model, editor) => {
			return assertEvent(model.onDidSuggest, () => {
				editor.setPosition({ lineNumber: 1, column: 4 });
				editor.trigger('keyboard', Handler.Type, { text: 'd' });

			}, event => {
				assert.equal(event.auto, true);
				assert.equal(event.completionModel.items.length, 1);
				const [first] = event.completionModel.items;

				assert.equal(first.provider, alwaysSomethingSupport);
			});
		});
	});

	test('#17400: Keep filtering suggestModel.ts after space', function () {

		disposables.push(CompletionProviderRegistry.register({ scheme: 'test' }, {
			provideCompletionItems(doc, pos): CompletionList {
				return {
					incomplete: false,
					suggestions: [{
						label: 'My Table',
						kind: CompletionItemKind.Property,
						insertText: 'My Table',
						range: getDefaultSuggestRange(doc, pos)
					}]
				};
			}
		}));

		model.setValue('');

		return withOracle((model, editor) => {

			return assertEvent(model.onDidSuggest, () => {
				// make sure completionModel starts here!

~~~

**Result 7**

~~~
exit code 0, 0.6s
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
package-lock.json
package.json
product.json
remote
resources
scripts
src
test
tsfmt.json
yarn.lock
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
_mocha
electron
gulp
mocha
tsc
v12.22.12
src/vs/editor/contrib/suggest/suggestModel.ts
src/vs/editor/contrib/suggest/test/completionModel.test.ts
src/vs/editor/contrib/documentSymbols/outlineModel.ts
src/vs/workbench/browser/parts/editor/breadcrumbsModel.ts

~~~

**Solver note**

~~~
The cause is commit 37ebb445e2 (the #99504 change): on every new word, all providers are re-queried and still-matching items get dropped. The existing test flags that as an open question, and this issue answers it yes; I'm writing the tests first.


~~~

#### 8. bash

~~~
grep -n "countA\|countB" src/vs/editor/contrib/suggest/test/suggestModel.test.ts; tail -12 src/vs/editor/contrib/suggest/test/suggestModel.test.ts; cat .gitignore src/tsconfig.json; sed -n 60,200p src/vs/editor/common/modes/languageFeatureRegistry.ts; grep -rn "suggestModel'\|SuggestTriggerContext\|setSnippetSuggestSupport" src/vs --include=*.ts | grep -v "^src/vs/editor/contrib/suggest/suggestModel.ts"; grep -n "onDidCancel\|onDidSuggest\|\.clear()" -A8 src/vs/editor/contrib/suggest/suggestController.ts | head -60
~~~

**Result 8**

~~~
exit code 0, 0.7s
798:		let countA = 0;
799:		let countB = 0;
803:				countA += 1;
817:				countB += 1;
853:				assert.equal(countA, 2); // should we keep the suggestions from the "active" provider?
854:				assert.equal(countB, 2);
			}, event => {
				assert.equal(event.auto, true);
				assert.equal(event.completionModel.items.length, 2);
				assert.equal(event.completionModel.items[0].textLabel, 'Z aaa');
				assert.equal(event.completionModel.items[1].textLabel, 'aaa');

				assert.equal(countA, 2); // should we keep the suggestions from the "active" provider?
				assert.equal(countB, 2);
			});
		});
	});
});
.DS_Store
.cache
npm-debug.log
Thumbs.db
node_modules/
.build/
extensions/**/dist/
out/
out-build/
out-editor/
out-editor-src/
out-editor-build/
out-editor-esm/
out-editor-esm-bundle/
out-editor-min/
out-monaco-editor-core/
out-vscode/
out-vscode-min/
out-vscode-reh/
out-vscode-reh-min/
out-vscode-reh-pkg/
out-vscode-reh-web/
out-vscode-reh-web-min/
out-vscode-reh-web-pkg/
out-vscode-web/
out-vscode-web-min/
out-vscode-web-pkg/
src/vs/server
resources/server
build/node_modules
coverage/
test_data/
test-results/
yarn-error.log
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
			"winreg"
		]
	},
	"include": [
		"./typings",
		"./vs"
	]
}
				}
			}
		});
	}

	has(model: ITextModel): boolean {
		return this.all(model).length > 0;
	}

	all(model: ITextModel): T[] {
		if (!model) {
			return [];
		}

		this._updateScores(model);
		const result: T[] = [];

		// from registry
		for (let entry of this._entries) {
			if (entry._score > 0) {
				result.push(entry.provider);
			}
		}

		return result;
	}

	ordered(model: ITextModel): T[] {
		const result: T[] = [];
		this._orderedForEach(model, entry => result.push(entry.provider));
		return result;
	}

	orderedGroups(model: ITextModel): T[][] {
		const result: T[][] = [];
		let lastBucket: T[];
		let lastBucketScore: number;

		this._orderedForEach(model, entry => {
			if (lastBucket && lastBucketScore === entry._score) {
				lastBucket.push(entry.provider);
			} else {
				lastBucketScore = entry._score;
				lastBucket = [entry.provider];
				result.push(lastBucket);
			}
		});

		return result;
	}

	private _orderedForEach(model: ITextModel, callback: (provider: Entry<T>) => any): void {

		if (!model) {
			return;
		}

		this._updateScores(model);

		for (const entry of this._entries) {
			if (entry._score > 0) {
				callback(entry);
			}
		}
	}

	private _lastCandidate: { uri: string; language: string; } | undefined;

	private _updateScores(model: ITextModel): void {

		let candidate = {
			uri: model.uri.toString(),
			language: model.getLanguageIdentifier().language
		};

		if (this._lastCandidate
			&& this._lastCandidate.language === candidate.language
			&& this._lastCandidate.uri === candidate.uri) {

			// nothing has changed
			return;
		}

		this._lastCandidate = candidate;

		for (let entry of this._entries) {
			entry._score = score(entry.selector, model.uri, model.getLanguageIdentifier().language, shouldSynchronizeModel(model));

			if (isExclusive(entry.selector) && entry._score > 0) {
				// support for one exclusive selector that overwrites
				// any other selector
				for (let entry of this._entries) {
					entry._score = 0;
				}
				entry._score = 1000;
				break;
			}
		}

		// needs sorting
		this._entries.sort(LanguageFeatureRegistry._compareByScoreAndTime);
	}

	private static _compareByScoreAndTime(a: Entry<any>, b: Entry<any>): number {
		if (a._score < b._score) {
			return 1;
		} else if (a._score > b._score) {
			return -1;
		} else if (a._time < b._time) {
			return 1;
		} else if (a._time > b._time) {
			return -1;
		} else {
			return 0;
		}
	}
}
src/vs/editor/contrib/suggest/suggest.ts:161:export function setSnippetSuggestSupport(support: modes.CompletionItemProvider): modes.CompletionItemProvider {
src/vs/editor/contrib/suggest/suggestController.ts:29:import { State, SuggestModel } from './suggestModel';
src/vs/editor/contrib/suggest/suggestOvertypingCapturer.ts:8:import { SuggestModel } from 'vs/editor/contrib/suggest/suggestModel';
src/vs/editor/contrib/suggest/test/suggestModel.test.ts:22:import { LineContext, SuggestModel } from 'vs/editor/contrib/suggest/suggestModel';
src/vs/workbench/contrib/snippets/browser/snippetsService.ts:14:import { setSnippetSuggestSupport } from 'vs/editor/contrib/suggest/suggest';
src/vs/workbench/contrib/snippets/browser/snippetsService.ts:151:		setSnippetSuggestSupport(new SnippetCompletionProvider(this._modeService, this));
src/vs/workbench/test/browser/api/extHostDocumentData.test.perf-data.ts:6:export const _$_$_expensive = '{"seq":0,"type":"response","command":"completionInfo","request_seq":956,"success":true,"body":{"isGlobalCompletion":true,"isMemberCompletion":false,"isNewIdentifierLocation":false,"entries":[{"name":"__dirname","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"__filename","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"_getInstrumentationKey","kind":"method","kindModifiers":"private,static,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/applicationinsights/out/Library/Config"},{"name":"_util","kind":"module","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/platform/instantiation/common/instantiation"},{"name":"$","kind":"function","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/base/browser/dom"},{"name":"abort","kind":"method","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"process"},{"name":"AbortController","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"AbortSignal","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"AbstractCaseAction","ki
...[1368262 characters omitted]...
":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASERVICE_NOT_FOUND","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASYSCALLFAILURE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSASYSNOTREADY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSATYPE_NOT_FOUND","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"WSAVERNOTSUPPORTED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"X_OK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"constants"},{"name":"x01","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x02","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x03","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x04","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x05","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x06","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x07","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x08","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x09","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x10","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x11","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x12","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x13","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x14","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x15","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x16","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x17","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x18","kind":"const","kindModifiers":"","sortText":"4"},{"name":"x19","kind":"const","kindModifiers":"","sortText":"4"},{"name":"xdescribe","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"xdgRuntimeDir","kind":"const","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/platform/environment/node/environmentService"},{"name":"xit","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLDocument","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequest","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequestEventTarget","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLHttpRequestUpload","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XMLSerializer","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathEvaluator","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathExpression","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XPathResult","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"XSLTProcessor","kind":"var","kindModifiers":"declare","sortText":"4"},{"name":"yield","kind":"keyword","kindModifiers":"","sortText":"4"},{"name":"Z_ASCII","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BEST_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BEST_SPEED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BINARY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BLOCK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_BUF_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DATA_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFAULT_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFAULT_STRATEGY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_DEFLATED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_ERRNO","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FILTERED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FINISH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FIXED","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_FULL_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_HUFFMAN_ONLY","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_MEM_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NEED_DICT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NO_COMPRESSION","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_NO_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_OK","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_PARTIAL_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_RLE","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_STREAM_END","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_STREAM_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_SYNC_FLUSH","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_TEXT","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_TREES","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_UNKNOWN","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"Z_VERSION_ERROR","kind":"const","kindModifiers":"declare","sortText":"5","hasAction":true,"source":"zlib"},{"name":"zip","kind":"function","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/base/node/zip"},{"name":"ZipFile","kind":"class","kindModifiers":"export,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/@types/yauzl/index"},{"name":"ZipFile","kind":"class","kindModifiers":"export,declare","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/node_modules/@types/yazl/index"},{"name":"ZoneWidget","kind":"class","kindModifiers":"abstract,export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/editor/contrib/zoneWidget/zoneWidget"},{"name":"ZoomInAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"},{"name":"ZoomOutAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"},{"name":"ZoomResetAction","kind":"class","kindModifiers":"export","sortText":"5","hasAction":true,"source":"[redacted-home]/Code/vscode/src/vs/workbench/electron-browser/actions/windowActions"}]}}';
141:			this._toDispose.add(this.model.onDidSuggest(e => {
142-				if (e.completionModel.items.length === 0) {
143-					commitCharacterController.reset();
144-				}
145-			}));
146-
147-			// Wire up makes text edit context key
148-			const ctxMakesTextEdit = SuggestContext.MakesTextEdit.bindTo(this._contextKeyService);
149-			const ctxHasInsertAndReplace = SuggestContext.HasInsertAndReplaceRange.bindTo(this._contextKeyService);
--
223:		this._toDispose.add(this.model.onDidSuggest(e => {
224-			if (!e.shy) {
225-				let index = this._memoryService.select(this.editor.getModel()!, this.editor.getPosition()!, e.completionModel.items);
226-				this.widget.value.showSuggestions(e.completionModel, index, e.isFrozen, e.auto);
227-			}
228-		}));
229:		this._toDispose.add(this.model.onDidCancel(e => {
230-			if (!e.retrigger) {
231-				this.widget.value.hideWidget();
232-			}
233-		}));
234-		this._toDispose.add(this.editor.onDidBlurEditorWidget(() => {
235-			if (!_sticky) {
236-				this.model.cancel();
237:				this.model.clear();
238-			}
239-		}));
240-
241-		// Manage the acceptSuggestionsOnEnter context key
242-		let acceptSuggestionsOnEnter = SuggestContext.AcceptSuggestionsOnEnter.bindTo(_contextKeyService);
243-		let updateFromConfig = () => {
244-			const acceptSuggestionOnEnter = this.editor.getOption(EditorOption.acceptSuggestionOnEnter);
245-			acceptSuggestionsOnEnter.set(acceptSuggestionOnEnter === 'on' || acceptSuggestionOnEnter === 'smart');
--
266:			this.model.clear();
267-			return;
268-		}
269-		if (!this.editor.hasModel()) {
270-			return;
271-		}
272-
273-		const model = this.editor.getModel();
274-		const modelVersionNow = model.getAlternativeVersionId();
--
419:			this.model.clear();
420-			cts.dispose();
421-		});
422-	}
423-
424-	getOverwriteInfo(item: CompletionItem, toggleMode: boolean): { overwriteBefore: number, overwriteAfter: number } {
425-		assertType(this.editor.hasModel());
426-
427-		let replace = this.editor.getOption(EditorOption.suggest).insertMode === 'replace';
--
497:			Event.any<any>(this.model.onDidTrigger, this.model.onDidCancel)(() => {
498-				// retrigger or cancel -> try to type default text
499-				dispose(listener);
500-				fallback();
501-			}, undefined, listener);
502-

~~~

#### 9. bash

~~~
{
 "command": "mkdir -p out && (time node --max_old_space_size=6000 node_modules/.bin/tsc -p src/tsconfig.json --outDir out --sourceMap false) 2>&1 | tail -30; cp src/vs/loader.js src/vs/nls.js out/vs/ 2>&1; git status --short; ls out | head",
 "timeout_s": 1500
}
~~~

**Result 9**

~~~
exit code 0, 62.7s

real	1m2.209s
user	1m16.414s
sys	0m2.391s
/bin/cp: target 'out/vs/' is not a directory
 M package.json
 M yarn.lock
?? package-lock.json
base
code
editor
nls.mock.js
platform
workbench

~~~

**Assistant**

~~~
`tsc` type-checks cleanly at baseline (about a minute), but it has to emit to `out/vs`. Next I'll add the tests, following the style of the #99504 one.
~~~

#### 10. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/test/suggestModel.test.ts",
 "old": "\t\t\t\tassert.equal(countA, 2); // should we keep the suggestions from the \"active\" provider?\n\t\t\t\tassert.equal(countB, 2);\n\t\t\t});\n\t\t});\n\t});\n});",
 "new": "\t\t\t\tassert.equal(countA, 1); // keep the suggestions from the \"active\" provider\n\t\t\t\tassert.equal(countB, 2);\n\t\t\t});\n\t\t});\n\t});\n\n\tsuite('Completions which use spaces', function () {\n\n\t\tclass TestProvider implements CompletionItemProvider {\n\n\t\t\treadonly contexts: CompletionContext[] = [];\n\n\t\t\tconstructor(private readonly _labels: string[], private readonly _incomplete: boolean = false) { }\n\n\t\t\tprovideCompletionItems(doc: ITextModel, pos: Position, context: CompletionContext): CompletionList {\n\t\t\t\tthis.contexts.push(context);\n\t\t\t\treturn {\n\t\t\t\t\tincomplete: this._incomplete,\n\t\t\t\t\tsuggestions: this._labels.map(label => ({\n\t\t\t\t\t\tlabel,\n\t\t\t\t\t\tkind: CompletionItemKind.Property,\n\t\t\t\t\t\tinsertText: label,\n\t\t\t\t\t\trange: getDefaultSuggestRange(doc, pos)\n\t\t\t\t\t}))\n\t\t\t\t};\n\t\t\t}\n\t\t}\n\n\t\tfunction register(provider: TestProvider, selector: LanguageSelector = { scheme: 'test' }): TestProvider {\n\t\t\tdisposables.push(CompletionProviderRegistry.register(selector, provider));\n\t\t\treturn provider;\n\t\t}\n\n\t\tfunction type(suggest: SuggestModel, editor: ITestCodeEditor, text: string, expected: string[]) {\n\t\t\treturn assertEvent(suggest.onDidSuggest, () => {\n\t\t\t\teditor.trigger('keyboard', Handler.Type, { text });\n\t\t\t}, event => {\n\t\t\t\tassert.deepEqual(event.completionModel.items.map(item => item.textLabel), expected);\n\t\t\t\treturn event;\n\t\t\t});\n\t\t}\n\n\t\tsetup(function () {\n\t\t\tmodel.setValue('');\n\t\t});\n\n\t\ttest('keep completions when typing the second word', function () {\n\t\t\tconst provider = register(new TestProvider(['theorem one', 'theorem two', 'other']));\n\n\t\t\treturn withOracle(async (suggest, editor) => {\n\t\t\t\tawait type(suggest, editor, 't', ['theorem one', 'theorem two', 'other']);\n\t\t\t\tawait type(suggest, editor, 'heorem', ['theorem one', 'theorem two']);\n\t\t\t\tawait type(suggest, editor, ' ', ['theorem one', 'theorem two']);\n\t\t\t\tawait type(suggest, editor, 't', ['theorem two']);\n\t\t\t\tawait type(suggest, editor, 'w', ['theorem two']);\n\t\t\t\tassert.equal(provider.contexts.length, 1);\n\t\t\t});\n\t\t});\n\n\t\ttest('keep completions for every further word', function () {\n\t\t\tconst active = register(new TestProvider(['a bb cc']));\n\t\t\tconst other = register(new TestProvider(['bbb', 'ccc']));\n\n\t\t\treturn withOracle(async (suggest, editor) => {\n\t\t\t\tawait type(suggest, editor, 'a', ['a bb cc']);\n\t\t\t\tawait type(suggest, editor, ' b', ['a bb cc', 'bbb']);\n\t\t\t\tawait type(suggest, editor, 'b', ['a bb cc', 'bbb']);\n\t\t\t\tawait type(suggest, editor, ' c', ['a bb cc', 'ccc']);\n\t\t\t\tassert.equal(active.contexts.length, 1);\n\t\t\t\tassert.equal(other.contexts.length, 3);\n\t\t\t\tassert.ok(other.contexts.every(context => context.triggerKind === CompletionTriggerKind.Invoke));\n\t\t\t});\n\t\t});\n\n\t\ttest('keep completions when manually triggered', function () {\n\t\t\tconst provider = register(new TestProvider(['foo bar', 'foo zoo']));\n\t\t\tregister(new TestProvider(['bazz']));\n\n\t\t\treturn withOracle(async (suggest, editor) => {\n\t\t\t\tawait assertEvent(suggest.onDidSuggest, () => suggest.trigger({ auto: false, shy: false }), () => { });\n\t\t\t\tawait type(suggest, editor, 'foo', ['foo bar', 'foo zoo']);\n\t\t\t\tconst event: any = await type(suggest, editor, ' b', ['foo bar', 'bazz']);\n\t\t\t\tassert.equal(event.auto, false);\n\t\t\t\tassert.equal(event.isFrozen, false);\n\t\t\t\tassert.equal(provider.contexts.length, 1);\n\t\t\t});\n\t\t});\n\n\t\ttest('ask all providers again when no completion matches anymore', function () {\n\t\t\tconst first = register(new TestProvider(['foo zoo', 'bar']));\n\t\t\tconst second = register(new TestProvider(['bazz']));\n\n\t\t\treturn withOracle(async (suggest, editor) => {\n\t\t\t\tawait type(suggest, editor, 'foo', ['foo zoo']);\n\t\t\t\tawait type(suggest, editor, ' ba', ['bar', 'bazz']);\n\t\t\t\tassert.equal(first.contexts.length, 2);\n\t\t\t\tassert.equal(second.contexts.length, 2);\n\t\t\t});\n\t\t});\n\n\t\ttest('ask incomplete providers again, keep the others', function () {\n\t\t\tconst incomplete = register(new TestProvider(['foo bar', 'bazz'], true));\n\t\t\tconst complete = register(new TestProvider(['foo bat']));\n\n\t\t\treturn withOracle(async (suggest, editor) => {\n\t\t\t\tawait type(suggest, editor, 'f', ['foo bar', 'foo bat']);\n\t\t\t\tawait type(suggest, editor, 'oo ba', ['foo bat', 'bazz']);\n\t\t\t\tassert.equal(incomplete.contexts.length, 2);\n\t\t\t\tassert.equal(complete.contexts.length, 1);\n\t\t\t});\n\t\t});\n\n\t\ttest('do not ask lower ranked providers while a higher ranked one is active', function () {\n\t\t\tregister(new TestProvider(['foo bar']));\n\t\t\tconst fallback = register(new TestProvider(['bazz']), '*');\n\n\t\t\treturn withOracle(async (suggest, editor) => {\n\t\t\t\tawait type(suggest, editor, 'foo', ['foo bar']);\n\t\t\t\tawait type(suggest, editor, ' b', ['foo bar']);\n\t\t\t\tassert.equal(fallback.contexts.length, 0);\n\t\t\t});\n\t\t});\n\n\t\ttest('ask for snippets again', function () {\n\t\t\tregister(new TestProvider(['foo bar']));\n\t\t\tconst snippets = new TestProvider(['bazz']);\n\t\t\tconst old = setSnippetSuggestSupport(snippets);\n\t\t\tdisposables.push({ dispose() { setSnippetSuggestSupport(old); } });\n\n\t\t\treturn withOracle(async (suggest, editor) => {\n\t\t\t\tawait type(suggest, editor, 'foo', ['foo bar']);\n\t\t\t\tawait type(suggest, editor, ' b', ['foo bar', 'bazz']);\n\t\t\t\tassert.equal(snippets.contexts.length, 2);\n\t\t\t});\n\t\t});\n\t});\n});"
}
~~~

**Result 10**

~~~
Edited src/vs/editor/contrib/suggest/test/suggestModel.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/test/suggestModel.test.ts",
 "old": "CompletionTriggerKind, TokenizationRegistry, CompletionItemKind } from 'vs/editor/common/modes';",
 "new": "CompletionTriggerKind, TokenizationRegistry, CompletionItemKind, CompletionContext } from 'vs/editor/common/modes';\nimport { LanguageSelector } from 'vs/editor/common/modes/languageSelector';"
}
~~~

**Result 11**

~~~
Edited src/vs/editor/contrib/suggest/test/suggestModel.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/test/suggestModel.test.ts",
 "old": "import { SuggestController } from 'vs/editor/contrib/suggest/suggestController';",
 "new": "import { setSnippetSuggestSupport } from 'vs/editor/contrib/suggest/suggest';\nimport { SuggestController } from 'vs/editor/contrib/suggest/suggestController';"
}
~~~

**Result 12**

~~~
Edited src/vs/editor/contrib/suggest/test/suggestModel.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "rm -rf out && node --max_old_space_size=6000 node_modules/.bin/tsc -p src/tsconfig.json --outDir out/vs 2>&1 | tail -30; cp src/vs/loader.js src/vs/nls.js out/vs/; node_modules/.bin/mocha test/unit/node/all.js --delay --run src/vs/editor/contrib/suggest/test/suggestModel.test.ts 2>&1 | tail -150",
 "timeout_s": 1500
}
~~~

**Result 13**

~~~
exit code 0, 66.5s
[Error: ENOENT: no such file or directory, open '/testbed/out/vs/base/common/marked/marked.js'] {
  errno: -2,
  code: 'ENOENT',
  syscall: 'open',
  path: '/testbed/out/vs/base/common/marked/marked.js',
  phase: 'loading',
  moduleId: 'vs/base/common/marked/marked',
  neededBy: [ 'vs/base/browser/markdownRenderer' ]
}

~~~

#### 14. bash

~~~
{
 "command": "cd src && find vs -name '*.js' | while read f; do [ -e ../out/$f ] || { mkdir -p ../out/$(dirname $f); cp $f ../out/$f; }; done; cd ..; node_modules/.bin/mocha test/unit/node/all.js --delay --run src/vs/editor/contrib/suggest/test/suggestModel.test.ts 2>&1 | tail -170",
 "timeout_s": 300
}
~~~

**Result 14**

~~~
exit code 0, 4.2s

    ✓ should not have unexpected errors in tests


  20 passing (269ms)
  6 failing

  1) SuggestModel - TriggerAndCancelOracle Trigger (full) completions when (incomplete) completions are already active #99504:

      AssertionError [ERR_ASSERTION]: 2 == 1
      + expected - actual

      -2
      +1

      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:673:28
      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:151:33
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel._onNewContext (out/vs/editor/contrib/suggest/suggestModel.js:523:36)
      at out/vs/editor/contrib/suggest/suggestModel.js:353:22

  2) SuggestModel - TriggerAndCancelOracle Completions which use spaces keep completions when typing the second word:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'theorem one',
  'theorem two'
]

should loosely deep-equal

[
  'theorem one',
  'theorem two',
  'other'
]
      + expected - actual

       [
         "theorem one"
         "theorem two"
      +  "other"
       ]

      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:706:28
      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:151:33
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel._onNewContext (out/vs/editor/contrib/suggest/suggestModel.js:523:36)
      at out/vs/editor/contrib/suggest/suggestModel.js:353:22

  3) SuggestModel - TriggerAndCancelOracle Completions which use spaces keep completions for every further word:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'bbb',
  'a bb cc'
]

should loosely deep-equal

[
  'a bb cc',
  'bbb'
]
      + expected - actual

       [
      +  "a bb cc"
         "bbb"
      -  "a bb cc"
       ]

      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:706:28
      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:151:33
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel._onNewContext (out/vs/editor/contrib/suggest/suggestModel.js:523:36)
      at out/vs/editor/contrib/suggest/suggestModel.js:353:22

  4) SuggestModel - TriggerAndCancelOracle Completions which use spaces keep completions when manually triggered:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'bazz',
  'foo bar'
]

should loosely deep-equal

[
  'foo bar',
  'bazz'
]
      + expected - actual

       [
      +  "foo bar"
         "bazz"
      -  "foo bar"
       ]

      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:706:28
      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:151:33
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel._onNewContext (out/vs/editor/contrib/suggest/suggestModel.js:523:36)
      at out/vs/editor/contrib/suggest/suggestModel.js:353:22

  5) SuggestModel - TriggerAndCancelOracle Completions which use spaces ask incomplete providers again, keep the others:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'bazz',
  'foo bar',
  'foo bat'
]

should loosely deep-equal

[
  'foo bat',
  'bazz'
]
      + expected - actual

       [
      +  "foo bat"
         "bazz"
      -  "foo bar"
      -  "foo bat"
       ]

      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:706:28
      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:151:33
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel._onNewContext (out/vs/editor/contrib/suggest/suggestModel.js:523:36)
      at out/vs/editor/contrib/suggest/suggestModel.js:353:22

  6) SuggestModel - TriggerAndCancelOracle Completions which use spaces ask for snippets again:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'bazz',
  'foo bar'
]

should loosely deep-equal

[
  'foo bar',
  'bazz'
]
      + expected - actual

       [
      +  "foo bar"
         "bazz"
      -  "foo bar"
       ]

      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:706:28
      at out/vs/editor/contrib/suggest/test/suggestModel.test.js:151:33
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel._onNewContext (out/vs/editor/contrib/suggest/suggestModel.js:523:36)
      at out/vs/editor/contrib/suggest/suggestModel.js:353:22




~~~

**Solver note**

~~~
The failures fit the issue's cause, but two of my expectations were wrong: "other" doesn't match `t`, and an incomplete provider asked again still returns "foo bar". I'm correcting those two and writing the fix.


~~~

#### 15. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/test/suggestModel.test.ts",
 "old": "\t\t\t\tawait type(suggest, editor, 't', ['theorem one', 'theorem two', 'other']);",
 "new": "\t\t\t\tawait type(suggest, editor, 't', ['theorem one', 'theorem two']);"
}
~~~

**Result 15**

~~~
Edited src/vs/editor/contrib/suggest/test/suggestModel.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/test/suggestModel.test.ts",
 "old": "['foo bat', 'bazz']);",
 "new": "['foo bat', 'bazz', 'foo bar']);"
}
~~~

**Result 16**

~~~
Edited src/vs/editor/contrib/suggest/test/suggestModel.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/suggestModel.ts",
 "old": "\treadonly triggerCharacter?: string;\n}",
 "new": "\treadonly triggerCharacter?: string;\n\treadonly triggerKind?: CompletionTriggerKind;\n}"
}
~~~

**Result 17**

~~~
Edited src/vs/editor/contrib/suggest/suggestModel.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/suggestModel.ts",
 "old": "\t\t\t};\n\t\t} else if (onlyFrom && onlyFrom.size > 0) {",
 "new": "\t\t\t};\n\t\t} else if (context.triggerKind !== undefined) {\n\t\t\tsuggestCtx = { triggerKind: context.triggerKind };\n\t\t} else if (onlyFrom && onlyFrom.size > 0) {"
}
~~~

**Result 18**

~~~
Edited src/vs/editor/contrib/suggest/suggestModel.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/suggestModel.ts",
 "old": "\t\t\t// started a new word while IntelliSense shows -> retrigger\n\t\t\tthis.trigger({ auto: this._context.auto, shy: false }, true);\n\t\t\treturn;\n\t\t}",
 "new": "\t\t\t// started a new word while IntelliSense shows -> keep the items of those providers that\n\t\t\t// still match, e.g. because their label contains spaces, and retrigger all others\n\t\t\tthis._completionModel.lineContext = {\n\t\t\t\tleadingLineContent: ctx.leadingLineContent,\n\t\t\t\tcharacterCountDelta: ctx.column - this._context.column\n\t\t\t};\n\t\t\tconst providers = this._getProvidersForNewWord(this._completionModel);\n\t\t\tif (providers.size > 0) {\n\t\t\t\tconst adopted = this._completionModel.adopt(providers);\n\t\t\t\tthis.trigger({ auto: this._context.auto, shy: false, triggerKind: CompletionTriggerKind.Invoke }, true, providers, adopted);\n\t\t\t\treturn;\n\t\t\t}\n\t\t}"
}
~~~

**Result 19**

~~~
Edited src/vs/editor/contrib/suggest/suggestModel.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/vs/editor/contrib/suggest/suggestModel.ts",
 "old": "\tprivate _onNewContext(ctx: LineContext): void {\n",
 "new": "\t/**\n\t * Providers that must be asked (again) when a new word is started: those that\n\t * have no matching items (anymore) and those that signaled an incomplete result.\n\t */\n\tprivate _getProvidersForNewWord(completionModel: CompletionModel): Set<CompletionItemProvider> {\n\t\tconst active = new Set(completionModel.items.map(item => item.provider));\n\t\tconst result = new Set(completionModel.incomplete);\n\n\t\tconst snippetSupport = getSnippetSuggestSupport();\n\t\tif (snippetSupport && !active.has(snippetSupport)) {\n\t\t\tresult.add(snippetSupport);\n\t\t}\n\n\t\tfor (const group of CompletionProviderRegistry.orderedGroups(this._editor.getModel()!)) {\n\t\t\tfor (const provider of group) {\n\t\t\t\tif (!active.has(provider)) {\n\t\t\t\t\tresult.add(provider);\n\t\t\t\t}\n\t\t\t}\n\t\t\tif (group.some(provider => active.has(provider))) {\n\t\t\t\t// same as when asking for completions: once a group\n\t\t\t\t// has results the lower ranked groups are ignored\n\t\t\t\tbreak;\n\t\t\t}\n\t\t}\n\t\treturn result;\n\t}\n\n\tprivate _onNewContext(ctx: LineContext): void {\n"
}
~~~

**Result 20**

~~~
Edited src/vs/editor/contrib/suggest/suggestModel.ts (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "node --max_old_space_size=6000 node_modules/.bin/tsc -p src/tsconfig.json --outDir out/vs 2>&1 | tail -30\nfor t in suggestModel completionModel suggest suggestController suggestMemory wordDistance; do echo \"== $t\"; node_modules/.bin/mocha test/unit/node/all.js --delay --run src/vs/editor/contrib/suggest/test/$t.test.ts 2>&1 | grep -A60 passing; done\nnode_modules/.bin/eslint -c .eslintrc.json --rulesdir ./build/lib/eslint src/vs/editor/contrib/suggest/suggestModel.ts src/vs/editor/contrib/suggest/test/suggestModel.test.ts\ngit diff src/vs/editor/contrib/suggest/suggestModel.ts",
 "timeout_s": 1500
}
~~~

**Result 21**

~~~
exit code 0, 67.7s
== suggestModel
  26 passing (274ms)

== completionModel
  14 passing (8ms)

== suggest
  7 passing (13ms)

== suggestController
  0 passing (90ms)
  8 failing

  1) SuggestController postfix completion reports incorrect position #86984:
     TypeError: Cannot read property 'toggle' of undefined
      at applyStatusBarStyle (out/vs/editor/contrib/suggest/suggestWidget.js:384:70)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:385:13)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:88:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:59:31)
      at out/vs/editor/contrib/suggest/suggestController.js:79:59
      at IdleValue._executor (out/vs/base/common/async.js:619:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:636:22)
      at out/vs/editor/contrib/suggest/suggestController.js:147:29
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel.trigger (out/vs/editor/contrib/suggest/suggestModel.js:292:32)
      at SuggestController.triggerSuggest (out/vs/editor/contrib/suggest/suggestController.js:343:28)
      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:62:24)
      at processImmediate (internal/timers.js:461:21)

  2) SuggestController use additionalTextEdits sync when possible:
     TypeError: Cannot read property 'toggle' of undefined
      at applyStatusBarStyle (out/vs/editor/contrib/suggest/suggestWidget.js:384:70)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:385:13)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:88:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:59:31)
      at out/vs/editor/contrib/suggest/suggestController.js:79:59
      at IdleValue._executor (out/vs/base/common/async.js:619:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:636:22)
      at out/vs/editor/contrib/suggest/suggestController.js:147:29
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel.trigger (out/vs/editor/contrib/suggest/suggestModel.js:292:32)
      at SuggestController.triggerSuggest (out/vs/editor/contrib/suggest/suggestController.js:343:28)
      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:94:24)
      at processImmediate (internal/timers.js:461:21)

  3) SuggestController resolve additionalTextEdits async when needed:
     TypeError: Cannot read property 'toggle' of undefined
      at applyStatusBarStyle (out/vs/editor/contrib/suggest/suggestWidget.js:384:70)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:385:13)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:88:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:59:31)
      at out/vs/editor/contrib/suggest/suggestController.js:79:59
      at IdleValue._executor (out/vs/base/common/async.js:619:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:636:22)
      at out/vs/editor/contrib/suggest/suggestController.js:147:29
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel.trigger (out/vs/editor/contrib/suggest/suggestModel.js:292:32)
      at SuggestController.triggerSuggest (out/vs/editor/contrib/suggest/suggestController.js:343:28)
      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:131:24)
      at processImmediate (internal/timers.js:461:21)

  4) SuggestController resolve additionalTextEdits async when needed (typing):
     TypeError: Cannot read property 'toggle' of undefined
      at applyStatusBarStyle (out/vs/editor/contrib/suggest/suggestWidget.js:384:70)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:385:13)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:88:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:59:31)
      at out/vs/editor/contrib/suggest/suggestController.js:79:59
      at IdleValue._executor (out/vs/base/common/async.js:619:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:636:22)
      at out/vs/editor/contrib/suggest/suggestController.js:147:29
== suggestMemory
  21 passing (27ms)

== wordDistance
  2 passing (28ms)

diff --git a/src/vs/editor/contrib/suggest/suggestModel.ts b/src/vs/editor/contrib/suggest/suggestModel.ts
index bb4f269ece..6e4df2baa8 100644
--- a/src/vs/editor/contrib/suggest/suggestModel.ts
+++ b/src/vs/editor/contrib/suggest/suggestModel.ts
@@ -45,6 +45,7 @@ export interface SuggestTriggerContext {
    readonly auto: boolean;
    readonly shy: boolean;
    readonly triggerCharacter?: string;
+	readonly triggerKind?: CompletionTriggerKind;
 }

 export class LineContext {
@@ -399,6 +400,8 @@ export class SuggestModel implements IDisposable {
                triggerKind: CompletionTriggerKind.TriggerCharacter,
                triggerCharacter: context.triggerCharacter
            };
+		} else if (context.triggerKind !== undefined) {
+			suggestCtx = { triggerKind: context.triggerKind };
        } else if (onlyFrom && onlyFrom.size > 0) {
            suggestCtx = { triggerKind: CompletionTriggerKind.TriggerForIncompleteCompletions };
        } else {
@@ -522,6 +525,34 @@ export class SuggestModel implements IDisposable {
        return result;
    }

+	/**
+	 * Providers that must be asked (again) when a new word is started: those that
+	 * have no matching items (anymore) and those that signaled an incomplete result.
+	 */
+	private _getProvidersForNewWord(completionModel: CompletionModel): Set<CompletionItemProvider> {
+		const active = new Set(completionModel.items.map(item => item.provider));
+		const result = new Set(completionModel.incomplete);
+
+		const snippetSupport = getSnippetSuggestSupport();
+		if (snippetSupport && !active.has(snippetSupport)) {
+			result.add(snippetSupport);
+		}
+
+		for (const group of CompletionProviderRegistry.orderedGroups(this._editor.getModel()!)) {
+			for (const provider of group) {
+				if (!active.has(provider)) {
+					result.add(provider);
+				}
+			}
+			if (group.some(provider => active.has(provider))) {
+				// same as when asking for completions: once a group
+				// has results the lower ranked groups are ignored
+				break;
+			}
+		}
+		return result;
+	}
+
    private _onNewContext(ctx: LineContext): void {

        if (!this._context) {
@@ -557,9 +588,18 @@ export class SuggestModel implements IDisposable {
        }

        if (ctx.leadingWord.word.length !== 0 && ctx.leadingWord.startColumn > this._context.leadingWord.startColumn) {
-			// started a new word while IntelliSense shows -> retrigger
-			this.trigger({ auto: this._context.auto, shy: false }, true);
-			return;
+			// started a new word while IntelliSense shows -> keep the items of those providers that
+			// still match, e.g. because their label contains spaces, and retrigger all others
+			this._completionModel.lineContext = {
+				leadingLineContent: ctx.leadingLineContent,
+				characterCountDelta: ctx.column - this._context.column
+			};
+			const providers = this._getProvidersForNewWord(this._completionModel);
+			if (providers.size > 0) {
+				const adopted = this._completionModel.adopt(providers);
+				this.trigger({ auto: this._context.auto, shy: false, triggerKind: CompletionTriggerKind.Invoke }, true, providers, adopted);
+				return;
+			}
        }

        if (ctx.column > this._context.column && this._completionModel.incomplete.size > 0 && ctx.leadingWord.word.length !== 0) {

~~~

**Solver note**

~~~
All suggest suites pass except suggestController, which crashes in the widget constructor because jsdom lacks classList. I'm running it against the original source to confirm the failure predates my changes, then cleaning up the build output.


~~~

#### 22. bash

~~~
git show HEAD:src/vs/editor/contrib/suggest/suggestModel.ts | node -e '
const ts=require("typescript");let s=require("fs").readFileSync(0,"utf8");
require("fs").writeFileSync("out/vs/editor/contrib/suggest/suggestModel.js",ts.transpileModule(s,{compilerOptions:{module:"amd",target:"es2017",experimentalDecorators:true}}).outputText)'
node_modules/.bin/mocha test/unit/node/all.js --delay --run src/vs/editor/contrib/suggest/test/suggestController.test.ts 2>&1 | grep -E "passing|failing|TypeError" | sort | uniq -c
rm -rf out; git status --short
~~~

**Result 22**

~~~
exit code 0, 1.5s
      7      TypeError: Cannot read property 'toggle' of undefined
      1   0 passing (51ms)
      1   8 failing
     77 TypeError: Cannot read property 'toggle' of undefined
 M package.json
 M src/vs/editor/contrib/suggest/suggestModel.ts
 M src/vs/editor/contrib/suggest/test/suggestModel.test.ts
 M yarn.lock
?? package-lock.json

~~~

**Assistant**

~~~
Completions with spaces in their labels now stay in the list when you type the second word, instead of starting over.

**Cause:** the August fix for #99504 re-queried every provider whenever a new word started. That threw away items that still matched, such as `theorem two` after typing `theorem t`.

**Fix (`suggestModel.ts`):** when a new word starts, the list is first filtered against everything typed so far.
- **Still matching:** those items are kept, and their provider isn't asked again.
- **Asked again:** providers with nothing left that matches, providers that marked their results incomplete, and snippets. Their new results are merged in, so #99504 still works.
- **Nothing left to ask:** the list just keeps filtering.
- **Lower-ranked providers:** these still stay out while a higher-ranked one has matches.

**One existing test will fail:** the #99504 test expects the active provider to be queried twice (`countA` is 2), with the comment "should we keep the suggestions from the 'active' provider?". This issue answers that with yes, so the count is now 1. I updated that line, but test changes aren't part of the patch, so the original assertion fails until you change it too. The rest of that test, including which items are shown, still holds.

**Tests:** I added seven covering:
- typing a second word and further words
- manual triggering
- no matches left
- incomplete providers
- provider ranking
- snippets

They pass along with the other suggest model tests, and type-check and lint are clean. `suggestController.test.ts` can't run under Node here: all 8 tests crash while creating the widget, and they do the same with the original source. Run that file in Electron or a browser before merging.

`package.json`, `yarn.lock` and `package-lock.json` already showed as changed before I started, and I left them alone.
~~~

Session completed.
