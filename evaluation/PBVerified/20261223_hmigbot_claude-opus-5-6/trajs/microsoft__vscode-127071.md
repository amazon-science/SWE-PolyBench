# microsoft__vscode-127071

Local evaluation result: resolved.

Submitted patch SHA-256: `d9e3076482b73f02bea73eac6f636cc5ce04f35ef622a918ac507350ae1a5656`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rn "CollapsibleState" src --include=*.ts -l | grep -v "vscode.*d.ts"; ls src/vs/base/test/browser/ui/tree; grep -n "collapseByDefault\|expandOnlyOnTwistieClick" -r src/vs --include=*.ts | head -80
~~~

#### 2. bash

~~~
cd /testbed; cat src/vs/base/browser/ui/tree/asyncDataTree.ts | sed -n 280,1130p
~~~

#### 3. bash

~~~
cd /testbed; grep -n "ollaps\|refresh\|expand" src/vs/workbench/browser/parts/views/treeView.ts; grep -n "\"test\|\"compile\|\"watch\|mocha" package.json; ls out 2>/dev/null | head; ls test/unit
~~~

**Result 1**

~~~
exit code 0, 2.0s
498aea6ba28 BrowserURLOpener.open should only handle !openExternal uris
6ab9dcec2e5 Remove instances from term editor service on dispose
2634813870f Update single tab label when active
src/vs/editor/common/modes.ts
src/vs/base/browser/ui/tree/indexTreeModel.ts
src/vs/workbench/api/browser/mainThreadComments.ts
src/vs/workbench/api/common/extHostTypes.ts
src/vs/workbench/api/common/extHost.api.impl.ts
src/vs/workbench/api/common/extHostTreeViews.ts
src/vs/workbench/api/common/extHostComments.ts
src/vs/workbench/api/common/extHost.protocol.ts
src/vs/workbench/browser/parts/views/treeView.ts
src/vs/workbench/common/views.ts
src/vs/workbench/contrib/comments/browser/commentsEditorContribution.ts
src/vs/workbench/contrib/comments/browser/commentThreadWidget.ts
src/vs/workbench/contrib/userDataSync/browser/userDataSyncMergesView.ts
src/vs/workbench/contrib/userDataSync/browser/userDataSyncViews.ts
src/vs/workbench/test/browser/api/mainThreadTreeViews.test.ts
src/vs/workbench/test/browser/api/extHostDocumentData.test.perf-data.ts
src/vs/workbench/test/browser/api/extHostTreeViews.test.ts
asyncDataTree.test.ts
compressedObjectTreeModel.test.ts
dataTree.test.ts
indexTreeModel.test.ts
objectTree.test.ts
objectTreeModel.test.ts
src/vs/base/browser/ui/tree/abstractTree.ts:968:	readonly expandOnlyOnTwistieClick?: boolean | ((e: any) => boolean); // e is T
src/vs/base/browser/ui/tree/abstractTree.ts:972:	readonly collapseByDefault?: boolean; // defaults to false
src/vs/base/browser/ui/tree/abstractTree.ts:1126:		let expandOnlyOnTwistieClick = false;
src/vs/base/browser/ui/tree/abstractTree.ts:1128:		if (typeof this.tree.expandOnlyOnTwistieClick === 'function') {
src/vs/base/browser/ui/tree/abstractTree.ts:1129:			expandOnlyOnTwistieClick = this.tree.expandOnlyOnTwistieClick(node.element);
src/vs/base/browser/ui/tree/abstractTree.ts:1131:			expandOnlyOnTwistieClick = !!this.tree.expandOnlyOnTwistieClick;
src/vs/base/browser/ui/tree/abstractTree.ts:1134:		if (expandOnlyOnTwistieClick && !onTwistie && e.browserEvent.detail !== 2) {
src/vs/base/browser/ui/tree/abstractTree.ts:1149:			if (expandOnlyOnTwistieClick && onTwistie) {
src/vs/base/browser/ui/tree/abstractTree.ts:1304:	get expandOnlyOnTwistieClick(): boolean | ((e: T) => boolean) { return typeof this._options.expandOnlyOnTwistieClick === 'undefined' ? true : this._options.expandOnlyOnTwistieClick; }
src/vs/base/browser/ui/tree/indexTreeModel.ts:41:	readonly collapseByDefault?: boolean; // defaults to false
src/vs/base/browser/ui/tree/indexTreeModel.ts:106:	private collapseByDefault: boolean;
src/vs/base/browser/ui/tree/indexTreeModel.ts:119:		this.collapseByDefault = typeof options.collapseByDefault === 'undefined' ? false : options.collapseByDefault;
src/vs/base/browser/ui/tree/indexTreeModel.ts:494:			collapsed: typeof treeElement.collapsed === 'undefined' ? this.collapseByDefault : treeElement.collapsed,
src/vs/base/browser/ui/tree/asyncDataTree.ts:221:		collapseByDefault: true,
src/vs/base/browser/ui/tree/asyncDataTree.ts:272:		expandOnlyOnTwistieClick: typeof options.expandOnlyOnTwistieClick === 'undefined' ? undefined : (
src/vs/base/browser/ui/tree/asyncDataTree.ts:273:			typeof options.expandOnlyOnTwistieClick !== 'function' ? options.expandOnlyOnTwistieClick : (
src/vs/base/browser/ui/tree/asyncDataTree.ts:274:				e => (options.expandOnlyOnTwistieClick as ((e: T) => boolean))(e.element as T)
src/vs/base/browser/ui/tree/asyncDataTree.ts:284:export interface IAsyncDataTreeOptions<T, TFilterData = void> extends IAsyncDataTreeOptionsUpdate, Pick<IAbstractTreeOptions<T, TFilterData>, Exclude<keyof IAbstractTreeOptions<T, TFilterData>, 'collapseByDefault'>> {
src/vs/base/browser/ui/tree/asyncDataTree.ts:285:	readonly collapseByDefault?: { (e: T): boolean; };
src/vs/base/browser/ui/tree/asyncDataTree.ts:315:	private readonly collapseByDefault?: { (e: T): boolean; };
src/vs/base/browser/ui/tree/asyncDataTree.ts:349:	get expandOnlyOnTwistieClick(): boolean | ((e: T) => boolean) {
src/vs/base/browser/ui/tree/asyncDataTree.ts:350:		if (typeof this.tree.expandOnlyOnTwistieClick === 'boolean') {
src/vs/base/browser/ui/tree/asyncDataTree.ts:351:			return this.tree.expandOnlyOnTwistieClick;
src/vs/base/browser/ui/tree/asyncDataTree.ts:354:		const fn = this.tree.expandOnlyOnTwistieClick;
src/vs/base/browser/ui/tree/asyncDataTree.ts:371:		this.collapseByDefault = options.collapseByDefault;
src/vs/base/browser/ui/tree/asyncDataTree.ts:858:				if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
src/vs/base/browser/ui/tree/asyncDataTree.ts:887:				} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
src/vs/base/browser/ui/tree/asyncDataTree.ts:907:			} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
src/vs/base/test/browser/ui/tree/objectTreeModel.test.ts:147:		const model = new ObjectTreeModel<string>('test', toList(list), { collapseByDefault: true });
src/vs/base/test/browser/ui/tree/objectTreeModel.test.ts:227:		const model = new ObjectTreeModel<number>('test', toList(list), { collapseByDefault: true });
src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts:279:			collapseByDefault: el => el.id !== 'a'
src/vs/platform/list/browser/listService.ts:1065:			expandOnlyOnTwistieClick: options.expandOnlyOnTwistieClick ?? (configurationService.getValue<'singleClick' | 'doubleClick'>(treeExpandMode) === 'doubleClick')
src/vs/platform/list/browser/listService.ts:1172:				if (e.affectsConfiguration(treeExpandMode) && options.expandOnlyOnTwistieClick === undefined) {
src/vs/platform/list/browser/listService.ts:1173:					newOptions = { ...newOptions, expandOnlyOnTwistieClick: configurationService.getValue<'singleClick' | 'doubleClick'>(treeExpandMode) === 'doubleClick' };
src/vs/workbench/browser/actions/listCommands.ts:417:			if (tree.expandOnlyOnTwistieClick === true) {
src/vs/workbench/browser/actions/listCommands.ts:419:			} else if (typeof tree.expandOnlyOnTwistieClick !== 'boolean' && tree.expandOnlyOnTwistieClick(focus[0])) {
src/vs/workbench/browser/parts/editor/breadcrumbsPicker.ts:481:				collapseByDefault: true,
src/vs/workbench/browser/parts/editor/breadcrumbsPicker.ts:482:				expandOnlyOnTwistieClick: true,
src/vs/workbench/browser/parts/views/treeView.ts:511:			expandOnlyOnTwistieClick: (e: ITreeItem) => !!e.command,
src/vs/workbench/browser/parts/views/treeView.ts:512:			collapseByDefault: (e: ITreeItem): boolean => {
src/vs/workbench/contrib/bulkEdit/browser/preview/bulkEditPane.ts:136:				expandOnlyOnTwistieClick: true,
src/vs/workbench/contrib/markers/browser/markersView.ts:403:				expandOnlyOnTwistieClick: (e: MarkerElement) => e instanceof Marker && e.relatedInformation.length > 0,
src/vs/workbench/contrib/codeEditor/browser/outline/documentSymbolsOutline.ts:158:			collapseByDefault: target === OutlineTarget.Breadcrumbs,
src/vs/workbench/contrib/codeEditor/browser/outline/documentSymbolsOutline.ts:159:			expandOnlyOnTwistieClick: true,
src/vs/workbench/contrib/comments/browser/commentsTreeViewer.ts:200:				expandOnlyOnTwistieClick: (element: any) => {
src/vs/workbench/contrib/comments/browser/commentsTreeViewer.ts:207:				collapseByDefault: () => {
src/vs/workbench/contrib/callHierarchy/browser/callHierarchyPeek.ts:197:			expandOnlyOnTwistieClick: true,
src/vs/workbench/contrib/notebook/browser/contrib/outline/notebookOutline.ts:336:			collapseByDefault: _target === OutlineTarget.Breadcrumbs,
src/vs/workbench/contrib/notebook/browser/contrib/outline/notebookOutline.ts:337:			expandOnlyOnTwistieClick: true,
src/vs/workbench/contrib/debug/browser/callStackView.ts:270:			expandOnlyOnTwistieClick: true,
src/vs/workbench/contrib/debug/browser/loadedScriptsView.ts:465:				collapseByDefault: true,
src/vs/workbench/contrib/outline/browser/outlinePane.ts:247:				expandOnlyOnTwistieClick: true,
src/vs/workbench/contrib/preferences/browser/tocTree.ts:223:			collapseByDefault: true,

~~~

**Result 2**

~~~
exit code 0, 0.2s

export interface IAsyncDataTreeOptionsUpdate extends IAbstractTreeOptionsUpdate { }
export interface IAsyncDataTreeUpdateChildrenOptions<T> extends IObjectTreeSetChildrenOptions<T> { }

export interface IAsyncDataTreeOptions<T, TFilterData = void> extends IAsyncDataTreeOptionsUpdate, Pick<IAbstractTreeOptions<T, TFilterData>, Exclude<keyof IAbstractTreeOptions<T, TFilterData>, 'collapseByDefault'>> {
	readonly collapseByDefault?: { (e: T): boolean; };
	readonly identityProvider?: IIdentityProvider<T>;
	readonly sorter?: ITreeSorter<T>;
	readonly autoExpandSingleChildren?: boolean;
}

export interface IAsyncDataTreeViewState {
	readonly focus?: string[];
	readonly selection?: string[];
	readonly expanded?: string[];
	readonly scrollTop?: number;
}

interface IAsyncDataTreeViewStateContext<TInput, T> {
	readonly viewState: IAsyncDataTreeViewState;
	readonly selection: IAsyncDataTreeNode<TInput, T>[];
	readonly focus: IAsyncDataTreeNode<TInput, T>[];
}

function dfs<TInput, T>(node: IAsyncDataTreeNode<TInput, T>, fn: (node: IAsyncDataTreeNode<TInput, T>) => void): void {
	fn(node);
	node.children.forEach(child => dfs(child, fn));
}

export class AsyncDataTree<TInput, T, TFilterData = void> implements IDisposable, IThemable {

	protected readonly tree: ObjectTree<IAsyncDataTreeNode<TInput, T>, TFilterData>;
	protected readonly root: IAsyncDataTreeNode<TInput, T>;
	private readonly nodes = new Map<null | T, IAsyncDataTreeNode<TInput, T>>();
	private readonly sorter?: ITreeSorter<T>;
	private readonly collapseByDefault?: { (e: T): boolean; };

	private readonly subTreeRefreshPromises = new Map<IAsyncDataTreeNode<TInput, T>, Promise<void>>();
	private readonly refreshPromises = new Map<IAsyncDataTreeNode<TInput, T>, CancelablePromise<Iterable<T>>>();

	protected readonly identityProvider?: IIdentityProvider<T>;
	private readonly autoExpandSingleChildren: boolean;

	private readonly _onDidRender = new Emitter<void>();
	protected readonly _onDidChangeNodeSlowState = new Emitter<IAsyncDataTreeNode<TInput, T>>();

	protected readonly nodeMapper: AsyncDataTreeNodeMapper<TInput, T, TFilterData> = new WeakMapper(node => new AsyncDataTreeNodeWrapper(node));

	protected readonly disposables = new DisposableStore();

	get onDidScroll(): Event<ScrollEvent> { return this.tree.onDidScroll; }

	get onDidChangeFocus(): Event<ITreeEvent<T>> { return Event.map(this.tree.onDidChangeFocus, asTreeEvent); }
	get onDidChangeSelection(): Event<ITreeEvent<T>> { return Event.map(this.tree.onDidChangeSelection, asTreeEvent); }

	get onKeyDown(): Event<KeyboardEvent> { return this.tree.onKeyDown; }
	get onMouseClick(): Event<ITreeMouseEvent<T>> { return Event.map(this.tree.onMouseClick, asTreeMouseEvent); }
	get onMouseDblClick(): Event<ITreeMouseEvent<T>> { return Event.map(this.tree.onMouseDblClick, asTreeMouseEvent); }
	get onContextMenu(): Event<ITreeContextMenuEvent<T>> { return Event.map(this.tree.onContextMenu, asTreeContextMenuEvent); }
	get onTap(): Event<ITreeMouseEvent<T>> { return Event.map(this.tree.onTap, asTreeMouseEvent); }
	get onPointer(): Event<ITreeMouseEvent<T>> { return Event.map(this.tree.onPointer, asTreeMouseEvent); }
	get onDidFocus(): Event<void> { return this.tree.onDidFocus; }
	get onDidBlur(): Event<void> { return this.tree.onDidBlur; }

	get onDidChangeCollapseState(): Event<ICollapseStateChangeEvent<IAsyncDataTreeNode<TInput, T> | null, TFilterData>> { return this.tree.onDidChangeCollapseState; }

	get onDidUpdateOptions(): Event<IAsyncDataTreeOptionsUpdate> { return this.tree.onDidUpdateOptions; }

	get filterOnType(): boolean { return this.tree.filterOnType; }
	get expandOnlyOnTwistieClick(): boolean | ((e: T) => boolean) {
		if (typeof this.tree.expandOnlyOnTwistieClick === 'boolean') {
			return this.tree.expandOnlyOnTwistieClick;
		}

		const fn = this.tree.expandOnlyOnTwistieClick;
		return element => fn(this.nodes.get((element === this.root.element ? null : element) as T) || null);
	}

	get onDidDispose(): Event<void> { return this.tree.onDidDispose; }

	constructor(
		protected user: string,
		container: HTMLElement,
		delegate: IListVirtualDelegate<T>,
		renderers: ITreeRenderer<T, TFilterData, any>[],
		private dataSource: IAsyncDataSource<TInput, T>,
		options: IAsyncDataTreeOptions<T, TFilterData> = {}
	) {
		this.identityProvider = options.identityProvider;
		this.autoExpandSingleChildren = typeof options.autoExpandSingleChildren === 'undefined' ? false : options.autoExpandSingleChildren;
		this.sorter = options.sorter;
		this.collapseByDefault = options.collapseByDefault;

		this.tree = this.createTree(user, container, delegate, renderers, options);

		this.root = createAsyncDataTreeNode({
			element: undefined!,
			parent: null,
			hasChildren: true
		});

		if (this.identityProvider) {
			this.root = {
				...this.root,
				id: null
			};
		}

		this.nodes.set(null, this.root);

		this.tree.onDidChangeCollapseState(this._onDidChangeCollapseState, this, this.disposables);
	}

	protected createTree(
		user: string,
		container: HTMLElement,
		delegate: IListVirtualDelegate<T>,
		renderers: ITreeRenderer<T, TFilterData, any>[],
		options: IAsyncDataTreeOptions<T, TFilterData>
	): ObjectTree<IAsyncDataTreeNode<TInput, T>, TFilterData> {
		const objectTreeDelegate = new ComposedTreeDelegate<TInput | T, IAsyncDataTreeNode<TInput, T>>(delegate);
		const objectTreeRenderers = renderers.map(r => new AsyncDataTreeRenderer(r, this.nodeMapper, this._onDidChangeNodeSlowState.event));
		const objectTreeOptions = asObjectTreeOptions<TInput, T, TFilterData>(options) || {};

		return new ObjectTree(user, container, objectTreeDelegate, objectTreeRenderers, objectTreeOptions);
	}

	updateOptions(options: IAsyncDataTreeOptionsUpdate = {}): void {
		this.tree.updateOptions(options);
	}

	get options(): IAsyncDataTreeOptions<T, TFilterData> {
		return this.tree.options as IAsyncDataTreeOptions<T, TFilterData>;
	}

	// Widget

	getHTMLElement(): HTMLElement {
		return this.tree.getHTMLElement();
...[13204 characters omitted]...
des.delete(node.element as T)));
						asyncDataTreeNode.children.splice(0, asyncDataTreeNode.children.length);
						asyncDataTreeNode.stale = true;
					} else {
						childrenToRefresh.push(asyncDataTreeNode);
					}
				} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
					asyncDataTreeNode.collapsedByDefault = false;
					childrenToRefresh.push(asyncDataTreeNode);
				}

				return asyncDataTreeNode;
			}

			const childAsyncDataTreeNode = createAsyncDataTreeNode({ element, parent: node, id, hasChildren });

			if (viewStateContext && viewStateContext.viewState.focus && viewStateContext.viewState.focus.indexOf(id) > -1) {
				viewStateContext.focus.push(childAsyncDataTreeNode);
			}

			if (viewStateContext && viewStateContext.viewState.selection && viewStateContext.viewState.selection.indexOf(id) > -1) {
				viewStateContext.selection.push(childAsyncDataTreeNode);
			}

			if (viewStateContext && viewStateContext.viewState.expanded && viewStateContext.viewState.expanded.indexOf(id) > -1) {
				childrenToRefresh.push(childAsyncDataTreeNode);
			} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
				childAsyncDataTreeNode.collapsedByDefault = false;
				childrenToRefresh.push(childAsyncDataTreeNode);
			}

			return childAsyncDataTreeNode;
		});

		for (const node of nodesToForget.values()) {
			dfs(node, node => this.nodes.delete(node.element as T));
		}

		for (const child of children) {
			this.nodes.set(child.element as T, child);
		}

		node.children.splice(0, node.children.length, ...children);

		// TODO@joao this doesn't take filter into account
		if (node !== this.root && this.autoExpandSingleChildren && children.length === 1 && childrenToRefresh.length === 0) {
			children[0].collapsedByDefault = false;
			childrenToRefresh.push(children[0]);
		}

		return childrenToRefresh;
	}

	protected render(node: IAsyncDataTreeNode<TInput, T>, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>, options?: IAsyncDataTreeUpdateChildrenOptions<T>): void {
		const children = node.children.map(node => this.asTreeElement(node, viewStateContext));
		const objectTreeOptions: IObjectTreeSetChildrenOptions<IAsyncDataTreeNode<TInput, T>> | undefined = options && {
			...options,
			diffIdentityProvider: options!.diffIdentityProvider && {
				getId(node: IAsyncDataTreeNode<TInput, T>): { toString(): string; } {
					return options!.diffIdentityProvider!.getId(node.element as T);
				}
			}
		};

		this.tree.setChildren(node === this.root ? null : node, children, objectTreeOptions);

		if (node !== this.root) {
			this.tree.setCollapsible(node, node.hasChildren);
		}

		this._onDidRender.fire();
	}

	protected asTreeElement(node: IAsyncDataTreeNode<TInput, T>, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>): ITreeElement<IAsyncDataTreeNode<TInput, T>> {
		if (node.stale) {
			return {
				element: node,
				collapsible: node.hasChildren,
				collapsed: true
			};
		}

		let collapsed: boolean | undefined;

		if (viewStateContext && viewStateContext.viewState.expanded && node.id && viewStateContext.viewState.expanded.indexOf(node.id) > -1) {
			collapsed = false;
		} else {
			collapsed = node.collapsedByDefault;
		}

		node.collapsedByDefault = undefined;

		return {
			element: node,
			children: node.hasChildren ? Iterable.map(node.children, child => this.asTreeElement(child, viewStateContext)) : [],
			collapsible: node.hasChildren,
			collapsed
		};
	}

	protected processChildren(children: Iterable<T>): Iterable<T> {
		if (this.sorter) {
			children = [...children].sort(this.sorter.compare.bind(this.sorter));
		}

		return children;
	}

	// view state

	getViewState(): IAsyncDataTreeViewState {
		if (!this.identityProvider) {
			throw new TreeError(this.user, 'Can\'t get tree view state without an identity provider');
		}

		const getId = (element: T) => this.identityProvider!.getId(element).toString();
		const focus = this.getFocus().map(getId);
		const selection = this.getSelection().map(getId);

		const expanded: string[] = [];
		const root = this.tree.getNode();
		const stack = [root];

		while (stack.length > 0) {
			const node = stack.pop()!;

			if (node !== root && node.collapsible && !node.collapsed) {
				expanded.push(getId(node.element!.element as T));
			}

			stack.push(...node.children);
		}

		return { focus, selection, expanded, scrollTop: this.scrollTop };
	}

	dispose(): void {
		this.disposables.dispose();
	}
}

type CompressibleAsyncDataTreeNodeMapper<TInput, T, TFilterData> = WeakMapper<ITreeNode<ICompressedTreeNode<IAsyncDataTreeNode<TInput, T>>, TFilterData>, ITreeNode<ICompressedTreeNode<TInput | T>, TFilterData>>;

class CompressibleAsyncDataTreeNodeWrapper<TInput, T, TFilterData> implements ITreeNode<ICompressedTreeNode<TInput | T>, TFilterData> {

	get element(): ICompressedTreeNode<TInput | T> {
		return {
			elements: this.node.element.elements.map(e => e.element),
			incompressible: this.node.element.incompressible
		};
	}

	get children(): ITreeNode<ICompressedTreeNode<TInput | T>, TFilterData>[] { return this.node.children.map(node => new CompressibleAsyncDataTreeNodeWrapper(node)); }
	get depth(): number { return this.node.depth; }
	get visibleChildrenCount(): number { return this.node.visibleChildrenCount; }
	get visibleChildIndex(): number { return this.node.visibleChildIndex; }
	get collapsible(): boolean { return this.node.collapsible; }
	get collapsed(): boolean { return this.node.collapsed; }
	get visible(): boolean { return this.node.visible; }
	get filterData(): TFilterData | undefined { return this.node.filterData; }

	constructor(private node: ITreeNode<ICompressedTreeNode<IAsyncDataTreeNode<TInput, T>>, TFilterData>) { }
}

class CompressibleAsyncDataTreeRenderer<TInput, T, TFilterData, TTemplateData> implements ICompressibleTreeRenderer<IAsyncDataTreeNode<TInput, T>, TFilterData, IDataTreeListTemplateData<TTemplateData>> {

	readonly templateId: string;
	private renderedNodes = new Map<IAsyncDataTreeNode<TInput, T>, IDataTreeListTemplateData<TTemplateData>>();
	private disposables: IDisposable[] = [];

	constructor(
		protected renderer: ICompressibleTreeRenderer<T, TFilterData, TTemplateData>,
		protected nodeMapper: AsyncDataTreeNodeMapper<TInput, T, TFilterData>,
		private compressibleNodeMapperProvider: () => CompressibleAsyncDataTreeNodeMapper<TInput, T, TFilterData>,
		readonly onDidChangeTwistieState: Event<IAsyncDataTreeNode<TInput, T>>
	) {
		this.templateId = renderer.templateId;
	}

	renderTemplate(container: HTMLElement): IDataTreeListTemplateData<TTemplateData> {
		const templateData = this.renderer.renderTemplate(container);
		return { templateData };
	}

	renderElement(node: ITreeNode<IAsyncDataTreeNode<TInput, T>, TFilterData>, index: number, templateData: IDataTreeListTemplateData<TTemplateData>, height: number | undefined): void {
		this.renderer.renderElement(this.nodeMapper.map(node) as ITreeNode<T, TFilterData>, index, templateData.templateData, height);
	}

	renderCompressedElements(node: ITreeNode<ICompressedTreeNode<IAsyncDataTreeNode<TInput, T>>, TFilterData>, index: number, templateData: IDataTreeListTemplateData<TTemplateData>, height: number | undefined): void {
		this.renderer.renderCompressedElements(this.compressibleNodeMapperProvider().map(node) as ITreeNode<ICompressedTreeNode<T>, TFilterData>, index, templateData.templateData, height);
	}

	renderTwistie(element: IAsyncDataTreeNode<TInput, T>, twistieElement: HTMLElement): boolean {
		if (element.slow) {
			twistieElement.classList.add(...treeItemLoadingIcon.classNamesArray);
			return true;
		} else {
			twistieElement.classList.remove(...treeItemLoadingIcon.classNamesArray);
			return false;
		}
	}

	disposeElement(node: ITreeNode<IAsyncDataTreeNode<TInput, T>, TFilterData>, index: number, templateData: IDataTreeListTemplateData<TTemplateData>, height: number | undefined): void {
		if (this.renderer.disposeElement) {
			this.renderer.disposeElement(this.nodeMapper.map(node) as ITreeNode<T, TFilterData>, index, templateData.templateData, height);
		}
	}

	disposeCompressedElements(node: ITreeNode<ICompressedTreeNode<IAsyncDataTreeNode<TInput, T>>, TFilterData>, index: number, templateData: IDataTreeListTemplateData<TTemplateData>, height: number | undefined): void {
		if (this.renderer.disposeCompressedElements) {
			this.renderer.disposeCompressedElements(this.compressibleNodeMapperProvider().map(node) as ITreeNode<ICompressedTreeNode<T>, TFilterData>, index, templateData.templateData, height);
		}
	}

	disposeTemplate(templateData: IDataTreeListTemplateData<TTemplateData>): void {
		this.renderer.disposeTemplate(templateData.templateData);
	}

	dispose(): void {
		this.renderedNodes.clear();
		this.disposables = dispose(this.disposables);
	}
}

export interface ITreeCompressionDelegate<T> {
	isIncompressible(element: T): boolean;
}

function asCompressibleObjectTreeOptions<TInput, T, TFilterData>(options?: ICompressibleAsyncDataTreeOptions<T, TFilterData>): ICompressibleObjectTreeOptions<IAsyncDataTreeNode<TInput, T>, TFilterData> | undefined {
	const objectTreeOptions = options && asObjectTreeOptions(options);

	return objectTreeOptions && {
		...objectTreeOptions,
		keyboardNavigationLabelProvider: objectTreeOptions.keyboardNavigationLabelProvider && {
			...objectTreeOptions.keyboardNavigationLabelProvider,
			getCompressedNodeKeyboardNavigationLabel(els) {
				return options!.keyboardNavigationLabelProvider!.getCompressedNodeKeyboardNavigationLabel(els.map(e => e.element as T));
			}
		}
	};
}

export interface ICompressibleAsyncDataTreeOptions<T, TFilterData = void> extends IAsyncDataTreeOptions<T, TFilterData> {
	readonly compressionEnabled?: boolean;
	readonly keyboardNavigationLabelProvider?: ICompressibleKeyboardNavigationLabelProvider<T>;
}

export interface ICompressibleAsyncDataTreeOptionsUpdate extends IAsyncDataTreeOptionsUpdate {
	readonly compressionEnabled?: boolean;
}

~~~

**Result 3**

~~~
exit code 0, 0.3s
13:import { ITreeView, ITreeViewDescriptor, IViewsRegistry, Extensions, IViewDescriptorService, ITreeItem, TreeItemCollapsibleState, ITreeViewDataProvider, TreeViewItemHandleArg, ITreeItemLabel, ViewContainer, ViewContainerLocation, ResolvableTreeItem, ITreeViewDragAndDropController } from 'vs/workbench/common/views';
45:import { CollapseAllAction } from 'vs/base/browser/ui/tree/treeDefaults';
136:	collapsibleState = TreeItemCollapsibleState.Expanded;
150:	private readonly collapseAllContextKey: RawContextKey<boolean>;
151:	private readonly collapseAllContext: IContextKey<boolean>;
152:	private readonly collapseAllToggleContextKey: RawContextKey<boolean>;
153:	private readonly collapseAllToggleContext: IContextKey<boolean>;
154:	private readonly refreshContextKey: RawContextKey<boolean>;
155:	private readonly refreshContext: IContextKey<boolean>;
172:	private readonly _onDidCollapseItem: Emitter<ITreeItem> = this._register(new Emitter<ITreeItem>());
173:	readonly onDidCollapseItem: Event<ITreeItem> = this._onDidCollapseItem.event;
212:		this.collapseAllContextKey = new RawContextKey<boolean>(`treeView.${this.id}.enableCollapseAll`, false, localize('treeView.enableCollapseAll', "Whether the the tree view with id {0} enables collapse all.", this.id));
213:		this.collapseAllContext = this.collapseAllContextKey.bindTo(contextKeyService);
214:		this.collapseAllToggleContextKey = new RawContextKey<boolean>(`treeView.${this.id}.toggleCollapseAll`, false, localize('treeView.toggleCollapseAll', "Whether collapse all is toggled for the tree view with id {0}.", this.id));
215:		this.collapseAllToggleContext = this.collapseAllToggleContextKey.bindTo(contextKeyService);
216:		this.refreshContextKey = new RawContextKey<boolean>(`treeView.${this.id}.enableRefresh`, false, localize('treeView.enableRefresh', "Whether the tree view with id {0} enables refresh.", this.id));
217:		this.refreshContext = this.refreshContextKey.bindTo(contextKeyService);
219:		this._register(this.themeService.onDidFileIconThemeChange(() => this.doRefresh([this.root]) /** soft refresh **/));
220:		this._register(this.themeService.onDidColorThemeChange(() => this.doRefresh([this.root]) /** soft refresh **/));
223:				this.doRefresh([this.root]); /** soft refresh **/
295:			this.refresh();
354:	get showCollapseAllAction(): boolean {
355:		return !!this.collapseAllContext.get();
358:	set showCollapseAllAction(showCollapseAllAction: boolean) {
359:		this.collapseAllContext.set(showCollapseAllAction);
363:		return !!this.refreshContext.get();
367:		this.refreshContext.set(showRefreshAction);
375:					id: `workbench.actions.treeView.${that.id}.refresh`,
376:					title: localize('refresh', "Refresh"),
379:						when: ContextKeyExpr.and(ContextKeyEqualsExpr.create('view', that.id), that.refreshContextKey),
383:					icon: Codicon.refresh
387:				return that.refresh();
393:					id: `workbench.actions.treeView.${that.id}.collapseAll`,
394:					title: localize('collapseAll', "Collapse All"),
397:						when: ContextKeyExpr.and(ContextKeyEqualsExpr.create('view', that.id), that.collapseAllContextKey),
401:					precondition: that.collapseAllToggleContextKey,
402:					icon: Codicon.collapseAll
407:					return new CollapseAllAction<ITreeItem, ITreeItem, FuzzyScore>(that.tree, true).run();
511:			expandOnlyOnTwistieClick: (e: ITreeItem) => !!e.command,
512:			collapseByDefault: (e: ITreeItem): boolean => {
513:				return e.collapsibleState !== TreeItemCollapsibleState.Expanded;
529:		this._register(this.tree.onDidChangeCollapseState(e => {
535:			if (e.node.collapsed) {
536:				this._onDidCollapseItem.fire(element);
670:	async refresh(elements?: ITreeItem[]): Promise<void> {
672:			if (this.refreshing) {
677:				// remove all waiting elements to refresh if root is asked to refresh
702:	async expand(itemOrItems: ITreeItem | ITreeItem[]): Promise<void> {
707:				return tree.expand(element, false);
731:	private refreshing: boolean = false;
735:			this.refreshing = true;
737:			this.refreshing = false;
743:			this.updateCollapseAllToggle();
747:	private updateCollapseAllToggle() {
748:		if (this.showCollapseAllAction) {
749:			this.collapseAllToggleContext.set(!!this.root.children && (this.root.children.length > 0) &&
750:				this.root.children.some(value => value.collapsibleState !== TreeItemCollapsibleState.None));
756:		// Hide tree container only when there is a message and tree is empty and not refreshing
757:		if (this._messageValue && isTreeEmpty && !this.refreshing) {
793:		return !!this.treeView.dataProvider && (element.collapsibleState !== TreeItemCollapsibleState.None);
1020:		return node.collapsibleState === TreeItemCollapsibleState.Collapsed || node.collapsibleState === TreeItemCollapsibleState.Expanded ? FileKind.FOLDER : FileKind.FILE;
1046:		if (treeItem.collapsibleState !== TreeItemCollapsibleState.None) {
1056:				return !!parent.children && parent.children.some(c => c.collapsibleState !== TreeItemCollapsibleState.None && !this.hasIcon(c));
1058:			return !!parent.children && parent.children.every(c => c.collapsibleState === TreeItemCollapsibleState.None || !this.hasIcon(c));
1071:			const isFolder = node.themeIcon ? node.themeIcon.id === FolderThemeIcon.id : node.collapsibleState !== TreeItemCollapsibleState.None;
12:    "test": "mocha",
13:    "test-browser": "node test/unit/browser/index.js",
16:    "compile": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile",
17:    "watch": "npm-run-all -lp watch-client watch-extensions",
18:    "watchd": "deemon yarn watch",
19:    "watch-webd": "deemon yarn watch-web",
24:    "watch-client": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-client",
25:    "watch-clientd": "deemon yarn watch-client",
27:    "watch-extensions": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-extensions watch-extension-media",
28:    "watch-extensionsd": "deemon yarn watch-extensions",
30:    "mocha": "mocha test/unit/node/all.js --delay",
46:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
47:    "watch-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-web",
50:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
51:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",
104:    "@types/mocha": "^8.2.0",
174:    "mocha": "^8.2.1",
175:    "mocha-junit-reporter": "^2.0.0",
176:    "mocha-multi-reporters": "^1.5.1",
README.md
assert.js
browser
coverage.js
electron
fullJsonStreamReporter.js
node

~~~

#### 4. view

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "start": 430,
 "end": 600
}
~~~

**Result 4**

~~~
src/vs/base/browser/ui/tree/asyncDataTree.ts, lines 430-600 of 1306
430			return this.tree.scrollTop;
431		}
432
433		set scrollTop(scrollTop: number) {
434			this.tree.scrollTop = scrollTop;
435		}
436
437		get scrollLeft(): number {
438			return this.tree.scrollLeft;
439		}
440
441		set scrollLeft(scrollLeft: number) {
442			this.tree.scrollLeft = scrollLeft;
443		}
444
445		get scrollHeight(): number {
446			return this.tree.scrollHeight;
447		}
448
449		get renderHeight(): number {
450			return this.tree.renderHeight;
451		}
452
453		get lastVisibleElement(): T {
454			return this.tree.lastVisibleElement!.element as T;
455		}
456
457		get ariaLabel(): string {
458			return this.tree.ariaLabel;
459		}
460
461		set ariaLabel(value: string) {
462			this.tree.ariaLabel = value;
463		}
464
465		domFocus(): void {
466			this.tree.domFocus();
467		}
468
469		layout(height?: number, width?: number): void {
470			this.tree.layout(height, width);
471		}
472
473		style(styles: IListStyles): void {
474			this.tree.style(styles);
475		}
476
477		// Model
478
479		getInput(): TInput | undefined {
480			return this.root.element as TInput;
481		}
482
483		async setInput(input: TInput, viewState?: IAsyncDataTreeViewState): Promise<void> {
484			this.refreshPromises.forEach(promise => promise.cancel());
485			this.refreshPromises.clear();
486
487			this.root.element = input!;
488
489			const viewStateContext = viewState && { viewState, focus: [], selection: [] } as IAsyncDataTreeViewStateContext<TInput, T>;
490
491			await this._updateChildren(input, true, false, viewStateContext);
492
493			if (viewStateContext) {
494				this.tree.setFocus(viewStateContext.focus);
495				this.tree.setSelection(viewStateContext.selection);
496			}
497
498			if (viewState && typeof viewState.scrollTop === 'number') {
499				this.scrollTop = viewState.scrollTop;
500			}
501		}
502
503		async updateChildren(element: TInput | T = this.root.element, recursive = true, rerender = false, options?: IAsyncDataTreeUpdateChildrenOptions<T>): Promise<void> {
504			await this._updateChildren(element, recursive, rerender, undefined, options);
505		}
506
507		private async _updateChildren(element: TInput | T = this.root.element, recursive = true, rerender = false, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>, options?: IAsyncDataTreeUpdateChildrenOptions<T>): Promise<void> {
508			if (typeof this.root.element === 'undefined') {
509				throw new TreeError(this.user, 'Tree input not set');
510			}
511
512			if (this.root.refreshPromise) {
513				await this.root.refreshPromise;
514				await Event.toPromise(this._onDidRender.event);
515			}
516
517			const node = this.getDataNode(element);
518			await this.refreshAndRenderNode(node, recursive, viewStateContext, options);
519
520			if (rerender) {
521				try {
522					this.tree.rerender(node);
523				} catch {
524					// missing nodes are fine, this could've resulted from
525					// parallel refresh calls, removing `node` altogether
526				}
527			}
528		}
529
530		resort(element: TInput | T = this.root.element, recursive = true): void {
531			this.tree.resort(this.getDataNode(element), recursive);
532		}
533
534		hasNode(element: TInput | T): boolean {
535			return element === this.root.element || this.nodes.has(element as T);
536		}
537
538		// View
539
540		rerender(element?: T): void {
541			if (element === undefined || element === this.root.element) {
542				this.tree.rerender();
543				return;
544			}
545
546			const node = this.getDataNode(element);
547			this.tree.rerender(node);
548		}
549
550		updateWidth(element: T): void {
551			const node = this.getDataNode(element);
552			this.tree.updateWidth(node);
553		}
554
555		// Tree
556
557		getNode(element: TInput | T = this.root.element): ITreeNode<TInput | T, TFilterData> {
558			const dataNode = this.getDataNode(element);
559			const node = this.tree.getNode(dataNode === this.root ? null : dataNode);
560			return this.nodeMapper.map(node);
561		}
562
563		collapse(element: T, recursive: boolean = false): boolean {
564			const node = this.getDataNode(element);
565			return this.tree.collapse(node === this.root ? null : node, recursive);
566		}
567
568		async expand(element: T, recursive: boolean = false): Promise<boolean> {
569			if (typeof this.root.element === 'undefined') {
570				throw new TreeError(this.user, 'Tree input not set');
571			}
572
573			if (this.root.refreshPromise) {
574				await this.root.refreshPromise;
575				await Event.toPromise(this._onDidRender.event);
576			}
577
578			const node = this.getDataNode(element);
579
580			if (this.tree.hasElement(node) && !this.tree.isCollapsible(node)) {
581				return false;
582			}
583
584			if (node.refreshPromise) {
585				await this.root.refreshPromise;
586				await Event.toPromise(this._onDidRender.event);
587			}
588
589			if (node !== this.root && !node.refreshPromise && !this.tree.isCollapsed(node)) {
590				return false;
591			}
592
593			const result = this.tree.expand(node === this.root ? null : node, recursive);
594
595			if (node.refreshPromise) {
596				await this.root.refreshPromise;
597				await Event.toPromise(this._onDidRender.event);
598			}
599
600			return result;
~~~

#### 5. view

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "start": 630,
 "end": 915
}
~~~

**Result 5**

~~~
src/vs/base/browser/ui/tree/asyncDataTree.ts, lines 630-915 of 1306
630
631		setAnchor(element: T | undefined): void {
632			this.tree.setAnchor(typeof element === 'undefined' ? undefined : this.getDataNode(element));
633		}
634
635		getAnchor(): T | undefined {
636			const node = this.tree.getAnchor();
637			return node?.element as T;
638		}
639
640		setSelection(elements: T[], browserEvent?: UIEvent): void {
641			const nodes = elements.map(e => this.getDataNode(e));
642			this.tree.setSelection(nodes, browserEvent);
643		}
644
645		getSelection(): T[] {
646			const nodes = this.tree.getSelection();
647			return nodes.map(n => n!.element as T);
648		}
649
650		setFocus(elements: T[], browserEvent?: UIEvent): void {
651			const nodes = elements.map(e => this.getDataNode(e));
652			this.tree.setFocus(nodes, browserEvent);
653		}
654
655		focusNext(n = 1, loop = false, browserEvent?: UIEvent): void {
656			this.tree.focusNext(n, loop, browserEvent);
657		}
658
659		focusPrevious(n = 1, loop = false, browserEvent?: UIEvent): void {
660			this.tree.focusPrevious(n, loop, browserEvent);
661		}
662
663		focusNextPage(browserEvent?: UIEvent): Promise<void> {
664			return this.tree.focusNextPage(browserEvent);
665		}
666
667		focusPreviousPage(browserEvent?: UIEvent): Promise<void> {
668			return this.tree.focusPreviousPage(browserEvent);
669		}
670
671		focusLast(browserEvent?: UIEvent): void {
672			this.tree.focusLast(browserEvent);
673		}
674
675		focusFirst(browserEvent?: UIEvent): void {
676			this.tree.focusFirst(browserEvent);
677		}
678
679		getFocus(): T[] {
680			const nodes = this.tree.getFocus();
681			return nodes.map(n => n!.element as T);
682		}
683
684		reveal(element: T, relativeTop?: number): void {
685			this.tree.reveal(this.getDataNode(element), relativeTop);
686		}
687
688		getRelativeTop(element: T): number | null {
689			return this.tree.getRelativeTop(this.getDataNode(element));
690		}
691
692		// Tree navigation
693
694		getParentElement(element: T): TInput | T {
695			const node = this.tree.getParentElement(this.getDataNode(element));
696			return (node && node.element)!;
697		}
698
699		getFirstElementChild(element: TInput | T = this.root.element): TInput | T | undefined {
700			const dataNode = this.getDataNode(element);
701			const node = this.tree.getFirstElementChild(dataNode === this.root ? null : dataNode);
702			return (node && node.element)!;
703		}
704
705		// Implementation
706
707		private getDataNode(element: TInput | T): IAsyncDataTreeNode<TInput, T> {
708			const node: IAsyncDataTreeNode<TInput, T> | undefined = this.nodes.get((element === this.root.element ? null : element) as T);
709
710			if (!node) {
711				throw new TreeError(this.user, `Data tree node not found: ${element}`);
712			}
713
714			return node;
715		}
716
717		private async refreshAndRenderNode(node: IAsyncDataTreeNode<TInput, T>, recursive: boolean, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>, options?: IAsyncDataTreeUpdateChildrenOptions<T>): Promise<void> {
718			await this.refreshNode(node, recursive, viewStateContext);
719			this.render(node, viewStateContext, options);
720		}
721
722		private async refreshNode(node: IAsyncDataTreeNode<TInput, T>, recursive: boolean, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>): Promise<void> {
723			let result: Promise<void> | undefined;
724
725			this.subTreeRefreshPromises.forEach((refreshPromise, refreshNode) => {
726				if (!result && intersects(refreshNode, node)) {
727					result = refreshPromise.then(() => this.refreshNode(node, recursive, viewStateContext));
728				}
729			});
730
731			if (result) {
732				return result;
733			}
734
735			return this.doRefreshSubTree(node, recursive, viewStateContext);
736		}
737
738		private async doRefreshSubTree(node: IAsyncDataTreeNode<TInput, T>, recursive: boolean, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>): Promise<void> {
739			let done: () => void;
740			node.refreshPromise = new Promise(c => done = c);
741			this.subTreeRefreshPromises.set(node, node.refreshPromise);
742
743			node.refreshPromise.finally(() => {
744				node.refreshPromise = undefined;
745				this.subTreeRefreshPromises.delete(node);
746			});
747
748			try {
749				const childrenToRefresh = await this.doRefreshNode(node, recursive, viewStateContext);
750				node.stale = false;
751
752				await Promises.settled(childrenToRefresh.map(child => this.doRefreshSubTree(child, recursive, viewStateContext)));
753			} finally {
754				done!();
755			}
756		}
757
758		private async doRefreshNode(node: IAsyncDataTreeNode<TInput, T>, recursive: boolean, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>): Promise<IAsyncDataTreeNode<TInput, T>[]> {
759			node.hasChildren = !!this.dataSource.hasChildren(node.element!);
760
761			let childrenPromise: Promise<Iterable<T>>;
762
763			if (!node.hasChildren) {
764				childrenPromise = Promise.resolve(Iterable.empty());
765			} else {
766				const slowTimeout = timeout(800);
767
768				slowTimeout.then(() => {
769					node.slow = true;
770					this._onDidChangeNodeSlowState.fire(node);
771				}, _ => null);
772
773				childrenPromise = this.doGetChildren(node)
774					.finally(() => slowTimeout.cancel());
775			}
776
777			try {
778				const children = await childrenPromise;
779				return this.setChildren(node, children, recursive, viewStateContext);
780			} catch (err) {
781				if (node !== this.root && this.tree.hasElement(node)) {
782					this.tree.collapse(node);
783				}
784
785				if (isPromiseCanceledError(err)) {
786					return [];
787				}
788
789				throw err;
790			} finally {
791				if (node.slow) {
792					node.slow = false;
793					this._onDidChangeNodeSlowState.fire(node);
794				}
795			}
796		}
797
798		private doGetChildren(node: IAsyncDataTreeNode<TInput, T>): Promise<Iterable<T>> {
799			let result = this.refreshPromises.get(node);
800
801			if (result) {
802				return result;
803			}
804
805			result = createCancelablePromise(async () => {
806				const children = await this.dataSource.getChildren(node.element!);
807				return this.processChildren(children);
808			});
809
810			this.refreshPromises.set(node, result);
811
812			return result.finally(() => { this.refreshPromises.delete(node); });
813		}
814
815		private _onDidChangeCollapseState({ node, deep }: ICollapseStateChangeEvent<IAsyncDataTreeNode<TInput, T> | null, any>): void {
816			if (node.element === null) {
817				return;
818			}
819
820			if (!node.collapsed && node.element.stale) {
821				if (deep) {
822					this.collapse(node.element.element as T);
823				} else {
824					this.refreshAndRenderNode(node.element, false)
825						.catch(onUnexpectedError);
826				}
827			}
828		}
829
830		private setChildren(node: IAsyncDataTreeNode<TInput, T>, childrenElementsIterable: Iterable<T>, recursive: boolean, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>): IAsyncDataTreeNode<TInput, T>[] {
831			const childrenElements = [...childrenElementsIterable];
832
833			// perf: if the node was and still is a leaf, avoid all this hassle
834			if (node.children.length === 0 && childrenElements.length === 0) {
835				return [];
836			}
837
838			const nodesToForget = new Map<T, IAsyncDataTreeNode<TInput, T>>();
839			const childrenTreeNodesById = new Map<string, { node: IAsyncDataTreeNode<TInput, T>, collapsed: boolean }>();
840
841			for (const child of node.children) {
842				nodesToForget.set(child.element as T, child);
843
844				if (this.identityProvider) {
845					const collapsed = this.tree.isCollapsed(child);
846					childrenTreeNodesById.set(child.id!, { node: child, collapsed });
847				}
848			}
849
850			const childrenToRefresh: IAsyncDataTreeNode<TInput, T>[] = [];
851
852			const children = childrenElements.map<IAsyncDataTreeNode<TInput, T>>(element => {
853				const hasChildren = !!this.dataSource.hasChildren(element);
854
855				if (!this.identityProvider) {
856					const asyncDataTreeNode = createAsyncDataTreeNode({ element, parent: node, hasChildren });
857
858					if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
859						asyncDataTreeNode.collapsedByDefault = false;
860						childrenToRefresh.push(asyncDataTreeNode);
861					}
862
863					return asyncDataTreeNode;
864				}
865
866				const id = this.identityProvider.getId(element).toString();
867				const result = childrenTreeNodesById.get(id);
868
869				if (result) {
870					const asyncDataTreeNode = result.node;
871
872					nodesToForget.delete(asyncDataTreeNode.element as T);
873					this.nodes.delete(asyncDataTreeNode.element as T);
874					this.nodes.set(element, asyncDataTreeNode);
875
876					asyncDataTreeNode.element = element;
877					asyncDataTreeNode.hasChildren = hasChildren;
878
879					if (recursive) {
880						if (result.collapsed) {
881							asyncDataTreeNode.children.forEach(node => dfs(node, node => this.nodes.delete(node.element as T)));
882							asyncDataTreeNode.children.splice(0, asyncDataTreeNode.children.length);
883							asyncDataTreeNode.stale = true;
884						} else {
885							childrenToRefresh.push(asyncDataTreeNode);
886						}
887					} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
888						asyncDataTreeNode.collapsedByDefault = false;
889						childrenToRefresh.push(asyncDataTreeNode);
890					}
891
892					return asyncDataTreeNode;
893				}
894
895				const childAsyncDataTreeNode = createAsyncDataTreeNode({ element, parent: node, id, hasChildren });
896
897				if (viewStateContext && viewStateContext.viewState.focus && viewStateContext.viewState.focus.indexOf(id) > -1) {
898					viewStateContext.focus.push(childAsyncDataTreeNode);
899				}
900
901				if (viewStateContext && viewStateContext.viewState.selection && viewStateContext.viewState.selection.indexOf(id) > -1) {
902					viewStateContext.selection.push(childAsyncDataTreeNode);
903				}
904
905				if (viewStateContext && viewStateContext.viewState.expanded && viewStateContext.viewState.expanded.indexOf(id) > -1) {
906					childrenToRefresh.push(childAsyncDataTreeNode);
907				} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
908					childAsyncDataTreeNode.collapsedByDefault = false;
909					childrenToRefresh.push(childAsyncDataTreeNode);
910				}
911
912				return childAsyncDataTreeNode;
913			});
914
915			for (const node of nodesToForget.values()) {
~~~

#### 6. view

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "start": 1130,
 "end": 1330
}
~~~

**Result 6**

~~~
src/vs/base/browser/ui/tree/asyncDataTree.ts, lines 1130-1306 of 1306
1130	}
1131
1132	export class CompressibleAsyncDataTree<TInput, T, TFilterData = void> extends AsyncDataTree<TInput, T, TFilterData> {
1133
1134		protected override readonly tree!: CompressibleObjectTree<IAsyncDataTreeNode<TInput, T>, TFilterData>;
1135		protected readonly compressibleNodeMapper: CompressibleAsyncDataTreeNodeMapper<TInput, T, TFilterData> = new WeakMapper(node => new CompressibleAsyncDataTreeNodeWrapper(node));
1136		private filter?: ITreeFilter<T, TFilterData>;
1137
1138		constructor(
1139			user: string,
1140			container: HTMLElement,
1141			virtualDelegate: IListVirtualDelegate<T>,
1142			private compressionDelegate: ITreeCompressionDelegate<T>,
1143			renderers: ICompressibleTreeRenderer<T, TFilterData, any>[],
1144			dataSource: IAsyncDataSource<TInput, T>,
1145			options: ICompressibleAsyncDataTreeOptions<T, TFilterData> = {}
1146		) {
1147			super(user, container, virtualDelegate, renderers, dataSource, options);
1148			this.filter = options.filter;
1149		}
1150
1151		protected override createTree(
1152			user: string,
1153			container: HTMLElement,
1154			delegate: IListVirtualDelegate<T>,
1155			renderers: ICompressibleTreeRenderer<T, TFilterData, any>[],
1156			options: ICompressibleAsyncDataTreeOptions<T, TFilterData>
1157		): ObjectTree<IAsyncDataTreeNode<TInput, T>, TFilterData> {
1158			const objectTreeDelegate = new ComposedTreeDelegate<TInput | T, IAsyncDataTreeNode<TInput, T>>(delegate);
1159			const objectTreeRenderers = renderers.map(r => new CompressibleAsyncDataTreeRenderer(r, this.nodeMapper, () => this.compressibleNodeMapper, this._onDidChangeNodeSlowState.event));
1160			const objectTreeOptions = asCompressibleObjectTreeOptions<TInput, T, TFilterData>(options) || {};
1161
1162			return new CompressibleObjectTree(user, container, objectTreeDelegate, objectTreeRenderers, objectTreeOptions);
1163		}
1164
1165		protected override asTreeElement(node: IAsyncDataTreeNode<TInput, T>, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>): ICompressedTreeElement<IAsyncDataTreeNode<TInput, T>> {
1166			return {
1167				incompressible: this.compressionDelegate.isIncompressible(node.element as T),
1168				...super.asTreeElement(node, viewStateContext)
1169			};
1170		}
1171
1172		override updateOptions(options: ICompressibleAsyncDataTreeOptionsUpdate = {}): void {
1173			this.tree.updateOptions(options);
1174		}
1175
1176		override getViewState(): IAsyncDataTreeViewState {
1177			if (!this.identityProvider) {
1178				throw new TreeError(this.user, 'Can\'t get tree view state without an identity provider');
1179			}
1180
1181			const getId = (element: T) => this.identityProvider!.getId(element).toString();
1182			const focus = this.getFocus().map(getId);
1183			const selection = this.getSelection().map(getId);
1184
1185			const expanded: string[] = [];
1186			const root = this.tree.getCompressedTreeNode();
1187			const queue = [root];
1188
1189			while (queue.length > 0) {
1190				const node = queue.shift()!;
1191
1192				if (node !== root && node.collapsible && !node.collapsed) {
1193					for (const asyncNode of node.element!.elements) {
1194						expanded.push(getId(asyncNode.element as T));
1195					}
1196				}
1197
1198				queue.push(...node.children);
1199			}
1200
1201			return { focus, selection, expanded, scrollTop: this.scrollTop };
1202		}
1203
1204		protected override render(node: IAsyncDataTreeNode<TInput, T>, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>): void {
1205			if (!this.identityProvider) {
1206				return super.render(node, viewStateContext);
1207			}
1208
1209			// Preserve traits across compressions. Hacky but does the trick.
1210			// This is hard to fix properly since it requires rewriting the traits
1211			// across trees and lists. Let's just keep it this way for now.
1212			const getId = (element: T) => this.identityProvider!.getId(element).toString();
1213			const getUncompressedIds = (nodes: IAsyncDataTreeNode<TInput, T>[]): Set<string> => {
1214				const result = new Set<string>();
1215
1216				for (const node of nodes) {
1217					const compressedNode = this.tree.getCompressedTreeNode(node === this.root ? null : node);
1218
1219					if (!compressedNode.element) {
1220						continue;
1221					}
1222
1223					for (const node of compressedNode.element.elements) {
1224						result.add(getId(node.element as T));
1225					}
1226				}
1227
1228				return result;
1229			};
1230
1231			const oldSelection = getUncompressedIds(this.tree.getSelection() as IAsyncDataTreeNode<TInput, T>[]);
1232			const oldFocus = getUncompressedIds(this.tree.getFocus() as IAsyncDataTreeNode<TInput, T>[]);
1233
1234			super.render(node, viewStateContext);
1235
1236			const selection = this.getSelection();
1237			let didChangeSelection = false;
1238
1239			const focus = this.getFocus();
1240			let didChangeFocus = false;
1241
1242			const visit = (node: ITreeNode<ICompressedTreeNode<IAsyncDataTreeNode<TInput, T>> | null, TFilterData>) => {
1243				const compressedNode = node.element;
1244
1245				if (compressedNode) {
1246					for (let i = 0; i < compressedNode.elements.length; i++) {
1247						const id = getId(compressedNode.elements[i].element as T);
1248						const element = compressedNode.elements[compressedNode.elements.length - 1].element as T;
1249
1250						// github.com/microsoft/vscode/issues/85938
1251						if (oldSelection.has(id) && selection.indexOf(element) === -1) {
1252							selection.push(element);
1253							didChangeSelection = true;
1254						}
1255
1256						if (oldFocus.has(id) && focus.indexOf(element) === -1) {
1257							focus.push(element);
1258							didChangeFocus = true;
1259						}
1260					}
1261				}
1262
1263				node.children.forEach(visit);
1264			};
1265
1266			visit(this.tree.getCompressedTreeNode(node === this.root ? null : node));
1267
1268			if (didChangeSelection) {
1269				this.setSelection(selection);
1270			}
1271
1272			if (didChangeFocus) {
1273				this.setFocus(focus);
1274			}
1275		}
1276
1277		// For compressed async data trees, `TreeVisibility.Recurse` doesn't currently work
1278		// and we have to filter everything beforehand
1279		// Related to #85193 and #85835
1280		protected override processChildren(children: Iterable<T>): Iterable<T> {
1281			if (this.filter) {
1282				children = Iterable.filter(children, e => {
1283					const result = this.filter!.filter(e, TreeVisibility.Visible);
1284					const visibility = getVisibility(result);
1285
1286					if (visibility === TreeVisibility.Recurse) {
1287						throw new Error('Recursive tree visibility not supported in async data compressed trees');
1288					}
1289
1290					return visibility === TreeVisibility.Visible;
1291				});
1292			}
1293
1294			return super.processChildren(children);
1295		}
1296	}
1297
1298	function getVisibility<TFilterData>(filterResult: TreeFilterResult<TFilterData>): TreeVisibility {
1299		if (typeof filterResult === 'boolean') {
1300			return filterResult ? TreeVisibility.Visible : TreeVisibility.Hidden;
1301		} else if (isFilterResult(filterResult)) {
1302			return getVisibleState(filterResult.visibility);
1303		} else {
1304			return getVisibleState(filterResult);
1305		}
1306	}
~~~

#### 7. view

~~~
{
 "path": "src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts",
 "end": 480
}
~~~

**Result 7**

~~~
src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts, lines 1-438 of 438
1	/*---------------------------------------------------------------------------------------------
2	 *  Copyright (c) Microsoft Corporation. All rights reserved.
3	 *  Licensed under the MIT License. See License.txt in the project root for license information.
4	 *--------------------------------------------------------------------------------------------*/
5
6	import * as assert from 'assert';
7	import { ITreeNode, ITreeRenderer, IAsyncDataSource } from 'vs/base/browser/ui/tree/tree';
8	import { AsyncDataTree } from 'vs/base/browser/ui/tree/asyncDataTree';
9	import { IListVirtualDelegate, IIdentityProvider } from 'vs/base/browser/ui/list/list';
10	import { timeout } from 'vs/base/common/async';
11
12	interface Element {
13		id: string;
14		suffix?: string;
15		children?: Element[];
16	}
17
18	function find(element: Element, id: string): Element | undefined {
19		if (element.id === id) {
20			return element;
21		}
22
23		if (!element.children) {
24			return undefined;
25		}
26
27		for (const child of element.children) {
28			const result = find(child, id);
29
30			if (result) {
31				return result;
32			}
33		}
34
35		return undefined;
36	}
37
38	class Renderer implements ITreeRenderer<Element, void, HTMLElement> {
39		readonly templateId = 'default';
40		renderTemplate(container: HTMLElement): HTMLElement {
41			return container;
42		}
43		renderElement(element: ITreeNode<Element, void>, index: number, templateData: HTMLElement): void {
44			templateData.textContent = element.element.id + (element.element.suffix || '');
45		}
46		disposeTemplate(templateData: HTMLElement): void {
47			// noop
48		}
49	}
50
51	class IdentityProvider implements IIdentityProvider<Element> {
52		getId(element: Element) {
53			return element.id;
54		}
55	}
56
57	class VirtualDelegate implements IListVirtualDelegate<Element> {
58		getHeight() { return 20; }
59		getTemplateId(element: Element): string { return 'default'; }
60	}
61
62	class DataSource implements IAsyncDataSource<Element, Element> {
63		hasChildren(element: Element): boolean {
64			return !!element.children && element.children.length > 0;
65		}
66		getChildren(element: Element): Promise<Element[]> {
67			return Promise.resolve(element.children || []);
68		}
69	}
70
71	class Model {
72
73		constructor(readonly root: Element) { }
74
75		get(id: string): Element {
76			const result = find(this.root, id);
77
78			if (!result) {
79				throw new Error('element not found');
80			}
81
82			return result;
83		}
84	}
85
86	suite('AsyncDataTree', function () {
87
88		test('Collapse state should be preserved across refresh calls', async () => {
89			const container = document.createElement('div');
90
91			const model = new Model({
92				id: 'root',
93				children: [{
94					id: 'a'
95				}]
96			});
97
98			const tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], new DataSource(), { identityProvider: new IdentityProvider() });
99			tree.layout(200);
100			assert.strictEqual(container.querySelectorAll('.monaco-list-row').length, 0);
101
102			await tree.setInput(model.root);
103			assert.strictEqual(container.querySelectorAll('.monaco-list-row').length, 1);
104			let twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
105			assert(!twistie.classList.contains('collapsible'));
106			assert(!twistie.classList.contains('collapsed'));
107
108			model.get('a').children = [
109				{ id: 'aa' },
110				{ id: 'ab' },
111				{ id: 'ac' }
112			];
113
114			await tree.updateChildren(model.root);
115			assert.strictEqual(container.querySelectorAll('.monaco-list-row').length, 1);
116
117			await tree.expand(model.get('a'));
118			assert.strictEqual(container.querySelectorAll('.monaco-list-row').length, 4);
119
120			model.get('a').children = [];
121			await tree.updateChildren(model.root);
122			assert.strictEqual(container.querySelectorAll('.monaco-list-row').length, 1);
123		});
124
125		test('issue #68648', async () => {
126			const container = document.createElement('div');
127
128			const getChildrenCalls: string[] = [];
129			const dataSource = new class implements IAsyncDataSource<Element, Element> {
130				hasChildren(element: Element): boolean {
131					return !!element.children && element.children.length > 0;
132				}
133				getChildren(element: Element): Promise<Element[]> {
134					getChildrenCalls.push(element.id);
135					return Promise.resolve(element.children || []);
136				}
137			};
138
139			const model = new Model({
140				id: 'root',
141				children: [{
142					id: 'a'
143				}]
144			});
145
146			const tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], dataSource, { identityProvider: new IdentityProvider() });
147			tree.layout(200);
148
149			await tree.setInput(model.root);
150			assert.deepStrictEqual(getChildrenCalls, ['root']);
151
152			let twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
153			assert(!twistie.classList.contains('collapsible'));
154			assert(!twistie.classList.contains('collapsed'));
155			assert(tree.getNode().children[0].collapsed);
156
157			model.get('a').children = [{ id: 'aa' }, { id: 'ab' }, { id: 'ac' }];
158			await tree.updateChildren(model.root);
159
160			assert.deepStrictEqual(getChildrenCalls, ['root', 'root']);
161			twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
162			assert(twistie.classList.contains('collapsible'));
163			assert(twistie.classList.contains('collapsed'));
164			assert(tree.getNode().children[0].collapsed);
165
166			model.get('a').children = [];
167			await tree.updateChildren(model.root);
168
169			assert.deepStrictEqual(getChildrenCalls, ['root', 'root', 'root']);
170			twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
171			assert(!twistie.classList.contains('collapsible'));
172			assert(!twistie.classList.contains('collapsed'));
173			assert(tree.getNode().children[0].collapsed);
174
175			model.get('a').children = [{ id: 'aa' }, { id: 'ab' }, { id: 'ac' }];
176			await tree.updateChildren(model.root);
177
178			assert.deepStrictEqual(getChildrenCalls, ['root', 'root', 'root', 'root']);
179			twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
180			assert(twistie.classList.contains('collapsible'));
181			assert(twistie.classList.contains('collapsed'));
182			assert(tree.getNode().children[0].collapsed);
183		});
184
185		test('issue #67722 - once resolved, refreshed collapsed nodes should only get children when expanded', async () => {
186			const container = document.createElement('div');
187
188			const getChildrenCalls: string[] = [];
189			const dataSource = new class implements IAsyncDataSource<Element, Element> {
190				hasChildren(element: Element): boolean {
191					return !!element.children && element.children.length > 0;
192				}
193				getChildren(element: Element): Promise<Element[]> {
194					getChildrenCalls.push(element.id);
195					return Promise.resolve(element.children || []);
196				}
197			};
198
199			const model = new Model({
200				id: 'root',
201				children: [{
202					id: 'a', children: [{ id: 'aa' }, { id: 'ab' }, { id: 'ac' }]
203				}]
204			});
205
206			const tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], dataSource, { identityProvider: new IdentityProvider() });
207			tree.layout(200);
208
209			await tree.setInput(model.root);
210			assert(tree.getNode(model.get('a')).collapsed);
211			assert.deepStrictEqual(getChildrenCalls, ['root']);
212
213			await tree.expand(model.get('a'));
214			assert(!tree.getNode(model.get('a')).collapsed);
215			assert.deepStrictEqual(getChildrenCalls, ['root', 'a']);
216
217			tree.collapse(model.get('a'));
218			assert(tree.getNode(model.get('a')).collapsed);
219			assert.deepStrictEqual(getChildrenCalls, ['root', 'a']);
220
221			await tree.updateChildren();
222			assert(tree.getNode(model.get('a')).collapsed);
223			assert.deepStrictEqual(getChildrenCalls, ['root', 'a', 'root'], 'a should not be refreshed, since it\' collapsed');
224		});
225
226		test('resolved collapsed nodes which lose children should lose twistie as well', async () => {
227			const container = document.createElement('div');
228
229			const model = new Model({
230				id: 'root',
231				children: [{
232					id: 'a', children: [{ id: 'aa' }, { id: 'ab' }, { id: 'ac' }]
233				}]
234			});
235
236			const tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], new DataSource(), { identityProvider: new IdentityProvider() });
237			tree.layout(200);
238
239			await tree.setInput(model.root);
240			await tree.expand(model.get('a'));
241
242			let twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
243			assert(twistie.classList.contains('collapsible'));
244			assert(!twistie.classList.contains('collapsed'));
245			assert(!tree.getNode(model.get('a')).collapsed);
246
247			tree.collapse(model.get('a'));
248			model.get('a').children = [];
249			await tree.updateChildren(model.root);
250
251			twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
252			assert(!twistie.classList.contains('collapsible'));
253			assert(!twistie.classList.contains('collapsed'));
254			assert(tree.getNode(model.get('a')).collapsed);
255		});
256
257		test('support default collapse state per element', async () => {
258			const container = document.createElement('div');
259
260			const getChildrenCalls: string[] = [];
261			const dataSource = new class implements IAsyncDataSource<Element, Element> {
262				hasChildren(element: Element): boolean {
263					return !!element.children && element.children.length > 0;
264				}
265				getChildren(element: Element): Promise<Element[]> {
266					getChildrenCalls.push(element.id);
267					return Promise.resolve(element.children || []);
268				}
269			};
270
271			const model = new Model({
272				id: 'root',
273				children: [{
274					id: 'a', children: [{ id: 'aa' }, { id: 'ab' }, { id: 'ac' }]
275				}]
276			});
277
278			const tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], dataSource, {
279				collapseByDefault: el => el.id !== 'a'
280			});
281			tree.layout(200);
282
283			await tree.setInput(model.root);
284			assert(!tree.getNode(model.get('a')).collapsed);
285			assert.deepStrictEqual(getChildrenCalls, ['root', 'a']);
286		});
287
288		test('issue #80098 - concurrent refresh and expand', async () => {
289			const container = document.createElement('div');
290
291			const calls: Function[] = [];
292			const dataSource = new class implements IAsyncDataSource<Element, Element> {
293				hasChildren(element: Element): boolean {
294					return !!element.children && element.children.length > 0;
295				}
296				getChildren(element: Element): Promise<Element[]> {
297					return new Promise(c => calls.push(() => c(element.children || [])));
298				}
299			};
300
301			const model = new Model({
302				id: 'root',
303				children: [{
304					id: 'a', children: [{
305						id: 'aa'
306					}]
307				}]
308			});
309
310			const tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], dataSource, { identityProvider: new IdentityProvider() });
311			tree.layout(200);
312
313			const pSetInput = tree.setInput(model.root);
314			calls.pop()!(); // resolve getChildren(root)
315			await pSetInput;
316
317			const pUpdateChildrenA = tree.updateChildren(model.get('a'));
318			const pExpandA = tree.expand(model.get('a'));
319			assert.strictEqual(calls.length, 1, 'expand(a) still hasn\'t called getChildren(a)');
320
321			calls.pop()!();
322			assert.strictEqual(calls.length, 0, 'no pending getChildren calls');
323
324			await pUpdateChildrenA;
325			assert.strictEqual(calls.length, 0, 'expand(a) should not have forced a second refresh');
326
327			const result = await pExpandA;
328			assert.strictEqual(result, true, 'expand(a) should be done');
329		});
330
331		test('issue #80098 - first expand should call getChildren', async () => {
332			const container = document.createElement('div');
333
334			const calls: Function[] = [];
335			const dataSource = new class implements IAsyncDataSource<Element, Element> {
336				hasChildren(element: Element): boolean {
337					return !!element.children && element.children.length > 0;
338				}
339				getChildren(element: Element): Promise<Element[]> {
340					return new Promise(c => calls.push(() => c(element.children || [])));
341				}
342			};
343
344			const model = new Model({
345				id: 'root',
346				children: [{
347					id: 'a', children: [{
348						id: 'aa'
349					}]
350				}]
351			});
352
353			const tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], dataSource, { identityProvider: new IdentityProvider() });
354			tree.layout(200);
355
356			const pSetInput = tree.setInput(model.root);
357			calls.pop()!(); // resolve getChildren(root)
358			await pSetInput;
359
360			const pExpandA = tree.expand(model.get('a'));
361			assert.strictEqual(calls.length, 1, 'expand(a) should\'ve called getChildren(a)');
362
363			let race = await Promise.race([pExpandA.then(() => 'expand'), timeout(1).then(() => 'timeout')]);
364			assert.strictEqual(race, 'timeout', 'expand(a) should not be yet done');
365
366			calls.pop()!();
367			assert.strictEqual(calls.length, 0, 'no pending getChildren calls');
368
369			race = await Promise.race([pExpandA.then(() => 'expand'), timeout(1).then(() => 'timeout')]);
370			assert.strictEqual(race, 'expand', 'expand(a) should now be done');
371		});
372
373		test('issue #78388 - tree should react to hasChildren toggles', async () => {
374			const container = document.createElement('div');
375			const model = new Model({
376				id: 'root',
377				children: [{
378					id: 'a'
379				}]
380			});
381
382			const tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], new DataSource(), { identityProvider: new IdentityProvider() });
383			tree.layout(200);
384
385			await tree.setInput(model.root);
386			assert.strictEqual(container.querySelectorAll('.monaco-list-row').length, 1);
387
388			let twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
389			assert(!twistie.classList.contains('collapsible'));
390			assert(!twistie.classList.contains('collapsed'));
391
392			model.get('a').children = [{ id: 'aa' }];
393			await tree.updateChildren(model.get('a'), false);
394			assert.strictEqual(container.querySelectorAll('.monaco-list-row').length, 1);
395			twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
396			assert(twistie.classList.contains('collapsible'));
397			assert(twistie.classList.contains('collapsed'));
398
399			model.get('a').children = [];
400			await tree.updateChildren(model.get('a'), false);
401			assert.strictEqual(container.querySelectorAll('.monaco-list-row').length, 1);
402			twistie = container.querySelector('.monaco-list-row:first-child .monaco-tl-twistie') as HTMLElement;
403			assert(!twistie.classList.contains('collapsible'));
404			assert(!twistie.classList.contains('collapsed'));
405		});
406
407		test('issues #84569, #82629 - rerender', async () => {
408			const container = document.createElement('div');
409			const model = new Model({
410				id: 'root',
411				children: [{
412					id: 'a',
413					children: [{
414						id: 'b',
415						suffix: '1'
416					}]
417				}]
418			});
419
420			const tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], new DataSource(), { identityProvider: new IdentityProvider() });
421			tree.layout(200);
422
423			await tree.setInput(model.root);
424			await tree.expand(model.get('a'));
425			assert.deepStrictEqual(Array.from(container.querySelectorAll('.monaco-list-row')).map(e => e.textContent), ['a', 'b1']);
426
427			const a = model.get('a');
428			const b = model.get('b');
429			a.children?.splice(0, 1, { id: 'b', suffix: '2' });
430
431			await Promise.all([
432				tree.updateChildren(a, true, true),
433				tree.updateChildren(b, true, true)
434			]);
435
436			assert.deepStrictEqual(Array.from(container.querySelectorAll('.monaco-list-row')).map(e => e.textContent), ['a', 'b2']);
437		});
438	});
~~~

