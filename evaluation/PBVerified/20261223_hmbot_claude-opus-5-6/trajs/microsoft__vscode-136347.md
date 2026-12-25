# microsoft__vscode-136347

Local evaluation result: resolved.

Submitted patch SHA-256: `96d7f1cfa59cf0799c844f93dee45ffc992108c5037d4742dd31999248ebc6d6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rn -i "renderControlCharacters\|isControlCharacter\|containsRTL\|isFullWidthCharacter\|containsUnusualLineTerm" src --include=*.ts | grep -v "^src/vs/editor/test" | head -80; ls src/vs/editor/test/common/viewLayout; ls out | head; grep -n '"test\|"compile\|"watch' package.json
~~~

#### 2. bash

~~~
cd /testbed; cat src/vs/editor/common/viewLayout/viewLineRenderer.ts
~~~

**Result 1**

~~~
exit code 0, 0.8s
4bbec283c36 Merge pull request #136248 from microsoft/tyriar/r1_62_split_fix
2683773d5de Properly fix #133687 (#136085)
8575b856160 await storing of token data (#136246)
src/vs/editor/browser/view/domLineBreaksComputer.ts:203:	// if (containsRTL) {
src/vs/editor/browser/view/domLineBreaksComputer.ts:270:				if (strings.isFullWidthCharacter(charCode)) {
src/vs/editor/browser/viewParts/minimap/minimap.ts:1665:					: strings.isFullWidthCharacter(charCode)
src/vs/editor/browser/viewParts/minimap/minimap.ts:1931:					const count = strings.isFullWidthCharacter(charCode) ? 2 : 1;
src/vs/editor/browser/viewParts/lines/viewLine.ts:74:	public readonly renderControlCharacters: boolean;
src/vs/editor/browser/viewParts/lines/viewLine.ts:89:		this.renderControlCharacters = options.get(EditorOption.renderControlCharacters);
src/vs/editor/browser/viewParts/lines/viewLine.ts:107:			&& this.renderControlCharacters === other.renderControlCharacters
src/vs/editor/browser/viewParts/lines/viewLine.ts:217:			lineData.containsRTL,
src/vs/editor/browser/viewParts/lines/viewLine.ts:228:			options.renderControlCharacters,
src/vs/editor/browser/viewParts/lines/viewLine.ts:274:				output.containsRTL,
src/vs/editor/browser/viewParts/lines/viewLine.ts:468:	constructor(domNode: FastDomNode<HTMLElement> | null, renderLineInput: RenderLineInput, characterMapping: CharacterMapping, containsRTL: boolean, containsForeignElements: ForeignElementType) {
src/vs/editor/browser/viewParts/lines/viewLine.ts:477:		if (!containsRTL || this._characterMapping.length === 0 /* the line is empty */) {
src/vs/editor/browser/viewParts/lines/viewLine.ts:661:		if (!this.input.containsRTL) {
src/vs/editor/browser/viewParts/lines/viewLine.ts:678:const createRenderedLine: (domNode: FastDomNode<HTMLElement> | null, renderLineInput: RenderLineInput, characterMapping: CharacterMapping, containsRTL: boolean, containsForeignElements: ForeignElementType) => RenderedViewLine = (function () {
src/vs/editor/browser/viewParts/lines/viewLine.ts:685:function createWebKitRenderedLine(domNode: FastDomNode<HTMLElement> | null, renderLineInput: RenderLineInput, characterMapping: CharacterMapping, containsRTL: boolean, containsForeignElements: ForeignElementType): RenderedViewLine {
src/vs/editor/browser/viewParts/lines/viewLine.ts:686:	return new WebKitRenderedViewLine(domNode, renderLineInput, characterMapping, containsRTL, containsForeignElements);
src/vs/editor/browser/viewParts/lines/viewLine.ts:689:function createNormalRenderedLine(domNode: FastDomNode<HTMLElement> | null, renderLineInput: RenderLineInput, characterMapping: CharacterMapping, containsRTL: boolean, containsForeignElements: ForeignElementType): RenderedViewLine {
src/vs/editor/browser/viewParts/lines/viewLine.ts:690:	return new RenderedViewLine(domNode, renderLineInput, characterMapping, containsRTL, containsForeignElements);
src/vs/editor/browser/widget/diffEditorWidget.ts:2267:		const renderControlCharacters = modifiedEditorOptions.get(EditorOption.renderControlCharacters);
src/vs/editor/browser/widget/diffEditorWidget.ts:2326:							renderControlCharacters,
src/vs/editor/browser/widget/diffEditorWidget.ts:2367:						renderControlCharacters,
src/vs/editor/browser/widget/diffEditorWidget.ts:2411:		renderControlCharacters: boolean,
src/vs/editor/browser/widget/diffEditorWidget.ts:2428:		const containsRTL = ViewLineRenderingData.containsRTL(lineContent, isBasicASCII, mightContainRTL);
src/vs/editor/browser/widget/diffEditorWidget.ts:2435:			containsRTL,
src/vs/editor/browser/widget/diffEditorWidget.ts:2446:			renderControlCharacters,
src/vs/editor/browser/widget/diffReview.ts:787:		const containsRTL = ViewLineRenderingData.containsRTL(lineContent, isBasicASCII, model.mightContainRTL());
src/vs/editor/browser/widget/diffReview.ts:794:			containsRTL,
src/vs/editor/browser/widget/diffReview.ts:805:			options.get(EditorOption.renderControlCharacters),
src/vs/editor/standalone/browser/colorizer.ts:119:		const containsRTL = ViewLineRenderingData.containsRTL(line, isBasicASCII, mightContainRTL);
src/vs/editor/standalone/browser/colorizer.ts:126:			containsRTL,
src/vs/editor/standalone/browser/colorizer.ts:190:		const containsRTL = ViewLineRenderingData.containsRTL(line, isBasicASCII, /* check for RTL */true);
src/vs/editor/standalone/browser/colorizer.ts:197:			containsRTL,
src/vs/editor/standalone/browser/colorizer.ts:230:		const containsRTL = ViewLineRenderingData.containsRTL(line, isBasicASCII, /* check for RTL */true);
src/vs/editor/standalone/browser/colorizer.ts:237:			containsRTL,
src/vs/editor/common/config/editorOptions.ts:580:	renderControlCharacters?: boolean;
src/vs/editor/common/config/editorOptions.ts:4194:	renderControlCharacters,
src/vs/editor/common/config/editorOptions.ts:4639:	renderControlCharacters: register(new EditorBooleanOption(
src/vs/editor/common/config/editorOptions.ts:4640:		EditorOption.renderControlCharacters, 'renderControlCharacters', false,
src/vs/editor/common/config/editorOptions.ts:4641:		{ description: nls.localize('renderControlCharacters', "Controls whether the editor should render control characters.") }
src/vs/editor/common/standalone/standaloneEnums.ts:252:	renderControlCharacters = 82,
src/vs/editor/common/viewLayout/viewLineRenderer.ts:85:	public readonly containsRTL: boolean;
src/vs/editor/common/viewLayout/viewLineRenderer.ts:96:	public readonly renderControlCharacters: boolean;
src/vs/editor/common/viewLayout/viewLineRenderer.ts:111:		containsRTL: boolean,
src/vs/editor/common/viewLayout/viewLineRenderer.ts:122:		renderControlCharacters: boolean,
src/vs/editor/common/viewLayout/viewLineRenderer.ts:131:		this.containsRTL = containsRTL;
src/vs/editor/common/viewLayout/viewLineRenderer.ts:150:		this.renderControlCharacters = renderControlCharacters;
src/vs/editor/common/viewLayout/viewLineRenderer.ts:194:			&& this.containsRTL === other.containsRTL
src/vs/editor/common/viewLayout/viewLineRenderer.ts:203:			&& this.renderControlCharacters === other.renderControlCharacters
src/vs/editor/common/viewLayout/viewLineRenderer.ts:363:	readonly containsRTL: boolean;
src/vs/editor/common/viewLayout/viewLineRenderer.ts:366:	constructor(characterMapping: CharacterMapping, containsRTL: boolean, containsForeignElements: ForeignElementType) {
src/vs/editor/common/viewLayout/viewLineRenderer.ts:368:		this.containsRTL = containsRTL;
src/vs/editor/common/viewLayout/viewLineRenderer.ts:428:		public readonly containsRTL: boolean,
src/vs/editor/common/viewLayout/viewLineRenderer.ts:437:	return new RenderLineOutput2(out.characterMapping, sb.build(), out.containsRTL, out.containsForeignElements);
src/vs/editor/common/viewLayout/viewLineRenderer.ts:452:		public readonly containsRTL: boolean,
src/vs/editor/common/viewLayout/viewLineRenderer.ts:456:		public readonly renderControlCharacters: boolean,
src/vs/editor/common/viewLayout/viewLineRenderer.ts:499:	if (!input.containsRTL) {
src/vs/editor/common/viewLayout/viewLineRenderer.ts:515:		input.containsRTL,
src/vs/editor/common/viewLayout/viewLineRenderer.ts:519:		input.renderControlCharacters
src/vs/editor/common/viewLayout/viewLineRenderer.ts:728:		} else if (strings.isFullWidthCharacter(chCode)) {
src/vs/editor/common/viewLayout/viewLineRenderer.ts:849:	const containsRTL = input.containsRTL;
src/vs/editor/common/viewLayout/viewLineRenderer.ts:853:	const renderControlCharacters = input.renderControlCharacters;
src/vs/editor/common/viewLayout/viewLineRenderer.ts:866:	if (containsRTL) {
src/vs/editor/common/viewLayout/viewLineRenderer.ts:983:						if (renderControlCharacters) {
src/vs/editor/common/viewLayout/viewLineRenderer.ts:999:						if (strings.isFullWidthCharacter(charCode)) {
src/vs/editor/common/viewLayout/viewLineRenderer.ts:1003:						if (renderControlCharacters && charCode < 32) {
src/vs/editor/common/viewLayout/viewLineRenderer.ts:1005:						} else if (renderControlCharacters && charCode === 127) {
src/vs/editor/common/viewLayout/viewLineRenderer.ts:1050:	return new RenderLineOutput(characterMapping, containsRTL, containsForeignElements);
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBuffer.ts:45:	constructor(chunks: StringBuffer[], BOM: string, eol: '\r\n' | '\n', containsRTL: boolean, containsUnusualLineTerminators: boolean, isBasicASCII: boolean, eolNormalized: boolean) {
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBuffer.ts:49:		this._mightContainRTL = containsRTL;
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBuffer.ts:50:		this._mightContainUnusualLineTerminators = containsUnusualLineTerminators;
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBuffer.ts:249:					mightContainRTL = strings.containsRTL(op.text);
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBuffer.ts:253:					mightContainUnusualLineTerminators = strings.containsUnusualLineTerminators(op.text);
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBufferBuilder.ts:21:		private readonly _containsRTL: boolean,
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBufferBuilder.ts:22:		private readonly _containsUnusualLineTerminators: boolean,
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBufferBuilder.ts:58:		const textBuffer = new PieceTreeTextBuffer(chunks, this._bom, eol, this._containsRTL, this._containsUnusualLineTerminators, this._isBasicASCII, this._normalizeEOL);
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBufferBuilder.ts:78:	private containsRTL: boolean;
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBufferBuilder.ts:79:	private containsUnusualLineTerminators: boolean;
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBufferBuilder.ts:93:		this.containsRTL = false;
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBufferBuilder.ts:94:		this.containsUnusualLineTerminators = false;
src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBufferBuilder.ts:147:		if (!this.isBasicASCII && !this.containsRTL) {
editorLayoutProvider.test.ts
lineDecorations.test.ts
linesLayout.test.ts
viewLineRenderer.test.ts
/bin/ls: cannot access 'out': No such file or directory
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
47:    "compile-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-web",
48:    "watch-web": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js watch-web",
51:    "compile-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-build",
52:    "compile-extensions-build": "node --max_old_space_size=4095 ./node_modules/gulp/bin/gulp.js compile-extensions-build",

~~~

**Result 2**

~~~
exit code 0, 0.1s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { CharCode } from 'vs/base/common/charCode';
import * as strings from 'vs/base/common/strings';
import { IViewLineTokens } from 'vs/editor/common/core/lineTokens';
import { IStringBuilder, createStringBuilder } from 'vs/editor/common/core/stringBuilder';
import { LineDecoration, LineDecorationsNormalizer } from 'vs/editor/common/viewLayout/lineDecorations';
import { InlineDecorationType } from 'vs/editor/common/viewModel/viewModel';

export const enum RenderWhitespace {
	None = 0,
	Boundary = 1,
	Selection = 2,
	Trailing = 3,
	All = 4
}

export const enum LinePartMetadata {
	IS_WHITESPACE = 1,
	PSEUDO_BEFORE = 2,
	PSEUDO_AFTER = 4,

	IS_WHITESPACE_MASK = 0b001,
	PSEUDO_BEFORE_MASK = 0b010,
	PSEUDO_AFTER_MASK = 0b100,
}

class LinePart {
	_linePartBrand: void = undefined;

	/**
	 * last char index of this token (not inclusive).
	 */
	public readonly endIndex: number;
	public readonly type: string;
	public readonly metadata: number;

	constructor(endIndex: number, type: string, metadata: number) {
		this.endIndex = endIndex;
		this.type = type;
		this.metadata = metadata;
	}

	public isWhitespace(): boolean {
		return (this.metadata & LinePartMetadata.IS_WHITESPACE_MASK ? true : false);
	}

	public isPseudoAfter(): boolean {
		return (this.metadata & LinePartMetadata.PSEUDO_AFTER_MASK ? true : false);
	}
}

export class LineRange {
	/**
	 * Zero-based offset on which the range starts, inclusive.
	 */
	public readonly startOffset: number;

	/**
	 * Zero-based offset on which the range ends, inclusive.
	 */
	public readonly endOffset: number;

	constructor(startIndex: number, endIndex: number) {
		this.startOffset = startIndex;
		this.endOffset = endIndex;
	}

	public equals(otherLineRange: LineRange) {
		return this.startOffset === otherLineRange.startOffset
			&& this.endOffset === otherLineRange.endOffset;
	}
}

export class RenderLineInput {

	public readonly useMonospaceOptimizations: boolean;
	public readonly canUseHalfwidthRightwardsArrow: boolean;
	public readonly lineContent: string;
	public readonly continuesWithWrappedLine: boolean;
	public readonly isBasicASCII: boolean;
	public readonly containsRTL: boolean;
	public readonly fauxIndentLength: number;
	public readonly lineTokens: IViewLineTokens;
	public readonly lineDecorations: LineDecoration[];
	public readonly tabSize: number;
	public readonly startVisibleColumn: number;
	public readonly spaceWidth: number;
	public readonly renderSpaceWidth: number;
	public readonly renderSpaceCharCode: number;
	public readonly stopRenderingLineAfter: number;
	public readonly renderWhitespace: RenderWhitespace;
	public readonly renderControlCharacters: boolean;
	public readonly fontLigatures: boolean;

	/**
	 * Defined only when renderWhitespace is 'selection'. Selections are non-overlapping,
	 * and ordered by position within the line.
	 */
	public readonly selectionsOnLine: LineRange[] | null;

	constructor(
		useMonospaceOptimizations: boolean,
		canUseHalfwidthRightwardsArrow: boolean,
		lineContent: string,
		continuesWithWrappedLine: boolean,
		isBasicASCII: boolean,
		containsRTL: boolean,
		fauxIndentLength: number,
		lineTokens: IViewLineTokens,
		lineDecorations: LineDecoration[],
		tabSize: number,
		startVisibleColumn: number,
		spaceWidth: number,
		middotWidth: number,
		wsmiddotWidth: number,
		stopRenderingLineAfter: number,
		renderWhitespace: 'none' | 'boundary' | 'selection' | 'trailing' | 'all',
		renderControlCharacters: boolean,
		fontLigatures: boolean,
		selectionsOnLine: LineRange[] | null
	) {
		this.useMonospaceOptimizations = useMonospaceOptimizations;
		this.canUseHalfwidthRightwardsArrow = canUseHalfwidthRightwardsArrow;
		this.lineContent = lineContent;
		this.continuesWithWrappedLine = continuesWithWrappedLine;
		this.isBasicASCII = isBasicASCII;
		this.containsRTL = containsRTL;
		this.fauxIndentLength = fauxIndentLength;
		this.lineTokens = lineTokens;
		this.lineDecorations = lineDecorations.sort(LineDecoration.compare);
		this.tabSize = tabSize;
		this.startVisibleColumn = startVisibleColumn;
		this.spaceWidth = spaceWidth;
		this.stopRenderingLineAfter = stopRenderingLineAfter;
		this.renderWhitespace = (
			renderWhitespace === 'all'
				? RenderWhitespace.All
				: renderWhitespace === 'boundary'
					? RenderWhitespace.Boundary
					: renderWhitespace === 'selection'
						? RenderWhitespace.Selection
						: renderWhitespace === 'trailing'
							? RenderWhitespace.Trailing
							: RenderWhitespace.None
		);
		this.renderControlCharacters = renderControlCharacters;
		this.fontLigatures = fontLigatures;
		this.selectionsOnLine = selectionsOnLine && selectionsOnLine.sort((a, b) => a.startOffset < b.startOffset ? -1 : 1);

		const wsmiddotDiff = Math.abs(wsmiddotWidth - spaceWidth);
		const middotDiff = Math.abs(middotWidth - spaceWidth);
		if (wsmiddotDiff < middotDiff) {
			this.renderSpaceWidth = wsmiddotWidth;
			this.renderSpaceCharCode = 0x2E31; // U+2E31 - WORD SEPARATOR MIDDLE DOT
		} else {
			this.renderSpaceWidth = middotWidth;
			this.renderSpaceCharCode = 0xB7; // U+00B7 - MIDDLE DOT
		}
	}

	private sameSelection(otherSelections: LineRange[] | null): boolean {
		if (this.selectionsOnLine === null) {
			return otherSelections === null;
		}

		if (otherSelections === null) {
			return false;
		}

		if (otherSelections.length !== this.selectionsOnLine.length) {
			return false;
		}

		for (let i = 0; i < this.selectionsOnLine.length; i++) {
			if (!this.selectionsOnLine[i].equals(otherSelections[i])) {
				return false;
			}
		}

		return true;
	}

	public equals(other: RenderLineInput): boolean {
		return (
			this.useMonospaceOptimization
...[18804 characters omitted]...
gSpace = (lastCharCode === CharCode.Space && (prevCharCode !== CharCode.Space && prevCharCode !== CharCode.Tab));
			if (!isSingleTrailingSpace) {
				generateWhitespace = true;
			}
		} else {
			generateWhitespace = true;
		}
	}

	if (generateWhitespace) {
		if (generateLinePartForEachWhitespace) {
			const lastEndIndex = (resultLen > 0 ? result[resultLen - 1].endIndex : fauxIndentLength);
			for (let i = lastEndIndex + 1; i <= len; i++) {
				result[resultLen++] = new LinePart(i, 'mtkw', LinePartMetadata.IS_WHITESPACE);
			}
		} else {
			result[resultLen++] = new LinePart(len, 'mtkw', LinePartMetadata.IS_WHITESPACE);
		}
	} else {
		result[resultLen++] = new LinePart(len, tokenType, 0);
	}

	return result;
}

/**
 * Inline decorations are "merged" on top of tokens.
 * Special care must be taken when multiple inline decorations are at play and they overlap.
 */
function _applyInlineDecorations(lineContent: string, len: number, tokens: LinePart[], _lineDecorations: LineDecoration[]): LinePart[] {
	_lineDecorations.sort(LineDecoration.compare);
	const lineDecorations = LineDecorationsNormalizer.normalize(lineContent, _lineDecorations);
	const lineDecorationsLen = lineDecorations.length;

	let lineDecorationIndex = 0;
	let result: LinePart[] = [], resultLen = 0, lastResultEndIndex = 0;
	for (let tokenIndex = 0, len = tokens.length; tokenIndex < len; tokenIndex++) {
		const token = tokens[tokenIndex];
		const tokenEndIndex = token.endIndex;
		const tokenType = token.type;
		const tokenMetadata = token.metadata;

		while (lineDecorationIndex < lineDecorationsLen && lineDecorations[lineDecorationIndex].startOffset < tokenEndIndex) {
			const lineDecoration = lineDecorations[lineDecorationIndex];

			if (lineDecoration.startOffset > lastResultEndIndex) {
				lastResultEndIndex = lineDecoration.startOffset;
				result[resultLen++] = new LinePart(lastResultEndIndex, tokenType, tokenMetadata);
			}

			if (lineDecoration.endOffset + 1 <= tokenEndIndex) {
				// This line decoration ends before this token ends
				lastResultEndIndex = lineDecoration.endOffset + 1;
				result[resultLen++] = new LinePart(lastResultEndIndex, tokenType + ' ' + lineDecoration.className, tokenMetadata | lineDecoration.metadata);
				lineDecorationIndex++;
			} else {
				// This line decoration continues on to the next token
				lastResultEndIndex = tokenEndIndex;
				result[resultLen++] = new LinePart(lastResultEndIndex, tokenType + ' ' + lineDecoration.className, tokenMetadata | lineDecoration.metadata);
				break;
			}
		}

		if (tokenEndIndex > lastResultEndIndex) {
			lastResultEndIndex = tokenEndIndex;
			result[resultLen++] = new LinePart(lastResultEndIndex, tokenType, tokenMetadata);
		}
	}

	const lastTokenEndIndex = tokens[tokens.length - 1].endIndex;
	if (lineDecorationIndex < lineDecorationsLen && lineDecorations[lineDecorationIndex].startOffset === lastTokenEndIndex) {
		while (lineDecorationIndex < lineDecorationsLen && lineDecorations[lineDecorationIndex].startOffset === lastTokenEndIndex) {
			const lineDecoration = lineDecorations[lineDecorationIndex];
			result[resultLen++] = new LinePart(lastResultEndIndex, lineDecoration.className, lineDecoration.metadata);
			lineDecorationIndex++;
		}
	}

	return result;
}

/**
 * This function is on purpose not split up into multiple functions to allow runtime type inference (i.e. performance reasons).
 * Notice how all the needed data is fully resolved and passed in (i.e. no other calls).
 */
function _renderLine(input: ResolvedRenderLineInput, sb: IStringBuilder): RenderLineOutput {
	const fontIsMonospace = input.fontIsMonospace;
	const canUseHalfwidthRightwardsArrow = input.canUseHalfwidthRightwardsArrow;
	const containsForeignElements = input.containsForeignElements;
	const lineContent = input.lineContent;
	const len = input.len;
	const isOverflowing = input.isOverflowing;
	const parts = input.parts;
	const fauxIndentLength = input.fauxIndentLength;
	const tabSize = input.tabSize;
	const startVisibleColumn = input.startVisibleColumn;
	const containsRTL = input.containsRTL;
	const spaceWidth = input.spaceWidth;
	const renderSpaceCharCode = input.renderSpaceCharCode;
	const renderWhitespace = input.renderWhitespace;
	const renderControlCharacters = input.renderControlCharacters;

	const characterMapping = new CharacterMapping(len + 1, parts.length);
	let lastCharacterMappingDefined = false;

	let charIndex = 0;
	let visibleColumn = startVisibleColumn;
	let charOffsetInPart = 0;

	let partDisplacement = 0;
	let prevPartContentCnt = 0;
	let partAbsoluteOffset = 0;

	if (containsRTL) {
		sb.appendASCIIString('<span dir="ltr">');
	} else {
		sb.appendASCIIString('<span>');
	}

	for (let partIndex = 0, tokensLen = parts.length; partIndex < tokensLen; partIndex++) {
		partAbsoluteOffset += prevPartContentCnt;

		const part = parts[partIndex];
		const partEndIndex = part.endIndex;
		const partType = part.type;
		const partRendersWhitespace = (renderWhitespace !== RenderWhitespace.None && part.isWhitespace());
		const partRendersWhitespaceWithWidth = partRendersWhitespace && !fontIsMonospace && (partType === 'mtkw'/*only whitespace*/ || !containsForeignElements);
		const partIsEmptyAndHasPseudoAfter = (charIndex === partEndIndex && part.isPseudoAfter());
		charOffsetInPart = 0;

		sb.appendASCIIString('<span class="');
		sb.appendASCIIString(partRendersWhitespaceWithWidth ? 'mtkz' : partType);
		sb.appendASCII(CharCode.DoubleQuote);

		if (partRendersWhitespace) {

			let partContentCnt = 0;
			{
				let _charIndex = charIndex;
				let _visibleColumn = visibleColumn;

				for (; _charIndex < partEndIndex; _charIndex++) {
					const charCode = lineContent.charCodeAt(_charIndex);
					const charWidth = (charCode === CharCode.Tab ? (tabSize - (_visibleColumn % tabSize)) : 1) | 0;
					partContentCnt += charWidth;
					if (_charIndex >= fauxIndentLength) {
						_visibleColumn += charWidth;
					}
				}
			}

			if (partRendersWhitespaceWithWidth) {
				sb.appendASCIIString(' style="width:');
				sb.appendASCIIString(String(spaceWidth * partContentCnt));
				sb.appendASCIIString('px"');
			}
			sb.appendASCII(CharCode.GreaterThan);

			for (; charIndex < partEndIndex; charIndex++) {
				characterMapping.setColumnInfo(charIndex + 1, partIndex - partDisplacement, charOffsetInPart, partAbsoluteOffset);
				partDisplacement = 0;
				const charCode = lineContent.charCodeAt(charIndex);
				let charWidth: number;

				if (charCode === CharCode.Tab) {
					charWidth = (tabSize - (visibleColumn % tabSize)) | 0;

					if (!canUseHalfwidthRightwardsArrow || charWidth > 1) {
						sb.write1(0x2192); // RIGHTWARDS ARROW
					} else {
						sb.write1(0xFFEB); // HALFWIDTH RIGHTWARDS ARROW
					}
					for (let space = 2; space <= charWidth; space++) {
						sb.write1(0xA0); // &nbsp;
					}

				} else { // must be CharCode.Space
					charWidth = 1;

					sb.write1(renderSpaceCharCode); // &middot; or word separator middle dot
				}

				charOffsetInPart += charWidth;
				if (charIndex >= fauxIndentLength) {
					visibleColumn += charWidth;
				}
			}

			prevPartContentCnt = partContentCnt;

		} else {

			let partContentCnt = 0;

			sb.appendASCII(CharCode.GreaterThan);

			for (; charIndex < partEndIndex; charIndex++) {
				characterMapping.setColumnInfo(charIndex + 1, partIndex - partDisplacement, charOffsetInPart, partAbsoluteOffset);
				partDisplacement = 0;
				const charCode = lineContent.charCodeAt(charIndex);

				let producedCharacters = 1;
				let charWidth = 1;

				switch (charCode) {
					case CharCode.Tab:
						producedCharacters = (tabSize - (visibleColumn % tabSize));
						charWidth = producedCharacters;
						for (let space = 1; space <= producedCharacters; space++) {
							sb.write1(0xA0); // &nbsp;
						}
						break;

					case CharCode.Space:
						sb.write1(0xA0); // &nbsp;
						break;

					case CharCode.LessThan:
						sb.appendASCIIString('&lt;');
						break;

					case CharCode.GreaterThan:
						sb.appendASCIIString('&gt;');
						break;

					case CharCode.Ampersand:
						sb.appendASCIIString('&amp;');
						break;

					case CharCode.Null:
						if (renderControlCharacters) {
							// See https://unicode-table.com/en/blocks/control-pictures/
							sb.write1(9216);
						} else {
							sb.appendASCIIString('&#00;');
						}
						break;

					case CharCode.UTF8_BOM:
					case CharCode.LINE_SEPARATOR:
					case CharCode.PARAGRAPH_SEPARATOR:
					case CharCode.NEXT_LINE:
						sb.write1(0xFFFD);
						break;

					default:
						if (strings.isFullWidthCharacter(charCode)) {
							charWidth++;
						}
						// See https://unicode-table.com/en/blocks/control-pictures/
						if (renderControlCharacters && charCode < 32) {
							sb.write1(9216 + charCode);
						} else if (renderControlCharacters && charCode === 127) {
							// DEL
							sb.write1(9249);
						} else {
							sb.write1(charCode);
						}
				}

				charOffsetInPart += producedCharacters;
				partContentCnt += producedCharacters;
				if (charIndex >= fauxIndentLength) {
					visibleColumn += charWidth;
				}
			}

			prevPartContentCnt = partContentCnt;
		}

		if (partIsEmptyAndHasPseudoAfter) {
			partDisplacement++;
		} else {
			partDisplacement = 0;
		}

		if (charIndex >= len && !lastCharacterMappingDefined && part.isPseudoAfter()) {
			lastCharacterMappingDefined = true;
			characterMapping.setColumnInfo(charIndex + 1, partIndex, charOffsetInPart, partAbsoluteOffset);
		}

		sb.appendASCIIString('</span>');

	}

	if (!lastCharacterMappingDefined) {
		// When getting client rects for the last character, we will position the
		// text range at the end of the span, insteaf of at the beginning of next span
		characterMapping.setColumnInfo(len + 1, parts.length - 1, charOffsetInPart, partAbsoluteOffset);
	}

	if (isOverflowing) {
		sb.appendASCIIString('<span>&hellip;</span>');
	}

	sb.appendASCIIString('</span>');

	return new RenderLineOutput(characterMapping, containsRTL, containsForeignElements);
}

~~~

#### 3. bash

~~~
cd /testbed; grep -n "test(\|suite(\|ontrol" src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts; git log --oneline -8 -- src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts
~~~

**Result 3**

~~~
exit code 0, 0.3s
26:suite('viewLineRenderer.renderLine', () => {
56:	test('replaces spaces', () => {
62:	test('escapes HTML markup', () => {
68:	test('replaces some bad characters', () => {
74:	test('handles tabs', () => {
109:	test('empty line', () => {
113:	test('uses part type', () => {
119:	test('two parts', () => {
125:	test('overflow', () => {
186:	test('typical line', () => {
262:	test('issue #2255: Weird line rendering part 1', () => {
329:	test('issue #2255: Weird line rendering part 2', () => {
396:	test('issue #91178: after decoration type shown before cursor', () => {
456:	test('issue microsoft/monaco-editor#280: Improved source code rendering for RTL languages', () => {
499:	test('issue #6885: Splits large tokens', () => {
603:	test('issue #21476: Does not split large tokens when ligatures are on', () => {
649:	test('issue #20624: Unaligned surrogate pairs are corrupted at multiples of 50 columns', () => {
680:	test('issue #6885: Does not split large tokens in RTL text', () => {
711:	test('issue #95685: Uses unicode replacement character for Paragraph Separator', () => {
741:	test('issue #19673: Monokai Theme bad-highlighting in line wrap', () => {
846:suite('viewLineRenderer.renderLine 2', () => {
874:	test('issue #18616: Inline decorations ending at the text length are no longer rendered', () => {
909:	test('issue #19207: Link in Monokai is not rendered correctly', () => {
958:	test('createLineParts simple', () => {
975:	test('createLineParts simple two tokens', () => {
994:	test('createLineParts render whitespace - 4 leading spaces', () => {
1016:	test('createLineParts render whitespace - 8 leading spaces', () => {
1040:	test('createLineParts render whitespace - 2 leading tabs', () => {
1063:	test('createLineParts render whitespace - mixed leading spaces and tabs', () => {
1091:	test('createLineParts render whitespace skips faux indent', () => {
1118:	test('createLineParts does not emit width for monospace fonts', () => {
1142:	test('createLineParts render whitespace in middle but not for one space', () => {
1168:	test('createLineParts render whitespace for all in middle', () => {
1193:	test('createLineParts render whitespace for selection with no selections', () => {
1215:	test('createLineParts render whitespace for selection with whole line selection', () => {
1240:	test('createLineParts render whitespace for selection with selection spanning part of whitespace', () => {
1264:	test('createLineParts render whitespace for selection with multiple selections', () => {
1289:	test('createLineParts render whitespace for selection with multiple, initially unsorted selections', () => {
1313:	test('createLineParts render whitespace for selection with selections next to each other', () => {
1334:	test('createLineParts render whitespace for trailing with leading, inner, and without trailing whitespace', () => {
1356:	test('createLineParts render whitespace for trailing with leading, inner, and trailing whitespace', () => {
1379:	test('createLineParts render whitespace for trailing with 8 leading and 8 trailing whitespaces', () => {
1403:	test('createLineParts render whitespace for trailing with line containing only whitespaces', () => {
1423:	test('createLineParts can handle unsorted inline decorations', () => {
1468:	test('issue #11485: Visible whitespace conflicts with before decorator attachment', () => {
1504:	test('issue #32436: Non-monospace font + visible whitespace + After decorator causes line to "jump"', () => {
1541:	test('issue #30133: Empty lines don\'t render inline decorations', () => {
1576:	test('issue #37208: Collapsing bullet point containing emoji in Markdown document results in [??] character', () => {
1610:	test('issue #37401 #40127: Allow both before and after decorations on empty line', () => {
1647:	test('issue #118759: enable multiple text editor decorations in empty lines', () => {
1688:	test('issue #38935: GitLens end-of-line blame no longer rendering', () => {
1725:	test('issue #22832: Consider fullwidth characters when rendering tabs', () => {
1758:	test('issue #22832: Consider fullwidth characters when rendering tabs (render whitespace)', () => {
1797:	test('issue #22352: COMBINING ACUTE ACCENT (U+0301)', () => {
1830:	test('issue #22352: Partially Broken Complex Script Rendering of Tamil', () => {
1865:	test('issue #42700: Hindi characters are not being rendered properly', () => {
1900:	test('issue #38123: editor.renderWhitespace: "boundary" renders whitespace at line wrap point when line is wrapped', () => {
1932:	test('issue #33525: Long line with ligatures takes a long time to paint decorations', () => {
1968:	test('issue #33525: Long line with ligatures takes a long time to paint decorations - not possible', () => {
2000:	test('issue #91936: Semantic token color highlighting fails on line with selected text', () => {
2085:	test('issue #119416: Delete Control Character (U+007F / &#127;) displayed as space', () => {
2117:	test('issue #124038: Multiple end-of-line text decorations get merged', () => {
2194:	test('getColumnOfLinePartOffset 1 - simple text', () => {
2217:	test('getColumnOfLinePartOffset 2 - regular JS', () => {
2249:	test('getColumnOfLinePartOffset 3 - tab with tab size 6', () => {
2267:	test('getColumnOfLinePartOffset 4 - once indented line, tab size 4', () => {
2293:	test('getColumnOfLinePartOffset 5 - twice indented line, tab size 4', () => {
d6db1362ea4 Add `CharacterMapping.setColumnInfo`
4202b755bef Add `CharacterMapping.getColumn`
c4b1317d2ef Simplify tests
f715b7de974 Minor renames
4dcb02fea1f Pass in column to `CharacterMapping.getAbsoluteOffset`
e1b5d625b08 Improve `CharacterMapping` API
2d80cb75c4b Fixes #124038: Render a `<span>` for each `::after` decoration at end of line
4c29fa41c6d Fixes #119416: Use control pictures for NULL and DEL when renderControlCharacters is on

~~~

#### 4. view

~~~
{
 "path": "src/vs/editor/common/viewLayout/viewLineRenderer.ts",
 "start": 184,
 "end": 780
}
~~~

**Result 4**

~~~
src/vs/editor/common/viewLayout/viewLineRenderer.ts, lines 184-780 of 1051
184			return true;
185		}
186
187		public equals(other: RenderLineInput): boolean {
188			return (
189				this.useMonospaceOptimizations === other.useMonospaceOptimizations
190				&& this.canUseHalfwidthRightwardsArrow === other.canUseHalfwidthRightwardsArrow
191				&& this.lineContent === other.lineContent
192				&& this.continuesWithWrappedLine === other.continuesWithWrappedLine
193				&& this.isBasicASCII === other.isBasicASCII
194				&& this.containsRTL === other.containsRTL
195				&& this.fauxIndentLength === other.fauxIndentLength
196				&& this.tabSize === other.tabSize
197				&& this.startVisibleColumn === other.startVisibleColumn
198				&& this.spaceWidth === other.spaceWidth
199				&& this.renderSpaceWidth === other.renderSpaceWidth
200				&& this.renderSpaceCharCode === other.renderSpaceCharCode
201				&& this.stopRenderingLineAfter === other.stopRenderingLineAfter
202				&& this.renderWhitespace === other.renderWhitespace
203				&& this.renderControlCharacters === other.renderControlCharacters
204				&& this.fontLigatures === other.fontLigatures
205				&& LineDecoration.equalsArr(this.lineDecorations, other.lineDecorations)
206				&& this.lineTokens.equals(other.lineTokens)
207				&& this.sameSelection(other.selectionsOnLine)
208			);
209		}
210	}
211
212	export const enum CharacterMappingConstants {
213		PART_INDEX_MASK = 0b11111111111111110000000000000000,
214		CHAR_INDEX_MASK = 0b00000000000000001111111111111111,
215
216		CHAR_INDEX_OFFSET = 0,
217		PART_INDEX_OFFSET = 16
218	}
219
220	export class DomPosition {
221		constructor(
222			public readonly partIndex: number,
223			public readonly charIndex: number
224		) { }
225	}
226
227	/**
228	 * Provides a both direction mapping between a line's character and its rendered position.
229	 */
230	export class CharacterMapping {
231
232		private static getPartIndex(partData: number): number {
233			return (partData & CharacterMappingConstants.PART_INDEX_MASK) >>> CharacterMappingConstants.PART_INDEX_OFFSET;
234		}
235
236		private static getCharIndex(partData: number): number {
237			return (partData & CharacterMappingConstants.CHAR_INDEX_MASK) >>> CharacterMappingConstants.CHAR_INDEX_OFFSET;
238		}
239
240		public readonly length: number;
241		private readonly _data: Uint32Array;
242		private readonly _absoluteOffsets: Uint32Array;
243
244		constructor(length: number, partCount: number) {
245			this.length = length;
246			this._data = new Uint32Array(this.length);
247			this._absoluteOffsets = new Uint32Array(this.length);
248		}
249
250		public setColumnInfo(column: number, partIndex: number, charIndex: number, partAbsoluteOffset: number): void {
251			const partData = (
252				(partIndex << CharacterMappingConstants.PART_INDEX_OFFSET)
253				| (charIndex << CharacterMappingConstants.CHAR_INDEX_OFFSET)
254			) >>> 0;
255			this._data[column - 1] = partData;
256			this._absoluteOffsets[column - 1] = partAbsoluteOffset + charIndex;
257		}
258
259		public getAbsoluteOffset(column: number): number {
260			if (this._absoluteOffsets.length === 0) {
261				// No characters on this line
262				return 0;
263			}
264			return this._absoluteOffsets[column - 1];
265		}
266
267		private charOffsetToPartData(charOffset: number): number {
268			if (this.length === 0) {
269				return 0;
270			}
271			if (charOffset < 0) {
272				return this._data[0];
273			}
274			if (charOffset >= this.length) {
275				return this._data[this.length - 1];
276			}
277			return this._data[charOffset];
278		}
279
280		public getDomPosition(column: number): DomPosition {
281			const partData = this.charOffsetToPartData(column - 1);
282			const partIndex = CharacterMapping.getPartIndex(partData);
283			const charIndex = CharacterMapping.getCharIndex(partData);
284			return new DomPosition(partIndex, charIndex);
285		}
286
287		public getColumn(domPosition: DomPosition, partLength: number): number {
288			const charOffset = this.partDataToCharOffset(domPosition.partIndex, partLength, domPosition.charIndex);
289			return charOffset + 1;
290		}
291
292		private partDataToCharOffset(partIndex: number, partLength: number, charIndex: number): number {
293			if (this.length === 0) {
294				return 0;
295			}
296
297			let searchEntry = (
298				(partIndex << CharacterMappingConstants.PART_INDEX_OFFSET)
299				| (charIndex << CharacterMappingConstants.CHAR_INDEX_OFFSET)
300			) >>> 0;
301
302			let min = 0;
303			let max = this.length - 1;
304			while (min + 1 < max) {
305				let mid = ((min + max) >>> 1);
306				let midEntry = this._data[mid];
307				if (midEntry === searchEntry) {
308					return mid;
309				} else if (midEntry > searchEntry) {
310					max = mid;
311				} else {
312					min = mid;
313				}
314			}
315
316			if (min === max) {
317				return min;
318			}
319
320			let minEntry = this._data[min];
321			let maxEntry = this._data[max];
322
323			if (minEntry === searchEntry) {
324				return min;
325			}
326			if (maxEntry === searchEntry) {
327				return max;
328			}
329
330			let minPartIndex = CharacterMapping.getPartIndex(minEntry);
331			let minCharIndex = CharacterMapping.getCharIndex(minEntry);
332
333			let maxPartIndex = CharacterMapping.getPartIndex(maxEntry);
334			let maxCharIndex: number;
335
336			if (minPartIndex !== maxPartIndex) {
337				// sitting between parts
338				maxCharIndex = partLength;
339			} else {
340				maxCharIndex = CharacterMapping.getCharIndex(maxEntry);
341			}
342
343			let minEntryDistance = charIndex - minCharIndex;
344			let maxEntryDistance = maxCharIndex - charIndex;
345
346			if (minEntryDistance <= maxEntryDistance) {
347				return min;
348			}
349			return max;
350		}
351	}
352
353	export const enum ForeignElementType {
354		None = 0,
355		Before = 1,
356		After = 2
357	}
358
359	export class RenderLineOutput {
360		_renderLineOutputBrand: void = undefined;
361
362		readonly characterMapping: CharacterMapping;
363		readonly containsRTL: boolean;
364		readonly containsForeignElements: ForeignElementType;
365
366		constructor(characterMapping: CharacterMapping, containsRTL: boolean, containsForeignElements: ForeignElementType) {
367			this.characterMapping = characterMapping;
368			this.containsRTL = containsRTL;
369			this.containsForeignElements = containsForeignElements;
370		}
371	}
372
373	export function renderViewLine(input: RenderLineInput, sb: IStringBuilder): RenderLineOutput {
374		if (input.lineContent.length === 0) {
375
376			if (input.lineDecorations.length > 0) {
377				// This line is empty, but it contains inline decorations
378				sb.appendASCIIString(`<span>`);
379
380				let beforeCount = 0;
381				let afterCount = 0;
382				let containsForeignElements = ForeignElementType.None;
383				for (const lineDecoration of input.lineDecorations) {
384					if (lineDecoration.type === InlineDecorationType.Before || lineDecoration.type === InlineDecorationType.After) {
385						sb.appendASCIIString(`<span class="`);
386						sb.appendASCIIString(lineDecoration.className);
387						sb.appendASCIIString(`"></span>`);
388
389						if (lineDecoration.type === InlineDecorationType.Before) {
390							containsForeignElements |= ForeignElementType.Before;
391							beforeCount++;
392						}
393						if (lineDecoration.type === InlineDecorationType.After) {
394							containsForeignElements |= ForeignElementType.After;
395							afterCount++;
396						}
397					}
398				}
399
400				sb.appendASCIIString(`</span>`);
401
402				const characterMapping = new CharacterMapping(1, beforeCount + afterCount);
403				characterMapping.setColumnInfo(1, beforeCount, 0, 0);
404
405				return new RenderLineOutput(
406					characterMapping,
407					false,
408					containsForeignElements
409				);
410			}
411
412			// completely empty line
413			sb.appendASCIIString('<span><span></span></span>');
414			return new RenderLineOutput(
415				new CharacterMapping(0, 0),
416				false,
417				ForeignElementType.None
418			);
419		}
420
421		return _renderLine(resolveRenderLineInput(input), sb);
422	}
423
424	export class RenderLineOutput2 {
425		constructor(
426			public readonly characterMapping: CharacterMapping,
427			public readonly html: string,
428			public readonly containsRTL: boolean,
429			public readonly containsForeignElements: ForeignElementType
430		) {
431		}
432	}
433
434	export function renderViewLine2(input: RenderLineInput): RenderLineOutput2 {
435		let sb = createStringBuilder(10000);
436		let out = renderViewLine(input, sb);
437		return new RenderLineOutput2(out.characterMapping, sb.build(), out.containsRTL, out.containsForeignElements);
438	}
439
440	class ResolvedRenderLineInput {
441		constructor(
442			public readonly fontIsMonospace: boolean,
443			public readonly canUseHalfwidthRightwardsArrow: boolean,
444			public readonly lineContent: string,
445			public readonly len: number,
446			public readonly isOverflowing: boolean,
447			public readonly parts: LinePart[],
448			public readonly containsForeignElements: ForeignElementType,
449			public readonly fauxIndentLength: number,
450			public readonly tabSize: number,
451			public readonly startVisibleColumn: number,
452			public readonly containsRTL: boolean,
453			public readonly spaceWidth: number,
454			public readonly renderSpaceCharCode: number,
455			public readonly renderWhitespace: RenderWhitespace,
456			public readonly renderControlCharacters: boolean,
457		) {
458			//
459		}
460	}
461
462	function resolveRenderLineInput(input: RenderLineInput): ResolvedRenderLineInput {
463		const lineContent = input.lineContent;
464
465		let isOverflowing: boolean;
466		let len: number;
467
468		if (input.stopRenderingLineAfter !== -1 && input.stopRenderingLineAfter < lineContent.length) {
469			isOverflowing = true;
470			len = input.stopRenderingLineAfter;
471		} else {
472			isOverflowing = false;
473			len = lineContent.length;
474		}
475
476		let tokens = transformAndRemoveOverflowing(input.lineTokens, input.fauxIndentLength, len);
477		if (input.renderWhitespace === RenderWhitespace.All ||
478			input.renderWhitespace === RenderWhitespace.Boundary ||
479			(input.renderWhitespace === RenderWhitespace.Selection && !!input.selectionsOnLine) ||
480			input.renderWhitespace === RenderWhitespace.Trailing) {
481
482			tokens = _applyRenderWhitespace(input, lineContent, len, tokens);
483		}
484		let containsForeignElements = ForeignElementType.None;
485		if (input.lineDecorations.length > 0) {
486			for (let i = 0, len = input.lineDecorations.length; i < len; i++) {
487				const lineDecoration = input.lineDecorations[i];
488				if (lineDecoration.type === InlineDecorationType.RegularAffectingLetterSpacing) {
489					// Pretend there are foreign elements... although not 100% accurate.
490					containsForeignElements |= ForeignElementType.Before;
491				} else if (lineDecoration.type === InlineDecorationType.Before) {
492					containsForeignElements |= ForeignElementType.Before;
493				} else if (lineDecoration.type === InlineDecorationType.After) {
494					containsForeignElements |= ForeignElementType.After;
495				}
496			}
497			tokens = _applyInlineDecorations(lineContent, len, tokens, input.lineDecorations);
498		}
499		if (!input.containsRTL) {
500			// We can never split RTL text, as it ruins the rendering
501			tokens = splitLargeTokens(lineContent, tokens, !input.isBasicASCII || input.fontLigatures);
502		}
503
504		return new ResolvedRenderLineInput(
505			input.useMonospaceOptimizations,
506			input.canUseHalfwidthRightwardsArrow,
507			lineContent,
508			len,
509			isOverflowing,
510			tokens,
511			containsForeignElements,
512			input.fauxIndentLength,
513			input.tabSize,
514			input.startVisibleColumn,
515			input.containsRTL,
516			input.spaceWidth,
517			input.renderSpaceCharCode,
518			input.renderWhitespace,
519			input.renderControlCharacters
520		);
521	}
522
523	/**
524	 * In the rendering phase, characters are always looped until token.endIndex.
525	 * Ensure that all tokens end before `len` and the last one ends precisely at `len`.
526	 */
527	function transformAndRemoveOverflowing(tokens: IViewLineTokens, fauxIndentLength: number, len: number): LinePart[] {
528		let result: LinePart[] = [], resultLen = 0;
529
530		// The faux indent part of the line should have no token type
531		if (fauxIndentLength > 0) {
532			result[resultLen++] = new LinePart(fauxIndentLength, '', 0);
533		}
534
535		for (let tokenIndex = 0, tokensLen = tokens.getCount(); tokenIndex < tokensLen; tokenIndex++) {
536			const endIndex = tokens.getEndOffset(tokenIndex);
537			if (endIndex <= fauxIndentLength) {
538				// The faux indent part of the line should have no token type
539				continue;
540			}
541			const type = tokens.getClassName(tokenIndex);
542			if (endIndex >= len) {
543				result[resultLen++] = new LinePart(len, type, 0);
544				break;
545			}
546			result[resultLen++] = new LinePart(endIndex, type, 0);
547		}
548
549		return result;
550	}
551
552	/**
553	 * written as a const enum to get value inlining.
554	 */
555	const enum Constants {
556		LongToken = 50
557	}
558
559	/**
560	 * See https://github.com/microsoft/vscode/issues/6885.
561	 * It appears that having very large spans causes very slow reading of character positions.
562	 * So here we try to avoid that.
563	 */
564	function splitLargeTokens(lineContent: string, tokens: LinePart[], onlyAtSpaces: boolean): LinePart[] {
565		let lastTokenEndIndex = 0;
566		let result: LinePart[] = [], resultLen = 0;
567
568		if (onlyAtSpaces) {
569			// Split only at spaces => we need to walk each character
570			for (let i = 0, len = tokens.length; i < len; i++) {
571				const token = tokens[i];
572				const tokenEndIndex = token.endIndex;
573				if (lastTokenEndIndex + Constants.LongToken < tokenEndIndex) {
574					const tokenType = token.type;
575					const tokenMetadata = token.metadata;
576
577					let lastSpaceOffset = -1;
578					let currTokenStart = lastTokenEndIndex;
579					for (let j = lastTokenEndIndex; j < tokenEndIndex; j++) {
580						if (lineContent.charCodeAt(j) === CharCode.Space) {
581							lastSpaceOffset = j;
582						}
583						if (lastSpaceOffset !== -1 && j - currTokenStart >= Constants.LongToken) {
584							// Split at `lastSpaceOffset` + 1
585							result[resultLen++] = new LinePart(lastSpaceOffset + 1, tokenType, tokenMetadata);
586							currTokenStart = lastSpaceOffset + 1;
587							lastSpaceOffset = -1;
588						}
589					}
590					if (currTokenStart !== tokenEndIndex) {
591						result[resultLen++] = new LinePart(tokenEndIndex, tokenType, tokenMetadata);
592					}
593				} else {
594					result[resultLen++] = token;
595				}
596
597				lastTokenEndIndex = tokenEndIndex;
598			}
599		} else {
600			// Split anywhere => we don't need to walk each character
601			for (let i = 0, len = tokens.length; i < len; i++) {
602				const token = tokens[i];
603				const tokenEndIndex = token.endIndex;
604				let diff = (tokenEndIndex - lastTokenEndIndex);
605				if (diff > Constants.LongToken) {
606					const tokenType = token.type;
607					const tokenMetadata = token.metadata;
608					const piecesCount = Math.ceil(diff / Constants.LongToken);
609					for (let j = 1; j < piecesCount; j++) {
610						let pieceEndIndex = lastTokenEndIndex + (j * Constants.LongToken);
611						result[resultLen++] = new LinePart(pieceEndIndex, tokenType, tokenMetadata);
612					}
613					result[resultLen++] = new LinePart(tokenEndIndex, tokenType, tokenMetadata);
614				} else {
615					result[resultLen++] = token;
616				}
617				lastTokenEndIndex = tokenEndIndex;
618			}
619		}
620
621		return result;
622	}
623
624	/**
625	 * Whitespace is rendered by "replacing" tokens with a special-purpose `mtkw` type that is later recognized in the rendering phase.
626	 * Moreover, a token is created for every visual indent because on some fonts the glyphs used for rendering whitespace (&rarr; or &middot;) do not have the same width as &nbsp;.
627	 * The rendering phase will generate `style="width:..."` for these tokens.
628	 */
629	function _applyRenderWhitespace(input: RenderLineInput, lineContent: string, len: number, tokens: LinePart[]): LinePart[] {
630
631		const continuesWithWrappedLine = input.continuesWithWrappedLine;
632		const fauxIndentLength = input.fauxIndentLength;
633		const tabSize = input.tabSize;
634		const startVisibleColumn = input.startVisibleColumn;
635		const useMonospaceOptimizations = input.useMonospaceOptimizations;
636		const selections = input.selectionsOnLine;
637		const onlyBoundary = (input.renderWhitespace === RenderWhitespace.Boundary);
638		const onlyTrailing = (input.renderWhitespace === RenderWhitespace.Trailing);
639		const generateLinePartForEachWhitespace = (input.renderSpaceWidth !== input.spaceWidth);
640
641		let result: LinePart[] = [], resultLen = 0;
642		let tokenIndex = 0;
643		let tokenType = tokens[tokenIndex].type;
644		let tokenEndIndex = tokens[tokenIndex].endIndex;
645		const tokensLength = tokens.length;
646
647		let lineIsEmptyOrWhitespace = false;
648		let firstNonWhitespaceIndex = strings.firstNonWhitespaceIndex(lineContent);
649		let lastNonWhitespaceIndex: number;
650		if (firstNonWhitespaceIndex === -1) {
651			lineIsEmptyOrWhitespace = true;
652			firstNonWhitespaceIndex = len;
653			lastNonWhitespaceIndex = len;
654		} else {
655			lastNonWhitespaceIndex = strings.lastNonWhitespaceIndex(lineContent);
656		}
657
658		let wasInWhitespace = false;
659		let currentSelectionIndex = 0;
660		let currentSelection = selections && selections[currentSelectionIndex];
661		let tmpIndent = startVisibleColumn % tabSize;
662		for (let charIndex = fauxIndentLength; charIndex < len; charIndex++) {
663			const chCode = lineContent.charCodeAt(charIndex);
664
665			if (currentSelection && charIndex >= currentSelection.endOffset) {
666				currentSelectionIndex++;
667				currentSelection = selections && selections[currentSelectionIndex];
668			}
669
670			let isInWhitespace: boolean;
671			if (charIndex < firstNonWhitespaceIndex || charIndex > lastNonWhitespaceIndex) {
672				// in leading or trailing whitespace
673				isInWhitespace = true;
674			} else if (chCode === CharCode.Tab) {
675				// a tab character is rendered both in all and boundary cases
676				isInWhitespace = true;
677			} else if (chCode === CharCode.Space) {
678				// hit a space character
679				if (onlyBoundary) {
680					// rendering only boundary whitespace
681					if (wasInWhitespace) {
682						isInWhitespace = true;
683					} else {
684						const nextChCode = (charIndex + 1 < len ? lineContent.charCodeAt(charIndex + 1) : CharCode.Null);
685						isInWhitespace = (nextChCode === CharCode.Space || nextChCode === CharCode.Tab);
686					}
687				} else {
688					isInWhitespace = true;
689				}
690			} else {
691				isInWhitespace = false;
692			}
693
694			// If rendering whitespace on selection, check that the charIndex falls within a selection
695			if (isInWhitespace && selections) {
696				isInWhitespace = !!currentSelection && currentSelection.startOffset <= charIndex && currentSelection.endOffset > charIndex;
697			}
698
699			// If rendering only trailing whitespace, check that the charIndex points to trailing whitespace.
700			if (isInWhitespace && onlyTrailing) {
701				isInWhitespace = lineIsEmptyOrWhitespace || charIndex > lastNonWhitespaceIndex;
702			}
703
704			if (wasInWhitespace) {
705				// was in whitespace token
706				if (!isInWhitespace || (!useMonospaceOptimizations && tmpIndent >= tabSize)) {
707					// leaving whitespace token or entering a new indent
708					if (generateLinePartForEachWhitespace) {
709						const lastEndIndex = (resultLen > 0 ? result[resultLen - 1].endIndex : fauxIndentLength);
710						for (let i = lastEndIndex + 1; i <= charIndex; i++) {
711							result[resultLen++] = new LinePart(i, 'mtkw', LinePartMetadata.IS_WHITESPACE);
712						}
713					} else {
714						result[resultLen++] = new LinePart(charIndex, 'mtkw', LinePartMetadata.IS_WHITESPACE);
715					}
716					tmpIndent = tmpIndent % tabSize;
717				}
718			} else {
719				// was in regular token
720				if (charIndex === tokenEndIndex || (isInWhitespace && charIndex > fauxIndentLength)) {
721					result[resultLen++] = new LinePart(charIndex, tokenType, 0);
722					tmpIndent = tmpIndent % tabSize;
723				}
724			}
725
726			if (chCode === CharCode.Tab) {
727				tmpIndent = tabSize;
728			} else if (strings.isFullWidthCharacter(chCode)) {
729				tmpIndent += 2;
730			} else {
731				tmpIndent++;
732			}
733
734			wasInWhitespace = isInWhitespace;
735
736			while (charIndex === tokenEndIndex) {
737				tokenIndex++;
738				if (tokenIndex < tokensLength) {
739					tokenType = tokens[tokenIndex].type;
740					tokenEndIndex = tokens[tokenIndex].endIndex;
741				} else {
742					break;
743				}
744			}
745		}
746
747		let generateWhitespace = false;
748		if (wasInWhitespace) {
749			// was in whitespace token
750			if (continuesWithWrappedLine && onlyBoundary) {
751				let lastCharCode = (len > 0 ? lineContent.charCodeAt(len - 1) : CharCode.Null);
752				let prevCharCode = (len > 1 ? lineContent.charCodeAt(len - 2) : CharCode.Null);
753				let isSingleTrailingSpace = (lastCharCode === CharCode.Space && (prevCharCode !== CharCode.Space && prevCharCode !== CharCode.Tab));
754				if (!isSingleTrailingSpace) {
755					generateWhitespace = true;
756				}
757			} else {
758				generateWhitespace = true;
759			}
760		}
761
762		if (generateWhitespace) {
763			if (generateLinePartForEachWhitespace) {
764				const lastEndIndex = (resultLen > 0 ? result[resultLen - 1].endIndex : fauxIndentLength);
765				for (let i = lastEndIndex + 1; i <= len; i++) {
766					result[resultLen++] = new LinePart(i, 'mtkw', LinePartMetadata.IS_WHITESPACE);
767				}
768			} else {
769				result[resultLen++] = new LinePart(len, 'mtkw', LinePartMetadata.IS_WHITESPACE);
770			}
771		} else {
772			result[resultLen++] = new LinePart(len, tokenType, 0);
773		}
774
775		return result;
776	}
777
778	/**
779	 * Inline decorations are "merged" on top of tokens.
780	 * Special care must be taken when multiple inline decorations are at play and they overlap.
~~~

#### 5. bash

~~~
cd /testbed; sed -n 1,75p src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts; sed -n 440,500p src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts; sed -n 675,740p src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts; sed -n 2080,2192p src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import { CharCode } from 'vs/base/common/charCode';
import * as strings from 'vs/base/common/strings';
import { IViewLineTokens } from 'vs/editor/common/core/lineTokens';
import { MetadataConsts } from 'vs/editor/common/modes';
import { LineDecoration } from 'vs/editor/common/viewLayout/lineDecorations';
import { CharacterMapping, RenderLineInput, renderViewLine2 as renderViewLine, LineRange, DomPosition } from 'vs/editor/common/viewLayout/viewLineRenderer';
import { InlineDecorationType } from 'vs/editor/common/viewModel/viewModel';
import { ViewLineToken, ViewLineTokens } from 'vs/editor/test/common/core/viewLineToken';

function createViewLineTokens(viewLineTokens: ViewLineToken[]): IViewLineTokens {
	return new ViewLineTokens(viewLineTokens);
}

function createPart(endIndex: number, foreground: number): ViewLineToken {
	return new ViewLineToken(endIndex, (
		foreground << MetadataConsts.FOREGROUND_OFFSET
	) >>> 0);
}

suite('viewLineRenderer.renderLine', () => {

	function assertCharacterReplacement(lineContent: string, tabSize: number, expected: string, expectedCharOffsetInPart: number[]): void {
		const _actual = renderViewLine(new RenderLineInput(
			false,
			true,
			lineContent,
			false,
			strings.isBasicASCII(lineContent),
			false,
			0,
			createViewLineTokens([new ViewLineToken(lineContent.length, 0)]),
			[],
			tabSize,
			0,
			0,
			0,
			0,
			-1,
			'none',
			false,
			false,
			null
		));

		assert.strictEqual(_actual.html, '<span><span class="mtk0">' + expected + '</span></span>');
		const info = expectedCharOffsetInPart.map<CharacterMappingInfo>((absoluteOffset) => [absoluteOffset, [0, absoluteOffset]]);
		assertCharacterMapping3(_actual.characterMapping, info);
	}

	test('replaces spaces', () => {
		assertCharacterReplacement(' ', 4, '\u00a0', [0, 1]);
		assertCharacterReplacement('  ', 4, '\u00a0\u00a0', [0, 1, 2]);
		assertCharacterReplacement('a  b', 4, 'a\u00a0\u00a0b', [0, 1, 2, 3, 4]);
	});

	test('escapes HTML markup', () => {
		assertCharacterReplacement('a<b', 4, 'a&lt;b', [0, 1, 2, 3]);
		assertCharacterReplacement('a>b', 4, 'a&gt;b', [0, 1, 2, 3]);
		assertCharacterReplacement('a&b', 4, 'a&amp;b', [0, 1, 2, 3]);
	});

	test('replaces some bad characters', () => {
		assertCharacterReplacement('a\0b', 4, 'a&#00;b', [0, 1, 2, 3]);
		assertCharacterReplacement('a' + String.fromCharCode(CharCode.UTF8_BOM) + 'b', 4, 'a\ufffdb', [0, 1, 2, 3]);
		assertCharacterReplacement('a\u2028b', 4, 'a\ufffdb', [0, 1, 2, 3]);
	});

	test('handles tabs', () => {
		assertCharacterReplacement('\t', 4, '\u00a0\u00a0\u00a0\u00a0', [0, 4]);
			4,
			0,
			10,
			10,
			10,
			-1,
			'none',
			false,
			false,
			null
		));

		assert.strictEqual(actual.html, '<span>' + expectedOutput + '</span>');
		assertCharacterMapping2(actual.characterMapping, expectedCharacterMapping);
	});

	test('issue microsoft/monaco-editor#280: Improved source code rendering for RTL languages', () => {
		let lineText = 'var קודמות = \"מיותר קודמות צ\'ט של, אם לשון העברית שינויים ויש, אם\";';

		let lineParts = createViewLineTokens([
			createPart(3, 6),
			createPart(13, 1),
			createPart(66, 20),
			createPart(67, 1),
		]);

		let expectedOutput = [
			'<span class="mtk6">var</span>',
			'<span class="mtk1">\u00a0קודמות\u00a0=\u00a0</span>',
			'<span class="mtk20">"מיותר\u00a0קודמות\u00a0צ\'ט\u00a0של,\u00a0אם\u00a0לשון\u00a0העברית\u00a0שינויים\u00a0ויש,\u00a0אם"</span>',
			'<span class="mtk1">;</span>'
		].join('');

		let _actual = renderViewLine(new RenderLineInput(
			false,
			true,
			lineText,
			false,
			false,
			true,
			0,
			lineParts,
			[],
			4,
			0,
			10,
			10,
			10,
			-1,
			'none',
			false,
			false,
			null
		));

		assert.strictEqual(_actual.html, '<span dir="ltr">' + expectedOutput + '</span>');
		assert.strictEqual(_actual.containsRTL, true);
	});

	test('issue #6885: Splits large tokens', () => {
		//                                                                                                                  1         1         1
			'<span class="mtk1">a𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷𠮷</span>',
		];
		assert.strictEqual(actual.html, '<span>' + expectedOutput.join('') + '</span>');
	});

	test('issue #6885: Does not split large tokens in RTL text', () => {
		let lineText = 'את גרמנית בהתייחסות שמו, שנתי המשפט אל חפש, אם כתב אחרים ולחבר. של התוכן אודות בויקיפדיה כלל, של עזרה כימיה היא. על עמוד יוצרים מיתולוגיה סדר, אם שכל שתפו לעברית שינויים, אם שאלות אנגלית עזה. שמות בקלות מה סדר.';
		let lineParts = createViewLineTokens([createPart(lineText.length, 1)]);
		let expectedOutput = [
			'<span class="mtk1">את\u00a0גרמנית\u00a0בהתייחסות\u00a0שמו,\u00a0שנתי\u00a0המשפט\u00a0אל\u00a0חפש,\u00a0אם\u00a0כתב\u00a0אחרים\u00a0ולחבר.\u00a0של\u00a0התוכן\u00a0אודות\u00a0בויקיפדיה\u00a0כלל,\u00a0של\u00a0עזרה\u00a0כימיה\u00a0היא.\u00a0על\u00a0עמוד\u00a0יוצרים\u00a0מיתולוגיה\u00a0סדר,\u00a0אם\u00a0שכל\u00a0שתפו\u00a0לעברית\u00a0שינויים,\u00a0אם\u00a0שאלות\u00a0אנגלית\u00a0עזה.\u00a0שמות\u00a0בקלות\u00a0מה\u00a0סדר.</span>'
		];
		let actual = renderViewLine(new RenderLineInput(
			false,
			true,
			lineText,
			false,
			false,
			true,
			0,
			lineParts,
			[],
			4,
			0,
			10,
			10,
			10,
			-1,
			'none',
			false,
			false,
			null
		));
		assert.strictEqual(actual.html, '<span dir="ltr">' + expectedOutput.join('') + '</span>');
		assert.strictEqual(actual.containsRTL, true);
	});

	test('issue #95685: Uses unicode replacement character for Paragraph Separator', () => {
		const lineText = 'var ftext = [\u2029"Und", "dann", "eines"];';
		const lineParts = createViewLineTokens([createPart(lineText.length, 1)]);
		const expectedOutput = [
			'<span class="mtk1">var\u00a0ftext\u00a0=\u00a0[\uFFFD"Und",\u00a0"dann",\u00a0"eines"];</span>'
		];
		const actual = renderViewLine(new RenderLineInput(
			false,
			true,
			lineText,
			false,
			false,
			false,
			0,
			lineParts,
			[],
			4,
			0,
			10,
			10,
			10,
			-1,
			'none',
			false,
			false,
			null
		));
		assert.strictEqual(actual.html, '<span>' + expectedOutput.join('') + '</span>');
	});

		].join('');

		assert.deepStrictEqual(actual.html, expected);
	});

	test('issue #119416: Delete Control Character (U+007F / &#127;) displayed as space', () => {
		const actual = renderViewLine(new RenderLineInput(
			false,
			false,
			'[' + String.fromCharCode(127) + '] [' + String.fromCharCode(0) + ']',
			false,
			true,
			false,
			0,
			createViewLineTokens([createPart(7, 3)]),
			[],
			4,
			0,
			10,
			10,
			10,
			10000,
			'none',
			true,
			true,
			null
		));

		const expected = [
			'<span>',
			'<span class="mtk3">[\u2421]\u00a0[\u2400]</span>',
			'</span>'
		].join('');

		assert.deepStrictEqual(actual.html, expected);
	});

	test('issue #124038: Multiple end-of-line text decorations get merged', () => {
		const actual = renderViewLine(new RenderLineInput(
			true,
			false,
			'    if',
			false,
			true,
			false,
			0,
			createViewLineTokens([createPart(4, 1), createPart(6, 2)]),
			[
				new LineDecoration(7, 7, 'ced-1-TextEditorDecorationType2-17c14d98-3 ced-1-TextEditorDecorationType2-3', InlineDecorationType.Before),
				new LineDecoration(7, 7, 'ced-1-TextEditorDecorationType2-17c14d98-4 ced-1-TextEditorDecorationType2-4', InlineDecorationType.After),
				new LineDecoration(7, 7, 'ced-ghost-text-1-4', InlineDecorationType.After),
			],
			4,
			0,
			10,
			10,
			10,
			10000,
			'all',
			false,
			false,
			null
		));

		const expected = [
			'<span>',
			'<span class="mtkw">····</span><span class="mtk2">if</span><span class="ced-1-TextEditorDecorationType2-17c14d98-3 ced-1-TextEditorDecorationType2-3"></span><span class="ced-1-TextEditorDecorationType2-17c14d98-4 ced-1-TextEditorDecorationType2-4"></span><span class="ced-ghost-text-1-4"></span>',
			'</span>'
		].join('');

		assert.deepStrictEqual(actual.html, expected);
		assertCharacterMapping3(actual.characterMapping,
			[
				[0, [0, 0]],
				[1, [0, 1]],
				[2, [0, 2]],
				[3, [0, 3]],
				[4, [1, 0]],
				[5, [1, 1]],
				[6, [3, 0]],
			]
		);
	});


	function createTestGetColumnOfLinePartOffset(lineContent: string, tabSize: number, parts: ViewLineToken[], expectedPartLengths: number[]): (partIndex: number, partLength: number, offset: number, expected: number) => void {
		let renderLineOutput = renderViewLine(new RenderLineInput(
			false,
			true,
			lineContent,
			false,
			true,
			false,
			0,
			createViewLineTokens(parts),
			[],
			tabSize,
			0,
			10,
			10,
			10,
			-1,
			'none',
			false,
			false,
			null
		));

		return (partIndex: number, partLength: number, offset: number, expected: number) => {
			const actualColumn = renderLineOutput.characterMapping.getColumn(new DomPosition(partIndex, offset), partLength);
			assert.strictEqual(actualColumn, expected, 'getColumn for ' + partIndex + ', ' + offset);
		};
	}

~~~

#### 6. bash

~~~
cd /testbed; git show 4c29fa41c6d --stat --format=%B; grep -rnE "mtk(control|w|z|overflow)\b|\[U\+|toString\(16\)" src/vs/editor src/vs/workbench/contrib src/vs/workbench/services/themes src/vs/base/common src/vs/platform/theme --include=*.ts --include=*.css | grep -v "viewLineRenderer" | head -40; grep -rnE "0x(200|202|206|FEFF|61C)|\\\\u(200|202|206|feff)|\\\\p\{" -i src/vs/base/common src/vs/editor/common src/vs/editor/browser src/vs/editor/contrib --include=*.ts | cut -c1-200 | head -30
sed -n 195,300p src/vs/editor/browser/viewParts/lines/viewLine.ts; grep -n "containsRTL\|isBasicASCII" -A8 src/vs/editor/common/viewModel/viewModel.ts; grep -n "CONTAINS_RTL\|export function containsRTL\|isBasicASCII\|isFullWidthCharacter" -B2 -A12 src/vs/base/common/strings.ts | cut -c1-300
~~~

**Result 6**

~~~
exit code 0, 0.4s
Fixes #119416: Use control pictures for NULL and DEL when renderControlCharacters is on


 .../editor/common/viewLayout/viewLineRenderer.ts   | 11 +++++++-
 .../common/viewLayout/viewLineRenderer.test.ts     | 32 ++++++++++++++++++++++
 2 files changed, 42 insertions(+), 1 deletion(-)
src/vs/editor/browser/viewParts/lines/viewLines.css:34:.monaco-editor .mtkz {
src/vs/editor/browser/widget/codeEditorWidget.ts:1240:				const subType = hash(decorationOption.renderOptions).toString(16);
src/vs/editor/common/view/editorColorRegistry.ts:118:		collector.addRule(`.monaco-editor .mtkw { color: ${invisibles} !important; }`);
src/vs/editor/common/view/editorColorRegistry.ts:119:		collector.addRule(`.monaco-editor .mtkz { color: ${invisibles} !important; }`);
src/vs/editor/contrib/colorPicker/colorDetector.ts:176:			let subKey = hash(`rgba(${rgba.r},${rgba.g},${rgba.b},${rgba.a})`).toString(16);
src/vs/editor/contrib/snippet/snippetVariables.ts:350:			return Math.random().toString(16).slice(-6);
src/vs/editor/contrib/inlayHints/inlayHintsController.ts:267:			const key = 'inlayHints-' + hash(renderOptions).toString(16);
src/vs/editor/contrib/codelens/codelensController.ts:66:		this._styleClassName = '_' + hash(this._editor.getId()).toString(16);
src/vs/editor/test/common/viewLayout/lineDecorations.test.ts:30:			new LineDecoration(15, 21, 'mtkw', InlineDecorationType.Regular),
src/vs/editor/test/common/viewLayout/lineDecorations.test.ts:35:			new DecorationSegment(14, 18, 'mtkw', 0),
src/vs/editor/test/common/viewLayout/lineDecorations.test.ts:36:			new DecorationSegment(19, 19, 'mtkw inline-folded', 0)
src/vs/workbench/contrib/extensions/electron-browser/extensionsAutoProfiler.ts:144:		const path = joinPath(this._environmentServie.tmpDir, `exthost-${Math.random().toString(16).slice(2, 8)}.cpuprofile`);
src/vs/base/common/uuid.ts:17:	_hex.push(i.toString(16).padStart(2, '0'));
src/vs/base/common/color.ts:504:				const r = n.toString(16);
src/vs/base/common/hash.ts:113:		return Array.from(new Uint8Array(bufferOrValue)).map(b => b.toString(16).padStart(2, '0')).join('');
src/vs/base/common/hash.ts:116:	return leftPad((bufferOrValue >>> 0).toString(16), bitsize / 4);
src/vs/base/common/strings.ts:553:const CONTAINS_RTL = /(?:[\u05BE\u05C0\u05C3\u05C6\u05D0-\u05F4\u0608\u060B\u060D\u061B-\u064A\u066D-\u066F\u0671-\u06D5\u06E5\u06E6\u06EE\u06EF\u06FA-\u0710\u0712-\u
src/vs/base/common/strings.ts:579:export const UNUSUAL_LINE_TERMINATORS = /[\u2028\u2029]/; // LINE SEPARATOR (LS) or PARAGRAPH SEPARATOR (PS)
src/vs/base/common/strings.ts:863:	// GB11    \p{Extended_Pictographic} Extend* ZWJ × \p{Extended_Pictographic}
src/vs/base/common/strings.ts:1022:	zwj = 0x200D,
src/vs/base/common/labels.ts:157:const ellipsis = '\u2026';
src/vs/base/common/charCode.ts:345:	LINE_SEPARATOR = 0x2028,
src/vs/base/common/charCode.ts:350:	PARAGRAPH_SEPARATOR = 0x2029,
src/vs/base/common/json.ts:580:	lineSeparator = 0x2028,
src/vs/base/common/json.ts:581:	paragraphSeparator = 0x2029,
src/vs/base/common/json.ts:590:	enQuad = 0x2000,
src/vs/base/common/json.ts:591:	emQuad = 0x2001,
src/vs/base/common/json.ts:592:	enSpace = 0x2002,
src/vs/base/common/json.ts:593:	emSpace = 0x2003,
src/vs/base/common/json.ts:594:	threePerEmSpace = 0x2004,
src/vs/base/common/json.ts:595:	fourPerEmSpace = 0x2005,
src/vs/base/common/json.ts:596:	sixPerEmSpace = 0x2006,
src/vs/base/common/json.ts:597:	figureSpace = 0x2007,
src/vs/base/common/json.ts:598:	punctuationSpace = 0x2008,
src/vs/base/common/json.ts:599:	thinSpace = 0x2009,
src/vs/base/common/json.ts:600:	hairSpace = 0x200A,
src/vs/base/common/json.ts:601:	zeroWidthSpace = 0x200B,
src/vs/base/common/json.ts:602:	narrowNoBreakSpace = 0x202F,
src/vs/base/common/json.ts:706:	byteOrderMark = 0xFEFF,
src/vs/editor/common/core/stringBuilder.ts:64:	if (len > 0 && (view[0] === 0xFEFF || view[0] === 0xFFFE)) {
src/vs/editor/common/core/stringBuilder.ts:66:		// It looks like TextDecoder.decode will eat up a leading BOM (0xFEFF or 0xFFFE)
src/vs/editor/contrib/linesOperations/linesOperations.ts:896:						trimmedLinesContent = trimmedLinesContent.replace(/[\s\uFEFF\xA0]+$/g, ' ');
src/vs/editor/contrib/linesOperations/linesOperations.ts:1111:	public static titleBoundary = new BackwardsCompatibleRegExp('(^|[^\\p{L}\\p{N}\']|((^|\\P{L})\'))\\p{L}', 'gmu');
src/vs/editor/contrib/linesOperations/linesOperations.ts:1136:	public static caseBoundary = new BackwardsCompatibleRegExp('(\\p{Ll})(\\p{Lu})', 'gmu');
src/vs/editor/contrib/linesOperations/linesOperations.ts:1137:	public static singleLetters = new BackwardsCompatibleRegExp('(\\p{Lu}|\\p{N})(\\p{Lu})(\\p{Ll})', 'gmu');
				const endColumn = (selection.endLineNumber === lineNumber ? selection.endColumn : lineData.maxColumn);

				if (startColumn < endColumn) {
					if (options.themeType === ColorScheme.HIGH_CONTRAST || this._options.renderWhitespace !== 'selection') {
						actualInlineDecorations.push(new LineDecoration(startColumn, endColumn, 'inline-selected-text', InlineDecorationType.Regular));
					} else {
						if (!selectionsOnLine) {
							selectionsOnLine = [];
						}

						selectionsOnLine.push(new LineRange(startColumn - 1, endColumn - 1));
					}
				}
			}
		}

		const renderLineInput = new RenderLineInput(
			options.useMonospaceOptimizations,
			options.canUseHalfwidthRightwardsArrow,
			lineData.content,
			lineData.continuesWithWrappedLine,
			lineData.isBasicASCII,
			lineData.containsRTL,
			lineData.minColumn - 1,
			lineData.tokens,
			actualInlineDecorations,
			lineData.tabSize,
			lineData.startVisibleColumn,
			options.spaceWidth,
			options.middotWidth,
			options.wsmiddotWidth,
			options.stopRenderingLineAfter,
			options.renderWhitespace,
			options.renderControlCharacters,
			options.fontLigatures !== EditorFontLigatures.OFF,
			selectionsOnLine
		);

		if (this._renderedViewLine && this._renderedViewLine.input.equals(renderLineInput)) {
			// no need to do anything, we have the same render input
			return false;
		}

		sb.appendASCIIString('<div style="top:');
		sb.appendASCIIString(String(deltaTop));
		sb.appendASCIIString('px;height:');
		sb.appendASCIIString(String(this._options.lineHeight));
		sb.appendASCIIString('px;" class="');
		sb.appendASCIIString(ViewLine.CLASS_NAME);
		sb.appendASCIIString('">');

		const output = renderViewLine(renderLineInput, sb);

		sb.appendASCIIString('</div>');

		let renderedViewLine: IRenderedViewLine | null = null;
		if (monospaceAssumptionsAreValid && canUseFastRenderedViewLine && lineData.isBasicASCII && options.useMonospaceOptimizations && output.containsForeignElements === ForeignElementType.None) {
			if (lineData.content.length < 300 && renderLineInput.lineTokens.getCount() < 100) {
				// Browser rounding errors have been observed in Chrome and IE, so using the fast
				// view line only for short lines. Please test before removing the length check...
				// ---
				// Another rounding error has been observed on Linux in VSCode, where <span> width
				// rounding errors add up to an observable large number...
				// ---
				// Also see another example of rounding errors on Windows in
				// https://github.com/microsoft/vscode/issues/33178
				renderedViewLine = new FastRenderedViewLine(
					this._renderedViewLine ? this._renderedViewLine.domNode : null,
					renderLineInput,
					output.characterMapping
				);
			}
		}

		if (!renderedViewLine) {
			renderedViewLine = createRenderedLine(
				this._renderedViewLine ? this._renderedViewLine.domNode : null,
				renderLineInput,
				output.characterMapping,
				output.containsRTL,
				output.containsForeignElements
			);
		}

		this._renderedViewLine = renderedViewLine;

		return true;
	}

	public layoutLine(lineNumber: number, deltaTop: number): void {
		if (this._renderedViewLine && this._renderedViewLine.domNode) {
			this._renderedViewLine.domNode.setTop(deltaTop);
			this._renderedViewLine.domNode.setHeight(this._options.lineHeight);
		}
	}

	// --- end IVisibleLineData

	public getWidth(): number {
		if (!this._renderedViewLine) {
			return 0;
		}
		return this._renderedViewLine.getWidth();
	}

	public getWidthIsFast(): boolean {
482:	public readonly containsRTL: boolean;
483-	/**
484-	 * Describes if `content` contains non basic ASCII chars.
485-	 */
486:	public readonly isBasicASCII: boolean;
487-	/**
488-	 * The tokens at this view line.
489-	 */
490-	public readonly tokens: IViewLineTokens;
491-	/**
492-	 * Inline decorations at this view line.
493-	 */
494-	public readonly inlineDecorations: InlineDecoration[];
--
521:		this.isBasicASCII = ViewLineRenderingData.isBasicASCII(content, mightContainNonBasicASCII);
522:		this.containsRTL = ViewLineRenderingData.containsRTL(content, this.isBasicASCII, mightContainRTL);
523-
524-		this.tokens = tokens;
525-		this.inlineDecorations = inlineDecorations;
526-		this.tabSize = tabSize;
527-		this.startVisibleColumn = startVisibleColumn;
528-	}
529-
530:	public static isBasicASCII(lineContent: string, mightContainNonBasicASCII: boolean): boolean {
531-		if (mightContainNonBasicASCII) {
532:			return strings.isBasicASCII(lineContent);
533-		}
534-		return true;
535-	}
536-
537:	public static containsRTL(lineContent: string, isBasicASCII: boolean, mightContainRTL: boolean): boolean {
538:		if (!isBasicASCII && mightContainRTL) {
539:			return strings.containsRTL(lineContent);
540-		}
541-		return false;
542-	}
543-}
544-
545-export const enum InlineDecorationType {
546-	Regular = 0,
547-	Before = 1,
551- * Generated using https://github.com/alexdima/unicode-utils/blob/master/generate-rtl-test.js
552- */
553:const CONTAINS_RTL = /(?:[\u05BE\u05C0\u05C3\u05C6\u05D0-\u05F4\u0608\u060B\u060D\u061B-\u064A\u066D-\u066F\u0671-\u06D5\u06E5\u06E6\u06EE\u06EF\u06FA-\u0710\u0712-\u072F\u074D-\u07A5\u07B1-\u07EA\u07F4\u07F5\u07FA-\u0815\u081A\u0824\u0828\u0830-\u0858\u085E-\u08BD\u200F\uFB1D\uFB1F-\uFB28\uFB2A
554-
555-/**
556- * Returns true if `str` contains any Unicode character that is classified as "R" or "AL".
557- */
558:export function containsRTL(str: string): boolean {
559:	return CONTAINS_RTL.test(str);
560-}
561-
562-/**
563- * Generated using https://github.com/alexdima/unicode-utils/blob/master/generate-emoji-test.js
564- */
565-const CONTAINS_EMOJI = /(?:[\u231A\u231B\u23F0\u23F3\u2600-\u27BF\u2B50\u2B55]|\uD83C[\uDDE6-\uDDFF\uDF00-\uDFFF]|\uD83D[\uDC00-\uDE4F\uDE80-\uDEFC\uDFE0-\uDFEB]|\uD83E[\uDD00-\uDDFF\uDE70-\uDED6])/;
566-
567-export function containsEmoji(str: string): boolean {
568-	return CONTAINS_EMOJI.test(str);
569-}
570-
571-const IS_BASIC_ASCII = /^[\t\n\r\x20-\x7E]*$/;
--
573- * Returns true if `str` contains only basic ASCII characters in the range 32 - 126 (including 32 and 126) or \n, \r, \t
574- */
575:export function isBasicASCII(str: string): boolean {
576-	return IS_BASIC_ASCII.test(str);
577-}
578-
579-export const UNUSUAL_LINE_TERMINATORS = /[\u2028\u2029]/; // LINE SEPARATOR (LS) or PARAGRAPH SEPARATOR (PS)
580-/**
581- * Returns true if `str` contains unusual line terminators, like LS or PS
582- */
583-export function containsUnusualLineTerminators(str: string): boolean {
584-	return UNUSUAL_LINE_TERMINATORS.test(str);
585-}
586-
587-export function containsFullWidthCharacter(str: string): boolean {
588-	for (let i = 0, len = str.length; i < len; i++) {
589:		if (isFullWidthCharacter(str.charCodeAt(i))) {
590-			return true;
591-		}
592-	}
593-	return false;
594-}
595-
596:export function isFullWidthCharacter(charCode: number): boolean {
597-	// Do a cheap trick to better support wrapping of wide characters, treat them as 2 columns
598-	// http://jrgraphix.net/research/unicode_blocks.php
599-	//          2E80 — 2EFF   CJK Radicals Supplement
600-	//          2F00 — 2FDF   Kangxi Radicals
601-	//          2FF0 — 2FFF   Ideographic Description Characters
602-	//          3000 — 303F   CJK Symbols and Punctuation
603-	//          3040 — 309F   Hiragana
604-	//          30A0 — 30FF   Katakana
605-	//          3100 — 312F   Bopomofo
606-	//          3130 — 318F   Hangul Compatibility Jamo
607-	//          3190 — 319F   Kanbun
608-	//          31A0 — 31BF   Bopomofo Extended

~~~

#### 7. bash

~~~
cd /testbed; ls; ls -a test/unit; cat .mocharc* test/unit/node/index.js 2>/dev/null | head -80; which node; node -v; ls node_modules/.bin | grep -i "tsc\|esbuild\|swc\|mocha\|gulp"; find / -name "viewLineRenderer.test.js" -not -path "/proc/*" 2>/dev/null | head
~~~

**Result 7**

~~~
exit code 0, 0.8s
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
.
..
README.md
assert.js
browser
coverage.js
electron
fullJsonStreamReporter.js
node
reporter.js
/usr/local/bin/node
v14.21.3
_mocha
gulp
mocha
tsc

~~~

#### 8. bash

~~~
cd /testbed; ls test/unit/node test/unit/browser test/unit/electron; cat test/mocharc* .mocharc* 2>/dev/null; head -120 test/unit/node/index.js test/unit/node/index.html 2>/dev/null; cat src/tsconfig.json; cat .gitignore; cat scripts/test.sh
~~~

**Result 8**

~~~
exit code 0, 0.4s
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
==> test/unit/node/index.html <==
<html>
<head>
	<meta charset="utf-8">
	<title>VSCode Tests</title>
	<link href="https://cdn.rawgit.com/mochajs/mocha/2.2.5/mocha.css" rel="stylesheet" />
</head>
<body>
	<div id="mocha"></div>

	<script src="/out/vs/loader.js"></script>
	<script src="https://cdn.rawgit.com/mochajs/mocha/2.2.5/mocha.js"></script>

	<script>
		mocha.setup('tdd');

		require.config({
			baseUrl: '/out',
			paths: {
				assert: '/test/unit/assert.js',
				sinon: '/node_modules/sinon/pkg/sinon.js',
				'sinon-test': '/node_modules/sinon-test/dist/sinon-test.js'
			}
		});

		require({{ modules }}, function () {
			mocha.run();
		});
	</script>
</body>
</html>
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
#!/usr/bin/env bash
set -e

if [[ "$OSTYPE" == "darwin"* ]]; then
	realpath() { [[ $1 = /* ]] && echo "$1" || echo "$PWD/${1#./}"; }
	ROOT=$(dirname $(dirname $(realpath "$0")))
else
	ROOT=$(dirname $(dirname $(readlink -f $0)))
	# --disable-dev-shm-usage --use-gl=swiftshader: when run on docker containers where size of /dev/shm
	# partition < 64MB which causes OOM failure for chromium compositor that uses the partition for shared memory
	LINUX_EXTRA_ARGS="--disable-dev-shm-usage --use-gl=swiftshader"
fi

cd $ROOT

if [[ "$OSTYPE" == "darwin"* ]]; then
	NAME=`node -p "require('./product.json').nameLong"`
	CODE="./.build/electron/$NAME.app/Contents/MacOS/Electron"
else
	NAME=`node -p "require('./product.json').applicationName"`
	CODE=".build/electron/$NAME"
fi

# Node modules
test -d node_modules || yarn

# Get electron
yarn electron

# Unit Tests
if [[ "$OSTYPE" == "darwin"* ]]; then
	cd $ROOT ; ulimit -n 4096 ; \
		ELECTRON_ENABLE_LOGGING=1 \
		"$CODE" \
		test/unit/electron/index.js "$@"
else
	cd $ROOT ; \
		ELECTRON_ENABLE_LOGGING=1 \
		"$CODE" \
		test/unit/electron/index.js $LINUX_EXTRA_ARGS "$@"
fi

~~~

#### 9. bash

~~~
cd /testbed; cat src/vs/editor/browser/viewParts/lines/viewLines.css; sed -n 95,130p src/vs/editor/common/view/editorColorRegistry.ts; grep -n "getNextCodePoint\|isHighSurrogate\|computeCodePoint" -A14 src/vs/base/common/strings.ts | head -70; grep -rn "new RenderLineInput(" src --include=*.ts -l; node -e '
let r=[],s=-1;for(let c=0;c<=0x110000;c++){const m=c<0x110000&&/[\p{Cc}\p{Cf}]/u.test(String.fromCodePoint(c));if(m&&s<0)s=c;if(!m&&s>=0){r.push(s.toString(16)+"-"+(c-1).toString(16));s=-1}}console.log(process.versions.unicode,r.join(" "))'
~~~

**Result 9**

~~~
exit code 0, 1.4s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

/* Uncomment to see lines flashing when they're painted */
/*.monaco-editor .view-lines > .view-line {
	background-color: none;
	animation-name: flash-background;
	animation-duration: 800ms;
}
@keyframes flash-background {
	0%   { background-color: lightgreen; }
	100% { background-color: none }
}*/

.monaco-editor.no-user-select .lines-content,
.monaco-editor.no-user-select .view-line,
.monaco-editor.no-user-select .view-lines {
	user-select: none;
	-webkit-user-select: none;
	-ms-user-select: none;
}

.monaco-editor .view-lines {
	white-space: nowrap;
}

.monaco-editor .view-line {
	position: absolute;
	width: 100%;
}

.monaco-editor .mtkz {
	display: inline-block;
}

/* TODO@tokenization bootstrap fix */
/*.monaco-editor .view-line > span > span {
	float: none;
	min-height: inherit;
	margin-left: inherit;
}*/

	const rangeHighlight = theme.getColor(editorRangeHighlight);
	if (rangeHighlight) {
		collector.addRule(`.monaco-editor .rangeHighlight { background-color: ${rangeHighlight}; }`);
	}

	const rangeHighlightBorder = theme.getColor(editorRangeHighlightBorder);
	if (rangeHighlightBorder) {
		collector.addRule(`.monaco-editor .rangeHighlight { border: 1px ${theme.type === 'hc' ? 'dotted' : 'solid'} ${rangeHighlightBorder}; }`);
	}

	const symbolHighlight = theme.getColor(editorSymbolHighlight);
	if (symbolHighlight) {
		collector.addRule(`.monaco-editor .symbolHighlight { background-color: ${symbolHighlight}; }`);
	}

	const symbolHighlightBorder = theme.getColor(editorSymbolHighlightBorder);
	if (symbolHighlightBorder) {
		collector.addRule(`.monaco-editor .symbolHighlight { border: 1px ${theme.type === 'hc' ? 'dotted' : 'solid'} ${symbolHighlightBorder}; }`);
	}

	const invisibles = theme.getColor(editorWhitespaces);
	if (invisibles) {
		collector.addRule(`.monaco-editor .mtkw { color: ${invisibles} !important; }`);
		collector.addRule(`.monaco-editor .mtkz { color: ${invisibles} !important; }`);
	}
});
417:export function isHighSurrogate(charCode: number): boolean {
418-	return (0xD800 <= charCode && charCode <= 0xDBFF);
419-}
420-
421-/**
422- * See http://en.wikipedia.org/wiki/Surrogate_pair
423- */
424-export function isLowSurrogate(charCode: number): boolean {
425-	return (0xDC00 <= charCode && charCode <= 0xDFFF);
426-}
427-
428-/**
429- * See http://en.wikipedia.org/wiki/Surrogate_pair
430- */
431:export function computeCodePoint(highSurrogate: number, lowSurrogate: number): number {
432-	return ((highSurrogate - 0xD800) << 10) + (lowSurrogate - 0xDC00) + 0x10000;
433-}
434-
435-/**
436- * get the code point that begins at offset `offset`
437- */
438:export function getNextCodePoint(str: string, len: number, offset: number): number {
439-	const charCode = str.charCodeAt(offset);
440:	if (isHighSurrogate(charCode) && offset + 1 < len) {
441-		const nextCharCode = str.charCodeAt(offset + 1);
442-		if (isLowSurrogate(nextCharCode)) {
443:			return computeCodePoint(charCode, nextCharCode);
444-		}
445-	}
446-	return charCode;
447-}
448-
449-/**
450- * get the code point that ends right before offset `offset`
451- */
452-function getPrevCodePoint(str: string, offset: number): number {
453-	const charCode = str.charCodeAt(offset - 1);
454-	if (isLowSurrogate(charCode) && offset > 1) {
455-		const prevCharCode = str.charCodeAt(offset - 2);
456:		if (isHighSurrogate(prevCharCode)) {
457:			return computeCodePoint(prevCharCode, charCode);
458-		}
459-	}
460-	return charCode;
461-}
462-
463-export function nextCharLength(str: string, offset: number): number {
464-	const graphemeBreakTree = GraphemeBreakTree.getInstance();
465-	const initialOffset = offset;
466-	const len = str.length;
467-
468:	const initialCodePoint = getNextCodePoint(str, len, offset);
469-	offset += (initialCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
470-
471-	let graphemeBreakType = graphemeBreakTree.getGraphemeBreakType(initialCodePoint);
472-	while (offset < len) {
473:		const nextCodePoint = getNextCodePoint(str, len, offset);
474-		const nextGraphemeBreakType = graphemeBreakTree.getGraphemeBreakType(nextCodePoint);
475-		if (breakBetweenGraphemeBreakType(graphemeBreakType, nextGraphemeBreakType)) {
476-			break;
477-		}
478-		offset += (nextCodePoint >= Constants.UNICODE_SUPPLEMENTARY_PLANE_BEGIN ? 2 : 1);
479-		graphemeBreakType = nextGraphemeBreakType;
480-	}
481-
482-	return (offset - initialOffset);
483-}
484-
485-export function prevCharLength(str: string, offset: number): number {
486-	const graphemeBreakTree = GraphemeBreakTree.getInstance();
src/vs/editor/browser/viewParts/lines/viewLine.ts
src/vs/editor/browser/widget/diffEditorWidget.ts
src/vs/editor/browser/widget/diffReview.ts
src/vs/editor/standalone/browser/colorizer.ts
src/vs/editor/contrib/inlineCompletions/ghostTextWidget.ts
src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts
14.0 0-1f 7f-9f ad-ad 600-605 61c-61c 6dd-6dd 70f-70f 890-891 8e2-8e2 180e-180e 200b-200f 202a-202e 2060-2064 2066-206f feff-feff fff9-fffb 110bd-110bd 110cd-110cd 13430-13438 1bca0-1bca3 1d173-1d17a e0001-e0001 e0020-e007f

~~~

**Assistant**

~~~
Tests first, in the existing test file: the issue's own example, then the rest of the family.
~~~

#### 10. edit

~~~
{
 "path": "src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts",
 "old": "\ttest('issue #124038: Multiple end-of-line text decorations get merged', () => {",
 "new": "\tfunction renderWithControlCharacters(lineContent: string, options: { renderControlCharacters?: boolean; parts?: ViewLineToken[]; decorations?: LineDecoration[]; stopRenderingLineAfter?: number; renderWhitespace?: 'none' | 'all' } = {}) {\n\t\treturn renderViewLine(new RenderLineInput(\n\t\t\tfalse,\n\t\t\tfalse,\n\t\t\tlineContent,\n\t\t\tfalse,\n\t\t\tstrings.isBasicASCII(lineContent),\n\t\t\tstrings.containsRTL(lineContent),\n\t\t\t0,\n\t\t\tcreateViewLineTokens(options.parts ?? [createPart(lineContent.length, 3)]),\n\t\t\toptions.decorations ?? [],\n\t\t\t4,\n\t\t\t0,\n\t\t\t10,\n\t\t\t10,\n\t\t\t10,\n\t\t\toptions.stopRenderingLineAfter ?? 10000,\n\t\t\toptions.renderWhitespace ?? 'none',\n\t\t\toptions.renderControlCharacters ?? true,\n\t\t\tfalse,\n\t\t\tnull\n\t\t));\n\t}\n\n\ttest('issue #116939: Important control characters aren\\'t rendered', () => {\n\t\tconst actual = renderWithControlCharacters('transferBalance(5678,\\u202E6776,4321\\u202C,\"USD\");');\n\n\t\tassert.deepStrictEqual(actual.html, [\n\t\t\t'<span>',\n\t\t\t'<span class=\"mtk3\">transferBalance(5678,</span><span class=\"mtkcontrol\">[U+202E]</span><span class=\"mtk3\">6776,4321</span><span class=\"mtkcontrol\">[U+202C]</span><span class=\"mtk3\">,\"USD\");</span>',\n\t\t\t'</span>'\n\t\t].join(''));\n\t});\n\n\ttest('issue #116939: control characters are untouched when renderControlCharacters is off', () => {\n\t\tfor (const char of ['\\u202E', '\\u200B', '\\u0080', '\\u{E0041}']) {\n\t\t\tconst actual = renderWithControlCharacters(`a${char}b`, { renderControlCharacters: false });\n\t\t\tassert.deepStrictEqual(actual.html, `<span><span class=\"mtk3\">a${char}b</span></span>`);\n\t\t}\n\t});\n\n\ttest('issue #116939: renders all characters in the Cc and Cf categories', () => {\n\t\tconst ownReplacement = new Set([0xFEFF /* BOM */, 0x85 /* NEL */]);\n\t\tfor (let codePoint = 0x80; codePoint <= 0xE0FFF; codePoint++) {\n\t\t\tif ((codePoint >= 0xD800 && codePoint <= 0xDFFF) || (codePoint >= 0x20000 && codePoint < 0xE0000)) {\n\t\t\t\tcontinue;\n\t\t\t}\n\t\t\tconst char = String.fromCodePoint(codePoint);\n\t\t\tif (/[\\p{Cc}\\p{Cf}]/u.test(char) && !ownReplacement.has(codePoint)) {\n\t\t\t\tconst hex = codePoint.toString(16).toUpperCase().padStart(4, '0');\n\t\t\t\tconst html = renderWithControlCharacters(`a${char}b`).html;\n\t\t\t\tassert.ok(html.endsWith(`<span class=\"mtk3\">a</span><span class=\"mtkcontrol\">[U+${hex}]</span><span class=\"mtk3\">b</span></span>`), html);\n\t\t\t}\n\t\t}\n\t});\n\n\ttest('issue #116939: does not change other characters', () => {\n\t\tfor (const char of ['\\u00A0', 'é', '\\u0301', '日', '😀', '\\u2010', '\\uD83D']) {\n\t\t\tconst actual = renderWithControlCharacters(`a${char}b`);\n\t\t\tassert.deepStrictEqual(actual.html, `<span><span class=\"mtk3\">a${char}b</span></span>`);\n\t\t}\n\t\t// already made visible in all cases\n\t\tfor (const char of ['\\uFEFF', '\\u0085', '\\u2028', '\\u2029']) {\n\t\t\tconst actual = renderWithControlCharacters(`a${char}b`);\n\t\t\tassert.deepStrictEqual(actual.html, `<span><span class=\"mtk3\">a\\uFFFDb</span></span>`);\n\t\t}\n\t\t// ASCII control characters continue to use control pictures\n\t\tassert.deepStrictEqual(renderWithControlCharacters('\\0\\x1b\\x7f').html, `<span><span class=\"mtk3\">\\u2400\\u241b\\u2421</span></span>`);\n\t});\n\n\ttest('issue #116939: control characters at line start, line end, next to each other and at token boundaries', () => {\n\t\tconst actual = renderWithControlCharacters('\\u202Ea\\u2066\\u2069bc\\u202C', { parts: [createPart(4, 1), createPart(7, 2)] });\n\t\tassert.deepStrictEqual(actual.html, [\n\t\t\t'<span>',\n\t\t\t'<span class=\"mtkcontrol\">[U+202E]</span><span class=\"mtk1\">a</span><span class=\"mtkcontrol\">[U+2066]</span><span class=\"mtkcontrol\">[U+2069]</span><span class=\"mtk2\">bc</span><span class=\"mtkcontrol\">[U+202C]</span>',\n\t\t\t'</span>'\n\t\t].join(''));\n\t\tassertCharacterMapping3(actual.characterMapping, [\n\t\t\t[0, [0, 0]],\n\t\t\t[8, [1, 0]],\n\t\t\t[9, [2, 0]],\n\t\t\t[17, [3, 0]],\n\t\t\t[25, [4, 0]],\n\t\t\t[26, [4, 1]],\n\t\t\t[27, [5, 0]],\n\t\t\t[35, [5, 8]],\n\t\t]);\n\t});\n\n\ttest('issue #116939: character mapping for control characters outside the BMP', () => {\n\t\tconst actual = renderWithControlCharacters('a\\u{E0041}b');\n\t\tassertCharacterMapping3(actual.characterMapping, [\n\t\t\t[0, [0, 0]],\n\t\t\t[1, [1, 0]],\n\t\t\t[1, [1, 0]],\n\t\t\t[10, [2, 0]],\n\t\t\t[11, [2, 1]],\n\t\t]);\n\t});\n\n\ttest('issue #116939: control characters with whitespace, tabs, decorations and overflow', () => {\n\t\tassert.deepStrictEqual(\n\t\t\trenderWithControlCharacters('a \\u202Eb', { renderWhitespace: 'all' }).html,\n\t\t\t'<span><span class=\"mtk3\">a</span><span class=\"mtkz\" style=\"width:10px\">\\u00b7</span><span class=\"mtkcontrol\">[U+202E]</span><span class=\"mtk3\">b</span></span>'\n\t\t);\n\t\t// the next tab stop after 1 + 8 columns is 3 columns away\n\t\tassert.deepStrictEqual(\n\t\t\trenderWithControlCharacters('a\\u202E\\tb').html,\n\t\t\t'<span><span class=\"mtk3\">a</span><span class=\"mtkcontrol\">[U+202E]</span><span class=\"mtk3\">\\u00a0\\u00a0\\u00a0b</span></span>'\n\t\t);\n\t\tassert.deepStrictEqual(\n\t\t\trenderWithControlCharacters('ab\\u202Ecd', { decorations: [new LineDecoration(2, 5, 'deco', InlineDecorationType.Regular)] }).html,\n\t\t\t'<span><span class=\"mtk3\">a</span><span class=\"mtk3 deco\">b</span><span class=\"mtkcontrol deco\">[U+202E]</span><span class=\"mtk3 deco\">c</span><span class=\"mtk3\">d</span></span>'\n\t\t);\n\t\tassert.deepStrictEqual(\n\t\t\trenderWithControlCharacters('ab\\u202Ecd', { stopRenderingLineAfter: 3 }).html,\n\t\t\t'<span><span class=\"mtk3\">ab</span><span class=\"mtkcontrol\">[U+202E]</span><span>&hellip;</span></span>'\n\t\t);\n\t});\n\n\ttest('issue #116939: control characters in RTL text', () => {\n\t\tassert.deepStrictEqual(\n\t\t\trenderWithControlCharacters('אב\\u200Fג').html,\n\t\t\t'<span dir=\"ltr\"><span class=\"mtk3\">אב</span><span class=\"mtkcontrol\">[U+200F]</span><span class=\"mtk3\">ג</span></span>'\n\t\t);\n\t});\n\n\ttest('issue #124038: Multiple end-of-line text decorations get merged', () => {"
}
~~~

**Result 10**

~~~
Edited src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "mkdir -p /tmp/t && cat > /tmp/t/run.js <<'EOF'\nconst R='/testbed',O='/tmp/t/out',fs=require('fs'),p=require('path');\nconst ts=require(R+'/node_modules/typescript');\n(function w(d){for(const e of fs.readdirSync(R+'/src/'+d,{withFileTypes:true})){const f=d+'/'+e.name;\n if(e.isDirectory()){w(f);continue}\n const src=R+'/src/'+f,o=O+'/'+f.replace(/\\.ts$/,'.js');\n if(!/\\.(js|ts)$/.test(f)||f.endsWith('.d.ts'))continue;\n if(fs.existsSync(o)&&fs.statSync(o).mtimeMs>fs.statSync(src).mtimeMs)continue;\n fs.mkdirSync(p.dirname(o),{recursive:true});const t=fs.readFileSync(src,'utf8');\n fs.writeFileSync(o,f.endsWith('.ts')?ts.transpileModule(t,{compilerOptions:{module:'amd',target:'es2020',experimentalDecorators:true,preserveConstEnums:true}}).outputText:t)}})('vs');\nconst M=require(R+'/node_modules/mocha');const m=new M({ui:'tdd',reporter:'dot'});\nconst l=require(O+'/vs/loader.js');l.config({baseUrl:O,nodeRequire:require,nodeMain:__filename,catchError:true});\nm.suite.emit('pre-require',global,'x',m);\nl(process.argv.slice(2),()=>m.run(f=>process.exit(f?1:0)),e=>{console.error(e);process.exit(2)});\nEOF\ncd /testbed && node /tmp/t/run.js vs/editor/test/common/viewLayout/viewLineRenderer.test 2>&1 | cut -c1-300 | tail -120; git status --short",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 169.2s
vs/base/common/marshalling =>
vs/base/common/uri


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․!․!!!!!!․․․․․․

  66 passing (55ms)
  7 failing

  1) viewLineRenderer.renderLine 2
       issue #116939: Important control characters aren't rendered:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

+ '<span><span class="mtk3">transferBalance(5678,6776,4321,"USD");</span></span>'
- '<span><span class="mtk3">transferBalance(5678,</span><span class="mtkcontrol">[U+202E]</span><span class="mtk3">6776,4321</span><span class="mtkcontrol">[U+202C]</span><span class="mtk3">,"USD");</span></span>'
      + expected - actual

      -<span><span class="mtk3">transferBalance(5678,6776,4321,"USD");</span></span>
      +<span><span class="mtk3">transferBalance(5678,</span><span class="mtkcontrol">[U+202E]</span><span class="mtk3">6776,4321</span><span class="mtkcontrol">[U+202C]</span><span class="mtk3">,"USD");</span></span>

      at Context.<anonymous> (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:1048:20)
      at processImmediate (internal/timers.js:464:21)

  2) viewLineRenderer.renderLine 2
       issue #116939: renders all characters in the Cc and Cf categories:

      AssertionError [ERR_ASSERTION]: <span><span class="mtk3">ab</span></span>
      + expected - actual

      -false
      +true

      at Context.<anonymous> (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:1070:28)
      at processImmediate (internal/timers.js:464:21)

  3) viewLineRenderer.renderLine 2
       issue #116939: does not change other characters:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

+ '<span><span class="mtk3">a�b</span></span>'
- '<span><span class="mtk3">a�b</span></span>'
      + expected - actual

      -<span><span class="mtk3">a�b</span></span>
      +<span><span class="mtk3">a�b</span></span>

      at Context.<anonymous> (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:1077:24)
      at processImmediate (internal/timers.js:464:21)

  4) viewLineRenderer.renderLine 2
       issue #116939: control characters at line start, line end, next to each other and at token boundaries:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

+ '<span><span class="mtk1">a</span><span class="mtk2">bc</span></span>'
- '<span><span class="mtkcontrol">[U+202E]</span><span class="mtk1">a</span><span class="mtkcontrol">[U+2066]</span><span class="mtkcontrol">[U+2069]</span><span class="mtk2">bc</span><span class="mtkcontrol">[U+202C]</span></span>'
      + expected - actual

      -<span><span class="mtk1">a</span><span class="mtk2">bc</span></span>
      +<span><span class="mtkcontrol">[U+202E]</span><span class="mtk1">a</span><span class="mtkcontrol">[U+2066]</span><span class="mtkcontrol">[U+2069]</span><span class="mtk2">bc</span><span class="mtkcontrol">[U+202C]</span></span>

      at Context.<anonymous> (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:1089:20)
      at processImmediate (internal/timers.js:464:21)

  5) viewLineRenderer.renderLine 2
       issue #116939: character mapping for control characters outside the BMP:

      AssertionError [ERR_ASSERTION]: getDomPosition(2)
      + expected - actual

       {
      -  "charIndex": 1
      -  "partIndex": 0
      +  "charIndex": 0
      +  "partIndex": 1
       }

      at assertCharacterMapping3 (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:433:20)
      at Context.<anonymous> (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:1107:13)

  6) viewLineRenderer.renderLine 2
       issue #116939: control characters with whitespace, tabs, decorations and overflow:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

+ '<span><span class="mtk3">a</span><span class="mtkz" style="width:10px">·</span><span class="mtk3">b</span></span>'
- '<span><span class="mtk3">a</span><span class="mtkz" style="width:10px">·</span><span class="mtkcontrol">[U+202E]</span><span class="mtk3">b</span></span>'
      + expected - actual

      -<span><span class="mtk3">a</span><span class="mtkz" style="width:10px">·</span><span class="mtk3">b</span></span>
      +<span><span class="mtk3">a</span><span class="mtkz" style="width:10px">·</span><span class="mtkcontrol">[U+202E]</span><span class="mtk3">b</span></span>

      at Context.<anonymous> (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:1116:20)
      at processImmediate (internal/timers.js:464:21)

  7) viewLineRenderer.renderLine 2
       issue #116939: control characters in RTL text:

      AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
