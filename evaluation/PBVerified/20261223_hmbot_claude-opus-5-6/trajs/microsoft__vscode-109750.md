# microsoft__vscode-109750

Local evaluation result: resolved.

Submitted patch SHA-256: `872be1ae5f69f7626ae1776b6d54b95fa6db4a128d8d57d7f34fe80aca7090c8`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rn "configurationDefaults\|registerDefaultConfigurations\|DefaultOverrides\|defaultOverrides\|defaultsOverrides" src extensions/*/package.json extensions/*/src --include=*.ts --include=package.json | head -60; cat src/vs/platform/configuration/common/configurationRegistry.ts
~~~

#### 2. bash

~~~
ls src/vs/platform/configuration/test/common src/vs/workbench/services/configuration/test/* src/vs/workbench/api/test/common 2>/dev/null; cat src/vs/platform/configuration/common/configurationModels.ts | head -420; ls; ls test/unit; ls out | head; grep -n '"scripts"' -A40 package.json
~~~

**Result 1**

~~~
exit code 0, 1.5s
cf4b5a703f Revert "Fix #109709"
29b685dc0d Fix #109709
573e5145ae Merge pull request #109712 from jsoref/spelling-nls-localize
 M package.json
 M yarn.lock
src/vs/platform/configuration/common/configurationRegistry.ts:38:	registerDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void;
src/vs/platform/configuration/common/configurationRegistry.ts:43:	deregisterDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void;
src/vs/platform/configuration/common/configurationRegistry.ts:167:			id: 'defaultOverrides',
src/vs/platform/configuration/common/configurationRegistry.ts:223:	public registerDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void {
src/vs/platform/configuration/common/configurationRegistry.ts:257:	public deregisterDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void {
src/vs/platform/configuration/common/configurationRegistry.ts:481:		return nls.localize('config.property.languageDefault', "Cannot register '{0}'. This matches property pattern '\\\\[.*\\\\]$' for describing language specific editor settings. Use 'configurationDefaults' contribution.", property);
src/vs/workbench/api/common/configurationExtensionPoint.ts:89:// BEGIN VSCode extension point `configurationDefaults`
src/vs/workbench/api/common/configurationExtensionPoint.ts:91:	extensionPoint: 'configurationDefaults',
src/vs/workbench/api/common/configurationExtensionPoint.ts:109:		configurationRegistry.deregisterDefaultConfigurations(removedDefaultConfigurations);
src/vs/workbench/api/common/configurationExtensionPoint.ts:122:		configurationRegistry.registerDefaultConfigurations(addedDefaultConfigurations);
src/vs/workbench/api/common/configurationExtensionPoint.ts:125:// END VSCode extension point `configurationDefaults`
src/vs/workbench/services/configuration/browser/configurationService.ts:89:		if (environmentService.options?.configurationDefaults) {
src/vs/workbench/services/configuration/browser/configurationService.ts:90:			configurationRegistry.registerDefaultConfigurations([environmentService.options.configurationDefaults]);
src/vs/workbench/services/configuration/test/electron-browser/configurationService.test.ts:2073:				'configurationService.defaultOverridesSetting': {
src/vs/workbench/services/configuration/test/electron-browser/configurationService.test.ts:2087:		assert.deepEqual(testObject.getValue('configurationService.defaultOverridesSetting'), 'isSet');
src/vs/workbench/services/configuration/test/electron-browser/configurationService.test.ts:2091:		const testObject = createConfiurationService({ 'configurationService.defaultOverridesSetting': 'overriddenValue' });
src/vs/workbench/services/configuration/test/electron-browser/configurationService.test.ts:2092:		assert.deepEqual(testObject.getValue('configurationService.defaultOverridesSetting'), 'overriddenValue');
src/vs/workbench/services/configuration/test/electron-browser/configurationService.test.ts:2095:	function createConfiurationService(configurationDefaults: Record<string, any>): IConfigurationService {
src/vs/workbench/services/configuration/test/electron-browser/configurationService.test.ts:2097:		const environmentService = new BrowserWorkbenchEnvironmentService({ logsPath: URI.file(''), workspaceId: '', configurationDefaults }, TestProductService);
src/vs/workbench/workbench.web.api.ts:378:	readonly configurationDefaults?: Record<string, any>;
src/vs/workbench/workbench.web.api.ts:420:	 * The idea is that the colors match the main colors from the theme defined in the `configurationDefaults`.
extensions/css-language-features/package.json:787:    "configurationDefaults": {
extensions/docker/package.json:26:		"configurationDefaults": {
extensions/git/package.json:2144:    "configurationDefaults": {
extensions/go/package.json:34:		"configurationDefaults": {
extensions/html-language-features/package.json:185:    "configurationDefaults": {
extensions/json-language-features/package.json:108:        "configurationDefaults": {
extensions/make/package.json:45:		"configurationDefaults": {
extensions/markdown-language-features/package.json:285:		"configurationDefaults": {
extensions/search-result/package.json:24:    "configurationDefaults": {
extensions/shellscript/package.json:63:		"configurationDefaults": {
extensions/vscode-api-tests/package.json:40:    "configurationDefaults": {
extensions/yaml/package.json:39:		"configurationDefaults": {
extensions/extension-editing/src/packageDocumentHelper.ts:19:		if (location.path.length >= 2 && location.path[1] === 'configurationDefaults') {
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as nls from 'vs/nls';
import { Event, Emitter } from 'vs/base/common/event';
import { IJSONSchema } from 'vs/base/common/jsonSchema';
import { Registry } from 'vs/platform/registry/common/platform';
import * as types from 'vs/base/common/types';
import { IJSONContributionRegistry, Extensions as JSONExtensions } from 'vs/platform/jsonschemas/common/jsonContributionRegistry';
import { IStringDictionary } from 'vs/base/common/collections';

export const Extensions = {
	Configuration: 'base.contributions.configuration'
};

export interface IConfigurationRegistry {

	/**
	 * Register a configuration to the registry.
	 */
	registerConfiguration(configuration: IConfigurationNode): void;

	/**
	 * Register multiple configurations to the registry.
	 */
	registerConfigurations(configurations: IConfigurationNode[], validate?: boolean): void;

	/**
	 * Deregister multiple configurations from the registry.
	 */
	deregisterConfigurations(configurations: IConfigurationNode[]): void;

	/**
	 * Register multiple default configurations to the reg
...[7239 characters omitted]...
maChange.fire();
		this._onDidUpdateConfiguration.fire(properties);
	}

	public registerDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void {
		const properties: string[] = [];
		const overrideIdentifiers: string[] = [];

		for (const defaultConfiguration of defaultConfigurations) {
			for (const key in defaultConfiguration) {
				properties.push(key);
				this.defaultValues[key] = defaultConfiguration[key];

				if (OVERRIDE_PROPERTY_PATTERN.test(key)) {
					const property: IConfigurationPropertySchema = {
						type: 'object',
						default: this.defaultValues[key],
						description: nls.localize('defaultLanguageConfiguration.description', "Configure settings to be overridden for {0} language.", key),
						$ref: resourceLanguageSettingsSchemaId
					};
					overrideIdentifiers.push(overrideIdentifierFromKey(key));
					this.configurationProperties[key] = property;
					this.defaultLanguageConfigurationOverridesNode.properties![key] = property;
				} else {
					const property = this.configurationProperties[key];
					if (property) {
						this.updatePropertyDefaultValue(key, property);
						this.updateSchema(key, property);
					}
				}
			}
		}

		this.registerOverrideIdentifiers(overrideIdentifiers);
		this._onDidSchemaChange.fire();
		this._onDidUpdateConfiguration.fire(properties);
	}

	public deregisterDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void {
		const properties: string[] = [];
		for (const defaultConfiguration of defaultConfigurations) {
			for (const key in defaultConfiguration) {
				properties.push(key);
				delete this.defaultValues[key];
				if (OVERRIDE_PROPERTY_PATTERN.test(key)) {
					delete this.configurationProperties[key];
					delete this.defaultLanguageConfigurationOverridesNode.properties![key];
				} else {
					const property = this.configurationProperties[key];
					if (property) {
						this.updatePropertyDefaultValue(key, property);
						this.updateSchema(key, property);
					}
				}
			}
		}

		this.updateOverridePropertyPatternKey();
		this._onDidSchemaChange.fire();
		this._onDidUpdateConfiguration.fire(properties);
	}

	public notifyConfigurationSchemaUpdated(...configurations: IConfigurationNode[]) {
		this._onDidSchemaChange.fire();
	}

	public registerOverrideIdentifiers(overrideIdentifiers: string[]): void {
		for (const overrideIdentifier of overrideIdentifiers) {
			this.overrideIdentifiers.add(overrideIdentifier);
		}
		this.updateOverridePropertyPatternKey();
	}

	private validateAndRegisterProperties(configuration: IConfigurationNode, validate: boolean = true, scope: ConfigurationScope = ConfigurationScope.WINDOW): string[] {
		scope = types.isUndefinedOrNull(configuration.scope) ? scope : configuration.scope;
		let propertyKeys: string[] = [];
		let properties = configuration.properties;
		if (properties) {
			for (let key in properties) {
				if (validate && validateProperty(key)) {
					delete properties[key];
					continue;
				}

				const property = properties[key];

				// update default value
				this.updatePropertyDefaultValue(key, property);

				// update scope
				if (OVERRIDE_PROPERTY_PATTERN.test(key)) {
					property.scope = undefined; // No scope for overridable properties `[${identifier}]`
				} else {
					property.scope = types.isUndefinedOrNull(property.scope) ? scope : property.scope;
				}

				// Add to properties maps
				// Property is included by default if 'included' is unspecified
				if (properties[key].hasOwnProperty('included') && !properties[key].included) {
					this.excludedConfigurationProperties[key] = properties[key];
					delete properties[key];
					continue;
				} else {
					this.configurationProperties[key] = properties[key];
				}

				if (!properties[key].deprecationMessage && properties[key].markdownDeprecationMessage) {
					// If not set, default deprecationMessage to the markdown source
					properties[key].deprecationMessage = properties[key].markdownDeprecationMessage;
				}

				propertyKeys.push(key);
			}
		}
		let subNodes = configuration.allOf;
		if (subNodes) {
			for (let node of subNodes) {
				propertyKeys.push(...this.validateAndRegisterProperties(node, validate, scope));
			}
		}
		return propertyKeys;
	}

	getConfigurations(): IConfigurationNode[] {
		return this.configurationContributors;
	}

	getConfigurationProperties(): { [qualifiedKey: string]: IConfigurationPropertySchema } {
		return this.configurationProperties;
	}

	getExcludedConfigurationProperties(): { [qualifiedKey: string]: IConfigurationPropertySchema } {
		return this.excludedConfigurationProperties;
	}

	private registerJSONConfiguration(configuration: IConfigurationNode) {
		const register = (configuration: IConfigurationNode) => {
			let properties = configuration.properties;
			if (properties) {
				for (const key in properties) {
					this.updateSchema(key, properties[key]);
				}
			}
			let subNodes = configuration.allOf;
			if (subNodes) {
				subNodes.forEach(register);
			}
		};
		register(configuration);
	}

	private updateSchema(key: string, property: IConfigurationPropertySchema): void {
		allSettings.properties[key] = property;
		switch (property.scope) {
			case ConfigurationScope.APPLICATION:
				applicationSettings.properties[key] = property;
				break;
			case ConfigurationScope.MACHINE:
				machineSettings.properties[key] = property;
				break;
			case ConfigurationScope.MACHINE_OVERRIDABLE:
				machineOverridableSettings.properties[key] = property;
				break;
			case ConfigurationScope.WINDOW:
				windowSettings.properties[key] = property;
				break;
			case ConfigurationScope.RESOURCE:
				resourceSettings.properties[key] = property;
				break;
			case ConfigurationScope.LANGUAGE_OVERRIDABLE:
				resourceSettings.properties[key] = property;
				this.resourceLanguageSettingsSchema.properties![key] = property;
				break;
		}
	}

	private removeFromSchema(key: string, property: IConfigurationPropertySchema): void {
		delete allSettings.properties[key];
		switch (property.scope) {
			case ConfigurationScope.APPLICATION:
				delete applicationSettings.properties[key];
				break;
			case ConfigurationScope.MACHINE:
				delete machineSettings.properties[key];
				break;
			case ConfigurationScope.MACHINE_OVERRIDABLE:
				delete machineOverridableSettings.properties[key];
				break;
			case ConfigurationScope.WINDOW:
				delete windowSettings.properties[key];
				break;
			case ConfigurationScope.RESOURCE:
			case ConfigurationScope.LANGUAGE_OVERRIDABLE:
				delete resourceSettings.properties[key];
				break;
		}
	}

	private updateOverridePropertyPatternKey(): void {
		for (const overrideIdentifier of this.overrideIdentifiers.values()) {
			const overrideIdentifierProperty = `[${overrideIdentifier}]`;
			const resourceLanguagePropertiesSchema: IJSONSchema = {
				type: 'object',
				description: nls.localize('overrideSettings.defaultDescription', "Configure editor settings to be overridden for a language."),
				errorMessage: nls.localize('overrideSettings.errorMessage', "This setting does not support per-language configuration."),
				$ref: resourceLanguageSettingsSchemaId,
			};
			this.updatePropertyDefaultValue(overrideIdentifierProperty, resourceLanguagePropertiesSchema);
			allSettings.properties[overrideIdentifierProperty] = resourceLanguagePropertiesSchema;
			applicationSettings.properties[overrideIdentifierProperty] = resourceLanguagePropertiesSchema;
			machineSettings.properties[overrideIdentifierProperty] = resourceLanguagePropertiesSchema;
			machineOverridableSettings.properties[overrideIdentifierProperty] = resourceLanguagePropertiesSchema;
			windowSettings.properties[overrideIdentifierProperty] = resourceLanguagePropertiesSchema;
			resourceSettings.properties[overrideIdentifierProperty] = resourceLanguagePropertiesSchema;
		}
		this._onDidSchemaChange.fire();
	}

	private updatePropertyDefaultValue(key: string, property: IConfigurationPropertySchema): void {
		let defaultValue = this.defaultValues[key];
		if (types.isUndefined(defaultValue)) {
			defaultValue = property.default;
		}
		if (types.isUndefined(defaultValue)) {
			defaultValue = getDefaultValue(property.type);
		}
		property.default = defaultValue;
	}
}

const OVERRIDE_PROPERTY = '\\[.*\\]$';
export const OVERRIDE_PROPERTY_PATTERN = new RegExp(OVERRIDE_PROPERTY);

export function overrideIdentifierFromKey(key: string): string {
	return key.substring(1, key.length - 1);
}

export function getDefaultValue(type: string | string[] | undefined): any {
	const t = Array.isArray(type) ? (<string[]>type)[0] : <string>type;
	switch (t) {
		case 'boolean':
			return false;
		case 'integer':
		case 'number':
			return 0;
		case 'string':
			return '';
		case 'array':
			return [];
		case 'object':
			return {};
		default:
			return null;
	}
}


const configurationRegistry = new ConfigurationRegistry();
Registry.add(Extensions.Configuration, configurationRegistry);

export function validateProperty(property: string): string | null {
	if (OVERRIDE_PROPERTY_PATTERN.test(property)) {
		return nls.localize('config.property.languageDefault', "Cannot register '{0}'. This matches property pattern '\\\\[.*\\\\]$' for describing language specific editor settings. Use 'configurationDefaults' contribution.", property);
	}
	if (configurationRegistry.getConfigurationProperties()[property] !== undefined) {
		return nls.localize('config.property.duplicate', "Cannot register '{0}'. This property is already registered.", property);
	}
	return null;
}

export function getScopes(): [string, ConfigurationScope | undefined][] {
	const scopes: [string, ConfigurationScope | undefined][] = [];
	const configurationProperties = configurationRegistry.getConfigurationProperties();
	for (const key of Object.keys(configurationProperties)) {
		scopes.push([key, configurationProperties[key].scope]);
	}
	scopes.push(['launch', ConfigurationScope.RESOURCE]);
	scopes.push(['task', ConfigurationScope.RESOURCE]);
	return scopes;
}

~~~

**Result 2**

~~~
exit code 0, 0.4s
src/vs/platform/configuration/test/common:
configuration.test.ts
configurationModels.test.ts
configurationService.test.ts
testConfigurationService.ts

src/vs/workbench/services/configuration/test/common:
configurationModels.test.ts

src/vs/workbench/services/configuration/test/electron-browser:
configurationEditingService.test.ts
configurationService.test.ts
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as json from 'vs/base/common/json';
import { ResourceMap, getOrSet } from 'vs/base/common/map';
import * as arrays from 'vs/base/common/arrays';
import * as types from 'vs/base/common/types';
import * as objects from 'vs/base/common/objects';
import { URI, UriComponents } from 'vs/base/common/uri';
import { OVERRIDE_PROPERTY_PATTERN, ConfigurationScope, IConfigurationRegistry, Extensions, IConfigurationPropertySchema, overrideIdentifierFromKey } from 'vs/platform/configuration/common/configurationRegistry';
import { IOverrides, addToValueTree, toValuesTree, IConfigurationModel, getConfigurationValue, IConfigurationOverrides, IConfigurationData, getDefaultValues, getConfigurationKeys, removeFromValueTree, toOverrides, IConfigurationValue, ConfigurationTarget, compare, IConfigurationChangeEvent, IConfigurationChange } from 'vs/platform/configuration/common/configuration';
import { Workspace } from 'vs/platform/workspace/common/workspace';
import { Registry } from 'vs/platform/registry/common/platform';
import { Disposable } from 'vs/base/common/lifecycle';
import { Emitter, Event } from 'vs/base/common/event';
import { IFileService } from 'vs/platform/files/common/files';
import { dirname } from 'vs/base/common/resources';

export class ConfigurationModel implements IConfigurationModel {

	private isFrozen: boolean = false;

	constructor(
		private _contents: any = {},
		private _keys: string[] = [],
		private _overrides: IOverrides[] = []
	) {
	}

	get contents(): any {
		return this.checkAndFreeze(this._contents);
	}

	get overrides(): IOverrides[] {
		return this.checkAndFreeze(this._overrides);
	}

	get keys(): string[] {
		return this.checkAndFreeze(this._keys);
	}

	isEmpty(): boolean {
		return this._keys.length === 0 && Object.keys(this._contents).length === 0 && this._overrides.length === 0;
	}

	getValue<V>(section: string | undefined): V {
		return section ? getConfigurationValue<any>(this.contents, section) : this.contents;
	}

	getOverrideValue<V>(section: string | undefined, overrideIdentifier: string): V | undefined {
		const overrideContents = this.getContentsForOverrideIdentifer(overrideIdentifier);
		return overrideContents
			? section ? getConfigurationValue<any>(overrideContents, section) : overrideContents
			: undefined;
	}

	getKeysForOverrideIdentifier(identifier: string): string[] {
		for (const override of this.overrides) {
			if (override.identifiers.indexOf(identifier) !== -1) {
				return override.keys;
			}
		}
		return [];
	}

	override(identifier: string): ConfigurationModel {
		const overrideContents = this.getContentsForOverrideIdentifer(identifier);

		if (!overrideContents || typeof overrideContents !== 'object' || !Object.keys(overrideContents).length) {
			// If there are no valid overrides, return self
			return this;
		}

		let contents: any = {};
		for (const key of arrays.distinct([...Object.keys(this.contents), ...Object.keys(overrideContents)])) {

			let contentsForKey = this.contents[key];
			let overrideContentsForKey = overrideContents[key];

			// If there are override contents for the key, clone and merge otherwise use base contents
			if (overrideContentsForKey) {
				// Clone and merge only if base contents and override contents are of type object otherwise just override
				if (typeof contentsForKey === 'object' && typeof overrideContentsForKey === 'object') {
					contentsForKey = objects.deepClone(contentsForKey);
					this.mergeContents(contentsForKey, overrideContentsForKey);
				} else {
					contentsForKey = overrideContentsForKey;
				}
			}

			contents[key] = contentsForKey;
		}

		return new ConfigurationModel(contents, this.keys, this.overrides);
	}

	merge(...others: ConfigurationModel[]): ConfigurationModel {
		const contents = objects.deepClone(this.contents);
		const overrides = objects.deepClone(this.overrides);
		const keys = [...this.keys];

		for (const other of others) {
			this.mergeContents(contents, other.contents);

			for (const otherOverride of other.overrides) {
				const [override] = overrides.filter(o => arrays.equals(o.identifiers, otherOverride.identifiers));
				if (override) {
					this.mergeContents(override.contents, otherOverride.contents);
				} else {
					overrides.push(objects.deepClone(otherOverride));
				}
			}
			for (const key of other.keys) {
				if (keys.indexOf(key) === -1) {
					keys.push(key);
				}
			}
		}
		return new ConfigurationModel(contents, keys, overrides);
	}

	freeze(): ConfigurationModel {
		this.isFrozen = true;
		return this;
	}

	private mergeContents(source: any, target: any): void {
		for (const key of Object.keys(target)) {
			if (key in source) {
				if (types.isObject(source[key]) && types.isObject(target[key])) {
					this.mergeContents(source[key], target[key]);
					continue;
				}
			}
			source[key] = objects.deepClone(target[key]);
		}
	}

	private checkAndFreeze<T>(data: T): T {
		if (this.isFrozen && !Object.isFrozen(data)) {
			return objects.deepFreeze(data);
		}
		return data;
	}

	private getContentsForOverrideIdentifer(identifier: string): any {
		for (const override of this.overrides) {
			if (override.identifiers.indexOf(identifier) !== -1) {
				return override.contents;
			}
		}
		return null;
	}

	toJSON(): IConfigurationModel {
		return {
...[1207 characters omitted]...
key], message => console.error(`Conflict in default settings file: ${message}`)),
				});
			}
		}
		super(contents, keys, overrides);
	}
}

export class ConfigurationModelParser {

	private _raw: any = null;
	private _configurationModel: ConfigurationModel | null = null;
	private _parseErrors: any[] = [];

	constructor(protected readonly _name: string, private _scopes?: ConfigurationScope[]) { }

	get configurationModel(): ConfigurationModel {
		return this._configurationModel || new ConfigurationModel();
	}

	get errors(): any[] {
		return this._parseErrors;
	}

	public parseContent(content: string | null | undefined): void {
		if (!types.isUndefinedOrNull(content)) {
			const raw = this.doParseContent(content);
			this.parseRaw(raw);
		}
	}

	public parseRaw(raw: any): void {
		this._raw = raw;
		const configurationModel = this.doParseRaw(raw);
		this._configurationModel = new ConfigurationModel(configurationModel.contents, configurationModel.keys, configurationModel.overrides);
	}

	public parse(): void {
		if (this._raw) {
			this.parseRaw(this._raw);
		}
	}

	protected doParseContent(content: string): any {
		let raw: any = {};
		let currentProperty: string | null = null;
		let currentParent: any = [];
		let previousParents: any[] = [];
		let parseErrors: json.ParseError[] = [];

		function onValue(value: any) {
			if (Array.isArray(currentParent)) {
				(<any[]>currentParent).push(value);
			} else if (currentProperty) {
				currentParent[currentProperty] = value;
			}
		}

		let visitor: json.JSONVisitor = {
			onObjectBegin: () => {
				let object = {};
				onValue(object);
				previousParents.push(currentParent);
				currentParent = object;
				currentProperty = null;
			},
			onObjectProperty: (name: string) => {
				currentProperty = name;
			},
			onObjectEnd: () => {
				currentParent = previousParents.pop();
			},
			onArrayBegin: () => {
				let array: any[] = [];
				onValue(array);
				previousParents.push(currentParent);
				currentParent = array;
				currentProperty = null;
			},
			onArrayEnd: () => {
				currentParent = previousParents.pop();
			},
			onLiteralValue: onValue,
			onError: (error: json.ParseErrorCode, offset: number, length: number) => {
				parseErrors.push({ error, offset, length });
			}
		};
		if (content) {
			try {
				json.visit(content, visitor);
				raw = currentParent[0] || {};
			} catch (e) {
				console.error(`Error while parsing settings file ${this._name}: ${e}`);
				this._parseErrors = [e];
			}
		}

		return raw;
	}

	protected doParseRaw(raw: any): IConfigurationModel {
		if (this._scopes) {
			const configurationProperties = Registry.as<IConfigurationRegistry>(Extensions.Configuration).getConfigurationProperties();
			raw = this.filterByScope(raw, configurationProperties, true, this._scopes);
		}
		const contents = toValuesTree(raw, message => console.error(`Conflict in settings file ${this._name}: ${message}`));
		const keys = Object.keys(raw);
		const overrides: IOverrides[] = toOverrides(raw, message => console.error(`Conflict in settings file ${this._name}: ${message}`));
		return { contents, keys, overrides };
	}

	private filterByScope(properties: any, configurationProperties: { [qualifiedKey: string]: IConfigurationPropertySchema }, filterOverriddenProperties: boolean, scopes: ConfigurationScope[]): {} {
		const result: any = {};
		for (let key in properties) {
			if (OVERRIDE_PROPERTY_PATTERN.test(key) && filterOverriddenProperties) {
				result[key] = this.filterByScope(properties[key], configurationProperties, false, scopes);
			} else {
				const scope = this.getScope(key, configurationProperties);
				// Load unregistered configurations always.
				if (scope === undefined || scopes.indexOf(scope) !== -1) {
					result[key] = properties[key];
				}
			}
		}
		return result;
	}

	private getScope(key: string, configurationProperties: { [qualifiedKey: string]: IConfigurationPropertySchema }): ConfigurationScope | undefined {
		const propertySchema = configurationProperties[key];
		return propertySchema ? typeof propertySchema.scope !== 'undefined' ? propertySchema.scope : ConfigurationScope.WINDOW : undefined;
	}
}

export class UserSettings extends Disposable {

	private readonly parser: ConfigurationModelParser;
	protected readonly _onDidChange: Emitter<void> = this._register(new Emitter<void>());
	readonly onDidChange: Event<void> = this._onDidChange.event;

	constructor(
		private readonly userSettingsResource: URI,
		private readonly scopes: ConfigurationScope[] | undefined,
		private readonly fileService: IFileService
	) {
		super();
		this.parser = new ConfigurationModelParser(this.userSettingsResource.toString(), this.scopes);
		this._register(this.fileService.watch(dirname(this.userSettingsResource)));
		this._register(Event.filter(this.fileService.onDidFilesChange, e => e.contains(this.userSettingsResource))(() => this._onDidChange.fire()));
	}

	async loadConfiguration(): Promise<ConfigurationModel> {
		try {
			const content = await this.fileService.readFile(this.userSettingsResource);
			this.parser.parseContent(content.value.toString() || '{}');
			return this.parser.configurationModel;
		} catch (e) {
			return new ConfigurationModel();
		}
	}

	reprocess(): ConfigurationModel {
		this.parser.parse();
		return this.parser.configurationModel;
	}
}


export class Configuration {

	private _workspaceConsolidatedConfiguration: ConfigurationModel | null = null;
	private _foldersConsolidatedConfigurations: ResourceMap<ConfigurationModel> = new ResourceMap<ConfigurationModel>();

	constructor(
		private _defaultConfiguration: ConfigurationModel,
		private _localUserConfiguration: ConfigurationModel,
		private _remoteUserConfiguration: ConfigurationModel = new ConfigurationModel(),
		private _workspaceConfiguration: ConfigurationModel = new ConfigurationModel(),
		private _folderConfigurations: ResourceMap<ConfigurationModel> = new ResourceMap<ConfigurationModel>(),
		private _memoryConfiguration: ConfigurationModel = new ConfigurationModel(),
		private _memoryConfigurationByResource: ResourceMap<ConfigurationModel> = new ResourceMap<ConfigurationModel>(),
		private _freeze: boolean = true) {
	}

	getValue(section: string | undefined, overrides: IConfigurationOverrides, workspace: Workspace | undefined): any {
		const consolidateConfigurationModel = this.getConsolidateConfigurationModel(overrides, workspace);
		return consolidateConfigurationModel.getValue(section);
	}

	updateValue(key: string, value: any, overrides: IConfigurationOverrides = {}): void {
		let memoryConfiguration: ConfigurationModel | undefined;
		if (overrides.resource) {
			memoryConfiguration = this._memoryConfigurationByResource.get(overrides.resource);
			if (!memoryConfiguration) {
				memoryConfiguration = new ConfigurationModel();
				this._memoryConfigurationByResource.set(overrides.resource, memoryConfiguration);
			}
		} else {
			memoryConfiguration = this._memoryConfiguration;
		}

		if (value === undefined) {
			memoryConfiguration.removeValue(key);
		} else {
			memoryConfiguration.setValue(key, value);
		}

		if (!overrides.resource) {
			this._workspaceConsolidatedConfiguration = null;
		}
	}

	inspect<C>(key: string, overrides: IConfigurationOverrides, workspace: Workspace | undefined): IConfigurationValue<C> {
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
README.md
assert.js
browser
coverage.js
electron
node
/bin/ls: cannot access 'out': No such file or directory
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
51-    "chokidar": "3.4.3",

~~~

#### 3. bash

~~~
sed -n 85,130p src/vs/workbench/api/common/configurationExtensionPoint.ts; sed -n 75,125p src/vs/workbench/services/configuration/browser/configurationService.ts; grep -n "configurationDefaults" -A12 extensions/json-language-features/package.json; git log --oneline -8 -- src/vs/platform/configuration/common/configurationRegistry.ts src/vs/platform/configuration/test
~~~

**Result 3**

~~~
exit code 0, 0.5s
		}
	}
};

// BEGIN VSCode extension point `configurationDefaults`
const defaultConfigurationExtPoint = ExtensionsRegistry.registerExtensionPoint<IConfigurationNode>({
	extensionPoint: 'configurationDefaults',
	jsonSchema: {
		description: nls.localize('vscode.extension.contributes.defaultConfiguration', 'Contributes default editor configuration settings by language.'),
		type: 'object',
		patternProperties: {
			'^\\[.*\\]$': {
				type: 'object',
				default: {},
				$ref: resourceLanguageSettingsSchemaId,
			}
		},
		errorMessage: nls.localize('config.property.defaultConfiguration.languageExpected', "Language selector expected (e.g. [\"java\"])"),
		additionalProperties: false
	}
});
defaultConfigurationExtPoint.setHandler((extensions, { added, removed }) => {
	if (removed.length) {
		const removedDefaultConfigurations = removed.map<IStringDictionary<any>>(extension => objects.deepClone(extension.value));
		configurationRegistry.deregisterDefaultConfigurations(removedDefaultConfigurations);
	}
	if (added.length) {
		const addedDefaultConfigurations = added.map<IStringDictionary<any>>(extension => {
			const defaults: IStringDictionary<any> = objects.deepClone(extension.value);
			for (const key of Object.keys(defaults)) {
				if (!OVERRIDE_PROPERTY_PATTERN.test(key) || typeof defaults[key] !== 'object') {
					extension.collector.warn(nls.localize('config.property.defaultConfiguration.warning', "Cannot register configuration defaults for '{0}'. Only defaults for language specific settings are supported.", key));
					delete defaults[key];
				}
			}
			return defaults;
		});
		configurationRegistry.registerDefaultConfigurations(addedDefaultConfigurations);
	}
});
// END VSCode extension point `configurationDefaults`


// BEGIN VSCode extension point `configuration`
const configurationExtPoint = ExtensionsRegistry.registerExtensionPoint<IConfigurationNode>({
	extensionPoint: 'configuration',
	private cyclicDependency = new Promise<void>(resolve => this.cyclicDependencyReady = resolve);

	constructor(
		{ remoteAuthority, configurationCache }: { remoteAuthority?: string, configurationCache: IConfigurationCache },
		environmentService: IWorkbenchEnvironmentService,
		fileService: IFileService,
		remoteAgentService: IRemoteAgentService,
		logService: ILogService,
	) {
		super();

		const configurationRegistry = Registry.as<IConfigurationRegistry>(Extensions.Configuration);
		// register defaults before creating default configuration model
		// so that the model is not required to be updated after registering
		if (environmentService.options?.configurationDefaults) {
			configurationRegistry.registerDefaultConfigurations([environmentService.options.configurationDefaults]);
		}

		this.completeWorkspaceBarrier = new Barrier();
		this.defaultConfiguration = new DefaultConfigurationModel();
		this.configurationCache = configurationCache;
		this.fileService = fileService;
		this.logService = logService;
		this._configuration = new Configuration(this.defaultConfiguration, new ConfigurationModel(), new ConfigurationModel(), new ConfigurationModel(), new ResourceMap(), new ConfigurationModel(), new ResourceMap<ConfigurationModel>(), this.workspace);
		this.cachedFolderConfigs = new ResourceMap<FolderConfiguration>();
		this.localUserConfiguration = this._register(new UserConfiguration(environmentService.settingsResource, remoteAuthority ? LOCAL_MACHINE_SCOPES : undefined, fileService));
		this._register(this.localUserConfiguration.onDidChangeConfiguration(userConfiguration => this.onLocalUserConfigurationChanged(userConfiguration)));
		if (remoteAuthority) {
			this.remoteUserConfiguration = this._register(new RemoteUserConfiguration(remoteAuthority, configurationCache, fileService, remoteAgentService));
			this._register(this.remoteUserConfiguration.onDidChangeConfiguration(userConfiguration => this.onRemoteUserConfigurationChanged(userConfiguration)));
		}
		this.workspaceConfiguration = this._register(new WorkspaceConfiguration(configurationCache, fileService));
		this._register(this.workspaceConfiguration.onDidUpdateConfiguration(() => {
			this.onWorkspaceConfigurationChanged().then(() => {
				this.workspace.initialized = this.workspaceConfiguration.initialized;
				this.checkAndMarkWorkspaceComplete();
			});
		}));

		this._register(configurationRegistry.onDidUpdateConfiguration(configurationProperties => this.onDefaultConfigurationChanged(configurationProperties)));

		this.workspaceEditingQueue = new Queue<void>();
	}

	// Workspace Context Service Impl

	public getCompleteWorkspace(): Promise<Workspace> {
		return this.completeWorkspaceBarrier.wait().then(() => this.getWorkspace());
	}

	public getWorkspace(): Workspace {
108:        "configurationDefaults": {
109-            "[json]": {
110-                "editor.quickSuggestions": {
111-                    "strings": true
112-                },
113-                "editor.suggest.insertMode": "replace"
114-            },
115-            "[jsonc]": {
116-                "editor.quickSuggestions": {
117-                    "strings": true
118-                },
119-                "editor.suggest.insertMode": "replace"
120-            }
cf4b5a703f Revert "Fix #109709"
29b685dc0d Fix #109709
afe6a74637 Add enumItemLabels to IConfigurationPropertySchema
a1926b9fa4 Add new property to IConfigurationPropertySchema
c348165cc0 Adding more explicit typings for promises
973f12a4bf contribute configuraiton defaults through workbench web api
ef0366a74f use values iterator
7cca5b9e52 fix tests

~~~

#### 4. bash

~~~
sed -n 28,60p src/vs/platform/configuration/common/configurationRegistry.ts; sed -n 135,225p src/vs/platform/configuration/common/configurationRegistry.ts; git diff package.json; cat src/vs/platform/configuration/test/common/configuration.test.ts | head -20; grep -n "class DefaultConfigurationModel" -A30 src/vs/platform/configuration/common/configurationModels.ts; grep -n "function getDefaultValues" -A15 src/vs/platform/configuration/common/configuration.ts; grep -rln "configurationDefaults\|registerDefaultConf\|class .*implements IConfigurationRegistry" src build extensions/*/src; cat test/unit/node/all.js | head -80; ls -a / /testbed | head -60
~~~

