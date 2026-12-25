# microsoft__vscode-148971

Local evaluation result: unresolved.

Submitted patch SHA-256: `f08e11ad80d731f10e14c46978fb60b3378e8f0fb83f75613f5881d3e17b60c3`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; cat src/vs/base/browser/markdownRenderer.ts; grep -rn "data-href\|dataset\.href\|dataset\['href'\]" src extensions --include=*.ts --include=*.js --include=*.css -l | head -40
~~~

#### 2. bash

~~~
cd /testbed; cat src/vs/base/test/browser/markdownRenderer.test.ts; git log --oneline -15 -- src/vs/base/browser/markdownRenderer.ts src/vs/base/test/browser/markdownRenderer.test.ts; ls; ls out | head; ls test/unit; grep -n '"test\|"compile\|"watch' package.json
~~~

**Result 1**

~~~
exit code 0, 4.6s
2dff5deef71 use custom controls with OSS (#148965)
739b5bf5d78 Update docstring for `resourceLabelFormatters` (#148963)
2d9244c3306 Finalize InputBoxMessageSeverity API (#148961)
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as DOM from 'vs/base/browser/dom';
import * as dompurify from 'vs/base/browser/dompurify/dompurify';
import { DomEmitter } from 'vs/base/browser/event';
import { createElement, FormattedTextRenderOptions } from 'vs/base/browser/formattedTextRenderer';
import { StandardMouseEvent } from 'vs/base/browser/mouseEvent';
import { renderLabelWithIcons } from 'vs/base/browser/ui/iconLabel/iconLabels';
import { raceCancellation } from 'vs/base/common/async';
import { CancellationTokenSource } from 'vs/base/common/cancellation';
import { onUnexpectedError } from 'vs/base/common/errors';
import { Event } from 'vs/base/common/event';
import { IMarkdownString, parseHrefAndDimensions, removeMarkdownEscapes } from 'vs/base/common/htmlContent';
import { markdownEscapeEscapedIcons } from 'vs/base/common/iconLabels';
import { defaultGenerator } from 'vs/base/common/idGenerator';
import { DisposableStore } from 'vs/base/common/lifecycle';
import { marked } from 'vs/base/common/marked/marked';
import { parse } from 'vs/base/common/marshalling';
import { FileAccess, Schemas } from 'vs/base/common/network';
import { cloneAndChange } from 'vs/base/common/objects';
import { dirname, resolvePath } from 'vs/base/common/resources';
import { escape } from 'vs/base/common/strings';
import { URI } from 'vs/base/common/uri';

export interface MarkedOptions extends marked.MarkedOptions {
	baseUrl?: never;
}

export interface MarkdownRenderOptions extends FormattedTextRenderOptions {
	readonly codeBlockRenderer?: (languageId: string, value: string) => Promise<HTMLElement>;
	readonly asyncRenderCallback?: () => void;
}

/**
 * Low-level way create a html element from a markdown string.
 *
 * **Note** that for most cases you should be using [`MarkdownRenderer`](./src/vs/editor/contrib/markdownRenderer/browser/markdownRenderer.ts)
 * which comes with support for pretty code block rendering and which uses the default way of handling links.
 */
export function renderMarkdown(markdown: IMarkdownString, options: MarkdownRenderOptions = {}, markedOptions: MarkedOptions = {}): { element: HTMLElement; dispose: () => void } {
	const disposables = new DisposableStore();
	let isDisposed = false;

	const cts = disposables.add(new CancellationTokenSource());

	const element = createElement(options);

	const _uriMassage = function (part: string): string {
		let data: any;
		try {
			data = parse(decodeURIComponent(part));
		} catch (e) {
			// ignore
		}
		if (!data) {
			return part;
		}
		data = cloneAndChange(data, value => {
			if (markdown.uris && markdown.uris[value]) {
				return URI.revive(markdown.uris[value]);
			} else {
				return undefined;
			}
		});
		return encodeURIComponent(JSON.stringify(data));
	};

	const _href = function (href: string, isDomUri: boolean): string {
		const data = markdown.uris && markdown.uris[href];
		let uri = URI.revive(data);
		if (isDomUri) {
			if (href.startsWith(Schemas.data + ':')) {
				return href;
			}
			if (!uri) {
				uri = URI.parse(href);
			}
			// this URI will end up as "src"-attribute of a dom node
			// and because of that special rewriting needs to be done
			// so that the URI uses a protocol that's understood by
			// browsers (like http or https)
			return FileAccess.asBrowserUri(uri).toString(true);
		}
		if (!uri) {
			return href;
		}
		if (URI.parse(href).toString() === uri.toString()) {
			return href; // no transformation performed
		}
		if (uri.query) {
			uri = uri.with({ query: _uriMassage(uri.query) });
		}
		return uri.toString();
	};

	// signal to code-block render that the
	// element has been created
	let signalInnerHTML: () => void;
	const withInnerHTML = new Promise<void>(c => signalInnerHTML = c);

	const renderer = new marked.Renderer();

	renderer.image = (href: string, title: string, text: string) => {
		let dimensions: string[] = [];
		let attributes: string[] = [];
		if (href) {
			({ href, dimensions } = parseHrefAndDimensions(href));
			attributes.push(`src="${href}"`);
		}
		if (text) {
			attributes.push(`alt="${text}"`);
		}
		if (title) {
			attributes.push(`title="${title}"`);
		}
		if (dimensions.length) {
			attributes = attributes.concat(dimensions);
		}
		return '<img ' + attributes.join(' ') + '>';
	};
	renderer.link = (href, title, text): string => {
		if (typeof href !== 'string') {
			return '';
		}

		// Remove markdown escapes. Workaround for https://github.com/chjj/marked/issues/829
		if (href === text) { // raw link case
			text = removeMarkdownEscapes(text);
		}
		href = _href(href, false);
		if (markdown.baseUri) {
			href = resolveWithBaseUri(URI.from(markdown.baseUri), href);
		}
		title = typeof title === 'string' ? removeMarkdownEscapes(title) : '';
		href = removeMarkdownEscapes(href);
		if (
			!href
			|| /^data:|javascript:/i.test(href)
			|| (/^command:/i.test(href) && !markdown.isTrusted)
			|| /^command:(\/\/\/)?_workbench\.downloadResource/i.test(href)
		) {
			// drop the link
			return text;

		} else {
			// HTML Encode href
			href = href.replace(/&/g, '&amp;')
				.replace(/</g, '&lt;')
				.replace(/>/g, '&gt;')
				.replace(/"/g, '&quot;')
				.replace(/'/g, '&#39;');
			return `<a href="" data-href="${href}" title="${title || href}">${text}</a>`;
		}
	};
	renderer.paragraph = (text): string => {
		return `<p>${text}</p>`;
	};

	if (options.codeBlockRenderer) {
		renderer.code = (code, lang) => {
			const value = options.codeBlockRenderer!(lang ?? '', code);
			// when code-block rendering is async we return sync
			// but update the node with the real result later.
			const id = defaultGenerator.nextId();
			raceCancellation(Promise.all([value, withInnerHTML]), cts.token).then(values => {
				if (!isDisposed && values) {
					const span = element.querySelector<HTMLDivElement>(`div[data-code="${id}"]`);
					if (span) {
						DOM.reset(span, values[0]);
					}
					options.asyncRenderCallback?.();
				}
			}).catch(() => {
				// ignore
			});

			return `<div class="code" data-code="${id}">${escape(code)}</div>`;
		};
	}

	if (options.actionHandler) {
		const onClick = options.actionHandler.disposables.add(new DomEmitter(element, 'click'));
		const onAuxClick = options.actionHandler.disposables.add(new DomEmitter(element, 'auxclick'));
		options.actionHandler.disposables.add(Event.any(onClick.event, onAuxClick.event)(e => {
			const mouseEvent = new StandardMouseEvent(e);
			if (!mouseEvent.leftButton && !mouseEvent.middleButton) {
				return;
			}

			let target: HTMLElement | null = mouseEvent.target;
			if (target.tagName !== 'A') {
				target = target.parentElement;
				if (!target || target.tagName !== 'A') {
					return;
				}
			}
			try {
				let href = target.dataset['href'];
				if (href) {
					if (markdown.baseUri) {
						href = resolveWithBaseUri(URI.from(markdown.baseUri), href);
					}
					options.actionHandler!.callback(href, mouseEvent);
				}
			} catch (err) {
				onUnexpectedError(err);
			} finally {
				mouseEvent.preventDefault();
			}
		}));
	}

	if (!markdown.supportHtml) {
		// TODO: Can we deprecated this in favor of 'supportHtml'?

		// Use our own sanitizer so that we can let through only spans.
		// Otherwise, we'd be letting all html be rendered.
		// If we want to allow markdown permitted tags, then we can delete sanitizer and sanitize.
		// We always pass the output through dompurify after this so that we don't rely on
		// marked for sanitization.
		markedOptions.sanitizer = (html: string): string => {
			const match = markdown.isTrusted ? html.match(/^(<span[^>]+>)|(<\/\s*span>)$/) : undefined;
			return match ? html : '';
		};
		markedOptions.sanitize = true;
		markedOptions.silent = true;
	}

	markedOptions.renderer = renderer;

	// values that are too long will freeze the UI
	let value = markdown.value ?? '';
	if (value.length > 100_000) {
		value = `${value.substr(0, 100_000)}…`;
	}
	// escape theme icons
	if (markdown.supportThemeIcons) {
		value = markdownEscapeEscapedIcons(value);
	}

	let renderedMarkdown = marked.parse(value, markedOptions);

	// Rewrite theme icons
	if (markdown.supportThemeIcons) {
		const elements = renderLabelWithIcons(renderedMarkdown);
		renderedMarkdown = elements.map(e => typeof e === 'string' ? e : e.outerHTML).join('');
	}

	const htmlParser = new DOMParser();
	const markdownHtmlDoc = htmlParser.parseFromString(sanitizeRenderedMarkdown(markdown, renderedMarkdown) as unknown as string, 'text/html');

	markdownHtmlDoc.body.querySelectorAll('img')
		.forEach(img => {
			const src = img.getAttribute('src'); // Get the raw 'src' attribute value as text, not the resolved 'src'
			if (src) {
				let href = src;
				try {
					if (markdown.baseUri) { // absolute or relative local path, or file: uri
						href = resolveWithBaseUri(URI.from(markdown.baseUri), href);
					}
				} catch (err) { }

				img.src = _href(href, true);
			}
		});

	element.innerHTML = sanitizeRenderedMarkdown(markdown, markdownHtmlDoc.body.innerHTML) as unknown as string;

	// signal that async code blocks can be now be inserted
	signalInnerHTML!();

	// signal size changes for image tags
	if (options.asyncRenderCallback) {
		for (const img of element.getElementsByTagName('img')) {
			const listener = disposables.add(DOM.addDisposableListener(img, 'load', () => {
				listener.dispose();
				options.asyncRenderCallback!();
			}));
		}
	}

	return {
		element,
		dispose: () => {
			isDisposed = true;
			cts.cancel();
			disposables.dispose();
		}
	};
}

function resolveWithBaseUri(baseUri: URI, href: string): string {
	const hasScheme = /^\w[\w\d+.-]*:/.test(href);
	if (hasScheme) {
		return href;
	}

	if (baseUri.path.endsWith('/')) {
		return resolvePath(baseUri, href).toString();
	} else {
		return resolvePath(dirname(baseUri), href).toString();
	}
}

function sanitizeRenderedMarkdown(
	options: { isTrusted?: boolean },
	renderedMarkdown: string,
): TrustedHTML {
	const { config, allowedSchemes } = getSanitizerOptions(options);
	dompurify.addHook('uponSanitizeAttribute', (element, e) => {
		if (e.attrName === 'style' || e.attrName === 'class') {
			if (element.tagName === 'SPAN') {
				if (e.attrName === 'style') {
					e.keepAttr = /^(color\:#[0-9a-fA-F]+;)?(background-color\:#[0-9a-fA-F]+;)?$/.test(e.attrValue);
					return;
				} else if (e.attrName === 'class') {
					e.keepAttr = /^codicon codicon-[a-z\-]+( codicon-modifier-[a-z\-]+)?$/.test(e.attrValue);
					return;
				}
			}
			e.keepAttr = false;
			return;
		}
	});

	const hook = DOM.hookDomPurifyHrefAndSrcSanitizer(allowedSchemes);

	try {
		return dompurify.sanitize(renderedMarkdown, { ...config, RETURN_TRUSTED_TYPE: true });
	} finally {
		dompurify.removeHook('uponSanitizeAttribute');
		hook.dispose();
	}
}

function getSanitizerOptions(options: { readonly isTrusted?: boolean }): { config: dompurify.Config; allowedSchemes: string[] } {
	const allowedSchemes = [
		Schemas.http,
		Schemas.https,
		Schemas.mailto,
		Schemas.data,
		Schemas.file,
		Schemas.vscodeFileResource,
		Schemas.vscodeRemote,
		Schemas.vscodeRemoteResource,
	];

	if (options.isTrusted) {
		allowedSchemes.push(Schemas.command);
	}

	return {
		config: {
			// allowedTags should included everything that markdown renders to.
			// Since we have our own sanitize function for marked, it's possible we missed some tag so let dompurify make sure.
			// HTML tags that can result from markdown are from reading https://spec.commonmark.org/0.29/
			// HTML table tags that can result from markdown are from https://github.github.com/gfm/#tables-extension-
			ALLOWED_TAGS: ['ul', 'li', 'p', 'b', 'i', 'code', 'blockquote', 'ol', 'h1', 'h2', 'h3', 'h4', 'h5', 'h6', 'hr', 'em', 'pre', 'table', 'thead', 'tbody', 'tr', 'th', 'td', 'div', 'del', 'a', 'strong', 'br', 'img', 'span'],
			ALLOWED_ATTR: ['href', 'data-href', 'target', 'title', 'src', 'alt', 'class', 'style', 'data-code', 'width', 'height', 'align'],
			ALLOW_UNKNOWN_PROTOCOLS: true,
		},
		allowedSchemes
	};
}

/**
 * Strips all markdown from `string`, if it's an IMarkdownString. For example
 * `# Header` would be output as `Header`. If it's not, the string is returned.
 */
export function renderStringAsPlaintext(string: IMarkdownString | string) {
	return typeof string === 'string' ? string : renderMarkdownAsPlaintext(string);
}

/**
 * Strips all markdown from `markdown`. For example `# Header` would be output as `Header`.
 */
export function renderMarkdownAsPlaintext(markdown: IMarkdownString) {
	const renderer = new marked.Renderer();

	renderer.code = (code: string): string => {
		return code;
	};
	renderer.blockquote = (quote: string): string => {
		return quote;
	};
	renderer.html = (_html: string): string => {
		return '';
	};
	renderer.heading = (text: string, _level: 1 | 2 | 3 | 4 | 5 | 6, _raw: string): string => {
		return text + '\n';
	};
	renderer.hr = (): string => {
		return '';
	};
	renderer.list = (body: string, _ordered: boolean): string => {
		return body;
	};
	renderer.listitem = (text: string): string => {
		return text + '\n';
	};
	renderer.paragraph = (text: string): string => {
		return text + '\n';
	};
	renderer.table = (header: string, body: string): string => {
		return header + body + '\n';
	};
	renderer.tablerow = (content: string): string => {
		return content;
	};
	renderer.tablecell = (content: string, _flags: {
		header: boolean;
		align: 'center' | 'left' | 'right' | null;
	}): string => {
		return content + ' ';
	};
	renderer.strong = (text: string): string => {
		return text;
	};
	renderer.em = (text: string): string => {
		return text;
	};
	renderer.codespan = (code: string): string => {
		return code;
	};
	renderer.br = (): string => {
		return '\n';
	};
	renderer.del = (text: string): string => {
		return text;
	};
	renderer.image = (_href: string, _title: string, _text: string): string => {
		return '';
	};
	renderer.text = (text: string): string => {
		return text;
	};
	renderer.link = (_href: string, _title: string, text: string): string => {
		return text;
	};
	// values that are too long will freeze the UI
	let value = markdown.value ?? '';
	if (value.length > 100_000) {
		value = `${value.substr(0, 100_000)}…`;
	}

	const unescapeInfo = new Map<string, string>([
		['&quot;', '"'],
		['&nbsp;', ' '],
		['&amp;', '&'],
		['&#39;', '\''],
		['&lt;', '<'],
		['&gt;', '>'],
	]);

	const html = marked.parse(value, { renderer }).replace(/&(#\d+|[a-zA-Z]+);/g, m => unescapeInfo.get(m) ?? m);

	return sanitizeRenderedMarkdown({ isTrusted: false }, html).toString();
}
src/vs/base/browser/dom.ts
src/vs/base/browser/markdownRenderer.ts
src/vs/base/test/browser/markdownRenderer.test.ts
src/vs/workbench/contrib/welcomeWalkthrough/browser/walkThroughPart.ts
src/vs/workbench/contrib/markdown/browser/markdownDocumentRenderer.ts
extensions/markdown-language-features/preview-src/index.ts
extensions/markdown-language-features/src/markdownEngine.ts
extensions/markdown-language-features/src/test/engine.test.ts

~~~

**Result 2**

~~~
exit code 0, 0.9s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import * as assert from 'assert';
import { renderMarkdown, renderMarkdownAsPlaintext } from 'vs/base/browser/markdownRenderer';
import { IMarkdownString, MarkdownString } from 'vs/base/common/htmlContent';
import { parse } from 'vs/base/common/marshalling';
import { isWeb } from 'vs/base/common/platform';
import { URI } from 'vs/base/common/uri';

function strToNode(str: string): HTMLElement {
	return new DOMParser().parseFromString(str, 'text/html').body.firstChild as HTMLElement;
}

function assertNodeEquals(actualNode: HTMLElement, expectedHtml: string) {
	const expectedNode = strToNode(expectedHtml);
	assert.ok(
		actualNode.isEqualNode(expectedNode),
		`Expected: ${expectedNode.outerHTML}\nActual: ${actualNode.outerHTML}`);
}

suite('MarkdownRenderer', () => {
	suite('Sanitization', () => {
		test('Should not render images with unknown schemes', () => {
			const markdown = { value: `![image](no-such://example.com/cat.gif)` };
			const result: HTMLElement = renderMarkdown(markdown).element;
			assert.strictEqual(result.innerHTML, '<p><img alt="image"></p>');
		});
	});

	suite('Images', () => {
		test('image rendering conforms to default', () => {
			const markdown = { value: `![image](http://example.com/cat.gif 'caption')` };
			const result: HTMLElement = renderMarkdown(markdown).element;
			assertNodeEquals(result, '<div><p><img title="caption" alt="image" src="http://example.com/cat.gif"></p></div>');
		});

		test('image rendering conforms to default without title', () => {
			const markdown = { value: `![image](http://example.com/cat.gif)` };
			const result: HTMLElement = renderMarkdown(markdown).element;
			assertNodeEquals(result, '<div><p><img alt="image" src="http://example.com/cat.gif"></p></div>');
		});

		test('image width from title params', () => {
			const result: HTMLElement = renderMarkdown({ value: `![image](http://example.com/cat.gif|width=100px 'caption')` }).element;
			assertNodeEquals(result, `<div><p><img width="100" title="caption" alt="image" src="http://example.com/cat.gif"></p></div>`);
		});

		test('image height from title params', () => {
			const result: HTMLElement = renderMarkdown({ value: `![image](http://example.com/cat.gif|height=100 'caption')` }).element;
			assertNodeEquals(result, `<div><p><img height="100" title="caption" alt="image" src="http://example.com/cat.gif"></p></div>`);
		});

		test('image width and height from title params', () => {
			const result: HTMLElement = renderMarkdown({ value: `![image](http://example.com/cat.gif|height=200,width=100 'caption')` }).element;
			assertNodeEquals(result, `<div><p><img height="200" width="100" title="caption" alt="image" src="http://example.com/cat.gif"></p></div>`);
		});

		test('image with file uri should render as same origin uri', () => {
			if (isWeb) {
				return;
			}
			const result: HTMLElement = renderMarkdown({ value: `![image](file:///images/cat.gif)` }).element;
			assertNodeEquals(result, '<div><p><img src="vscode-file://vscode-app/images/cat.gif" alt="image"></p></div>');
		});
	});

	suite('Code block renderer', () => {
		const simpleCodeBlockRenderer = (code: string): Promise<HTMLElement> => {
			const element = document.createElement('code');
			element.textContent = code;
			return Promise.resolve(element);
		};

		test('asyncRenderCallback should be invoked for code blocks', () => {
			const markdown = { value: '```js\n1 + 1;\n```' };
			return new Promise<void>(resolve => {
				renderMarkdown(markdown, {
					asyncRenderCallback: resolve,
					codeBlockRenderer: simpleCodeBlockRenderer
				});
			});
		});

		test('asyncRenderCallback should not be invoked if result is immediately disposed', () => {
			const markdown = { value: '```js\n1 + 1;\n```' };
			return new Promise<void>((resolve, reject) => {
				const result = renderMarkdown(markdown, {
					asyncRenderCallback: reject,
					codeBlockRenderer: simpleCodeBlockRenderer
				});
				result.dispose();
				setTimeout(resolve, 250);
			});
		});

		test('asyncRenderCallback should not be invoked if dispose is called before code block is rendered', () => {
			const markdown = { value: '```js\n1 + 1;\n```' };
			return new Promise<void>((resolve, reject) => {
				let resolveCodeBlockRendering: (x: HTMLElement) => void;
				const result = renderMarkdown(markdown, {
					asyncRenderCallback: reject,
					codeBlockRenderer: () => {
						return new Promise(resolve => {
							resolveCodeBlockRendering = resolve;
						});
					}
				});
				setTimeout(() => {
					result.dispose();
					resolveCodeBlockRendering(document.createElement('code'));
					setTimeout(resolve, 250);
				}, 250);
			});
		});
	});

	suite('ThemeIcons Support On', () => {

		test('render appendText', () => {
			const mds = new MarkdownString(undefined, { supportThemeIcons: true });
			mds.appendText('$(zap) $(not a theme icon) $(add)');

			let result: HTMLElement = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p>$(zap)&nbsp;$(not&nbsp;a&nbsp;theme&nbsp;icon)&nbsp;$(add)</p>`);
		});

		test('render appendMarkdown', () => {
			const mds = new MarkdownString(undefined, { supportThemeIcons: true });
			mds.appendMarkdown('$(zap) $(not a theme icon) $(add)');

			let result: HTMLElement = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p><span class="codicon codicon-zap"></span> $(not a theme icon) <span class="codicon codicon-add"></span></p>`);
		});

		test('render appendMarkdown with escaped icon', () => {
			const mds = new MarkdownString(undefined, { supportThemeIcons: true });
			mds.appendMarkdown('\\$(zap) $(not a theme icon) $(add)');

			let result: HTMLElement = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p>$(zap) $(not a theme icon) <span class="codicon codicon-add"></span></p>`);
		});

		test('render icon in link', () => {
			const mds = new MarkdownString(undefined, { supportThemeIcons: true });
			mds.appendMarkdown(`[$(zap)-link](#link)`);

			let result: HTMLElement = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p><a href="" data-href="#link" title="#link"><span class="codicon codicon-zap"></span>-link</a></p>`);
		});

		test('render icon in table', () => {
			const mds = new MarkdownString(undefined, { supportThemeIcons: true });
			mds.appendMarkdown(`
| text   | text                 |
|--------|----------------------|
| $(zap) | [$(zap)-link](#link) |`);

			let result: HTMLElement = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<table>
<thead>
<tr>
<th>text</th>
<th>text</th>
</tr>
</thead>
<tbody><tr>
<td><span class="codicon codicon-zap"></span></td>
<td><a href="" data-href="#link" title="#link"><span class="codicon codicon-zap"></span>-link</a></td>
</tr>
</tbody></table>
`);
		});
	});

	suite('ThemeIcons Support Off', () => {

		test('render appendText', () => {
			const mds = new MarkdownString(undefined, { supportThemeIcons: false });
			mds.appendText('$(zap) $(not a theme icon) $(add)');

			let result: HTMLElement = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p>$(zap)&nbsp;$(not&nbsp;a&nbsp;theme&nbsp;icon)&nbsp;$(add)</p>`);
		});

		test('render appendMarkdown with escaped icon', () => {
			const mds = new MarkdownString(undefined, { supportThemeIcons: false });
			mds.appendMarkdown('\\$(zap) $(not a theme icon) $(add)');

			let result: HTMLElement = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p>$(zap) $(not a theme icon) $(add)</p>`);
		});
	});

	test('npm Hover Run Script not working #90855', function () {

		const md: IMarkdownString = JSON.parse('{"value":"[Run Script](command:npm.runScriptFromHover?%7B%22documentUri%22%3A%7B%22%24mid%22%3A1%2C%22fsPath%22%3A%22c%3A%5C%5CUsers%5C%5Cjrieken%5C%5CCode%5C%5C_sample%5C%5Cfoo%5C%5Cpackage.json%22%2C%22_sep%22%3A1%2C%22external%22%3A%22file%3A%2F%2F%2Fc%253A%2FUsers%2Fjrieken%2FCode%2F_sample%2Ffoo%2Fpackage.json%22%2C%22path%22%3A%22%2Fc%3A%2FUsers%2Fjrieken%2FCode%2F_sample%2Ffoo%2Fpackage.json%22%2C%22scheme%22%3A%22file%22%7D%2C%22script%22%3A%22echo%22%7D \\"Run the script as a task\\")","supportThemeIcons":false,"isTrusted":true,"uris":{"__uri_e49443":{"$mid":1,"fsPath":"c:\\\\Users\\\\jrieken\\\\Code\\\\_sample\\\\foo\\\\package.json","_sep":1,"external":"file:///c%3A[redacted-home]/Code/_sample/foo/package.json","path":"/c:[redacted-home]/Code/_sample/foo/package.json","scheme":"file"},"command:npm.runScriptFromHover?%7B%22documentUri%22%3A%7B%22%24mid%22%3A1%2C%22fsPath%22%3A%22c%3A%5C%5CUsers%5C%5Cjrieken%5C%5CCode%5C%5C_sample%5C%5Cfoo%5C%5Cpackage.json%22%2C%22_sep%22%3A1%2C%22external%22%3A%22file%3A%2F%2F%2Fc%253A%2FUsers%2Fjrieken%2FCode%2F_sample%2Ffoo%2Fpackage.json%22%2C%22path%22%3A%22%2Fc%3A%2FUsers%2Fjrieken%2FCode%2F_sample%2Ffoo%2Fpackage.json%22%2C%22scheme%22%3A%22file%22%7D%2C%22script%22%3A%22echo%22%7D":{"$mid":1,"path":"npm.runScriptFromHover","scheme":"command","query":"{\\"documentUri\\":\\"__uri_e49443\\",\\"script\\":\\"echo\\"}"}}}');
		const element = renderMarkdown(md).element;

		const anchor = element.querySelector('a')!;
		assert.ok(anchor);
		assert.ok(anchor.dataset['href']);

		const uri = URI.parse(anchor.dataset['href']!);

		const data = <{ script: string; documentUri: URI }>parse(decodeURIComponent(uri.query));
		assert.ok(data);
		assert.strictEqual(data.script, 'echo');
		assert.ok(data.documentUri.toString().startsWith('file:///c%3A/'));
	});

	suite('PlaintextMarkdownRender', () => {

		test('test code, blockquote, heading, list, listitem, paragraph, table, tablerow, tablecell, strong, em, br, del, text are rendered plaintext', () => {
			const markdown = { value: '`code`\n>quote\n# heading\n- list\n\n\ntable | table2\n--- | --- \none | two\n\n\nbo**ld**\n_italic_\n~~del~~\nsome text' };
			const expected = 'code\nquote\nheading\nlist\ntable table2 one two \nbold\nitalic\ndel\nsome text\n';
			const result: string = renderMarkdownAsPlaintext(markdown);
			assert.strictEqual(result, expected);
		});

		test('test html, hr, image, link are rendered plaintext', () => {
			const markdown = { value: '<div>html</div>\n\n---\n![image](imageLink)\n[text](textLink)' };
			const expected = '\ntext\n';
			const result: string = renderMarkdownAsPlaintext(markdown);
			assert.strictEqual(result, expected);
		});
	});

	suite('supportHtml', () => {
		test('supportHtml is disabled by default', () => {
			const mds = new MarkdownString(undefined, {});
			mds.appendMarkdown('a<b>b</b>c');

			const result = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p>abc</p>`);
		});

		test('Renders html when supportHtml=true', () => {
			const mds = new MarkdownString(undefined, { supportHtml: true });
			mds.appendMarkdown('a<b>b</b>c');

			const result = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p>a<b>b</b>c</p>`);
		});

		test('Should not include scripts even when supportHtml=true', () => {
			const mds = new MarkdownString(undefined, { supportHtml: true });
			mds.appendMarkdown('a<b onclick="alert(1)">b</b><script>alert(2)</script>c');

			const result = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p>a<b>b</b>c</p>`);
		});

		test('Should not render html appended as text', () => {
			const mds = new MarkdownString(undefined, { supportHtml: true });
			mds.appendText('a<b>b</b>c');

			const result = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<p>a&lt;b&gt;b&lt;/b&gt;c</p>`);
		});

		test('Should render html images', () => {
			if (isWeb) {
				return;
			}

			const mds = new MarkdownString(undefined, { supportHtml: true });
			mds.appendMarkdown(`<img src="http://example.com/cat.gif">`);

			const result = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<img src="http://example.com/cat.gif">`);
		});

		test('Should render html images with file uri as same origin uri', () => {
			if (isWeb) {
				return;
			}

			const mds = new MarkdownString(undefined, { supportHtml: true });
			mds.appendMarkdown(`<img src="file:///images/cat.gif">`);

			const result = renderMarkdown(mds).element;
			assert.strictEqual(result.innerHTML, `<img src="vscode-file://vscode-app/images/cat.gif">`);
		});
	});
});
4b125bb0626 Add empty href for markdown links (#148751)
a403b3bef99 Update markdownRenderer.ts path in docstring. (#146332)
c521f36041d Fix anchors and data images in extension pages
621a354706a Use test instead of match
c5ddf8bc5a7 Mark properties readonly
e6c794d4e3b Avoid cast
4b7fd7be61d Fix rendering of bare code blocks without a language
69896100ed4 Add MarkdownString.baseUri proposal (#142055)
4a130c40ed8 enable `@typescript-eslint/member-delimiter-style`, https://github.com/microsoft/vscode/issues/140391
2d5062f35e6 Update marked
33e3cb4e354 Fix tests for link change
69d1ad8c65c Don't add href="#" to links
fc4e141811d Skip one more test on web
99226399fc8 Skip html image tests on web
e38fbdae27d Change img hrefs in markdown from file to vscode-file (#136687)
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
/usr/bin/ls: cannot access 'out': No such file or directory
README.md
assert.js
browser
coverage.js
electron
fullJsonStreamReporter.js
node
reporter.js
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

~~~

#### 3. bash

~~~
cd /testbed; grep -n "hookDomPurifyHrefAndSrcSanitizer" -r src --include=*.ts; grep -n "hookDomPurifyHrefAndSrcSanitizer" -B8 -A75 src/vs/base/browser/dom.ts; grep -n "namespace MarkdownString" -A95 src/vs/workbench/api/common/extHostTypeConverters.ts; grep -n "MarkdownConvert\|MarkdownString" -A60 src/vs/workbench/api/test/browser/extHostTypeConverter.test.ts | head -120
~~~

**Result 3**

~~~
exit code 0, 0.4s
src/vs/base/browser/dom.ts:1424:export function hookDomPurifyHrefAndSrcSanitizer(allowedProtocols: readonly string[], allowDataImages = false): IDisposable {
src/vs/base/browser/dom.ts:1474:	const hook = hookDomPurifyHrefAndSrcSanitizer(defaultSafeProtocols);
src/vs/base/browser/markdownRenderer.ts:329:	const hook = DOM.hookDomPurifyHrefAndSrcSanitizer(allowedSchemes);
src/vs/workbench/contrib/markdown/browser/markdownDocumentRenderer.ts:6:import { hookDomPurifyHrefAndSrcSanitizer } from 'vs/base/browser/dom';
src/vs/workbench/contrib/markdown/browser/markdownDocumentRenderer.ts:156:	const hook = hookDomPurifyHrefAndSrcSanitizer(allowedProtocols, true);
1416-}
1417-
1418-// -- sanitize and trusted html
1419-
1420-/**
1421- * Hooks dompurify using `afterSanitizeAttributes` to check that all `href` and `src`
1422- * attributes are valid.
1423- */
1424:export function hookDomPurifyHrefAndSrcSanitizer(allowedProtocols: readonly string[], allowDataImages = false): IDisposable {
1425-	// https://github.com/cure53/DOMPurify/blob/main/demos/hooks-scheme-allowlist.html
1426-
1427-	// build an anchor to map URLs to
1428-	const anchor = document.createElement('a');
1429-
1430-	dompurify.addHook('afterSanitizeAttributes', (node) => {
1431-		// check all href/src attributes for validity
1432-		for (const attr of ['href', 'src']) {
1433-			if (node.hasAttribute(attr)) {
1434-				const attrValue = node.getAttribute(attr) as string;
1435-				if (attr === 'href' && attrValue.startsWith('#')) {
1436-					// Allow fragment links
1437-					continue;
1438-				}
1439-
1440-				anchor.href = attrValue;
1441-				if (!allowedProtocols.includes(anchor.protocol.replace(/:$/, ''))) {
1442-					if (allowDataImages && attr === 'src' && anchor.href.startsWith('data:')) {
1443-						continue;
1444-					}
1445-
1446-					node.removeAttribute(attr);
1447-				}
1448-			}
1449-		}
1450-	});
1451-
1452-	return toDisposable(() => {
1453-		dompurify.removeHook('afterSanitizeAttributes');
1454-	});
1455-}
1456-
1457-const defaultSafeProtocols = [
1458-	Schemas.http,
1459-	Schemas.https,
1460-	Schemas.command,
1461-];
1462-
1463-/**
1464- * Sanitizes the given `value` and reset the given `node` with it.
1465- */
1466-export function safeInnerHtml(node: HTMLElement, value: string): void {
1467-	const options: dompurify.Config = {
1468-		ALLOWED_TAGS: ['a', 'button', 'blockquote', 'code', 'div', 'h1', 'h2', 'h3', 'h4', 'h5', 'h6', 'hr', 'input', 'label', 'li', 'p', 'pre', 'select', 'small', 'span', 'strong', 'textarea', 'ul', 'ol'],
1469-		ALLOWED_ATTR: ['href', 'data-href', 'data-command', 'target', 'title', 'name', 'src', 'alt', 'class', 'id', 'role', 'tabindex', 'style', 'data-code', 'width', 'height', 'align', 'x-dispatch', 'required', 'checked', 'placeholder', 'type'],
1470-		RETURN_DOM: false,
1471-		RETURN_DOM_FRAGMENT: false,
1472-	};
1473-
1474:	const hook = hookDomPurifyHrefAndSrcSanitizer(defaultSafeProtocols);
1475-	try {
1476-		const html = dompurify.sanitize(value, { ...options, RETURN_TRUSTED_TYPE: true });
1477-		node.innerHTML = html as unknown as string;
1478-	} finally {
1479-		hook.dispose();
1480-	}
1481-}
1482-
1483-/**
1484- * Convert a Unicode string to a string in which each 16-bit unit occupies only one byte
1485- *
1486- * From https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/btoa
1487- */
1488-function toBinary(str: string): string {
1489-	const codeUnits = new Uint16Array(str.length);
1490-	for (let i = 0; i < codeUnits.length; i++) {
1491-		codeUnits[i] = str.charCodeAt(i);
1492-	}
1493-	let binary = '';
1494-	const uint8array = new Uint8Array(codeUnits.buffer);
1495-	for (let i = 0; i < uint8array.length; i++) {
1496-		binary += String.fromCharCode(uint8array[i]);
1497-	}
1498-	return binary;
1499-}
1500-
1501-/**
1502- * Version of the global `btoa` function that handles multi-byte characters instead
1503- * of throwing an exception.
1504- */
1505-export function multibyteAwareBtoa(str: string): string {
1506-	return btoa(toBinary(str));
1507-}
1508-
1509-type ModifierKey = 'alt' | 'ctrl' | 'shift' | 'meta';
1510-
1511-export interface IModifierKeyStatus {
1512-	altKey: boolean;
1513-	shiftKey: boolean;
1514-	ctrlKey: boolean;
1515-	metaKey: boolean;
1516-	lastKeyPressed?: ModifierKey;
1517-	lastKeyReleased?: ModifierKey;
1518-	event?: KeyboardEvent;
1519-}
1520-
1521-export class ModifierKeyEmitter extends event.Emitter<IModifierKeyStatus> {
1522-
1523-	private readonly _subscriptions = new DisposableStore();
1524-	private _keyStatus: IModifierKeyStatus;
1525-	private static instance: ModifierKeyEmitter;
1526-
1527-	private constructor() {
1528-		super();
1529-
1530-		this._keyStatus = {
1531-			altKey: false,
1532-			shiftKey: false,
1533-			ctrlKey: false,
1534-			metaKey: false
1535-		};
1536-
1537-		this._subscriptions.add(addDisposableListener(window, 'keydown', e => {
1538-			if (e.defaultPrevented) {
1539-				return;
1540-			}
1541-
1542-			const event = new StandardKeyboardEvent(e);
1543-			// If Alt-key keydown event is repeated, ignore it #112347
1544-			// Only known to be necessary for Alt-Key at the moment #115810
1545-			if (event.keyCode === KeyCode.Alt && e.repeat) {
1546-				return;
1547-			}
1548-
1549-			if (e.altKey && !this._keyStatus.altKey) {
304:export namespace MarkdownString {
305-
306-	export function fromMany(markup: (vscode.MarkdownString | vscode.MarkedString)[]): htmlContent.IMarkdownString[] {
307-		return markup.map(MarkdownString.from);
308-	}
309-
310-	interface Codeblock {
311-		language: string;
312-		value: string;
313-	}
314-
315-	function isCodeblock(thing: any): thing is Codeblock {
316-		return thing && typeof thing === 'object'
317-			&& typeof (<Codeblock>thing).language === 'string'
318-			&& typeof (<Codeblock>thing).value === 'string';
319-	}
320-
321-	export function from(markup: vscode.MarkdownString | vscode.MarkedString): htmlContent.IMarkdownString {
322-		let res: htmlContent.IMarkdownString;
323-		if (isCodeblock(markup)) {
324-			const { language, value } = markup;
325-			res = { value: '```' + language + '\n' + value + '\n```\n' };
326-		} else if (types.MarkdownString.isMarkdownString(markup)) {
327-			res = { value: markup.value, isTrusted: markup.isTrusted, supportThemeIcons: markup.supportThemeIcons, supportHtml: markup.supportHtml, baseUri: markup.baseUri };
328-		} else if (typeof markup === 'string') {
329-			res = { value: markup };
330-		} else {
331-			res = { value: '' };
332-		}
333-
334-		// extract uris into a separate object
335-		const resUris: { [href: string]: UriComponents } = Object.create(null);
336-		res.uris = resUris;
337-
338-		const collectUri = (href: string): string => {
339-			try {
340-				let uri = URI.parse(href, true);
341-				uri = uri.with({ query: _uriMassage(uri.query, resUris) });
342-				resUris[href] = uri;
343-			} catch (e) {
344-				// ignore
345-			}
346-			return '';
347-		};
348-		const renderer = new marked.Renderer();
349-		renderer.link = collectUri;
350-		renderer.image = href => typeof href === 'string' ? collectUri(htmlContent.parseHrefAndDimensions(href).href) : '';
351-
352-		marked(res.value, { renderer });
353-
354-		return res;
355-	}
356-
357-	function _uriMassage(part: string, bucket: { [n: string]: UriComponents }): string {
358-		if (!part) {
359-			return part;
360-		}
361-		let data: any;
362-		try {
363-			data = parse(part);
364-		} catch (e) {
365-			// ignore
366-		}
367-		if (!data) {
368-			return part;
369-		}
370-		let changed = false;
371-		data = cloneAndChange(data, value => {
372-			if (URI.isUri(value)) {
373-				const key = `__uri_${Math.random().toString(16).slice(2, 8)}`;
374-				bucket[key] = value;
375-				changed = true;
376-				return key;
377-			} else {
378-				return undefined;
379-			}
380-		});
381-
382-		if (!changed) {
383-			return part;
384-		}
385-
386-		return JSON.stringify(data);
387-	}
388-
389-	export function to(value: htmlContent.IMarkdownString): vscode.MarkdownString {
390-		const result = new types.MarkdownString(value.value, value.supportThemeIcons);
391-		result.isTrusted = value.isTrusted;
392-		result.supportHtml = value.supportHtml;
393-		result.baseUri = value.baseUri ? URI.from(value.baseUri) : undefined;
394-		return result;
395-	}
396-
397-	export function fromStrict(value: string | vscode.MarkdownString | undefined | null): undefined | string | htmlContent.IMarkdownString {
398-		if (!value) {
399-			return undefined;
9:import { MarkdownString, NotebookCellOutputItem, NotebookData, LanguageSelector } from 'vs/workbench/api/common/extHostTypeConverters';
10-import { isEmptyObject } from 'vs/base/common/types';
11-import { forEach } from 'vs/base/common/collections';
12-import { LogLevel as _MainLogLevel } from 'vs/platform/log/common/log';
13-import { URI } from 'vs/base/common/uri';
14-
15-suite('ExtHostTypeConverter', function () {
16-	function size<T>(from: Record<any, any>): number {
17-		let count = 0;
18-		for (let key in from) {
19-			if (Object.prototype.hasOwnProperty.call(from, key)) {
20-				count += 1;
21-			}
22-		}
23-		return count;
24-	}
25-
26:	test('MarkdownConvert - uris', function () {
27-
28:		let data = MarkdownString.from('Hello');
29-		assert.strictEqual(isEmptyObject(data.uris), true);
30-		assert.strictEqual(data.value, 'Hello');
31-
32:		data = MarkdownString.from('Hello [link](foo)');
33-		assert.strictEqual(data.value, 'Hello [link](foo)');
34-		assert.strictEqual(isEmptyObject(data.uris), true); // no scheme, no uri
35-
36:		data = MarkdownString.from('Hello [link](www.noscheme.bad)');
37-		assert.strictEqual(data.value, 'Hello [link](www.noscheme.bad)');
38-		assert.strictEqual(isEmptyObject(data.uris), true); // no scheme, no uri
39-
40:		data = MarkdownString.from('Hello [link](foo:path)');
41-		assert.strictEqual(data.value, 'Hello [link](foo:path)');
42-		assert.strictEqual(size(data.uris!), 1);
43-		assert.ok(!!data.uris!['foo:path']);
44-
45:		data = MarkdownString.from('[email removed]');
46-		assert.strictEqual(data.value, '[email removed]');
47-		assert.strictEqual(size(data.uris!), 1);
48-		// assert.ok(!!data.uris!['mailto:[email removed]']);
49-
50:		data = MarkdownString.from('*hello* [click](command:me)');
51-		assert.strictEqual(data.value, '*hello* [click](command:me)');
52-		assert.strictEqual(size(data.uris!), 1);
53-		assert.ok(!!data.uris!['command:me']);
54-
55:		data = MarkdownString.from('*hello* [click](file:///somepath/here). [click](file:///somepath/here)');
56-		assert.strictEqual(data.value, '*hello* [click](file:///somepath/here). [click](file:///somepath/here)');
57-		assert.strictEqual(size(data.uris!), 1);
58-		assert.ok(!!data.uris!['file:///somepath/here']);
59-
60:		data = MarkdownString.from('*hello* [click](file:///somepath/here). [click](file:///somepath/here)');
61-		assert.strictEqual(data.value, '*hello* [click](file:///somepath/here). [click](file:///somepath/here)');
62-		assert.strictEqual(size(data.uris!), 1);
63-		assert.ok(!!data.uris!['file:///somepath/here']);
64-
65:		data = MarkdownString.from('*hello* [click](file:///somepath/here). [click](file:///somepath/here2)');
66-		assert.strictEqual(data.value, '*hello* [click](file:///somepath/here). [click](file:///somepath/here2)');
67-		assert.strictEqual(size(data.uris!), 2);
68-		assert.ok(!!data.uris!['file:///somepath/here']);
69-		assert.ok(!!data.uris!['file:///somepath/here2']);
70-	});
71-
72-	test('NPM script explorer running a script from the hover does not work #65561', function () {
73-
74:		let data = MarkdownString.from('*hello* [click](command:npm.runScriptFromHover?%7B%22documentUri%22%3A%7B%22%24mid%22%3A1%2C%22external%22%3A%22file%3A%2F%2F%2Fc%253A%2Ffoo%2Fbaz.ex%22%2C%22path%22%3A%22%2Fc%3A%2Ffoo%2Fbaz.ex%22%2C%22scheme%22%3A%22file%22%7D%2C%22script%22%3A%22dev%22%7D)');
75-		// assert that both uri get extracted but that the latter is only decoded once...
76-		assert.strictEqual(size(data.uris!), 2);
77-		forEach(data.uris!, entry => {
78-			if (entry.value.scheme === 'file') {
79-				assert.ok(URI.revive(entry.value).toString().indexOf('file:///c%3A') === 0);
80-			} else {
81-				assert.strictEqual(entry.value.scheme, 'command');
82-			}
83-		});
84-	});
85-
86-	test('Notebook metadata is ignored when using Notebook Serializer #125716', function () {
87-
88-		const d = new extHostTypes.NotebookData([]);
89-		d.cells.push(new extHostTypes.NotebookCellData(extHostTypes.NotebookCellKind.Code, 'hello', 'fooLang'));
90-		d.metadata = { custom: { foo: 'bar', bar: 123 } };
91-
92-		const dto = NotebookData.from(d);
93-
94-		assert.strictEqual(dto.cells.length, 1);
95-		assert.strictEqual(dto.cells[0].language, 'fooLang');
96-		assert.strictEqual(dto.cells[0].source, 'hello');
97-		assert.deepStrictEqual(dto.metadata, d.metadata);
98-	});
99-
100-	test('NotebookCellOutputItem', function () {
101-
102-		const item = extHostTypes.NotebookCellOutputItem.text('Hello', 'foo/bar');
103-
104-		const dto = NotebookCellOutputItem.from(item);
105-
106-		assert.strictEqual(dto.mime, 'foo/bar');
107-		assert.deepStrictEqual(Array.from(dto.valueBytes.buffer), Array.from(new TextEncoder().encode('Hello')));
108-
109-		const item2 = NotebookCellOutputItem.to(dto);
110-
111-		assert.strictEqual(item2.mime, item.mime);
112-		assert.deepStrictEqual(Array.from(item2.data), Array.from(item.data));
113-	});
114-
115-	test('LanguageSelector', function () {
116-		const out = LanguageSelector.from({ language: 'bat', notebookType: 'xxx' });
117-		assert.ok(typeof out === 'object');
118-		assert.deepStrictEqual(out, {
119-			language: 'bat',
120-			notebookType: 'xxx',
121-			scheme: undefined,
122-			pattern: undefined,
123-			exclusive: undefined,
124-		});
125-	});
126-});

~~~

#### 4. bash

~~~
cd /testbed; sed -n 1,260p src/vs/workbench/contrib/markdown/browser/markdownDocumentRenderer.ts; grep -rn "data-href\|dataset" src/vs/workbench/contrib/welcomeWalkthrough/browser/walkThroughPart.ts; grep -rn "querySelector.*'a'\|querySelector.*a\[" src --include=*.ts | head -20; grep -rn "supportHtml" src --include=*.ts | grep -v "/test/" | head -40; ls node_modules/.bin | grep -i "playwright\|electron\|mocha\|tsc\|jsdom\|esbuild\|swc"; ls ~/.cache/ms-playwright; cat test/unit/README.md; ls -a .build | head; ls node_modules | grep -i jsdom
~~~

**Result 4**

~~~
exit code 1, 0.5s
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

import { hookDomPurifyHrefAndSrcSanitizer } from 'vs/base/browser/dom';
import * as dompurify from 'vs/base/browser/dompurify/dompurify';
import { marked } from 'vs/base/common/marked/marked';
import { Schemas } from 'vs/base/common/network';
import { ILanguageService } from 'vs/editor/common/languages/language';
import { tokenizeToString } from 'vs/editor/common/languages/textToHtmlTokenizer';
import { IExtensionService } from 'vs/workbench/services/extensions/common/extensions';

export const DEFAULT_MARKDOWN_STYLES = `
body {
	padding: 10px 20px;
	line-height: 22px;
	max-width: 882px;
	margin: 0 auto;
}

body *:last-child {
	margin-bottom: 0;
}

img {
	max-width: 100%;
	max-height: 100%;
}

a {
	text-decoration: none;
}

a:hover {
	text-decoration: underline;
}

a:focus,
input:focus,
select:focus,
textarea:focus {
	outline: 1px solid -webkit-focus-ring-color;
	outline-offset: -1px;
}

hr {
	border: 0;
	height: 2px;
	border-bottom: 2px solid;
}

h1 {
	padding-bottom: 0.3em;
	line-height: 1.2;
	border-bottom-width: 1px;
	border-bottom-style: solid;
}

h1, h2, h3 {
	font-weight: normal;
}

table {
	border-collapse: collapse;
}

table > thead > tr > th {
	text-align: left;
	border-bottom: 1px solid;
}

table > thead > tr > th,
table > thead > tr > td,
table > tbody > tr > th,
table > tbody > tr > td {
	padding: 5px 10px;
}

table > tbody > tr + tr > td {
	border-top-width: 1px;
	border-top-style: solid;
}

blockquote {
	margin: 0 7px 0 5px;
	padding: 0 16px 0 10px;
	border-left-width: 5px;
	border-left-style: solid;
}

code {
	font-family: "SF Mono", Monaco, Menlo, Consolas, "Ubuntu Mono", "Liberation Mono", "DejaVu Sans Mono", "Courier New", monospace;
}

pre code {
	font-family: var(--vscode-editor-font-family);
	font-weight: var(--vscode-editor-font-weight);
	font-size: var(--vscode-editor-font-size);
	line-height: 1.5;
}

code > div {
	padding: 16px;
	border-radius: 3px;
	overflow: auto;
}

.monaco-tokenized-source {
	white-space: pre;
}

/** Theming */

.vscode-light code > div {
	background-color: rgba(220, 220, 220, 0.4);
}

.vscode-dark code > div {
	background-color: rgba(10, 10, 10, 0.4);
}

.vscode-high-contrast code > div {
	background-color: var(--vscode-textCodeBlock-background);
}

.vscode-high-contrast h1 {
	border-color: rgb(0, 0, 0);
}

.vscode-light table > thead > tr > th {
	border-color: rgba(0, 0, 0, 0.69);
}

.vscode-dark table > thead > tr > th {
	border-color: rgba(255, 255, 255, 0.69);
}

.vscode-light h1,
.vscode-light hr,
.vscode-light table > tbody > tr + tr > td {
	border-color: rgba(0, 0, 0, 0.18);
}

.vscode-dark h1,
.vscode-dark hr,
.vscode-dark table > tbody > tr + tr > td {
	border-color: rgba(255, 255, 255, 0.18);
}

`;

const allowedProtocols = [Schemas.http, Schemas.https, Schemas.command];
function sanitize(documentContent: string, allowUnknownProtocols: boolean): string {

	const hook = hookDomPurifyHrefAndSrcSanitizer(allowedProtocols, true);

	try {
		return dompurify.sanitize(documentContent, {
			...{
				ALLOWED_TAGS: [
					'h1', 'h2', 'h3', 'h4', 'h5', 'h6', 'h7', 'h8', 'br', 'b', 'i', 'strong', 'em', 'a', 'pre', 'code', 'img', 'tt',
					'div', 'ins', 'del', 'sup', 'sub', 'p', 'ol', 'ul', 'table', 'thead', 'tbody', 'tfoot', 'blockquote', 'dl', 'dt',
					'dd', 'kbd', 'q', 'samp', 'var', 'hr', 'ruby', 'rt', 'rp', 'li', 'tr', 'td', 'th', 's', 'strike', 'summary', 'details',
					'caption', 'figure', 'figcaption', 'abbr', 'bdo', 'cite', 'dfn', 'mark', 'small', 'span', 'time', 'wbr', 'checkbox', 'checklist', 'vertically-centered'
				],
				ALLOWED_ATTR: [
					'href', 'data-href', 'data-command', 'target', 'title', 'name', 'src', 'alt', 'class', 'id', 'role', 'tabindex', 'style', 'data-code',
					'width', 'height', 'align', 'x-dispatch',
					'required', 'checked', 'placeholder', 'when-checked', 'checked-on',
				],
			},
			...(allowUnknownProtocols ? { ALLOW_UNKNOWN_PROTOCOLS: true } : {}),
		});
	} finally {
		hook.dispose();
	}
}

/**
 * Renders a string of markdown as a document.
 *
 * Uses VS Code's syntax highlighting code blocks.
 */
export async function renderMarkdownDocument(
	text: string,
	extensionService: IExtensionService,
	languageService: ILanguageService,
	shouldSanitize: boolean = true,
	allowUnknownProtocols: boolean = false,
): Promise<string> {

	const highlight = (code: string, lang: string | undefined, callback: ((error: any, code: string) => void) | undefined): any => {
		if (!callback) {
			return code;
		}

		if (typeof lang !== 'string') {
			callback(null, `<code>${code}</code>`);
			return '';
		}

		extensionService.whenInstalledExtensionsRegistered().then(async () => {
			const languageId = languageService.getLanguageIdByLanguageName(lang);
			const html = await tokenizeToString(languageService, code, languageId);
			callback(null, `<code>${html}</code>`);
		});
		return '';
	};

	return new Promise<string>((resolve, reject) => {
		marked(text, { highlight }, (err, value) => err ? reject(err) : resolve(value));
	}).then(raw => {
		if (shouldSanitize) {
			return sanitize(raw, allowUnknownProtocols);
		} else {
			return raw;
		}
	});
}
175:					const href = node.getAttribute('data-href');
src/vs/base/browser/ui/dialog/dialog.ts:127:			for (const el of this.messageContainer.querySelectorAll('a')) {
src/vs/base/browser/ui/dialog/dialog.ts:261:						const links = this.messageContainer.querySelectorAll('a');
src/vs/base/test/browser/markdownRenderer.test.ts:202:		const anchor = element.querySelector('a')!;
src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts:425:		assert.deepStrictEqual(Array.from(container.querySelectorAll('.monaco-list-row')).map(e => e.textContent), ['a', 'b1']);
src/vs/base/test/browser/ui/tree/asyncDataTree.test.ts:436:		assert.deepStrictEqual(Array.from(container.querySelectorAll('.monaco-list-row')).map(e => e.textContent), ['a', 'b2']);
src/vs/workbench/browser/parts/notifications/notificationsViewer.ts:395:		const links = this.template.message.querySelectorAll('a');
src/vs/workbench/contrib/debug/test/browser/baseDebugView.test.ts:83:		assert.ok(container.querySelector('a'));
src/vs/workbench/contrib/debug/test/browser/baseDebugView.test.ts:84:		assert.strictEqual(container.querySelector('a')!.textContent, expression.value);
src/vs/workbench/contrib/debug/test/browser/baseDebugView.test.ts:119:		assert.ok(value.querySelector('a'));
src/vs/workbench/contrib/debug/test/browser/baseDebugView.test.ts:120:		assert.strictEqual(value.querySelector('a')!.textContent, variable.value);
src/vs/monaco.d.ts:429:		readonly supportHtml?: boolean;
src/vs/base/browser/markdownRenderer.ts:216:	if (!markdown.supportHtml) {
src/vs/base/browser/markdownRenderer.ts:217:		// TODO: Can we deprecated this in favor of 'supportHtml'?
src/vs/base/common/htmlContent.ts:16:	readonly supportHtml?: boolean;
src/vs/base/common/htmlContent.ts:31:	public supportHtml?: boolean;
src/vs/base/common/htmlContent.ts:36:		isTrustedOrOptions: boolean | { isTrusted?: boolean; supportThemeIcons?: boolean; supportHtml?: boolean } = false,
src/vs/base/common/htmlContent.ts:46:			this.supportHtml = false;
src/vs/base/common/htmlContent.ts:51:			this.supportHtml = isTrustedOrOptions.supportHtml ?? false;
src/vs/base/common/htmlContent.ts:132:			&& a.supportHtml === b.supportHtml
src/vs/workbench/api/common/extHostTypes.ts:1379:	get supportHtml(): boolean | undefined {
src/vs/workbench/api/common/extHostTypes.ts:1380:		return this.#delegate.supportHtml;
src/vs/workbench/api/common/extHostTypes.ts:1383:	set supportHtml(value: boolean | undefined) {
src/vs/workbench/api/common/extHostTypes.ts:1384:		this.#delegate.supportHtml = value;
src/vs/workbench/api/common/extHostTypeConverters.ts:327:			res = { value: markup.value, isTrusted: markup.isTrusted, supportThemeIcons: markup.supportThemeIcons, supportHtml: markup.supportHtml, baseUri: markup.baseUri };
src/vs/workbench/api/common/extHostTypeConverters.ts:392:		result.supportHtml = value.supportHtml;
src/vscode-dts/vscode.d.ts:2670:	 * Rendering of embedded html is supported when {@linkcode supportHtml} is set to `true`.
src/vscode-dts/vscode.d.ts:2693:		 * When `supportHtml` is false, the markdown renderer will strip out any raw html tags
src/vscode-dts/vscode.d.ts:2696:		 * When `supportHtml` is true, the markdown render will also allow a safe subset of html tags
src/vscode-dts/vscode.d.ts:2700:		supportHtml?: boolean;
_mocha
electron
mocha
playwright
tsc
chromium-956323
ffmpeg-1007
firefox-1313
webkit-1596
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

Unit tests from layers `common` and `browser` are run inside `chromium`, `webkit`, and (soon'ish) `firefox` (using playwright). This complements our electron-based unit test runner and adds more coverage of supported platforms. Notes:

- these tests are part of the continuous build, that means you might have test failures that only happen with webkit on _windows_ or _chromium_ on linux
- you can run these tests locally via yarn `test-browser --browser chromium --browser webkit`
- to debug, open `<vscode>/test/unit/browser/renderer.html` inside a browser and use the `?m=<amd_module>`-query to specify what AMD module to load, e.g `file://[redacted-home]/Code/vscode/test/unit/browser/renderer.html?m=vs/base/test/common/strings.test` runs all tests from `strings.test.ts`
- to run only a subset of tests use the `--run` or `--glob` options

**Note**: you can enable verbose logging of playwright library by setting a `DEBUG` environment variable before running the tests (https://playwright.dev/docs/debug#verbose-api-logs)

## Run (with node)

    yarn run mocha --ui tdd --run src/vs/editor/test/browser/controller/cursor.test.ts

## Coverage

The following command will create a `coverage` folder in the `.build` folder at the root of the workspace:

**OS X and Linux**

    ./scripts/test.sh --coverage

**Windows**

    scripts\test --coverage
/usr/bin/ls: cannot access '.build': No such file or directory

~~~

**Assistant**

~~~
Markdown links go through `renderer.link`, which moves the target into `data-href`, and the click handler reads that. Raw HTML anchors never go through it. I'll write the tests first.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/src/vs/base/test/browser/markdownRenderer.test.ts",
 "old": "\tsuite('PlaintextMarkdownRender', () => {",
 "new": "\tsuite('Links', () => {\n\t\tfunction clickLinks(md: IMarkdownString, selector = 'a'): string[] {\n\t\t\tconst store = new DisposableStore();\n\t\t\tconst opened: string[] = [];\n\t\t\tconst result = renderMarkdown(md, { actionHandler: { callback: href => opened.push(href), disposables: store } });\n\t\t\tdocument.body.appendChild(result.element);\n\t\t\ttry {\n\t\t\t\tresult.element.querySelectorAll<HTMLElement>(selector).forEach(node => node.click());\n\t\t\t} finally {\n\t\t\t\tresult.element.remove();\n\t\t\t\tresult.dispose();\n\t\t\t\tstore.dispose();\n\t\t\t}\n\t\t\treturn opened;\n\t\t}\n\n\t\ttest('Should not render command links by default', () => {\n\t\t\tconst md = new MarkdownString(`[command1](command:doFoo) <a href=\"command:doFoo\">command2</a>`, { supportHtml: true });\n\t\t\tassert.strictEqual(renderMarkdown(md).element.innerHTML, `<p>command1 command2</p>`);\n\t\t});\n\n\t\ttest('Should render command links in trusted strings', () => {\n\t\t\tconst md = new MarkdownString(`[command1](command:doFoo) <a href=\"command:doFoo\">command2</a>`, { isTrusted: true, supportHtml: true });\n\t\t\tassert.strictEqual(renderMarkdown(md).element.innerHTML, `<p><a href=\"\" data-href=\"command:doFoo\" title=\"command:doFoo\">command1</a> <a href=\"\" data-href=\"command:doFoo\">command2</a></p>`);\n\t\t});\n\n\t\ttest('Clicking markdown and html command links should invoke the action handler', () => {\n\t\t\tassert.deepStrictEqual(clickLinks(new MarkdownString('[Run It](command:pkg.command)', { isTrusted: true, supportHtml: true })), ['command:pkg.command']);\n\t\t\tassert.deepStrictEqual(clickLinks(new MarkdownString('<a href=\"command:pkg.command\">Run It</a>', { isTrusted: true, supportHtml: true })), ['command:pkg.command']);\n\t\t});\n\n\t\ttest('Clicking content nested in a html link should invoke the action handler', () => {\n\t\t\tconst md = new MarkdownString('<a href=\"command:pkg.command\"><b><i>Run It</i></b></a>', { isTrusted: true, supportHtml: true });\n\t\t\tassert.deepStrictEqual(clickLinks(md, 'i'), ['command:pkg.command']);\n\t\t});\n\n\t\ttest('Html links should keep command arguments and title', () => {\n\t\t\tconst md = new MarkdownString('<a href=\"command:doFoo?%5B%22a%22%5D&amp;b\" title=\"Do it\">x</a>', { isTrusted: true, supportHtml: true });\n\t\t\tassert.strictEqual(renderMarkdown(md).element.innerHTML, `<p><a href=\"\" data-href=\"command:doFoo?%5B%22a%22%5D&amp;b\" title=\"Do it\">x</a></p>`);\n\t\t\tassert.deepStrictEqual(clickLinks(md), ['command:doFoo?%5B%22a%22%5D&b']);\n\t\t});\n\n\t\ttest('Html links with other targets should be rendered like markdown links', () => {\n\t\t\tconst md = new MarkdownString('<a href=\"https://example.com/a\">x</a> <a href=\"#frag\">y</a>', { supportHtml: true });\n\t\t\tassert.strictEqual(renderMarkdown(md).element.innerHTML, `<p><a href=\"\" data-href=\"https://example.com/a\">x</a> <a href=\"\" data-href=\"#frag\">y</a></p>`);\n\t\t});\n\n\t\ttest('Html links should be resolved against baseUri', () => {\n\t\t\tconst md = new MarkdownString('[x](foo.md) <a href=\"foo.md\">y</a>', { supportHtml: true });\n\t\t\tmd.baseUri = URI.parse('https://example.com/path/');\n\t\t\tassert.deepStrictEqual(clickLinks(md), ['https://example.com/path/foo.md', 'https://example.com/path/foo.md']);\n\t\t});\n\n\t\ttest('Html links should use transformed uris', () => {\n\t\t\tconst md: IMarkdownString = {\n\t\t\t\tvalue: '[x](file:///a.txt) <a href=\"file:///a.txt\">y</a>',\n\t\t\t\tsupportHtml: true,\n\t\t\t\turis: { 'file:///a.txt': URI.parse('vscode-remote://host/a.txt') }\n\t\t\t};\n\t\t\tassert.deepStrictEqual(clickLinks(md), ['vscode-remote://host/a.txt', 'vscode-remote://host/a.txt']);\n\t\t});\n\n\t\ttest('Should drop links with disallowed or missing targets', () => {\n\t\t\tfor (const href of ['javascript:alert(1)', 'data:text/html,foo', 'command:_workbench.downloadResource', 'command:///_workbench.downloadResource', '']) {\n\t\t\t\tconst md = new MarkdownString(`[x](${href}) <a href=\"${href}\"><b>y</b></a> <a data-href=\"${href}\">z</a>`, { isTrusted: true, supportHtml: true });\n\t\t\t\tassert.strictEqual(renderMarkdown(md).element.innerHTML, `<p>x <b>y</b> z</p>`, href);\n\t\t\t}\n\t\t\tconst untrusted = new MarkdownString(`<a>x</a> <a data-href=\"command:doFoo\">y</a>`, { supportHtml: true });\n\t\t\tassert.strictEqual(renderMarkdown(untrusted).element.innerHTML, `<p>x y</p>`);\n\t\t});\n\n\t\ttest('Should keep markdown links with custom schemes', () => {\n\t\t\tconst md = new MarkdownString('[x](my-scheme:foo)');\n\t\t\tassert.strictEqual(renderMarkdown(md).element.innerHTML, `<p><a href=\"\" data-href=\"my-scheme:foo\" title=\"my-scheme:foo\">x</a></p>`);\n\t\t});\n\n\t\ttest('Should not render html links when supportHtml is off', () => {\n\t\t\tconst md = new MarkdownString('<a href=\"command:doFoo\">x</a>', { isTrusted: true });\n\t\t\tassert.strictEqual(renderMarkdown(md).element.innerHTML, `<p>x</p>`);\n\t\t});\n\t});\n\n\tsuite('PlaintextMarkdownRender', () => {"
}
~~~

**Result 5**

~~~
Edited /testbed/src/vs/base/test/browser/markdownRenderer.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/src/vs/base/test/browser/markdownRenderer.test.ts",
 "old": "import { parse } from 'vs/base/common/marshalling';\n",
 "new": "import { DisposableStore } from 'vs/base/common/lifecycle';\nimport { parse } from 'vs/base/common/marshalling';\n"
}
~~~

**Result 6**

~~~
Edited /testbed/src/vs/base/test/browser/markdownRenderer.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; cat src/tsconfig.json; git check-ignore out; grep -n \"argv\\|option(\" test/unit/browser/index.js | head -40; time node --max_old_space_size=6000 node_modules/.bin/tsc -p src --outDir out --noEmit false 2>&1 | tail -20; ls out; (cd src && find . -type f ! -name '*.ts' ! -name 'tsconfig*' | cpio -pdm ../out 2>&1 | tail -1)",
 "timeout_s": 1200
}
~~~

**Result 7**

~~~
exit code 0, 145.7s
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
		"./vs",
		"vscode-dts/vscode.proposed.*.d.ts",
		"vscode-dts/vscode.d.ts"
	]
}
36:const argv = optimist.argv;
38:if (argv.help) {
44:	if (argv.tfs) {
50:						testsuitesTitle: `${argv.tfs} ${process.platform}`,
51:						mochaFile: process.env.BUILD_ARTIFACTSTAGINGDIRECTORY ? path.join(process.env.BUILD_ARTIFACTSTAGINGDIRECTORY, `test-results/${process.platform}-${process.arch}-${browserType}-${argv.tfs.toLowerCase().replace(/[^\w]/g, '-')}-results.xml`) : undefined
57:		return (_, runner) => applyReporter(runner, argv);
61:const outdir = argv.build ? 'out-build' : 'out';
74:	if (argv.run) {
77:		promise = Promise.resolve(ensureIsArray(argv.run).map(file => {
86:		const pattern = argv.run || defaultGlob;
129:	const browser = await playwright[browserType].launch({ headless: !Boolean(argv.debug), devtools: Boolean(argv.debug) });
133:	if (argv.build) {
168:			grep: argv.grep,
236:	const browserTypes = Array.isArray(argv.browser)
237:		? argv.browser : [argv.browser];
243:		if (argv.sequential) {

real	2m25.342s
user	2m35.457s
sys	0m5.384s
base
code
editor
nls.mock.js
platform
server
workbench
/usr/bin/bash: line 1: cpio: command not found

~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; mkdir /tmp/o && mv out/* /tmp/o/ && mv /tmp/o out/vs && (cd src && tar cf - --exclude='*.ts' --exclude='tsconfig*' .) | tar xf - -C out; git status --short; timeout 200 node test/unit/browser/index.js --browser chromium --run src/vs/base/test/browser/markdownRenderer.test.ts 2>&1 | tail -150",
 "timeout_s": 240
}
~~~

**Result 8**

~~~
exit code 0, 1.6s
 M src/vs/base/test/browser/markdownRenderer.test.ts
browserType.launch: Executable doesn't exist at /root/.cache/ms-playwright/chromium-1000/chrome-linux/chrome
╔═════════════════════════════════════════════════════════════════════════╗
║ Looks like Playwright Test or Playwright was just installed or updated. ║
║ Please run the following command to download new browsers:              ║
║                                                                         ║
║     npx playwright install                                              ║
║                                                                         ║
║ <3 Playwright Team                                                      ║
╚═════════════════════════════════════════════════════════════════════════╝
    at runTestsInBrowser (/testbed/test/unit/browser/index.js:129:48)
    at /testbed/test/unit/browser/index.js:249:18
    at /testbed/test/unit/browser/index.js:248:46 {
  name: 'Error'
}

~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; find ~/.cache/ms-playwright -maxdepth 3; ln -s ~/.cache/ms-playwright /tmp/x 2>/dev/null; mkdir -p /tmp/pw; ln -sfn ~/.cache/ms-playwright/chromium-956323 /tmp/pw/chromium-1000; rm -f /tmp/x; ls /tmp/pw/chromium-1000/*/ | head; PLAYWRIGHT_BROWSERS_PATH=/tmp/pw timeout 200 node test/unit/browser/index.js --browser chromium --run src/vs/base/test/browser/markdownRenderer.test.ts 2>&1 | tail -170; ls .build 2>/dev/null; which xvfb-run google-chrome chromium",
 "timeout_s": 240
}
~~~

**Result 9**

~~~
exit code 1, 4.3s
/root/.cache/ms-playwright
/root/.cache/ms-playwright/webkit-1596
/root/.cache/ms-playwright/webkit-1596/minibrowser-wpe
/root/.cache/ms-playwright/webkit-1596/minibrowser-wpe/bin
/root/.cache/ms-playwright/webkit-1596/minibrowser-wpe/MiniBrowser
/root/.cache/ms-playwright/webkit-1596/minibrowser-wpe/lib
/root/.cache/ms-playwright/webkit-1596/minibrowser-wpe/WPEWebDriver
/root/.cache/ms-playwright/webkit-1596/minibrowser-wpe/README.txt
/root/.cache/ms-playwright/webkit-1596/minibrowser-wpe/install-dependencies.sh
/root/.cache/ms-playwright/webkit-1596/minibrowser-gtk
/root/.cache/ms-playwright/webkit-1596/minibrowser-gtk/bin
/root/.cache/ms-playwright/webkit-1596/minibrowser-gtk/MiniBrowser
/root/.cache/ms-playwright/webkit-1596/minibrowser-gtk/lib
/root/.cache/ms-playwright/webkit-1596/minibrowser-gtk/WebKitWebDriver
/root/.cache/ms-playwright/webkit-1596/minibrowser-gtk/README.txt
/root/.cache/ms-playwright/webkit-1596/minibrowser-gtk/install-dependencies.sh
/root/.cache/ms-playwright/webkit-1596/INSTALLATION_COMPLETE
/root/.cache/ms-playwright/webkit-1596/protocol.json
/root/.cache/ms-playwright/webkit-1596/pw_run.sh
/root/.cache/ms-playwright/chromium-956323
/root/.cache/ms-playwright/chromium-956323/INSTALLATION_COMPLETE
/root/.cache/ms-playwright/chromium-956323/chrome-linux
/root/.cache/ms-playwright/chromium-956323/chrome-linux/MEIPreload
/root/.cache/ms-playwright/chromium-956323/chrome-linux/libvulkan.so.1
/root/.cache/ms-playwright/chromium-956323/chrome-linux/v8_context_snapshot.bin
/root/.cache/ms-playwright/chromium-956323/chrome-linux/chrome-wrapper
/root/.cache/ms-playwright/chromium-956323/chrome-linux/swiftshader
/root/.cache/ms-playwright/chromium-956323/chrome-linux/vk_swiftshader_icd.json
/root/.cache/ms-playwright/chromium-956323/chrome-linux/ClearKeyCdm
/root/.cache/ms-playwright/chromium-956323/chrome-linux/nacl_irt_x86_64.nexe
/root/.cache/ms-playwright/chromium-956323/chrome-linux/chrome_crashpad_handler
/root/.cache/ms-playwright/chromium-956323/chrome-linux/nacl_helper
/root/.cache/ms-playwright/chromium-956323/chrome-linux/chrome_200_percent.pak
/root/.cache/ms-playwright/chromium-956323/chrome-linux/chrome_100_percent.pak
/root/.cache/ms-playwright/chromium-956323/chrome-linux/nacl_helper_bootstrap
/root/.cache/ms-playwright/chromium-956323/chrome-linux/libGLESv2.so
/root/.cache/ms-playwright/chromium-956323/chrome-linux/resources.pak
/root/.cache/ms-playwright/chromium-956323/chrome-linux/libvk_swiftshader.so
/root/.cache/ms-playwright/chromium-956323/chrome-linux/chrome_sandbox
/root/.cache/ms-playwright/chromium-956323/chrome-linux/libEGL.so
/root/.cache/ms-playwright/chromium-956323/chrome-linux/icudtl.dat
/root/.cache/ms-playwright/chromium-956323/chrome-linux/xdg-settings
/root/.cache/ms-playwright/chromium-956323/chrome-linux/chrome
/root/.cache/ms-playwright/chromium-956323/chrome-linux/resources
/root/.cache/ms-playwright/chromium-956323/chrome-linux/xdg-mime
/root/.cache/ms-playwright/chromium-956323/chrome-linux/locales
/root/.cache/ms-playwright/chromium-956323/chrome-linux/product_logo_48.png
/root/.cache/ms-playwright/.links
/root/.cache/ms-playwright/.links/bd59a27b14e9782e09749f8c10c6877c324895d0
/root/.cache/ms-playwright/firefox-1313
/root/.cache/ms-playwright/firefox-1313/firefox
/root/.cache/ms-playwright/firefox-1313/firefox/libnssckbi.so
/root/.cache/ms-playwright/firefox-1313/firefox/libmozwayland.so
/root/.cache/ms-playwright/firefox-1313/firefox/libmozsandbox.so
/root/.cache/ms-playwright/firefox-1313/firefox/libmozavutil.so
/root/.cache/ms-playwright/firefox-1313/firefox/libmozavcodec.so
/root/.cache/ms-playwright/firefox-1313/firefox/libxul.so
/root/.cache/ms-playwright/firefox-1313/firefox/playwright.cfg
/root/.cache/ms-playwright/firefox-1313/firefox/updater.ini
/root/.cache/ms-playwright/firefox-1313/firefox/libnspr4.so
/root/.cache/ms-playwright/firefox-1313/firefox/libmozgtk.so
/root/.cache/ms-playwright/firefox-1313/firefox/defaults
/root/.cache/ms-playwright/firefox-1313/firefox/firefox
/root/.cache/ms-playwright/firefox-1313/firefox/precomplete
/root/.cache/ms-playwright/firefox-1313/firefox/application.ini
/root/.cache/ms-playwright/firefox-1313/firefox/libplds4.so
/root/.cache/ms-playwright/firefox-1313/firefox/libstdc++.so.6
/root/.cache/ms-playwright/firefox-1313/firefox/liblgpllibs.so
/root/.cache/ms-playwright/firefox-1313/firefox/browser
/root/.cache/ms-playwright/firefox-1313/firefox/libfreeblpriv3.so
/root/.cache/ms-playwright/firefox-1313/firefox/libmozsqlite3.so
/root/.cache/ms-playwright/firefox-1313/firefox/libplc4.so
/root/.cache/ms-playwright/firefox-1313/firefox/removed-files
/root/.cache/ms-playwright/firefox-1313/firefox/libsmime3.so
/root/.cache/ms-playwright/firefox-1313/firefox/updater
/root/.cache/ms-playwright/firefox-1313/firefox/update-settings.ini
/root/.cache/ms-playwright/firefox-1313/firefox/libnss3.so
/root/.cache/ms-playwright/firefox-1313/firefox/fonts
/root/.cache/ms-playwright/firefox-1313/firefox/libsoftokn3.so
/root/.cache/ms-playwright/firefox-1313/firefox/pingsender
/root/.cache/ms-playwright/firefox-1313/firefox/platform.ini
/root/.cache/ms-playwright/firefox-1313/firefox/dependentlibs.list
/root/.cache/ms-playwright/firefox-1313/firefox/plugin-container
/root/.cache/ms-playwright/firefox-1313/firefox/libnssutil3.so
/root/.cache/ms-playwright/firefox-1313/firefox/gmp-clearkey
/root/.cache/ms-playwright/firefox-1313/firefox/firefox-bin
/root/.cache/ms-playwright/firefox-1313/firefox/omni.ja
/root/.cache/ms-playwright/firefox-1313/firefox/libssl3.so
/root/.cache/ms-playwright/firefox-1313/firefox/icons
/root/.cache/ms-playwright/firefox-1313/INSTALLATION_COMPLETE
/root/.cache/ms-playwright/ffmpeg-1007
/root/.cache/ms-playwright/ffmpeg-1007/COPYING.LGPLv2.1
/root/.cache/ms-playwright/ffmpeg-1007/INSTALLATION_COMPLETE
/root/.cache/ms-playwright/ffmpeg-1007/ffmpeg-linux
ClearKeyCdm
MEIPreload
chrome
chrome-wrapper
chrome_100_percent.pak
chrome_200_percent.pak
chrome_crashpad_handler
chrome_sandbox
icudtl.dat
libEGL.so
      ✔ image with file uri should render as same origin uri
    Code block renderer - /CHROMIUM/
      ✔ asyncRenderCallback should be invoked for code blocks
Failed to load resource: net::ERR_INTERNET_DISCONNECTED []
      ✔ asyncRenderCallback should not be invoked if result is immediately disposed (260ms)
      ✔ asyncRenderCallback should not be invoked if dispose is called before code block is rendered (513ms)
    ThemeIcons Support On - /CHROMIUM/
      ✔ render appendText
      ✔ render appendMarkdown
      ✔ render appendMarkdown with escaped icon
      ✔ render icon in link
      ✔ render icon in table
    ThemeIcons Support Off - /CHROMIUM/
      ✔ render appendText
      ✔ render appendMarkdown with escaped icon
    Links - /CHROMIUM/
      1) Should not render command links by default
      2) Should render command links in trusted strings
      3) Clicking markdown and html command links should invoke the action handler
      4) Clicking content nested in a html link should invoke the action handler
      5) Html links should keep command arguments and title
      6) Html links with other targets should be rendered like markdown links
      7) Html links should be resolved against baseUri
      8) Html links should use transformed uris
      9) Should drop links with disallowed or missing targets
      ✔ Should keep markdown links with custom schemes
      ✔ Should not render html links when supportHtml is off
    PlaintextMarkdownRender - /CHROMIUM/
      ✔ test code, blockquote, heading, list, listitem, paragraph, table, tablerow, tablecell, strong, em, br, del, text are rendered plaintext
      ✔ test html, hr, image, link are rendered plaintext
    supportHtml - /CHROMIUM/
      ✔ supportHtml is disabled by default
      ✔ Renders html when supportHtml=true
      ✔ Should not include scripts even when supportHtml=true
      ✔ Should not render html appended as text
      ✔ Should render html images
      ✔ Should render html images with file uri as same origin uri


  28 passing (1s)
  9 failing

  1) MarkdownRenderer
       Links
         Should not render command links by default:


      + expected - actual

      -<p>command1 <a>command2</a></p>
      +<p>command1 command2</p>

  AssertionError: "<p>command1 <a>command2</a></p>" === "<p>command1 command2</p>"
      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/markdownRenderer.test.js:191:24)

  2) MarkdownRenderer
       Links
         Should render command links in trusted strings:


      + expected - actual

      -<p><a href="" data-href="command:doFoo" title="command:doFoo">command1</a> <a href="command:doFoo">command2</a></p>
      +<p><a href="" data-href="command:doFoo" title="command:doFoo">command1</a> <a href="" data-href="command:doFoo">command2</a></p>

  AssertionError: "<p><a href=\"\" data-href=\"command:doFoo\" title=\"command:doFoo\">command1</a> <a href=\"command:doFoo\">command2</a></p>" === "<p><a href=\"\" data-href=\"command:doFoo\" title=\"command:doFoo\">command1</a> <a href=\"\" data-href=\"command:doFoo\">comma
      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/markdownRenderer.test.js:195:24)

  3) MarkdownRenderer
       Links
         Clicking markdown and html command links should invoke the action handler:


      + expected - actual

      -[]
      +[
      +  "command:pkg.command"
      +]

  AssertionError: [] deepStrictEqual ["command:pkg.command"]
      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/markdownRenderer.test.js:199:24)

  4) MarkdownRenderer
       Links
         Clicking content nested in a html link should invoke the action handler:


      + expected - actual

      -[]
      +[
      +  "command:pkg.command"
      +]

  AssertionError: [] deepStrictEqual ["command:pkg.command"]
      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/markdownRenderer.test.js:203:24)

  5) MarkdownRenderer
       Links
         Html links should keep command arguments and title:


      + expected - actual

      -<p><a href="command:doFoo?%5B%22a%22%5D&amp;b" title="Do it">x</a></p>
      +<p><a href="" data-href="command:doFoo?%5B%22a%22%5D&amp;b" title="Do it">x</a></p>

  AssertionError: "<p><a href=\"command:doFoo?%5B%22a%22%5D&amp;b\" title=\"Do it\">x</a></p>" === "<p><a href=\"\" data-href=\"command:doFoo?%5B%22a%22%5D&amp;b\" title=\"Do it\">x</a></p>"
      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/markdownRenderer.test.js:207:24)

  6) MarkdownRenderer
       Links
         Html links with other targets should be rendered like markdown links:


      + expected - actual

      -<p><a href="https://example.com/a">x</a> <a href="#frag">y</a></p>
      +<p><a href="" data-href="https://example.com/a">x</a> <a href="" data-href="#frag">y</a></p>

  AssertionError: "<p><a href=\"https://example.com/a\">x</a> <a href=\"#frag\">y</a></p>" === "<p><a href=\"\" data-href=\"https://example.com/a\">x</a> <a href=\"\" data-href=\"#frag\">y</a></p>"
      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/markdownRenderer.test.js:212:24)

  7) MarkdownRenderer
       Links
         Html links should be resolved against baseUri:


      + expected - actual

       [
         "https://example.com/path/foo.md"
      +  "https://example.com/path/foo.md"
       ]

  AssertionError: ["https://example.com/path/foo.md"] deepStrictEqual ["https://example.com/path/foo.md","https://example.com/path/foo.md"]
      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/markdownRenderer.test.js:217:24)

  8) MarkdownRenderer
       Links
         Html links should use transformed uris:


      + expected - actual

       [
         "vscode-remote://host/a.txt"
      +  "vscode-remote://host/a.txt"
       ]

  AssertionError: ["vscode-remote://host/a.txt"] deepStrictEqual ["vscode-remote://host/a.txt","vscode-remote://host/a.txt"]
      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/markdownRenderer.test.js:225:24)

  9) MarkdownRenderer
       Links
         Should drop links with disallowed or missing targets:


      + expected - actual

      -<p>x <a><b>y</b></a> <a data-href="javascript:alert(1)">z</a></p>
      +<p>x <b>y</b> z</p>

  AssertionError: javascript:alert(1)
      at Context.<anonymous> (file:///testbed/out/vs/base/test/browser/markdownRenderer.test.js:230:28)



to DEBUG, open CHROMIUM and navigate to file:///testbed/test/unit/browser/renderer.html?m=vs/base/test/browser/markdownRenderer.test&m=vs/base/test/browser/markdownRenderer.test&m=vs/base/test/browser/markdownRenderer.test&m=vs/base/test/browser/markdownRenderer.test&m=vs/base/test/browser/markdownRenderer.test&m=vs/base/test/browser/markdownRenderer.test&m=vs/base/test/browser/markdownRenderer.test&m=vs/base/test/browser/markdownRenderer.test&m=vs/base/test/browser/markdownRenderer.test
/usr/bin/xvfb-run
/usr/bin/google-chrome

~~~

**Solver note**

~~~
Nine tests fail as the issue describes, while the two behaviour-preservation tests pass. I'm now applying one shared drop-and-resolve rule to every anchor in the rendered document.


~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/vs/base/browser/markdownRenderer.ts",
 "old": "\t\thref = _href(href, false);\n\t\tif (markdown.baseUri) {\n\t\t\thref = resolveWithBaseUri(URI.from(markdown.baseUri), href);\n\t\t}\n\t\ttitle = typeof title === 'string' ? removeMarkdownEscapes(title) : '';\n\t\thref = removeMarkdownEscapes(href);\n\t\tif (\n\t\t\t!href\n\t\t\t|| /^data:|javascript:/i.test(href)\n\t\t\t|| (/^command:/i.test(href) && !markdown.isTrusted)\n\t\t\t|| /^command:(\\/\\/\\/)?_workbench\\.downloadResource/i.test(href)\n\t\t) {\n\t\t\t// drop the link\n\t\t\treturn text;\n\n\t\t} else {\n\t\t\t// HTML Encode href\n\t\t\thref = href.replace(/&/g, '&amp;')\n\t\t\t\t.replace(/</g, '&lt;')\n\t\t\t\t.replace(/>/g, '&gt;')\n\t\t\t\t.replace(/\"/g, '&quot;')\n\t\t\t\t.replace(/'/g, '&#39;');\n\t\t\treturn `<a href=\"\" data-href=\"${href}\" title=\"${title || href}\">${text}</a>`;\n\t\t}\n\t};",
 "new": "\t\ttitle = typeof title === 'string' ? removeMarkdownEscapes(title) : '';\n\t\thref = removeMarkdownEscapes(_linkHref(href));\n\n\t\t// HTML Encode href\n\t\thref = href.replace(/&/g, '&amp;')\n\t\t\t.replace(/</g, '&lt;')\n\t\t\t.replace(/>/g, '&gt;')\n\t\t\t.replace(/\"/g, '&quot;')\n\t\t\t.replace(/'/g, '&#39;');\n\n\t\t// Links that are not allowed are dropped once the whole document has been rendered\n\t\treturn `<a href=\"\" data-href=\"${href}\" title=\"${title || href}\">${text}</a>`;\n\t};"
}
~~~

