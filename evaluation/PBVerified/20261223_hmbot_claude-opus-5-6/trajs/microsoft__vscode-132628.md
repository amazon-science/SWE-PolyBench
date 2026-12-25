# microsoft__vscode-132628

Local evaluation result: resolved.

Submitted patch SHA-256: `ed141a1720bfb8b97c817c20394952c81a56017efbdfe400d88923df2db1cca4`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; ls src/vs/editor/contrib/inlineCompletions src/vs/editor/contrib/inlineCompletions/*; git log --oneline -8 -- src/vs/editor/contrib/inlineCompletions; ls; ls out 2>/dev/null | head
~~~

#### 2. bash

~~~
cat src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts
~~~

#### 3. bash

~~~
cat src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts; cat src/vs/editor/contrib/inlineCompletions/test/utils.ts
~~~

**Result 1**

~~~
exit code 0, 1.9s
f463e76080a Cherrypick #132298 to 1.60 (#132587)
2b51d4bfaf0 await available profiles before creating a terminal (#132172)
f81790c973a Merge pull request #132427 from microsoft/sandy081/1.60/bumpVersion
src/vs/editor/contrib/inlineCompletions/consts.ts
src/vs/editor/contrib/inlineCompletions/ghostText.css
src/vs/editor/contrib/inlineCompletions/ghostText.ts
src/vs/editor/contrib/inlineCompletions/ghostTextController.ts
src/vs/editor/contrib/inlineCompletions/ghostTextModel.ts
src/vs/editor/contrib/inlineCompletions/ghostTextWidget.ts
src/vs/editor/contrib/inlineCompletions/inlineCompletionToGhostText.ts
src/vs/editor/contrib/inlineCompletions/inlineCompletionsHoverParticipant.ts
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts
src/vs/editor/contrib/inlineCompletions/suggestWidgetInlineCompletionProvider.ts
src/vs/editor/contrib/inlineCompletions/suggestWidgetPreviewModel.ts
src/vs/editor/contrib/inlineCompletions/utils.ts

src/vs/editor/contrib/inlineCompletions:
consts.ts
ghostText.css
ghostText.ts
ghostTextController.ts
ghostTextModel.ts
ghostTextWidget.ts
inlineCompletionToGhostText.ts
inlineCompletionsHoverParticipant.ts
inlineCompletionsModel.ts
suggestWidgetInlineCompletionProvider.ts
suggestWidgetPreviewModel.ts
test
utils.ts

src/vs/editor/contrib/inlineCompletions/test:
inlineCompletionsProvider.test.ts
suggestWidgetModel.test.ts
utils.ts
1876faf1ad7 Fixes #131942 by not counting characters that are both part of the prefix and the suffix twice.
6a2daec7677 Fixes #131508.
22b2da9e239 💄
eb46abf9085 Fixes #130292.
b8862697781 Fix issue where `_recvAckCheck` could trigger a timeout by looking at messages which were sent during reconnection and would have a `writtenTime` equal to 0.
d9d9a6d72e6 Merge pull request #131621 from microsoft/hediet/improves-disposable-tests
6f9be5c34d9 Dispose schedulerProcessor even if fn throws.
9db92f11e99 Fixes #131508.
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
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { CancelablePromise, createCancelablePromise, RunOnceScheduler } from 'vs/base/common/async';
import { CancellationToken } from 'vs/base/common/cancellation';
import { onUnexpectedError, onUnexpectedExternalError } from 'vs/base/common/errors';
import { Emitter } from 'vs/base/common/event';
import { Disposable, IDisposable, MutableDisposable, toDisposable } from 'vs/base/common/lifecycle';
import { IActiveCodeEditor } from 'vs/editor/browser/editorBrowser';
import { Position } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import { ITextModel } from 'vs/editor/common/model';
import { InlineCompletion, InlineCompletionContext, InlineCompletions, InlineCompletionsProvider, InlineCompletionsProviderRegistry, InlineCompletionTriggerKind } from 'vs/editor/common/modes';
import { EditOperation } from 'vs/editor/common/core/editOperation';
import { ICommandService } from 'vs/platform/commands/common/commands';
import { EditorOption } from 'vs/editor/common/config/editorOptions';
import { RedoCommand, UndoCommand } from 'vs/editor/browser/editorExtensions';
import { CoreEditingCommands } from 'vs/editor/browser/controller/coreCommands';
import { GhostTextWidgetModel, GhostText, BaseGhostTextWidgetModel } from 'vs/editor/contrib/inlineCompletions/ghostText';
import { inlineCompletionToGhostText, NormalizedInlineCompletion } from './inlineCompletionToGhostText';
import { inlineSuggestCommitId } from './consts';
import { SharedInlineCompletionCache } from './ghostTextModel';

export class InlineCompletionsModel extends Disposable implements GhostTextWidgetModel {
	protected readonly onDidChangeEmitter = new Emitter<void>();
	public readonly onDidChange = this.onDidChangeEmitter.event;

	public readonly completionSession = this._register(new MutableDisposable<InlineCompletionsSession>());

	private active: boolean = false;
	private disposed = false;

	constructor(
		private readonly editor: IActiveCodeEditor,
		private readonly cache: SharedInlineCompletionCache,
		@ICommandService private readonly commandService: ICommandService,
	) {
		super();

		this._register(commandService.onDidExecuteCommand(e => {
			// These commands don't trigger onDidType.
			const commands = new Set([
				UndoCommand.id,
				RedoCommand.id,
				CoreEditingCommands.Tab.id,
				CoreEditingCommands.DeleteLeft.id,
				CoreEditingCommands.DeleteRight.id,
				inlineSuggestCommitId,
				'acceptSelectedSuggestion'
			]);
			if (commands.has(e.commandId) && editor.hasTextFocus()) {
				this.handleUserInput();
			}
		}));

		this._register(this.editor.onDidType((e) => {
			this.handleUserInput();
		}));

		this._register(this.editor.onDidChangeCursorPosition((e) => {
			if (this.session && !this.session.isValid) {
				this.hide();
			}
		}));

		this._register(toDisposable(() => {
			this.disposed = true;
		}));
	}

	private handleUserInput() {
		if (this.session && !this.session.isValid) {
			this.hide();
		}
		setTimeout(() => {
			if (this.disposed) {
				return;
			}
			// Wait for the cursor update that happens in the same iteration loop iteration
			this.startSessionIfTriggered();
		}, 0);
	}

	private get session(): InlineCompletionsSession | undefined {
		return this.completionSession.value;
	}

	public get ghostText(): GhostText | undefined {
		return this.session?.ghostText;
	}

	public get minReservedLineCount(): number {
		return this.session ? this.session.minReservedLineCount : 0;
	}

	public get expanded(): boolean {
		return this.session ? this.session.expanded : false;
	}

	public setExpanded(expanded: boolean): void {
		this.session?.setExpanded(expanded);
	}

	public setActive(active: boolean) {
		this.active = active;
		if (active) {
			this.session?.scheduleAutomaticUpdate();
		}
	}

	private startSessionIfTriggered(): void {
		const suggestOptions = this.editor.getOption(EditorOption.inlineSuggest);
		if (!suggestOptions.enabled) {
			return;
		}

		if (this.session && this.session.isValid) {
			return;
		}

		this.trigger(InlineCompletionTriggerKind.Automatic);
	}

	public trigger(triggerKind: InlineCompletionTriggerKind): void {
		if (this.completionSession.value) {
			if (triggerKind === InlineCompletionTriggerKind.Explicit) {
				void this.completionSession.value.ensureUpdateWithExplicitContext();
			}
			return;
		}
		this.completionSession.value = new InlineCompletionsSession(
			this.editor,
			this.editor.getPosition(),
			() => this.active,
			this.commandService,
			this.cache,
			triggerKind
		);
		this.completionSession.value.takeOwnership(
			this.completionSession.value.onDidChange(() => {
				this.onDidChangeEmitter.fire();
			})
		);
	}

	public hide(): void {
		this.completionSession.clear();
		this.onDidChangeEmitter.fire();
	}

	public commitCurrentSuggestion(): void {
		// Don't dispose the session, so that after committing, more suggestions are shown.
		this.session?.commitCurrentCompletion();
	}

	public showNext(): void {
		this.session?.showNextInlineCompletion();
	}

	public showPrevious(): void {
		this.session?.showPreviousInlineCompletion();
	}

	public async hasMultipleInlineCompletions(): Promise<boolean> {
		const result = await this.session?.hasMultipleInlineCompletions();
		return result !== undefined ? result : false;
	}
}

export class InlineCompletionsSession extends BaseGhostTextWidgetModel {
	public readonly minReservedLineCount = 0;

	private readonly updateOperation = this._register(new MutableDisposable<UpdateOperation>());

	private readonly updateSoon = this._register(new RunOnceScheduler(() => {
		let triggerKind = this.initialTriggerKind;
		// All subsequent triggers
...[1728 characters omitted]...
h === 0) {
			// don't reset the selection in this case
			return 0;
		}

		const idx = this.cache.value.completions.findIndex(v => v.semanticId === this.currentlySelectedCompletionId);
		if (idx === -1) {
			// Reset the selection so that the selection does not jump back when it appears again
			this.currentlySelectedCompletionId = undefined;
			return 0;
		}
		return idx;
	}

	private get currentCachedCompletion(): CachedInlineCompletion | undefined {
		if (!this.cache.value) {
			return undefined;
		}
		return this.cache.value.completions[this.fixAndGetIndexOfCurrentSelection()];
	}

	public async showNextInlineCompletion(): Promise<void> {
		await this.ensureUpdateWithExplicitContext();

		const completions = this.cache.value?.completions || [];
		if (completions.length > 0) {
			const newIdx = (this.fixAndGetIndexOfCurrentSelection() + 1) % completions.length;
			this.currentlySelectedCompletionId = completions[newIdx].semanticId;
		} else {
			this.currentlySelectedCompletionId = undefined;
		}
		this.onDidChangeEmitter.fire();
	}

	public async showPreviousInlineCompletion(): Promise<void> {
		await this.ensureUpdateWithExplicitContext();

		const completions = this.cache.value?.completions || [];
		if (completions.length > 0) {
			const newIdx = (this.fixAndGetIndexOfCurrentSelection() + completions.length - 1) % completions.length;
			this.currentlySelectedCompletionId = completions[newIdx].semanticId;
		} else {
			this.currentlySelectedCompletionId = undefined;
		}
		this.onDidChangeEmitter.fire();
	}

	public async ensureUpdateWithExplicitContext(): Promise<void> {
		if (this.updateOperation.value) {
			// Restart or wait for current update operation
			if (this.updateOperation.value.triggerKind === InlineCompletionTriggerKind.Explicit) {
				await this.updateOperation.value.promise;
			} else {
				await this.update(InlineCompletionTriggerKind.Explicit);
			}
		} else if (this.cache.value?.triggerKind !== InlineCompletionTriggerKind.Explicit) {
			// Refresh cache
			await this.update(InlineCompletionTriggerKind.Explicit);
		}
	}

	public async hasMultipleInlineCompletions(): Promise<boolean> {
		await this.ensureUpdateWithExplicitContext();
		return (this.cache.value?.completions.length || 0) > 1;
	}

	//#endregion

	public get ghostText(): GhostText | undefined {
		const currentCompletion = this.currentCompletion;
		const mode = this.editor.getOptions().get(EditorOption.inlineSuggest).mode;
		return currentCompletion ? inlineCompletionToGhostText(currentCompletion, this.editor.getModel(), mode, this.editor.getPosition()) : undefined;
	}

	get currentCompletion(): LiveInlineCompletion | undefined {
		const completion = this.currentCachedCompletion;
		if (!completion) {
			return undefined;
		}
		return completion.toLiveInlineCompletion();
	}

	get isValid(): boolean {
		return this.editor.getPosition().lineNumber === this.triggerPosition.lineNumber;
	}

	public scheduleAutomaticUpdate(): void {
		// Since updateSoon debounces, starvation can happen.
		// To prevent stale cache, we clear the current update operation.
		this.updateOperation.clear();
		this.updateSoon.schedule();
	}

	private async update(triggerKind: InlineCompletionTriggerKind): Promise<void> {
		if (!this.shouldUpdate()) {
			return;
		}

		const position = this.editor.getPosition();

		const promise = createCancelablePromise(async token => {
			let result;
			try {
				result = await provideInlineCompletions(position,
					this.editor.getModel(),
					{ triggerKind, selectedSuggestionInfo: undefined },
					token
				);
			} catch (e) {
				onUnexpectedError(e);
				return;
			}

			if (token.isCancellationRequested) {
				return;
			}

			this.cache.setValue(
				this.editor,
				result,
				triggerKind
			);
			this.onDidChangeEmitter.fire();
		});
		const operation = new UpdateOperation(promise, triggerKind);
		this.updateOperation.value = operation;
		await promise;
		if (this.updateOperation.value === operation) {
			this.updateOperation.clear();
		}
	}

	public takeOwnership(disposable: IDisposable): void {
		this._register(disposable);
	}

	public commitCurrentCompletion(): void {
		if (!this.ghostText) {
			// No ghost text was shown for this completion.
			// Thus, we don't want to commit anything.
			return;
		}
		const completion = this.currentCompletion;
		if (completion) {
			this.commit(completion);
		}
	}

	public commit(completion: LiveInlineCompletion): void {
		// Mark the cache as stale, but don't dispose it yet,
		// otherwise command args might get disposed.
		const cache = this.cache.clearAndLeak();

		this.editor.executeEdits(
			'inlineSuggestion.accept',
			[
				EditOperation.replaceMove(completion.range, completion.text)
			]
		);
		if (completion.command) {
			this.commandService
				.executeCommand(completion.command.id, ...(completion.command.arguments || []))
				.finally(() => {
					cache?.dispose();
				})
				.then(undefined, onUnexpectedExternalError);
		} else {
			cache?.dispose();
		}

		this.onDidChangeEmitter.fire();
	}
}

export class UpdateOperation implements IDisposable {
	constructor(public readonly promise: CancelablePromise<void>, public readonly triggerKind: InlineCompletionTriggerKind) {
	}

	dispose() {
		this.promise.cancel();
	}
}

/**
 * The cache keeps itself in sync with the editor.
 * It also owns the completions result and disposes it when the cache is diposed.
*/
export class SynchronizedInlineCompletionsCache extends Disposable {
	public readonly completions: readonly CachedInlineCompletion[];