**Result 4**

~~~
exit code 0, 3.5s
	registerConfigurations(configurations: IConfigurationNode[], validate?: boolean): void;

	/**
	 * Deregister multiple configurations from the registry.
	 */
	deregisterConfigurations(configurations: IConfigurationNode[]): void;

	/**
	 * Register multiple default configurations to the registry.
	 */
	registerDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void;

	/**
	 * Deregister multiple default configurations from the registry.
	 */
	deregisterDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void;

	/**
	 * Signal that the schema of a configuration setting has changes. It is currently only supported to change enumeration values.
	 * Property or default value changes are not allowed.
	 */
	notifyConfigurationSchemaUpdated(...configurations: IConfigurationNode[]): void;

	/**
	 * Event that fires whenver a configuration has been
	 * registered.
	 */
	onDidSchemaChange: Event<void>;

	/**
	 * Event that fires whenver a configuration has been
	 * registered.
	 */
type SettingProperties = { [key: string]: any };

export const allSettings: { properties: SettingProperties, patternProperties: SettingProperties } = { properties: {}, patternProperties: {} };
export const applicationSettings: { properties: SettingProperties, patternProperties: SettingProperties } = { properties: {}, patternProperties: {} };
export const machineSettings: { properties: SettingProperties, patternProperties: SettingProperties } = { properties: {}, patternProperties: {} };
export const machineOverridableSettings: { properties: SettingProperties, patternProperties: SettingProperties } = { properties: {}, patternProperties: {} };
export const windowSettings: { properties: SettingProperties, patternProperties: SettingProperties } = { properties: {}, patternProperties: {} };
export const resourceSettings: { properties: SettingProperties, patternProperties: SettingProperties } = { properties: {}, patternProperties: {} };

