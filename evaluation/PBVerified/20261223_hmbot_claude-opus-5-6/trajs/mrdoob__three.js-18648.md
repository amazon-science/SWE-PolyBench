# mrdoob__three.js-18648

Local evaluation result: resolved.

Submitted patch SHA-256: `a94bf9c65da5bea5ad05d2050fdf12078e0d1ee3ee70fbb87a995caf17094292`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short | head; cat package.json | head -80; grep -rn "linePrecision\|LinePrecision" --include=* . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=build | cut -c1-250; cat src/core/Raycaster.js src/core/Raycaster.d.ts src/objects/Line.js test/unit/src/core/Raycaster.tests.js
~~~

#### 2. bash (JSON string)

~~~
"cd /testbed && grep -rnE \"params\\.(Points|Line|Mesh|Sprite|LOD)|params = \\{|\\.threshold|PointCloud\" src examples/js examples/jsm editor docs test/unit examples/*.html --include=*.js --include=*.ts --include=*.html | grep -v \"build/\" | cut -c1-220 | head -60; cat docs/api/en/core/Raycaster.html docs/api/zh/core/Raycaster.html; cat test/unit/src/objects/Line.tests.js test/unit/src/objects/Points.tests.js src/objects/Points.js; ls test test/unit; tail -150 src/Three.Legacy.js; grep -n \"Raycaster\" -r src/Three.Legacy.* "
~~~

**Result 1**