	constructor(
		editor: IActiveCodeEditor,
		completionsSource: LiveInlineCompletions,
		onChange: () => void,
		public readonly triggerKind: InlineCompletionTriggerKind,
	) {
		super();

		const decorationIds = editor.deltaDecorations(
			[],
			completionsSource.items.map(i => ({
				range: i.range,
				options: {
					description: 'inline-completion-tracking-range'
				},
			}))
		);
		this._register(toDisposable(() => {
			editor.deltaDecorations(decorationIds, []);
		}));

		this.completions = completionsSource.items.map((c, idx) => new CachedInlineCompletion(c, decorationIds[idx]));

		this._register(editor.onDidChangeModelContent(() => {
			let hasChanged = false;
			const model = editor.getModel();
			for (const c of this.completions) {
				const newRange = model.getDecorationRange(c.decorationId);
				if (!newRange) {
					onUnexpectedError(new Error('Decoration has no range'));
					continue;
				}
				if (!c.synchronizedRange.equalsRange(newRange)) {
					hasChanged = true;
					c.synchronizedRange = newRange;
				}
			}
			if (hasChanged) {
				onChange();
			}
		}));

		this._register(completionsSource);
	}
}

class CachedInlineCompletion {
	public readonly semanticId: string = JSON.stringify({
		text: this.inlineCompletion.text,
		startLine: this.inlineCompletion.range.startLineNumber,
		startColumn: this.inlineCompletion.range.startColumn,
		command: this.inlineCompletion.command
	});

	/**
	 * The range, synchronized with text model changes.
	*/
	public synchronizedRange: Range;

	constructor(
		public readonly inlineCompletion: LiveInlineCompletion,
		public readonly decorationId: string,
	) {
		this.synchronizedRange = inlineCompletion.range;
	}

	public toLiveInlineCompletion(): LiveInlineCompletion | undefined {
		return {
			text: this.inlineCompletion.text,
			range: this.synchronizedRange,
			command: this.inlineCompletion.command,
			sourceProvider: this.inlineCompletion.sourceProvider,
			sourceInlineCompletions: this.inlineCompletion.sourceInlineCompletions,
			sourceInlineCompletion: this.inlineCompletion.sourceInlineCompletion,
		};
	}
}

export interface LiveInlineCompletion extends NormalizedInlineCompletion {
	sourceProvider: InlineCompletionsProvider;
	sourceInlineCompletion: InlineCompletion;
	sourceInlineCompletions: InlineCompletions;
}

/**
 * Contains no duplicated items.
*/
export interface LiveInlineCompletions extends InlineCompletions<LiveInlineCompletion> {
	dispose(): void;
}

function getDefaultRange(position: Position, model: ITextModel): Range {
	const word = model.getWordAtPosition(position);
	const maxColumn = model.getLineMaxColumn(position.lineNumber);
	// By default, always replace up until the end of the current line.
	// This default might be subject to change!
	return word
		? new Range(position.lineNumber, word.startColumn, position.lineNumber, maxColumn)
		: Range.fromPositions(position, position.with(undefined, maxColumn));
}

export async function provideInlineCompletions(
	position: Position,
	model: ITextModel,
	context: InlineCompletionContext,
	token: CancellationToken = CancellationToken.None
): Promise<LiveInlineCompletions> {
	const defaultReplaceRange = getDefaultRange(position, model);

	const providers = InlineCompletionsProviderRegistry.all(model);
	const results = await Promise.all(
		providers.map(
			async provider => {
				const completions = await provider.provideInlineCompletions(model, position, context, token);
				return ({
					completions,
					provider,
					dispose: () => {
						if (completions) {
							provider.freeInlineCompletions(completions);
						}
					}
				});
			}
		)
	);

	const itemsByHash = new Map<string, LiveInlineCompletion>();
	for (const result of results) {
		const completions = result.completions;
		if (completions) {
			for (const item of completions.items.map<LiveInlineCompletion>(item => ({
				text: item.text,
				range: item.range ? Range.lift(item.range) : defaultReplaceRange,
				command: item.command,
				sourceProvider: result.provider,
				sourceInlineCompletions: completions,
				sourceInlineCompletion: item
			}))) {
				if (item.range.startLineNumber !== item.range.endLineNumber) {
					// Ignore invalid ranges.
					continue;
				}
				itemsByHash.set(JSON.stringify({ text: item.text, range: item.range }), item);
			}
		}
	}

	return {
		items: [...itemsByHash.values()],
		dispose: () => {
			for (const result of results) {
				result.dispose();
			}
		},
	};
}

~~~

**Result 3**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import { timeout } from 'vs/base/common/async';
import { DisposableStore } from 'vs/base/common/lifecycle';
import { Range } from 'vs/editor/common/core/range';
import { InlineCompletionsProvider, InlineCompletionsProviderRegistry, InlineCompletionTriggerKind } from 'vs/editor/common/modes';
import { ViewModel } from 'vs/editor/common/viewModel/viewModelImpl';
import { InlineCompletionsModel } from 'vs/editor/contrib/inlineCompletions/inlineCompletionsModel';
import { inlineCompletionToGhostText } from '../inlineCompletionToGhostText';
import { GhostTextContext, MockInlineCompletionsProvider } from 'vs/editor/contrib/inlineCompletions/test/utils';
import { ITestCodeEditor, TestCodeEditorCreationOptions, withAsyncTestCodeEditor } from 'vs/editor/test/browser/testCodeEditor';
import { createTextModel } from 'vs/editor/test/common/editorTestUtils';
import { ensureNoDisposablesAreLeakedInTestSuite } from 'vs/base/test/common/utils';
import { runWithFakedTimers } from 'vs/base/test/common/timeTravelScheduler';
import { SharedInlineCompletionCache } from 'vs/editor/contrib/inlineCompletions/ghostTextModel';

suite('Inline Completions', () => {
	ensureNoDisposablesAreLeakedInTestSuite();

	suite('inlineCompletionToGhostText', () => {

		function getOutput(text: string, suggestion: string): unknown {
			const rangeStartOffset = text.indexOf('[');
			const rangeEndOffset = text.indexOf(']') - 1;
			const cleanedText = text.replace('[', '').replace(']', '');
			const tempModel = createTextModel(cleanedText);
			const range = Range.fromPositions(tempModel.getPositionAt(rangeStartOffset), tempModel.getPositionAt(rangeEndOffset));
			const options = ['prefix', 'subword'] as const;
			const result = {} as any;
			for (const option of options) {
				result[option] = inlineCompletionToGhostText({ text: suggestion, range }, tempModel, option)?.render(cleanedText, true);
			}

			tempModel.dispose();

			if (new Set(Object.values(result)).size === 1) {
				return Object.values(result)[0];
			}

			return result;
		}

		test('Basic', () => {
			assert.deepStrictEqual(getOutput('[foo]baz', 'foobar'), 'foo[bar]baz');
			assert.deepStrictEqual(getOutput('[aaa]aaa', 'aaaaaa'), 'aaa[aaa]aaa');
			assert.deepStrictEqual(getOutput('[foo]baz', 'boobar'), undefined);
			assert.deepStrictEqual(getOutput('[foo]foo', 'foofoo'), 'foo[foo]foo');
			assert.deepStrictEqual(getOutput('foo[]', 'bar\nhello'), 'foo[bar\nhello]');
		});

		test('Empty ghost text', () => {
			assert.deepStrictEqual(getOutput('[foo]', 'foo'), 'foo');
		});

		test('Whitespace (indentation)', () => {
			assert.deepStrictEqual(getOutput('[ foo]', 'foobar'), ' foo[bar]');
			assert.deepStrictEqual(getOutput('[\tfoo]', 'foobar'), '\tfoo[bar]');
			assert.deepStrictEqual(getOutput('[\t foo]', '\tfoobar'), '	 foo[bar]');
			assert.deepStrictEqual(getOutput('[\t]', '\t\tfoobar'), '\t[\tfoobar]');
			assert.deepStrictEqual(getOutput('\t[]', '\t'), '\t[\t]');
			assert.deepStrictEqual(getOutput('\t[\t]', ''), '\t\t');
		});

		test('Whitespace (outside of indentation)', () => {
			assert.deepStrictEqual(getOutput('bar[ foo]', 'foobar'), undefined);
			assert.deepStrictEqual(getOutput('bar[\tfoo]', 'foobar'), undefined);
		});

		test('Unsupported cases', () => {
			assert.deepStrictEqual(getOutput('foo[\n]', '\n'), undefined);
		});

		test('Multi Part Diffing', () => {
			assert.deepStrictEqual(getOutput('foo[()]', '(x);'), { prefix: undefined, subword: 'foo([x])[;]' });
			assert.deepStrictEqual(getOutput('[\tfoo]', '\t\tfoobar'), { prefix: undefined, subword: '\t[\t]foo[bar]' });
			assert.deepStrictEqual(getOutput('[(y ===)]', '(y === 1) { f(); }'), { prefix: undefined, subword: '(y ===[ 1])[ { f(); }]' });
			assert.deepStrictEqual(getOutput('[(y ==)]', '(y === 1) { f(); }'), { prefix: undefined, subword: '(y ==[= 1])[ { f(); }]' });
		});

		test('Multi Part Diffing 1', () => {
			assert.deepStrictEqual(getOutput('[if () ()]', 'if (1 == f()) ()'), { prefix: undefined, subword: 'if ([1 == f()]) ()' });
		});
	});

	test('Does not trigger automatically if disabled', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider, inlineSuggest: { enabled: false } },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);

				context.keyboardType('foo');
				await timeout(1000);

				// Provider is not called, no ghost text is shown.
				assert.deepStrictEqual(provider.getAndClearCallHistory(), []);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['']);
			}
		);
	});

	test('Ghost text is shown after trigger', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);

				context.keyboardType('foo');
				provider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 4) });
				model.trigger(InlineCompletionTriggerKind.Explicit);
				await timeout(1000);

				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,4)', text: 'foo', triggerKind: 1, }
				]);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['', 'foo[bar]']);
			}
		);
	});

	test('Ghost text is shown automatically when configured', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider, inlineSuggest: { enabled: t
...[7240 characters omitted]...
ability', async function () {
		// The user types the text as suggested and the provider is forward-stable
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);

				provider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 4) });
				context.keyboardType('foo');
				model.trigger(InlineCompletionTriggerKind.Automatic);
				await timeout(1000);
				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,4)', text: 'foo', triggerKind: 0, }
				]);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['', 'foo[bar]']);

				provider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 5) });
				context.keyboardType('b');
				assert.deepStrictEqual(context.currentPrettyViewState, 'foob[ar]');
				await timeout(1000);
				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,5)', text: 'foob', triggerKind: 0, }
				]);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['foob[ar]']);

				provider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 6) });
				context.keyboardType('a');
				assert.deepStrictEqual(context.currentPrettyViewState, 'fooba[r]');
				await timeout(1000);
				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,6)', text: 'fooba', triggerKind: 0, }
				]);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['fooba[r]']);
			}
		);
	});

	test('Support forward instability', async function () {
		// The user types the text as suggested and the provider reports a different suggestion.

		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);
				provider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 4) });
				context.keyboardType('foo');
				model.trigger(InlineCompletionTriggerKind.Explicit);
				await timeout(100);
				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,4)', text: 'foo', triggerKind: 1, }
				]);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['', 'foo[bar]']);

				provider.setReturnValue({ text: 'foobaz', range: new Range(1, 1, 1, 5) });
				context.keyboardType('b');
				assert.deepStrictEqual(context.currentPrettyViewState, 'foob[ar]');
				await timeout(100);
				// This behavior might change!
				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,5)', text: 'foob', triggerKind: 0, }
				]);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['foob[ar]', 'foob[az]']);
			}
		);
	});

	test('Support backward instability', async function () {
		// The user deletes text and the suggestion changes
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);

				context.keyboardType('fooba');

				provider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 6) });

				model.trigger(InlineCompletionTriggerKind.Explicit);
				await timeout(1000);
				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,6)', text: 'fooba', triggerKind: 1, }
				]);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['', 'fooba[r]']);

				provider.setReturnValue({ text: 'foobaz', range: new Range(1, 1, 1, 5) });
				context.leftDelete();
				await timeout(1000);
				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,5)', text: 'foob', triggerKind: 0, }
				]);
				assert.deepStrictEqual(context.getAndClearViewStates(), [
					'foob[ar]',
					'foob[az]'
				]);
			}
		);
	});

	test('No race conditions', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider, },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);
				context.keyboardType('h');
				provider.setReturnValue({ text: 'helloworld', range: new Range(1, 1, 1, 2) }, 1000);

				model.trigger(InlineCompletionTriggerKind.Explicit);

				await timeout(1030);
				context.keyboardType('ello');
				provider.setReturnValue({ text: 'helloworld', range: new Range(1, 1, 1, 6) }, 1000);

				// after 20ms: Inline completion provider answers back
				// after 50ms: Debounce is triggered
				await timeout(2000);

				assert.deepStrictEqual(context.getAndClearViewStates(), [
					'',
					'hello[world]',
				]);
			});
	});
});

async function withAsyncTestCodeEditorAndInlineCompletionsModel<T>(
	text: string,
	options: TestCodeEditorCreationOptions & { provider?: InlineCompletionsProvider, fakeClock?: boolean },
	callback: (args: { editor: ITestCodeEditor, editorViewModel: ViewModel, model: InlineCompletionsModel, context: GhostTextContext }) => Promise<T>
): Promise<T> {
	return await runWithFakedTimers({
		useFakeTimers: options.fakeClock,
	}, async () => {
		const disposableStore = new DisposableStore();

		try {
			if (options.provider) {
				const d = InlineCompletionsProviderRegistry.register({ pattern: '**' }, options.provider);
				disposableStore.add(d);
			}

			let result: T;
			await withAsyncTestCodeEditor(text, options, async (editor, editorViewModel, instantiationService) => {
				const cache = disposableStore.add(new SharedInlineCompletionCache());
				const model = instantiationService.createInstance(InlineCompletionsModel, editor, cache);
				const context = new GhostTextContext(model, editor);
				try {
					result = await callback({ editor, editorViewModel, model, context });
				} finally {
					context.dispose();
					model.dispose();
				}
			});

			if (options.provider instanceof MockInlineCompletionsProvider) {
				options.provider.assertNotCalledTwiceWithin50ms();
			}

			return result!;
		} finally {
			disposableStore.dispose();
		}
	});
}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { timeout } from 'vs/base/common/async';
import { CancellationToken } from 'vs/base/common/cancellation';
import { Disposable } from 'vs/base/common/lifecycle';
import { CoreEditingCommands } from 'vs/editor/browser/controller/coreCommands';
import { Position } from 'vs/editor/common/core/position';
import { ITextModel } from 'vs/editor/common/model';
import { InlineCompletionsProvider, InlineCompletion, InlineCompletionContext } from 'vs/editor/common/modes';
import { GhostTextWidgetModel } from 'vs/editor/contrib/inlineCompletions/ghostText';
import { ITestCodeEditor } from 'vs/editor/test/browser/testCodeEditor';