export const resourceLanguageSettingsSchemaId = 'vscode://schemas/settings/resourceLanguage';

const contributionRegistry = Registry.as<IJSONContributionRegistry>(JSONExtensions.JSONContribution);

class ConfigurationRegistry implements IConfigurationRegistry {

	private readonly defaultValues: IStringDictionary<any>;
	private readonly defaultLanguageConfigurationOverridesNode: IConfigurationNode;
	private readonly configurationContributors: IConfigurationNode[];
	private readonly configurationProperties: { [qualifiedKey: string]: IJSONSchema };
	private readonly excludedConfigurationProperties: { [qualifiedKey: string]: IJSONSchema };
	private readonly resourceLanguageSettingsSchema: IJSONSchema;
	private readonly overrideIdentifiers = new Set<string>();

	private readonly _onDidSchemaChange = new Emitter<void>();
	readonly onDidSchemaChange: Event<void> = this._onDidSchemaChange.event;

	private readonly _onDidUpdateConfiguration: Emitter<string[]> = new Emitter<string[]>();
	readonly onDidUpdateConfiguration: Event<string[]> = this._onDidUpdateConfiguration.event;

	constructor() {
		this.defaultValues = {};
		this.defaultLanguageConfigurationOverridesNode = {
			id: 'defaultOverrides',
			title: nls.localize('defaultLanguageConfigurationOverrides.title', "Default Language Configuration Overrides"),
			properties: {}
		};
		this.configurationContributors = [this.defaultLanguageConfigurationOverridesNode];
		this.resourceLanguageSettingsSchema = { properties: {}, patternProperties: {}, additionalProperties: false, errorMessage: 'Unknown editor configuration setting', allowTrailingCommas: true, allowComments: true };
		this.configurationProperties = {};
		this.excludedConfigurationProperties = {};

		contributionRegistry.registerSchema(resourceLanguageSettingsSchemaId, this.resourceLanguageSettingsSchema);
	}