+ actual - expected

+ '<span dir="ltr"><span class="mtk3">אב‏ג</span></span>'
- '<span dir="ltr"><span class="mtk3">אב</span><span class="mtkcontrol">[U+200F]</span><span class="mtk3">ג</span></span>'
      + expected - actual

      -<span dir="ltr"><span class="mtk3">אב‏ג</span></span>
      +<span dir="ltr"><span class="mtk3">אב</span><span class="mtkcontrol">[U+200F]</span><span class="mtk3">ג</span></span>

      at Context.<anonymous> (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:1123:20)
      at processImmediate (internal/timers.js:464:21)



 M src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts

~~~

#### 12. edit

~~~
{
 "path": "src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts",
 "old": "'\\u2010', '\\uD83D']) {",
 "new": "'\\u2010']) {"
}
~~~

**Result 12**

~~~
Edited src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "src/vs/editor/common/viewLayout/viewLineRenderer.ts",
 "old": "\t\ttokens = _applyRenderWhitespace(input, lineContent, len, tokens);\n\t}\n",
 "new": "\t\ttokens = _applyRenderWhitespace(input, lineContent, len, tokens);\n\t}\n\tif (input.renderControlCharacters && !input.isBasicASCII) {\n\t\t// Must run before inline decorations are applied, such that those get merged on top\n\t\ttokens = _extractControlCharacters(lineContent, tokens);\n\t}\n"
}
~~~

