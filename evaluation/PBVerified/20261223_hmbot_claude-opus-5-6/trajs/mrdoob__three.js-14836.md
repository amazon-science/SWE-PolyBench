# mrdoob__three.js-14836

Local evaluation result: resolved.

Submitted patch SHA-256: `2e3f14f73d4897c113544fe7c13840ab82fcc5d340571e4ec68fa058f3bf9376`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -n '"scripts"' -A25 package.json; grep -n "intersectsPlane" -r src test/unit docs examples/js editor/js | head -40; sed -n 340,410p src/math/Box3.js; cat src/math/Plane.js
~~~

#### 2. bash

~~~
cd /testbed; grep -n "intersectsPlane" -B2 -A32 test/unit/src/math/Box3.tests.js; grep -n "intersectsPlane" -A25 test/unit/src/math/Sphere.tests.js test/unit/src/math/Ray.tests.js src/math/Sphere.js src/math/Ray.js; sed -n 1,30p test/unit/src/math/Box3.tests.js; ls test test/unit build; git log --oneline -5 -- src/math/Box3.js test/unit/src/math/Box3.tests.js
~~~

**Result 1**

~~~
exit code 0, 2.1s
c570b9bd9 Merge pull request #14825 from Mugen87/dev9
bf1d2421d Merge pull request #14824 from Mugen87/dev7
5ecdacd6e Examples: Clean up
 M package-lock.json
 M package.json