	public registerConfiguration(configuration: IConfigurationNode, validate: boolean = true): void {
		this.registerConfigurations([configuration], validate);
	}

	public registerConfigurations(configurations: IConfigurationNode[], validate: boolean = true): void {
		const properties: string[] = [];
		configurations.forEach(configuration => {
			properties.push(...this.validateAndRegisterProperties(configuration, validate)); // fills in defaults
			this.configurationContributors.push(configuration);
			this.registerJSONConfiguration(configuration);
		});

		contributionRegistry.registerSchema(resourceLanguageSettingsSchemaId, this.resourceLanguageSettingsSchema);
		this._onDidSchemaChange.fire();
		this._onDidUpdateConfiguration.fire(properties);
	}

	public deregisterConfigurations(configurations: IConfigurationNode[]): void {
		const properties: string[] = [];
		const deregisterConfiguration = (configuration: IConfigurationNode) => {
			if (configuration.properties) {
				for (const key in configuration.properties) {
					properties.push(key);
					delete this.configurationProperties[key];
					this.removeFromSchema(key, configuration.properties[key]);
				}
			}
			if (configuration.allOf) {
				configuration.allOf.forEach(node => deregisterConfiguration(node));
			}
		};
		for (const configuration of configurations) {
			deregisterConfiguration(configuration);
			const index = this.configurationContributors.indexOf(configuration);
			if (index !== -1) {
				this.configurationContributors.splice(index, 1);
			}
		}

		contributionRegistry.registerSchema(resourceLanguageSettingsSchemaId, this.resourceLanguageSettingsSchema);
		this._onDidSchemaChange.fire();
		this._onDidUpdateConfiguration.fire(properties);
	}

