# sveltejs__svelte-3403

Local evaluation result: resolved.

Submitted patch SHA-256: `6526c37be74979364b7a244ccabb11ba12c41957cd6460e077bb9348c792fc1d`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; cat package.json | head -60; grep -rn "namespace\|svg" src --include=*.ts | grep -v "^src/compiler/parse/data" | head -80; ls test/runtime/samples | grep -i "svg\|namespace"; ls test/js/samples | grep -i svg; ls test/validator/samples | grep -i "svg\|namesp"
~~~

**Result 1**

~~~
exit code 0, 0.6s
4f26363f update deferred transitions example
8669c769 -> v3.8.0
c5439b07 -> v3.8.0
0619e6ed Merge pull request #3394 from sveltejs/gh-2290
655701ef coerce tag values to string - fixes #2290
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.8.0",
  "description": "Cybernetically enhanced web apps",
  "module": "index.mjs",
  "main": "index",
  "files": [
    "types",
    "compiler.*",
    "register.js",
    "index.*",
    "internal",
    "store",
    "animate",
    "transition",
    "easing",
    "motion",
    "svelte",
    "README.md"
  ],
  "engines": {
    "node": ">= 8"
  },
  "types": "types/runtime/index.d.ts",
  "scripts": {
    "test": "mocha --opts mocha.opts",
    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
    "quicktest": "mocha --opts mocha.opts",
    "precoverage": "c8 mocha --opts mocha.coverage.opts",
    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "build": "rollup -c && npm run tsd",
    "prepare": "npm run build",
    "dev": "rollup -cw",
    "pretest": "npm run build",
    "posttest": "agadoo internal/index.mjs",
    "prepublishOnly": "npm run lint && PUBLISH=true npm test",
    "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
    "lint": "echo noop"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/sveltejs/svelte.git"
  },
  "keywords": [
    "UI",
    "framework",
    "templates",
    "templating"
  ],
  "author": "Rich Harris",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/sveltejs/svelte/issues"
  },
  "homepage": "https://github.com/sveltejs/svelte#README",
  "devDependencies": {
    "@types/mocha": "^5.2.7",
    "@types/node": "=8",
src/runtime/internal/dom.ts:39:export function svg_element<K extends keyof SVGElementTagNameMap>(name: K): SVGElement {
src/runtime/internal/dom.ts:40:	return document.createElementNS<K>('http://www.w3.org/2000/svg', name);
src/runtime/internal/dom.ts:136:export function claim_element(nodes, name, attributes, svg) {
src/runtime/internal/dom.ts:148:	return svg ? svg_element(name) : element(name);
src/compiler/utils/namespaces.ts:3:export const svg = 'http://www.w3.org/2000/svg';
src/compiler/utils/namespaces.ts:5:export const xml = 'http://www.w3.org/XML/1998/namespace';
src/compiler/utils/namespaces.ts:8:export const valid_namespaces = [
src/compiler/utils/namespaces.ts:11:	'svg',
src/compiler/utils/namespaces.ts:17:	svg,
src/compiler/utils/namespaces.ts:23:export const namespaces: Record<string, string> = { html, mathml, svg, xlink, xml, xmlns };
src/compiler/compile/render_dom/wrappers/Text.ts:29:	return parent_element.namespace || elements_without_text.has(parent_element.name);
src/compiler/compile/render_dom/wrappers/Element/index.ts:11:import { namespaces } from '../../../../utils/namespaces';
src/compiler/compile/render_dom/wrappers/Element/index.ts:286:		if (!this.node.namespace && this.can_use_innerhtml && this.fragment.nodes.length > 0) {
src/compiler/compile/render_dom/wrappers/Element/index.ts:376:		const { name, namespace } = this.node;
src/compiler/compile/render_dom/wrappers/Element/index.ts:378:		if (namespace === 'http://www.w3.org/2000/svg') {
src/compiler/compile/render_dom/wrappers/Element/index.ts:379:			return `@svg_element("${name}")`;
src/compiler/compile/render_dom/wrappers/Element/index.ts:382:		if (namespace) {
src/compiler/compile/render_dom/wrappers/Element/index.ts:383:			return `@_document.createElementNS("${namespace}", "${name}")`;
src/compiler/compile/render_dom/wrappers/Element/index.ts:395:		const name = this.node.namespace
src/compiler/compile/render_dom/wrappers/Element/index.ts:401:			: `{}`}, ${this.node.namespace === namespaces.svg ? true : false})`;
src/compiler/compile/render_dom/wrappers/Element/fix_attribute_casing.ts:1:const svg_attributes = 'accent-height accumulate additive alignment-baseline allowReorder alphabetic amplitude arabic-form ascent attributeName attributeType autoReverse azimuth baseFrequency baseline-shift baseProfile bbox begin bias by calcMode cap-height class clip clipPathUnits clip-path clip-rule color color-interpolation color-interpolation-filters color-profile color-rendering contentScriptType contentStyleType cursor cx cy d decelerate descent diffuseConstant direction display divisor dominant-baseline dur dx dy edgeMode elevation enable-background end exponent externalResourcesRequired fill fill-opacity fill-rule filter filterRes filterUnits flood-color flood-opacity font-family font-size font-size-adjust font-stretch font-style font-variant font-weight format from fr fx fy g1 g2 glyph-name glyph-orientation-horizontal glyph-orientation-vertical glyphRef gradientTransform gradientUnits hanging height href horiz-adv-x horiz-origin-x id ideographic image-rendering in in2 intercept k k1 k2 k3 k4 kernelMatrix kernelUnitLength kerning keyPoints keySplines keyTimes lang lengthAdjust letter-spacing lighting-color limitingConeAngle local marker-end marker-mid marker-start markerHeight markerUnits markerWidth mask maskContentUnits maskUnits mathematical max media method min mode name numOctaves offset onabort onactivate onbegin onclick onend onerror onfocusin onfocusout onload onmousedown onmousemove onmouseout onmouseover onmouseup onrepeat onresize onscroll onunload opacity operator order orient orientation origin overflow overline-position overline-thickness panose-1 paint-order pathLength patternContentUnits patternTransform patternUnits pointer-events points pointsAtX pointsAtY pointsAtZ preserveAlpha preserveAspectRatio primitiveUnits r radius refX refY rendering-intent repeatCount repeatDur requiredExtensions requiredFeatures restart result rotate rx ry scale seed shape-rendering slope spacing specularConstant specularExponent speed spreadMethod startOffset stdDeviation stemh stemv stitchTiles stop-color stop-opacity strikethrough-position strikethrough-thickness string stroke stroke-dasharray stroke-dashoffset stroke-linecap stroke-linejoin stroke-miterlimit stroke-opacity stroke-width style surfaceScale systemLanguage tabindex tableValues target targetX targetY text-anchor text-decoration text-rendering textLength to transform type u1 u2 underline-position underline-thickness unicode unicode-bidi unicode-range units-per-em v-alphabetic v-hanging v-ideographic v-mathematical values version vert-adv-y vert-origin-x vert-origin-y viewBox viewTarget visibility width widths word-spacing writing-mode x x-height x1 x2 xChannelSelector xlink:actuate xlink:arcrole xlink:href xlink:role xlink:show xlink:title xlink:type xml:base xml:lang xml:space y y1 y2 yChannelSelector z zoomAndPan'.split(' ');
src/compiler/compile/render_dom/wrappers/Element/fix_attribute_casing.ts:3:const svg_attribute_lookup = new Map();
src/compiler/compile/render_dom/wrappers/Element/fix_attribute_casing.ts:5:svg_attributes.forEach(name => {
src/compiler/compile/render_dom/wrappers/Element/fix_attribute_casing.ts:6:	svg_attribute_lookup.set(name.toLowerCase(), name);
src/compiler/compile/render_dom/wrappers/Element/fix_attribute_casing.ts:11:	return svg_attribute_lookup.get(name) || name;
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:45:		let metadata = element.node.namespace ? null : attribute_lookup[name];
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:63:		// namespaced attributes but I'm not sure that's applicable in
src/compiler/compile/Component.ts:7:import { namespaces, valid_namespaces } from '../utils/namespaces';
src/compiler/compile/Component.ts:29:	namespace?: string;
src/compiler/compile/Component.ts:88:	namespace: string;
src/compiler/compile/Component.ts:159:		this.namespace = namespaces[this.component_options.namespace] || this.component_options.namespace;
src/compiler/compile/Component.ts:1345:					case 'namespace': {
src/compiler/compile/Component.ts:1346:						const code = 'invalid-namespace-attribute';
src/compiler/compile/Component.ts:1347:						const message = `The 'namespace' attribute must be a string literal representing a valid namespace`;
src/compiler/compile/Component.ts:1352:						if (valid_namespaces.indexOf(ns) === -1) {
src/compiler/compile/Component.ts:1353:							const match = fuzzymatch(ns, valid_namespaces);
src/compiler/compile/Component.ts:1356:									code: `invalid-namespace-property`,
src/compiler/compile/Component.ts:1357:									message: `Invalid namespace '${ns}' (did you mean '${match}'?)`
src/compiler/compile/Component.ts:1361:									code: `invalid-namespace-property`,
src/compiler/compile/Component.ts:1362:									message: `Invalid namespace '${ns}'`
src/compiler/compile/Component.ts:1367:						component_options.namespace = ns;
src/compiler/compile/Component.ts:1396:					message: `<svelte:options> can only have static 'tag', 'namespace', 'accessors', 'immutable' and 'preserveWhitespace' attributes`
src/compiler/compile/nodes/InlineComponent.ts:27:			const name = info.name.split('.')[0]; // accommodate namespaces
src/compiler/compile/nodes/Element.ts:11:import { namespaces } from '../../utils/namespaces';
src/compiler/compile/nodes/Element.ts:20:const svg = /^(?:altGlyph|altGlyphDef|altGlyphItem|animate|animateColor|animateMotion|animateTransform|circle|clipPath|color-profile|cursor|defs|desc|discard|ellipse|feBlend|feColorMatrix|feComponentTransfer|feComposite|feConvolveMatrix|feDiffuseLighting|feDisplacementMap|feDistantLight|feDropShadow|feFlood|feFuncA|feFuncB|feFuncG|feFuncR|feGaussianBlur|feImage|feMerge|feMergeNode|feMorphology|feOffset|fePointLight|feSpecularLighting|feSpotLight|feTile|feTurbulence|filter|font|font-face|font-face-format|font-face-name|font-face-src|font-face-uri|foreignObject|g|glyph|glyphRef|hatch|hatchpath|hkern|image|line|linearGradient|marker|mask|mesh|meshgradient|meshpatch|meshrow|metadata|missing-glyph|mpath|path|pattern|polygon|polyline|radialGradient|rect|set|solidcolor|stop|svg|switch|symbol|text|textPath|tref|tspan|unknown|use|view|vkern)$/;
src/compiler/compile/nodes/Element.ts:78:function get_namespace(parent: Element, element: Element, explicit_namespace: string) {
src/compiler/compile/nodes/Element.ts:82:		return explicit_namespace || (svg.test(element.name)
src/compiler/compile/nodes/Element.ts:83:			? namespaces.svg
src/compiler/compile/nodes/Element.ts:87:	if (element.name.toLowerCase() === 'svg') return namespaces.svg;
src/compiler/compile/nodes/Element.ts:90:	return parent_element.namespace;
src/compiler/compile/nodes/Element.ts:107:	namespace: string;
src/compiler/compile/nodes/Element.ts:113:		this.namespace = get_namespace(parent, this, component.namespace);
src/compiler/compile/nodes/Element.ts:162:					if (node.name === 'xmlns') this.namespace = node.value[0].data;
src/compiler/compile/nodes/Element.ts:596:				if (this.name === 'svg' && (name === 'offsetWidth' || name === 'offsetHeight')) {
src/compiler/compile/nodes/Element.ts:599:						message: `'${binding.name}' is not a valid binding on <svg>. Use '${name.replace('offset', 'client')}' instead`
src/compiler/compile/nodes/Element.ts:601:				} else if (svg.test(this.name)) {
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteElement","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","assign","attr","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_element","claim_text","clear_loops","component_subscribe","createEventDispatcher","create_animation","create_bidirectional_transition","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","debug","destroy_block","destroy_component","destroy_each","detach","dirty_components","each","element","empty","escape","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_slot_changes","get_slot_context","get_spread_update","get_store_value","globals","group_outros","handle_promise","identity","init","insert","intros","invalid_attribute_name_character","is_client","is_function","is_promise","listen","loop","measure","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_input_type","set_now","set_raf","set_style","space","spread","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","update_keyed_each","validate_component","validate_store","xlink_attr"]);
attribute-empty-svg
attribute-namespaced
component-namespaced
svg
svg-attributes
svg-child-component-declared-namespace
svg-child-component-declared-namespace-shorthand
svg-class
svg-each-block-anchor
svg-each-block-namespace
svg-foreignobject-namespace
svg-multiple
svg-no-whitespace
svg-with-style
svg-xlink
svg-xmlns
svg-title
a11y-anchor-in-svg-is-valid
binding-dimensions-svg
binding-dimensions-svg-child
component-namespaced
namespace-invalid
namespace-invalid-unguessable
namespace-non-literal
svg-child-component-declared-namespace

~~~

#### 2. bash

~~~
cd /testbed; cat src/compiler/compile/nodes/Element.ts | sed -n 1,260p; head -30 CHANGELOG.md; git log --oneline -8 -S"get_namespace" -- src
~~~

**Result 2**

~~~
exit code 0, 0.3s
import { is_void } from '../../utils/names';
import Node from './shared/Node';
import Attribute from './Attribute';
import Binding from './Binding';
import EventHandler from './EventHandler';
import Transition from './Transition';
import Animation from './Animation';
import Action from './Action';
import Class from './Class';
import Text from './Text';
import { namespaces } from '../../utils/namespaces';
import map_children from './shared/map_children';
import { dimensions } from '../../utils/patterns';
import fuzzymatch from '../../utils/fuzzymatch';
import list from '../../utils/list';
import Let from './Let';
import TemplateScope from './shared/TemplateScope';
import { INode } from './interfaces';

const svg = /^(?:altGlyph|altGlyphDef|altGlyphItem|animate|animateColor|animateMotion|animateTransform|circle|clipPath|color-profile|cursor|defs|desc|discard|ellipse|feBlend|feColorMatrix|feComponentTransfer|feComposite|feConvolveMatrix|feDiffuseLighting|feDisplacementMap|feDistantLight|feDropShadow|feFlood|feFuncA|feFuncB|feFuncG|feFuncR|feGaussianBlur|feImage|feMerge|feMergeNode|feMorphology|feOffset|fePointLight|feSpecularLighting|feSpotLight|feTile|feTurbulence|filter|font|font-face|font-face-format|font-face-name|font-face-src|font-face-uri|foreignObject|g|glyph|glyphRef|hatch|hatchpath|hkern|image|line|linearGradient|marker|mask|mesh|meshgradient|meshpatch|meshrow|metadata|missing-glyph|mpath|path|pattern|polygon|polyline|radialGradient|rect|set|solidcolor|stop|svg|switch|symbol|text|textPath|tref|tspan|unknown|use|view|vkern)$/;

const aria_attributes = 'activedescendant atomic autocomplete busy checked colindex controls current describedby details disabled dropeffect errormessage expanded flowto grabbed haspopup hidden invalid keyshortcuts label labelledby level live modal multiline multiselectable orientation owns placeholder posinset pressed readonly relevant required roledescription rowindex selected setsize sort valuemax valuemin valuenow valuetext'.split(' ');
const aria_attribute_set = new Set(aria_attributes);

const aria_roles = 'alert alertdialog application article banner button cell checkbox columnheader combobox command complementary composite contentinfo definition dialog directory document feed figure form grid gridcell group heading img input landmark link list listbox listitem log main marquee math menu menubar menuitem menuitemcheckbox menuitemradio navigation none note option presentation progressbar radio radiogroup range region roletype row rowgroup rowheader scrollbar search searchbox section sectionhead select separator slider spinbutton status structure switch tab table tablist tabpanel term textbox timer toolbar tooltip tree treegrid treeitem widget window'.split(' ');
const aria_role_set = new Set(aria_roles);

const a11y_required_attributes = {
	a: ['href'],
	area: ['alt', 'aria-label', 'aria-labelledby'],

	// html-has-lang
	html: ['lang'],

	// iframe-has-title
	iframe: ['title'],
	img: ['alt'],
	object: ['title', 'aria-label', 'aria-labelledby']
};

const a11y_distracting_elements = new Set([
	'blink',
	'marquee'
]);

const a11y_required_content = new Set([
	// anchor-has-content
	'a',

	// heading-has-content
	'h1',
	'h2',
	'h3',
	'h4',
	'h5',
	'h6'
]);

const invisible_elements = new Set(['meta', 'html', 'script', 'style']);

const valid_modifiers = new Set([
	'preventDefault',
	'stopPropagation',
	'capture',
	'once',
	'passive',
	'self'
]);

const passive_events = new Set([
	'wheel',
	'touchstart',
	'touchmove',
	'touchend',
	'touchcancel'
]);

function get_namespace(parent: Element, element: Element, explicit_namespace: string) {
	const parent_element = parent.find_nearest(/^Element/);

	if (!parent_element) {
		return explicit_namespace || (svg.test(element.name)
			? namespaces.svg
			: null);
	}

	if (element.name.toLowerCase() === 'svg') return namespaces.svg;
	if (parent_element.name.toLowerCase() === 'foreignobject') return null;

	return parent_element.namespace;
}

export default class Element extends Node {
	type: 'Element';
	name: string;
	scope: TemplateScope;
	attributes: Attribute[] = [];
	actions: Action[] = [];
	bindings: Binding[] = [];
	classes: Class[] = [];
	handlers: EventHandler[] = [];
	lets: Let[] = [];
	intro?: Transition = null;
	outro?: Transition = null;
	animation?: Animation = null;
	children: INode[];
	namespace: string;

	constructor(component, parent, scope, info: any) {
		super(component, parent, scope, info);
		this.name = info.name;

		this.namespace = get_namespace(parent, this, component.namespace);

		if (this.name === 'textarea') {
			if (info.children.length > 0) {
				const value_attribute = info.attributes.find(node => node.name === 'value');
				if (value_attribute) {
					component.error(value_attribute, {
						code: `textarea-duplicate-value`,
						message: `A <textarea> can have either a value attribute or (equivalently) child content, but not both`
					});
				}

				// this is an egregious hack, but it's the easiest way to get <textarea>
				// children treated the same way as a value attribute
				info.attributes.push({
					type: 'Attribute',
					name: 'value',
					value: info.children
				});

				info.children = [];
			}
		}

		if (this.name === 'option') {
			// Special case — treat these the same way:
			//   <option>{foo}</option>
			//   <option value={foo}>{foo}</option>
			const value_attribute = info.attributes.find(attribute => attribute.name === 'value');

			if (!value_attribute) {
				info.attributes.push({
					type: 'Attribute',
					name: 'value',
					value: info.children,
					synthetic: true
				});
			}
		}

		info.attributes.forEach(node => {
			switch (node.type) {
				case 'Action':
					this.actions.push(new Action(component, this, scope, node));
					break;

				case 'Attribute':
				case 'Spread':
					// special case
					if (node.name === 'xmlns') this.namespace = node.value[0].data;

					this.attributes.push(new Attribute(component, this, scope, node));
					break;

				case 'Binding':
					this.bindings.push(new Binding(component, this, scope, node));
					break;

				case 'Class':
					this.classes.push(new Class(component, this, scope, node));
					break;

				case 'EventHandler':
					this.handlers.push(new EventHandler(component, this, scope, node));
					break;

				case 'Let':
					this.lets.push(new Let(component, this, scope, node));
					break;

				case 'Transition':
				{
					const transition = new Transition(component, this, scope, node);
					if (node.intro) this.intro = transition;
					if (node.outro) this.outro = transition;
					break;
				}

				case 'Animation':
					this.animation = new Animation(component, this, scope, node);
					break;

				default:
					throw new Error(`Not implemented: ${node.type}`);
			}
		});

		if (this.lets.length > 0) {
			this.scope = scope.child();

			this.lets.forEach(l => {
				const dependencies = new Set([l.name]);

				l.names.forEach(name => {
					this.scope.add(name, dependencies, this);
				});
			});
		} else {
			this.scope = scope;
		}

		this.children = map_children(component, this, this.scope, info.children);

		this.validate();

		component.stylesheet.apply(this);
	}

	validate() {
		if (a11y_distracting_elements.has(this.name)) {
			// no-distracting-elements
			this.component.warn(this, {
				code: `a11y-distracting-elements`,
				message: `A11y: Avoid <${this.name}> elements`
			});
		}

		if (this.name === 'figcaption') {
			let { parent } = this;
			let is_figure_parent = false;

			while (parent) {
				if ((parent as Element).name === 'figure') {
					is_figure_parent = true;
					break;
				}
				if (parent.type === 'Element') {
					break;
				}
				parent = parent.parent;
			}

			if (!is_figure_parent) {
				this.component.warn(this, {
					code: `a11y-structure`,
					message: `A11y: <figcaption> must be an immediate child of <figure>`
				});
			}
		}

		if (this.name === 'figure') {
			const children = this.children.filter(node => {
				if (node.type === 'Comment') return false;
				if (node.type === 'Text') return /\S/.test(node.data);
				return true;
			});

			const index = children.findIndex(child => (child as Element).name === 'figcaption');
# Svelte changelog

## 3.8.0

* Add `self` event modifier ([#3372](https://github.com/sveltejs/svelte/issues/3372))
* Generate valid code when spreading literal ([#3185](https://github.com/sveltejs/svelte/issues/3185))
* Coerce tag values to string before checking equality ([#2290](https://github.com/sveltejs/svelte/issues/2290))

## 3.7.1

* Assume `let` variables are dynamic for slots ([#3354](https://github.com/sveltejs/svelte/issues/3354))
* Allow transition functions to return nothing ([#2246](https://github.com/sveltejs/svelte/pull/2246))

## 3.7.0

* Disable warnings via `svelte-ignore` comments ([#3351](https://github.com/sveltejs/svelte/pull/3351))
* Throw if `$` or `$$...` is referenced as global ([#3272](https://github.com/sveltejs/svelte/issues/3272))
* Remount HTML tags correctly ([#3329](https://github.com/sveltejs/svelte/pull/3329))
* Treat data attributes like other attributes ([#3337](https://github.com/sveltejs/svelte/issues/3337))

## 3.6.11

* Handle reassigned RxJS observables ([#3304](https://github.com/sveltejs/svelte/issues/3304))
* Remove commas from HTMLified attributes with multiple chunks ([#3341](https://github.com/sveltejs/svelte/issues/3341))
* Prevent `class` on element with scoped styles from rendering as `undefined` ([#3283](https://github.com/sveltejs/svelte/issues/3283))
* Allow references to index in key expression ([#3274](https://github.com/sveltejs/svelte/issues/3274))
* Mark attribute selectors as used if corresponding binding exists ([#3281](https://github.com/sveltejs/svelte/issues/3281))
* Preserve `async`/`*` when hoisting functions ([#3179](https://github.com/sveltejs/svelte/issues/3179))
* Make `raf` a noop on server ([#3324](https://github.com/sveltejs/svelte/issues/3324))
* Prevent erroneous a11y warning for image input with alt attribute ([#3331](https://github.com/sveltejs/svelte/issues/3331))
af1315b4 apply namespace to foreignObject correctly - fixes #2340

~~~

**Solver note**

~~~
The top-level form already gets the SVG namespace, so the failure only shows up when `<Icon>` sits inside an HTML element and inherits the namespace. I'm confirming that and checking how slots and components are typed.


~~~

#### 3. bash

~~~
cd /testbed; cat src/compiler/compile/nodes/shared/Node.ts src/compiler/compile/nodes/Slot.ts; head -60 src/compiler/compile/nodes/InlineComponent.ts; for d in svg-child-component-declared-namespace svg-foreignobject-namespace svg-each-block-namespace component-namespaced; do for f in test/runtime/samples/$d/*; do echo "== $f"; cat $f; done; done; git show --stat af1315b4 | cat; cat mocha.opts; ls test/runtime/samples | grep slot; grep -n "hydrat" test/runtime/index.js
~~~

**Result 3**

~~~
exit code 0, 0.4s
import Attribute from '../Attribute';
import Component from '../../Component';
import { INode } from '../interfaces';
import Text from '../Text';

export default class Node {
	readonly start: number;
	readonly end: number;
	readonly component: Component;
	readonly parent: INode;
	readonly type: string;

	prev?: INode;
	next?: INode;

	can_use_innerhtml: boolean;
	var: string;
	attributes: Attribute[];

	constructor(component: Component, parent, _scope, info: any) {
		this.start = info.start;
		this.end = info.end;
		this.type = info.type;

		// this makes properties non-enumerable, which makes logging
		// bearable. might have a performance cost. TODO remove in prod?
		Object.defineProperties(this, {
			component: {
				value: component
			},
			parent: {
				value: parent
			}
		});
	}

	cannot_use_innerhtml() {
		if (this.can_use_innerhtml !== false) {
			this.can_use_innerhtml = false;
			if (this.parent) this.parent.cannot_use_innerhtml();
		}
	}

	find_nearest(selector: RegExp) {
		if (selector.test(this.type)) return this;
		if (this.parent) return this.parent.find_nearest(selector);
	}

	get_static_attribute_value(name: string) {
		const attribute = this.attributes && this.attributes.find(
			(attr: Attribute) => attr.type === 'Attribute' && attr.name.toLowerCase() === name
		);

		if (!attribute) return null;

		if (attribute.is_true) return true;
		if (attribute.chunks.length === 0) return '';

		if (attribute.chunks.length === 1 && attribute.chunks[0].type === 'Text') {
			return (attribute.chunks[0] as Text).data;
		}

		return null;
	}

	has_ancestor(type: string) {
		return this.parent ?
			this.parent.type === type || this.parent.has_ancestor(type) :
			false;
	}
}
import Element from './Element';
import Attribute from './Attribute';
import Component from '../Component';
import TemplateScope from './shared/TemplateScope';
import { INode } from './interfaces';

export default class Slot extends Element {
	type: 'Element';
	name: string;
	children: INode[];
	slot_name: string;
	values: Map<string, Attribute> = new Map();

	constructor(component: Component, parent: INode, scope: TemplateScope, info: any) {
		super(component, parent, scope, info);

		info.attributes.forEach(attr => {
			if (attr.type !== 'Attribute') {
				component.error(attr, {
					code: `invalid-slot-directive`,
					message: `<slot> cannot have directives`
				});
			}

			if (attr.name === 'name') {
				if (attr.value.length !== 1 || attr.value[0].type !== 'Text') {
					component.error(attr, {
						code: `dynamic-slot-name`,
						message: `<slot> name cannot be dynamic`
					});
				}

				this.slot_name = attr.value[0].data;
				if (this.slot_name === 'default') {
					component.error(attr, {
						code: `invalid-slot-name`,
						message: `default is a reserved word — it cannot be used as a slot name`
					});
				}
			}

			this.values.set(attr.name, new Attribute(component, this, scope, attr));
		});

		if (!this.slot_name) this.slot_name = 'default';

		if (this.slot_name === 'default') {
			// if this is the default slot, add our dependencies to any
			// other slots (which inherit our slot values) that were
			// previously encountered
			component.slots.forEach((slot) => {
				this.values.forEach((attribute, name) => {
					if (!slot.values.has(name)) {
						slot.values.set(name, attribute);
					}
				});
			});
		} else if (component.slots.has('default')) {
			// otherwise, go the other way — inherit values from
			// a previously encountered default slot
			const default_slot = component.slots.get('default');
			default_slot.values.forEach((attribute, name) => {
				if (!this.values.has(name)) {
					this.values.set(name, attribute);
				}
			});
		}

		component.slots.set(this.slot_name, this);
	}
}
import Node from './shared/Node';
import Attribute from './Attribute';
import map_children from './shared/map_children';
import Binding from './Binding';
import EventHandler from './EventHandler';
import Expression from './shared/Expression';
import Component from '../Component';
import Let from './Let';
import TemplateScope from './shared/TemplateScope';
import { INode } from './interfaces';

export default class InlineComponent extends Node {
	type: 'InlineComponent';
	name: string;
	expression: Expression;
	attributes: Attribute[] = [];
	bindings: Binding[] = [];
	handlers: EventHandler[] = [];
	lets: Let[] = [];
	children: INode[];
	scope: TemplateScope;

	constructor(component: Component, parent, scope, info) {
		super(component, parent, scope, info);

		if (info.name !== 'svelte:component' && info.name !== 'svelte:self') {
			const name = info.name.split('.')[0]; // accommodate namespaces
			component.warn_if_undefined(name, info, scope);
			component.add_reference(name);
		}

		this.name = info.name;

		this.expression = this.name === 'svelte:component'
			? new Expression(component, this, scope, info.expression)
			: null;

		info.attributes.forEach(node => {
			/* eslint-disable no-fallthrough */
			switch (node.type) {
				case 'Action':
					component.error(node, {
						code: `invalid-action`,
						message: `Actions can only be applied to DOM elements, not components`
					});

				case 'Attribute':
					if (node.name === 'slot') {
						component.error(node, {
							code: `invalid-prop`,
							message: `'slot' is reserved for future use in named slots`
						});
					}
					// fallthrough
				case 'Spread':
					this.attributes.push(new Attribute(component, this, scope, node));
					break;

				case 'Binding':
					this.bindings.push(new Binding(component, this, scope, node));
== test/runtime/samples/svg-child-component-declared-namespace/Rect.svelte
<svelte:options namespace="http://www.w3.org/2000/svg"/>

<script>
	export let x;
	export let y;
	export let width;
	export let height;
</script>

<rect x='{x}' y='{y}' width='{width}' height='{height}'/>
== test/runtime/samples/svg-child-component-declared-namespace/_config.js
export default {
	props: {
		x: 0,
		y: 0,
		width: 100,
		height: 100
	},

	html: `<svg><rect x="0" y="0" width="100" height="100"></rect></svg>`,

	test({ assert, component, target }) {
		const svg = target.querySelector( 'svg' );
		const rect = target.querySelector( 'rect' );

		assert.equal( svg.namespaceURI, 'http://www.w3.org/2000/svg' );
		assert.equal( rect.namespaceURI, 'http://www.w3.org/2000/svg' );

		component.width = 150;
		component.height = 50;
		assert.equal( target.innerHTML, `<svg><rect x="0" y="0" width="150" height="50"></rect></svg>` );
	}
};
== test/runtime/samples/svg-child-component-declared-namespace/main.svelte
<script>
	import Rect from './Rect.svelte';

	export let x;
	export let y;
	export let width;
	export let height;
</script>

<svg>
	<Rect x='{x}' y='{y}' width='{width}' height='{height}'/>
</svg>
== test/runtime/samples/svg-foreignobject-namespace/_config.js
export default {
	html: `
		<svg>
			<foreignObject x="0" y="0" width="100" height="100">
				<p>some text</p>
			</foreignObject>
		</svg>
	`,

	test({ assert, target }) {
		const foreignObject = target.querySelector('foreignObject');
		assert.equal(foreignObject.namespaceURI, 'http://www.w3.org/2000/svg');

		const p = target.querySelector('p');
		assert.equal(p.namespaceURI, 'http://www.w3.org/1999/xhtml');
	}
};
== test/runtime/samples/svg-foreignobject-namespace/main.svelte
<svg>
	<foreignObject x="0" y="0" width="100" height="100">
		<p>some text</p>
	</foreignObject>
</svg>
== test/runtime/samples/svg-each-block-namespace/_config.js
export default {
	html: `
		<svg>
			<circle cx='0' cy='100' r='100' fill='red'/><circle cx='100' cy='100' r='100' fill='green'/><circle cx='200' cy='100' r='100' fill='blue'/>
		</svg>
	`,

	test({ assert, component, target }) {
		const circles = target.querySelectorAll('circle');
		assert.equal(circles[0].namespaceURI, 'http://www.w3.org/2000/svg');
		assert.equal(circles[1].namespaceURI, 'http://www.w3.org/2000/svg');
		assert.equal(circles[2].namespaceURI, 'http://www.w3.org/2000/svg');
	}
};
== test/runtime/samples/svg-each-block-namespace/main.svelte
<script>
	export let colours = [ 'red', 'green', 'blue' ];
</script>

<svg>
	{#each colours as colour, i}
		<circle cx='{i * 100}' cy='100' r='100' fill='{colour}'/>
	{/each}
</svg>
== test/runtime/samples/component-namespaced/Foo.svelte
<script>
	export let foo;
</script>

<p>foo {foo}</p>== test/runtime/samples/component-namespaced/_config.js
import * as path from 'path';

export default {
	props: {
		a: 1
	},

	html: `
		<p>foo 1</p>
	`,

	before_test() {
		delete require.cache[path.resolve(__dirname, 'components.js')];
	},

	test({ assert, component, target }) {
		component.a = 2;
		assert.htmlEqual(target.innerHTML, `
			<p>foo 2</p>
		`);
	}
};== test/runtime/samples/component-namespaced/components.js
import Foo from './Foo.svelte';

export default { Foo };== test/runtime/samples/component-namespaced/main.svelte
<script>
	import Components from './components.js';

	export let a;
</script>

<Components.Foo foo={a}/>commit af1315b43800a513c8a1cadd0b260a53da3dac9e
Author: [author removed]
Date:   Sun Apr 7 12:55:14 2019 -0400

    apply namespace to foreignObject correctly - fixes #2340

 src/compile/nodes/Element.ts                       | 24 +++++++++++++++-------
 .../samples/svg-foreignobject-namespace/_config.js |  3 +++
 2 files changed, 20 insertions(+), 7 deletions(-)
test/test.jsawait-then-catch-in-slot
component-slot-binding-dimensions-destroys-cleanly
component-slot-chained
component-slot-default
component-slot-dynamic
component-slot-each-block
component-slot-empty
component-slot-empty-b
component-slot-fallback
component-slot-if-block
component-slot-if-block-before-node
component-slot-if-else-block-before-node
component-slot-let
component-slot-let-aliased
component-slot-let-b
component-slot-let-c
component-slot-let-d
component-slot-let-destructured
component-slot-let-e
component-slot-let-f
component-slot-let-in-binding
component-slot-let-named
component-slot-let-static
component-slot-name-with-hyphen
component-slot-named
component-slot-named-b
component-slot-named-c
component-slot-named-inherits-default-lets
component-slot-names-sanitized
component-slot-nested
component-slot-nested-component
component-slot-nested-in-element
component-slot-spread-props
component-slot-static-and-dynamic
component-slot-used-with-default-event
dynamic-component-slot
slot-in-custom-element
transition-js-slot
51:	function runTest(dir, hydrate) {
56:		if (hydrate && config.skip_if_hydrate) return;
62:		(config.skip ? it.skip : config.solo ? it.only : it)(`${dir} ${hydrate ? '(with hydration)' : ''}`, () => {
76:			compileOptions.hydratable = hydrate;
138:						hydrate,
259:	it("fails if options.hydrate is true but the component is non-hydratable", async () => {
265:				hydrate: true
267:		}, /options.hydrate only works if the component was compiled with the `hydratable: true` option/);

~~~

#### 4. bash

~~~
{
 "command": "cd /testbed; grep -rn -i \"namespace\" site/content/docs | head -20; ls compiler.js internal 2>&1; (time npx rollup -c) 2>&1 | tail -20; npx mocha --opts mocha.opts 2>&1 | tail -40",
 "timeout_s": 900
}
~~~

**Result 4**

~~~
exit code 0, 13.7s
site/content/docs/02-template-syntax.md:10:A lowercase tag, like `<div>`, denotes a regular HTML element. A capitalised tag, such as `<Widget>` or `<Namespace.Widget>`, indicates a *component*.
site/content/docs/02-template-syntax.md:1404:* `namespace="..."` — the namespace where this component will be used, most commonly "svg"
compiler.js

internal:
index.d.ts
index.js
index.mjs
package.json
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Head.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/IfBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Slot.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/PendingBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/ThenBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/CatchBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/EachBlock.ts -> src/compiler/compile/nodes/ElseBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/EachBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/Element.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/Head.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/IfBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/InlineComponent.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/Title.ts -> src/compiler/compile/nodes/shared/map_children.ts
created compiler.js in 1.1s

real	0m2.959s
user	0m3.186s
sys	0m0.555s
    ✓ template-references, generate: dom
    ✓ template-references, generate: ssr
    ✓ template-references, generate: false
    ✓ transitions, generate: dom
    ✓ transitions, generate: ssr
    ✓ transitions, generate: false
    ✓ undeclared, generate: dom
    ✓ undeclared, generate: ssr
    ✓ undeclared, generate: false


  2309 passing (9s)
  39 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-672088/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:340:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:329:50)
      at Interface.emit (node:events:525:35)
      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)

  2) custom-elements
       "after all" hook for "props":
     TypeError: Cannot read properties of undefined (reading 'close')
      at Context.<anonymous> (test/custom-elements/index.js:53:17)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Baseline: only the Chrome-dependent `custom-elements` hooks fail, since `libXss` is missing here. Tests first.
~~~

#### 5. create

~~~
{
 "path": "/testbed/test/runtime/samples/svg-slot-namespace/Icon.svelte",
 "content": "<script>\n\texport let width = 20;\n\texport let height = 20;\n\texport let strokeWidth = 1;\n\texport let stroke = 'black';\n\texport let fill = 'none';\n</script>\n\n<svg {width} {height} viewBox=\"0 0 {width} {height}\" xmlns=\"http://www.w3.org/2000/svg\" aria-hidden=\"true\" focusable=\"false\" stroke-linecap=\"round\" stroke-linejoin=\"round\" stroke-width={strokeWidth} {stroke} {fill}>\n    <slot></slot>\n</svg>\n"
}
~~~

**Result 5**

~~~
Created /testbed/test/runtime/samples/svg-slot-namespace/Icon.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "/testbed/test/runtime/samples/svg-slot-namespace/main.svelte",
 "content": "<script>\n\timport Icon from './Icon.svelte';\n</script>\n\n<Icon>\n    <rect x=0 y=0 width=20 height=20/>\n</Icon>\n\n<div>\n\t<Icon>\n\t    <rect x=0 y=0 width=20 height=20/>\n\t</Icon>\n</div>\n"
}
~~~

**Result 6**

~~~
Created /testbed/test/runtime/samples/svg-slot-namespace/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/runtime/samples/svg-slot-namespace/_config.js",
 "content": "const icon = `\n\t<svg width=\"20\" height=\"20\" viewBox=\"0 0 20 20\" xmlns=\"http://www.w3.org/2000/svg\" aria-hidden=\"true\" focusable=\"false\" stroke-linecap=\"round\" stroke-linejoin=\"round\" stroke-width=\"1\" stroke=\"black\" fill=\"none\">\n\t\t<rect x=\"0\" y=\"0\" width=\"20\" height=\"20\"></rect>\n\t</svg>\n`;\n\nexport default {\n\thtml: `\n\t\t${icon}\n\t\t<div>${icon}</div>\n\t`,\n\n\ttest({ assert, target }) {\n\t\tconst rects = target.querySelectorAll('rect');\n\n\t\tassert.equal(rects.length, 2);\n\t\tassert.equal(rects[0].namespaceURI, 'http://www.w3.org/2000/svg');\n\t\tassert.equal(rects[1].namespaceURI, 'http://www.w3.org/2000/svg');\n\t}\n};\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/runtime/samples/svg-slot-namespace/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/svg-slot-namespace-nested/Wrapper.svelte",
 "content": "<svg><slot></slot><slot name=\"extra\"></slot></svg>\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/svg-slot-namespace-nested/Wrapper.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/svg-slot-namespace-nested/Html.svelte",
 "content": "<section><slot></slot></section>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/svg-slot-namespace-nested/Html.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/svg-slot-namespace-nested/Group.svelte",
 "content": "<svelte:options namespace=\"svg\"/>\n\n<g><slot></slot></g>\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/svg-slot-namespace-nested/Group.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/svg-slot-namespace-nested/main.svelte",
 "content": "<script>\n\timport Wrapper from './Wrapper.svelte';\n\timport Html from './Html.svelte';\n\timport Group from './Group.svelte';\n\n\texport let visible = true;\n\texport let items = [1, 2];\n</script>\n\n<div>\n\t<Wrapper>\n\t\t<g class=\"svg\"><a class=\"svg\" href=\"#x\"><path class=\"svg\" d=\"M0 0\"/></a></g>\n\t\t<clipPath class=\"svg\"/>\n\t\t{#if visible}\n\t\t\t<circle class=\"svg\" r=\"1\"/>\n\t\t{/if}\n\t\t{#each items as item}\n\t\t\t<line class=\"svg\" x1={item}/>\n\t\t{/each}\n\t\t<foreignObject class=\"svg\"><p class=\"html\">text</p></foreignObject>\n\t\t<rect class=\"svg\" slot=\"extra\"/>\n\t</Wrapper>\n\n\t<svelte:component this={Wrapper}>\n\t\t<rect class=\"svg\"/>\n\t</svelte:component>\n\n\t<Html>\n\t\t<p class=\"html\"><b class=\"html\">text</b></p>\n\t\t<svg class=\"svg\"><rect class=\"svg\"/></svg>\n\t</Html>\n\n\t<Wrapper>\n\t\t<slot><rect class=\"svg\"/></slot>\n\t</Wrapper>\n</div>\n\n<svg class=\"svg\">\n\t<Group><a class=\"svg\" href=\"#x\"><rect class=\"svg\"/></a></Group>\n\t<foreignObject class=\"svg\">\n\t\t<Html><p class=\"html\">text</p></Html>\n\t\t<Wrapper><rect class=\"svg\"/></Wrapper>\n\t</foreignObject>\n</svg>\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/svg-slot-namespace-nested/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/svg-slot-namespace-nested/_config.js",
 "content": "export default {\n\ttest({ assert, target }) {\n\t\tconst check = (selector, count, namespace) => {\n\t\t\tconst elements = [...target.querySelectorAll(selector)];\n\t\t\tassert.equal(elements.length, count);\n\t\t\tassert.deepEqual(\n\t\t\t\telements.filter(node => node.namespaceURI !== namespace).map(node => node.outerHTML),\n\t\t\t\t[]\n\t\t\t);\n\t\t};\n\n\t\tcheck('.svg', 18, 'http://www.w3.org/2000/svg');\n\t\tcheck('.html', 4, 'http://www.w3.org/1999/xhtml');\n\t}\n};\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/svg-slot-namespace-nested/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed; npx mocha --opts mocha.opts -g "svg-slot-namespace" 2>&1 | head -90
~~~

**Result 13**

~~~
exit code 0, 3.6s


  runtime

>> Icon.svelte
    1: /* Icon.svelte generated by Svelte v3.8.0 */
    2: import {
    3:     SvelteComponent as SvelteComponent$,
    4:     attr as attr$,
    5:     create_slot as create_slot$,
    6:     detach as detach$,
    7:     flush as flush$,
    8:     get_slot_changes as get_slot_changes$,
    9:     get_slot_context as get_slot_context$,
   10:     init as init$,
   11:     insert as insert$,
   12:     safe_not_equal as safe_not_equal$,
   13:     svg_element as svg_element$,
   14:     transition_in as transition_in$,
   15:     transition_out as transition_out$
   16: } from "/testbed/internal";
   17:
   18: function create_fragment(ctx) {
   19:     var svg$, svg$_viewBox_value$, current$;
   20:
   21:     const default_slot_template$ = ctx.$$slots.default;
   22:     const default_slot$ = create_slot$(default_slot_template$, ctx, null);
   23:
   24:     return {
   25:         c() {
   26:             svg$ = svg_element$("svg");
   27:
   28:             if (default_slot$) default_slot$.c();
   29:
   30:             attr$(svg$, "width", ctx.width);
   31:             attr$(svg$, "height", ctx.height);
   32:             attr$(svg$, "viewBox", svg$_viewBox_value$ = "0 0 " + ctx.width + " " + ctx.height);
   33:             attr$(svg$, "xmlns", "http://www.w3.org/2000/svg");
   34:             attr$(svg$, "aria-hidden", "true");
   35:             attr$(svg$, "focusable", "false");
   36:             attr$(svg$, "stroke-linecap", "round");
   37:             attr$(svg$, "stroke-linejoin", "round");
   38:             attr$(svg$, "stroke-width", ctx.strokeWidth);
   39:             attr$(svg$, "stroke", ctx.stroke);
   40:             attr$(svg$, "fill", ctx.fill);
   41:         },
   42:
   43:         l(nodes) {
   44:             if (default_slot$) default_slot$.l(svg$_nodes$);
   45:         },
   46:
   47:         m(target$, anchor) {
   48:             insert$(target$, svg$, anchor);
   49:
   50:             if (default_slot$) {
   51:                 default_slot$.m(svg$, null);
   52:             }
   53:
   54:             current$ = true;
   55:         },
   56:
   57:         p(changed, ctx) {
   58:             if (default_slot$ && default_slot$.p && changed.$$scope) {
   59:                 default_slot$.p(
   60:                     get_slot_changes$(default_slot_template$, ctx, changed, null),
   61:                     get_slot_context$(default_slot_template$, ctx, null)
   62:                 );
   63:             }
   64:
   65:             if (!current$ || changed.width) {
   66:                 attr$(svg$, "width", ctx.width);
   67:             }
   68:
   69:             if (!current$ || changed.height) {
   70:                 attr$(svg$, "height", ctx.height);
   71:             }
   72:
   73:             if ((!current$ || changed.width || changed.height) && svg$_viewBox_value$ !== (svg$_viewBox_value$ = "0 0 " + ctx.width + " " + ctx.height)) {
   74:                 attr$(svg$, "viewBox", svg$_viewBox_value$);
   75:             }
   76:
   77:             if (!current$ || changed.strokeWidth) {
   78:                 attr$(svg$, "stroke-width", ctx.strokeWidth);
   79:             }
   80:
   81:             if (!current$ || changed.stroke) {
   82:                 attr$(svg$, "stroke", ctx.stroke);
   83:             }
   84:
   85:             if (!current$ || changed.fill) {

~~~

#### 14. bash

~~~
cd /testbed; npx mocha --opts mocha.opts -g "svg-slot-namespace" 2>&1 | sed 's/\x1b\[[0-9]*m//g' | grep -v "^ *[0-9]*: \|^$" | head -90
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/compiler/compile/nodes/Element.ts",
 "old": "\tif (element.name.toLowerCase() === 'svg') return namespaces.svg;\n\tif (parent",
 "new": "\tif (element.name.toLowerCase() === 'svg') return namespaces.svg;\n\n\t// slotted content is rendered wherever the component puts its <slot>, so the\n\t// element surrounding the component doesn't tell us that this isn't SVG\n\tconst is_slotted = parent.find_nearest(/^(?:Element|InlineComponent)$/).type === 'InlineComponent';\n\tif (is_slotted && svg.test(element.name)) return namespaces.svg;\n\n\tif (parent"
}
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; npx rollup -c 2>&1 | grep -v Circular | tail -5; npx tsc -p src/compiler --noEmit | head; npx mocha --opts mocha.opts 2>&1 | grep -A25 \"passing\"; git status --short",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
exit code 0, 5.1s
  runtime
>> Icon.svelte
<< Icon.svelte
>> main.svelte
<< main.svelte
    1) svg-slot-namespace
    2) svg-slot-namespace (with hydration)
>> Group.svelte
<< Group.svelte
>> Html.svelte
<< Html.svelte
>> Wrapper.svelte
<< Wrapper.svelte
>> main.svelte
<< main.svelte
    3) svg-slot-namespace-nested
    4) svg-slot-namespace-nested (with hydration)
  ssr
    ✓ svg-slot-namespace (39ms)
    ✓ svg-slot-namespace-nested
  2 passing (631ms)
  4 failing
  1) runtime
       svg-slot-namespace :
      AssertionError [ERR_ASSERTION]: 'http://www.w3.org/1999/xhtml' == 'http://www.w3.org/2000/svg'
      + expected - actual
      -http://www.w3.org/1999/xhtml
      +http://www.w3.org/2000/svg

      at Object.test (test/runtime/samples/svg-slot-namespace/_config.js:18:10)
      at /testbed/test/runtime/index.js:164:37
  2) runtime
       svg-slot-namespace (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:65:11)
      at processImmediate (node:internal/timers:466:21)
  3) runtime
       svg-slot-namespace-nested :
      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:
[
  '<g class="svg"><a class="svg" href="#x"><path class="svg" d="M0 0"></path></a></g>',
  '<a class="svg" href="#x"><path class="svg" d="M0 0"></path></a>',
  '<path class="svg" d="M0 0"></path>',
  '<clippath class="svg"></clippath>',
  '<circle class="svg" r="1"></circle>',
  '<line class="svg" x1="1"></line>',
  '<line class="svg" x1="2"></line>',
  '<foreignobject class="svg"><p class="html">text</p></foreignobject>',
  '<rect class="svg" slot="extra"></rect>',
  '<rect class="svg"></rect>',
  '<re...
should loosely deep-equal
[]
      + expected - actual
      -[
      -  "<g class=\"svg\"><a class=\"svg\" href=\"#x\"><path class=\"svg\" d=\"M0 0\"></path></a></g>"
      -  "<a class=\"svg\" href=\"#x\"><path class=\"svg\" d=\"M0 0\"></path></a>"
      -  "<path class=\"svg\" d=\"M0 0\"></path>"
      -  "<clippath class=\"svg\"></clippath>"
      -  "<circle class=\"svg\" r=\"1\"></circle>"
      -  "<line class=\"svg\" x1=\"1\"></line>"
      -  "<line class=\"svg\" x1=\"2\"></line>"
      -  "<foreignobject class=\"svg\"><p class=\"html\">text</p></foreignobject>"
      -  "<rect class=\"svg\" slot=\"extra\"></rect>"
      -  "<rect class=\"svg\"></rect>"
      -  "<rect class=\"svg\"></rect>"
      -  "<rect class=\"svg\"></rect>"
      -]
      +[]

      at check (test/runtime/samples/svg-slot-namespace-nested/_config.js:6:11)
      at Object.test (test/runtime/samples/svg-slot-namespace-nested/_config.js:12:3)
      at /testbed/test/runtime/index.js:164:37
  4) runtime
       svg-slot-namespace-nested (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:65:11)
      at processImmediate (node:internal/timers:466:21)

~~~

**Result 15**

~~~
Edited /testbed/src/compiler/compile/nodes/Element.ts (1 replacement(s)).
~~~

**Result 16**

~~~
exit code 0, 26.3s
src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 33ms

src/compiler/index.ts → compiler.js...
created compiler.js in 1.9s
  2315 passing (12s)
  39 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-672088/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:340:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:329:50)
      at Interface.emit (node:events:525:35)
      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)

  2) custom-elements
       "after all" hook for "props":
     TypeError: Cannot read properties of undefined (reading 'close')
      at Context.<anonymous> (test/custom-elements/index.js:53:17)
      at processImmediate (node:internal/timers:466:21)
 M package-lock.json
 M package.json
 M src/compiler/compile/nodes/Element.ts
