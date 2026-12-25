# mrdoob__three.js-24461

Local evaluation result: resolved.

Submitted patch SHA-256: `1603ab7cab5f5d5424a6695f1a102821d50c9bb5e737cfee0670f112dc052482`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short | head; git log --oneline | head -3; grep -n '"' package.json | sed -n 1,140p; sed -n 125,330p src/math/Color.js; grep -rn "hsla\?(" src examples/jsm test/unit --include=*.js -il | head -20
~~~

#### 2. bash

~~~
cd /testbed; grep -n "setStyle" -A14 test/unit/src/math/Color.tests.js; head -20 test/unit/src/math/Color.tests.js; git log --oneline -8 -- src/math/Color.js; git log --oneline -8 -- test/unit/src/math/Color.tests.js; grep -n "hsl\|rgb(" docs/api/en/math/Color.html
~~~

**Result 1**

~~~
exit code 0, 2.5s
 M package.json
 M test/package-lock.json
 M test/package.json
9e5512f067 missing comma (#24463)
68f8ba5f0b Updated builds.
ace307a41f WebGLShaderCache: Avoid multiple map lookups. (#24457)
2:  "name": "three",
3:  "version": "0.143.0",
4:  "description": "JavaScript 3D library",
5:  "type": "module",
6:  "main": "./build/three.js",
7:  "module": "./build/three.module.js",
8:  "exports": {
9:    ".": {
10:      "import": "./build/three.module.js",
11:      "require": "./build/three.cjs"
13:    "./examples/fonts/*": "./examples/fonts/*",
14:    "./examples/jsm/*": "./examples/jsm/*",
15:    "./src/*": "./src/*"
17:  "repository": {
18:    "type": "git",
19:    "url": "https://github.com/mrdoob/three.js"
21:  "sideEffects": false,
22:  "files": [
23:    "build/three.js",
24:    "build/three.cjs",
25:    "build/three.min.js",
26:    "build/three.module.js",
27:    "examples/js",
28:    "examples/jsm",
29:    "examples/fonts",
30:    "LICENSE",
31:    "package.json",
32:    "README.md",
33:    "src"
35:  "directories": {
36:    "doc": "docs",
37:    "example": "examples",
38:    "test": "test"
40:  "eslintConfig": {
41:    "root": true,
42:    "extends": [
43:      "mdcs",
44:      "plugin:compat/recommended"
46:    "parser": "@babel/eslint-parser",
47:    "parserOptions": {
48:      "babelOptions": {
49:        "configFile": "./utils/build/.babelrc.json"
52:    "plugins": [
53:      "html",
54:      "import"
56:    "settings": {
57:      "polyfills": [
58:        "WebGL2RenderingContext"
61:    "globals": {
62:      "__THREE_DEVTOOLS__": "readonly",
63:      "WebGL2ComputeRenderingContext": "readonly",
64:      "potpack": "readonly",
65:      "fflate": "readonly",
66:      "bodymovin": "readonly",
67:      "OIMO": "readonly",
68:      "Stats": "readonly",
69:      "XRWebGLBinding": "readonly",
70:      "XRWebGLLayer": "readonly",
71:      "GPUShaderStage": "readonly",
72:      "GPUBufferUsage": "readonly",
73:      "GPUTextureUsage": "readonly",
74:      "QUnit": "readonly"
76:    "rules": {
77:      "no-throw-literal": [
78:        "error"
80:      "import/extensions": [
81:        "error",
82:        "always"
84:      "quotes": [
85:        "error",
86:        "single"
88:      "prefer-const": [
89:        "error",
91:          "destructuring": "any",
92:          "ignoreReadBeforeAssign": false
97:  "browserslist": [
98:    "> 1%, not dead, not ie 11, not op_mini all"
100:  "scripts": {
101:    "start": "npm run dev",
102:    "test": "npm run lint && npm run test-unit",
103:    "build": "rollup -c utils/build/rollup.config.js",
104:    "build-module": "ONLY_MODULE=true rollup -c utils/build/rollup.config.js",
105:    "build-examples": "rollup -c utils/build/rollup.examples.config.js && echo '\nFormatting...' && eslint examples/js --ext js --ignore-pattern libs --ignore-pattern ifc --fix",
106:    "dev": "concurrently --names \"ROLLUP,HTTP\" -c \"bgBlue.bold,bgGreen.bold\" \"rollup -c utils/build/rollup.config.js -w -m inline\" \"servez -p 8080\"",
107:    "lint": "echo noop",
108:    "lint-examples": "eslint examples/js examples/jsm --ext js --ignore-pattern libs --ignore-pattern ifc",
109:    "lint-docs": "eslint docs --ext html",
110:    "lint-fix": "npm run lint -- --fix && npm run lint-examples -- --fix && npm run lint-docs -- --fix",
111:    "test-unit": "npm run unit --prefix test",
112:    "test-e2e": "node test/e2e/puppeteer.js",
113:    "test-e2e-cov": "node test/e2e/check-coverage.js",
114:    "test-treeshake": "rollup -c test/rollup.treeshake.config.js",
115:    "make-screenshot": "node test/e2e/puppeteer.js --make"
117:  "keywords": [
118:    "three",
119:    "three.js",
120:    "javascript",
121:    "3d",
122:    "virtual-reality",
123:    "augmented-reality",
124:    "webgl",
125:    "webgl2",
126:    "webaudio",
127:    "webgpu",
128:    "webxr",
129:    "canvas",
130:    "svg",
131:    "html5"
133:  "author": "mrdoob",
134:  "license": "MIT",
135:  "bugs": {
136:    "url": "https://github.com/mrdoob/three.js/issues"
138:  "homepage": "https://threejs.org/",
139:  "devDependencies": {
140:    "@babel/core": "^7.18.9",
141:    "@babel/eslint-parser": "^7.18.9",
142:    "@babel/plugin-proposal-class-properties": "^7.18.6",
143:    "@babel/preset-env": "^7.18.9",
144:    "@rollup/plugin-babel": "^5.3.1",
145:    "@rollup/plugin-node-resolve": "^13.3.0",
146:    "chalk": "^5.0.1",
147:    "concurrently": "^7.3.0",
148:    "eslint": "^8.20.0",
149:    "eslint-config-mdcs": "^5.0.0",
150:    "eslint-plugin-compat": "^4.0.2",
151:    "eslint-plugin-html": "^7.1.0",
152:    "eslint-plugin-import": "^2.26.0",
153:    "rollup": "^2.77.2",
154:    "rollup-plugin-filesize": "^9.1.2",
155:    "rollup-plugin-terser": "^7.0.2",
156:    "rollup-plugin-visualizer": "^5.7.1",
157:    "servez": "^1.14.1"
159:  "jspm": {
160:    "files": [
161:      "package.json",
162:      "LICENSE",
163:      "README.md",
164:      "build/three.js",
165:      "build/three.min.js",
166:      "build/three.module.js"

		ColorManagement.toWorkingColorSpace( this, colorSpace );

		return this;

	}

	setHSL( h, s, l, colorSpace = LinearSRGBColorSpace ) {

		// h,s,l ranges are in 0.0 - 1.0
		h = euclideanModulo( h, 1 );
		s = clamp( s, 0, 1 );
		l = clamp( l, 0, 1 );

		if ( s === 0 ) {

			this.r = this.g = this.b = l;

		} else {

			const p = l <= 0.5 ? l * ( 1 + s ) : l + s - ( l * s );
			const q = ( 2 * l ) - p;

			this.r = hue2rgb( q, p, h + 1 / 3 );
			this.g = hue2rgb( q, p, h );
			this.b = hue2rgb( q, p, h - 1 / 3 );

		}

		ColorManagement.toWorkingColorSpace( this, colorSpace );

		return this;

	}

	setStyle( style, colorSpace = SRGBColorSpace ) {

		function handleAlpha( string ) {

			if ( string === undefined ) return;

			if ( parseFloat( string ) < 1 ) {

				console.warn( 'THREE.Color: Alpha component of ' + style + ' will be ignored.' );

			}

		}


		let m;

		if ( m = /^((?:rgb|hsl)a?)\(([^\)]*)\)/.exec( style ) ) {

			// rgb / hsl

			let color;
			const name = m[ 1 ];
			const components = m[ 2 ];

			switch ( name ) {

				case 'rgb':
				case 'rgba':

					if ( color = /^\s*(\d+)\s*,\s*(\d+)\s*,\s*(\d+)\s*(?:,\s*(\d*\.?\d+)\s*)?$/.exec( components ) ) {

						// rgb(255,0,0) rgba(255,0,0,0.5)
						this.r = Math.min( 255, parseInt( color[ 1 ], 10 ) ) / 255;
						this.g = Math.min( 255, parseInt( color[ 2 ], 10 ) ) / 255;
						this.b = Math.min( 255, parseInt( color[ 3 ], 10 ) ) / 255;

						ColorManagement.toWorkingColorSpace( this, colorSpace );

						handleAlpha( color[ 4 ] );

						return this;

					}

					if ( color = /^\s*(\d+)\%\s*,\s*(\d+)\%\s*,\s*(\d+)\%\s*(?:,\s*(\d*\.?\d+)\s*)?$/.exec( components ) ) {

						// rgb(100%,0%,0%) rgba(100%,0%,0%,0.5)
						this.r = Math.min( 100, parseInt( color[ 1 ], 10 ) ) / 100;
						this.g = Math.min( 100, parseInt( color[ 2 ], 10 ) ) / 100;
						this.b = Math.min( 100, parseInt( color[ 3 ], 10 ) ) / 100;

						ColorManagement.toWorkingColorSpace( this, colorSpace );

						handleAlpha( color[ 4 ] );

						return this;

					}

					break;

				case 'hsl':
				case 'hsla':

					if ( color = /^\s*(\d*\.?\d+)\s*,\s*(\d+)\%\s*,\s*(\d+)\%\s*(?:,\s*(\d*\.?\d+)\s*)?$/.exec( components ) ) {

						// hsl(120,50%,50%) hsla(120,50%,50%,0.5)
						const h = parseFloat( color[ 1 ] ) / 360;
						const s = parseInt( color[ 2 ], 10 ) / 100;
						const l = parseInt( color[ 3 ], 10 ) / 100;

						handleAlpha( color[ 4 ] );

						return this.setHSL( h, s, l, colorSpace );

					}

					break;

			}

		} else if ( m = /^\#([A-Fa-f\d]+)$/.exec( style ) ) {

			// hex color

			const hex = m[ 1 ];
			const size = hex.length;

			if ( size === 3 ) {

				// #ff0
				this.r = parseInt( hex.charAt( 0 ) + hex.charAt( 0 ), 16 ) / 255;
				this.g = parseInt( hex.charAt( 1 ) + hex.charAt( 1 ), 16 ) / 255;
				this.b = parseInt( hex.charAt( 2 ) + hex.charAt( 2 ), 16 ) / 255;

				ColorManagement.toWorkingColorSpace( this, colorSpace );

				return this;

			} else if ( size === 6 ) {

				// #ff0000
				this.r = parseInt( hex.charAt( 0 ) + hex.charAt( 1 ), 16 ) / 255;
				this.g = parseInt( hex.charAt( 2 ) + hex.charAt( 3 ), 16 ) / 255;
				this.b = parseInt( hex.charAt( 4 ) + hex.charAt( 5 ), 16 ) / 255;

				ColorManagement.toWorkingColorSpace( this, colorSpace );

				return this;

			}

		}

		if ( style && style.length > 0 ) {

			return this.setColorName( style, colorSpace );

		}

		return this;

	}

	setColorName( style, colorSpace = SRGBColorSpace ) {

		// color keywords
		const hex = _colorKeywords[ style.toLowerCase() ];

		if ( hex !== undefined ) {

			// red
			this.setHex( hex, colorSpace );

		} else {

			// unknown color
			console.warn( 'THREE.Color: Unknown color ' + style );

		}

		return this;

	}

	clone() {

		return new this.constructor( this.r, this.g, this.b );

	}

	copy( color ) {

		this.r = color.r;
		this.g = color.g;
		this.b = color.b;

		return this;

	}

	copySRGBToLinear( color ) {

		this.r = SRGBToLinear( color.r );
		this.g = SRGBToLinear( color.g );
		this.b = SRGBToLinear( color.b );

		return this;

	}
src/math/Color.js
examples/jsm/libs/chevrotain.module.min.js
examples/jsm/math/ColorConverter.js
test/unit/src/math/Color.tests.js

~~~

**Result 2**

~~~
exit code 0, 0.3s
108:		QUnit.test( 'setStyle', ( assert ) => {
109-
110-			var a = new Color();
111-
112-			var b = new Color( 8 / 255, 25 / 255, 178 / 255 );
113:			a.setStyle( 'rgb(8,25,178)' );
114-			assert.ok( a.equals( b ), 'Passed' );
115-
116-			b = new Color( 8 / 255, 25 / 255, 178 / 255 );
117:			a.setStyle( 'rgba(8,25,178,200)' );
118-			assert.ok( a.equals( b ), 'Passed' );
119-
120-			var hsl = { h: 0, s: 0, l: 0 };
121:			a.setStyle( 'hsl(270,50%,75%)' );
122-			a.getHSL( hsl );
123-			assert.ok( hsl.h == 0.75, 'hue: ' + hsl.h );
124-			assert.ok( hsl.s == 0.5, 'saturation: ' + hsl.s );
125-			assert.ok( hsl.l == 0.75, 'lightness: ' + hsl.l );
126-
127-			hsl = { h: 0, s: 0, l: 0 };
128:			a.setStyle( 'hsl(270,50%,75%)' );
129-			a.getHSL( hsl );
130-			assert.ok( hsl.h == 0.75, 'hue: ' + hsl.h );
131-			assert.ok( hsl.s == 0.5, 'saturation: ' + hsl.s );
132-			assert.ok( hsl.l == 0.75, 'lightness: ' + hsl.l );
133-
134:			a.setStyle( '#F8A' );
135-			assert.ok( a.r == 0xFF / 255, 'Red: ' + a.r );
136-			assert.ok( a.g == 0x88 / 255, 'Green: ' + a.g );
137-			assert.ok( a.b == 0xAA / 255, 'Blue: ' + a.b );
138-
139:			a.setStyle( '#F8ABC1' );
140-			assert.ok( a.r == 0xF8 / 255, 'Red: ' + a.r );
141-			assert.ok( a.g == 0xAB / 255, 'Green: ' + a.g );
142-			assert.ok( a.b == 0xC1 / 255, 'Blue: ' + a.b );
143-
144:			a.setStyle( 'aliceblue' );
145-			assert.ok( a.r == 0xF0 / 255, 'Red: ' + a.r );
146-			assert.ok( a.g == 0xF8 / 255, 'Green: ' + a.g );
147-			assert.ok( a.b == 0xFF / 255, 'Blue: ' + a.b );
148-
149-		} );
150-
151-		QUnit.test( 'setColorName', ( assert ) => {
152-
153-			var c = new Color();
154-			var res = c.setColorName( 'aliceblue' );
155-
156-			assert.ok( c.getHex() == 0xF0F8FF, 'Hex: ' + c.getHex() );
157-			assert.ok( c == res, 'Returns Self' );
158-
--
474:		QUnit.test( 'setStyleRGBRed', ( assert ) => {
475-
476-			var c = new Color();
477:			c.setStyle( 'rgb(255,0,0)' );
478-			assert.ok( c.r == 1, 'Red: ' + c.r );
479-			assert.ok( c.g === 0, 'Green: ' + c.g );
480-			assert.ok( c.b === 0, 'Blue: ' + c.b );
481-
482-		} );
483-
484:		QUnit.test( 'setStyleRGBARed', ( assert ) => {
485-
486-			var c = new Color();
487-
488-			console.level = CONSOLE_LEVEL.ERROR;
489:			c.setStyle( 'rgba(255,0,0,0.5)' );
490-			console.level = CONSOLE_LEVEL.DEFAULT;
491-
492-			assert.ok( c.r == 1, 'Red: ' + c.r );
493-			assert.ok( c.g === 0, 'Green: ' + c.g );
494-			assert.ok( c.b === 0, 'Blue: ' + c.b );
495-
496-		} );
497-
498:		QUnit.test( 'setStyleRGBRedWithSpaces', ( assert ) => {
499-
500-			var c = new Color();
501:			c.setStyle( 'rgb( 255 , 0,   0 )' );
502-			assert.ok( c.r == 1, 'Red: ' + c.r );
503-			assert.ok( c.g === 0, 'Green: ' + c.g );
504-			assert.ok( c.b === 0, 'Blue: ' + c.b );
505-
506-		} );
507-
508:		QUnit.test( 'setStyleRGBARedWithSpaces', ( assert ) => {
509-
510-			var c = new Color();
511:			c.setStyle( 'rgba( 255,  0,  0  , 1 )' );
512-			assert.ok( c.r == 1, 'Red: ' + c.r );
513-			assert.ok( c.g === 0, 'Green: ' + c.g );
514-			assert.ok( c.b === 0, 'Blue: ' + c.b );
515-
516-		} );
517-
518:		QUnit.test( 'setStyleRGBPercent', ( assert ) => {
519-
520-			var c = new Color();
521:			c.setStyle( 'rgb(100%,50%,10%)' );
522-			assert.ok( c.r == 1, 'Red: ' + c.r );
523-			assert.ok( c.g == 0.5, 'Green: ' + c.g );
524-			assert.ok( c.b == 0.1, 'Blue: ' + c.b );
525-
526-		} );
527-
528:		QUnit.test( 'setStyleRGBAPercent', ( assert ) => {
529-
530-			var c = new Color();
531-
532-			console.level = CONSOLE_LEVEL.ERROR;
533:			c.setStyle( 'rgba(100%,50%,10%, 0.5)' );
534-			console.level = CONSOLE_LEVEL.DEFAULT;
535-
536-			assert.ok( c.r == 1, 'Red: ' + c.r );
537-			assert.ok( c.g == 0.5, 'Green: ' + c.g );
538-			assert.ok( c.b == 0.1, 'Blue: ' + c.b );
539-
540-		} );
541-
542:		QUnit.test( 'setStyleRGBPercentWithSpaces', ( assert ) => {
543-
544-			var c = new Color();
545:			c.setStyle( 'rgb( 100% ,50%  , 10% )' );
546-			assert.ok( c.r == 1, 'Red: ' + c.r );
547-			assert.ok( c.g == 0.5, 'Green: ' + c.g );
548-			assert.ok( c.b == 0.1, 'Blue: ' + c.b );
549-
550-		} );
551-
552:		QUnit.test( 'setStyleRGBAPercentWithSpaces', ( assert ) => {
553-
554-			var c = new Color();
555-
556-			console.level = CONSOLE_LEVEL.ERROR;
557:			c.setStyle( 'rgba( 100% ,50%  ,  10%, 0.5 )' );
558-			console.level = CONSOLE_LEVEL.DEFAULT;
559-
560-			assert.ok( c.r == 1, 'Red: ' + c.r );
561-			assert.ok( c.g == 0.5, 'Green: ' + c.g );
562-			assert.ok( c.b == 0.1, 'Blue: ' + c.b );
563-
564-		} );
565-
566:		QUnit.test( 'setStyleHSLRed', ( assert ) => {
567-
568-			var c = new Color();
569:			c.setStyle( 'hsl(360,100%,50%)' );
570-			assert.ok( c.r == 1, 'Red: ' + c.r );
571-			assert.ok( c.g === 0, 'Green: ' + c.g );
572-			assert.ok( c.b === 0, 'Blue: ' + c.b );
573-
574-		} );
575-
576:		QUnit.test( 'setStyleHSLARed', ( assert ) => {
577-
578-			var c = new Color();
579-
580-			console.level = CONSOLE_LEVEL.ERROR;
581:			c.setStyle( 'hsla(360,100%,50%,0.5)' );
582-			console.level = CONSOLE_LEVEL.DEFAULT;
583-
584-			assert.ok( c.r == 1, 'Red: ' + c.r );
585-			assert.ok( c.g === 0, 'Green: ' + c.g );
586-			assert.ok( c.b === 0, 'Blue: ' + c.b );
587-
588-		} );
589-
590:		QUnit.test( 'setStyleHSLRedWithSpaces', ( assert ) => {
591-
592-			var c = new Color();
593:			c.setStyle( 'hsl(360,  100% , 50% )' );
594-			assert.ok( c.r == 1, 'Red: ' + c.r );
595-			assert.ok( c.g === 0, 'Green: ' + c.g );
596-			assert.ok( c.b === 0, 'Blue: ' + c.b );
597-
598-		} );
599-
600:		QUnit.test( 'setStyleHSLARedWithSpaces', ( assert ) => {
601-
602-			var c = new Color();
603-
604-			console.level = CONSOLE_LEVEL.ERROR;
605:			c.setStyle( 'hsla( 360,  100% , 50%,  0.5 )' );
606-			console.level = CONSOLE_LEVEL.DEFAULT;
607-
608-			assert.ok( c.r == 1, 'Red: ' + c.r );
609-			assert.ok( c.g === 0, 'Green: ' + c.g );
610-			assert.ok( c.b === 0, 'Blue: ' + c.b );
611-
612-		} );
613-
614:		QUnit.test( 'setStyleHexSkyBlue', ( assert ) => {
615-
616-			var c = new Color();
617:			c.setStyle( '#87CEEB' );
618-			assert.ok( c.getHex() == 0x87CEEB, 'Hex c: ' + c.getHex() );
619-
620-		} );
621-
622:		QUnit.test( 'setStyleHexSkyBlueMixed', ( assert ) => {
623-
624-			var c = new Color();
625:			c.setStyle( '#87cEeB' );
626-			assert.ok( c.getHex() == 0x87CEEB, 'Hex c: ' + c.getHex() );
627-
628-		} );
629-
630:		QUnit.test( 'setStyleHex2Olive', ( assert ) => {
631-
632-			var c = new Color();
633:			c.setStyle( '#F00' );
634-			assert.ok( c.getHex() == 0xFF0000, 'Hex c: ' + c.getHex() );
635-
636-		} );
637-
638:		QUnit.test( 'setStyleHex2OliveMixed', ( assert ) => {
639-
640-			var c = new Color();
641:			c.setStyle( '#f00' );
642-			assert.ok( c.getHex() == 0xFF0000, 'Hex c: ' + c.getHex() );
643-
644-		} );
645-
646:		QUnit.test( 'setStyleColorName', ( assert ) => {
647-
648-			var c = new Color();
649:			c.setStyle( 'powderblue' );
650-			assert.ok( c.getHex() == 0xB0E0E6, 'Hex c: ' + c.getHex() );
651-
652-		} );
653-
654-		QUnit.test( 'iterable', ( assert ) => {
655-
656-			var c = new Color( 0.5, 0.75, 1 );
657-			var array = [ ...c ];
658-			assert.strictEqual( array[ 0 ], 0.5, 'Color is iterable.' );
659-			assert.strictEqual( array[ 1 ], 0.75, 'Color is iterable.' );
660-			assert.strictEqual( array[ 2 ], 1, 'Color is iterable.' );
661-
662-		} );
663-
/* global QUnit */

import { Color } from '../../../../src/math/Color.js';
import { eps } from './Constants.tests.js';
import { CONSOLE_LEVEL } from '../../utils/console-wrapper.js';

export default QUnit.module( 'Maths', () => {

	QUnit.module( 'Color', () => {

		// INSTANCING
		QUnit.test( 'Instancing', ( assert ) => {

			// default ctor
			var c = new Color();
			assert.ok( c.r, 'Red: ' + c.r );
			assert.ok( c.g, 'Green: ' + c.g );
			assert.ok( c.b, 'Blue: ' + c.b );

			// rgb ctor
6e897f9a42 Core: Switch to this.is* = true. (#24047)
366c97f8a4 Color: Do not use prototype for r/g/b properties. (#24061)
b857c9d6bb Math: Make Euler, Quaternion and Color iterable. (#23796)
5c94e668c5 Color: Add 'colorSpace' argument for getters/setters (#23392)
c626a52659 Color: Clamp values in getHex(). (#23582)
5a1bcd9ada Color: Clean up.
05fc79cd52 WebGLRenderer: Remove inline sRGB decode. (#23129)
9f566281e0 Color: Remove gamma-related methods (#23082)
b857c9d6bb Math: Make Euler, Quaternion and Color iterable. (#23796)
1c685e6eb5 Tests: use ES modules (#23315)
9f566281e0 Color: Remove gamma-related methods (#23082)
a0cf31f34e lint the tests (#23052)
10f68afec1 Tests: Fix remaining warnings.
688c604cf1 Tests: Prevent console warnings caused purposely in Color.setStyleRGBARes() test
e9e5d0e64b Docs/Test: Remove author comments.
0cc77571f4 Color: rename setStyleName() to setColorName()
33:const color3 = new THREE.Color("rgb(255, 0, 0)");
34:const color4 = new THREE.Color("rgb(100%, 0%, 0%)");
41:const color6 = new THREE.Color("hsl(0, 100%, 50%)");
67:					<li>'rgb(250, 0,0)'</li>
68:					<li>'rgb(100%,0%,0%)'</li>
69:					<li>'hsl(0, 100%, 50%)'</li>
188:		<p>Returns the value of this color as a CSS style string. Example: `rgb(255,0,0)`.</p>
281:		"rgb(250, 0,0)",
282:		"rgb(100%, 0%, 0%)",
283:		"hsl(0, 100%, 50%)",
289:		Translucent colors such as "rgba(255, 0, 0, 0.5)" and "hsla(0, 100%, 50%, 0.5)" are also accepted,

~~~

**Assistant**

~~~
The HSL percentages and their sibling, RGB percentages, are both matched with integer-only patterns. I'll add the tests first.
~~~

#### 3. edit

~~~
{
 "path": "test/unit/src/math/Color.tests.js",
 "old": "\t\tQUnit.test( 'setStyleHexSkyBlue', ( assert ) => {",
 "new": "\t\tQUnit.test( 'setStyleHSLRedWithDecimals', ( assert ) => {\n\n\t\t\tvar c = new Color();\n\t\t\tc.setStyle( 'hsl(360,100.0%,50.0%)' );\n\t\t\tassert.ok( c.r == 1, 'Red: ' + c.r );\n\t\t\tassert.ok( c.g === 0, 'Green: ' + c.g );\n\t\t\tassert.ok( c.b === 0, 'Blue: ' + c.b );\n\n\t\t} );\n\n\t\tQUnit.test( 'setStyleHSLARedWithDecimals', ( assert ) => {\n\n\t\t\tvar c = new Color();\n\n\t\t\tconsole.level = CONSOLE_LEVEL.ERROR;\n\t\t\tc.setStyle( 'hsla( 360.0, 100.0% , 50.0%, 0.5 )' );\n\t\t\tconsole.level = CONSOLE_LEVEL.DEFAULT;\n\n\t\t\tassert.ok( c.r == 1, 'Red: ' + c.r );\n\t\t\tassert.ok( c.g === 0, 'Green: ' + c.g );\n\t\t\tassert.ok( c.b === 0, 'Blue: ' + c.b );\n\n\t\t} );\n\n\t\tQUnit.test( 'setStyleHSLWithDecimals', ( assert ) => {\n\n\t\t\tvar hsl = { h: 0, s: 0, l: 0 };\n\n\t\t\tnew Color( 'hsl(209, 95.0%, 90.1%)' ).getHSL( hsl );\n\t\t\tassert.ok( Math.abs( hsl.h - 209 / 360 ) <= eps, 'hue: ' + hsl.h );\n\t\t\tassert.ok( Math.abs( hsl.s - 0.95 ) <= eps, 'saturation: ' + hsl.s );\n\t\t\tassert.ok( Math.abs( hsl.l - 0.901 ) <= eps, 'lightness: ' + hsl.l );\n\n\t\t\t// no leading digit\n\t\t\tnew Color( 'hsl(180,50.5%,.5%)' ).getHSL( hsl );\n\t\t\tassert.ok( Math.abs( hsl.h - 0.5 ) <= eps, 'hue: ' + hsl.h );\n\t\t\tassert.ok( Math.abs( hsl.s - 0.505 ) <= eps, 'saturation: ' + hsl.s );\n\t\t\tassert.ok( Math.abs( hsl.l - 0.005 ) <= eps, 'lightness: ' + hsl.l );\n\n\t\t} );\n\n\t\tQUnit.test( 'setStyleRGBPercentWithDecimals', ( assert ) => {\n\n\t\t\tvar c = new Color();\n\t\t\tc.setStyle( 'rgb(100.0%,50.5%,.5%)' );\n\t\t\tassert.ok( c.r == 1, 'Red: ' + c.r );\n\t\t\tassert.ok( Math.abs( c.g - 0.505 ) <= eps, 'Green: ' + c.g );\n\t\t\tassert.ok( Math.abs( c.b - 0.005 ) <= eps, 'Blue: ' + c.b );\n\n\t\t\t// clamped like integer percentages\n\t\t\tc.setStyle( 'rgb(100.5%,0%,0%)' );\n\t\t\tassert.ok( c.r == 1, 'Red: ' + c.r );\n\n\t\t} );\n\n\t\tQUnit.test( 'setStyleRGBAPercentWithDecimals', ( assert ) => {\n\n\t\t\tvar c = new Color();\n\n\t\t\tconsole.level = CONSOLE_LEVEL.ERROR;\n\t\t\tc.setStyle( 'rgba( 100.0% ,50.5%  ,  10.0%, 0.5 )' );\n\t\t\tconsole.level = CONSOLE_LEVEL.DEFAULT;\n\n\t\t\tassert.ok( c.r == 1, 'Red: ' + c.r );\n\t\t\tassert.ok( Math.abs( c.g - 0.505 ) <= eps, 'Green: ' + c.g );\n\t\t\tassert.ok( Math.abs( c.b - 0.1 ) <= eps, 'Blue: ' + c.b );\n\n\t\t} );\n\n\t\tQUnit.test( 'setStyleHexSkyBlue', ( assert ) => {"
}
~~~

**Result 3**

~~~
Edited test/unit/src/math/Color.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. bash

~~~
{
 "command": "cd /testbed; cat test/package.json; grep -n \"eps\" test/unit/src/math/Constants.tests.js; npm run test-unit 2>&1 | grep -v \"^ok\" | tail -80; git status --short",
 "timeout_s": 300
}
~~~

**Result 4**

~~~
exit code 0, 2.8s
{
  "name": "test-deps-intaller",
  "private": true,
  "version": "1.0.0",
  "description": "This package hiding test dependincies from main repo because puppeteer is pretty big.",
  "license": "MIT",
  "type": "module",
  "scripts": {
    "unit": "qunit -r tap -f !-webonly unit/three.source.unit.js"
  },
  "devDependencies": {
    "tap": "^1.0.0",
    "jimp": "^0.16.1",
    "pixelmatch": "^5.3.0",
    "puppeteer": "^15.2.0",
    "qunit": "^2.19.1",
    "serve-handler": "^6.1.3"
  },
  "dependencies": {
    "three": "file:.."
  }
}
26:export const eps = 0.0001;
  stack: |
        at Object.<anonymous> (file:///testbed/test/unit/src/textures/Texture.tests.js:26:11)
  ...
not ok 1611 # TODO Textures > Texture > clone
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual  : false
  expected: true
  stack: |
        at Object.<anonymous> (file:///testbed/test/unit/src/textures/Texture.tests.js:32:11)
  ...
not ok 1612 # TODO Textures > Texture > copy
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual  : false
  expected: true
  stack: |
        at Object.<anonymous> (file:///testbed/test/unit/src/textures/Texture.tests.js:38:11)
  ...
not ok 1613 # TODO Textures > Texture > toJSON
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual  : false
  expected: true
  stack: |
        at Object.<anonymous> (file:///testbed/test/unit/src/textures/Texture.tests.js:44:11)
  ...
not ok 1614 # TODO Textures > Texture > dispose
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual  : false
  expected: true
  stack: |
        at Object.<anonymous> (file:///testbed/test/unit/src/textures/Texture.tests.js:50:11)
  ...
not ok 1615 # TODO Textures > Texture > transformUv
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual  : false
  expected: true
  stack: |
        at Object.<anonymous> (file:///testbed/test/unit/src/textures/Texture.tests.js:56:11)
  ...
not ok 1616 # TODO Textures > VideoTexture > Extending
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual  : false
  expected: true
  stack: |
        at Object.<anonymous> (file:///testbed/test/unit/src/textures/VideoTexture.tests.js:12:11)
  ...
not ok 1617 # TODO Textures > VideoTexture > Instancing
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual  : false
  expected: true
  stack: |
        at Object.<anonymous> (file:///testbed/test/unit/src/textures/VideoTexture.tests.js:19:11)
  ...
not ok 1618 # TODO Textures > VideoTexture > isVideoTexture
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual  : false
  expected: true
  stack: |
        at Object.<anonymous> (file:///testbed/test/unit/src/textures/VideoTexture.tests.js:26:11)
  ...
1..1618
# pass 716
# skip 0
# todo 897
# fail 5
 M package.json
 M test/package-lock.json
 M test/package.json
 M test/unit/src/math/Color.tests.js

~~~

**Assistant**

~~~
The five new tests fail, and nothing else does. Now the fix.
~~~

#### 5. edit

~~~
{
 "path": "src/math/Color.js",
 "old": "\t\t\t\t\tif ( color = /^\\s*(\\d+)\\%\\s*,\\s*(\\d+)\\%\\s*,\\s*(\\d+)\\%\\s*(?:,\\s*(\\d*\\.?\\d+)\\s*)?$/.exec( components ) ) {\n\n\t\t\t\t\t\t// rgb(100%,0%,0%) rgba(100%,0%,0%,0.5)\n\t\t\t\t\t\tthis.r = Math.min( 100, parseInt( color[ 1 ], 10 ) ) / 100;\n\t\t\t\t\t\tthis.g = Math.min( 100, parseInt( color[ 2 ], 10 ) ) / 100;\n\t\t\t\t\t\tthis.b = Math.min( 100, parseInt( color[ 3 ], 10 ) ) / 100;",
 "new": "\t\t\t\t\tif ( color = /^\\s*(\\d*\\.?\\d+)\\%\\s*,\\s*(\\d*\\.?\\d+)\\%\\s*,\\s*(\\d*\\.?\\d+)\\%\\s*(?:,\\s*(\\d*\\.?\\d+)\\s*)?$/.exec( components ) ) {\n\n\t\t\t\t\t\t// rgb(100%,0%,0%) rgba(100%,0%,0%,0.5) rgb(100.0%,50.5%,0%)\n\t\t\t\t\t\tthis.r = Math.min( 100, parseFloat( color[ 1 ] ) ) / 100;\n\t\t\t\t\t\tthis.g = Math.min( 100, parseFloat( color[ 2 ] ) ) / 100;\n\t\t\t\t\t\tthis.b = Math.min( 100, parseFloat( color[ 3 ] ) ) / 100;"
}
~~~

**Result 5**

~~~
Edited src/math/Color.js (1 replacement(s)).
~~~

#### 6. edit

~~~
{
 "path": "src/math/Color.js",
 "old": "\t\t\t\t\tif ( color = /^\\s*(\\d*\\.?\\d+)\\s*,\\s*(\\d+)\\%\\s*,\\s*(\\d+)\\%\\s*(?:,\\s*(\\d*\\.?\\d+)\\s*)?$/.exec( components ) ) {\n\n\t\t\t\t\t\t// hsl(120,50%,50%) hsla(120,50%,50%,0.5)\n\t\t\t\t\t\tconst h = parseFloat( color[ 1 ] ) / 360;\n\t\t\t\t\t\tconst s = parseInt( color[ 2 ], 10 ) / 100;\n\t\t\t\t\t\tconst l = parseInt( color[ 3 ], 10 ) / 100;",
 "new": "\t\t\t\t\tif ( color = /^\\s*(\\d*\\.?\\d+)\\s*,\\s*(\\d*\\.?\\d+)\\%\\s*,\\s*(\\d*\\.?\\d+)\\%\\s*(?:,\\s*(\\d*\\.?\\d+)\\s*)?$/.exec( components ) ) {\n\n\t\t\t\t\t\t// hsl(120,50%,50%) hsla(120,50%,50%,0.5) hsl(120,50.5%,50.0%)\n\t\t\t\t\t\tconst h = parseFloat( color[ 1 ] ) / 360;\n\t\t\t\t\t\tconst s = parseFloat( color[ 2 ] ) / 100;\n\t\t\t\t\t\tconst l = parseFloat( color[ 3 ] ) / 100;"
}
~~~

**Result 6**

~~~
Edited src/math/Color.js (1 replacement(s)).
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; npm run test-unit 2>&1 | grep -E \"^# |setStyle|Unknown color\"; git diff src; npx eslint src/math/Color.js | tail",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 0, 5.2s
ok 883 Maths > Color > setStyle
ok 911 Maths > Color > setStyleRGBRed
ok 912 Maths > Color > setStyleRGBARed
ok 913 Maths > Color > setStyleRGBRedWithSpaces
ok 914 Maths > Color > setStyleRGBARedWithSpaces
ok 915 Maths > Color > setStyleRGBPercent
ok 916 Maths > Color > setStyleRGBAPercent
ok 917 Maths > Color > setStyleRGBPercentWithSpaces
ok 918 Maths > Color > setStyleRGBAPercentWithSpaces
ok 919 Maths > Color > setStyleHSLRed
ok 920 Maths > Color > setStyleHSLARed
ok 921 Maths > Color > setStyleHSLRedWithSpaces
ok 922 Maths > Color > setStyleHSLARedWithSpaces
ok 923 Maths > Color > setStyleHSLRedWithDecimals
ok 924 Maths > Color > setStyleHSLARedWithDecimals
ok 925 Maths > Color > setStyleHSLWithDecimals
ok 926 Maths > Color > setStyleRGBPercentWithDecimals
ok 927 Maths > Color > setStyleRGBAPercentWithDecimals
ok 928 Maths > Color > setStyleHexSkyBlue
ok 929 Maths > Color > setStyleHexSkyBlueMixed
ok 930 Maths > Color > setStyleHex2Olive
ok 931 Maths > Color > setStyleHex2OliveMixed
ok 932 Maths > Color > setStyleColorName
# pass 721
# skip 0
# todo 897
# fail 0
diff --git a/src/math/Color.js b/src/math/Color.js
index e2c45f974f..257d9267ba 100644
--- a/src/math/Color.js
+++ b/src/math/Color.js
@@ -202,12 +202,12 @@ class Color {

                    }

-					if ( color = /^\s*(\d+)\%\s*,\s*(\d+)\%\s*,\s*(\d+)\%\s*(?:,\s*(\d*\.?\d+)\s*)?$/.exec( components ) ) {
+					if ( color = /^\s*(\d*\.?\d+)\%\s*,\s*(\d*\.?\d+)\%\s*,\s*(\d*\.?\d+)\%\s*(?:,\s*(\d*\.?\d+)\s*)?$/.exec( components ) ) {

-						// rgb(100%,0%,0%) rgba(100%,0%,0%,0.5)
-						this.r = Math.min( 100, parseInt( color[ 1 ], 10 ) ) / 100;
-						this.g = Math.min( 100, parseInt( color[ 2 ], 10 ) ) / 100;
-						this.b = Math.min( 100, parseInt( color[ 3 ], 10 ) ) / 100;
+						// rgb(100%,0%,0%) rgba(100%,0%,0%,0.5) rgb(100.0%,50.5%,0%)
+						this.r = Math.min( 100, parseFloat( color[ 1 ] ) ) / 100;
+						this.g = Math.min( 100, parseFloat( color[ 2 ] ) ) / 100;
+						this.b = Math.min( 100, parseFloat( color[ 3 ] ) ) / 100;

                        ColorManagement.toWorkingColorSpace( this, colorSpace );

@@ -222,12 +222,12 @@ class Color {
                case 'hsl':
                case 'hsla':

-					if ( color = /^\s*(\d*\.?\d+)\s*,\s*(\d+)\%\s*,\s*(\d+)\%\s*(?:,\s*(\d*\.?\d+)\s*)?$/.exec( components ) ) {
+					if ( color = /^\s*(\d*\.?\d+)\s*,\s*(\d*\.?\d+)\%\s*,\s*(\d*\.?\d+)\%\s*(?:,\s*(\d*\.?\d+)\s*)?$/.exec( components ) ) {

-						// hsl(120,50%,50%) hsla(120,50%,50%,0.5)
+						// hsl(120,50%,50%) hsla(120,50%,50%,0.5) hsl(120,50.5%,50.0%)
                        const h = parseFloat( color[ 1 ] ) / 360;
-						const s = parseInt( color[ 2 ], 10 ) / 100;
-						const l = parseInt( color[ 3 ], 10 ) / 100;
+						const s = parseFloat( color[ 2 ] ) / 100;
+						const l = parseFloat( color[ 3 ] ) / 100;

                        handleAlpha( color[ 4 ] );

Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme

~~~

**Assistant**

~~~
`new THREE.Color('hsl(209, 95.0%, 90.1%)')` now parses correctly instead of logging `Unknown color`. The full unit test suite passes, including the new cases.

**The fix:** in `Color.setStyle()` (`src/math/Color.js`), saturation and lightness were matched as whole numbers only and read with `parseInt`. They now accept decimals the same way hue already did (`95.0%`, `90.1%`, `.5%`), and the fraction is kept.

**Also changed:** percentage `rgb()`/`rgba()` colors such as `rgb(100.0%, 50.5%, 0%)` had the same bug, so I fixed them too. Values above 100% are still clamped.

**Unchanged:** non-percentage `rgb()` values still have to be whole numbers, so `rgb(127.5, 0, 0)` is still rejected. The issue is only about percentages.

**Tests:** I added five tests to `test/unit/src/math/Color.tests.js`, covering the issue's example, `hsl`/`hsla`, `rgb`/`rgba`, values with no leading digit and clamping. All five failed before the fix.

I didn't rebuild the files in `build/`, since they are updated in separate "Updated builds" commits. Anything importing from there will get the fix after the next build.
~~~

Session completed.
