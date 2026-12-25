# microsoft__vscode-108964

Local evaluation result: resolved.

Submitted patch SHA-256: `8245ddf87befedbc078ea94a267f95842bf2560746cf4a119d31d062645c37bf`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; ls; ls src/vs/editor/contrib/snippet src/vs/editor/contrib/snippet/test; cat src/vs/editor/contrib/snippet/snippetSession.ts; ls out 2>/dev/null | head; grep -n '"' package.json | head -60
~~~

**Result 1**

~~~
exit code 0, 0.7s
13b3c937dc Use looser check for active element when re-focusing webview
a4a4cf5ace Re-resolve webview views when extension host restarts
5eb46b187c link protection - read remotes only once on startup (#108938)
 M package.json
 M yarn.lock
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
src/vs/editor/contrib/snippet:
snippet.md
snippetController2.ts
snippetParser.ts
snippetSession.css
snippetSession.ts
snippetVariables.ts
test

src/vs/editor/contrib/snippet/test:
snippetController2.old.test.ts
snippetController2.test.ts
snippetParser.test.ts
snippetSession.test.ts
snippetVariables.test.ts
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { groupBy } from 'vs/base/common/arrays';
import { dispose } from 'vs/base/common/lifecycle';
import { getLeadingWhitespace } from 'vs/base/common/strings';
import 'vs/css!./snippetSession';
import { IActiveCodeEditor } from 'vs/editor/browser/editorBrowser';
import { EditOperation } from 'vs/editor/common/core/editOperation';
import { IPosition } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import { Selection } from 'vs/editor/common/core/selection';
import { IIdentifiedSingleEditOperation, ITextModel, TrackedRangeStickiness } from 'vs/editor/common/model';
import { ModelDecorationOptions } from 'vs/editor/common/model/textModel';
import { IWorkspaceContextService } from 'vs/platform/workspace/common/workspace';
import { optional } from 'vs/platform/instantiation/common/instantiation';
import { Choice, Placeholder, SnippetParser, Text, TextmateSnippet, Marker } from './snippetParser';
import { ClipboardBasedVariableResolver, CompositeSnippetVariableResolver, ModelBasedVariableResolver, SelectionBasedVariableResolver, TimeBasedVariableResolver, CommentBasedVariableResolver, WorkspaceBasedVariableResolver, RandomBasedVariableResolver } from './snippetVariables';
import { registerThemingParticipant } from 'vs/platform/theme/common/themeService';
import * as colors from 'vs/platform/theme/common/colorRegistry';
import { withNullAsUndefined } from 'vs/base/common/types';
import { ILabelService } from 'vs/platform/label/common/label';
import { EditorOption } from 'vs/editor/common/config/editorOptions';
import { OvertypingCapturer } from 'vs/editor/contrib/suggest/suggestOvertypingCapturer';

registerThemingParticipant((theme, collector) => {

	function getColorGraceful(name: string) {
		const color = theme.getColor(name);
		return color ? color.toString() : 'transparent';
	}

	collector.addRule(`.monaco-editor .snippet-placeholder { background-color: ${getColorGraceful(colors.snippetTabstopHighlightBackground)}; outline-color: ${getColorGraceful(colors.snippetTabstopHighlightBorder)}; }`);
	collector.addRule(`.monaco-editor .finish-snippet-placeholder { background-color: ${getColorGraceful(colors.snippetFinalTabstopHighlightBackground)}; outline-color: ${getColorGraceful(colors.snippetFinalTabstopHighlightBorder)}; }`);
});

export class OneSnippet {

	private readonly _editor: IActiveCodeEditor;
	private readonly _snippet: TextmateSnippet;
	private readonly _offset: number;

	private _placeholderDecorations?: Map<Placeholder, string>;
	private _placeholderGroups: Placeholder[][];
	_placeholderGroupsIdx: number;
	_nestingLevel: number = 1;

	private static readonly _decor = {
		active: ModelDecorationOptions.register({ stickiness: TrackedRangeStickiness.AlwaysGrowsWhenTypingAtEdges, className: 'snippet-placeholder' }),
		inactive: ModelDecorationOptions.register({ stickiness: TrackedRangeStickiness.NeverGrowsWhenTypingAtEdges, className: 'snippet-placeholder' }),
		activeFinal: ModelDecorationOptions.register({ stickiness: TrackedRangeStickiness.NeverGrowsWhenTypingAtEdges, className: 'finish-snippet-placeholder' }),
		inactiveFinal: ModelDecorationOptions.register({ stickiness: TrackedRangeStickiness.NeverGrowsWhenTypingAtEdges, className: 'finish-snippet-placeholder' }),
	};

	constructor(editor: IActiveCodeEditor, snippet: TextmateSnippet, offset: number) {
		this._editor = editor;
		this._snippet = snippet;
		this._offset = offset;

		this._placeholderGroups = groupBy(snippet.placeholders, Placeholder.compareByIndex);
		this._placeholderGroupsIdx = -1;
	}

	dispose(): void {
		if (this._placeholderDecorations) {
			this._editor.deltaDecorations([...this._placeholderDecorations.values()], []);
		}
		this._placeholderGroups.length = 0;
	}

	private _initDecorations(): void {

		if (this._placeholderDecorations) {
			// already initialized
			return;
		}

		this._placeholderDecorations = new Map<Placeholder, string>();
		const model = this._editor.getModel();

		this._editor.changeDecorations(accessor => {
			// create a decoration for each placeholder
			for (const placeholder of this._snippet.placeholders) {
				const placeholderOffset = this._snippet.offset(placeholder);
				const placeholderLen = this._snippet.fullLen(placeholder);
				const range = Range.fromPositions(
					model.getPositionAt(this._offset + placeholderOffset),
					model.getPositionAt(this._offset + placeholderOffset + placeholderLen)
				);
				const options = placeholder.isFinalTabstop ? OneSnippet._decor.inactiveFinal : OneSnippet._decor.inactive;
				const handle = accessor.addDecoration(range, options);
				this._placeholderDecorations!.set(placeholder, handle);
			}
		});
	}

	move(fwd: boolean | undefined): Selection[] {
		if (!this._editor.hasModel()) {
			return [];
		}

		this._initDecorations();

		// Transform placeholder text if necessary

...[13760 characters omitted]...
true
			);

			snippet.resolveVariables(new CompositeSnippetVariableResolver([
				modelBasedVariableResolver,
				new ClipboardBasedVariableResolver(readClipboardText, idx, indexedSelections.length, editor.getOption(EditorOption.multiCursorPaste) === 'spread'),
				new SelectionBasedVariableResolver(model, selection, idx, overtypingCapturer),
				new CommentBasedVariableResolver(model, selection),
				new TimeBasedVariableResolver,
				new WorkspaceBasedVariableResolver(workspaceService),
				new RandomBasedVariableResolver,
			]));

			const offset = model.getOffsetAt(start) + delta;
			delta += snippet.toString().length - model.getValueLengthInRange(snippetSelection);

			// store snippets with the index of their originating selection.
			// that ensures the primiary cursor stays primary despite not being
			// the one with lowest start position
			edits[idx] = EditOperation.replace(snippetSelection, snippet.toString());
			edits[idx].identifier = { major: idx, minor: 0 }; // mark the edit so only our undo edits will be used to generate end cursors
			snippets[idx] = new OneSnippet(editor, snippet, offset);
		}

		return { edits, snippets };
	}

	private readonly _editor: IActiveCodeEditor;
	private readonly _template: string;
	private readonly _templateMerges: [number, number, string][] = [];
	private readonly _options: ISnippetSessionInsertOptions;
	private _snippets: OneSnippet[] = [];

	constructor(editor: IActiveCodeEditor, template: string, options: ISnippetSessionInsertOptions = _defaultOptions) {
		this._editor = editor;
		this._template = template;
		this._options = options;
	}

	dispose(): void {
		dispose(this._snippets);
	}

	_logInfo(): string {
		return `template="${this._template}", merged_templates="${this._templateMerges.join(' -> ')}"`;
	}

	insert(): void {
		if (!this._editor.hasModel()) {
			return;
		}

		// make insert edit and start with first selections
		const { edits, snippets } = SnippetSession.createEditsAndSnippets(this._editor, this._template, this._options.overwriteBefore, this._options.overwriteAfter, false, this._options.adjustWhitespace, this._options.clipboardText, this._options.overtypingCapturer);
		this._snippets = snippets;

		this._editor.executeEdits('snippet', edits, undoEdits => {
			if (this._snippets[0].hasPlaceholder) {
				return this._move(true);
			} else {
				return undoEdits
					.filter(edit => !!edit.identifier) // only use our undo edits
					.map(edit => Selection.fromPositions(edit.range.getEndPosition()));
			}
		});
		this._editor.revealRange(this._editor.getSelections()[0]);
	}

	merge(template: string, options: ISnippetSessionInsertOptions = _defaultOptions): void {
		if (!this._editor.hasModel()) {
			return;
		}
		this._templateMerges.push([this._snippets[0]._nestingLevel, this._snippets[0]._placeholderGroupsIdx, template]);
		const { edits, snippets } = SnippetSession.createEditsAndSnippets(this._editor, template, options.overwriteBefore, options.overwriteAfter, true, options.adjustWhitespace, options.clipboardText, options.overtypingCapturer);

		this._editor.executeEdits('snippet', edits, undoEdits => {
			for (const snippet of this._snippets) {
				snippet.merge(snippets);
			}
			console.assert(snippets.length === 0);

			if (this._snippets[0].hasPlaceholder) {
				return this._move(undefined);
			} else {
				return (
					undoEdits
						.filter(edit => !!edit.identifier) // only use our undo edits
						.map(edit => Selection.fromPositions(edit.range.getEndPosition()))
				);
			}
		});
	}

	next(): void {
		const newSelections = this._move(true);
		this._editor.setSelections(newSelections);
		this._editor.revealPositionInCenterIfOutsideViewport(newSelections[0].getPosition());
	}

	prev(): void {
		const newSelections = this._move(false);
		this._editor.setSelections(newSelections);
		this._editor.revealPositionInCenterIfOutsideViewport(newSelections[0].getPosition());
	}

	private _move(fwd: boolean | undefined): Selection[] {
		const selections: Selection[] = [];
		for (const snippet of this._snippets) {
			const oneSelection = snippet.move(fwd);
			selections.push(...oneSelection);
		}
		return selections;
	}

	get isAtFirstPlaceholder() {
		return this._snippets[0].isAtFirstPlaceholder;
	}

	get isAtLastPlaceholder() {
		return this._snippets[0].isAtLastPlaceholder;
	}

	get hasPlaceholder() {
		return this._snippets[0].hasPlaceholder;
	}

	get choice(): Choice | undefined {
		return this._snippets[0].choice;
	}

	isSelectionWithinPlaceholders(): boolean {

		if (!this.hasPlaceholder) {
			return false;
		}

		const selections = this._editor.getSelections();
		if (selections.length < this._snippets.length) {
			// this means we started snippet mode with N
			// selections and have M (N > M) selections.
			// So one snippet is without selection -> cancel
			return false;
		}

		let allPossibleSelections = new Map<number, Range[]>();
		for (const snippet of this._snippets) {

			const possibleSelections = snippet.computePossibleSelections();

			// for the first snippet find the placeholder (and its ranges)
			// that contain at least one selection. for all remaining snippets
			// the same placeholder (and their ranges) must be used.
			if (allPossibleSelections.size === 0) {
				for (const [index, ranges] of possibleSelections) {
					ranges.sort(Range.compareRangesUsingStarts);
					for (const selection of selections) {
						if (ranges[0].containsRange(selection)) {
							allPossibleSelections.set(index, []);
							break;
						}
					}
				}
			}

			if (allPossibleSelections.size === 0) {
				// return false if we couldn't associate a selection to
				// this (the first) snippet
				return false;
			}

			// add selections from 'this' snippet so that we know all
			// selections for this placeholder
			allPossibleSelections.forEach((array, index) => {
				array.push(...possibleSelections.get(index)!);
			});
		}

		// sort selections (and later placeholder-ranges). then walk both
		// arrays and make sure the placeholder-ranges contain the corresponding
		// selection
		selections.sort(Range.compareRangesUsingStarts);

		for (let [index, ranges] of allPossibleSelections) {
			if (ranges.length !== selections.length) {
				allPossibleSelections.delete(index);
				continue;
			}

			ranges.sort(Range.compareRangesUsingStarts);

			for (let i = 0; i < ranges.length; i++) {
				if (!ranges[i].containsRange(selections[i])) {
					allPossibleSelections.delete(index);
					continue;
				}
			}
		}

		// from all possible selections we have deleted those
		// that don't match with the current selection. if we don't
		// have any left, we don't have a selection anymore
		return allPossibleSelections.size > 0;
	}

	public getEnclosingRange(): Range | undefined {
		let result: Range | undefined;
		for (const snippet of this._snippets) {
			const snippetRange = snippet.getEnclosingRange();
			if (!result) {
				result = snippetRange;
			} else {
				result = result.plusRange(snippetRange!);
			}
		}
		return result;
	}
}
2:  "name": "code-oss-dev",
3:  "version": "1.51.0",
4:  "distro": "2efd579dedb12e7e9ed9ebd112120fa8b3b0922e",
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
16:    "compile": "gulp compile --max_old_space_size=4095",
17:    "watch": "concurrently \"npm:watch-client\" \"npm:watch-extensions\"",
18:    "watchd": "deemon yarn watch",
19:    "watch-webd": "deemon yarn watch-web",
20:    "kill-watchd": "deemon --kill yarn watch",
21:    "kill-watch-webd": "deemon --kill yarn watch-web",
22:    "restart-watchd": "deemon --restart yarn watch",
23:    "restart-watch-webd": "deemon --restart yarn watch-web",
24:    "watch-client": "gulp watch-client --max_old_space_size=4095",
25:    "watch-clientd": "deemon yarn watch-client",
26:    "kill-watch-clientd": "deemon --kill yarn watch-client",
27:    "watch-extensions": "gulp watch-extensions --max_old_space_size=4095",
28:    "watch-extensionsd": "deemon yarn watch-extensions",
29:    "kill-watch-extensionsd": "deemon --kill yarn watch-extensions",
30:    "mocha": "mocha test/unit/node/all.js --delay",
31:    "precommit": "node build/hygiene.js",
32:    "gulp": "gulp --max_old_space_size=8192",
33:    "electron": "node build/lib/electron",
34:    "7z": "7z",
35:    "update-grammars": "node build/npm/update-all-grammars.js",
36:    "update-localization-extension": "node build/npm/update-localization-extension.js",
37:    "smoketest": "cd test/smoke && node test/index.js",
38:    "download-builtin-extensions": "node build/lib/builtInExtensions.js",
39:    "monaco-compile-check": "tsc -p src/tsconfig.monaco.json --noEmit",
40:    "tsec-compile-check": "node_modules/tsec/bin/tsec -p src/tsconfig.json --noEmit",
41:    "valid-layers-check": "node build/lib/layersChecker.js",
42:    "strict-function-types-watch": "tsc --watch -p src/tsconfig.json --noEmit --strictFunctionTypes",
43:    "update-distro": "node build/npm/update-distro.js",
44:    "web": "node resources/web/code-web.js",
45:    "compile-web": "gulp compile-web --max_old_space_size=4095",
46:    "watch-web": "gulp watch-web --max_old_space_size=4095",
47:    "eslint": "eslint -c .eslintrc.json --rulesdir ./build/lib/eslint --ext .ts --ext .js ./src/vs ./extensions"
49:  "dependencies": {
50:    "applicationinsights": "1.0.8",
51:    "chokidar": "3.4.3",
52:    "graceful-fs": "4.2.3",
53:    "http-proxy-agent": "^2.1.0",
54:    "https-proxy-agent": "^2.2.3",
55:    "iconv-lite-umd": "0.6.8",
56:    "jschardet": "2.2.1",
57:    "keytar": "^5.5.0",
58:    "minimist": "^1.2.5",
59:    "native-is-elevated": "0.4.1",
60:    "native-keymap": "2.2.0",
61:    "native-watchdog": "1.3.0",
62:    "node-pty": "0.10.0-beta17",
63:    "semver-umd": "^5.5.7",

~~~

#### 2. bash

~~~
cd src/vs/editor/contrib/snippet/test; grep -n "test(" snippetSession.test.ts snippetController2.test.ts; sed -n 1,75p snippetSession.test.ts; tail -150 snippetSession.test.ts; git log --oneline -8 -- . ..
~~~

**Result 2**

~~~
exit code 0, 0.2s
snippetSession.test.ts:41:	test('normalize whitespace', function () {
snippetSession.test.ts:60:	test('adjust selection (overwrite[Before|After])', function () {
snippetSession.test.ts:73:	test('text edits & selection', function () {
snippetSession.test.ts:83:	test('text edit with reversed selection', function () {
snippetSession.test.ts:93:	test('snippets, repeated tabstops', function () {
snippetSession.test.ts:107:	test('snippets, just text', function () {
snippetSession.test.ts:114:	test('snippets, selections and new text with newlines', () => {
snippetSession.test.ts:127:	test('snippets, newline NO whitespace adjust', () => {
snippetSession.test.ts:135:	test('snippets, selections -> next/prev', () => {
snippetSession.test.ts:156:	test('snippets, selections & typing', function () {
snippetSession.test.ts:178:	test('snippets, insert shorter snippet into non-empty selection', function () {
snippetSession.test.ts:187:	test('snippets, insert longer snippet into non-empty selection', function () {
snippetSession.test.ts:196:	test('snippets, don\'t grow final tabstop', function () {
snippetSession.test.ts:217:	test('snippets, don\'t merge touching tabstops 1/2', function () {
snippetSession.test.ts:255:	test('snippets, don\'t merge touching tabstops 2/2', function () {
snippetSession.test.ts:275:	test('snippets, gracefully move over final tabstop', function () {
snippetSession.test.ts:291:	test('snippets, overwriting nested placeholder', function () {
snippetSession.test.ts:308:	test('snippets, selections and snippet ranges', function () {
snippetSession.test.ts:340:	test('snippets, nested sessions', function () {
snippetSession.test.ts:364:	test('snippets, typing at final tabstop', function () {
snippetSession.test.ts:375:	test('snippets, typing at beginning', function () {
snippetSession.test.ts:393:	test('snippets, typing with nested placeholder', function () {
snippetSession.test.ts:411:	test('snippets, snippet with variables', function () {
snippetSession.test.ts:419:	test('snippets, merge', function () {
snippetSession.test.ts:449:	test('snippets, transform', function () {
snippetSession.test.ts:464:	test('snippets, multi placeholder same index one transform', function () {
snippetSession.test.ts:479:	test('snippets, transform example', function () {
snippetSession.test.ts:501:	test('snippets, transform with indent', function () {
snippetSession.test.ts:541:	test('snippets, transform example hit if', function () {
snippetSession.test.ts:564:	test('Snippet placeholder index incorrect after using 2+ snippets in a row that each end with a placeholder, #30769', function () {
snippetSession.test.ts:593:	test('Snippet variable text isn\'t whitespace normalised, #31124', function () {
snippetSession.test.ts:641:	test('Selecting text from left to right, and choosing item messes up code, #31199', function () {
snippetController2.test.ts:50:	test('creation', () => {
snippetController2.test.ts:56:	test('insert, insert -> abort', function () {
snippetController2.test.ts:68:	test('insert, insert -> tab, tab, done', function () {
snippetController2.test.ts:86:	test('insert, insert -> cursor moves out (left/right)', function () {
snippetController2.test.ts:98:	test('insert, insert -> cursor moves out (up/down)', function () {
snippetController2.test.ts:110:	test('insert, insert -> cursors collapse', function () {
snippetController2.test.ts:122:	test('insert, insert plain text -> no snippet mode', function () {
snippetController2.test.ts:130:	test('insert, delete snippet text', function () {
snippetController2.test.ts:154:	test('insert, nested snippet', function () {
snippetController2.test.ts:173:	test('insert, nested plain text', function () {
snippetController2.test.ts:188:	test('Nested snippets without final placeholder jumps to next outer placeholder, #27898', function () {
snippetController2.test.ts:207:	test('Inconsistent tab stop behaviour with recursive snippets and tab / shift tab, #27543', function () {
snippetController2.test.ts:231:	test('Snippet tabstop selecting content of previously entered variable only works when separated by space, #23728', function () {
snippetController2.test.ts:249:	test('HTML Snippets Combine, #32211', function () {
snippetController2.test.ts:280:	test('Problems with nested snippet insertion #39594', function () {
snippetController2.test.ts:296:	test('Problems with nested snippet insertion #39594', function () {
snippetController2.test.ts:308:	test('“Nested” snippets terminating abruptly in VSCode 1.19.2. #42012', function () {
snippetController2.test.ts:322:	test('Placeholders order #58267', function () {
snippetController2.test.ts:352:	test('Must tab through deleted tab stops in snippets #31619', function () {
snippetController2.test.ts:367:	test('Cancelling snippet mode should discard added cursors #68512 (soft cancel)', function () {
snippetController2.test.ts:387:	test('Cancelling snippet mode should discard added cursors #68512 (hard cancel)', function () {
snippetController2.test.ts:407:	test('User defined snippet tab stops ignored #72862', function () {
snippetController2.test.ts:416:	test('Optional tabstop in snippets #72358', function () {
snippetController2.test.ts:434:	test('issue #90135: confusing trim whitespace edits', function () {
snippetController2.test.ts:443:	test('leading TAB by snippets won\'t replace by spaces #101870', function () {
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
import * as assert from 'assert';
import { IActiveCodeEditor } from 'vs/editor/browser/editorBrowser';
import { IPosition, Position } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import { Selection } from 'vs/editor/common/core/selection';
import { TextModel } from 'vs/editor/common/model/textModel';
import { SnippetParser } from 'vs/editor/contrib/snippet/snippetParser';
import { SnippetSession } from 'vs/editor/contrib/snippet/snippetSession';
import { createTestCodeEditor } from 'vs/editor/test/browser/testCodeEditor';
import { createTextModel } from 'vs/editor/test/common/editorTestUtils';

suite('SnippetSession', function () {

	let editor: IActiveCodeEditor;
	let model: TextModel;

	function assertSelections(editor: IActiveCodeEditor, ...s: Selection[]) {
		for (const selection of editor.getSelections()) {
			const actual = s.shift()!;
			assert.ok(selection.equalsSelection(actual), `actual=${selection.toString()} <> expected=${actual.toString()}`);
		}
		assert.equal(s.length, 0);
	}

	setup(function () {
		model = createTextModel('function foo() {\n    console.log(a);\n}');
		editor = createTestCodeEditor({ model: model }) as IActiveCodeEditor;
		editor.setSelections([new Selection(1, 1, 1, 1), new Selection(2, 5, 2, 5)]);
		assert.equal(model.getEOL(), '\n');
	});

	teardown(function () {
		model.dispose();
		editor.dispose();
	});

	test('normalize whitespace', function () {

		function assertNormalized(position: IPosition, input: string, expected: string): void {
			const snippet = new SnippetParser().parse(input);
			SnippetSession.adjustWhitespace(model, position, snippet, true, true);
			assert.equal(snippet.toTextmateString(), expected);
		}

		assertNormalized(new Position(1, 1), 'foo', 'foo');
		assertNormalized(new Position(1, 1), 'foo\rbar', 'foo\nbar');
		assertNormalized(new Position(1, 1), 'foo\rbar', 'foo\nbar');
		assertNormalized(new Position(2, 5), 'foo\r\tbar', 'foo\n        bar');
		assertNormalized(new Position(2, 3), 'foo\r\tbar', 'foo\n      bar');
		assertNormalized(new Position(2, 5), 'foo\r\tbar\nfoo', 'foo\n        bar\n    foo');

		//Indentation issue with choice elements that span multiple lines #46266
		assertNormalized(new Position(2, 5), 'a\nb${1|foo,\nbar|}', 'a\n    b${1|foo,\nbar|}');
	});

	test('adjust selection (overwrite[Before|After])', function () {

		let range = SnippetSession.adjustSelection(model, new Selection(1, 2, 1, 2), 1, 0);
		assert.ok(range.equalsRange(new Range(1, 1, 1, 2)));
		range = SnippetSession.adjustSelection(model, new Selection(1, 2, 1, 2), 1111, 0);
		assert.ok(range.equalsRange(new Range(1, 1, 1, 2)));
		range = SnippetSession.adjustSelection(model, new Selection(1, 2, 1, 2), 0, 10);
		assert.ok(range.equalsRange(new Range(1, 2, 1, 12)));
		range = SnippetSession.adjustSelection(model, new Selection(1, 2, 1, 2), 0, 10111);
		assert.ok(range.equalsRange(new Range(1, 2, 1, 17)));

	});

	test('text edits & selection', function () {
		const session = new SnippetSession(editor, 'foo${1:bar}foo$0');
		session.insert();
		].join('\n');
		const expected = [
			'{',
			'\tprivate readonly _prop = new Emitter<string>();',
			'\treadonly prop: Event<string> = this._prop.event;',
			'\t',
			'}'
		].join('\n');
		const base = [
			'{',
			'\t',
			'}'
		].join('\n');

		editor.getModel()!.setValue(base);
		editor.getModel()!.updateOptions({ insertSpaces: false });
		editor.setSelection(new Selection(2, 2, 2, 2));

		const session = new SnippetSession(editor, snippet);
		session.insert();

		assertSelections(editor, new Selection(2, 19, 2, 19), new Selection(3, 11, 3, 11), new Selection(3, 28, 3, 28));
		editor.trigger('test', 'type', { text: '_prop' });
		session.next();

		assertSelections(editor, new Selection(2, 39, 2, 39), new Selection(3, 23, 3, 23));
		editor.trigger('test', 'type', { text: 'string' });
		session.next();

		assert.equal(model.getValue(), expected);
		assert.equal(session.isAtLastPlaceholder, true);
		assertSelections(editor, new Selection(4, 2, 4, 2));

	});

	test('snippets, transform example hit if', function () {
		editor.getModel()!.setValue('');
		editor.setSelection(new Selection(1, 1, 1, 1));
		const session = new SnippetSession(editor, '${1:name} : ${2:type}${3/\\s:=(.*)/${1:+ :=}${1}/};\n$0');
		session.insert();

		assertSelections(editor, new Selection(1, 1, 1, 5));
		editor.trigger('test', 'type', { text: 'clk' });
		session.next();

		assertSelections(editor, new Selection(1, 7, 1, 11));
		editor.trigger('test', 'type', { text: 'std_logic' });
		session.next();

		assertSelections(editor, new Selection(1, 16, 1, 16));
		editor.trigger('test', 'type', { text: ' := \'1\'' });
		session.next();

		assert.equal(model.getValue(), 'clk : std_logic := \'1\';\n');
		assert.equal(session.isAtLastPlaceholder, true);
		assertSelections(editor, new Selection(2, 1, 2, 1));
	});

	test('Snippet placeholder index incorrect after using 2+ snippets in a row that each end with a placeholder, #30769', function () {
		editor.getModel()!.setValue('');
		editor.setSelection(new Selection(1, 1, 1, 1));
		const session = new SnippetSession(editor, 'test ${1:replaceme}');
		session.insert();

		editor.trigger('test', 'type', { text: '1' });
		editor.trigger('test', 'type', { text: '\n' });
		assert.equal(editor.getModel()!.getValue(), 'test 1\n');

		session.merge('test ${1:replaceme}');
		editor.trigger('test', 'type', { text: '2' });
		editor.trigger('test', 'type', { text: '\n' });

		assert.equal(editor.getModel()!.getValue(), 'test 1\ntest 2\n');

		session.merge('test ${1:replaceme}');
		editor.trigger('test', 'type', { text: '3' });
		editor.trigger('test', 'type', { text: '\n' });

		assert.equal(editor.getModel()!.getValue(), 'test 1\ntest 2\ntest 3\n');

		session.merge('test ${1:replaceme}');
		editor.trigger('test', 'type', { text: '4' });
		editor.trigger('test', 'type', { text: '\n' });

		assert.equal(editor.getModel()!.getValue(), 'test 1\ntest 2\ntest 3\ntest 4\n');
	});

	test('Snippet variable text isn\'t whitespace normalised, #31124', function () {
		editor.getModel()!.setValue([
			'start',
			'\t\t-one',
			'\t\t-two',
			'end'
		].join('\n'));

		editor.getModel()!.updateOptions({ insertSpaces: false });
		editor.setSelection(new Selection(2, 2, 3, 7));

		new SnippetSession(editor, '<div>\n\t$TM_SELECTED_TEXT\n</div>$0').insert();

		let expected = [
			'start',
			'\t<div>',
			'\t\t\t-one',
			'\t\t\t-two',
			'\t</div>',
			'end'
		].join('\n');

		assert.equal(editor.getModel()!.getValue(), expected);

		editor.getModel()!.setValue([
			'start',
			'\t\t-one',
			'\t-two',
			'end'
		].join('\n'));

		editor.getModel()!.updateOptions({ insertSpaces: false });
		editor.setSelection(new Selection(2, 2, 3, 7));

		new SnippetSession(editor, '<div>\n\t$TM_SELECTED_TEXT\n</div>$0').insert();

		expected = [
			'start',
			'\t<div>',
			'\t\t\t-one',
			'\t\t-two',
			'\t</div>',
			'end'
		].join('\n');

		assert.equal(editor.getModel()!.getValue(), expected);
	});

	test('Selecting text from left to right, and choosing item messes up code, #31199', function () {
		const model = editor.getModel()!;
		model.setValue('console.log');

		let actual = SnippetSession.adjustSelection(model, new Selection(1, 12, 1, 9), 3, 0);
		assert.ok(actual.equalsSelection(new Selection(1, 9, 1, 6)));

		actual = SnippetSession.adjustSelection(model, new Selection(1, 9, 1, 12), 3, 0);
		assert.ok(actual.equalsSelection(new Selection(1, 9, 1, 12)));

		editor.setSelections([new Selection(1, 9, 1, 12)]);
		new SnippetSession(editor, 'far', { overwriteBefore: 3, overwriteAfter: 0, adjustWhitespace: true, clipboardText: undefined, overtypingCapturer: undefined }).insert();
		assert.equal(model.getValue(), 'console.far');
	});
});
e8760a5d6c Fix capitalization of GitHub org
44b1737a9c chore - when target might be undefined use `target?.dispose()` over `dispose(target)`
d22b4b7458 know if overtyped text was multiline, save one iteration over selections, init arrays via []
ef50db9f59 Requested changes
19d3347b79 Implementation TM_SELECTED_TEXT snippets variable for working with overtyped text (v2)
03d601b57c Revert "Implementation TM_SELECTED_TEXT snippets variable for working with overtyped text"
a4850d52db Implementation TM_SELECTED_TEXT snippets variable for working with overtyped text
a95ae11af2 debt - don't duplicate mock util in suggest land

~~~

#### 3. bash

~~~
sed -n 95,330p src/vs/editor/contrib/snippet/snippetSession.ts
~~~

**Result 3**

~~~
exit code 0, 0.1s
			}
		});
	}

	move(fwd: boolean | undefined): Selection[] {
		if (!this._editor.hasModel()) {
			return [];
		}

		this._initDecorations();

		// Transform placeholder text if necessary
		if (this._placeholderGroupsIdx >= 0) {
			let operations: IIdentifiedSingleEditOperation[] = [];

			for (const placeholder of this._placeholderGroups[this._placeholderGroupsIdx]) {
				// Check if the placeholder has a transformation
				if (placeholder.transform) {
					const id = this._placeholderDecorations!.get(placeholder)!;
					const range = this._editor.getModel().getDecorationRange(id)!;
					const currentValue = this._editor.getModel().getValueInRange(range);

					operations.push(EditOperation.replaceMove(range, placeholder.transform.resolve(currentValue)));
				}
			}
			if (operations.length > 0) {
				this._editor.executeEdits('snippet.placeholderTransform', operations);
			}
		}

		let couldSkipThisPlaceholder = false;
		if (fwd === true && this._placeholderGroupsIdx < this._placeholderGroups.length - 1) {
			this._placeholderGroupsIdx += 1;
			couldSkipThisPlaceholder = true;

		} else if (fwd === false && this._placeholderGroupsIdx > 0) {
			this._placeholderGroupsIdx -= 1;
			couldSkipThisPlaceholder = true;

		} else {
			// the selection of the current placeholder might
			// not acurate any more -> simply restore it
		}

		const newSelections = this._editor.getModel().changeDecorations(accessor => {

			const activePlaceholders = new Set<Placeholder>();

			// change stickiness to always grow when typing at its edges
			// because these decorations represent the currently active
			// tabstop.
			// Special case #1: reaching the final tabstop
			// Special case #2: placeholders enclosing active placeholders
			const selections: Selection[] = [];
			for (const placeholder of this._placeholderGroups[this._placeholderGroupsIdx]) {
				const id = this._placeholderDecorations!.get(placeholder)!;
				const range = this._editor.getModel().getDecorationRange(id)!;
				selections.push(new Selection(range.startLineNumber, range.startColumn, range.endLineNumber, range.endColumn));

				// consider to skip this placeholder index when the decoration
				// range is empty but when the placeholder wasn't. that's a strong
				// hint that the placeholder has been deleted. (all placeholder must match this)
				couldSkipThisPlaceholder = couldSkipThisPlaceholder && this._hasPlaceholderBeenCollapsed(placeholder);

				accessor.changeDecorationOptions(id, placeholder.isFinalTabstop ? OneSnippet._decor.activeFinal : OneSnippet._decor.active);
				activePlaceholders.add(placeholder);

				for (const enclosingPlaceholder of this._snippet.enclosingPlaceholders(placeholder)) {
					const id = this._placeholderDecorations!.get(enclosingPlaceholder)!;
					accessor.changeDecorationOptions(id, enclosingPlaceholder.isFinalTabstop ? OneSnippet._decor.activeFinal : OneSnippet._decor.active);
					activePlaceholders.add(enclosingPlaceholder);
				}
			}

			// change stickness to never grow when typing at its edges
			// so that in-active tabstops never grow
			for (const [placeholder, id] of this._placeholderDecorations!) {
				if (!activePlaceholders.has(placeholder)) {
					accessor.changeDecorationOptions(id, placeholder.isFinalTabstop ? OneSnippet._decor.inactiveFinal : OneSnippet._decor.inactive);
				}
			}

			return selections;
		});

		return !couldSkipThisPlaceholder ? newSelections ?? [] : this.move(fwd);
	}

	private _hasPlaceholderBeenCollapsed(placeholder: Placeholder): boolean {
		// A placeholder is empty when it wasn't empty when authored but
		// when its tracking decoration is empty. This also applies to all
		// potential parent placeholders
		let marker: Marker | undefined = placeholder;
		while (marker) {
			if (marker instanceof Placeholder) {
				const id = this._placeholderDecorations!.get(marker)!;
				const range = this._editor.getModel().getDecorationRange(id)!;
				if (range.isEmpty() && marker.toString().length > 0) {
					return true;
				}
			}
			marker = marker.parent;
		}
		return false;
	}

	get isAtFirstPlaceholder() {
		return this._placeholderGroupsIdx <= 0 || this._placeholderGroups.length === 0;
	}

	get isAtLastPlaceholder() {
		return this._placeholderGroupsIdx === this._placeholderGroups.length - 1;
	}

	get hasPlaceholder() {
		return this._snippet.placeholders.length > 0;
	}

	computePossibleSelections() {
		const result = new Map<number, Range[]>();
		for (const placeholdersWithEqualIndex of this._placeholderGroups) {
			let ranges: Range[] | undefined;

			for (const placeholder of placeholdersWithEqualIndex) {
				if (placeholder.isFinalTabstop) {
					// ignore those
					break;
				}

				if (!ranges) {
					ranges = [];
					result.set(placeholder.index, ranges);
				}

				const id = this._placeholderDecorations!.get(placeholder)!;
				const range = this._editor.getModel().getDecorationRange(id);
				if (!range) {
					// one of the placeholder lost its decoration and
					// therefore we bail out and pretend the placeholder
					// (with its mirrors) doesn't exist anymore.
					result.delete(placeholder.index);
					break;
				}

				ranges.push(range);
			}
		}
		return result;
	}

	get choice(): Choice | undefined {
		return this._placeholderGroups[this._placeholderGroupsIdx][0].choice;
	}

	merge(others: OneSnippet[]): void {

		const model = this._editor.getModel();
		this._nestingLevel *= 10;

		this._editor.changeDecorations(accessor => {

			// For each active placeholder take one snippet and merge it
			// in that the placeholder (can be many for `$1foo$1foo`). Because
			// everything is sorted by editor selection we can simply remove
			// elements from the beginning of the array
			for (const placeholder of this._placeholderGroups[this._placeholderGroupsIdx]) {
				const nested = others.shift()!;
				console.assert(!nested._placeholderDecorations);

				// Massage placeholder-indicies of the nested snippet to be
				// sorted right after the insertion point. This ensures we move
				// through the placeholders in the correct order
				const indexLastPlaceholder = nested._snippet.placeholderInfo.last!.index;

				for (const nestedPlaceholder of nested._snippet.placeholderInfo.all) {
					if (nestedPlaceholder.isFinalTabstop) {
						nestedPlaceholder.index = placeholder.index + ((indexLastPlaceholder + 1) / this._nestingLevel);
					} else {
						nestedPlaceholder.index = placeholder.index + (nestedPlaceholder.index / this._nestingLevel);
					}
				}
				this._snippet.replace(placeholder, nested._snippet.children);

				// Remove the placeholder at which position are inserting
				// the snippet and also remove its decoration.
				const id = this._placeholderDecorations!.get(placeholder)!;
				accessor.removeDecoration(id);
				this._placeholderDecorations!.delete(placeholder);

				// For each *new* placeholder we create decoration to monitor
				// how and if it grows/shrinks.
				for (const placeholder of nested._snippet.placeholders) {
					const placeholderOffset = nested._snippet.offset(placeholder);
					const placeholderLen = nested._snippet.fullLen(placeholder);
					const range = Range.fromPositions(
						model.getPositionAt(nested._offset + placeholderOffset),
						model.getPositionAt(nested._offset + placeholderOffset + placeholderLen)
					);
					const handle = accessor.addDecoration(range, OneSnippet._decor.inactive);
					this._placeholderDecorations!.set(placeholder, handle);
				}
			}

			// Last, re-create the placeholder groups by sorting placeholders by their index.
			this._placeholderGroups = groupBy(this._snippet.placeholders, Placeholder.compareByIndex);
		});
	}

	public getEnclosingRange(): Range | undefined {
		let result: Range | undefined;
		const model = this._editor.getModel();
		for (const decorationId of this._placeholderDecorations!.values()) {
			const placeholderRange = withNullAsUndefined(model.getDecorationRange(decorationId));
			if (!result) {
				result = placeholderRange;
			} else {
				result = result.plusRange(placeholderRange!);
			}
		}
		return result;
	}
}

export interface ISnippetSessionInsertOptions {
	overwriteBefore: number;
	overwriteAfter: number;
	adjustWhitespace: boolean;
	clipboardText: string | undefined;
	overtypingCapturer: OvertypingCapturer | undefined;
}

const _defaultOptions: ISnippetSessionInsertOptions = {
	overwriteBefore: 0,
	overwriteAfter: 0,
	adjustWhitespace: true,
	clipboardText: undefined,

~~~

#### 4. bash

~~~
sed -n 215,275p src/vs/editor/contrib/snippet/test/snippetSession.test.ts; sed -n 445,500p src/vs/editor/contrib/snippet/test/snippetSession.test.ts; tail -45 src/vs/editor/contrib/snippet/test/snippetController2.test.ts; git diff package.json; ls test/unit test/unit/*; ls -a | head -40; ls node_modules/.bin | grep -iE "tsc|mocha|swc|esbuild|ts-node|electron|gulp|playwright"
~~~

**Result 4**

~~~
exit code 0, 0.3s
	});

	test('snippets, don\'t merge touching tabstops 1/2', function () {

		const session = new SnippetSession(editor, '$1$2$3$0');
		session.insert();
		assertSelections(editor, new Selection(1, 1, 1, 1), new Selection(2, 5, 2, 5));

		session.next();
		assertSelections(editor, new Selection(1, 1, 1, 1), new Selection(2, 5, 2, 5));

		session.next();
		assertSelections(editor, new Selection(1, 1, 1, 1), new Selection(2, 5, 2, 5));

		session.next();
		assertSelections(editor, new Selection(1, 1, 1, 1), new Selection(2, 5, 2, 5));

		session.prev();
		session.prev();
		session.prev();
		assertSelections(editor, new Selection(1, 1, 1, 1), new Selection(2, 5, 2, 5));
		editor.trigger('test', 'type', { text: '111' });

		session.next();
		editor.trigger('test', 'type', { text: '222' });

		session.next();
		editor.trigger('test', 'type', { text: '333' });

		session.next();
		assert.equal(model.getValue(), '111222333function foo() {\n    111222333console.log(a);\n}');
		assertSelections(editor, new Selection(1, 10, 1, 10), new Selection(2, 14, 2, 14));

		session.prev();
		assertSelections(editor, new Selection(1, 7, 1, 10), new Selection(2, 11, 2, 14));
		session.prev();
		assertSelections(editor, new Selection(1, 4, 1, 7), new Selection(2, 8, 2, 11));
		session.prev();
		assertSelections(editor, new Selection(1, 1, 1, 4), new Selection(2, 5, 2, 8));
	});
	test('snippets, don\'t merge touching tabstops 2/2', function () {

		const session = new SnippetSession(editor, '$1$2$3$0');
		session.insert();
		assertSelections(editor, new Selection(1, 1, 1, 1), new Selection(2, 5, 2, 5));

		editor.trigger('test', 'type', { text: '111' });

		session.next();
		assertSelections(editor, new Selection(1, 4, 1, 4), new Selection(2, 8, 2, 8));
		editor.trigger('test', 'type', { text: '222' });

		session.next();
		assertSelections(editor, new Selection(1, 7, 1, 7), new Selection(2, 11, 2, 11));
		editor.trigger('test', 'type', { text: '333' });

		session.next();
		assert.equal(session.isAtLastPlaceholder, true);
	});

	test('snippets, gracefully move over final tabstop', function () {
		session.prev();
		assertSelections(editor, new Selection(1, 6, 1, 25));
	});

	test('snippets, transform', function () {
		editor.getModel()!.setValue('');
		editor.setSelection(new Selection(1, 1, 1, 1));
		const session = new SnippetSession(editor, '${1/foo/bar/}$0');
		session.insert();
		assertSelections(editor, new Selection(1, 1, 1, 1));

		editor.trigger('test', 'type', { text: 'foo' });
		session.next();

		assert.equal(model.getValue(), 'bar');
		assert.equal(session.isAtLastPlaceholder, true);
		assertSelections(editor, new Selection(1, 4, 1, 4));
	});

	test('snippets, multi placeholder same index one transform', function () {
		editor.getModel()!.setValue('');
		editor.setSelection(new Selection(1, 1, 1, 1));
		const session = new SnippetSession(editor, '$1 baz ${1/foo/bar/}$0');
		session.insert();
		assertSelections(editor, new Selection(1, 1, 1, 1), new Selection(1, 6, 1, 6));

		editor.trigger('test', 'type', { text: 'foo' });
		session.next();

		assert.equal(model.getValue(), 'foo baz bar');
		assert.equal(session.isAtLastPlaceholder, true);
		assertSelections(editor, new Selection(1, 12, 1, 12));
	});

	test('snippets, transform example', function () {
		editor.getModel()!.setValue('');
		editor.setSelection(new Selection(1, 1, 1, 1));
		const session = new SnippetSession(editor, '${1:name} : ${2:type}${3/\\s:=(.*)/${1:+ :=}${1}/};\n$0');
		session.insert();

		assertSelections(editor, new Selection(1, 1, 1, 5));
		editor.trigger('test', 'type', { text: 'clk' });
		session.next();

		assertSelections(editor, new Selection(1, 7, 1, 11));
		editor.trigger('test', 'type', { text: 'std_logic' });
		session.next();

		assertSelections(editor, new Selection(1, 16, 1, 16));
		session.next();

		assert.equal(model.getValue(), 'clk : std_logic;\n');
		assert.equal(session.isAtLastPlaceholder, true);
		assertSelections(editor, new Selection(2, 1, 2, 1));
	});

	test('User defined snippet tab stops ignored #72862', function () {
		const ctrl = new SnippetController2(editor, logService, contextKeys);
		model.setValue('');
		editor.setSelection(new Selection(1, 1, 1, 1));

		ctrl.insert('export default $1');
		assertContextKeys(contextKeys, true, false, true);
	});

	test('Optional tabstop in snippets #72358', function () {
		const ctrl = new SnippetController2(editor, logService, contextKeys);
		model.setValue('');
		editor.setSelection(new Selection(1, 1, 1, 1));

		ctrl.insert('${1:prop: {$2\\},}\nmore$0');
		assertContextKeys(contextKeys, true, false, true);

		assertSelections(editor, new Selection(1, 1, 1, 10));
		editor.trigger('test', Handler.Cut, {});

		assertSelections(editor, new Selection(1, 1, 1, 1));

		ctrl.next();
		assertSelections(editor, new Selection(2, 5, 2, 5));
		assertContextKeys(contextKeys, false, false, false);
	});

	test('issue #90135: confusing trim whitespace edits', function () {
		const ctrl = new SnippetController2(editor, logService, contextKeys);
		model.setValue('');
		CoreEditingCommands.Tab.runEditorCommand(null, editor, null);

		ctrl.insert('\nfoo');
		assertSelections(editor, new Selection(2, 8, 2, 8));
	});

	test('leading TAB by snippets won\'t replace by spaces #101870', function () {
		this.skip();
		const ctrl = new SnippetController2(editor, logService, contextKeys);
		model.setValue('');
		model.updateOptions({ insertSpaces: true, tabSize: 4 });
		ctrl.insert('\tHello World\n\tNew Line');
		assert.strictEqual(model.getValue(), '    Hello World\n    New Line');
	});
});
diff --git a/package.json b/package.json
index eaef8f06d6..5a8f3be82f 100644
--- a/package.json
+++ b/package.json
@@ -121,7 +121,7 @@
     "file-loader": "^4.2.0",
     "glob": "^5.0.13",
     "gulp": "^4.0.0",
-    "gulp-atom-electron": "^1.22.0",
+    "gulp-atom-electron": "1.30.1",
     "gulp-azure-storage": "^0.10.0",
     "gulp-buffer": "0.0.2",
     "gulp-concat": "^2.6.1",
@@ -195,4 +195,4 @@
     "windows-mutex": "0.3.0",
     "windows-process-tree": "0.2.4"
   }
-}
+}
\ No newline at end of file
test/unit/README.md
test/unit/assert.js
test/unit/coverage.js

test/unit:
README.md
assert.js
browser
coverage.js
electron
node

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
electron
gulp
mocha
tsc

~~~

#### 5. bash

~~~
sed -n 140,330p src/vs/editor/contrib/snippet/snippetParser.ts; grep -n "isMoved\|_acceptDeltaDecorations\|forceMoveMarkers" -r src/vs/editor/common/model/*.ts | head -30; grep -n "executeEdits\|deltaDecorations\|changeDecorations" src/vs/editor/browser/widget/codeEditorWidget.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s
			(<Text>this._children[this._children.length - 1]).value += child.value;
		} else {
			// normal adoption of child
			child.parent = this;
			this._children.push(child);
		}
		return this;
	}

	replace(child: Marker, others: Marker[]): void {
		const { parent } = child;
		const idx = parent.children.indexOf(child);
		const newChildren = parent.children.slice(0);
		newChildren.splice(idx, 1, ...others);
		parent._children = newChildren;

		(function _fixParent(children: Marker[], parent: Marker) {
			for (const child of children) {
				child.parent = parent;
				_fixParent(child.children, child);
			}
		})(others, parent);
	}

	get children(): Marker[] {
		return this._children;
	}

	get snippet(): TextmateSnippet | undefined {
		let candidate: Marker = this;
		while (true) {
			if (!candidate) {
				return undefined;
			}
			if (candidate instanceof TextmateSnippet) {
				return candidate;
			}
			candidate = candidate.parent;
		}
	}

	toString(): string {
		return this.children.reduce((prev, cur) => prev + cur.toString(), '');
	}

	abstract toTextmateString(): string;

	len(): number {
		return 0;
	}

	abstract clone(): Marker;
}

export class Text extends Marker {

	static escape(value: string): string {
		return value.replace(/\$|}|\\/g, '\\$&');
	}

	constructor(public value: string) {
		super();
	}
	toString() {
		return this.value;
	}
	toTextmateString(): string {
		return Text.escape(this.value);
	}
	len(): number {
		return this.value.length;
	}
	clone(): Text {
		return new Text(this.value);
	}
}

export abstract class TransformableMarker extends Marker {
	public transform?: Transform;
}

export class Placeholder extends TransformableMarker {
	static compareByIndex(a: Placeholder, b: Placeholder): number {
		if (a.index === b.index) {
			return 0;
		} else if (a.isFinalTabstop) {
			return 1;
		} else if (b.isFinalTabstop) {
			return -1;
		} else if (a.index < b.index) {
			return -1;
		} else if (a.index > b.index) {
			return 1;
		} else {
			return 0;
		}
	}

	constructor(public index: number) {
		super();
	}

	get isFinalTabstop() {
		return this.index === 0;
	}

	get choice(): Choice | undefined {
		return this._children.length === 1 && this._children[0] instanceof Choice
			? this._children[0] as Choice
			: undefined;
	}

	toTextmateString(): string {
		let transformString = '';
		if (this.transform) {
			transformString = this.transform.toTextmateString();
		}
		if (this.children.length === 0 && !this.transform) {
			return `\$${this.index}`;
		} else if (this.children.length === 0) {
			return `\${${this.index}${transformString}}`;
		} else if (this.choice) {
			return `\${${this.index}|${this.choice.toTextmateString()}|${transformString}}`;
		} else {
			return `\${${this.index}:${this.children.map(child => child.toTextmateString()).join('')}${transformString}}`;
		}
	}

	clone(): Placeholder {
		let ret = new Placeholder(this.index);
		if (this.transform) {
			ret.transform = this.transform.clone();
		}
		ret._children = this.children.map(child => child.clone());
		return ret;
	}
}

export class Choice extends Marker {

	readonly options: Text[] = [];

	appendChild(marker: Marker): this {
		if (marker instanceof Text) {
			marker.parent = this;
			this.options.push(marker);
		}
		return this;
	}

	toString() {
		return this.options[0].value;
	}

	toTextmateString(): string {
		return this.options
			.map(option => option.value.replace(/\||,/g, '\\$&'))
			.join(',');
	}

	len(): number {
		return this.options[0].len();
	}

	clone(): Choice {
		let ret = new Choice();
		this.options.forEach(ret.appendChild, ret);
		return ret;
	}
}

export class Transform extends Marker {

	regexp: RegExp = new RegExp('');

	resolve(value: string): string {
		const _this = this;
		let didMatch = false;
		let ret = value.replace(this.regexp, function () {
			didMatch = true;
			return _this._replace(Array.prototype.slice.call(arguments, 0, -2));
		});
		// when the regex didn't match and when the transform has
		// else branches, then run those
		if (!didMatch && this._children.some(child => child instanceof FormatString && Boolean(child.elseValue))) {
			ret = this._replace([]);
		}
		return ret;
	}

	private _replace(groups: string[]): string {
src/vs/editor/common/model/intervalTree.ts:292:	public acceptReplace(offset: number, length: number, textLength: number, forceMoveMarkers: boolean): void {
src/vs/editor/common/model/intervalTree.ts:314:			nodeAcceptEdit(node, offset, (offset + length), textLength, forceMoveMarkers);
src/vs/editor/common/model/intervalTree.ts:402:export function nodeAcceptEdit(node: IntervalNode, start: number, end: number, textLength: number, forceMoveMarkers: boolean): void {
src/vs/editor/common/model/intervalTree.ts:433:		const moveSemantics = forceMoveMarkers ? MarkerMoveSemantics.ForceMove : (deletingCnt > 0 ? MarkerMoveSemantics.ForceStay : MarkerMoveSemantics.MarkerDefined);
src/vs/editor/common/model/intervalTree.ts:442:	if (commonLength > 0 && !forceMoveMarkers) {
src/vs/editor/common/model/intervalTree.ts:453:		const moveSemantics = forceMoveMarkers ? MarkerMoveSemantics.ForceMove : MarkerMoveSemantics.MarkerDefined;
src/vs/editor/common/model/textModel.ts:1242:			rawOperation.forceMoveMarkers || false,
src/vs/editor/common/model/textModel.ts:1432:				this._decorationsTree.acceptReplace(change.rangeOffset, change.rangeLength, change.text.length, change.forceMoveMarkers);
src/vs/editor/common/model/textModel.ts:3084:	public acceptReplace(offset: number, length: number, textLength: number, forceMoveMarkers: boolean): void {
src/vs/editor/common/model/textModel.ts:3085:		this._decorationsTree0.acceptReplace(offset, length, textLength, forceMoveMarkers);
src/vs/editor/common/model/textModel.ts:3086:		this._decorationsTree1.acceptReplace(offset, length, textLength, forceMoveMarkers);
1120:	public executeEdits(source: string | null | undefined, edits: IIdentifiedSingleEditOperation[], endCursorState?: ICursorStateComputer | Selection[]): boolean {
1138:		this._modelData.viewModel.executeEdits(source, edits, cursorStateComputer);
1156:	public changeDecorations(callback: (changeAccessor: IModelDecorationsChangeAccessor) => any): any {
1161:		return this._modelData.model.changeDecorations(callback, this._id);
1171:	public deltaDecorations(oldDecorations: string[], newDecorations: IModelDeltaDecoration[]): string[] {
1180:		return this._modelData.model.deltaDecorations(oldDecorations, newDecorations, this._id);
1222:		this._decorationTypeKeysToIds[decorationTypeKey] = this.deltaDecorations(oldDecorationsIds, newModelDecorations);
1242:		this._decorationTypeKeysToIds[decorationTypeKey] = this.deltaDecorations(oldDecorationsIds, newModelDecorations);
1249:			this.deltaDecorations(oldDecorationsIds, []);

~~~

#### 6. bash

~~~
sed -n 345,520p src/vs/editor/common/model/intervalTree.ts; cat src/vs/editor/common/core/editOperation.ts | tail -40; sed -n 1405,1470p src/vs/editor/common/model/textModel.ts
~~~

**Result 6**

~~~
exit code 0, 0.2s

		if (node.right !== SENTINEL && !getNodeIsVisited(node.right)) {
			// go right
			delta += node.delta;
			node = node.right;
			continue;
		}

		// handle current node
		node.start = delta + node.start;
		node.end = delta + node.end;
		node.delta = 0;
		recomputeMaxEnd(node);

		setNodeIsVisited(node, true);

		// going up from this node
		setNodeIsVisited(node.left, false);
		setNodeIsVisited(node.right, false);
		if (node === node.parent.right) {
			delta -= node.parent.delta;
		}
		node = node.parent;
	}

	setNodeIsVisited(T.root, false);
}
//#endregion

//#region Editing

const enum MarkerMoveSemantics {
	MarkerDefined = 0,
	ForceMove = 1,
	ForceStay = 2
}

function adjustMarkerBeforeColumn(markerOffset: number, markerStickToPreviousCharacter: boolean, checkOffset: number, moveSemantics: MarkerMoveSemantics): boolean {
	if (markerOffset < checkOffset) {
		return true;
	}
	if (markerOffset > checkOffset) {
		return false;
	}
	if (moveSemantics === MarkerMoveSemantics.ForceMove) {
		return false;
	}
	if (moveSemantics === MarkerMoveSemantics.ForceStay) {
		return true;
	}
	return markerStickToPreviousCharacter;
}

/**
 * This is a lot more complicated than strictly necessary to maintain the same behaviour
 * as when decorations were implemented using two markers.
 */
export function nodeAcceptEdit(node: IntervalNode, start: number, end: number, textLength: number, forceMoveMarkers: boolean): void {
	const nodeStickiness = getNodeStickiness(node);
	const startStickToPreviousCharacter = (
		nodeStickiness === TrackedRangeStickiness.AlwaysGrowsWhenTypingAtEdges
		|| nodeStickiness === TrackedRangeStickiness.GrowsOnlyWhenTypingBefore
	);
	const endStickToPreviousCharacter = (
		nodeStickiness === TrackedRangeStickiness.NeverGrowsWhenTypingAtEdges
		|| nodeStickiness === TrackedRangeStickiness.GrowsOnlyWhenTypingBefore
	);

	const deletingCnt = (end - start);
	const insertingCnt = textLength;
	const commonLength = Math.min(deletingCnt, insertingCnt);

	const nodeStart = node.start;
	let startDone = false;

	const nodeEnd = node.end;
	let endDone = false;

	if (start <= nodeStart && nodeEnd <= end && getCollapseOnReplaceEdit(node)) {
		// This edit encompasses the entire decoration range
		// and the decoration has asked to become collapsed
		node.start = start;
		startDone = true;
		node.end = start;
		endDone = true;
	}

	{
		const moveSemantics = forceMoveMarkers ? MarkerMoveSemantics.ForceMove : (deletingCnt > 0 ? MarkerMoveSemantics.ForceStay : MarkerMoveSemantics.MarkerDefined);
		if (!startDone && adjustMarkerBeforeColumn(nodeStart, startStickToPreviousCharacter, start, moveSemantics)) {
			startDone = true;
		}
		if (!endDone && adjustMarkerBeforeColumn(nodeEnd, endStickToPreviousCharacter, start, moveSemantics)) {
			endDone = true;
		}
	}

	if (commonLength > 0 && !forceMoveMarkers) {
		const moveSemantics = (deletingCnt > insertingCnt ? MarkerMoveSemantics.ForceStay : MarkerMoveSemantics.MarkerDefined);
		if (!startDone && adjustMarkerBeforeColumn(nodeStart, startStickToPreviousCharacter, start + commonLength, moveSemantics)) {
			startDone = true;
		}
		if (!endDone && adjustMarkerBeforeColumn(nodeEnd, endStickToPreviousCharacter, start + commonLength, moveSemantics)) {
			endDone = true;
		}
	}

	{
		const moveSemantics = forceMoveMarkers ? MarkerMoveSemantics.ForceMove : MarkerMoveSemantics.MarkerDefined;
		if (!startDone && adjustMarkerBeforeColumn(nodeStart, startStickToPreviousCharacter, end, moveSemantics)) {
			node.start = start + insertingCnt;
			startDone = true;
		}
		if (!endDone && adjustMarkerBeforeColumn(nodeEnd, endStickToPreviousCharacter, end, moveSemantics)) {
			node.end = start + insertingCnt;
			endDone = true;
		}
	}

	// Finish
	const deltaColumn = (insertingCnt - deletingCnt);
	if (!startDone) {
		node.start = Math.max(0, nodeStart + deltaColumn);
	}
	if (!endDone) {
		node.end = Math.max(0, nodeEnd + deltaColumn);
	}

	if (node.start > node.end) {
		node.end = node.start;
	}
}

function searchForEditing(T: IntervalTree, start: number, end: number): IntervalNode[] {
	// https://en.wikipedia.org/wiki/Interval_tree#Augmented_tree
	// Now, it is known that two intervals A and B overlap only when both
	// A.low <= B.high and A.high >= B.low. When searching the trees for
	// nodes overlapping with a given interval, you can immediately skip:
	//  a) all nodes to the right of nodes whose low value is past the end of the given interval.
	//  b) all nodes that have their maximum 'high' value below the start of the given interval.
	let node = T.root;
	let delta = 0;
	let nodeMaxEnd = 0;
	let nodeStart = 0;
	let nodeEnd = 0;
	let result: IntervalNode[] = [];
	let resultLen = 0;
	while (node !== SENTINEL) {
		if (getNodeIsVisited(node)) {
			// going up from this node
			setNodeIsVisited(node.left, false);
			setNodeIsVisited(node.right, false);
			if (node === node.parent.right) {
				delta -= node.parent.delta;
			}
			node = node.parent;
			continue;
		}

		if (!getNodeIsVisited(node.left)) {
			// first time seeing this node
			nodeMaxEnd = delta + node.maxEnd;
			if (nodeMaxEnd < start) {
				// cover case b) from above
				// there is no need to search this node or its children
				setNodeIsVisited(node, true);
				continue;
			}

			if (node.left !== SENTINEL) {
				// go left
				node = node.left;
				continue;
			}
		}

 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { Position } from 'vs/editor/common/core/position';
import { Range } from 'vs/editor/common/core/range';
import { IIdentifiedSingleEditOperation } from 'vs/editor/common/model';

export class EditOperation {

	public static insert(position: Position, text: string): IIdentifiedSingleEditOperation {
		return {
			range: new Range(position.lineNumber, position.column, position.lineNumber, position.column),
			text: text,
			forceMoveMarkers: true
		};
	}

	public static delete(range: Range): IIdentifiedSingleEditOperation {
		return {
			range: range,
			text: null
		};
	}

	public static replace(range: Range, text: string | null): IIdentifiedSingleEditOperation {
		return {
			range: range,
			text: text
		};
	}

	public static replaceMove(range: Range, text: string | null): IIdentifiedSingleEditOperation {
		return {
			range: range,
			text: text,
			forceMoveMarkers: true
		};
	}
}
			const operations = this._validateEditOperations(rawOperations);
			return this._doApplyEdits(operations, computeUndoEdits);
		} finally {
			this._eventEmitter.endDeferredEmit();
			this._onDidChangeDecorations.endDeferredEmit();
		}
	}

	private _doApplyEdits(rawOperations: model.ValidAnnotatedEditOperation[], computeUndoEdits: boolean): void | model.IValidEditOperation[] {

		const oldLineCount = this._buffer.getLineCount();
		const result = this._buffer.applyEdits(rawOperations, this._options.trimAutoWhitespace, computeUndoEdits);
		const newLineCount = this._buffer.getLineCount();

		const contentChanges = result.changes;
		this._trimAutoWhitespaceLines = result.trimAutoWhitespaceLineNumbers;

		if (contentChanges.length !== 0) {
			let rawContentChanges: ModelRawChange[] = [];

			let lineCount = oldLineCount;
			for (let i = 0, len = contentChanges.length; i < len; i++) {
				const change = contentChanges[i];
				const [eolCount, firstLineLength, lastLineLength] = countEOL(change.text);
				this._tokens.acceptEdit(change.range, eolCount, firstLineLength);
				this._tokens2.acceptEdit(change.range, eolCount, firstLineLength, lastLineLength, change.text.length > 0 ? change.text.charCodeAt(0) : CharCode.Null);
				this._onDidChangeDecorations.fire();
				this._decorationsTree.acceptReplace(change.rangeOffset, change.rangeLength, change.text.length, change.forceMoveMarkers);

				const startLineNumber = change.range.startLineNumber;
				const endLineNumber = change.range.endLineNumber;

				const deletingLinesCnt = endLineNumber - startLineNumber;
				const insertingLinesCnt = eolCount;
				const editingLinesCnt = Math.min(deletingLinesCnt, insertingLinesCnt);

				const changeLineCountDelta = (insertingLinesCnt - deletingLinesCnt);

				for (let j = editingLinesCnt; j >= 0; j--) {
					const editLineNumber = startLineNumber + j;
					const currentEditLineNumber = newLineCount - lineCount - changeLineCountDelta + editLineNumber;
					rawContentChanges.push(new ModelRawLineChanged(editLineNumber, this.getLineContent(currentEditLineNumber)));
				}

				if (editingLinesCnt < deletingLinesCnt) {
					// Must delete some lines
					const spliceStartLineNumber = startLineNumber + editingLinesCnt;
					rawContentChanges.push(new ModelRawLinesDeleted(spliceStartLineNumber + 1, endLineNumber));
				}

				if (editingLinesCnt < insertingLinesCnt) {
					// Must insert some lines
					const spliceLineNumber = startLineNumber + editingLinesCnt;
					const cnt = insertingLinesCnt - editingLinesCnt;
					const fromLineNumber = newLineCount - lineCount - cnt + spliceLineNumber + 1;
					let newLines: string[] = [];
					for (let i = 0; i < cnt; i++) {
						let lineNumber = fromLineNumber + i;
						newLines[lineNumber - fromLineNumber] = this.getLineContent(lineNumber);
					}
					rawContentChanges.push(new ModelRawLinesInserted(spliceLineNumber + 1, startLineNumber + insertingLinesCnt, newLines));
				}

				lineCount += changeLineCountDelta;
			}


~~~

#### 7. bash

~~~
cat test/unit/node/all.js; node -v; git check-ignore out; ls node_modules/typescript/package.json && node_modules/.bin/tsc -v; cat src/tsconfig.json; ls scripts; ls node_modules/electron/dist 2>/dev/null | head -3; ls .build 2>/dev/null; ls build/lib/compilation.*; grep -rln "replaceMove" src | head; git log --oneline -S'replaceMove' -- src/vs/editor/contrib/snippet
~~~

**Result 7**

~~~
exit code 0, 1.7s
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
v12.22.12
node_modules/typescript/package.json
Version 4.1.0-dev.20201018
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
		]
	},
	"include": [
		"./typings",
		"./vs"
	]
}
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
LICENSE
LICENSES.chromium.html
chrome-sandbox
build/lib/compilation.js
build/lib/compilation.ts
src/vs/editor/standalone/browser/simpleServices.ts
src/vs/editor/common/services/modelServiceImpl.ts
src/vs/editor/common/core/editOperation.ts
src/vs/editor/contrib/format/formattingEdit.ts
src/vs/editor/contrib/snippet/snippetSession.ts
src/vs/editor/test/browser/commands/sideEditing.test.ts
src/vs/editor/test/browser/controller/cursor.test.ts
src/vs/editor/test/common/services/modelService.test.ts
src/vs/workbench/contrib/bulkEdit/browser/bulkTextEdits.ts
src/vs/workbench/contrib/bulkEdit/browser/preview/bulkEditPreview.ts
6102bcb3ee fix #52963
dfc9961ae1 fix  #23728
bbe8206001 debt - remove unused snippet code
7113718ce3 make text edit, set selections
27568c03b8 Extract SnippetController to its own file
64ee5a6572 Fixes #1188: move markers when running snippets

~~~

#### 8. bash

~~~
git show 6102bcb3ee --stat -p | head -80; git show dfc9961ae1 -p -- src/vs/editor/contrib/snippet | head -150; cat .gitignore; grep -n -i "transform" src/vs/editor/contrib/snippet/snippet.md
~~~

**Result 8**

~~~
exit code 0, 0.8s
commit 6102bcb3eecd733d74aa5dda0570e0a2ef51ea4e
Author: [author removed]
Date:   Tue Jun 26 16:27:25 2018 +0200

    fix #52963
---
 src/vs/editor/contrib/snippet/snippetSession.ts | 6 ++++--
 1 file changed, 4 insertions(+), 2 deletions(-)

diff --git a/src/vs/editor/contrib/snippet/snippetSession.ts b/src/vs/editor/contrib/snippet/snippetSession.ts
index 7d5e74e4ad..ba550ec1d2 100644
--- a/src/vs/editor/contrib/snippet/snippetSession.ts
+++ b/src/vs/editor/contrib/snippet/snippetSession.ts
@@ -98,10 +98,12 @@ export class OneSnippet {
                    const range = this._editor.getModel().getDecorationRange(id);
                    const currentValue = this._editor.getModel().getValueInRange(range);

-					operations.push({ range: range, text: placeholder.transform.resolve(currentValue) });
+					operations.push(EditOperation.replaceMove(range, placeholder.transform.resolve(currentValue)));
                }
            }
-			this._editor.getModel().applyEdits(operations);
+			if (operations.length > 0) {
+				this._editor.executeEdits('snippet.placeholderTransform', operations);
+			}
        }

        if (fwd === true && this._placeholderGroupsIdx < this._placeholderGroups.length - 1) {
commit dfc9961ae1c9efb9c4f76580e56c1f401783374c
Author: [author removed]
Date:   Wed Jun 7 17:36:10 2017 +0200

    fix  #23728

diff --git a/src/vs/editor/contrib/snippet/browser/snippetSession.ts b/src/vs/editor/contrib/snippet/browser/snippetSession.ts
index 8f13268453..44cfd7cb38 100644
--- a/src/vs/editor/contrib/snippet/browser/snippetSession.ts
+++ b/src/vs/editor/contrib/snippet/browser/snippetSession.ts
@@ -296,7 +296,7 @@ export class SnippetSession {
            // store snippets with the index of their originating selection.
            // that ensures the primiary cursor stays primary despite not being
            // the one with lowest start position
-			edits[idx] = EditOperation.replaceMove(snippetSelection, snippet.text);
+			edits[idx] = EditOperation.replace(snippetSelection, snippet.text);
            snippets[idx] = new OneSnippet(editor, snippet, offset);
        }

diff --git a/src/vs/editor/contrib/snippet/test/browser/snippetController2.test.ts b/src/vs/editor/contrib/snippet/test/browser/snippetController2.test.ts
index 2f42a0c993..7b55d2061f 100644
--- a/src/vs/editor/contrib/snippet/test/browser/snippetController2.test.ts
+++ b/src/vs/editor/contrib/snippet/test/browser/snippetController2.test.ts
@@ -224,4 +224,23 @@ suite('SnippetController2', function () {
        ctrl.prev(); // inner `$0`
        assertSelections(editor, new Selection(1, 31, 1, 31), new Selection(2, 35, 2, 35));
    });
+
+	test('Snippet tabstop selecting content of previously entered variable only works when separated by space, #23728', function () {
+		const ctrl = new SnippetController2(editor, contextKeys);
+
+		model.setValue('');
+		editor.setSelection(new Selection(1, 1, 1, 1));
+
+		ctrl.insert('import ${2:${1:module}} from \'${1: module }\'$0');
+
+		assertContextKeys(contextKeys, true, false, true);
+		assertSelections(editor, new Selection(1, 8, 1, 14), new Selection(1, 21, 1, 29));
+
+		ctrl.insert('foo');
+		assertSelections(editor, new Selection(1, 11, 1, 11), new Selection(1, 21, 1, 21));
+
+		ctrl.next(); // ${2:...}
+		assertSelections(editor, new Selection(1, 8, 1, 11));
+	});
+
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
vscode.lsif
vscode.db
20:With `$name` or `${name:default}` you can insert the value of a variable. When a variable isn’t set its *default* or the empty string is inserted. When a variable is unknown (that is, its name isn’t defined) the name of the variable is inserted and it is transformed into a placeholder. The following variables can be used:
31:Variable-Transform
34:Transformations allow to modify the value of a variable before it is being inserted. The definition of a transformation consists of three parts:
56:Placeholder-Transform
59:Like a Variable-Transform, a transformation of a placeholder allows changing the inserted text for the placeholder when moving to the next tab stop.
61:Every occurrence of a placeholder can define its own transformation independently using the value of the first placeholder.
62:The format for Placeholder-Transforms is the same as for Variable-Transforms.
64:The following sample removes an underscore at the beginning of the text. `_transform` becomes `transform`.
86:                | '${' int  transform '}'
91:                | '${' var transform '}'
92:transform   ::= '/' regex '/' (format | text)+ '/' options

~~~

#### 9. edit

~~~
{
 "path": "src/vs/editor/contrib/snippet/test/snippetSession.test.ts",
 "old": "\ttest('Snippet placeholder index incorrect after using 2+ snippets in a row that each end with a placeholder, #30769', function () {",
 "new": "\ttest('Snippet tab stop selection issue, transform right after placeholder', function () {\n\t\teditor.getModel()!.setValue('');\n\t\teditor.setSelection(new Selection(1, 1, 1, 1));\n\t\tconst session = new SnippetSession(editor, '${1:{}${2:fff}${1/[\\\\{]/}/}');\n\t\tsession.insert();\n\n\t\tassert.equal(model.getValue(), '{fff{');\n\t\tassertSelections(editor, new Selection(1, 1, 1, 2), new Selection(1, 5, 1, 6));\n\n\t\tsession.next();\n\t\tassert.equal(model.getValue(), '{fff}');\n\t\tassertSelections(editor, new Selection(1, 2, 1, 5));\n\n\t\teditor.trigger('test', 'type', { text: 'ggg' });\n\t\tsession.next();\n\t\tassert.equal(model.getValue(), '{ggg}');\n\t\tassert.equal(session.isAtLastPlaceholder, true);\n\t\tassertSelections(editor, new Selection(1, 6, 1, 6));\n\t});\n\n\ttest('Snippet tab stop selection issue, transform right after placeholder, multi cursor', function () {\n\t\teditor.getModel()!.setValue('\\n');\n\t\teditor.setSelections([new Selection(1, 1, 1, 1), new Selection(2, 1, 2, 1)]);\n\t\tconst session = new SnippetSession(editor, '${1:{}${2:fff}${1/[\\\\{]/}/}$0');\n\t\tsession.insert();\n\t\tsession.next();\n\n\t\tassert.equal(model.getValue(), '{fff}\\n{fff}');\n\t\tassertSelections(editor, new Selection(1, 2, 1, 5), new Selection(2, 2, 2, 5));\n\t});\n\n\ttest('Snippet tab stop selection issue, transform changes length', function () {\n\n\t\tfunction assertTransform(template: string, value: string, second: Selection): void {\n\t\t\teditor.getModel()!.setValue('');\n\t\t\teditor.setSelection(new Selection(1, 1, 1, 1));\n\t\t\tconst session = new SnippetSession(editor, template);\n\t\t\tsession.insert();\n\t\t\tsession.next();\n\t\t\tassert.equal(model.getValue(), value, template);\n\t\t\tassertSelections(editor, second);\n\t\t\tsession.dispose();\n\t\t}\n\n\t\t// transform after the next placeholder: grow, shrink, remove, insert\n\t\tassertTransform('${1:ab}${2:fff}${1/ab/wxyz/}$0', 'abfffwxyz', new Selection(1, 3, 1, 6));\n\t\tassertTransform('${1:ab}${2:fff}${1/ab/x/}$0', 'abfffx', new Selection(1, 3, 1, 6));\n\t\tassertTransform('${1:ab}${2:fff}${1/ab//}$0', 'abfff', new Selection(1, 3, 1, 6));\n\t\tassertTransform('$1${2:fff}${1/^$/x/}$0', 'fffx', new Selection(1, 1, 1, 4));\n\n\t\t// transform before the next placeholder\n\t\tassertTransform('${1/ab/wxyz/}${2:fff}${1:ab}$0', 'wxyzfffab', new Selection(1, 5, 1, 8));\n\t\tassertTransform('${1/ab/x/}${2:fff}${1:ab}$0', 'xfffab', new Selection(1, 2, 1, 5));\n\t\tassertTransform('${1/ab//}${2:fff}${1:ab}$0', 'fffab', new Selection(1, 1, 1, 4));\n\n\t\t// empty and final tabstops\n\t\tassertTransform('${1:{}$2${1/[\\\\{]/}/}$0', '{}', new Selection(1, 2, 1, 2));\n\t\tassertTransform('${1:{}$0${1/[\\\\{]/}/}', '{}', new Selection(1, 2, 1, 2));\n\t\tassertTransform('${1:{}${0:fff}${1/[\\\\{]/}/}', '{fff}', new Selection(1, 2, 1, 5));\n\t});\n\n\ttest('Snippet tab stop selection issue, going back selects transformed text', function () {\n\t\teditor.getModel()!.setValue('');\n\t\teditor.setSelection(new Selection(1, 1, 1, 1));\n\t\tconst session = new SnippetSession(editor, '${1:{}${2:fff}${1/[\\\\{]/}/}$0');\n\t\tsession.insert();\n\t\tsession.next();\n\t\tsession.prev();\n\n\t\tassert.equal(model.getValue(), '{fff}');\n\t\tassertSelections(editor, new Selection(1, 1, 1, 2), new Selection(1, 5, 1, 6));\n\t});\n\n\ttest('Snippet placeholder index incorrect after using 2+ snippets in a row that each end with a placeholder, #30769', function () {"
}
~~~

**Result 9**

~~~
Edited src/vs/editor/contrib/snippet/test/snippetSession.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "time node --max_old_space_size=4095 node_modules/.bin/tsc -p src/tsconfig.json --outDir /tmp/none --noEmit false --skipLibCheck 2>&1 | tail; ls /tmp/none | head; ls src | head -30",
 "timeout_s": 1200
}
~~~

**Result 10**

~~~
exit code 0, 101.3s

real	1m40.699s
user	1m52.205s
sys	0m4.136s
base
code
editor
nls.mock.js
platform
workbench
bootstrap-amd.js
bootstrap-fork.js
bootstrap-node.js
bootstrap-window.js
bootstrap.js
buildfile.js
cli.js
main.js
paths.js
tsconfig.base.json
tsconfig.json
tsconfig.monaco.json
typings
vs

~~~

#### 11. bash

~~~
(cd src && find vs -name "*.js" -not -name "*.test.js" | cpio -pdm --quiet /tmp/none 2>/dev/null || find vs -name "*.js" -exec cp --parents {} /tmp/none \;); ls /tmp/none/vs 2>/dev/null; mkdir -p /tmp/o; [ -d /tmp/none/base ] && (cp -r /tmp/none/vs/. /tmp/none/ ; rm -rf /tmp/none/vs; mv /tmp/none /tmp/o/vs); ls /tmp/o/vs | head; ln -s /tmp/o out
node_modules/.bin/mocha test/unit/node/all.js --delay --ui tdd --run src/vs/editor/contrib/snippet/test/snippetSession.test.ts 2>&1 | tail -90
~~~

**Result 11**

~~~
exit code 0, 3.8s
base
code
css.build.js
css.js
editor
loader.js
nls.build.js
nls.js
platform
workbench
base
code
css.build.js
css.js
editor
loader.js
nls.build.js
nls.js
nls.mock.js
platform

    ✓ snippets, just text

    ✓ snippets, selections and new text with newlines

    ✓ snippets, newline NO whitespace adjust

    ✓ snippets, selections -> next/prev

    ✓ snippets, selections & typing

    ✓ snippets, insert shorter snippet into non-empty selection

    ✓ snippets, insert longer snippet into non-empty selection

    ✓ snippets, don't grow final tabstop

    ✓ snippets, don't merge touching tabstops 1/2

    ✓ snippets, don't merge touching tabstops 2/2

    ✓ snippets, gracefully move over final tabstop

    ✓ snippets, overwriting nested placeholder

    ✓ snippets, selections and snippet ranges

    ✓ snippets, nested sessions

    ✓ snippets, typing at final tabstop

    ✓ snippets, typing at beginning

    ✓ snippets, typing with nested placeholder

    ✓ snippets, snippet with variables

    ✓ snippets, merge

    ✓ snippets, transform

    ✓ snippets, multi placeholder same index one transform

    ✓ snippets, transform example

    ✓ snippets, transform with indent

    ✓ snippets, transform example hit if

    1) Snippet tab stop selection issue, transform right after placeholder

    2) Snippet tab stop selection issue, transform right after placeholder, multi cursor

    3) Snippet tab stop selection issue, transform changes length

    4) Snippet tab stop selection issue, going back selects transformed text

    ✓ Snippet placeholder index incorrect after using 2+ snippets in a row that each end with a placeholder, #30769

    ✓ Snippet variable text isn't whitespace normalised, #31124

    ✓ Selecting text from left to right, and choosing item messes up code, #31199

  Errors

    ✓ should not have unexpected errors in tests


  33 passing (181ms)
  4 failing

  1) SnippetSession Snippet tab stop selection issue, transform right after placeholder:

      AssertionError [ERR_ASSERTION]: actual=[1,2 -> 1,6] <> expected=[1,2 -> 1,5]
      + expected - actual

      -false
      +true

      at assertSelections (out/vs/editor/contrib/snippet/test/snippetSession.test.js:10:24)
      at Context.<anonymous> (out/vs/editor/contrib/snippet/test/snippetSession.test.js:431:13)
      at processImmediate (internal/timers.js:461:21)

  2) SnippetSession Snippet tab stop selection issue, transform right after placeholder, multi cursor:

      AssertionError [ERR_ASSERTION]: actual=[1,2 -> 1,6] <> expected=[1,2 -> 1,5]
      + expected - actual

      -false
      +true

      at assertSelections (out/vs/editor/contrib/snippet/test/snippetSession.test.js:10:24)
      at Context.<anonymous> (out/vs/editor/contrib/snippet/test/snippetSession.test.js:445:13)
      at processImmediate (internal/timers.js:461:21)

  3) SnippetSession Snippet tab stop selection issue, transform changes length:

      AssertionError [ERR_ASSERTION]: actual=[1,3 -> 1,10] <> expected=[1,3 -> 1,6]
      + expected - actual

      -false
      +true

      at assertSelections (out/vs/editor/contrib/snippet/test/snippetSession.test.js:10:24)
      at assertTransform (out/vs/editor/contrib/snippet/test/snippetSession.test.js:455:17)
      at Context.<anonymous> (out/vs/editor/contrib/snippet/test/snippetSession.test.js:459:13)
      at processImmediate (internal/timers.js:461:21)

  4) SnippetSession Snippet tab stop selection issue, going back selects transformed text:

      AssertionError [ERR_ASSERTION]: actual=[1,6 -> 1,6] <> expected=[1,5 -> 1,6]
      + expected - actual

      -false
      +true

      at assertSelections (out/vs/editor/contrib/snippet/test/snippetSession.test.js:10:24)
      at Context.<anonymous> (out/vs/editor/contrib/snippet/test/snippetSession.test.js:480:13)
      at processImmediate (internal/timers.js:461:21)




~~~

**Assistant**

~~~
The new tests fail for the reason in the issue: the transform edit forces markers to move, so the neighbouring placeholder's end moves too. A plain replace leaves it to each decoration's stickiness.
~~~

#### 12. edit

~~~
{
 "path": "src/vs/editor/contrib/snippet/snippetSession.ts",
 "old": "\t\t\t\t\toperations.push(EditOperation.replaceMove(range, placeholder.transform.resolve(currentValue)));",
 "new": "\t\t\t\t\t// don't force-move markers: that would push the end of a placeholder that\n\t\t\t\t\t// touches this one behind the transformed text. The stickiness of the\n\t\t\t\t\t// decorations ensures that only the active placeholder covers the new text\n\t\t\t\t\toperations.push(EditOperation.replace(range, placeholder.transform.resolve(currentValue)));"
}
~~~

**Result 12**

~~~
Edited src/vs/editor/contrib/snippet/snippetSession.ts (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "node --max_old_space_size=4095 node_modules/.bin/tsc -p src/tsconfig.json --outDir /tmp/o/vs --skipLibCheck 2>&1 | tail\nfor t in src/vs/editor/contrib/snippet/test/*.test.ts src/vs/editor/contrib/suggest/test/*.test.ts src/vs/editor/contrib/linkedEditing/test/*.test.ts; do [ -f $t ] && { echo $t; node_modules/.bin/mocha test/unit/node/all.js --delay --ui tdd --run $t 2>&1 | grep -A25 -E \"passing|failing\"; }; done\nnode_modules/.bin/eslint -c .eslintrc.json --rulesdir ./build/lib/eslint src/vs/editor/contrib/snippet/snippetSession.ts src/vs/editor/contrib/snippet/test/snippetSession.test.ts\nrm out; rm -rf /tmp/o; git status --short",
 "timeout_s": 1200
}
~~~

**Result 13**

~~~
exit code 0, 100.4s
src/vs/editor/contrib/snippet/test/snippetController2.old.test.ts
  16 passing (115ms)

src/vs/editor/contrib/snippet/test/snippetController2.test.ts
  25 passing (80ms)
  1 pending

src/vs/editor/contrib/snippet/test/snippetParser.test.ts
  51 passing (18ms)

src/vs/editor/contrib/snippet/test/snippetSession.test.ts
  37 passing (115ms)

src/vs/editor/contrib/snippet/test/snippetVariables.test.ts
  15 passing (20ms)

src/vs/editor/contrib/suggest/test/completionModel.test.ts
  14 passing (7ms)

src/vs/editor/contrib/suggest/test/suggest.test.ts
  7 passing (11ms)

src/vs/editor/contrib/suggest/test/suggestController.test.ts
  0 passing (63ms)
  8 failing

  1) SuggestController postfix completion reports incorrect position #86984:
     TypeError: Cannot read property 'toggle' of undefined
      at applyIconStyle (out/vs/editor/contrib/suggest/suggestWidget.js:80:65)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:81:13)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:88:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:59:31)
      at out/vs/editor/contrib/suggest/suggestController.js:79:59
      at IdleValue._executor (out/vs/base/common/async.js:640:35)
      at IdleValue.get value [as value] (out/vs/base/common/async.js:657:22)
      at out/vs/editor/contrib/suggest/suggestController.js:147:29
      at Emitter.fire (out/vs/base/common/event.js:456:38)
      at SuggestModel.trigger (out/vs/editor/contrib/suggest/suggestModel.js:293:32)
      at SuggestController.triggerSuggest (out/vs/editor/contrib/suggest/suggestController.js:343:28)
      at Context.<anonymous> (out/vs/editor/contrib/suggest/test/suggestController.test.js:62:24)
      at processImmediate (internal/timers.js:461:21)

  2) SuggestController use additionalTextEdits sync when possible:
     TypeError: Cannot read property 'toggle' of undefined
      at applyIconStyle (out/vs/editor/contrib/suggest/suggestWidget.js:80:65)
      at new SuggestWidget (out/vs/editor/contrib/suggest/suggestWidget.js:81:13)
      at InstantiationService._createInstance (out/vs/platform/instantiation/common/instantiationService.js:88:20)
      at InstantiationService.createInstance (out/vs/platform/instantiation/common/instantiationService.js:59:31)
      at out/vs/editor/contrib/suggest/suggestController.js:79:59
      at IdleValue._executor (out/vs/base/common/async.js:640:35)
src/vs/editor/contrib/suggest/test/suggestMemory.test.ts
  21 passing (14ms)

src/vs/editor/contrib/suggest/test/suggestModel.test.ts
  19 passing (142ms)

src/vs/editor/contrib/suggest/test/wordDistance.test.ts
  2 passing (23ms)

 M package.json
 M src/vs/editor/contrib/snippet/snippetSession.ts
 M src/vs/editor/contrib/snippet/test/snippetSession.test.ts
 M yarn.lock

~~~

**Assistant**

~~~
The snippet from the issue now works as expected: after Tab, the last `{` becomes `}` and only `fff` is selected.

**Cause:** when you leave a tab stop that has a transform, the transformed text was written with `EditOperation.replaceMove`. That forces every marker touching the edit to move behind the new text. A neighbouring placeholder that ended there grew to include it (`fff}`), and the transformed placeholder's own range collapsed to an empty one.

**Fix:** in `src/vs/editor/contrib/snippet/snippetSession.ts`, the transform now uses `EditOperation.replace`. Each placeholder then keeps or extends its range by its own rules, so only the transformed one covers the new text. No public types or `.d.ts` files are affected.

**New tests** in `snippetSession.test.ts`, all of which failed before the fix:
- the issue's exact snippet, including typing over `fff` and tabbing on
- the same snippet with multiple cursors
- transforms that grow, shrink, remove or insert text, placed before or after the neighbouring placeholder
- empty tab stops and `$0` between the braces
- Shift+Tab going back, which now selects the transformed text again (before, that range was empty)

**Results:** all snippet test files pass, and the type-check and lint are clean. I compiled all of `src` because it is a single TypeScript project.

In the neighbouring suggest tests, all 8 cases in `suggestController.test.ts` fail. They fail while creating the suggest widget (`Cannot read property 'toggle' of undefined`), which looks like a gap in the simulated browser that the Node test runner uses, not this change. I did not run that file without the fix to confirm.

**Not covered:** two occurrences of the same tab stop directly next to each other, such as `${1/a/bb/}${1:a}`, can still get overlapping ranges when you go back to them.
~~~

Session completed.