	public registerDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void {
		const properties: string[] = [];
		const overrideIdentifiers: string[] = [];
diff --git a/package.json b/package.json
index 832c481552..8aa982e2a5 100644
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
@@ -194,4 +194,4 @@
     "windows-mutex": "0.3.0",
     "windows-process-tree": "0.2.4"
   }
-}
+}
\ No newline at end of file
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/
import * as assert from 'assert';
import { merge, removeFromValueTree } from 'vs/platform/configuration/common/configuration';
import { mergeChanges } from 'vs/platform/configuration/common/configurationModels';

suite('Configuration', () => {

	test('simple merge', () => {
		let base = { 'a': 1, 'b': 2 };
		merge(base, { 'a': 3, 'c': 4 }, true);
		assert.deepEqual(base, { 'a': 3, 'b': 2, 'c': 4 });
		base = { 'a': 1, 'b': 2 };
		merge(base, { 'a': 3, 'c': 4 }, false);
		assert.deepEqual(base, { 'a': 1, 'b': 2, 'c': 4 });
	});

	test('removeFromValueTree: remove a non existing key', () => {
198:export class DefaultConfigurationModel extends ConfigurationModel {
199-
200-	constructor() {
201-		const contents = getDefaultValues();
202-		const keys = getConfigurationKeys();
203-		const overrides: IOverrides[] = [];
204-		for (const key of Object.keys(contents)) {
205-			if (OVERRIDE_PROPERTY_PATTERN.test(key)) {
206-				overrides.push({
207-					identifiers: [overrideIdentifierFromKey(key).trim()],
208-					keys: Object.keys(contents[key]),
209-					contents: toValuesTree(contents[key], message => console.error(`Conflict in default settings file: ${message}`)),
210-				});
211-			}
212-		}
213-		super(contents, keys, overrides);
214-	}
215-}
216-
217-export class ConfigurationModelParser {
218-
219-	private _raw: any = null;
220-	private _configurationModel: ConfigurationModel | null = null;
221-	private _parseErrors: any[] = [];
222-
223-	constructor(protected readonly _name: string, private _scopes?: ConfigurationScope[]) { }
224-
225-	get configurationModel(): ConfigurationModel {
226-		return this._configurationModel || new ConfigurationModel();
227-	}
228-
345:export function getDefaultValues(): any {
346-	const valueTreeRoot: any = Object.create(null);
347-	const properties = Registry.as<IConfigurationRegistry>(Extensions.Configuration).getConfigurationProperties();
348-
349-	for (let key in properties) {
350-		let value = properties[key].default;
351-		addToValueTree(valueTreeRoot, key, value, message => console.error(`Conflict in default settings: ${message}`));
352-	}
353-
354-	return valueTreeRoot;
355-}
356-
357-export function keyFromOverrideIdentifier(overrideIdentifier: string): string {
358-	return `[${overrideIdentifier}]`;
359-}
360-
src/vs/platform/configuration/common/configurationRegistry.ts
src/vs/workbench/api/common/configurationExtensionPoint.ts
src/vs/workbench/services/configuration/browser/configurationService.ts
src/vs/workbench/services/configuration/test/electron-browser/configurationService.test.ts
src/vs/workbench/workbench.web.api.ts
extensions/extension-editing/src/packageDocumentHelper.ts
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

~~~

**Solver note**

~~~
A second `[json]` contribution overwrites the built-in defaults in `registerDefaultConfigurations`, and deregistering has the same flaw. I'm writing the tests first.


~~~

#### 5. create

~~~
{
 "path": "src/vs/platform/configuration/test/common/configurationRegistry.test.ts",
 "content": "/*---------------------------------------------------------------------------------------------\n *  Copyright (c) Microsoft Corporation. All rights reserved.\n *  Licensed under the MIT License. See License.txt in the project root for license information.\n *--------------------------------------------------------------------------------------------*/\n\nimport * as assert from 'assert';\nimport { Registry } from 'vs/platform/registry/common/platform';\nimport { allSettings, Extensions as ConfigurationExtensions, IConfigurationRegistry } from 'vs/platform/configuration/common/configurationRegistry';\nimport { DefaultConfigurationModel } from 'vs/platform/configuration/common/configurationModels';\n\nsuite('ConfigurationRegistry', () => {\n\n\tconst configurationRegistry = Registry.as<IConfigurationRegistry>(ConfigurationExtensions.Configuration);\n\n\tfunction defaultOf(key: string): any {\n\t\treturn configurationRegistry.getConfigurationProperties()[key].default;\n\t}\n\n\ttest('configuration override', () => {\n\t\tconfigurationRegistry.registerConfiguration({\n\t\t\t'id': '_test_default',\n\t\t\t'type': 'object',\n\t\t\t'properties': { 'registryTest.override': { 'type': 'object' } }\n\t\t});\n\t\tconfigurationRegistry.registerDefaultConfigurations([{ 'registryTest.override': { a: 1, b: 2 } }]);\n\t\tconfigurationRegistry.registerDefaultConfigurations([{ '[registryTest1]': { a: 2, c: 3 } }]);\n\n\t\tassert.deepEqual(defaultOf('registryTest.override'), { a: 1, b: 2 });\n\t\tassert.deepEqual(defaultOf('[registryTest1]'), { a: 2, c: 3 });\n\t});\n\n\ttest('language defaults from several contributions are merged (issue example)', () => {\n\t\tconst builtin = { '[registryTestJson]': { 'editor.quickSuggestions': { 'strings': true }, 'editor.suggest.insertMode': 'replace' } };\n\t\tconst gitlens = { '[registryTestJson]': { 'gitlens.codeLens.scopes': ['document'] } };\n\t\tconfigurationRegistry.registerDefaultConfigurations([builtin]);\n\t\tconfigurationRegistry.registerDefaultConfigurations([gitlens]);\n\n\t\tconst expected = {\n\t\t\t'editor.quickSuggestions': { 'strings': true },\n\t\t\t'editor.suggest.insertMode': 'replace',\n\t\t\t'gitlens.codeLens.scopes': ['document']\n\t\t};\n\t\tassert.deepEqual(defaultOf('[registryTestJson]'), expected);\n\t\tassert.deepEqual(allSettings.properties['[registryTestJson]'].default, expected);\n\n\t\tconst model = new DefaultConfigurationModel();\n\t\tassert.deepEqual(model.getOverrideValue('editor.quickSuggestions', 'registryTestJson'), { 'strings': true });\n\t\tassert.equal(model.getOverrideValue('editor.suggest.insertMode', 'registryTestJson'), 'replace');\n\t\tassert.deepEqual(model.getOverrideValue('gitlens.codeLens.scopes', 'registryTestJson'), ['document']);\n\n\t\t// contributions are not modified\n\t\tassert.deepEqual(builtin, { '[registryTestJson]': { 'editor.quickSuggestions': { 'strings': true }, 'editor.suggest.insertMode': 'replace' } });\n\t\tassert.deepEqual(gitlens, { '[registryTestJson]': { 'gitlens.codeLens.scopes': ['document'] } });\n\t});\n\n\ttest('language defaults registered in one call are merged, last one wins per setting', () => {\n\t\tconfigurationRegistry.registerDefaultConfigurations([{ '[registryTest2]': { a: 1, b: 2 } }, { '[registryTest2]': { a: 2, c: 3 } }, { '[registryTest2]': {} }]);\n\n\t\tassert.deepEqual(defaultOf('[registryTest2]'), { a: 2, b: 2, c: 3 });\n\t});\n\n\ttest('defaults of a regular setting are replaced', () => {\n\t\tconfigurationRegistry.registerConfiguration({\n\t\t\t'id': '_test_default',\n\t\t\t'type': 'object',\n\t\t\t'properties': { 'registryTest.replace': { 'type': 'object' } }\n\t\t});\n\t\tconfigurationRegistry.registerDefaultConfigurations([{ 'registryTest.replace': { a: 1, b: 2 } }]);\n\t\tconfigurationRegistry.registerDefaultConfigurations([{ 'registryTest.replace': { a: 2, c: 3 } }]);\n\n\t\tassert.deepEqual(defaultOf('registryTest.replace'), { a: 2, c: 3 });\n\t});\n\n\ttest('deregistering language defaults keeps those of other contributions', () => {\n\t\tconfigurationRegistry.registerDefaultConfigurations([{ '[registryTest3]': { a: 1, b: 2 } }]);\n\t\tconfigurationRegistry.registerDefaultConfigurations([{ '[registryTest3]': { a: 2, c: 3 } }]);\n\n\t\t// the extension point passes in clones\n\t\tconfigurationRegistry.deregisterDefaultConfigurations([{ '[registryTest3]': { a: 2, c: 3 } }]);\n\t\tassert.deepEqual(defaultOf('[registryTest3]'), { a: 1, b: 2 });\n\t\tassert.deepEqual(allSettings.properties['[registryTest3]'].default, { a: 1, b: 2 });\n\n\t\tconfigurationRegistry.deregisterDefaultConfigurations([{ '[registryTest3]': { a: 1, b: 2 } }]);\n\t\tassert.equal(configurationRegistry.getConfigurationProperties()['[registryTest3]'], undefined);\n\t\tassert.deepEqual(allSettings.properties['[registryTest3]'].default, {});\n\n\t\tconfigurationRegistry.registerDefaultConfigurations([{ '[registryTest3]': { d: 4 } }]);\n\t\tassert.deepEqual(defaultOf('[registryTest3]'), { d: 4 });\n\t});\n});\n"
}
~~~

**Result 5**

~~~
Created src/vs/platform/configuration/test/common/configurationRegistry.test.ts. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
{
 "command": "git check-ignore out; cat src/tsconfig.json | head -30; time node --max-old-space-size=6000 node_modules/typescript/bin/tsc -p src/tsconfig.json --outDir out 2>&1 | tail -15; node_modules/.bin/mocha test/unit/node/all.js --delay --run src/vs/platform/configuration/test/common/configurationRegistry.test.ts 2>&1 | tail -80",
 "timeout_s": 900
}
~~~

**Result 6**

~~~
exit code 0, 171.3s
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

real	2m48.834s
user	2m22.519s
sys	0m8.893s
internal/modules/cjs/loader.js:818
  throw err;
  ^

Error: Cannot find module '../../../out/vs/loader'
Require stack:
- /testbed/test/unit/node/all.js
- /testbed/node_modules/mocha/lib/mocha.js
- /testbed/node_modules/mocha/index.js
- /testbed/node_modules/mocha/bin/_mocha
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:815:15)
    at Function.Module._load (internal/modules/cjs/loader.js:667:27)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at Object.<anonymous> (/testbed/test/unit/node/all.js:34:16)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Module.require (internal/modules/cjs/loader.js:887:19)
    at require (internal/modules/cjs/helpers.js:74:18)
    at /testbed/node_modules/mocha/lib/mocha.js:220:27
    at Array.forEach (<anonymous>)
    at Mocha.loadFiles (/testbed/node_modules/mocha/lib/mocha.js:217:14)
    at Mocha.run (/testbed/node_modules/mocha/lib/mocha.js:469:10)
    at Object.<anonymous> (/testbed/node_modules/mocha/bin/_mocha:404:18)
    at Module._compile (internal/modules/cjs/loader.js:999:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1027:10)
    at Module.load (internal/modules/cjs/loader.js:863:32)
    at Function.Module._load (internal/modules/cjs/loader.js:708:14)
    at Function.executeUserEntryPoint [as runMain] (internal/modules/run_main.js:60:12)
    at internal/main/run_main_module.js:17:47 {
  code: 'MODULE_NOT_FOUND',
  requireStack: [
    '/testbed/test/unit/node/all.js',
    '/testbed/node_modules/mocha/lib/mocha.js',
    '/testbed/node_modules/mocha/index.js',
    '/testbed/node_modules/mocha/bin/_mocha'
  ]
}

~~~

**Assistant**

~~~
The type-check is clean, but the output layout is off by one level.
~~~

#### 7. bash

~~~
{
 "command": "ls out | head; git status --short | head\n[ -d out/vs ] || { mv out out_tmp; mkdir out; mv out_tmp out/vs; }\n[ -f out/vs/loader.js ] || cp src/vs/loader.js out/vs/\n(cd src && find vs -name '*.js' | while read f; do [ -f ../out/$f ] || { mkdir -p ../out/$(dirname $f); cp $f ../out/$f; }; done)\nls out/vs | head\nnode_modules/.bin/mocha test/unit/node/all.js --delay --run src/vs/platform/configuration/test/common/configurationRegistry.test.ts 2>&1 | tail -90",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 0, 5.1s
base
code
editor
nls.mock.js
platform
workbench
 M package.json
 M yarn.lock
?? src/vs/platform/configuration/test/common/configurationRegistry.test.ts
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


  ConfigurationRegistry

    ✓ configuration override

    1) language defaults from several contributions are merged (issue example)

    2) language defaults registered in one call are merged, last one wins per setting

    ✓ defaults of a regular setting are replaced

    3) deregistering language defaults keeps those of other contributions

  Errors

    ✓ should not have unexpected errors in tests


  3 passing (23ms)
  3 failing

  1) ConfigurationRegistry language defaults from several contributions are merged (issue example):

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

{
  'gitlens.codeLens.scopes': [
    'document'
  ]
}

should loosely deep-equal

{
  'editor.quickSuggestions': {
    strings: true
  },
  'editor.suggest.insertMode': 'replace',
  'gitlens.codeLens.scopes': [
    'document'
  ]
}
      + expected - actual

       {
      +  "editor.quickSuggestions": {
      +    "strings": true
      +  }
      +  "editor.suggest.insertMode": "replace"
         "gitlens.codeLens.scopes": [
           "document"
         ]
       }

      at Context.<anonymous> (out/vs/platform/configuration/test/common/configurationRegistry.test.js:34:20)
      at processImmediate (internal/timers.js:461:21)

  2) ConfigurationRegistry language defaults registered in one call are merged, last one wins per setting:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