?? test/runtime/samples/svg-slot-namespace-nested/
?? test/runtime/samples/svg-slot-namespace/

~~~

**Assistant**

~~~
SVG elements passed into a component's `<slot>` now render as SVG, even when the component sits inside an HTML element.

**Cause:** the issue's snippet already worked when `<Icon>` was at the top level of a component. It broke in cases like `<div><Icon><rect/></Icon></div>`. The compiler looked past `<Icon>` to the surrounding `<div>` and created the `<rect>` as an HTML element.

**Fix** (`get_namespace` in `src/compiler/compile/nodes/Element.ts`): if an element's nearest parent is a component rather than another element, a known SVG tag name now gets the SVG namespace. This is the same tag-name check already used at the top level of a component. It covers:
- default and named slots
- `<svelte:component>`
- content inside `{#if}` and `{#each}`
- components inside a `<foreignObject>`

Everything else still inherits its namespace as before, so slotted HTML stays HTML and an `<a>` inside a slotted `<g>` is SVG.

**Tests:** I added two runtime samples, `svg-slot-namespace` (the issue's example, both at the top level and inside a `<div>`) and `svg-slot-namespace-nested` (the variations above). Both failed before the fix and pass now, with and without hydration. In the full suite, 2315 tests pass. The only two failures are the `custom-elements` setup and teardown hooks, which failed before my change too because Chrome can't start in this container (`libXss.so.1` is missing).

**Remaining limitation:** tags that exist in both HTML and SVG, such as `<a>`, `<title>` and `<style>`, are still treated as HTML when they are the outermost slotted element of a component inside an HTML element. The compiler can't tell which one is meant. Adding `xmlns="http://www.w3.org/2000/svg"` to the element makes it SVG.
~~~

Session completed.
