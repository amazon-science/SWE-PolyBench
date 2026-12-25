# mrdoob__three.js-20991

Local evaluation result: resolved.

Submitted patch SHA-256: `adb581ce714131b204bf5a718332e36bbdf7247124004b351245623cf082115b`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -n '"scripts"' -A40 package.json; grep -rn "setFromRotationMatrix\|setFromMatrix3\|setFromMatrix4\|isMatrix3" --include=*.js --include=*.ts --include=*.html src test/unit docs/api/en docs/api/zh 2>/dev/null | grep -v "^test/unit/.*build"
~~~

#### 2. bash

~~~
cat src/math/Matrix3.js src/math/Euler.js; grep -n "setFromRotationMatrix" -B3 -A65 src/math/Quaternion.js; ls src/math test/unit test/unit/src/math; ls src/math/*.d.ts
~~~

#### 3. bash

~~~
cat src/math/Matrix4.js; cat test/unit/src/math/Matrix3.tests.js; sed -n 1,60p test/unit/src/math/Matrix4.tests.js
~~~

**Result 1**

~~~
exit code 0, 2.0s
4ccb9d223 Merge pull request #20989 from Mugen87/dev2
418b2f04e Docs: Clean up.
5c9eb6a74 Docs: Clean up ObjectLoader page.
 M package-lock.json
 M package.json
 M test/package-lock.json
 M test/package.json
61:  "scripts": {
62-    "start": "npm run dev",
63-    "test": "npm run test-lint && npm run test-unit",
64-    "build": "rollup -c utils/build/rollup.config.js",
65-    "dev": "concurrently --names \"ROLLUP,HTTP\" -c \"bgBlue.bold,bgGreen.bold\" \"rollup -c utils/build/rollup.config.js -w -m inline\" \"servez -p 8080\"",
66-    "lint-fix": "eslint src --ext js --ext ts --fix && eslint examples/js examples/jsm --ext js --ext ts --ignore-pattern libs --fix",
67-    "lint-docs": "eslint docs --ext html",
68-    "lint-examples": "eslint examples/js examples/jsm --ext js --ext ts --ignore-pattern libs && tsc -p utils/build/tsconfig-examples.lint.json",
69-    "test-lint": "eslint src --ext js --ext ts && tsc -p utils/build/tsconfig.lint.json",
70-    "test-unit": "npm run unit --prefix test",
71-    "test-unit-examples": "npm run unit-examples --prefix test",
72-    "test-e2e": "node test/e2e/puppeteer.js",
73-    "test-e2e-cov": "node test/e2e/check-coverage.js",
74-    "make-screenshot": "node test/e2e/puppeteer.js --make",
75-    "lint": "echo noop"
76-  },
77-  "keywords": [
78-    "three",
79-    "three.js",
80-    "javascript",
81-    "3d",
82-    "virtual-reality",
83-    "augmented-reality",
84-    "webgl",
85-    "webgl2",
86-    "webaudio",
87-    "webxr",
88-    "canvas",
89-    "svg",
90-    "html5"
91-  ],
92-  "author": "mrdoob",
93-  "license": "MIT",
94-  "bugs": {
95-    "url": "https://github.com/mrdoob/three.js/issues"
96-  },
97-  "homepage": "https://threejs.org/",
98-  "devDependencies": {
99-    "@babel/core": "^7.12.10",
100-    "@babel/plugin-proposal-class-properties": "^7.12.1",
101-    "@babel/preset-env": "^7.12.11",
src/materials/ShaderMaterial.js:167:		} else if ( value && value.isMatrix3 ) {
src/renderers/shaders/UniformsUtils.js:18:				property.isMatrix3 || property.isMatrix4 ||
src/core/Object3D.js:160:		this.quaternion.setFromRotationMatrix( m );
src/core/Object3D.js:290:		this.quaternion.setFromRotationMatrix( _m1 );
src/core/Object3D.js:295:			_q1.setFromRotationMatrix( _m1 );
src/Three.Legacy.js:881:		console.error( 'THREE.Vector3: .setEulerFromRotationMatrix() has been removed. Use Euler.setFromRotationMatrix() instead.' );
src/math/Matrix4.js:747:		quaternion.setFromRotationMatrix( _m1 );
src/math/Matrix3.js:5:		Object.defineProperty( this, 'isMatrix3', { value: true } );
src/math/Matrix3.js:70:		xAxis.setFromMatrix3Column( this, 0 );
src/math/Matrix3.js:71:		yAxis.setFromMatrix3Column( this, 1 );
src/math/Matrix3.js:72:		zAxis.setFromMatrix3Column( this, 2 );
src/math/Matrix3.js:78:	setFromMatrix4( m ) {
src/math/Matrix3.js:209:		return this.setFromMatrix4( matrix4 ).copy( this ).invert().transpose();
src/math/Matrix3.d.ts:83:	setFromMatrix4( m: Matrix4 ): Matrix3;
src/math/Vector3.d.ts:262:	setFromMatrix3Column( matrix: Matrix3, index: number ): this;
src/math/Vector3.js:658:	setFromMatrix3Column( m, index ) {
src/math/Quaternion.d.ts:75:	setFromRotationMatrix( m: Matrix4 ): Quaternion;
src/math/Euler.js:103:	setFromRotationMatrix( m, order, update ) {
src/math/Euler.js:228:				console.warn( 'THREE.Euler: .setFromRotationMatrix() encountered an unknown order: ' + order );
src/math/Euler.js:244:		return this.setFromRotationMatrix( _matrix, order, update );
src/math/Quaternion.js:286:	setFromRotationMatrix( m ) {
src/math/Euler.d.ts:35:	setFromRotationMatrix( m: Matrix4, order?: string ): Euler;
test/unit/src/math/Euler.tests.js:269:				var v2 = new Euler().setFromRotationMatrix( m, v.order );
test/unit/src/math/Euler.tests.js:457:			var eViaMViaQ1 = new Euler().setFromRotationMatrix( mViaQ1, eulerOrder );
test/unit/src/math/Matrix4.tests.js:233:				var v2 = new Euler().setFromRotationMatrix( m, v.order );
test/unit/src/math/Matrix4.tests.js:240:				var v3 = new Euler().setFromRotationMatrix( m3, v.order );
test/unit/src/math/Matrix4.tests.js:258:			var rotation = new Euler().setFromRotationMatrix( a );
test/unit/src/math/Matrix3.tests.js:75:		QUnit.test( "isMatrix3", ( assert ) => {
test/unit/src/math/Matrix3.tests.js:78:			assert.ok( a.isMatrix3 === true, "Passed!" );
test/unit/src/math/Matrix3.tests.js:81:			assert.ok( ! b.isMatrix3, "Passed!" );
test/unit/src/math/Matrix3.tests.js:150:		QUnit.test( "setFromMatrix4", ( assert ) => {
test/unit/src/math/Matrix3.tests.js:156:			b.setFromMatrix4( a );
test/unit/src/math/Matrix3.tests.js:281:				a.setFromMatrix4( m );
test/unit/src/math/Quaternion.tests.js:436:		QUnit.test( "setFromEuler/setFromRotationMatrix", ( assert ) => {
test/unit/src/math/Quaternion.tests.js:443:				var q2 = new Quaternion().setFromRotationMatrix( m );
test/unit/src/math/Quaternion.tests.js:451:		QUnit.test( "setFromRotationMatrix", ( assert ) => {
test/unit/src/math/Quaternion.tests.js:461:			a.setFromRotationMatrix( m );
test/unit/src/math/Quaternion.tests.js:471:			a.setFromRotationMatrix( m );
test/unit/src/math/Quaternion.tests.js:604:			var qFromM = new Quaternion().setFromRotationMatrix( m );
docs/api/en/core/Object3D.html:383:			Calls [page:Quaternion.setFromRotationMatrix setFromRotationMatrix]( [page:Matrix4 m])
docs/api/en/math/Euler.html:109:		<h3>[method:Euler setFromRotationMatrix]( [param:Matrix4 m], [param:String order] )</h3>
docs/api/en/math/Quaternion.html:179:		<h3>[method:Quaternion setFromRotationMatrix]( [param:Matrix4 m] )</h3>
docs/api/en/math/Matrix4.html:90:					[page:Quaternion.setFromRotationMatrix], [page:Euler.setFromRotationMatrix] or [page:.extractRotation extractRotation] can be used to extract the rotation component from a pure (unscaled) matrix.
docs/api/en/math/Matrix3.html:161:		<h3>[method:this setFromMatrix4]( [param:Matrix4 m] )</h3>
docs/api/en/math/Vector3.html:363:		<h3>[method:this setFromMatrix3Column]( [param:Matrix3 matrix], [param:Integer index] )</h3>
docs/api/zh/core/Object3D.html:353:		调用[page:.quaternion]中的[page:Quaternion.setFromRotationMatrix setFromRotationMatrix]( [page:Matrix4 m])。
docs/api/zh/math/Euler.html:104:		<h3>[method:Euler setFromRotationMatrix]( [param:Matrix4 m], [param:String order])</h3>
docs/api/zh/math/Quaternion.html:175:		<h3>[method:Quaternion setFromRotationMatrix]( [param:Matrix4 m] )</h3>
docs/api/zh/math/Matrix4.html:84:					[page:Quaternion.setFromRotationMatrix], [page:Euler.setFromRotationMatrix] or [page:.extractRotation extractRotation] can be used to extract the rotation component.
docs/api/zh/math/Matrix3.html:155:		<h3>[method:this setFromMatrix4]( [param:Matrix4 m] )</h3>
docs/api/zh/math/Vector3.html:362:		<h3>[method:this setFromMatrix3Column]( [param:Matrix3 matrix], [param:Integer index] )</h3>

~~~

**Result 2**

~~~
exit code 0, 0.2s
class Matrix3 {

	constructor() {

		Object.defineProperty( this, 'isMatrix3', { value: true } );

		this.elements = [

			1, 0, 0,
			0, 1, 0,
			0, 0, 1

		];

		if ( arguments.length > 0 ) {

			console.error( 'THREE.Matrix3: the constructor no longer reads arguments. use .set() instead.' );

		}

	}

	set( n11, n12, n13, n21, n22, n23, n31, n32, n33 ) {

		const te = this.elements;

		te[ 0 ] = n11; te[ 1 ] = n21; te[ 2 ] = n31;
		te[ 3 ] = n12; te[ 4 ] = n22; te[ 5 ] = n32;
		te[ 6 ] = n13; te[ 7 ] = n23; te[ 8 ] = n33;

		return this;

	}

	identity() {

		this.set(

			1, 0, 0,
			0, 1, 0,
			0, 0, 1

		);

		return this;

	}

	clone() {

		return new this.constructor().fromArray( this.elements );

	}

	copy( m ) {

		const te = this.elements;
		const me = m.elements;

		te[ 0 ] = me[ 0 ]; te[ 1 ] = me[ 1 ]; te[ 2 ] = me[ 2 ];
		te[ 3 ] = me[ 3 ]; te[ 4 ] = me[ 4 ]; te[ 5 ] = me[ 5 ];
		te[ 6 ] = me[ 6 ]; te[ 7 ] = me[ 7 ]; te[ 8 ] = me[ 8 ];

		return this;

	}

	extractBasis( xAxis, yAxis, zAxis ) {

		xAxis.setFromMatrix3Column( this, 0 );
		yAxis.setFromMatrix3Column( this, 1 );
		zAxis.setFromMatrix3Column( this, 2 );

		return this;

	}

	setFromMatrix4( m ) {

		const me = m.elements;

		this.set(

			me[ 0 ], me[ 4 ], me[ 8 ],
			me[ 1 ], me[ 5 ], me[ 9 ],
			me[ 2 ], me[ 6 ], me[ 10 ]

		);

		return this;

	}

	multiply( m ) {

		return this.multiplyMatrices( this, m );

	}

	premultiply( m ) {

		return this.multiplyMatrices( m, this );

	}

	multiplyMatrices( a, b ) {

		const ae = a.elements;
		const be = b.elements;
		const te = this.elements;

		const a11 = ae[ 0 ], a12 = ae[ 3 ], a13 = ae[ 6 ];
		const a21 = ae[ 1 ], a22 = ae[ 4 ], a23 = ae[ 7 ];
		const a31 = ae[ 2 ], a32 = ae[ 5 ], a33 = ae[ 8 ];

		const b11 = be[ 0 ], b12 = be[ 3 ], b13 = be[ 6 ];
		const b21 = be[ 1 ], b22 = be[ 4 ], b23 = be[ 7 ];
		const b31 = be[ 2 ], b32 = be[ 5 ], b33 = be[ 8 ];

		te[ 0 ] = a11 * b11 + a12 * b21 + a13 * b31;
		te[ 3 ] = a11 * b12 + a12 * b22 + a13 * b32;
		te[ 6 ] = a11 * b13 + a12 * b23 + a13 * b33;

		te[ 1 ] = a21 * b11 + a22 * b21 + a23 * b31;
		te[ 4 ] = a21 * b12 + a22 * b22 + a23 * b32;
		te[ 7 ] = a21 * b13 + a22 * b23 + a23 * b33;

		te[ 2 ] = a31 * b11 + a32 * b21 + a33 * b31;
		te[ 5 ] = a31 * b12 + a32 * b22 + a33 * b32;
		te[ 8 ] = a31 * b13 + a32 * b23 + a33 * b33;

		return this;

	}

	multiplyScalar( s ) {

		const te = this.elements;

		te[ 0 ] *= s; te[ 3 ] *= s; te[ 6 ] *= s;
		te[ 1 ] *= s; te[ 4 ] *= s; te[ 7 ] *= s;
		te[ 2 ] *= s; te[ 5 ] *= s; te[ 8 ] *= s;

		return this;

	}

	determinant() {

		const te = this.elements;

		const a = te[ 0 ], b = te[ 1 ], c = te[ 2 ],
			d = te[ 3 ], e = te[ 4 ], f = te[ 5 ],
			g = te[ 6 ], h = te[ 7 ], i = te[ 8 ];

		return a * e * i - a * f * h - b * d * i + b * f * g + c * d * h - c * e * g;

	}

	invert() {

		const te = this.elements,

			n11 = te[ 0 ], n21 = te[ 1 ], n31 = te[ 2 ],
			n12 = te[ 3 ], n22 = te[ 4 ], n32 = te[ 5 ],
			n13 = te[ 6 ], n23 = te[ 7 ], n33 = te[ 8 ],

			t11 = n33 * n22 - n32 * n23,
			t12 = n32 * n13 - n33 * n12,
			t13 = n23 * n12 - n22 * n13,

			det = n11 * t11 + n21 * t12 + n31 * t13;

		if ( det === 0 ) return this.set( 0, 0, 0, 0, 0, 0, 0, 0, 0 );

		const detInv = 1 / det;

		te[ 0 ] = t11 * detInv;
		te[ 1 ] = ( n31 * n23 - n33 * n21 ) * detInv;
		te[ 2 ] = ( n32 * n21 - n31 * n22 ) * detInv;

		te[ 3 ] = t12 * detInv;
		te[ 4 ] = ( n33 * n11 - n31 * n13 ) * detInv;
		te[ 5 ] = ( n31 * n12 - n32 * n11 ) * detInv;

		te[ 6 ] = t13 * detInv;
		te[ 7 ] = ( n21 * n13 - n23 * n11 ) * detInv;
		te[ 8 ] = ( n22 * n11 - n21 * n12 ) * detInv;

		return this;

	}

	transpose() {

		let tmp;
		const m = this.elements;

		tmp = m[ 1 ]; m[ 1 ] = m[ 3 ]; m[ 3 ] = tmp;
		tmp = m[ 2 ]; m[ 2 ] = m[ 6 ]; m[ 6 ] = tmp;
		tmp = m[ 5 ]; m[ 5 ] = m[ 7 ]; m[ 7 ] = tmp;

		return this;

	}

	getNormalMatrix( matrix4 ) {

		return this.setFromMatrix4( matrix4 ).copy( this ).invert().transpose();

	}

	transposeIntoArray( r ) {

		const m = this.elements;

		r[ 0 ] = m[ 0 ];
		r[ 1 ] = m[ 3 ];
		r[ 2 ] = m[ 6 ];
		r[ 3 ] = m[ 1 ];
		r[ 4 ] = m[ 4 ];
		r[ 5 ] = m[ 7 ];
		r[ 6 ] = m[ 2 ];
		r[ 7 ] = m[ 5 ];
		r[ 8 ] = m[ 8 ];

		return this;

	}

	setUvTransform( tx, ty, sx, sy, rotation, cx, cy ) {

		const c = Math.cos( rotation );
		const s = Math.sin( rotation );

		this.set(
			sx * c, sx * s, - sx * ( c * cx + s * cy ) + cx + tx,
			- sy * s, sy * c, - sy * ( - s * cx + c * cy ) + cy + ty,
			0, 0, 1
		);

		return this;

	}

	scale( sx, sy ) {

		const te = this.elements;

		te[ 0 ] *= sx; te[ 3 ] *= sx; te[ 6 ] *= sx;
		te[ 1 ] *= sy; te[ 4 ] *= sy; te[ 7 ] *= sy;

		return this;

	}

	rotate( theta ) {

		const c = Math.cos( theta );
		const s = Math.sin( theta );

		const te = this.elements;

		const a11 = te[ 0 ], a12 = te[ 3 ], a13 = te[ 6 ];
		const a21 = te[ 1 ], a22 = te[ 4 ], a23 = te[ 7 ];

		te[ 0 ] = c * a11 + s * a21;
		te[ 3 ] = c * a12 + s * a22;
		te[ 6 ] = c * a13 + s * a23;

		te[ 1 ] = - s * a11 + c * a21;
		te[ 4 ] = - s * a12 + c * a22;
		te[ 7 ] = - s * a13 + c * a23;

		return this;

	}

	translate( tx, ty ) {

		const te = this.elements;

		te[ 0 ] += tx * te[ 2 ]; te[ 3 ] += tx * te[ 5 ]; te[ 6 ] += tx * te[ 8 ];
		te[ 1 ] += ty * te[ 2 ]; te[ 4 ] += ty * te[ 5 ]; te[ 7 ] += ty * te[ 8 ];

		return this;

	}

	equals( matrix ) {

		const te = this.elements;
		const me = matrix.elements;

		for ( let i = 0; i < 9; i ++ ) {

			if ( te[ i ] !== me[ i ] ) return false;

		}

		return true;

	}

	fromArray( array, offset = 0 ) {

		for ( let i = 0; i < 9; i ++ ) {

			this.elements[ i ] = array[ i + offset ];

		}

		return this;

	}

	toArray( array = [], offset = 0 ) {

		const te = this.elements;

		array[ offset ] = te[ 0 ];
		array[ offset + 1 ] = te[ 1 ];
		array[ offset + 2 ] = te[ 2 ];

		array[ offset + 3 ] = te[ 3 ];
		array[ offset + 4 ] = te[ 4 ];
		array[ offset + 5 ] = te[ 5 ];

		array[ offset + 6 ] = te[ 6 ];
		array[ offset + 7 ] = te[ 7 ];
		array[ offset + 8 ] = te[ 8 ];

		return array;

	}

}

export { Matrix3 };
import { Quaternion } from './Quaternion.js';
import { Vector3 } from './Vector3.js';
import { Matrix4 } from './Matrix4.js';
import { MathUtils } from './MathUtils.js';

class Euler {

	constructor( x = 0, y = 0, z = 0, order = Euler.DefaultOrder ) {

		Object.defineProperty( this, 'isEuler', { value: true } );

		this._x = x;
		this._y = y;
		this._z = z;
		this._order = order;

	}

	get x() {

		return this._x;

	}

	set x( value ) {

		this._x = value;
		this._onChangeCallback();

	}

	get y() {

		return this._y;

	}

	set y( value ) {

		this._y = value;
		this._onChangeCallback();

	}

	get z() {

		return this._z;

	}

	set z( value ) {

		this._z = value;
		this._onChangeCallback();

	}

	get order() {

		return this._order;

	}

	set order( value ) {

		this._order = value;
		this._onChangeCallback();

	}

	set( x, y, z, order ) {

		this._x = x;
		this._y = y;
		this._z = z;
		this._order = order || this._order;

		this._onChangeCallback();

		return this;

	}

	clone() {

		return new this.constructor( this._x, this._y, this._z, this._order );

	}

	copy( euler ) {

		this._x = euler._x;
		this._y = euler._y;
		this._z = euler._z;
		this._order = euler._order;

		this._onChangeCallback();

		return this;

	}

	setFromRotationMatrix( m, order, update ) {

		const clamp = MathUtils.clamp;

		// assumes the upper 3x3 of m is a pure rotation matrix (i.e, unscaled)

		const te = m.elements;
		const m11 = te[ 0 ], m12 = te[ 4 ], m13 = te[ 8 ];
		const m21 = te[ 1 ], m22 = te[ 5 ], m23 = te[ 9 ];
		const m31 = te[ 2 ], m32 = te[ 6 ], m33 = te[ 10 ];

		order = order || this._order;

		switch ( order ) {

			case 'XYZ':

				this._y = Math.asin( clamp( m13, - 1, 1 ) );

				if ( Math.abs( m13 ) < 0.9999999 ) {

					this._x = Math.atan2( - m23, m33 );
					this._z = Math.atan2( - m12, m11 );

				} else {

					this._x = Math.atan2( m32, m22 );
					this._z = 0;

				}

				break;

			case 'YXZ':

				this._x = Math.asin( - clamp( m23, - 1, 1 ) );

				if ( Math.abs( m23 ) < 0.9999999 ) {

					this._y = Math.atan2( m13, m33 );
					this._z = Math.atan2( m21, m22 );

				} else {

					this._y = Math.atan2( - m31, m11 );
					this._z = 0;

				}

				break;

			case 'ZXY':

				this._x = Math.asin( clamp( m32, - 1, 1 ) );

				if ( Math.abs( m32 ) < 0.9999999 ) {

					this._y = Math.atan2( - m31, m33 );
					this._z = Math.atan2( - m12, m22 );

				} else {

					this._y = 0;
					this._z = Math.atan2( m21, m11 );

				}

				break;

			case 'ZYX':

				this._y = Math.asin( - clamp( m31, - 1, 1 ) );

				if ( Math.abs( m31 ) < 0.9999999 ) {

					this._x = Math.atan2( m32, m33 );
					this._z = Math.atan2( m21, m11 );

				} else {

					this._x = 0;
					this._z = Math.atan2( - m12, m22 );

				}

				break;

			case 'YZX':

				this._z = Math.asin( clamp( m21, - 1, 1 ) );

				if ( Math.abs( m21 ) < 0.9999999 ) {

					this._x = Math.atan2( - m23, m22 );
					this._y = Math.atan2( - m31, m11 );

				} else {

					this._x = 0;
					this._y = Math.atan2( m13, m33 );

				}

				break;

			case 'XZY':

				this._z = Math.asin( - clamp( m12, - 1, 1 ) );

				if ( Math.abs( m12 ) < 0.9999999 ) {

					this._x = Math.atan2( m32, m22 );
					this._y = Math.atan2( m13, m11 );

				} else {

					this._x = Math.atan2( - m23, m33 );
					this._y = 0;

				}

				break;

			default:

				console.warn( 'THREE.Euler: .setFromRotationMatrix() encountered an unknown order: ' + order );

		}

		this._order = order;

		if ( update !== false ) this._onChangeCallback();

		return this;

	}

	setFromQuaternion( q, order, update ) {

		_matrix.makeRotationFromQuaternion( q );

		return this.setFromRotationMatrix( _matrix, order, update );

	}

	setFromVector3( v, order ) {

		return this.set( v.x, v.y, v.z, order || this._order );

	}

	reorder( newOrder ) {

		// WARNING: this discards revolution information -bhouston

		_quaternion.setFromEuler( this );

		return this.setFromQuaternion( _quaternion, newOrder );

	}

	equals( euler ) {

		return ( euler._x === this._x ) && ( euler._y === this._y ) && ( euler._z === this._z ) && ( euler._order === this._order );

	}

	fromArray( array ) {

		this._x = array[ 0 ];
		this._y = array[ 1 ];
		this._z = array[ 2 ];
		if ( array[ 3 ] !== undefined ) this._order = array[ 3 ];

		this._onChangeCallback();

		return this;

	}

	toArray( array = [], offset = 0 ) {

		array[ offset ] = this._x;
		array[ offset + 1 ] = this._y;
		array[ offset + 2 ] = this._z;
		array[ offset + 3 ] = this._order;

		return array;

	}

	toVector3( optionalResult ) {

		if ( optionalResult ) {

			return optionalResult.set( this._x, this._y, this._z );

		} else {

			return new Vector3( this._x, this._y, this._z );

		}

	}

	_onChange( callback ) {

		this._onChangeCallback = callback;

		return this;

	}

	_onChangeCallback() {}

}

Euler.DefaultOrder = 'XYZ';
Euler.RotationOrders = [ 'XYZ', 'YZX', 'ZXY', 'XZY', 'YXZ', 'ZYX' ];

const _matrix = /*@__PURE__*/ new Matrix4();
const _quaternion = /*@__PURE__*/ new Quaternion();