**Result 13**

~~~
Edited src/vs/editor/common/viewLayout/viewLineRenderer.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/vs/editor/common/viewLayout/viewLineRenderer.ts",
 "old": "/**\n * Inline decorations are \"merged\" on top of tokens.",
 "new": "/**\n * Returns true for the non-ASCII code points in the Unicode general categories `Cc` (control) and `Cf` (format).\n * These are usually invisible, but can change how the text around them is displayed (e.g. U+202E RIGHT-TO-LEFT OVERRIDE).\n *\n * Not included, because the rendering phase always makes them visible:\n *  - ASCII control characters (control pictures)\n *  - U+0085 NEXT LINE and U+FEFF BOM (replacement character)\n */\nfunction _isUnicodeControlCharacter(codePoint: number): boolean {\n\tif (codePoint < 0x80) {\n\t\treturn false;\n\t}\n\treturn (\n\t\t(codePoint <= 0x9F && codePoint !== CharCode.NEXT_LINE)\n\t\t|| codePoint === 0xAD\n\t\t|| (codePoint >= 0x0600 && codePoint <= 0x0605)\n\t\t|| codePoint === 0x061C\n\t\t|| codePoint === 0x06DD\n\t\t|| codePoint === 0x070F\n\t\t|| (codePoint >= 0x0890 && codePoint <= 0x0891)\n\t\t|| codePoint === 0x08E2\n\t\t|| codePoint === 0x180E\n\t\t|| (codePoint >= 0x200B && codePoint <= 0x200F)\n\t\t|| (codePoint >= 0x202A && codePoint <= 0x202E)\n\t\t|| (codePoint >= 0x2060 && codePoint <= 0x2064)\n\t\t|| (codePoint >= 0x2066 && codePoint <= 0x206F)\n\t\t|| (codePoint >= 0xFFF9 && codePoint <= 0xFFFB)\n\t\t|| codePoint === 0x110BD\n\t\t|| codePoint === 0x110CD\n\t\t|| (codePoint >= 0x13430 && codePoint <= 0x1343F)\n\t\t|| (codePoint >= 0x1BCA0 && codePoint <= 0x1BCA3)\n\t\t|| (codePoint >= 0x1D173 && codePoint <= 0x1D17A)\n\t\t|| codePoint === 0xE0001\n\t\t|| (codePoint >= 0xE0020 && codePoint <= 0xE007F)\n\t);\n}\n\n/**\n * Creates a separate token of type `mtkcontrol` for each unicode control character.\n */\nfunction _extractControlCharacters(lineContent: string, tokens: LinePart[]): LinePart[] {\n\tlet result: LinePart[] = [], resultLen = 0;\n\tlet lastResultEndIndex = 0;\n\tlet charIndex = 0;\n\tfor (const token of tokens) {\n\t\tconst tokenEndIndex = token.endIndex;\n\t\tlet hasControlCharacters = false;\n\n\t\twhile (charIndex < tokenEndIndex) {\n\t\t\tconst codePoint = strings.getNextCodePoint(lineContent, tokenEndIndex, charIndex);\n\t\t\tconst nextCharIndex = charIndex + (codePoint >= 0x10000 ? 2 : 1);\n\t\t\tif (_isUnicodeControlCharacter(codePoint)) {\n\t\t\t\thasControlCharacters = true;\n\t\t\t\tif (charIndex > lastResultEndIndex) {\n\t\t\t\t\tresult[resultLen++] = new LinePart(charIndex, token.type, token.metadata);\n\t\t\t\t}\n\t\t\t\tresult[resultLen++] = new LinePart(nextCharIndex, 'mtkcontrol', token.metadata);\n\t\t\t\tlastResultEndIndex = nextCharIndex;\n\t\t\t}\n\t\t\tcharIndex = nextCharIndex;\n\t\t}\n\n\t\tif (!hasControlCharacters || tokenEndIndex > lastResultEndIndex) {\n\t\t\tresult[resultLen++] = token;\n\t\t\tlastResultEndIndex = tokenEndIndex;\n\t\t}\n\t}\n\n\treturn result;\n}\n\n/**\n * Inline decorations are \"merged\" on top of tokens."
}
~~~