**Result 10**

~~~
Edited /testbed/src/vs/base/browser/markdownRenderer.ts (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/vs/base/browser/markdownRenderer.ts",
 "old": "\t\treturn uri.toString();\n\t};\n\n\t// signal to code-block",
 "new": "\t\treturn uri.toString();\n\t};\n\n\tconst _linkHref = function (href: string): string {\n\t\thref = _href(href, false);\n\t\treturn markdown.baseUri ? resolveWithBaseUri(URI.from(markdown.baseUri), href) : href;\n\t};\n\n\tconst _isAllowedLinkHref = function (href: string): boolean {\n\t\treturn !!href\n\t\t\t&& !/^data:|javascript:/i.test(href)\n\t\t\t&& (!/^command:/i.test(href) || !!markdown.isTrusted)\n\t\t\t&& !/^command:(\\/\\/\\/)?_workbench\\.downloadResource/i.test(href);\n\t};\n\n\t// signal to code-block"
}
~~~

**Result 11**

~~~
Edited /testbed/src/vs/base/browser/markdownRenderer.ts (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/vs/base/browser/markdownRenderer.ts",
 "old": "\t\t\t\timg.src = _href(href, true);\n\t\t\t}\n\t\t});\n\n",
 "new": "\t\t\t\timg.src = _href(href, true);\n\t\t\t}\n\t\t});\n\n\t// Links can come from markdown (`[text](href)`) or from raw html (`<a href=\"...\">`).\n\t// Handle both the same way: the target goes into `data-href`, which is what we use for handling clicks.\n\tmarkdownHtmlDoc.body.querySelectorAll('a')\n\t\t.forEach(a => {\n\t\t\tconst rawHref = a.getAttribute('href') || a.getAttribute('data-href'); // Get the raw attribute value as text, not the resolved 'href'\n\t\t\tconst href = rawHref ? _linkHref(rawHref) : '';\n\t\t\tif (!_isAllowedLinkHref(href)) {\n\t\t\t\t// drop the link but keep its content\n\t\t\t\ta.replaceWith(...a.childNodes);\n\t\t\t\treturn;\n\t\t\t}\n\n\t\t\ta.removeAttribute('href');\n\t\t\ta.setAttribute('data-href', href);\n\t\t\ta.setAttribute('href', '');\n\t\t});\n\n"
}
~~~

