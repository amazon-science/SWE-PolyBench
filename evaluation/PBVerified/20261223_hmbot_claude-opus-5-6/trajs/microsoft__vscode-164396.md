# microsoft__vscode-164396

Local evaluation result: resolved.

Submitted patch SHA-256: `e0d6a0e75b7d10c96ef9a1a46896266643061c3cfbbac8295c622516af796e31`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "emanticTokens" src --include=*.ts | head -60; f=$(find src -name "*emanticTokens.ts" -path "*contrib*"); echo "$f"; find src -name "*emanticTokens*.test.ts"
~~~

#### 2. bash

~~~
cd /testbed; cat $(find src/vs/editor -name "documentSemanticTokens.ts" -o -name viewportSemanticTokens.ts)
~~~

#### 3. bash

~~~
cd /testbed; cat $(find src/vs/editor -name "documentSemanticTokens.test.ts" -o -name "getSemanticTokens.test.ts"); grep -n '"test\|"compile\|"watch' package.json; ls out 2>/dev/null | head; ls test/unit scripts
~~~

**Result 1**

~~~
exit code 0, 2.5s
f5fdf679b8d Re-use disposable store while rendering scm lists (#163479)
7318c909963 Checkout specific branch during clone operation (#163705)
0492b9237f0 Fixes #158207 (#164388)
src/vs/editor/standalone/browser/standaloneLanguages.ts
src/vs/editor/common/services/semanticTokensProviderStyling.ts
src/vs/editor/common/services/languageFeaturesService.ts
src/vs/editor/common/services/getSemanticTokens.ts
src/vs/editor/common/services/modelService.ts
src/vs/editor/common/services/languageFeatures.ts
src/vs/editor/common/services/semanticTokensDto.ts
src/vs/editor/common/services/model.ts
src/vs/editor/common/textModelEvents.ts
src/vs/editor/common/model/tokenizationTextModelPart.ts
src/vs/editor/common/tokenizationTextModelPart.ts
src/vs/editor/common/languages.ts
src/vs/editor/contrib/viewportSemanticTokens/browser/viewportSemanticTokens.ts
src/vs/editor/editor.all.ts
src/vs/editor/test/common/services/semanticTokensDto.test.ts
src/vs/editor/test/common/services/modelService.test.ts
src/vs/editor/test/common/services/getSemanticTokens.test.ts
src/vs/editor/test/common/services/semanticTokensProviderStyling.test.ts
src/vs/editor/test/common/model/tokensStore.test.ts
src/vs/monaco.d.ts
src/vs/base/test/common/filters.test.ts
src/vs/workbench/api/browser/mainThreadLanguageFeatures.ts
src/vs/workbench/api/common/extHostTypes.ts
src/vs/workbench/api/common/extHost.api.impl.ts
src/vs/workbench/api/common/extHostApiCommands.ts
src/vs/workbench/api/common/extHostLanguageFeatures.ts
src/vs/workbench/api/common/extHost.protocol.ts
src/vs/workbench/api/test/browser/extHostDocumentData.test.perf-data.ts
src/vs/workbench/api/test/browser/extHostTypes.test.ts
src/vs/workbench/contrib/codeEditor/browser/inspectEditorTokens/inspectEditorTokens.ts
src/vscode-dts/vscode.d.ts
src/vs/editor/contrib/viewportSemanticTokens/browser/viewportSemanticTokens.ts
src/vs/editor/test/common/services/semanticTokensDto.test.ts
src/vs/editor/test/common/services/getSemanticTokens.test.ts
src/vs/editor/test/common/services/semanticTokensProviderStyling.test.ts

~~~

**Result 2**

~~~
exit code 0, 0.4s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { CancelablePromise, createCancelablePromise, RunOnceScheduler } from 'vs/base/common/async';
import { Disposable } from 'vs/base/common/lifecycle';
import { ICodeEditor } from 'vs/editor/browser/editorBrowser';
import { registerEditorContribution } from 'vs/editor/browser/editorExtensions';
import { Range } from 'vs/editor/common/core/range';
import { IEditorContribution } from 'vs/editor/common/editorCommon';
import { ITextModel } from 'vs/editor/common/model';
import { getDocumentRangeSemanticTokens, hasDocumentRangeSemanticTokensProvider } from 'vs/editor/common/services/getSemanticTokens';
import { IModelService } from 'vs/editor/common/services/model';
import { isSemanticColoringEnabled, SEMANTIC_HIGHLIGHTING_SETTING_ID } from 'vs/editor/common/services/modelService';
import { toMultilineTokens2 } from 'vs/editor/common/services/semanticTokensProviderStyling';
import { IConfigurationService } from 'vs/platform/configuration/common/configuration';
import { IThemeService } from 'vs/platform/theme/common/themeService';
import { IFeatureDebounceInformation, ILanguageFeatureDebounceService } from 'vs/editor/common/services/languageFeatureDebounce';
import { StopWatch } from 'vs/base/common/stopwatch';
import { LanguageFeatureRegistry } from 'vs/editor/common/languageFeatureRegistry';
import { DocumentRangeSemanticTokensProvider } from 'vs/editor/common/languages';
import { ILanguageFeaturesService } from 'vs/editor/common/services/languageFeatures';

class ViewportSemanticTokensContribution extends Disposable implements IEditorContribution {

	public static readonly ID = 'editor.contrib.viewportSemanticTokens';

	public static get(editor: ICodeEditor): ViewportSemanticTokensContribution | null {
		return editor.getContribution<ViewportSemanticTokensContribution>(ViewportSemanticTokensContribution.ID);
	}

	private readonly _editor: ICodeEditor;
	private readonly _provider: LanguageFeatureRegistry<DocumentRangeSemanticTokensProvider>;
	private readonly _debounceInformation: IFeatureDebounceInformation;
	private readonly _tokenizeViewport: RunOnceScheduler;
	private _outstandingRequests: CancelablePromise<any>[];

	constructor(
		editor: ICodeEditor,
		@IModelService private readonly _modelService: IModelService,
		@IThemeService private readonly _themeService: IThemeService,
		@IConfigurationService private readonly _configurationService: IConfigurationService,
		@ILanguageFeatureDebounceService languageFeatureDebounceService: ILanguageFeatureDebounceService,
		@ILanguageFeaturesService languageFeaturesService: ILanguageFeaturesService,
	) {
		super();
		this._editor = editor;
		this._provider = languageFeaturesService.documentRangeSemanticTokensProvider;
		this._debounceInformation = languageFeatureDebounceService.for(this._provider, 'DocumentRangeSemanticTokens', { min: 100, max: 500 });
		this._tokenizeViewport = this._register(new RunOnceScheduler(() => this._tokenizeViewportNow(), 100));
		this._outstandingRequests = [];
		const scheduleTokenizeViewport = () => {
			if (this._editor.hasModel()) {
				this._tokenizeViewport.schedule(this._debounceInformation.get(this._editor.getModel()));
			}
		};
		this._register(this._editor.onDidScrollChange(() => {
			scheduleTokenizeViewport();
		}));
		this._register(this._editor.onDidChangeModel(() => {
			this._cancelAll();
			scheduleTokenizeViewport();
		}));
		this._register(this._editor.onDidChangeModelContent((e) => {
			this._cancelAll();
			scheduleTokenizeViewport();
		}));
		this._register(this._provider.onDidChange(() => {
			this._cancelAll();
			scheduleTokenizeViewport();
		}));
		this._register(this._configurationService.onDidChangeConfiguration(e => {
			if (e.affectsConfiguration(SEMANTIC_HIGHLIGHTING_SETTING_ID)) {
				this._cancelAll();
				scheduleTokenizeViewport();
			}
		}));
		this._register(this._themeService.onDidColorThemeChange(() => {
			this._cancelAll();
			scheduleTokenizeViewport();
		}));
	}

	private _cancelAll(): void {
		for (const request of this._outstandingRequests) {
			request.cancel();
		}
		this._outstandingRequests = [];
	}

	private _removeOutstandingRequest(req: CancelablePromise<any>): void {
		for (let i = 0, len = this._outstandingRequests.length; i < len; i++) {
			if (this._outstandingRequests[i] === req) {
				this._outstandingRequests.splice(i, 1);
				return;
			}
		}
	}

	private _tokenizeViewportNow(): void {
		if (!this._editor.hasModel()) {
			return;
		}
		const model = this._editor.getModel();
		if (model.tokenization.hasCompleteSemanticTokens()) {
			return;
		}
		if (!isSemanticColoringEnabled(model, this._themeService, this._configurationService)) {
			if (model.tokenization.hasSomeSemanticTokens()) {
				model.tokenization.setSemanticTokens(null, false);
			}
			return;
		}
		if (!hasDocumentRangeSemanticTokensProvider(this._provider, model)) {
			if (model.tokenization.hasSomeSemanticTokens()) {
				model.tokenization.setSemanticTokens(null, false);
			}
			return;
		}
		const visibleRanges = this._editor.getVisibleRangesPlusViewportAboveBelow();

		this._outstandingRequests = this._outstandingRequests.concat(visibleRanges.map(range => this._requestRange(model, range)));
	}

	private _requestRange(model: ITextModel, range: Range): CancelablePromise<any> {
		const requestVersionId = model.getVersionId();
		const request = createCancelablePromise(token => Promise.resolve(getDocumentRangeSemanticTokens(this._provider, model, range, token)));
		const sw = new StopWatch(false);
		request.then((r) => {
			this._debounceInformation.update(model, sw.elapsed());
			if (!r || !r.tokens || model.isDisposed() || model.getVersionId() !== requestVersionId) {
				return;
			}
			const { provider, tokens: result } = r;
			const styling = this._modelService.getSemanticTokensProviderStyling(provider);
			model.tokenization.setPartialSemanticTokens(range, toMultilineTokens2(result, styling, model.getLanguageId()));
		}).then(() => this._removeOutstandingRequest(request), () => this._removeOutstandingRequest(request));
		return request;
	}
}

registerEditorContribution(ViewportSemanticTokensContribution.ID, ViewportSemanticTokensContribution);

~~~

**Result 3**

~~~
exit code 0, 0.6s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import { CancellationToken } from 'vs/base/common/cancellation';
import { canceled } from 'vs/base/common/errors';
import { DisposableStore } from 'vs/base/common/lifecycle';
import { ITextModel } from 'vs/editor/common/model';
import { DocumentSemanticTokensProvider, ProviderResult, SemanticTokens, SemanticTokensEdits, SemanticTokensLegend } from 'vs/editor/common/languages';
import { getDocumentSemanticTokens } from 'vs/editor/common/services/getSemanticTokens';
import { createTextModel } from 'vs/editor/test/common/testTextModel';
import { LanguageFeatureRegistry } from 'vs/editor/common/languageFeatureRegistry';

suite('getSemanticTokens', () => {

	test('issue #136540: semantic highlighting flickers', async () => {
		const disposables = new DisposableStore();
		const registry = new LanguageFeatureRegistry<DocumentSemanticTokensProvider>();
		const provider = new class implements DocumentSemanticTokensProvider {
			getLegend(): SemanticTokensLegend {
				return { tokenTypes: ['test'], tokenModifiers: [] };
			}
			provideDocumentSemanticTokens(model: ITextModel, lastResultId: string | null, token: CancellationToken): ProviderResult<SemanticTokens | SemanticTokensEdits> {
				throw canceled();
			}
			releaseDocumentSemanticTokens(resultId: string | undefined): void {
			}
		};

		disposables.add(registry.register('testLang', provider));

		const textModel = disposables.add(createTextModel('example', 'testLang'));

		await getDocumentSemanticTokens(registry, textModel, null, null, CancellationToken.None).then((res) => {
			assert.fail();
		}, (err) => {
			assert.ok(!!err);
		});

		disposables.dispose();
	});

});
12:    "test": "echo Please run any of the test scripts from the scripts folder.",
13:    "test-browser": "npx playwright install && node test/unit/browser/index.js",
14:    "test-browser-no-install": "node test/unit/browser/index.js",
15:    "test-node": "mocha test/unit/node/index.js --delay --ui=tdd --timeout=5000 --exit",
18:    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
19:    "watch": "npm-run-all -lp watch-client watch-extensions",
20:    "watchd": "deemon yarn watch",
21:    "watch-webd": "deemon yarn watch-web",
26:    "watch-client": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-client",
27:    "watch-clientd": "deemon yarn watch-client",
29:    "watch-extensions": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-extensions watch-extension-media",
30:    "watch-extensionsd": "deemon yarn watch-extensions",
48:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
49:    "watch-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-web",
52:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
53:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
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

#### 4. bash

~~~
cd /testbed; cat -n src/vs/editor/common/services/modelService.ts | sed -n '1,190p;560,1100p'
~~~

**Result 4**

~~~
exit code 0, 0.3s
     1	/*---------------------------------------------------------------------------------------------
     2	 *  Copyright (c) Microsoft Corporation. All rights reserved.
     3	 *  Licensed under the MIT License. See License.txt in the project root for license information.
     4	 *--------------------------------------------------------------------------------------------*/
     5
     6	import { Emitter, Event } from 'vs/base/common/event';
     7	import { Disposable, IDisposable, DisposableStore, dispose } from 'vs/base/common/lifecycle';
     8	import * as platform from 'vs/base/common/platform';
     9	import * as errors from 'vs/base/common/errors';
    10	import { URI } from 'vs/base/common/uri';
    11	import { EditOperation, ISingleEditOperation } from 'vs/editor/common/core/editOperation';
    12	import { Range } from 'vs/editor/common/core/range';
    13	import { DefaultEndOfLine, EndOfLinePreference, EndOfLineSequence, ITextBuffer, ITextBufferFactory, ITextModel, ITextModelCreationOptions } from 'vs/editor/common/model';
    14	import { TextModel, createTextBuffer } from 'vs/editor/common/model/textModel';
    15	import { EDITOR_MODEL_DEFAULTS } from 'vs/editor/common/core/textModelDefaults';
    16	import { IModelLanguageChangedEvent, IModelContentChangedEvent } from 'vs/editor/common/textModelEvents';
    17	import { DocumentSemanticTokensProvider, SemanticTokens, SemanticTokensEdits } from 'vs/editor/common/languages';
    18	import { PLAINTEXT_LANGUAGE_ID } from 'vs/editor/common/languages/modesRegistry';
    19	import { ILanguageSelection, ILanguageService } from 'vs/editor/common/languages/language';
    20	import { IModelService, DocumentTokensProvider } from 'vs/editor/common/services/model';
    21	import { ITextResourcePropertiesService } from 'vs/editor/common/services/textResourceConfiguration';
    22	import { IConfigurationService } from 'vs/platform/configuration/common/configuration';
    23	import { RunOnceScheduler } from 'vs/base/common/async';
    24	import { CancellationTokenSource } from 'vs/base/common/cancellation';
    25	import { IThemeService } from 'vs/platform/theme/common/themeService';
    26	import { ILogService } from 'vs/platform/log/common/log';
    27	import { IUndoRedoService, ResourceEditStackSnapshot } from 'vs/platform/undoRedo/common/undoRedo';
    28	import { StringSHA1 } from 'vs/base/common/hash';
    29	import { EditStackElement, isEditStackElement } from 'vs/editor/common/model/editStack';
    30	import { Schemas } from 'vs/base/common/network';
    31	import { SemanticTokensProviderStyling, toMultilineTokens2 } from 'vs/editor/common/services/semanticTokensProviderStyling';
    32	import { getDocumentSemanticTokens, hasDocumentSemanticTokensProvider, isSemanticTokens, isSemanticTokensEdits } from 'vs/editor/common/services/getSemanticTokens';
    33	import { equals } from 'vs/base/common/objects';
    34	import { ILanguageConfigurationService } from 'vs/editor/common/languages/languageConfigurationRegistry';
    35	import { IFeatureDebounceInformation, ILanguageFeatureDebounceService } from 'vs/editor/common/services/languageFeatureDebounce';
    36	import { StopWatch } from 'vs/base/common/stopwatch';
    37	import { ILanguageFeaturesService } from 'vs/editor/common/services/languageFeatures';
    38	import { LanguageFeatureRegistry } from 'vs/editor/common/languageFeatureRegistry';
    39
    40	export interface IEditorSemanticHighlightingOptions {
    41		enabled: true | false | 'configuredByTheme';
    42	}
    43
    44	function MODEL_ID(resource: URI): string {
    45		return resource.toString();
    46	}
    47
    48	function computeModelSha1(model: ITextModel): string {
    49		// compute the sha1
    50		const shaComputer = new StringSHA1();
    51		const snapshot = model.createSnapshot();
    52		let text: string | null;
    53		while ((text = snapshot.read())) {
    54			shaComputer.update(text);
    55		}
    56		return shaComputer.digest();
    57	}
    58
    59
    60	class ModelData implements IDisposable {
    61		public readonly model: TextModel;
    62
    63		private _languageSelection: ILanguageSelection | null;
    64		private _languageSelectionListener: IDisposable | null;
    65
    66		private readonly _modelEventListeners = new DisposableStore();
    67
    68		constructor(
    69			model: TextModel,
    70			onWillDispose: (model: ITextModel) => void,
    71			onDidChangeLanguage: (model: ITextModel, e: IModelLanguageChangedEvent) => void
    72		) {
    73			this.model = model;
    74
    75			this._languageSelection = null;
    76			this._languageSelectionListener = null;
    77
    78			this._modelEventListeners.add(model.onWillDispose(() => onWillDispose(model)));
    79			this._modelEventListeners.add(model.onDidChangeLanguage((e) => onDidChangeLanguage(model, e)));
    80		}
    81
    82		private _disposeLanguageSelection(): void {
    83			if (this._languageSelectionListener) {
    84				this._languageSelectionListener.dispose();
    85				this._languageSelectionListener = null;
    86			}
    87		}
    88
    89		public dispose(): void {
    90			this._modelEventListeners.dispose();
    91			this._disposeLanguageSelection();
    92		}
    93
    94		public setLanguage(languageSelection: ILanguageSelection, source?: string): void {
    95			this._disposeLanguageSelection();
    96			this._languageSelection = languageSelection;
    97			this._languageSelectionListener = this._languageSelection.onDidChange(() => this.model.setMode(languageSelection.languageId, source));
    98			this.model.setMode(languageSelection.languageId, source);
    99		}
   100	}
   101
   102	interface IRawEditorConfig {
   103		tabSize?: any;
   104		indentSize?: any;
   105		insertSpaces?: any;
   106		detectIndentation?: any;
   107		trimAutoWhitespace?: any;
   108		creationOptions?: any;
   109		largeFileOptimizations?: any;
   110		bracketPairColorization?: any;
   111	}
   112
   113	interface IR
...[15113 characters omitted]...
kens.isScheduled()) {
   795					this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
   796				}
   797			}));
   798			this._register(this._model.onDidChangeLanguage(() => {
   799				// clear any outstanding state
   800				if (this._currentDocumentResponse) {
   801					this._currentDocumentResponse.dispose();
   802					this._currentDocumentResponse = null;
   803				}
   804				if (this._currentDocumentRequestCancellationTokenSource) {
   805					this._currentDocumentRequestCancellationTokenSource.cancel();
   806					this._currentDocumentRequestCancellationTokenSource = null;
   807				}
   808				this._setDocumentSemanticTokens(null, null, null, []);
   809				this._fetchDocumentSemanticTokens.schedule(0);
   810			}));
   811
   812			const bindDocumentChangeListeners = () => {
   813				dispose(this._documentProvidersChangeListeners);
   814				this._documentProvidersChangeListeners = [];
   815				for (const provider of this._provider.all(model)) {
   816					if (typeof provider.onDidChange === 'function') {
   817						this._documentProvidersChangeListeners.push(provider.onDidChange(() => this._fetchDocumentSemanticTokens.schedule(0)));
   818					}
   819				}
   820			};
   821			bindDocumentChangeListeners();
   822			this._register(this._provider.onDidChange(() => {
   823				bindDocumentChangeListeners();
   824				this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
   825			}));
   826
   827			this._register(themeService.onDidColorThemeChange(_ => {
   828				// clear out existing tokens
   829				this._setDocumentSemanticTokens(null, null, null, []);
   830				this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
   831			}));
   832
   833			this._fetchDocumentSemanticTokens.schedule(0);
   834		}
   835
   836		public override dispose(): void {
   837			if (this._currentDocumentResponse) {
   838				this._currentDocumentResponse.dispose();
   839				this._currentDocumentResponse = null;
   840			}
   841			if (this._currentDocumentRequestCancellationTokenSource) {
   842				this._currentDocumentRequestCancellationTokenSource.cancel();
   843				this._currentDocumentRequestCancellationTokenSource = null;
   844			}
   845			this._setDocumentSemanticTokens(null, null, null, []);
   846			this._isDisposed = true;
   847
   848			super.dispose();
   849		}
   850
   851		private _fetchDocumentSemanticTokensNow(): void {
   852			if (this._currentDocumentRequestCancellationTokenSource) {
   853				// there is already a request running, let it finish...
   854				return;
   855			}
   856
   857			if (!hasDocumentSemanticTokensProvider(this._provider, this._model)) {
   858				// there is no provider
   859				if (this._currentDocumentResponse) {
   860					// there are semantic tokens set
   861					this._model.tokenization.setSemanticTokens(null, false);
   862				}
   863				return;
   864			}
   865
   866			const cancellationTokenSource = new CancellationTokenSource();
   867			const lastProvider = this._currentDocumentResponse ? this._currentDocumentResponse.provider : null;
   868			const lastResultId = this._currentDocumentResponse ? this._currentDocumentResponse.resultId || null : null;
   869			const request = getDocumentSemanticTokens(this._provider, this._model, lastProvider, lastResultId, cancellationTokenSource.token);
   870			this._currentDocumentRequestCancellationTokenSource = cancellationTokenSource;
   871
   872			const pendingChanges: IModelContentChangedEvent[] = [];
   873			const contentChangeListener = this._model.onDidChangeContent((e) => {
   874				pendingChanges.push(e);
   875			});
   876
   877			const sw = new StopWatch(false);
   878			request.then((res) => {
   879				this._debounceInformation.update(this._model, sw.elapsed());
   880				this._currentDocumentRequestCancellationTokenSource = null;
   881				contentChangeListener.dispose();
   882
   883				if (!res) {
   884					this._setDocumentSemanticTokens(null, null, null, pendingChanges);
   885				} else {
   886					const { provider, tokens } = res;
   887					const styling = this._semanticStyling.get(provider);
   888					this._setDocumentSemanticTokens(provider, tokens || null, styling, pendingChanges);
   889				}
   890			}, (err) => {
   891				const isExpectedError = err && (errors.isCancellationError(err) || (typeof err.message === 'string' && err.message.indexOf('busy') !== -1));
   892				if (!isExpectedError) {
   893					errors.onUnexpectedError(err);
   894				}
   895
   896				// Semantic tokens eats up all errors and considers errors to mean that the result is temporarily not available
   897				// The API does not have a special error kind to express this...
   898				this._currentDocumentRequestCancellationTokenSource = null;
   899				contentChangeListener.dispose();
   900
   901				if (pendingChanges.length > 0) {
   902					// More changes occurred while the request was running
   903					if (!this._fetchDocumentSemanticTokens.isScheduled()) {
   904						this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
   905					}
   906				}
   907			});
   908		}
   909
   910		private static _copy(src: Uint32Array, srcOffset: number, dest: Uint32Array, destOffset: number, length: number): void {
   911			// protect against overflows
   912			length = Math.min(length, dest.length - destOffset, src.length - srcOffset);
   913			for (let i = 0; i < length; i++) {
   914				dest[destOffset + i] = src[srcOffset + i];
   915			}
   916		}
   917
   918		private _setDocumentSemanticTokens(provider: DocumentSemanticTokensProvider | null, tokens: SemanticTokens | SemanticTokensEdits | null, styling: SemanticTokensProviderStyling | null, pendingChanges: IModelContentChangedEvent[]): void {
   919			const currentResponse = this._currentDocumentResponse;
   920			const rescheduleIfNeeded = () => {
   921				if (pendingChanges.length > 0 && !this._fetchDocumentSemanticTokens.isScheduled()) {
   922					this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
   923				}
   924			};
   925
   926			if (this._currentDocumentResponse) {
   927				this._currentDocumentResponse.dispose();
   928				this._currentDocumentResponse = null;
   929			}
   930			if (this._isDisposed) {
   931				// disposed!
   932				if (provider && tokens) {
   933					provider.releaseDocumentSemanticTokens(tokens.resultId);
   934				}
   935				return;
   936			}
   937			if (!provider || !styling) {
   938				this._model.tokenization.setSemanticTokens(null, false);
   939				return;
   940			}
   941			if (!tokens) {
   942				this._model.tokenization.setSemanticTokens(null, true);
   943				rescheduleIfNeeded();
   944				return;
   945			}
   946
   947			if (isSemanticTokensEdits(tokens)) {
   948				if (!currentResponse) {
   949					// not possible!
   950					this._model.tokenization.setSemanticTokens(null, true);
   951					return;
   952				}
   953				if (tokens.edits.length === 0) {
   954					// nothing to do!
   955					tokens = {
   956						resultId: tokens.resultId,
   957						data: currentResponse.data
   958					};
   959				} else {
   960					let deltaLength = 0;
   961					for (const edit of tokens.edits) {
   962						deltaLength += (edit.data ? edit.data.length : 0) - edit.deleteCount;
   963					}
   964
   965					const srcData = currentResponse.data;
   966					const destData = new Uint32Array(srcData.length + deltaLength);
   967
   968					let srcLastStart = srcData.length;
   969					let destLastStart = destData.length;
   970					for (let i = tokens.edits.length - 1; i >= 0; i--) {
   971						const edit = tokens.edits[i];
   972
   973						if (edit.start > srcData.length) {
   974							styling.warnInvalidEditStart(currentResponse.resultId, tokens.resultId, i, edit.start, srcData.length);
   975							// The edits are invalid and there's no way to recover
   976							this._model.tokenization.setSemanticTokens(null, true);
   977							return;
   978						}
   979
   980						const copyCount = srcLastStart - (edit.start + edit.deleteCount);
   981						if (copyCount > 0) {
   982							ModelSemanticColoring._copy(srcData, srcLastStart - copyCount, destData, destLastStart - copyCount, copyCount);
   983							destLastStart -= copyCount;
   984						}
   985
   986						if (edit.data) {
   987							ModelSemanticColoring._copy(edit.data, 0, destData, destLastStart - edit.data.length, edit.data.length);
   988							destLastStart -= edit.data.length;
   989						}
   990
   991						srcLastStart = edit.start;
   992					}
   993
   994					if (srcLastStart > 0) {
   995						ModelSemanticColoring._copy(srcData, 0, destData, 0, srcLastStart);
   996					}
   997
   998					tokens = {
   999						resultId: tokens.resultId,
  1000						data: destData
  1001					};
  1002				}
  1003			}
  1004
  1005			if (isSemanticTokens(tokens)) {
  1006
  1007				this._currentDocumentResponse = new SemanticTokensResponse(provider, tokens.resultId, tokens.data);
  1008
  1009				const result = toMultilineTokens2(tokens, styling, this._model.getLanguageId());
  1010
  1011				// Adjust incoming semantic tokens
  1012				if (pendingChanges.length > 0) {
  1013					// More changes occurred while the request was running
  1014					// We need to:
  1015					// 1. Adjust incoming semantic tokens
  1016					// 2. Request them again
  1017					for (const change of pendingChanges) {
  1018						for (const area of result) {
  1019							for (const singleChange of change.changes) {
  1020								area.applyEdit(singleChange.range, singleChange.text);
  1021							}
  1022						}
  1023					}
  1024				}
  1025
  1026				this._model.tokenization.setSemanticTokens(result, true);
  1027			} else {
  1028				this._model.tokenization.setSemanticTokens(null, true);
  1029			}
  1030
  1031			rescheduleIfNeeded();
  1032		}
  1033	}