**Result 14**

~~~
Edited src/vs/editor/common/viewLayout/viewLineRenderer.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/vs/editor/common/viewLayout/viewLineRenderer.ts",
 "old": "\t\t\t\t\t\t\tsb.write1(9249);\n\t\t\t\t\t\t} else {\n\t\t\t\t\t\t\tsb.write1(charCode);\n\t\t\t\t\t\t}\n\t\t\t\t}",
 "new": "\t\t\t\t\t\t\tsb.write1(9249);\n\t\t\t\t\t\t} else {\n\t\t\t\t\t\t\tconst codePoint = renderControlCharacters ? strings.getNextCodePoint(lineContent, partEndIndex, charIndex) : charCode;\n\t\t\t\t\t\t\tif (renderControlCharacters && _isUnicodeControlCharacter(codePoint)) {\n\t\t\t\t\t\t\t\tconst text = `[U+${codePoint.toString(16).toUpperCase().padStart(4, '0')}]`;\n\t\t\t\t\t\t\t\tsb.appendASCIIString(text);\n\t\t\t\t\t\t\t\tproducedCharacters = text.length;\n\t\t\t\t\t\t\t\tcharWidth = producedCharacters;\n\t\t\t\t\t\t\t\tif (codePoint >= 0x10000) {\n\t\t\t\t\t\t\t\t\t// The low surrogate was also consumed, map it to the same position\n\t\t\t\t\t\t\t\t\tcharIndex++;\n\t\t\t\t\t\t\t\t\tcharacterMapping.setColumnInfo(charIndex + 1, partIndex - partDisplacement, charOffsetInPart, partAbsoluteOffset);\n\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t} else {\n\t\t\t\t\t\t\t\tsb.write1(charCode);\n\t\t\t\t\t\t\t}\n\t\t\t\t\t\t}\n\t\t\t\t}"
}
~~~