**Result 12**

~~~
Edited /testbed/src/vs/base/browser/markdownRenderer.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/vs/base/browser/markdownRenderer.ts",
 "old": "\t\t\tlet target: HTMLElement | null = mouseEvent.target;\n\t\t\tif (target.tagName !== 'A') {\n\t\t\t\ttarget = target.parentElement;\n\t\t\t\tif (!target || target.tagName !== 'A') {\n\t\t\t\t\treturn;\n\t\t\t\t}\n\t\t\t}",
 "new": "\t\t\t// The click may be on content nested inside of the link\n\t\t\tconst target = mouseEvent.target.closest('a');\n\t\t\tif (!target || !element.contains(target)) {\n\t\t\t\treturn;\n\t\t\t}"
}
~~~

**Result 13**

~~~
Edited /testbed/src/vs/base/browser/markdownRenderer.ts (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; grep -n \"target\" src/vs/base/browser/mouseEvent.ts | head; node --max_old_space_size=6000 node_modules/.bin/tsc -p src --outDir out/vs --noEmit false 2>&1 | tail -20; ls out\nPLAYWRIGHT_BROWSERS_PATH=/tmp/pw timeout 200 node test/unit/browser/index.js --browser chromium --run src/vs/base/test/browser/markdownRenderer.test.ts 2>&1 | grep -A150 \"Links -\"\nfor f in $(grep -rlE \"renderMarkdown|MarkdownRenderer|MarkdownString\" src --include=*.test.ts | grep /browser/ | grep -v base/test/browser/markdownRenderer); do echo \"== $f\"; PLAYWRIGHT_BROWSERS_PATH=/tmp/pw timeout 200 node test/unit/browser/index.js --browser chromium --run $f 2>&1 | grep -A15 \"passing\\|failing\"; done\nnpx eslint src/vs/base/browser/markdownRenderer.ts src/vs/base/test/browser/markdownRenderer.test.ts",
 "timeout_s": 1200
}
~~~