export { Euler };
283-
284-	}
285-
286:	setFromRotationMatrix( m ) {
287-
288-		// http://www.euclideanspace.com/maths/geometry/rotations/conversions/matrixToQuaternion/index.htm
289-
290-		// assumes the upper 3x3 of m is a pure rotation matrix (i.e, unscaled)
291-
292-		const te = m.elements,
293-
294-			m11 = te[ 0 ], m12 = te[ 4 ], m13 = te[ 8 ],
295-			m21 = te[ 1 ], m22 = te[ 5 ], m23 = te[ 9 ],
296-			m31 = te[ 2 ], m32 = te[ 6 ], m33 = te[ 10 ],
297-
298-			trace = m11 + m22 + m33;
299-
300-		if ( trace > 0 ) {
301-
302-			const s = 0.5 / Math.sqrt( trace + 1.0 );
303-
304-			this._w = 0.25 / s;
305-			this._x = ( m32 - m23 ) * s;
306-			this._y = ( m13 - m31 ) * s;
307-			this._z = ( m21 - m12 ) * s;
308-
309-		} else if ( m11 > m22 && m11 > m33 ) {
310-
311-			const s = 2.0 * Math.sqrt( 1.0 + m11 - m22 - m33 );
312-
313-			this._w = ( m32 - m23 ) / s;
314-			this._x = 0.25 * s;
315-			this._y = ( m12 + m21 ) / s;
316-			this._z = ( m13 + m31 ) / s;
317-
318-		} else if ( m22 > m33 ) {
319-
320-			const s = 2.0 * Math.sqrt( 1.0 + m22 - m11 - m33 );
321-
322-			this._w = ( m13 - m31 ) / s;
323-			this._x = ( m12 + m21 ) / s;
324-			this._y = 0.25 * s;
325-			this._z = ( m23 + m32 ) / s;
326-
327-		} else {
328-
329-			const s = 2.0 * Math.sqrt( 1.0 + m33 - m11 - m22 );
330-
331-			this._w = ( m21 - m12 ) / s;
332-			this._x = ( m13 + m31 ) / s;
333-			this._y = ( m23 + m32 ) / s;
334-			this._z = 0.25 * s;
335-
336-		}
337-
338-		this._onChangeCallback();
339-
340-		return this;
341-
342-	}
343-
344-	setFromUnitVectors( vFrom, vTo ) {
345-
346-		// assumes direction vectors vFrom and vTo are normalized
347-
348-		const EPS = 0.000001;
349-
350-		let r = vFrom.dot( vTo ) + 1;
351-
src/math:
Box2.d.ts
Box2.js
Box3.d.ts
Box3.js
Color.d.ts
Color.js
Cylindrical.d.ts
Cylindrical.js
Euler.d.ts
Euler.js
Frustum.d.ts
Frustum.js
Interpolant.d.ts
Interpolant.js
Line3.d.ts
Line3.js
MathUtils.d.ts
MathUtils.js
Matrix3.d.ts
Matrix3.js
Matrix4.d.ts
Matrix4.js
Plane.d.ts
Plane.js
Quaternion.d.ts
Quaternion.js
Ray.d.ts
Ray.js
Sphere.d.ts
Sphere.js
Spherical.d.ts
Spherical.js
SphericalHarmonics3.d.ts
SphericalHarmonics3.js
Triangle.d.ts
Triangle.js
Vector2.d.ts
Vector2.js
Vector3.d.ts
Vector3.js
Vector4.d.ts
Vector4.js
interpolants

test/unit:
README.md
UnitTests.html
UnitTests_toRemoveAfterEditorES6Refactoring.html
example
src
three.example.unit.js
three.source.unit.js
utils

test/unit/src/math:
Box2.tests.js
Box3.tests.js
Color.tests.js
Constants.tests.js
Cylindrical.tests.js
Euler.tests.js
Frustum.tests.js
Interpolant.tests.js
Line3.tests.js
MathUtils.tests.js
Matrix3.tests.js
Matrix4.tests.js
Plane.tests.js
Quaternion.tests.js
Ray.tests.js
Sphere.tests.js
Spherical.tests.js
Triangle.tests.js
Vector2.tests.js
Vector3.tests.js
Vector4.tests.js
interpolants
src/math/Box2.d.ts
src/math/Box3.d.ts
src/math/Color.d.ts
src/math/Cylindrical.d.ts
src/math/Euler.d.ts
src/math/Frustum.d.ts
src/math/Interpolant.d.ts
src/math/Line3.d.ts
src/math/MathUtils.d.ts
src/math/Matrix3.d.ts
src/math/Matrix4.d.ts
src/math/Plane.d.ts
src/math/Quaternion.d.ts
src/math/Ray.d.ts
src/math/Sphere.d.ts
src/math/Spherical.d.ts
src/math/SphericalHarmonics3.d.ts
src/math/Triangle.d.ts
src/math/Vector2.d.ts
src/math/Vector3.d.ts
src/math/Vector4.d.ts

~~~

**Result 3**

~~~
exit code 0, 0.1s
import { Vector3 } from './Vector3.js';

class Matrix4 {

	constructor() {

		Object.defineProperty( this, 'isMatrix4', { value: true } );

		this.elements = [

			1, 0, 0, 0,
			0, 1, 0, 0,
			0, 0, 1, 0,
			0, 0, 0, 1

		];

		if ( arguments.length > 0 ) {

			console.error( 'THREE.Matrix4: the constructor no longer reads arguments. use .set() instead.' );

		}

	}

	set( n11, n12, n13, n14, n21, n22, n23, n24, n31, n32, n33, n34, n41, n42, n43, n44 ) {

		const te = this.elements;

		te[ 0 ] = n11; te[ 4 ] = n12; te[ 8 ] = n13; te[ 12 ] = n14;
		te[ 1 ] = n21; te[ 5 ] = n22; te[ 9 ] = n23; te[ 13 ] = n24;
		te[ 2 ] = n31; te[ 6 ] = n32; te[ 10 ] = n33; te[ 14 ] = n34;
		te[ 3 ] = n41; te[ 7 ] = n42; te[ 11 ] = n43; te[ 15 ] = n44;

		return this;

	}

	identity() {

		this.set(

			1, 0, 0, 0,
			0, 1, 0, 0,
			0, 0, 1, 0,
			0, 0, 0, 1

		);

		return this;

	}

	clone() {

		return new Matrix4().fromArray( this.elements );

	}

	copy( m ) {

		const te = this.elements;
		const me = m.elements;

		te[ 0 ] = me[ 0 ]; te[ 1 ] = me[ 1 ]; te[ 2 ] = me[ 2 ]; te[ 3 ] = me[ 3 ];
		te[ 4 ] = me[ 4 ]; te[ 5 ] = me[ 5 ]; te[ 6 ] = me[ 6 ]; te[ 7 ] = me[ 7 ];
		te[ 8 ] = me[ 8 ]; te[ 9 ] = me[ 9 ]; te[ 10 ] = me[ 10 ]; te[ 11 ] = me[ 11 ];
		te[ 12 ] = me[ 12 ]; te[ 13 ] = me[ 13 ]; te[ 14 ] = me[ 14 ]; te[ 15 ] = me[ 15 ];

		return this;

	}

	copyPosition( m ) {

		const te = this.elements, me = m.elements;

		te[ 12 ] = me[ 12 ];
		te[ 13 ] = me[ 13 ];
		te[ 14 ] = me[ 14 ];

		return this;

	}

	extractBasis( xAxis, yAxis, zAxis ) {

		xAxis.setFromMatrixColumn( this, 0 );
		yAxis.setFromMatrixColumn( this, 1 );
		zAxis.setFromMatrixColumn( this, 2 );

		return this;

	}

	makeBasis( xAxis, yAxis, zAxis ) {

		this.set(
			xAxis.x, yAxis.x, zAxis.x, 0,
			xAxis.y, yAxis.y, zAxis.y, 0,
			xAxis.z, yAxis.z, zAxis.z, 0,
			0, 0, 0, 1
		);

		return this;

	}

	extractRotation( m ) {

		// this method does not support reflection matrices

		const te = this.elements;
		const me = m.elements;

		const scaleX = 1 / _v1.setFromMatrixColumn( m, 0 ).length();
		const scaleY = 1 / _v1.setFromMatrixColumn( m, 1 ).length();
		const scaleZ = 1 / _v1.setFromMatrixColumn( m, 2 ).length();

		te[ 0 ] = me[ 0 ] * scaleX;
		te[ 1 ] = me[ 1 ] * scaleX;
		te[ 2 ] = me[ 2 ] * scaleX;
		te[ 3 ] = 0;

		te[ 4 ] = me[ 4 ] * scaleY;
		te[ 5 ] = me[ 5 ] * scaleY;
		te[ 6 ] = me[ 6 ] * scaleY;
		te[ 7 ] = 0;

		te[ 8 ] = me[ 8 ] * scaleZ;
		te[ 9 ] = me[ 9 ] * scaleZ;
		te[ 10 ] = me[ 10 ] * scaleZ;
		te[ 11 ] = 0;

		te[ 12 ] = 0;
		te[ 13 ] = 0;
		te[ 14 ] = 0;
		te[ 15 ] = 1;

		return this;

	}

	makeRotationFromEuler( euler ) {

		if ( ! ( euler && euler.isEuler ) ) {

			console.error( 'THREE.Matrix4: .makeRotationFromEuler() now expects a Euler rotation rather than a Vector3 and order.' );

		}

		const te = this.elements;

		const x = euler.x, y = euler.y, z = euler.z;
		const a = Math.cos( x ), b = Math.sin( x );
		const c = Math.cos( y ), d = Math.sin( y );
		const e = Math.cos( z ), f = Math.sin( z );

		if ( euler.order === 'XYZ' ) {

			const ae = a * e, af = a * f, be = b * e, bf = b * f;

			te[ 0 ] = c * e;
			te[ 4 ] = - c * f;
			te[ 8 ] = d;

			te[ 1 ] = af + be * d;
			te[ 5 ] = ae - bf * d;
			te[ 9 ] = - b * c;

			te[ 2 ] = bf - ae * d;
			te[ 6 ] = be + af * d;
			te[ 10 ] = a * c;

		} else if ( euler.order === 'YXZ' ) {

			const ce = c * e, cf = c * f, de = d * e, df = d * f;

			te[ 0 ] = ce + df * b;
			te[ 4 ] = de * b - cf;
			te[ 8 ] = a * d;

			te[ 1 ] = a * f;
			te[ 5 ] = a * e;
			te[ 9 ] = - b;

			te[ 2 ] = cf * b - de;
			te[ 6 ] = df + ce * b;
			te[ 10 ] = a * c;

		} else if ( euler.order === 'ZXY' ) {

			const ce = c * e, cf = c * f, de = d * e, df = d * f;

			te[ 0 ] = ce - df * b;
			te[ 4 ] = - a * f;
			te[ 8 ] = de + cf * b;

			te[ 1 ] = cf + de * b;
			te[ 5 ] = a * e;
			te[ 9 ] = df - ce * b;

			te[ 2 ] = - a * d;
			te[ 6 ] = b;
			te[ 10 ] = a * c;

		} else if ( euler.order === 'ZYX' ) {

			const ae = a * e, af = a * f, be = b * e, bf = b * f;

			te[ 0 ] = c * e;
			te[ 4 ] = be * d - af;
			te[ 8 ] = ae * d + bf;

			te[ 1 ] = c * f;
			te[ 5 ] = bf * d + ae;
			te[ 9 ] = af * d - be;

			te[ 2 ] = - d;
			te[ 6 ] = b * c;
			te[ 10 ] = a * c;

		} else if ( euler.order === 'YZX' ) {

			const ac = a * c, ad = a * d, bc = b * c, bd = b * d;

			te[ 0 ] = c * e;
			te[ 4 ] = bd - ac * f;
			te[ 8 ] = bc * f + ad;

			te[ 1 ] = f;
			te[ 5 ] = a * e;
			te[ 9 ] = - b * e;

			te[ 2 ] = - d * e;
			te[ 6 ] = ad * f + bc;
			te[ 10 ] = ac - bd * f;

		} else if ( euler.order === 'XZY' ) {

			const ac = a * c, ad = a * d, bc = b * c, bd = b * d;

			te[ 0 ] = c * e;
			te[ 4 ] = - f;
			te[ 8 ] = d * e;

			te[ 1 ] = ac * f + bd;
			te[ 5 ] = a * e;
			te[ 9 ] = ad * f - bc;

			te[ 2 ] = bc * f - ad;
			te[ 6 ] = b * e;
			te[ 10 ] = bd * f + ac;

		}

		// bottom row
		te[ 3 ] = 0;
		te[ 7 ] = 0;
		te[ 11 ] = 0;

		// last column
		te[ 12 ] = 0;
		te[ 13 ] = 0;
		te[ 14 ] = 0;
		te[ 15 ] = 1;

		return this;

	}

	makeRotationFromQuaternion( q ) {

		return this.compose( _zero, q, _one );

	}

	lookAt( eye, target, up ) {

		const te = this.elements;

		_z.subVectors( eye, target );

		if ( _z.lengthSq() === 0 ) {

			// eye and target are in the same position

			_z.z = 1;

		}

		_z.normalize();
		_x.crossVectors( up, _z );

		if ( _x.lengthSq() === 0 ) {

			// up and z are parallel

			if ( Math.abs( up.z ) === 1 ) {

				_z.x += 0.0001;

			} else {

				_z.z += 0.0001;

			}

			_z.normalize();
			_x.crossVectors( up, _z );

		}

		_x.normalize();
		_y.crossVectors( _z, _x );

		te[ 0 ] = _x.x; te[ 4 ] = _y.x; te[ 8 ] = _z.x;
		te[ 1 ] = _x.y; te[ 5 ] = _y.y; te[ 9 ] = _z.y;
		te[ 2 ] = _x.z; te[ 6 ] = _y.z; te[ 10 ] = _z.z;

		return this;

	}

	multiply( m, n ) {

		if ( n !== undefined ) {

			console.warn( 'THREE.Matrix4: .multiply() now only accepts one argument. Use .multiplyMatrices( a, b ) instead.' );
			return this.multiplyMatrices( m, n );

...[17954 characters omitted]...
			ans.multiplyMatrices( lhs, rhs );

			assert.ok( ans.elements[ 0 ] == 446 );
			assert.ok( ans.elements[ 1 ] == 1343 );
			assert.ok( ans.elements[ 2 ] == 2491 );
			assert.ok( ans.elements[ 3 ] == 486 );
			assert.ok( ans.elements[ 4 ] == 1457 );
			assert.ok( ans.elements[ 5 ] == 2701 );
			assert.ok( ans.elements[ 6 ] == 520 );
			assert.ok( ans.elements[ 7 ] == 1569 );
			assert.ok( ans.elements[ 8 ] == 2925 );

		} );

		QUnit.test( "multiplyScalar", ( assert ) => {

			var b = new Matrix3().set( 0, 1, 2, 3, 4, 5, 6, 7, 8 );
			assert.ok( b.elements[ 0 ] == 0 );
			assert.ok( b.elements[ 1 ] == 3 );
			assert.ok( b.elements[ 2 ] == 6 );
			assert.ok( b.elements[ 3 ] == 1 );
			assert.ok( b.elements[ 4 ] == 4 );
			assert.ok( b.elements[ 5 ] == 7 );
			assert.ok( b.elements[ 6 ] == 2 );
			assert.ok( b.elements[ 7 ] == 5 );
			assert.ok( b.elements[ 8 ] == 8 );

			b.multiplyScalar( 2 );
			assert.ok( b.elements[ 0 ] == 0 * 2 );
			assert.ok( b.elements[ 1 ] == 3 * 2 );
			assert.ok( b.elements[ 2 ] == 6 * 2 );
			assert.ok( b.elements[ 3 ] == 1 * 2 );
			assert.ok( b.elements[ 4 ] == 4 * 2 );
			assert.ok( b.elements[ 5 ] == 7 * 2 );
			assert.ok( b.elements[ 6 ] == 2 * 2 );
			assert.ok( b.elements[ 7 ] == 5 * 2 );
			assert.ok( b.elements[ 8 ] == 8 * 2 );

		} );

		QUnit.test( "determinant", ( assert ) => {

			var a = new Matrix3();
			assert.ok( a.determinant() == 1, "Passed!" );

			a.elements[ 0 ] = 2;
			assert.ok( a.determinant() == 2, "Passed!" );

			a.elements[ 0 ] = 0;
			assert.ok( a.determinant() == 0, "Passed!" );

			// calculated via http://www.euclideanspace.com/maths/algebra/matrix/functions/determinant/threeD/index.htm
			a.set( 2, 3, 4, 5, 13, 7, 8, 9, 11 );
			assert.ok( a.determinant() == - 73, "Passed!" );

		} );

		QUnit.test( "invert", ( assert ) => {

			var zero = new Matrix3().set( 0, 0, 0, 0, 0, 0, 0, 0, 0 );
			var identity4 = new Matrix4();
			var a = new Matrix3().set( 0, 0, 0, 0, 0, 0, 0, 0, 0 );
			var b = new Matrix3();

			b.copy( a ).invert();
			assert.ok( matrixEquals3( b, zero ), "Matrix a is zero matrix" );

			var testMatrices = [
				new Matrix4().makeRotationX( 0.3 ),
				new Matrix4().makeRotationX( - 0.3 ),
				new Matrix4().makeRotationY( 0.3 ),
				new Matrix4().makeRotationY( - 0.3 ),
				new Matrix4().makeRotationZ( 0.3 ),
				new Matrix4().makeRotationZ( - 0.3 ),
				new Matrix4().makeScale( 1, 2, 3 ),
				new Matrix4().makeScale( 1 / 8, 1 / 2, 1 / 3 )
			];

			for ( var i = 0, il = testMatrices.length; i < il; i ++ ) {

				var m = testMatrices[ i ];

				a.setFromMatrix4( m );
				var mInverse3 = b.copy( a ).invert();

				var mInverse = toMatrix4( mInverse3 );

				// the determinant of the inverse should be the reciprocal
				assert.ok( Math.abs( a.determinant() * mInverse3.determinant() - 1 ) < 0.0001, "Passed!" );
				assert.ok( Math.abs( m.determinant() * mInverse.determinant() - 1 ) < 0.0001, "Passed!" );

				var mProduct = new Matrix4().multiplyMatrices( m, mInverse );
				assert.ok( Math.abs( mProduct.determinant() - 1 ) < 0.0001, "Passed!" );
				assert.ok( matrixEquals3( mProduct, identity4 ), "Passed!" );

			}

		} );

		QUnit.test( "transpose", ( assert ) => {

			var a = new Matrix3();
			var b = a.clone().transpose();
			assert.ok( matrixEquals3( a, b ), "Passed!" );

			var b = new Matrix3().set( 0, 1, 2, 3, 4, 5, 6, 7, 8 );
			var c = b.clone().transpose();
			assert.ok( ! matrixEquals3( b, c ), "Passed!" );
			c.transpose();
			assert.ok( matrixEquals3( b, c ), "Passed!" );

		} );

		QUnit.test( "getNormalMatrix", ( assert ) => {

			var a = new Matrix3();
			var b = new Matrix4().set(
				2, 3, 5, 7,
				11, 13, 17, 19,
				23, 29, 31, 37,
				41, 43, 47, 57
			);
			var expected = new Matrix3().set(
				- 1.2857142857142856, 0.7142857142857143, 0.2857142857142857,
				0.7428571428571429, - 0.7571428571428571, 0.15714285714285714,
				- 0.19999999999999998, 0.3, - 0.09999999999999999
			);

			a.getNormalMatrix( b );
			assert.ok( matrixEquals3( a, expected ), "Check resulting Matrix3" );

		} );

		QUnit.test( "transposeIntoArray", ( assert ) => {

			var a = new Matrix3().set( 0, 1, 2, 3, 4, 5, 6, 7, 8 );
			var b = [];
			a.transposeIntoArray( b );

			assert.ok( b[ 0 ] == 0 );
			assert.ok( b[ 1 ] == 1 );
			assert.ok( b[ 2 ] == 2 );
			assert.ok( b[ 3 ] == 3 );
			assert.ok( b[ 4 ] == 4 );
			assert.ok( b[ 5 ] == 5 );
			assert.ok( b[ 5 ] == 5 );
			assert.ok( b[ 6 ] == 6 );
			assert.ok( b[ 7 ] == 7 );
			assert.ok( b[ 8 ] == 8 );

		} );

		QUnit.test( "setUvTransform", ( assert ) => {

			var a = new Matrix3().set(
				0.1767766952966369, 0.17677669529663687, 0.32322330470336313,
				- 0.17677669529663687, 0.1767766952966369, 0.5,
				0, 0, 1
			);
			var b = new Matrix3();
			var params = {
				centerX: 0.5,
				centerY: 0.5,
				offsetX: 0,
				offsetY: 0,
				repeatX: 0.25,
				repeatY: 0.25,
				rotation: 0.7753981633974483
			};
			var expected = new Matrix3().set(
				0.1785355940258599, 0.17500011904519763, 0.32323214346447127,
				- 0.17500011904519763, 0.1785355940258599, 0.4982322625096689,
				0, 0, 1
			);

			a.setUvTransform(
				params.offsetX, params.offsetY,
				params.repeatX, params.repeatY,
				params.rotation,
				params.centerX, params.centerY
			);

			b.identity()
			 .translate( - params.centerX, - params.centerY )
			 .rotate( params.rotation )
			 .scale( params.repeatX, params.repeatY )
			 .translate( params.centerX, params.centerY )
			 .translate( params.offsetX, params.offsetY );

			assert.ok( matrixEquals3( a, expected ), "Check direct method" );
			assert.ok( matrixEquals3( b, expected ), "Check indirect method" );

		} );

		QUnit.test( "scale", ( assert ) => {

			var a = new Matrix3().set( 1, 2, 3, 4, 5, 6, 7, 8, 9 );
			var expected = new Matrix3().set(
				0.25, 0.5, 0.75,
				1, 1.25, 1.5,
				7, 8, 9
			);

			a.scale( 0.25, 0.25 );
			assert.ok( matrixEquals3( a, expected ), "Check scaling result" );

		} );

		QUnit.test( "rotate", ( assert ) => {

			var a = new Matrix3().set( 1, 2, 3, 4, 5, 6, 7, 8, 9 );
			var expected = new Matrix3().set(
				3.5355339059327373, 4.949747468305833, 6.363961030678928,
				2.121320343559643, 2.121320343559643, 2.1213203435596433,
				7, 8, 9
			);

			a.rotate( Math.PI / 4 );
			assert.ok( matrixEquals3( a, expected ), "Check rotated result" );

		} );

		QUnit.test( "translate", ( assert ) => {

			var a = new Matrix3().set( 1, 2, 3, 4, 5, 6, 7, 8, 9 );
			var expected = new Matrix3().set( 22, 26, 30, 53, 61, 69, 7, 8, 9 );

			a.translate( 3, 7 );
			assert.ok( matrixEquals3( a, expected ), "Check translation result" );

		} );

		QUnit.test( "equals", ( assert ) => {

			var a = new Matrix3().set( 0, 1, 2, 3, 4, 5, 6, 7, 8 );
			var b = new Matrix3().set( 0, - 1, 2, 3, 4, 5, 6, 7, 8 );

			assert.notOk( a.equals( b ), "Check that a does not equal b" );
			assert.notOk( b.equals( a ), "Check that b does not equal a" );

			a.copy( b );
			assert.ok( a.equals( b ), "Check that a equals b after copy()" );
			assert.ok( b.equals( a ), "Check that b equals a after copy()" );

		} );

		QUnit.test( "fromArray", ( assert ) => {

			var b = new Matrix3();
			b.fromArray( [ 0, 1, 2, 3, 4, 5, 6, 7, 8 ] );

			assert.ok( b.elements[ 0 ] == 0 );
			assert.ok( b.elements[ 1 ] == 1 );
			assert.ok( b.elements[ 2 ] == 2 );
			assert.ok( b.elements[ 3 ] == 3 );
			assert.ok( b.elements[ 4 ] == 4 );
			assert.ok( b.elements[ 5 ] == 5 );
			assert.ok( b.elements[ 6 ] == 6 );
			assert.ok( b.elements[ 7 ] == 7 );
			assert.ok( b.elements[ 8 ] == 8 );

			b = new Matrix3();
			b.fromArray( [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18 ], 10 );

			assert.ok( b.elements[ 0 ] == 10 );
			assert.ok( b.elements[ 1 ] == 11 );
			assert.ok( b.elements[ 2 ] == 12 );
			assert.ok( b.elements[ 3 ] == 13 );
			assert.ok( b.elements[ 4 ] == 14 );
			assert.ok( b.elements[ 5 ] == 15 );
			assert.ok( b.elements[ 6 ] == 16 );
			assert.ok( b.elements[ 7 ] == 17 );
			assert.ok( b.elements[ 8 ] == 18 );

		} );

		QUnit.test( "toArray", ( assert ) => {

			var a = new Matrix3().set( 1, 2, 3, 4, 5, 6, 7, 8, 9 );
			var noOffset = [ 1, 4, 7, 2, 5, 8, 3, 6, 9 ];
			var withOffset = [ undefined, 1, 4, 7, 2, 5, 8, 3, 6, 9 ];

			var array = a.toArray();
			assert.deepEqual( array, noOffset, "No array, no offset" );

			var array = [];
			a.toArray( array );
			assert.deepEqual( array, noOffset, "With array, no offset" );

			var array = [];
			a.toArray( array, 1 );
			assert.deepEqual( array, withOffset, "With array, with offset" );

		} );

	} );

} );
/* global QUnit */