**Result 15**

~~~
Edited src/vs/editor/common/viewLayout/viewLineRenderer.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/vs/editor/browser/viewParts/lines/viewLines.css",
 "old": "/* TODO@tokenization bootstrap fix */",
 "new": "/* Unicode control characters rendered as e.g. [U+202E] */\n.monaco-editor .mtkcontrol {\n\tbackground-color: rgba(150, 0, 0, 0.3);\n\tdirection: ltr;\n\tunicode-bidi: isolate;\n}\n\n/* TODO@tokenization bootstrap fix */"
}
~~~

**Result 16**

~~~
Edited src/vs/editor/browser/viewParts/lines/viewLines.css (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed && node /tmp/t/run.js vs/editor/test/common/viewLayout/viewLineRenderer.test vs/editor/test/common/viewLayout/lineDecorations.test vs/editor/test/browser/controller/cursor.test vs/editor/test/common/viewModel/viewModelImpl.test 2>&1 | cut -c1-300 | tail -40; node --max_old_space_size=6000 node_modules/typescript/bin/tsc -p src/tsconfig.json --noEmit 2>&1 | tail; node node_modules/eslint/bin/eslint.js -c .eslintrc.json src/vs/editor/common/viewLayout/viewLineRenderer.ts src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts | tail; git status --short",
 "timeout_s": 1200
}
~~~

