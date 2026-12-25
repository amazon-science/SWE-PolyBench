# microsoft__vscode-157682

Local evaluation result: resolved.

Submitted patch SHA-256: `66d995a6175b28f7163d1c8971c6e821be9cc19fdfb60772c8172e821ca17165`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash (JSON string)

~~~
"cd /testbed && git log --oneline | head -3; git status --short | head; ls; grep -rniE \"update import|add import|fixMissingImport|fixName|preferred\" extensions/typescript-language-features/src --include=*.ts | head -60; ls extensions/typescript-language-features/src/test/* "
~~~

#### 2. bash

~~~
cd /testbed && cat extensions/typescript-language-features/src/languageFeatures/quickFix.ts; ls src/vs/editor/contrib/codeAction/browser src/vs/editor/contrib/codeAction/test/browser; git log --oneline -8 -- extensions/typescript-language-features/src/languageFeatures/quickFix.ts src/vs/editor/contrib/codeAction
~~~

**Result 1**

~~~
exit code 0, 2.1s
651361e0aa7 Update commands.json with new reason flag (#157670)
bcb31b9cfb2 disable nls on the web for now (#157665)
41d9c496597 Merge pull request #157635 from microsoft/tyriar/finalize_si_2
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
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:14:import * as fixNames from '../utils/fixNames';
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:23:	readonly fixName: string;
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:35:		for (const { codes, fixName } of fixes) {
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:54:			const fix = response.body?.find(fix => fix.fixName === fixName);
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:72:		for (const { codes, fixName } of fixes) {
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:91:			const fix = response.body?.find(fix => fix.fixName === fixName);
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:143:			{ codes: errorCodes.incorrectlyImplementsInterface, fixName: fixNames.classIncorrectlyImplementsInterface },
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:144:			{ codes: errorCodes.asyncOnlyAllowedInAsyncFunctions, fixName: fixNames.awaitInSyncFunction },
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:148:			{ codes: errorCodes.unreachableCode, fixName: fixNames.unreachableCode }
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:164:			{ codes: errorCodes.variableDeclaredButNeverUsed, fixName: fixNames.unusedIdentifier },
extensions/typescript-language-features/src/languageFeatures/fixAll.ts:180:			{ codes: errorCodes.cannotFindName, fixName: fixNames.fixImport }
extensions/typescript-language-features/src/languageFeatures/fileReferences.ts:70:			const existingSetting = config.inspect<string>('preferredLocation');
extensions/typescript-language-features/src/languageFeatures/fileReferences.ts:72:			await config.update('preferredLocation', 'view');
extensions/typescript-language-features/src/languageFeatures/fileReferences.ts:76:				await config.update('preferredLocation', existingSetting?.workspaceFolderValue ?? existingSetting?.workspaceValue);
extensions/typescript-language-features/src/languageFeatures/updatePathsOnRename.ts:165:				? localize('prompt', "Update imports for '{0}'?", path.basename(newResources[0].fsPath))
extensions/typescript-language-features/src/languageFeatures/updatePathsOnRename.ts:166:				: this.getConfirmMessage(localize('promptMoreThanOne', "Update imports for the following {0} files?", newResources.length), newResources), {
extensions/typescript-language-features/src/languageFeatures/updatePathsOnRename.ts:176:			title: localize('always.title', "Always automatically update imports"),
extensions/typescript-language-features/src/languageFeatures/updatePathsOnRename.ts:179:			title: localize('never.title', "Never automatically update imports"),
extensions/typescript-language-features/src/languageFeatures/refactor.ts:386:		codeAction.isPreferred = TypeScriptRefactorProvider.isPreferred(action, allActions);
extensions/typescript-language-features/src/languageFeatures/refactor.ts:408:	private static isPreferred(
extensions/typescript-language-features/src/languageFeatures/refactor.ts:413:			// Only mark the action with the lowest scope as preferred
extensions/typescript-language-features/src/languageFeatures/refactor.ts:450:			disabledAction.isPreferred = true;
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:16:import * as fixNames from '../utils/fixNames';
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:41:				"fixName" : { "classification": "PublicNonPersonalData", "purpose": "FeatureInsight" },
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:48:			fixName: action.fixName
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:72:				"fixName" : { "classification": "PublicNonPersonalData", "purpose": "FeatureInsight" },
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:79:			fixName: args.action.tsAction.fixName
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:151:			if (action.tsAction.fixName === existing.tsAction.fixName && equals(action.edit, existing.edit)) {
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:252:			action.isPreferred = isPreferredFix(action, allActions);
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:375:const preferredFixes = new Map<string, { readonly priority: number; readonly thereCanOnlyBeOne?: boolean }>([
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:376:	[fixNames.annotateWithTypeFromJSDoc, { priority: 2 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:377:	[fixNames.constructorForDerivedNeedSuperCall, { priority: 2 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:378:	[fixNames.extendsInterfaceBecomesImplements, { priority: 2 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:379:	[fixNames.awaitInSyncFunction, { priority: 2 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:380:	[fixNames.classIncorrectlyImplementsInterface, { priority: 3 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:381:	[fixNames.classDoesntImplementInheritedAbstractMember, { priority: 3 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:382:	[fixNames.unreachableCode, { priority: 2 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:383:	[fixNames.unusedIdentifier, { priority: 2 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:384:	[fixNames.forgottenThisPropertyAccess, { priority: 2 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:385:	[fixNames.spelling, { priority: 0 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:386:	[fixNames.addMissingAwait, { priority: 2 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:387:	[fixNames.addMissingOverride, { priority: 2 }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:388:	[fixNames.fixImport, { priority: 1, thereCanOnlyBeOne: true }],
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:391:function isPreferredFix(
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:399:	const fixPriority = preferredFixes.get(action.tsAction.fixName);
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:413:		const otherFixPriority = preferredFixes.get(otherAction.tsAction.fixName);
extensions/typescript-language-features/src/languageFeatures/quickFix.ts:420:		if (fixPriority.thereCanOnlyBeOne && action.tsAction.fixName === otherAction.tsAction.fixName) {
extensions/typescript-language-features/src/test/smoke/quickFix.test.ts:27:	test('Fix all should not be marked as preferred #97866', async () => {
extensions/typescript-language-features/src/test/smoke/quickFix.test.ts:46:	test('Add import should be a preferred fix if there is only one possible import', async () => {
extensions/typescript-language-features/src/test/smoke/quickFix.test.ts:71:	test('Add import should not be a preferred fix if are multiple possible imports', async () => {
extensions/typescript-language-features/src/test/smoke/quickFix.test.ts:149:	test('Add all missing imports should come after other add import fixes #98613', async () => {
extensions/typescript-language-features/src/test/index.ts
extensions/typescript-language-features/src/test/suggestTestHelpers.ts
extensions/typescript-language-features/src/test/testUtils.ts

extensions/typescript-language-features/src/test/smoke:
completions.test.ts
fixAll.test.ts
index.ts
jsDocCompletions.test.ts
quickFix.test.ts
referencesCodeLens.test.ts

extensions/typescript-language-features/src/test/unit:
cachedResponse.test.ts
functionCallSnippet.test.ts
index.ts
jsdocSnippet.test.ts
onEnter.test.ts
previewer.test.ts
requestQueue.test.ts
server.test.ts

~~~

**Result 2**

~~~
exit code 0, 0.4s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as vscode from 'vscode';
import * as nls from 'vscode-nls';
import { Command, CommandManager } from '../commands/commandManager';
import type * as Proto from '../protocol';
import { ClientCapability, ITypeScriptServiceClient } from '../typescriptService';
import API from '../utils/api';
import { nulToken } from '../utils/cancellation';
import { applyCodeActionCommands, getEditForCodeAction } from '../utils/codeAction';
import { conditionalRegistration, requireSomeCapability } from '../utils/dependentRegistration';
import { DocumentSelector } from '../utils/documentSelector';
import * as fixNames from '../utils/fixNames';
import { memoize } from '../utils/memoize';
import { equals } from '../utils/objects';
import { TelemetryReporter } from '../utils/telemetry';
import * as typeConverters from '../utils/typeConverters';
import { DiagnosticsManager } from './diagnostics';
import FileConfigurationManager from './fileConfigurationManager';

const localize = nls.loadMessageBundle();

class ApplyCodeActionCommand implements Command {
	public static readonly ID = '_typescript.applyCodeActionCommand';
	public readonly id = ApplyCodeActionCommand.ID;

	constructor(
		private readonly client: ITypeScriptServiceClient,
		private readonly telemetryReporter: TelemetryReporter,
	) { }

	public async execute(
		action: Proto.CodeFixAction
	): Promise<boolean> {
		/* __GDPR__
			"quickFix.execute" : {
				"owner": "mjbvz",
				"fixName" : { "classification": "PublicNonPersonalData", "purpose": "FeatureInsight" },
				"${include}": [
					"${TypeScriptCommonProperties}"
				]
			}
		*/
		this.telemetryReporter.logTelemetry('quickFix.execute', {
			fixName: action.fixName
		});

		return applyCodeActionCommands(this.client, action.commands, nulToken);
	}
}

type ApplyFixAllCodeAction_args = {
	readonly action: VsCodeFixAllCodeAction;
};

class ApplyFixAllCodeAction implements Command {
	public static readonly ID = '_typescript.applyFixAllCodeAction';
	public readonly id = ApplyFixAllCodeAction.ID;

	constructor(
		private readonly client: ITypeScriptServiceClient,
		private readonly telemetryReporter: TelemetryReporter,
	) { }

	public async execute(args: ApplyFixAllCodeAction_args): Promise<void> {
		/* __GDPR__
			"quickFixAll.execute" : {
				"owner": "mjbvz",
				"fixName" : { "classification": "PublicNonPersonalData", "purpose": "FeatureInsight" },
				"${include}": [
					"${TypeScriptCommonProperties}"
				]
			}
		*/
		this.telemetryReporter.logTelemetry('quickFixAll.execute', {
			fixName: args.action.tsAction.fixName
		});

		if (args.action.combinedResponse) {
			await applyCodeActionCommands(this.client, args.action.combinedResponse.body.commands, nulToken);
		}
	}
}

/**
 * Unique set of diagnostics keyed on diagnostic range and error code.
 */
class DiagnosticsSet {
	public static from(diagnostics: vscode.Diagnostic[]) {
		const values = new Map<string, vscode.Diagnostic>();
		for (const diagnostic of diagnostics) {
			values.set(DiagnosticsSet.key(diagnostic), diagnostic);
		}
		return new DiagnosticsSet(values);
	}

	private static key(diagnostic: vscode.Diagnostic) {
		const { start, end } = diagnostic.range;
		return `${diagnostic.code}-${start.line},${start.character}-${end.line},${end.character}`;
	}

	private constructor(
		private readonly _values: Map<string, vscode.Diagnostic>
	) { }

	public get values(): Iterable<vscode.Diagnostic> {
		return this._values.values();
	}

	public get size() {
		return this._values.size;
	}
}

class VsCodeCodeAction extends vscode.CodeAction {
	constructor(
		public readonly tsAction: Proto.CodeFixAction,
		title: string,
		kind: vscode.CodeActionKind
	) {
		super(title, kind);
	}
}

class VsCodeFixAllCodeAction extends VsCodeCodeAction {
	constructor(
		tsAction: Proto.CodeFixAction,
		public readonly file: string,
		title: string,
		kind: vscode.CodeActionKind
	) {
		super(tsAction, title, kind);
	}

	public combinedResponse?: Proto.GetCombinedCodeFixResponse;
}

class CodeActionSet {
	private readonly _actions = new Set<VsCodeCodeAction>();
	private readonly _fixAllActions = new Map<{}, VsCodeCodeAction>();

	public get values(): Iterable<VsCodeCodeAction> {
		return this._actions;
	}

	public addAction(action: VsCodeCodeAction) {
		for (const existing of this._actions) {
			if (action.tsAction.fixName === existing.tsAction.fixName && equals(action.edit, existing.edit)) {
				this._actions.delete(existing);
			}
		}

		this._actions.add(action);

		if (action.tsAction.fixId) {
			// If we have an existing fix all action, then make sure it follows this action
			const existingFixAll = this._fixAllActions.get(action.tsAction.fixId);
			if (existingFixAll) {
				this._actions.delete(existingFixAll);
				this._actions.add(existingFixAll);
			}
		}
	}

	public addFixAllAction(fixId: {}, action: VsCodeCodeAction) {
		const existing = this._fixAllActions.get(fixId);
		if (existing) {
			// reinsert action at back of actions list
			this._actions.delete(existing);
		}
		this.addAction(action);
		this._fixAllActions.set(fixId, action);
	}

	public hasFixAllAction(fixId: {}) {
		return this._fixAllActions.has(fixId);
	}
}

class SupportedCodeActionProvider {
	public constructor(
		private readonly client: ITypeScriptServiceClient
	) { }

	public async getFixableDiagnosticsForContext(context: vscode.CodeActionContext): Promise<DiagnosticsSet> {
		const fixableCodes = await this.fixableDiagnosticCodes;
		return DiagnosticsSet.from(
			context.diagnostics.filter(diagnostic => typeof diagnostic.code !== 'undefined' && fixableCodes.has(diagnostic.code + '')));
	}

	@memoize
	private get fixableDiagnosticCodes(): Thenable<Set<string>> {
		return this.client.execute('getSupportedCodeFixes', null, nulToken)
			.then(response => response.type === 'response' ? response.body || [] : [])
			.then(codes => new Set(codes));
	}
}

class TypeScriptQuickFixProvider implements vscode.CodeActionProvider<VsCodeCodeAction> {

	public static readonly metadata: vscode.CodeActionProviderMetadata = {
		providedCodeActionKinds: [vscode.CodeActionKind.QuickFix]
	};

	private readonly supportedCodeActionProvider: SupportedCodeActionProvider;

	constructor(
		private readonly client: ITypeScriptServiceClient,
		private readonly formattingConfigurationManager: FileConfigurationManager,
		commandManager: CommandManager,
		private readonly diagnosticsManager: DiagnosticsManager,
		telemetryReporter: TelemetryReporter
	) {
		commandManager.register(new ApplyCodeActionCommand(client, telemetryReporter));
		commandManager.register(new ApplyFixAllCodeAction(client, telemetryReporter));

		this.supportedCodeActionProvider = new SupportedCodeActionProvider(client);
	}

	public async provideCodeActions(
		document: vscode.TextDocument,
		_range: vscode.Range,
		context: vscode.CodeActionContext,
		token: vscode.CancellationToken
	): Promise<VsCodeCodeAction[]> {
		const file = this.client.toOpenedFilePath(document);
		if (!file) {
			return [];
		}

		const fixableDiagnostics = await this.supportedCodeActionProvider.getFixableDiagnosticsForContext(context);
		if (!fixableDiagnostics.size) {
			return [];
		}

		if (this.client.bufferSyncSupport.hasPendingDiagnostics(document.uri)) {
			return [];
		}

		await this.formattingConfigurationManager.ensureConfigurationForDocument(document, token);

		const results = new CodeActionSet();
		for (const diagnostic of fixableDiagnostics.values) {
			await this.getFixesForDiagnostic(document, file, diagnostic, results, token);
		}

		const allActions = Array.from(results.values);
		for (const action of allActions) {
			action.isPreferred = isPreferredFix(action, allActions);
		}
		return allActions;
	}

	public async resolveCodeAction(codeAction: VsCodeCodeAction, token: vscode.CancellationToken): Promise<VsCodeCodeAction> {
		if (!(codeAction instanceof VsCodeFixAllCodeAction) || !codeAction.tsAction.fixId) {
			return codeAction;
		}

		const arg: Proto.GetCombinedCodeFixRequestArgs = {
			scope: {
				type: 'file',
				args: { file: codeAction.file }
			},
			fixId: codeAction.tsAction.fixId,
		};

		const response = await this.client.execute('getCombinedCodeFix', arg, token);
		if (response.type === 'response') {
			codeAction.combinedResponse = response;
			codeAction.edit = typeConverters.WorkspaceEdit.fromFileCodeEdits(this.client, response.body.changes);
		}

		return codeAction;
	}

	private async getFixesForDiagnostic(
		document: vscode.TextDocument,
		file: string,
		diagnostic: vscode.Diagnostic,
		results: CodeActionSet,
		token: vscode.CancellationToken,
	): Promise<CodeActionSet> {
		const args: Proto.CodeFixRequestArgs = {
			...typeConverters.Range.toFileRangeRequestArgs(file, diagnostic.range),
			errorCodes: [+(diagnostic.code!)]
		};
		const response = await this.client.execute('getCodeFixes', args, token);
		if (response.type !== 'response' || !response.body) {
			return results;
		}

		for (const tsCodeFix of response.body) {
			this.addAllFixesForTsCodeAction(results, document, file, diagnostic, tsCodeFix as Proto.CodeFixAction);
		}
		return results;
	}

	private addAllFixesForTsCodeAction(
		results: CodeActionSet,
		document: vscode.TextDocument,
		file: string,
		diagnostic: vscode.Diagnostic,
		tsAction: Proto.CodeFixAction
	): CodeActionSet {
		results.addAction(this.getSingleFixForTsCodeAction(diagnostic, tsAction));
		this.addFixAllForTsCodeAction(results, document, file, diagnostic, tsAction as Proto.CodeFixAction);
		return results;
	}

	private getSingleFixForTsCodeAction(
		diagnostic: vscode.Diagnostic,
		tsAction: Proto.CodeFixAction
	): VsCodeCodeAction {
		const codeAction = new VsCodeCodeAction(tsAction, tsAction.description, vscode.CodeActionKind.QuickFix);
		codeAction.edit = getEditForCodeAction(this.client, tsAction);
		codeAction.diagnostics = [diagnostic];
		codeAction.command = {
			command: ApplyCodeActionCommand.ID,
			arguments: [tsAction],
			title: ''
		};
		return codeAction;
	}

	private addFixAllForTsCodeAction(
		results: CodeActionSet,
		document: vscode.TextDocument,
		file: string,
		diagnostic: vscode.Diagnostic,
		tsAction: Proto.CodeFixAction,
	): CodeActionSet {
		if (!tsAction.fixId || this.client.apiVersion.lt(API.v270) || results.hasFixAllAction(tsAction.fixId)) {
			return results;
		}

		// Make sure there are multiple diagnostics of the same type in the file
		if (!this.diagnosticsManager.getDiagnostics(document.uri).some(x => {
			if (x === diagnostic) {
				return false;
			}
			return x.code === diagnostic.code
				|| (fixAllErrorCodes.has(x.code as number) && fixAllErrorCodes.get(x.code as number) === fixAllErrorCodes.get(diagnostic.code as number));
		})) {
			return results;
		}

		const action = new VsCodeFixAllCodeAction(
			tsAction,
			file,
			tsAction.fixAllDescription || localize('fixAllInFileLabel', '{0} (Fix all in file)', tsAction.description),
			vscode.CodeActionKind.QuickFix);

		action.diagnostics = [diagnostic];
		action.command = {
			command: ApplyFixAllCodeAction.ID,
			arguments: [<ApplyFixAllCodeAction_args>{ action }],
			title: ''
		};
		results.addFixAllAction(tsAction.fixId, action);
		return results;
	}
}

// Some fix all actions can actually fix multiple differnt diagnostics. Make sure we still show the fix all action
// in such cases
const fixAllErrorCodes = new Map<number, number>([
	// Missing async
	[2339, 2339],
	[2345, 2339],
]);

const preferredFixes = new Map<string, { readonly priority: number; readonly thereCanOnlyBeOne?: boolean }>([
	[fixNames.annotateWithTypeFromJSDoc, { priority: 2 }],
	[fixNames.constructorForDerivedNeedSuperCall, { priority: 2 }],
	[fixNames.extendsInterfaceBecomesImplements, { priority: 2 }],
	[fixNames.awaitInSyncFunction, { priority: 2 }],
	[fixNames.classIncorrectlyImplementsInterface, { priority: 3 }],
	[fixNames.classDoesntImplementInheritedAbstractMember, { priority: 3 }],
	[fixNames.unreachableCode, { priority: 2 }],
	[fixNames.unusedIdentifier, { priority: 2 }],
	[fixNames.forgottenThisPropertyAccess, { priority: 2 }],
	[fixNames.spelling, { priority: 0 }],
	[fixNames.addMissingAwait, { priority: 2 }],
	[fixNames.addMissingOverride, { priority: 2 }],
	[fixNames.fixImport, { priority: 1, thereCanOnlyBeOne: true }],
]);

function isPreferredFix(
	action: VsCodeCodeAction,
	allActions: readonly VsCodeCodeAction[]
): boolean {
	if (action instanceof VsCodeFixAllCodeAction) {
		return false;
	}

	const fixPriority = preferredFixes.get(action.tsAction.fixName);
	if (!fixPriority) {
		return false;
	}

	return allActions.every(otherAction => {
		if (otherAction === action) {
			return true;
		}

		if (otherAction instanceof VsCodeFixAllCodeAction) {
			return true;
		}

		const otherFixPriority = preferredFixes.get(otherAction.tsAction.fixName);
		if (!otherFixPriority || otherFixPriority.priority < fixPriority.priority) {
			return true;
		} else if (otherFixPriority.priority > fixPriority.priority) {
			return false;
		}

		if (fixPriority.thereCanOnlyBeOne && action.tsAction.fixName === otherAction.tsAction.fixName) {
			return false;
		}

		return true;
	});
}

export function register(
	selector: DocumentSelector,
	client: ITypeScriptServiceClient,
	fileConfigurationManager: FileConfigurationManager,
	commandManager: CommandManager,
	diagnosticsManager: DiagnosticsManager,
	telemetryReporter: TelemetryReporter
) {
	return conditionalRegistration([
		requireSomeCapability(client, ClientCapability.Semantic),
	], () => {
		return vscode.languages.registerCodeActionsProvider(selector.semantic,
			new TypeScriptQuickFixProvider(client, fileConfigurationManager, commandManager, diagnosticsManager, telemetryReporter),
			TypeScriptQuickFixProvider.metadata);
	});
}
src/vs/editor/contrib/codeAction/browser:
codeAction.ts
codeActionCommands.ts
codeActionContributions.ts
codeActionMenu.ts
codeActionModel.ts
codeActionUi.ts
codeActionWidgetContribution.ts
lightBulbWidget.css
lightBulbWidget.ts
media
types.ts

src/vs/editor/contrib/codeAction/test/browser:
codeAction.test.ts
codeActionKeybindingResolver.test.ts
codeActionModel.test.ts
ff7e53a5758 Respect original ordering of quick fixes (#157104)
a951adfd4fa Fix sorting of preferred refactorings above quick fixes (#157047)
743b756d572 Bugfix for code action clicking #157017
e369a2bca0c Enabled Code Action Widget by default + disabled action hovers
fb66467d1e4 Bugfix on enter/arrow/mouse interaction for code action widget (fixes #156587)
af67e60687f fix naming on hover
181df9e7929 added global ID for documentation
d31f53b5dc0 code clean up and fix on documentation type check

~~~

#### 3. bash

~~~
cd /testbed && git log -5 --format='%h %ad %s' -- src/vs/editor/contrib/codeAction; git show ff7e53a5758 a951adfd4fa; cat src/vs/editor/contrib/codeAction/browser/codeAction.ts
~~~

**Result 3**

~~~
exit code 0, 0.4s
ff7e53a5758 Thu Aug 4 11:06:57 2022 -0700 Respect original ordering of quick fixes (#157104)
a951adfd4fa Thu Aug 4 08:44:54 2022 -0700 Fix sorting of preferred refactorings above quick fixes (#157047)
743b756d572 Wed Aug 3 10:25:23 2022 -0700 Bugfix for code action clicking #157017
e369a2bca0c Tue Aug 2 17:18:11 2022 -0700 Enabled Code Action Widget by default + disabled action hovers
fb66467d1e4 Thu Jul 28 11:35:10 2022 -0700 Bugfix on enter/arrow/mouse interaction for code action widget (fixes #156587)
commit ff7e53a5758d79825b986713abed333883dc6c47
Author: [author removed]
Date:   Thu Aug 4 11:06:57 2022 -0700

    Respect original ordering of quick fixes (#157104)

    Fixes #126393

diff --git a/src/vs/editor/contrib/codeAction/browser/codeAction.ts b/src/vs/editor/contrib/codeAction/browser/codeAction.ts
index 1131773f70d..009f7b05ca8 100644
--- a/src/vs/editor/contrib/codeAction/browser/codeAction.ts
+++ b/src/vs/editor/contrib/codeAction/browser/codeAction.ts
@@ -72,15 +72,11 @@ class ManagedCodeActionSet extends Disposable implements CodeActionSet {

    private static codeActionsComparator({ action: a }: CodeActionItem, { action: b }: CodeActionItem): number {
        if (isNonEmptyArray(a.diagnostics)) {
-			if (isNonEmptyArray(b.diagnostics)) {
-				return ManagedCodeActionSet.codeActionsPreferredComparator(a, b) || a.diagnostics[0].message.localeCompare(b.diagnostics[0].message);
-			} else {
-				return -1;
-			}
+			return -1;
        } else if (isNonEmptyArray(b.diagnostics)) {
            return 1;
        } else {
-			return ManagedCodeActionSet.codeActionsPreferredComparator(a, b);	// both have no diagnostics
+			return ManagedCodeActionSet.codeActionsPreferredComparator(a, b); // both have no diagnostics
        }
    }


commit a951adfd4facdc9244c5608a159d9c7b7cd6b95e
Author: [author removed]
Date:   Thu Aug 4 08:44:54 2022 -0700

    Fix sorting of preferred refactorings above quick fixes (#157047)

    Fixes #156343

diff --git a/src/vs/editor/contrib/codeAction/browser/codeAction.ts b/src/vs/editor/contrib/codeAction/browser/codeAction.ts
index ff3e5abdb7b..1131773f70d 100644
--- a/src/vs/editor/contrib/codeAction/browser/codeAction.ts
+++ b/src/vs/editor/contrib/codeAction/browser/codeAction.ts
@@ -60,23 +60,27 @@ export interface CodeActionSet extends IDisposable {

 class ManagedCodeActionSet extends Disposable implements CodeActionSet {

-	private static codeActionsComparator({ action: a }: CodeActionItem, { action: b }: CodeActionItem): number {
+	private static codeActionsPreferredComparator(a: languages.CodeAction, b: languages.CodeAction): number {
        if (a.isPreferred && !b.isPreferred) {
            return -1;
        } else if (!a.isPreferred && b.isPreferred) {
            return 1;
+		} else {
+			return 0;
        }
+	}

+	private static codeActionsComparator({ action: a }: CodeActionItem, { action: b }: CodeActionItem): number {
        if (isNonEmptyArray(a.diagnostics)) {
            if (isNonEmptyArray(b.diagnostics)) {
-				return a.diagnostics[0].message.localeCompare(b.diagnostics[0].message);
+				return ManagedCodeActionSet.codeActionsPreferredComparator(a, b) || a.diagnostics[0].message.localeCompare(b.diagnostics[0].message);
            } else {
                return -1;
            }
        } else if (isNonEmptyArray(b.diagnostics)) {
            return 1;
        } else {
-			return 0;	// both have no diagnostics
+			return ManagedCodeActionSet.codeActionsPreferredComparator(a, b);	// both have no diagnostics
        }
    }

/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { coalesce, equals, isNonEmptyArray } from 'vs/base/common/arrays';
import { CancellationToken } from 'vs/base/common/cancellation';
import { illegalArgument, isCancellationError, onUnexpectedExternalError } from 'vs/base/common/errors';
import { Disposable, DisposableStore, IDisposable } from 'vs/base/common/lifecycle';
import { URI } from 'vs/base/common/uri';
import { TextModelCancellationTokenSource } from 'vs/editor/contrib/editorState/browser/editorState';
import { Range } from 'vs/editor/common/core/range';
import { Selection } from 'vs/editor/common/core/selection';
import { ITextModel } from 'vs/editor/common/model';
import * as languages from 'vs/editor/common/languages';
import { IModelService } from 'vs/editor/common/services/model';
import { CommandsRegistry } from 'vs/platform/commands/common/commands';
import { IProgress, Progress } from 'vs/platform/progress/common/progress';
import { CodeActionFilter, CodeActionKind, CodeActionTrigger, CodeActionTriggerSource, filtersAction, mayIncludeActionsOfKind } from './types';
import { LanguageFeatureRegistry } from 'vs/editor/common/languageFeatureRegistry';
import { ILanguageFeaturesService } from 'vs/editor/common/services/languageFeatures';

export const codeActionCommandId = 'editor.action.codeAction';
export const refactorCommandId = 'editor.action.refactor';
export const refactorPreviewCommandId = 'editor.action.refactor.preview';
export const sourceActionCommandId = 'editor.action.sourceAction';
export const organizeImportsCommandId = 'editor.action.organizeImports';
export const fixAllCommandId = 'editor.action.fixAll';

export class CodeActionItem {

	constructor(
		readonly action: languages.CodeAction,
		readonly provider: languages.CodeActionProvider | undefined,
	) { }

	async resolve(token: CancellationToken): Promise<this> {
		if (this.provider?.resolveCodeAction && !this.action.edit) {
			let action: languages.CodeAction | undefined | null;
			try {
				action = await this.provider.resolveCodeAction(this.action, token);
			} catch (err) {
				onUnexpectedExternalError(err);
			}
			if (action) {
				this.action.edit = action.edit;
			}
		}
		return this;
	}
}

export interface CodeActionSet extends IDisposable {
	readonly validActions: readonly CodeActionItem[];
	readonly allActions: readonly CodeActionItem[];
	readonly hasAutoFix: boolean;

	readonly documentation: readonly languages.Command[];
}

class ManagedCodeActionSet extends Disposable implements CodeActionSet {

	private static codeActionsPreferredComparator(a: languages.CodeAction, b: languages.CodeAction): number {
		if (a.isPreferred && !b.isPreferred) {
			return -1;
		} else if (!a.isPreferred && b.isPreferred) {
			return 1;
		} else {
			return 0;
		}
	}

	private static codeActionsComparator({ action: a }: CodeActionItem, { action: b }: CodeActionItem): number {
		if (isNonEmptyArray(a.diagnostics)) {
			return -1;
		} else if (isNonEmptyArray(b.diagnostics)) {
			return 1;
		} else {
			return ManagedCodeActionSet.codeActionsPreferredComparator(a, b); // both have no diagnostics
		}
	}

	public readonly validActions: readonly CodeActionItem[];
	public readonly allActions: readonly CodeActionItem[];

	public constructor(
		actions: readonly CodeActionItem[],
		public readonly documentation: readonly languages.Command[],
		disposables: DisposableStore,
	) {
		super();
		this._register(disposables);
		this.allActions = [...actions].sort(ManagedCodeActionSet.codeActionsComparator);
		this.validActions = this.allActions.filter(({ action }) => !action.disabled);
	}

	public get hasAutoFix() {
		return this.validActions.some(({ action: fix }) => !!fix.kind && CodeActionKind.QuickFix.contains(new CodeActionKind(fix.kind)) && !!fix.isPreferred);
	}
}


const emptyCodeActionsResponse = { actions: [] as CodeActionItem[], documentation: undefined };

export function getCodeActions(
	registry: LanguageFeatureRegistry<languages.CodeActionProvider>,
	model: ITextModel,
	rangeOrSelection: Range | Selection,
	trigger: CodeActionTrigger,
	progress: IProgress<languages.CodeActionProvider>,
	token: CancellationToken,
): Promise<CodeActionSet> {
	const filter = trigger.filter || {};

	const codeActionContext: languages.CodeActionContext = {
		only: filter.include?.value,
		trigger: trigger.type,
	};

	const cts = new TextModelCancellationTokenSource(model, token);
	const providers = getCodeActionProviders(registry, model, filter);

	const disposables = new DisposableStore();
	const promises = providers.map(async provider => {
		try {
			progress.report(provider);
			const providedCodeActions = await provider.provideCodeActions(model, rangeOrSelection, codeActionContext, cts.token);
			if (providedCodeActions) {
				disposables.add(providedCodeActions);
			}

			if (cts.token.isCancellationRequested) {
				return emptyCodeActionsResponse;
			}

			const filteredActions = (providedCodeActions?.actions || []).filter(action => action && filtersAction(filter, action));
			const documentation = getDocumentation(provider, filteredActions, filter.include);
			return {
				actions: filteredActions.map(action => new CodeActionItem(action, provider)),
				documentation
			};
		} catch (err) {
			if (isCancellationError(err)) {
				throw err;
			}
			onUnexpectedExternalError(err);
			return emptyCodeActionsResponse;
		}
	});

	const listener = registry.onDidChange(() => {
		const newProviders = registry.all(model);
		if (!equals(newProviders, providers)) {
			cts.cancel();
		}
	});

	return Promise.all(promises).then(actions => {
		const allActions = actions.map(x => x.actions).flat();
		const allDocumentation = coalesce(actions.map(x => x.documentation));
		return new ManagedCodeActionSet(allActions, allDocumentation, disposables);
	})
		.finally(() => {
			listener.dispose();
			cts.dispose();
		});
}

function getCodeActionProviders(
	registry: LanguageFeatureRegistry<languages.CodeActionProvider>,
	model: ITextModel,
	filter: CodeActionFilter
) {
	return registry.all(model)
		// Don't include providers that we know will not return code actions of interest
		.filter(provider => {
			if (!provider.providedCodeActionKinds) {
				// We don't know what type of actions this provider will return.
				return true;
			}
			return provider.providedCodeActionKinds.some(kind => mayIncludeActionsOfKind(filter, new CodeActionKind(kind)));
		});
}

function getDocumentation(
	provider: languages.CodeActionProvider,
	providedCodeActions: readonly languages.CodeAction[],
	only?: CodeActionKind
): languages.Command | undefined {
	if (!provider.documentation) {
		return undefined;
	}

	const documentation = provider.documentation.map(entry => ({ kind: new CodeActionKind(entry.kind), command: entry.command }));

	if (only) {
		let currentBest: { readonly kind: CodeActionKind; readonly command: languages.Command } | undefined;
		for (const entry of documentation) {
			if (entry.kind.contains(only)) {
				if (!currentBest) {
					currentBest = entry;
				} else {
					// Take best match
					if (currentBest.kind.contains(entry.kind)) {
						currentBest = entry;
					}
				}
			}
		}
		if (currentBest) {
			return currentBest?.command;
		}
	}

	// Otherwise, check to see if any of the provided actions match.
	for (const action of providedCodeActions) {
		if (!action.kind) {
			continue;
		}

		for (const entry of documentation) {
			if (entry.kind.contains(new CodeActionKind(action.kind))) {
				return entry.command;
			}
		}
	}
	return undefined;
}

CommandsRegistry.registerCommand('_executeCodeActionProvider', async function (accessor, resource: URI, rangeOrSelection: Range | Selection, kind?: string, itemResolveCount?: number): Promise<ReadonlyArray<languages.CodeAction>> {
	if (!(resource instanceof URI)) {
		throw illegalArgument();
	}

	const { codeActionProvider } = accessor.get(ILanguageFeaturesService);
	const model = accessor.get(IModelService).getModel(resource);
	if (!model) {
		throw illegalArgument();
	}

	const validatedRangeOrSelection = Selection.isISelection(rangeOrSelection)
		? Selection.liftSelection(rangeOrSelection)
		: Range.isIRange(rangeOrSelection)
			? model.validateRange(rangeOrSelection)
			: undefined;

	if (!validatedRangeOrSelection) {
		throw illegalArgument();
	}

	const include = typeof kind === 'string' ? new CodeActionKind(kind) : undefined;
	const codeActionSet = await getCodeActions(
		codeActionProvider,
		model,
		validatedRangeOrSelection,
		{ type: languages.CodeActionTriggerType.Invoke, triggerAction: CodeActionTriggerSource.Default, filter: { includeSourceActions: true, include } },
		Progress.None,
		CancellationToken.None);

	const resolving: Promise<any>[] = [];
	const resolveCount = Math.min(codeActionSet.validActions.length, typeof itemResolveCount === 'number' ? itemResolveCount : 0);
	for (let i = 0; i < resolveCount; i++) {
		resolving.push(codeActionSet.validActions[i].resolve(CancellationToken.None));
	}

	try {
		await Promise.all(resolving);
		return codeActionSet.validActions.map(item => item.action);
	} finally {
		setTimeout(() => codeActionSet.dispose(), 100);
	}
});

~~~

#### 4. bash

~~~
cd /testbed && cat src/vs/editor/contrib/codeAction/browser/codeActionMenu.ts; cat src/vs/editor/contrib/codeAction/browser/types.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as dom from 'vs/base/browser/dom';
import { IAnchor } from 'vs/base/browser/ui/contextview/contextview';
import { IListEvent, IListMouseEvent, IListRenderer } from 'vs/base/browser/ui/list/list';
import { List } from 'vs/base/browser/ui/list/listWidget';
import { Action, IAction, Separator } from 'vs/base/common/actions';
import { canceled } from 'vs/base/common/errors';
import { ResolvedKeybinding } from 'vs/base/common/keybindings';
import { Lazy } from 'vs/base/common/lazy';
import { Disposable, dispose, MutableDisposable, IDisposable, DisposableStore } from 'vs/base/common/lifecycle';
import 'vs/css!./media/action';
import { ICodeEditor } from 'vs/editor/browser/editorBrowser';
import { EditorOption } from 'vs/editor/common/config/editorOptions';
import { IPosition, Position } from 'vs/editor/common/core/position';
import { IEditorContribution, ScrollType } from 'vs/editor/common/editorCommon';
import { CodeAction, Command } from 'vs/editor/common/languages';
import { ITextModel } from 'vs/editor/common/model';
import { ILanguageFeaturesService } from 'vs/editor/common/services/languageFeatures';
import { codeActionCommandId, CodeActionItem, CodeActionSet, fixAllCommandId, organizeImportsCommandId, refactorCommandId, sourceActionCommandId } from 'vs/editor/contrib/codeAction/browser/codeAction';
import { CodeActionAutoApply, CodeActionCommandArgs, CodeActionKind, CodeActionTrigger, CodeActionTriggerSource } from 'vs/editor/contrib/codeAction/browser/types';
import { localize } from 'vs/nls';
import { IConfigurationService } from 'vs/platform/configuration/common/configuration';
import { IContextKey, IContextKeyService, RawContextKey } from 'vs/platform/contextkey/common/contextkey';
import { IContextMenuService, IContextViewService } from 'vs/platform/contextview/browser/contextView';
import { IKeybindingService } from 'vs/platform/keybinding/common/keybinding';
import { ResolvedKeybindingItem } from 'vs/platform/keybinding/common/resolvedKeybindingItem';
import { ITelemetryService } from 'vs/platform/telemetry/common/telemetry';
import { IThemeService } from 'vs/platform/theme/common/themeService';

export const Context = {
	Visible: new RawContextKey<boolean>('CodeActionMenuVisible', false, localize('CodeActionMenuVisible', "Whether the code action list widget is visible"))
};

interface CodeActionWidgetDelegate {
	onSelectCodeAction: (action: CodeActionItem, trigger: CodeActionTrigger) => Promise<any>;
}

interface ResolveCodeActionKeybinding {
	readonly kind: CodeActionKind;
	readonly preferred: boolean;
	readonly resolvedKeybinding: ResolvedKeybinding;
}

class CodeActionAction extends Action {
	constructor(
		public readonly action: CodeAction,
		callback: () => Promise<void>,
	) {
		super(action.command ? action.command.id : action.title, stripNewlines(action.title), undefined, !action.disabled, callback);
	}
}

function stripNewlines(str: string): string {
	return str.replace(/\r\n|\r|\n/g, ' ');
}

export interface CodeActionShowOptions {
	readonly includeDisabledActions: boolean;
	readonly fromLightbulb?: boolean;
}
export interface ICodeActionMenuItem {
	action: IAction;
	isSeparator: boolean;
	isEnabled: boolean;
	isDocumentation: boolean;
	index: number;
	disposables?: IDisposable[];
}

export interface ICodeMenuOptions {
	useCustomDrawn?: boolean;
	ariaLabel?: string;
	ariaDescription?: string;
	minBottomMargin?: number;
	optionsAsChildren?: boolean;
}

export interface ICodeActionMenuTemplateData {
	root: HTMLElement;
	text: HTMLElement;
	detail: HTMLElement;
	decoratorRight: HTMLElement;
	disposables: IDisposable[];
}

const TEMPLATE_ID = 'codeActionWidget';
const codeActionLineHeight = 26;

class CodeMenuRenderer implements IListRenderer<ICodeActionMenuItem, ICodeActionMenuTemplateData> {

	constructor(
		private readonly acceptKeybindings: [string, string],
		@IKeybindingService private readonly keybindingService: IKeybindingService,
	) { }

	get templateId(): string { return TEMPLATE_ID; }

	renderTemplate(container: HTMLElement): ICodeActionMenuTemplateData {
		const data: ICodeActionMenuTemplateData = Object.create(null);
		data.disposables = [];
		data.root = container;
		data.text = document.createElement('span');
		// data.detail = document.createElement('');
		container.append(data.text);
		// container.append(data.detail);

		return data;
	}
	renderElement(element: ICodeActionMenuItem, index: number, templateData: ICodeActionMenuTemplateData): void {
		const data: ICodeActionMenuTemplateData = templateData;
		const text = element.action.label;
		const isSeparator = element.isSeparator;

		element.isEnabled = element.action.enabled;

		if (element.action instanceof CodeActionAction) {

			// Check documentation type
			element.isDocumentation = element.action.action.kind === CodeActionMenu.documentationID;
			if (!element.isDocumentation) {

				// Check if action has disabled reason
				if (element.action.action.disabled) {
					data.root.title = element.action.action.disabled;
				} else {
					const updateLabel = () => {
						const [accept, preview] = this.acceptKeybindings;
						data.root.title = localize({ key: 'label', comment: ['placeholders are keybindings, e.g "F2 to Refactor, Shift+F2 to Preview"'] }, "{0} to Refactor, {1} to Preview", this.keybindingService.lookupKeybinding(accept)?.getLabel(), this.keybindingService.lookupKeybinding(preview)?.getLabel());
					};
					updateLabel();
				}
			}
		}

		data.text.textContent = text;

		if (!element.isEnabled) {
			data.root.classList.add('option-disabled');
			data.root.style.backgroundColor = 'transparent !important';
		} else {
			data.root.
...[12586 characters omitted]...
		getKeyBinding: action => action instanceof CodeActionAction ? resolver(action.action) : undefined,
			});
		}
	}

	private getMenuActions(
		trigger: CodeActionTrigger,
		actionsToShow: readonly CodeActionItem[],
		documentation: readonly Command[]
	): IAction[] {
		const toCodeActionAction = (item: CodeActionItem): CodeActionAction => new CodeActionAction(item.action, () => this._delegate.onSelectCodeAction(item, trigger));
		const result: IAction[] = actionsToShow
			.map(toCodeActionAction);

		const allDocumentation: Command[] = [...documentation];

		const model = this._editor.getModel();
		if (model && result.length) {
			for (const provider of this._languageFeaturesService.codeActionProvider.all(model)) {
				if (provider._getAdditionalMenuItems) {
					allDocumentation.push(...provider._getAdditionalMenuItems({ trigger: trigger.type, only: trigger.filter?.include?.value }, actionsToShow.map(item => item.action)));
				}
			}
		}

		if (allDocumentation.length) {
			result.push(new Separator(), ...allDocumentation.map(command => toCodeActionAction(new CodeActionItem({
				title: command.title,
				command: command,
				kind: CodeActionMenu.documentationID
			}, undefined))));
		}

		return result;
	}

	private _toCoords(position: IPosition): { x: number; y: number } {
		if (!this._editor.hasModel()) {
			return { x: 0, y: 0 };
		}
		this._editor.revealPosition(position, ScrollType.Immediate);
		this._editor.render();

		// Translate to absolute editor position
		const cursorCoords = this._editor.getScrolledVisiblePosition(position);
		const editorCoords = dom.getDomNodePagePosition(this._editor.getDomNode());
		const x = editorCoords.left + cursorCoords.left;
		const y = editorCoords.top + cursorCoords.top + cursorCoords.height;

		return { x, y };
	}
}

export class CodeActionKeybindingResolver {
	private static readonly codeActionCommands: readonly string[] = [
		refactorCommandId,
		codeActionCommandId,
		sourceActionCommandId,
		organizeImportsCommandId,
		fixAllCommandId
	];

	constructor(
		private readonly _keybindingProvider: {
			getKeybindings(): readonly ResolvedKeybindingItem[];
		},
	) { }

	public getResolver(): (action: CodeAction) => ResolvedKeybinding | undefined {
		// Lazy since we may not actually ever read the value
		const allCodeActionBindings = new Lazy<readonly ResolveCodeActionKeybinding[]>(() =>
			this._keybindingProvider.getKeybindings()
				.filter(item => CodeActionKeybindingResolver.codeActionCommands.indexOf(item.command!) >= 0)
				.filter(item => item.resolvedKeybinding)
				.map((item): ResolveCodeActionKeybinding => {
					// Special case these commands since they come built-in with VS Code and don't use 'commandArgs'
					let commandArgs = item.commandArgs;
					if (item.command === organizeImportsCommandId) {
						commandArgs = { kind: CodeActionKind.SourceOrganizeImports.value };
					} else if (item.command === fixAllCommandId) {
						commandArgs = { kind: CodeActionKind.SourceFixAll.value };
					}

					return {
						resolvedKeybinding: item.resolvedKeybinding!,
						...CodeActionCommandArgs.fromUser(commandArgs, {
							kind: CodeActionKind.None,
							apply: CodeActionAutoApply.Never
						})
					};
				}));

		return (action) => {
			if (action.kind) {
				const binding = this.bestKeybindingForCodeAction(action, allCodeActionBindings.getValue());
				return binding?.resolvedKeybinding;
			}
			return undefined;
		};
	}

	private bestKeybindingForCodeAction(
		action: CodeAction,
		candidates: readonly ResolveCodeActionKeybinding[],
	): ResolveCodeActionKeybinding | undefined {
		if (!action.kind) {
			return undefined;
		}
		const kind = new CodeActionKind(action.kind);

		return candidates
			.filter(candidate => candidate.kind.contains(kind))
			.filter(candidate => {
				if (candidate.preferred) {
					// If the candidate keybinding only applies to preferred actions, the this action must also be preferred
					return action.isPreferred;
				}
				return true;
			})
			.reduceRight((currentBest, candidate) => {
				if (!currentBest) {
					return candidate;
				}
				// Select the more specific binding
				return currentBest.kind.contains(candidate.kind) ? candidate : currentBest;
			}, undefined as ResolveCodeActionKeybinding | undefined);
	}
}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { Position } from 'vs/editor/common/core/position';
import { CodeAction, CodeActionTriggerType } from 'vs/editor/common/languages';

export class CodeActionKind {
	private static readonly sep = '.';

	public static readonly None = new CodeActionKind('@@none@@'); // Special code action that contains nothing
	public static readonly Empty = new CodeActionKind('');
	public static readonly QuickFix = new CodeActionKind('quickfix');
	public static readonly Refactor = new CodeActionKind('refactor');
	public static readonly Source = new CodeActionKind('source');
	public static readonly SourceOrganizeImports = CodeActionKind.Source.append('organizeImports');
	public static readonly SourceFixAll = CodeActionKind.Source.append('fixAll');

	constructor(
		public readonly value: string
	) { }

	public equals(other: CodeActionKind): boolean {
		return this.value === other.value;
	}

	public contains(other: CodeActionKind): boolean {
		return this.equals(other) || this.value === '' || other.value.startsWith(this.value + CodeActionKind.sep);
	}

	public intersects(other: CodeActionKind): boolean {
		return this.contains(other) || other.contains(this);
	}

	public append(part: string): CodeActionKind {
		return new CodeActionKind(this.value + CodeActionKind.sep + part);
	}
}

export const enum CodeActionAutoApply {
	IfSingle = 'ifSingle',
	First = 'first',
	Never = 'never',
}

export enum CodeActionTriggerSource {
	Refactor = 'refactor',
	RefactorPreview = 'refactor preview',
	Lightbulb = 'lightbulb',
	Default = 'other (default)',
	SourceAction = 'source action',
	QuickFix = 'quick fix action',
	FixAll = 'fix all',
	OrganizeImports = 'organize imports',
	AutoFix = 'auto fix',
	QuickFixHover = 'quick fix hover window',
	OnSave = 'save participants',
	ProblemsView = 'problems view'
}

export interface CodeActionFilter {
	readonly include?: CodeActionKind;
	readonly excludes?: readonly CodeActionKind[];
	readonly includeSourceActions?: boolean;
	readonly onlyIncludePreferredActions?: boolean;
}

export function mayIncludeActionsOfKind(filter: CodeActionFilter, providedKind: CodeActionKind): boolean {
	// A provided kind may be a subset or superset of our filtered kind.
	if (filter.include && !filter.include.intersects(providedKind)) {
		return false;
	}

	if (filter.excludes) {
		if (filter.excludes.some(exclude => excludesAction(providedKind, exclude, filter.include))) {
			return false;
		}
	}

	// Don't return source actions unless they are explicitly requested
	if (!filter.includeSourceActions && CodeActionKind.Source.contains(providedKind)) {
		return false;
	}

	return true;
}

export function filtersAction(filter: CodeActionFilter, action: CodeAction): boolean {
	const actionKind = action.kind ? new CodeActionKind(action.kind) : undefined;

	// Filter out actions by kind
	if (filter.include) {
		if (!actionKind || !filter.include.contains(actionKind)) {
			return false;
		}
	}

	if (filter.excludes) {
		if (actionKind && filter.excludes.some(exclude => excludesAction(actionKind, exclude, filter.include))) {
			return false;
		}
	}

	// Don't return source actions unless they are explicitly requested
	if (!filter.includeSourceActions) {
		if (actionKind && CodeActionKind.Source.contains(actionKind)) {
			return false;
		}
	}

	if (filter.onlyIncludePreferredActions) {
		if (!action.isPreferred) {
			return false;
		}
	}

	return true;
}

function excludesAction(providedKind: CodeActionKind, exclude: CodeActionKind, include: CodeActionKind | undefined): boolean {
	if (!exclude.contains(providedKind)) {
		return false;
	}
	if (include && exclude.contains(include)) {
		// The include is more specific, don't filter out
		return false;
	}
	return true;
}

export interface CodeActionTrigger {
	readonly type: CodeActionTriggerType;
	readonly triggerAction: CodeActionTriggerSource;
	readonly filter?: CodeActionFilter;
	readonly autoApply?: CodeActionAutoApply;
	readonly context?: {
		readonly notAvailableMessage: string;
		readonly position: Position;
	};
	readonly preview?: boolean;
}

export class CodeActionCommandArgs {
	public static fromUser(arg: any, defaults: { kind: CodeActionKind; apply: CodeActionAutoApply }): CodeActionCommandArgs {
		if (!arg || typeof arg !== 'object') {
			return new CodeActionCommandArgs(defaults.kind, defaults.apply, false);
		}
		return new CodeActionCommandArgs(
			CodeActionCommandArgs.getKindFromUser(arg, defaults.kind),
			CodeActionCommandArgs.getApplyFromUser(arg, defaults.apply),
			CodeActionCommandArgs.getPreferredUser(arg));
	}

	private static getApplyFromUser(arg: any, defaultAutoApply: CodeActionAutoApply) {
		switch (typeof arg.apply === 'string' ? arg.apply.toLowerCase() : '') {
			case 'first': return CodeActionAutoApply.First;
			case 'never': return CodeActionAutoApply.Never;
			case 'ifsingle': return CodeActionAutoApply.IfSingle;
			default: return defaultAutoApply;
		}
	}

	private static getKindFromUser(arg: any, defaultKind: CodeActionKind) {
		return typeof arg.kind === 'string'
			? new CodeActionKind(arg.kind)
			: defaultKind;
	}

	private static getPreferredUser(arg: any): boolean {
		return typeof arg.preferred === 'boolean'
			? arg.preferred
			: false;
	}

	private constructor(
		public readonly kind: CodeActionKind,
		public readonly apply: CodeActionAutoApply,
		public readonly preferred: boolean,
	) { }
}

~~~

#### 5. bash

~~~
cd /testbed && cat src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts; cat extensions/typescript-language-features/src/test/smoke/quickFix.test.ts; ls out 2>/dev/null | head; ls test/unit scripts; which chromium google-chrome; node -v; grep -n '"test\|"compile\|"version\|"watch"' package.json; ls .build 2>/dev/null; ls extensions/node_modules/typescript/package.json && grep '"version"' extensions/node_modules/typescript/package.json
~~~

**Result 5**

~~~
exit code 0, 0.6s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
import * as assert from 'assert';
import { CancellationToken } from 'vs/base/common/cancellation';
import { DisposableStore } from 'vs/base/common/lifecycle';
import { URI } from 'vs/base/common/uri';
import { Range } from 'vs/editor/common/core/range';
import { LanguageFeatureRegistry } from 'vs/editor/common/languageFeatureRegistry';
import * as languages from 'vs/editor/common/languages';
import { TextModel } from 'vs/editor/common/model/textModel';
import { CodeActionItem, getCodeActions } from 'vs/editor/contrib/codeAction/browser/codeAction';
import { CodeActionKind, CodeActionTriggerSource } from 'vs/editor/contrib/codeAction/browser/types';
import { createTextModel } from 'vs/editor/test/common/testTextModel';
import { IMarkerData, MarkerSeverity } from 'vs/platform/markers/common/markers';
import { Progress } from 'vs/platform/progress/common/progress';

function staticCodeActionProvider(...actions: languages.CodeAction[]): languages.CodeActionProvider {
	return new class implements languages.CodeActionProvider {
		provideCodeActions(): languages.CodeActionList {
			return {
				actions: actions,
				dispose: () => { }
			};
		}
	};
}


suite('CodeAction', () => {

	const langId = 'fooLang';
	const uri = URI.parse('untitled:path');
	let model: TextModel;
	let registry: LanguageFeatureRegistry<languages.CodeActionProvider>;
	const disposables = new DisposableStore();
	const testData = {
		diagnostics: {
			abc: {
				title: 'bTitle',
				diagnostics: [{
					startLineNumber: 1,
					startColumn: 1,
					endLineNumber: 2,
					endColumn: 1,
					severity: MarkerSeverity.Error,
					message: 'abc'
				}]
			},
			bcd: {
				title: 'aTitle',
				diagnostics: [{
					startLineNumber: 1,
					startColumn: 1,
					endLineNumber: 2,
					endColumn: 1,
					severity: MarkerSeverity.Error,
					message: 'bcd'
				}]
			}
		},
		command: {
			abc: {
				command: new class implements languages.Command {
					id!: '1';
					title!: 'abc';
				},
				title: 'Extract to inner function in function "test"'
			}
		},
		spelling: {
			bcd: {
				diagnostics: <IMarkerData[]>[],
				edit: new class implements languages.WorkspaceEdit {
					edits!: languages.IWorkspaceTextEdit[];
				},
				title: 'abc'
			}
		},
		tsLint: {
			abc: {
				$ident: 57,
				arguments: <IMarkerData[]>[],
				id: '_internal_command_delegation',
				title: 'abc'
			},
			bcd: {
				$ident: 47,
				arguments: <IMarkerData[]>[],
				id: '_internal_command_delegation',
				title: 'bcd'
			}
		}
	};

	setup(() => {
		registry = new LanguageFeatureRegistry();
		disposables.clear();
		model = createTextModel('test1\ntest2\ntest3', langId, undefined, uri);
		disposables.add(model);
	});

	teardown(() => {
		disposables.clear();
	});

	test('CodeActions are sorted by type, #38623', async () => {

		const provider = staticCodeActionProvider(
			testData.command.abc,
			testData.diagnostics.bcd,
			testData.spelling.bcd,
			testData.tsLint.bcd,
			testData.tsLint.abc,
			testData.diagnostics.abc
		);

		disposables.add(registry.register('fooLang', provider));

		const expected = [
			// CodeActions with a diagnostics array are shown first ordered by diagnostics.message
			new CodeActionItem(testData.diagnostics.abc, provider),
			new CodeActionItem(testData.diagnostics.bcd, provider),

			// CodeActions without diagnostics are shown in the given order without any further sorting
			new CodeActionItem(testData.command.abc, provider),
			new CodeActionItem(testData.spelling.bcd, provider),
			new CodeActionItem(testData.tsLint.bcd, provider),
			new CodeActionItem(testData.tsLint.abc, provider)
		];

		const { validActions: actions } = await getCodeActions(registry, model, new Range(1, 1, 2, 1), { type: languages.CodeActionTriggerType.Invoke, triggerAction: CodeActionTriggerSource.Default }, Progress.None, CancellationToken.None);
		assert.strictEqual(actions.length, 6);
		assert.deepStrictEqual(actions, expected);
	});

	test('getCodeActions should filter by scope', async () => {
		const provider = staticCodeActionProvider(
			{ title: 'a', kind: 'a' },
			{ title: 'b', kind: 'b' },
			{ title: 'a.b', kind: 'a.b' }
		);

		disposables.add(registry.register('fooLang', provider));

		{
			const { validActions: actions } = await getCodeActions(registry, model, new Range(1, 1, 2, 1), { type: languages.CodeActionTriggerType.Auto, triggerAction: CodeActionTriggerSource.Default, filter: { include: new CodeActionKind('a') } }, Progress.None, CancellationToken.None);
			assert.strictEqual(actions.length, 2);
			assert.strictEqual(actions[0].action.title, 'a');
			assert.strictEqual(actions[1].action.title, 'a.b');
		}

		{
			const { validActions: actions } = await getCodeActions(registry, model, new Range(1, 1, 2, 1), { type: languages.CodeActionTriggerType.Auto, triggerAction: CodeActionTriggerSource.Default, filter: { include: new CodeActionKind('a.b') } }, Progress.None, CancellationToken.None);
			assert.strictEqual(actions.length, 1);
			assert.strictEqual(actions[0].action.title, 'a.b');
		}

		{
			const { validActions: actions } = await getCodeActions(registry, model, new Range(1, 1, 2, 1), { type: languages.CodeActionTriggerType.Auto, triggerAction: CodeActionTriggerSource.Default, filter: { include: new CodeActionKind('a.b.c') } }, Progress.None, CancellationToken.None);
			assert.strictEqual(actions.length, 0);
		}
	});

	test('getCodeActions should forward requested scope to providers', async () => {
		const provider = new class implements languages.CodeActionProvider {
			provideCodeActions(_model: any, _range: Range, context: languages.CodeActionContext, _token: any): languages.Code
...[1830 characters omitted]...
,
			{ title: 'b', kind: CodeActionKind.Source.append('test').value },
			{ title: 'c', kind: 'c' }
		);

		disposables.add(registry.register('fooLang', provider));

		{
			const { validActions: actions } = await getCodeActions(registry, model, new Range(1, 1, 2, 1), {
				type: languages.CodeActionTriggerType.Auto, triggerAction: CodeActionTriggerSource.SourceAction, filter: {
					include: CodeActionKind.Source.append('test'),
					excludes: [CodeActionKind.Source],
					includeSourceActions: true,
				}
			}, Progress.None, CancellationToken.None);
			assert.strictEqual(actions.length, 1);
			assert.strictEqual(actions[0].action.title, 'b');
		}
	});

	test('getCodeActions no invoke a provider that has been excluded #84602', async () => {
		const baseType = CodeActionKind.Refactor;
		const subType = CodeActionKind.Refactor.append('sub');

		disposables.add(registry.register('fooLang', staticCodeActionProvider(
			{ title: 'a', kind: baseType.value }
		)));

		let didInvoke = false;
		disposables.add(registry.register('fooLang', new class implements languages.CodeActionProvider {

			providedCodeActionKinds = [subType.value];

			provideCodeActions(): languages.ProviderResult<languages.CodeActionList> {
				didInvoke = true;
				return {
					actions: [
						{ title: 'x', kind: subType.value }
					],
					dispose: () => { }
				};
			}
		}));

		{
			const { validActions: actions } = await getCodeActions(registry, model, new Range(1, 1, 2, 1), {
				type: languages.CodeActionTriggerType.Auto, triggerAction: CodeActionTriggerSource.Refactor, filter: {
					include: baseType,
					excludes: [subType],
				}
			}, Progress.None, CancellationToken.None);
			assert.strictEqual(didInvoke, false);
			assert.strictEqual(actions.length, 1);
			assert.strictEqual(actions[0].action.title, 'a');
		}
	});

	test('getCodeActions should not invoke code action providers filtered out by providedCodeActionKinds', async () => {
		let wasInvoked = false;
		const provider = new class implements languages.CodeActionProvider {
			provideCodeActions(): languages.CodeActionList {
				wasInvoked = true;
				return { actions: [], dispose: () => { } };
			}

			providedCodeActionKinds = [CodeActionKind.Refactor.value];
		};

		disposables.add(registry.register('fooLang', provider));

		const { validActions: actions } = await getCodeActions(registry, model, new Range(1, 1, 2, 1), {
			type: languages.CodeActionTriggerType.Auto, triggerAction: CodeActionTriggerSource.Refactor,
			filter: {
				include: CodeActionKind.QuickFix
			}
		}, Progress.None, CancellationToken.None);
		assert.strictEqual(actions.length, 0);
		assert.strictEqual(wasInvoked, false);
	});
});
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import 'mocha';
import * as vscode from 'vscode';
import { createTestEditor, joinLines, retryUntilDocumentChanges, wait } from '../../test/testUtils';
import { disposeAll } from '../../utils/dispose';

suite.skip('TypeScript Quick Fix', () => {

	const _disposables: vscode.Disposable[] = [];

	setup(async () => {
		// the tests assume that typescript features are registered
		await vscode.extensions.getExtension('vscode.typescript-language-features')!.activate();
	});

	teardown(async () => {
		disposeAll(_disposables);

		await vscode.commands.executeCommand('workbench.action.closeAllEditors');
	});

	test('Fix all should not be marked as preferred #97866', async () => {
		const testDocumentUri = vscode.Uri.parse('untitled:test.ts');

		const editor = await createTestEditor(testDocumentUri,
			`export const _ = 1;`,
			`const a$0 = 1;`,
			`const b = 2;`,
		);

		await retryUntilDocumentChanges(testDocumentUri, { retries: 10, timeout: 500 }, _disposables, () => {
			return vscode.commands.executeCommand('editor.action.autoFix');
		});

		assert.strictEqual(editor.document.getText(), joinLines(
			`export const _ = 1;`,
			`const b = 2;`,
		));
	});

	test('Add import should be a preferred fix if there is only one possible import', async () => {
		const testDocumentUri = workspaceFile('foo.ts');

		await createTestEditor(testDocumentUri,
			`export const foo = 1;`);

		const editor = await createTestEditor(workspaceFile('index.ts'),
			`export const _ = 1;`,
			`foo$0;`
		);

		await retryUntilDocumentChanges(testDocumentUri, { retries: 10, timeout: 500 }, _disposables, () => {
			return vscode.commands.executeCommand('editor.action.autoFix');
		});

		// Document should not have been changed here

		assert.strictEqual(editor.document.getText(), joinLines(
			`import { foo } from "./foo";`,
			``,
			`export const _ = 1;`,
			`foo;`
		));
	});

	test('Add import should not be a preferred fix if are multiple possible imports', async () => {
		await createTestEditor(workspaceFile('foo.ts'),
			`export const foo = 1;`);

		await createTestEditor(workspaceFile('bar.ts'),
			`export const foo = 1;`);

		const editor = await createTestEditor(workspaceFile('index.ts'),
			`export const _ = 1;`,
			`foo$0;`
		);

		await wait(3000);

		await vscode.commands.executeCommand('editor.action.autoFix');

		await wait(500);

		assert.strictEqual(editor.document.getText(), joinLines(
			`export const _ = 1;`,
			`foo;`
		));
	});

	test('Only a single ts-ignore should be returned if there are multiple errors on one line #98274', async () => {
		const testDocumentUri = workspaceFile('foojs.js');
		const editor = await createTestEditor(testDocumentUri,
			`//@ts-check`,
			`const a = require('./bla');`);

		await wait(3000);

		const fixes = await vscode.commands.executeCommand<vscode.CodeAction[]>('vscode.executeCodeActionProvider',
			testDocumentUri,
			editor.document.lineAt(1).range
		);

		const ignoreFixes = fixes?.filter(x => x.title === 'Ignore this error message');
		assert.strictEqual(ignoreFixes?.length, 1);
	});

	test('Should prioritize implement interface over remove unused #94212', async () => {
		const testDocumentUri = workspaceFile('foo.ts');
		const editor = await createTestEditor(testDocumentUri,
			`export interface IFoo { value: string; }`,
			`class Foo implements IFoo { }`);

		await wait(3000);

		const fixes = await vscode.commands.executeCommand<vscode.CodeAction[]>('vscode.executeCodeActionProvider',
			testDocumentUri,
			editor.document.lineAt(1).range
		);

		assert.strictEqual(fixes?.length, 2);
		assert.strictEqual(fixes![0].title, `Implement interface 'IFoo'`);
		assert.strictEqual(fixes![1].title, `Remove unused declaration for: 'Foo'`);
	});

	test('Should prioritize implement abstract class over remove unused #101486', async () => {
		const testDocumentUri = workspaceFile('foo.ts');
		const editor = await createTestEditor(testDocumentUri,
			`export abstract class Foo { abstract foo(): number; }`,
			`class ConcreteFoo extends Foo { }`,
		);

		await wait(3000);

		const fixes = await vscode.commands.executeCommand<vscode.CodeAction[]>('vscode.executeCodeActionProvider',
			testDocumentUri,
			editor.document.lineAt(1).range
		);

		assert.strictEqual(fixes?.length, 2);
		assert.strictEqual(fixes![0].title, `Implement inherited abstract class`);
		assert.strictEqual(fixes![1].title, `Remove unused declaration for: 'ConcreteFoo'`);
	});

	test('Add all missing imports should come after other add import fixes #98613', async () => {
		await createTestEditor(workspaceFile('foo.ts'),
			`export const foo = 1;`);

		await createTestEditor(workspaceFile('bar.ts'),
			`export const foo = 1;`);

		const editor = await createTestEditor(workspaceFile('index.ts'),
			`export const _ = 1;`,
			`foo$0;`,
			`foo$0;`
		);

		await wait(3000);

		const fixes = await vscode.commands.executeCommand<vscode.CodeAction[]>('vscode.executeCodeActionProvider',
			workspaceFile('index.ts'),
			editor.document.lineAt(1).range
		);

		assert.strictEqual(fixes?.length, 3);
		assert.strictEqual(fixes![0].title, `Import 'foo' from module "./bar"`);
		assert.strictEqual(fixes![1].title, `Import 'foo' from module "./foo"`);
		assert.strictEqual(fixes![2].title, `Add all missing imports`);
	});
});

function workspaceFile(fileName: string) {
	return vscode.Uri.joinPath(vscode.workspace.workspaceFolders![0].uri, fileName);
}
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
/usr/bin/google-chrome
v16.20.2
3:  "version": "1.71.0",
12:    "test": "echo Please run any of the test scripts from the scripts folder.",
13:    "test-browser": "npx playwright install && node test/unit/browser/index.js",
14:    "test-browser-no-install": "node test/unit/browser/index.js",
15:    "test-node": "mocha test/unit/node/index.js --delay --ui=tdd --timeout=5000 --exit",
18:    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
19:    "watch": "npm-run-all -lp watch-client watch-extensions",
48:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
52:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
53:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
extensions/node_modules/typescript/package.json
    "version": "4.8.0-dev.20220801",

~~~

**Solver note**

~~~
The comparator bug since `ff7e53a5758` makes V8 reverse the quick fixes and drop "preferred first" for them. I'm writing tests first and will check the existing `#38623` expectation, since its input only comes out right when reversed.


~~~

#### 6. bash

~~~
cd /testbed && node -e '
const d=t=>({t,d:1});const c=(a,b)=>a.d?-1:b.d?1:0;
console.log(["import1","import2","addAll","spelling"].map(d).sort(c).map(x=>x.t))'
git log --format='%h %ad %s' -8 -- src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts src/vs/editor/contrib/codeAction/test/codeAction.test.ts
grep -n "transpile" build/gulpfile*.js package.json build/lib/compilation.js | head; sed -n 1,200p test/unit/node/index.js; ls -d out* ; cat scripts/test.sh; ls ~/.cache/ms-playwright 2>/dev/null
grep -rn "isPreferred" src/vscode-dts/vscode.d.ts src/vs/editor/common/languages.ts src/vs/monaco.d.ts; grep -n -B12 "isPreferred?" src/vscode-dts/vscode.d.ts
~~~

**Result 6**

~~~
exit code 0, 1.4s
[ 'spelling', 'addAll', 'import2', 'import1' ]
f4132971701 Wed Jul 6 18:33:04 2022 +0200 joh/plastic fowl (#154275)
a25887eb39b Fri Jun 17 12:28:11 2022 -0700 added fixes from comments and added required property on triggerAction
0656d21d119 Wed Jun 8 17:49:21 2022 +0200 auto-fixed prefer-const violation
b51af20b14c Thu Mar 3 14:53:08 2022 -0800 Convert to arrow function
6136c815bc6 Fri Feb 4 15:01:30 2022 +0100 Renames
1ad8719a2fb Mon Jan 31 18:17:56 2022 +0100 replace `CodeActionProviderRegistry` with service property
1498d0f3405 Fri Jan 21 10:29:35 2022 +0100 Add explicit layers for editor contributions (fixes #140995)
973684056e6 Thu Dec 30 18:52:15 2021 +0100 Rename `modes` to `languages`
build/gulpfile.extensions.js:103:	function createPipeline(build, emitError, transpileOnly) {
build/gulpfile.extensions.js:113:		const compilation = tsb.create(absolutePath, overrideOptions, { verbose: false, transpileOnly, transpileOnlyIncludesDts: transpileOnly }, err => reporter(err.toString()));
build/gulpfile.extensions.js:155:	const transpileTask = task.define(`transpile-extension:${name}`, task.series(cleanTask, () => {
build/gulpfile.extensions.js:197:	gulp.task(transpileTask);
build/gulpfile.extensions.js:201:	return { transpileTask, compileTask, watchTask, compileBuildTask };
build/gulpfile.extensions.js:204:const transpileExtensionsTask = task.define('transpile-extensions', task.parallel(...tasks.map(t => t.transpileTask)));
build/gulpfile.extensions.js:205:gulp.task(transpileExtensionsTask);
build/gulpfile.js:14:const { transpileTask, compileTask, watchTask, compileApiProposalNamesTask, watchApiProposalNamesTask } = require('./lib/compilation');
build/gulpfile.js:23:const transpileClientTask = task.define('transpile-client', task.series(util.rimraf('out'), util.buildWebNodePaths('out'), transpileTask('src', 'out')));
build/gulpfile.js:24:gulp.task(transpileClientTask);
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
		const tests = (typeof argv.run === 'string') ? [argv.run] : argv.run;
		const modulesToLoad = tests.map(function (test) {
			test = test.replace(/^src/, 'out');
			test = test.replace(/\.ts$/, '.js');
			return path.relative(src, path.resolve(test)).replace(/(\.js)|(\.js\.map)$/, '').replace(/\\/g, '/');
		});
		loadFunc = (cb) => {
			loader(modulesToLoad, () => cb(null), cb);
		};
	} else {
		loadFunc = (cb) => {
			glob(TEST_GLOB, { cwd: src }, function (err, files) {
				/** @type {string[]} */
				const modules = [];
				for (const file of files) {
					if (!excludeGlobs.some(excludeGlob => minimatch(file, excludeGlob))) {
						modules.push(file.replace(/\.js$/, ''));
					}
				}
				loader(modules, function () { cb(null); }, cb);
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
			mocha.suite('Loader', function () {
				test('should not explode while loading', function () {
					assert.ok(!didErr, 'should not explode while loading');
				});
			});
		}

		// report failing test for every unexpected error during any of the tests
		const unexpectedErrors = [];
		mocha.suite('Errors', function () {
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
/usr/bin/ls: cannot access 'out*': No such file or directory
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
chromium-1012
ffmpeg-1007
firefox-1327
webkit-1668
src/vscode-dts/vscode.d.ts:2435:		isPreferred?: boolean;
src/vs/editor/common/languages.ts:668:	isPreferred?: boolean;
src/vs/monaco.d.ts:6508:		isPreferred?: boolean;
2423-		 *
2424-		 * Used to filter code actions.
2425-		 */
2426-		kind?: CodeActionKind;
2427-
2428-		/**
2429-		 * Marks this as a preferred action. Preferred actions are used by the `auto fix` command and can be targeted
2430-		 * by keybindings.
2431-		 *
2432-		 * A quick fix should be marked preferred if it properly addresses the underlying error.
2433-		 * A refactoring should be marked preferred if it is the most reasonable choice of actions to take.
2434-		 */
2435:		isPreferred?: boolean;

~~~

#### 7. edit

~~~
{
 "path": "/testbed/src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts",
 "old": "\t\t\t// CodeActions with a diagnostics array are shown first ordered by diagnostics.message\n\t\t\tnew CodeActionItem(testData.diagnostics.abc, provider),\n\t\t\tnew CodeActionItem(testData.diagnostics.bcd, provider),\n",
 "new": "\t\t\t// CodeActions with a diagnostics array are shown first without further sorting\n\t\t\tnew CodeActionItem(testData.diagnostics.bcd, provider),\n\t\t\tnew CodeActionItem(testData.diagnostics.abc, provider),\n"
}
~~~

**Result 7**

~~~
Edited /testbed/src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts",
 "old": "\ttest('getCodeActions should filter by scope', async () => {",
 "new": "\tsuite('ordering', () => {\n\t\tconst diagnostics = testData.diagnostics.abc.diagnostics;\n\t\tconst otherDiagnostics = testData.diagnostics.bcd.diagnostics;\n\n\t\tasync function getSortedTitles(...providedActions: languages.CodeAction[][]): Promise<string[]> {\n\t\t\t// The registry returns the most recently registered provider first\n\t\t\tfor (const actions of [...providedActions].reverse()) {\n\t\t\t\tdisposables.add(registry.register('fooLang', staticCodeActionProvider(...actions)));\n\t\t\t}\n\t\t\tconst set = await getCodeActions(registry, model, new Range(1, 1, 2, 1), { type: languages.CodeActionTriggerType.Invoke, triggerAction: CodeActionTriggerSource.Default }, Progress.None, CancellationToken.None);\n\t\t\tdisposables.add(set);\n\t\t\treturn set.allActions.map(item => item.action.title);\n\t\t}\n\n\t\ttest('Quick fixes should keep the order of the provider', async () => {\n\t\t\tassert.deepStrictEqual(await getSortedTitles([\n\t\t\t\t{ title: 'Update import from \"./foo\"', kind: 'quickfix', diagnostics },\n\t\t\t\t{ title: 'Add import from \"./bar\"', kind: 'quickfix', diagnostics },\n\t\t\t\t{ title: 'Add all missing imports', kind: 'quickfix', diagnostics },\n\t\t\t\t{ title: 'Change spelling', kind: 'quickfix', diagnostics },\n\t\t\t]), ['Update import from \"./foo\"', 'Add import from \"./bar\"', 'Add all missing imports', 'Change spelling']);\n\t\t});\n\n\t\ttest('Quick fixes for different diagnostics should not be sorted by message', async () => {\n\t\t\tassert.deepStrictEqual(await getSortedTitles([\n\t\t\t\t{ title: '1', diagnostics: otherDiagnostics },\n\t\t\t\t{ title: '2', diagnostics },\n\t\t\t\t{ title: '3', diagnostics: otherDiagnostics },\n\t\t\t]), ['1', '2', '3']);\n\t\t});\n\n\t\ttest('Preferred quick fixes should come first', async () => {\n\t\t\tassert.deepStrictEqual(await getSortedTitles([\n\t\t\t\t{ title: '1', diagnostics },\n\t\t\t\t{ title: '2', diagnostics, isPreferred: false },\n\t\t\t\t{ title: 'preferred 1', diagnostics, isPreferred: true },\n\t\t\t\t{ title: '3', diagnostics },\n\t\t\t\t{ title: 'preferred 2', diagnostics: otherDiagnostics, isPreferred: true },\n\t\t\t]), ['preferred 1', 'preferred 2', '1', '2', '3']);\n\t\t});\n\n\t\ttest('Preferred actions without diagnostics should come after all quick fixes #156343', async () => {\n\t\t\tassert.deepStrictEqual(await getSortedTitles([\n\t\t\t\t{ title: 'refactor', diagnostics: [] },\n\t\t\t\t{ title: 'preferred refactor', isPreferred: true },\n\t\t\t\t{ title: 'fix 1', diagnostics },\n\t\t\t\t{ title: 'fix 2', diagnostics },\n\t\t\t]), ['fix 1', 'fix 2', 'preferred refactor', 'refactor']);\n\t\t});\n\n\t\ttest('Order should be kept across providers and for long lists', async () => {\n\t\t\tconst titles = Array.from({ length: 60 }, (_, i) => `fix ${i}`);\n\t\t\tconst actions = titles.map(title => ({ title, diagnostics }));\n\t\t\tassert.deepStrictEqual(await getSortedTitles(actions.slice(0, 25), actions.slice(25)), titles);\n\t\t});\n\t});\n\n\ttest('getCodeActions should filter by scope', async () => {"
}
~~~

**Result 8**

~~~
Edited /testbed/src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
Reversal confirmed. Now I'll run the tests against the unfixed source.
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed && git check-ignore out; (time node --max_old_space_size=4095 node_modules/gulp/bin/gulp.js transpile-client) 2>&1 | tail -8; node test/unit/browser/index.js --browser chromium --run src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts 2>&1 | tail -90",
 "timeout_s": 900
}
~~~

**Result 9**

~~~
exit code 0, 623.1s
[02:44:07] Starting compilation...
[02:54:09] Finished compilation with 0 errors after 602181 ms
[02:54:09] Finished transpile-client after 602833 ms
[02:54:09] Finished 'transpile-client' after 10 min

real	10m20.707s
user	18m10.246s
sys	2m7.485s
browserType.launch: Executable doesn't exist at /root/.cache/ms-playwright/chromium-1015/chrome-linux/chrome
╔═════════════════════════════════════════════════════════════════════════╗
║ Looks like Playwright Test or Playwright was just installed or updated. ║
║ Please run the following command to download new browsers:              ║
║                                                                         ║
║     npx playwright install                                              ║
║                                                                         ║
║ <3 Playwright Team                                                      ║
╚═════════════════════════════════════════════════════════════════════════╝
    at runTestsInBrowser (/testbed/test/unit/browser/index.js:129:48)
    at /testbed/test/unit/browser/index.js:258:18
    at /testbed/test/unit/browser/index.js:257:46 {
  name: 'Error'
}

~~~

**Assistant**

~~~
The transpile worked. Playwright wants chromium-1015 and 1012 is installed, so I'll map it through a temp directory outside the repo.
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed && ls ~/.cache/ms-playwright/*; mkdir -p /tmp/pw && ln -sfn ~/.cache/ms-playwright/chromium-1012 /tmp/pw/chromium-1015 && export PLAYWRIGHT_BROWSERS_PATH=/tmp/pw; node test/unit/browser/index.js --browser chromium --run src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts 2>&1 | tail -120",
 "timeout_s": 300
}
~~~

**Result 10**

~~~
exit code 0, 8.0s
/root/.cache/ms-playwright/chromium-1012:
INSTALLATION_COMPLETE
chrome-linux

/root/.cache/ms-playwright/ffmpeg-1007:
COPYING.LGPLv2.1
INSTALLATION_COMPLETE
ffmpeg-linux

/root/.cache/ms-playwright/firefox-1327:
INSTALLATION_COMPLETE
firefox

/root/.cache/ms-playwright/webkit-1668:
INSTALLATION_COMPLETE
minibrowser-gtk
minibrowser-wpe
protocol.json
pw_run.sh
      +  "fix 16"
      +  "fix 17"
      +  "fix 18"
      +  "fix 19"
      +  "fix 20"
      +  "fix 21"
      +  "fix 22"
      +  "fix 23"
      +  "fix 24"
      +  "fix 25"
      +  "fix 26"
      +  "fix 27"
      +  "fix 28"
      +  "fix 29"
      +  "fix 30"
      +  "fix 31"
      +  "fix 32"
      +  "fix 33"
      +  "fix 34"
      +  "fix 35"
      +  "fix 36"
      +  "fix 37"
      +  "fix 38"
      +  "fix 39"
      +  "fix 40"
      +  "fix 41"
      +  "fix 42"
      +  "fix 43"
      +  "fix 44"
      +  "fix 45"
      +  "fix 46"
      +  "fix 47"
      +  "fix 48"
      +  "fix 49"
      +  "fix 50"
      +  "fix 51"
      +  "fix 52"
      +  "fix 53"
      +  "fix 54"
      +  "fix 55"
      +  "fix 56"
      +  "fix 57"
      +  "fix 58"
         "fix 59"
      -  "fix 58"
      -  "fix 57"
      -  "fix 56"
      -  "fix 55"
      -  "fix 54"
      -  "fix 53"
      -  "fix 52"
      -  "fix 51"
      -  "fix 50"
      -  "fix 49"
      -  "fix 48"
      -  "fix 47"
      -  "fix 46"
      -  "fix 45"
      -  "fix 44"
      -  "fix 43"
      -  "fix 42"
      -  "fix 41"
      -  "fix 40"
      -  "fix 39"
      -  "fix 38"
      -  "fix 37"
      -  "fix 36"
      -  "fix 35"
      -  "fix 34"
      -  "fix 33"
      -  "fix 32"
      -  "fix 31"
      -  "fix 30"
      -  "fix 29"
      -  "fix 28"
      -  "fix 27"
      -  "fix 26"
      -  "fix 25"
      -  "fix 24"
      -  "fix 23"
      -  "fix 22"
      -  "fix 21"
      -  "fix 20"
      -  "fix 19"
      -  "fix 18"
      -  "fix 17"
      -  "fix 16"
      -  "fix 15"
      -  "fix 14"
      -  "fix 13"
      -  "fix 12"
      -  "fix 11"
      -  "fix 10"
      -  "fix 9"
      -  "fix 8"
      -  "fix 7"
      -  "fix 6"
      -  "fix 5"
      -  "fix 4"
      -  "fix 3"
      -  "fix 2"
      -  "fix 1"
      -  "fix 0"
       ]

  AssertionError: ["fix 59","fix 58","fix 57","fix 56","fix 55","fix 54","fix 53","fix 52","fix 51","fix 50","fix 49","fix 48","fix 47","fix 46"," deepStrictEqual ["fix 0","fix 1","fix 2","fix 3","fix 4","fix 5","fix 6","fix 7","fix 8","fix 9","fix 10","fix 11","fix 12","fix 13","fix 14","f
      at Context.<anonymous> (file:///testbed/out/vs/editor/contrib/codeAction/test/browser/codeAction.test.js:148:24)



The followings tests are failing:
 - CodeAction CodeActions are sorted by type, #38623 (reason: [{"action":{"title":"bTitle","diagnostics":[{"startLineNumber":1,"startColumn":1,"endLineNumber":2,"endColumn":1,"severity":8,"m deepStrictEqual [{"action":{"title":"aTitle","diagnostics":[{"startLineNumber":1,"startColumn":1,"endLineNumber":2,"endColumn":1,"severity":8,"m)
 - CodeAction ordering Quick fixes should keep the order of the provider (reason: ["Change spelling","Add all missing imports","Add import from \"./bar\"","Update import from \"./foo\""] deepStrictEqual ["Update import from \"./foo\"","Add import from \"./bar\"","Add all missing imports","Change spelling"])
 - CodeAction ordering Quick fixes for different diagnostics should not be sorted by message (reason: ["3","2","1"] deepStrictEqual ["1","2","3"])
 - CodeAction ordering Preferred quick fixes should come first (reason: ["preferred 2","3","preferred 1","2","1"] deepStrictEqual ["preferred 1","preferred 2","1","2","3"])
 - CodeAction ordering Preferred actions without diagnostics should come after all quick fixes #156343 (reason: ["fix 2","fix 1","preferred refactor","refactor"] deepStrictEqual ["fix 1","fix 2","preferred refactor","refactor"])
 - CodeAction ordering Order should be kept across providers and for long lists (reason: ["fix 59","fix 58","fix 57","fix 56","fix 55","fix 54","fix 53","fix 52","fix 51","fix 50","fix 49","fix 48","fix 47","fix 46"," deepStrictEqual ["fix 0","fix 1","fix 2","fix 3","fix 4","fix 5","fix 6","fix 7","fix 8","fix 9","fix 10","fix 11","fix 12","fix 13","fix 14","f)

To DEBUG, open CHROMIUM and navigate to file:///testbed/test/unit/browser/renderer.html?m=vs/editor/contrib/codeAction/test/browser/codeAction.test&m=vs/editor/contrib/codeAction/test/browser/codeAction.test&m=vs/editor/contrib/codeAction/test/browser/codeAction.test&m=vs/editor/contrib/codeAction/test/browser/codeAction.test&m=vs/editor/contrib/codeAction/test/browser/codeAction.test&m=vs/editor/contrib/codeAction/test/browser/codeAction.test


~~~

**Assistant**

~~~
All of these fail for the issue's reason: exact reversal. Now the fix.
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/vs/editor/contrib/codeAction/browser/codeAction.ts",
 "old": "\tprivate static codeActionsComparator({ action: a }: CodeActionItem, { action: b }: CodeActionItem): number {\n\t\tif (isNonEmptyArray(a.diagnostics)) {\n\t\t\treturn -1;\n\t\t} else if (isNonEmptyArray(b.diagnostics)) {\n\t\t\treturn 1;\n\t\t} else {\n\t\t\treturn ManagedCodeActionSet.codeActionsPreferredComparator(a, b); // both have no diagnostics\n\t\t}\n\t}",
 "new": "\t/**\n\t * Actions that fix diagnostics come first. Within each group, preferred actions come first.\n\t *\n\t * All other actions must compare as equal so that the (stable) sort keeps the order returned by the providers.\n\t */\n\tprivate static codeActionsComparator({ action: a }: CodeActionItem, { action: b }: CodeActionItem): number {\n\t\tconst aHasDiagnostics = isNonEmptyArray(a.diagnostics);\n\t\tconst bHasDiagnostics = isNonEmptyArray(b.diagnostics);\n\t\tif (aHasDiagnostics !== bHasDiagnostics) {\n\t\t\treturn aHasDiagnostics ? -1 : 1;\n\t\t}\n\t\treturn ManagedCodeActionSet.codeActionsPreferredComparator(a, b);\n\t}"
}
~~~

**Result 11**

~~~
Edited /testbed/src/vs/editor/contrib/codeAction/browser/codeAction.ts (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed && export PLAYWRIGHT_BROWSERS_PATH=/tmp/pw\nnode -e '\nconst ts=require(\"typescript\"),fs=require(\"fs\");const o=ts.readConfigFile(\"src/tsconfig.json\",ts.sys.readFile);\nconst c=ts.parseJsonConfigFileContent(o.config,ts.sys,\"src\").options;\nconst f=\"vs/editor/contrib/codeAction/browser/codeAction\";\nfs.writeFileSync(\"out/\"+f+\".js\",ts.transpileModule(fs.readFileSync(\"src/\"+f+\".ts\",\"utf8\"),{compilerOptions:{...c,sourceMap:false,inlineSourceMap:false},fileName:f+\".ts\"}).outputText)'\nfor t in codeAction codeActionModel codeActionKeybindingResolver; do node test/unit/browser/index.js --browser chromium --run src/vs/editor/contrib/codeAction/test/browser/$t.test.ts 2>&1 | tail -30; done\nnode --max_old_space_size=6000 node_modules/typescript/bin/tsc -p src/tsconfig.json --noEmit --skipLibCheck 2>&1 | tail; echo tsc done\nnode_modules/.bin/eslint src/vs/editor/contrib/codeAction/browser/codeAction.ts src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts | tail; git status --short; git diff src/vs/editor/contrib/codeAction/browser",
 "timeout_s": 1200
}
~~~

**Result 12**

~~~
exit code 0, 147.3s


  CodeAction - /CHROMIUM/
    ✔ CodeActions are sorted by type, #38623
    ✔ getCodeActions should filter by scope
    ✔ getCodeActions should forward requested scope to providers
    ✔ getCodeActions should not return source code action by default
    ✔ getCodeActions should support filtering out some requested source code actions #84602
    ✔ getCodeActions no invoke a provider that has been excluded #84602
    ✔ getCodeActions should not invoke code action providers filtered out by providedCodeActionKinds
    ordering - /CHROMIUM/
      ✔ Quick fixes should keep the order of the provider
      ✔ Quick fixes for different diagnostics should not be sorted by message
      ✔ Preferred quick fixes should come first
      ✔ Preferred actions without diagnostics should come after all quick fixes #156343
      ✔ Order should be kept across providers and for long lists


  12 passing (215ms)



  CodeActionModel - /CHROMIUM/
    ✔ Oracle -> marker added
    ✔ Oracle -> position changed
    ✔ Lightbulb is in the wrong place, #29933
    ✔ Oracle -> should only auto trigger once for cursor and marker update right after each other


  4 passing (146ms)



  CodeActionKeybindingResolver - /CHROMIUM/
    ✔ Should match refactor keybindings
    ✔ Should prefer most specific keybinding
    ✔ Organize imports should still return a keybinding even though it does not have args


  3 passing (55ms)

tsc done
  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns
  1:1  error  Definition for rule 'code-no-test-only' was not found                 code-no-test-only
  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering

✖ 16 problems (16 errors, 0 warnings)

 M src/vs/editor/contrib/codeAction/browser/codeAction.ts
 M src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts
diff --git a/src/vs/editor/contrib/codeAction/browser/codeAction.ts b/src/vs/editor/contrib/codeAction/browser/codeAction.ts
index 009f7b05ca8..6484195ddd5 100644
--- a/src/vs/editor/contrib/codeAction/browser/codeAction.ts
+++ b/src/vs/editor/contrib/codeAction/browser/codeAction.ts
@@ -70,14 +70,18 @@ class ManagedCodeActionSet extends Disposable implements CodeActionSet {
        }
    }

+	/**
+	 * Actions that fix diagnostics come first. Within each group, preferred actions come first.
+	 *
+	 * All other actions must compare as equal so that the (stable) sort keeps the order returned by the providers.
+	 */
    private static codeActionsComparator({ action: a }: CodeActionItem, { action: b }: CodeActionItem): number {
-		if (isNonEmptyArray(a.diagnostics)) {
-			return -1;
-		} else if (isNonEmptyArray(b.diagnostics)) {
-			return 1;
-		} else {
-			return ManagedCodeActionSet.codeActionsPreferredComparator(a, b); // both have no diagnostics
+		const aHasDiagnostics = isNonEmptyArray(a.diagnostics);
+		const bHasDiagnostics = isNonEmptyArray(b.diagnostics);
+		if (aHasDiagnostics !== bHasDiagnostics) {
+			return aHasDiagnostics ? -1 : 1;
        }
+		return ManagedCodeActionSet.codeActionsPreferredComparator(a, b);
    }

    public readonly validActions: readonly CodeActionItem[];

~~~

#### 13. bash

~~~
cd /testbed && rm -rf out /tmp/pw && git status --short --ignored | head
~~~

**Result 13**

~~~
exit code 0, 2.7s
 M src/vs/editor/contrib/codeAction/browser/codeAction.ts
 M src/vs/editor/contrib/codeAction/test/browser/codeAction.test.ts
!! .build/
!! build/.yarnrc
!! build/node_modules/
!! extensions/configuration-editing/node_modules/
!! extensions/css-language-features/node_modules/
!! extensions/css-language-features/server/node_modules/
!! extensions/debug-auto-launch/node_modules/
!! extensions/debug-server-ready/node_modules/

~~~

**Assistant**

~~~
Import fixes now appear first again in the code action list. But the fix makes one existing test, `CodeActions are sorted by type, #38623`, fail unless its expected order is updated.

**Cause:** this is a regression from `ff7e53a5758` ("Respect original ordering of quick fixes"). When two actions both fixed a diagnostic, the sort always put the first one ahead. In practice that reversed the whole quick-fix list, so the import fixes TypeScript returns first ended up last. It also stopped preferred quick fixes from being moved to the top.

**Fix** (`src/vs/editor/contrib/codeAction/browser/codeAction.ts`):
- Actions that fix a diagnostic come first.
- Within each group, preferred actions come first.
- Everything else keeps the order the provider returned.

No public types or `.d.ts` files needed to change.

**The conflicting test:** `#38623` supplies the fixes as `bcd, abc` and expects `abc, bcd`, "ordered by diagnostics.message". Sorting by message was deliberately removed in `ff7e53a5758`, and the test only kept passing because the bug reversed the list. I changed its expectation to `bcd, abc`. Test edits aren't part of the patch, so you'll need to make that change too. Bringing back the message sort would undo that commit's fix for #126393.

**Testing:**
- I added five ordering cases to `codeAction.test.ts`: provider order, different diagnostics, preferred first, refactorings after quick fixes, and long lists across several providers.
- Those five and the updated `#38623` test failed before the fix and pass now.
- The other code action unit tests pass, and `src` type-checks cleanly.
- ESLint gave no useful result, because the direct run couldn't load the repo's custom rules.
- I didn't check the fix in a running VS Code with the TypeScript extension. Its quick-fix smoke tests are currently skipped in the repo.
~~~

Session completed.