~~~

#### 5. bash

~~~
cd /testbed; cat src/vs/editor/test/common/services/modelService.test.ts; cat src/vs/editor/common/services/getSemanticTokens.ts
~~~

**Result 5**

~~~
exit code 0, 0.4s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import { CharCode } from 'vs/base/common/charCode';
import { Event } from 'vs/base/common/event';
import * as platform from 'vs/base/common/platform';
import { URI } from 'vs/base/common/uri';
import { EditOperation } from 'vs/editor/common/core/editOperation';
import { Range } from 'vs/editor/common/core/range';
import { Selection } from 'vs/editor/common/core/selection';
import { StringBuilder } from 'vs/editor/common/core/stringBuilder';
import { DefaultEndOfLine, ITextModel } from 'vs/editor/common/model';
import { createTextBuffer } from 'vs/editor/common/model/textModel';
import { ModelService } from 'vs/editor/common/services/modelService';
import { TestConfigurationService } from 'vs/platform/configuration/test/common/testConfigurationService';
import { TestColorTheme, TestThemeService } from 'vs/platform/theme/test/common/testThemeService';
import { NullLogService } from 'vs/platform/log/common/log';
import { UndoRedoService } from 'vs/platform/undoRedo/common/undoRedoService';
import { TestDialogService } from 'vs/platform/dialogs/test/common/testDialogService';
import { TestNotificationService } from 'vs/platform/notification/test/common/testNotificationService';
import { createModelServices, createTextModel } from 'vs/editor/test/common/testTextModel';
import { DisposableStore } from 'vs/base/common/lifecycle';
import { DocumentSemanticTokensProvider, SemanticTokens, SemanticTokensEdits, SemanticTokensLegend } from 'vs/editor/common/languages';
import { CancellationToken } from 'vs/base/common/cancellation';
import { Barrier, timeout } from 'vs/base/common/async';
import { LanguageService } from 'vs/editor/common/services/languageService';
import { ColorScheme } from 'vs/platform/theme/common/theme';
import { IModelService } from 'vs/editor/common/services/model';
import { ILanguageService } from 'vs/editor/common/languages/language';
import { TestTextResourcePropertiesService } from 'vs/editor/test/common/services/testTextResourcePropertiesService';
import { TestLanguageConfigurationService } from 'vs/editor/test/common/modes/testLanguageConfigurationService';
import { getDocumentSemanticTokens, isSemanticTokens } from 'vs/editor/common/services/getSemanticTokens';
import { LanguageFeatureDebounceService } from 'vs/editor/common/services/languageFeatureDebounce';
import { runWithFakedTimers } from 'vs/base/test/common/timeTravelScheduler';
import { LanguageFeaturesService } from 'vs/editor/common/services/languageFeaturesService';
import { ILanguageFeaturesService } from 'vs/editor/common/services/languageFeatures';
import { IConfigurationService } from 'vs/platform/configuration/common/configuration';
import { TestInstantiationService } from 'vs/platform/instantiation/test/common/instantiationServiceMock';

const GENERATE_TESTS = false;