export class MockInlineCompletionsProvider implements InlineCompletionsProvider {
	private returnValue: InlineCompletion[] = [];
	private delayMs: number = 0;

	private callHistory = new Array<unknown>();
	private calledTwiceIn50Ms = false;

	public setReturnValue(value: InlineCompletion | undefined, delayMs: number = 0): void {
		this.returnValue = value ? [value] : [];
		this.delayMs = delayMs;
	}

	public setReturnValues(values: InlineCompletion[], delayMs: number = 0): void {
		this.returnValue = values;
		this.delayMs = delayMs;
	}

	public getAndClearCallHistory() {
		const history = [...this.callHistory];
		this.callHistory = [];
		return history;
	}

	public assertNotCalledTwiceWithin50ms() {
		if (this.calledTwiceIn50Ms) {
			throw new Error('provideInlineCompletions has been called at least twice within 50ms. This should not happen.');
		}
	}

	private lastTimeMs: number | undefined = undefined;

	async provideInlineCompletions(model: ITextModel, position: Position, context: InlineCompletionContext, token: CancellationToken) {
		const currentTimeMs = new Date().getTime();
		if (this.lastTimeMs && currentTimeMs - this.lastTimeMs < 50) {
			this.calledTwiceIn50Ms = true;
		}
		this.lastTimeMs = currentTimeMs;

		this.callHistory.push({
			position: position.toString(),
			triggerKind: context.triggerKind,
			text: model.getValue()
		});
		const result = new Array<InlineCompletion>();
		result.push(...this.returnValue);

		if (this.delayMs > 0) {
			await timeout(this.delayMs);
		}

		return { items: result };
	}
	freeInlineCompletions() { }
	handleItemDidShow() { }
}

export class GhostTextContext extends Disposable {
	public readonly prettyViewStates = new Array<string | undefined>();
	private _currentPrettyViewState: string | undefined;
	public get currentPrettyViewState() {
		return this._currentPrettyViewState;
	}

	constructor(private readonly model: GhostTextWidgetModel, private readonly editor: ITestCodeEditor) {
		super();

		this._register(
			model.onDidChange(() => {
				this.update();
			})
		);
		this.update();
	}

	private update(): void {
		const ghostText = this.model?.ghostText;
		let view: string | undefined;
		if (ghostText) {
			view = ghostText.render(this.editor.getValue(), true);
		} else {
			view = this.editor.getValue();
		}

		if (this._currentPrettyViewState !== view) {
			this.prettyViewStates.push(view);
		}
		this._currentPrettyViewState = view;
	}

	public getAndClearViewStates(): (string | undefined)[] {
		const arr = [...this.prettyViewStates];
		this.prettyViewStates.length = 0;
		return arr;
	}

	public keyboardType(text: string): void {
		this.editor.trigger('keyboard', 'type', { text });
	}

	public leftDelete(): void {
		CoreEditingCommands.DeleteLeft.runEditorCommand(null, this.editor, null);
	}
}

~~~

#### 4. view

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts",
 "start": 165,
 "end": 250
}
~~~

**Result 4**