{}

should loosely deep-equal

{
  a: 2,
  b: 2,
  c: 3
}
      + expected - actual

      -{}
      +{
      +  "a": 2
      +  "b": 2
      +  "c": 3
      +}

      at Context.<anonymous> (out/vs/platform/configuration/test/common/configurationRegistry.test.js:46:20)
      at processImmediate (internal/timers.js:461:21)

  3) ConfigurationRegistry deregistering language defaults keeps those of other contributions:
     TypeError: Cannot read property 'default' of undefined
      at defaultOf (out/vs/platform/configuration/test/common/configurationRegistry.test.js:11:75)
      at Context.<anonymous> (out/vs/platform/configuration/test/common/configurationRegistry.test.js:63:30)
      at processImmediate (internal/timers.js:461:21)




~~~

**Assistant**

~~~
The three failures are for the issue's reason, so I'll fix the registry now.
~~~

#### 8. bash

~~~
grep -n "export function equals" -A45 src/vs/base/common/objects.ts
~~~

**Result 8**

~~~
exit code 0, 0.4s
116:export function equals(one: any, other: any): boolean {
117-	if (one === other) {
118-		return true;
119-	}
120-	if (one === null || one === undefined || other === null || other === undefined) {
121-		return false;
122-	}
123-	if (typeof one !== typeof other) {
124-		return false;
125-	}
126-	if (typeof one !== 'object') {
127-		return false;
128-	}
129-	if ((Array.isArray(one)) !== (Array.isArray(other))) {
130-		return false;
131-	}
132-
133-	let i: number;
134-	let key: string;
135-
136-	if (Array.isArray(one)) {
137-		if (one.length !== other.length) {
138-			return false;
139-		}
140-		for (i = 0; i < one.length; i++) {
141-			if (!equals(one[i], other[i])) {
142-				return false;
143-			}
144-		}
145-	} else {
146-		const oneKeys: string[] = [];
147-
148-		for (key in one) {
149-			oneKeys.push(key);
150-		}
151-		oneKeys.sort();
152-		const otherKeys: string[] = [];
153-		for (key in other) {
154-			otherKeys.push(key);
155-		}
156-		otherKeys.sort();
157-		if (!equals(oneKeys, otherKeys)) {
158-			return false;
159-		}
160-		for (i = 0; i < oneKeys.length; i++) {
161-			if (!equals(one[oneKeys[i]], other[oneKeys[i]])) {

~~~

#### 9. edit

~~~
{
 "path": "src/vs/platform/configuration/common/configurationRegistry.ts",
 "old": "import * as types from 'vs/base/common/types';\n",
 "new": "import * as types from 'vs/base/common/types';\nimport { equals } from 'vs/base/common/objects';\n"
}
~~~

**Result 9**

~~~
Edited src/vs/platform/configuration/common/configurationRegistry.ts (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "src/vs/platform/configuration/common/configurationRegistry.ts",
 "old": "\tprivate readonly defaultValues: IStringDictionary<any>;\n",
 "new": "\tprivate readonly defaultValues: IStringDictionary<any>;\n\tprivate readonly languageDefaultsContributions = new Map<string, IStringDictionary<any>[]>(); // by `[${identifier}]`, in the order of registration\n"
}
~~~

**Result 10**

~~~
Edited src/vs/platform/configuration/common/configurationRegistry.ts (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/vs/platform/configuration/common/configurationRegistry.ts",
 "old": "\t\t\t\tproperties.push(key);\n\t\t\t\tthis.defaultValues[key] = defaultConfiguration[key];\n\n\t\t\t\tif (OVERRIDE_PROPERTY_PATTERN.test(key)) {\n\t\t\t\t\tconst property: IConfigurationPropertySchema = {\n\t\t\t\t\t\ttype: 'object',\n\t\t\t\t\t\tdefault: this.defaultValues[key],\n\t\t\t\t\t\tdescription: nls.localize('defaultLanguageConfiguration.description', \"Configure settings to be overridden for {0} language.\", key),\n\t\t\t\t\t\t$ref: resourceLanguageSettingsSchemaId\n\t\t\t\t\t};\n\t\t\t\t\toverrideIdentifiers.push(overrideIdentifierFromKey(key));\n\t\t\t\t\tthis.configurationProperties[key] = property;\n\t\t\t\t\tthis.defaultLanguageConfigurationOverridesNode.properties![key] = property;\n\t\t\t\t} else {\n\t\t\t\t\tconst property",
 "new": "\t\t\t\tproperties.push(key);\n\n\t\t\t\tif (OVERRIDE_PROPERTY_PATTERN.test(key)) {\n\t\t\t\t\tconst contributions = this.languageDefaultsContributions.get(key) || [];\n\t\t\t\t\tthis.languageDefaultsContributions.set(key, [...contributions, defaultConfiguration[key]]);\n\t\t\t\t\tthis.updateLanguageDefaults(key);\n\t\t\t\t\toverrideIdentifiers.push(overrideIdentifierFromKey(key));\n\t\t\t\t} else {\n\t\t\t\t\tthis.defaultValues[key] = defaultConfiguration[key];\n\t\t\t\t\tconst property"
}
~~~

**Result 11**

~~~
Edited src/vs/platform/configuration/common/configurationRegistry.ts (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/vs/platform/configuration/common/configurationRegistry.ts",
 "old": "\t\t\t\tproperties.push(key);\n\t\t\t\tdelete this.defaultValues[key];\n\t\t\t\tif (OVERRIDE_PROPERTY_PATTERN.test(key)) {\n\t\t\t\t\tdelete this.configurationProperties[key];\n\t\t\t\t\tdelete this.defaultLanguageConfigurationOverridesNode.properties![key];\n\t\t\t\t} else {\n",
 "new": "\t\t\t\tproperties.push(key);\n\t\t\t\tif (OVERRIDE_PROPERTY_PATTERN.test(key)) {\n\t\t\t\t\tconst contributions = this.languageDefaultsContributions.get(key) || [];\n\t\t\t\t\t// Compare by value because callers are not required to pass in the registered object\n\t\t\t\t\tconst index = contributions.findIndex(contribution => equals(contribution, defaultConfiguration[key]));\n\t\t\t\t\tthis.languageDefaultsContributions.set(key, contributions.filter((_, i) => i !== index));\n\t\t\t\t\tthis.updateLanguageDefaults(key);\n\t\t\t\t} else {\n\t\t\t\t\tdelete this.defaultValues[key];\n"
}
~~~

**Result 12**

~~~
Edited src/vs/platform/configuration/common/configurationRegistry.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/vs/platform/configuration/common/configurationRegistry.ts",
 "old": "\tpublic notifyConfigurationSchemaUpdated(",
 "new": "\t/**\n\t * Computes the defaults of a language (`[${identifier}]`) from all its contributions.\n\t * Settings of different contributions are merged. If a setting is contributed more than once, the last one wins.\n\t */\n\tprivate updateLanguageDefaults(key: string): void {\n\t\tconst contributions = this.languageDefaultsContributions.get(key);\n\t\tif (!contributions || !contributions.length) {\n\t\t\tthis.languageDefaultsContributions.delete(key);\n\t\t\tdelete this.defaultValues[key];\n\t\t\tdelete this.configurationProperties[key];\n\t\t\tdelete this.defaultLanguageConfigurationOverridesNode.properties![key];\n\t\t\treturn;\n\t\t}\n\n\t\tthis.defaultValues[key] = Object.assign({}, ...contributions);\n\t\tconst property: IConfigurationPropertySchema = {\n\t\t\ttype: 'object',\n\t\t\tdefault: this.defaultValues[key],\n\t\t\tdescription: nls.localize('defaultLanguageConfiguration.description', \"Configure settings to be overridden for {0} language.\", key),\n\t\t\t$ref: resourceLanguageSettingsSchemaId\n\t\t};\n\t\tthis.configurationProperties[key] = property;\n\t\tthis.defaultLanguageConfigurationOverridesNode.properties![key] = property;\n\t}\n\n\tpublic notifyConfigurationSchemaUpdated("
}
~~~

**Result 13**

~~~
Edited src/vs/platform/configuration/common/configurationRegistry.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/vs/platform/configuration/common/configurationRegistry.ts",
 "old": "\t * Register multiple default configurations to the registry.\n\t */",
 "new": "\t * Register multiple default configurations to the registry.\n\t * Defaults for the same language (`[${identifier}]`) are merged, defaults for any other setting are replaced.\n\t */"
}
~~~

**Result 14**

~~~
Edited src/vs/platform/configuration/common/configurationRegistry.ts (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "node --max-old-space-size=6000 node_modules/typescript/bin/tsc -p src/tsconfig.json --outDir out/vs 2>&1 | tail -15; echo tsc done\nfor f in src/vs/platform/configuration/test/common/*.test.ts src/vs/workbench/services/configuration/test/common/configurationModels.test.ts src/vs/workbench/services/preferences/test/common/*.test.ts; do echo \"== $f\"; node_modules/.bin/mocha test/unit/node/all.js --delay --run $f 2>&1 | grep -A40 \"passing\\|failing\\|Error:\"; done\nnode_modules/.bin/eslint -c .eslintrc.json --rulesdir ./build/lib/eslint --ext .ts src/vs/platform/configuration\nrm -rf out; git status --short; git diff src",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 88.5s
tsc done
== src/vs/platform/configuration/test/common/configuration.test.ts
  20 passing (12ms)

== src/vs/platform/configuration/test/common/configurationModels.test.ts
  52 passing (38ms)

== src/vs/platform/configuration/test/common/configurationRegistry.test.ts
  6 passing (12ms)

== src/vs/platform/configuration/test/common/configurationService.test.ts
  11 passing (160ms)

== src/vs/workbench/services/configuration/test/common/configurationModels.test.ts
  8 passing (24ms)

== src/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.ts
  1 passing (40ms)
  45 failing

  1) KeybindingsEditorModel fetch returns default keybindings:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:25:30)
      at processImmediate (internal/timers.js:461:21)

  2) KeybindingsEditorModel fetch returns default keybindings at the top:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:31:30)
      at processImmediate (internal/timers.js:461:21)

  3) KeybindingsEditorModel fetch returns default keybindings sorted by command id:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:38:30)
      at processImmediate (internal/timers.js:461:21)

  4) KeybindingsEditorModel fetch returns user keybinding first if default and user has same id:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:46:30)
      at processImmediate (internal/timers.js:461:21)

  5) KeybindingsEditorModel fetch returns keybinding with titles first:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:57:30)
      at processImmediate (internal/timers.js:461:21)

  6) KeybindingsEditorModel fetch returns keybinding with user first if title and id matches:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:67:30)
      at processImmediate (internal/timers.js:461:21)

  7) KeybindingsEditorModel fetch returns default keybindings sorted by precedence:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:73:30)
      at processImmediate (internal/timers.js:461:21)

  8) KeybindingsEditorModel convert keybinding without title to entry:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:1