import { Matrix4 } from '../../../../src/math/Matrix4';
import { Vector3 } from '../../../../src/math/Vector3';
import { Euler } from '../../../../src/math/Euler';
import { Quaternion } from '../../../../src/math/Quaternion';
import { MathUtils } from '../../../../src/math/MathUtils';
import { eps } from './Constants.tests';


function matrixEquals4( a, b, tolerance ) {

	tolerance = tolerance || 0.0001;
	if ( a.elements.length != b.elements.length ) {

		return false;

	}

	for ( var i = 0, il = a.elements.length; i < il; i ++ ) {

		var delta = a.elements[ i ] - b.elements[ i ];
		if ( delta > tolerance ) {

			return false;

		}

	}

	return true;

}

// from Euler.js
function eulerEquals( a, b, tolerance ) {

	tolerance = tolerance || 0.0001;
	var diff = Math.abs( a.x - b.x ) + Math.abs( a.y - b.y ) + Math.abs( a.z - b.z );
	return ( diff < tolerance );

}

export default QUnit.module( 'Maths', () => {

	QUnit.module( 'Matrix4', () => {

		// INSTANCING
		QUnit.test( "Instancing", ( assert ) => {

			var a = new Matrix4();
			assert.ok( a.determinant() == 1, "Passed!" );

			var b = new Matrix4().set( 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 );
			assert.ok( b.elements[ 0 ] == 0 );
			assert.ok( b.elements[ 1 ] == 4 );
			assert.ok( b.elements[ 2 ] == 8 );
			assert.ok( b.elements[ 3 ] == 12 );
			assert.ok( b.elements[ 4 ] == 1 );
			assert.ok( b.elements[ 5 ] == 5 );

~~~

#### 4. bash

~~~
sed -n 1,75p test/unit/src/math/Quaternion.tests.js; sed -n 430,482p test/unit/src/math/Quaternion.tests.js; echo =====EULER; sed -n 1,75p test/unit/src/math/Euler.tests.js; sed -n 240,330p test/unit/src/math/Euler.tests.js; echo ====M4; sed -n 95,215p test/unit/src/math/Matrix4.tests.js; echo ===M3; sed -n 1,60p test/unit/src/math/Matrix3.tests.js; sed -n 145,170p test/unit/src/math/Matrix3.tests.js; grep -n "RotationFromMatrix" -A22 test/unit/src/core/Object3D.tests.js; sed -n 1,30p test/unit/src/core/Object3D.tests.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
/* global QUnit */

import { BufferAttribute } from '../../../../src/core/BufferAttribute';
import { Quaternion } from '../../../../src/math/Quaternion';
import { Vector3 } from '../../../../src/math/Vector3';
import { Vector4 } from '../../../../src/math/Vector4';
import { Euler } from '../../../../src/math/Euler';
import { Matrix4 } from '../../../../src/math/Matrix4';
import {
	x,
	y,
	z,
	w,
	eps
} from './Constants.tests';

const orders = [ 'XYZ', 'YXZ', 'ZXY', 'ZYX', 'YZX', 'XZY' ];
const eulerAngles = new Euler( 0.1, - 0.3, 0.25 );

function qSub( a, b ) {

	var result = new Quaternion();
	result.copy( a );

	result.x -= b.x;
	result.y -= b.y;
	result.z -= b.z;
	result.w -= b.w;

	return result;

}

function doSlerpObject( aArr, bArr, t ) {

	var a = new Quaternion().fromArray( aArr ),
		b = new Quaternion().fromArray( bArr ),
		c = new Quaternion().fromArray( aArr );

	c.slerp( b, t );

	return {

		equals: function ( x, y, z, w, maxError ) {

			if ( maxError === undefined ) maxError = Number.EPSILON;

			return Math.abs( x - c.x ) <= maxError &&
				Math.abs( y - c.y ) <= maxError &&
				Math.abs( z - c.z ) <= maxError &&
				Math.abs( w - c.w ) <= maxError;

		},

		length: c.length(),

		dotA: c.dot( a ),
		dotB: c.dot( b )

	};

}

function doSlerpArray( a, b, t ) {

	var result = [ 0, 0, 0, 0 ];

	Quaternion.slerpFlat( result, 0, a, 0, b, 0, t );

	function arrDot( a, b ) {

		return a[ 0 ] * b[ 0 ] + a[ 1 ] * b[ 1 ] +
			a[ 2 ] * b[ 2 ] + a[ 3 ] * b[ 3 ];

	}

			b1.multiply( b2 );
			assert.ok( a.equals( b1 ), "Passed!" );

		} );

		QUnit.test( "setFromEuler/setFromRotationMatrix", ( assert ) => {

			// ensure euler conversion for Quaternion matches that of Matrix4
			for ( var i = 0; i < orders.length; i ++ ) {

				var q = new Quaternion().setFromEuler( changeEulerOrder( eulerAngles, orders[ i ] ) );
				var m = new Matrix4().makeRotationFromEuler( changeEulerOrder( eulerAngles, orders[ i ] ) );
				var q2 = new Quaternion().setFromRotationMatrix( m );

				assert.ok( qSub( q, q2 ).length() < 0.001, "Passed!" );

			}

		} );

		QUnit.test( "setFromRotationMatrix", ( assert ) => {

			// contrived examples purely to please the god of code coverage...
			// match conditions in various 'else [if]' blocks

			var a = new Quaternion();
			var q = new Quaternion( - 9, - 2, 3, - 4 ).normalize();
			var m = new Matrix4().makeRotationFromQuaternion( q );
			var expected = new Vector4( 0.8581163303210332, 0.19069251784911848, - 0.2860387767736777, 0.38138503569823695 );

			a.setFromRotationMatrix( m );
			assert.ok( Math.abs( a.x - expected.x ) <= eps, "m11 > m22 && m11 > m33: check x" );
			assert.ok( Math.abs( a.y - expected.y ) <= eps, "m11 > m22 && m11 > m33: check y" );
			assert.ok( Math.abs( a.z - expected.z ) <= eps, "m11 > m22 && m11 > m33: check z" );
			assert.ok( Math.abs( a.w - expected.w ) <= eps, "m11 > m22 && m11 > m33: check w" );

			var q = new Quaternion( - 1, - 2, 1, - 1 ).normalize();
			m.makeRotationFromQuaternion( q );
			var expected = new Vector4( 0.37796447300922714, 0.7559289460184544, - 0.37796447300922714, 0.37796447300922714 );

			a.setFromRotationMatrix( m );
			assert.ok( Math.abs( a.x - expected.x ) <= eps, "m22 > m33: check x" );
			assert.ok( Math.abs( a.y - expected.y ) <= eps, "m22 > m33: check y" );
			assert.ok( Math.abs( a.z - expected.z ) <= eps, "m22 > m33: check z" );
			assert.ok( Math.abs( a.w - expected.w ) <= eps, "m22 > m33: check w" );

		} );

		QUnit.test( "setFromUnitVectors", ( assert ) => {

			var a = new Quaternion();
			var b = new Vector3( 1, 0, 0 );
=====EULER
/* global QUnit */

import { Euler } from '../../../../src/math/Euler';
import { Matrix4 } from '../../../../src/math/Matrix4';
import { Quaternion } from '../../../../src/math/Quaternion';
import { Vector3 } from '../../../../src/math/Vector3';
import { x, y, z } from './Constants.tests';

const eulerZero = new Euler( 0, 0, 0, "XYZ" );
const eulerAxyz = new Euler( 1, 0, 0, "XYZ" );
const eulerAzyx = new Euler( 0, 1, 0, "ZYX" );

function matrixEquals4( a, b, tolerance ) {

	tolerance = tolerance || 0.0001;
	if ( a.elements.length != b.elements.length ) {

		return false;

	}

	for ( var i = 0, il = a.elements.length; i < il; i ++ ) {

		var delta = a.elements[ i ] - b.elements[ i ];
		if ( delta > tolerance ) {

			return false;

		}

	}

	return true;

}

function eulerEquals( a, b, tolerance ) {

	tolerance = tolerance || 0.0001;
	var diff = Math.abs( a.x - b.x ) + Math.abs( a.y - b.y ) + Math.abs( a.z - b.z );

	return ( diff < tolerance );

}

function quatEquals( a, b, tolerance ) {

	tolerance = tolerance || 0.0001;
	var diff = Math.abs( a.x - b.x ) + Math.abs( a.y - b.y ) + Math.abs( a.z - b.z ) + Math.abs( a.w - b.w );

	return ( diff < tolerance );

}

export default QUnit.module( 'Maths', () => {

	QUnit.module( 'Euler', () => {

		// INSTANCING
		QUnit.test( "Instancing", ( assert ) => {

			var a = new Euler();
			assert.ok( a.equals( eulerZero ), "Passed!" );
			assert.ok( ! a.equals( eulerAxyz ), "Passed!" );
			assert.ok( ! a.equals( eulerAzyx ), "Passed!" );

		} );

		// STATIC STUFF
		QUnit.test( "RotationOrders", ( assert ) => {

			assert.ok( Array.isArray( Euler.RotationOrders ), "Passed!" );
			assert.deepEqual( Euler.RotationOrders, [ 'XYZ', 'YZX', 'ZXY', 'XZY', 'YXZ', 'ZYX' ], "Passed!" );

		} );
			assert.ok( ! a.equals( eulerAxyz ), "Passed!" );
			assert.ok( ! a.equals( eulerZero ), "Passed!" );

		} );

		QUnit.test( "Quaternion.setFromEuler/Euler.fromQuaternion", ( assert ) => {

			var testValues = [ eulerZero, eulerAxyz, eulerAzyx ];
			for ( var i = 0; i < testValues.length; i ++ ) {

				var v = testValues[ i ];
				var q = new Quaternion().setFromEuler( v );

				var v2 = new Euler().setFromQuaternion( q, v.order );
				var q2 = new Quaternion().setFromEuler( v2 );
				assert.ok( quatEquals( q, q2 ), "Passed!" );

			}

		} );

		QUnit.test( "Matrix4.setFromEuler/Euler.fromRotationMatrix", ( assert ) => {

			var testValues = [ eulerZero, eulerAxyz, eulerAzyx ];
			for ( var i = 0; i < testValues.length; i ++ ) {

				var v = testValues[ i ];
				var m = new Matrix4().makeRotationFromEuler( v );

				var v2 = new Euler().setFromRotationMatrix( m, v.order );
				var m2 = new Matrix4().makeRotationFromEuler( v2 );
				assert.ok( matrixEquals4( m, m2, 0.0001 ), "Passed!" );

			}

		} );

		QUnit.test( "reorder", ( assert ) => {

			var testValues = [ eulerZero, eulerAxyz, eulerAzyx ];
			for ( var i = 0; i < testValues.length; i ++ ) {

				var v = testValues[ i ];
				var q = new Quaternion().setFromEuler( v );

				v.reorder( 'YZX' );
				var q2 = new Quaternion().setFromEuler( v );
				assert.ok( quatEquals( q, q2 ), "Passed!" );

				v.reorder( 'ZXY' );
				var q3 = new Quaternion().setFromEuler( v );
				assert.ok( quatEquals( q, q3 ), "Passed!" );

			}

		} );

		QUnit.test( "set/get properties, check callbacks", ( assert ) => {

			var a = new Euler();
			a._onChange( function () {

				assert.step( "set: onChange called" );

			} );

			a.x = 1;
			a.y = 2;
			a.z = 3;
			a.order = "ZYX";

			assert.strictEqual( a.x, 1, "get: check x" );
			assert.strictEqual( a.y, 2, "get: check y" );
			assert.strictEqual( a.z, 3, "get: check z" );
			assert.strictEqual( a.order, "ZYX", "get: check order" );

			assert.verifySteps( Array( 4 ).fill( "set: onChange called" ) );

		} );

		QUnit.test( "clone/copy, check callbacks", ( assert ) => {

			var a = new Euler( 1, 2, 3, "ZXY" );
			var b = new Euler( 4, 5, 6, "XZY" );
			var cbSucceed = function () {

				assert.ok( true );
				assert.step( "onChange called" );

			};
			var cbFail = function () {
====M4
			assert.ok( b.elements[ 2 ] == 8 );
			assert.ok( b.elements[ 3 ] == 12 );
			assert.ok( b.elements[ 4 ] == 1 );
			assert.ok( b.elements[ 5 ] == 5 );
			assert.ok( b.elements[ 6 ] == 9 );
			assert.ok( b.elements[ 7 ] == 13 );
			assert.ok( b.elements[ 8 ] == 2 );
			assert.ok( b.elements[ 9 ] == 6 );
			assert.ok( b.elements[ 10 ] == 10 );
			assert.ok( b.elements[ 11 ] == 14 );
			assert.ok( b.elements[ 12 ] == 3 );
			assert.ok( b.elements[ 13 ] == 7 );
			assert.ok( b.elements[ 14 ] == 11 );
			assert.ok( b.elements[ 15 ] == 15 );

		} );

		QUnit.test( "identity", ( assert ) => {

			var b = new Matrix4().set( 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 );
			assert.ok( b.elements[ 0 ] == 0 );
			assert.ok( b.elements[ 1 ] == 4 );
			assert.ok( b.elements[ 2 ] == 8 );
			assert.ok( b.elements[ 3 ] == 12 );
			assert.ok( b.elements[ 4 ] == 1 );
			assert.ok( b.elements[ 5 ] == 5 );
			assert.ok( b.elements[ 6 ] == 9 );
			assert.ok( b.elements[ 7 ] == 13 );
			assert.ok( b.elements[ 8 ] == 2 );
			assert.ok( b.elements[ 9 ] == 6 );
			assert.ok( b.elements[ 10 ] == 10 );
			assert.ok( b.elements[ 11 ] == 14 );
			assert.ok( b.elements[ 12 ] == 3 );
			assert.ok( b.elements[ 13 ] == 7 );
			assert.ok( b.elements[ 14 ] == 11 );
			assert.ok( b.elements[ 15 ] == 15 );

			var a = new Matrix4();
			assert.ok( ! matrixEquals4( a, b ), "Passed!" );

			b.identity();
			assert.ok( matrixEquals4( a, b ), "Passed!" );

		} );

		QUnit.test( "clone", ( assert ) => {

			var a = new Matrix4().set( 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 );
			var b = a.clone();

			assert.ok( matrixEquals4( a, b ), "Passed!" );

			// ensure that it is a true copy
			a.elements[ 0 ] = 2;
			assert.ok( ! matrixEquals4( a, b ), "Passed!" );

		} );

		QUnit.test( "copy", ( assert ) => {

			var a = new Matrix4().set( 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 );
			var b = new Matrix4().copy( a );

			assert.ok( matrixEquals4( a, b ), "Passed!" );

			// ensure that it is a true copy
			a.elements[ 0 ] = 2;
			assert.ok( ! matrixEquals4( a, b ), "Passed!" );

		} );

		QUnit.test( "copyPosition", ( assert ) => {

			var a = new Matrix4().set( 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16 );
			var b = new Matrix4().set( 1, 2, 3, 0, 5, 6, 7, 0, 9, 10, 11, 0, 13, 14, 15, 16 );

			assert.notOk( matrixEquals4( a, b ), "a and b initially not equal" );

			b.copyPosition( a );
			assert.ok( matrixEquals4( a, b ), "a and b equal after copyPosition()" );

		} );

		QUnit.test( "makeBasis/extractBasis", ( assert ) => {

			var identityBasis = [ new Vector3( 1, 0, 0 ), new Vector3( 0, 1, 0 ), new Vector3( 0, 0, 1 ) ];
			var a = new Matrix4().makeBasis( identityBasis[ 0 ], identityBasis[ 1 ], identityBasis[ 2 ] );
			var identity = new Matrix4();
			assert.ok( matrixEquals4( a, identity ), "Passed!" );

			var testBases = [[ new Vector3( 0, 1, 0 ), new Vector3( - 1, 0, 0 ), new Vector3( 0, 0, 1 ) ]];
			for ( var i = 0; i < testBases.length; i ++ ) {

				var testBasis = testBases[ i ];
				var b = new Matrix4().makeBasis( testBasis[ 0 ], testBasis[ 1 ], testBasis[ 2 ] );
				var outBasis = [ new Vector3(), new Vector3(), new Vector3() ];
				b.extractBasis( outBasis[ 0 ], outBasis[ 1 ], outBasis[ 2 ] );
				// check what goes in, is what comes out.
				for ( var j = 0; j < outBasis.length; j ++ ) {

					assert.ok( outBasis[ j ].equals( testBasis[ j ] ), "Passed!" );

				}

				// get the basis out the hard war
				for ( var j = 0; j < identityBasis.length; j ++ ) {

					outBasis[ j ].copy( identityBasis[ j ] );
					outBasis[ j ].applyMatrix4( b );

				}
				// did the multiply method of basis extraction work?
				for ( var j = 0; j < outBasis.length; j ++ ) {

					assert.ok( outBasis[ j ].equals( testBasis[ j ] ), "Passed!" );

				}

			}

		} );
===M3
/* global QUnit */

import { Matrix3 } from '../../../../src/math/Matrix3';
import { Matrix4 } from '../../../../src/math/Matrix4';

function matrixEquals3( a, b, tolerance ) {

	tolerance = tolerance || 0.0001;
	if ( a.elements.length != b.elements.length ) {

		return false;

	}

	for ( var i = 0, il = a.elements.length; i < il; i ++ ) {

		var delta = a.elements[ i ] - b.elements[ i ];
		if ( delta > tolerance ) {

			return false;

		}

	}

	return true;

}

function toMatrix4( m3 ) {

	var result = new Matrix4();
	var re = result.elements;
	var me = m3.elements;
	re[ 0 ] = me[ 0 ];
	re[ 1 ] = me[ 1 ];
	re[ 2 ] = me[ 2 ];
	re[ 4 ] = me[ 3 ];
	re[ 5 ] = me[ 4 ];
	re[ 6 ] = me[ 5 ];
	re[ 8 ] = me[ 6 ];
	re[ 9 ] = me[ 7 ];
	re[ 10 ] = me[ 8 ];

	return result;

}

export default QUnit.module( 'Maths', () => {

	QUnit.module( 'Matrix3', () => {

		// INSTANCING
		QUnit.test( "Instancing", ( assert ) => {

			var a = new Matrix3();
			assert.ok( a.determinant() == 1, "Passed!" );

			var b = new Matrix3().set( 0, 1, 2, 3, 4, 5, 6, 7, 8 );
			assert.ok( b.elements[ 0 ] == 0 );
			a.elements[ 0 ] = 2;
			assert.ok( ! matrixEquals3( a, b ), "Passed!" );

		} );

		QUnit.test( "setFromMatrix4", ( assert ) => {


			var a = new Matrix4().set( 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 );
			var b = new Matrix3();
			var c = new Matrix3().set( 0, 1, 2, 4, 5, 6, 8, 9, 10 );
			b.setFromMatrix4( a );
			assert.ok( b.equals( c ) );

		} );

		QUnit.test( "multiply/premultiply", ( assert ) => {

			// both simply just wrap multiplyMatrices
			var a = new Matrix3().set( 2, 3, 5, 7, 11, 13, 17, 19, 23 );
			var b = new Matrix3().set( 29, 31, 37, 41, 43, 47, 53, 59, 61 );
			var expectedMultiply = [ 446, 1343, 2491, 486, 1457, 2701, 520, 1569, 2925 ];
			var expectedPremultiply = [ 904, 1182, 1556, 1131, 1489, 1967, 1399, 1845, 2435 ];

			a.multiply( b );
			assert.deepEqual( a.elements, expectedMultiply, "multiply: check result" );
203:		QUnit.test( "setRotationFromMatrix", ( assert ) => {
204-
205-			var a = new Object3D();
206-			var m = new Matrix4();
207-			var eye = new Vector3( 0, 0, 0 );
208-			var target = new Vector3( 0, 1, - 1 );
209-			var up = new Vector3( 0, 1, 0 );
210-			var euler = new Euler();
211-
212-			m.lookAt( eye, target, up );
213:			a.setRotationFromMatrix( m );
214-			euler.setFromQuaternion( a.getWorldQuaternion( new Quaternion() ) );
215-			assert.numEqual( euler.x * RadToDeg, 45, "Correct rotation angle" );
216-
217-		} );
218-
219-		QUnit.test( "setRotationFromQuaternion", ( assert ) => {
220-
221-			var a = new Object3D();
222-			var rotation = new Quaternion().setFromEuler( new Euler( Math.PI, 0, - Math.PI ) );
223-			var euler = new Euler();
224-
225-			a.setRotationFromQuaternion( rotation );
226-			euler.setFromQuaternion( a.getWorldQuaternion( new Quaternion() ) );
227-			assert.ok( eulerEquals( euler, new Euler( Math.PI, 0, - Math.PI ) ), "Correct values after rotation" );
228-
229-		} );
230-
231-		QUnit.todo( "rotateOnAxis", ( assert ) => {
232-
233-			assert.ok( false, "everything's gonna be alright" );
234-
235-		} );
/* global QUnit */

import { Object3D } from '../../../../src/core/Object3D';
import { Vector3 } from '../../../../src/math/Vector3';
import { Euler } from '../../../../src/math/Euler';
import { Quaternion } from '../../../../src/math/Quaternion';
import { Matrix4 } from '../../../../src/math/Matrix4';
import {
	x,
	y,
	z,
	w,
	eps
} from '../math/Constants.tests';

export default QUnit.module( 'Core', () => {

	QUnit.module( 'Object3D', () => {

		var RadToDeg = 180 / Math.PI;

		var eulerEquals = function ( a, b, tolerance ) {

			tolerance = tolerance || 0.0001;

			if ( a.order != b.order ) {

				return false;

			}

~~~

#### 5. bash

~~~
cat test/package.json; ls test; git diff | head -60; cat src/math/Matrix4.d.ts src/math/Euler.d.ts; sed -n 1,80p src/math/Quaternion.d.ts; sed -n 70,90p src/math/Matrix3.d.ts; grep -n "RotationFromMatrix" -B6 -A6 src/core/Object3D.js src/core/Object3D.d.ts; sed -n 1,12p src/math/Quaternion.js
~~~

**Result 5**

~~~
exit code 0, 0.3s
{
  "name": "test-deps-intaller",
  "version": "1.0.0",
  "description": "This package hiding test dependincies from main repo because puppeteer is pretty big.",
  "scripts": {
    "dev": "rollup -c rollup.unit.config.js -w -m inline",
    "unit": "rollup -c rollup.unit.config.js && rimraf node_modules/three && qunit -r tap -f !-webonly unit/build/three.source.unit.js",
    "unit-examples": "rollup -c rollup.unit.config.js && rimraf node_modules/three && qunit -r tap -f !-webonly unit/build/three.example.unit.js"
  },
  "devDependencies": {
    "tap": "^1.0.0",
    "jimp": "^0.12.0",
    "pixelmatch": "^5.2.0",
    "puppeteer": "3.1.0",
    "qunit": "^2.10.0",
    "rimraf": "^3.0.2",
    "serve-handler": "^6.1.2"
  },
  "license": "MIT"
}
README.md
benchmark
e2e
node_modules
package-lock.json
package.json
rollup.unit.config.js
unit
diff --git a/package-lock.json b/package-lock.json
index 44b6dc255..b02ad8b57 100644
--- a/package-lock.json
+++ b/package-lock.json
@@ -1,8 +1,5288 @@
 {
   "name": "three",
   "version": "0.124.0",
-  "lockfileVersion": 1,
+  "lockfileVersion": 2,
   "requires": true,
+  "packages": {
+    "": {
+      "name": "three",
+      "version": "0.124.0",
+      "license": "MIT",
+      "devDependencies": {
+        "@babel/core": "^7.12.10",
+        "@babel/plugin-proposal-class-properties": "^7.12.1",
+        "@babel/preset-env": "^7.12.11",
+        "@rollup/plugin-babel": "^5.2.2",
+        "@typescript-eslint/eslint-plugin": "^4.11.0",
+        "@typescript-eslint/parser": "^4.11.0",
+        "concurrently": "^5.3.0",
+        "eslint": "^7.16.0",
+        "eslint-config-mdcs": "^5.0.0",
+        "eslint-plugin-html": "^6.1.1",
+        "rollup": "^2.35.1",
+        "rollup-plugin-terser": "^7.0.2",
+        "servez": "^1.11.0",
+        "typescript": "^4.1.3"
+      }
+    },
+    "node_modules/@babel/code-frame": {
+      "version": "7.10.4",
+      "resolved": "https://registry.npmjs.org/@babel/code-frame/-/code-frame-7.10.4.tgz",
+      "integrity": "sha512-vG6SvB6oYEhvgisZNFRmRCUkLz11c7rp+tbNTynGqc6mS1d5ATd/sGyV6W0KZZnXRKMTzZDRgQT3Ou9jhpAfUg==",
+      "dev": true,
+      "dependencies": {
+        "@babel/highlight": "^7.10.4"
+      }
+    },
+    "node_modules/@babel/compat-data": {
+      "version": "7.12.7",
+      "resolved": "https://registry.npmjs.org/@babel/compat-data/-/compat-data-7.12.7.tgz",
+      "integrity": "sha512-YaxPMGs/XIWtYqrdEOZOCPsVWfEoriXopnsz3/i7apYPXQ3698UFhS6dVT1KN5qOsWmVgw/FOrmQgpRaZayGsw==",
+      "dev": true
+    },
+    "node_modules/@babel/core": {
+      "version": "7.12.10",
+      "resolved": "https://registry.npmjs.org/@babel/core/-/core-7.12.10.tgz",
+      "integrity": "sha512-eTAlQKq65zHfkHZV0sIVODCPGVgoo1HdBlbSLi9CqOzuZanMv2ihzY+4paiKr1mH+XmYESMAmJ/dpZ68eN6d8w==",
+      "dev": true,
+      "dependencies": {
+        "@babel/code-frame": "^7.10.4",
+        "@babel/generator": "^7.12.10",
+        "@babel/helper-module-transforms": "^7.12.1",
+        "@babel/helpers": "^7.12.5",
+        "@babel/parser": "^7.12.10",
+        "@babel/template": "^7.12.7",
import { Vector3 } from './Vector3';
import { Euler } from './Euler';
import { Quaternion } from './Quaternion';
import { Matrix } from './Matrix3';

type Matrix4Tuple = [
	number, number, number, number,
	number, number, number, number,
	number, number, number, number,
	number, number, number, number,
];

/**
 * A 4x4 Matrix.
 *
 * @example
 * // Simple rig for rotating around 3 axes
 * const m = new THREE.Matrix4();
 * const m1 = new THREE.Matrix4();
 * const m2 = new THREE.Matrix4();
 * const m3 = new THREE.Matrix4();
 * const alpha = 0;
 * const beta = Math.PI;
 * const gamma = Math.PI/2;
 * m1.makeRotationX( alpha );
 * m2.makeRotationY( beta );
 * m3.makeRotationZ( gamma );
 * m.multiplyMatrices( m1, m2 );
 * m.multiply( m3 );
 */
export class Matrix4 implements Matrix {

	constructor();

	/**
	 * Array with matrix values.
	 * @default [1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1]
	 */
	elements: number[];

	/**
	 * Sets all fields of this matrix.
	 */
	set(
		n11: number,
		n12: number,
		n13: number,
		n14: number,
		n21: number,
		n22: number,
		n23: number,
		n24: number,
		n31: number,
		n32: number,
		n33: number,
		n34: number,
		n41: number,
		n42: number,
		n43: number,
		n44: number
	): Matrix4;

	/**
	 * Resets this matrix to identity.
	 */
	identity(): Matrix4;
	clone(): Matrix4;
	copy( m: Matrix4 ): this;
	copyPosition( m: Matrix4 ): Matrix4;
	extractBasis( xAxis: Vector3, yAxis: Vector3, zAxis: Vector3 ): Matrix4;
	makeBasis( xAxis: Vector3, yAxis: Vector3, zAxis: Vector3 ): Matrix4;

	/**
	 * Copies the rotation component of the supplied matrix m into this matrix rotation component.
	 */
	extractRotation( m: Matrix4 ): Matrix4;
	makeRotationFromEuler( euler: Euler ): Matrix4;
	makeRotationFromQuaternion( q: Quaternion ): Matrix4;
	/**
	 * Constructs a rotation matrix, looking from eye towards center with defined up vector.
	 */
	lookAt( eye: Vector3, target: Vector3, up: Vector3 ): Matrix4;

	/**
	 * Multiplies this matrix by m.
	 */
	multiply( m: Matrix4 ): Matrix4;

	premultiply( m: Matrix4 ): Matrix4;

	/**
	 * Sets this matrix to a x b.
	 */
	multiplyMatrices( a: Matrix4, b: Matrix4 ): Matrix4;

	/**
	 * Sets this matrix to a x b and stores the result into the flat array r.
	 * r can be either a regular Array or a TypedArray.
	 *
	 * @deprecated This method has been removed completely.
	 */
	multiplyToArray( a: Matrix4, b: Matrix4, r: number[] ): Matrix4;

	/**
	 * Multiplies this matrix by s.
	 */
	multiplyScalar( s: number ): Matrix4;

	/**
	 * Computes determinant of this matrix.
	 * Based on http://www.euclideanspace.com/maths/algebra/matrix/functions/inverse/fourD/index.htm
	 */
	determinant(): number;

	/**
	 * Transposes this matrix.
	 */
	transpose(): Matrix4;

	/**
	 * Sets the position component for this matrix from vector v.
	 */
	setPosition( v: Vector3 | number, y?: number, z?: number ): Matrix4;

	/**
	 * Inverts this matrix.
	 */
	invert(): Matrix4;

	/**
	 * Multiplies the columns of this matrix by vector v.
	 */
	scale( v: Vector3 ): Matrix4;

	getMaxScaleOnAxis(): number;
	/**
	 * Sets this matrix as translation transform.
	 */
	makeTranslation( x: number, y: number, z: number ): Matrix4;

	/**
	 * Sets this matrix as rotation transform around x axis by theta radians.
	 *
	 * @param theta Rotation angle in radians.
	 */
	makeRotationX( theta: number ): Matrix4;

	/**
	 * Sets this matrix as rotation transform around y axis by theta radians.
	 *
	 * @param theta Rotation angle in radians.
	 */
	makeRotationY( theta: number ): Matrix4;

	/**
	 * Sets this matrix as rotation transform around z axis by theta radians.
	 *
	 * @param theta Rotation angle in radians.
	 */
	makeRotationZ( theta: number ): Matrix4;

	/**
	 * Sets this matrix as rotation transform around axis by angle radians.
	 * Based on http://www.gamedev.net/reference/articles/article1199.asp.
	 *
	 * @param axis Rotation axis.
	 * @param theta Rotation angle in radians.
	 */
	makeRotationAxis( axis: Vector3, angle: number ): Matrix4;

	/**
	 * Sets this matrix as scale transform.
	 */
	makeScale( x: number, y: number, z: number ): Matrix4;

	/**
	 * Sets this matrix to the transformation composed of translation, rotation and scale.
	 */
	compose( translation: Vector3, rotation: Quaternion, scale: Vector3 ): Matrix4;

	/**
	 * Decomposes this matrix into it's position, quaternion and scale components.
	 */
	decompose(
		translation: Vector3,
		rotation: Quaternion,
		scale: Vector3
	): Matrix4;

	/**
	 * Creates a frustum matrix.
	 */
	makePerspective(
		left: number,
		right: number,
		bottom: number,
		top: number,
		near: number,
		far: number
	): Matrix4;

	/**
	 * Creates a perspective projection matrix.
	 */
	makePerspective(
		fov: number,
		aspect: number,
		near: number,
		far: number
	): Matrix4;

	/**
	 * Creates an orthographic projection matrix.
	 */
	makeOrthographic(
		left: number,
		right: number,
		top: number,
		bottom: number,
		near: number,
		far: number
	): Matrix4;
	equals( matrix: Matrix4 ): boolean;

	/**
	 * Sets the values of this matrix from the provided array.
	 * @param array the source array.
	 * @param offset (optional) offset into the array. Default is 0.
	 */
	fromArray( array: number[], offset?: number ): Matrix4;

	/**
	 * Sets the values of this matrix from the provided array-like.
	 * @param array the source array-like.
	 * @param offset (optional) offset into the array-like. Default is 0.
	 */
	fromArray( array: ArrayLike<number>, offset?: number ): Matrix4;

	/**
	 * Returns an array with the values of this matrix, or copies them into the provided array.
	 * @param array (optional) array to store the matrix to. If this is not provided, a new array will be created.
	 * @param offset (optional) optional offset into the array.
	 * @return The created or provided array.
	 */
	toArray( array?: number[], offset?: number ): number[];
	toArray( array?: Matrix4Tuple, offset?: 0 ): Matrix4Tuple;

	/**
	 * Copies he values of this matrix into the provided array-like.
	 * @param array array-like to store the matrix to.
	 * @param offset (optional) optional offset into the array-like.
	 * @return The provided array-like.
	 */
	toArray( array?: ArrayLike<number>, offset?: number ): ArrayLike<number>;

	/**
	 * @deprecated Use {@link Matrix4#copyPosition .copyPosition()} instead.
	 */
	extractPosition( m: Matrix4 ): Matrix4;

	/**
	 * @deprecated Use {@link Matrix4#makeRotationFromQuaternion .makeRotationFromQuaternion()} instead.
	 */
	setRotationFromQuaternion( q: Quaternion ): Matrix4;

	/**
	 * @deprecated Use {@link Vector3#applyMatrix4 vector.applyMatrix4( matrix )} instead.
	 */
	multiplyVector3( v: any ): any;

	/**
	 * @deprecated Use {@link Vector4#applyMatrix4 vector.applyMatrix4( matrix )} instead.
	 */
	multiplyVector4( v: any ): any;

	/**
	 * @deprecated This method has been removed completely.
	 */
	multiplyVector3Array( array: number[] ): number[];

	/**
	 * @deprecated Use {@link Vector3#transformDirection Vector3.transformDirection( matrix )} instead.
	 */
	rotateAxis( v: any ): void;

	/**
	 * @deprecated Use {@link Vector3#applyMatrix4 vector.applyMatrix4( matrix )} instead.
	 */
	crossVector( v: any ): void;

	/**
	 * @deprecated Use {@link Matrix4#toArray .toArray()} instead.
	 */
	flattenToArrayOffset( array: number[], offset: number ): number[];

	/**
	 * @deprecated Use {@link Matrix4#invert .invert()} instead.
	 */
	getInverse( matrix: Matrix ): Matrix;

}
import { Matrix4 } from './Matrix4';
import { Quaternion } from './Quaternion';
import { Vector3 } from './Vector3';

export class Euler {

	constructor( x?: number, y?: number, z?: number, order?: string );

	/**
	 * @default 0
	 */
	x: number;

	/**
	 * @default 0
	 */
	y: number;

	/**
	 * @default 0
	 */
	z: number;

	/**
	 * @default THREE.Euler.DefaultOrder
	 */
	order: string;
	readonly isEuler: true;

	_onChangeCallback: Function;

	set( x: number, y: number, z: number, order?: string ): Euler;
	clone(): Euler;
	copy( euler: Euler ): this;
	setFromRotationMatrix( m: Matrix4, order?: string ): Euler;
	setFromQuaternion( q: Quaternion, order?: string ): Euler;
	setFromVector3( v: Vector3, order?: string ): Euler;
	reorder( newOrder: string ): Euler;
	equals( euler: Euler ): boolean;
	fromArray( xyzo: any[] ): Euler;
	toArray( array?: number[], offset?: number ): number[];
	toVector3( optionalResult?: Vector3 ): Vector3;
	_onChange( callback: Function ): this;

	static RotationOrders: string[];
	static DefaultOrder: string;

}
import { Euler } from './Euler';
import { Vector3 } from './Vector3';
import { Matrix4 } from './Matrix4';

/**
 * Implementation of a quaternion. This is used for rotating things without incurring in the dreaded gimbal lock issue, amongst other advantages.
 *
 * @example
 * const quaternion = new THREE.Quaternion();
 * quaternion.setFromAxisAngle( new THREE.Vector3( 0, 1, 0 ), Math.PI / 2 );
 * const vector = new THREE.Vector3( 1, 0, 0 );
 * vector.applyQuaternion( quaternion );
 */
export class Quaternion {

	/**
	 * @param x x coordinate
	 * @param y y coordinate
	 * @param z z coordinate
	 * @param w w coordinate
	 */
	constructor( x?: number, y?: number, z?: number, w?: number );

	/**
	 * @default 0
	 */
	x: number;

	/**
	 * @default 0
	 */
	y: number;

	/**
	 * @default 0
	 */
	z: number;

	/**
	 * @default 1
	 */
	w: number;
	readonly isQuaternion: true;

	/**
	 * Sets values of this quaternion.
	 */
	set( x: number, y: number, z: number, w: number ): Quaternion;

	/**
	 * Clones this quaternion.
	 */
	clone(): Quaternion;

	/**
	 * Copies values of q to this quaternion.
	 */
	copy( q: Quaternion ): this;

	/**
	 * Sets this quaternion from rotation specified by Euler angles.
	 */
	setFromEuler( euler: Euler ): Quaternion;

	/**
	 * Sets this quaternion from rotation specified by axis and angle.
	 * Adapted from http://www.euclideanspace.com/maths/geometry/rotations/conversions/angleToQuaternion/index.htm.
	 * Axis have to be normalized, angle is in radians.
	 */
	setFromAxisAngle( axis: Vector3, angle: number ): Quaternion;

	/**
	 * Sets this quaternion from rotation component of m. Adapted from http://www.euclideanspace.com/maths/geometry/rotations/conversions/matrixToQuaternion/index.htm.
	 */
	setFromRotationMatrix( m: Matrix4 ): Quaternion;
	setFromUnitVectors( vFrom: Vector3, vTo: Vector3 ): Quaternion;
	angleTo( q: Quaternion ): number;
	rotateTowards( q: Quaternion, step: number ): Quaternion;

	identity(): Quaternion;
		n12: number,
		n13: number,
		n21: number,
		n22: number,
		n23: number,
		n31: number,
		n32: number,
		n33: number
	): Matrix3;
	identity(): Matrix3;
	clone(): Matrix3;
	copy( m: Matrix3 ): this;
	extractBasis( xAxis: Vector3, yAxis: Vector3, zAxis: Vector3 ): Matrix3;
	setFromMatrix4( m: Matrix4 ): Matrix3;
	multiplyScalar( s: number ): Matrix3;
	determinant(): number;

	/**
	 * Inverts this matrix in place.
	 */
	invert(): Matrix3;
src/core/Object3D.js-150-	setRotationFromEuler: function ( euler ) {
src/core/Object3D.js-151-
src/core/Object3D.js-152-		this.quaternion.setFromEuler( euler, true );
src/core/Object3D.js-153-
src/core/Object3D.js-154-	},
src/core/Object3D.js-155-
src/core/Object3D.js:156:	setRotationFromMatrix: function ( m ) {
src/core/Object3D.js-157-
src/core/Object3D.js-158-		// assumes the upper 3x3 of m is a pure rotation matrix (i.e, unscaled)
src/core/Object3D.js-159-
src/core/Object3D.js-160-		this.quaternion.setFromRotationMatrix( m );
src/core/Object3D.js-161-
src/core/Object3D.js-162-	},
--
src/core/Object3D.d.ts-229-	 */
src/core/Object3D.d.ts-230-	setRotationFromEuler( euler: Euler ): void;
src/core/Object3D.d.ts-231-
src/core/Object3D.d.ts-232-	/**
src/core/Object3D.d.ts-233-	 *
src/core/Object3D.d.ts-234-	 */
src/core/Object3D.d.ts:235:	setRotationFromMatrix( m: Matrix4 ): void;
src/core/Object3D.d.ts-236-
src/core/Object3D.d.ts-237-	/**
src/core/Object3D.d.ts-238-	 *
src/core/Object3D.d.ts-239-	 */
src/core/Object3D.d.ts-240-	setRotationFromQuaternion( q: Quaternion ): void;
src/core/Object3D.d.ts-241-
import { MathUtils } from './MathUtils.js';

class Quaternion {

	constructor( x = 0, y = 0, z = 0, w = 1 ) {

		Object.defineProperty( this, 'isQuaternion', { value: true } );

		this._x = x;
		this._y = y;
		this._z = z;
		this._w = w;

~~~

#### 6. bash

~~~
for l in en zh; do for f in core/Object3D math/Euler math/Quaternion math/Matrix3; do echo "== $l $f"; grep -n "setFromRotationMatrix\|setFromMatrix4\|otationFromMatrix" -B2 -A8 docs/api/$l/$f.html; done; grep -n "<h3>\[method" docs/api/$l/math/Matrix4.html | tail -14; tail -40 docs/api/$l/math/Matrix4.html; done; ls docs/api; git log --oneline -5 -- docs/api/en/math/Matrix4.html; git log --oneline -S"setFromMatrix4" -- src/math test/unit docs | head; grep -rn "setFromRotationMatrix" docs/api/ko docs/api/ar 2>/dev/null; git ls-files build | head
~~~

**Result 6**

~~~
exit code 0, 0.9s
== en core/Object3D
377-		</p>
378-
379:		<h3>[method:null setRotationFromMatrix]( [param:Matrix4 m] )</h3>
380-		<p>
381-			m -- rotate the quaternion by the rotation component of the matrix.<br />
382-
383:			Calls [page:Quaternion.setFromRotationMatrix setFromRotationMatrix]( [page:Matrix4 m])
384-			on the [page:.quaternion].<br /><br />
385-
386-			Note that this assumes that the upper 3x3 of m is a pure rotation matrix (i.e, unscaled).
387-		</p>
388-
389-		<h3>[method:null setRotationFromQuaternion]( [param:Quaternion q] )</h3>
390-		<p>
391-			q -- normalized Quaternion.<br /><br />
== en math/Euler
107-		</p>
108-
109:		<h3>[method:Euler setFromRotationMatrix]( [param:Matrix4 m], [param:String order] )</h3>
110-		<p>
111-		[page:Matrix4 m] - a [page:Matrix4] of which the upper 3x3 of matrix is a pure
112-		[link:https://en.wikipedia.org/wiki/Rotation_matrix rotation matrix] (i.e. unscaled).<br />
113-		[page:.order order] - (optional) a string representing the order that the rotations are applied.<br />
114-
115-		Sets the angles of this euler transform from a pure rotation matrix based on the orientation
116-		specified by order.
117-		</p>
== en math/Quaternion
177-		<p>Sets this quaternion from the rotation specified by [page:Euler] angle.</p>
178-
179:		<h3>[method:Quaternion setFromRotationMatrix]( [param:Matrix4 m] )</h3>
180-		<p>
181-		[page:Matrix4 m] - a [page:Matrix4] of which the upper 3x3 of matrix is a pure
182-		[link:https://en.wikipedia.org/wiki/Rotation_matrix rotation matrix] (i.e. unscaled).<br />
183-		Sets this quaternion from rotation component of [page:Matrix4 m].<br />
184-		Adapted from the method [link:http://www.euclideanspace.com/maths/geometry/rotations/conversions/matrixToQuaternion/index.htm here].
185-		</p>
186-
187-		<h3>[method:Quaternion setFromUnitVectors]( [param:Vector3 vFrom], [param:Vector3 vTo] )</h3>
== en math/Matrix3
159-		<p>Pre-multiplies this matrix by [page:Matrix3 m].</p>
160-
161:		<h3>[method:this setFromMatrix4]( [param:Matrix4 m] )</h3>
162-		<p>Set this matrx to the upper 3x3 matrix of the Matrix4 [page:Matrix4 m].</p>
163-
164-		<h3>[method:this setUvTransform]( [param:Float tx], [param:Float ty], [param:Float sx], [param:Float sy], [param:Float rotation], [param:Float cx], [param:Float cy] )</h3>
165-		<p>
166-		[page:Float tx] - offset x<br />
167-		[page:Float ty] - offset y<br />
168-		[page:Float sx] - repeat x<br />
169-		[page:Float sy] - repeat y<br />
291:		<h3>[method:this makeRotationZ]( [param:Float theta] )</h3>
305:		<h3>[method:this makeScale]( [param:Float x], [param:Float y], [param:Float z] )</h3>
320:		<h3>[method:this makeShear]( [param:Float x], [param:Float y], [param:Float z] )</h3>
335:		<h3>[method:this makeTranslation]( [param:Float x], [param:Float y], [param:Float z] )</h3>
350:		<h3>[method:this multiply]( [param:Matrix4 m] )</h3>
353:		<h3>[method:this multiplyMatrices]( [param:Matrix4 a], [param:Matrix4 b] )</h3>
356:		<h3>[method:this multiplyScalar]( [param:Float s] )</h3>
359:		<h3>[method:this premultiply]( [param:Matrix4 m] )</h3>
362:		<h3>[method:this scale]( [param:Vector3 v] )</h3>
365:		<h3>[method:this set]( [param:Float n11], [param:Float n12], [param:Float n13], [param:Float n14], [param:Float n21], [param:Float n22], [param:Float n23], [param:Float n24], [param:Float n31], [param:Float n32], [param:Float n33], [param:Float n34], [param:Float n41], [param:Float n42], [param:Float n43], [param:Float n44] )</h3>
371:		<h3>[method:this setPosition]( [param:Vector3 v] )</h3>
372:		<h3>[method:this setPosition]( [param:Float x], [param:Float y], [param:Float z] ) // optional API</h3>
391:		<h3>[method:Array toArray]( [param:Array array], [param:Integer offset] )</h3>
400:		<h3>[method:this transpose]()</h3>

		<h3>[method:this setPosition]( [param:Vector3 v] )</h3>
		<h3>[method:this setPosition]( [param:Float x], [param:Float y], [param:Float z] ) // optional API</h3>
		<p>
			Sets the position component for this matrix from vector [page:Vector3 v], without affecting the
			rest of the matrix - i.e. if the matrix is currently:
<code>
a, b, c, d,
e, f, g, h,
i, j, k, l,
m, n, o, p
</code>
This becomes:
<code>
a, b, c, v.x,
e, f, g, v.y,
i, j, k, v.z,
m, n, o, p
</code>
		</p>

		<h3>[method:Array toArray]( [param:Array array], [param:Integer offset] )</h3>
		<p>
		[page:Array array] - (optional) array to store the resulting vector in.<br />
		[page:Integer offset] - (optional) offset in the array at which to put the result.<br /><br />

		Writes the elements of this matrix to an array in
		[link:https://en.wikipedia.org/wiki/Row-_and_column-major_order#Column-major_order column-major] format.
		</p>

		<h3>[method:this transpose]()</h3>
		<p>[link:https://en.wikipedia.org/wiki/Transpose Transposes] this matrix.</p>

		<h2>Source</h2>

		<p>
			[link:https://github.com/mrdoob/three.js/blob/master/src/[path].js src/[path].js]
		</p>
	</body>
</html>
== zh core/Object3D
347-	</p>
348-
349:	<h3>[method:null setRotationFromMatrix]( [param:Matrix4 m] )</h3>
350-	<p>
351-		m -- 通过该矩阵中的旋转分量来旋转四元数。<br />
352-
353:		调用[page:.quaternion]中的[page:Quaternion.setFromRotationMatrix setFromRotationMatrix]( [page:Matrix4 m])。
354-		<br /><br />
355-
356-		请注意，这里假设m上的3x3矩阵是一个纯旋转矩阵（即未缩放的矩阵）。
357-	</p>
358-
359-	<h3>[method:null setRotationFromQuaternion]( [param:Quaternion q] )</h3>
360-	<p>
361-		q -- 标准化的四元数。<br /><br />
== zh math/Euler
102-		</p>
103-
104:		<h3>[method:Euler setFromRotationMatrix]( [param:Matrix4 m], [param:String order])</h3>
105-		<p>
106-		[page:Matrix4 m] - [page:Matrix4] 矩阵上面的3x3部分是一个纯旋转矩阵[link:https://en.wikipedia.org/wiki/Rotation_matrix rotation matrix]
107-		（也就是不发生缩放）<br />
108-		[page:.order order] - (可选参数) 表示旋转顺序的字符串。<br />
109-
110-		使用基于 [page:.order order] 顺序的纯旋转矩阵来设置当前欧拉角。
111-		</p>
112-
== zh math/Quaternion
173-		<p>从由 [page:Euler] 角所给定的旋转来设置该四元数。</p>
174-
175:		<h3>[method:Quaternion setFromRotationMatrix]( [param:Matrix4 m] )</h3>
176-		<p>
177-		从[page:Matrix4 m]的旋转分量中来设置该四元数。<br />
178-		改编自 [link:http://www.euclideanspace.com/maths/geometry/rotations/conversions/matrixToQuaternion/index.htm here] 所概述的方法。
179-		</p>
180-
181-		<h3>[method:Quaternion setFromUnitVectors]( [param:Vector3 vFrom], [param:Vector3 vTo] )</h3>
182-		<p>
183-		Sets this quaternion to the rotation required to rotate direction vector [page:Vector3 vFrom] to
== zh math/Matrix3
153-		<p>将矩阵[page:Matrix3 m]乘以当前矩阵。</p>
154-
155:		<h3>[method:this setFromMatrix4]( [param:Matrix4 m] )</h3>
156-		<p>将当前矩阵设置为4X4矩阵[page:Matrix4 m]左上3X3</p>
157-
158-		<h3>[method:this setUvTransform]( [param:Float tx], [param:Float ty], [param:Float sx], [param:Float sy], [param:Float rotation], [param:Float cx], [param:Float cy] )</h3>
159-		<p>
160-		[page:Float tx] - x偏移量<br />
161-		[page:Float ty] - y偏移量<br />
162-		[page:Float sx] - x方向的重复比例<br />
163-		[page:Float sy] - y方向的重复比例<br />
275:		<h3>[method:this makeRotationZ]( [param:Float theta] )</h3>
289:		<h3>[method:this makeScale]( [param:Float x], [param:Float y], [param:Float z] )</h3>
304:		<h3>[method:this makeShear]( [param:Float x], [param:Float y], [param:Float z] )</h3>
319:		<h3>[method:this makeTranslation]( [param:Float x], [param:Float y], [param:Float z] )</h3>
334:		<h3>[method:this multiply]( [param:Matrix4 m] )</h3>
337:		<h3>[method:this multiplyMatrices]( [param:Matrix4 a], [param:Matrix4 b] )</h3>
340:		<h3>[method:this multiplyScalar]( [param:Float s] )</h3>
343:		<h3>[method:this premultiply]( [param:Matrix4 m] )</h3>
346:		<h3>[method:this scale]( [param:Vector3 v] )</h3>
349:		<h3>[method:this set]( [param:Float n11], [param:Float n12], [param:Float n13], [param:Float n14], [param:Float n21], [param:Float n22], [param:Float n23], [param:Float n24], [param:Float n31], [param:Float n32], [param:Float n33], [param:Float n34], [param:Float n41], [param:Float n42], [param:Float n43], [param:Float n44] )</h3>
354:		<h3>[method:this setPosition]( [param:Vector3 v] )</h3>
355:		<h3>[method:this setPosition]( [param:Float x], [param:Float y], [param:Float z] ) // optional API</h3>
373:		<h3>[method:Array toArray]( [param:Array array], [param:Integer offset] )</h3>
381:		<h3>[method:this transpose]()</h3>
			以行优先的格式将传入的数值设置给该矩阵中的元素[page:.elements elements]。
		</p>

		<h3>[method:this setPosition]( [param:Vector3 v] )</h3>
		<h3>[method:this setPosition]( [param:Float x], [param:Float y], [param:Float z] ) // optional API</h3>
		<p>
			取传入参数[param:Vector3 v]中值设置该矩阵的位置分量，不影响该矩阵的其余部分——即，如果该矩阵当前为:
<code>
a, b, c, d,
e, f, g, h,
i, j, k, l,
m, n, o, p
</code>
变成:
<code>
a, b, c, v.x,
e, f, g, v.y,
i, j, k, v.z,
m, n, o, p
</code>
		</p>

		<h3>[method:Array toArray]( [param:Array array], [param:Integer offset] )</h3>
		<p>
		[page:Array array] - (可选参数) 存储矩阵元素的数组，如果未指定会创建一个新的数组。<br />
		[page:Integer offset] -  (可选参数) 存放矩阵元素数组的偏移量。<br /><br />

		使用列优先[link:https://en.wikipedia.org/wiki/Row-_and_column-major_order#Column-major_order column-major]格式将此矩阵的元素写入数组中。
		</p>

		<h3>[method:this transpose]()</h3>
		<p>将该矩阵转置[link:https://en.wikipedia.org/wiki/Transpose Transposes]。</p>

		<h2>源码（Source）</h2>

		<p>
			[link:https://github.com/mrdoob/three.js/blob/master/src/[path].js src/[path].js]
		</p>
	</body>
</html>
CONTRIBUTING.md
ar
en
ko
zh
cc036ac81 Adjust Matrix4.invert docs
edd27ad62 Matrix4: Add note about non-uniform scale to decompose().
d52afdd2c Matrix3/4: Introduce invert().
d302ce420 Docs: Remove obsolete list.js import.
bf27a80f7 Merge pull request #20396 from FlorentMasson/patch-1
1b31d0c47 docs|kor: AnimationAction translation
600002cf3 docs|kor: animationAction translation
2eb06eeaa add Matrix3 unit tests
23050471d Add all given .d.ts file
3cf7676ec commit first en-zh version
0dbc26619 Removed unit builds.
0d9a07af7 Add mains unit test files and associated builds with rollup
def4c7b8c Add math es6 unit tests
6e18f1c83 Delete old test folder
4b946975f Removed duplicated build.
build/three.js
build/three.min.js
build/three.module.js

~~~

**Assistant**

~~~
Now the tests, before I touch the source.
~~~

#### 7. edit

~~~
{
 "path": "test/unit/src/math/Matrix4.tests.js",
 "old": "\t\tQUnit.test( \"copyPosition\", ( assert ) => {",
 "new": "\t\tQUnit.test( \"setFromMatrix3\", ( assert ) => {\n\n\t\t\tvar a = new Matrix3().set( 0, 1, 2, 3, 4, 5, 6, 7, 8 );\n\t\t\tvar b = new Matrix4().set( 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9 );\n\t\t\tvar c = new Matrix4().set( 0, 1, 2, 0, 3, 4, 5, 0, 6, 7, 8, 0, 0, 0, 0, 1 );\n\n\t\t\tassert.ok( b.setFromMatrix3( a ) === b, \"Returns this\" );\n\t\t\tassert.ok( b.equals( c ), \"Upper 3x3 is set, the rest is identity\" );\n\t\t\tassert.ok( new Matrix3().setFromMatrix4( b ).equals( a ), \"Round trip with Matrix3.setFromMatrix4()\" );\n\n\t\t} );\n\n\t\tQUnit.test( \"copyPosition\", ( assert ) => {"
}
~~~

**Result 7**

~~~
Edited test/unit/src/math/Matrix4.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "test/unit/src/math/Matrix4.tests.js",
 "old": "import { Matrix4 } from '../../../../src/math/Matrix4';\n",
 "new": "import { Matrix3 } from '../../../../src/math/Matrix3';\nimport { Matrix4 } from '../../../../src/math/Matrix4';\n"
}
~~~

**Result 8**

~~~
Edited test/unit/src/math/Matrix4.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "test/unit/src/math/Quaternion.tests.js",
 "old": "import { Matrix4 } from '../../../../src/math/Matrix4';\n",
 "new": "import { Matrix3 } from '../../../../src/math/Matrix3';\nimport { Matrix4 } from '../../../../src/math/Matrix4';\n"
}
~~~

**Result 9**

~~~
Edited test/unit/src/math/Quaternion.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "test/unit/src/math/Quaternion.tests.js",
 "old": "\t\tQUnit.test( \"setFromUnitVectors\", ( assert ) => {",
 "new": "\t\tQUnit.test( \"setFromRotationMatrix (Matrix3)\", ( assert ) => {\n\n\t\t\t// one rotation for each branch: trace > 0, and m11, m22 or m33 being the largest\n\t\t\tvar rotations = [\n\t\t\t\tnew Quaternion(),\n\t\t\t\tnew Quaternion( 0.1, - 0.2, 0.3, 1 ).normalize(),\n\t\t\t\tnew Quaternion( - 9, - 2, 3, - 4 ).normalize(),\n\t\t\t\tnew Quaternion( - 1, - 2, 1, - 1 ).normalize(),\n\t\t\t\tnew Quaternion( 1, 2, 9, 3 ).normalize()\n\t\t\t];\n\n\t\t\tfor ( var i = 0; i < rotations.length; i ++ ) {\n\n\t\t\t\tvar m4 = new Matrix4().makeRotationFromQuaternion( rotations[ i ] );\n\t\t\t\tvar m3 = new Matrix3().setFromMatrix4( m4 );\n\n\t\t\t\tvar a = new Quaternion().setFromRotationMatrix( m3 );\n\t\t\t\tvar b = new Quaternion().setFromRotationMatrix( m4 );\n\n\t\t\t\tassert.ok( a.equals( b ), \"Same result as with Matrix4\" );\n\t\t\t\tassert.ok( Math.abs( Math.abs( a.dot( rotations[ i ] ) ) - 1 ) <= eps, \"Same rotation as the source\" );\n\n\t\t\t}\n\n\t\t\t// the manual conversion from the issue: transposing the matrix inverts the rotation\n\n\t\t\tvar m3arr = m3.elements;\n\t\t\tvar m4 = new Matrix4().fromArray( [\n\t\t\t\tm3arr[ 0 ], m3arr[ 1 ], m3arr[ 2 ], 0,\n\t\t\t\tm3arr[ 3 ], m3arr[ 4 ], m3arr[ 5 ], 0,\n\t\t\t\tm3arr[ 6 ], m3arr[ 7 ], m3arr[ 8 ], 0,\n\t\t\t\t0, 0, 0, 1\n\t\t\t] );\n\t\t\tm4.transpose();\n\t\t\tvar q = new Quaternion().setFromRotationMatrix( m4 );\n\t\t\tvar q2 = new Quaternion().setFromRotationMatrix( m3.clone().transpose() );\n\t\t\tassert.ok( q.equals( q2 ), \"Same result as the manual conversion\" );\n\n\t\t\tvar c = new Quaternion();\n\t\t\tc._onChange( function () {\n\n\t\t\t\tassert.step( \"onChange called\" );\n\n\t\t\t} );\n\t\t\tassert.ok( c.setFromRotationMatrix( m3 ) === c, \"Returns this\" );\n\t\t\tassert.verifySteps( [ \"onChange called\" ] );\n\n\t\t} );\n\n\t\tQUnit.test( \"setFromUnitVectors\", ( assert ) => {"
}
~~~

**Result 10**

~~~
Edited test/unit/src/math/Quaternion.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "test/unit/src/math/Euler.tests.js",
 "old": "import { Matrix4 } from '../../../../src/math/Matrix4';\n",
 "new": "import { Matrix3 } from '../../../../src/math/Matrix3';\nimport { Matrix4 } from '../../../../src/math/Matrix4';\n"
}
~~~

**Result 11**

~~~
Edited test/unit/src/math/Euler.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "test/unit/src/math/Euler.tests.js",
 "old": "\t\tQUnit.test( \"reorder\", ( assert ) => {",
 "new": "\t\tQUnit.test( \"setFromRotationMatrix (Matrix3)\", ( assert ) => {\n\n\t\t\tfor ( var i = 0; i < Euler.RotationOrders.length; i ++ ) {\n\n\t\t\t\tvar order = Euler.RotationOrders[ i ];\n\n\t\t\t\t// regular angles, then gimbal lock on each axis\n\n\t\t\t\tvar testValues = [\n\t\t\t\t\tnew Euler( 0, 0, 0, order ),\n\t\t\t\t\tnew Euler( 0.1, - 0.3, 0.25, order ),\n\t\t\t\t\tnew Euler( Math.PI / 2, 0.2, 0.3, order ),\n\t\t\t\t\tnew Euler( 0.2, Math.PI / 2, 0.3, order ),\n\t\t\t\t\tnew Euler( 0.2, 0.3, Math.PI / 2, order )\n\t\t\t\t];\n\n\t\t\t\tfor ( var j = 0; j < testValues.length; j ++ ) {\n\n\t\t\t\t\tvar m4 = new Matrix4().makeRotationFromEuler( testValues[ j ] );\n\t\t\t\t\tvar m3 = new Matrix3().setFromMatrix4( m4 );\n\n\t\t\t\t\tvar a = new Euler().setFromRotationMatrix( m3, order );\n\t\t\t\t\tvar b = new Euler().setFromRotationMatrix( m4, order );\n\t\t\t\t\tassert.ok( a.equals( b ), order + \": same result as with Matrix4\" );\n\n\t\t\t\t}\n\n\t\t\t\tvar c = new Euler( 0, 0, 0, order );\n\t\t\t\tm3.setFromMatrix4( m4.makeRotationFromEuler( testValues[ 1 ] ) );\n\t\t\t\tc.setFromRotationMatrix( m3 );\n\t\t\t\tassert.ok( eulerEquals( c, testValues[ 1 ] ), order + \": correct angles\" );\n\t\t\t\tassert.strictEqual( c.order, order, order + \": current order is the default\" );\n\n\t\t\t}\n\n\t\t\tvar d = new Euler();\n\t\t\td._onChange( function () {\n\n\t\t\t\tassert.step( \"onChange called\" );\n\n\t\t\t} );\n\t\t\td.setFromRotationMatrix( m3, 'XYZ', false );\n\t\t\tassert.verifySteps( [], \"No callback if update is false\" );\n\t\t\tassert.ok( d.setFromRotationMatrix( m3 ) === d, \"Returns this\" );\n\t\t\tassert.verifySteps( [ \"onChange called\" ] );\n\n\t\t} );\n\n\t\tQUnit.test( \"reorder\", ( assert ) => {"
}
~~~

**Result 12**

~~~
Edited test/unit/src/math/Euler.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "test/unit/src/core/Object3D.tests.js",
 "old": "\t\t\tassert.numEqual( euler.x * RadToDeg, 45, \"Correct rotation angle\" );\n\n\t\t} );\n\n\t\tQUnit.test( \"setRotationFromQuaternion\", ( assert ) => {",
 "new": "\t\t\tassert.numEqual( euler.x * RadToDeg, 45, \"Correct rotation angle\" );\n\n\t\t\tvar b = new Object3D();\n\t\t\tb.setRotationFromMatrix( new Matrix3().setFromMatrix4( m ) );\n\t\t\tassert.ok( b.quaternion.equals( a.quaternion ), \"Matrix3: same rotation as with Matrix4\" );\n\n\t\t} );\n\n\t\tQUnit.test( \"setRotationFromQuaternion\", ( assert ) => {"
}
~~~

**Result 13**

~~~
Edited test/unit/src/core/Object3D.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "test/unit/src/core/Object3D.tests.js",
 "old": "import { Matrix4 } from '../../../../src/math/Matrix4';\n",
 "new": "import { Matrix3 } from '../../../../src/math/Matrix3';\nimport { Matrix4 } from '../../../../src/math/Matrix4';\n"
}
~~~

**Result 14**

~~~
Edited test/unit/src/core/Object3D.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "npm run test-unit > /tmp/before.txt 2>&1; grep -E \"^not ok|^# |rror\" /tmp/before.txt | grep -v \"# TODO\" | head -40",
 "timeout_s": 600
}
~~~

**Result 15**

~~~
exit code 0, 9.5s
not ok 268 Source > Core > Clock > clock with performance
  stack: ReferenceError: self is not defined
not ok 359 Source > Core > Object3D > setRotationFromMatrix
  stack: TypeError: Cannot read properties of undefined (reading 'length')
  stack: TypeError: Cannot read properties of undefined (reading 'length')
  stack: TypeError: Cannot read properties of undefined (reading 'length')
not ok 995 Source > Maths > Euler > setFromRotationMatrix (Matrix3)
not ok 1079 Source > Maths > Matrix4 > setFromMatrix3
  stack: TypeError: b.setFromMatrix3 is not a function
not ok 1141 Source > Maths > Quaternion > setFromRotationMatrix (Matrix3)
# pass 715
# skip 0
# todo 932
# fail 5

~~~

**Assistant**

~~~
The new cases fail for the issue's reason. The `Clock` failure is an unrelated environment problem (`self` isn't defined in Node). Now the source, typings and docs.
~~~

#### 16. edit

~~~
{
 "path": "src/math/Quaternion.js",
 "old": "\t\t// assumes the upper 3x3 of m is a pure rotation matrix (i.e, unscaled)\n\n\t\tconst te = m.elements,\n\n\t\t\tm11 = te[ 0 ], m12 = te[ 4 ], m13 = te[ 8 ],\n\t\t\tm21 = te[ 1 ], m22 = te[ 5 ], m23 = te[ 9 ],\n\t\t\tm31 = te[ 2 ], m32 = te[ 6 ], m33 = te[ 10 ],\n",
 "new": "\t\t// m is a Matrix3 or a Matrix4\n\t\t// assumes the upper 3x3 of m is a pure rotation matrix (i.e, unscaled)\n\n\t\tconst te = m.elements,\n\n\t\t\tn = m.isMatrix3 ? 3 : 4, // elements per column\n\n\t\t\tm11 = te[ 0 ], m12 = te[ n ], m13 = te[ 2 * n ],\n\t\t\tm21 = te[ 1 ], m22 = te[ n + 1 ], m23 = te[ 2 * n + 1 ],\n\t\t\tm31 = te[ 2 ], m32 = te[ n + 2 ], m33 = te[ 2 * n + 2 ],\n"
}
~~~

**Result 16**

~~~
Edited src/math/Quaternion.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/math/Euler.js",
 "old": "\t\t// assumes the upper 3x3 of m is a pure rotation matrix (i.e, unscaled)\n\n\t\tconst te = m.elements;\n\t\tconst m11 = te[ 0 ], m12 = te[ 4 ], m13 = te[ 8 ];\n\t\tconst m21 = te[ 1 ], m22 = te[ 5 ], m23 = te[ 9 ];\n\t\tconst m31 = te[ 2 ], m32 = te[ 6 ], m33 = te[ 10 ];\n",
 "new": "\t\t// m is a Matrix3 or a Matrix4\n\t\t// assumes the upper 3x3 of m is a pure rotation matrix (i.e, unscaled)\n\n\t\tconst te = m.elements;\n\t\tconst n = m.isMatrix3 ? 3 : 4; // elements per column\n\t\tconst m11 = te[ 0 ], m12 = te[ n ], m13 = te[ 2 * n ];\n\t\tconst m21 = te[ 1 ], m22 = te[ n + 1 ], m23 = te[ 2 * n + 1 ];\n\t\tconst m31 = te[ 2 ], m32 = te[ n + 2 ], m33 = te[ 2 * n + 2 ];\n"
}
~~~

**Result 17**

~~~
Edited src/math/Euler.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/math/Matrix4.js",
 "old": "\textractBasis( xAxis, yAxis, zAxis ) {",
 "new": "\tsetFromMatrix3( m ) {\n\n\t\tconst me = m.elements;\n\n\t\tthis.set(\n\n\t\t\tme[ 0 ], me[ 3 ], me[ 6 ], 0,\n\t\t\tme[ 1 ], me[ 4 ], me[ 7 ], 0,\n\t\t\tme[ 2 ], me[ 5 ], me[ 8 ], 0,\n\t\t\t0, 0, 0, 1\n\n\t\t);\n\n\t\treturn this;\n\n\t}\n\n\textractBasis( xAxis, yAxis, zAxis ) {"
}
~~~

**Result 18**

~~~
Edited src/math/Matrix4.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/math/Matrix4.d.ts",
 "old": "import { Matrix } from './Matrix3';",
 "new": "import { Matrix, Matrix3 } from './Matrix3';"
}
~~~

**Result 19**

~~~
Edited src/math/Matrix4.d.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/math/Matrix4.d.ts",
 "old": "\tcopyPosition( m: Matrix4 ): Matrix4;\n",
 "new": "\tcopyPosition( m: Matrix4 ): Matrix4;\n\n\t/**\n\t * Sets the upper 3x3 elements of this matrix to the values of m and the remaining elements to those of the identity matrix.\n\t */\n\tsetFromMatrix3( m: Matrix3 ): Matrix4;\n"
}
~~~

**Result 20**

~~~
Edited src/math/Matrix4.d.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/math/Euler.d.ts",
 "old": "\tsetFromRotationMatrix( m: Matrix4, order",
 "new": "\tsetFromRotationMatrix( m: Matrix3 | Matrix4, order"
}
~~~

**Result 21**

~~~
Edited src/math/Euler.d.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/math/Euler.d.ts",
 "old": "import { Matrix4 } from './Matrix4';",
 "new": "import { Matrix3 } from './Matrix3';\nimport { Matrix4 } from './Matrix4';"
}
~~~

**Result 22**

~~~
Edited src/math/Euler.d.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/math/Quaternion.d.ts",
 "old": "\tsetFromRotationMatrix( m: Matrix4 )",
 "new": "\tsetFromRotationMatrix( m: Matrix3 | Matrix4 )"
}
~~~

**Result 23**

~~~
Edited src/math/Quaternion.d.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/math/Quaternion.d.ts",
 "old": "import { Matrix4 } from './Matrix4';",
 "new": "import { Matrix3 } from './Matrix3';\nimport { Matrix4 } from './Matrix4';"
}
~~~

**Result 24**

~~~
Edited src/math/Quaternion.d.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/core/Object3D.d.ts",
 "old": "\tsetRotationFromMatrix( m: Matrix4 )",
 "new": "\tsetRotationFromMatrix( m: Matrix3 | Matrix4 )"
}
~~~

**Result 25**

~~~
Edited src/core/Object3D.d.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "docs/api/en/math/Euler.html",
 "old": "\t\t[page:Matrix4 m] - a [page:Matrix4] of which the upper 3x3 of matrix is a pure\n\t\t[link:https://en.wikipedia.org/wiki/Rotation_matrix rotation matrix] (i.e. unscaled).<br />",
 "new": "\t\t[page:Matrix4 m] - a [page:Matrix4] of which the upper 3x3 of matrix is a pure\n\t\t[link:https://en.wikipedia.org/wiki/Rotation_matrix rotation matrix] (i.e. unscaled),\n\t\tor a [page:Matrix3] that is a pure rotation matrix.<br />"
}
~~~

**Result 26**

~~~
Edited docs/api/en/math/Euler.html (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "docs/api/en/math/Quaternion.html",
 "old": "\t\t[link:https://en.wikipedia.org/wiki/Rotation_matrix rotation matrix] (i.e. unscaled).<br />\n\t\tSets",
 "new": "\t\t[link:https://en.wikipedia.org/wiki/Rotation_matrix rotation matrix] (i.e. unscaled),\n\t\tor a [page:Matrix3] that is a pure rotation matrix.<br />\n\t\tSets"
}
~~~

**Result 27**

~~~
Edited docs/api/en/math/Quaternion.html (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "docs/api/en/core/Object3D.html",
 "old": "\t\t\tNote that this assumes that the upper 3x3 of m is a pure rotation matrix (i.e, unscaled).\n\t\t</p>\n\n\t\t<h3>[method:null setRotationFromQuaternion]",
 "new": "\t\t\tNote that this assumes that the upper 3x3 of m is a pure rotation matrix (i.e, unscaled).\n\t\t\tA [page:Matrix3] is accepted as well.\n\t\t</p>\n\n\t\t<h3>[method:null setRotationFromQuaternion]"
}
~~~

**Result 28**

~~~
Edited docs/api/en/core/Object3D.html (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "docs/api/en/math/Matrix4.html",
 "old": "\t\t<h3>[method:this setPosition]( [param:Vector3 v] )</h3>",
 "new": "\t\t<h3>[method:this setFromMatrix3]( [param:Matrix3 m] )</h3>\n\t\t<p>\n\t\t\tSets the upper 3x3 elements of this matrix to the values of the Matrix3 [page:Matrix3 m]\n\t\t\tand the remaining elements to those of the identity matrix.\n\t\t</p>\n\n\t\t<h3>[method:this setPosition]( [param:Vector3 v] )</h3>"
}
~~~

**Result 29**

~~~
Edited docs/api/en/math/Matrix4.html (1 replacement(s)).
~~~

#### 30. bash

~~~
grep -n "Matrix[34]'" src/core/Object3D.d.ts
~~~

**Result 30**

~~~
exit code 0, 0.2s
4:import { Matrix4 } from './../math/Matrix4';
5:import { Matrix3 } from './../math/Matrix3';

~~~

#### 31. bash

~~~
{
 "command": "npm run test-lint 2>&1 | tail -15; npx tsc -p utils/build/tsconfig-examples.lint.json | tail; npm run test-unit > /tmp/after.txt 2>&1; grep -E \"^not ok|^# |rror|\\(Matrix3\\)|setFromMatrix3|setRotationFromMatrix\" /tmp/after.txt; git status --short; git diff --stat -- src docs",
 "timeout_s": 900
}
~~~

**Result 31**

~~~
exit code 0, 24.7s

> three@0.124.0 test-lint
> eslint src --ext js --ext ts && tsc -p utils/build/tsconfig.lint.json

examples/jsm/modifiers/CurveModifier.d.ts(21,73): error TS2314: Generic type 'Curve<T>' requires 1 type argument(s).
examples/jsm/modifiers/CurveModifier.d.ts(25,17): error TS7010: 'modifyShader', which lacks return-type annotation, implicitly has an 'any' return type.
examples/jsm/modifiers/CurveModifier.d.ts(35,2): error TS7010: 'updateCurve', which lacks return-type annotation, implicitly has an 'any' return type.
examples/jsm/modifiers/CurveModifier.d.ts(35,37): error TS2314: Generic type 'Curve<T>' requires 1 type argument(s).
examples/jsm/modifiers/CurveModifier.d.ts(36,2): error TS7010: 'moveAlongCurve', which lacks return-type annotation, implicitly has an 'any' return type.
examples/jsm/modifiers/CurveModifier.d.ts(47,2): error TS7010: 'moveIndividualAlongCurve', which lacks return-type annotation, implicitly has an 'any' return type.
examples/jsm/modifiers/CurveModifier.d.ts(48,2): error TS7010: 'setCurve', which lacks return-type annotation, implicitly has an 'any' return type.
examples/jsm/modifiers/TessellateModifier.d.ts(9,26): error TS1039: Initializers are not allowed in ambient contexts.
examples/jsm/modifiers/TessellateModifier.d.ts(10,26): error TS1039: Initializers are not allowed in ambient contexts.
examples/jsm/modifiers/TessellateModifier.d.ts(11,21): error TS1039: Initializers are not allowed in ambient contexts.
not ok 25 # TODO Source > Animation > AnimationAction > stopFading
not ok 26 # TODO Source > Animation > AnimationAction > setEffectiveTimeScale
not ok 27 # TODO Source > Animation > AnimationAction > getEffectiveTimeScale
not ok 28 # TODO Source > Animation > AnimationAction > setDuration
not ok 29 # TODO Source > Animation > AnimationAction > syncWith
not ok 30 # TODO Source > Animation > AnimationAction > halt
not ok 31 # TODO Source > Animation > AnimationAction > warp
not ok 32 # TODO Source > Animation > AnimationAction > stopWarping
not ok 36 # TODO Source > Animation > AnimationClip > Instancing
not ok 37 # TODO Source > Animation > AnimationClip > parse
not ok 38 # TODO Source > Animation > AnimationClip > toJSON
not ok 39 # TODO Source > Animation > AnimationClip > CreateFromMorphTargetSequence
not ok 40 # TODO Source > Animation > AnimationClip > findByName
not ok 41 # TODO Source > Animation > AnimationClip > CreateClipsFromMorphTargetSequences
not ok 42 # TODO Source > Animation > AnimationClip > parseAnimation
not ok 43 # TODO Source > Animation > AnimationClip > resetDuration
not ok 44 # TODO Source > Animation > AnimationClip > trim
not ok 45 # TODO Source > Animation > AnimationClip > optimize
not ok 46 # TODO Source > Animation > AnimationClip > validate
not ok 47 # TODO Source > Animation > AnimationMixer > Extending
not ok 48 # TODO Source > Animation > AnimationMixer > Instancing
not ok 49 # TODO Source > Animation > AnimationMixer > clipAction
not ok 50 # TODO Source > Animation > AnimationMixer > existingAction
not ok 52 # TODO Source > Animation > AnimationMixer > update
not ok 54 # TODO Source > Animation > AnimationMixer > uncacheClip
not ok 55 # TODO Source > Animation > AnimationMixer > uncacheRoot
not ok 56 # TODO Source > Animation > AnimationMixer > uncacheAction
not ok 57 # TODO Source > Animation > AnimationObjectGroup > Instancing
not ok 58 # TODO Source > Animation > AnimationObjectGroup > isAnimationObjectGroup
not ok 59 # TODO Source > Animation > AnimationObjectGroup > add
not ok 60 # TODO Source > Animation > AnimationObjectGroup > remove
not ok 61 # TODO Source > Animation > AnimationObjectGroup > uncache
not ok 63 # TODO Source > Animation > AnimationUtils > arraySlice
not ok 64 # TODO Source > Animation > AnimationUtils > convertArray
not ok 65 # TODO Source > Animation > AnimationUtils > isTypedArray
not ok 66 # TODO Source > Animation > AnimationUtils > getKeyframeOrder
not ok 67 # TODO Source > Animation > AnimationUtils > sortedArray
not ok 68 # TODO Source > Animation > AnimationUtils > flattenJSON
not ok 69 # TODO Source > Animation > KeyframeTrack > Instancing
not ok 70 # TODO Source > Animation > KeyframeTrack > toJSON
not ok 71 # TODO Source > Animation > KeyframeTrack > TimeBufferType
not ok 72 # TODO Source > Animation > KeyframeTrack > ValueBufferType
not ok 73 # TODO Source > Animation > KeyframeTrack > DefaultInterpolation
not ok 74 # TODO Source > Animation > KeyframeTrack > InterpolantFactoryMethodDiscrete
not ok 75 # TODO Source > Animation > KeyframeTrack > InterpolantFactoryMethodLinear
not ok 76 # TODO Source > Animation > KeyframeTrack > InterpolantFactoryMethodSmooth
not ok 77 # TODO Source > Animation > KeyframeTrack > setInterpolation
not ok 78 # TODO Source > Animation > KeyframeTrack > getInterpolation
not ok 79 # TODO Source > Animation > KeyframeTrack > getValueSize
not ok 80 # TODO Source > Animation > KeyframeTrack > shift
not ok 81 # TODO Source > Animation > KeyframeTrack > scale
not ok 82 # TODO Source > Animation > KeyframeTrack > trim
not ok 85 # TODO Source > Animation > PropertyBinding > Instancing
not ok 86 # TODO Source > Animation > PropertyBinding > Composite
not ok 87 # TODO Source > Animation > PropertyBinding > create
not ok 90 # TODO Source > Animation > PropertyBinding > findNode
not ok 91 # TODO Source > Animation > PropertyBinding > BindingType
not ok 92 # TODO Source > Animation > PropertyBinding > Versioning
not ok 93 # TODO Source > Animation > PropertyBinding > GetterByBindingType
not ok 94 # TODO Source > Animation > PropertyBinding > SetterByBindingTypeAndVersioning
not ok 95 # TODO Source > Animation > PropertyBinding > getValue
not ok 97 # TODO Source > Animation > PropertyBinding > bind
not ok 98 # TODO Source > Animation > PropertyBinding > unbind
not ok 99 # TODO Source > Animation > PropertyMixer > Instancing
not ok 100 # TODO Source > Animation > PropertyMixer > accumulate
not ok 101 # TODO Source > Animation > PropertyMixer > apply
not ok 102 # TODO Sour
...[48703 characters omitted]...
ilities > maxFragmentUniforms
not ok 1523 # TODO Source > Renderers > WebGL > WebGLCapabilities > vertexTextures
not ok 1524 # TODO Source > Renderers > WebGL > WebGLCapabilities > floatFragmentTextures
not ok 1525 # TODO Source > Renderers > WebGL > WebGLCapabilities > floatVertexTextures
not ok 1526 # TODO Source > Renderers > WebGL > WebGLClipping > Instancing
not ok 1527 # TODO Source > Renderers > WebGL > WebGLClipping > init
not ok 1528 # TODO Source > Renderers > WebGL > WebGLClipping > beginShadows
not ok 1529 # TODO Source > Renderers > WebGL > WebGLClipping > endShadows
not ok 1530 # TODO Source > Renderers > WebGL > WebGLClipping > setState
not ok 1531 # TODO Source > Renderers > WebGL > WebGLExtensions > Instancing
not ok 1532 # TODO Source > Renderers > WebGL > WebGLExtensions > get
not ok 1533 # TODO Source > Renderers > WebGL > WebGLGeometries > Instancing
not ok 1534 # TODO Source > Renderers > WebGL > WebGLGeometries > get
not ok 1535 # TODO Source > Renderers > WebGL > WebGLGeometries > update
not ok 1536 # TODO Source > Renderers > WebGL > WebGLGeometries > getWireframeAttribute
not ok 1537 # TODO Source > Renderers > WebGL > WebGLIndexedBufferRenderer > Instancing
not ok 1538 # TODO Source > Renderers > WebGL > WebGLIndexedBufferRenderer > setMode
not ok 1539 # TODO Source > Renderers > WebGL > WebGLIndexedBufferRenderer > setIndex
not ok 1540 # TODO Source > Renderers > WebGL > WebGLIndexedBufferRenderer > render
not ok 1541 # TODO Source > Renderers > WebGL > WebGLIndexedBufferRenderer > renderInstances
not ok 1542 # TODO Source > Renderers > WebGL > WebGLLights > Instancing
not ok 1543 # TODO Source > Renderers > WebGL > WebGLLights > setup
not ok 1544 # TODO Source > Renderers > WebGL > WebGLLights > state
not ok 1545 # TODO Source > Renderers > WebGL > WebGLMorphtargets > Instancing
not ok 1546 # TODO Source > Renderers > WebGL > WebGLMorphtargets > update
not ok 1547 # TODO Source > Renderers > WebGL > WebGLObjects > Instancing
not ok 1548 # TODO Source > Renderers > WebGL > WebGLObjects > update
not ok 1549 # TODO Source > Renderers > WebGL > WebGLObjects > clear
not ok 1550 # TODO Source > Renderers > WebGL > WebGLProgram > Instancing
not ok 1551 # TODO Source > Renderers > WebGL > WebGLProgram > uniforms
not ok 1552 # TODO Source > Renderers > WebGL > WebGLProgram > attributes
not ok 1553 # TODO Source > Renderers > WebGL > WebGLProgram > getUniforms
not ok 1554 # TODO Source > Renderers > WebGL > WebGLProgram > getAttributes
not ok 1555 # TODO Source > Renderers > WebGL > WebGLProgram > destroy
not ok 1556 # TODO Source > Renderers > WebGL > WebGLPrograms > Instancing
not ok 1557 # TODO Source > Renderers > WebGL > WebGLPrograms > getParameters
not ok 1558 # TODO Source > Renderers > WebGL > WebGLPrograms > getProgramCode
not ok 1559 # TODO Source > Renderers > WebGL > WebGLPrograms > acquireProgram
not ok 1560 # TODO Source > Renderers > WebGL > WebGLPrograms > releaseProgram
not ok 1561 # TODO Source > Renderers > WebGL > WebGLPrograms > programs
not ok 1562 # TODO Source > Renderers > WebGL > WebGLProperties > Instancing
not ok 1563 # TODO Source > Renderers > WebGL > WebGLProperties > get
not ok 1564 # TODO Source > Renderers > WebGL > WebGLProperties > remove
not ok 1565 # TODO Source > Renderers > WebGL > WebGLProperties > clear
not ok 1571 # TODO Source > Renderers > WebGL > WebGLShader > Instancing
not ok 1572 # TODO Source > Renderers > WebGL > WebGLShadowMap > Instancing
not ok 1573 # TODO Source > Renderers > WebGL > WebGLShadowMap > render
not ok 1574 # TODO Source > Renderers > WebGL > WebGLState > Instancing
not ok 1575 # TODO Source > Renderers > WebGL > WebGLState > buffers
not ok 1576 # TODO Source > Renderers > WebGL > WebGLState > initAttributes
not ok 1577 # TODO Source > Renderers > WebGL > WebGLState > enableAttribute
not ok 1578 # TODO Source > Renderers > WebGL > WebGLState > enableAttributeAndDivisor
not ok 1579 # TODO Source > Renderers > WebGL > WebGLState > disableUnusedAttributes
not ok 1580 # TODO Source > Renderers > WebGL > WebGLState > enable
not ok 1581 # TODO Source > Renderers > WebGL > WebGLState > disable
not ok 1582 # TODO Source > Renderers > WebGL > WebGLState > getCompressedTextureFormats
not ok 1583 # TODO Source > Renderers > WebGL > WebGLState > useProgram
not ok 1584 # TODO Source > Renderers > WebGL > WebGLState > setBlending
not ok 1585 # TODO Source > Renderers > WebGL > WebGLState > setMaterial
not ok 1586 # TODO Source > Renderers > WebGL > WebGLState > setFlipSided
not ok 1587 # TODO Source > Renderers > WebGL > WebGLState > setCullFace
not ok 1588 # TODO Source > Renderers > WebGL > WebGLState > setLineWidth
not ok 1589 # TODO Source > Renderers > WebGL > WebGLState > setPolygonOffset
not ok 1590 # TODO Source > Renderers > WebGL > WebGLState > setScissorTest
not ok 1591 # TODO Source > Renderers > WebGL > WebGLState > activeTexture
not ok 1592 # TODO Source > Renderers > WebGL > WebGLState > bindTexture
not ok 1593 # TODO Source > Renderers > WebGL > WebGLState > compressedTexImage2D
not ok 1594 # TODO Source > Renderers > WebGL > WebGLState > texImage2D
not ok 1595 # TODO Source > Renderers > WebGL > WebGLState > scissor
not ok 1596 # TODO Source > Renderers > WebGL > WebGLState > viewport
not ok 1597 # TODO Source > Renderers > WebGL > WebGLState > reset
not ok 1598 # TODO Source > Renderers > WebGL > WebGLTextures > Instancing
not ok 1599 # TODO Source > Renderers > WebGL > WebGLTextures > setTexture2D
not ok 1600 # TODO Source > Renderers > WebGL > WebGLTextures > setTextureCube
not ok 1601 # TODO Source > Renderers > WebGL > WebGLTextures > setTextureCubeDynamic
not ok 1602 # TODO Source > Renderers > WebGL > WebGLTextures > setupRenderTarget
not ok 1603 # TODO Source > Renderers > WebGL > WebGLTextures > updateRenderTargetMipmap
not ok 1604 # TODO Source > Renderers > WebGL > WebGLUniforms > Instancing
not ok 1605 # TODO Source > Renderers > WebGL > WebGLUniforms > setValue
not ok 1606 # TODO Source > Renderers > WebGL > WebGLUniforms > setOptional
not ok 1607 # TODO Source > Renderers > WebGL > WebGLUniforms > upload
not ok 1608 # TODO Source > Renderers > WebGL > WebGLUniforms > seqWithValue
not ok 1609 # TODO Source > Renderers > WebGL > WebGLUtils > Instancing
not ok 1610 # TODO Source > Renderers > WebGL > WebGLUtils > convert
not ok 1611 # TODO Source > Fog > Scene > Extending
not ok 1612 # TODO Source > Fog > Scene > Instancing
not ok 1613 # TODO Source > Fog > Scene > isFog
not ok 1614 # TODO Source > Fog > Scene > clone
not ok 1615 # TODO Source > Fog > Scene > toJSON
not ok 1616 # TODO Source > FoxExp2 > Scene > Extending
not ok 1617 # TODO Source > FoxExp2 > Scene > Instancing
not ok 1618 # TODO Source > FoxExp2 > Scene > isFogExp2
not ok 1619 # TODO Source > FoxExp2 > Scene > clone
not ok 1620 # TODO Source > FoxExp2 > Scene > toJSON
not ok 1621 # TODO Source > Scenes > Scene > Extending
not ok 1622 # TODO Source > Scenes > Scene > Instancing
not ok 1623 # TODO Source > Scenes > Scene > isScene
not ok 1624 # TODO Source > Scenes > Scene > copy
not ok 1625 # TODO Source > Scenes > Scene > toJSON
not ok 1626 # TODO Source > Textures > CanvasTexture > Extending
not ok 1627 # TODO Source > Textures > CanvasTexture > Instancing
not ok 1628 # TODO Source > Textures > CanvasTexture > isCanvasTexture
not ok 1629 # TODO Source > Textures > CompressedTexture > Extending
not ok 1630 # TODO Source > Textures > CompressedTexture > Instancing
not ok 1631 # TODO Source > Textures > CompressedTexture > isCompressedTexture
not ok 1632 # TODO Source > Textures > CubeTexture > Extending
not ok 1633 # TODO Source > Textures > CubeTexture > Instancing
not ok 1634 # TODO Source > Textures > CubeTexture > images
not ok 1635 # TODO Source > Textures > CubeTexture > isCubeTexture
not ok 1636 # TODO Source > Textures > DataTexture > Extending
not ok 1637 # TODO Source > Textures > DataTexture > Instancing
not ok 1638 # TODO Source > Textures > DataTexture > isDataTexture
not ok 1639 # TODO Source > Textures > DepthTexture > Extending
not ok 1640 # TODO Source > Textures > DepthTexture > Instancing
not ok 1641 # TODO Source > Textures > DepthTexture > isDepthTexture
not ok 1642 # TODO Source > Textures > Texture > Instancing
not ok 1643 # TODO Source > Textures > Texture > needsUpdate
not ok 1644 # TODO Source > Textures > Texture > isTexture
not ok 1645 # TODO Source > Textures > Texture > clone
not ok 1646 # TODO Source > Textures > Texture > copy
not ok 1647 # TODO Source > Textures > Texture > toJSON
not ok 1648 # TODO Source > Textures > Texture > dispose
not ok 1649 # TODO Source > Textures > Texture > transformUv
not ok 1650 # TODO Source > Textures > VideoTexture > Extending
not ok 1651 # TODO Source > Textures > VideoTexture > Instancing
not ok 1652 # TODO Source > Textures > VideoTexture > isVideoTexture
# pass 719
# skip 0
# todo 932
# fail 1
 M docs/api/en/core/Object3D.html
 M docs/api/en/math/Euler.html
 M docs/api/en/math/Matrix4.html
 M docs/api/en/math/Quaternion.html
 M package-lock.json
 M package.json
 M src/core/Object3D.d.ts
 M src/math/Euler.d.ts
 M src/math/Euler.js
 M src/math/Matrix4.d.ts
 M src/math/Matrix4.js
 M src/math/Quaternion.d.ts
 M src/math/Quaternion.js
 M test/package-lock.json
 M test/package.json
 M test/unit/src/core/Object3D.tests.js
 M test/unit/src/math/Euler.tests.js
 M test/unit/src/math/Matrix4.tests.js
 M test/unit/src/math/Quaternion.tests.js
 docs/api/en/core/Object3D.html   |  1 +
 docs/api/en/math/Euler.html      |  3 ++-
 docs/api/en/math/Matrix4.html    |  6 ++++++
 docs/api/en/math/Quaternion.html |  3 ++-
 src/core/Object3D.d.ts           |  2 +-
 src/math/Euler.d.ts              |  3 ++-
 src/math/Euler.js                |  8 +++++---
 src/math/Matrix4.d.ts            |  7 ++++++-
 src/math/Matrix4.js              | 17 +++++++++++++++++
 src/math/Quaternion.d.ts         |  3 ++-
 src/math/Quaternion.js           |  9 ++++++---
 11 files changed, 50 insertions(+), 12 deletions(-)

~~~

#### 32. bash

~~~
{
 "command": "grep -E \"^not ok\" /tmp/after.txt | grep -v TODO; npx tsc -p utils/build/tsconfig-examples.lint.json | grep \"error\" | cut -d'(' -f1 | sort | uniq -c; npx tsc -p utils/build/tsconfig-examples.lint.json | grep -i \"matrix\\|quaternion\\|euler\"",
 "timeout_s": 300
}
~~~

**Result 32**

~~~
exit code 1, 9.4s
not ok 268 Source > Core > Clock > clock with performance
      1 examples/jsm/loaders/LUT3dlLoader.d.ts
      1 examples/jsm/loaders/LUTCubeLoader.d.ts
     13 examples/jsm/modifiers/CurveModifier.d.ts
      3 examples/jsm/modifiers/TessellateModifier.d.ts

~~~

**Assistant**

~~~
`Quaternion.setFromRotationMatrix()` and `Euler.setFromRotationMatrix()` now accept a `Matrix3` directly, as well as a `Matrix4`. `Object3D.setRotationFromMatrix()` does too, since it goes through the quaternion method. `Matrix4` input gives the same results as before.

**What changed**
- **`src/math/Quaternion.js`, `src/math/Euler.js`:** both methods check whether the matrix is 3x3 or 4x4 and read its elements accordingly. The maths itself is untouched.
- **`src/math/Matrix4.js`:** I added `Matrix4.setFromMatrix3( m )`, the counterpart of the existing `Matrix3.setFromMatrix4()`. The issue didn't ask for it by name, but it replaces the hand-written conversion shown there. It sets the upper 3x3 and resets the rest to identity.
- **Typings and docs:** the `.d.ts` files and the English docs match the new behaviour. I didn't update the Chinese docs or rebuild the files in `build/`.

**The transpose question:** three.js doesn't expect a transposed matrix. `elements` and `fromArray()` are column by column, while `.set()` takes its arguments row by row. The `m4.transpose()` in the issue's workaround therefore inverts the rotation of `m3`. If it was needed to get the right result, `m3` was probably filled from row-ordered data. In that case, fill it with `.set()`, or call `m3.transpose()` once, before passing it in.

**Tests:** I added cases to the `Quaternion`, `Euler`, `Matrix4` and `Object3D` test files. They failed before the change and pass now, and `npm run test-lint` is clean. One unit test still fails, `Clock > clock with performance`. It failed before my change too, because `self` isn't defined in Node. The separate type check of the examples also reports errors, all in loader and modifier typings I didn't touch.
~~~

Session completed.