**Result 17**

~~~
exit code 0, 309.3s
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
Error: Cannot find module 'sinon'
Require stack:
- /tmp/t/run.js
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:931:15)
    at Function.Module._load (internal/modules/cjs/loader.js:774:27)
    at Module.require (internal/modules/cjs/loader.js:1003:19)
    at require (internal/modules/cjs/helpers.js:107:18)
    at nodeRequire (/tmp/t/out/vs/loader.js:1071:24)
    at NodeScriptLoader.load (/tmp/t/out/vs/loader.js:865:39)
    at OnlyOnceScriptLoader.load (/tmp/t/out/vs/loader.js:619:32)
    at loadNextPath (/tmp/t/out/vs/loader.js:1677:41)
    at Object.errorback (/tmp/t/out/vs/loader.js:1685:25)
    at OnlyOnceScriptLoader.triggerErrorback (/tmp/t/out/vs/loader.js:632:36) {
  code: 'MODULE_NOT_FOUND',
  requireStack: [ '/tmp/t/run.js' ],
  phase: 'loading',
  moduleId: 'sinon',
  neededBy: [ 'vs/platform/instantiation/test/common/instantiationServiceMock' ]
}
  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-no-unexternalized-strings' was not found    code-no-unexternalized-strings
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering
  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns

✖ 14 problems (14 errors, 0 warnings)

 M src/vs/editor/browser/viewParts/lines/viewLines.css
 M src/vs/editor/common/viewLayout/viewLineRenderer.ts
 M src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts

~~~

**Assistant**

~~~
Type-check is clean, and the eslint errors are only its custom rules not being loaded. My runner couldn't resolve `sinon`, so I'm fixing that and rerunning.
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed && NODE_PATH=/testbed/node_modules node /tmp/t/run.js vs/editor/test/common/viewLayout/viewLineRenderer.test vs/editor/test/common/viewLayout/lineDecorations.test vs/editor/test/browser/controller/cursor.test 2>&1 | cut -c1-300 | grep -v \"=> $\" | tail -30; node node_modules/eslint/bin/eslint.js --rulesdir build/lib/eslint -c .eslintrc.json src/vs/editor/common/viewLayout/viewLineRenderer.ts src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts | tail -5; git diff src/vs/editor/common src/vs/editor/browser | grep -nP '^\\+ +\\S' ; rm -rf /tmp/t; git status --short",
 "timeout_s": 600
}
~~~

**Result 18**

~~~
exit code 0, 4.0s
    at Function.Module._safeInvokeFunction (/tmp/t/out/vs/loader.js:1160:45)
    at Function.Module._invokeFactory (/tmp/t/out/vs/loader.js:1179:29)
    at Module.complete (/tmp/t/out/vs/loader.js:1192:36)
    at ModuleManager._onModuleComplete (/tmp/t/out/vs/loader.js:1818:20)
    at ModuleManager._resolve (/tmp/t/out/vs/loader.js:1778:22)
    at ModuleManager.defineModule (/tmp/t/out/vs/loader.js:1421:18)
    at ModuleManager._onLoad (/tmp/t/out/vs/loader.js:1501:22)
    at Object.callback (/tmp/t/out/vs/loader.js:1682:31) {
  phase: 'factory',
  moduleId: 'vs/editor/common/modes/supports'
}
There is a dependency cycle between 'vs/editor/common/model/textModel' and 'vs/editor/common/model/bracketPairs/bracketPairsImpl'. The cyclic path follows:
vs/editor/common/model/textModel
There is a dependency cycle between 'vs/base/common/uri' and 'vs/base/common/marshalling'. The cyclic path follows:
vs/base/common/uri
/tmp/t/out/vs/css.js:69
            var i, len, nameAttr, hrefAttr, links = document.getElementsByTagName('link');
                                                    ^

ReferenceError: document is not defined
    at BrowserCSSLoader._linkTagExists (/tmp/t/out/vs/css.js:69:53)
    at BrowserCSSLoader.load (/tmp/t/out/vs/css.js:80:22)
    at CSSPlugin.load (/tmp/t/out/vs/css.js:103:29)
    at ModuleManager._loadPluginDependency (/tmp/t/out/vs/loader.js:1711:20)
    at ModuleManager._onModuleComplete (/tmp/t/out/vs/loader.js:1841:26)
    at ModuleManager._resolve (/tmp/t/out/vs/loader.js:1778:22)
    at ModuleManager.defineModule (/tmp/t/out/vs/loader.js:1421:18)
    at DefineFunc (/tmp/t/out/vs/loader.js:1868:27)
    at localDefineFunc (/tmp/t/out/vs/loader.js:909:41)
    at /tmp/t/out/vs/css.js:114:5