**Result 14**

~~~
exit code 1, 90.4s
16:	readonly target: HTMLElement;
38:	public readonly target: HTMLElement;
56:		this.target = <HTMLElement>e.target;
143:	public readonly target: Node;
148:		this.target = e ? (e.target || (<any>e).targetNode || e.srcElement) : null;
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
tsec.exemptions.json
typings
vs
vscode-dts
    Links - /CHROMIUM/
      ✔ Should not render command links by default
      ✔ Should render command links in trusted strings
      ✔ Clicking markdown and html command links should invoke the action handler
      ✔ Clicking content nested in a html link should invoke the action handler
      ✔ Html links should keep command arguments and title
      ✔ Html links with other targets should be rendered like markdown links
      ✔ Html links should be resolved against baseUri
      ✔ Html links should use transformed uris
      ✔ Should drop links with disallowed or missing targets
      ✔ Should keep markdown links with custom schemes
      ✔ Should not render html links when supportHtml is off
    PlaintextMarkdownRender - /CHROMIUM/
      ✔ test code, blockquote, heading, list, listitem, paragraph, table, tablerow, tablecell, strong, em, br, del, text are rendered plaintext
      ✔ test html, hr, image, link are rendered plaintext
    supportHtml - /CHROMIUM/
      ✔ supportHtml is disabled by default
      ✔ Renders html when supportHtml=true
      ✔ Should not include scripts even when supportHtml=true
      ✔ Should not render html appended as text
      ✔ Should render html images
      ✔ Should render html images with file uri as same origin uri


  37 passing (1s)