#### 8. view

~~~
{
 "path": "src/vs/base/browser/ui/tree/indexTreeModel.ts",
 "start": 30,
 "end": 640
}
~~~

**Result 8**

~~~
src/vs/base/browser/ui/tree/indexTreeModel.ts, lines 30-640 of 789
30	}
31
32	export function getVisibleState(visibility: boolean | TreeVisibility): TreeVisibility {
33		switch (visibility) {
34			case true: return TreeVisibility.Visible;
35			case false: return TreeVisibility.Hidden;
36			default: return visibility;
37		}
38	}
39
40	export interface IIndexTreeModelOptions<T, TFilterData> {
41		readonly collapseByDefault?: boolean; // defaults to false
42		readonly filter?: ITreeFilter<T, TFilterData>;
43		readonly autoExpandSingleChildren?: boolean;
44	}
45
46	export interface IIndexTreeModelSpliceOptions<T, TFilterData> {
47		/**
48		 * If set, child updates will recurse the given number of levels even if
49		 * items in the splice operation are unchanged. `Infinity` is a valid value.
50		 */
51		readonly diffDepth?: number;
52
53		/**
54		 * Identity provider used to optimize splice() calls in the IndexTree. If
55		 * this is not present, optimized splicing is not enabled.
56		 *
57		 * Warning: if this is present, calls to `setChildren()` will not replace
58		 * or update nodes if their identity is the same, even if the elements are
59		 * different. For this, you should call `rerender()`.
60		 */
61		readonly diffIdentityProvider?: IIdentityProvider<T>;
62
63		/**
64		 * Callback for when a node is created.
65		 */
66		onDidCreateNode?: (node: ITreeNode<T, TFilterData>) => void;
67
68		/**
69		 * Callback for when a node is deleted.
70		 */
71		onDidDeleteNode?: (node: ITreeNode<T, TFilterData>) => void
72	}
73
74	interface CollapsibleStateUpdate {
75		readonly collapsible: boolean;
76	}
77
78	interface CollapsedStateUpdate {
79		readonly collapsed: boolean;
80		readonly recursive: boolean;
81	}
82
83	type CollapseStateUpdate = CollapsibleStateUpdate | CollapsedStateUpdate;
84
85	function isCollapsibleStateUpdate(update: CollapseStateUpdate): update is CollapsibleStateUpdate {
86		return typeof (update as any).collapsible === 'boolean';
87	}
88
89	export interface IList<T> extends ISpliceable<T> {
90		updateElementHeight(index: number, height: number): void;
91	}
92
93	export class IndexTreeModel<T extends Exclude<any, undefined>, TFilterData = void> implements ITreeModel<T, TFilterData, number[]> {
94
95		readonly rootRef = [];
96
97		private root: IIndexTreeNode<T, TFilterData>;
98		private eventBufferer = new EventBufferer();
99
100		private readonly _onDidChangeCollapseState = new Emitter<ICollapseStateChangeEvent<T, TFilterData>>();
101		readonly onDidChangeCollapseState: Event<ICollapseStateChangeEvent<T, TFilterData>> = this.eventBufferer.wrapEvent(this._onDidChangeCollapseState.event);
102
103		private readonly _onDidChangeRenderNodeCount = new Emitter<ITreeNode<T, TFilterData>>();
104		readonly onDidChangeRenderNodeCount: Event<ITreeNode<T, TFilterData>> = this.eventBufferer.wrapEvent(this._onDidChangeRenderNodeCount.event);
105
106		private collapseByDefault: boolean;
107		private filter?: ITreeFilter<T, TFilterData>;
108		private autoExpandSingleChildren: boolean;
109
110		private readonly _onDidSplice = new Emitter<ITreeModelSpliceEvent<T, TFilterData>>();
111		readonly onDidSplice = this._onDidSplice.event;
112
113		constructor(
114			private user: string,
115			private list: IList<ITreeNode<T, TFilterData>>,
116			rootElement: T,
117			options: IIndexTreeModelOptions<T, TFilterData> = {}
118		) {
119			this.collapseByDefault = typeof options.collapseByDefault === 'undefined' ? false : options.collapseByDefault;
120			this.filter = options.filter;
121			this.autoExpandSingleChildren = typeof options.autoExpandSingleChildren === 'undefined' ? false : options.autoExpandSingleChildren;
122
123			this.root = {
124				parent: undefined,
125				element: rootElement,
126				children: [],
127				depth: 0,
128				visibleChildrenCount: 0,
129				visibleChildIndex: -1,
130				collapsible: false,
131				collapsed: false,
132				renderNodeCount: 0,
133				visibility: TreeVisibility.Visible,
134				visible: true,
135				filterData: undefined
136			};
137		}
138
139		splice(
140			location: number[],
141			deleteCount: number,
142			toInsert: Iterable<ITreeElement<T>> = Iterable.empty(),
143			options: IIndexTreeModelSpliceOptions<T, TFilterData> = {},
144		): void {
145			if (location.length === 0) {
146				throw new TreeError(this.user, 'Invalid tree location');
147			}
148
149			if (options.diffIdentityProvider) {
150				this.spliceSmart(options.diffIdentityProvider, location, deleteCount, toInsert, options);
151			} else {
152				this.spliceSimple(location, deleteCount, toInsert, options);
153			}
154		}
155
156		private spliceSmart(
157			identity: IIdentityProvider<T>,
158			location: number[],
159			deleteCount: number,
160			toInsertIterable: Iterable<ITreeElement<T>> = Iterable.empty(),
161			options: IIndexTreeModelSpliceOptions<T, TFilterData>,
162			recurseLevels = options.diffDepth ?? 0,
163		) {
164			const { parentNode } = this.getParentNodeWithListIndex(location);
165			const toInsert = [...toInsertIterable];
166			const index = location[location.length - 1];
167			const diff = new LcsDiff(
168				{ getElements: () => parentNode.children.map(e => identity.getId(e.element).toString()) },
169				{
170					getElements: () => [
171						...parentNode.children.slice(0, index),
172						...toInsert,
173						...parentNode.children.slice(index + deleteCount),
174					].map(e => identity.getId(e.element).toString())
175				},
176			).ComputeDiff(false);
177
178			// if we were given a 'best effort' diff, use default behavior
179			if (diff.quitEarly) {
180				return this.spliceSimple(location, deleteCount, toInsert, options);
181			}
182
183			const locationPrefix = location.slice(0, -1);
184			const recurseSplice = (fromOriginal: number, fromModified: number, count: number) => {
185				if (recurseLevels > 0) {
186					for (let i = 0; i < count; i++) {
187						fromOriginal--;
188						fromModified--;
189						this.spliceSmart(
190							identity,
191							[...locationPrefix, fromOriginal, 0],
192							Number.MAX_SAFE_INTEGER,
193							toInsert[fromModified].children,
194							options,
195							recurseLevels - 1,
196						);
197					}
198				}
199			};
200
201			let lastStartO = Math.min(parentNode.children.length, index + deleteCount);
202			let lastStartM = toInsert.length;
203			for (const change of diff.changes.sort((a, b) => b.originalStart - a.originalStart)) {
204				recurseSplice(lastStartO, lastStartM, lastStartO - (change.originalStart + change.originalLength));
205				lastStartO = change.originalStart;
206				lastStartM = change.modifiedStart - index;
207
208				this.spliceSimple(
209					[...locationPrefix, lastStartO],
210					change.originalLength,
211					Iterable.slice(toInsert, lastStartM, lastStartM + change.modifiedLength),
212					options,
213				);
214			}
215
216			// at this point, startO === startM === count since any remaining prefix should match
217			recurseSplice(lastStartO, lastStartM, lastStartO);
218		}
219
220		private spliceSimple(
221			location: number[],
222			deleteCount: number,
223			toInsert: Iterable<ITreeElement<T>> = Iterable.empty(),
224			{ onDidCreateNode, onDidDeleteNode }: IIndexTreeModelSpliceOptions<T, TFilterData>,
225		) {
226			const { parentNode, listIndex, revealed, visible } = this.getParentNodeWithListIndex(location);
227			const treeListElementsToInsert: ITreeNode<T, TFilterData>[] = [];
228			const nodesToInsertIterator = Iterable.map(toInsert, el => this.createTreeNode(el, parentNode, parentNode.visible ? TreeVisibility.Visible : TreeVisibility.Hidden, revealed, treeListElementsToInsert, onDidCreateNode));
229
230			const lastIndex = location[location.length - 1];
231			const lastHadChildren = parentNode.children.length > 0;
232
233			// figure out what's the visible child start index right before the
234			// splice point
235			let visibleChildStartIndex = 0;
236
237			for (let i = lastIndex; i >= 0 && i < parentNode.children.length; i--) {
238				const child = parentNode.children[i];
239
240				if (child.visible) {
241					visibleChildStartIndex = child.visibleChildIndex;
242					break;
243				}
244			}
245
246			const nodesToInsert: IIndexTreeNode<T, TFilterData>[] = [];
247			let insertedVisibleChildrenCount = 0;
248			let renderNodeCount = 0;
249
250			for (const child of nodesToInsertIterator) {
251				nodesToInsert.push(child);
252				renderNodeCount += child.renderNodeCount;
253
254				if (child.visible) {
255					child.visibleChildIndex = visibleChildStartIndex + insertedVisibleChildrenCount++;
256				}
257			}
258
259			const deletedNodes = parentNode.children.splice(lastIndex, deleteCount, ...nodesToInsert);
260
261			// figure out what is the count of deleted visible children
262			let deletedVisibleChildrenCount = 0;
263
264			for (const child of deletedNodes) {
265				if (child.visible) {
266					deletedVisibleChildrenCount++;
267				}
268			}
269
270			// and adjust for all visible children after the splice point
271			if (deletedVisibleChildrenCount !== 0) {
272				for (let i = lastIndex + nodesToInsert.length; i < parentNode.children.length; i++) {
273					const child = parentNode.children[i];
274
275					if (child.visible) {
276						child.visibleChildIndex -= deletedVisibleChildrenCount;
277					}
278				}
279			}
280
281			// update parent's visible children count
282			parentNode.visibleChildrenCount += insertedVisibleChildrenCount - deletedVisibleChildrenCount;
283
284			if (revealed && visible) {
285				const visibleDeleteCount = deletedNodes.reduce((r, node) => r + (node.visible ? node.renderNodeCount : 0), 0);
286
287				this._updateAncestorsRenderNodeCount(parentNode, renderNodeCount - visibleDeleteCount);
288				this.list.splice(listIndex, visibleDeleteCount, treeListElementsToInsert);
289			}
290
291			if (deletedNodes.length > 0 && onDidDeleteNode) {
292				const visit = (node: ITreeNode<T, TFilterData>) => {
293					onDidDeleteNode(node);
294					node.children.forEach(visit);
295				};
296
297				deletedNodes.forEach(visit);
298			}
299
300			const currentlyHasChildren = parentNode.children.length > 0;
301			if (lastHadChildren !== currentlyHasChildren) {
302				this.setCollapsible(location.slice(0, -1), currentlyHasChildren);
303			}
304
305			this._onDidSplice.fire({ insertedNodes: nodesToInsert, deletedNodes });
306
307			let node: IIndexTreeNode<T, TFilterData> | undefined = parentNode;
308
309			while (node) {
310				if (node.visibility === TreeVisibility.Recurse) {
311					this.refilter();
312					break;
313				}
314
315				node = node.parent;
316			}
317		}
318
319		rerender(location: number[]): void {
320			if (location.length === 0) {
321				throw new TreeError(this.user, 'Invalid tree location');
322			}
323
324			const { node, listIndex, revealed } = this.getTreeNodeWithListIndex(location);
325
326			if (node.visible && revealed) {
327				this.list.splice(listIndex, 1, [node]);
328			}
329		}
330
331		updateElementHeight(location: number[], height: number): void {
332			if (location.length === 0) {
333				throw new TreeError(this.user, 'Invalid tree location');
334			}
335
336			const { listIndex } = this.getTreeNodeWithListIndex(location);
337			this.list.updateElementHeight(listIndex, height);
338		}
339
340		has(location: number[]): boolean {
341			return this.hasTreeNode(location);
342		}
343
344		getListIndex(location: number[]): number {
345			const { listIndex, visible, revealed } = this.getTreeNodeWithListIndex(location);
346			return visible && revealed ? listIndex : -1;
347		}
348
349		getListRenderCount(location: number[]): number {
350			return this.getTreeNode(location).renderNodeCount;
351		}
352
353		isCollapsible(location: number[]): boolean {
354			return this.getTreeNode(location).collapsible;
355		}
356
357		setCollapsible(location: number[], collapsible?: boolean): boolean {
358			const node = this.getTreeNode(location);
359
360			if (typeof collapsible === 'undefined') {
361				collapsible = !node.collapsible;
362			}
363
364			const update: CollapsibleStateUpdate = { collapsible };
365			return this.eventBufferer.bufferEvents(() => this._setCollapseState(location, update));
366		}
367
368		isCollapsed(location: number[]): boolean {
369			return this.getTreeNode(location).collapsed;
370		}
371
372		setCollapsed(location: number[], collapsed?: boolean, recursive?: boolean): boolean {
373			const node = this.getTreeNode(location);
374
375			if (typeof collapsed === 'undefined') {
376				collapsed = !node.collapsed;
377			}
378
379			const update: CollapsedStateUpdate = { collapsed, recursive: recursive || false };
380			return this.eventBufferer.bufferEvents(() => this._setCollapseState(location, update));
381		}
382
383		private _setCollapseState(location: number[], update: CollapseStateUpdate): boolean {
384			const { node, listIndex, revealed } = this.getTreeNodeWithListIndex(location);
385
386			const result = this._setListNodeCollapseState(node, listIndex, revealed, update);
387
388			if (node !== this.root && this.autoExpandSingleChildren && result && !isCollapsibleStateUpdate(update) && node.collapsible && !node.collapsed && !update.recursive) {
389				let onlyVisibleChildIndex = -1;
390
391				for (let i = 0; i < node.children.length; i++) {
392					const child = node.children[i];
393
394					if (child.visible) {
395						if (onlyVisibleChildIndex > -1) {
396							onlyVisibleChildIndex = -1;
397							break;
398						} else {
399							onlyVisibleChildIndex = i;
400						}
401					}
402				}
403
404				if (onlyVisibleChildIndex > -1) {
405					this._setCollapseState([...location, onlyVisibleChildIndex], update);
406				}
407			}
408
409			return result;
410		}
411
412		private _setListNodeCollapseState(node: IIndexTreeNode<T, TFilterData>, listIndex: number, revealed: boolean, update: CollapseStateUpdate): boolean {
413			const result = this._setNodeCollapseState(node, update, false);
414
415			if (!revealed || !node.visible || !result) {
416				return result;
417			}
418
419			const previousRenderNodeCount = node.renderNodeCount;
420			const toInsert = this.updateNodeAfterCollapseChange(node);
421			const deleteCount = previousRenderNodeCount - (listIndex === -1 ? 0 : 1);
422			this.list.splice(listIndex + 1, deleteCount, toInsert.slice(1));
423
424			return result;
425		}
426
427		private _setNodeCollapseState(node: IIndexTreeNode<T, TFilterData>, update: CollapseStateUpdate, deep: boolean): boolean {
428			let result: boolean;
429
430			if (node === this.root) {
431				result = false;
432			} else {
433				if (isCollapsibleStateUpdate(update)) {
434					result = node.collapsible !== update.collapsible;
435					node.collapsible = update.collapsible;
436				} else if (!node.collapsible) {
437					result = false;
438				} else {
439					result = node.collapsed !== update.collapsed;
440					node.collapsed = update.collapsed;
441				}
442
443				if (result) {
444					this._onDidChangeCollapseState.fire({ node, deep });
445				}
446			}
447
448			if (!isCollapsibleStateUpdate(update) && update.recursive) {
449				for (const child of node.children) {
450					result = this._setNodeCollapseState(child, update, true) || result;
451				}
452			}
453
454			return result;
455		}
456
457		expandTo(location: number[]): void {
458			this.eventBufferer.bufferEvents(() => {
459				let node = this.getTreeNode(location);
460
461				while (node.parent) {
462					node = node.parent;
463					location = location.slice(0, location.length - 1);
464
465					if (node.collapsed) {
466						this._setCollapseState(location, { collapsed: false, recursive: false });
467					}
468				}
469			});
470		}
471
472		refilter(): void {
473			const previousRenderNodeCount = this.root.renderNodeCount;
474			const toInsert = this.updateNodeAfterFilterChange(this.root);
475			this.list.splice(0, previousRenderNodeCount, toInsert);
476		}
477
478		private createTreeNode(
479			treeElement: ITreeElement<T>,
480			parent: IIndexTreeNode<T, TFilterData>,
481			parentVisibility: TreeVisibility,
482			revealed: boolean,
483			treeListElements: ITreeNode<T, TFilterData>[],
484			onDidCreateNode?: (node: ITreeNode<T, TFilterData>) => void
485		): IIndexTreeNode<T, TFilterData> {
486			const node: IIndexTreeNode<T, TFilterData> = {
487				parent,
488				element: treeElement.element,
489				children: [],
490				depth: parent.depth + 1,
491				visibleChildrenCount: 0,
492				visibleChildIndex: -1,
493				collapsible: typeof treeElement.collapsible === 'boolean' ? treeElement.collapsible : (typeof treeElement.collapsed !== 'undefined'),
494				collapsed: typeof treeElement.collapsed === 'undefined' ? this.collapseByDefault : treeElement.collapsed,
495				renderNodeCount: 1,
496				visibility: TreeVisibility.Visible,
497				visible: true,
498				filterData: undefined
499			};
500
501			const visibility = this._filterNode(node, parentVisibility);
502			node.visibility = visibility;
503
504			if (revealed) {
505				treeListElements.push(node);
506			}
507
508			const childElements = treeElement.children || Iterable.empty();
509			const childRevealed = revealed && visibility !== TreeVisibility.Hidden && !node.collapsed;
510			const childNodes = Iterable.map(childElements, el => this.createTreeNode(el, node, visibility, childRevealed, treeListElements, onDidCreateNode));
511
512			let visibleChildrenCount = 0;
513			let renderNodeCount = 1;
514
515			for (const child of childNodes) {
516				node.children.push(child);
517				renderNodeCount += child.renderNodeCount;
518
519				if (child.visible) {
520					child.visibleChildIndex = visibleChildrenCount++;
521				}
522			}
523
524			node.collapsible = node.collapsible || node.children.length > 0;
525			node.visibleChildrenCount = visibleChildrenCount;
526			node.visible = visibility === TreeVisibility.Recurse ? visibleChildrenCount > 0 : (visibility === TreeVisibility.Visible);
527
528			if (!node.visible) {
529				node.renderNodeCount = 0;
530
531				if (revealed) {
532					treeListElements.pop();
533				}
534			} else if (!node.collapsed) {
535				node.renderNodeCount = renderNodeCount;
536			}
537
538			if (onDidCreateNode) {
539				onDidCreateNode(node);
540			}
541
542			return node;
543		}
544
545		private updateNodeAfterCollapseChange(node: IIndexTreeNode<T, TFilterData>): ITreeNode<T, TFilterData>[] {
546			const previousRenderNodeCount = node.renderNodeCount;
547			const result: ITreeNode<T, TFilterData>[] = [];
548
549			this._updateNodeAfterCollapseChange(node, result);
550			this._updateAncestorsRenderNodeCount(node.parent, result.length - previousRenderNodeCount);
551
552			return result;
553		}
554
555		private _updateNodeAfterCollapseChange(node: IIndexTreeNode<T, TFilterData>, result: ITreeNode<T, TFilterData>[]): number {
556			if (node.visible === false) {
557				return 0;
558			}
559
560			result.push(node);
561			node.renderNodeCount = 1;
562
563			if (!node.collapsed) {
564				for (const child of node.children) {
565					node.renderNodeCount += this._updateNodeAfterCollapseChange(child, result);
566				}
567			}
568
569			this._onDidChangeRenderNodeCount.fire(node);
570			return node.renderNodeCount;
571		}
572
573		private updateNodeAfterFilterChange(node: IIndexTreeNode<T, TFilterData>): ITreeNode<T, TFilterData>[] {
574			const previousRenderNodeCount = node.renderNodeCount;
575			const result: ITreeNode<T, TFilterData>[] = [];
576
577			this._updateNodeAfterFilterChange(node, node.visible ? TreeVisibility.Visible : TreeVisibility.Hidden, result);
578			this._updateAncestorsRenderNodeCount(node.parent, result.length - previousRenderNodeCount);
579
580			return result;
581		}
582
583		private _updateNodeAfterFilterChange(node: IIndexTreeNode<T, TFilterData>, parentVisibility: TreeVisibility, result: ITreeNode<T, TFilterData>[], revealed = true): boolean {
584			let visibility: TreeVisibility;
585
586			if (node !== this.root) {
587				visibility = this._filterNode(node, parentVisibility);
588
589				if (visibility === TreeVisibility.Hidden) {
590					node.visible = false;
591					node.renderNodeCount = 0;
592					return false;
593				}
594
595				if (revealed) {
596					result.push(node);
597				}
598			}
599
600			const resultStartLength = result.length;
601			node.renderNodeCount = node === this.root ? 0 : 1;
602
603			let hasVisibleDescendants = false;
604			if (!node.collapsed || visibility! !== TreeVisibility.Hidden) {
605				let visibleChildIndex = 0;
606
607				for (const child of node.children) {
608					hasVisibleDescendants = this._updateNodeAfterFilterChange(child, visibility!, result, revealed && !node.collapsed) || hasVisibleDescendants;
609
610					if (child.visible) {
611						child.visibleChildIndex = visibleChildIndex++;
612					}
613				}
614
615				node.visibleChildrenCount = visibleChildIndex;
616			} else {
617				node.visibleChildrenCount = 0;
618			}
619
620			if (node !== this.root) {
621				node.visible = visibility! === TreeVisibility.Recurse ? hasVisibleDescendants : (visibility! === TreeVisibility.Visible);
622			}
623
624			if (!node.visible) {
625				node.renderNodeCount = 0;
626
627				if (revealed) {
628					result.pop();
629				}
630			} else if (!node.collapsed) {
631				node.renderNodeCount += result.length - resultStartLength;
632			}
633
634			this._onDidChangeRenderNodeCount.fire(node);
635			return node.visible;
636		}
637
638		private _updateAncestorsRenderNodeCount(node: IIndexTreeNode<T, TFilterData> | undefined, diff: number): void {
639			if (diff === 0) {
640				return;
~~~

#### 9. bash

~~~
cd /testbed; sed -n 480,560p src/vs/workbench/browser/parts/views/treeView.ts; sed -n 660,800p src/vs/workbench/browser/parts/views/treeView.ts; git log --oneline -8 -- src/vs/base/browser/ui/tree/asyncDataTree.ts; git log --oneline -8 -- src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts; grep -rn "treeView'" src/vs --include=*.test.ts; cat test/unit/README.md; ls -a /testbed; ls test/unit/*; ls node_modules/.bin | grep -i "tsc\|esbuild\|swc\|mocha\|ts-node"
~~~

**Result 9**

~~~
exit code 0, 1.2s
			accessibilityProvider: {
				getAriaLabel(element: ITreeItem): string {
					if (element.accessibilityInformation) {
						return element.accessibilityInformation.label;
					}

					if (isString(element.tooltip)) {
						return element.tooltip;
					} else {
						let buildAriaLabel: string = '';
						if (element.label) {
							buildAriaLabel += element.label.label + ' ';
						}
						if (element.description) {
							buildAriaLabel += element.description;
						}
						return buildAriaLabel;
					}
				},
				getRole(element: ITreeItem): string | undefined {
					return element.accessibilityInformation?.role ?? 'treeitem';
				},
				getWidgetAriaLabel(): string {
					return widgetAriaLabel;
				}
			},
			keyboardNavigationLabelProvider: {
				getKeyboardNavigationLabel: (item: ITreeItem) => {
					return item.label ? item.label.label : (item.resourceUri ? basename(URI.revive(item.resourceUri)) : undefined);
				}
			},
			expandOnlyOnTwistieClick: (e: ITreeItem) => !!e.command,
			collapseByDefault: (e: ITreeItem): boolean => {
				return e.collapsibleState !== TreeItemCollapsibleState.Expanded;
			},
			multipleSelectionSupport: this.canSelectMany,
			dnd: this.dragAndDropController ? this.instantiationService.createInstance(CustomTreeViewDragAndDrop, this.dragAndDropController) : undefined,
			overrideStyles: {
				listBackground: this.viewLocation === ViewContainerLocation.Sidebar ? SIDE_BAR_BACKGROUND : PANEL_BACKGROUND
			}
		}) as WorkbenchAsyncDataTree<ITreeItem, ITreeItem, FuzzyScore>);
		treeMenus.setContextKeyService(this.tree.contextKeyService);
		aligner.tree = this.tree;
		const actionRunner = new MultipleSelectionActionRunner(this.notificationService, () => this.tree!.getSelection());
		renderer.actionRunner = actionRunner;

		this.tree.contextKeyService.createKey<boolean>(this.id, true);
		this._register(this.tree.onContextMenu(e => this.onContextMenu(treeMenus, e, actionRunner)));
		this._register(this.tree.onDidChangeSelection(e => this._onDidChangeSelection.fire(e.elements)));
		this._register(this.tree.onDidChangeCollapseState(e => {
			if (!e.node.element) {
				return;
			}

			const element: ITreeItem = Array.isArray(e.node.element.element) ? e.node.element.element[0] : e.node.element.element;
			if (e.node.collapsed) {
				this._onDidCollapseItem.fire(element);
			} else {
				this._onDidExpandItem.fire(element);
			}
		}));
		this.tree.setInput(this.root).then(() => this.updateContentAreas());

		this._register(this.tree.onDidOpen(async (e) => {
			if (!e.browserEvent) {
				return;
			}
			const selection = this.tree!.getSelection();
			const command = await this.resolveCommand(selection.length === 1 ? selection[0] : undefined);

			if (command) {
				let args = command.arguments || [];
				if (command.id === API_OPEN_EDITOR_COMMAND_ID || command.id === API_OPEN_DIFF_EDITOR_COMMAND_ID) {
					// Some commands owned by us should receive the
					// `IOpenEvent` as context to open properly
					args = [...args, e];
				}

				this.commandService.executeCommand(command.id, ...args);
			}
		}));

	getOptimalWidth(): number {
		if (this.tree) {
			const parentNode = this.tree.getHTMLElement();
			const childNodes = ([] as HTMLElement[]).slice.call(parentNode.querySelectorAll('.outline-item-label > a'));
			return DOM.getLargestChildWidth(parentNode, childNodes);
		}
		return 0;
	}

	async refresh(elements?: ITreeItem[]): Promise<void> {
		if (this.dataProvider && this.tree) {
			if (this.refreshing) {
				await Event.toPromise(this._onDidCompleteRefresh.event);
			}
			if (!elements) {
				elements = [this.root];
				// remove all waiting elements to refresh if root is asked to refresh
				this.elementsToRefresh = [];
			}
			for (const element of elements) {
				element.children = undefined; // reset children
			}
			if (this.isVisible) {
				return this.doRefresh(elements);
			} else {
				if (this.elementsToRefresh.length) {
					const seen: Set<string> = new Set<string>();
					this.elementsToRefresh.forEach(element => seen.add(element.handle));
					for (const element of elements) {
						if (!seen.has(element.handle)) {
							this.elementsToRefresh.push(element);
						}
					}
				} else {
					this.elementsToRefresh.push(...elements);
				}
			}
		}
		return undefined;
	}

	async expand(itemOrItems: ITreeItem | ITreeItem[]): Promise<void> {
		const tree = this.tree;
		if (tree) {
			itemOrItems = Array.isArray(itemOrItems) ? itemOrItems : [itemOrItems];
			await Promise.all(itemOrItems.map(element => {
				return tree.expand(element, false);
			}));
		}
	}

	setSelection(items: ITreeItem[]): void {
		if (this.tree) {
			this.tree.setSelection(items);
		}
	}

	setFocus(item: ITreeItem): void {
		if (this.tree) {
			this.focus();
			this.tree.setFocus([item]);
		}
	}

	async reveal(item: ITreeItem): Promise<void> {
		if (this.tree) {
			return this.tree.reveal(item);
		}
	}

	private refreshing: boolean = false;
	private async doRefresh(elements: ITreeItem[]): Promise<void> {
		const tree = this.tree;
		if (tree && this.visible) {
			this.refreshing = true;
			await Promise.all(elements.map(element => tree.updateChildren(element, true, true)));
			this.refreshing = false;
			this._onDidCompleteRefresh.fire();
			this.updateContentAreas();
			if (this.focused) {
				this.focus(false);
			}
			this.updateCollapseAllToggle();
		}
	}

	private updateCollapseAllToggle() {
		if (this.showCollapseAllAction) {
			this.collapseAllToggleContext.set(!!this.root.children && (this.root.children.length > 0) &&
				this.root.children.some(value => value.collapsibleState !== TreeItemCollapsibleState.None));
		}
	}

	private updateContentAreas(): void {
		const isTreeEmpty = !this.root.children || this.root.children.length === 0;
		// Hide tree container only when there is a message and tree is empty and not refreshing
		if (this._messageValue && isTreeEmpty && !this.refreshing) {
			this.treeContainer.classList.add('hide');
			this.domNode.setAttribute('tabindex', '0');
		} else {
			this.treeContainer.classList.remove('hide');
			this.domNode.removeAttribute('tabindex');
		}
	}
}

class TreeViewIdentityProvider implements IIdentityProvider<ITreeItem> {
	getId(element: ITreeItem): { toString(): string; } {
		return element.handle;
	}
}

class TreeViewDelegate implements IListVirtualDelegate<ITreeItem> {

	getHeight(element: ITreeItem): number {
		return TreeRenderer.ITEM_HEIGHT;
	}

	getTemplateId(element: ITreeItem): string {
		return TreeRenderer.TREE_TEMPLATE_ID;
	}
}

class TreeDataSource implements IAsyncDataSource<ITreeItem, ITreeItem> {

	constructor(
		private treeView: ITreeView,
		private withProgress: <T>(task: Promise<T>) => Promise<T>
	) {
	}

	hasChildren(element: ITreeItem): boolean {
		return !!this.treeView.dataProvider && (element.collapsibleState !== TreeItemCollapsibleState.None);
	}

	async getChildren(element: ITreeItem): Promise<ITreeItem[]> {
		let result: ITreeItem[] = [];
		if (this.treeView.dataProvider) {
			try {
				result = await this.withProgress(this.treeView.dataProvider.getChildren(element));
ef569a6e08c enable noImplicitOverride in our codebase
e1f0f8f5139 Add override keyword in codebase (#120755)
808266d4dec Allow tests to be loaded asynchronously (#119537)
3dc05e36e15 list: anchor trait
27ce1eb630f list, table: selectionNavigation option
34ca1211023 adopt Promises.settled
a9b98904880 Improving performance of tree traversal getViewState function (#115387)
93830fbe3d2 cleanup #113562
d5a670eaeb0 Switch to deepStrictEqual part of #118667
31fd94b6606 First round of getting rid of deprecated asserts (#120125)
883da596a4c remove deprecated function calls
25081cdb65e fix ts errors
cf6dc50e776 fixes #84569
eb514dbb67b IndexTree: fix setCollapsible
aff32e7b5cf wip
827796e167f :lipstick:
src/vs/workbench/test/browser/api/mainThreadTreeViews.test.ts:19:import { CustomTreeView } from 'vs/workbench/browser/parts/views/treeView';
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
- to debug, open  `<vscode>/test/unit/browser/renderer.html` inside a browser and use the `?m=<amd_module>`-query to specify what AMD module to load, e.g `file://[redacted-home]/Code/vscode/test/unit/browser/renderer.html?m=vs/base/test/common/strings.test` runs all tests from `strings.test.ts`
- to run only a subset of tests use the `--run` or `--glob` options

## Run (with node)

	yarn run mocha --ui tdd --run src/vs/editor/test/browser/controller/cursor.test.ts


## Coverage

The following command will create a `coverage` folder at the root of the workspace:

**OS X and Linux**

	./scripts/test.sh --coverage

**Windows**

	scripts\test --coverage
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
test/unit/README.md
test/unit/assert.js
test/unit/coverage.js
test/unit/fullJsonStreamReporter.js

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
_mocha
mocha
tsc

~~~

**Solver note**

~~~
The bug is in `AsyncDataTree`: on recursive refresh, collapsed leaves never get `collapseByDefault` applied when they gain children. I'm checking the layers that feed it next.


~~~

#### 10. bash

~~~
cd /testbed; sed -n 185,330p src/vs/workbench/api/browser/mainThreadTreeViews.ts; cat src/vs/workbench/test/browser/api/mainThreadTreeViews.test.ts; sed -n 60,215p src/vs/base/browser/ui/tree/objectTreeModel.ts; sed -n 1,60p src/vs/base/browser/ui/tree/asyncDataTree.ts
~~~

**Result 10**

~~~
exit code 0, 0.2s
		this.hasResolve = this._proxy.$hasResolve(this.treeViewId);
	}

	getChildren(treeItem?: ITreeItem): Promise<ITreeItem[]> {
		return Promise.resolve(this._proxy.$getChildren(this.treeViewId, treeItem ? treeItem.handle : undefined)
			.then(
				children => this.postGetChildren(children),
				err => {
					this.notificationService.error(err);
					return [];
				}));
	}

	getItemsToRefresh(itemsToRefreshByHandle: { [treeItemHandle: string]: ITreeItem }): ITreeItem[] {
		const itemsToRefresh: ITreeItem[] = [];
		if (itemsToRefreshByHandle) {
			for (const treeItemHandle of Object.keys(itemsToRefreshByHandle)) {
				const currentTreeItem = this.getItem(treeItemHandle);
				if (currentTreeItem) { // Refresh only if the item exists
					const treeItem = itemsToRefreshByHandle[treeItemHandle];
					// Update the current item with refreshed item
					this.updateTreeItem(currentTreeItem, treeItem);
					if (treeItemHandle === treeItem.handle) {
						itemsToRefresh.push(currentTreeItem);
					} else {
						// Update maps when handle is changed and refresh parent
						this.itemsMap.delete(treeItemHandle);
						this.itemsMap.set(currentTreeItem.handle, currentTreeItem);
						const parent = treeItem.parentHandle ? this.itemsMap.get(treeItem.parentHandle) : null;
						if (parent) {
							itemsToRefresh.push(parent);
						}
					}
				}
			}
		}
		return itemsToRefresh;
	}

	getItem(treeItemHandle: string): ITreeItem | undefined {
		return this.itemsMap.get(treeItemHandle);
	}

	isEmpty(): boolean {
		return this.itemsMap.size === 0;
	}

	private async postGetChildren(elements: ITreeItem[]): Promise<ResolvableTreeItem[]> {
		const result: ResolvableTreeItem[] = [];
		const hasResolve = await this.hasResolve;
		if (elements) {
			for (const element of elements) {
				const resolvable = new ResolvableTreeItem(element, hasResolve ? (token) => {
					return this._proxy.$resolve(this.treeViewId, element.handle, token);
				} : undefined);
				this.itemsMap.set(element.handle, resolvable);
				result.push(resolvable);
			}
		}
		return result;
	}

	private updateTreeItem(current: ITreeItem, treeItem: ITreeItem): void {
		treeItem.children = treeItem.children ? treeItem.children : undefined;
		if (current) {
			const properties = distinct([...Object.keys(current instanceof ResolvableTreeItem ? current.asTreeItem() : current),
			...Object.keys(treeItem)]);
			for (const property of properties) {
				(<any>current)[property] = (<any>treeItem)[property];
			}
			if (current instanceof ResolvableTreeItem) {
				current.resetResolve();
			}
		}
	}
}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import { ExtHostTreeViewsShape, IExtHostContext } from 'vs/workbench/api/common/extHost.protocol';
import { mock } from 'vs/base/test/common/mock';
import { ITreeItem, IViewsRegistry, Extensions, ViewContainerLocation, IViewContainersRegistry, ITreeViewDescriptor, ITreeView, ViewContainer, IViewDescriptorService, TreeItemCollapsibleState } from 'vs/workbench/common/views';
import { NullLogService } from 'vs/platform/log/common/log';
import { MainThreadTreeViews } from 'vs/workbench/api/browser/mainThreadTreeViews';
import { TestViewsService, workbenchInstantiationService } from 'vs/workbench/test/browser/workbenchTestServices';
import { TestExtensionService } from 'vs/workbench/test/common/workbenchTestServices';
import { TestNotificationService } from 'vs/platform/notification/test/common/testNotificationService';
import { Registry } from 'vs/platform/registry/common/platform';
import { SyncDescriptor } from 'vs/platform/instantiation/common/descriptors';
import { TestInstantiationService } from 'vs/platform/instantiation/test/common/instantiationServiceMock';
import { ViewDescriptorService } from 'vs/workbench/services/views/browser/viewDescriptorService';
import { CustomTreeView } from 'vs/workbench/browser/parts/views/treeView';
import { ExtensionHostKind } from 'vs/workbench/services/extensions/common/extensions';

suite('MainThreadHostTreeView', function () {
	const testTreeViewId = 'testTreeView';
	const customValue = 'customValue';
	const ViewsRegistry = Registry.as<IViewsRegistry>(Extensions.ViewsRegistry);

	interface CustomTreeItem extends ITreeItem {
		customProp: string;
	}

	class MockExtHostTreeViewsShape extends mock<ExtHostTreeViewsShape>() {
		override async $getChildren(treeViewId: string, treeItemHandle?: string): Promise<ITreeItem[]> {
			return [<CustomTreeItem>{ handle: 'testItem1', collapsibleState: TreeItemCollapsibleState.Expanded, customProp: customValue }];
		}

		override async $hasResolve(): Promise<boolean> {
			return false;
		}

		override $setVisible(): void { }
	}

	let container: ViewContainer;
	let mainThreadTreeViews: MainThreadTreeViews;
	let extHostTreeViewsShape: MockExtHostTreeViewsShape;

	setup(async () => {
		const instantiationService: TestInstantiationService = <TestInstantiationService>workbenchInstantiationService();
		const viewDescriptorService = instantiationService.createInstance(ViewDescriptorService);
		instantiationService.stub(IViewDescriptorService, viewDescriptorService);
		container = Registry.as<IViewContainersRegistry>(Extensions.ViewContainersRegistry).registerViewContainer({ id: 'testContainer', title: 'test', ctorDescriptor: new SyncDescriptor(<any>{}) }, ViewContainerLocation.Sidebar);
		const viewDescriptor: ITreeViewDescriptor = {
			id: testTreeViewId,
			ctorDescriptor: null!,
			name: 'Test View 1',
			treeView: instantiationService.createInstance(CustomTreeView, 'testTree', 'Test Title'),
		};
		ViewsRegistry.registerViews([viewDescriptor], container);

		const testExtensionService = new TestExtensionService();
		extHostTreeViewsShape = new MockExtHostTreeViewsShape();
		mainThreadTreeViews = new MainThreadTreeViews(
			new class implements IExtHostContext {
				remoteAuthority = '';
				extensionHostKind = ExtensionHostKind.LocalProcess;
				assertRegistered() { }
				set(v: any): any { return null; }
				getProxy(): any {
					return extHostTreeViewsShape;
				}
				drain(): any { return null; }
			}, new TestViewsService(), new TestNotificationService(), testExtensionService, new NullLogService());
		mainThreadTreeViews.$registerTreeViewDataProvider(testTreeViewId, { showCollapseAll: false, canSelectMany: false, canDragAndDrop: false });
		await testExtensionService.whenInstalledExtensionsRegistered();
	});

	teardown(() => {
		ViewsRegistry.deregisterViews(ViewsRegistry.getViews(container), container);
	});

	test('getChildren keeps custom properties', async () => {
		const treeView: ITreeView = (<ITreeViewDescriptor>ViewsRegistry.getView(testTreeViewId)).treeView;
		const children = await treeView.dataProvider?.getChildren({ handle: 'root', collapsibleState: TreeItemCollapsibleState.Expanded });
		assert(children!.length === 1, 'Exactly one child should be returned');
		assert((<CustomTreeItem>children![0]).customProp === customValue, 'Tree Items should keep custom properties');
	});


});
		}

		this.identityProvider = options.identityProvider;
	}

	setChildren(
		element: T | null,
		children: Iterable<ITreeElement<T>> = Iterable.empty(),
		options: IObjectTreeModelSetChildrenOptions<T, TFilterData> = {},
	): void {
		const location = this.getElementLocation(element);
		this._setChildren(location, this.preserveCollapseState(children), options);
	}

	private _setChildren(
		location: number[],
		children: Iterable<ITreeElement<T>> = Iterable.empty(),
		options: IObjectTreeModelSetChildrenOptions<T, TFilterData>,
	): void {
		const insertedElements = new Set<T | null>();
		const insertedElementIds = new Set<string>();

		const onDidCreateNode = (node: ITreeNode<T | null, TFilterData>) => {
			if (node.element === null) {
				return;
			}

			const tnode = node as ITreeNode<T, TFilterData>;

			insertedElements.add(tnode.element);
			this.nodes.set(tnode.element, tnode);

			if (this.identityProvider) {
				const id = this.identityProvider.getId(tnode.element).toString();
				insertedElementIds.add(id);
				this.nodesByIdentity.set(id, tnode);
			}

			options.onDidCreateNode?.(tnode);
		};

		const onDidDeleteNode = (node: ITreeNode<T | null, TFilterData>) => {
			if (node.element === null) {
				return;
			}

			const tnode = node as ITreeNode<T, TFilterData>;

			if (!insertedElements.has(tnode.element)) {
				this.nodes.delete(tnode.element);
			}

			if (this.identityProvider) {
				const id = this.identityProvider.getId(tnode.element).toString();
				if (!insertedElementIds.has(id)) {
					this.nodesByIdentity.delete(id);
				}
			}

			options.onDidDeleteNode?.(tnode);
		};

		this.model.splice(
			[...location, 0],
			Number.MAX_VALUE,
			children,
			{ ...options, onDidCreateNode, onDidDeleteNode }
		);
	}

	private preserveCollapseState(elements: Iterable<ITreeElement<T>> = Iterable.empty()): Iterable<ITreeElement<T>> {
		if (this.sorter) {
			elements = [...elements].sort(this.sorter.compare.bind(this.sorter));
		}

		return Iterable.map(elements, treeElement => {
			let node = this.nodes.get(treeElement.element);

			if (!node && this.identityProvider) {
				const id = this.identityProvider.getId(treeElement.element).toString();
				node = this.nodesByIdentity.get(id);
			}

			if (!node) {
				return {
					...treeElement,
					children: this.preserveCollapseState(treeElement.children)
				};
			}

			const collapsible = typeof treeElement.collapsible === 'boolean' ? treeElement.collapsible : node.collapsible;
			const collapsed = typeof treeElement.collapsed !== 'undefined' ? treeElement.collapsed : node.collapsed;

			return {
				...treeElement,
				collapsible,
				collapsed,
				children: this.preserveCollapseState(treeElement.children)
			};
		});
	}

	rerender(element: T | null): void {
		const location = this.getElementLocation(element);
		this.model.rerender(location);
	}

	updateElementHeight(element: T, height: number): void {
		const location = this.getElementLocation(element);
		this.model.updateElementHeight(location, height);
	}

	resort(element: T | null = null, recursive = true): void {
		if (!this.sorter) {
			return;
		}

		const location = this.getElementLocation(element);
		const node = this.model.getNode(location);

		this._setChildren(location, this.resortChildren(node, recursive), {});
	}

	private resortChildren(node: ITreeNode<T | null, TFilterData>, recursive: boolean, first = true): Iterable<ITreeElement<T>> {
		let childrenNodes = [...node.children] as ITreeNode<T, TFilterData>[];

		if (recursive || first) {
			childrenNodes = childrenNodes.sort(this.sorter!.compare.bind(this.sorter));
		}

		return Iterable.map<ITreeNode<T | null, TFilterData>, ITreeElement<T>>(childrenNodes, node => ({
			element: node.element as T,
			collapsible: node.collapsible,
			collapsed: node.collapsed,
			children: this.resortChildren(node, recursive, false)
		}));
	}

	getFirstElementChild(ref: T | null = null): T | null | undefined {
		const location = this.getElementLocation(ref);
		return this.model.getFirstElementChild(location);
	}

	getLastElementAncestor(ref: T | null = null): T | null | undefined {
		const location = this.getElementLocation(ref);
		return this.model.getLastElementAncestor(location);
	}

	has(element: T | null): boolean {
		return this.nodes.has(element);
	}

	getListIndex(element: T | null): number {
		const location = this.getElementLocation(element);
		return this.model.getListIndex(location);
	}
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { ComposedTreeDelegate, IAbstractTreeOptions, IAbstractTreeOptionsUpdate } from 'vs/base/browser/ui/tree/abstractTree';
import { ObjectTree, IObjectTreeOptions, CompressibleObjectTree, ICompressibleTreeRenderer, ICompressibleKeyboardNavigationLabelProvider, ICompressibleObjectTreeOptions, IObjectTreeSetChildrenOptions } from 'vs/base/browser/ui/tree/objectTree';
import { IListVirtualDelegate, IIdentityProvider, IListDragAndDrop, IListDragOverReaction } from 'vs/base/browser/ui/list/list';
import { ITreeElement, ITreeNode, ITreeRenderer, ITreeEvent, ITreeMouseEvent, ITreeContextMenuEvent, ITreeSorter, ICollapseStateChangeEvent, IAsyncDataSource, ITreeDragAndDrop, TreeError, WeakMapper, ITreeFilter, TreeVisibility, TreeFilterResult } from 'vs/base/browser/ui/tree/tree';
import { IDisposable, dispose, DisposableStore } from 'vs/base/common/lifecycle';
import { Emitter, Event } from 'vs/base/common/event';
import { timeout, CancelablePromise, createCancelablePromise, Promises } from 'vs/base/common/async';
import { IListStyles } from 'vs/base/browser/ui/list/listWidget';
import { Iterable } from 'vs/base/common/iterator';
import { IDragAndDropData } from 'vs/base/browser/dnd';
import { ElementsDragAndDropData } from 'vs/base/browser/ui/list/listView';
import { isPromiseCanceledError, onUnexpectedError } from 'vs/base/common/errors';
import { ScrollEvent } from 'vs/base/common/scrollable';
import { ICompressedTreeNode, ICompressedTreeElement } from 'vs/base/browser/ui/tree/compressedObjectTreeModel';
import { IThemable } from 'vs/base/common/styler';
import { isFilterResult, getVisibleState } from 'vs/base/browser/ui/tree/indexTreeModel';
import { treeItemLoadingIcon } from 'vs/base/browser/ui/tree/treeIcons';

interface IAsyncDataTreeNode<TInput, T> {
	element: TInput | T;
	readonly parent: IAsyncDataTreeNode<TInput, T> | null;
	readonly children: IAsyncDataTreeNode<TInput, T>[];
	readonly id?: string | null;
	refreshPromise: Promise<void> | undefined;
	hasChildren: boolean;
	stale: boolean;
	slow: boolean;
	collapsedByDefault: boolean | undefined;
}

interface IAsyncDataTreeNodeRequiredProps<TInput, T> extends Partial<IAsyncDataTreeNode<TInput, T>> {
	readonly element: TInput | T;
	readonly parent: IAsyncDataTreeNode<TInput, T> | null;
	readonly hasChildren: boolean;
}

function createAsyncDataTreeNode<TInput, T>(props: IAsyncDataTreeNodeRequiredProps<TInput, T>): IAsyncDataTreeNode<TInput, T> {
	return {
		...props,
		children: [],
		refreshPromise: undefined,
		stale: true,
		slow: false,
		collapsedByDefault: undefined
	};
}

function isAncestor<TInput, T>(ancestor: IAsyncDataTreeNode<TInput, T>, descendant: IAsyncDataTreeNode<TInput, T>): boolean {
	if (!descendant.parent) {
		return false;
	} else if (descendant.parent === ancestor) {
		return true;
	} else {
		return isAncestor(ancestor, descendant.parent);
	}

~~~

#### 11. bash

~~~
cd /testbed; sed -n 340,560p src/vs/workbench/api/common/extHostTreeViews.ts; cat test/unit/node/all.js | head -120; sed -n 195,220p src/vs/workbench/contrib/comments/browser/commentsTreeViewer.ts; grep -n "enum TreeItemCollapsibleState" -B25 -A18 src/vs/vscode.d.ts; ls node_modules | grep -i "jsdom\|electron\|playwright"; ls ~/.cache 2>/dev/null; ls src/tsconfig*; which chromium google-chrome xvfb-run
~~~

**Result 11**

~~~
exit code 1, 0.2s
		this._message = message;
		this._onDidChangeData.fire({ message: true, element: false });
	}

	private _title: string = '';
	get title(): string {
		return this._title;
	}

	set title(title: string) {
		this._title = title;
		this.proxy.$setTitle(this.viewId, title, this._description);
	}

	private _description: string | undefined;
	get description(): string | undefined {
		return this._description;
	}

	set description(description: string | undefined) {
		this._description = description;
		this.proxy.$setTitle(this.viewId, this._title, description);
	}

	setExpanded(treeItemHandle: TreeItemHandle, expanded: boolean): void {
		const element = this.getExtensionElement(treeItemHandle);
		if (element) {
			if (expanded) {
				this._onDidExpandElement.fire(Object.freeze({ element }));
			} else {
				this._onDidCollapseElement.fire(Object.freeze({ element }));
			}
		}
	}

	setSelection(treeItemHandles: TreeItemHandle[]): void {
		if (!equals(this._selectedHandles, treeItemHandles)) {
			this._selectedHandles = treeItemHandles;
			this._onDidChangeSelection.fire(Object.freeze({ selection: this.selectedElements }));
		}
	}

	setVisible(visible: boolean): void {
		if (visible !== this._visible) {
			this._visible = visible;
			this._onDidChangeVisibility.fire(Object.freeze({ visible: this._visible }));
		}
	}

	onDrop(treeItemHandleOrNodes: TreeItemHandle[], targetHandleOrNode: TreeItemHandle): Promise<void> {
		const elements = <T[]>treeItemHandleOrNodes.map(item => this.getExtensionElement(item)).filter(element => !isUndefinedOrNull(element));
		const target = this.getExtensionElement(targetHandleOrNode);
		if (elements && target) {
			return asPromise(() => this.dndController?.onDrop(elements, target));
		}
		return Promise.resolve(undefined);
	}

	get hasResolve(): boolean {
		return !!this.dataProvider.resolveTreeItem;
	}

	async resolveTreeItem(treeItemHandle: string, token: vscode.CancellationToken): Promise<ITreeItem | undefined> {
		if (!this.dataProvider.resolveTreeItem) {
			return;
		}
		const element = this.elements.get(treeItemHandle);
		if (element) {
			const node = this.nodes.get(element);
			if (node) {
				const resolve = await this.dataProvider.resolveTreeItem(node.extensionItem, element, token) ?? node.extensionItem;
				// Resolvable elements. Currently only tooltip and command.
				node.item.tooltip = this.getTooltip(resolve.tooltip);
				node.item.command = this.getCommand(node.disposableStore, resolve.command);
				return node.item;
			}
		}
		return;
	}

	private resolveUnknownParentChain(element: T): Promise<TreeNode[]> {
		return this.resolveParent(element)
			.then((parent) => {
				if (!parent) {
					return Promise.resolve([]);
				}
				return this.resolveUnknownParentChain(parent)
					.then(result => this.resolveTreeNode(parent, result[result.length - 1])
						.then(parentNode => {
							result.push(parentNode);
							return result;
						}));
			});
	}

	private resolveParent(element: T): Promise<T | Root> {
		const node = this.nodes.get(element);
		if (node) {
			return Promise.resolve(node.parent ? this.elements.get(node.parent.item.handle) : undefined);
		}
		return asPromise(() => this.dataProvider.getParent!(element));
	}

	private resolveTreeNode(element: T, parent?: TreeNode): Promise<TreeNode> {
		const node = this.nodes.get(element);
		if (node) {
			return Promise.resolve(node);
		}
		return asPromise(() => this.dataProvider.getTreeItem(element))
			.then(extTreeItem => this.createHandle(element, extTreeItem, parent, true))
			.then(handle => this.getChildren(parent ? parent.item.handle : undefined)
				.then(() => {
					const cachedElement = this.getExtensionElement(handle);
					if (cachedElement) {
						const node = this.nodes.get(cachedElement);
						if (node) {
							return Promise.resolve(node);
						}
					}
					throw new Error(`Cannot resolve tree item for element ${handle}`);
				}));
	}

	private getChildrenNodes(parentNodeOrHandle: TreeNode | TreeItemHandle | Root): TreeNode[] | null {
		if (parentNodeOrHandle) {
			let parentNode: TreeNode | undefined;
			if (typeof parentNodeOrHandle === 'string') {
				const parentElement = this.getExtensionElement(parentNodeOrHandle);
				parentNode = parentElement ? this.nodes.get(parentElement) : undefined;
			} else {
				parentNode = parentNodeOrHandle;
			}
			return parentNode ? parentNode.children || null : null;
		}
		return this.roots;
	}

	private async fetchChildrenNodes(parentElement?: T): Promise<TreeNode[]> {
		// clear children cache
		this.clearChildren(parentElement);

		const cts = new CancellationTokenSource(this._refreshCancellationSource.token);

		try {
			const parentNode = parentElement ? this.nodes.get(parentElement) : undefined;
			const elements = await this.dataProvider.getChildren(parentElement);
			if (cts.token.isCancellationRequested) {
				return [];
			}

			const items = await Promise.all(coalesce(elements || []).map(async element => {
				const item = await this.dataProvider.getTreeItem(element);
				return item && !cts.token.isCancellationRequested ? this.createAndRegisterTreeNode(element, item, parentNode) : null;
			}));
			if (cts.token.isCancellationRequested) {
				return [];
			}

			return coalesce(items);
		} finally {
			cts.dispose();
		}
	}

	private _refreshCancellationSource = new CancellationTokenSource();

	private refresh(elements: (T | Root)[]): Promise<void> {
		const hasRoot = elements.some(element => !element);
		if (hasRoot) {
			// Cancel any pending children fetches
			this._refreshCancellationSource.dispose(true);
			this._refreshCancellationSource = new CancellationTokenSource();

			this.clearAll(); // clear cache
			return this.proxy.$refresh(this.viewId);
		} else {
			const handlesToRefresh = this.getHandlesToRefresh(<T[]>elements);
			if (handlesToRefresh.length) {
				return this.refreshHandles(handlesToRefresh);
			}
		}
		return Promise.resolve(undefined);
	}

	private getHandlesToRefresh(elements: T[]): TreeItemHandle[] {
		const elementsToUpdate = new Set<TreeItemHandle>();
		const elementNodes = elements.map(element => this.nodes.get(element));
		for (const elementNode of elementNodes) {
			if (elementNode && !elementsToUpdate.has(elementNode.item.handle)) {
				// check if an ancestor of extElement is already in the elements list
				let currentNode: TreeNode | undefined = elementNode;
				while (currentNode && currentNode.parent && elementNodes.findIndex(node => currentNode && currentNode.parent && node && node.item.handle === currentNode.parent.item.handle) === -1) {
					const parentElement: T | undefined = this.elements.get(currentNode.parent.item.handle);
					currentNode = parentElement ? this.nodes.get(parentElement) : undefined;
				}
				if (currentNode && !currentNode.parent) {
					elementsToUpdate.add(elementNode.item.handle);
				}
			}
		}

		const handlesToUpdate: TreeItemHandle[] = [];
		// Take only top level elements
		elementsToUpdate.forEach((handle) => {
			const element = this.elements.get(handle);
			if (element) {
				const node = this.nodes.get(element);
				if (node && (!node.parent || !elementsToUpdate.has(node.parent.item.handle))) {
					handlesToUpdate.push(handle);
				}
			}
		});

		return handlesToUpdate;
	}

	private refreshHandles(itemHandles: TreeItemHandle[]): Promise<void> {
		const itemsToRefresh: { [treeItemHandle: string]: ITreeItem } = {};
		return Promise.all(itemHandles.map(treeItemHandle =>
			this.refreshNode(treeItemHandle)
				.then(node => {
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
							return `${element.owner}-${element.resource.toString()}-${element.threadId}-${element.comment.uniqueIdInThread}` + (element.isRoot ? '-root' : '');
						}
						return '';
					}
				},
				expandOnlyOnTwistieClick: (element: any) => {
					if (element instanceof CommentsModel || element instanceof ResourceWithCommentThreads) {
						return false;
					}

					return true;
				},
				collapseByDefault: () => {
					return false;
				},
				overrideStyles: options.overrideStyles
			},
			contextKeyService,
			listService,
			themeService,
			configurationService,
			keybindingService,
			accessibilityService
		);
	}
}
9358-		contextValue?: string;
9359-
9360-		/**
9361-		 * Accessibility information used when screen reader interacts with this tree item.
9362-		 * Generally, a TreeItem has no need to set the `role` of the accessibilityInformation;
9363-		 * however, there are cases where a TreeItem is not displayed in a tree-like way where setting the `role` may make sense.
9364-		 */
9365-		accessibilityInformation?: AccessibilityInformation;
9366-
9367-		/**
9368-		 * @param label A human-readable string describing this item
9369-		 * @param collapsibleState {@link TreeItemCollapsibleState} of the tree item. Default is {@link TreeItemCollapsibleState.None}
9370-		 */
9371-		constructor(label: string | TreeItemLabel, collapsibleState?: TreeItemCollapsibleState);
9372-
9373-		/**
9374-		 * @param resourceUri The {@link Uri} of the resource representing this item.
9375-		 * @param collapsibleState {@link TreeItemCollapsibleState} of the tree item. Default is {@link TreeItemCollapsibleState.None}
9376-		 */
9377-		constructor(resourceUri: Uri, collapsibleState?: TreeItemCollapsibleState);
9378-	}
9379-
9380-	/**
9381-	 * Collapsible state of the tree item
9382-	 */
9383:	export enum TreeItemCollapsibleState {
9384-		/**
9385-		 * Determines an item can be neither collapsed nor expanded. Implies it has no children.
9386-		 */
9387-		None = 0,
9388-		/**
9389-		 * Determines an item is collapsed
9390-		 */
9391-		Collapsed = 1,
9392-		/**
9393-		 * Determines an item is expanded
9394-		 */
9395-		Expanded = 2
9396-	}
9397-
9398-	/**
9399-	 * Label describing the {@link TreeItem Tree item}
9400-	 */
9401-	export interface TreeItemLabel {
@electron
electron
electron-to-chromium
gulp-atom-electron
jsdom-no-contextify
playwright
electron
esbuild
ms-playwright
node-gyp
pip
pypoetry
rosetta
uv
yarn
src/tsconfig.base.json
src/tsconfig.json
src/tsconfig.monaco.json
src/tsconfig.tsec.json
/usr/bin/xvfb-run

~~~

**Solver note**

~~~
The upper layers update the item in place and then call updateChildren with both flags, so both the root and the direct item refresh matter. Writing the tests first.


~~~

#### 12. edit

~~~
{
 "path": "src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts",
 "old": "\t\tassert.deepStrictEqual(Array.from(container.querySelectorAll('.monaco-list-row')).map(e => e.textContent), ['a', 'b2']);\n\t});\n});",
 "new": "\t\tassert.deepStrictEqual(Array.from(container.querySelectorAll('.monaco-list-row')).map(e => e.textContent), ['a', 'b2']);\n\t});\n\n\tsuite('leaf nodes which gain children should respect the default collapse state', () => {\n\n\t\tclass CountingDataSource extends DataSource {\n\t\t\treadonly calls: string[] = [];\n\t\t\toverride getChildren(element: Element): Promise<Element[]> {\n\t\t\t\tthis.calls.push(element.id);\n\t\t\t\treturn super.getChildren(element);\n\t\t\t}\n\t\t}\n\n\t\tconst compressionDelegate = { isIncompressible: () => false };\n\n\t\tclass CompressibleRenderer extends Renderer {\n\t\t\trenderCompressedElements(node: ITreeNode<ICompressedTreeNode<Element>, void>, index: number, templateData: HTMLElement): void {\n\t\t\t\ttemplateData.textContent = node.element.elements.map(e => e.id).join('/');\n\t\t\t}\n\t\t}\n\n\t\tfunction rows(container: HTMLElement): (string | null)[] {\n\t\t\treturn Array.from(container.querySelectorAll('.monaco-list-row')).map(e => e.textContent);\n\t\t}\n\n\t\tfunction createTree(container: HTMLElement, dataSource: DataSource, expanded: Set<string>): AsyncDataTree<Element, Element> {\n\t\t\tconst tree = new AsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), [new Renderer()], dataSource, {\n\t\t\t\tidentityProvider: new IdentityProvider(),\n\t\t\t\tcollapseByDefault: el => !expanded.has(el.id)\n\t\t\t});\n\t\t\ttree.layout(200);\n\t\t\treturn tree;\n\t\t}\n\n\t\tfor (const recursive of [true, false]) {\n\t\t\ttest(`refreshing the root, recursive: ${recursive}`, async () => {\n\t\t\t\tconst container = document.createElement('div');\n\t\t\t\tconst model = new Model({ id: 'root', children: [{ id: 'a' }, { id: 'b' }] });\n\t\t\t\tconst dataSource = new CountingDataSource();\n\t\t\t\tconst expanded = new Set<string>();\n\t\t\t\tconst tree = createTree(container, dataSource, expanded);\n\n\t\t\t\tawait tree.setInput(model.root);\n\t\t\t\tassert.deepStrictEqual(rows(container), ['a', 'b']);\n\n\t\t\t\tmodel.get('a').children = [{ id: 'aa' }];\n\t\t\t\tmodel.get('b').children = [{ id: 'ba' }];\n\t\t\t\texpanded.add('a').add('b');\n\t\t\t\tawait tree.updateChildren(model.root, recursive);\n\n\t\t\t\tassert.deepStrictEqual(rows(container), ['a', 'aa', 'b', 'ba']);\n\t\t\t\tassert(!tree.getNode(model.get('a')).collapsed);\n\t\t\t\tassert(!tree.getNode(model.get('b')).collapsed);\n\t\t\t\tassert.deepStrictEqual(dataSource.calls, ['root', 'root', 'a', 'b']);\n\t\t\t});\n\n\t\t\ttest(`refreshing the node itself, recursive: ${recursive}`, async () => {\n\t\t\t\tconst container = document.createElement('div');\n\t\t\t\tconst model = new Model({ id: 'root', children: [{ id: 'a' }, { id: 'b' }] });\n\t\t\t\tconst dataSource = new CountingDataSource();\n\t\t\t\tconst expanded = new Set<string>();\n\t\t\t\tconst tree = createTree(container, dataSource, expanded);\n\n\t\t\t\tawait tree.setInput(model.root);\n\n\t\t\t\tmodel.get('a').children = [{ id: 'aa' }];\n\t\t\t\texpanded.add('a');\n\t\t\t\tawait tree.updateChildren(model.get('a'), recursive);\n\n\t\t\t\tassert.deepStrictEqual(rows(container), ['a', 'aa', 'b']);\n\t\t\t\tassert(!tree.getNode(model.get('a')).collapsed);\n\t\t\t\tassert.deepStrictEqual(dataSource.calls, ['root', 'a']);\n\n\t\t\t\t// user state wins from then on\n\t\t\t\ttree.collapse(model.get('a'));\n\t\t\t\tawait tree.updateChildren(model.get('a'), recursive);\n\t\t\t\tassert.deepStrictEqual(rows(container), ['a', 'b']);\n\t\t\t});\n\t\t}\n\n\t\ttest('refreshing the root with new element instances', async () => {\n\t\t\tconst container = document.createElement('div');\n\t\t\tconst root: Element = { id: 'root', children: [{ id: 'a' }] };\n\t\t\tconst expanded = new Set<string>();\n\t\t\tconst tree = createTree(container, new DataSource(), expanded);\n\n\t\t\tawait tree.setInput(root);\n\n\t\t\troot.children = [{ id: 'a', children: [{ id: 'aa' }] }];\n\t\t\texpanded.add('a');\n\t\t\tawait tree.updateChildren();\n\n\t\t\tassert.deepStrictEqual(rows(container), ['a', 'aa']);\n\t\t});\n\n\t\ttest('nested nodes', async () => {\n\t\t\tconst container = document.createElement('div');\n\t\t\tconst model = new Model({ id: 'root', children: [{ id: 'a', children: [{ id: 'aa' }] }] });\n\t\t\tconst expanded = new Set<string>(['a']);\n\t\t\tconst tree = createTree(container, new DataSource(), expanded);\n\n\t\t\tawait tree.setInput(model.root);\n\t\t\tassert.deepStrictEqual(rows(container), ['a', 'aa']);\n\n\t\t\tmodel.get('aa').children = [{ id: 'aaa', children: [{ id: 'aaaa' }] }];\n\t\t\texpanded.add('aa').add('aaa');\n\t\t\tawait tree.updateChildren();\n\n\t\t\tassert.deepStrictEqual(rows(container), ['a', 'aa', 'aaa', 'aaaa']);\n\t\t});\n\n\t\ttest('nodes which are collapsed by default stay collapsed and unresolved', async () => {\n\t\t\tconst container = document.createElement('div');\n\t\t\tconst model = new Model({ id: 'root', children: [{ id: 'a' }] });\n\t\t\tconst dataSource = new CountingDataSource();\n\t\t\tconst tree = createTree(container, dataSource, new Set<string>());\n\n\t\t\tawait tree.setInput(model.root);\n\n\t\t\tmodel.get('a').children = [{ id: 'aa' }];\n\t\t\tawait tree.updateChildren();\n\n\t\t\tassert.deepStrictEqual(rows(container), ['a']);\n\t\t\tassert(tree.getNode(model.get('a')).collapsed);\n\t\t\tassert.deepStrictEqual(dataSource.calls, ['root', 'root']);\n\t\t});\n\n\t\ttest('nodes which already had children keep their collapse state', async () => {\n\t\t\tconst container = document.createElement('div');\n\t\t\tconst model = new Model({ id: 'root', children: [{ id: 'a', children: [{ id: 'aa' }] }, { id: 'b', children: [{ id: 'ba' }] }] });\n\t\t\tconst expanded = new Set<string>(['a']);\n\t\t\tconst tree = createTree(container, new DataSource(), expanded);\n\n\t\t\tawait tree.setInput(model.root);\n\t\t\tassert.deepStrictEqual(rows(container), ['a', 'aa', 'b']);\n\n\t\t\ttree.collapse(model.get('a'));\n\t\t\texpanded.add('b');\n\t\t\tawait tree.updateChildren();\n\t\t\tassert.deepStrictEqual(rows(container), ['a', 'b']);\n\t\t});\n\n\t\ttest('nodes which lose and regain children', async () => {\n\t\t\tconst container = document.createElement('div');\n\t\t\tconst model = new Model({ id: 'root', children: [{ id: 'a', children: [{ id: 'aa' }] }] });\n\t\t\tconst tree = createTree(container, new DataSource(), new Set<string>(['a']));\n\n\t\t\tawait tree.setInput(model.root);\n\t\t\ttree.collapse(model.get('a'));\n\n\t\t\tmodel.get('a').children = [];\n\t\t\tawait tree.updateChildren();\n\t\t\tassert.deepStrictEqual(rows(container), ['a']);\n\n\t\t\tmodel.get('a').children = [{ id: 'aa' }];\n\t\t\tawait tree.updateChildren();\n\t\t\tassert.deepStrictEqual(rows(container), ['a', 'aa']);\n\t\t});\n\n\t\tfor (const refreshRoot of [true, false]) {\n\t\t\ttest(`compressible tree, refreshing the ${refreshRoot ? 'root' : 'node itself'}`, async () => {\n\t\t\t\tconst container = document.createElement('div');\n\t\t\t\tconst model = new Model({ id: 'root', children: [{ id: 'a' }, { id: 'b' }] });\n\t\t\t\tconst expanded = new Set<string>();\n\t\t\t\tconst tree = new CompressibleAsyncDataTree<Element, Element>('test', container, new VirtualDelegate(), compressionDelegate, [new CompressibleRenderer()], new DataSource(), {\n\t\t\t\t\tidentityProvider: new IdentityProvider(),\n\t\t\t\t\tcollapseByDefault: el => !expanded.has(el.id)\n\t\t\t\t});\n\t\t\t\ttree.layout(200);\n\n\t\t\t\tawait tree.setInput(model.root);\n\t\t\t\tassert.deepStrictEqual(rows(container), ['a', 'b']);\n\n\t\t\t\tmodel.get('a').children = [{ id: 'aa' }, { id: 'ab' }];\n\t\t\t\texpanded.add('a');\n\t\t\t\tawait tree.updateChildren(refreshRoot ? model.root : model.get('a'));\n\n\t\t\t\tassert.deepStrictEqual(rows(container), ['a', 'aa', 'ab', 'b']);\n\t\t\t});\n\t\t}\n\t});\n});"
}
~~~

**Result 12**

~~~
Edited src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts",
 "old": "import { AsyncDataTree } from 'vs/base/browser/ui/tree/asyncDataTree';\n",
 "new": "import { AsyncDataTree, CompressibleAsyncDataTree } from 'vs/base/browser/ui/tree/asyncDataTree';\nimport { ICompressedTreeNode } from 'vs/base/browser/ui/tree/compressedObjectTreeModel';\n"
}
~~~

**Result 13**

~~~
Edited src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; git check-ignore out; cat src/tsconfig.json; ls -R ~/.cache/ms-playwright | head; ls node_modules/electron/dist 2>/dev/null | head -3; ls .build 2>/dev/null; sed -n 1,140p test/unit/browser/index.js; time node --max_old_space_size=6000 node_modules/.bin/tsc -p src --outDir out --sourceMap false 2>&1 | tail -20; ls out | head",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
exit code 0, 134.2s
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
/root/.cache/ms-playwright:
chromium-878941
ffmpeg-1005
firefox-1250
webkit-1472

/root/.cache/ms-playwright/chromium-878941:
INSTALLATION_COMPLETE
chrome-linux

LICENSE
LICENSES.chromium.html
chrome-sandbox
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

//@ts-check

const path = require('path');
const glob = require('glob');
const events = require('events');
const mocha = require('mocha');
const createStatsCollector = require('../../../node_modules/mocha/lib/stats-collector');
const MochaJUnitReporter = require('mocha-junit-reporter');
const url = require('url');
const minimatch = require('minimatch');
const playwright = require('playwright');

// opts
const defaultReporterName = process.platform === 'win32' ? 'list' : 'spec';
const optimist = require('optimist')
	// .describe('grep', 'only run tests matching <pattern>').alias('grep', 'g').alias('grep', 'f').string('grep')
	.describe('build', 'run with build output (out-build)').boolean('build')
	.describe('run', 'only run tests matching <relative_file_path>').string('run')
	.describe('glob', 'only run tests matching <glob_pattern>').string('glob')
	.describe('debug', 'do not run browsers headless').boolean('debug')
	.describe('browser', 'browsers in which tests should run').string('browser').default('browser', ['chromium', 'firefox', 'webkit'])
	.describe('reporter', 'the mocha reporter').string('reporter').default('reporter', defaultReporterName)
	.describe('reporter-options', 'the mocha reporter options').string('reporter-options').default('reporter-options', '')
	.describe('tfs', 'tfs').string('tfs')
	.describe('help', 'show the help').alias('help', 'h');

// logic
const argv = optimist.argv;

if (argv.help) {
	optimist.showHelp();
	process.exit(0);
}

const withReporter = (function () {
	if (argv.tfs) {
		{
			return (browserType, runner) => {
				new mocha.reporters.Spec(runner);
				new MochaJUnitReporter(runner, {
					reporterOptions: {
						testsuitesTitle: `${argv.tfs} ${process.platform}`,
						mochaFile: process.env.BUILD_ARTIFACTSTAGINGDIRECTORY ? path.join(process.env.BUILD_ARTIFACTSTAGINGDIRECTORY, `test-results/${process.platform}-${process.arch}-${browserType}-${argv.tfs.toLowerCase().replace(/[^\w]/g, '-')}-results.xml`) : undefined
					}
				});
			}
		}
	} else {
		const reporterPath = path.join(path.dirname(require.resolve('mocha')), 'lib', 'reporters', argv.reporter);
		let ctor;

		try {
			ctor = require(reporterPath);
		} catch (err) {
			try {
				ctor = require(argv.reporter);
			} catch (err) {
				ctor = process.platform === 'win32' ? mocha.reporters.List : mocha.reporters.Spec;
				console.warn(`could not load reporter: ${argv.reporter}, using ${ctor.name}`);
			}
		}

		function parseReporterOption(value) {
			let r = /^([^=]+)=(.*)$/.exec(value);
			return r ? { [r[1]]: r[2] } : {};
		}

		let reporterOptions = argv['reporter-options'];
		reporterOptions = typeof reporterOptions === 'string' ? [reporterOptions] : reporterOptions;
		reporterOptions = reporterOptions.reduce((r, o) => Object.assign(r, parseReporterOption(o)), {});

		return (_, runner) => new ctor(runner, { reporterOptions })
	}
})()

const outdir = argv.build ? 'out-build' : 'out';
const out = path.join(__dirname, `../../../${outdir}`);

function ensureIsArray(a) {
	return Array.isArray(a) ? a : [a];
}

const testModules = (async function () {

	const excludeGlob = '**/{node,electron-sandbox,electron-browser,electron-main}/**/*.test.js';
	let isDefaultModules = true;
	let promise;

	if (argv.run) {
		// use file list (--run)
		isDefaultModules = false;
		promise = Promise.resolve(ensureIsArray(argv.run).map(file => {
			file = file.replace(/^src/, 'out');
			file = file.replace(/\.ts$/, '.js');
			return path.relative(out, file);
		}));

	} else {
		// glob patterns (--glob)
		const defaultGlob = '**/*.test.js';
		const pattern = argv.glob || defaultGlob
		isDefaultModules = pattern === defaultGlob;

		promise = new Promise((resolve, reject) => {
			glob(pattern, { cwd: out }, (err, files) => {
				if (err) {
					reject(err);
				} else {
					resolve(files)
				}
			});
		});
	}

	return promise.then(files => {
		const modules = [];
		for (let file of files) {
			if (!minimatch(file, excludeGlob)) {
				modules.push(file.replace(/\.js$/, ''));

			} else if (!isDefaultModules) {
				console.warn(`DROPPONG ${file} because it cannot be run inside a browser`);
			}
		}
		return modules;
	})
})();

function consoleLogFn(msg) {
	const type = msg.type();
	const candidate = console[type];
	if (candidate) {
		return candidate;
	}


real	2m13.907s
user	2m39.541s
sys	0m4.718s
base
code
editor
nls.mock.js
platform
workbench

~~~

**Assistant**

~~~
The type-check is clean. The output only needs to be laid out the way the runner expects.
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; mkdir /tmp/vsout && mv out/* /tmp/vsout/ && mkdir -p out/vs && mv /tmp/vsout/* out/vs/; (cd src && find . \\( -name '*.js' -o -name '*.css' -o -name '*.ttf' \\) | cpio -pdm --quiet ../out); git status --short\ntimeout 200 node test/unit/browser/index.js --browser chromium --run src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts 2>&1 | tail -150",
 "timeout_s": 250
}
~~~

**Result 15**

~~~
exit code 0, 5.0s
/bin/bash: cpio: command not found
 M src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts
page.evaluate: Evaluation failed: ReferenceError: require is not defined
    at file:///testbed/test/unit/browser/renderer.html:119:5
    at new Promise (<anonymous>)
    at file:///testbed/test/unit/browser/renderer.html:118:44
    at Array.map (<anonymous>)
    at loadAndRun (file:///testbed/test/unit/browser/renderer.html:118:30)
    at eval (eval at evaluate (:303:29), <anonymous>:1:12)
    at UtilityScript.evaluate (<anonymous>:305:22)
    at UtilityScript.<anonymous> (<anonymous>:1:44)
Error
    at Object.captureStackTrace (/testbed/node_modules/playwright/lib/utils/stackTrace.js:50:19)
    at Connection.sendMessageToServer (/testbed/node_modules/playwright/lib/client/connection.js:65:48)
    at Proxy.<anonymous> (/testbed/node_modules/playwright/lib/client/channelOwner.js:64:61)
    at /testbed/node_modules/playwright/lib/client/frame.js:184:42
    at Frame._wrapApiCall (/testbed/node_modules/playwright/lib/client/channelOwner.js:77:34)
    at Frame.evaluate (/testbed/node_modules/playwright/lib/client/frame.js:183:21)
    at /testbed/node_modules/playwright/lib/client/page.js:395:60
    at Page._attributeToPage (/testbed/node_modules/playwright/lib/client/page.js:238:20)
    at Page.evaluate (/testbed/node_modules/playwright/lib/client/page.js:395:21)
    at runTestsInBrowser (/testbed/test/unit/browser/index.js:186:14)
    at async /testbed/test/unit/browser/index.js:257:11
    at async Promise.all (index 0)
    at async /testbed/test/unit/browser/index.js:266:19

~~~

#### 16. bash

~~~
{
 "command": "cd /testbed/src && find . \\( -name '*.js' -o -name '*.css' -o -name '*.ttf' \\) -print0 | xargs -0 cp --parents -t ../out; cd ..\ntimeout 200 node test/unit/browser/index.js --browser chromium --run src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts 2>&1 | tail -190",
 "timeout_s": 250
}
~~~

**Result 16**

~~~
exit code 0, 3.4s


  AsyncDataTree - /CHROMIUM/
    ✓ Collapse state should be preserved across refresh calls
    ✓ issue #68648
    ✓ issue #67722 - once resolved, refreshed collapsed nodes should only get children when expanded
    ✓ resolved collapsed nodes which lose children should lose twistie as well
    ✓ support default collapse state per element
    ✓ issue #80098 - concurrent refresh and expand
    ✓ issue #80098 - first expand should call getChildren
    ✓ issue #78388 - tree should react to hasChildren toggles
    ✓ issues #84569, #82629 - rerender
    leaf nodes which gain children should respect the default collapse state - /CHROMIUM/
      1) refreshing the root, recursive: true
      2) refreshing the node itself, recursive: true
      3) refreshing the root, recursive: false
      4) refreshing the node itself, recursive: false
      5) refreshing the root with new element instances
      6) nested nodes
      ✓ nodes which are collapsed by default stay collapsed and unresolved
      7) nodes which already had children keep their collapse state
      8) nodes which lose and regain children
      9) compressible tree, refreshing the root
      10) compressible tree, refreshing the node itself


  10 passing (132ms)
  10 failing

  1) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         refreshing the root, recursive: true:

      AssertionError: ["b","a"] deepStrictEqual ["a","aa","b","ba"]
      + expected - actual

       [
      +  "a"
      +  "aa"
         "b"
      -  "a"
      +  "ba"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:389:28)

  2) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         refreshing the node itself, recursive: true:

      AssertionError: ["a","b"] deepStrictEqual ["a","aa","b"]
      + expected - actual

       [
         "a"
      +  "aa"
         "b"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:404:28)

  3) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         refreshing the root, recursive: false:

      AssertionError: ["aa","a","b","ba"] deepStrictEqual ["a","aa","b","ba"]
      + expected - actual

       [
      +  "a"
         "aa"
      -  "a"
         "b"
         "ba"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:389:28)

  4) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         refreshing the node itself, recursive: false:

      AssertionError: ["a","b"] deepStrictEqual ["a","aa","b"]
      + expected - actual

       [
         "a"
      +  "aa"
         "b"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:404:28)

  5) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         refreshing the root with new element instances:

      AssertionError: ["a"] deepStrictEqual ["a","aa"]
      + expected - actual

       [
         "a"
      +  "aa"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:422:24)

  6) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         nested nodes:

      AssertionError: ["aa","a"] deepStrictEqual ["a","aa","aaa","aaaa"]
      + expected - actual

       [
      +  "a"
         "aa"
      -  "a"
      +  "aaa"
      +  "aaaa"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:434:24)

  7) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         nodes which already had children keep their collapse state:

      AssertionError: ["b","a"] deepStrictEqual ["a","b"]
      + expected - actual

       [
      +  "a"
         "b"
      -  "a"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:458:24)

  8) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         nodes which lose and regain children:

      AssertionError: ["a"] deepStrictEqual ["a","aa"]
      + expected - actual

       [
         "a"
      +  "aa"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:471:24)

  9) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         compressible tree, refreshing the root:

      AssertionError: ["b","a"] deepStrictEqual ["a","aa","ab","b"]
      + expected - actual

       [
      +  "a"
      +  "aa"
      +  "ab"
         "b"
      -  "a"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:488:28)

  10) AsyncDataTree
       leaf nodes which gain children should respect the default collapse state
         compressible tree, refreshing the node itself:

      AssertionError: ["b","a"] deepStrictEqual ["a","aa","ab","b"]
      + expected - actual

       [
      +  "a"
      +  "aa"
      +  "ab"
         "b"
      -  "a"
       ]

      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/ui/tree/asyncDataTree.test.js:488:28)



to DEBUG, open CHROMIUM and navigate to file:///testbed/test/unit/browser/renderer.html?m=vs/base/test/browser/ui/tree/asyncDataTree.test&m=vs/base/test/browser/ui/tree/asyncDataTree.test&m=vs/base/test/browser/ui/tree/asyncDataTree.test&m=vs/base/test/browser/ui/tree/asyncDataTree.test&m=vs/base/test/browser/ui/tree/asyncDataTree.test&m=vs/base/test/browser/ui/tree/asyncDataTree.test&m=vs/base/test/browser/ui/tree/asyncDataTree.test&m=vs/base/test/browser/ui/tree/asyncDataTree.test&m=vs/base/test/browser/ui/tree/asyncDataTree.test&m=vs/base/test/browser/ui/tree/asyncDataTree.test

~~~

**Solver note**

~~~
The runner is working; cases 3 and 7 fail only because my helper reads rows in DOM order, so I'm sorting by data-index next, before the source fix.


~~~

#### 17. edit

~~~
{
 "path": "src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts",
 "old": "\t\t\treturn Array.from(container.querySelectorAll('.monaco-list-row')).map(e => e.textContent);\n\t\t}",
 "new": "\t\t\t// rows get recycled, so DOM order isn't necessarily the visual order\n\t\t\treturn Array.from(container.querySelectorAll('.monaco-list-row'))\n\t\t\t\t.sort((a, b) => Number(a.getAttribute('data-index')) - Number(b.getAttribute('data-index')))\n\t\t\t\t.map(e => e.textContent);\n\t\t}"
}
~~~

**Result 17**

~~~
Edited src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "old": "\t\tnode.hasChildren = !!this.dataSource.hasChildren(node.element!);\n\n\t\tlet",
 "new": "\t\tconst wasLeaf = !node.hasChildren;\n\t\tnode.hasChildren = !!this.dataSource.hasChildren(node.element!);\n\n\t\tif (node !== this.root && wasLeaf && node.hasChildren && this.isExpandedByDefault(node.element as T)) {\n\t\t\tnode.collapsedByDefault = false;\n\t\t}\n\n\t\tlet"
}
~~~

**Result 18**

~~~
Edited src/vs/base/browser/ui/tree/asyncDataTree.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "old": "\tprivate setChildren(node: IAsyncDataTreeNode<TInput, T>, childrenElementsIterable",
 "new": "\tprivate isExpandedByDefault(element: T): boolean {\n\t\treturn !!this.collapseByDefault && !this.collapseByDefault(element);\n\t}\n\n\tprivate setChildren(node: IAsyncDataTreeNode<TInput, T>, childrenElementsIterable"
}
~~~

**Result 19**

~~~
Edited src/vs/base/browser/ui/tree/asyncDataTree.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "old": "\t\t\t\tif (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {\n\t\t\t\t\tasyncDataTreeNode.collapsedByDefault = false;\n\t\t\t\t\tchildrenToRefresh.push(asyncDataTreeNode);\n\t\t\t\t}\n\n\t\t\t\treturn asyncDataTreeNode;\n\t\t\t}\n\n\t\t\tconst id",
 "new": "\t\t\t\tif (hasChildren && this.isExpandedByDefault(element)) {\n\t\t\t\t\tasyncDataTreeNode.collapsedByDefault = false;\n\t\t\t\t\tchildrenToRefresh.push(asyncDataTreeNode);\n\t\t\t\t}\n\n\t\t\t\treturn asyncDataTreeNode;\n\t\t\t}\n\n\t\t\tconst id"
}
~~~

**Result 20**

~~~
Edited src/vs/base/browser/ui/tree/asyncDataTree.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "old": "\t\t\t\tasyncDataTreeNode.element = element;\n\t\t\t\tasyncDataTreeNode.hasChildren = hasChildren;\n\n\t\t\t\tif (recursive) {\n\t\t\t\t\tif (result.collapsed) {",
 "new": "\t\t\t\tconst wasLeaf = !asyncDataTreeNode.hasChildren;\n\n\t\t\t\tasyncDataTreeNode.element = element;\n\t\t\t\tasyncDataTreeNode.hasChildren = hasChildren;\n\n\t\t\t\t// a recursive refresh preserves the collapse state of existing nodes, but\n\t\t\t\t// leaf nodes don't have one: use the default state once they get children\n\t\t\t\tif (hasChildren && (wasLeaf || !recursive) && this.isExpandedByDefault(element)) {\n\t\t\t\t\tasyncDataTreeNode.collapsedByDefault = false;\n\t\t\t\t\tchildrenToRefresh.push(asyncDataTreeNode);\n\t\t\t\t} else if (recursive) {\n\t\t\t\t\tif (result.collapsed) {"
}
~~~

**Result 21**

~~~
Edited src/vs/base/browser/ui/tree/asyncDataTree.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "old": "\t\t\t\t\t\tchildrenToRefresh.push(asyncDataTreeNode);\n\t\t\t\t\t}\n\t\t\t\t} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {\n\t\t\t\t\tasyncDataTreeNode.collapsedByDefault = false;\n\t\t\t\t\tchildrenToRefresh.push(asyncDataTreeNode);\n\t\t\t\t}",
 "new": "\t\t\t\t\t\tchildrenToRefresh.push(asyncDataTreeNode);\n\t\t\t\t\t}\n\t\t\t\t}"
}
~~~

**Result 22**

~~~
Edited src/vs/base/browser/ui/tree/asyncDataTree.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "old": "\t\t\t} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {\n\t\t\t\tchildAsyncDataTreeNode",
 "new": "\t\t\t} else if (hasChildren && this.isExpandedByDefault(element)) {\n\t\t\t\tchildAsyncDataTreeNode"
}
~~~

**Result 23**

~~~
Edited src/vs/base/browser/ui/tree/asyncDataTree.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/vs/base/browser/ui/tree/asyncDataTree.ts",
 "old": "\t\t\tthis.tree.setCollapsible(node, node.hasChildren);\n\t\t}",
 "new": "\t\t\tthis.tree.setCollapsible(node, node.hasChildren);\n\n\t\t\tif (node.collapsedByDefault === false) {\n\t\t\t\tthis.tree.expand(node);\n\t\t\t}\n\n\t\t\tnode.collapsedByDefault = undefined;\n\t\t}"
}
~~~

**Result 24**

~~~
Edited src/vs/base/browser/ui/tree/asyncDataTree.ts (1 replacement(s)).
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; rm -rf /tmp/vsout; node --max_old_space_size=6000 node_modules/.bin/tsc -p src --outDir out/vs --sourceMap false 2>&1 | tail -20\ntimeout 300 node test/unit/browser/index.js --browser chromium --glob '**/{tree,api,comments,views,list}/**/*.test.js' 2>&1 | grep -v \"✓\" | tail -120; git diff src/vs/base/browser; node_modules/.bin/eslint src/vs/base/browser/ui/tree/asyncDataTree.ts src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts --rulesdir build/lib/eslint | tail",
 "timeout_s": 900
}
~~~

**Result 25**

~~~
exit code 0, 195.3s
DROPPONG vs/workbench/test/electron-browser/api/extHostSearch.test.js because it cannot be run inside a browser
DROPPONG vs/workbench/test/electron-browser/api/mainThreadWorkspace.test.js because it cannot be run inside a browser
DROPPONG vs/workbench/test/node/api/extHostTunnelService.test.js because it cannot be run inside a browser


  RangeMap - /CHROMIUM/
    indexAt, positionAt - /CHROMIUM/

  ExtHost API - /CHROMIUM/

  MainThreadDiagnostics - /CHROMIUM/

  IndexTreeModel - /CHROMIUM/
    getNodeLocation - /CHROMIUM/

  ObjectTreeModel - /CHROMIUM/

  CompressedObjectTree - /CHROMIUM/
    compress & decompress - /CHROMIUM/
    CompressedObjectTreeModel - /CHROMIUM/

  ExtHostTypes - /CHROMIUM/

  ExtHostTypeConverter - /CHROMIUM/

  ExtHostFileSystemEventService - /CHROMIUM/

  ExtHostDocumentsAndEditors - /CHROMIUM/

  NotebookConcatDocument - /CHROMIUM/

  NotebookKernel - /CHROMIUM/

  ListView - /CHROMIUM/

  DataTree - /CHROMIUM/

  ObjectTree - /CHROMIUM/
    TreeNavigator - /CHROMIUM/

  CompressibleObjectTree - /CHROMIUM/

  AsyncDataTree - /CHROMIUM/
    leaf nodes which gain children should respect the default collapse state - /CHROMIUM/

  BoundModelReferenceCollection - /CHROMIUM/

  ExtHostBulkEdits.applyWorkspaceEdit - /CHROMIUM/

  ExtHostCommands - /CHROMIUM/

  ExtHostConfiguration - /CHROMIUM/

  ExtHostDecorations - /CHROMIUM/

  ExtHostDiagnostics - /CHROMIUM/

  ExtHostDocumentData - /CHROMIUM/

  ExtHostDocumentData updates line mapping - /CHROMIUM/

  ExtHostDocumentSaveParticipant - /CHROMIUM/

  ExtHostMessageService - /CHROMIUM/
    modal - /CHROMIUM/

  NotebookCell#Document - /CHROMIUM/

  ExtHost Testing - /CHROMIUM/
    OwnedTestCollection - /CHROMIUM/
    TestRunTracker - /CHROMIUM/

  ExtHostTextEditor - /CHROMIUM/

  ExtHostTextEditorOptions - /CHROMIUM/

  ExtHostWebview - /CHROMIUM/

  ExtHostWorkspace - /CHROMIUM/

  MainThreadCommands - /CHROMIUM/

  MainThreadDocumentContentProviders - /CHROMIUM/

  ExtHostLanguageFeatureCommands - /CHROMIUM/

  ExtHostLanguageFeatures - /CHROMIUM/

  ExtHostTreeView - /CHROMIUM/

  MainThreadConfiguration - /CHROMIUM/

  ViewContainerModel - /CHROMIUM/

  ViewDescriptorService - /CHROMIUM/

  MainThreadAuthentication - /CHROMIUM/

  MainThreadDocumentsAndEditors - /CHROMIUM/

  MainThreadEditors - /CHROMIUM/

  MainThreadHostTreeView - /CHROMIUM/


  502 passing (8s)

diff --git a/src/vs/base/browser/ui/tree/asyncDataTree.ts b/src/vs/base/browser/ui/tree/asyncDataTree.ts
index 4740d2c7c7d..db2bccda114 100644
--- a/src/vs/base/browser/ui/tree/asyncDataTree.ts
+++ b/src/vs/base/browser/ui/tree/asyncDataTree.ts
@@ -756,8 +756,13 @@ export class AsyncDataTree<TInput, T, TFilterData = void> implements IDisposable
    }

    private async doRefreshNode(node: IAsyncDataTreeNode<TInput, T>, recursive: boolean, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>): Promise<IAsyncDataTreeNode<TInput, T>[]> {
+		const wasLeaf = !node.hasChildren;
        node.hasChildren = !!this.dataSource.hasChildren(node.element!);

+		if (node !== this.root && wasLeaf && node.hasChildren && this.isExpandedByDefault(node.element as T)) {
+			node.collapsedByDefault = false;
+		}
+
        let childrenPromise: Promise<Iterable<T>>;

        if (!node.hasChildren) {
@@ -827,6 +832,10 @@ export class AsyncDataTree<TInput, T, TFilterData = void> implements IDisposable
        }
    }

+	private isExpandedByDefault(element: T): boolean {
+		return !!this.collapseByDefault && !this.collapseByDefault(element);
+	}
+
    private setChildren(node: IAsyncDataTreeNode<TInput, T>, childrenElementsIterable: Iterable<T>, recursive: boolean, viewStateContext?: IAsyncDataTreeViewStateContext<TInput, T>): IAsyncDataTreeNode<TInput, T>[] {
        const childrenElements = [...childrenElementsIterable];

@@ -855,7 +864,7 @@ export class AsyncDataTree<TInput, T, TFilterData = void> implements IDisposable
            if (!this.identityProvider) {
                const asyncDataTreeNode = createAsyncDataTreeNode({ element, parent: node, hasChildren });

-				if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
+				if (hasChildren && this.isExpandedByDefault(element)) {
                    asyncDataTreeNode.collapsedByDefault = false;
                    childrenToRefresh.push(asyncDataTreeNode);
                }
@@ -873,10 +882,17 @@ export class AsyncDataTree<TInput, T, TFilterData = void> implements IDisposable
                this.nodes.delete(asyncDataTreeNode.element as T);
                this.nodes.set(element, asyncDataTreeNode);

+				const wasLeaf = !asyncDataTreeNode.hasChildren;
+
                asyncDataTreeNode.element = element;
                asyncDataTreeNode.hasChildren = hasChildren;

-				if (recursive) {
+				// a recursive refresh preserves the collapse state of existing nodes, but
+				// leaf nodes don't have one: use the default state once they get children
+				if (hasChildren && (wasLeaf || !recursive) && this.isExpandedByDefault(element)) {
+					asyncDataTreeNode.collapsedByDefault = false;
+					childrenToRefresh.push(asyncDataTreeNode);
+				} else if (recursive) {
                    if (result.collapsed) {
                        asyncDataTreeNode.children.forEach(node => dfs(node, node => this.nodes.delete(node.element as T)));
                        asyncDataTreeNode.children.splice(0, asyncDataTreeNode.children.length);
@@ -884,9 +900,6 @@ export class AsyncDataTree<TInput, T, TFilterData = void> implements IDisposable
                    } else {
                        childrenToRefresh.push(asyncDataTreeNode);
                    }
-				} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
-					asyncDataTreeNode.collapsedByDefault = false;
-					childrenToRefresh.push(asyncDataTreeNode);
                }

                return asyncDataTreeNode;
@@ -904,7 +917,7 @@ export class AsyncDataTree<TInput, T, TFilterData = void> implements IDisposable

            if (viewStateContext && viewStateContext.viewState.expanded && viewStateContext.viewState.expanded.indexOf(id) > -1) {
                childrenToRefresh.push(childAsyncDataTreeNode);
-			} else if (hasChildren && this.collapseByDefault && !this.collapseByDefault(element)) {
+			} else if (hasChildren && this.isExpandedByDefault(element)) {
                childAsyncDataTreeNode.collapsedByDefault = false;
                childrenToRefresh.push(childAsyncDataTreeNode);
            }
@@ -946,6 +959,12 @@ export class AsyncDataTree<TInput, T, TFilterData = void> implements IDisposable

        if (node !== this.root) {
            this.tree.setCollapsible(node, node.hasChildren);
+
+			if (node.collapsedByDefault === false) {
+				this.tree.expand(node);
+			}
+
+			node.collapsedByDefault = undefined;
        }

        this._onDidRender.fire();

~~~

**Assistant**

~~~
All 502 pass, including the new cases, and tsc and ESLint report nothing. I'll remove the build output I generated.
~~~

#### 26. bash

~~~
cd /testbed; rm -rf out; git status --short --ignored | grep -v node_modules
~~~

**Result 26**

~~~
exit code 0, 1.0s
 M src/vs/base/browser/ui/tree/asyncDataTree.ts
 M src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts
!! build/lib/watch/.yarnrc

~~~

**Assistant**

~~~
A tree item that goes from `None` to `Expanded` now opens on refresh, whether the extension refreshes the whole tree or just that item. I tested this at the tree-widget level; I haven't run the issue's sample extension in VS Code itself.

**Cause:** when a tree refreshes, existing items keep their current collapse state. An item with no children is stored internally as collapsed, so when it gained children it stayed collapsed and its `Expanded` setting was ignored.

**Fix** (`src/vs/base/browser/ui/tree/asyncDataTree.ts`): when an item with no children gains some, the tree now checks whether it should be expanded by default. If so, it loads the children and opens the item. This also covers nested items and compressed trees. No public API or `.d.ts` changes were needed.

**What stays the same:**
- Items that already had children keep whatever state the user left them in. For example, changing `Collapsed` to `Expanded` on refresh still doesn't force an item open.
- Items going from `None` to `Collapsed` stay closed, and their children aren't loaded early.
- Trees that don't set a default collapse state behave as before.

**Side effects:**
- If a user collapses an item, and it then loses its children and later returns as `Expanded`, it will open again.
- The comments tree expands everything by default, so an entry there that gains its first children will now open too.

**Tests:** I added cases to `asyncDataTree.test.ts` for the issue's two-item scenario, the variants above and the behaviour that should stay the same. They pass in Chromium along with the existing tree, list, views and extension API tests (502 in total). The `src` type-check and lint on the changed files are clean.
~~~

Session completed.