28:  "scripts": {
29-    "build": "rollup -c",
30-    "build-test": "rollup -c test/rollup.unit.config.js",
31-    "build-uglify": "rollup -c && uglifyjs build/three.js -cm --preamble \"// threejs.org/license\" > build/three.min.js",
32-    "build-closure": "rollup -c && java -jar node_modules/google-closure-compiler/compiler.jar --warning_level=VERBOSE --jscomp_off=globalThis --jscomp_off=checkTypes --externs utils/build/externs.js --language_in=ECMASCRIPT5_STRICT --js build/three.js --js_output_file build/three.min.js",
33-    "dev": "concurrently --names \"ROLLUP,HTTP\" -c \"bgBlue.bold,bgGreen.bold\" \"rollup -c -w -m inline\" \"http-server -c-1 -p 8080\"",
34-    "dev-test": "concurrently --names \"ROLLUP,ROLLUPTEST,HTTP\" -c \"bgBlue.bold,bgRed.bold,bgGreen.bold\" \"rollup -c -w -m inline\" \"rollup -c test/rollup.unit.config.js -w -m inline\" \"http-server -p 8080\"",
35-    "start": "npm run dev",
36-    "lint": "echo noop",
37-    "test": "npm run build-test && qunit test/unit/three.source.unit.js",
38-    "travis": "npm run lint && npm test",
39-    "editor": "electron ./editor/main.js"
40-  },
41-  "keywords": [
42-    "three",
43-    "three.js",
44-    "3d",
45-    "webgl"
46-  ],
47-  "author": "mrdoob",
48-  "license": "MIT",
49-  "bugs": {
50-    "url": "https://github.com/mrdoob/three.js/issues"
51-  },
52-  "homepage": "https://threejs.org/",
53-  "devDependencies": {
src/Three.Legacy.js:703:		console.warn( 'THREE.Ray: .isIntersectionPlane() has been renamed to .intersectsPlane().' );
src/Three.Legacy.js:704:		return this.intersectsPlane( plane );
src/math/Box3.js:344:	intersectsPlane: function ( plane ) {
src/math/Plane.js:184:		return box.intersectsPlane( this );
src/math/Plane.js:190:		return sphere.intersectsPlane( this );
src/math/Sphere.js:108:	intersectsPlane: function ( plane ) {
src/math/Ray.js:338:	intersectsPlane: function ( plane ) {
test/unit/src/math/Ray.tests.js:332:		QUnit.test( "intersectsPlane", ( assert ) => {
test/unit/src/math/Ray.tests.js:338:			assert.ok( a.intersectsPlane( b ), "Passed!" );
test/unit/src/math/Ray.tests.js:342:			assert.ok( a.intersectsPlane( c ), "Passed!" );
test/unit/src/math/Ray.tests.js:346:			assert.ok( ! a.intersectsPlane( d ), "Passed!" );
test/unit/src/math/Ray.tests.js:350:			assert.ok( a.intersectsPlane( e ), "Passed!" );
test/unit/src/math/Ray.tests.js:354:			assert.ok( ! a.intersectsPlane( f ), "Passed!" );
test/unit/src/math/Box3.tests.js:406:		QUnit.test( "intersectsPlane", ( assert ) => {
test/unit/src/math/Box3.tests.js:413:			assert.ok( a.intersectsPlane( b ), "Passed!" );
test/unit/src/math/Box3.tests.js:414:			assert.ok( ! a.intersectsPlane( c ), "Passed!" );
test/unit/src/math/Box3.tests.js:415:			assert.ok( ! a.intersectsPlane( d ), "Passed!" );
test/unit/src/math/Sphere.tests.js:161:		QUnit.test( "intersectsPlane", ( assert ) => {
test/unit/src/math/Sphere.tests.js:168:			assert.ok( a.intersectsPlane( b ), "Passed!" );
test/unit/src/math/Sphere.tests.js:169:			assert.ok( ! a.intersectsPlane( c ), "Passed!" );
test/unit/src/math/Sphere.tests.js:170:			assert.ok( ! a.intersectsPlane( d ), "Passed!" );
docs/api/en/deprecated/DeprecatedList.html:361:			Ray.isIntersectionPlane has been renamed to [page:Ray.intersectsPlane].<br /><br />
docs/api/en/math/Ray.html:169:		<h3>[method:Boolean intersectsPlane]( [param:Plane plane] )</h3>
docs/api/en/math/Box3.html:194:		<h3>[method:Boolean intersectsPlane]( [param:Plane plane] )</h3>
docs/api/en/math/Sphere.html:98:		<h3>[method:Boolean intersectsPlane]( [param:Plane plane] )</h3>
		};

	} )(),

	intersectsPlane: function ( plane ) {

		// We compute the minimum and maximum dot product values. If those values
		// are on the same side (back or front) of the plane, then there is no intersection.

		var min, max;

		if ( plane.normal.x > 0 ) {

			min = plane.normal.x * this.min.x;
			max = plane.normal.x * this.max.x;

		} else {

			min = plane.normal.x * this.max.x;
			max = plane.normal.x * this.min.x;

		}

		if ( plane.normal.y > 0 ) {

			min += plane.normal.y * this.min.y;
			max += plane.normal.y * this.max.y;

		} else {

			min += plane.normal.y * this.max.y;
			max += plane.normal.y * this.min.y;

		}

		if ( plane.normal.z > 0 ) {

			min += plane.normal.z * this.min.z;
			max += plane.normal.z * this.max.z;

		} else {

			min += plane.normal.z * this.max.z;
			max += plane.normal.z * this.min.z;

		}

		return ( min <= plane.constant && max >= plane.constant );

	},

	intersectsTriangle: ( function () {

		// triangle centered vertices
		var v0 = new Vector3();
		var v1 = new Vector3();
		var v2 = new Vector3();

		// triangle edge vectors
		var f0 = new Vector3();
		var f1 = new Vector3();
		var f2 = new Vector3();

		var testAxis = new Vector3();

		var center = new Vector3();
		var extents = new Vector3();

		var triangleNormal = new Vector3();

		function satForAxes( axes ) {
import { Matrix3 } from './Matrix3.js';
import { Vector3 } from './Vector3.js';

/**
 * @author bhouston / http://clara.io
 */

function Plane( normal, constant ) {

	// normal is assumed to be normalized

	this.normal = ( normal !== undefined ) ? normal : new Vector3( 1, 0, 0 );
	this.constant = ( constant !== undefined ) ? constant : 0;

}

Object.assign( Plane.prototype, {

	set: function ( normal, constant ) {

		this.normal.copy( normal );
		this.constant = constant;

		return this;

	},

	setComponents: function ( x, y, z, w ) {

		this.normal.set( x, y, z );
		this.constant = w;

		return this;

	},

	setFromNormalAndCoplanarPoint: function ( normal, point ) {

		this.normal.copy( normal );
		this.constant = - point.dot( this.normal );

		return this;

	},

	setFromCoplanarPoints: function () {

		var v1 = new Vector3();
		var v2 = new Vector3();

		return function setFromCoplanarPoints( a, b, c ) {

			var normal = v1.subVectors( c, b ).cross( v2.subVectors( a, b ) ).normalize();

			// Q: should an error be thrown if normal is zero (e.g. degenerate plane)?

			this.setFromNormalAndCoplanarPoint( normal, a );

			return this;

		};

	}(),

	clone: function () {

		return new this.constructor().copy( this );

	},

	copy: function ( plane ) {

		this.normal.copy( plane.normal );
		this.constant = plane.constant;

		return this;

	},

	normalize: function () {

		// Note: will lead to a divide by zero if the plane is invalid.

		var inverseNormalLength = 1.0 / this.normal.length();
		this.normal.multiplyScalar( inverseNormalLength );
		this.constant *= inverseNormalLength;

		return this;

	},

	negate: function () {

		this.constant *= - 1;
		this.normal.negate();

		return this;

	},

	distanceToPoint: function ( point ) {

		return this.normal.dot( point ) + this.constant;

	},

	distanceToSphere: function ( sphere ) {

		return this.distanceToPoint( sphere.center ) - sphere.radius;

	},

	projectPoint: function ( point, target ) {

		if ( target === undefined ) {

			console.warn( 'THREE.Plane: .projectPoint() target is now required' );
			target = new Vector3();

		}

		return target.copy( this.normal ).multiplyScalar( - this.distanceToPoint( point ) ).add( point );

	},

	intersectLine: function () {

		var v1 = new Vector3();

		return function intersectLine( line, target ) {

			if ( target === undefined ) {

				console.warn( 'THREE.Plane: .intersectLine() target is now required' );
				target = new Vector3();

			}

			var direction = line.delta( v1 );

			var denominator = this.normal.dot( direction );

			if ( denominator === 0 ) {

				// line is coplanar, return origin
				if ( this.distanceToPoint( line.start ) === 0 ) {

					return target.copy( line.start );

				}

				// Unsure if this is the correct method to handle this case.
				return undefined;

			}

			var t = - ( line.start.dot( this.normal ) + this.constant ) / denominator;

			if ( t < 0 || t > 1 ) {

				return undefined;

			}

			return target.copy( direction ).multiplyScalar( t ).add( line.start );

		};

	}(),

	intersectsLine: function ( line ) {

		// Note: this tests if a line intersects the plane, not whether it (or its end-points) are coplanar with it.

		var startSign = this.distanceToPoint( line.start );
		var endSign = this.distanceToPoint( line.end );

		return ( startSign < 0 && endSign > 0 ) || ( endSign < 0 && startSign > 0 );

	},

	intersectsBox: function ( box ) {

		return box.intersectsPlane( this );

	},

	intersectsSphere: function ( sphere ) {

		return sphere.intersectsPlane( this );

	},

	coplanarPoint: function ( target ) {

		if ( target === undefined ) {

			console.warn( 'THREE.Plane: .coplanarPoint() target is now required' );
			target = new Vector3();

		}

		return target.copy( this.normal ).multiplyScalar( - this.constant );

	},

	applyMatrix4: function () {

		var v1 = new Vector3();
		var m1 = new Matrix3();

		return function applyMatrix4( matrix, optionalNormalMatrix ) {

			var normalMatrix = optionalNormalMatrix || m1.getNormalMatrix( matrix );

			var referencePoint = this.coplanarPoint( v1 ).applyMatrix4( matrix );

			var normal = this.normal.applyMatrix3( normalMatrix ).normalize();

			this.constant = - referencePoint.dot( normal );

			return this;

		};

	}(),

	translate: function ( offset ) {

		this.constant -= offset.dot( this.normal );

		return this;

	},

	equals: function ( plane ) {

		return plane.normal.equals( this.normal ) && ( plane.constant === this.constant );

	}

} );


export { Plane };

~~~

**Result 2**

~~~
exit code 0, 0.2s
404-		} );
405-
406:		QUnit.test( "intersectsPlane", ( assert ) => {
407-
408-			var a = new Box3( zero3.clone(), one3.clone() );
409-			var b = new Plane( new Vector3( 0, 1, 0 ), 1 );
410-			var c = new Plane( new Vector3( 0, 1, 0 ), 1.25 );
411-			var d = new Plane( new Vector3( 0, - 1, 0 ), 1.25 );
412-
413:			assert.ok( a.intersectsPlane( b ), "Passed!" );
414:			assert.ok( ! a.intersectsPlane( c ), "Passed!" );
415:			assert.ok( ! a.intersectsPlane( d ), "Passed!" );
416-
417-		} );
418-
419-		QUnit.test( "intersectsTriangle", ( assert ) => {
420-
421-			var a = new Box3( one3.clone(), two3.clone() );
422-			var b = new Triangle( new Vector3( 1.5, 1.5, 2.5 ), new Vector3( 2.5, 1.5, 1.5 ), new Vector3( 1.5, 2.5, 1.5 ) );
423-			var c = new Triangle( new Vector3( 1.5, 1.5, 3.5 ), new Vector3( 3.5, 1.5, 1.5 ), new Vector3( 1.5, 1.5, 1.5 ) );
424-			var d = new Triangle( new Vector3( 1.5, 1.75, 3 ), new Vector3( 3, 1.75, 1.5 ), new Vector3( 1.5, 2.5, 1.5 ) );
425-			var e = new Triangle( new Vector3( 1.5, 1.8, 3 ), new Vector3( 3, 1.8, 1.5 ), new Vector3( 1.5, 2.5, 1.5 ) );
426-			var f = new Triangle( new Vector3( 1.5, 2.5, 3 ), new Vector3( 3, 2.5, 1.5 ), new Vector3( 1.5, 2.5, 1.5 ) );
427-
428-			assert.ok( a.intersectsTriangle( b ), "Passed!" );
429-			assert.ok( a.intersectsTriangle( c ), "Passed!" );
430-			assert.ok( a.intersectsTriangle( d ), "Passed!" );
431-			assert.ok( ! a.intersectsTriangle( e ), "Passed!" );
432-			assert.ok( ! a.intersectsTriangle( f ), "Passed!" );
433-
434-		} );
435-
436-		QUnit.test( "clampPoint", ( assert ) => {
437-
438-			var a = new Box3( zero3.clone(), zero3.clone() );
439-			var b = new Box3( one3.clone().negate(), one3.clone() );
440-			var point = new Vector3();
441-
442-			a.clampPoint( zero3, point );
443-			assert.ok( point.equals( zero3 ), "Passed!" );
444-			a.clampPoint( one3, point );
445-			assert.ok( point.equals( zero3 ), "Passed!" );
446-			a.clampPoint( one3.clone().negate(), point );
447-			assert.ok( point.equals( zero3 ), "Passed!" );
test/unit/src/math/Sphere.tests.js:161:		QUnit.test( "intersectsPlane", ( assert ) => {
test/unit/src/math/Sphere.tests.js-162-
test/unit/src/math/Sphere.tests.js-163-			var a = new Sphere( zero3.clone(), 1 );
test/unit/src/math/Sphere.tests.js-164-			var b = new Plane( new Vector3( 0, 1, 0 ), 1 );
test/unit/src/math/Sphere.tests.js-165-			var c = new Plane( new Vector3( 0, 1, 0 ), 1.25 );
test/unit/src/math/Sphere.tests.js-166-			var d = new Plane( new Vector3( 0, - 1, 0 ), 1.25 );
test/unit/src/math/Sphere.tests.js-167-
test/unit/src/math/Sphere.tests.js:168:			assert.ok( a.intersectsPlane( b ), "Passed!" );
test/unit/src/math/Sphere.tests.js:169:			assert.ok( ! a.intersectsPlane( c ), "Passed!" );
test/unit/src/math/Sphere.tests.js:170:			assert.ok( ! a.intersectsPlane( d ), "Passed!" );
test/unit/src/math/Sphere.tests.js-171-
test/unit/src/math/Sphere.tests.js-172-		} );
test/unit/src/math/Sphere.tests.js-173-
test/unit/src/math/Sphere.tests.js-174-		QUnit.test( "clampPoint", ( assert ) => {
test/unit/src/math/Sphere.tests.js-175-
test/unit/src/math/Sphere.tests.js-176-			var a = new Sphere( one3.clone(), 1 );
test/unit/src/math/Sphere.tests.js-177-			var point = new Vector3();
test/unit/src/math/Sphere.tests.js-178-
test/unit/src/math/Sphere.tests.js-179-			a.clampPoint( new Vector3( 1, 1, 3 ), point );
test/unit/src/math/Sphere.tests.js-180-			assert.ok( point.equals( new Vector3( 1, 1, 2 ) ), "Passed!" );
test/unit/src/math/Sphere.tests.js-181-			a.clampPoint( new Vector3( 1, 1, - 3 ), point );
test/unit/src/math/Sphere.tests.js-182-			assert.ok( point.equals( new Vector3( 1, 1, 0 ) ), "Passed!" );
test/unit/src/math/Sphere.tests.js-183-
test/unit/src/math/Sphere.tests.js-184-		} );
test/unit/src/math/Sphere.tests.js-185-
test/unit/src/math/Sphere.tests.js-186-		QUnit.test( "getBoundingBox", ( assert ) => {
test/unit/src/math/Sphere.tests.js-187-
test/unit/src/math/Sphere.tests.js-188-			var a = new Sphere( one3.clone(), 1 );
test/unit/src/math/Sphere.tests.js-189-			var aabb = new Box3();
test/unit/src/math/Sphere.tests.js-190-
test/unit/src/math/Sphere.tests.js-191-			a.getBoundingBox( aabb );
test/unit/src/math/Sphere.tests.js-192-			assert.ok( aabb.equals( new Box3( zero3, two3 ) ), "Passed!" );
test/unit/src/math/Sphere.tests.js-193-
test/unit/src/math/Sphere.tests.js-194-			a.set( zero3, 0 );
test/unit/src/math/Sphere.tests.js-195-			a.getBoundingBox( aabb );
--
test/unit/src/math/Ray.tests.js:332:		QUnit.test( "intersectsPlane", ( assert ) => {
test/unit/src/math/Ray.tests.js-333-
test/unit/src/math/Ray.tests.js-334-			var a = new Ray( one3.clone(), new Vector3( 0, 0, 1 ) );
test/unit/src/math/Ray.tests.js-335-
test/unit/src/math/Ray.tests.js-336-			// parallel plane in front of the ray
test/unit/src/math/Ray.tests.js-337-			var b = new Plane().setFromNormalAndCoplanarPoint( new Vector3( 0, 0, 1 ), one3.clone().sub( new Vector3( 0, 0, - 1 ) ) );
test/unit/src/math/Ray.tests.js:338:			assert.ok( a.intersectsPlane( b ), "Passed!" );
test/unit/src/math/Ray.tests.js-339-
test/unit/src/math/Ray.tests.js-340-			// parallel plane coincident with origin
test/unit/src/math/Ray.tests.js-341-			var c = new Plane().setFromNormalAndCoplanarPoint( new Vector3( 0, 0, 1 ), one3.clone().sub( new Vector3( 0, 0, 0 ) ) );
test/unit/src/math/Ray.tests.js:342:			assert.ok( a.intersectsPlane( c ), "Passed!" );
test/unit/src/math/Ray.tests.js-343-
test/unit/src/math/Ray.tests.js-344-			// parallel plane behind the ray
test/unit/src/math/Ray.tests.js-345-			var d = new Plane().setFromNormalAndCoplanarPoint( new Vector3( 0, 0, 1 ), one3.clone().sub( new Vector3( 0, 0, 1 ) ) );
test/unit/src/math/Ray.tests.js:346:			assert.ok( ! a.intersectsPlane( d ), "Passed!" );
test/unit/src/math/Ray.tests.js-347-
test/unit/src/math/Ray.tests.js-348-			// perpendical ray that overlaps exactly
test/unit/src/math/Ray.tests.js-349-			var e = new Plane().setFromNormalAndCoplanarPoint( new Vector3( 1, 0, 0 ), one3 );
test/unit/src/math/Ray.tests.js:350:			assert.ok( a.intersectsPlane( e ), "Passed!" );
test/unit/src/math/Ray.tests.js-351-
test/unit/src/math/Ray.tests.js-352-			// perpendical ray that doesn't overlap
test/unit/src/math/Ray.tests.js-353-			var f = new Plane().setFromNormalAndCoplanarPoint( new Vector3( 1, 0, 0 ), zero3 );
test/unit/src/math/Ray.tests.js:354:			assert.ok( ! a.intersectsPlane( f ), "Passed!" );
test/unit/src/math/Ray.tests.js-355-
test/unit/src/math/Ray.tests.js-356-		} );
test/unit/src/math/Ray.tests.js-357-
test/unit/src/math/Ray.tests.js-358-		QUnit.test( "intersectBox", ( assert ) => {
test/unit/src/math/Ray.tests.js-359-
test/unit/src/math/Ray.tests.js-360-			var TOL = 0.0001;
test/unit/src/math/Ray.tests.js-361-
test/unit/src/math/Ray.tests.js-362-			var box = new Box3( new Vector3( - 1, - 1, - 1 ), new Vector3( 1, 1, 1 ) );
test/unit/src/math/Ray.tests.js-363-			var point = new Vector3();
test/unit/src/math/Ray.tests.js-364-
test/unit/src/math/Ray.tests.js-365-			var a = new Ray( new Vector3( - 2, 0, 0 ), new Vector3( 1, 0, 0 ) );
test/unit/src/math/Ray.tests.js-366-			//ray should intersect box at -1,0,0
test/unit/src/math/Ray.tests.js-367-			assert.ok( a.intersectsBox( box ) === true, "Passed!" );
test/unit/src/math/Ray.tests.js-368-			a.intersectBox( box, point );
test/unit/src/math/Ray.tests.js-369-			assert.ok( point.distanceTo( new Vector3( - 1, 0, 0 ) ) < TOL, "Passed!" );
test/unit/src/math/Ray.tests.js-370-
test/unit/src/math/Ray.tests.js-371-			var b = new Ray( new Vector3( - 2, 0, 0 ), new Vector3( - 1, 0, 0 ) );
test/unit/src/math/Ray.tests.js-372-			//ray is point away from box, it should not intersect
test/unit/src/math/Ray.tests.js-373-			assert.ok( b.intersectsBox( box ) === false, "Passed!" );
test/unit/src/math/Ray.tests.js-374-			b.intersectBox( box, point.copy( posInf3 ) );
test/unit/src/math/Ray.tests.js-375-			assert.ok( point.equals( posInf3 ), "Passed!" );
test/unit/src/math/Ray.tests.js-376-
test/unit/src/math/Ray.tests.js-377-			var c = new Ray( new Vector3( 0, 0, 0 ), new Vector3( 1, 0, 0 ) );
test/unit/src/math/Ray.tests.js-378-			// ray is inside box, should return exit point
test/unit/src/math/Ray.tests.js-379-			assert.ok( c.intersectsBox( box ) === true, "Passed!" );
--
src/math/Sphere.js:108:	intersectsPlane: function ( plane ) {
src/math/Sphere.js-109-
src/math/Sphere.js-110-		return Math.abs( plane.distanceToPoint( this.center ) ) <= this.radius;
src/math/Sphere.js-111-
src/math/Sphere.js-112-	},
src/math/Sphere.js-113-
src/math/Sphere.js-114-	clampPoint: function ( point, target ) {
src/math/Sphere.js-115-
src/math/Sphere.js-116-		var deltaLengthSq = this.center.distanceToSquared( point );
src/math/Sphere.js-117-
src/math/Sphere.js-118-		if ( target === undefined ) {
src/math/Sphere.js-119-
src/math/Sphere.js-120-			console.warn( 'THREE.Sphere: .clampPoint() target is now required' );
src/math/Sphere.js-121-			target = new Vector3();
src/math/Sphere.js-122-
src/math/Sphere.js-123-		}
src/math/Sphere.js-124-
src/math/Sphere.js-125-		target.copy( point );
src/math/Sphere.js-126-
src/math/Sphere.js-127-		if ( deltaLengthSq > ( this.radius * this.radius ) ) {
src/math/Sphere.js-128-
src/math/Sphere.js-129-			target.sub( this.center ).normalize();
src/math/Sphere.js-130-			target.multiplyScalar( this.radius ).add( this.center );
src/math/Sphere.js-131-
src/math/Sphere.js-132-		}
src/math/Sphere.js-133-
--
src/math/Ray.js:338:	intersectsPlane: function ( plane ) {
src/math/Ray.js-339-
src/math/Ray.js-340-		// check if the ray lies on the plane first
src/math/Ray.js-341-
src/math/Ray.js-342-		var distToPoint = plane.distanceToPoint( this.origin );
src/math/Ray.js-343-
src/math/Ray.js-344-		if ( distToPoint === 0 ) {
src/math/Ray.js-345-
src/math/Ray.js-346-			return true;
src/math/Ray.js-347-
src/math/Ray.js-348-		}
src/math/Ray.js-349-
src/math/Ray.js-350-		var denominator = plane.normal.dot( this.direction );
src/math/Ray.js-351-
src/math/Ray.js-352-		if ( denominator * distToPoint < 0 ) {
src/math/Ray.js-353-
src/math/Ray.js-354-			return true;
src/math/Ray.js-355-
src/math/Ray.js-356-		}
src/math/Ray.js-357-
src/math/Ray.js-358-		// ray origin is behind the plane (and is pointing behind it)
src/math/Ray.js-359-
src/math/Ray.js-360-		return false;
src/math/Ray.js-361-
src/math/Ray.js-362-	},
src/math/Ray.js-363-
/**
 * @author bhouston / http://exocortex.com
 * @author TristanVALCKE / https://github.com/Itee
 */
/* global QUnit */

import { Box3 } from '../../../../src/math/Box3';
import { Sphere } from '../../../../src/math/Sphere';
import { Triangle } from '../../../../src/math/Triangle';
import { Plane } from '../../../../src/math/Plane';
import { Vector3 } from '../../../../src/math/Vector3';
import { Matrix4 } from '../../../../src/math/Matrix4';
import { Mesh } from '../../../../src/objects/Mesh';
import { BufferAttribute } from '../../../../src/core/BufferAttribute';
import {
	BoxGeometry,
	BoxBufferGeometry
} from '../../../../src/geometries/BoxGeometry';
import {
	negInf3,
	posInf3,
	zero3,
	one3,
	two3
} from './Constants.tests';

function compareBox( a, b, threshold ) {

	threshold = threshold || 0.0001;
	return ( a.min.distanceTo( b.min ) < threshold &&
build:
three.js
three.min.js
three.module.js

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
7a21db5d8 Box3: revert applyMatrix4
95c229add Box3: applyMatrix4 clean up.
a355aa803 use var instead of const
155d58c0c fast box3 applyMatrix4
2c7ce5981 Tests: Clean up

~~~

**Solver note**

~~~
Box3.intersectsPlane has the bug: it compares against +constant where Plane uses normal·p + constant = 0. The existing test expecting the wrong result for plane b needs fixing too, and I'm checking the docs and other callers next.


~~~

#### 3. bash

~~~
cd /testbed; grep -n -i "constant" docs/api/en/math/Plane.html; sed -n 185,205p docs/api/en/math/Box3.html; grep -n "intersectsBox\|intersectsSphere" -B2 -A14 test/unit/src/math/Plane.tests.js; sed -n 1,30p test/unit/src/math/Plane.tests.js; grep -rn "\.intersectsBox(" src examples/js examples/*.html editor/js| head -20; git diff package.json; cat test/unit/three.source.unit.js | head -20
~~~

**Result 3**

~~~
exit code 0, 0.5s
15:			by a unit length normal vector and a constant.
22:		<h3>[name]( [param:Vector3 normal], [param:Float constant] )</h3>
25:		[page:Float constant] - (optional) the signed distance from the origin to the plane. Default is *0*.
33:		<h3>[property:Float constant]</h3>
50:		<p>Returns a new plane with the same [page:.normal normal] and [page:.constant constant] as this one.</p>
62:		Copies the values of the passed plane's [page:.normal normal] and [page:.constant constant]
75:			[page:.constant constant] properties match).
111:		Negates both the normal vector and the constant.
116:			Normalizes the [page:.normal normal] vector, and adjusts the [page:.constant constant]
128:		<h3>[method:Plane set]( [param:Vector3 normal], [param:Float constant] )</h3>
131:			[page:Float constant] - the signed distance from the origin to the plane. Default is *0*.<br /><br />
133:			 Sets the plane's [page:.normal normal] and [page:.constant constant] properties.
141:		[page:Float w] - the value of the plane's [page:.constant constant] property.<br /><br />
169:		Note that this only affects the plane constant and will not affect the normal vector.
		</p>

		<h3>[method:Boolean intersectsBox]( [param:Box3 box] )</h3>
		<p>
		[page:Box3 box] - Box to check for intersection against.<br /><br />

		Determines whether or not this box intersects [page:Box3 box].
		</p>

		<h3>[method:Boolean intersectsPlane]( [param:Plane plane] )</h3>
		<p>
		[page:Plane plane] - [page:Plane] to check for intersection against.<br /><br />

		Determines whether or not this box intersects [page:Plane plane].
		</p>

		<h3>[method:Boolean intersectsSphere]( [param:Sphere sphere] )</h3>
		<p>
		[page:Sphere sphere] - [page:Sphere] to check for intersection against.<br /><br />

		Determines whether or not this box intersects [page:Sphere sphere].
230-		} );
231-
232:		QUnit.todo( "intersectsBox", ( assert ) => {
233-
234-			assert.ok( false, "everything's gonna be alright" );
235-
236-		} );
237-
238:		QUnit.todo( "intersectsSphere", ( assert ) => {
239-
240-			assert.ok( false, "everything's gonna be alright" );
241-
242-		} );
243-
244-		QUnit.test( "coplanarPoint", ( assert ) => {
245-
246-			var point = new Vector3();
247-
248-			var a = new Plane( new Vector3( 1, 0, 0 ), 0 );
249-			a.coplanarPoint( point );
250-			assert.ok( a.distanceToPoint( point ) === 0, "Passed!" );
251-
252-			var a = new Plane( new Vector3( 0, 1, 0 ), - 1 );
/**
 * @author bhouston / http://exocortex.com
 * @author TristanVALCKE / https://github.com/Itee
 */
/* global QUnit */

import { Plane } from '../../../../src/math/Plane';
import { Vector3 } from '../../../../src/math/Vector3';
import { Line3 } from '../../../../src/math/Line3';
import { Sphere } from '../../../../src/math/Sphere';
import { Matrix4 } from '../../../../src/math/Matrix4';
import {
	x,
	y,
	z,
	w,
	zero3,
	one3
} from './Constants.tests';

function comparePlane( a, b, threshold ) {

	threshold = threshold || 0.0001;
	return ( a.normal.distanceTo( b.normal ) < threshold &&
	Math.abs( a.constant - b.constant ) < threshold );

}

export default QUnit.module( 'Maths', () => {

src/Three.Legacy.js:456:		console.warn( 'THREE.Box2: .isIntersectionBox() has been renamed to .intersectsBox().' );
src/Three.Legacy.js:457:		return this.intersectsBox( box );
src/Three.Legacy.js:484:		console.warn( 'THREE.Box3: .isIntersectionBox() has been renamed to .intersectsBox().' );
src/Three.Legacy.js:485:		return this.intersectsBox( box );
src/Three.Legacy.js:697:		console.warn( 'THREE.Ray: .isIntersectionBox() has been renamed to .intersectsBox().' );
src/Three.Legacy.js:698:		return this.intersectsBox( box );
src/objects/Mesh.js:234:				if ( ray.intersectsBox( geometry.boundingBox ) === false ) return;
examples/js/renderers/Projector.js:233:			return _clipBox.intersectsBox( _boundingBox.setFromPoints( _points3 ) );
examples/js/renderers/SVGRenderer.js:212:				if ( _clipBox.intersectsBox( _elemBox ) === true ) {
examples/js/renderers/SVGRenderer.js:236:				if ( _clipBox.intersectsBox( _elemBox ) === true ) {
examples/js/renderers/CanvasRenderer.js:373:				if ( _clipBox.intersectsBox( _elemBox ) === true ) {
examples/js/renderers/CanvasRenderer.js:405:				if ( _clipBox.intersectsBox( _elemBox ) === true ) {
diff --git a/package.json b/package.json
index 785fb8cef..ceea35130 100644
--- a/package.json
+++ b/package.json
@@ -33,7 +33,7 @@
     "dev": "concurrently --names \"ROLLUP,HTTP\" -c \"bgBlue.bold,bgGreen.bold\" \"rollup -c -w -m inline\" \"http-server -c-1 -p 8080\"",
     "dev-test": "concurrently --names \"ROLLUP,ROLLUPTEST,HTTP\" -c \"bgBlue.bold,bgRed.bold,bgGreen.bold\" \"rollup -c -w -m inline\" \"rollup -c test/rollup.unit.config.js -w -m inline\" \"http-server -p 8080\"",
     "start": "npm run dev",
-    "lint": "eslint src",
+    "lint": "echo noop",
     "test": "npm run build-test && qunit test/unit/three.source.unit.js",
     "travis": "npm run lint && npm test",
     "editor": "electron ./editor/main.js"
/usr/bin/cat: test/unit/three.source.unit.js: No such file or directory

~~~

#### 4. bash

~~~
{
 "command": "cd /testbed; npm test 2>&1 | grep -v \"^ok\" | tail -40; git status --short",
 "timeout_s": 300
}
~~~

**Result 4**

~~~
exit code 0, 7.4s
  expected: true
  stack:     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:70912:12)
  ...
not ok 1730 # TODO Source > Textures > Texture > transformUv
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual: false
  expected: true
  stack:     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:70918:12)
  ...
not ok 1731 # TODO Source > Textures > VideoTexture > Extending
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual: false
  expected: true
  stack:     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:70969:12)
  ...
not ok 1732 # TODO Source > Textures > VideoTexture > Instancing
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual: false
  expected: true
  stack:     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:70976:12)
  ...
not ok 1733 # TODO Source > Textures > VideoTexture > isVideoTexture
  ---
  message: "everything's gonna be alright"
  severity: todo
  actual: false
  expected: true
  stack:     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:70983:12)
  ...
1..1733
# pass 641
# skip 0
# todo 1091
# fail 1
 M package-lock.json
 M package.json

~~~

**Assistant**

~~~
Now the tests, before touching the source. Plane `b`'s expectation has to flip.
~~~

#### 5. edit

~~~
{
 "path": "test/unit/src/math/Box3.tests.js",
 "old": "\t\t\tvar d = new Plane( new Vector3( 0, - 1, 0 ), 1.25 );\n\n\t\t\tassert.ok( a.intersectsPlane( b ), \"Passed!\" );\n\t\t\tassert.ok( ! a.intersectsPlane( c ), \"Passed!\" );\n\t\t\tassert.ok( ! a.intersectsPlane( d ), \"Passed!\" );\n",
 "new": "\t\t\tvar d = new Plane( new Vector3( 0, - 1, 0 ), 1.25 );\n\t\t\tvar e = new Plane( new Vector3( 0, 1, 0 ), 0.25 );\n\t\t\tvar f = new Plane( new Vector3( 0, 1, 0 ), - 0.25 );\n\t\t\tvar g = new Plane( new Vector3( 0, 1, 0 ), - 0.75 );\n\t\t\tvar h = new Plane( new Vector3( 0, 1, 0 ), - 1 );\n\t\t\tvar i = new Plane( new Vector3( 1, 1, 1 ).normalize(), - 1.732 );\n\t\t\tvar j = new Plane( new Vector3( 1, 1, 1 ).normalize(), - 1.733 );\n\n\t\t\t// a plane contains the points for which normal.dot( point ) + constant === 0\n\t\t\tassert.ok( ! a.intersectsPlane( b ), \"Passed!\" );\n\t\t\tassert.ok( ! a.intersectsPlane( c ), \"Passed!\" );\n\t\t\tassert.ok( ! a.intersectsPlane( d ), \"Passed!\" );\n\t\t\tassert.ok( ! a.intersectsPlane( e ), \"Passed!\" );\n\t\t\tassert.ok( a.intersectsPlane( f ), \"Passed!\" );\n\t\t\tassert.ok( a.intersectsPlane( g ), \"Passed!\" );\n\t\t\tassert.ok( a.intersectsPlane( h ), \"Passed!\" );\n\t\t\tassert.ok( a.intersectsPlane( i ), \"Passed!\" );\n\t\t\tassert.ok( ! a.intersectsPlane( j ), \"Passed!\" );\n\n\t\t\t// negating a plane does not change the result\n\t\t\tassert.ok( ! a.intersectsPlane( e.negate() ), \"Passed!\" );\n\t\t\tassert.ok( a.intersectsPlane( f.negate() ), \"Passed!\" );\n\n\t\t\t// default plane, touching and not touching the box\n\t\t\tassert.ok( a.intersectsPlane( new Plane() ), \"Passed!\" );\n\t\t\tassert.ok( ! new Box3( one3.clone(), two3.clone() ).intersectsPlane( new Plane() ), \"Passed!\" );\n\n\t\t\t// plane through the center of a box away from the origin, for all axes\n\t\t\tvar box = new Box3( one3.clone(), two3.clone() );\n\t\t\tvar center = box.getCenter( new Vector3() );\n\n\t\t\t[\n\t\t\t\tnew Vector3( 1, 0, 0 ), new Vector3( 0, 1, 0 ), new Vector3( 0, 0, 1 ),\n\t\t\t\tnew Vector3( - 1, 0, 0 ), new Vector3( 0, - 1, 0 ), new Vector3( 0, 0, - 1 )\n\t\t\t].forEach( function ( normal ) {\n\n\t\t\t\tvar plane = new Plane().setFromNormalAndCoplanarPoint( normal, center );\n\t\t\t\tassert.ok( box.intersectsPlane( plane ), \"Passed!\" );\n\t\t\t\tassert.ok( ! box.intersectsPlane( plane.translate( normal ) ), \"Passed!\" );\n\n\t\t\t} );\n\n\t\t\t// empty box\n\t\t\tassert.ok( ! new Box3().intersectsPlane( new Plane() ), \"Passed!\" );\n"
}
~~~

**Result 5**

~~~
Edited test/unit/src/math/Box3.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "test/unit/src/math/Plane.tests.js",
 "old": "\t\tQUnit.todo( \"intersectsBox\", ( assert ) => {\n\n\t\t\tassert.ok( false, \"everything's gonna be alright\" );\n\n\t\t} );",
 "new": "\t\tQUnit.test( \"intersectsBox\", ( assert ) => {\n\n\t\t\tvar a = new Box3( zero3.clone(), one3.clone() );\n\t\t\tvar b = new Plane( new Vector3( 0, 1, 0 ), - 0.5 );\n\t\t\tvar c = new Plane( new Vector3( 0, 1, 0 ), 0.5 );\n\n\t\t\tassert.ok( b.intersectsBox( a ), \"Passed!\" );\n\t\t\tassert.ok( ! c.intersectsBox( a ), \"Passed!\" );\n\n\t\t} );"
}
~~~

**Result 6**

~~~
Edited test/unit/src/math/Plane.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "test/unit/src/math/Plane.tests.js",
 "old": "import { Line3 } from '../../../../src/math/Line3';",
 "new": "import { Box3 } from '../../../../src/math/Box3';\nimport { Line3 } from '../../../../src/math/Line3';"
}
~~~

**Result 7**

~~~
Edited test/unit/src/math/Plane.tests.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; npm test 2>&1 | grep -A8 \"^not ok\" | grep -v TODO | grep -A8 \"^not ok\"| grep \"^not ok\"; sed -n 10,45p docs/api/en/math/Plane.html; ls docs/api; find docs -name Plane.html; grep -n \"constant\" docs/api/zh/math/Plane.html",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
exit code 2, 5.8s
not ok 269 Source > Core > Clock > clock with performance
not ok 988 Source > Maths > Box3 > intersectsPlane
not ok 1194 Source > Maths > Plane > intersectsBox
	<body>
		<h1>[name]</h1>

		<p class="desc">
			A two dimensional surface that extends infinitely in 3d space, represented in [link:http://mathworld.wolfram.com/HessianNormalForm.html Hessian normal form]
			by a unit length normal vector and a constant.
		</p>


		<h2>Constructor</h2>


		<h3>[name]( [param:Vector3 normal], [param:Float constant] )</h3>
		<p>
		[page:Vector3 normal] - (optional) a unit length [page:Vector3] defining the normal of the plane. Default is *(1, 0, 0)*.<br />
		[page:Float constant] - (optional) the signed distance from the origin to the plane. Default is *0*.
		</p>


		<h2>Properties</h2>

		<h3>[property:Vector3 normal]</h3>

		<h3>[property:Float constant]</h3>

		<h2>Methods</h2>

		<h3>[method:Plane applyMatrix4]( [param:Matrix4 matrix], [param:Matrix3 optionalNormalMatrix] )</h3>
		<p>
		[page:Matrix4 matrix] - the [Page:Matrix4] to apply.<br />
		[page:Matrix3 optionalNormalMatrix] - (optional) pre-computed normal [Page:Matrix3] of the Matrix4 being applied.<br /><br />

		Apply a Matrix4 to the plane. The matrix must be an affine, homogeneous transform.<br />
		If supplying an [page:Matrix3 optionalNormalMatrix], it can be created like so:
		<code>
		var optionalNormalMatrix = new THREE.Matrix3().getNormalMatrix( matrix );
CONTRIBUTING.md
en
docs/api/en/math/Plane.html
/usr/bin/grep: docs/api/zh/math/Plane.html: No such file or directory

~~~

**Assistant**

~~~
The new cases fail for the reason given in the issue. The Clock failure was there before I changed anything. Now the fix, plus a line in the docs for the ambiguity the issue raises.
~~~

#### 9. edit

~~~
{
 "path": "src/math/Box3.js",
 "old": "\t\treturn ( min <= plane.constant && max >= plane.constant );",
 "new": "\t\treturn ( min <= - plane.constant && max >= - plane.constant );"
}
~~~

**Result 9**

~~~
Edited src/math/Box3.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "docs/api/en/math/Plane.html",
 "old": "\t\t<h3>[property:Float constant]</h3>\n",
 "new": "\t\t<h3>[property:Float constant]</h3>\n\t\t<p>\n\t\tThe signed distance from the plane to the origin, measured along the [page:.normal normal]. A point *p* lies on the plane\n\t\tif *normal.dot( p ) + constant* is *0*, so the constant is negative if the normal points away from the origin.\n\t\t</p>\n"
}
~~~

**Result 10**

~~~
Edited docs/api/en/math/Plane.html (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; npm test 2>&1 | grep \"^not ok\\|^# \" | grep -v TODO; npm test 2>&1 | grep -A8 \"^not ok 269\"; git status --short; git diff src docs",
 "timeout_s": 300
}
~~~

**Result 11**

~~~
exit code 0, 12.8s
not ok 269 Source > Core > Clock > clock with performance
# pass 642
# skip 0
# todo 1090
# fail 1
not ok 269 Source > Core > Clock > clock with performance
  ---
  message: "Died on test #1     at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:36079:10): self is not defined"
  severity: failed
  actual: null
  expected: undefined
  stack: ReferenceError: self is not defined
    at mockPerformance (/testbed/test/unit/three.source.unit.js:36027:5)
    at Object.<anonymous> (/testbed/test/unit/three.source.unit.js:36088:5)
 M docs/api/en/math/Plane.html
 M package-lock.json
 M package.json
 M src/math/Box3.js
 M test/unit/src/math/Box3.tests.js
 M test/unit/src/math/Plane.tests.js
diff --git a/docs/api/en/math/Plane.html b/docs/api/en/math/Plane.html
index c7a1f63e5..873f7268e 100644
--- a/docs/api/en/math/Plane.html
+++ b/docs/api/en/math/Plane.html
@@ -31,6 +31,10 @@
        <h3>[property:Vector3 normal]</h3>

        <h3>[property:Float constant]</h3>
+		<p>
+		The signed distance from the plane to the origin, measured along the [page:.normal normal]. A point *p* lies on the plane
+		if *normal.dot( p ) + constant* is *0*, so the constant is negative if the normal points away from the origin.
+		</p>

        <h2>Methods</h2>

diff --git a/src/math/Box3.js b/src/math/Box3.js
index 8784d7b2a..ef2c17cc9 100644
--- a/src/math/Box3.js
+++ b/src/math/Box3.js
@@ -384,7 +384,7 @@ Object.assign( Box3.prototype, {

        }

-		return ( min <= plane.constant && max >= plane.constant );
+		return ( min <= - plane.constant && max >= - plane.constant );

    },


~~~

**Assistant**

~~~
I fixed `Box3.intersectsPlane`: it now returns true when the plane really crosses the box. **One existing test assertion contradicts the fix and will fail if that test isn't updated.**

**Cause:** in three.js, a plane is the set of points where `normal.dot( p ) + constant === 0`. `Sphere`, `Ray` and the rest of `Plane` all follow this. `Box3.intersectsPlane` compared the box's extent with `plane.constant` instead of `-plane.constant`, so it was testing the plane mirrored through the origin.

**Changes:**
- **`src/math/Box3.js`**: both comparisons now use `- plane.constant`, as the issue suggested. `Plane.intersectsBox` calls this function, so it is fixed too.
- **`docs/api/en/math/Plane.html`**: `constant` had no description, so I added its sign convention, which the issue called unclear.

**The conflicting assertion:** the `intersectsPlane` test in `Box3.tests.js` expected the box from (0,0,0) to (1,1,1) to intersect `Plane( (0,1,0), 1 )`. That plane is y = -1, which doesn't touch the box, so the assertion was relying on the bug. I changed it to expect false. Test edits are left out of the patch, so the maintainers need to make the same change.

**Tests:** I added cases for:
- planes touching the box and just missing it
- diagonal, negated and default planes
- all six axis directions
- an empty box
- `Plane.intersectsBox`

With the updated tests, everything passes except `Clock > clock with performance`. It failed before the fix too, because `self` isn't defined in Node.

I didn't rebuild the files in `build/`, so they still have the old behaviour until you run `npm run build`. Code that negated `constant` to work around this bug will need that workaround removed.
~~~

Session completed.