suite('ModelService', () => {
	let disposables: DisposableStore;
	let modelService: IModelService;
	let instantiationService: TestInstantiationService;

	setup(() => {
		disposables = new DisposableStore();

		const configService = new TestConfigurationService();
		configService.setUserConfiguration('files', { 'eol': '\n' });
		configService.setUserConfiguration('files', { 'eol': '\r\n' }, URI.file(platform.isWindows ? 'c:\\myroot' : '/myroot'));

		instantiationService = createModelServices(disposables, [
			[IConfigurationService, configService]
		]);
		modelService = instantiationService.get(IModelService);
	});

	teardown(() => {
		disposables.dispose();
	});

	test('EOL setting respected depending on root', () => {
		const model1 = modelService.createModel('farboo', null);
		const model2 = modelService.createModel('farboo', null, URI.file(platform.isWindows ? 'c:\\myroot\\myfile.txt' : '/myroot/myfile.txt'));
		const model3 = modelService.createModel('farboo', null, URI.file(platform.isWindows ? 'c:\\other\\myfile.txt' : '/other/myfile.txt'));

		assert.strictEqual(model1.getOptions().defaultEOL, DefaultEndOfLine.LF);
		assert.strictEqual(model2.getOptions().defaultEOL, DefaultEndOfLine.CRLF);
		assert.strictEqual(model3.getOptions().defaultEOL, DefaultEndOfLine.LF);
	});

	test('_computeEdits no change', function () {

		const model = disposables.add(createTextModel(
			[
				'This is line one', //16
				'and this is line number two', //27
				'it is followed by #3', //20
				'and finished with the fourth.', //29
			].join('\n')
		));

		const textBuffer = createTextBuffer(
			[
				'This is line one', //16
				'and this is line number two', //27
				'it is followed by #3', //20
				'and finished with the fourth.', //29
			].join('\n'),
			DefaultEndOfLine.LF
		).textBuffer;

		const actual = ModelService._computeEdits(model, textBuffer);

		assert.deepStrictEqual(actual, []);
	});

	test('_computeEdits first line changed', function () {

		const model = disposables.add(createTextModel(
			[
				'This is line one', //16
				'and this is line number two', //27
				'it is followed by #3', //20
				'and finished with the fourth.', //29
			].join('\n')
		));

		const textBuffer = createTextBuffer(
			[
				'This is line One', //16
				'and this is line number two', //27
				'it is followed by #3', //20
				'and finished with the fourth.', //29
			].join('\n'),
			DefaultEndOfLine.LF
		).textBuffer;

		const actual = ModelService._computeEdits(model, textBuffer);

		assert.deepStrictEqual(actual, [
			EditOperation.replaceMove(new Range(1, 1, 2, 1), 'This is line One\n')
		]);
	});

	test('_computeEdits EOL changed', function () {

		const model = disposables.add(createTextModel(
			[
				'This is line one', //16
				'and this is line number two', //27
				'it
...[16778 characters omitted]...
umber++);

		const file1 = generateFile(true);
		const file2 = generateFile(true);

		console.log('------TEST GENERATED');

		try {
			assertComputeEdits(file1, file2);
		} catch (err) {
			console.log(err);
			console.log(`
const file1 = ${JSON.stringify(file1).replace(/"/g, '\'')};
const file2 = ${JSON.stringify(file2).replace(/"/g, '\'')};
assertComputeEdits(file1, file2);
`);
			break;
		}
	}
}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { CancellationToken } from 'vs/base/common/cancellation';
import { onUnexpectedExternalError } from 'vs/base/common/errors';
import { URI } from 'vs/base/common/uri';
import { ITextModel } from 'vs/editor/common/model';
import { DocumentSemanticTokensProvider, SemanticTokens, SemanticTokensEdits, SemanticTokensLegend, DocumentRangeSemanticTokensProvider } from 'vs/editor/common/languages';
import { IModelService } from 'vs/editor/common/services/model';
import { CommandsRegistry, ICommandService } from 'vs/platform/commands/common/commands';
import { assertType } from 'vs/base/common/types';
import { VSBuffer } from 'vs/base/common/buffer';
import { encodeSemanticTokensDto } from 'vs/editor/common/services/semanticTokensDto';
import { Range } from 'vs/editor/common/core/range';
import { LanguageFeatureRegistry } from 'vs/editor/common/languageFeatureRegistry';
import { ILanguageFeaturesService } from 'vs/editor/common/services/languageFeatures';

export function isSemanticTokens(v: SemanticTokens | SemanticTokensEdits): v is SemanticTokens {
	return v && !!((<SemanticTokens>v).data);
}

export function isSemanticTokensEdits(v: SemanticTokens | SemanticTokensEdits): v is SemanticTokensEdits {
	return v && Array.isArray((<SemanticTokensEdits>v).edits);
}

export class DocumentSemanticTokensResult {
	constructor(
		public readonly provider: DocumentSemanticTokensProvider,
		public readonly tokens: SemanticTokens | SemanticTokensEdits | null,
		public readonly error: any
	) { }
}

export function hasDocumentSemanticTokensProvider(registry: LanguageFeatureRegistry<DocumentSemanticTokensProvider>, model: ITextModel): boolean {
	return registry.has(model);
}

function getDocumentSemanticTokensProviders(registry: LanguageFeatureRegistry<DocumentSemanticTokensProvider>, model: ITextModel): DocumentSemanticTokensProvider[] {
	const groups = registry.orderedGroups(model);
	return (groups.length > 0 ? groups[0] : []);
}

export async function getDocumentSemanticTokens(registry: LanguageFeatureRegistry<DocumentSemanticTokensProvider>, model: ITextModel, lastProvider: DocumentSemanticTokensProvider | null, lastResultId: string | null, token: CancellationToken): Promise<DocumentSemanticTokensResult | null> {
	const providers = getDocumentSemanticTokensProviders(registry, model);

	// Get tokens from all providers at the same time.
	const results = await Promise.all(providers.map(async (provider) => {
		let result: SemanticTokens | SemanticTokensEdits | null | undefined;
		let error: any = null;
		try {
			result = await provider.provideDocumentSemanticTokens(model, (provider === lastProvider ? lastResultId : null), token);
		} catch (err) {
			error = err;
			result = null;
		}

		if (!result || (!isSemanticTokens(result) && !isSemanticTokensEdits(result))) {
			result = null;
		}

		return new DocumentSemanticTokensResult(provider, result, error);
	}));

	// Try to return the first result with actual tokens or
	// the first result which threw an error (!!)
	for (const result of results) {
		if (result.error) {
			throw result.error;
		}
		if (result.tokens) {
			return result;
		}
	}

	// Return the first result, even if it doesn't have tokens
	if (results.length > 0) {
		return results[0];
	}

	return null;
}

function _getDocumentSemanticTokensProviderHighestGroup(registry: LanguageFeatureRegistry<DocumentSemanticTokensProvider>, model: ITextModel): DocumentSemanticTokensProvider[] | null {
	const result = registry.orderedGroups(model);
	return (result.length > 0 ? result[0] : null);
}

class DocumentRangeSemanticTokensResult {
	constructor(
		public readonly provider: DocumentRangeSemanticTokensProvider,
		public readonly tokens: SemanticTokens | null,
	) { }
}

export function hasDocumentRangeSemanticTokensProvider(providers: LanguageFeatureRegistry<DocumentRangeSemanticTokensProvider>, model: ITextModel): boolean {
	return providers.has(model);
}

function getDocumentRangeSemanticTokensProviders(providers: LanguageFeatureRegistry<DocumentRangeSemanticTokensProvider>, model: ITextModel): DocumentRangeSemanticTokensProvider[] {
	const groups = providers.orderedGroups(model);
	return (groups.length > 0 ? groups[0] : []);
}

export async function getDocumentRangeSemanticTokens(registry: LanguageFeatureRegistry<DocumentRangeSemanticTokensProvider>, model: ITextModel, range: Range, token: CancellationToken): Promise<DocumentRangeSemanticTokensResult | null> {
	const providers = getDocumentRangeSemanticTokensProviders(registry, model);

	// Get tokens from all providers at the same time.
	const results = await Promise.all(providers.map(async (provider) => {
		let result: SemanticTokens | null | undefined;
		try {
			result = await provider.provideDocumentRangeSemanticTokens(model, range, token);
		} catch (err) {
			onUnexpectedExternalError(err);
			result = null;
		}

		if (!result || !isSemanticTokens(result)) {
			result = null;
		}

		return new DocumentRangeSemanticTokensResult(provider, result);
	}));

	// Try to return the first result with actual tokens
	for (const result of results) {
		if (result.tokens) {
			return result;
		}
	}

	// Return the first result, even if it doesn't have tokens
	if (results.length > 0) {
		return results[0];
	}

	return null;
}

CommandsRegistry.registerCommand('_provideDocumentSemanticTokensLegend', async (accessor, ...args): Promise<SemanticTokensLegend | undefined> => {
	const [uri] = args;
	assertType(uri instanceof URI);

	const model = accessor.get(IModelService).getModel(uri);
	if (!model) {
		return undefined;
	}
	const { documentSemanticTokensProvider } = accessor.get(ILanguageFeaturesService);

	const providers = _getDocumentSemanticTokensProviderHighestGroup(documentSemanticTokensProvider, model);
	if (!providers) {
		// there is no provider => fall back to a document range semantic tokens provider
		return accessor.get(ICommandService).executeCommand('_provideDocumentRangeSemanticTokensLegend', uri);
	}

	return providers[0].getLegend();
});

CommandsRegistry.registerCommand('_provideDocumentSemanticTokens', async (accessor, ...args): Promise<VSBuffer | undefined> => {
	const [uri] = args;
	assertType(uri instanceof URI);

	const model = accessor.get(IModelService).getModel(uri);
	if (!model) {
		return undefined;
	}
	const { documentSemanticTokensProvider } = accessor.get(ILanguageFeaturesService);
	if (!hasDocumentSemanticTokensProvider(documentSemanticTokensProvider, model)) {
		// there is no provider => fall back to a document range semantic tokens provider
		return accessor.get(ICommandService).executeCommand('_provideDocumentRangeSemanticTokens', uri, model.getFullModelRange());
	}

	const r = await getDocumentSemanticTokens(documentSemanticTokensProvider, model, null, null, CancellationToken.None);
	if (!r) {
		return undefined;
	}

	const { provider, tokens } = r;

	if (!tokens || !isSemanticTokens(tokens)) {
		return undefined;
	}

	const buff = encodeSemanticTokensDto({
		id: 0,
		type: 'full',
		data: tokens.data
	});
	if (tokens.resultId) {
		provider.releaseDocumentSemanticTokens(tokens.resultId);
	}
	return buff;
});

CommandsRegistry.registerCommand('_provideDocumentRangeSemanticTokensLegend', async (accessor, ...args): Promise<SemanticTokensLegend | undefined> => {
	const [uri, range] = args;
	assertType(uri instanceof URI);

	const model = accessor.get(IModelService).getModel(uri);
	if (!model) {
		return undefined;
	}
	const { documentRangeSemanticTokensProvider } = accessor.get(ILanguageFeaturesService);
	const providers = getDocumentRangeSemanticTokensProviders(documentRangeSemanticTokensProvider, model);
	if (providers.length === 0) {
		// no providers
		return undefined;
	}

	if (providers.length === 1) {
		// straight forward case, just a single provider
		return providers[0].getLegend();
	}

	if (!range || !Range.isIRange(range)) {
		// if no range is provided, we cannot support multiple providers
		// as we cannot fall back to the one which would give results
		// => return the first legend for backwards compatibility and print a warning
		console.warn(`provideDocumentRangeSemanticTokensLegend might be out-of-sync with provideDocumentRangeSemanticTokens unless a range argument is passed in`);
		return providers[0].getLegend();
	}

	const result = await getDocumentRangeSemanticTokens(documentRangeSemanticTokensProvider, model, Range.lift(range), CancellationToken.None);
	if (!result) {
		return undefined;
	}

	return result.provider.getLegend();
});

CommandsRegistry.registerCommand('_provideDocumentRangeSemanticTokens', async (accessor, ...args): Promise<VSBuffer | undefined> => {
	const [uri, range] = args;
	assertType(uri instanceof URI);
	assertType(Range.isIRange(range));

	const model = accessor.get(IModelService).getModel(uri);
	if (!model) {
		return undefined;
	}
	const { documentRangeSemanticTokensProvider } = accessor.get(ILanguageFeaturesService);

	const result = await getDocumentRangeSemanticTokens(documentRangeSemanticTokensProvider, model, Range.lift(range), CancellationToken.None);
	if (!result || !result.tokens) {
		// there is no provider or it didn't return tokens
		return undefined;
	}

	return encodeSemanticTokensDto({
		id: 0,
		type: 'full',
		data: result.tokens.data
	});
});

~~~

#### 6. bash

~~~
cd /testbed; git log --oneline -15 -- src/vs/editor/common/services/modelService.ts src/vs/editor/test/common/services/modelService.test.ts src/vs/editor/contrib/viewportSemanticTokens; grep -n -B3 -A40 "emanticTokens" src/vs/workbench/api/browser/mainThreadLanguageFeatures.ts | sed -n '1,260p'; ls -a; ls node_modules/.bin | grep -i "mocha\|tsc\|swc\|esbuild\|playwright"; cat test/unit/node/index.js | head -80
~~~

#### 7. bash

~~~
cd /testbed; grep -n -A45 "emanticTokens" src/vs/workbench/api/common/extHostLanguageFeatures.ts | sed -n '1,330p'; grep -n -B12 -A12 "onDidChangeSemanticTokens" src/vscode-dts/vscode.d.ts
~~~

**Result 6**

~~~
exit code 0, 1.8s
baf7391f4b1 Rename StringBuilder methods
7a82e67c8fe Another approach to stop language detection from stomping over changes (#159782)
6958e011d23 Remove stringbuilder code for when `TextDecoder` doesn't exist (#157952)
b78a8cef3d7 Adopt `createServices` utility (#153370)
0656d21d119 auto-fixed prefer-const violation
c77e9a64e96 Fixes #149412: Validate that semantic tokens edits reference valid offsets (#149448)
6e1e0b1d899 Moves tokenization logic from text model to its own text model part.
4fcd6376131 Reduce usages of `ModesRegistry.registerLanguage`
82a0be36fee useIndependentColorPoolPerBracketType -> independentColorPoolPerBracketType
aa4765b0ac2 history - fix settings to appear in timeline
d54c705f656 Fixes #131027 by introducing editor.bracketPairColorization.useIndependentColorPoolPerBracketType
60e3e1ae703 Adopt `ILanguageFeatureDebounceService` (#140557)
4a130c40ed8 enable `@typescript-eslint/member-delimiter-style`, https://github.com/microsoft/vscode/issues/140391
56a52eea577 replace `DocumentSemanticTokensProviderRegistry` with service property
b9686f35a39 replace `DocumentRangeSemanticTokensProviderRegistry` with service property
22-import { ILanguageConfigurationService } from 'vs/editor/common/languages/languageConfigurationRegistry';
23-import { ITextModel } from 'vs/editor/common/model';
24-import { ILanguageFeaturesService } from 'vs/editor/common/services/languageFeatures';
25:import { decodeSemanticTokensDto } from 'vs/editor/common/services/semanticTokensDto';
26-import { ExtensionIdentifier } from 'vs/platform/extensions/common/extensions';
27-import { IUriIdentityService } from 'vs/platform/uriIdentity/common/uriIdentity';
28-import { reviveWorkspaceEditDto } from 'vs/workbench/api/browser/mainThreadBulkEdits';
29-import * as typeConvert from 'vs/workbench/api/common/extHostTypeConverters';
30-import { DataTransferCache } from 'vs/workbench/api/common/shared/dataTransferCache';
31-import * as callh from 'vs/workbench/contrib/callHierarchy/common/callHierarchy';
32-import * as search from 'vs/workbench/contrib/search/common/search';
33-import * as typeh from 'vs/workbench/contrib/typeHierarchy/common/typeHierarchy';
34-import { extHostNamedCustomer, IExtHostContext } from 'vs/workbench/services/extensions/common/extHostCustomers';
35-import { ExtHostContext, ExtHostLanguageFeaturesShape, ICallHierarchyItemDto, ICodeActionDto, ICodeActionProviderMetadataDto, IdentifiableInlineCompletion, IdentifiableInlineCompletions, IDocumentFilterDto, IIndentationRuleDto, IInlayHintDto, ILanguageConfigurationDto, ILanguageWordDefinitionDto, ILinkDto, ILocationDto, ILocationLinkDto, IOnEnterRuleDto, IRegExpDto, ISignatureHelpProviderMetadataDto, ISuggestDataDto, ISuggestDataDtoField, ISuggestResultDtoField, ITypeHierarchyItemDto, IWorkspaceSymbolDto, MainContext, MainThreadLanguageFeaturesShape } from '../common/extHost.protocol';
36-
37-@extHostNamedCustomer(MainContext.MainThreadLanguageFeatures)
38-export class MainThreadLanguageFeatures extends Disposable implements MainThreadLanguageFeaturesShape {
39-
40-	private readonly _proxy: ExtHostLanguageFeaturesShape;
41-	private readonly _registrations = this._register(new DisposableMap<number>());
42-
43-	constructor(
44-		extHostContext: IExtHostContext,
45-		@ILanguageService private readonly _languageService: ILanguageService,
46-		@ILanguageConfigurationService private readonly _languageConfigurationService: ILanguageConfigurationService,
47-		@ILanguageFeaturesService private readonly _languageFeaturesService: ILanguageFeaturesService,
48-		@IUriIdentityService private readonly _uriIdentService: IUriIdentityService
49-	) {
50-		super();
51-
52-		this._proxy = extHostContext.getProxy(ExtHostContext.ExtHostLanguageFeatures);
53-
54-		if (this._languageService) {
55-			const updateAllWordDefinitions = () => {
56-				const wordDefinitionDtos: ILanguageWordDefinitionDto[] = [];
57-				for (const languageId of _languageService.getRegisteredLanguageIds()) {
58-					const wordDefinition = this._languageConfigurationService.getLanguageConfiguration(languageId).getWordDefinition();
59-					wordDefinitionDtos.push({
60-						languageId: languageId,
61-						regexSource: wordDefinition.source,
62-						regexFlags: wordDefinition.flags
63-					});
64-				}
65-				this._proxy.$setWordDefinitions(wordDefinitionDtos);
--
446-
447-	// --- semantic tokens
448-
449:	$registerDocumentSemanticTokensProvider(handle: number, selector: IDocumentFilterDto[], legend: languages.SemanticTokensLegend, eventHandle: number | undefined): void {
450-		let event: Event<void> | undefined = undefined;
451-		if (typeof eventHandle === 'number') {
452-			const emitter = new Emitter<void>();
453-			this._registrations.set(eventHandle, emitter);
454-			event = emitter.event;
455-		}
456:		this._registrations.set(handle, this._languageFeaturesService.documentSemanticTokensProvider.register(selector, new MainThreadDocumentSemanticTokensProvider(this._proxy, handle, legend, event)));
457-	}
458-
459:	$emitDocumentSemanticTokensEvent(eventHandle: number): void {
460-		const obj = this._registrations.get(eventHandle);
461-		if (obj instanceof Emitter) {
462-			obj.fire(undefined);
463-		}
464-	}
465-
466:	$registerDocumentRangeSemanticTokensProvider(handle: number, selector: IDocumentFilterDto[], legend: languages.SemanticTokensLegend): void {
467:		this._registrations.set(handle, this._languageFeaturesService.documentRangeSemanticTokensProvider.register(selector, new MainThreadDocumentRangeSemanticTokensProvider(this._proxy, handle, legend)));
468-	}
469-
470-	// --- suggest
471-
472-	private static _inflateSuggestDto(defaultRange: IRange | { insert: IRange; replace: IRange }, data: ISuggestDataDto): languages.CompletionItem {
473-
474-		const label = data[ISuggestDataDtoField.label];
475-
476-		return {
477-			label,
478-			kind: data[ISuggestDataDtoField.kind] ?? languages.CompletionItemKind.Property,
479-			tags: data[ISuggestDataDtoField.kindModifier],
480-			detail: data[ISuggestDataDtoField.detail],
481-			documentation: data[ISuggestDataDtoField.documentation],
482-			sortText: data[ISuggestDataDtoField.sortText],
483-			filterText: data[ISuggestDataDtoField.filterText],
484-			preselect: data[ISuggestDataDtoField.preselect],
485-			insertText: data[ISuggestDataDtoField.insertText] ?? (typeof label === 'string' ? label : label.label),
486-			range: data[ISuggestDataDtoField.range] ?? defaultRange,
487-			insertTextRules: data[ISuggestDataDtoField.insertTextRules],
488-			commitCharacters: data[ISuggestDataDtoField.commitCharacters],
489-			additionalTextEdits: data[ISuggestDataDtoField.additionalTextEdits],
490-			command: data[ISuggestDataDtoField.command],
491-			// not-standard
492-			_id: data.x,
493-		};
494-	}
495-
496-	$registerCompletionsProvider(handle: number, selector: IDocumentFilterDto[], triggerCharacters: string[], supportsResolveDetails: boolean, displayName: string): void {
497-		const provider: languages.CompletionItemProvider = {
498-			triggerCharacters,
499-			_debugDisplayName: displayName,
500-			provideCompletionItems: async (model: ITextModel, position: EditorPosition, context: languages.CompletionContext, token: CancellationToken): Promise<languages.CompletionList | undefined> => {
501-				const result = await this._proxy.$provideCompletionItems(handle, model.uri, position, context, token);
502-				if (!result) {
503-					return result;
504-				}
505-				return {
506-					suggestions: result[ISuggestResultDtoField.completions].map(d => MainThreadLanguageFeatures._inflateSuggestDto(result[ISuggestResultDtoField.defaultRanges], d)),
507-					incomplete: result[ISuggestResultDtoField.isIncomplete] || false,
--
986-	}
987-}
988-
989:export class MainThreadDocumentSemanticTokensProvider implements languages.DocumentSemanticTokensProvider {
990-
991-	constructor(
992-		private readonly _proxy: ExtHostLanguageFeaturesShape,
993-		private readonly _handle: number,
994:		private readonly _legend: languages.SemanticTokensLegend,
995-		public readonly onDidChange: Event<void> | undefined,
996-	) {
997-	}
998-
999:	public releaseDocumentSemanticTokens(resultId: string | undefined): void {
1000-		if (resultId) {
1001:			this._proxy.$releaseDocumentSemanticTokens(this._handle, parseInt(resultId, 10));
1002-		}
1003-	}
1004-
1005:	public getLegend(): languages.SemanticTokensLegend {
1006-		return this._legend;
1007-	}
1008-
1009:	async provideDocumentSemanticTokens(model: ITextModel, lastResultId: string | null, token: CancellationToken): Promise<languages.SemanticTokens | languages.SemanticTokensEdits | null> {
1010-		const nLastResultId = lastResultId ? parseInt(lastResultId, 10) : 0;
1011:		const encodedDto = await this._proxy.$provideDocumentSemanticTokens(this._handle, model.uri, nLastResultId, token);
1012-		if (!encodedDto) {
1013-			return null;
1014-		}
1015-		if (token.isCancellationRequested) {
1016-			return null;
1017-		}
1018:		const dto = decodeSemanticTokensDto(encodedDto);
1019-		if (dto.type === 'full') {
1020-			return {
1021-				resultId: String(dto.id),
1022-				data: dto.data
1023-			};
1024-		}
1025-		return {
1026-			resultId: String(dto.id),
1027-			edits: dto.deltas
1028-		};
1029-	}
1030-}
1031-
1032:export class MainThreadDocumentRangeSemanticTokensProvider implements languages.DocumentRangeSemanticTokensProvider {
1033-
1034-	constructor(
1035-		private readonly _proxy: ExtHostLanguageFeaturesShape,
1036-		private readonly _handle: number,
1037:		private readonly _legend: languages.SemanticTokensLegend,
1038-	) {
1039-	}
1040-
1041:	public getLegend(): languages.SemanticTokensLegend {
1042-		return this._legend;
1043-	}
1044-
1045:	async provideDocumentRangeSemanticTokens(model: ITextModel, range: EditorRange, token: CancellationToken): Promise<languages.SemanticTokens | null> {
1046:		const encodedDto = await this._proxy.$provideDocumentRangeSemanticTokens(this._handle, model.uri, range, token);
1047-		if (!encodedDto) {
1048-			return null;
1049-		}
1050-		if (token.isCancellationRequested) {
1051-			return null;
1052-		}
1053:		const dto = decodeSemanticTokensDto(encodedDto);
1054-		if (dto.type === 'full') {
1055-			return {
1056-				resultId: String(dto.id),
1057-				data: dto.data
1058-			};
1059-		}
1060-		throw new Error(`Unexpected`);
1061-	}
1062-}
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
playwright
swc
swcx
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

~~~

**Result 7**

~~~
exit code 0, 0.4s
10:import { Range, Disposable, CompletionList, SnippetString, CodeActionKind, SymbolInformation, DocumentSymbol, SemanticTokensEdits, SemanticTokens, SemanticTokensEdit, Location, InlineCompletionTriggerKindNew, InlineCompletionTriggerKind } from 'vs/workbench/api/common/extHostTypes';
11-import { ISingleEditOperation } from 'vs/editor/common/core/editOperation';
12-import * as languages from 'vs/editor/common/languages';
13-import { ExtHostDocuments } from 'vs/workbench/api/common/extHostDocuments';
14-import { ExtHostCommands, CommandsConverter } from 'vs/workbench/api/common/extHostCommands';
15-import { ExtHostDiagnostics } from 'vs/workbench/api/common/extHostDiagnostics';
16-import * as extHostProtocol from './extHost.protocol';
17-import { regExpLeadsToEndlessLoop, regExpFlags } from 'vs/base/common/strings';
18-import { IPosition } from 'vs/editor/common/core/position';
19-import { IRange, Range as EditorRange } from 'vs/editor/common/core/range';
20-import { isFalsyOrEmpty, isNonEmptyArray, coalesce } from 'vs/base/common/arrays';
21-import { isObject } from 'vs/base/common/types';
22-import { ISelection, Selection } from 'vs/editor/common/core/selection';
23-import { ILogService } from 'vs/platform/log/common/log';
24-import { CancellationToken } from 'vs/base/common/cancellation';
25-import { ExtensionIdentifier, IExtensionDescription } from 'vs/platform/extensions/common/extensions';
26-import { IURITransformer } from 'vs/base/common/uriIpc';
27-import { DisposableStore } from 'vs/base/common/lifecycle';
28-import { VSBuffer } from 'vs/base/common/buffer';
29:import { encodeSemanticTokensDto } from 'vs/editor/common/services/semanticTokensDto';
30-import { IdGenerator } from 'vs/base/common/idGenerator';
31-import { IExtHostApiDeprecationService } from 'vs/workbench/api/common/extHostApiDeprecationService';
32-import { Cache } from './cache';
33-import { StopWatch } from 'vs/base/common/stopwatch';
34-import { isCancellationError, NotImplementedError } from 'vs/base/common/errors';
35-import { raceCancellationError } from 'vs/base/common/async';
36-import { isProposedApiEnabled } from 'vs/workbench/services/extensions/common/extensions';
37-import { IExtHostTelemetry } from 'vs/workbench/api/common/extHostTelemetry';
38-
39-// --- adapter
40-
41-class DocumentSymbolAdapter {
42-
43-	constructor(
44-		private readonly _documents: ExtHostDocuments,
45-		private readonly _provider: vscode.DocumentSymbolProvider
46-	) { }
47-
48-	async provideDocumentSymbols(resource: URI, token: CancellationToken): Promise<languages.DocumentSymbol[] | undefined> {
49-		const doc = this._documents.getDocument(resource);
50-		const value = await this._provider.provideDocumentSymbols(doc, token);
51-		if (isFalsyOrEmpty(value)) {
52-			return undefined;
53-		} else if (value![0] instanceof DocumentSymbol) {
54-			return (<DocumentSymbol[]>value).map(typeConvert.DocumentSymbol.from);
55-		} else {
56-			return DocumentSymbolAdapter._asDocumentSymbolTree(<SymbolInformation[]>value);
57-		}
58-	}
59-
60-	private static _asDocumentSymbolTree(infos: SymbolInformation[]): languages.DocumentSymbol[] {
61-		// first sort by start (and end) and then loop over all elements
62-		// and build a tree based on containment.
63-		infos = infos.slice(0).sort((a, b) => {
64-			let res = a.location.range.start.compareTo(b.location.range.start);
65-			if (res === 0) {
66-				res = b.location.range.end.compareTo(a.location.range.end);
67-			}
68-			return res;
69-		});
70-		const res: languages.DocumentSymbol[] = [];
71-		const parentStack: languages.DocumentSymbol[] = [];
72-		for (const info of infos) {
73-			const element: languages.DocumentSymbol = {
74-				name: info.name || '!!MISSING: name!!',
--
736:class SemanticTokensPreviousResult {
737-	constructor(
738-		readonly resultId: string | undefined,
739-		readonly tokens?: Uint32Array,
740-	) { }
741-}
742-
743:type RelaxedSemanticTokens = { readonly resultId?: string; readonly data: number[] };
744:type RelaxedSemanticTokensEdit = { readonly start: number; readonly deleteCount: number; readonly data?: number[] };
745:type RelaxedSemanticTokensEdits = { readonly resultId?: string; readonly edits: RelaxedSemanticTokensEdit[] };
746-
747:type ProvidedSemanticTokens = vscode.SemanticTokens | RelaxedSemanticTokens;
748:type ProvidedSemanticTokensEdits = vscode.SemanticTokensEdits | RelaxedSemanticTokensEdits;
749-
750:export class DocumentSemanticTokensAdapter {
751-
752:	private readonly _previousResults: Map<number, SemanticTokensPreviousResult>;
753-	private _nextResultId = 1;
754-
755-	constructor(
756-		private readonly _documents: ExtHostDocuments,
757:		private readonly _provider: vscode.DocumentSemanticTokensProvider,
758-	) {
759:		this._previousResults = new Map<number, SemanticTokensPreviousResult>();
760-	}
761-
762:	async provideDocumentSemanticTokens(resource: URI, previousResultId: number, token: CancellationToken): Promise<VSBuffer | null> {
763-		const doc = this._documents.getDocument(resource);
764-		const previousResult = (previousResultId !== 0 ? this._previousResults.get(previousResultId) : null);
765:		let value = typeof previousResult?.resultId === 'string' && typeof this._provider.provideDocumentSemanticTokensEdits === 'function'
766:			? await this._provider.provideDocumentSemanticTokensEdits(doc, previousResult.resultId, token)
767:			: await this._provider.provideDocumentSemanticTokens(doc, token);
768-
769-		if (previousResult) {
770-			this._previousResults.delete(previousResultId);
771-		}
772-		if (!value) {
773-			return null;
774-		}
775:		value = DocumentSemanticTokensAdapter._fixProvidedSemanticTokens(value);
776:		return this._send(DocumentSemanticTokensAdapter._convertToEdits(previousResult, value), value);
777-	}
778-
779-	async releaseDocumentSemanticColoring(semanticColoringResultId: number): Promise<void> {
780-		this._previousResults.delete(semanticColoringResultId);
781-	}
782-
783:	private static _fixProvidedSemanticTokens
...[950 characters omitted]...
tatic _isCorrectSemanticTokens(v: ProvidedSemanticTokens): v is vscode.SemanticTokens {
803-		return (v.data instanceof Uint32Array);
804-	}
805-
806:	private static _isSemanticTokensEdits(v: ProvidedSemanticTokens | ProvidedSemanticTokensEdits): v is ProvidedSemanticTokensEdits {
807:		return v && Array.isArray((v as ProvidedSemanticTokensEdits).edits);
808-	}
809-
810:	private static _isCorrectSemanticTokensEdits(v: ProvidedSemanticTokensEdits): v is vscode.SemanticTokensEdits {
811-		for (const edit of v.edits) {
812-			if (!(edit.data instanceof Uint32Array)) {
813-				return false;
814-			}
815-		}
816-		return true;
817-	}
818-
819:	private static _convertToEdits(previousResult: SemanticTokensPreviousResult | null | undefined, newResult: vscode.SemanticTokens | vscode.SemanticTokensEdits): vscode.SemanticTokens | vscode.SemanticTokensEdits {
820:		if (!DocumentSemanticTokensAdapter._isSemanticTokens(newResult)) {
821-			return newResult;
822-		}
823-		if (!previousResult || !previousResult.tokens) {
824-			return newResult;
825-		}
826-		const oldData = previousResult.tokens;
827-		const oldLength = oldData.length;
828-		const newData = newResult.data;
829-		const newLength = newData.length;
830-
831-		let commonPrefixLength = 0;
832-		const maxCommonPrefixLength = Math.min(oldLength, newLength);
833-		while (commonPrefixLength < maxCommonPrefixLength && oldData[commonPrefixLength] === newData[commonPrefixLength]) {
834-			commonPrefixLength++;
835-		}
836-
837-		if (commonPrefixLength === oldLength && commonPrefixLength === newLength) {
838-			// complete overlap!
839:			return new SemanticTokensEdits([], newResult.resultId);
840-		}
841-
842-		let commonSuffixLength = 0;
843-		const maxCommonSuffixLength = maxCommonPrefixLength - commonPrefixLength;
844-		while (commonSuffixLength < maxCommonSuffixLength && oldData[oldLength - commonSuffixLength - 1] === newData[newLength - commonSuffixLength - 1]) {
845-			commonSuffixLength++;
846-		}
847-
848:		return new SemanticTokensEdits([{
849-			start: commonPrefixLength,
850-			deleteCount: (oldLength - commonPrefixLength - commonSuffixLength),
851-			data: newData.subarray(commonPrefixLength, newLength - commonSuffixLength)
852-		}], newResult.resultId);
853-	}
854-
855:	private _send(value: vscode.SemanticTokens | vscode.SemanticTokensEdits, original: vscode.SemanticTokens | vscode.SemanticTokensEdits): VSBuffer | null {
856:		if (DocumentSemanticTokensAdapter._isSemanticTokens(value)) {
857-			const myId = this._nextResultId++;
858:			this._previousResults.set(myId, new SemanticTokensPreviousResult(value.resultId, value.data));
859:			return encodeSemanticTokensDto({
860-				id: myId,
861-				type: 'full',
862-				data: value.data
863-			});
864-		}
865-
866:		if (DocumentSemanticTokensAdapter._isSemanticTokensEdits(value)) {
867-			const myId = this._nextResultId++;
868:			if (DocumentSemanticTokensAdapter._isSemanticTokens(original)) {
869-				// store the original
870:				this._previousResults.set(myId, new SemanticTokensPreviousResult(original.resultId, original.data));
871-			} else {
872:				this._previousResults.set(myId, new SemanticTokensPreviousResult(value.resultId));
873-			}
874:			return encodeSemanticTokensDto({
875-				id: myId,
876-				type: 'delta',
877-				deltas: (value.edits || []).map(edit => ({ start: edit.start, deleteCount: edit.deleteCount, data: edit.data }))
878-			});
879-		}
880-
881-		return null;
882-	}
883-}
884-
885:export class DocumentRangeSemanticTokensAdapter {
886-
887-	constructor(
888-		private readonly _documents: ExtHostDocuments,
889:		private readonly _provider: vscode.DocumentRangeSemanticTokensProvider,
890-	) { }
891-
892:	async provideDocumentRangeSemanticTokens(resource: URI, range: IRange, token: CancellationToken): Promise<VSBuffer | null> {
893-		const doc = this._documents.getDocument(resource);
894:		const value = await this._provider.provideDocumentRangeSemanticTokens(doc, typeConvert.Range.to(range), token);
895-		if (!value) {
896-			return null;
897-		}
898-		return this._send(value);
899-	}
900-
901:	private _send(value: vscode.SemanticTokens): VSBuffer {
902:		return encodeSemanticTokensDto({
903-			id: 0,
904-			type: 'full',
905-			data: value.data
906-		});
907-	}
908-}
909-
910-class CompletionsAdapter {
911-
912-	static supportsResolving(provider: vscode.CompletionItemProvider): boolean {
913-		return typeof provider.resolveCompletionItem === 'function';
914-	}
915-
916-	private _cache = new Cache<vscode.CompletionItem>('CompletionItem');
917-	private _disposables = new Map<number, DisposableStore>();
918-
919-	constructor(
920-		private readonly _documents: ExtHostDocuments,
921-		private readonly _commands: CommandsConverter,
922-		private readonly _provider: vscode.CompletionItemProvider,
923-		private readonly _apiDeprecation: IExtHostApiDeprecationService,
924-		private readonly _extension: IExtensionDescription,
925-	) { }
926-
927-	async provideCompletionItems(resource: URI, position: IPosition, context: languages.CompletionContext, token: CancellationToken): Promise<extHostProtocol.ISuggestResultDto | undefined> {
928-
929-		const doc = this._documents.getDocument(resource);
930-		const pos = typeConvert.Position.to(position);
931-
932-		// The default insert/replace ranges. It's important to compute them
933-		// before asynchronously asking the provider for its results. See
934-		// https://github.com/microsoft/vscode/issues/83400#issuecomment-546851421
935-		const replaceRange = doc.getWordRangeAtPosition(pos) || new Range(pos, pos);
936-		const insertRange = replaceRange.with({ end: pos });
937-
938-		const sw = new StopWatch(true);
939-		const itemsOrList = await this._provider.provideCompletionItems(doc, pos, token, typeConvert.CompletionContext.to(context));
940-
941-		if (!itemsOrList) {
942-			// undefined and null are valid results
943-			return undefined;
944-		}
945-
946-		if (token.isCancellationRequested) {
947-			// cancelled -> return without further ado, esp no caching
--
1819:	| DocumentSemanticTokensAdapter | DocumentRangeSemanticTokensAdapter
1820-	| EvaluatableExpressionAdapter | InlineValuesAdapter
1821-	| LinkedEditingRangeAdapter | InlayHintsAdapter | InlineCompletionAdapter | InlineCompletionAdapterNew
1822-	| DocumentOnDropEditAdapter;
1823-
1824-class AdapterData {
1825-	constructor(
1826-		readonly adapter: Adapter,
1827-		readonly extension: IExtensionDescription
1828-	) { }
1829-}
1830-
1831-export class ExtHostLanguageFeatures implements extHostProtocol.ExtHostLanguageFeaturesShape {
1832-
1833-	private static _handlePool: number = 0;
1834-
1835-	private readonly _proxy: extHostProtocol.MainThreadLanguageFeaturesShape;
1836-	private readonly _adapter = new Map<number, AdapterData>();
1837-
1838-	constructor(
1839-		mainContext: extHostProtocol.IMainContext,
1840-		private readonly _uriTransformer: IURITransformer,
1841-		private readonly _documents: ExtHostDocuments,
1842-		private readonly _commands: ExtHostCommands,
1843-		private readonly _diagnostics: ExtHostDiagnostics,
1844-		private readonly _logService: ILogService,
1845-		private readonly _apiDeprecation: IExtHostApiDeprecationService,
1846-		private readonly _extensionTelemetry: IExtHostTelemetry
1847-	) {
1848-		this._proxy = mainContext.getProxy(extHostProtocol.MainContext.MainThreadLanguageFeatures);
1849-	}
1850-
1851-	private _transformDocumentSelector(selector: vscode.DocumentSelector): Array<extHostProtocol.IDocumentFilterDto> {
1852-		return typeConvert.DocumentSelector.from(selector, this._uriTransformer);
1853-	}
1854-
1855-	private _createDisposable(handle: number): Disposable {
1856-		return new Disposable(() => {
1857-			this._adapter.delete(handle);
1858-			this._proxy.$unregister(handle);
1859-		});
1860-	}
1861-
1862-	private _nextHandle(): number {
1863-		return ExtHostLanguageFeatures._handlePool++;
1864-	}
--
2190:	registerDocumentSemanticTokensProvider(extension: IExtensionDescription, selector: vscode.DocumentSelector, provider: vscode.DocumentSemanticTokensProvider, legend: vscode.SemanticTokensLegend): vscode.Disposable {
2191:		const handle = this._addNewAdapter(new DocumentSemanticTokensAdapter(this._documents, provider), extension);
2192:		const eventHandle = (typeof provider.onDidChangeSemanticTokens === 'function' ? this._nextHandle() : undefined);
2193:		this._proxy.$registerDocumentSemanticTokensProvider(handle, this._transformDocumentSelector(selector), legend, eventHandle);
3939-
3940-		constructor(start: number, deleteCount: number, data?: Uint32Array);
3941-	}
3942-
3943-	/**
3944-	 * The document semantic tokens provider interface defines the contract between extensions and
3945-	 * semantic tokens.
3946-	 */
3947-	export interface DocumentSemanticTokensProvider {
3948-		/**
3949-		 * An optional event to signal that the semantic tokens from this provider have changed.
3950-		 */
3951:		onDidChangeSemanticTokens?: Event<void>;
3952-
3953-		/**
3954-		 * Tokens in a file are represented as an array of integers. The position of each token is expressed relative to
3955-		 * the token before it, because most tokens remain stable relative to each other when edits are made in a file.
3956-		 *
3957-		 * ---
3958-		 * In short, each token takes 5 integers to represent, so a specific token `i` in the file consists of the following array indices:
3959-		 *  - at index `5*i`   - `deltaLine`: token line number, relative to the previous token
3960-		 *  - at index `5*i+1` - `deltaStart`: token start character, relative to the previous token (relative to 0 or the previous token's start if they are on the same line)
3961-		 *  - at index `5*i+2` - `length`: the length of the token. A token cannot be multiline.
3962-		 *  - at index `5*i+3` - `tokenType`: will be looked up in `SemanticTokensLegend.tokenTypes`. We currently ask that `tokenType` < 65536.
3963-		 *  - at index `5*i+4` - `tokenModifiers`: each set bit will be looked up in `SemanticTokensLegend.tokenModifiers`

~~~

**Solver note**

~~~
A provider change event that arrives mid-request is being dropped, since only content changes get remembered. Next I'll check the rest of the class and its tests.


~~~

#### 8. bash

~~~
cd /testbed; sed -n 640,812p src/vs/editor/common/services/modelService.ts; grep -n "all(\|has(\|onDidChange" -A14 src/vs/editor/common/languageFeatureRegistry.ts
~~~

**Result 8**

~~~
exit code 0, 0.7s
	}
}

export interface ILineSequence {
	getLineContent(lineNumber: number): string;
}

export const SEMANTIC_HIGHLIGHTING_SETTING_ID = 'editor.semanticHighlighting';

export function isSemanticColoringEnabled(model: ITextModel, themeService: IThemeService, configurationService: IConfigurationService): boolean {
	const setting = configurationService.getValue<IEditorSemanticHighlightingOptions>(SEMANTIC_HIGHLIGHTING_SETTING_ID, { overrideIdentifier: model.getLanguageId(), resource: model.uri })?.enabled;
	if (typeof setting === 'boolean') {
		return setting;
	}
	return themeService.getColorTheme().semanticHighlighting;
}

class SemanticColoringFeature extends Disposable {

	private readonly _watchers: Record<string, ModelSemanticColoring>;
	private readonly _semanticStyling: SemanticStyling;

	constructor(
		semanticStyling: SemanticStyling,
		@IModelService modelService: IModelService,
		@IThemeService themeService: IThemeService,
		@IConfigurationService configurationService: IConfigurationService,
		@ILanguageFeatureDebounceService languageFeatureDebounceService: ILanguageFeatureDebounceService,
		@ILanguageFeaturesService languageFeaturesService: ILanguageFeaturesService,
	) {
		super();
		this._watchers = Object.create(null);
		this._semanticStyling = semanticStyling;

		const register = (model: ITextModel) => {
			this._watchers[model.uri.toString()] = new ModelSemanticColoring(model, this._semanticStyling, themeService, languageFeatureDebounceService, languageFeaturesService);
		};
		const deregister = (model: ITextModel, modelSemanticColoring: ModelSemanticColoring) => {
			modelSemanticColoring.dispose();
			delete this._watchers[model.uri.toString()];
		};
		const handleSettingOrThemeChange = () => {
			for (const model of modelService.getModels()) {
				const curr = this._watchers[model.uri.toString()];
				if (isSemanticColoringEnabled(model, themeService, configurationService)) {
					if (!curr) {
						register(model);
					}
				} else {
					if (curr) {
						deregister(model, curr);
					}
				}
			}
		};
		this._register(modelService.onModelAdded((model) => {
			if (isSemanticColoringEnabled(model, themeService, configurationService)) {
				register(model);
			}
		}));
		this._register(modelService.onModelRemoved((model) => {
			const curr = this._watchers[model.uri.toString()];
			if (curr) {
				deregister(model, curr);
			}
		}));
		this._register(configurationService.onDidChangeConfiguration(e => {
			if (e.affectsConfiguration(SEMANTIC_HIGHLIGHTING_SETTING_ID)) {
				handleSettingOrThemeChange();
			}
		}));
		this._register(themeService.onDidColorThemeChange(handleSettingOrThemeChange));
	}

	override dispose(): void {
		// Dispose all watchers
		for (const watcher of Object.values(this._watchers)) {
			watcher.dispose();
		}
		super.dispose();
	}
}

class SemanticStyling extends Disposable {

	private _caches: WeakMap<DocumentTokensProvider, SemanticTokensProviderStyling>;

	constructor(
		private readonly _themeService: IThemeService,
		private readonly _languageService: ILanguageService,
		private readonly _logService: ILogService
	) {
		super();
		this._caches = new WeakMap<DocumentTokensProvider, SemanticTokensProviderStyling>();
		this._register(this._themeService.onDidColorThemeChange(() => {
			this._caches = new WeakMap<DocumentTokensProvider, SemanticTokensProviderStyling>();
		}));
	}

	public get(provider: DocumentTokensProvider): SemanticTokensProviderStyling {
		if (!this._caches.has(provider)) {
			this._caches.set(provider, new SemanticTokensProviderStyling(provider.getLegend(), this._themeService, this._languageService, this._logService));
		}
		return this._caches.get(provider)!;
	}
}

class SemanticTokensResponse {
	constructor(
		public readonly provider: DocumentSemanticTokensProvider,
		public readonly resultId: string | undefined,
		public readonly data: Uint32Array
	) { }

	public dispose(): void {
		this.provider.releaseDocumentSemanticTokens(this.resultId);
	}
}

export class ModelSemanticColoring extends Disposable {

	public static REQUEST_MIN_DELAY = 300;
	public static REQUEST_MAX_DELAY = 2000;

	private _isDisposed: boolean;
	private readonly _model: ITextModel;
	private readonly _semanticStyling: SemanticStyling;
	private readonly _provider: LanguageFeatureRegistry<DocumentSemanticTokensProvider>;
	private readonly _debounceInformation: IFeatureDebounceInformation;
	private readonly _fetchDocumentSemanticTokens: RunOnceScheduler;
	private _currentDocumentResponse: SemanticTokensResponse | null;
	private _currentDocumentRequestCancellationTokenSource: CancellationTokenSource | null;
	private _documentProvidersChangeListeners: IDisposable[];

	constructor(
		model: ITextModel,
		stylingProvider: SemanticStyling,
		@IThemeService themeService: IThemeService,
		@ILanguageFeatureDebounceService languageFeatureDebounceService: ILanguageFeatureDebounceService,
		@ILanguageFeaturesService languageFeaturesService: ILanguageFeaturesService,
	) {
		super();

		this._isDisposed = false;
		this._model = model;
		this._semanticStyling = stylingProvider;
		this._provider = languageFeaturesService.documentSemanticTokensProvider;
		this._debounceInformation = languageFeatureDebounceService.for(this._provider, 'DocumentSemanticTokens', { min: ModelSemanticColoring.REQUEST_MIN_DELAY, max: ModelSemanticColoring.REQUEST_MAX_DELAY });
		this._fetchDocumentSemanticTokens = this._register(new RunOnceScheduler(() => this._fetchDocumentSemanticTokensNow(), ModelSemanticColoring.REQUEST_MIN_DELAY));
		this._currentDocumentResponse = null;
		this._currentDocumentRequestCancellationTokenSource = null;
		this._documentProvidersChangeListeners = [];

		this._register(this._model.onDidChangeContent(() => {
			if (!this._fetchDocumentSemanticTokens.isScheduled()) {
				this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
			}
		}));
		this._register(this._model.onDidChangeLanguage(() => {
			// clear any outstanding state
			if (this._currentDocumentResponse) {
				this._currentDocumentResponse.dispose();
				this._currentDocumentResponse = null;
			}
			if (this._currentDocumentRequestCancellationTokenSource) {
				this._currentDocumentRequestCancellationTokenSource.cancel();
				this._currentDocumentRequestCancellationTokenSource = null;
			}
			this._setDocumentSemanticTokens(null, null, null, []);
			this._fetchDocumentSemanticTokens.schedule(0);
		}));

		const bindDocumentChangeListeners = () => {
59:	private readonly _onDidChange = new Emitter<number>();
60:	readonly onDidChange = this._onDidChange.event;
61-
62-	constructor(private readonly _notebookInfoResolver?: NotebookInfoResolver) { }
63-
64-	register(selector: LanguageSelector, provider: T): IDisposable {
65-
66-		let entry: Entry<T> | undefined = {
67-			selector,
68-			provider,
69-			_score: -1,
70-			_time: this._clock++
71-		};
72-
73-		this._entries.push(entry);
74-		this._lastCandidate = undefined;
75:		this._onDidChange.fire(this._entries.length);
76-
77-		return toDisposable(() => {
78-			if (entry) {
79-				const idx = this._entries.indexOf(entry);
80-				if (idx >= 0) {
81-					this._entries.splice(idx, 1);
82-					this._lastCandidate = undefined;
83:					this._onDidChange.fire(this._entries.length);
84-					entry = undefined;
85-				}
86-			}
87-		});
88-	}
89-
90:	has(model: ITextModel): boolean {
91:		return this.all(model).length > 0;
92-	}
93-
94:	all(model: ITextModel): T[] {
95-		if (!model) {
96-			return [];
97-		}
98-
99-		this._updateScores(model);
100-		const result: T[] = [];
101-
102-		// from registry
103-		for (const entry of this._entries) {
104-			if (entry._score > 0) {
105-				result.push(entry.provider);
106-			}
107-		}
108-

~~~

#### 9. bash

~~~
cd /testbed; grep -n "suite(\|test(" src/vs/editor/test/common/services/modelService.test.ts; awk '/^suite\(.ModelSemanticColoring/{p=1} /^function assertComputeEdits/{p=0} p' src/vs/editor/test/common/services/modelService.test.ts; grep -n "class RunOnceScheduler" -A75 src/vs/base/common/async.ts; node -v; cat src/tsconfig.json; cat .swcrc build/lib/tsb/*.ts 2>/dev/null | head -5; grep -n "swc" -r build/lib/compilation.ts build/gulpfile.js package.json; cat scripts/test.sh; ls node_modules/@swc
~~~

**Result 9**

~~~
exit code 0, 1.2s
45:suite('ModelService', () => {
67:	test('EOL setting respected depending on root', () => {
77:	test('_computeEdits no change', function () {
103:	test('_computeEdits first line changed', function () {
131:	test('_computeEdits EOL changed', function () {
157:	test('_computeEdits EOL and other change 1', function () {
193:	test('_computeEdits EOL and other change 2', function () {
220:	test('generated1', () => {
226:	test('generated2', () => {
232:	test('generated3', () => {
238:	test('generated4', () => {
244:	test('does insertions in the middle of the document', () => {
259:	test('does insertions at the end of the document', () => {
274:	test('does insertions at the beginning of the document', () => {
289:	test('does replacements', () => {
303:	test('does deletions', () => {
316:	test('does insert, replace, and delete', () => {
335:	test('maintains undo for same resource and same content', () => {
355:	test('maintains version id and alternative version id for same resource and same content', () => {
376:	test('does not maintain undo for same resource and different content', () => {
396:	test('setValue should clear undo stack', () => {
411:suite('ModelSemanticColoring', () => {
442:	test('DocumentSemanticTokens should be fetched when the result is empty if there are pending changes', async () => {
496:	test('issue #149412: VS Code hangs when bad semantic token data is received', async () => {
546:	test('DocumentSemanticTokens should be pick the token provider with actual items', async () => {
suite('ModelSemanticColoring', () => {

	const disposables = new DisposableStore();
	let modelService: IModelService;
	let languageService: ILanguageService;
	let languageFeaturesService: ILanguageFeaturesService;

	setup(() => {
		const configService = new TestConfigurationService({ editor: { semanticHighlighting: true } });
		const themeService = new TestThemeService();
		themeService.setTheme(new TestColorTheme({}, ColorScheme.DARK, true));
		const logService = new NullLogService();
		languageFeaturesService = new LanguageFeaturesService();
		modelService = disposables.add(new ModelService(
			configService,
			new TestTextResourcePropertiesService(configService),
			themeService,
			logService,
			new UndoRedoService(new TestDialogService(), new TestNotificationService()),
			disposables.add(new LanguageService()),
			new TestLanguageConfigurationService(),
			new LanguageFeatureDebounceService(logService),
			languageFeaturesService
		));
		languageService = disposables.add(new LanguageService(false));
	});

	teardown(() => {
		disposables.clear();
	});

	test('DocumentSemanticTokens should be fetched when the result is empty if there are pending changes', async () => {
		await runWithFakedTimers({}, async () => {

			disposables.add(languageService.registerLanguage({ id: 'testMode' }));

			const inFirstCall = new Barrier();
			const delayFirstResult = new Barrier();
			const secondResultProvided = new Barrier();
			let callCount = 0;

			disposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode', new class implements DocumentSemanticTokensProvider {
				getLegend(): SemanticTokensLegend {
					return { tokenTypes: ['class'], tokenModifiers: [] };
				}
				async provideDocumentSemanticTokens(model: ITextModel, lastResultId: string | null, token: CancellationToken): Promise<SemanticTokens | SemanticTokensEdits | null> {
					callCount++;
					if (callCount === 1) {
						assert.ok('called once');
						inFirstCall.open();
						await delayFirstResult.wait();
						await timeout(0); // wait for the simple scheduler to fire to check that we do actually get rescheduled
						return null;
					}
					if (callCount === 2) {
						assert.ok('called twice');
						secondResultProvided.open();
						return null;
					}
					assert.fail('Unexpected call');
				}
				releaseDocumentSemanticTokens(resultId: string | undefined): void {
				}
			}));

			const textModel = disposables.add(modelService.createModel('Hello world', languageService.createById('testMode')));

			// wait for the provider to be called
			await inFirstCall.wait();

			// the provider is now in the provide call
			// change the text buffer while the provider is running
			textModel.applyEdits([{ range: new Range(1, 1, 1, 1), text: 'x' }]);

			// let the provider finish its first result
			delayFirstResult.open();

			// we need to check that the provider is called again, even if it returns null
			await secondResultProvided.wait();

			// assert that it got called twice
			assert.strictEqual(callCount, 2);
		});
	});

	test('issue #149412: VS Code hangs when bad semantic token data is received', async () => {
		await runWithFakedTimers({}, async () => {

			disposables.add(languageService.registerLanguage({ id: 'testMode' }));

			let lastResult: SemanticTokens | SemanticTokensEdits | null = null;

			disposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode', new class implements DocumentSemanticTokensProvider {
				getLegend(): SemanticTokensLegend {
					return { tokenTypes: ['class'], tokenModifiers: [] };
				}
				async provideDocumentSemanticTokens(model: ITextModel, lastResultId: string | null, token: CancellationToken): Promise<SemanticTokens | SemanticTokensEdits | null> {
					if (!lastResultId) {
						// this is the first call
						lastResult = {
							resultId: '1',
							data: new Uint32Array([4294967293, 0, 7, 16, 0, 1, 4, 3, 11, 1])
						};
					} else {
						// this is the second call
						lastResult = {
							resultId: '2',
							edits: [{
								start: 4294967276,
								deleteCount: 0,
								data: new Uint32Array([2, 0, 3, 11, 0])
							}]
						};
					}
					return lastResult;
				}
				releaseDocumentSemanticTokens(resultId: string | undefined): void {
				}
			}));

			const textModel = disposables.add(modelService.createModel('', languageService.createById('testMode')));

			// wait for the semantic tokens to be fetched
			await Event.toPromise(textModel.onDidChangeTokens);
			assert.strictEqual(lastResult!.resultId, '1');

			// edit the text
			textModel.applyEdits([{ range: new Range(1, 1, 1, 1), text: 'foo' }]);

			// wait for the semantic tokens to be fetched again
			await Event.toPromise(textModel.onDidChangeTokens);
			assert.strictEqual(lastResult!.resultId, '2');
		});
	});

	test('DocumentSemanticTokens should be pick the token provider with actual items', async () => {
		await runWithFakedTimers({}, async () => {

			let callCount = 0;
			disposables.add(languageService.registerLanguage({ id: 'testMode2' }));
			disposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode2', new class implements DocumentSemanticTokensProvider {
				getLegend(): SemanticTokensLegend {
					return { tokenTypes: ['class1'], tokenModifiers: [] };
				}
				async provideDocumentSemanticTokens(model: ITextModel, lastResultId: string | null, token: CancellationToken): Promise<SemanticTokens | SemanticTokensEdits | null> {
					callCount++;
					// For a secondary request return a different value
					if (lastResultId) {
						return {
							data: new Uint32Array([2, 1, 1, 1, 1, 0, 2, 1, 1, 1])
						};
					}
					return {
						resultId: '1',
						data: new Uint32Array([0, 1, 1, 1, 1, 0, 2, 1, 1, 1])
					};
				}
				releaseDocumentSemanticTokens(resultId: string | undefined): void {
				}
			}));
			disposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode2', new class implements DocumentSemanticTokensProvider {
				getLegend(): SemanticTokensLegend {
					return { tokenTypes: ['class2'], tokenModifiers: [] };
				}
				async provideDocumentSemanticTokens(model: ITextModel, lastResultId: string | null, token: CancellationToken): Promise<SemanticTokens | SemanticTokensEdits | null> {
					callCount++;
					return null;
				}
				releaseDocumentSemanticTokens(resultId: string | undefined): void {
				}
			}));

			function toArr(arr: Uint32Array): number[] {
				const result: number[] = [];
				for (let i = 0; i < arr.length; i++) {
					result[i] = arr[i];
				}
				return result;
			}

			const textModel = modelService.createModel('Hello world 2', languageService.createById('testMode2'));
			try {
				let result = await getDocumentSemanticTokens(languageFeaturesService.documentSemanticTokensProvider, textModel, null, null, CancellationToken.None);
				assert.ok(result, `We should have tokens (1)`);
				assert.ok(result.tokens, `Tokens are found from multiple providers (1)`);
				assert.ok(isSemanticTokens(result.tokens), `Tokens are full (1)`);
				assert.ok(result.tokens.resultId, `Token result id found from multiple providers (1)`);
				assert.deepStrictEqual(toArr(result.tokens.data), [0, 1, 1, 1, 1, 0, 2, 1, 1, 1], `Token data returned for multiple providers (1)`);
				assert.deepStrictEqual(callCount, 2, `Called both token providers (1)`);
				assert.deepStrictEqual(result.provider.getLegend(), { tokenTypes: ['class1'], tokenModifiers: [] }, `Legend matches the tokens (1)`);

				// Make a second request. Make sure we get the secondary value
				result = await getDocumentSemanticTokens(languageFeaturesService.documentSemanticTokensProvider, textModel, result.provider, result.tokens.resultId, CancellationToken.None);
				assert.ok(result, `We should have tokens (2)`);
				assert.ok(result.tokens, `Tokens are found from multiple providers (2)`);
				assert.ok(isSemanticTokens(result.tokens), `Tokens are full (2)`);
				assert.ok(!result.tokens.resultId, `Token result id found from multiple providers (2)`);
				assert.deepStrictEqual(toArr(result.tokens.data), [2, 1, 1, 1, 1, 0, 2, 1, 1, 1], `Token data returned for multiple providers (2)`);
				assert.deepStrictEqual(callCount, 4, `Called both token providers (2)`);
				assert.deepStrictEqual(result.provider.getLegend(), { tokenTypes: ['class1'], tokenModifiers: [] }, `Legend matches the tokens (2)`);
			} finally {
				disposables.clear();

				// Wait for scheduler to finish
				await timeout(0);

				// Now dispose the text model
				textModel.dispose();
			}
		});
	});
});

822:export class RunOnceScheduler {
823-
824-	protected runner: ((...args: unknown[]) => void) | null;
825-
826-	private timeoutToken: any;
827-	private timeout: number;
828-	private timeoutHandler: () => void;
829-
830-	constructor(runner: (...args: any[]) => void, delay: number) {
831-		this.timeoutToken = -1;
832-		this.runner = runner;
833-		this.timeout = delay;
834-		this.timeoutHandler = this.onTimeout.bind(this);
835-	}
836-
837-	/**
838-	 * Dispose RunOnceScheduler
839-	 */
840-	dispose(): void {
841-		this.cancel();
842-		this.runner = null;
843-	}
844-
845-	/**
846-	 * Cancel current scheduled runner (if any).
847-	 */
848-	cancel(): void {
849-		if (this.isScheduled()) {
850-			clearTimeout(this.timeoutToken);
851-			this.timeoutToken = -1;
852-		}
853-	}
854-
855-	/**
856-	 * Cancel previous runner (if any) & schedule a new runner.
857-	 */
858-	schedule(delay = this.timeout): void {
859-		this.cancel();
860-		this.timeoutToken = setTimeout(this.timeoutHandler, delay);
861-	}
862-
863-	get delay(): number {
864-		return this.timeout;
865-	}
866-
867-	set delay(value: number) {
868-		this.timeout = value;
869-	}
870-
871-	/**
872-	 * Returns true if scheduled.
873-	 */
874-	isScheduled(): boolean {
875-		return this.timeoutToken !== -1;
876-	}
877-
878-	private onTimeout() {
879-		this.timeoutToken = -1;
880-		if (this.runner) {
881-			this.doRun();
882-		}
883-	}
884-
885-	protected doRun(): void {
886-		this.runner?.();
887-	}
888-}
889-
890-/**
891- * Same as `RunOnceScheduler`, but doesn't count the time spent in sleep mode.
892- * > **NOTE**: Only offers 1s resolution.
893- *
894- * When calling `setTimeout` with 3hrs, and putting the computer immediately to sleep
895- * for 8hrs, `setTimeout` will fire **as soon as the computer wakes from sleep**. But
896- * this scheduler will execute 3hrs **after waking the computer from sleep**.
897- */
v16.20.2
{
	"extends": "./tsconfig.base.json",
	"compilerOptions": {
		"removeComments": false,
		"preserveConstEnums": true,
		"sourceMap": false,
		"outDir": "../out/vs",
		"target": "es2021",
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
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

build/lib/compilation.ts:42:function createCompile(src: string, build: boolean, emitError: boolean, transpileOnly: boolean | { swc: boolean }) {
build/lib/compilation.ts:56:		transpileWithSwc: typeof transpileOnly !== 'boolean' && transpileOnly.swc
build/lib/compilation.ts:93:export function transpileTask(src: string, out: string, swc: boolean): () => NodeJS.ReadWriteStream {
build/lib/compilation.ts:97:		const transpile = createCompile(src, false, true, { swc });
build/gulpfile.js:23:const transpileClientSWCTask = task.define('transpile-client-swc', task.series(util.rimraf('out'), util.buildWebNodePaths('out'), transpileTask('src', 'out', true)));
package.json:102:    "@swc/cli": "0.1.57",
package.json:103:    "@swc/core": "1.2.245",
#!/usr/bin/env bash
set -e

if [[ "$OSTYPE" == "darwin"* ]]; then
	realpath() { [[ $1 = /* ]] && echo "$1" || echo "$PWD/${1#./}"; }
	ROOT=$(dirname $(dirname $(realpath "$0")))
else
	ROOT=$(dirname $(dirname $(readlink -f $0)))
	# --disable-dev-shm-usage: when run on docker containers where size of /dev/shm
	# partition < 64MB which causes OOM failure for chromium compositor that uses the partition for shared memory
	LINUX_EXTRA_ARGS="--disable-dev-shm-usage"
fi

cd $ROOT

if [[ "$OSTYPE" == "darwin"* ]]; then
	NAME=`node -p "require('./product.json').nameLong"`
	CODE="./.build/electron/$NAME.app/Contents/MacOS/Electron"
else
	NAME=`node -p "require('./product.json').applicationName"`
	CODE=".build/electron/$NAME"
fi

VSCODECRASHDIR=$ROOT/.build/crashes

# Node modules
test -d node_modules || yarn

# Get electron
yarn electron

# Unit Tests
if [[ "$OSTYPE" == "darwin"* ]]; then
	cd $ROOT ; ulimit -n 4096 ; \
		ELECTRON_ENABLE_LOGGING=1 \
		"$CODE" \
		test/unit/electron/index.js --crash-reporter-directory=$VSCODECRASHDIR "$@"
else
	cd $ROOT ; \
		ELECTRON_ENABLE_LOGGING=1 \
		"$CODE" \
		test/unit/electron/index.js --crash-reporter-directory=$VSCODECRASHDIR $LINUX_EXTRA_ARGS "$@"
fi
cli
core
core-linux-x64-gnu
core-linux-x64-musl

~~~

**Solver note**

~~~
Two cases beyond the exact issue path need tests: other triggers arriving mid-request get dropped by the same `return`, and provider listeners aren't rebound on a language change. I'm writing those tests first.


~~~

#### 10. bash

~~~
cd /testbed; cat src/vs/platform/theme/test/common/testThemeService.ts | sed -n 40,110p; grep -n "setMode\|setLanguage" src/vs/editor/common/services/model.ts src/vs/editor/common/model.ts src/vs/editor/common/services/modelService.ts
~~~

**Result 10**

~~~
exit code 0, 0.5s
	}
}

export class TestFileIconTheme implements IFileIconTheme {
	hasFileIcons = false;
	hasFolderIcons = false;
	hidesExplorerArrows = false;
}

export class UnthemedProductIconTheme implements IProductIconTheme {
	getIcon(contribution: IconContribution) {
		return undefined;
	}
}

export class TestThemeService implements IThemeService {

	declare readonly _serviceBrand: undefined;
	_colorTheme: IColorTheme;
	_fileIconTheme: IFileIconTheme;
	_productIconTheme: IProductIconTheme;
	_onThemeChange = new Emitter<IColorTheme>();
	_onFileIconThemeChange = new Emitter<IFileIconTheme>();
	_onProductIconThemeChange = new Emitter<IProductIconTheme>();

	constructor(theme = new TestColorTheme(), fileIconTheme = new TestFileIconTheme(), productIconTheme = new UnthemedProductIconTheme()) {
		this._colorTheme = theme;
		this._fileIconTheme = fileIconTheme;
		this._productIconTheme = productIconTheme;
	}

	getColorTheme(): IColorTheme {
		return this._colorTheme;
	}

	setTheme(theme: IColorTheme) {
		this._colorTheme = theme;
		this.fireThemeChange();
	}

	fireThemeChange() {
		this._onThemeChange.fire(this._colorTheme);
	}

	public get onDidColorThemeChange(): Event<IColorTheme> {
		return this._onThemeChange.event;
	}

	getFileIconTheme(): IFileIconTheme {
		return this._fileIconTheme;
	}

	public get onDidFileIconThemeChange(): Event<IFileIconTheme> {
		return this._onFileIconThemeChange.event;
	}

	getProductIconTheme(): IProductIconTheme {
		return this._productIconTheme;
	}

	public get onDidProductIconThemeChange(): Event<IProductIconTheme> {
		return this._onProductIconThemeChange.event;
	}
}
src/vs/editor/common/services/model.ts:25:	setMode(model: ITextModel, languageSelection: ILanguageSelection, source?: string): void;
src/vs/editor/common/model.ts:861:	setMode(languageId: string, source?: string): void;
src/vs/editor/common/services/modelService.ts:94:	public setLanguage(languageSelection: ILanguageSelection, source?: string): void {
src/vs/editor/common/services/modelService.ts:97:		this._languageSelectionListener = this._languageSelection.onDidChange(() => this.model.setMode(languageSelection.languageId, source));
src/vs/editor/common/services/modelService.ts:98:		this.model.setMode(languageSelection.languageId, source);
src/vs/editor/common/services/modelService.ts:301:			ModelService._setModelOptionsForModel(modelData.model, newOptions, oldOptions);
src/vs/editor/common/services/modelService.ts:305:	private static _setModelOptionsForModel(model: ITextModel, newOptions: ITextModelCreationOptions, currentOptions: ITextModelCreationOptions): void {
src/vs/editor/common/services/modelService.ts:394:						element.setModel(model);
src/vs/editor/common/services/modelService.ts:399:						element.setModel(model);
src/vs/editor/common/services/modelService.ts:509:			this.setMode(modelData.model, languageSelection);
src/vs/editor/common/services/modelService.ts:519:	public setMode(model: ITextModel, languageSelection: ILanguageSelection, source?: string): void {
src/vs/editor/common/services/modelService.ts:527:		modelData.setLanguage(languageSelection, source);
src/vs/editor/common/services/modelService.ts:590:						element.setModel(model.uri); // remove reference from text buffer instance
src/vs/editor/common/services/modelService.ts:597:						element.setModel(model.uri); // remove reference from text buffer instance
src/vs/editor/common/services/modelService.ts:638:		ModelService._setModelOptionsForModel(model, newOptions, oldOptions);

~~~

#### 11. edit

~~~
{
 "path": "src/vs/editor/test/common/services/modelService.test.ts",
 "old": "\ttest('DocumentSemanticTokens should be pick the token provider with actual items', async () => {",
 "new": "\tclass TestDocumentSemanticTokensProvider implements DocumentSemanticTokensProvider {\n\t\tprivate readonly _onDidChange = disposables.add(new Emitter<void>());\n\t\treadonly onDidChange = this._onDidChange.event;\n\t\tcallCount = 0;\n\n\t\tconstructor(\n\t\t\tprivate readonly _provide: (callCount: number, provider: TestDocumentSemanticTokensProvider) => Promise<SemanticTokens | SemanticTokensEdits | null>\n\t\t) { }\n\n\t\tfire(): void {\n\t\t\tthis._onDidChange.fire();\n\t\t}\n\t\tgetLegend(): SemanticTokensLegend {\n\t\t\treturn { tokenTypes: ['class'], tokenModifiers: [] };\n\t\t}\n\t\tprovideDocumentSemanticTokens(model: ITextModel, lastResultId: string | null, token: CancellationToken): Promise<SemanticTokens | SemanticTokensEdits | null> {\n\t\t\treturn this._provide(++this.callCount, this);\n\t\t}\n\t\treleaseDocumentSemanticTokens(resultId: string | undefined): void {\n\t\t}\n\t}\n\n\tasync function testChangeDuringFirstRequest(finishFirstRequest: () => SemanticTokens | SemanticTokensEdits | null, changeCount: number = 1): Promise<void> {\n\t\tawait runWithFakedTimers({}, async () => {\n\t\t\tdisposables.add(languageService.registerLanguage({ id: 'testMode' }));\n\t\t\tconst provider = new TestDocumentSemanticTokensProvider(async (callCount, provider) => {\n\t\t\t\tif (callCount === 1) {\n\t\t\t\t\tfor (let i = 0; i < changeCount; i++) {\n\t\t\t\t\t\tawait timeout(1000);\n\t\t\t\t\t\tprovider.fire();\n\t\t\t\t\t}\n\t\t\t\t\tawait timeout(1000);\n\t\t\t\t\treturn finishFirstRequest();\n\t\t\t\t}\n\t\t\t\treturn null;\n\t\t\t});\n\t\t\tdisposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode', provider));\n\t\t\tdisposables.add(modelService.createModel('Hello world', languageService.createById('testMode')));\n\n\t\t\tawait timeout(20000);\n\t\t\tassert.strictEqual(provider.callCount, 2);\n\t\t});\n\t}\n\n\ttest('issue #161573: onDidChangeSemanticTokens doesn\\'t consistently trigger provideDocumentSemanticTokens', async () => {\n\t\tawait testChangeDuringFirstRequest(() => null);\n\t});\n\n\ttest('issue #161573: provider change while a request is running which returns tokens', async () => {\n\t\tawait testChangeDuringFirstRequest(() => ({ resultId: '1', data: new Uint32Array([0, 0, 5, 0, 0]) }));\n\t});\n\n\ttest('issue #161573: provider change while a request is running which returns unusable edits', async () => {\n\t\tawait testChangeDuringFirstRequest(() => ({ resultId: '1', edits: [] }));\n\t});\n\n\ttest('issue #161573: provider change while a request is running which gets canceled', async () => {\n\t\tawait testChangeDuringFirstRequest(() => { throw canceled(); });\n\t});\n\n\ttest('issue #161573: multiple provider changes while a request is running lead to a single new request', async () => {\n\t\tawait testChangeDuringFirstRequest(() => null, 3);\n\t});\n\n\ttest('issue #161573: provider change while no request is running', async () => {\n\t\tawait runWithFakedTimers({}, async () => {\n\t\t\tdisposables.add(languageService.registerLanguage({ id: 'testMode' }));\n\t\t\tconst provider = new TestDocumentSemanticTokensProvider(async () => null);\n\t\t\tdisposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode', provider));\n\t\t\tdisposables.add(modelService.createModel('Hello world', languageService.createById('testMode')));\n\n\t\t\tawait timeout(20000);\n\t\t\tassert.strictEqual(provider.callCount, 1);\n\n\t\t\tprovider.fire();\n\t\t\tawait timeout(20000);\n\t\t\tassert.strictEqual(provider.callCount, 2);\n\t\t});\n\t});\n\n\ttest('issue #161573: provider registered while a request is running', async () => {\n\t\tawait runWithFakedTimers({}, async () => {\n\t\t\tdisposables.add(languageService.registerLanguage({ id: 'testMode' }));\n\t\t\tconst slowProvider = new TestDocumentSemanticTokensProvider(async () => { await timeout(5000); return null; });\n\t\t\tconst newProvider = new TestDocumentSemanticTokensProvider(async () => null);\n\t\t\tdisposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode', slowProvider));\n\t\t\tdisposables.add(modelService.createModel('Hello world', languageService.createById('testMode')));\n\n\t\t\tawait timeout(1000);\n\t\t\tassert.strictEqual(slowProvider.callCount, 1);\n\t\t\tdisposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode', newProvider));\n\n\t\t\tawait timeout(20000);\n\t\t\tassert.strictEqual(newProvider.callCount, 1);\n\t\t});\n\t});\n\n\ttest('issue #161573: theme change while a request is running', async () => {\n\t\tawait runWithFakedTimers({}, async () => {\n\t\t\tdisposables.add(languageService.registerLanguage({ id: 'testMode' }));\n\t\t\tconst provider = new TestDocumentSemanticTokensProvider(async () => { await timeout(5000); return null; });\n\t\t\tdisposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode', provider));\n\t\t\tdisposables.add(modelService.createModel('Hello world', languageService.createById('testMode')));\n\n\t\t\tawait timeout(1000);\n\t\t\tassert.strictEqual(provider.callCount, 1);\n\t\t\tthemeService.fireThemeChange();\n\n\t\t\tawait timeout(20000);\n\t\t\tassert.strictEqual(provider.callCount, 2);\n\t\t});\n\t});\n\n\ttest('issue #161573: provider change after the language of the model has changed', async () => {\n\t\tawait runWithFakedTimers({}, async () => {\n\t\t\tdisposables.add(languageService.registerLanguage({ id: 'testMode' }));\n\t\t\tdisposables.add(languageService.registerLanguage({ id: 'testMode2' }));\n\t\t\tconst provider1 = new TestDocumentSemanticTokensProvider(async () => null);\n\t\t\tconst provider2 = new TestDocumentSemanticTokensProvider(async () => null);\n\t\t\tdisposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode', provider1));\n\t\t\tdisposables.add(languageFeaturesService.documentSemanticTokensProvider.register('testMode2', provider2));\n\t\t\tconst textModel = disposables.add(modelService.createModel('Hello world', languageService.createById('testMode')));\n\n\t\t\tawait timeout(20000);\n\t\t\ttextModel.setMode('testMode2');\n\t\t\tawait timeout(20000);\n\t\t\tassert.deepStrictEqual([provider1.callCount, provider2.callCount], [1, 1]);\n\n\t\t\t// the provider of the new language is observed\n\t\t\tprovider2.fire();\n\t\t\tawait timeout(20000);\n\t\t\tassert.deepStrictEqual([provider1.callCount, provider2.callCount], [1, 2]);\n\n\t\t\t// the provider of the old language is no longer observed\n\t\t\tprovider1.fire();\n\t\t\tawait timeout(20000);\n\t\t\tassert.deepStrictEqual([provider1.callCount, provider2.callCount], [1, 2]);\n\t\t});\n\t});\n\n\ttest('DocumentSemanticTokens should be pick the token provider with actual items', async () => {"
}
~~~

**Result 11**

~~~
Edited src/vs/editor/test/common/services/modelService.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "src/vs/editor/test/common/services/modelService.test.ts",
 "old": "\tlet languageFeaturesService: ILanguageFeaturesService;\n\n\tsetup(() => {\n\t\tconst configService = new TestConfigurationService({ editor: { semanticHighlighting: true } });\n\t\tconst themeService = ",
 "new": "\tlet languageFeaturesService: ILanguageFeaturesService;\n\tlet themeService: TestThemeService;\n\n\tsetup(() => {\n\t\tconst configService = new TestConfigurationService({ editor: { semanticHighlighting: true } });\n\t\tthemeService = "
}
~~~

**Result 12**

~~~
Edited src/vs/editor/test/common/services/modelService.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "src/vs/editor/test/common/services/modelService.test.ts",
 "old": "import { Event } from 'vs/base/common/event';",
 "new": "import { canceled } from 'vs/base/common/errors';\nimport { Emitter, Event } from 'vs/base/common/event';"
}
~~~

**Result 13**

~~~
Edited src/vs/editor/test/common/services/modelService.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; git check-ignore out; (time timeout 900 node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js transpile-client-swc) 2>&1 | tail -15; ls out | head; node test/unit/node/index.js --help 2>&1 | head -5; npx mocha test/unit/node/index.js --delay --ui=tdd --timeout=5000 --exit --run src/vs/editor/test/common/services/modelService.test.ts 2>&1 | tail -90",
 "timeout_s": 1200
}
~~~

**Result 14**

~~~
exit code 0, 69.1s
[03:01:32] Using gulpfile /testbed/gulpfile.js
[03:01:32] Starting 'transpile-client-swc'...
[03:01:32] Starting clean-out ...
[03:01:32] Finished clean-out after 8 ms
[03:01:32] Starting build-web-node-paths ...
[03:01:32] Finished build-web-node-paths after 22 ms
[03:01:32] Starting transpile-client-swc ...
[03:01:33] Starting compilation...
[03:01:54] Finished compilation with 0 errors after 20247 ms
[03:01:54] Finished transpile-client-swc after 21781 ms
[03:01:54] Finished 'transpile-client-swc' after 22 s

real	0m58.454s
user	1m5.890s
sys	0m11.366s
bootstrap-amd.js
bootstrap-fork.js
bootstrap-node.js
bootstrap-window.js
bootstrap.js
buildfile.js
cli.js
main.js
server-cli.js
server-main.js
Run the Code tests. All mocha options apply.

Options:
  --build     Run from out-build          [boolean]
  --run       Run a single file           [string]
       issue #161573: provider change while a request is running which gets canceled:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

1 !== 2

      + expected - actual

      -1
      +2

      at /testbed/out/vs/editor/test/common/services/modelService.test.js:578:25
      at async runWithFakedTimers (out/vs/base/test/common/timeTravelScheduler.js:194:22)
      at async testChangeDuringFirstRequest (out/vs/editor/test/common/services/modelService.test.js:560:13)
      at async Context.<anonymous> (out/vs/editor/test/common/services/modelService.test.js:603:13)

  5) ModelSemanticColoring
       issue #161573: multiple provider changes while a request is running lead to a single new request:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

1 !== 2

      + expected - actual

      -1
      +2

      at /testbed/out/vs/editor/test/common/services/modelService.test.js:578:25
      at async runWithFakedTimers (out/vs/base/test/common/timeTravelScheduler.js:194:22)
      at async testChangeDuringFirstRequest (out/vs/editor/test/common/services/modelService.test.js:560:13)
      at async Context.<anonymous> (out/vs/editor/test/common/services/modelService.test.js:608:13)

  6) ModelSemanticColoring
       issue #161573: provider registered while a request is running:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

0 !== 1

      + expected - actual

      -0
      +1

      at /testbed/out/vs/editor/test/common/services/modelService.test.js:641:25
      at async runWithFakedTimers (out/vs/base/test/common/timeTravelScheduler.js:194:22)
      at async Context.<anonymous> (out/vs/editor/test/common/services/modelService.test.js:626:13)

  7) ModelSemanticColoring
       issue #161573: theme change while a request is running:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

1 !== 2

      + expected - actual

      -1
      +2

      at /testbed/out/vs/editor/test/common/services/modelService.test.js:659:25
      at async runWithFakedTimers (out/vs/base/test/common/timeTravelScheduler.js:194:22)
      at async Context.<anonymous> (out/vs/editor/test/common/services/modelService.test.js:645:13)

  8) ModelSemanticColoring
       issue #161573: provider change after the language of the model has changed:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

  [
    1,
+   1
-   2
  ]
      + expected - actual

       [
         1
      -  1
      +  2
       ]

      at /testbed/out/vs/editor/test/common/services/modelService.test.js:687:25
      at async runWithFakedTimers (out/vs/base/test/common/timeTravelScheduler.js:194:22)
      at async Context.<anonymous> (out/vs/editor/test/common/services/modelService.test.js:663:13)




~~~

**Solver note**

~~~
Eight new cases fail because a refetch gets dropped; I'm changing the fix so a fetch that comes due mid-request is queued and rerun when that request ends, covering the existing pendingChanges reschedule too.


~~~

#### 15. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\tprivate _currentDocumentRequestCancellationTokenSource: CancellationTokenSource | null;\n\tprivate _documentProvidersChangeListeners: IDisposable[];\n",
 "new": "\tprivate _currentDocumentRequestCancellationTokenSource: CancellationTokenSource | null;\n\t/**\n\t * Set when a fetch was due while a request was running, i.e. the\n\t * result of the running request might already be outdated.\n\t */\n\tprivate _fetchAgainAfterCurrentRequest: boolean;\n\tprivate _documentProvidersChangeListeners: IDisposable[];\n"
}
~~~

**Result 15**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\t\tthis._currentDocumentRequestCancellationTokenSource = null;\n\t\tthis._documentProvidersChangeListeners = [];\n\n\t\tthis._register(",
 "new": "\t\tthis._currentDocumentRequestCancellationTokenSource = null;\n\t\tthis._fetchAgainAfterCurrentRequest = false;\n\t\tthis._documentProvidersChangeListeners = [];\n\n\t\tconst bindDocumentChangeListeners = () => {\n\t\t\tdispose(this._documentProvidersChangeListeners);\n\t\t\tthis._documentProvidersChangeListeners = [];\n\t\t\tfor (const provider of this._provider.all(model)) {\n\t\t\t\tif (typeof provider.onDidChange === 'function') {\n\t\t\t\t\tthis._documentProvidersChangeListeners.push(provider.onDidChange(() => this._fetchDocumentSemanticTokens.schedule(0)));\n\t\t\t\t}\n\t\t\t}\n\t\t};\n\n\t\tthis._register("
}
~~~

**Result 16**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\t\t\tthis._setDocumentSemanticTokens(null, null, null, []);\n\t\t\tthis._fetchDocumentSemanticTokens.schedule(0);\n\t\t}));\n\n\t\tconst bindDocumentChangeListeners = () => {\n\t\t\tdispose(this._documentProvidersChangeListeners);\n\t\t\tthis._documentProvidersChangeListeners = [];\n\t\t\tfor (const provider of this._provider.all(model)) {\n\t\t\t\tif (typeof provider.onDidChange === 'function') {\n\t\t\t\t\tthis._documentProvidersChangeListeners.push(provider.onDidChange(() => this._fetchDocumentSemanticTokens.schedule(0)));\n\t\t\t\t}\n\t\t\t}\n\t\t};\n\t\tbindDocumentChangeListeners();",
 "new": "\t\t\tthis._setDocumentSemanticTokens(null, null, null, []);\n\t\t\t// a different set of providers might apply to the new language\n\t\t\tbindDocumentChangeListeners();\n\t\t\tthis._fetchDocumentSemanticTokens.schedule(0);\n\t\t}));\n\n\t\tbindDocumentChangeListeners();"
}
~~~

**Result 17**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\t\t\t// there is already a request running, let it finish...\n\t\t\treturn;\n\t\t}\n",
 "new": "\t\t\t// there is already a request running, let it finish and then fetch again\n\t\t\tthis._fetchAgainAfterCurrentRequest = true;\n\t\t\treturn;\n\t\t}\n\t\tthis._fetchAgainAfterCurrentRequest = false;\n"
}
~~~

**Result 18**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\t\tconst sw = new StopWatch(false);\n\t\trequest.then((res) => {\n\t\t\tthis._debounceInformation.update(this._model, sw.elapsed());\n\t\t\tthis._currentDocumentRequestCancellationTokenSource = null;\n\t\t\tcontentChangeListener.dispose();\n",
 "new": "\t\tconst onRequestFinished = () => {\n\t\t\tthis._currentDocumentRequestCancellationTokenSource = null;\n\t\t\tcontentChangeListener.dispose();\n\n\t\t\tif (this._fetchAgainAfterCurrentRequest && !this._isDisposed && !this._fetchDocumentSemanticTokens.isScheduled()) {\n\t\t\t\t// The content, the providers, etc. changed while the request was running\n\t\t\t\tthis._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));\n\t\t\t}\n\t\t};\n\n\t\tconst sw = new StopWatch(false);\n\t\trequest.then((res) => {\n\t\t\tthis._debounceInformation.update(this._model, sw.elapsed());\n\t\t\tonRequestFinished();\n"
}
~~~

**Result 19**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\t\t\tthis._currentDocumentRequestCancellationTokenSource = null;\n\t\t\tcontentChangeListener.dispose();\n\n\t\t\tif (pendingChanges.length > 0) {\n\t\t\t\t// More changes occurred while the request was running\n\t\t\t\tif (!this._fetchDocumentSemanticTokens.isScheduled()) {\n\t\t\t\t\tthis._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));\n\t\t\t\t}\n\t\t\t}\n\t\t});",
 "new": "\t\t\tonRequestFinished();\n\t\t});"
}
~~~

**Result 20**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\t\tconst rescheduleIfNeeded = () => {\n\t\t\tif (pendingChanges.length > 0 && !this._fetchDocumentSemanticTokens.isScheduled()) {\n\t\t\t\tthis._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));\n\t\t\t}\n\t\t};\n\n",
 "new": ""
}
~~~

**Result 21**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\t\t\tthis._model.tokenization.setSemanticTokens(null, true);\n\t\t\trescheduleIfNeeded();\n\t\t\treturn;",
 "new": "\t\t\tthis._model.tokenization.setSemanticTokens(null, true);\n\t\t\treturn;"
}
~~~

**Result 22**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\t\t\tthis._model.tokenization.setSemanticTokens(null, true);\n\t\t}\n\n\t\trescheduleIfNeeded();\n\t}",
 "new": "\t\t\tthis._model.tokenization.setSemanticTokens(null, true);\n\t\t}\n\t}"
}
~~~

**Result 23**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/vs/editor/common/services/modelService.ts",
 "old": "\t\t\t\t// We need to:\n\t\t\t\t// 1. Adjust incoming semantic tokens\n\t\t\t\t// 2. Request them again\n",
 "new": "\t\t\t\t// They will be requested again, but until then we need to adjust them\n"
}
~~~

**Result 24**

~~~
Edited src/vs/editor/common/services/modelService.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/vs/editor/test/common/services/modelService.test.ts",
 "old": "issue #161573: ",
 "new": "",
 "replace_all": true
}
~~~

**Result 25**

~~~
Edited src/vs/editor/test/common/services/modelService.test.ts (9 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. bash

~~~
{
 "command": "cd /testbed; git diff src/vs/editor/common; node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js transpile-client-swc >/dev/null 2>&1; for t in src/vs/editor/test/common/services/modelService.test.ts src/vs/editor/test/common/services/getSemanticTokens.test.ts src/vs/editor/test/common/services/semanticTokensProviderStyling.test.ts; do npx mocha test/unit/node/index.js --delay --ui=tdd --timeout=5000 --exit --run $t 2>&1 | tail -45; done; (time timeout 1500 node --max_old_space_size=6000 node_modules/.bin/tsc -p src/tsconfig.json --noEmit --skipLibCheck) 2>&1 | tail -20; npx eslint src/vs/editor/common/services/modelService.ts src/vs/editor/test/common/services/modelService.test.ts 2>&1 | tail; git status --short",
 "timeout_s": 1800
}
~~~

**Result 26**

~~~
exit code 0, 542.6s
diff --git a/src/vs/editor/common/services/modelService.ts b/src/vs/editor/common/services/modelService.ts
index c03821b7b0c..96434b1857c 100644
--- a/src/vs/editor/common/services/modelService.ts
+++ b/src/vs/editor/common/services/modelService.ts
@@ -769,6 +769,11 @@ export class ModelSemanticColoring extends Disposable {
    private readonly _fetchDocumentSemanticTokens: RunOnceScheduler;
    private _currentDocumentResponse: SemanticTokensResponse | null;
    private _currentDocumentRequestCancellationTokenSource: CancellationTokenSource | null;
+	/**
+	 * Set when a fetch was due while a request was running, i.e. the
+	 * result of the running request might already be outdated.
+	 */
+	private _fetchAgainAfterCurrentRequest: boolean;
    private _documentProvidersChangeListeners: IDisposable[];

    constructor(
@@ -788,8 +793,19 @@ export class ModelSemanticColoring extends Disposable {
        this._fetchDocumentSemanticTokens = this._register(new RunOnceScheduler(() => this._fetchDocumentSemanticTokensNow(), ModelSemanticColoring.REQUEST_MIN_DELAY));
        this._currentDocumentResponse = null;
        this._currentDocumentRequestCancellationTokenSource = null;
+		this._fetchAgainAfterCurrentRequest = false;
        this._documentProvidersChangeListeners = [];

+		const bindDocumentChangeListeners = () => {
+			dispose(this._documentProvidersChangeListeners);
+			this._documentProvidersChangeListeners = [];
+			for (const provider of this._provider.all(model)) {
+				if (typeof provider.onDidChange === 'function') {
+					this._documentProvidersChangeListeners.push(provider.onDidChange(() => this._fetchDocumentSemanticTokens.schedule(0)));
+				}
+			}
+		};
+
        this._register(this._model.onDidChangeContent(() => {
            if (!this._fetchDocumentSemanticTokens.isScheduled()) {
                this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
@@ -806,18 +822,11 @@ export class ModelSemanticColoring extends Disposable {
                this._currentDocumentRequestCancellationTokenSource = null;
            }
            this._setDocumentSemanticTokens(null, null, null, []);
+			// a different set of providers might apply to the new language
+			bindDocumentChangeListeners();
            this._fetchDocumentSemanticTokens.schedule(0);
        }));

-		const bindDocumentChangeListeners = () => {
-			dispose(this._documentProvidersChangeListeners);
-			this._documentProvidersChangeListeners = [];
-			for (const provider of this._provider.all(model)) {
-				if (typeof provider.onDidChange === 'function') {
-					this._documentProvidersChangeListeners.push(provider.onDidChange(() => this._fetchDocumentSemanticTokens.schedule(0)));
-				}
-			}
-		};
        bindDocumentChangeListeners();
        this._register(this._provider.onDidChange(() => {
            bindDocumentChangeListeners();
@@ -850,9 +859,11 @@ export class ModelSemanticColoring extends Disposable {

    private _fetchDocumentSemanticTokensNow(): void {
        if (this._currentDocumentRequestCancellationTokenSource) {
-			// there is already a request running, let it finish...
+			// there is already a request running, let it finish and then fetch again
+			this._fetchAgainAfterCurrentRequest = true;
            return;
        }
+		this._fetchAgainAfterCurrentRequest = false;

        if (!hasDocumentSemanticTokensProvider(this._provider, this._model)) {
            // there is no provider
@@ -874,11 +885,20 @@ export class ModelSemanticColoring extends Disposable {
            pendingChanges.push(e);
        });

+		const onRequestFinished = () => {
+			this._currentDocumentRequestCancellationTokenSource = null;
+			contentChangeListener.dispose();
+
+			if (this._fetchAgainAfterCurrentRequest && !this._isDisposed && !this._fetchDocumentSemanticTokens.isScheduled()) {
+				// The content, the providers, etc. changed while the request was running
+				this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
+			}
+		};
+
        const sw = new StopWatch(false);
        request.then((res) => {
            this._debounceInformation.update(this._model, sw.elapsed());
-			this._currentDocumentRequestCancellationTokenSource = null;
-			contentChangeListener.dispose();
+			onRequestFinished();

            if (!res) {
                this._setDocumentSemanticTokens(null, null, null, pendingChanges);
@@ -895,15 +915,7 @@ export class ModelSemanticColoring extends Disposable {

            // Semantic tokens eats up all errors and considers errors to mean that the result is temporarily not available
            // The API does not have a special error kind to express this...
-			this._currentDocumentRequestCancellationTokenSource = null;
-			contentChangeListener.dispose();
-
-			if (pendingChanges.length > 0) {
-				// More changes occurred while the request was running
-				if (!this._fetchDocumentSemanticTokens.isScheduled()) {
-					this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
-				}
-			}
+			onRequestFinished();
        });
    }

@@ -917,12 +929,6 @@ export class ModelSemanticColoring extends Disposable {

    private _setDocumentSemanticTokens(provider: DocumentSemanticTokensProvider | null, tokens: SemanticTokens | SemanticTokensEdits | null, styling: SemanticTokensProviderStyling | null, pendingChanges: IModelContentChangedEvent[]): void {
        const currentResponse = this._currentDocumentResponse;
-		const rescheduleIfNeeded = () => {
-			if (pendingChanges.length > 0 && !this._fetchDocumentSemanticTokens.isScheduled()) {
-				this._fetchDocumentSemanticTokens.schedule(this._debounceInformation.get(this._model));
-			}
-		};
-
        if (this._currentDocumentResponse) {
            this._currentDocumentResponse.dispose();
            this._currentDocumentResponse = null;
@@ -940,7 +946,6 @@ export class ModelSemanticColoring extends Disposable {
        }
        if (!tokens) {
            this._model.tokenization.setSemanticTokens(null, true);
-			rescheduleIfNeeded();
            return;
        }

@@ -1011,9 +1016,7 @@ export class ModelSemanticColoring extends Disposable {
            // Adjust incoming semantic tokens
            if (pendingChanges.length > 0) {
                // More changes occurred while the request was running
-				// We need to:
-				// 1. Adjust incoming semantic tokens
-				// 2. Request them again
+				// They will be requested again, but until then we need to adjust them
                for (const change of pendingChanges) {
                    for (const area of result) {
                        for (const singleChange of change.changes) {
@@ -1027,7 +1030,5 @@ export class ModelSemanticColoring extends Disposable {
        } else {
            this._model.tokenization.setSemanticTokens(null, true);
        }
-
-		rescheduleIfNeeded();
    }
 }


  ModelService
    ✔ EOL setting respected depending on root
    ✔ _computeEdits no change
    ✔ _computeEdits first line changed
    ✔ _computeEdits EOL changed
    ✔ _computeEdits EOL and other change 1
    ✔ _computeEdits EOL and other change 2
    ✔ generated1
    ✔ generated2
    ✔ generated3
    ✔ generated4
    ✔ does insertions in the middle of the document
    ✔ does insertions at the end of the document
    ✔ does insertions at the beginning of the document
    ✔ does replacements
    ✔ does deletions
    ✔ does insert, replace, and delete
    ✔ maintains undo for same resource and same content
    ✔ maintains version id and alternative version id for same resource and same content
    ✔ does not maintain undo for same resource and different content
    ✔ setValue should clear undo stack

  ModelSemanticColoring
    ✔ DocumentSemanticTokens should be fetched when the result is empty if there are pending changes
Invalid semantic tokens edit detected (previousResultId: 1, resultId: 2) at edit #0: The provided start offset 4294967276 is outside the previous data (length 10).
    ✔ issue #149412: VS Code hangs when bad semantic token data is received
    ✔ onDidChangeSemanticTokens doesn't consistently trigger provideDocumentSemanticTokens
    ✔ provider change while a request is running which returns tokens
    ✔ provider change while a request is running which returns unusable edits
    ✔ provider change while a request is running which gets canceled
    ✔ multiple provider changes while a request is running lead to a single new request
    ✔ provider change while no request is running
    ✔ provider registered while a request is running
    ✔ theme change while a request is running
    ✔ provider change after the language of the model has changed
    ✔ DocumentSemanticTokens should be pick the token provider with actual items

  Errors
    ✔ should not have unexpected errors in tests


  33 passing (750ms)



  getSemanticTokens
    ✔ issue #136540: semantic highlighting flickers

  Errors
    ✔ should not have unexpected errors in tests


  2 passing (52ms)



  ModelService
Overlapping semantic tokens detected at lineNumber 3, column 37
    ✔ issue #134973: invalid semantic tokens should be handled better
Semantic token with invalid length detected at lineNumber 1, column 16
Overlapping semantic tokens detected at lineNumber 1, column 10
    ✔ issue #148651: VSCode UI process can hang if a semantic token with negative values is returned by language service
Overlapping semantic tokens detected at lineNumber 1, column 9
    ✔ issue #149130: vscode freezes because of Bracket Pair Colorization

  Errors
    ✔ should not have unexpected errors in tests


  4 passing (86ms)

src/vs/platform/environment/test/node/argv.test.ts(116,4): error TS2322: Type 'Subcommand<any>' is not assignable to type 'Subcommand<{ testArg?: string | undefined; _: string[]; } | undefined>'.
  Types of property 'options' are incompatible.
    Type 'OptionDescriptions<Required<any>>' is missing the following properties from type 'OptionDescriptions<Required<{ testArg?: string | undefined; _: string[]; }>>': testArg, _
src/vs/platform/environment/test/node/argv.test.ts(146,4): error TS2322: Type 'Subcommand<any>' is not assignable to type 'Subcommand<{ testArg?: string | undefined; testX?: boolean | undefined; _: string[]; } | undefined>'.
  Types of property 'options' are incompatible.
    Type 'OptionDescriptions<Required<any>>' is missing the following properties from type 'OptionDescriptions<Required<{ testArg?: string | undefined; testX?: boolean | undefined; _: string[]; }>>': testArg, testX, _

real	6m57.663s
user	7m7.300s
sys	0m17.471s
 M src/vs/editor/common/services/modelService.ts
 M src/vs/editor/test/common/services/modelService.test.ts

~~~

#### 27. bash

~~~
cd /testbed; rm -rf out; git status --short --ignored | grep -v node_modules | head
~~~

**Result 27**

~~~
exit code 0, 5.6s
 M src/vs/editor/common/services/modelService.ts
 M src/vs/editor/test/common/services/modelService.test.ts
!! .build/
!! build/.yarnrc

~~~

**Assistant**

~~~
Firing `onDidChangeSemanticTokens` now always leads to a new `provideDocumentSemanticTokens` call, even if the event arrives while an earlier request is still running. The fix is in `src/vs/editor/common/services/modelService.ts`.

**Cause:** VS Code runs one semantic tokens request per document at a time. If the event fired during a request, the refetch was dropped, because only text edits made during a request led to another one. In the issue, the event fires right after an edit, when VS Code's own request is usually still running. The manual command works because nothing is running by then.

**What changed:**
- **Refetch after the current request:** a refetch that comes due during a request is now remembered and run once that request ends, whether it returns tokens, returns nothing or fails. Several events during one request cause a single extra call. The same rule now covers text edits, newly registered providers and theme changes.
- **Language changes:** when a document's language changes, VS Code now listens to the new language's provider. Before, it kept listening to the old one, so the new provider's events were ignored.

The follow-up call uses the normal delay between requests, so it isn't immediate. A provider that fires the event every time it is asked for tokens will now be asked repeatedly; before, those events were dropped.

**Tests:** I added nine cases to `modelService.test.ts`. Eight failed before the fix, and the ninth checks that firing the event with no request running still works. All of them now pass, along with the existing tests in that file and the two related semantic token test files. I didn't run the full test suite or try this in a running VS Code with an extension.

Lint is clean. The type-check reports two errors, both in `argv.test.ts`, which I didn't touch. No public types or `.d.ts` files needed to change.
~~~

Session completed.