~~~
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts, lines 165-250 of 579
165
166		public async hasMultipleInlineCompletions(): Promise<boolean> {
167			const result = await this.session?.hasMultipleInlineCompletions();
168			return result !== undefined ? result : false;
169		}
170	}
171
172	export class InlineCompletionsSession extends BaseGhostTextWidgetModel {
173		public readonly minReservedLineCount = 0;
174
175		private readonly updateOperation = this._register(new MutableDisposable<UpdateOperation>());
176
177		private readonly updateSoon = this._register(new RunOnceScheduler(() => {
178			let triggerKind = this.initialTriggerKind;
179			// All subsequent triggers are automatic.
180			this.initialTriggerKind = InlineCompletionTriggerKind.Automatic;
181			return this.update(triggerKind);
182		}, 50));
183
184		constructor(
185			editor: IActiveCodeEditor,
186			private readonly triggerPosition: Position,
187			private readonly shouldUpdate: () => boolean,
188			private readonly commandService: ICommandService,
189			private readonly cache: SharedInlineCompletionCache,
190			private initialTriggerKind: InlineCompletionTriggerKind
191		) {
192			super(editor);
193
194			let lastCompletionItem: InlineCompletion | undefined = undefined;
195			this._register(this.onDidChange(() => {
196				const currentCompletion = this.currentCompletion;
197				if (currentCompletion && currentCompletion.sourceInlineCompletion !== lastCompletionItem) {
198					lastCompletionItem = currentCompletion.sourceInlineCompletion;
199
200					const provider = currentCompletion.sourceProvider;
201					if (provider.handleItemDidShow) {
202						provider.handleItemDidShow(currentCompletion.sourceInlineCompletions, lastCompletionItem);
203					}
204				}
205			}));
206
207			this._register(this.editor.onDidChangeCursorPosition((e) => {
208				if (this.cache.value) {
209					this.onDidChangeEmitter.fire();
210				}
211			}));
212
213			this._register(this.editor.onDidChangeModelContent((e) => {
214				this.scheduleAutomaticUpdate();
215			}));
216
217			this._register(InlineCompletionsProviderRegistry.onDidChange(() => {
218				this.updateSoon.schedule();
219			}));
220
221			this.scheduleAutomaticUpdate();
222		}
223
224		//#region Selection
225
226		// We use a semantic id to track the selection even if the cache changes.
227		private currentlySelectedCompletionId: string | undefined = undefined;
228
229		private fixAndGetIndexOfCurrentSelection(): number {
230			if (!this.currentlySelectedCompletionId || !this.cache.value) {
231				return 0;
232			}
233			if (this.cache.value.completions.length === 0) {
234				// don't reset the selection in this case
235				return 0;
236			}
237
238			const idx = this.cache.value.completions.findIndex(v => v.semanticId === this.currentlySelectedCompletionId);
239			if (idx === -1) {
240				// Reset the selection so that the selection does not jump back when it appears again
241				this.currentlySelectedCompletionId = undefined;
242				return 0;
243			}
244			return idx;
245		}
246
247		private get currentCachedCompletion(): CachedInlineCompletion | undefined {
248			if (!this.cache.value) {
249				return undefined;
250			}
~~~

#### 5. bash

~~~
cat src/vs/editor/contrib/inlineCompletions/ghostTextModel.ts; cat src/vs/editor/contrib/inlineCompletions/suggestWidgetPreviewModel.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { Disposable, IReference, MutableDisposable } from 'vs/base/common/lifecycle';
import { IActiveCodeEditor } from 'vs/editor/browser/editorBrowser';
import { InlineCompletionsModel, LiveInlineCompletions, SynchronizedInlineCompletionsCache } from 'vs/editor/contrib/inlineCompletions/inlineCompletionsModel';
import { SuggestWidgetPreviewModel } from 'vs/editor/contrib/inlineCompletions/suggestWidgetPreviewModel';
import { ICommandService } from 'vs/platform/commands/common/commands';
import { Emitter } from 'vs/base/common/event';
import { Range } from 'vs/editor/common/core/range';
import { Position } from 'vs/editor/common/core/position';
import { createDisposableRef } from 'vs/editor/contrib/inlineCompletions/utils';
import { GhostTextWidgetModel, GhostText } from 'vs/editor/contrib/inlineCompletions/ghostText';
import { InlineCompletionTriggerKind } from 'vs/editor/common/modes';

export abstract class DelegatingModel extends Disposable implements GhostTextWidgetModel {
	private readonly onDidChangeEmitter = new Emitter<void>();
	public readonly onDidChange = this.onDidChangeEmitter.event;

	private hasCachedGhostText = false;
	private cachedGhostText: GhostText | undefined;

	private readonly currentModelRef = this._register(new MutableDisposable<IReference<GhostTextWidgetModel>>());
	protected get targetModel(): GhostTextWidgetModel | undefined {
		return this.currentModelRef.value?.object;
	}

	protected setTargetModel(model: GhostTextWidgetModel | undefined): void {
		if (this.currentModelRef.value?.object === model) {
			return;
		}
		this.currentModelRef.clear();
		this.currentModelRef.value = model ? createDisposableRef(model, model.onDidChange(() => {
			this.hasCachedGhostText = false;
			this.onDidChangeEmitter.fire();
		})) : undefined;

		this.hasCachedGhostText = false;
		this.onDidChangeEmitter.fire();
	}

	public get ghostText(): GhostText | undefined {
		if (!this.hasCachedGhostText) {
			this.cachedGhostText = this.currentModelRef.value?.object?.ghostText;
			this.hasCachedGhostText = true;
		}
		return this.cachedGhostText;
	}

	public setExpanded(expanded: boolean): void {
		this.targetModel?.setExpanded(expanded);
	}

	public get expanded(): boolean {
		return this.targetModel ? this.targetModel.expanded : false;
	}

	public get minReservedLineCount(): number {
		return this.targetModel ? this.targetModel.minReservedLineCount : 0;
	}
}

/**
 * A ghost text model that is both driven by inline completions and the suggest widget.
*/
export class GhostTextModel extends DelegatingModel implements GhostTextWidgetModel {
	public readonly sharedCache = this._register(new SharedInlineCompletionCache());
	public readonly suggestWidgetAdapterModel = this._register(new SuggestWidgetPreviewModel(this.editor, this.sharedCache));
	public readonly inlineCompletionsModel = this._register(new InlineCompletionsModel(this.editor, this.sharedCache, this.commandService));

	public get activeInlineCompletionsModel(): InlineCompletionsModel | undefined {
		if (this.targetModel === this.inlineCompletionsModel) {
			return this.inlineCompletionsModel;
		}
		return undefined;
	}

	constructor(
		private readonly editor: IActiveCodeEditor,
		@ICommandService private readonly commandService: ICommandService
	) {
		super();

		this._register(this.suggestWidgetAdapterModel.onDidChange(() => {
			this.updateModel();
		}));
		this.updateModel();
	}

	private updateModel(): void {
		this.setTargetModel(
			this.suggestWidgetAdapterModel.isActive
				? this.suggestWidgetAdapterModel
				: this.inlineCompletionsModel
		);
		this.inlineCompletionsModel.setActive(this.targetModel === this.inlineCompletionsModel);
	}

	public shouldShowHoverAt(hoverRange: Range): boolean {
		const ghostText = this.activeInlineCompletionsModel?.ghostText;
		if (ghostText) {
			return ghostText.parts.some(p => hoverRange.containsPosition(new Position(ghostText.lineNumber, p.column)));
		}
		return false;
	}

	public triggerInlineCompletion(): void {
		this.activeInlineCompletionsModel?.trigger(InlineCompletionTriggerKind.Explicit);
	}

	public commitInlineCompletion(): void {
		this.activeInlineCompletionsModel?.commitCurrentSuggestion();
	}

	public hideInlineCompletion(): void {
		this.activeInlineCompletionsModel?.hide();
	}

	public showNextInlineCompletion(): void {
		this.activeInlineCompletionsModel?.showNext();
	}

	public showPreviousInlineCompletion(): void {
		this.activeInlineCompletionsModel?.showPrevious();
	}

	public async hasMultipleInlineCompletions(): Promise<boolean> {
		const result = await this.activeInlineCompletionsModel?.hasMultipleInlineCompletions();
		return result !== undefined ? result : false;
	}
}

export class SharedInlineCompletionCache extends Disposable {
	private readonly onDidChangeEmitter = new Emitter<void>();
	public readonly onDidChange = this.onDidChangeEmitter.event;

	private readonly cache = this._register(new MutableDisposable<SynchronizedInlineCompletionsCache>());

	public get value(): SynchronizedInlineCompletionsCache | undefined {
		return this.cache.value;
	}

	public setValue(editor: IActiveCodeEditor,
		completionsSource: LiveInlineCompletions,
		triggerKind: InlineCompletionTriggerKind
	) {
		this.cache.value = new SynchronizedInlineCompletionsCache(
			editor,
			completionsSource,
			() => this.onDidChangeEmitter.fire(),
			triggerKind
		);
	}

	public clearAndLeak(): SynchronizedInlineCompletionsCache | undefined {
		return this.cache.clearAndLeak();
	}

	public clear() {
		this.cache.clear();
	}
}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { createCancelablePromise, RunOnceScheduler } from 'vs/base/common/async';
import { onUnexpectedError } from 'vs/base/common/errors';
import { MutableDisposable, toDisposable } from 'vs/base/common/lifecycle';
import { IActiveCodeEditor } from 'vs/editor/browser/editorBrowser';
import { EditorOption } from 'vs/editor/common/config/editorOptions';
import { Range } from 'vs/editor/common/core/range';
import { ITextModel } from 'vs/editor/common/model';
import { InlineCompletionTriggerKind, SelectedSuggestionInfo } from 'vs/editor/common/modes';
import { SharedInlineCompletionCache } from 'vs/editor/contrib/inlineCompletions/ghostTextModel';
import { BaseGhostTextWidgetModel, GhostText } from './ghostText';
import { provideInlineCompletions, UpdateOperation } from './inlineCompletionsModel';
import { inlineCompletionToGhostText, NormalizedInlineCompletion } from './inlineCompletionToGhostText';
import { SuggestWidgetInlineCompletionProvider } from './suggestWidgetInlineCompletionProvider';

export class SuggestWidgetPreviewModel extends BaseGhostTextWidgetModel {
	private readonly suggestionInlineCompletionSource = this._register(new SuggestWidgetInlineCompletionProvider(this.editor));
	private readonly updateOperation = this._register(new MutableDisposable<UpdateOperation>());
	private readonly updateCacheSoon = this._register(new RunOnceScheduler(() => this.updateCache(), 50));

	public override minReservedLineCount: number = 0;

	public get isActive(): boolean {
		return this.suggestionInlineCompletionSource.state !== undefined;
	}

	constructor(
		editor: IActiveCodeEditor,
		private readonly cache: SharedInlineCompletionCache,
	) {
		super(editor);

		this._register(this.suggestionInlineCompletionSource.onDidChange(() => {
			this.updateCacheSoon.schedule();

			const suggestWidgetState = this.suggestionInlineCompletionSource.state;
			if (!suggestWidgetState) {
				this.minReservedLineCount = 0;
			}

			const newGhostText = this.ghostText;
			if (newGhostText) {
				this.minReservedLineCount = Math.max(this.minReservedLineCount, sum(newGhostText.parts.map(p => p.lines.length - 1)));
			}

			if (this.minReservedLineCount >= 1 && this.isSuggestionPreviewEnabled()) {
				this.suggestionInlineCompletionSource.forceRenderingAbove();
			} else {
				this.suggestionInlineCompletionSource.stopForceRenderingAbove();
			}
			this.onDidChangeEmitter.fire();
		}));

		this._register(this.cache.onDidChange(() => {
			this.onDidChangeEmitter.fire();
		}));

		this._register(this.editor.onDidChangeCursorPosition((e) => {
			if (this.isSuggestionPreviewEnabled()) {
				this.minReservedLineCount = 0;
				this.updateCacheSoon.schedule();
				this.onDidChangeEmitter.fire();
			}
		}));

		this._register(toDisposable(() => this.suggestionInlineCompletionSource.stopForceRenderingAbove()));
	}

	private isSuggestionPreviewEnabled(): boolean {
		const suggestOptions = this.editor.getOption(EditorOption.suggest);
		return suggestOptions.preview;
	}

	private async updateCache() {
		const state = this.suggestionInlineCompletionSource.state;
		if (!state || !state.selectedItemAsInlineCompletion) {
			return;
		}

		const info: SelectedSuggestionInfo = {
			text: state.selectedItemAsInlineCompletion.text,
			range: state.selectedItemAsInlineCompletion.range,
		};

		const position = this.editor.getPosition();

		const promise = createCancelablePromise(async token => {
			let result;
			try {
				result = await provideInlineCompletions(position,
					this.editor.getModel(),
					{ triggerKind: InlineCompletionTriggerKind.Automatic, selectedSuggestionInfo: info },
					token
				);
			} catch (e) {
				onUnexpectedError(e);
				return;
			}
			if (token.isCancellationRequested) {
				return;
			}
			this.cache.setValue(
				this.editor,
				result,
				InlineCompletionTriggerKind.Automatic
			);
			this.onDidChangeEmitter.fire();
		});
		const operation = new UpdateOperation(promise, InlineCompletionTriggerKind.Automatic);
		this.updateOperation.value = operation;
		await promise;
		if (this.updateOperation.value === operation) {
			this.updateOperation.clear();
		}
	}

	public override get ghostText(): GhostText | undefined {
		const suggestWidgetState = this.suggestionInlineCompletionSource.state;

		const originalInlineCompletion = minimizeInlineCompletion(this.editor.getModel()!, suggestWidgetState?.selectedItemAsInlineCompletion);
		const augmentedCompletion = minimizeInlineCompletion(this.editor.getModel()!, this.cache.value?.completions[0]?.toLiveInlineCompletion());

		const finalCompletion =
			augmentedCompletion
				&& originalInlineCompletion
				&& augmentedCompletion.text.startsWith(originalInlineCompletion.text)
				&& augmentedCompletion.range.equalsRange(originalInlineCompletion.range)
				? augmentedCompletion : (originalInlineCompletion || augmentedCompletion);

		const inlineCompletionPreviewLength = originalInlineCompletion ? (finalCompletion?.text.length || 0) - (originalInlineCompletion.text.length) : 0;

		const toGhostText = (completion: NormalizedInlineCompletion | undefined): GhostText | undefined => {
			const mode = this.editor.getOptions().get(EditorOption.suggest).previewMode;
			return completion
				? (
					inlineCompletionToGhostText(completion, this.editor.getModel(), mode, this.editor.getPosition(), inlineCompletionPreviewLength) ||
					// Show an invisible ghost text to reserve space
					new GhostText(completion.range.endLineNumber, [], this.minReservedLineCount)
				)
				: undefined;
		};

		const newGhostText = toGhostText(finalCompletion);

		return this.isSuggestionPreviewEnabled()
			? newGhostText
			: undefined;
	}
}

function sum(arr: number[]): number {
	return arr.reduce((a, b) => a + b, 0);
}

function lengthOfLongestCommonPrefix(str1: string, str2: string): number {
	let i = 0;
	while (i < str1.length && i < str2.length && str1[i] === str2[i]) {
		i++;
	}
	return i;
}

function lengthOfLongestCommonSuffix(str1: string, str2: string): number {
	let i = 0;
	while (i < str1.length && i < str2.length && str1[str1.length - i - 1] === str2[str2.length - i - 1]) {
		i++;
	}
	return i;
}

export function minimizeInlineCompletion(model: ITextModel, inlineCompletion: NormalizedInlineCompletion | undefined): NormalizedInlineCompletion | undefined {
	if (!inlineCompletion) {
		return inlineCompletion;
	}
	const valueToReplace = model.getValueInRange(inlineCompletion.range);
	const commonPrefixLength = lengthOfLongestCommonPrefix(valueToReplace, inlineCompletion.text);
	const startOffset = model.getOffsetAt(inlineCompletion.range.getStartPosition()) + commonPrefixLength;
	const start = model.getPositionAt(startOffset);

	const remainingValueToReplace = valueToReplace.substr(commonPrefixLength);
	const commonSuffixLength = lengthOfLongestCommonSuffix(remainingValueToReplace, inlineCompletion.text);
	const end = model.getPositionAt(Math.max(startOffset, model.getOffsetAt(inlineCompletion.range.getEndPosition()) - commonSuffixLength));

	return {
		range: Range.fromPositions(start, end),
		text: inlineCompletion.text.substr(commonPrefixLength, inlineCompletion.text.length - commonPrefixLength - commonSuffixLength),
	};
}

~~~

#### 6. bash

~~~
cat src/vs/editor/contrib/inlineCompletions/ghostText.ts src/vs/editor/contrib/inlineCompletions/inlineCompletionToGhostText.ts; cat src/vs/editor/contrib/inlineCompletions/suggestWidgetInlineCompletionProvider.ts
~~~

**Result 6**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { Emitter, Event } from 'vs/base/common/event';
import { Disposable } from 'vs/base/common/lifecycle';
import { IActiveCodeEditor } from 'vs/editor/browser/editorBrowser';
import { EditorOption } from 'vs/editor/common/config/editorOptions';
import { Position } from 'vs/editor/common/core/position';
import { Range, IRange } from 'vs/editor/common/core/range';

export class GhostText {
	public static equals(a: GhostText | undefined, b: GhostText | undefined): boolean {
		return a === b || (!!a && !!b && a.equals(b));
	}

	constructor(
		public readonly lineNumber: number,
		public readonly parts: GhostTextPart[],
		public readonly additionalReservedLineCount: number = 0
	) {
	}

	equals(other: GhostText): boolean {
		return this.lineNumber === other.lineNumber &&
			this.parts.length === other.parts.length &&
			this.parts.every((part, index) => part.equals(other.parts[index]));
	}

	render(documentText: string, debug: boolean = false): string {
		const l = this.lineNumber;
		return applyEdits(documentText,
			[
				...this.parts.map(p => ({
					range: { startLineNumber: l, endLineNumber: l, startColumn: p.column, endColumn: p.column },
					text: debug ? `[${p.lines.join('\n')}]` : p.lines.join('\n')
				})),
			]
		);
	}

	renderForScreenReader(lineText: string): string {
		if (this.parts.length === 0) {
			return '';
		}
		const lastPart = this.parts[this.parts.length - 1];

		const cappedLineText = lineText.substr(0, lastPart.column - 1);
		const text = applyEdits(cappedLineText,
			this.parts.map(p => ({
				range: { startLineNumber: 1, endLineNumber: 1, startColumn: p.column, endColumn: p.column },
				text: p.lines.join('\n')
			}))
		);

		return text.substring(this.parts[0].column - 1);
	}
}

class PositionOffsetTransformer {
	private readonly lineStartOffsetByLineIdx: number[];

	constructor(text: string) {
		this.lineStartOffsetByLineIdx = [];
		this.lineStartOffsetByLineIdx.push(0);
		for (let i = 0; i < text.length; i++) {
			if (text.charAt(i) === '\n') {
				this.lineStartOffsetByLineIdx.push(i + 1);
			}
		}
	}

	getOffset(position: Position): number {
		return this.lineStartOffsetByLineIdx[position.lineNumber - 1] + position.column - 1;
	}
}

function applyEdits(text: string, edits: { range: IRange, text: string }[]): string {
	const transformer = new PositionOffsetTransformer(text);
	const offsetEdits = edits.map(e => {
		const range = Range.lift(e.range);
		return ({
			startOffset: transformer.getOffset(range.getStartPosition()),
			endOffset: transformer.getOffset(range.getEndPosition()),
			text: e.text
		});
	});

	offsetEdits.sort((a, b) => b.startOffset - a.startOffset);

	for (const edit of offsetEdits) {
		text = text.substring(0, edit.startOffset) + edit.text + text.substring(edit.endOffset);
	}

	return text;
}

export class GhostTextPart {
	constructor(
		readonly column: number,
		readonly lines: readonly string[],
		/**
		 * Indicates if this part is a preview of an inline suggestion when a suggestion is previewed.
		*/
		readonly preview: boolean,
	) {
	}

	equals(other: GhostTextPart): boolean {
		return this.column === other.column &&
			this.lines.length === other.lines.length &&
			this.lines.every((line, index) => line === other.lines[index]);
	}
}


export interface GhostTextWidgetModel {
	readonly onDidChange: Event<void>;
	readonly ghostText: GhostText | undefined;

	setExpanded(expanded: boolean): void;
	readonly expanded: boolean;

	readonly minReservedLineCount: number;
}

export abstract class BaseGhostTextWidgetModel extends Disposable implements GhostTextWidgetModel {
	public abstract readonly ghostText: GhostText | undefined;

	private _expanded: boolean | undefined = undefined;

	protected readonly onDidChangeEmitter = new Emitter<void>();
	public readonly onDidChange = this.onDidChangeEmitter.event;

	public abstract readonly minReservedLineCount: number;

	public get expanded() {
		if (this._expanded === undefined) {
			// TODO this should use a global hidden setting.
			// See https://github.com/microsoft/vscode/issues/125037.
			return true;
		}
		return this._expanded;
	}

	constructor(protected readonly editor: IActiveCodeEditor) {
		super();

		this._register(editor.onDidChangeConfiguration((e) => {
			if (e.hasChanged(EditorOption.suggest) && this._expanded === undefined) {
				this.onDidChangeEmitter.fire();
			}
		}));
	}

	public setExpanded(expanded: boolean): void {
		this._expanded = true;
		this.onDidChangeEmitter.fire();
	}
}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as strings from 'vs/base/common/strings';
import { Position } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import { ITextModel } from 'vs/editor/common/model';
import { InlineCompletion } from 'vs/editor/common/modes';
import { IDiffChange, LcsDiff } from 'vs/base/common/diff/diff';
import { GhostText, GhostTextPart } from 'vs/editor/contrib/inlineCompletions/ghostText';


export interface NormalizedInlineCompletion extends InlineCompletion {
	range: Range;
}

export function inlineCompletionToGhostText(
	inlineCompletion: NormalizedInlineCompletion,
	textModel: ITextModel,
	mode: 'prefix' | 'subword' | 'subwordSmart',
	cursorPosition?: Position,
	previewSuffixLength = 0
): GhostText | undefined {
	if (inlineCompletion.range.startLineNumber !== inl
...[539 characters omitted]...
 'prefix') {
		const filteredChanges = changes.filter(c => c.originalLength === 0);
		if (filteredChanges.length > 1 || filteredChanges.length === 1 && filteredChanges[0].originalStart !== valueToBeReplaced.length) {
			// Prefixes only have a single change.
			return undefined;
		}
	}

	for (const c of changes) {
		const insertColumn = inlineCompletion.range.startColumn + c.originalStart + c.originalLength;

		if (mode === 'subwordSmart' && cursorPosition && cursorPosition.lineNumber === inlineCompletion.range.startLineNumber && insertColumn < cursorPosition.column) {
			// No ghost text before cursor
			return undefined;
		}

		if (c.originalLength > 0) {
			const originalText = valueToBeReplaced.substr(c.originalStart, c.originalLength);
			const firstNonWsCol = textModel.getLineFirstNonWhitespaceColumn(lineNumber);
			if (!(/^(\t| )*$/.test(originalText) && (firstNonWsCol === 0 || insertColumn <= firstNonWsCol))) {
				return undefined;
			}
		}

		if (c.modifiedLength === 0) {
			continue;
		}

		const modifiedEnd = c.modifiedStart + c.modifiedLength;
		const nonPreviewTextEnd = Math.max(c.modifiedStart, Math.min(modifiedEnd, previewStartInModified));
		const nonPreviewText = inlineCompletion.text.substring(c.modifiedStart, nonPreviewTextEnd);
		const italicText = inlineCompletion.text.substring(nonPreviewTextEnd, Math.max(c.modifiedStart, modifiedEnd));

		if (nonPreviewText.length > 0) {
			const lines = strings.splitLines(nonPreviewText);
			parts.push(new GhostTextPart(insertColumn, lines, false));
		}
		if (italicText.length > 0) {
			const lines = strings.splitLines(italicText);
			parts.push(new GhostTextPart(insertColumn, lines, true));
		}
	}

	return new GhostText(lineNumber, parts, 0);
}

let lastRequest: { originalValue: string; newValue: string; changes: readonly IDiffChange[]; } | undefined = undefined;
function cachingDiff(originalValue: string, newValue: string): readonly IDiffChange[] {
	if (lastRequest?.originalValue === originalValue && lastRequest?.newValue === newValue) {
		return lastRequest?.changes;
	} else {
		const changes = smartDiff(originalValue, newValue);
		lastRequest = {
			originalValue,
			newValue,
			changes
		};
		return changes;
	}
}

/**
 * When matching `if ()` with `if (f() = 1) { g(); }`,
 * align it like this:        `if (       )`
 * Not like this:			  `if (  )`
 * Also not like this:		  `if (             )`.
 *
 * The parenthesis are preprocessed to ensure that they match correctly.
 */
function smartDiff(originalValue: string, newValue: string): readonly IDiffChange[] {
	function getMaxCharCode(val: string): number {
		let maxCharCode = 0;
		for (let i = 0, len = val.length; i < len; i++) {
			const charCode = val.charCodeAt(i);
			if (charCode > maxCharCode) {
				maxCharCode = charCode;
			}
		}
		return maxCharCode;
	}

	const maxCharCode = Math.max(getMaxCharCode(originalValue), getMaxCharCode(newValue));
	function getUniqueCharCode(id: number): number {
		if (id < 0) {
			throw new Error('unexpected');
		}
		return maxCharCode + id + 1;
	}

	function getElements(source: string): Int32Array {
		let level = 0;
		let group = 0;
		const characters = new Int32Array(source.length);
		for (let i = 0, len = source.length; i < len; i++) {
			const id = group * 100 + level;

			// TODO support more brackets
			if (source[i] === '(') {
				characters[i] = getUniqueCharCode(2 * id);
				level++;
			} else if (source[i] === ')') {
				characters[i] = getUniqueCharCode(2 * id + 1);
				if (level === 1) {
					group++;
				}
				level = Math.max(level - 1, 0);
			} else {
				characters[i] = source.charCodeAt(i);
			}
		}
		return characters;
	}

	const elements1 = getElements(originalValue);
	const elements2 = getElements(newValue);

	return new LcsDiff({ getElements: () => elements1 }, { getElements: () => elements2 }).ComputeDiff(false).changes;
}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { RunOnceScheduler } from 'vs/base/common/async';
import { Emitter, Event } from 'vs/base/common/event';
import { Disposable } from 'vs/base/common/lifecycle';
import { IActiveCodeEditor } from 'vs/editor/browser/editorBrowser';
import { Position } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import { CompletionItemInsertTextRule } from 'vs/editor/common/modes';
import { SnippetParser } from 'vs/editor/contrib/snippet/snippetParser';
import { SnippetSession } from 'vs/editor/contrib/snippet/snippetSession';
import { SuggestController } from 'vs/editor/contrib/suggest/suggestController';
import { ISelectedSuggestion } from 'vs/editor/contrib/suggest/suggestWidget';
import { NormalizedInlineCompletion } from './inlineCompletionToGhostText';

export interface SuggestWidgetState {
	/**
	 * Represents the currently selected item in the suggest widget as inline completion, if possible.
	*/
	selectedItemAsInlineCompletion: NormalizedInlineCompletion | undefined;
}

export class SuggestWidgetInlineCompletionProvider extends Disposable {
	private isSuggestWidgetVisible: boolean = false;
	private isShiftKeyPressed = false;
	private _isActive = false;
	private _currentInlineCompletion: NormalizedInlineCompletion | undefined = undefined;
	private readonly onDidChangeEmitter = new Emitter<void>();

	public readonly onDidChange = this.onDidChangeEmitter.event;

	// This delay fixes a suggest widget issue when typing "." immediately restarts the suggestion session.
	private readonly setInactiveDelayed = this._register(new RunOnceScheduler(() => {
		if (!this.isSuggestWidgetVisible) {
			if (this._isActive) {
				this._isActive = false;
				this.onDidChangeEmitter.fire();
			}
		}
	}, 100));

	/**
	 * Returns undefined if the suggest widget is not active.
	*/
	get state(): SuggestWidgetState | undefined {
		if (!this._isActive) {
			return undefined;
		}
		return { selectedItemAsInlineCompletion: this._currentInlineCompletion };
	}

	constructor(private readonly editor: IActiveCodeEditor) {
		super();

		// See the command acceptAlternativeSelectedSuggestion that is bound to shift+tab
		this._register(editor.onKeyDown(e => {
			if (e.shiftKey && !this.isShiftKeyPressed) {
				this.isShiftKeyPressed = true;
				this.update(this._isActive);
			}
		}));
		this._register(editor.onKeyUp(e => {
			if (e.shiftKey && this.isShiftKeyPressed) {
				this.isShiftKeyPressed = false;
				this.update(this._isActive);
			}
		}));

		const suggestController = SuggestController.get(this.editor);
		if (suggestController) {
			let isBoundToSuggestWidget = false;
			const bindToSuggestWidget = () => {
				if (isBoundToSuggestWidget) {
					return;
				}
				isBoundToSuggestWidget = true;

				this._register(suggestController.widget.value.onDidShow(() => {
					this.isSuggestWidgetVisible = true;
					this.update(true);
				}));
				this._register(suggestController.widget.value.onDidHide(() => {
					this.isSuggestWidgetVisible = false;
					this.setInactiveDelayed.schedule();
					this.update(this._isActive);
				}));
				this._register(suggestController.widget.value.onDidFocus(() => {
					this.isSuggestWidgetVisible = true;
					this.update(true);
				}));
			};

			this._register(Event.once(suggestController.model.onDidTrigger)(e => {
				bindToSuggestWidget();
			}));
		}
		this.update(this._isActive);
	}

	private update(newActive: boolean): void {
		const newInlineCompletion = this.getInlineCompletion();
		let shouldFire = false;
		if (this._currentInlineCompletion !== newInlineCompletion) {
			this._currentInlineCompletion = newInlineCompletion;
			shouldFire = true;
		}
		if (this._isActive !== newActive) {
			this._isActive = newActive;
			shouldFire = true;
		}
		if (shouldFire) {
			this.onDidChangeEmitter.fire();
		}
	}

	private getInlineCompletion(): NormalizedInlineCompletion | undefined {
		const suggestController = SuggestController.get(this.editor);
		if (!suggestController) {
			return undefined;
		}
		if (!this.isSuggestWidgetVisible) {
			return undefined;
		}
		const focusedItem = suggestController.widget.value.getFocusedItem();
		if (!focusedItem) {
			return undefined;
		}

		// TODO: item.isResolved
		return suggestionToInlineCompletion(
			suggestController,
			this.editor.getPosition(),
			focusedItem,
			this.isShiftKeyPressed
		);
	}

	public stopForceRenderingAbove(): void {
		const suggestController = SuggestController.get(this.editor);
		if (suggestController) {
			suggestController.stopForceRenderingAbove();
		}
	}

	public forceRenderingAbove(): void {
		const suggestController = SuggestController.get(this.editor);
		if (suggestController) {
			suggestController.forceRenderingAbove();
		}
	}
}

function suggestionToInlineCompletion(suggestController: SuggestController, position: Position, suggestion: ISelectedSuggestion, toggleMode: boolean): NormalizedInlineCompletion {
	const item = suggestion.item;

	if (Array.isArray(item.completion.additionalTextEdits) && item.completion.additionalTextEdits.length > 0) {
		// cannot represent additional text edits
		return {
			text: '',
			range: Range.fromPositions(position, position),
		};
	}

	let { insertText } = item.completion;
	if (item.completion.insertTextRules! & CompletionItemInsertTextRule.InsertAsSnippet) {
		const snippet = new SnippetParser().parse(insertText);
		const model = suggestController.editor.getModel()!;
		SnippetSession.adjustWhitespace(
			model, position, snippet,
			true,
			true
		);
		insertText = snippet.toString();
	}

	const info = suggestController.getOverwriteInfo(item, toggleMode);
	return {
		text: insertText,
		range: Range.fromPositions(
			position.delta(0, -info.overwriteBefore),
			position.delta(0, Math.max(info.overwriteAfter, 0))
		),
	};
}

~~~

#### 7. bash

~~~
sed -n 125,300p src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts; ls test/unit test/unit/*; grep -n '"scripts"' -A45 package.json; cat test/unit/README.md; ls ~/.cache/ms-playwright; which chromium google-chrome
~~~

**Result 7**

~~~
exit code 1, 0.3s

	test('Ghost text is shown automatically when configured', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider, inlineSuggest: { enabled: true } },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);
				context.keyboardType('foo');

				provider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 4) });
				await timeout(1000);

				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,4)', text: 'foo', triggerKind: 0, }
				]);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['', 'foo[bar]']);
			}
		);
	});

	test('Ghost text is updated automatically', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);

				provider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 4) });
				context.keyboardType('foo');
				model.trigger(InlineCompletionTriggerKind.Explicit);
				await timeout(1000);

				provider.setReturnValue({ text: 'foobizz', range: new Range(1, 1, 1, 6) });
				context.keyboardType('b');
				context.keyboardType('i');
				await timeout(1000);

				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,4)', text: 'foo', triggerKind: 1, },
					{ position: '(1,6)', text: 'foobi', triggerKind: 0, }
				]);
				assert.deepStrictEqual(
					context.getAndClearViewStates(),
					['', 'foo[bar]', 'foob[ar]', 'foobi', 'foobi[zz]']
				);
			}
		);
	});

	test('Unindent whitespace', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);

				context.keyboardType('  ');
				provider.setReturnValue({ text: 'foo', range: new Range(1, 2, 1, 3) });
				model.trigger(InlineCompletionTriggerKind.Explicit);
				await timeout(1000);

				assert.deepStrictEqual(context.getAndClearViewStates(), ['', '  [foo]']);

				model.commitCurrentSuggestion();

				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,3)', text: '  ', triggerKind: 1, },
				]);

				assert.deepStrictEqual(context.getAndClearViewStates(), [' foo']);
			}
		);
	});

	test('Unindent tab', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);

				context.keyboardType('\t\t');
				provider.setReturnValue({ text: 'foo', range: new Range(1, 2, 1, 3) });
				model.trigger(InlineCompletionTriggerKind.Explicit);
				await timeout(1000);

				assert.deepStrictEqual(context.getAndClearViewStates(), ['', '\t\t[foo]']);

				model.commitCurrentSuggestion();

				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,3)', text: '\t\t', triggerKind: 1, },
				]);

				assert.deepStrictEqual(context.getAndClearViewStates(), ['\tfoo']);
			}
		);
	});

	test('No unindent after indentation', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);

				context.keyboardType('buzz  ');
				provider.setReturnValue({ text: 'foo', range: new Range(1, 6, 1, 7) });
				model.trigger(InlineCompletionTriggerKind.Explicit);
				await timeout(1000);

				assert.deepStrictEqual(context.getAndClearViewStates(), ['', 'buzz  ']);

				model.commitCurrentSuggestion();

				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,7)', text: 'buzz  ', triggerKind: 1, },
				]);

				assert.deepStrictEqual(context.getAndClearViewStates(), []);
			}
		);
	});

	test('Next/previous', async function () {
		const provider = new MockInlineCompletionsProvider();
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider },
			async ({ editor, editorViewModel, model, context }) => {
				model.setActive(true);

				context.keyboardType('foo');
				provider.setReturnValue({ text: 'foobar1', range: new Range(1, 1, 1, 4) });
				model.trigger(InlineCompletionTriggerKind.Automatic);
				await timeout(1000);

				assert.deepStrictEqual(
					context.getAndClearViewStates(),
					['', 'foo[bar1]']
				);

				provider.setReturnValues([
					{ text: 'foobar1', range: new Range(1, 1, 1, 4) },
					{ text: 'foobizz2', range: new Range(1, 1, 1, 4) },
					{ text: 'foobuzz3', range: new Range(1, 1, 1, 4) }
				]);

				model.showNext();
				await timeout(1000);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['foo[bizz2]']);

				model.showNext();
				await timeout(1000);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['foo[buzz3]']);

				model.showNext();
				await timeout(1000);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['foo[bar1]']);

				model.showPrevious();
				await timeout(1000);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['foo[buzz3]']);

				model.showPrevious();
				await timeout(1000);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['foo[bizz2]']);

				model.showPrevious();
				await timeout(1000);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['foo[bar1]']);

				assert.deepStrictEqual(provider.getAndClearCallHistory(), [
					{ position: '(1,4)', text: 'foo', triggerKind: 0, },
					{ position: '(1,4)', text: 'foo', triggerKind: 1, },
				]);
			}
test/unit/README.md
test/unit/assert.js
test/unit/coverage.js
test/unit/fullJsonStreamReporter.js
test/unit/reporter.js

test/unit:
README.md
assert.js
browser
coverage.js
electron
fullJsonStreamReporter.js
node
reporter.js

test/unit/browser:
index.js
renderer.html

test/unit/electron:
index.js
renderer.html
renderer.js

test/unit/node:
all.js
browser.js
css.mock.js
index.html
11:  "scripts": {
12-    "test": "mocha",
13-    "test-browser": "node test/unit/browser/index.js",
14-    "preinstall": "node build/npm/preinstall.js",
15-    "postinstall": "node build/npm/postinstall.js",
16-    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
17-    "watch": "npm-run-all -lp watch-client watch-extensions",
18-    "watchd": "deemon yarn watch",
19-    "watch-webd": "deemon yarn watch-web",
20-    "kill-watchd": "deemon --kill yarn watch",
21-    "kill-watch-webd": "deemon --kill yarn watch-web",
22-    "restart-watchd": "deemon --restart yarn watch",
23-    "restart-watch-webd": "deemon --restart yarn watch-web",
24-    "watch-client": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-client",
25-    "watch-clientd": "deemon yarn watch-client",
26-    "kill-watch-clientd": "deemon --kill yarn watch-client",
27-    "watch-extensions": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-extensions watch-extension-media",
28-    "watch-extensionsd": "deemon yarn watch-extensions",
29-    "kill-watch-extensionsd": "deemon --kill yarn watch-extensions",
30-    "mocha": "mocha test/unit/node/all.js --delay",
31-    "precommit": "node build/hygiene.js",
32-    "gulp": "node --max_old_space_size=8192 ./node_modules/gulp/bin/gulp.js",
33-    "electron": "node build/lib/electron",
34-    "7z": "7z",
35-    "update-grammars": "node build/npm/update-all-grammars.js",
36-    "update-localization-extension": "node build/npm/update-localization-extension.js",
37-    "smoketest": "cd test/smoke && yarn compile && node test/index.js",
38-    "smoketest-no-compile": "cd test/smoke && node test/index.js",
39-    "download-builtin-extensions": "node build/lib/builtInExtensions.js",
40-    "download-builtin-extensions-cg": "node build/lib/builtInExtensionsCG.js",
41-    "monaco-compile-check": "tsc -p src/tsconfig.monaco.json --noEmit",
42-    "tsec-compile-check": "node node_modules/tsec/bin/tsec -p src/tsconfig.tsec.json",
43-    "vscode-dts-compile-check": "node node_modules/tsec/bin/tsec -p src/tsconfig.vscode-dts.json && node node_modules/tsec/bin/tsec -p src/tsconfig.vscode-proposed-dts.json",
44-    "valid-layers-check": "node build/lib/layersChecker.js",
45-    "update-distro": "node build/npm/update-distro.js",
46-    "web": "node resources/web/code-web.js",
47-    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
48-    "watch-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-web",
49-    "eslint": "node build/eslint",
50-    "playwright-install": "node build/azure-pipelines/common/installPlaywright.js",
51-    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
52-    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
53-    "minify-vscode": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode",
54-    "minify-vscode-reh": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode-reh",
55-    "minify-vscode-reh-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js minify-vscode-reh-web",
56-    "hygiene": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js hygiene",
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
chromium-888113
ffmpeg-1005
firefox-1271
webkit-1492

~~~

**Solver note**

~~~
The completions cache is shared and outlives the session, so moving to another line shows stale completions. I'm checking the lifecycle semantics, cursor commands and test runner before writing tests.


~~~

#### 8. bash

~~~
grep -n "class MutableDisposable" -A55 src/vs/base/common/lifecycle.ts; grep -rn "hide()\|hideInlineCompletion\|completionSession" src/vs/editor/contrib/inlineCompletions/*.ts src/vs/workbench --include=*.ts | grep -i "inline\|ghost" | head -20; grep -n "CursorDown\b\|CursorUp\b\|CursorLeft\b" src/vs/editor/browser/controller/coreCommands.ts
~~~

**Result 8**

~~~
exit code 0, 0.7s
265:export class MutableDisposable<T extends IDisposable> implements IDisposable {
266-	private _value?: T;
267-	private _isDisposed = false;
268-
269-	constructor() {
270-		trackDisposable(this);
271-	}
272-
273-	get value(): T | undefined {
274-		return this._isDisposed ? undefined : this._value;
275-	}
276-
277-	set value(value: T | undefined) {
278-		if (this._isDisposed || value === this._value) {
279-			return;
280-		}
281-
282-		this._value?.dispose();
283-		if (value) {
284-			setParentOfDisposable(value, this);
285-		}
286-		this._value = value;
287-	}
288-
289-	clear() {
290-		this.value = undefined;
291-	}
292-
293-	dispose(): void {
294-		this._isDisposed = true;
295-		markAsDisposed(this);
296-		this._value?.dispose();
297-		this._value = undefined;
298-	}
299-
300-	/**
301-	 * Clears the value, but does not dispose it.
302-	 * The old value is returned.
303-	*/
304-	clearAndLeak(): T | undefined {
305-		const oldValue = this._value;
306-		this._value = undefined;
307-		if (oldValue) {
308-			setParentOfDisposable(oldValue, null);
309-		}
310-		return oldValue;
311-	}
312-}
313-
314-export class RefCountedDisposable {
315-
316-	private _counter: number = 1;
317-
318-	constructor(
319-		private readonly _disposable: IDisposable,
320-	) { }
src/vs/editor/contrib/inlineCompletions/ghostTextController.ts:93:	public hide(): void {
src/vs/editor/contrib/inlineCompletions/ghostTextController.ts:94:		this.activeModel?.hideInlineCompletion();
src/vs/editor/contrib/inlineCompletions/ghostTextController.ts:199:		x.hide();
src/vs/editor/contrib/inlineCompletions/ghostTextModel.ts:117:	public hideInlineCompletion(): void {
src/vs/editor/contrib/inlineCompletions/ghostTextModel.ts:118:		this.activeInlineCompletionsModel?.hide();
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:30:	public readonly completionSession = this._register(new MutableDisposable<InlineCompletionsSession>());
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:64:				this.hide();
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:75:			this.hide();
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:87:		return this.completionSession.value;
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:127:		if (this.completionSession.value) {
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:129:				void this.completionSession.value.ensureUpdateWithExplicitContext();
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:133:		this.completionSession.value = new InlineCompletionsSession(
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:141:		this.completionSession.value.takeOwnership(
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:142:			this.completionSession.value.onDidChange(() => {
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:148:	public hide(): void {
src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts:149:		this.completionSession.clear();
615:	export const CursorLeft: CoreEditorCommand = registerEditorCommand(new CursorMoveBasedCommand({
681:	export const CursorUp: CoreEditorCommand = registerEditorCommand(new CursorMoveBasedCommand({
749:	export const CursorDown: CoreEditorCommand = registerEditorCommand(new CursorMoveBasedCommand({

~~~

#### 9. bash

~~~
cat test/unit/node/all.js | head -120; grep -n "^/\?out" .gitignore; cat src/tsconfig.json; which electron xvfb-run; ls .build 2>/dev/null; grep -n "argv\|option" test/unit/browser/index.js | head -30; nproc; node -v
~~~

**Result 9**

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
8:/out*/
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
/usr/bin/xvfb-run
29:	.describe('reporter-options', 'the mocha reporter options').string('reporter-options').default('reporter-options', '')
34:const argv = optimist.argv;
36:if (argv.help) {
42:	if (argv.tfs) {
48:						testsuitesTitle: `${argv.tfs} ${process.platform}`,
49:						mochaFile: process.env.BUILD_ARTIFACTSTAGINGDIRECTORY ? path.join(process.env.BUILD_ARTIFACTSTAGINGDIRECTORY, `test-results/${process.platform}-${process.arch}-${browserType}-${argv.tfs.toLowerCase().replace(/[^\w]/g, '-')}-results.xml`) : undefined
55:		return (_, runner) => applyReporter(runner, argv);
59:const outdir = argv.build ? 'out-build' : 'out';
72:	if (argv.run) {
75:		promise = Promise.resolve(ensureIsArray(argv.run).map(file => {
84:		const pattern = argv.run || defaultGlob
127:	const browser = await playwright[browserType].launch({ headless: !Boolean(argv.debug), devtools: Boolean(argv.debug) });
131:	if (argv.build) {
166:			grep: argv.grep,
234:	const browserTypes = Array.isArray(argv.browser)
235:		? argv.browser : [argv.browser];
6
v14.21.3

~~~

#### 10. bash

~~~
cat src/vs/editor/contrib/inlineCompletions/test/suggestWidgetModel.test.ts; tail -45 src/vs/editor/contrib/inlineCompletions/test/utils.ts | head -5; git log --oneline -6 -- src/vs/editor/contrib/inlineCompletions/test
~~~

**Result 10**

~~~
exit code 0, 0.6s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { minimizeInlineCompletion, SuggestWidgetPreviewModel } from 'vs/editor/contrib/inlineCompletions/suggestWidgetPreviewModel';
import { SuggestController } from 'vs/editor/contrib/suggest/suggestController';
import { SnippetController2 } from 'vs/editor/contrib/snippet/snippetController2';
import { ServiceCollection } from 'vs/platform/instantiation/common/serviceCollection';
import { NullTelemetryService } from 'vs/platform/telemetry/common/telemetryUtils';
import { ILogService, NullLogService } from 'vs/platform/log/common/log';
import { InMemoryStorageService, IStorageService } from 'vs/platform/storage/common/storage';
import { MockKeybindingService } from 'vs/platform/keybinding/test/common/mockKeybindingService';
import { mock } from 'vs/base/test/common/mock';
import { IEditorWorkerService } from 'vs/editor/common/services/editorWorkerService';
import { ISuggestMemoryService } from 'vs/editor/contrib/suggest/suggestMemory';
import { IMenuService, IMenu } from 'vs/platform/actions/common/actions';
import { IKeybindingService } from 'vs/platform/keybinding/common/keybinding';
import { ITelemetryService } from 'vs/platform/telemetry/common/telemetry';
import { timeout } from 'vs/base/common/async';
import { DisposableStore } from 'vs/base/common/lifecycle';
import { CompletionItemKind, CompletionItemProvider, CompletionProviderRegistry } from 'vs/editor/common/modes';
import { ViewModel } from 'vs/editor/common/viewModel/viewModelImpl';
import { TestCodeEditorCreationOptions, ITestCodeEditor, withAsyncTestCodeEditor } from 'vs/editor/test/browser/testCodeEditor';
import { Event } from 'vs/base/common/event';
import assert = require('assert');
import { GhostTextContext } from 'vs/editor/contrib/inlineCompletions/test/utils';
import { Range } from 'vs/editor/common/core/range';
import { runWithFakedTimers } from 'vs/base/test/common/timeTravelScheduler';
import { SharedInlineCompletionCache } from 'vs/editor/contrib/inlineCompletions/ghostTextModel';
import { createTextModel } from 'vs/editor/test/common/editorTestUtils';

suite('Suggest Widget Model', () => {
	test('Active', async () => {
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider, },
			async ({ editor, editorViewModel, context, model }) => {
				let last: boolean | undefined = undefined;
				const history = new Array<boolean>();
				model.onDidChange(() => {
					if (last !== model.isActive) {
						last = model.isActive;
						history.push(last);
					}
				});

				context.keyboardType('h');
				const suggestController = (editor.getContribution(SuggestController.ID) as SuggestController);
				suggestController.triggerSuggest();
				await timeout(1000);
				assert.deepStrictEqual(history.splice(0), [true]);

				context.keyboardType('.');
				await timeout(1000);

				// No flicker here
				assert.deepStrictEqual(history.splice(0), []);
				suggestController.cancelSuggestWidget();
				await timeout(1000);

				assert.deepStrictEqual(history.splice(0), [false]);
			}
		);
	});

	test('Ghost Text', async () => {
		await withAsyncTestCodeEditorAndInlineCompletionsModel('',
			{ fakeClock: true, provider, suggest: { preview: true } },
			async ({ editor, editorViewModel, context, model }) => {
				context.keyboardType('h');
				const suggestController = (editor.getContribution(SuggestController.ID) as SuggestController);
				suggestController.triggerSuggest();
				await timeout(1000);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['', 'h', 'h[ello]']);

				context.keyboardType('.');
				await timeout(1000);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['hello', 'hello.', 'hello.[hello]']);

				suggestController.cancelSuggestWidget();

				await timeout(1000);
				assert.deepStrictEqual(context.getAndClearViewStates(), ['hello.']);
			}
		);
	});

	test('minimizeInlineCompletion', async () => {
		const model = createTextModel('fun');
		const result = minimizeInlineCompletion(model, { range: new Range(1, 1, 1, 4), text: 'function' })!;

		assert.deepStrictEqual({
			range: result.range.toString(),
			text: result.text
		}, {
			range: '[1,4 -> 1,4]',
			text: 'ction'
		});
	});
});

const provider: CompletionItemProvider = {
	triggerCharacters: ['.'],
	async provideCompletionItems(model, pos) {
		const word = model.getWordAtPosition(pos);
		const range = word
			? { startLineNumber: 1, startColumn: word.startColumn, endLineNumber: 1, endColumn: word.endColumn }
			: Range.fromPositions(pos);

		return {
			suggestions: [{
				insertText: 'hello',
				kind: CompletionItemKind.Text,
				label: 'hello',
				range,
				commitCharacters: ['.'],
			}]
		};
	},
};

async function withAsyncTestCodeEditorAndInlineCompletionsModel(
	text: string,
	options: TestCodeEditorCreationOptions & { provider?: CompletionItemProvider, fakeClock?: boolean, serviceCollection?: never },
	callback: (args: { editor: ITestCodeEditor, editorViewModel: ViewModel, model: SuggestWidgetPreviewModel, context: GhostTextContext }) => Promise<void>
): Promise<void> {
	await runWithFakedTimers({ useFakeTimers: options.fakeClock }, async () => {
		const disposableStore = new DisposableStore();

		try {
			const serviceCollection = new ServiceCollection(
				[ITelemetryService, NullTelemetryService],
				[ILogService, new NullLogService()],
				[IStorageService, new InMemoryStorageService()],
				[IKeybindingService, new MockKeybindingService()],
				[IEditorWorkerService, new class extends mock<IEditorWorkerService>() {
					override computeWordRanges() {
						return Promise.resolve({});
					}
				}],
				[ISuggestMemoryService, new class extends mock<ISuggestMemoryService>() {
					override memorize(): void { }
					override select(): number { return 0; }
				}],
				[IMenuService, new class extends mock<IMenuService>() {
					override createMenu() {
						return new class extends mock<IMenu>() {
							override onDidChange = Event.None;
							override dispose() { }
						};
					}
				}]
			);

			if (options.provider) {
				const d = CompletionProviderRegistry.register({ pattern: '**' }, options.provider);
				disposableStore.add(d);
			}

			await withAsyncTestCodeEditor(text, { ...options, serviceCollection }, async (editor, editorViewModel, instantiationService) => {
				editor.registerAndInstantiateContribution(SnippetController2.ID, SnippetController2);
				editor.registerAndInstantiateContribution(SuggestController.ID, SuggestController);
				const cache = disposableStore.add(new SharedInlineCompletionCache());
				const model = instantiationService.createInstance(SuggestWidgetPreviewModel, editor, cache);
				const context = new GhostTextContext(model, editor);
				await callback({ editor, editorViewModel, model, context });
				model.dispose();
			});
		} finally {
			disposableStore.dispose();
		}
	});
}
	private _currentPrettyViewState: string | undefined;
	public get currentPrettyViewState() {
		return this._currentPrettyViewState;
	}

1876faf1ad7 Fixes #131942 by not counting characters that are both part of the prefix and the suffix twice.
b8862697781 Fix issue where `_recvAckCheck` could trigger a timeout by looking at messages which were sent during reconnection and would have a `writtenTime` equal to 0.
d9d9a6d72e6 Merge pull request #131621 from microsoft/hediet/improves-disposable-tests
6f9be5c34d9 Dispose schedulerProcessor even if fn throws.
9db92f11e99 Fixes #131508.
f55f681b973 Fixes test.

~~~

**Assistant**

~~~
Now the tests, first the cursor helpers and then the cases.
~~~

#### 11. edit

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/test/utils.ts",
 "old": "\tpublic leftDelete(): void {",
 "new": "\tpublic cursorUp(): void {\n\t\tCoreNavigationCommands.CursorUp.runEditorCommand(null, this.editor, null);\n\t}\n\n\tpublic cursorDown(): void {\n\t\tCoreNavigationCommands.CursorDown.runEditorCommand(null, this.editor, null);\n\t}\n\n\tpublic cursorLeft(): void {\n\t\tCoreNavigationCommands.CursorLeft.runEditorCommand(null, this.editor, null);\n\t}\n\n\tpublic leftDelete(): void {"
}
~~~

**Result 11**

~~~
Edited src/vs/editor/contrib/inlineCompletions/test/utils.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/test/utils.ts",
 "old": "import { CoreEditingCommands } from",
 "new": "import { CoreEditingCommands, CoreNavigationCommands } from"
}
~~~

**Result 12**

~~~
Edited src/vs/editor/contrib/inlineCompletions/test/utils.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts",
 "old": "\t\t\t\t\t'hello[world]',\n\t\t\t\t]);\n\t\t\t});\n\t});\n});\n",
 "new": "\t\t\t\t\t'hello[world]',\n\t\t\t\t]);\n\t\t\t});\n\t});\n\n\tsuite('Do not reuse cache from previous session (#132516)', () => {\n\t\ttest('Cursor moves down', async function () {\n\t\t\tconst provider = new MockInlineCompletionsProvider();\n\t\t\tawait withAsyncTestCodeEditorAndInlineCompletionsModel('thisVariable = \\nthatVariable = ',\n\t\t\t\t{ fakeClock: true, provider, inlineSuggest: { enabled: true } },\n\t\t\t\tasync ({ editor, model, context }) => {\n\t\t\t\t\tmodel.setActive(true);\n\t\t\t\t\teditor.setPosition({ lineNumber: 1, column: 16 });\n\n\t\t\t\t\tprovider.setReturnValue({ text: '1', range: new Range(1, 16, 1, 16) }, 500);\n\t\t\t\t\tcontext.leftDelete();\n\t\t\t\t\tcontext.keyboardType(' ');\n\t\t\t\t\tawait timeout(1000);\n\t\t\t\t\tassert.deepStrictEqual(context.getAndClearViewStates(), [\n\t\t\t\t\t\t'thisVariable = \\nthatVariable = ',\n\t\t\t\t\t\t'thisVariable = [1]\\nthatVariable = ',\n\t\t\t\t\t]);\n\n\t\t\t\t\tprovider.setReturnValue({ text: '2', range: new Range(2, 16, 2, 16) }, 500);\n\t\t\t\t\tcontext.cursorDown();\n\t\t\t\t\tassert.deepStrictEqual(context.getAndClearViewStates(), ['thisVariable = \\nthatVariable = ']);\n\n\t\t\t\t\tcontext.leftDelete();\n\t\t\t\t\tcontext.keyboardType(' ');\n\t\t\t\t\tawait timeout(10);\n\t\t\t\t\t// The new session is active, but the provider did not answer yet.\n\t\t\t\t\tcontext.leftDelete();\n\t\t\t\t\tcontext.keyboardType(' ');\n\t\t\t\t\tawait timeout(1000);\n\n\t\t\t\t\tassert.deepStrictEqual(provider.getAndClearCallHistory(), [\n\t\t\t\t\t\t{ position: '(1,16)', text: 'thisVariable = \\nthatVariable = ', triggerKind: 0 },\n\t\t\t\t\t\t{ position: '(2,16)', text: 'thisVariable = \\nthatVariable = ', triggerKind: 0 },\n\t\t\t\t\t]);\n\t\t\t\t\tassert.deepStrictEqual(context.getAndClearViewStates(), ['thisVariable = \\nthatVariable = [2]']);\n\t\t\t\t}\n\t\t\t);\n\t\t});\n\n\t\ttest('Cursor moves up, explicit trigger', async function () {\n\t\t\tconst provider = new MockInlineCompletionsProvider();\n\t\t\tawait withAsyncTestCodeEditorAndInlineCompletionsModel('foo\\nfoo',\n\t\t\t\t{ fakeClock: true, provider },\n\t\t\t\tasync ({ editor, model, context }) => {\n\t\t\t\t\tmodel.setActive(true);\n\t\t\t\t\teditor.setPosition({ lineNumber: 2, column: 4 });\n\n\t\t\t\t\tprovider.setReturnValue({ text: 'foobar', range: new Range(2, 1, 2, 4) });\n\t\t\t\t\tmodel.trigger(InlineCompletionTriggerKind.Explicit);\n\t\t\t\t\tawait timeout(1000);\n\t\t\t\t\tassert.deepStrictEqual(context.getAndClearViewStates(), ['foo\\nfoo', 'foo\\nfoo[bar]']);\n\n\t\t\t\t\tprovider.setReturnValue(undefined);\n\t\t\t\t\tcontext.cursorUp();\n\t\t\t\t\tmodel.trigger(InlineCompletionTriggerKind.Explicit);\n\t\t\t\t\tcontext.cursorLeft();\n\t\t\t\t\tawait timeout(1000);\n\t\t\t\t\tassert.deepStrictEqual(context.getAndClearViewStates(), ['foo\\nfoo']);\n\t\t\t\t}\n\t\t\t);\n\t\t});\n\n\t\ttest('Suggestion is hidden on the same line', async function () {\n\t\t\tconst provider = new MockInlineCompletionsProvider();\n\t\t\tawait withAsyncTestCodeEditorAndInlineCompletionsModel('',\n\t\t\t\t{ fakeClock: true, provider },\n\t\t\t\tasync ({ model, context }) => {\n\t\t\t\t\tmodel.setActive(true);\n\t\t\t\t\tcontext.keyboardType('foo');\n\t\t\t\t\tprovider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 4) });\n\t\t\t\t\tmodel.trigger(InlineCompletionTriggerKind.Explicit);\n\t\t\t\t\tawait timeout(1000);\n\t\t\t\t\tmodel.hide();\n\t\t\t\t\tassert.deepStrictEqual(context.getAndClearViewStates(), ['', 'foo[bar]', 'foo']);\n\n\t\t\t\t\tprovider.setReturnValue({ text: 'foobaz', range: new Range(1, 1, 1, 5) });\n\t\t\t\t\tmodel.trigger(InlineCompletionTriggerKind.Explicit);\n\t\t\t\t\tcontext.keyboardType('b');\n\t\t\t\t\tawait timeout(1000);\n\t\t\t\t\tassert.deepStrictEqual(context.getAndClearViewStates(), ['foob[az]']);\n\t\t\t\t}\n\t\t\t);\n\t\t});\n\n\t\ttest('Cache was filled by the suggest widget', async function () {\n\t\t\tconst provider = new MockInlineCompletionsProvider();\n\t\t\tawait withAsyncTestCodeEditorAndInlineCompletionsModel('foo\\n',\n\t\t\t\t{ fakeClock: true, provider },\n\t\t\t\tasync ({ editor, model, context, cache }) => {\n\t\t\t\t\tprovider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 4) });\n\t\t\t\t\tcache.setValue(\n\t\t\t\t\t\teditor,\n\t\t\t\t\t\tawait provideInlineCompletions(new Position(1, 4), editor.getModel()!, { triggerKind: InlineCompletionTriggerKind.Automatic, selectedSuggestionInfo: undefined }),\n\t\t\t\t\t\tInlineCompletionTriggerKind.Automatic\n\t\t\t\t\t);\n\t\t\t\t\tawait timeout(1000);\n\n\t\t\t\t\tmodel.setActive(true);\n\t\t\t\t\tprovider.setReturnValue(undefined);\n\t\t\t\t\teditor.setPosition({ lineNumber: 2, column: 1 });\n\t\t\t\t\tmodel.trigger(InlineCompletionTriggerKind.Automatic);\n\t\t\t\t\tcontext.keyboardType('b');\n\t\t\t\t\tcontext.keyboardType('a');\n\t\t\t\t\tawait timeout(1000);\n\t\t\t\t\tassert.ok(!context.getAndClearViewStates().some(s => s!.includes('[')));\n\t\t\t\t}\n\t\t\t);\n\t\t});\n\n\t\ttest('Cache of an active suggest widget is kept', async function () {\n\t\t\tconst provider = new MockInlineCompletionsProvider();\n\t\t\tawait withAsyncTestCodeEditorAndInlineCompletionsModel('foo',\n\t\t\t\t{ fakeClock: true, provider },\n\t\t\t\tasync ({ editor, model, cache }) => {\n\t\t\t\t\tprovider.setReturnValue({ text: 'foobar', range: new Range(1, 1, 1, 4) });\n\t\t\t\t\tcache.setValue(\n\t\t\t\t\t\teditor,\n\t\t\t\t\t\tawait provideInlineCompletions(new Position(1, 4), editor.getModel()!, { triggerKind: InlineCompletionTriggerKind.Automatic, selectedSuggestionInfo: undefined }),\n\t\t\t\t\t\tInlineCompletionTriggerKind.Automatic\n\t\t\t\t\t);\n\n\t\t\t\t\tmodel.setActive(false);\n\t\t\t\t\tmodel.trigger(InlineCompletionTriggerKind.Automatic);\n\t\t\t\t\tawait timeout(1000);\n\t\t\t\t\tassert.strictEqual(cache.value?.completions.length, 1);\n\t\t\t\t}\n\t\t\t);\n\t\t});\n\t});\n});\n"
}
~~~

**Result 13**

~~~
Edited src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts",
 "old": "model: InlineCompletionsModel, context: GhostTextContext }) => Promise<T>",
 "new": "model: InlineCompletionsModel, context: GhostTextContext, cache: SharedInlineCompletionCache }) => Promise<T>"
}
~~~

**Result 14**

~~~
Edited src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts",
 "old": "callback({ editor, editorViewModel, model, context });",
 "new": "callback({ editor, editorViewModel, model, context, cache });"
}
~~~

**Result 15**

~~~
Edited src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts",
 "old": "import { InlineCompletionsModel } from",
 "new": "import { InlineCompletionsModel, provideInlineCompletions } from"
}
~~~

**Result 16**

~~~
Edited src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts",
 "old": "import { Range } from 'vs/editor/common/core/range';",
 "new": "import { Position } from 'vs/editor/common/core/position';\nimport { Range } from 'vs/editor/common/core/range';"
}
~~~

**Result 17**

~~~
Edited src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cat gulpfile.js build/gulpfile.js 2>/dev/null | head -60; (time node --max_old_space_size=8000 ./node_modules/gulp/bin/gulp.js compile-client) 2>&1 | tail -30; git status --short",
 "timeout_s": 1500
}
~~~

**Result 18**

~~~
exit code 0, 332.4s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

require('./build/gulpfile');
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

'use strict';

// Increase max listeners for event emitters
require('events').EventEmitter.defaultMaxListeners = 100;

const gulp = require('gulp');
const util = require('./lib/util');
const task = require('./lib/task');
const compilation = require('./lib/compilation');
const { monacoTypecheckTask/* , monacoTypecheckWatchTask */ } = require('./gulpfile.editor');
const { compileExtensionsTask, watchExtensionsTask, compileExtensionMediaTask } = require('./gulpfile.extensions');

// Fast compile for development time
const compileClientTask = task.define('compile-client', task.series(util.rimraf('out'), util.buildWebNodePaths('out'), compilation.compileTask('src', 'out', false)));
gulp.task(compileClientTask);

const watchClientTask = task.define('watch-client', task.series(util.rimraf('out'), util.buildWebNodePaths('out'), compilation.watchTask('out', false)));
gulp.task(watchClientTask);

// All
const compileTask = task.define('compile', task.parallel(monacoTypecheckTask, compileClientTask, compileExtensionsTask, compileExtensionMediaTask));
gulp.task(compileTask);

gulp.task(task.define('watch', task.parallel(/* monacoTypecheckWatchTask, */ watchClientTask, watchExtensionsTask)));

// Default
gulp.task('default', compileTask);

process.on('unhandledRejection', (reason, p) => {
	console.log('Unhandled Rejection at: Promise', p, 'reason:', reason);
	process.exit(1);
});

// Load all the gulpfiles only if running tasks other than the editor tasks
require('glob').sync('gulpfile.*.js', { cwd: __dirname })
	.forEach(f => require(`./${f}`));
{"type":"warning","data":"You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries."}
{"type":"warning","data":"You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries."}
{"type":"warning","data":"You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries."}
{"type":"warning","data":"You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries."}
{"type":"warning","data":"You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries."}
{"type":"warning","data":"You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries."}
{"type":"warning","data":"You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries."}
{"type":"warning","data":"You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries."}
[01:25:53] Using gulpfile /testbed/gulpfile.js
[01:25:53] Starting 'compile-client'...
[01:25:53] Starting clean-out ...
[01:25:53] Finished clean-out after 13 ms
[01:25:53] Starting build-web-node-paths ...
No entry point for jschardet assuming dist/jschardet.min.js
[01:25:53] Finished build-web-node-paths after 25 ms
[01:25:53] Starting compile-client ...
[01:26:04] Starting compilation...
[01:30:50] Finished compilation with 0 errors after 285892 ms
[01:30:50] Finished compile-client after 296538 ms
[01:30:50] Finished 'compile-client' after 4.93 min

real	5m31.560s
user	6m34.890s
sys	0m20.452s
 M src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts
 M src/vs/editor/contrib/inlineCompletions/test/utils.ts

~~~

**Assistant**

~~~
It compiles with no errors. Next, the baseline run before the fix:
~~~

#### 19. bash

~~~
{
 "command": "node test/unit/browser/index.js --browser chromium --run src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts 2>&1 | tail -150",
 "timeout_s": 300
}
~~~

**Result 19**

~~~
exit code 0, 6.5s


  Inline Completions - /CHROMIUM/
    ✓ Does not trigger automatically if disabled (48ms)
    ✓ Ghost text is shown after trigger
    ✓ Ghost text is shown automatically when configured
    ✓ Ghost text is updated automatically (49ms)
    ✓ Unindent whitespace
    ✓ Unindent tab
    ✓ No unindent after indentation
    ✓ Next/previous (50ms)
    ✓ Calling the provider is debounced (44ms)
    ✓ Backspace is debounced (68ms)
    ✓ Forward stability (50ms)
    ✓ Support forward instability
    ✓ Support backward instability
    ✓ No race conditions (48ms)
    inlineCompletionToGhostText - /CHROMIUM/
      ✓ Basic
      ✓ Empty ghost text
      ✓ Whitespace (indentation)
      ✓ Whitespace (outside of indentation)
      ✓ Unsupported cases
      ✓ Multi Part Diffing
      ✓ Multi Part Diffing 1
    Do not reuse cache from previous session (#132516) - /CHROMIUM/
      1) Cursor moves down
      2) Cursor moves up, explicit trigger
      3) Suggestion is hidden on the same line
      4) Cache was filled by the suggest widget
      ✓ Cache of an active suggest widget is kept


  22 passing (771ms)
  4 failing

  1) Inline Completions
       Do not reuse cache from previous session (#132516)
         Cursor moves down:

      AssertionError: ["thisVariable = [1]\nthatVariable =","thisVariable = [1]\nthatVariable = ","thisVariable = \nthatVariable = [2]"] deepStrictEqual ["thisVariable = \nthatVariable = [2]"]
      + expected - actual

       [
      -  "thisVariable = [1]\nthatVariable ="
      -  "thisVariable = [1]\nthatVariable = "
         "thisVariable = \nthatVariable = [2]"
       ]

      at file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:371:28
      at async file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:453:34
      at async withAsyncTestCodeEditor (file:///testbed/out/vs/editor/test/browser/testCodeEditor.js:90:9)
      at async file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:448:17
      at async runWithFakedTimers (file:///testbed/out/vs/base/test/common/timeTravelScheduler.js:176:22)
      at async withAsyncTestCodeEditorAndInlineCompletionsModel (file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:438:16)
      at async Context.<anonymous> (file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:346:17)

  2) Inline Completions
       Do not reuse cache from previous session (#132516)
         Cursor moves up, explicit trigger:

      AssertionError: ["foo\nfoo","foo\nfoo[bar]","foo\nfoo"] deepStrictEqual ["foo\nfoo"]
      + expected - actual

       [
         "foo\nfoo"
      -  "foo\nfoo[bar]"
      -  "foo\nfoo"
       ]

      at file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:388:28
      at async file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:453:34
      at async withAsyncTestCodeEditor (file:///testbed/out/vs/editor/test/browser/testCodeEditor.js:90:9)
      at async file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:448:17
      at async runWithFakedTimers (file:///testbed/out/vs/base/test/common/timeTravelScheduler.js:176:22)
      at async withAsyncTestCodeEditorAndInlineCompletionsModel (file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:438:16)
      at async Context.<anonymous> (file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:376:17)

  3) Inline Completions
       Do not reuse cache from previous session (#132516)
         Suggestion is hidden on the same line:

      AssertionError: ["foob[ar]","foob[az]"] deepStrictEqual ["foob[az]"]
      + expected - actual

       [
      -  "foob[ar]"
         "foob[az]"
       ]

      at file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:405:28
      at async file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:453:34
      at async withAsyncTestCodeEditor (file:///testbed/out/vs/editor/test/browser/testCodeEditor.js:90:9)
      at async file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:448:17
      at async runWithFakedTimers (file:///testbed/out/vs/base/test/common/timeTravelScheduler.js:176:22)
      at async withAsyncTestCodeEditorAndInlineCompletionsModel (file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:438:16)
      at async Context.<anonymous> (file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:393:17)

  4) Inline Completions
       Do not reuse cache from previous session (#132516)
         Cache was filled by the suggest widget:

      AssertionError: false == true
      + expected - actual

      -false
      +true

      at file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:421:28
      at async file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:453:34
      at async withAsyncTestCodeEditor (file:///testbed/out/vs/editor/test/browser/testCodeEditor.js:90:9)
      at async file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:448:17
      at async runWithFakedTimers (file:///testbed/out/vs/base/test/common/timeTravelScheduler.js:176:22)
      at async withAsyncTestCodeEditorAndInlineCompletionsModel (file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:438:16)
      at async Context.<anonymous> (file:///testbed/out/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.js:410:17)



to DEBUG, open CHROMIUM and navigate to file:///testbed/test/unit/browser/renderer.html?m=vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test&m=vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test&m=vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test&m=vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test

~~~

**Solver note**

~~~
The tests reproduce the reported bug, where `[1]` reappears on line 2, and a leftover suggest-widget cache causes the fourth failure too. I'm having the session own the cached completions, clearing leftovers at start and on exit.


~~~

#### 20. edit

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts",
 "old": "\t\tsuper(editor);\n\n\t\tlet lastCompletionItem",
 "new": "\t\tsuper(editor);\n\n\t\t// The cache is shared and outlives this session. Completions must not leak from one session into another,\n\t\t// otherwise they would show up at a previous cursor location.\n\t\tif (this.shouldUpdate()) {\n\t\t\t// Otherwise, the suggest widget is active and currently uses the cache.\n\t\t\tthis.cache.clear();\n\t\t}\n\t\tthis._register(toDisposable(() => {\n\t\t\tthis.cache.clear();\n\t\t}));\n\n\t\tlet lastCompletionItem"
}
~~~

**Result 20**

~~~
Edited src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cat > /tmp/t.js <<'E'\nconst ts=require('/testbed/node_modules/typescript'),fs=require('fs');\nconst f='vs/editor/contrib/inlineCompletions/inlineCompletionsModel';\nconst o=ts.transpileModule(fs.readFileSync('/testbed/src/'+f+'.ts','utf8'),{compilerOptions:{module:'amd',target:'es2020',experimentalDecorators:true}});\nfs.writeFileSync('/testbed/out/'+f+'.js',o.outputText);\nE\nnode /tmp/t.js\nfor b in chromium webkit; do for t in inlineCompletionsProvider suggestWidgetModel; do node test/unit/browser/index.js --browser $b --run src/vs/editor/contrib/inlineCompletions/test/$t.test.ts 2>&1 | grep -v \"^to DEBUG\" | tail -70; done; done\n(time node --max_old_space_size=8000 node_modules/typescript/bin/tsc -p src/tsconfig.json --noEmit) 2>&1 | tail\nnode build/eslint src/vs/editor/contrib/inlineCompletions 2>&1 | tail -5; node_modules/.bin/eslint --ext .ts src/vs/editor/contrib/inlineCompletions | tail",
 "timeout_s": 1200
}
~~~

**Result 21**

~~~
exit code 0, 314.8s


  Inline Completions - /CHROMIUM/
    ✓ Does not trigger automatically if disabled (62ms)
    ✓ Ghost text is shown after trigger
    ✓ Ghost text is shown automatically when configured (114ms)
    ✓ Ghost text is updated automatically (92ms)
    ✓ Unindent whitespace (41ms)
    ✓ Unindent tab
    ✓ No unindent after indentation
    ✓ Next/previous (55ms)
    ✓ Calling the provider is debounced (52ms)
    ✓ Backspace is debounced (73ms)
    ✓ Forward stability (56ms)
    ✓ Support forward instability (45ms)
    ✓ Support backward instability
    ✓ No race conditions (60ms)
    inlineCompletionToGhostText - /CHROMIUM/
      ✓ Basic
      ✓ Empty ghost text
      ✓ Whitespace (indentation)
      ✓ Whitespace (outside of indentation)
      ✓ Unsupported cases
      ✓ Multi Part Diffing
      ✓ Multi Part Diffing 1
    Do not reuse cache from previous session (#132516) - /CHROMIUM/
      ✓ Cursor moves down (99ms)
      ✓ Cursor moves up, explicit trigger
      ✓ Suggestion is hidden on the same line (44ms)
      ✓ Cache was filled by the suggest widget
      ✓ Cache of an active suggest widget is kept


  26 passing (1s)



  Suggest Widget Model - /CHROMIUM/
    ✓ Active (751ms)
    ✓ Ghost Text (189ms)
    ✓ minimizeInlineCompletion


  3 passing (495ms)

browserType.launch: Host system is missing dependencies!

  Install missing packages with:
      sudo apt-get install gstreamer1.0-libav

  Missing libraries we didn't find packages for:
      libEGL.so.1
      libnotify.so.4
      libvpx.so.6
      libopus.so.0
      libicui18n.so.66
      libicuuc.so.66
      libwoff2dec.so.1.0.2
      libharfbuzz-icu.so.0
      libgstapp-1.0.so.0
      libgstbase-1.0.so.0
      libgstreamer-1.0.so.0
      libgstpbutils-1.0.so.0
      libgstaudio-1.0.so.0
      libgsttag-1.0.so.0
      libgstvideo-1.0.so.0
      libgstgl-1.0.so.0
      libgstcodecparsers-1.0.so.0
      libgstfft-1.0.so.0
      libjpeg.so.8
      libenchant.so.1
      libhyphen.so.0
      libGLESv2.so.2

Error
    at Object.captureStackTrace (/testbed/node_modules/playwright/lib/utils/stackTrace.js:51:19)
    at Connection.sendMessageToServer (/testbed/node_modules/playwright/lib/client/connection.js:73:48)
    at Proxy.<anonymous> (/testbed/node_modules/playwright/lib/client/channelOwner.js:64:61)
    at /testbed/node_modules/playwright/lib/client/browserType.js:59:67
    at BrowserType._wrapApiCall (/testbed/node_modules/playwright/lib/client/channelOwner.js:77:34)
    at BrowserType.launch (/testbed/node_modules/playwright/lib/client/browserType.js:50:21)
    at runTestsInBrowser (/testbed/test/unit/browser/index.js:127:48)
    at /testbed/test/unit/browser/index.js:239:17
    at Array.map (<anonymous>)
    at /testbed/test/unit/browser/index.js:237:32
browserType.launch: Host system is missing dependencies!

  Install missing packages with:
      sudo apt-get install gstreamer1.0-libav

  Missing libraries we didn't find packages for:
      libEGL.so.1
      libnotify.so.4
      libvpx.so.6
      libopus.so.0
      libicui18n.so.66
      libicuuc.so.66
      libwoff2dec.so.1.0.2
      libharfbuzz-icu.so.0
      libgstapp-1.0.so.0
      libgstbase-1.0.so.0
      libgstreamer-1.0.so.0
      libgstpbutils-1.0.so.0
      libgstaudio-1.0.so.0
      libgsttag-1.0.so.0
      libgstvideo-1.0.so.0
      libgstgl-1.0.so.0
      libgstcodecparsers-1.0.so.0
      libgstfft-1.0.so.0
      libjpeg.so.8
      libenchant.so.1
      libhyphen.so.0
      libGLESv2.so.2

Error
    at Object.captureStackTrace (/testbed/node_modules/playwright/lib/utils/stackTrace.js:51:19)
    at Connection.sendMessageToServer (/testbed/node_modules/playwright/lib/client/connection.js:73:48)
    at Proxy.<anonymous> (/testbed/node_modules/playwright/lib/client/channelOwner.js:64:61)
    at /testbed/node_modules/playwright/lib/client/browserType.js:59:67
    at BrowserType._wrapApiCall (/testbed/node_modules/playwright/lib/client/channelOwner.js:77:34)
    at BrowserType.launch (/testbed/node_modules/playwright/lib/client/browserType.js:50:21)
    at runTestsInBrowser (/testbed/test/unit/browser/index.js:127:48)
    at /testbed/test/unit/browser/index.js:239:17
    at Array.map (<anonymous>)
    at /testbed/test/unit/browser/index.js:237:32

real	1m59.469s
user	2m16.851s
sys	0m4.397s
  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-no-unexternalized-strings' was not found    code-no-unexternalized-strings
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering
  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns

✖ 98 problems (98 errors, 0 warnings)


~~~

#### 22. edit

~~~
{
 "path": "src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts",
 "old": "\t\tif (this.shouldUpdate()) {\n\t\t\t// Otherwise, the suggest widget is active and currently uses the cache.\n\t\t\tthis.cache.clear();\n\t\t}",
 "new": "\t\t// If this session must not update, the suggest widget is active and currently uses the cache, so it is kept.\n\t\tif (this.shouldUpdate()) {\n\t\t\tthis.cache.clear();\n\t\t}"
}
~~~

#### 23. bash

~~~
rm -rf out /tmp/t.js; git status --short; git diff src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts
~~~

**Result 22**

~~~
Edited src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts (1 replacement(s)).
~~~

**Result 23**

~~~
exit code 0, 1.6s
 M src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts
 M src/vs/editor/contrib/inlineCompletions/test/inlineCompletionsProvider.test.ts
 M src/vs/editor/contrib/inlineCompletions/test/utils.ts
diff --git a/src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts b/src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts
index cdccdbda1be..34b3d5bc3ea 100644
--- a/src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts
+++ b/src/vs/editor/contrib/inlineCompletions/inlineCompletionsModel.ts
@@ -191,6 +191,16 @@ export class InlineCompletionsSession extends BaseGhostTextWidgetModel {
    ) {
        super(editor);

+		// The cache is shared and outlives this session. Completions must not leak from one session into another,
+		// otherwise they would show up at a previous cursor location.
+		// If this session must not update, the suggest widget is active and currently uses the cache, so it is kept.
+		if (this.shouldUpdate()) {
+			this.cache.clear();
+		}
+		this._register(toDisposable(() => {
+			this.cache.clear();
+		}));
+
        let lastCompletionItem: InlineCompletion | undefined = undefined;
        this._register(this.onDidChange(() => {
            const currentCompletion = this.currentCompletion;

~~~

**Assistant**

~~~
An inline suggestion from the previous cursor line no longer flashes up again when you start typing on another line. All tests in both inline-completions test files pass in Chromium, and the TypeScript check of `src` is clean. WebKit can't start in this container because system libraries are missing, so I only tested in Chromium.

**Cause:** moving the cursor to another line ended the inline-suggestion session, but its completions stayed in a cache shared with the suggest widget. The next session showed those old completions at their old position until the provider answered. That is why it was flaky and depended on latency.

**Fix** (in `inlineCompletionsModel.ts`): each session now owns what is in the cache.
- **When a session ends**, it clears the cache. This covers moving to another line and hiding the suggestion.
- **When a session starts**, it drops anything left over, such as completions the suggest widget fetched earlier. If the suggest widget is open at that moment, its cached completions are kept.

One behaviour to know about: if you dismiss a suggestion and keep typing on the same line, the old one no longer comes back while the provider is working.

**Tests:** I added five cases to `inlineCompletionsProvider.test.ts`, plus cursor-movement helpers in the test `utils.ts`:
- the issue's exact steps
- moving up with an explicit trigger
- hiding on the same line
- leftovers from the suggest widget
- keeping the cache while the suggest widget is open

The first four failed before the fix, with the first showing line 1's suggestion again as reported. The last one passed before and after, confirming that behaviour is unchanged.

No public types or `.d.ts` files needed to change.
~~~

Session completed.