...[23139 characters omitted]...
m.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:399:30)
      at processImmediate (internal/timers.js:461:21)

  41) KeybindingsEditorModel filter exact matches with space #32993:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:409:30)
      at processImmediate (internal/timers.js:461:21)

  42) KeybindingsEditorModel filter exact matches with user settings label:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:418:30)
      at processImmediate (internal/timers.js:461:21)

  43) KeybindingsEditorModel filter modifiers are not matched when not completely matched (prefix):
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:430:30)
      at processImmediate (internal/timers.js:461:21)

  44) KeybindingsEditorModel filter modifiers are not matched when not completely matched (includes):
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:443:30)
      at processImmediate (internal/timers.js:461:21)

  45) KeybindingsEditorModel filter modifiers are matched with complete term:
     TypeError: Cannot read property 'length' of undefined
      at Object.isDefaultVariant (out/vs/base/common/platform.js:120:34)
      at Function.getCommandDefaultLabel (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:157:38)
      at Function.toKeybindingEntry (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:151:61)
      at KeybindingsEditorModel.resolve (out/vs/workbench/services/preferences/common/keybindingsEditorModel.js:105:89)
      at Context.<anonymous> (out/vs/workbench/services/preferences/test/common/keybindingsEditorModel.test.js:454:30)
      at processImmediate (internal/timers.js:461:21)