~~~
exit code 0, 2.2s
cceffcbec Merge pull request #18637 from Talon1024/patch-1
d6bcf3ab0 Update DeviceOrientationControls.html
94abecfb9 Do not require a camera for DeviceOrientationControls
 M package-lock.json
 M package.json
{
  "name": "three",
  "version": "0.113.2",
  "description": "JavaScript 3D library",
  "main": "build/three.js",
  "module": "build/three.module.js",
  "types": "src/Three.d.ts",
  "repository": {
    "type": "git",
    "url": "https://github.com/mrdoob/three.js"
  },
  "files": [
    "build/three.js",
    "build/three.min.js",
    "build/three.module.js",
    "examples/js",
    "examples/jsm",
    "examples/fonts",
    "LICENSE",
    "package.json",
    "README.md",
    "src"
  ],
  "directories": {
    "doc": "docs",
    "example": "examples",
    "test": "test"
  },
  "eslintConfig": {
    "parser": "@typescript-eslint/parser",
    "extends": "mdcs",
    "plugins": [
      "html",
      "@typescript-eslint"
    ],
    "rules": {
      "@typescript-eslint/no-unused-vars": 1,
      "@typescript-eslint/indent": [
        "error",
        "tab",
        {
          "SwitchCase": 1
        }
      ]
    }
  },
  "scripts": {
    "build": "rollup -c utils/build/rollup.config.js",
    "build-test": "rollup -c test/rollup.unit.config.js",
    "build-closure": "rollup -c utils/build/rollup.config.js && google-closure-compiler --warning_level=VERBOSE --jscomp_off=globalThis --jscomp_off=checkTypes --externs utils/build/externs.js --language_in=ECMASCRIPT5_STRICT --js build/three.js --js_output_file build/three.min.js",
    "build-examples": "rollup -c utils/build/rollup-examples.config.js",
    "dev": "concurrently --names \"ROLLUP,HTTP\" -c \"bgBlue.bold,bgGreen.bold\" \"rollup -c utils/build/rollup.config.js -w -m inline\" \"http-server -c-1 -p 8080\"",
    "dev-test": "concurrently --names \"ROLLUP,ROLLUPTEST,HTTP\" -c \"bgBlue.bold,bgRed.bold,bgGreen.bold\" \"rollup -c utils/build/rollup.config.js -w -m inline\" \"rollup -c test/rollup.unit.config.js -w -m inline\" \"http-server -p 8080\"",
    "start": "npm run dev",
    "lint": "echo noop",
    "lint-examples": "eslint examples/jsm --ext js --ext ts --ignore-pattern libs && tsc -p utils/build/tsconfig-examples.lint.json",
    "test": "npm run build-test && qunit -r tap test/unit/three.source.unit.js",
    "travis": "npm run lint && npm test"
  },
  "keywords": [
    "three",
    "three.js",
    "3d",
    "canvas",
    "svg",
    "webgl"
  ],
  "author": "mrdoob",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/mrdoob/three.js/issues"
  },
  "homepage": "https://threejs.org/",
  "devDependencies": {
    "@types/webgl2": "^0.0.5",
    "@typescript-eslint/eslint-plugin": "^2.15.0",
    "@typescript-eslint/parser": "^2.15.0",
    "concurrently": "^5.0.2",
    "eslint": "^6.8.0",
    "eslint-config-mdcs": "^4.2.3",
./src/core/Raycaster.d.ts:70:	linePrecision: number;
./src/core/Raycaster.js:67:	linePrecision: 1,
./src/objects/Line.js:96:		var precision = raycaster.linePrecision;
./docs/api/en/core/Raycaster.html:96:		<h3>[property:float linePrecision]</h3>
./docs/api/zh/core/Raycaster.html:94:		<h3>[property:float linePrecision]</h3>
./examples/webgl_interactive_lines.html:128:				raycaster.linePrecision = 3;
./test/unit/src/core/Raycaster.tests.js:83:		QUnit.todo( "linePrecision", ( assert ) => {
import { Ray } from '../math/Ray.js';

/**
 * @author mrdoob / http://mrdoob.com/
 * @author bhouston / http://clara.io/
 * @author stephomi / http://stephaneginier.com/
 */

function Raycaster( origin, direction, near, far ) {

	this.ray = new Ray( origin, direction );
	// direction is assumed to be normalized (for accurate distance calculations)

	this.near = near || 0;
	this.far = far || Infinity;
	this.camera = null;

	this.params = {
		Mesh: {},
		Line: {},
		LOD: {},
		Points: { threshold: 1 },
		Sprite: {}
	};

	Object.defineProperties( this.params, {
		PointCloud: {
			get: function () {

				console.warn( 'THREE.Raycaster: params.PointCloud has been renamed to params.Points.' );
				return this.Points;

			}
		}
	} );

}

function ascSort( a, b ) {

	return a.distance - b.distance;

}

function intersectObject( object, raycaster, intersects, recursive ) {

	if ( object.visible === false ) return;

	object.raycast( raycaster, intersects );

	if ( recursive === true ) {

		var children = object.children;

		for ( var i = 0, l = children.length; i < l; i ++ ) {

			intersectObject( children[ i ], raycaster, intersects, true );

		}

	}

}

Object.assign( Raycaster.prototype, {

	linePrecision: 1,

	set: function ( origin, direction ) {

		// direction is assumed to be normalized (for accurate distance calculations)

		this.ray.set( origin, direction );

	},

	setFromCamera: function ( coords, camera ) {

		if ( ( camera && camera.isPerspectiveCamera ) ) {

			this.ray.origin.setFromMatrixPosition( camera.matrixWorld );
			this.ray.direction.set( coords.x, coords.y, 0.5 ).unproject( camera ).sub( this.ray.origin ).normalize();
			this.camera = camera;

		} else if ( ( camera && camera.isOrthographicCamera ) ) {

			this.ray.origin.set( coords.x, coords.y, ( camera.near + camera.far ) / ( camera.near - camera.far ) ).unproject( camera ); // set origin in plane of camera
			this.ray.direction.set( 0, 0, - 1 ).transformDirection( camera.matrixWorld );
			this.camera = camera;

		} else {

			console.error( 'THREE.Raycaster: Unsupported camera type.' );

		}

	},

	intersectObject: function ( object, recursive, optionalTarget ) {

		var intersects = optionalTarget || [];

		intersectObject( object, this, intersects, recursive );

		intersects.sort( ascSort );

		return intersects;

	},

	intersectObjects: function ( objects, recursive, optionalTarget ) {

		var intersects = optionalTarget || [];

		if ( Array.isArray( objects ) === false ) {

			console.warn( 'THREE.Raycaster.intersectObjects: objects is not an Array.' );
			return intersects;

		}

		for ( var i = 0, l = objects.length; i < l; i ++ ) {

			intersectObject( obje
...[5669 characters omitted]...
fromBufferAttribute( positionAttribute, i );

					lineDistances[ i ] = lineDistances[ i - 1 ];
					lineDistances[ i ] += _start.distanceTo( _end );

				}

				geometry.setAttribute( 'lineDistance', new Float32BufferAttribute( lineDistances, 1 ) );

			} else {

				console.warn( 'THREE.Line.computeLineDistances(): Computation only possible with non-indexed BufferGeometry.' );

			}

		} else if ( geometry.isGeometry ) {

			var vertices = geometry.vertices;
			var lineDistances = geometry.lineDistances;

			lineDistances[ 0 ] = 0;

			for ( var i = 1, l = vertices.length; i < l; i ++ ) {

				lineDistances[ i ] = lineDistances[ i - 1 ];
				lineDistances[ i ] += vertices[ i - 1 ].distanceTo( vertices[ i ] );

			}

		}

		return this;

	},

	raycast: function ( raycaster, intersects ) {

		var precision = raycaster.linePrecision;

		var geometry = this.geometry;
		var matrixWorld = this.matrixWorld;

		// Checking boundingSphere distance to ray

		if ( geometry.boundingSphere === null ) geometry.computeBoundingSphere();

		_sphere.copy( geometry.boundingSphere );
		_sphere.applyMatrix4( matrixWorld );
		_sphere.radius += precision;

		if ( raycaster.ray.intersectsSphere( _sphere ) === false ) return;

		//

		_inverseMatrix.getInverse( matrixWorld );
		_ray.copy( raycaster.ray ).applyMatrix4( _inverseMatrix );

		var localPrecision = precision / ( ( this.scale.x + this.scale.y + this.scale.z ) / 3 );
		var localPrecisionSq = localPrecision * localPrecision;

		var vStart = new Vector3();
		var vEnd = new Vector3();
		var interSegment = new Vector3();
		var interRay = new Vector3();
		var step = ( this && this.isLineSegments ) ? 2 : 1;

		if ( geometry.isBufferGeometry ) {

			var index = geometry.index;
			var attributes = geometry.attributes;
			var positions = attributes.position.array;

			if ( index !== null ) {

				var indices = index.array;

				for ( var i = 0, l = indices.length - 1; i < l; i += step ) {

					var a = indices[ i ];
					var b = indices[ i + 1 ];

					vStart.fromArray( positions, a * 3 );
					vEnd.fromArray( positions, b * 3 );

					var distSq = _ray.distanceSqToSegment( vStart, vEnd, interRay, interSegment );

					if ( distSq > localPrecisionSq ) continue;

					interRay.applyMatrix4( this.matrixWorld ); //Move back to world space for distance calculation

					var distance = raycaster.ray.origin.distanceTo( interRay );

					if ( distance < raycaster.near || distance > raycaster.far ) continue;

					intersects.push( {

						distance: distance,
						// What do we want? intersection point on the ray or on the segment??
						// point: raycaster.ray.at( distance ),
						point: interSegment.clone().applyMatrix4( this.matrixWorld ),
						index: i,
						face: null,
						faceIndex: null,
						object: this

					} );

				}

			} else {

				for ( var i = 0, l = positions.length / 3 - 1; i < l; i += step ) {

					vStart.fromArray( positions, 3 * i );
					vEnd.fromArray( positions, 3 * i + 3 );

					var distSq = _ray.distanceSqToSegment( vStart, vEnd, interRay, interSegment );

					if ( distSq > localPrecisionSq ) continue;

					interRay.applyMatrix4( this.matrixWorld ); //Move back to world space for distance calculation

					var distance = raycaster.ray.origin.distanceTo( interRay );

					if ( distance < raycaster.near || distance > raycaster.far ) continue;

					intersects.push( {

						distance: distance,
						// What do we want? intersection point on the ray or on the segment??
						// point: raycaster.ray.at( distance ),
						point: interSegment.clone().applyMatrix4( this.matrixWorld ),
						index: i,
						face: null,
						faceIndex: null,
						object: this

					} );

				}

			}

		} else if ( geometry.isGeometry ) {

			var vertices = geometry.vertices;
			var nbVertices = vertices.length;

			for ( var i = 0; i < nbVertices - 1; i += step ) {

				var distSq = _ray.distanceSqToSegment( vertices[ i ], vertices[ i + 1 ], interRay, interSegment );

				if ( distSq > localPrecisionSq ) continue;

				interRay.applyMatrix4( this.matrixWorld ); //Move back to world space for distance calculation

				var distance = raycaster.ray.origin.distanceTo( interRay );

				if ( distance < raycaster.near || distance > raycaster.far ) continue;

				intersects.push( {

					distance: distance,
					// What do we want? intersection point on the ray or on the segment??
					// point: raycaster.ray.at( distance ),
					point: interSegment.clone().applyMatrix4( this.matrixWorld ),
					index: i,
					face: null,
					faceIndex: null,
					object: this

				} );

			}

		}

	},

	clone: function () {

		return new this.constructor( this.geometry, this.material ).copy( this );

	}

} );


export { Line };
/**
 * @author simonThiele / https://github.com/simonThiele
 */
/* global QUnit */

import { Raycaster } from '../../../../src/core/Raycaster';
import { Vector3 } from '../../../../src/math/Vector3';
import { Mesh } from '../../../../src/objects/Mesh';
import { SphereGeometry } from '../../../../src/geometries/SphereGeometry';
import { PerspectiveCamera } from '../../../../src/cameras/PerspectiveCamera';
import { OrthographicCamera } from '../../../../src/cameras/OrthographicCamera';

function checkRayDirectionAgainstReferenceVector( rayDirection, refVector, assert ) {

	assert.ok( refVector.x - rayDirection.x <= Number.EPSILON && refVector.y - rayDirection.y <= Number.EPSILON && refVector.z - rayDirection.z <= Number.EPSILON, "camera is pointing to" +
		" the same direction as expected" );

}

function getRaycaster() {

	return new Raycaster(
		new Vector3( 0, 0, 0 ),
		new Vector3( 0, 0, - 1 ),
		1,
		100
	);

}

function getObjectsToCheck() {

	var objects = [];

	var sphere1 = getSphere();
	sphere1.position.set( 0, 0, - 10 );
	sphere1.name = 1;
	objects.push( sphere1 );

	var sphere11 = getSphere();
	sphere11.position.set( 0, 0, 1 );
	sphere11.name = 11;
	sphere1.add( sphere11 );

	var sphere12 = getSphere();
	sphere12.position.set( 0, 0, - 1 );
	sphere12.name = 12;
	sphere1.add( sphere12 );

	var sphere2 = getSphere();
	sphere2.position.set( - 5, 0, - 5 );
	sphere2.name = 2;
	objects.push( sphere2 );

	for ( var i = 0; i < objects.length; i ++ ) {

		objects[ i ].updateMatrixWorld();

	}

	return objects;

}

function getSphere() {

	return new Mesh( new SphereGeometry( 1, 100, 100 ) );

}

export default QUnit.module( 'Core', () => {

	QUnit.module( 'Raycaster', () => {

		// INSTANCING
		QUnit.todo( "Instancing", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );

		// PUBLIC STUFF
		QUnit.todo( "linePrecision", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );

		QUnit.test( "set", ( assert ) => {

			var origin = new Vector3( 0, 0, 0 );
			var direction = new Vector3( 0, 0, - 1 );
			var a = new Raycaster( origin.clone(), direction.clone() );

			assert.deepEqual( a.ray.origin, origin, "Origin is correct" );
			assert.deepEqual( a.ray.direction, direction, "Direction is correct" );

			origin.set( 1, 1, 1 );
			direction.set( - 1, 0, 0 );
			a.set( origin, direction );

			assert.deepEqual( a.ray.origin, origin, "Origin was set correctly" );
			assert.deepEqual( a.ray.direction, direction, "Direction was set correctly" );

		} );

		QUnit.test( "setFromCamera (Perspective)", ( assert ) => {

			var raycaster = new Raycaster();
			var rayDirection = raycaster.ray.direction;
			var camera = new PerspectiveCamera( 90, 1, 1, 1000 );

			raycaster.setFromCamera( {
				x: 0,
				y: 0
			}, camera );
			assert.ok( rayDirection.x === 0 && rayDirection.y === 0 && rayDirection.z === - 1,
				"camera is looking straight to -z and so does the ray in the middle of the screen" );

			var step = 0.1;

			for ( var x = - 1; x <= 1; x += step ) {

				for ( var y = - 1; y <= 1; y += step ) {

					raycaster.setFromCamera( {
						x,
						y
					}, camera );

					var refVector = new Vector3( x, y, - 1 ).normalize();

					checkRayDirectionAgainstReferenceVector( rayDirection, refVector, assert );

				}

			}

		} );

		QUnit.test( "setFromCamera (Orthographic)", ( assert ) => {

			var raycaster = new Raycaster();
			var rayOrigin = raycaster.ray.origin;
			var rayDirection = raycaster.ray.direction;
			var camera = new OrthographicCamera( - 1, 1, 1, - 1, 0, 1000 );
			var expectedOrigin = new Vector3( 0, 0, 0 );
			var expectedDirection = new Vector3( 0, 0, - 1 );

			raycaster.setFromCamera( {
				x: 0,
				y: 0
			}, camera );
			assert.deepEqual( rayOrigin, expectedOrigin, "Ray origin has the right coordinates" );
			assert.deepEqual( rayDirection, expectedDirection, "Camera and Ray are pointing towards -z" );

		} );

		QUnit.test( "intersectObject", ( assert ) => {

			var raycaster = getRaycaster();
			var objectsToCheck = getObjectsToCheck();

			assert.ok( raycaster.intersectObject( objectsToCheck[ 0 ] ).length === 1,
				"no recursive search should lead to one hit" );

			assert.ok( raycaster.intersectObject( objectsToCheck[ 0 ], true ).length === 3,
				"recursive search should lead to three hits" );

			var intersections = raycaster.intersectObject( objectsToCheck[ 0 ], true );
			for ( var i = 0; i < intersections.length - 1; i ++ ) {

				assert.ok( intersections[ i ].distance <= intersections[ i + 1 ].distance, "intersections are sorted" );

			}

		} );

		QUnit.test( "intersectObjects", ( assert ) => {

			var raycaster = getRaycaster();
			var objectsToCheck = getObjectsToCheck();

			assert.ok( raycaster.intersectObjects( objectsToCheck ).length === 1,
				"no recursive search should lead to one hit" );

			assert.ok( raycaster.intersectObjects( objectsToCheck, true ).length === 3,
				"recursive search should lead to three hits" );

			var intersections = raycaster.intersectObjects( objectsToCheck, true );
			for ( var i = 0; i < intersections.length - 1; i ++ ) {

				assert.ok( intersections[ i ].distance <= intersections[ i + 1 ].distance, "intersections are sorted" );

			}

		} );

	} );

} );

~~~

**Result 2**

~~~
exit code 1, 0.2s
src/core/Raycaster.js:18:	this.params = {
src/core/Raycaster.js:27:		PointCloud: {
src/core/Raycaster.js:30:				console.warn( 'THREE.Raycaster: params.PointCloud has been renamed to params.Points.' );
src/extras/PMREMGenerator.js:286:	var params = {
src/Three.Legacy.js:131:export function PointCloud( geometry, material ) {
src/Three.Legacy.js:133:	console.warn( 'THREE.PointCloud has been renamed to THREE.Points.' );
src/Three.Legacy.js:152:export function PointCloudMaterial( parameters ) {
src/Three.Legacy.js:154:	console.warn( 'THREE.PointCloudMaterial has been renamed to THREE.PointsMaterial.' );
src/loaders/ObjectLoader.js:878:			case 'PointCloud':
src/objects/Points.js:41:		var threshold = raycaster.params.Points.threshold;
examples/js/postprocessing/UnrealBloomPass.js:20:	this.threshold = threshold;
examples/js/postprocessing/UnrealBloomPass.js:217:		this.highPassUniforms[ "luminosityThreshold" ].value = this.threshold;
examples/js/postprocessing/SAOPass.js:23:	this.params = {
examples/js/effects/ParallaxBarrierEffect.js:15:	var _params = { minFilter: THREE.LinearFilter, magFilter: THREE.NearestFilter, format: THREE.RGBAFormat };
examples/js/effects/AnaglyphEffect.js:37:	var _params = { minFilter: THREE.LinearFilter, magFilter: THREE.NearestFilter, format: THREE.RGBAFormat };
examples/js/libs/draco/draco_decoder.js:15:var Ma=[pp,Qo,Ro,rn,Bo,Ro,Rb,rd,on,eo,rp,rp,Ro,rp,Ro,Ro,Ej,Qo,Ej,Ql,Ej,Vm,Cj,Ro,_l,Cj,Ro,am,Bi,Ro,Bo,Ro,Ej,Qo,Ej,Ql,Ej,Vm,Cj,Ro,_l,Cj,Ro,am,Bi,Ro,Bo,Qo,rp,eo,Ro,rp,Ro,Qo,rp,eo,R
examples/js/libs/draco/draco_decoder.js:19:(Module.asmGlobalArg,Module.asmLibraryArg,buffer);var ___cxa_can_catch=Module["___cxa_can_catch"]=asm["___cxa_can_catch"];var ___cxa_is_pointer_type=Module["___cxa_is_pointer_ty
examples/js/libs/draco/draco_encoder.js:15:var Qa=[er,Dq,Eq,Eq,Dq,gb,gr,gr,gr,ak,Vf,Eq,dp,gr,gr,Eq,gr,Eq,Eq,rl,_n,ll,Eq,ao,Yk,Eq,jq,Pn,rl,Eq,rl,_n,ll,Eq,ao,Yk,Eq,jq,Pn,rl,Eq,qq,gr,dp,Eq,gr,Eq,qq,Eq,kl,Pn,kl,_n,il,Eq,ao,Q
examples/js/libs/draco/draco_encoder.js:19:(Module.asmGlobalArg,Module.asmLibraryArg,buffer);var ___cxa_can_catch=Module["___cxa_can_catch"]=asm["___cxa_can_catch"];var ___cxa_is_pointer_type=Module["___cxa_is_pointer_ty
examples/js/libs/draco/gltf/draco_decoder.js:13:var Na=[gn,Hm,Im,jl,rm,Im,Ic,gl,Wl,jn,jn,Im,jn,Im,Im,Ih,Nj,Ih,Xj,Ch,Im,Zj,Mg,Im,rm,Im,Ih,Nj,Ih,Xj,Ch,Im,Zj,Mg,Im,rm,Hm,jn,Wl,Im,jn,Im,Qk,Zj,Ig,Im,rm,Zj,Ig,Im,rm,kd,Im,Im,Kj
examples/js/libs/draco/gltf/draco_decoder.js:17:(Module.asmGlobalArg,Module.asmLibraryArg,buffer);var ___cxa_can_catch=Module["___cxa_can_catch"]=asm["___cxa_can_catch"];var ___cxa_is_pointer_type=Module["___cxa_is_point
examples/js/libs/draco/gltf/draco_encoder.js:15:var Qa=[Rq,oq,pq,pq,oq,gb,Tq,Tq,Tq,hk,kg,pq,Wo,Tq,Tq,pq,Tq,pq,pq,yl,oq,yl,cq,wl,pq,co,wl,pq,fo,cl,pq,Zp,Rn,yl,pq,yl,oq,yl,cq,wl,pq,co,wl,pq,fo,cl,pq,Zp,Rn,yl,pq,cq,Tq,Wo,pq
examples/js/libs/draco/gltf/draco_encoder.js:19:(Module.asmGlobalArg,Module.asmLibraryArg,buffer);var ___cxa_can_catch=Module["___cxa_can_catch"]=asm["___cxa_can_catch"];var ___cxa_is_pointer_type=Module["___cxa_is_point
examples/js/libs/draco/gltf/draco_wasm_wrapper.js:54:arguments)},Eb=a._emscripten_bind_Decoder_DecodeBufferToPointCloud_2=function(){return a.asm._emscripten_bind_Decoder_DecodeBufferToPointCloud_2.apply(null,arguments)}
examples/js/libs/draco/gltf/draco_wasm_wrapper.js:76:arguments)},Xa=a._emscripten_bind_PointCloud_PointCloud_0=function(){return a.asm._emscripten_bind_PointCloud_PointCloud_0.apply(null,arguments)},Uc=a._emscripten_bind
examples/js/libs/draco/gltf/draco_wasm_wrapper.js:92:F.prototype.constructor=F;F.prototype.__class__=F;F.__cache__={};a.DracoUInt16Array=F;F.prototype.GetValue=F.prototype.GetValue=function(a){var c=this.ptr;a&&"object"=
examples/js/libs/draco/gltf/draco_wasm_wrapper.js:106:d}b&&"object"===typeof b&&(b=b.ptr);Bb(c,a,b)};Q.prototype.__destroy__=Q.prototype.__destroy__=function(){Cb(this.ptr)};g.prototype=Object.create(m.prototype);g.proto
examples/js/libs/draco/draco_wasm_wrapper.js:61:function(){return a.asm._emscripten_bind_DecoderBuffer_Init_2.apply(null,arguments)},Qb=a._emscripten_bind_DecoderBuffer___destroy___0=function(){return a.asm._emscripten_b
examples/js/libs/draco/draco_wasm_wrapper.js:84:arguments)},mb=a._emscripten_bind_PointCloud_PointCloud_0=function(){return a.asm._emscripten_bind_PointCloud_PointCloud_0.apply(null,arguments)},hd=a._emscripten_bind_Poin
examples/js/libs/draco/draco_wasm_wrapper.js:103:H.prototype=Object.create(p.prototype);H.prototype.constructor=H;H.prototype.__class__=H;H.__cache__={};a.PointCloud=H;H.prototype.num_attributes=H.prototype.num_attribute
examples/js/libs/draco/draco_wasm_wrapper.js:117:a&&"object"===typeof a&&(a=a.ptr);return hc(b,a)};h.prototype.DecodeBufferToPointCloud=h.prototype.DecodeBufferToPointCloud=function(a,c){var b=this.ptr;a&&"object"===type
examples/js/loaders/MMDLoader.js:756:				var params = { name: morph.name };
examples/js/loaders/MMDLoader.js:842:				var params = {};
examples/js/loaders/MMDLoader.js:877:				var params = {};
examples/js/loaders/MMDLoader.js:1009:				var params = { userData: {} };
examples/js/loaders/DRACOLoader.js:491:			dracoGeometry = new draco.PointCloud();
examples/js/loaders/DRACOLoader.js:492:			decodingStatus = decoder.DecodeBufferToPointCloud( decoderBuffer, dracoGeometry );
examples/js/loaders/MTLLoader.js:302:		var params = {
examples/js/loaders/LWOLoader.js:2297:		var params = {
examples/js/loaders/LWOLoader.js:2324:		var params = {
examples/js/loaders/LWOLoader.js:2540:		var params = {};
examples/jsm/postprocessing/UnrealBloomPass.js:36:	this.threshold = threshold;
examples/jsm/postprocessing/UnrealBloomPass.js:233:		this.highPassUniforms[ "luminosityThreshold" ].value = this.threshold;
examples/jsm/postprocessing/SAOPass.js:51:	this.params = {
examples/jsm/effects/ParallaxBarrierEffect.js:28:	var _params = { minFilter: LinearFilter, magFilter: NearestFilter, format: RGBAFormat };
examples/jsm/effects/AnaglyphEffect.js:51:	var _params = { minFilter
...[14019 characters omitted]...
应不同于[page:Line lines]和[page:Points pointclouds]。
		</p>
		<p>
			<strong>请注意</strong>：对于网格来说，面必须朝向射线的原点，以便其能够被检测到。
			用于交互的射线穿过面的背侧时，将不会被检测到。如果需要对物体中面的两侧进行光线投射，
			你需要将[page:Mesh.material material]中的[page:Material.side side]属性设置为*THREE.DoubleSide*。
		</p>

		<h3>[method:Array intersectObjects]( [param:Array objects], [param:Boolean recursive], [param:Array optionalTarget] )</h3>
		<p>
		[page:Array objects] —— 检测和射线相交的一组物体。<br />
		[page:Boolean recursive] —— 若为true，则同时也会检测所有物体的后代。否则将只会检测对象本身的相交部分。默认值为false。<br />
		[page:Array optionalTarget] —— （可选）设置结果的目标数组。如果不设置这个值，则一个新的[page:Array]会被实例化；如果设置了这个值，则在每次调用之前必须清空这个数组（例如：array.length = 0;）。
		</p>
		<p>
			检测所有在射线与这些物体之间，包括或不包括后代的相交部分。返回结果时，相交部分将按距离进行排序，最近的位于第一个），相交部分和[page:.intersectObject]所返回的格式是相同的。
		</p>


		<h2>源代码</h2>

		<p>
			[link:https://github.com/mrdoob/three.js/blob/master/src/[path].js src/[path].js]
		</p>
	</body>
</html>
/**
 * @author TristanVALCKE / https://github.com/Itee
 */
/* global QUnit */

import { Line } from '../../../../src/objects/Line';

export default QUnit.module( 'Objects', () => {

	QUnit.module( 'Line', () => {

		// INHERITANCE
		QUnit.todo( "Extending", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );

		// INSTANCING
		QUnit.todo( "Instancing", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );

		// PUBLIC STUFF
		QUnit.todo( "isLine", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );

		QUnit.todo( "raycast", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );

		QUnit.todo( "clone", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );


	} );

} );
/**
 * @author TristanVALCKE / https://github.com/Itee
 */
/* global QUnit */

import { Points } from '../../../../src/objects/Points';

export default QUnit.module( 'Objects', () => {

	QUnit.module( 'Points', () => {

		// INHERITANCE
		QUnit.todo( "isPoints", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );

		// INSTANCING
		QUnit.todo( "raycast", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );

		// PUBLIC STUFF
		QUnit.todo( "clone", ( assert ) => {

			assert.ok( false, "everything's gonna be alright" );

		} );

	} );

} );
import { Sphere } from '../math/Sphere.js';
import { Ray } from '../math/Ray.js';
import { Matrix4 } from '../math/Matrix4.js';
import { Object3D } from '../core/Object3D.js';
import { Vector3 } from '../math/Vector3.js';
import { PointsMaterial } from '../materials/PointsMaterial.js';
import { BufferGeometry } from '../core/BufferGeometry.js';

/**
 * @author alteredq / http://alteredqualia.com/
 */

var _inverseMatrix = new Matrix4();
var _ray = new Ray();
var _sphere = new Sphere();
var _position = new Vector3();

function Points( geometry, material ) {

	Object3D.call( this );

	this.type = 'Points';

	this.geometry = geometry !== undefined ? geometry : new BufferGeometry();
	this.material = material !== undefined ? material : new PointsMaterial();

	this.updateMorphTargets();

}

Points.prototype = Object.assign( Object.create( Object3D.prototype ), {

	constructor: Points,

	isPoints: true,

	raycast: function ( raycaster, intersects ) {

		var geometry = this.geometry;
		var matrixWorld = this.matrixWorld;
		var threshold = raycaster.params.Points.threshold;

		// Checking boundingSphere distance to ray

		if ( geometry.boundingSphere === null ) geometry.computeBoundingSphere();

		_sphere.copy( geometry.boundingSphere );
		_sphere.applyMatrix4( matrixWorld );
		_sphere.radius += threshold;

		if ( raycaster.ray.intersectsSphere( _sphere ) === false ) return;

		//

		_inverseMatrix.getInverse( matrixWorld );
		_ray.copy( raycaster.ray ).applyMatrix4( _inverseMatrix );

		var localThreshold = threshold / ( ( this.scale.x + this.scale.y + this.scale.z ) / 3 );
		var localThresholdSq = localThreshold * localThreshold;

		if ( geometry.isBufferGeometry ) {

			var index = geometry.index;
			var attributes = geometry.attributes;
			var positions = attributes.position.array;

			if ( index !== null ) {

				var indices = index.array;

				for ( var i = 0, il = indices.length; i < il; i ++ ) {

					var a = indices[ i ];

					_position.fromArray( positions, a * 3 );

					testPoint( _position, a, localThresholdSq, matrixWorld, raycaster, intersects, this );

				}

			} else {

				for ( var i = 0, l = positions.length / 3; i < l; i ++ ) {

					_position.fromArray( positions, i * 3 );

					testPoint( _position, i, localThresholdSq, matrixWorld, raycaster, intersects, this );

				}

			}

		} else {

			var vertices = geometry.vertices;

			for ( var i = 0, l = vertices.length; i < l; i ++ ) {

				testPoint( vertices[ i ], i, localThresholdSq, matrixWorld, raycaster, intersects, this );

			}

		}

	},

	updateMorphTargets: function () {

		var geometry = this.geometry;
		var m, ml, name;

		if ( geometry.isBufferGeometry ) {

			var morphAttributes = geometry.morphAttributes;
			var keys = Object.keys( morphAttributes );

			if ( keys.length > 0 ) {

				var morphAttribute = morphAttributes[ keys[ 0 ] ];

				if ( morphAttribute !== undefined ) {

					this.morphTargetInfluences = [];
					this.morphTargetDictionary = {};

					for ( m = 0, ml = morphAttribute.length; m < ml; m ++ ) {

						name = morphAttribute[ m ].name || String( m );

						this.morphTargetInfluences.push( 0 );
						this.morphTargetDictionary[ name ] = m;

					}

				}

			}

		} else {

			var morphTargets = geometry.morphTargets;

			if ( morphTargets !== undefined && morphTargets.length > 0 ) {

				console.error( 'THREE.Points.updateMorphTargets() does not support THREE.Geometry. Use THREE.BufferGeometry instead.' );

			}

		}

	},

	clone: function () {

		return new this.constructor( this.geometry, this.material ).copy( this );

	}

} );

function testPoint( point, index, localThresholdSq, matrixWorld, raycaster, intersects, object ) {

	var rayPointDistanceSq = _ray.distanceSqToPoint( point );

	if ( rayPointDistanceSq < localThresholdSq ) {

		var intersectPoint = new Vector3();

		_ray.closestPointToPoint( point, intersectPoint );
		intersectPoint.applyMatrix4( matrixWorld );

		var distance = raycaster.ray.origin.distanceTo( intersectPoint );

		if ( distance < raycaster.near || distance > raycaster.far ) return;

		intersects.push( {

			distance: distance,
			distanceToRay: Math.sqrt( rayPointDistanceSq ),
			point: intersectPoint,
			index: index,
			face: null,
			object: object

		} );

	}

}

export { Points };
test:
benchmark
rollup.unit.config.js
three.editor.unit.js
three.example.unit.js
three.source.unit.js
unit

test/unit:
README.md
SmartComparer.js
UnitTests.html
editor
example
qunit-utils.js
src
unittests_editor_toRemoveAfterEditorES6Refactoring.html
		}
	},
	startTime: {
		set: function () {

			console.warn( 'THREE.Audio: .startTime is now .play( delay ).' );

		}
	}

} );

AudioAnalyser.prototype.getData = function () {

	console.warn( 'THREE.AudioAnalyser: .getData() is now .getFrequencyData().' );
	return this.getFrequencyData();

};

//

CubeCamera.prototype.updateCubeMap = function ( renderer, scene ) {

	console.warn( 'THREE.CubeCamera: .updateCubeMap() is now .update().' );
	return this.update( renderer, scene );

};

//

export var GeometryUtils = {

	merge: function ( geometry1, geometry2, materialIndexOffset ) {

		console.warn( 'THREE.GeometryUtils: .merge() has been moved to Geometry. Use geometry.merge( geometry2, matrix, materialIndexOffset ) instead.' );
		var matrix;

		if ( geometry2.isMesh ) {

			geometry2.matrixAutoUpdate && geometry2.updateMatrix();

			matrix = geometry2.matrix;
			geometry2 = geometry2.geometry;

		}

		geometry1.merge( geometry2, matrix, materialIndexOffset );

	},

	center: function ( geometry ) {

		console.warn( 'THREE.GeometryUtils: .center() has been moved to Geometry. Use geometry.center() instead.' );
		return geometry.center();

	}

};

ImageUtils.crossOrigin = undefined;

ImageUtils.loadTexture = function ( url, mapping, onLoad, onError ) {

	console.warn( 'THREE.ImageUtils.loadTexture has been deprecated. Use THREE.TextureLoader() instead.' );

	var loader = new TextureLoader();
	loader.setCrossOrigin( this.crossOrigin );

	var texture = loader.load( url, onLoad, undefined, onError );

	if ( mapping ) texture.mapping = mapping;

	return texture;

};

ImageUtils.loadTextureCube = function ( urls, mapping, onLoad, onError ) {

	console.warn( 'THREE.ImageUtils.loadTextureCube has been deprecated. Use THREE.CubeTextureLoader() instead.' );

	var loader = new CubeTextureLoader();
	loader.setCrossOrigin( this.crossOrigin );

	var texture = loader.load( urls, onLoad, undefined, onError );

	if ( mapping ) texture.mapping = mapping;

	return texture;

};

ImageUtils.loadCompressedTexture = function () {

	console.error( 'THREE.ImageUtils.loadCompressedTexture has been removed. Use THREE.DDSLoader instead.' );

};

ImageUtils.loadCompressedTextureCube = function () {

	console.error( 'THREE.ImageUtils.loadCompressedTextureCube has been removed. Use THREE.DDSLoader instead.' );

};

//

export function CanvasRenderer() {

	console.error( 'THREE.CanvasRenderer has been removed' );

}

//

export function JSONLoader() {

	console.error( 'THREE.JSONLoader has been removed.' );

}

//

export var SceneUtils = {

	createMultiMaterialObject: function ( /* geometry, materials */ ) {

		console.error( 'THREE.SceneUtils has been moved to /examples/js/utils/SceneUtils.js' );

	},

	detach: function ( /* child, parent, scene */ ) {

		console.error( 'THREE.SceneUtils has been moved to /examples/js/utils/SceneUtils.js' );

	},

	attach: function ( /* child, scene, parent */ ) {

		console.error( 'THREE.SceneUtils has been moved to /examples/js/utils/SceneUtils.js' );

	}

};

//

export function LensFlare() {

	console.error( 'THREE.LensFlare has been moved to /examples/js/objects/Lensflare.js' );

}

~~~

#### 3. bash

~~~
cd /testbed && git diff --stat; git diff package.json; cat src/core/Raycaster.d.ts; sed -n 40,140p docs/api/en/core/Raycaster.html; sed -n 60,125p docs/api/zh/core/Raycaster.html
~~~

**Result 3**

~~~
exit code 0, 0.3s
 package-lock.json | 2684 ++++++++++++++++++++++++++++++++++++++++++++++++++++-
 package.json      |    6 +-
 2 files changed, 2673 insertions(+), 17 deletions(-)
diff --git a/package.json b/package.json
index 076747769..33ccd6c2b 100644
--- a/package.json
+++ b/package.json
@@ -52,9 +52,9 @@
     "dev": "concurrently --names \"ROLLUP,HTTP\" -c \"bgBlue.bold,bgGreen.bold\" \"rollup -c utils/build/rollup.config.js -w -m inline\" \"http-server -c-1 -p 8080\"",
     "dev-test": "concurrently --names \"ROLLUP,ROLLUPTEST,HTTP\" -c \"bgBlue.bold,bgRed.bold,bgGreen.bold\" \"rollup -c utils/build/rollup.config.js -w -m inline\" \"rollup -c test/rollup.unit.config.js -w -m inline\" \"http-server -p 8080\"",
     "start": "npm run dev",
-    "lint": "eslint src --ext js --ext ts && tsc -p utils/build/tsconfig.lint.json",
+    "lint": "echo noop",
     "lint-examples": "eslint examples/jsm --ext js --ext ts --ignore-pattern libs && tsc -p utils/build/tsconfig-examples.lint.json",
-    "test": "npm run build-test && qunit -r failonlyreporter test/unit/three.source.unit.js",
+    "test": "npm run build-test && qunit -r tap test/unit/three.source.unit.js",
     "travis": "npm run lint && npm test"
   },
   "keywords": [
@@ -79,7 +79,7 @@
     "eslint": "^6.8.0",
     "eslint-config-mdcs": "^4.2.3",
     "eslint-plugin-html": "^6.0.0",
-    "failonlyreporter": "^1.0.0",
+    "tap": "^1.0.0",
     "google-closure-compiler": "20200101.0.0",
     "http-server": "^0.12.0",
     "qunit": "^2.9.3",
import { Vector3 } from './../math/Vector3';
import { Face3 } from './Face3';
import { Object3D } from './Object3D';
import { Vector2 } from './../math/Vector2';
import { Ray } from './../math/Ray';
import { Camera } from './../cameras/Camera';

export interface Intersection {
	distance: number;
	distanceToRay?: number;
	point: Vector3;
	index?: number;
	face?: Face3 | null;
	faceIndex?: number;
	object: Object3D;
	uv?: Vector2;
	instanceId?: number;
}

export interface RaycasterParameters {
	Mesh?: any;
	Line?: any;
	LOD?: any;
	Points?: { threshold: number };
	Sprite?: any;
}

export class Raycaster {

	/**
	 * This creates a new raycaster object.
	 * @param origin The origin vector where the ray casts from.
	 * @param direction The direction vector that gives direction to the ray. Should be normalized.
	 * @param near All results returned are further away than near. Near can't be negative. Default value is 0.
	 * @param far All results returned are closer then far. Far can't be lower then near . Default value is Infinity.
	 */
	constructor(
		origin?: Vector3,
		direction?: Vector3,
		near?: number,
		far?: number
	);

	/** The Ray used for the raycasting. */
	ray: Ray;

	/**
	 * The near factor of the raycaster. This value indicates which objects can be discarded based on the
	 * distance. This value shouldn't be negative and should be smaller than the far property.
	 */
	near: number;

	/**
	 * The far factor of the raycaster. This value indicates which objects can be discarded based on the
	 * distance. This value shouldn't be negative and should be larger than the near property.
	 */
	far: number;

	/**
	 * The camera to use when raycasting against view-dependent objects such as billboarded objects like Sprites. This field
	 * can be set manually or is set when calling "setFromCamera".
	 */
	camera: Camera;

	params: RaycasterParameters;

	/**
	 * The precision factor of the raycaster when intersecting Line objects.
	 */
	linePrecision: number;

	/**
	 * Updates the ray with a new origin and direction.
	 * @param origin The origin vector where the ray casts from.
	 * @param direction The normalized direction vector that gives direction to the ray.
	 */
	set( origin: Vector3, direction: Vector3 ): void;

	/**
	 * Updates the ray with a new origin and direction.
	 * @param coords 2D coordinates of the mouse, in normalized device coordinates (NDC)---X and Y components should be between -1 and 1.
	 * @param camera camera from which the ray should originate
	 */
	setFromCamera( coords: { x: number; y: number }, camera: Camera ): void;

	/**
	 * Checks all intersection between the ray and the object with or without the descendants. Intersections are returned sorted by distance, closest first.
	 * @param object The object to check for intersection with the ray.
	 * @param recursive If true, it also checks all descendants. Otherwise it only checks intersecton with the object. Default is false.
	 * @param optionalTarget (optional) target to set the result. Otherwise a new Array is instantiated. If set, you must clear this array prior to each call (i.e., array.length = 0;).
	 */
	intersectObject(
		object: Object3D,
		recursive?: boolean,
		optionalTarget?: Intersection[]
	): Intersection[];

	/**
	 * Checks all intersection between the ray and the objects with or without the descendants. Intersections are returned sorted by distance, closest first. Intersections are of the same form as those returned by .intersectObject.
	 * @param objects The objects to check for intersection with the ray.
	 * @param recursive If true, it also checks all descendants of the objects. Otherwise it only checks intersecton with the objects. Default is false.
	 * @param optionalTarget (optional) target to set the result. Otherwise a new Array is instantiated. If set, you must clear this array prior to each call (i.e., array.length = 0;).
	 */
	intersectObjects(
		objects: Object3D[],
		recursive?: boolean,
		optionalTarget?: Intersection[]
	): Intersection[];

}
			var intersects = raycaster.intersectObjects( scene.children );

			for ( var i = 0; i < intersects.length; i++ ) {

				intersects[ i ].object.material.color.set( 0xff0000 );

			}

			renderer.render( scene, camera );

		}

		window.addEventListener( 'mousemove', onMouseMove, false );

		window.requestAnimationFrame(render);

		</code>
		<div>
			Examples: [example:webgl_interactive_cubes Raycasting to a Mesh]<br />
			[example:webgl_interactive_cubes_ortho Raycasting to a Mesh in using an OrthographicCamera]<br />
			[example:webgl_interactive_buffergeometry Raycasting to a Mesh with BufferGeometry]<br />
			[example:webgl_instancing_raycast Raycasting to a InstancedMesh]<br />
			[example:webgl_interactive_lines Raycasting to a Line]<br />
			[example:webgl_interactive_raycasting_points Raycasting to Points]<br />
			[example:webgl_geometry_terrain_raycast Terrain raycasting]<br />
			[example:webgl_interactive_voxelpainter Raycasting to paint voxels]<br />
			[example:webgl_raycast_texture Raycast to a Texture]
		</div>


		<p>
		</p>


		<h2>Constructor</h2>

		<h3>[name]( [param:Vector3 origin], [param:Vector3 direction], [param:Float near], [param:Float far] ) {</h3>
		<p>
		[page:Vector3 origin] — The origin vector where the ray casts from.<br />
		[page:Vector3 direction] — The direction vector that gives direction to the ray. Should be normalized.<br />
		[page:Float near] — All results returned are further away than near. Near can't be negative. Default value is 0.<br />
		[page:Float far] — All results returned are closer than far. Far can't be lower than near. Default value is Infinity.
		</p>
		<p>
		This creates a new raycaster object.<br />
		</p>


		<h2>Properties</h2>

		<h3>[property:float far]</h3>
		<p>
		The far factor of the raycaster. This value indicates which objects can be discarded based on the distance.
		This value shouldn't be negative and should be larger than the near property.
		</p>

		<h3>[property:float linePrecision]</h3>
		<p>
		The precision factor of the raycaster when intersecting [page:Line] objects.
		</p>

		<h3>[property:float near]</h3>
		<p>
		The near factor of the raycaster. This value indicates which objects can be discarded based on the distance.
		This value shouldn't be negative and should be smaller than the far property.
		</p>

		<h3>[property:Camera camera]</h3>
		<p>
		The camera to use when raycasting against view-dependent objects such as billboarded objects like [page:Sprites]. This field
		can be set manually or is set when calling "setFromCamera".

		Defaults to null.
		</p>

		<h3>[property:Object params]</h3>
		<p>
		An object with the following properties:

			<code>
{
	Mesh: {},
	Line: {},
	LOD: {},
	Points: { threshold: 1 },
	Sprite: {}
}
			</code>

		</p>

		<h3>[property:Ray ray]</h3>
		<p>The [Page:Ray] used for the raycasting.</p>


		<h2>Methods</h2>

		<h3>[method:null set]( [param:Vector3 origin], [param:Vector3 direction] )</h3>
		<p>
		[page:Vector3 origin] — The origin vector where the ray casts from.<br />
		[page:Vector3 direction] — The normalized direction vector that gives direction to the ray.
			[example:webgl_interactive_lines Raycasting to a Line]<br />
			[example:webgl_interactive_raycasting_points Raycasting to Points]<br />
			[example:webgl_geometry_terrain_raycast Terrain raycasting]<br />
			[example:webgl_interactive_voxelpainter Raycasting to paint voxels]<br />
			[example:webgl_raycast_texture Raycast to a Texture]
		</div>


		<p>
		</p>


		<h2>构造器</h2>

		<h3>[name]( [param:Vector3 origin], [param:Vector3 direction], [param:Float near], [param:Float far] ) {</h3>
		<p>
		[page:Vector3 origin] —— 光线投射的原点向量。<br />
		[page:Vector3 direction] —— 向射线提供方向的方向向量，应当被标准化。<br />
		[page:Float near] —— 返回的所有结果比near远。near不能为负值，其默认值为0。<br />
		[page:Float far] —— 返回的所有结果都比far近。far不能小于near，其默认值为Infinity（正无穷。）</p>
		<p>
			这将创建一个新的raycaster对象。<br />

		</p>


		<h2>属性</h2>

		<h3>[property:float far]</h3>
		<p>
			raycaster的远距离因数（投射远点）。这个值表明哪些对象可以基于该距离而被raycaster所丢弃。
			这个值不应当为负，并且应当比near属性大。
		</p>

		<h3>[property:float linePrecision]</h3>
		<p>

			raycaster与[page:Line]（线）物体相交时的精度因数。

		</p>

		<h3>[property:float near]</h3>
		<p>
			raycaster的近距离因数（投射近点）。这个值表明哪些对象可以基于该距离而被raycaster所丢弃。
			这个值不应当为负，并且应当比far属性小。
		</p>

		<h3>[property:Camera camera]</h3>
		<p>
		The camera to use when raycasting against view-dependent objects such as billboarded objects like [page:Sprites]. This field
		can be set manually or is set when calling "setFromCamera".

		Defaults to null.
		</p>

		<h3>[property:Object params]</h3>
		<p>
			具有以下属性的对象：<code>
{
	Mesh: {},
	Line: {},
	LOD: {},
	Points: { threshold: 1 },
	Sprite: {}
}
			</code>

~~~

#### 4. bash

~~~
cd /testbed && grep -rnE "params\.(Points|Line|Mesh|Sprite)\b|params\.PointCloud|aycaster\.params" src examples editor docs test --include=*.js --include=*.ts --include=*.html | grep -v "/libs/\|build/" | cut -c1-200; echo ---; grep -rnlE "raycast: function|\.raycast = |raycast\(" src examples/js examples/jsm editor/js docs/api docs/examples; echo ---; grep -n "prototype, {$" src/Three.Legacy.js | tail -40; sed -n 95,135p src/Three.Legacy.js; grep -rn "Legacy" test/unit --include=*.js -l | grep -v "build/"; sed -n 105,150p examples/webgl_interactive_lines.html; git log --oneline -5 -- test/unit/src/core/Raycaster.tests.js src/core/Raycaster.js; git check-ignore build test/unit/build test/unit/three.source.unit.js; grep -n "linePrecision" -r build | cut -c1-120; git log --oneline -3 -- build
~~~

**Result 4**

~~~
exit code 0, 0.6s
src/core/Raycaster.js:30:				console.warn( 'THREE.Raycaster: params.PointCloud has been renamed to params.Points.' );
src/objects/Points.js:41:		var threshold = raycaster.params.Points.threshold;
examples/webgl_interactive_raycasting_points.html:200:				raycaster.params.Points.threshold = threshold;
docs/api/en/deprecated/DeprecatedList.html:126:		<p>Raycaster.params.PointCloud has been renamed to [page:Raycaster.params.Points].</p>
docs/api/zh/deprecated/DeprecatedList.html:106:		<p>Raycaster.params.PointCloud 已被重命名为 [page:Raycaster.params.Points]。</p>
---
src/core/Object3D.d.ts
src/core/Object3D.js
src/core/Raycaster.js
src/objects/Points.d.ts
src/objects/Sprite.js
src/objects/Points.js
src/objects/Line.js
src/objects/Mesh.js
src/objects/Sprite.d.ts
src/objects/Line.d.ts
src/objects/Mesh.d.ts
src/objects/InstancedMesh.js
src/objects/LOD.d.ts
src/objects/LOD.js
examples/js/lines/LineSegments2.js
examples/jsm/lines/LineSegments2.js
---
268:Object.assign( CurvePath.prototype, {
313:Object.assign( Path.prototype, {
364:Object.assign( Spline.prototype, {
428:Object.assign( Loader.prototype, {
469:Object.assign( ObjectLoader.prototype, {
482:Object.assign( Box2.prototype, {
510:Object.assign( Box3.prototype, {
583:Object.assign( Matrix3.prototype, {
616:Object.assign( Matrix4.prototype, {
735:Object.assign( Ray.prototype, {
758:Object.assign( Triangle.prototype, {
810:Object.assign( Shape.prototype, {
833:Object.assign( Vector2.prototype, {
856:Object.assign( Vector3.prototype, {
913:Object.assign( Vector4.prototype, {
932:Object.assign( Geometry.prototype, {
953:Object.assign( Object3D.prototype, {
986:Object.defineProperties( Object3D.prototype, {
1017:Object.assign( Mesh.prototype, {
1027:Object.defineProperties( Mesh.prototype, {
1045:Object.defineProperties( LOD.prototype, {
1110:Object.defineProperties( Light.prototype, {
1216:Object.defineProperties( BufferAttribute.prototype, {
1243:Object.assign( BufferAttribute.prototype, {
1263:Object.assign( BufferGeometry.prototype, {
1338:Object.defineProperties( BufferGeometry.prototype, {
1359:Object.defineProperties( InterleavedBuffer.prototype, {
1378:Object.assign( InterleavedBuffer.prototype, {
1395:Object.assign( ExtrudeBufferGeometry.prototype, {
1419:Object.defineProperties( Uniform.prototype, {
1441:Object.defineProperties( Material.prototype, {
1509:Object.defineProperties( MeshPhongMaterial.prototype, {
1527:Object.defineProperties( ShaderMaterial.prototype, {
1548:Object.assign( WebGLRenderer.prototype, {
1695:Object.defineProperties( WebGLRenderer.prototype, {
1782:Object.defineProperties( WebGLShadowMap.prototype, {
1835:Object.defineProperties( WebGLRenderTarget.prototype, {
1982:Object.defineProperties( Audio.prototype, {
export function Face4( a, b, c, d, normal, color, materialIndex ) {

	console.warn( 'THREE.Face4 has been removed. A THREE.Face3 will be created instead.' );
	return new Face3( a, b, c, normal, color, materialIndex );

}

export var LineStrip = 0;
export var LinePieces = 1;
export var NoColors = 0;
export var FaceColors = 1;
export var VertexColors = 2;

export function MeshFaceMaterial( materials ) {

	console.warn( 'THREE.MeshFaceMaterial has been removed. Use an Array instead.' );
	return materials;

}

export function MultiMaterial( materials ) {

	if ( materials === undefined ) materials = [];

	console.warn( 'THREE.MultiMaterial has been removed. Use an Array instead.' );
	materials.isMultiMaterial = true;
	materials.materials = materials;
	materials.clone = function () {

		return materials.slice();

	};
	return materials;

}

export function PointCloud( geometry, material ) {

	console.warn( 'THREE.PointCloud has been renamed to THREE.Points.' );
	return new Points( geometry, material );

						object = new THREE.LineSegments( lineGeometry, lineMaterial );

					}

					object.position.x = Math.random() * 400 - 200;
					object.position.y = Math.random() * 400 - 200;
					object.position.z = Math.random() * 400 - 200;

					object.rotation.x = Math.random() * 2 * Math.PI;
					object.rotation.y = Math.random() * 2 * Math.PI;
					object.rotation.z = Math.random() * 2 * Math.PI;

					object.scale.x = Math.random() + 0.5;
					object.scale.y = Math.random() + 0.5;
					object.scale.z = Math.random() + 0.5;

					parentTransform.add( object );

				}

				scene.add( parentTransform );

				raycaster = new THREE.Raycaster();
				raycaster.linePrecision = 3;

				renderer = new THREE.WebGLRenderer( { antialias: true } );
				renderer.setPixelRatio( window.devicePixelRatio );
				renderer.setSize( window.innerWidth, window.innerHeight );
				container.appendChild( renderer.domElement );

				stats = new Stats();
				container.appendChild( stats.dom );

				document.addEventListener( 'mousemove', onDocumentMouseMove, false );

				//

				window.addEventListener( 'resize', onWindowResize, false );

			}

			function onWindowResize() {

				camera.aspect = window.innerWidth / window.innerHeight;
				camera.updateProjectionMatrix();

765acdcd3 Expose Raycaster.camera
c572f96b9 Clean up
2fda472d6 Sprite: fix raycasting bugs
81389ed5f add optionalTarget parameter to Raycaster.intersectObject(s) to allow array reuse
6c3d1e9ef Fixed "ok" parameters: comma used instead of &&.
test/unit/three.source.unit.js
build/three.js:27652:			var precision = raycaster.linePrecision;
build/three.js:45663:		linePrecision: 1,
build/three.module.js:27644:		var precision = raycaster.linePrecision;
build/three.module.js:45655:	linePrecision: 1,
build/three.min.js:703:1))}else console.warn("THREE.Line.computeLineDistances(): Computation only possible with non-inde
build/three.min.js:922:copy:function(a){qb.prototype.copy.call(this,a);this.meshPerAttribute=a.meshPerAttribute;return t
148ac7089 Updated builds.
5b48d9c4e Updated builds.
882a7ca96 Updated builds.

~~~

#### 5. bash

~~~
{
 "command": "cd /testbed && cat test/rollup.unit.config.js; grep -n \"Raycaster\" -r test/unit --include=*.js | grep -v build/ | cut -c1-160 | head -20; npm test 2>&1 | tail -12; git status --short",
 "timeout_s": 600
}
~~~

**Result 5**

~~~
exit code 0, 9.4s
function glsl() {

	return {

		transform( code, id ) {

			if ( /\.glsl$/.test( id ) === false ) return;

			var transformedCode = 'export default ' + JSON.stringify(
				code
					.replace( /[ \t]*\/\/.*\n/g, '' )
					.replace( /[ \t]*\/\*[\s\S]*?\*\//g, '' )
					.replace( /\n{2,}/g, '\n' )
			) + ';';
			return {
				code: transformedCode,
				map: { mappings: '' }
			};

		}

	};

}

export default [
	// editor unit conf
	{
		input: 'test/three.editor.unit.js',
		plugins: [
			glsl()
		],
		// sourceMap: true,
		output: [
			{
				format: 'umd',
				name: 'THREE',
				file: 'test/unit/three.editor.unit.js',
				intro: 'QUnit.module( "Editor", () => {',
				outro: '} );',
				indent: '\t',
			}
		]
	},
	// example unit conf
	{
		input: 'test/three.example.unit.js',
		plugins: [
			glsl()
		],
		// sourceMap: true,
		output: [
			{
				format: 'umd',
				name: 'THREE',
				file: 'test/unit/three.example.unit.js',
				intro: 'QUnit.module( "Example", () => {',
				outro: '} );',
				indent: '\t',
			}
		]
	},
	// source unit conf
	{
		input: 'test/three.source.unit.js',
		plugins: [
			glsl()
		],
		// sourceMap: true,
		output: [
			{
				format: 'umd',
				name: 'THREE',
				file: 'test/unit/three.source.unit.js',
				intro: 'QUnit.module( "Source", () => {',
				outro: '} );',
				indent: '\t',
			}
		]
	},
];
test/unit/src/core/Raycaster.tests.js:6:import { Raycaster } from '../../../../src/core/Raycaster';
test/unit/src/core/Raycaster.tests.js:20:function getRaycaster() {
test/unit/src/core/Raycaster.tests.js:22:	return new Raycaster(
test/unit/src/core/Raycaster.tests.js:73:	QUnit.module( 'Raycaster', () => {
test/unit/src/core/Raycaster.tests.js:93:			var a = new Raycaster( origin.clone(), direction.clone() );
test/unit/src/core/Raycaster.tests.js:109:			var raycaster = new Raycaster();
test/unit/src/core/Raycaster.tests.js:143:			var raycaster = new Raycaster();
test/unit/src/core/Raycaster.tests.js:161:			var raycaster = getRaycaster();
test/unit/src/core/Raycaster.tests.js:181:			var raycaster = getRaycaster();
test/unit/src/objects/LOD.tests.js:7:import { Raycaster } from '../../../../src/core/Raycaster';
test/unit/src/objects/LOD.tests.js:117:			var raycaster = new Raycaster();
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual: false
  expected: true
  stack:     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:67244:12)
  ...
1..1644
# pass 698
# skip 0
# todo 945
# fail 1
 M package-lock.json
 M package.json

~~~

#### 6. bash

~~~
cd /testbed && grep -n "raycast" -A75 examples/jsm/lines/LineSegments2.js | head -150; sed -n 95,150p docs/api/en/deprecated/DeprecatedList.html; echo; sed -n 85,125p docs/api/zh/deprecated/DeprecatedList.html; grep -rn "@deprecated" src/core/*.d.ts | head; grep -rn "console.warn" test/unit/src | head -5; npx qunit -r tap test/unit/three.source.unit.js | grep -A12 "^not ok" | grep -v TODO | grep -B1 -A10 "failed" | head -30; ls docs/api; grep -rn "threshold" docs/examples docs/manual -l
~~~

**Result 6**

~~~
exit code 1, 2.4s
70:	raycast: ( function () {
71-
72-		var start = new Vector4();
73-		var end = new Vector4();
74-
75-		var ssOrigin = new Vector4();
76-		var ssOrigin3 = new Vector3();
77-		var mvMatrix = new Matrix4();
78-		var line = new Line3();
79-		var closestPoint = new Vector3();
80-
81:		return function raycast( raycaster, intersects ) {
82-
83:			if ( raycaster.camera === null ) {
84-
85:				console.error( 'LineSegments2: "Raycaster.camera" needs to be set in order to raycast against LineSegments2.' );
86-
87-			}
88-
89:			var ray = raycaster.ray;
90:			var camera = raycaster.camera;
91-			var projectionMatrix = camera.projectionMatrix;
92-
93-			var geometry = this.geometry;
94-			var material = this.material;
95-			var resolution = material.resolution;
96-			var lineWidth = material.linewidth;
97-
98-			var instanceStart = geometry.attributes.instanceStart;
99-			var instanceEnd = geometry.attributes.instanceEnd;
100-
101-			// pick a point 1 unit out along the ray to avoid the ray origin
102-			// sitting at the camera origin which will cause "w" to be 0 when
103-			// applying the projection matrix.
104-			ray.at( 1, ssOrigin );
105-
106-			// ndc space [ - 1.0, 1.0 ]
107-			ssOrigin.w = 1;
108-			ssOrigin.applyMatrix4( camera.matrixWorldInverse );
109-			ssOrigin.applyMatrix4( projectionMatrix );
110-			ssOrigin.multiplyScalar( 1 / ssOrigin.w );
111-
112-			// screen space
113-			ssOrigin.x *= resolution.x / 2;
114-			ssOrigin.y *= resolution.y / 2;
115-			ssOrigin.z = 0;
116-
117-			ssOrigin3.copy( ssOrigin );
118-
119-			var matrixWorld = this.matrixWorld;
120-			mvMatrix.multiplyMatrices( camera.matrixWorldInverse, matrixWorld );
121-
122-			for ( var i = 0, l = instanceStart.count; i < l; i ++ ) {
123-
124-				start.fromBufferAttribute( instanceStart, i );
125-				end.fromBufferAttribute( instanceEnd, i );
126-
127-				start.w = 1;
128-				end.w = 1;
129-
130-				// camera space
131-				start.applyMatrix4( mvMatrix );
132-				end.applyMatrix4( mvMatrix );
133-
134-				// clip space
135-				start.applyMatrix4( projectionMatrix );
136-				end.applyMatrix4( projectionMatrix );
137-
138-				// ndc space [ - 1.0, 1.0 ]
139-				start.multiplyScalar( 1 / start.w );
140-				end.multiplyScalar( 1 / end.w );
141-
142-				// skip the segment if it's outside the camera near and far planes
143-				var isBehindCameraNear = start.z < - 1 && end.z < - 1;
144-				var isPastCameraFar = start.z > 1 && end.z > 1;
145-				if ( isBehindCameraNear || isPastCameraFar ) {
146-
147-					continue;
148-
149-				}
150-
151-				// screen space
152-				start.x *= resolution.x / 2;
153-				start.y *= resolution.y / 2;
154-
155-				end.x *= resolution.x / 2;
156-				end.y *= resolution.y / 2;
157-
158-				// create 2d segment
159-				line.start.copy( start );
160-				line.start.z = 0;
161-
162-				line.end.copy( end );
163-				line.end.z = 0;
164-
165-				// get closest point on ray to segment
		<h3>[page:PerspectiveCamera]</h3>
		<p>
		PerspectiveCamera.setLens() is deprecated. Use [page:PerspectiveCamera.setFocalLength]()
		 and [page:PerspectiveCamera.filmGauge]() for a photographic setup.
		</p>







		<h2>Constants</h2>

		<h3>[page:LineStrip]</h3>

		<h3>[page:LinePieces]</h3>
		<p>
		LinePieces mode is no longer supported for [page:Line]s. Create a [page:LineSegments] instead.
		</p>





		<h2>Core</h2>

		<h3>[page:EventDispatcher]</h3>
		<p>EventDispatcher.apply has been removed. Inherit or Object.assign the prototype to mix-in instead.</p>

		<h3>[page:Raycaster]</h3>
		<p>Raycaster.params.PointCloud has been renamed to [page:Raycaster.params.Points].</p>


		<h3>[page:Uniform]</h3>
		<p>
			Uniform.dynamic has been removed. Use object.onBeforeRender() instead.<br /><br />

			Uniform.onUpdate has been removed. Use object.onBeforeRender() instead.
		</p>






		<h2>Extras</h2>

		<h3>[page:ClosedSplineCurve3]</h3>
		<p>ClosedSplineCurve3 has been deprecated. Use [page:CatmullRomCurve3] instead.</p>

		<h3>[page:SplineCurve3]</h3>
		<p>SplineCurve3 has been deprecated. Use [page:CatmullRomCurve3] instead.</p>






		<h2>常量（Constants）</h2>

		<h3>[page:LineStrip]</h3>

		<h3>[page:LinePieces]</h3>
		<p>
		LinePieces mode 已经不再对 [page:Line]s 进行支持。 请创建一个 [page:LineSegments] 。
		</p>





		<h2>核心（Core）</h2>

		<h3>[page:EventDispatcher]</h3>
		<p>EventDispatcher.apply 已被删除。 请继承或者Object.assign其原型来“混合”。Inherit or Object.assign the prototype to mix-in。</p>

		<h3>[page:Raycaster]</h3>
		<p>Raycaster.params.PointCloud 已被重命名为 [page:Raycaster.params.Points]。</p>


		<h3>[page:Uniform]</h3>
		<p>
			Uniform.dynamic 已被删除。 请使用object.onBeforeRender()。<br /><br />

			Uniform.onUpdate 已被删除。 请使用object.onBeforeRender() 。
		</p>






		<h2>附件（Extras）</h2>

		<h3>[page:ClosedSplineCurve3]</h3>
		<p>ClosedSplineCurve3 已被弃用。 请使用[page:CatmullRomCurve3]。</p>

src/core/BufferAttribute.d.ts:81: * @deprecated THREE.Int8Attribute has been removed. Use new THREE.Int8BufferAttribute() instead.
src/core/BufferAttribute.d.ts:90: * @deprecated THREE.Uint8Attribute has been removed. Use new THREE.Uint8BufferAttribute() instead.
src/core/BufferAttribute.d.ts:99: * @deprecated THREE.Uint8ClampedAttribute has been removed. Use new THREE.Uint8ClampedBufferAttribute() instead.
src/core/BufferAttribute.d.ts:108: * @deprecated THREE.Int16Attribute has been removed. Use new THREE.Int16BufferAttribute() instead.
src/core/BufferAttribute.d.ts:117: * @deprecated THREE.Uint16Attribute has been removed. Use new THREE.Uint16BufferAttribute() instead.
src/core/BufferAttribute.d.ts:126: * @deprecated THREE.Int32Attribute has been removed. Use new THREE.Int32BufferAttribute() instead.
src/core/BufferAttribute.d.ts:135: * @deprecated THREE.Uint32Attribute has been removed. Use new THREE.Uint32BufferAttribute() instead.
src/core/BufferAttribute.d.ts:144: * @deprecated THREE.Float32Attribute has been removed. Use new THREE.Float32BufferAttribute() instead.
src/core/BufferAttribute.d.ts:153: * @deprecated THREE.Float64Attribute has been removed. Use new THREE.Float64BufferAttribute() instead.
src/core/BufferGeometry.d.ts:118:	 * @deprecated Use {@link BufferGeometry#groups .groups} instead.
THREE.KeyframeTrack: Value is not a valid number. NumberKeyframeTrack {
  name: '.material.opacity',
  times: Float32Array(2) [ 0, 1 ],
  values: Float32Array(2) [ 0, NaN ],
  createInterpolant: [Function: InterpolantFactoryMethodLinear]
} 1 NaN
THREE.BufferGeometry.merge(): Overwriting original geometry, starting at offset=0. Use BufferGeometryUtils.mergeBufferGeometries() for lossless merge.
THREE.Color: Alpha component of hsl(270,50%,75%,0.5) will be ignored.
THREE.Color: Alpha component of rgba(255,0,0,0.5) will be ignored.
THREE.Color: Alpha component of rgba(100%,50%,10%, 0.5) will be ignored.
THREE.Color: Alpha component of rgba( 100% ,50%  ,  10%, 0.5 ) will be ignored.
THREE.Color: Alpha component of hsla(360,100%,50%,0.5) will be ignored.
THREE.Color: Alpha component of hsla( 360,  100% , 50%,  0.5 ) will be ignored.
  message: "Died on test #1     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:36585:10): self is not defined"
  severity: failed
  actual: null
  expected: undefined
  stack: ReferenceError: self is not defined
    at mockPerformance (/testbed/test/unit/three.source.unit.js:36533:5)
    at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:36594:5)
  ...
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual: false
--
  ---
  message: "beforeEach failed on Extending: Cannot read properties of undefined (reading 'length')"
  severity: todo
  actual: null
  expected: undefined
  stack: TypeError: Cannot read properties of undefined (reading 'length')
    at new ParametricBufferGeometry (/testbed/test/unit/three.source.unit.js:22561:13)
    at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:50064:6)
  ...
  ---
  message: "everything's gonna be alright"
  severity: todo
--
  ---
  message: "beforeEach failed on Instancing: Cannot read properties of undefined (reading 'length')"
  severity: todo
  actual: null
CONTRIBUTING.md
en
zh

~~~

#### 7. edit

~~~
{
 "path": "/testbed/test/unit/src/core/Raycaster.tests.js",
 "old": "\t\tQUnit.todo( \"linePrecision\", ( assert ) => {\n\n\t\t\tassert.ok( false, \"everything's gonna be alright\" );\n\n\t\t} );\n",
 "new": "\t\tQUnit.test( \"params\", ( assert ) => {\n\n\t\t\tvar a = new Raycaster();\n\t\t\tvar b = new Raycaster();\n\n\t\t\tassert.strictEqual( a.params.Line.threshold, 1, \"Line threshold defaults to 1\" );\n\t\t\tassert.strictEqual( a.params.Points.threshold, 1, \"Points threshold defaults to 1\" );\n\n\t\t\ta.params.Line.threshold = 42;\n\t\t\ta.params.Points.threshold = 42;\n\n\t\t\tassert.strictEqual( b.params.Line.threshold, 1, \"Line threshold is not shared between instances\" );\n\t\t\tassert.strictEqual( b.params.Points.threshold, 1, \"Points threshold is not shared between instances\" );\n\n\t\t} );\n\n\t\tQUnit.test( \"linePrecision (deprecated)\", ( assert ) => {\n\n\t\t\tvar raycaster = new Raycaster();\n\t\t\tvar warn = console.warn;\n\t\t\tvar warnings = 0;\n\t\t\tconsole.warn = function () {\n\n\t\t\t\twarnings ++;\n\n\t\t\t};\n\n\t\t\ttry {\n\n\t\t\t\tassert.strictEqual( raycaster.linePrecision, 1, \"default is forwarded\" );\n\t\t\t\traycaster.linePrecision = 3;\n\t\t\t\tassert.strictEqual( raycaster.params.Line.threshold, 3, \"setter is forwarded\" );\n\t\t\t\tassert.strictEqual( raycaster.linePrecision, 3, \"getter is forwarded\" );\n\t\t\t\tassert.strictEqual( raycaster.params.Points.threshold, 1, \"Points threshold is untouched\" );\n\n\t\t\t} finally {\n\n\t\t\t\tconsole.warn = warn;\n\n\t\t\t}\n\n\t\t\tassert.strictEqual( warnings, 3, \"each access warns\" );\n\n\t\t} );\n"
}
~~~

**Result 7**

~~~
Edited /testbed/test/unit/src/core/Raycaster.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/test/unit/src/core/Raycaster.tests.js",
 "old": "\t\t\t\tassert.ok( intersections[ i ].distance <= intersections[ i + 1 ].distance, \"intersections are sorted\" );\n\n\t\t\t}\n\n\t\t} );\n\n\t} );\n\n} );",
 "new": "\t\t\t\tassert.ok( intersections[ i ].distance <= intersections[ i + 1 ].distance, \"intersections are sorted\" );\n\n\t\t\t}\n\n\t\t} );\n\n\t\tQUnit.test( \"Line intersection threshold\", ( assert ) => {\n\n\t\t\tvar points = [ new Vector3( - 1, 2, - 10 ), new Vector3( 1, 2, - 10 ) ];\n\n\t\t\tvar geometry = new Geometry();\n\t\t\tgeometry.vertices = points;\n\n\t\t\tvar bufferGeometry = new BufferGeometry().setFromPoints( points );\n\n\t\t\tvar indexedGeometry = new BufferGeometry().setFromPoints( points );\n\t\t\tindexedGeometry.setIndex( [ 0, 1 ] );\n\n\t\t\t[ geometry, bufferGeometry, indexedGeometry ].forEach( function ( geometry ) {\n\n\t\t\t\t[ Line, LineSegments, LineLoop ].forEach( function ( Type ) {\n\n\t\t\t\t\tvar raycaster = getRaycaster();\n\t\t\t\t\tvar object = new Type( geometry );\n\t\t\t\t\tvar name = object.type + \" / \" + geometry.type;\n\n\t\t\t\t\tassert.strictEqual( raycaster.intersectObject( object ).length, 0, name + \": missed with default threshold\" );\n\n\t\t\t\t\traycaster.params.Points.threshold = 42;\n\t\t\t\t\tassert.strictEqual( raycaster.intersectObject( object ).length, 0, name + \": Points threshold has no effect\" );\n\n\t\t\t\t\traycaster.params.Line.threshold = 1.9;\n\t\t\t\t\tassert.strictEqual( raycaster.intersectObject( object ).length, 0, name + \": missed with too small threshold\" );\n\n\t\t\t\t\traycaster.params.Line.threshold = 2.1;\n\t\t\t\t\tassert.ok( raycaster.intersectObject( object ).length > 0, name + \": hit with sufficient threshold\" );\n\n\t\t\t\t} );\n\n\t\t\t} );\n\n\t\t} );\n\n\t\tQUnit.test( \"Points intersection threshold\", ( assert ) => {\n\n\t\t\tvar raycaster = getRaycaster();\n\t\t\tvar points = new Points( new BufferGeometry().setFromPoints( [ new Vector3( 0, 2, - 10 ) ] ) );\n\n\t\t\traycaster.params.Line.threshold = 42;\n\t\t\tassert.strictEqual( raycaster.intersectObject( points ).length, 0, \"Line threshold has no effect\" );\n\n\t\t\traycaster.params.Points.threshold = 1.9;\n\t\t\tassert.strictEqual( raycaster.intersectObject( points ).length, 0, \"missed with too small threshold\" );\n\n\t\t\traycaster.params.Points.threshold = 2.1;\n\t\t\tassert.strictEqual( raycaster.intersectObject( points ).length, 1, \"hit with sufficient threshold\" );\n\n\t\t} );\n\n\t} );\n\n} );"
}
~~~

**Result 8**

~~~
Edited /testbed/test/unit/src/core/Raycaster.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/test/unit/src/core/Raycaster.tests.js",
 "old": "import { SphereGeometry }",
 "new": "import { Line } from '../../../../src/objects/Line';\nimport { LineLoop } from '../../../../src/objects/LineLoop';\nimport { LineSegments } from '../../../../src/objects/LineSegments';\nimport { Points } from '../../../../src/objects/Points';\nimport { BufferGeometry } from '../../../../src/core/BufferGeometry';\nimport { Geometry } from '../../../../src/core/Geometry';\nimport { SphereGeometry }"
}
~~~

**Result 9**

~~~
Edited /testbed/test/unit/src/core/Raycaster.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed && npm test 2>&1 | grep -E \"^(not ok|# )\" | grep -v \"TODO\\|# todo\" ; npx qunit -r tap test/unit/three.source.unit.js | grep -A6 -E \"^not ok.*Raycaster\"",
 "timeout_s": 600
}
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/core/Raycaster.js",
 "old": "\t\tLine: {},",
 "new": "\t\tLine: { threshold: 1 },"
}
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/core/Raycaster.js",
 "old": "Object.assign( Raycaster.prototype, {\n\n\tlinePrecision: 1,\n\n",
 "new": "Object.defineProperties( Raycaster.prototype, {\n\n\tlinePrecision: {\n\t\tget: function () {\n\n\t\t\tconsole.warn( 'THREE.Raycaster: .linePrecision has been deprecated. Use .params.Line.threshold instead.' );\n\t\t\treturn this.params.Line.threshold;\n\n\t\t},\n\t\tset: function ( value ) {\n\n\t\t\tconsole.warn( 'THREE.Raycaster: .linePrecision has been deprecated. Use .params.Line.threshold instead.' );\n\t\t\tthis.params.Line.threshold = value;\n\n\t\t}\n\t}\n\n} );\n\nObject.assign( Raycaster.prototype, {\n\n"
}
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/core/Raycaster.d.ts",
 "old": "\tLine?: any;",
 "new": "\tLine?: { threshold: number };"
}
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/core/Raycaster.d.ts",
 "old": "\t * The precision factor of the raycaster when intersecting Line objects.\n",
 "new": "\t * The precision factor of the raycaster when intersecting Line objects.\n\t * @deprecated Use {@link Raycaster#params .params.Line.threshold} instead.\n"
}
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/objects/Line.js",
 "old": "\t\tvar precision = raycaster.linePrecision;\n\n\t\tvar geometry = this.geometry;\n\t\tvar matrixWorld = this.matrixWorld;\n",
 "new": "\t\tvar geometry = this.geometry;\n\t\tvar matrixWorld = this.matrixWorld;\n\t\tvar threshold = raycaster.params.Line.threshold;\n"
}
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/objects/Line.js",
 "old": "\t\t_sphere.radius += precision;",
 "new": "\t\t_sphere.radius += threshold;"
}
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/objects/Line.js",
 "old": "\t\tvar localPrecision = precision / ( ( this.scale.x + this.scale.y + this.scale.z ) / 3 );\n\t\tvar localPrecisionSq = localPrecision * localPrecision;",
 "new": "\t\tvar localThreshold = threshold / ( ( this.scale.x + this.scale.y + this.scale.z ) / 3 );\n\t\tvar localThresholdSq = localThreshold * localThreshold;"
}
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/objects/Line.js",
 "old": "distSq > localPrecisionSq",
 "new": "distSq > localThresholdSq",
 "replace_all": true
}
~~~

#### 19. edit

~~~
{
 "path": "/testbed/examples/webgl_interactive_lines.html",
 "old": "raycaster.linePrecision = 3;",
 "new": "raycaster.params.Line.threshold = 3;"
}
~~~

#### 20. edit

~~~
{
 "path": "/testbed/docs/api/en/core/Raycaster.html",
 "old": "\t\t<h3>[property:float linePrecision]</h3>\n\t\t<p>\n\t\tThe precision factor of the raycaster when intersecting [page:Line] objects.\n\t\t</p>\n\n",
 "new": ""
}
~~~

**Result 10**

~~~
exit code 0, 11.5s
not ok 268 Source > Core > Clock > clock with performance
not ok 389 Source > Core > Raycaster > params
not ok 390 Source > Core > Raycaster > linePrecision (deprecated)
not ok 396 Source > Core > Raycaster > Line intersection threshold
# pass 699
# skip 0
# fail 4
THREE.KeyframeTrack: Value is not a valid number. NumberKeyframeTrack {
  name: '.material.opacity',
  times: Float32Array(2) [ 0, 1 ],
  values: Float32Array(2) [ 0, NaN ],
  createInterpolant: [Function: InterpolantFactoryMethodLinear]
} 1 NaN
THREE.BufferGeometry.merge(): Overwriting original geometry, starting at offset=0. Use BufferGeometryUtils.mergeBufferGeometries() for lossless merge.
THREE.Color: Alpha component of hsl(270,50%,75%,0.5) will be ignored.
THREE.Color: Alpha component of rgba(255,0,0,0.5) will be ignored.
THREE.Color: Alpha component of rgba(100%,50%,10%, 0.5) will be ignored.
THREE.Color: Alpha component of rgba( 100% ,50%  ,  10%, 0.5 ) will be ignored.
THREE.Color: Alpha component of hsla(360,100%,50%,0.5) will be ignored.
THREE.Color: Alpha component of hsla( 360,  100% , 50%,  0.5 ) will be ignored.
not ok 388 # TODO Source > Core > Raycaster > Instancing
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual: false
  expected: true
  stack:     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:38841:12)
--
not ok 389 Source > Core > Raycaster > params
  ---
  message: "Line threshold defaults to 1"
  severity: failed
  actual: undefined
  expected: 1
  stack:     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:38851:12)
--
not ok 390 Source > Core > Raycaster > linePrecision (deprecated)
  ---
  message: "setter is forwarded"
  severity: failed
  actual: undefined
  expected: 3
  stack:     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:38877:13)
--
not ok 396 Source > Core > Raycaster > Line intersection threshold
  ---
  message: "Line / Geometry: hit with sufficient threshold"
  severity: failed
  actual: false
  expected: true
  stack:     at /testbed/test/unit/three.source.unit.js:39030:14

~~~

**Result 11**

~~~
Edited /testbed/src/core/Raycaster.js (1 replacement(s)).
~~~

**Result 12**

~~~
Edited /testbed/src/core/Raycaster.js (1 replacement(s)).
~~~

**Result 13**

~~~
Edited /testbed/src/core/Raycaster.d.ts (1 replacement(s)).
~~~

**Result 14**

~~~
Edited /testbed/src/core/Raycaster.d.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/docs/api/en/core/Raycaster.html",
 "old": "\tLine: {},\n\tLOD: {},\n\tPoints: { threshold: 1 },\n\tSprite: {}\n}\n\t\t\t</code>\n",
 "new": "\tLine: { threshold: 1 },\n\tLOD: {},\n\tPoints: { threshold: 1 },\n\tSprite: {}\n}\n\t\t\t</code>\n\n\t\tWhere *threshold* is the precision of the raycaster when intersecting [page:Line] or [page:Points] objects, in world units.\n"
}
~~~

**Result 15**

~~~
Edited /testbed/src/objects/Line.js (1 replacement(s)).
~~~

**Result 16**

~~~
Edited /testbed/src/objects/Line.js (1 replacement(s)).
~~~

**Result 17**

~~~
Edited /testbed/src/objects/Line.js (1 replacement(s)).
~~~

**Result 18**

~~~
Edited /testbed/src/objects/Line.js (3 replacement(s)).
~~~

**Result 19**

~~~
Edited /testbed/examples/webgl_interactive_lines.html (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/docs/api/zh/core/Raycaster.html",
 "old": "\t\t<h3>[property:float linePrecision]</h3>\n\t\t<p>\n\n\t\t\traycaster与[page:Line]（线）物体相交时的精度因数。\n\n\t\t</p>\n\n",
 "new": ""
}
~~~

**Result 20**

~~~
Edited /testbed/docs/api/en/core/Raycaster.html (1 replacement(s)).
~~~

**Result 21**

~~~
Edited /testbed/docs/api/en/core/Raycaster.html (1 replacement(s)).
~~~

**Result 22**

~~~
Edited /testbed/docs/api/zh/core/Raycaster.html (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/docs/api/zh/core/Raycaster.html",
 "old": "\tLine: {},\n\tLOD: {},\n\tPoints: { threshold: 1 },\n\tSprite: {}\n}\n\t\t\t</code>\n",
 "new": "\tLine: { threshold: 1 },\n\tLOD: {},\n\tPoints: { threshold: 1 },\n\tSprite: {}\n}\n\t\t\t</code>\n\n\t\t\t其中，*threshold*是raycaster与[page:Line]（线）或[page:Points]（点）物体相交时的精度，以世界单位表示。\n"
}
~~~

**Result 23**

~~~
Edited /testbed/docs/api/zh/core/Raycaster.html (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/docs/api/en/deprecated/DeprecatedList.html",
 "old": "\t\t<p>Raycaster.params.PointCloud has been renamed to [page:Raycaster.params.Points].</p>\n",
 "new": "\t\t<p>\n\t\t\tRaycaster.params.PointCloud has been renamed to [page:Raycaster.params.Points].<br /><br />\n\n\t\t\tRaycaster.linePrecision has been deprecated. Use [page:Raycaster.params.Line.threshold] instead.\n\t\t</p>\n"
}
~~~

**Result 24**

~~~
Edited /testbed/docs/api/en/deprecated/DeprecatedList.html (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/docs/api/zh/deprecated/DeprecatedList.html",
 "old": "\t\t<p>Raycaster.params.PointCloud 已被重命名为 [page:Raycaster.params.Points]。</p>\n",
 "new": "\t\t<p>\n\t\t\tRaycaster.params.PointCloud 已被重命名为 [page:Raycaster.params.Points]。<br /><br />\n\n\t\t\tRaycaster.linePrecision 已被弃用。 请使用 [page:Raycaster.params.Line.threshold]。\n\t\t</p>\n"
}
~~~

**Result 25**

~~~
Edited /testbed/docs/api/zh/deprecated/DeprecatedList.html (1 replacement(s)).
~~~

#### 26. bash

~~~
{
 "command": "cd /testbed && npm test 2>&1 | grep -E \"^(not ok|# )\" | grep -v \"TODO\\|# todo\"; npx eslint src/core/Raycaster.js src/core/Raycaster.d.ts src/objects/Line.js; npx tsc -p utils/build/tsconfig.lint.json | head; npx tsc -p utils/build/tsconfig-examples.lint.json | head; grep -rniE \"localPrecision|linePrecision|\\bprecision\\b\" src/objects src/core/Raycaster*; git status --short; git diff -- src docs examples | head -260",
 "timeout_s": 600
}
~~~

**Result 26**

~~~
exit code 0, 18.6s
not ok 268 Source > Core > Clock > clock with performance
# pass 702
# skip 0
# fail 1
src/core/Raycaster.d.ts:68:	 * The precision factor of the raycaster when intersecting Line objects.
src/core/Raycaster.d.ts:71:	linePrecision: number;
src/core/Raycaster.js:67:	linePrecision: {
src/core/Raycaster.js:70:			console.warn( 'THREE.Raycaster: .linePrecision has been deprecated. Use .params.Line.threshold instead.' );
src/core/Raycaster.js:76:			console.warn( 'THREE.Raycaster: .linePrecision has been deprecated. Use .params.Line.threshold instead.' );
 M docs/api/en/core/Raycaster.html
 M docs/api/en/deprecated/DeprecatedList.html
 M docs/api/zh/core/Raycaster.html
 M docs/api/zh/deprecated/DeprecatedList.html
 M examples/webgl_interactive_lines.html
 M package-lock.json
 M package.json
 M src/core/Raycaster.d.ts
 M src/core/Raycaster.js
 M src/objects/Line.js
 M test/unit/src/core/Raycaster.tests.js
diff --git a/docs/api/en/core/Raycaster.html b/docs/api/en/core/Raycaster.html
index 3ba8d30a7..b91cf3796 100644
--- a/docs/api/en/core/Raycaster.html
+++ b/docs/api/en/core/Raycaster.html
@@ -93,11 +93,6 @@
        This value shouldn't be negative and should be larger than the near property.
        </p>

-		<h3>[property:float linePrecision]</h3>
-		<p>
-		The precision factor of the raycaster when intersecting [page:Line] objects.
-		</p>
-
        <h3>[property:float near]</h3>
        <p>
        The near factor of the raycaster. This value indicates which objects can be discarded based on the distance.
@@ -119,13 +114,15 @@
            <code>
 {
    Mesh: {},
-	Line: {},
+	Line: { threshold: 1 },
    LOD: {},
    Points: { threshold: 1 },
    Sprite: {}
 }
            </code>

+		Where *threshold* is the precision of the raycaster when intersecting [page:Line] or [page:Points] objects, in world units.
+
        </p>

        <h3>[property:Ray ray]</h3>
diff --git a/docs/api/en/deprecated/DeprecatedList.html b/docs/api/en/deprecated/DeprecatedList.html
index 7c76b7ebe..1ee4f565f 100644
--- a/docs/api/en/deprecated/DeprecatedList.html
+++ b/docs/api/en/deprecated/DeprecatedList.html
@@ -123,7 +123,11 @@
        <p>EventDispatcher.apply has been removed. Inherit or Object.assign the prototype to mix-in instead.</p>

        <h3>[page:Raycaster]</h3>
-		<p>Raycaster.params.PointCloud has been renamed to [page:Raycaster.params.Points].</p>
+		<p>
+			Raycaster.params.PointCloud has been renamed to [page:Raycaster.params.Points].<br /><br />
+
+			Raycaster.linePrecision has been deprecated. Use [page:Raycaster.params.Line.threshold] instead.
+		</p>


        <h3>[page:Uniform]</h3>
diff --git a/docs/api/zh/core/Raycaster.html b/docs/api/zh/core/Raycaster.html
index 18ec26113..f2d670fb4 100644
--- a/docs/api/zh/core/Raycaster.html
+++ b/docs/api/zh/core/Raycaster.html
@@ -91,13 +91,6 @@
            这个值不应当为负，并且应当比near属性大。
        </p>

-		<h3>[property:float linePrecision]</h3>
-		<p>
-
-			raycaster与[page:Line]（线）物体相交时的精度因数。
-
-		</p>
-
        <h3>[property:float near]</h3>
        <p>
            raycaster的近距离因数（投射近点）。这个值表明哪些对象可以基于该距离而被raycaster所丢弃。
@@ -117,13 +110,15 @@
            具有以下属性的对象：<code>
 {
    Mesh: {},
-	Line: {},
+	Line: { threshold: 1 },
    LOD: {},
    Points: { threshold: 1 },
    Sprite: {}
 }
            </code>

+			其中，*threshold*是raycaster与[page:Line]（线）或[page:Points]（点）物体相交时的精度，以世界单位表示。
+
        </p>

        <h3>[property:Ray ray]</h3>
diff --git a/docs/api/zh/deprecated/DeprecatedList.html b/docs/api/zh/deprecated/DeprecatedList.html
index 9fe372d64..771fb31b5 100644
--- a/docs/api/zh/deprecated/DeprecatedList.html
+++ b/docs/api/zh/deprecated/DeprecatedList.html
@@ -103,7 +103,11 @@
        <p>EventDispatcher.apply 已被删除。 请继承或者Object.assign其原型来“混合”。Inherit or Object.assign the prototype to mix-in。</p>

        <h3>[page:Raycaster]</h3>
-		<p>Raycaster.params.PointCloud 已被重命名为 [page:Raycaster.params.Points]。</p>
+		<p>
+			Raycaster.params.PointCloud 已被重命名为 [page:Raycaster.params.Points]。<br /><br />
+
+			Raycaster.linePrecision 已被弃用。 请使用 [page:Raycaster.params.Line.threshold]。
+		</p>


        <h3>[page:Uniform]</h3>
diff --git a/examples/webgl_interactive_lines.html b/examples/webgl_interactive_lines.html
index 5366ca856..db16acb70 100644
--- a/examples/webgl_interactive_lines.html
+++ b/examples/webgl_interactive_lines.html
@@ -125,7 +125,7 @@
                scene.add( parentTransform );

                raycaster = new THREE.Raycaster();
-				raycaster.linePrecision = 3;
+				raycaster.params.Line.threshold = 3;

                renderer = new THREE.WebGLRenderer( { antialias: true } );
                renderer.setPixelRatio( window.devicePixelRatio );
diff --git a/src/core/Raycaster.d.ts b/src/core/Raycaster.d.ts
index 30b21de2f..e3d851d28 100644
--- a/src/core/Raycaster.d.ts
+++ b/src/core/Raycaster.d.ts
@@ -19,7 +19,7 @@ export interface Intersection {

 export interface RaycasterParameters {
    Mesh?: any;
-	Line?: any;
+	Line?: { threshold: number };
    LOD?: any;
    Points?: { threshold: number };
    Sprite?: any;
@@ -66,6 +66,7 @@ export class Raycaster {

    /**
     * The precision factor of the raycaster when intersecting Line objects.
+	 * @deprecated Use {@link Raycaster#params .params.Line.threshold} instead.
     */
    linePrecision: number;

diff --git a/src/core/Raycaster.js b/src/core/Raycaster.js
index 926884f24..097a35229 100644
--- a/src/core/Raycaster.js
+++ b/src/core/Raycaster.js
@@ -17,7 +17,7 @@ function Raycaster( origin, direction, near, far ) {

    this.params = {
        Mesh: {},
-		Line: {},
+		Line: { threshold: 1 },
        LOD: {},
        Points: { threshold: 1 },
        Sprite: {}
@@ -62,9 +62,26 @@ function intersectObject( object, raycaster, intersects, recursive ) {

 }

-Object.assign( Raycaster.prototype, {
+Object.defineProperties( Raycaster.prototype, {
+
+	linePrecision: {
+		get: function () {
+
+			console.warn( 'THREE.Raycaster: .linePrecision has been deprecated. Use .params.Line.threshold instead.' );
+			return this.params.Line.threshold;

-	linePrecision: 1,
+		},
+		set: function ( value ) {
+
+			console.warn( 'THREE.Raycaster: .linePrecision has been deprecated. Use .params.Line.threshold instead.' );
+			this.params.Line.threshold = value;
+
+		}
+	}
+
+} );
+
+Object.assign( Raycaster.prototype, {

    set: function ( origin, direction ) {

diff --git a/src/objects/Line.js b/src/objects/Line.js
index 3a8575d90..1d54a0af1 100644
--- a/src/objects/Line.js
+++ b/src/objects/Line.js
@@ -93,10 +93,9 @@ Line.prototype = Object.assign( Object.create( Object3D.prototype ), {

    raycast: function ( raycaster, intersects ) {

-		var precision = raycaster.linePrecision;
-
        var geometry = this.geometry;
        var matrixWorld = this.matrixWorld;
+		var threshold = raycaster.params.Line.threshold;

        // Checking boundingSphere distance to ray

@@ -104,7 +103,7 @@ Line.prototype = Object.assign( Object.create( Object3D.prototype ), {

        _sphere.copy( geometry.boundingSphere );
        _sphere.applyMatrix4( matrixWorld );
-		_sphere.radius += precision;
+		_sphere.radius += threshold;

        if ( raycaster.ray.intersectsSphere( _sphere ) === false ) return;

@@ -113,8 +112,8 @@ Line.prototype = Object.assign( Object.create( Object3D.prototype ), {
        _inverseMatrix.getInverse( matrixWorld );
        _ray.copy( raycaster.ray ).applyMatrix4( _inverseMatrix );

-		var localPrecision = precision / ( ( this.scale.x + this.scale.y + this.scale.z ) / 3 );
-		var localPrecisionSq = localPrecision * localPrecision;
+		var localThreshold = threshold / ( ( this.scale.x + this.scale.y + this.scale.z ) / 3 );
+		var localThresholdSq = localThreshold * localThreshold;

        var vStart = new Vector3();
        var vEnd = new Vector3();
@@ -142,7 +141,7 @@ Line.prototype = Object.assign( Object.create( Object3D.prototype ), {

                    var distSq = _ray.distanceSqToSegment( vStart, vEnd, interRay, interSegment );

-					if ( distSq > localPrecisionSq ) continue;
+					if ( distSq > localThresholdSq ) continue;

                    interRay.applyMatrix4( this.matrixWorld ); //Move back to world space for distance calculation

@@ -174,7 +173,7 @@ Line.prototype = Object.assign( Object.create( Object3D.prototype ), {

                    var distSq = _ray.distanceSqToSegment( vStart, vEnd, interRay, interSegment );

-					if ( distSq > localPrecisionSq ) continue;
+					if ( distSq > localThresholdSq ) continue;

                    interRay.applyMatrix4( this.matrixWorld ); //Move back to world space for distance calculation

@@ -208,7 +207,7 @@ Line.prototype = Object.assign( Object.create( Object3D.prototype ), {

                var distSq = _ray.distanceSqToSegment( vertices[ i ], vertices[ i + 1 ], interRay, interSegment );

-				if ( distSq > localPrecisionSq ) continue;
+				if ( distSq > localThresholdSq ) continue;

                interRay.applyMatrix4( this.matrixWorld ); //Move back to world space for distance calculation


~~~

**Assistant**

~~~
Line and point raycasting now use the same setting, exactly as the issue proposed:

```javascript
raycaster.params.Line.threshold = 42;
raycaster.params.Points.threshold = 42;
```

All raycaster tests pass, including the new ones, and ESLint on the changed files and the type checks are clean. One unrelated test, `Clock > clock with performance`, still fails with `self is not defined`; it failed before my change too.

**What changed**
- **Default:** `params.Line.threshold` starts at 1, the same value `linePrecision` had, so default behaviour is unchanged. `LineSegments` and `LineLoop` pick it up through `Line`.
- **Old property:** the issue suggested removing `linePrecision`. I kept it as a deprecated alias that logs a warning and forwards to `params.Line.threshold`, so existing code keeps working. `params.PointCloud` is already handled this way.
- **Types:** `params.Line` is now typed like `params.Points`, and `linePrecision` is marked `@deprecated`. In strict TypeScript, `raycaster.params.Line.threshold` now needs the same undefined check that `Points` already does.
- **Docs and example:** the English and Chinese docs now describe `threshold` for both lines and points, and the deprecated list covers `linePrecision`. The `webgl_interactive_lines` example uses the new setting.

**Tests:** I added cases to `Raycaster.tests.js` for the defaults, the deprecated alias, and hits and misses for all three line types and for points.

I didn't regenerate the files in `build/`, since the project updates those in separate commits. Until that happens, the `webgl_interactive_lines` example runs against the old build, which ignores the new setting and uses a precision of 1 instead of 3.
~~~

Session completed.