39:+ * Returns true for the non-ASCII code points in the Unicode general categories `Cc` (control) and `Cf` (format).
40:+ * These are usually invisible, but can change how the text around them is displayed (e.g. U+202E RIGHT-TO-LEFT OVERRIDE).
41:+ *
42:+ * Not included, because the rendering phase always makes them visible:
43:+ *  - ASCII control characters (control pictures)
44:+ *  - U+0085 NEXT LINE and U+FEFF BOM (replacement character)
45:+ */
76:+ * Creates a separate token of type `mtkcontrol` for each unicode control character.
77:+ */
 M src/vs/editor/browser/viewParts/lines/viewLines.css
 M src/vs/editor/common/viewLayout/viewLineRenderer.ts
 M src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts

~~~

**Assistant**

~~~
The cursor suite needs a DOM, which stopped the whole run, so the renderer tests still haven't run against the fix. I'll run just the viewLayout suites.
~~~

#### 19. bash

~~~
{
 "command": "mkdir -p /tmp/t && cat > /tmp/t/run.js <<'EOF'\nconst R='/testbed',O='/tmp/t/out',fs=require('fs'),p=require('path');\nconst ts=require(R+'/node_modules/typescript');\nfor(const d of ['vs/base/common','vs/editor','vs/platform','vs/nls.js','vs/loader.js'])(function w(f){const s=R+'/src/'+f;\n if(fs.statSync(s).isDirectory())return fs.readdirSync(s).forEach(e=>w(f+'/'+e));\n if(!/\\.(js|ts)$/.test(f)||f.endsWith('.d.ts'))return;\n const o=O+'/'+f.replace(/\\.ts$/,'.js');fs.mkdirSync(p.dirname(o),{recursive:true});const t=fs.readFileSync(s,'utf8');\n fs.writeFileSync(o,f.endsWith('.ts')?ts.transpileModule(t,{compilerOptions:{module:'amd',target:'es2020',experimentalDecorators:true,preserveConstEnums:true}}).outputText:t)})(d);\nconst M=require(R+'/node_modules/mocha');const m=new M({ui:'tdd',reporter:'dot'});\nconst l=require(O+'/vs/loader.js');l.config({baseUrl:O,nodeRequire:require,nodeMain:__filename,catchError:true});\nm.suite.emit('pre-require',global,'x',m);\nl(process.argv.slice(2),()=>m.run(f=>process.exit(f?1:0)),e=>{console.error(e);process.exit(2)});\nEOF\ncd /testbed; T=vs/editor/test/common/viewLayout; NODE_PATH=/testbed/node_modules node /tmp/t/run.js $T/viewLineRenderer.test $T/lineDecorations.test $T/linesLayout.test 2>&1 | cut -c1-400 | tail -50",
 "timeout_s": 600
}
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; node node_modules/eslint/bin/eslint.js --rulesdir build/lib/eslint -c .eslintrc.json src/vs/editor/common/viewLayout/viewLineRenderer.ts src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts; echo \"eslint $?\"; git diff -- src/vs/editor/common src/vs/editor/browser",
 "timeout_s": 300
}
~~~

**Result 19**

~~~
exit code 0, 50.1s
There is a dependency cycle between 'vs/editor/common/viewLayout/lineDecorations' and 'vs/editor/common/viewLayout/viewLineRenderer'. The cyclic path follows:
vs/editor/common/viewLayout/lineDecorations =>
vs/editor/common/viewLayout/viewLineRenderer =>
vs/editor/common/viewLayout/lineDecorations
There is a dependency cycle between 'vs/editor/common/modes' and 'vs/editor/common/modes/tokenizationRegistry'. The cyclic path follows:
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes
There is a dependency cycle between 'vs/base/common/uri' and 'vs/base/common/marshalling'. The cyclic path follows:
vs/base/common/uri =>
vs/base/common/marshalling =>
vs/base/common/uri


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․!․․․․․․․․

  89 passing (127ms)
  1 failing

  1) viewLineRenderer.renderLine 2
       issue #116939: character mapping for control characters outside the BMP:

      AssertionError [ERR_ASSERTION]: actual.getColumn(1, 0)
      + expected - actual

      -3
      +2

      at assertCharacterMapping3 (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:445:20)
      at Context.<anonymous> (/tmp/t/out/vs/editor/test/common/viewLayout/viewLineRenderer.test.js:1107:13)




~~~

**Result 20**

~~~
exit code 0, 3.4s
eslint 0
diff --git a/src/vs/editor/browser/viewParts/lines/viewLines.css b/src/vs/editor/browser/viewParts/lines/viewLines.css
index 2db08e15428..2bb0c42d87c 100644
--- a/src/vs/editor/browser/viewParts/lines/viewLines.css
+++ b/src/vs/editor/browser/viewParts/lines/viewLines.css
@@ -35,6 +35,13 @@
    display: inline-block;
 }

+/* Unicode control characters rendered as e.g. [U+202E] */
+.monaco-editor .mtkcontrol {
+	background-color: rgba(150, 0, 0, 0.3);
+	direction: ltr;
+	unicode-bidi: isolate;
+}
+
 /* TODO@tokenization bootstrap fix */
 /*.monaco-editor .view-line > span > span {
    float: none;
diff --git a/src/vs/editor/common/viewLayout/viewLineRenderer.ts b/src/vs/editor/common/viewLayout/viewLineRenderer.ts
index 6c070c5af72..8bf66f5da85 100644
--- a/src/vs/editor/common/viewLayout/viewLineRenderer.ts
+++ b/src/vs/editor/common/viewLayout/viewLineRenderer.ts
@@ -481,6 +481,10 @@ function resolveRenderLineInput(input: RenderLineInput): ResolvedRenderLineInput

        tokens = _applyRenderWhitespace(input, lineContent, len, tokens);
    }
+	if (input.renderControlCharacters && !input.isBasicASCII) {
+		// Must run before inline decorations are applied, such that those get merged on top
+		tokens = _extractControlCharacters(lineContent, tokens);
+	}
    let containsForeignElements = ForeignElementType.None;
    if (input.lineDecorations.length > 0) {
        for (let i = 0, len = input.lineDecorations.length; i < len; i++) {
@@ -775,6 +779,77 @@ function _applyRenderWhitespace(input: RenderLineInput, lineContent: string, len
    return result;
 }

+/**
+ * Returns true for the non-ASCII code points in the Unicode general categories `Cc` (control) and `Cf` (format).
+ * These are usually invisible, but can change how the text around them is displayed (e.g. U+202E RIGHT-TO-LEFT OVERRIDE).
+ *
+ * Not included, because the rendering phase always makes them visible:
+ *  - ASCII control characters (control pictures)
+ *  - U+0085 NEXT LINE and U+FEFF BOM (replacement character)
+ */
+function _isUnicodeControlCharacter(codePoint: number): boolean {
+	if (codePoint < 0x80) {
+		return false;
+	}
+	return (
+		(codePoint <= 0x9F && codePoint !== CharCode.NEXT_LINE)
+		|| codePoint === 0xAD
+		|| (codePoint >= 0x0600 && codePoint <= 0x0605)
+		|| codePoint === 0x061C
+		|| codePoint === 0x06DD
+		|| codePoint === 0x070F
+		|| (codePoint >= 0x0890 && codePoint <= 0x0891)
+		|| codePoint === 0x08E2
+		|| codePoint === 0x180E
+		|| (codePoint >= 0x200B && codePoint <= 0x200F)
+		|| (codePoint >= 0x202A && codePoint <= 0x202E)
+		|| (codePoint >= 0x2060 && codePoint <= 0x2064)
+		|| (codePoint >= 0x2066 && codePoint <= 0x206F)
+		|| (codePoint >= 0xFFF9 && codePoint <= 0xFFFB)
+		|| codePoint === 0x110BD
+		|| codePoint === 0x110CD
+		|| (codePoint >= 0x13430 && codePoint <= 0x1343F)
+		|| (codePoint >= 0x1BCA0 && codePoint <= 0x1BCA3)
+		|| (codePoint >= 0x1D173 && codePoint <= 0x1D17A)
+		|| codePoint === 0xE0001
+		|| (codePoint >= 0xE0020 && codePoint <= 0xE007F)
+	);
+}
+
+/**
+ * Creates a separate token of type `mtkcontrol` for each unicode control character.
+ */
+function _extractControlCharacters(lineContent: string, tokens: LinePart[]): LinePart[] {
+	let result: LinePart[] = [], resultLen = 0;
+	let lastResultEndIndex = 0;
+	let charIndex = 0;
+	for (const token of tokens) {
+		const tokenEndIndex = token.endIndex;
+		let hasControlCharacters = false;
+
+		while (charIndex < tokenEndIndex) {
+			const codePoint = strings.getNextCodePoint(lineContent, tokenEndIndex, charIndex);
+			const nextCharIndex = charIndex + (codePoint >= 0x10000 ? 2 : 1);
+			if (_isUnicodeControlCharacter(codePoint)) {
+				hasControlCharacters = true;
+				if (charIndex > lastResultEndIndex) {
+					result[resultLen++] = new LinePart(charIndex, token.type, token.metadata);
+				}
+				result[resultLen++] = new LinePart(nextCharIndex, 'mtkcontrol', token.metadata);
+				lastResultEndIndex = nextCharIndex;
+			}
+			charIndex = nextCharIndex;
+		}
+
+		if (!hasControlCharacters || tokenEndIndex > lastResultEndIndex) {
+			result[resultLen++] = token;
+			lastResultEndIndex = tokenEndIndex;
+		}
+	}
+
+	return result;
+}
+
 /**
  * Inline decorations are "merged" on top of tokens.
  * Special care must be taken when multiple inline decorations are at play and they overlap.
@@ -1006,7 +1081,20 @@ function _renderLine(input: ResolvedRenderLineInput, sb: IStringBuilder): Render
                            // DEL
                            sb.write1(9249);
                        } else {
-							sb.write1(charCode);
+							const codePoint = renderControlCharacters ? strings.getNextCodePoint(lineContent, partEndIndex, charIndex) : charCode;
+							if (renderControlCharacters && _isUnicodeControlCharacter(codePoint)) {
+								const text = `[U+${codePoint.toString(16).toUpperCase().padStart(4, '0')}]`;
+								sb.appendASCIIString(text);
+								producedCharacters = text.length;
+								charWidth = producedCharacters;
+								if (codePoint >= 0x10000) {
+									// The low surrogate was also consumed, map it to the same position
+									charIndex++;
+									characterMapping.setColumnInfo(charIndex + 1, partIndex - partDisplacement, charOffsetInPart, partAbsoluteOffset);
+								}
+							} else {
+								sb.write1(charCode);
+							}
                        }
                }


~~~

**Solver note**

~~~
The mapping test caught a real bug: clicks at the start of a two-unit character landed in the middle of its surrogate pair. I'll map them to the next offset, as ordinary surrogate pairs do, and fix my test's expectation to match.


~~~

#### 21. edit

~~~
{
 "path": "src/vs/editor/common/viewLayout/viewLineRenderer.ts",
 "old": "\t\t\t\t\t\t\t\t\t// The low surrogate was also consumed, map it to the same position\n\t\t\t\t\t\t\t\t\tcharIndex++;\n\t\t\t\t\t\t\t\t\tcharacterMapping.setColumnInfo(charIndex + 1, partIndex - partDisplacement, charOffsetInPart, partAbsoluteOffset);",
 "new": "\t\t\t\t\t\t\t\t\t// The low surrogate was also consumed. Map it one offset further, like for any other\n\t\t\t\t\t\t\t\t\t// surrogate pair, such that each rendered position maps back to a single column.\n\t\t\t\t\t\t\t\t\tcharIndex++;\n\t\t\t\t\t\t\t\t\tcharacterMapping.setColumnInfo(charIndex + 1, partIndex - partDisplacement, charOffsetInPart + 1, partAbsoluteOffset);"
}
~~~

**Result 21**

~~~
Edited src/vs/editor/common/viewLayout/viewLineRenderer.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts",
 "old": "\t\t\t[1, [1, 0]],\n\t\t\t[1, [1, 0]],\n\t\t\t[10, [2, 0]],",
 "new": "\t\t\t[1, [1, 0]],\n\t\t\t[2, [1, 1]],\n\t\t\t[10, [2, 0]],"
}
~~~

**Result 22**

~~~
Edited src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; T=vs/editor/test/common/viewLayout; NODE_PATH=/testbed/node_modules node /tmp/t/run.js $T/viewLineRenderer.test $T/lineDecorations.test $T/linesLayout.test 2>&1 | cut -c1-400 | tail -20; grep -n \"surrogate\" -i src/vs/editor/common/model/textModel.ts | head -20; node --max_old_space_size=6000 node_modules/typescript/bin/tsc -p src/tsconfig.json --noEmit; echo tsc $?; rm -rf /tmp/t; git status --short",
 "timeout_s": 900
}
~~~

**Result 23**

~~~
exit code 0, 184.7s
There is a dependency cycle between 'vs/editor/common/viewLayout/lineDecorations' and 'vs/editor/common/viewLayout/viewLineRenderer'. The cyclic path follows:
vs/editor/common/viewLayout/lineDecorations =>
vs/editor/common/viewLayout/viewLineRenderer =>
vs/editor/common/viewLayout/lineDecorations
There is a dependency cycle between 'vs/editor/common/modes' and 'vs/editor/common/modes/tokenizationRegistry'. The cyclic path follows:
vs/editor/common/modes =>
vs/editor/common/modes/tokenizationRegistry =>
vs/editor/common/modes
There is a dependency cycle between 'vs/base/common/uri' and 'vs/base/common/marshalling'. The cyclic path follows:
vs/base/common/uri =>
vs/base/common/marshalling =>
vs/base/common/uri


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  90 passing (208ms)

162:	 * Even allowed in surrogate pairs
166:	 * Not allowed in surrogate pairs
168:	SurrogatePairs = 1,
925:	 * Validates `range` is within buffer bounds, but allows it to sit in between surrogate pairs, etc.
1020:		if (validationType === StringOffsetValidationType.SurrogatePairs) {
1023:			if (strings.isHighSurrogate(charCodeBefore)) {
1053:		if (validationType === StringOffsetValidationType.SurrogatePairs) {
1054:			// If the position would end up in the middle of a high-low surrogate pair,
1058:			if (strings.isHighSurrogate(charCodeBefore)) {
1067:		const validationType = StringOffsetValidationType.SurrogatePairs;
1093:		if (validationType === StringOffsetValidationType.SurrogatePairs) {
1097:			const startInsideSurrogatePair = strings.isHighSurrogate(charCodeBeforeStart);
1098:			const endInsideSurrogatePair = strings.isHighSurrogate(charCodeBeforeEnd);
1100:			if (!startInsideSurrogatePair && !endInsideSurrogatePair) {
1110:		const validationType = StringOffsetValidationType.SurrogatePairs;
1128:		if (validationType === StringOffsetValidationType.SurrogatePairs) {
1132:			const startInsideSurrogatePair = strings.isHighSurrogate(charCodeBeforeStart);
1133:			const endInsideSurrogatePair = strings.isHighSurrogate(charCodeBeforeEnd);
1135:			if (!startInsideSurrogatePair && !endInsideSurrogatePair) {
1144:			if (startInsideSurrogatePair && endInsideSurrogatePair) {
tsc 0
 M src/vs/editor/browser/viewParts/lines/viewLines.css
 M src/vs/editor/common/viewLayout/viewLineRenderer.ts
 M src/vs/editor/test/common/viewLayout/viewLineRenderer.test.ts

~~~

**Assistant**

~~~
With `editor.renderControlCharacters` on, VS Code now shows the hidden Unicode control characters from the issue. The example renders as:

```
transferBalance(5678,[U+202E]6776,4321[U+202C],"USD");
```

The override character is replaced by visible text, so it no longer reorders what follows and the arguments appear in their real order. All 90 view layout tests pass, including the ones I added, and the `src` type-check and lint are clean. I haven't looked at it in a running editor. I also couldn't run the cursor tests, because they need a browser environment.

**What changed**
- **`viewLineRenderer.ts`**: every character in the `Cc` and `Cf` categories is now made visible, as the issue suggests, including those outside the basic plane such as invisible "tag" characters. Each one gets its own `mtkcontrol` span, and tab stops and click/cursor positions account for the wider text.
- **`viewLines.css`**: these markers get a light red background and are kept from being reordered inside right-to-left text.
- **Unchanged**: ASCII control characters still use symbols like `␡`, and BOM, NEL and the line/paragraph separators still show as `�`. Nothing changes when the option is off.
- **Tests**: I added cases to `viewLineRenderer.test.ts` for the issue's example, the full category range, token boundaries, decorations, tabs and right-to-left text.

**Worth knowing**
- **Marker format**: the issue doesn't specify one. I chose `[U+202E]`, which matches how I remember VS Code's own later fix, rather than the issue's `<U+202E>`, which looks like code.
- **Emoji and some scripts**: `Cf` includes the zero-width joiner, so with the option on, combined emoji and some Persian or Indic text will be split by markers.
- **Still off by default**: users who haven't enabled the option are not protected. Changing the default is a separate decision.
- **Word wrap**: wrapping still counts each of these characters as one column, so a wrapped line containing several markers can run past the wrap column.
~~~

Session completed.