== src/vs/workbench/api/test/browser/extHostTypeConverter.test.ts
  5 passing (70ms)

== src/vs/workbench/api/test/browser/extHostTypes.test.ts
  38 passing (123ms)

== src/vs/workbench/contrib/welcomeGettingStarted/test/browser/gettingStartedMarkdownRenderer.test.ts
  1 passing (78ms)

== src/vs/workbench/contrib/debug/test/browser/breakpoints.test.ts
  20 passing (152ms)


/testbed/src/vs/base/browser/markdownRenderer.ts
  1:1  error  Definition for rule 'code-no-look-behind-regex' was not found         code-no-look-behind-regex
  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns
  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-no-unexternalized-strings' was not found    code-no-unexternalized-strings
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering

/testbed/src/vs/base/test/browser/markdownRenderer.test.ts
  1:1  error  Definition for rule 'code-no-look-behind-regex' was not found         code-no-look-behind-regex
  1:1  error  Definition for rule 'code-import-patterns' was not found              code-import-patterns
  1:1  error  Definition for rule 'code-no-test-only' was not found                 code-no-test-only
  1:1  error  Definition for rule 'code-no-unused-expressions' was not found        code-no-unused-expressions
  1:1  error  Definition for rule 'code-translation-remind' was not found           code-translation-remind
  1:1  error  Definition for rule 'code-no-nls-in-standalone-editor' was not found  code-no-nls-in-standalone-editor
  1:1  error  Definition for rule 'code-no-standalone-editor' was not found         code-no-standalone-editor
  1:1  error  Definition for rule 'code-layering' was not found                     code-layering