== src/vs/workbench/services/preferences/test/common/preferencesValidation.test.ts
  17 passing (17ms)

 M package.json
 M src/vs/platform/configuration/common/configurationRegistry.ts
 M yarn.lock
?? src/vs/platform/configuration/test/common/configurationRegistry.test.ts
diff --git a/src/vs/platform/configuration/common/configurationRegistry.ts b/src/vs/platform/configuration/common/configurationRegistry.ts
index fceaa0a0e8..af43dc0c5a 100644
--- a/src/vs/platform/configuration/common/configurationRegistry.ts
+++ b/src/vs/platform/configuration/common/configurationRegistry.ts
@@ -8,6 +8,7 @@ import { Event, Emitter } from 'vs/base/common/event';
 import { IJSONSchema } from 'vs/base/common/jsonSchema';
 import { Registry } from 'vs/platform/registry/common/platform';
 import * as types from 'vs/base/common/types';
+import { equals } from 'vs/base/common/objects';
 import { IJSONContributionRegistry, Extensions as JSONExtensions } from 'vs/platform/jsonschemas/common/jsonContributionRegistry';
 import { IStringDictionary } from 'vs/base/common/collections';

@@ -34,6 +35,7 @@ export interface IConfigurationRegistry {

    /**
     * Register multiple default configurations to the registry.
+	 * Defaults for the same language (`[${identifier}]`) are merged, defaults for any other setting are replaced.
     */
    registerDefaultConfigurations(defaultConfigurations: IStringDictionary<any>[]): void;

@@ -148,6 +150,7 @@ const contributionRegistry = Registry.as<IJSONContributionRegistry>(JSONExtensio
 class ConfigurationRegistry implements IConfigurationRegistry {

    private readonly defaultValues: IStringDictionary<any>;
+	private readonly languageDefaultsContributions = new Map<string, IStringDictionary<any>[]>(); // by `[${identifier}]`, in the order of registration
    private readonly defaultLanguageConfigurationOverridesNode: IConfigurationNode;
    private readonly configurationContributors: IConfigurationNode[];
    private readonly configurationProperties: { [qualifiedKey: string]: IJSONSchema };
@@ -227,19 +230,14 @@ class ConfigurationRegistry implements IConfigurationRegistry {
        for (const defaultConfiguration of defaultConfigurations) {
            for (const key in defaultConfiguration) {
                properties.push(key);
-				this.defaultValues[key] = defaultConfiguration[key];

                if (OVERRIDE_PROPERTY_PATTERN.test(key)) {
-					const property: IConfigurationPropertySchema = {
-						type: 'object',
-						default: this.defaultValues[key],
-						description: nls.localize('defaultLanguageConfiguration.description', "Configure settings to be overridden for {0} language.", key),
-						$ref: resourceLanguageSettingsSchemaId
-					};
+					const contributions = this.languageDefaultsContributions.get(key) || [];
+					this.languageDefaultsContributions.set(key, [...contributions, defaultConfiguration[key]]);
+					this.updateLanguageDefaults(key);
                    overrideIdentifiers.push(overrideIdentifierFromKey(key));
-					this.configurationProperties[key] = property;
-					this.defaultLanguageConfigurationOverridesNode.properties![key] = property;
                } else {
+					this.defaultValues[key] = defaultConfiguration[key];
                    const property = this.configurationProperties[key];
                    if (property) {
                        this.updatePropertyDefaultValue(key, property);
@@ -259,11 +257,14 @@ class ConfigurationRegistry implements IConfigurationRegistry {
        for (const defaultConfiguration of defaultConfigurations) {
            for (const key in defaultConfiguration) {
                properties.push(key);
-				delete this.defaultValues[key];
                if (OVERRIDE_PROPERTY_PATTERN.test(key)) {
-					delete this.configurationProperties[key];
-					delete this.defaultLanguageConfigurationOverridesNode.properties![key];
+					const contributions = this.languageDefaultsContributions.get(key) || [];
+					// Compare by value because callers are not required to pass in the registered object
+					const index = contributions.findIndex(contribution => equals(contribution, defaultConfiguration[key]));
+					this.languageDefaultsContributions.set(key, contributions.filter((_, i) => i !== index));
+					this.updateLanguageDefaults(key);
                } else {
+					delete this.defaultValues[key];
                    const property = this.configurationProperties[key];
                    if (property) {
                        this.updatePropertyDefaultValue(key, property);
@@ -278,6 +279,31 @@ class ConfigurationRegistry implements IConfigurationRegistry {
        this._onDidUpdateConfiguration.fire(properties);
    }

+	/**
+	 * Computes the defaults of a language (`[${identifier}]`) from all its contributions.
+	 * Settings of different contributions are merged. If a setting is contributed more than once, the last one wins.
+	 */
+	private updateLanguageDefaults(key: string): void {
+		const contributions = this.languageDefaultsContributions.get(key);
+		if (!contributions || !contributions.length) {
+			this.languageDefaultsContributions.delete(key);
+			delete this.defaultValues[key];
+			delete this.configurationProperties[key];
+			delete this.defaultLanguageConfigurationOverridesNode.properties![key];
+			return;
+		}
+
+		this.defaultValues[key] = Object.assign({}, ...contributions);
+		const property: IConfigurationPropertySchema = {
+			type: 'object',
+			default: this.defaultValues[key],
+			description: nls.localize('defaultLanguageConfiguration.description', "Configure settings to be overridden for {0} language.", key),
+			$ref: resourceLanguageSettingsSchemaId
+		};
+		this.configurationProperties[key] = property;
+		this.defaultLanguageConfigurationOverridesNode.properties![key] = property;
+	}
+
    public notifyConfigurationSchemaUpdated(...configurations: IConfigurationNode[]) {
        this._onDidSchemaChange.fire();
    }

~~~

#### 16. bash

~~~
grep -n "isDefaultVariant" -A12 src/vs/base/common/platform.ts; grep -n "_language\b\|VSCODE_NLS_CONFIG" src/vs/base/common/platform.ts; env | grep -i "NLS\|LANG"
~~~

**Result 16**

~~~
exit code 1, 0.2s
153:	export function isDefaultVariant(): boolean {
154-		if (language.length === 2) {
155-			return language === 'en';
156-		} else if (language.length >= 3) {
157-			return language[0] === 'e' && language[1] === 'n' && language[2] === '-';
158-		} else {
159-			return false;
160-		}
161-	}
162-
163-	export function isDefault(): boolean {
164-		return language === 'en';
165-	}
15:let _language: string = LANGUAGE_DEFAULT;
73:	_language = _locale;
82:	_language = LANGUAGE_DEFAULT;
83:	const rawNlsConfig = nodeProcess.env['VSCODE_NLS_CONFIG'];
90:			_language = resolved ? resolved : LANGUAGE_DEFAULT;
145:export const language = _language;

~~~

**Assistant**

~~~
When an extension contributes `configurationDefaults` for a language, its settings now merge with the existing defaults for that language instead of replacing them. In the issue, GitLens's `[json]` entry had wiped out the built-in JSON defaults (`editor.quickSuggestions` and `editor.suggest.insertMode: "replace"`). Losing `insertMode: "replace"` most likely caused the extra `"`. I tested the settings themselves, not completion in a running editor.

**The fix** is in `src/vs/platform/configuration/common/configurationRegistry.ts`:
- **Adding defaults:** if two extensions set the same setting for the same language, the last one registered wins. That setting's value is replaced whole, even if it is an object.
- **Removing defaults:** uninstalling or disabling an extension had the same flaw, dropping every extension's defaults for that language. Now only that extension's entries go, and the rest are restored.
- **Unchanged:** defaults for ordinary, non-language settings still replace each other. No public signatures changed.

**Tests:** I added `src/vs/platform/configuration/test/common/configurationRegistry.test.ts`, covering the issue's example, merging, removal and the unchanged behaviour. Three of its cases failed before the fix, and all pass now. The existing `common` configuration tests also pass, and the type-check and lint are clean.

- **Failing here:** 45 tests in `keybindingsEditorModel.test.ts` fail in the Node test runner because the UI language is undefined there (`platform.ts`). That code doesn't use the configuration registry, so I don't think this change is the cause, but I didn't run them without the fix to confirm.
- **Not run:** the `electron-browser` configuration service tests, which this runner doesn't cover.
~~~

Session completed.