✖ 16 problems (16 errors, 0 warnings)


~~~

#### 15. bash

~~~
cd /testbed; npx eslint --rulesdir build/lib/eslint src/vs/base/browser/markdownRenderer.ts src/vs/base/test/browser/markdownRenderer.test.ts; rm -rf out /tmp/pw; git status --short; git diff src/vs/base/browser
~~~

**Result 15**

~~~
exit code 0, 9.1s
 M src/vs/base/browser/markdownRenderer.ts
 M src/vs/base/test/browser/markdownRenderer.test.ts
diff --git a/src/vs/base/browser/markdownRenderer.ts b/src/vs/base/browser/markdownRenderer.ts
index 72c25e77c2b..9c162f9eaa1 100644
--- a/src/vs/base/browser/markdownRenderer.ts
+++ b/src/vs/base/browser/markdownRenderer.ts
@@ -96,6 +96,18 @@ export function renderMarkdown(markdown: IMarkdownString, options: MarkdownRende
        return uri.toString();
    };

+	const _linkHref = function (href: string): string {
+		href = _href(href, false);
+		return markdown.baseUri ? resolveWithBaseUri(URI.from(markdown.baseUri), href) : href;
+	};
+
+	const _isAllowedLinkHref = function (href: string): boolean {
+		return !!href
+			&& !/^data:|javascript:/i.test(href)
+			&& (!/^command:/i.test(href) || !!markdown.isTrusted)
+			&& !/^command:(\/\/\/)?_workbench\.downloadResource/i.test(href);
+	};
+
    // signal to code-block render that the
    // element has been created
    let signalInnerHTML: () => void;
@@ -130,30 +142,18 @@ export function renderMarkdown(markdown: IMarkdownString, options: MarkdownRende
        if (href === text) { // raw link case
            text = removeMarkdownEscapes(text);
        }
-		href = _href(href, false);
-		if (markdown.baseUri) {
-			href = resolveWithBaseUri(URI.from(markdown.baseUri), href);
-		}
        title = typeof title === 'string' ? removeMarkdownEscapes(title) : '';
-		href = removeMarkdownEscapes(href);
-		if (
-			!href
-			|| /^data:|javascript:/i.test(href)
-			|| (/^command:/i.test(href) && !markdown.isTrusted)
-			|| /^command:(\/\/\/)?_workbench\.downloadResource/i.test(href)
-		) {
-			// drop the link
-			return text;
-
-		} else {
-			// HTML Encode href
-			href = href.replace(/&/g, '&amp;')
-				.replace(/</g, '&lt;')
-				.replace(/>/g, '&gt;')
-				.replace(/"/g, '&quot;')
-				.replace(/'/g, '&#39;');
-			return `<a href="" data-href="${href}" title="${title || href}">${text}</a>`;
-		}
+		href = removeMarkdownEscapes(_linkHref(href));
+
+		// HTML Encode href
+		href = href.replace(/&/g, '&amp;')
+			.replace(/</g, '&lt;')
+			.replace(/>/g, '&gt;')
+			.replace(/"/g, '&quot;')
+			.replace(/'/g, '&#39;');
+
+		// Links that are not allowed are dropped once the whole document has been rendered
+		return `<a href="" data-href="${href}" title="${title || href}">${text}</a>`;
    };
    renderer.paragraph = (text): string => {
        return `<p>${text}</p>`;
@@ -190,12 +190,10 @@ export function renderMarkdown(markdown: IMarkdownString, options: MarkdownRende
                return;
            }

-			let target: HTMLElement | null = mouseEvent.target;
-			if (target.tagName !== 'A') {
-				target = target.parentElement;
-				if (!target || target.tagName !== 'A') {
-					return;
-				}
+			// The click may be on content nested inside of the link
+			const target = mouseEvent.target.closest('a');
+			if (!target || !element.contains(target)) {
+				return;
            }
            try {
                let href = target.dataset['href'];
@@ -267,6 +265,23 @@ export function renderMarkdown(markdown: IMarkdownString, options: MarkdownRende
            }
        });

+	// Links can come from markdown (`[text](href)`) or from raw html (`<a href="...">`).
+	// Handle both the same way: the target goes into `data-href`, which is what we use for handling clicks.
+	markdownHtmlDoc.body.querySelectorAll('a')
+		.forEach(a => {
+			const rawHref = a.getAttribute('href') || a.getAttribute('data-href'); // Get the raw attribute value as text, not the resolved 'href'
+			const href = rawHref ? _linkHref(rawHref) : '';
+			if (!_isAllowedLinkHref(href)) {
+				// drop the link but keep its content
+				a.replaceWith(...a.childNodes);
+				return;
+			}
+
+			a.removeAttribute('href');
+			a.setAttribute('data-href', href);
+			a.setAttribute('href', '');
+		});
+
    element.innerHTML = sanitizeRenderedMarkdown(markdown, markdownHtmlDoc.body.innerHTML) as unknown as string;

    // signal that async code blocks can be now be inserted

~~~

**Assistant**

~~~
`<a href="command:pkg.command">Run It</a>` in a `MarkdownString` now runs the command when clicked, just like `[Run It](command:pkg.command)`. It still needs `supportHtml` and `isTrusted` to be set.

**Cause:** the click handler reads a link's target from its `data-href` attribute. Only links written in markdown syntax were given one, so raw HTML links were ignored.

**Fix** (all in `src/vs/base/browser/markdownRenderer.ts`):
- **Same treatment for both kinds of link:** every link in the rendered result now gets its target moved into `data-href`. That includes resolving relative links against `baseUri` and applying the `uris` mapping.
- **Same safety rules for both:** `javascript:`, `data:` and `_workbench.downloadResource` targets, command links in untrusted strings, and links with no target are reduced to their content. Before, some of these HTML links stayed in the page as dead `<a>` tags.
- **Nested content:** clicking anything inside a link now works, such as `<a …><b><i>Run It</i></b></a>`. Before, only one level of nesting was handled.

No public types or `.d.ts` files needed to change.

**Testing:** I added a `Links` suite to `markdownRenderer.test.ts`. Nine of its 11 cases failed before the fix; the other two check behaviour that shouldn't change. All 37 tests in that file now pass in Chromium, as do four related browser test files. The `src` type-check and eslint are clean. I didn't run the full test suite or the Electron runner.

**Still open:**
- **Remote windows:** the extension host only collects URIs from markdown-syntax links. `file:` URIs in an HTML link, or in its command arguments, therefore aren't translated in remote windows. HTML images already have the same gap.
- **Custom schemes:** HTML links with a custom scheme such as `vscode:` are still removed by the sanitizer, while markdown links with one keep working.
~~~

Session completed.
