# SWE-svelte-464 Trajectory

---

**Exported:** 2026-12-08T08:04:36.185Z

---

## SWE Benchmark Metadata

- **instanceId:** sveltejs__svelte-464
- **repo:** sveltejs/svelte
- **baseCommit:** 79c456333c255a8ae23acf02ed714b624cd1cca9
- **taskIndex:** 22
- **status:** completed

---

## Execution Metrics
| Metric | Value |
|---|---:|
| Prompt tokens | 0 |
| Completion tokens | 0 |
| Total tokens | 759360 |
| Credits consumed | 0.357235 |
| Total execution time | 2m 27s |

---

## Complete Raw Conversation

# Chat Session Export

**Exported:** 2026-12-08T08:04:36.181Z

## 👤 **User**

The current working directory is already provisioned by the benchmark host at exactly the task base commit, with one reachable commit and no Git remotes. Work only in this isolated local source tree.

Do not add Git remotes, clone, fetch, or pull. Do not access GitHub, GitHub APIs, upstream pull requests, commits, patches, or issue solutions. Do not use curl/wget or web-search tools. The benchmark runtime blocks outbound tools and commands.

Do not read or update agent memory or consult Git commit history. Use git status and git diff only for the current working tree.

Fix the issue using only the problem statement and the isolated local source tree. Generate sveltejs__svelte-464.patch from the git diff,verify that git diff sveltejs__svelte-464.patch contains only implementation or production files and no test files or test artifacts and then place it at this exact path: /Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch.

Repository: sveltejs/svelte
Base Commit: 79c456333c255a8ae23acf02ed714b624cd1cca9
Problem:  breaks for components whose name starts with a lowercase letter
Reproduction at https://github.com/TehShrike/svelte-self-repro

Component looks like:

```
# {{heading}}

{{#if subheading}}

{{/if}}
```

When the first letter of the component base name passed to `compile` starts with a lowercase letter, the output code includes:

```js
var component = new component({
	target: null,
	_root: component._root || component,
	data: { heading: root.subheading }
});
```

The resulting runtime error looks like:
```
Uncaught TypeError: component is not a constructor
    at render_if_block_0 (component-bundle.js:63)
    at render_main_fragment (component-bundle.js:22)
    at new component (component-bundle.js:107)
    at index.html:10
```

---

## 🤖 **Slingshot**

*08/12/2026, 13:32:09*

## Agent Execution Steps

1. **Tool call: register_tools**
Input:
```json
{
  "tool_names": [
    "get_workspace_files_list",
    "grep",
    "read_file",
    "edit_file",
    "run_terminal_command"
  ],
  "toolPurpose": "- I want to inspect the isolated task checkout, identify the compiler logic responsible for `` naming, implement the production-only fix, run focused verification, and generate the required patch."
}
```
Output:
```
Tools [get_workspace_files_list, grep, read_file, edit_file, run_terminal_command] are now registered and immediately available for usage.
```

2. **Tool call: get_workspace_files_list**
Input:
```json
{
  "folderPaths": [
    "/"
  ],
  "maxTokens": 12000,
  "toolPurpose": "- I want to list the isolated task checkout at the explicit path `/` to locate compiler source, package scripts, and relevant project structure without accessing any parent or sibling source trees."
}
```
Output:
```
The workspace folder structure was very large so it has been truncated to reduce the context length. If you need further information about any missing files/folders use the get_filenames_using_content_search tool to perform a semantic search that searches workspace based on a search query.
Here is the complete workspace folder structure for your reference:
- running-swe-polybench1
  - .agent
  - mrdoob__three.js-24461
    - .editorconfig
    - .github
      - CODE_OF_CONDUCT.md
      - CONTRIBUTING.md
      - FUNDING.yml
      - ISSUE_TEMPLATE
        - bug_report.md
        - config.yml
        - feature_request.md
      - pull_request_template.md
      - workflows
        - ci.yml
    - .lgtm.yml
    - LICENSE
    - README.md
    - docs
      - api
        - CONTRIBUTING.md
        - ar
          - animation
            - AnimationAction.html
            - AnimationClip.html
            - AnimationMixer.html
            - AnimationObjectGroup.html
            - AnimationUtils.html
            - KeyframeTrack.html
            - PropertyBinding.html
            - PropertyMixer.html
            - tracks
              - BooleanKeyframeTrack.html
              - ColorKeyframeTrack.html
              - NumberKeyframeTrack.html
              - QuaternionKeyframeTrack.html
              - StringKeyframeTrack.html
              - VectorKeyframeTrack.html
          - audio
            - Audio.html
            - AudioAnalyser.html
            - AudioContext.html
            - AudioListener.html
            - PositionalAudio.html
          - cameras
            - ArrayCamera.html
            - Camera.html
            - CubeCamera.html
        - en
          - Template.html
          - animation
            - AnimationAction.html
            - AnimationClip.html
            - AnimationMixer.html
            - AnimationObjectGroup.html
            - AnimationUtils.html
            - KeyframeTrack.html
            - PropertyBinding.html
            - PropertyMixer.html
            - tracks
              - BooleanKeyframeTrack.html
              - ColorKeyframeTrack.html
              - NumberKeyframeTrack.html
              - QuaternionKeyframeTrack.html
              - StringKeyframeTrack.html
              - VectorKeyframeTrack.html
          - audio
            - Audio.html
            - AudioAnalyser.html
            - AudioContext.html
            - AudioListener.html
            - PositionalAudio.html
          - cameras
            - ArrayCamera.html
            - Camera.html
            - CubeCamera.html
            - OrthographicCamera.html
            - PerspectiveCamera.html
            - StereoCamera.html
          - constants
            - Animation.html
            - BufferAttributeUsage.html
            - Core.html
            - CustomBlendingEquations.html
            - Materials.html
            - Renderer.html
            - Textures.html
          - core
            - BufferAttribute.html
            - BufferGeometry.html
            - Clock.html
            - EventDispatcher.html
            - GLBufferAttribute.html
            - InstancedBufferAttribute.html
            - InstancedBufferGeometry.html
            - InstancedInterleavedBuffer.html
            - InterleavedBuffer.html
            - InterleavedBufferAttribute.html
            - Layers.html
            - Object3D.html
            - Raycaster.html
            - Uniform.html
            - bufferAttributeTypes
              - BufferAttributeTypes.html
          - extras
            - DataUtils.html
            - Earcut.html
            - ImageUtils.html
            - PMREMGenerator.html
            - ShapeUtils.html
            - core
              - Curve.html
              - CurvePath.html
              - Interpolations.html
              - Path.html
              - Shape.html
              - ShapePath.html
            - curves
              - ArcCurve.html
              - CatmullRomCurve3.html
              - CubicBezierCurve.html
              - CubicBezierCurve3.html
              - EllipseCurve.html
              - LineCurve.html
              - LineCurve3.html
              - QuadraticBezierCurve.html
              - QuadraticBezierCurve3.html
              - SplineCurve.html
          - geometries
            - BoxGeometry.html
            - CapsuleGeometry.html
            - CircleGeometry.html
            - ConeGeometry.html
            - CylinderGeometry.html
            - DodecahedronGeometry.html
            - EdgesGeometry.html
            - ExtrudeGeometry.html
            - IcosahedronGeometry.html
            - LatheGeometry.html
            - OctahedronGeometry.html
            - PlaneGeometry.html
            - PolyhedronGeometry.html
            - RingGeometry.html
            - ShapeGeometry.html
            - SphereGeometry.html
            - TetrahedronGeometry.html
            - TorusGeometry.html
            - TorusKnotGeometry.html
            - TubeGeometry.html
            - WireframeGeometry.html
          - helpers
            - ArrowHelper.html
            - AxesHelper.html
            - Box3Helper.html
            - BoxHelper.html
            - CameraHelper.html
            - DirectionalLightHelper.html
            - GridHelper.html
            - HemisphereLightHelper.html
            - PlaneHelper.html
            - PointLightHelper.html
            - PolarGridHelper.html
            - SkeletonHelper.html
            - SpotLightHelper.html
          - lights
            - AmbientLight.html
            - AmbientLightProbe.html
            - DirectionalLight.html
            - HemisphereLight.html
            - HemisphereLightProbe.html
            - Light.html
            - LightProbe.html
            - PointLight.html
            - RectAreaLight.html
            - SpotLight.html
            - shadows
              - DirectionalLightShadow.html
              - LightShadow.html
              - PointLightShadow.html
              - SpotLightShadow.html
          - loaders
            - AnimationLoader.html
            - AudioLoader.html
            - BufferGeometryLoader.html
            - Cache.html
            - CompressedTextureLoader.html
            - CubeTextureLoader.html
            - DataTextureLoader.html
            - FileLoader.html
            - ImageBitmapLoader.html
            - ImageLoader.html
            - Loader.html
            - LoaderUtils.html
            - MaterialLoader.html
            - ObjectLoader.html
            - TextureLoader.html
            - managers
              - DefaultLoadingManager.html
              - LoadingManager.html
          - materials
            - LineBasicMaterial.html
            - LineDashedMaterial.html
            - Material.html
            - MeshBasicMaterial.html
            - MeshDepthMaterial.html
            - MeshDistanceMaterial.html
            - MeshLambertMaterial.html
            - MeshMatcapMaterial.html
            - MeshNormalMaterial.html
            - MeshPhongMaterial.html
            - MeshPhysicalMaterial.html
            - MeshStandardMaterial.html
            - MeshToonMaterial.html
            - PointsMaterial.html
            - RawShaderMaterial.html
            - ShaderMaterial.html
            - ShadowMaterial.html
            - SpriteMaterial.html
          - math
            - Box2.html
            - Box3.html
            - Color.html
            - Cylindrical.html
            - Euler.html
            - Frustum.html
            - Interpolant.html
            - Line3.html
            - MathUtils.html
            - Matrix3.html
            - Matrix4.html
            - Plane.html
            - Quaternion.html
            - Ray.html
            - Sphere.html
            - Spherical.html
            - SphericalHarmonics3.html
            - Triangle.html
            - Vector2.html
            - Vector3.html
            - Vector4.html
            - interpolants
              - CubicInterpolant.html
              - DiscreteInterpolant.html
              - LinearInterpolant.html
              - QuaternionLinearInterpolant.html
          - objects
            - Bone.html
            - Group.html
            - InstancedMesh.html
            - LOD.html
            - Line.html
            - LineLoop.html
            - LineSegments.html
            - Mesh.html
            - Points.html
            - Skeleton.html
            - SkinnedMesh.html
            - Sprite.html
          - renderers
            - WebGL1Renderer.html
            - WebGL3DRenderTarget.html
            - WebGLArrayRenderTarget.html
            - WebGLCubeRenderTarget.html
            - WebGLMultipleRenderTargets.html
            - WebGLRenderTarget.html
            - WebGLRenderer.html
            - shaders
              - ShaderChunk.html
              - ShaderLib.html
              - UniformsLib.html
              - UniformsUtils.html
            - webgl
              - WebGLProgram.html
            - webxr
              - WebXRManager.html
          - scenes
            - Fog.html
            - FogExp2.html
            - Scene.html
          - textures
            - CanvasTexture.html
            - CompressedTexture.html
            - CubeTexture.html
            - Data3DTexture.html
            - DataArrayTexture.html
            - DataTexture.html
            - DepthTexture.html
            - FramebufferTexture.html
            - Source.html
            - Texture.html
            - VideoTexture.html
        - ko
          - animation
            - AnimationAction.html
            - AnimationClip.html
            - AnimationMixer.html
            - AnimationObjectGroup.html
            - AnimationUtils.html
            - KeyframeTrack.html
            - PropertyBinding.html
            - PropertyMixer.html
            - tracks
              - BooleanKeyframeTrack.html
              - ColorKeyframeTrack.html
              - NumberKeyframeTrack.html
              - QuaternionKeyframeTrack.html
              - StringKeyframeTrack.html
              - VectorKeyframeTrack.html
          - audio
            - Audio.html
            - AudioAnalyser.html
            - AudioContext.html
            - AudioListener.html
            - PositionalAudio.html
          - cameras
            - ArrayCamera.html
            - Camera.html
            - CubeCamera.html
            - OrthographicCamera.html
            - PerspectiveCamera.html
            - StereoCamera.html
          - constants
            - Animation.html
            - Core.html
            - CustomBlendingEquations.html
            - Materials.html
            - Renderer.html
            - Textures.html
          - core
            - BufferAttribute.html
            - BufferGeometry.html
            - Clock.html
            - EventDispatcher.html
            - GLBufferAttribute.html
            - InstancedBufferAttribute.html
            - InstancedBufferGeometry.html
            - InstancedInterleavedBuffer.html
            - InterleavedBuffer.html
            - InterleavedBufferAttribute.html
            - Layers.html
            - Object3D.html
            - Raycaster.html
            - Uniform.html
            - bufferAttributeTypes
              - BufferAttributeTypes.html
          - extras
            - DataUtils.html
            - Earcut.html
            - ImageUtils.html
            - PMREMGenerator.html
            - ShapeUtils.html
            - core
              - Curve.html
              - CurvePath.html
              - Font.html
              - Interpolations.html
              - Path.html
              - Shape.html
              - ShapePath.html
            - curves
              - ArcCurve.html
              - CatmullRomCurve3.html
              - CubicBezierCurve.html
              - CubicBezierCurve3.html
              - EllipseCurve.html
              - LineCurve.html
              - LineCurve3.html
              - QuadraticBezierCurve.html
              - QuadraticBezierCurve3.html
              - SplineCurve.html
        - zh
          - Template.html
          - animation
            - AnimationAction.html
            - AnimationClip.html
            - AnimationMixer.html
            - AnimationObjectGroup.html
            - AnimationUtils.html
            - KeyframeTrack.html
            - PropertyBinding.html
            - PropertyMixer.html
            - tracks
              - BooleanKeyframeTrack.html
              - ColorKeyframeTrack.html
              - NumberKeyframeTrack.html
              - QuaternionKeyframeTrack.html
              - StringKeyframeTrack.html
              - VectorKeyframeTrack.html
          - audio
            - Audio.html
            - AudioAnalyser.html
            - AudioContext.html
            - AudioListener.html
            - PositionalAudio.html
          - cameras
            - ArrayCamera.html
            - Camera.html
            - CubeCamera.html
            - OrthographicCamera.html
            - PerspectiveCamera.html
            - StereoCamera.html
          - constants
            - Animation.html
            - BufferAttributeUsage.html
            - Core.html
            - CustomBlendingEquations.html
            - Materials.html
            - Renderer.html
            - Textures.html
          - core
            - BufferAttribute.html
            - BufferGeometry.html
            - Clock.html
            - EventDispatcher.html
            - GLBufferAttribute.html
            - InstancedBufferAttribute.html
            - InstancedBufferGeometry.html
            - InstancedInterleavedBuffer.html
            - InterleavedBuffer.html
            - InterleavedBufferAttribute.html
            - Layers.html
            - Object3D.html
            - Raycaster.html
            - Uniform.html
            - bufferAttributeTypes
              - BufferAttributeTypes.html
          - extras
            - Earcut.html
            - ImageUtils.html
            - PMREMGenerator.html
            - ShapeUtils.html
            - core
              - Curve.html
              - CurvePath.html
              - Interpolations.html
              - Path.html
              - Shape.html
              - ShapePath.html
            - curves
              - ArcCurve.html
              - CatmullRomCurve3.html
              - CubicBezierCurve.html
              - CubicBezierCurve3.html
              - EllipseCurve.html
              - LineCurve.html
              - LineCurve3.html
              - QuadraticBezierCurve.html
              - QuadraticBezierCurve3.html
              - SplineCurve.html
          - geometries
            - BoxGeometry.html
            - CircleGeometry.html
            - ConeGeometry.html
            - CylinderGeometry.html
            - DodecahedronGeometry.html
            - EdgesGeometry.html
            - ExtrudeGeometry.html
            - IcosahedronGeometry.html
            - LatheGeometry.html
            - OctahedronGeometry.html
            - PlaneGeometry.html
            - PolyhedronGeometry.html
            - RingGeometry.html
            - ShapeGeometry.html
            - SphereGeometry.html
            - TetrahedronGeometry.html
            - TorusGeometry.html
            - TorusKnotGeometry.html
            - TubeGeometry.html
            - WireframeGeometry.html
          - helpers
            - ArrowHelper.html
            - AxesHelper.html
            - Box3Helper.html
            - BoxHelper.html
            - CameraHelper.html
            - DirectionalLightHelper.html
            - GridHelper.html
            - HemisphereLightHelper.html
            - PlaneHelper.html
            - PointLightHelper.html
            - PolarGridHelper.html
            - SkeletonHelper.html
            - SpotLightHelper.html
          - lights
            - AmbientLight.html
            - AmbientLightProbe.html
            - DirectionalLight.html
            - HemisphereLight.html
            - HemisphereLightProbe.html
            - Light.html
            - LightProbe.html
            - PointLight.html
            - RectAreaLight.html
            - SpotLight.html
            - shadows
              - DirectionalLightShadow.html
              - LightShadow.html
              - PointLightShadow.html
              - SpotLightShadow.html
          - loaders
            - AnimationLoader.html
            - AudioLoader.html
            - BufferGeometryLoader.html
            - Cache.html
            - CompressedTextureLoader.html
            - CubeTextureLoader.html
            - DataTextureLoader.html
            - FileLoader.html
            - ImageBitmapLoader.html
            - ImageLoader.html
            - Loader.html
            - LoaderUtils.html
            - MaterialLoader.html
            - ObjectLoader.html
            - TextureLoader.html
            - managers
              - DefaultLoadingManager.html
              - LoadingManager.html
          - materials
            - LineBasicMaterial.html
            - LineDashedMaterial.html
            - Material.html
            - MeshBasicMaterial.html
            - MeshDepthMaterial.html
            - MeshDistanceMaterial.html
            - MeshLambertMaterial.html
            - MeshMatcapMaterial.html
            - MeshNormalMaterial.html
            - MeshPhongMaterial.html
            - MeshPhysicalMaterial.html
            - MeshStandardMaterial.html
            - MeshToonMaterial.html
            - PointsMaterial.html
            - RawShaderMaterial.html
            - ShaderMaterial.html
            - ShadowMaterial.html
            - SpriteMaterial.html
          - math
            - Box2.html
            - Box3.html
            - Color.html
            - Cylindrical.html
            - Euler.html
            - Frustum.html
            - Interpolant.html
            - Line3.html
            - MathUtils.html
            - Matrix3.html
            - Matrix4.html
            - Plane.html
            - Quaternion.html
            - Ray.html
            - Sphere.html
            - Spherical.html
            - SphericalHarmonics3.html
            - Triangle.html
            - Vector2.html
            - Vector3.html
            - Vector4.html
            - interpolants
              - CubicInterpolant.html
              - DiscreteInterpolant.html
              - LinearInterpolant.html
              - QuaternionLinearInterpolant.html
          - objects
            - Bone.html
            - Group.html
            - InstancedMesh.html
            - LOD.html
            - Line.html
            - LineLoop.html
            - LineSegments.html
            - Mesh.html
            - Points.html
            - Skeleton.html
            - SkinnedMesh.html
            - Sprite.html
          - renderers
            - WebGL1Renderer.html
            - WebGLCubeRenderTarget.html
            - WebGLMultipleRenderTargets.html
            - WebGLRenderTarget.html
            - WebGLRenderer.html
            - shaders
              - ShaderChunk.html
              - ShaderLib.html
              - UniformsLib.html
              - UniformsUtils.html
            - webgl
              - WebGLProgram.html
            - webxr
              - WebXRManager.html
          - scenes
            - Fog.html
            - FogExp2.html
            - Scene.html
          - textures
            - CanvasTexture.html
            - CompressedTexture.html
            - CubeTexture.html
            - Data3DTexture.html
            - DataTexture.html
            - DataTexture2DArray.html
            - DepthTexture.html
            - FramebufferTexture.html
            - Source.html
            - Texture.html
            - VideoTexture.html
      - examples
        - en
          - animations
            - CCDIKSolver.html
            - MMDAnimationHelper.html
            - MMDPhysics.html
          - controls
            - ArcballControls.html
            - DragControls.html
            - FirstPersonControls.html
            - FlyControls.html
            - OrbitControls.html
            - PointerLockControls.html
            - TrackballControls.html
            - TransformControls.html
          - exporters
            - ColladaExporter.html
            - EXRExporter.html
            - GLTFExporter.html
            - OBJExporter.html
            - PLYExporter.html
          - geometries
            - ConvexGeometry.html
            - DecalGeometry.html
            - ParametricGeometry.html
            - TextGeometry.html
          - helpers
            - LightProbeHelper.html
            - PositionalAudioHelper.html
            - RectAreaLightHelper.html
            - VertexNormalsHelper.html
            - VertexTangentsHelper.html
          - lights
            - LightProbeGenerator.html
          - loaders
            - 3DMLoader.html
            - DRACOLoader.html
            - FontLoader.html
            - GLTFLoader.html
            - KTX2Loader.html
            - LDrawLoader.html
            - MMDLoader.html
            - MTLLoader.html
            - OBJLoader.html
            - PCDLoader.html
            - PDBLoader.html
            - PRWMLoader.html
            - SVGLoader.html
            - TGALoader.html
          - math
            - Lut.html
            - MeshSurfaceSampler.html
            - OBB.html
            - convexhull
              - ConvexHull.html
              - Face.html
              - HalfEdge.html
              - VertexList.html
              - VertexNode.html
          - objects
            - Lensflare.html
          - postprocessing
            - EffectComposer.html
          - renderers
            - CSS2DRenderer.html
            - CSS3DRenderer.html
            - SVGRenderer.html
          - utils
            - BufferGeometryUtils.html
            - CameraUtils.html
            - SceneUtils.html
            - SkeletonUtils.html
        - ko
          - controls
            - DragControls.html
            - FirstPersonControls.html
            - FlyControls.html
            - OrbitControls.html
            - PointerLockControls.html
            - TrackballControls.html
            - TransformControls.html
        - zh
          - animations
            - CCDIKSolver.html
            - MMDAnimationHelper.html
            - MMDPhysics.html
          - controls
            - DragControls.html
            - FirstPersonControls.html
            - FlyControls.html
            - OrbitControls.html
            - PointerLockControls.html
            - TrackballControls.html
            - TransformControls.html
          - exporters
            - ColladaExporter.html
            - GLTFExporter.html
            - PLYExporter.html
          - geometries
            - ConvexGeometry.html
            - DecalGeometry.html
            - ParametricGeometry.html
            - TextGeometry.html
          - helpers
            - LightProbeHelper.html
            - PositionalAudioHelper.html
            - RectAreaLightHelper.html
            - VertexNormalsHelper.html
            - VertexTangentsHelper.html
          - lights
            - LightProbeGenerator.html
          - loaders
            - DRACOLoader.html
            - FontLoader.html
            - GLTFLoader.html
            - MMDLoader.html
            - MTLLoader.html
            - OBJLoader.html
            - PCDLoader.html
            - PDBLoader.html
            - PRWMLoader.html
            - SVGLoader.html
            - TGALoader.html
          - math
            - Lut.html
            - MeshSurfaceSampler.html
            - OBB.html
            - convexhull
              - ConvexHull.html
              - Face.html
              - HalfEdge.html
              - VertexList.html
              - VertexNode.html
          - objects
            - Lensflare.html
          - postprocessing
            - EffectComposer.html
          - renderers
            - CSS2DRenderer.html
            - CSS3DRenderer.html
            - SVGRenderer.html
          - utils
            - BufferGeometryUtils.html
            - SceneUtils.html
            - SkeletonUtils.html
      - index.html
      - list.json
      - manual
        - ar
          - buildTools
            - Testing-with-NPM.html
          - introduction
            - Animation-system.html
            - Creating-a-scene.html
            - Creating-text.html
            - Drawing-lines.html
            - FAQ.html
            - How-to-create-VR-content.html
            - How-to-dispose-of-objects.html
            - How-to-run-things-locally.html
            - How-to-update-things.html
            - How-to-use-post-processing.html
            - Installation.html
            - Loading-3D-models.html
            - Matrix-transformations.html
            - Useful-links.html
            - WebGL-compatibility-check.html
        - en
          - buildTools
            - Testing-with-NPM.html
          - introduction
            - Animation-system.html
            - Color-management.html
            - Creating-a-scene.html
            - Creating-text.html
            - Drawing-lines.html
            - FAQ.html
            - How-to-create-VR-content.html
            - How-to-dispose-of-objects.html
            - How-to-run-things-locally.html
            - How-to-update-things.html
            - How-to-use-post-processing.html
            - Installation.html
            - Libraries-and-Plugins.html
            - Loading-3D-models.html
            - Matrix-transformations.html
            - Useful-links.html
            - WebGL-compatibility-check.html
        - it
          - buildTools
            - Testing-with-NPM.html
          - introduction
            - Animation-system.html
            - Color-management.html
            - Creating-a-scene.html
            - Creating-text.html
            - Drawing-lines.html
            - FAQ.html
            - How-to-create-VR-content.html
            - How-to-dispose-of-objects.html
            - How-to-run-things-locally.html
            - How-to-update-things.html
            - How-to-use-post-processing.html
            - Installation.html
            - Libraries-and-Plugins.html
            - Loading-3D-models.html
            - Matrix-transformations.html
            - Useful-links.html
            - WebGL-compatibility-check.html
        - ja
          - buildTools
            - Testing-with-NPM.html
          - introduction
            - Animation-system.html
            - Creating-a-scene.html
            - Creating-text.html
            - Drawing-lines.html
            - FAQ.html
            - How-to-create-VR-content.html
            - How-to-dispose-of-objects.html
            - How-to-run-things-locally.html
            - How-to-update-things.html
            - How-to-use-post-processing.html
            - Installation.html
            - Libraries-and-Plugins.html
            - Loading-3D-models.html
            - Matrix-transformations.html
            - Typescript-setup.html
            - Useful-links.html
            - WebGL-compatibility-check.html
        - ko
          - buildTools
            - Testing-with-NPM.html
          - introduction
            - Animation-system.html
            - Creating-a-scene.html
            - Creating-text.html
            - Drawing-lines.html
            - FAQ.html
            - How-to-create-VR-content.html
            - How-to-dispose-of-objects.html
            - How-to-run-things-locally.html
            - How-to-update-things.html
            - How-to-use-post-processing.html
            - Installation.html
            - Loading-3D-models.html
            - Matrix-transformations.html
            - Useful-links.html
            - WebGL-compatibility-check.html
        - zh
          - buildTools
            - Testing-with-NPM.html
          - introduction
            - Animation-system.html
            - Creating-a-scene.html
            - Creating-text.html
            - Drawing-lines.html
            - FAQ.html
            - How-to-create-VR-content.html
            - How-to-dispose-of-objects.html
            - How-to-run-things-locally.html
            - How-to-update-things.html
            - How-to-use-post-processing.html
            - Installation.html
            - Loading-3D-models.html
            - Matrix-transformations.html
            - Useful-links.html
            - WebGL-compatibility-check.html
      - page.css
      - page.js
      - prettify
        - prettify.css
        - prettify.js
        - readme.txt
        - threejs.css
      - resources
        - srgb_gamut.png
      - scenes
        - bones-browser.html
        - ccdiksolver-browser.html
        - geometry-browser.html
        - material-browser.html
    - editor
      - css
        - main.css
      - docs
        - Implementing additional commands for undo-redo.md
        - Writing unit tests for undo-redo commands.md
      - examples
        - arkanoid.app.json
        - camera.app.json
        - particles.app.json
        - pong.app.json
        - shaders.app.json
      - images
        - icon.png
        - icon.xcf
        - rotate.svg
        - scale.svg
        - translate.svg
      - index.html
      - js
        - Command.js
        - Config.js
        - Editor.js
        - EditorControls.js
        - History.js
        - Loader.js
        - LoaderUtils.js
        - Menubar.Add.js
        - Menubar.Edit.js
        - Menubar.Examples.js
        - Menubar.File.js
        - Menubar.Help.js
        - Menubar.Play.js
        - Menubar.Status.js
        - Menubar.View.js
        - Menubar.js
        - Player.js
        - Resizer.js
        - Script.js
        - Sidebar.Animation.js
        - Sidebar.Geometry.BoxGeometry.js
        - Sidebar.Geometry.BufferGeometry.js
        - Sidebar.Geometry.CapsuleGeometry.js
        - Sidebar.Geometry.CircleGeometry.js
        - Sidebar.Geometry.CylinderGeometry.js
        - Sidebar.Geometry.DodecahedronGeometry.js
        - Sidebar.Geometry.ExtrudeGeometry.js
        - Sidebar.Geometry.IcosahedronGeometry.js
        - Sidebar.Geometry.LatheGeometry.js
        - Sidebar.Geometry.Modifiers.js
        - Sidebar.Geometry.OctahedronGeometry.js
        - Sidebar.Geometry.PlaneGeometry.js
        - Sidebar.Geometry.RingGeometry.js
        - Sidebar.Geometry.ShapeGeometry.js
        - Sidebar.Geometry.SphereGeometry.js
        - Sidebar.Geometry.TeapotGeometry.js
        - Sidebar.Geometry.TetrahedronGeometry.js
        - Sidebar.Geometry.TorusGeometry.js
        - Sidebar.Geometry.TorusKnotGeometry.js
        - Sidebar.Geometry.TubeGeometry.js
        - Sidebar.Geometry.js
        - Sidebar.Material.BooleanProperty.js
        - Sidebar.Material.ColorProperty.js
        - Sidebar.Material.ConstantProperty.js
        - Sidebar.Material.MapProperty.js
        - Sidebar.Material.NumberProperty.js
        - Sidebar.Material.Program.js
        - Sidebar.Material.RangeValueProperty.js
        - Sidebar.Material.js
        - Sidebar.Object.js
        - Sidebar.Project.Materials.js
        - Sidebar.Project.Renderer.js
        - Sidebar.Project.Video.js
        - Sidebar.Project.js
        - Sidebar.Properties.js
        - Sidebar.Scene.js
        - Sidebar.Script.js
        - Sidebar.Settings.History.js
        - Sidebar.Settings.Shortcuts.js
        - Sidebar.Settings.Viewport.js
        - Sidebar.Settings.js
        - Sidebar.js
        - Storage.js
        - Strings.js
        - Toolbar.js
        - Viewport.Camera.js
        - Viewport.Info.js
        - Viewport.Selector.js
        - Viewport.VR.js
        - Viewport.ViewHelper.js
        - Viewport.js
        - commands
          - AddObjectCommand.js
          - AddScriptCommand.js
          - Commands.js
          - MoveObjectCommand.js
          - MultiCmdsCommand.js
          - RemoveObjectCommand.js
          - RemoveScriptCommand.js
          - SetColorCommand.js
          - SetGeometryCommand.js
          - SetGeometryValueCommand.js
          - SetMaterialColorCommand.js
          - SetMaterialCommand.js
          - SetMaterialMapCommand.js
          - SetMaterialRangeCommand.js
          - SetMaterialValueCommand.js
          - SetMaterialVectorCommand.js
          - SetPositionCommand.js
          - SetRotationCommand.js
          - SetScaleCommand.js
          - SetSceneCommand.js
          - SetScriptValueCommand.js
          - SetUuidCommand.js
          - SetValueCommand.js
        - libs
          - acorn
            - acorn.js
            - acorn_loose.js
            - walk.js
          - app
            - index.html
          - app.js
          - codemirror
            - addon
              - dialog.css
              - dialog.js
              - show-hint.css
              - show-hint.js
              - tern.css
              - tern.js
            - codemirror.css
            - codemirror.js
            - mode
              - glsl.js
              - javascript.js
            - theme
              - monokai.css
          - esprima.js
          - jsonlint.js
          - tern-threejs
            - threejs.js
          - ternjs
            - comment.js
            - def.js
            - doc_comment.js
            - infer.js
            - polyfill.js
            - signal.js
            - tern.js
          - ui.js
          - ui.three.js
      - manifest.json
      - sw.js
    - examples
      - css2d_label.html
      - css3d_molecules.html
      - css3d_orthographic.html
      - css3d_periodictable.html
      - css3d_sandbox.html
      - css3d_sprites.html
      - css3d_youtube.html
      - files
        - arkit.png
        - thumbnails.svg
      - files.json
      - fonts
        - LICENSE
        - README.md
        - droid
          - NOTICE
          - README.txt
          - droid_sans_bold.typeface.json
          - droid_sans_mono_regular.typeface.json
          - droid_sans_regular.typeface.json
          - droid_serif_bold.typeface.json
          - droid_serif_regular.typeface.json
        - gentilis_bold.typeface.json
        - gentilis_regular.typeface.json
        - helvetiker_bold.typeface.json
        - helvetiker_regular.typeface.json
        - open-sans
          - open-sans-v15-cyrillic-ext_greek_greek-ext_cyrillic_latin_latin-ext_vietnamese-regular.woff
          - open-sans-v15-cyrillic-ext_greek_greek-ext_cyrillic_latin_latin-ext_vietnamese-regular.woff2
          - open-sans.css
        - optimer_bold.typeface.json
        - optimer_regular.typeface.json
        - tabler-icons
          - fonts
            - tabler-icons.eot
            - tabler-icons.svg
            - tabler-icons.ttf
            - tabler-icons.woff
            - tabler-icons.woff2
        - ttf
          - README.md
          - kenpixel.ttf
      - games_fps.html
      - index.html
      - js
        - animation
          - AnimationClipCreator.js
          - CCDIKSolver.js
          - MMDAnimationHelper.js
          - MMDPhysics.js
        - cameras
          - CinematicCamera.js
        - controls
          - ArcballControls.js
          - DragControls.js
          - FirstPersonControls.js
          - FlyControls.js
          - OrbitControls.js
          - PointerLockControls.js
          - TrackballControls.js
          - TransformControls.js
        - csm
          - CSM.js
          - CSMFrustum.js
          - CSMHelper.js
          - CSMShader.js
        - curves
          - CurveExtras.js
          - NURBSCurve.js
          - NURBSSurface.js
          - NURBSUtils.js
        - effects
          - AnaglyphEffect.js
          - AsciiEffect.js
          - OutlineEffect.js
          - ParallaxBarrierEffect.js
          - PeppersGhostEffect.js
          - StereoEffect.js
        - environments
          - DebugEnvironment.js
          - RoomEnvironment.js
        - exporters
          - ColladaExporter.js
          - DRACOExporter.js
          - EXRExporter.js
          - GLTFExporter.js
          - MMDExporter.js
          - OBJExporter.js
          - PLYExporter.js
          - STLExporter.js
          - USDZExporter.js
        - geometries
          - BoxLineGeometry.js
          - ConvexGeometry.js
          - DecalGeometry.js
          - LightningStrike.js
          - ParametricGeometries.js
          - ParametricGeometry.js
          - RoundedBoxGeometry.js
          - TeapotGeometry.js
          - TextGeometry.js
        - helpers
          - LightProbeHelper.js
          - OctreeHelper.js
          - PositionalAudioHelper.js
          - RectAreaLightHelper.js
          - VertexNormalsHelper.js
          - VertexTangentsHelper.js
          - ViewHelper.js
        - interactive
          - HTMLMesh.js
          - InteractiveGroup.js
          - SelectionBox.js
          - SelectionHelper.js
        - libs
          - ammo.wasm.js
          - ammo.wasm.wasm
          - basis
            - README.md
            - basis_transcoder.js
            - basis_transcoder.wasm
          - draco
            - README.md
            - draco_decoder.js
            - draco_decoder.wasm
            - draco_encoder.js
            - draco_wasm_wrapper.js
            - gltf
              - draco_decoder.js
              - draco_decoder.wasm
              - draco_encoder.js
              - draco_wasm_wrapper.js
          - ktx-parse.umd.js
          - lottie_canvas.js
          - meshopt_decoder.js
        - lights
          - LightProbeGenerator.js
          - RectAreaLightUniformsLib.js
        - lines
          - Line2.js
          - LineGeometry.js
          - LineMaterial.js
          - LineSegments2.js
          - LineSegmentsGeometry.js
          - Wireframe.js
          - WireframeGeometry2.js
        - loaders
          - 3DMLoader.js
          - 3MFLoader.js
          - AMFLoader.js
          - BVHLoader.js
          - BasisTextureLoader.js
          - ColladaLoader.js
          - DDSLoader.js
          - DRACOLoader.js
          - EXRLoader.js
          - FBXLoader.js
          - FontLoader.js
          - GCodeLoader.js
          - GLTFLoader.js
          - HDRCubeTextureLoader.js
          - KMZLoader.js
          - KTXLoader.js
          - LDrawLoader.js
          - LUT3dlLoader.js
          - LUTCubeLoader.js
          - LWOLoader.js
          - LogLuvLoader.js
          - LottieLoader.js
          - MD2Loader.js
          - MDDLoader.js
          - MMDLoader.js
          - MTLLoader.js
          - NRRDLoader.js
          - OBJLoader.js
          - PCDLoader.js
          - PDBLoader.js
          - PLYLoader.js
          - PRWMLoader.js
          - PVRLoader.js
          - RGBELoader.js
          - RGBMLoader.js
          - STLLoader.js
          - SVGLoader.js
          - TDSLoader.js
          - TGALoader.js
          - TTFLoader.js
          - TiltLoader.js
          - VOXLoader.js
          - VRMLLoader.js
          - VTKLoader.js
          - XYZLoader.js
          - lwo
            - IFFParser.js
            - LWO2Parser.js
            - LWO3Parser.js
        - math
          - Capsule.js
          - ColorConverter.js
          - ConvexHull.js
          - ImprovedNoise.js
          - Lut.js
          - MeshSurfaceSampler.js
          - OBB.js
          - Octree.js
          - SimplexNoise.js
        - misc
          - ConvexObjectBreaker.js
          - GPUComputationRenderer.js
          - Gyroscope.js
          - MD2Character.js
          - MD2CharacterComplex.js
          - MorphAnimMesh.js
          - MorphBlendMesh.js
          - ProgressiveLightMap.js
          - RollerCoaster.js
          - TubePainter.js
          - Volume.js
          - VolumeSlice.js
        - modifiers
          - CurveModifier.js
          - EdgeSplitModifier.js
          - SimplifyModifier.js
          - TessellateModifier.js
        - objects
          - Lensflare.js
          - LightningStorm.js
          - MarchingCubes.js
          - Reflector.js
          - ReflectorForSSRPass.js
          - Refractor.js
          - ShadowMesh.js
          - Sky.js
          - Water.js
          - Water2.js
        - physics
          - AmmoPhysics.js
          - OimoPhysics.js
        - postprocessing
          - AdaptiveToneMappingPass.js
          - AfterimagePass.js
          - BloomPass.js
          - BokehPass.js
          - ClearPass.js
          - CubeTexturePass.js
          - DotScreenPass.js
          - EffectComposer.js
          - FilmPass.js
          - GlitchPass.js
          - HalftonePass.js
          - LUTPass.js
          - MaskPass.js
          - OutlinePass.js
          - Pass.js
          - RenderPass.js
          - SAOPass.js
          - SMAAPass.js
          - SSAARenderPass.js
          - SSAOPass.js
          - SSRPass.js
          - SavePass.js
          - ShaderPass.js
          - TAARenderPass.js
          - TexturePass.js
          - UnrealBloomPass.js
        - renderers
          - CSS2DRenderer.js
          - CSS3DRenderer.js
          - Projector.js
          - SVGRenderer.js
        - shaders
          - ACESFilmicToneMappingShader.js
          - AfterimageShader.js
          - BasicShader.js
          - BleachBypassShader.js
          - BlendShader.js
          - BokehShader.js
          - BokehShader2.js
          - BrightnessContrastShader.js
          - ColorCorrectionShader.js
          - ColorifyShader.js
          - ConvolutionShader.js
          - CopyShader.js
          - DOFMipMapShader.js
          - DepthLimitedBlurShader.js
          - DigitalGlitch.js
          - DotScreenShader.js
          - FXAAShader.js
          - FilmShader.js
          - FocusShader.js
          - FreiChenShader.js
          - GammaCorrectionShader.js
          - GodRaysShader.js
          - HalftoneShader.js
          - HorizontalBlurShader.js
          - HorizontalTiltShiftShader.js
          - HueSaturationShader.js
          - KaleidoShader.js
          - LuminosityHighPassShader.js
          - LuminosityShader.js
          - MMDToonShader.js
          - MirrorShader.js
          - NormalMapShader.js
          - PixelShader.js
          - RGBShiftShader.js
          - SAOShader.js
          - SMAAShader.js
          - SSAOShader.js
          - SSRShader.js
          - SepiaShader.js
          - SobelOperatorShader.js
          - SubsurfaceScatteringShader.js
          - TechnicolorShader.js
          - ToneMapShader.js
          - ToonShader.js
          - TriangleBlurShader.js
          - UnpackDepthRGBAShader.js
          - VerticalBlurShader.js
          - VerticalTiltShiftShader.js
          - VignetteShader.js
          - VolumeShader.js
          - WaterRefractionShader.js
        - textures
          - FlakesTexture.js
        - utils
          - BufferGeometryUtils.js
          - CameraUtils.js
          - GPUStatsPanel.js
          - GeometryCompressionUtils.js
          - GeometryUtils.js
          - LDrawUtils.js
          - PackedPhongMaterial.js
          - SceneUtils.js
          - ShadowMapViewer.js
          - SkeletonUtils.js
          - UVsDebug.js
          - WorkerPool.js
      - jsm
        - animation
          - AnimationClipCreator.js
          - CCDIKSolver.js
          - MMDAnimationHelper.js
          - MMDPhysics.js
        - cameras
          - CinematicCamera.js
        - capabilities
          - WebGL.js
          - WebGPU.js
        - controls
          - ArcballControls.js
          - DragControls.js
          - FirstPersonControls.js
          - FlyControls.js
          - OrbitControls.js
          - PointerLockControls.js
          - TrackballControls.js
          - TransformControls.js
        - csm
          - CSM.js
          - CSMFrustum.js
          - CSMHelper.js
          - CSMShader.js
        - curves
          - CurveExtras.js
          - NURBSCurve.js
          - NURBSSurface.js
          - NURBSUtils.js
        - effects
          - AnaglyphEffect.js
          - AsciiEffect.js
          - OutlineEffect.js
          - ParallaxBarrierEffect.js
          - PeppersGhostEffect.js
          - StereoEffect.js
        - environments
          - DebugEnvironment.js
          - RoomEnvironment.js
        - exporters
          - ColladaExporter.js
          - DRACOExporter.js
          - EXRExporter.js
          - GLTFExporter.js
          - KTX2Exporter.js
          - MMDExporter.js
          - OBJExporter.js
          - PLYExporter.js
          - STLExporter.js
          - USDZExporter.js
        - geometries
          - BoxLineGeometry.js
          - ConvexGeometry.js
          - DecalGeometry.js
          - LightningStrike.js
          - ParametricGeometries.js
          - ParametricGeometry.js
          - RoundedBoxGeometry.js
          - TeapotGeometry.js
          - TextGeometry.js
        - helpers
          - LightProbeHelper.js
          - OctreeHelper.js
          - PositionalAudioHelper.js
          - RectAreaLightHelper.js
          - VertexNormalsHelper.js
          - VertexTangentsHelper.js
          - ViewHelper.js
        - interactive
          - HTMLMesh.js
          - InteractiveGroup.js
          - SelectionBox.js
          - SelectionHelper.js
        - libs
          - OimoPhysics
            - OimoPhysics.js
            - index.js
          - ecsy.module.js
          - fflate.module.js
          - flow.module.js
          - ktx-parse.module.js
          - meshopt_decoder.module.js
          - mikktspace.module.js
          - mmdparser.module.js
          - motion-controllers.module.js
          - opentype.module.js
          - potpack.module.js
          - rhino3dm
            - rhino3dm.js
            - rhino3dm.module.js
            - rhino3dm.wasm
          - stats.module.js
          - utif.module.js
          - zstddec.module.js
        - lights
          - LightProbeGenerator.js
          - RectAreaLightUniformsLib.js
        - lines
          - Line2.js
          - LineGeometry.js
          - LineMaterial.js
          - LineSegments2.js
          - LineSegmentsGeometry.js
          - Wireframe.js
          - WireframeGeometry2.js
        - loaders
          - 3DMLoader.js
          - 3MFLoader.js
          - AMFLoader.js
          - BVHLoader.js
          - BasisTextureLoader.js
          - ColladaLoader.js
          - DDSLoader.js
          - DRACOLoader.js
          - EXRLoader.js
          - FBXLoader.js
          - FontLoader.js
          - GCodeLoader.js
          - GLTFLoader.js
          - HDRCubeTextureLoader.js
          - IFCLoader.js
          - KMZLoader.js
          - KTX2Loader.js
          - KTXLoader.js
          - LDrawLoader.js
          - LUT3dlLoader.js
          - LUTCubeLoader.js
          - LWOLoader.js
          - LogLuvLoader.js
          - LottieLoader.js
          - MD2Loader.js
          - MDDLoader.js
          - MMDLoader.js
          - MTLLoader.js
          - NRRDLoader.js
          - OBJLoader.js
          - PCDLoader.js
          - PDBLoader.js
          - PLYLoader.js
          - PRWMLoader.js
          - PVRLoader.js
          - RGBELoader.js
          - RGBMLoader.js
          - STLLoader.js
          - SVGLoader.js
          - TDSLoader.js
          - TGALoader.js
          - TIFFLoader.js
          - TTFLoader.js
          - TiltLoader.js
          - VOXLoader.js
          - VRMLLoader.js
          - VTKLoader.js
          - XYZLoader.js
          - ifc
            - web-ifc-api.js
            - web-ifc.wasm
          - lwo
            - IFFParser.js
            - LWO2Parser.js
            - LWO3Parser.js
        - math
          - Capsule.js
          - ColorConverter.js
          - ConvexHull.js
          - ImprovedNoise.js
          - Lut.js
          - MeshSurfaceSampler.js
          - OBB.js
          - Octree.js
          - SimplexNoise.js
        - misc
          - ConvexObjectBreaker.js
          - GPUComputationRenderer.js
          - Gyroscope.js
          - MD2Character.js
          - MD2CharacterComplex.js
          - MorphAnimMesh.js
          - MorphBlendMesh.js
          - ProgressiveLightMap.js
          - RollerCoaster.js
          - TubePainter.js
          - Volume.js
          - VolumeSlice.js
        - modifiers
          - CurveModifier.js
          - EdgeSplitModifier.js
          - SimplifyModifier.js
          - TessellateModifier.js
        - node-editor
          - NodeEditor.js
          - accessors
            - MatcapUVEditor.js
            - NormalEditor.js
            - PositionEditor.js
            - UVEditor.js
          - core
            - BaseNode.js
            - DataFile.js
            - FileEditor.js
            - FileURLEditor.js
          - display
            - BlendEditor.js
            - NormalMapEditor.js
          - examples
            - 
```

3. **Tool call: get_workspace_files_list**
Input:
```json
{
  "folderPaths": [
    "/running-swe-polybench1/sveltejs__svelte-464"
  ],
  "maxTokens": 12000,
  "toolPurpose": "- I want to retry the listing with the explicit isolated repository path `/running-swe-polybench1/sveltejs__svelte-464` after disregarding the broad workspace-root result, ensuring all subsequent source access remains confined to this task checkout."
}
```
Output:
```
Here is the folder structure for '/running-swe-polybench1/sveltejs__svelte-464':
- sveltejs__svelte-464
  - .editorconfig
  - .eslintignore
  - .eslintrc.json
  - .flowconfig
  - .github
    - ISSUE_TEMPLATE.md
    - PULL_REQUEST_TEMPLATE.md
  - .travis.yml
  - CHANGELOG.md
  - LICENSE
  - README.md
  - appveyor.yml
  - mocha.coverage.opts
  - mocha.opts
  - package.json
  - rollup
    - rollup.config.main.js
    - rollup.config.shared.js
    - rollup.config.ssr.js
  - src
    - generators
      - Generator.js
      - annotateWithScopes.js
      - dom
        - Block.js
        - index.js
        - visit.js
        - visitors
          - Comment.js
          - Component
            - Attribute.js
            - Binding.js
            - Component.js
            - EventHandler.js
            - Ref.js
          - EachBlock.js
          - Element
            - Attribute.js
            - Binding.js
            - Element.js
            - EventHandler.js
            - Ref.js
            - getStaticAttributeValue.js
            - lookup.js
            - meta
              - Window.js
          - IfBlock.js
          - MustacheTag.js
          - RawMustacheTag.js
          - Text.js
          - YieldTag.js
          - index.js
          - shared
            - binding
              - getSetter.js
      - server-side-rendering
        - Block.js
        - index.js
        - visit.js
        - visitors
          - Comment.js
          - Component.js
          - EachBlock.js
          - Element.js
          - IfBlock.js
          - MustacheTag.js
          - RawMustacheTag.js
          - Text.js
          - YieldTag.js
          - index.js
          - meta
            - Window.js
      - shared
        - processCss.js
        - utils
          - getGlobals.js
          - getIntro.js
          - getOutro.js
          - walkHtml.js
    - index.js
    - parse
      - index.js
      - patterns.js
      - read
        - directives.js
        - expression.js
        - script.js
        - style.js
      - state
        - fragment.js
        - mustache.js
        - tag.js
        - text.js
      - utils
        - hash.js
        - html.js
        - trim.js
    - server-side-rendering
      - register.js
    - shared
      - dom.js
      - index.js
      - methods.js
    - utils
      - CodeBuilder.js
      - __test__.js
      - deindent.js
      - flattenReference.js
      - getCodeFrame.js
      - globalWhitelist.js
      - isReference.js
      - isVoidElementName.js
      - namespaces.js
      - removeNode.js
      - reservedNames.js
      - spaces.js
    - validate
      - html
        - index.js
      - index.js
      - js
        - index.js
        - propValidators
          - components.js
          - computed.js
          - data.js
          - events.js
          - helpers.js
          - index.js
          - methods.js
          - namespace.js
          - oncreate.js
          - ondestroy.js
          - onrender.js
          - onteardown.js
        - utils
          - FuzzySet.js
          - checkForAccessors.js
          - checkForComputedKeys.js
          - checkForDupes.js
          - usesThisOrArguments.js
  - test
    - create
      - index.js
    - css
      - index.js
      - samples
        - basic
          - expected.css
          - input.html
    - formats
      - index.js
    - generator
      - samples
        - computed-empty
          - _config.js
          - main.html
        - observe-deferred
          - _config.js
          - main.html
    - helpers.js
    - js
      - README.md
      - index.js
      - samples
        - computed-collapsed-if
          - expected.js
          - input.html
        - event-handlers-custom
          - expected.js
          - input.html
    - parser
      - index.js
      - samples
        - attribute-dynamic
          - input.html
          - output.json
        - attribute-dynamic-boolean
          - input.html
          - output.json
        - attribute-dynamic-reserved
          - input.html
          - output.json
        - attribute-escaped
          - input.html
          - output.json
        - attribute-multiple
          - input.html
          - output.json
        - attribute-shorthand
          - input.html
          - output.json
        - attribute-static
          - input.html
          - output.json
        - attribute-static-boolean
          - input.html
          - output.json
        - attribute-unique-error
          - error.json
          - input.html
        - attribute-unquoted
          - input.html
          - output.json
        - binding
          - input.html
          - output.json
        - binding-shorthand
          - input.html
          - output.json
        - comment
          - input.html
          - output.json
        - convert-entities
          - input.html
          - output.json
        - convert-entities-in-element
          - input.html
          - output.json
        - css
          - input.html
          - output.json
        - each-block
          - input.html
          - output.json
        - each-block-else
          - input.html
          - output.json
        - each-block-indexed
          - input.html
          - output.json
        - each-block-keyed
          - input.html
          - output.json
        - element-with-mustache
          - input.html
          - output.json
        - element-with-text
          - input.html
          - output.json
        - elements
          - input.html
          - output.json
        - error-binding-mustaches
          - error.json
          - input.html
        - error-css
          - error.json
          - input.html
        - error-event-handler
          - error.json
          - input.html
        - error-illegal-expression
          - error.json
          - input.html
        - error-multiple-styles
          - error.json
          - input.html
        - error-script-unclosed
          - error.json
          - input.html
        - error-self-reference
          - error.json
          - input.html
        - error-unexpected-end-of-input
          - error.json
          - input.html
        - error-unexpected-end-of-input-b
          - error.json
          - input.html
        - error-unexpected-end-of-input-c
          - error.json
          - input.html
        - error-unexpected-end-of-input-d
          - error.json
          - input.html
        - error-unmatched-closing-tag
          - error.json
          - input.html
        - error-void-closing
          - error.json
          - input.html
        - error-window-children
          - error.json
          - input.html
        - error-window-duplicate
          - error.json
          - input.html
        - error-window-inside-block
          - error.json
          - input.html
        - error-window-inside-element
          - error.json
          - input.html
        - event-handler
          - input.html
          - output.json
        - if-block
          - input.html
          - output.json
        - if-block-else
          - input.html
          - output.json
        - if-block-elseif
          - input.html
          - output.json
        - implicitly-closed-li
          - input.html
          - output.json
        - nbsp
          - input.html
          - output.json
        - raw-mustaches
          - input.html
          - output.json
        - refs
          - input.html
          - output.json
        - script
          - input.html
          - output.json
        - script-comment-only
          - input.html
          - output.json
        - script-comment-trailing
          - input.html
          - output.json
        - script-comment-trailing-multiline
          - input.html
          - output.json
        - self-closing-element
          - input.html
          - output.json
        - self-reference
          - input.html
          - output.json
        - space-between-mustaches
          - input.html
          - output.json
        - whitespace-leading-trailing
          - input.html
          - output.json
        - yield
          - input.html
          - output.json
    - runtime
      - index.js
      - samples
        - attribute-dynamic
          - _config.js
          - main.html
        - attribute-dynamic-multiple
          - _config.js
          - main.html
        - attribute-dynamic-reserved
          - _config.js
          - main.html
        - attribute-dynamic-shorthand
          - _config.js
          - main.html
        - attribute-empty
          - _config.js
          - main.html
        - attribute-empty-svg
          - _config.js
          - main.html
        - attribute-partial-number
          - Component.html
          - _config.js
          - main.html
        - attribute-prefer-expression
          - _config.js
          - main.html
        - attribute-static
          - _config.js
          - main.html
        - attribute-static-boolean
          - _config.js
          - main.html
        - autofocus
          - _config.js
          - main.html
        - binding-input-checkbox
          - _config.js
          - main.html
        - binding-input-checkbox-deep-contextual
          - _config.js
          - main.html
        - binding-input-checkbox-group
          - _config.js
          - main.html
        - binding-input-number
          - _config.js
          - main.html
        - binding-input-radio-group
          - _config.js
          - main.html
        - binding-input-range
          - _config.js
          - main.html
        - binding-input-text
          - _config.js
          - main.html
        - binding-input-text-contextual
          - _config.js
          - main.html
        - binding-input-text-deep
          - _config.js
          - main.html
        - binding-input-text-deep-contextual
          - _config.js
          - main.html
        - binding-select
          - _config.js
          - main.html
        - binding-select-initial-value
          - _config.js
          - main.html
        - binding-select-multiple
          - _config.js
          - main.html
        - binding-textarea
          - _config.js
          - main.html
        - component
          - Widget.html
          - _config.js
          - main.html
        - component-binding
          - Counter.html
          - _config.js
          - main.html
        - component-binding-conditional
          - Bar.html
          - Baz.html
          - Foo.html
          - _config.js
          - main.html
        - component-binding-conditional-b
          - Bar.html
          - Baz.html
          - Foo.html
          - _config.js
          - main.html
        - component-binding-deep
          - Widget.html
          - _config.js
          - main.html
        - component-binding-deep-b
          - ComponentSelector.html
          - Editor.html
          - _config.js
          - main.html
        - component-binding-each
          - Widget.html
          - _config.js
          - main.html
        - component-binding-each-nested
          - Widget.html
          - _config.js
          - main.html
        - component-binding-each-object
          - Widget.html
          - _config.js
          - main.html
        - component-binding-infinite-loop
          - A.html
          - B.html
          - C.html
          - _config.js
          - main.html
        - component-binding-nested
          - Bar.html
          - Baz.html
          - Foo.html
          - _config.js
          - main.html
        - component-binding-parent-supercedes-child
          - Counter.html
          - _config.js
          - main.html
        - component-data-dynamic
          - Widget.html
          - _config.js
          - main.html
        - component-data-dynamic-late
          - Widget.html
          - _config.js
          - main.html
        - component-data-dynamic-shorthand
          - Widget.html
          - _config.js
          - main.html
        - component-data-empty
          - Widget.html
          - _config.js
          - main.html
        - component-data-static
          - Widget.html
          - _config.js
          - main.html
        - component-data-static-boolean
          - Foo.html
          - _config.js
          - main.html
        - component-events
          - Widget.html
          - _config.js
          - main.html
        - component-events-data
          - Widget.html
          - _config.js
          - main.html
        - component-events-each
          - Widget.html
          - _config.js
          - main.html
        - component-not-void
          - Link.html
          - _config.js
          - main.html
        - component-ref
          - Widget.html
          - _config.js
          - main.html
        - component-yield
          - _config.js
          - main.html
        - component-yield-if
          - Widget.html
          - _config.js
          - main.html
        - component-yield-multiple-in-each
          - Widget.html
          - _config.js
          - main.html
        - component-yield-multiple-in-if
          - Widget.html
          - _config.js
          - main.html
        - component-yield-parent
          - Widget.html
          - _config.js
          - main.html
        - computed-function
          - _config.js
          - main.html
        - computed-values
          - _config.js
          - main.html
        - computed-values-default
          - _config.js
          - main.html
        - computed-values-function-dependency
          - _config.js
          - main.html
        - css
          - Widget.html
          - _config.js
          - main.html
        - css-comments
          - _config.js
          - main.html
        - css-false
          - Widget.html
          - _config.js
          - main.html
        - css-space-in-attribute
          - Widget.html
          - _config.js
          - main.html
        - custom-method
          - _config.js
          - main.html
        - deconflict-builtins
          - _config.js
          - get.js
          - main.html
        - deconflict-contexts
          - _config.js
          - main.html
        - deconflict-non-helpers
          - _config.js
          - main.html
          - module.js
        - deconflict-template-1
          - _config.js
          - main.html
          - module.js
        - deconflict-template-2
          - _config.js
          - main.html
        - default-data
          - _config.js
          - main.html
        - default-data-function
          - _config.js
          - main.html
        - default-data-override
          - _config.js
          - main.html
        - destructuring
          - _config.js
          - main.html
        - dev-warning-bad-observe-arguments
          - _config.js
          - main.html
        - dev-warning-destroy-not-teardown
          - _config.js
          - main.html
        - dev-warning-missing-data
          - _config.js
          - main.html
        - dev-warning-missing-data-binding
          - _config.js
          - main.html
        - each-block
          - _config.js
          - main.html
        - each-block-containing-if
          - _config.js
          - main.html
        - each-block-else
          - _config.js
          - main.html
        - each-block-indexed
          - _config.js
          - main.html
        - each-block-keyed
          - _config.js
          - main.html
        - each-block-random-permute
          - _config.js
          - main.html
        - each-block-text-node
          - _config.js
          - main.html
        - each-blocks-expression
          - _config.js
          - main.html
        - each-blocks-nested
          - _config.js
          - main.html
        - each-blocks-nested-b
          - _config.js
          - main.html
        - event-handler
          - _config.js
          - main.html
        - event-handler-custom
          - _config.js
          - main.html
        - event-handler-custom-context
          - _config.js
          - main.html
        - event-handler-custom-each
          - _config.js
          - main.html
        - event-handler-custom-node-context
          - _config.js
          - main.html
        - event-handler-each
          - _config.js
          - main.html
        - event-handler-event-methods
          - _config.js
          - main.html
        - event-handler-removal
          - _config.js
          - main.html
        - event-handler-this-methods
          - _config.js
          - main.html
        - events-custom
          - _config.js
          - main.html
        - events-lifecycle
          - _config.js
          - main.html
        - function-in-expression
          - _config.js
          - main.html
        - get-state
          - _config.js
          - main.html
        - globals-accessible-directly
          - _config.js
          - main.html
        - globals-not-dereferenced
          - _config.js
          - main.html
        - globals-shadowed-by-data
          - _config.js
          - main.html
        - globals-shadowed-by-helpers
          - _config.js
          - main.html
        - hello-world
          - _config.js
          - main.html
        - helpers
          - _config.js
          - main.html
        - if-block
          - _config.js
          - main.html
        - if-block-else
          - _config.js
          - main.html
        - if-block-elseif
          - _config.js
          - main.html
        - if-block-elseif-text
          - _config.js
          - main.html
        - if-block-expression
          - _config.js
          - main.html
        - if-block-widget
          - Widget.html
          - _config.js
          - main.html
        - imported-renamed-components
          - ComponentOne.html
          - ComponentTwo.html
          - _config.js
          - main.html
        - inline-expressions
          - _config.js
          - main.html
        - input-list
          - _config.js
          - main.html
        - lifecycle-events
          - _config.js
          - main.html
        - names-deconflicted
          - Widget.html
          - _config.js
          - main.html
        - names-deconflicted-nested
          - _config.js
          - main.html
        - nbsp
          - _config.js
          - main.html
        - observe-component-ignores-irrelevant-changes
          - Foo.html
          - _config.js
          - main.html
        - observe-prevents-loop
          - _config.js
          - main.html
        - onrender-chain
          - Item.html
          - List.html
          - _config.js
          - main.html
        - onrender-fires-when-ready
          - Widget.html
          - _config.js
          - main.html
        - onrender-fires-when-ready-nested
          - ParentWidget.html
          - Widget.html
          - _config.js
          - main.html
        - pass-no-options
          - _config.js
          - main.html
        - raw-mustaches
          - _config.js
          - main.html
        - raw-mustaches-preserved
          - _config.js
          - main.html
        - refs
          - _config.js
          - main.html
        - refs-unset
          - _config.js
          - main.html
        - select
          - _config.js
          - main.html
        - select-no-whitespace
          - _config.js
          - main.html
        - select-one-way-bind
          - _config.js
          - main.html
        - select-one-way-bind-object
          - _config.js
          - main.html
        - self-reference
          - _config.js
          - main.html
        - self-reference-tree
          - _config.js
          - main.html
        - set-in-observe
          - _config.js
          - main.html
        - set-in-observe-dedupes-renders
          - Widget.html
          - _config.js
          - main.html
        - set-in-onrender
          - _config.js
          - main.html
        - set-prevents-loop
          - Foo.html
          - _config.js
          - main.html
        - single-static-element
          - _config.js
          - main.html
        - single-text-node
          - _config.js
          - main.html
        - svg
          - _config.js
          - main.html
        - svg-attributes
          - _config.js
          - main.html
        - svg-child-component-declared-namespace
          - Rect.html
          - _config.js
          - main.html
        - svg-child-component-declared-namespace-shorthand
          - Rect.html
          - _config.js
          - main.html
        - svg-class
          - _config.js
          - main.html
        - svg-each-block-namespace
          - _config.js
          - main.html
        - svg-multiple
          - _config.js
          - main.html
        - svg-no-whitespace
          - _config.js
          - main.html
        - svg-xlink
          - _config.js
          - main.html
        - svg-xmlns
          - _config.js
          - main.html
        - window-binding-resize
          - _config.js
          - main.html
        - window-event
          - _config.js
          - main.html
    - server-side-rendering
      - index.js
      - samples
        - attribute-boolean
          - _expected.html
          - main.html
        - attribute-dynamic
          - _expected.html
          - data.json
          - main.html
        - attribute-static
          - _expected.html
          - main.html
        - comment
          - _expected.html
          - main.html
        - component
          - Widget.html
          - _expected.html
          - main.html
        - component-binding
          - Foo.html
          - _expected.html
          - main.html
        - component-binding-renamed
          - Foo.html
          - _expected.html
          - main.html
        - component-data-dynamic
          - Widget.html
          - _expected.html
          - data.json
          - main.html
        - component-data-empty
          - Widget.html
          - _expected.html
          - main.html
        - component-data-static
          - Widget.html
          - _expected.html
          - main.html
        - component-refs
          - Widget.html
          - _expected.html
          - main.html
        - component-refs-and-attributes
          - Widget.html
          - _expected.html
          - main.html
        - component-yield
          - Widget.html
          - _expected.html
          - main.html
        - computed
          - _expected.html
          - data.json
          - main.html
        - default-data
          - _expected.html
          - main.html
        - default-data-override
          - _expected.html
          - data.json
          - main.html
        - directives
          - _expected.html
          - main.html
        - dynamic-text
          - _expected.html
          - data.json
          - main.html
        - dynamic-text-escaped
          - _expected.html
          - data.json
          - main.html
        - each-block
          - _expected.html
          - data.json
          - main.html
        - empty-elements-closed
          - _expected.html
          - main.html
        - entities
          - _expected.html
          - data.json
          - main.html
        - helpers
          - _expected.html
          - main.html
        - if-block-false
          - _expected.html
          - data.json
          - main.html
        - if-block-true
          - _expected.html
          - data.json
          - main.html
        - import-non-component
          - _expected.html
          - answer.js
          - main.html
          - problems.js
        - raw-mustaches
          - _expected.html
          - data.json
          - main.html
        - static-div
          - _expected.html
          - main.html
        - static-text
          - _expected.html
          - main.html
        - styles
          - _expected.css
          - _expected.html
          - main.html
        - styles-nested
          - One.html
          - Two.html
          - _expected.css
          - _expected.html
          - main.html
        - triple
          - _expected.html
          - main.html
    - setup.js
    - sourcemaps
      - index.js
      - samples
        - basic
          - input.html
          - test.js
        - binding
          - input.html
          - test.js
        - binding-shorthand
          - input.html
          - test.js
        - script
          - input.html
          - test.js
        - static-no-script
          - input.html
          - test.js
    - test.js
    - validator
      - index.js
      - samples
        - export-default-duplicated
          - errors.json
          - input.html
        - export-default-must-be-object
          - errors.json
          - input.html
        - import-root
          - errors.json
          - input.html
        - method-arrow-no-this
          - errors.json
          - input.html
        - method-arrow-this
          - errors.json
          - input.html
        - named-export
          - errors.json
          - input.html
        - oncreate-arrow-no-this
          - errors.json
          - input.html
        - oncreate-arrow-this
          - errors.json
          - input.html
        - ondestroy-arrow-no-this
          - errors.json
          - input.html
        - ondestroy-arrow-this
          - errors.json
          - input.html
        - properties-components-should-be-capitalised
          - input.html
          - warnings.json
        - properties-computed-must-be-an-object
          - errors.json
          - input.html
        - properties-computed-must-be-functions
          - errors.json
          - input.html
        - properties-computed-no-destructuring
          - errors.json
          - input.html
        - properties-computed-values-needs-arguments
          - errors.json
          - input.html
        - properties-data-must-be-function
          - errors.json
          - input.html
        - properties-duplicated
          - errors.json
          - input.html
        - properties-methods-getters-setters
          - errors.json
          - input.html
        - properties-unexpected
          - errors.json
          - input.html
        - properties-unexpected-b
          - errors.json
          - input.html
        - svg-child-component-declared-namespace
          - input.html
          - warnings.json
        - svg-child-component-undeclared-namespace
          - input.html
          - warnings.json

```

4. **Tool call: grep**
Input:
```json
{
  "pattern": "Self|componentName|name",
  "searchPath": "/running-swe-polybench1/sveltejs__svelte-464/src",
  "glob": [
    "*.js"
  ],
  "context": 3,
  "headLimit": 300,
  "outputMode": "matches",
  "toolPurpose": "- I need to search the compiler production source within the explicit isolated checkout for `` handling and component-name generation."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":34,"numLines":300,"pagination":{"offset":0,"limit":300,"returned":300,"total":487,"hasMore":true},"matches":[{"file":"server-side-rendering/register.js","line":5,"content":"function capitalise ( name ) {","contextBefore":[{"line":2,"content":"import * as path from 'path';"},{"line":3,"content":"import { compile } from '../index.js';"},{"line":4,"content":""}],"matches":["name"]},{"file":"server-side-rendering/register.js","line":6,"content":"return name[0].toUpperCase() + name.slice( 1 );","contextAfter":[{"line":7,"content":"}"},{"line":8,"content":""}],"matches":["name"]},{"file":"server-side-rendering/register.js","line":9,"content":"require.extensions[ '.html' ] = function ( module, filename ) {","contextBefore":[{"line":7,"content":"}"},{"line":8,"content":""}],"matches":["name"]},{"file":"server-side-rendering/register.js","line":10,"content":"const { code } = compile( fs.readFileSync( filename, 'utf-8' ), {","matches":["name"]},{"file":"server-side-rendering/register.js","line":11,"content":"filename,","matches":["name"]},{"file":"server-side-rendering/register.js","line":12,"content":"name: capitalise( path.basename( filename ).replace( /\\.html$/, '' ) ),","contextAfter":[{"line":13,"content":"generate: 'ssr'"},{"line":14,"content":"});"},{"line":15,"content":""}],"matches":["name"]},{"file":"server-side-rendering/register.js","line":16,"content":"return module._compile( code, filename );","contextBefore":[{"line":13,"content":"generate: 'ssr'"},{"line":14,"content":"});"},{"line":15,"content":""}],"contextAfter":[{"line":17,"content":"};"}],"matches":["name"]},{"file":"generators/Generator.js","line":7,"content":"import namespaces from '../utils/namespaces.js';","contextBefore":[{"line":4,"content":"import flattenReference from '../utils/flattenReference.js';"},{"line":5,"content":"import globalWhitelist from '../utils/globalWhitelist.js';"},{"line":6,"content":"import reservedNames from '../utils/reservedNames.js';"}],"contextAfter":[{"line":8,"content":"import { removeNode, removeObjectKey } from '../utils/removeNode.js';"},{"line":9,"content":"import getIntro from './shared/utils/getIntro.js';"},{"line":10,"content":"import getOutro from './shared/utils/getOutro.js';"}],"matches":["name"]},{"file":"generators/Generator.js","line":15,"content":"constructor ( parsed, source, name, options ) {","contextBefore":[{"line":12,"content":"import annotateWithScopes from './annotateWithScopes.js';"},{"line":13,"content":""},{"line":14,"content":"export default class Generator {"}],"contextAfter":[{"line":16,"content":"this.parsed = parsed;"},{"line":17,"content":"this.source = source;"}],"matches":["name"]},{"file":"generators/Generator.js","line":18,"content":"this.name = name;","contextBefore":[{"line":16,"content":"this.parsed = parsed;"},{"line":17,"content":"this.source = source;"}],"contextAfter":[{"line":19,"content":"this.options = options;"},{"line":20,"content":""},{"line":21,"content":"this.imports = [];"}],"matches":["name"]},{"file":"generators/Generator.js","line":54,"content":"alias ( name ) {","contextBefore":[{"line":51,"content":"});"},{"line":52,"content":"}"},{"line":53,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":55,"content":"if ( this._aliases.has( name ) ) {","matches":["name"]},{"file":"generators/Generator.js","line":56,"content":"return this._aliases.get( name );","contextAfter":[{"line":57,"content":"}"}],"matches":["name"]},{"file":"generators/Generator.js","line":58,"content":"const alias = this.getUniqueName( name );","contextBefore":[{"line":57,"content":"}"}],"matches":["name"]},{"file":"generators/Generator.js","line":59,"content":"this._aliases.set( name, alias );","contextAfter":[{"line":60,"content":"return alias;"},{"line":61,"content":"}"},{"line":62,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":91,"content":"const { name } = flattenReference( node );","contextBefore":[{"line":88,"content":"}"},{"line":89,"content":""},{"line":90,"content":"else if ( isReference( node, parent ) ) {"}],"matches":["name"]},{"file":"generators/Generator.js","line":92,"content":"if ( scope.has( name ) ) return;","contextAfter":[{"line":93,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":94,"content":"if ( parent && parent.type === 'CallExpression' && node === parent.callee && helpers.has( name ) ) {","contextBefore":[{"line":93,"content":""}],"contextAfter":[{"line":95,"content":"code.prependRight( node.start, `${self.alias( 'template' )}.helpers.` );"},{"line":96,"content":"}"},{"line":97,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":98,"content":"else if ( name === 'event' && isEventHandler ) {","contextBefore":[{"line":95,"content":"code.prependRight( node.start, `${self.alias( 'template' )}.helpers.` );"},{"line":96,"content":"}"},{"line":97,"content":""}],"contextAfter":[{"line":99,"content":"// noop"},{"line":100,"content":"}"},{"line":101,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":102,"content":"else if ( contexts.has( name ) ) {","contextBefore":[{"line":99,"content":"// noop"},{"line":100,"content":"}"},{"line":101,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":103,"content":"const contextName = contexts.get( name );","matches":["name"]},{"file":"generators/Generator.js","line":104,"content":"if ( contextName !== name ) {","matches":["name"]},{"file":"generators/Generator.js","line":105,"content":"// this is true for 'reserved' names like `root` and `component`","matches":["name"]},{"file":"generators/Generator.js","line":106,"content":"code.overwrite( node.start, node.start + name.length, contextName, true );","contextAfter":[{"line":107,"content":"}"},{"line":108,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":109,"content":"dependencies.push( ...contextDependencies.get( name ) );","contextBefore":[{"line":107,"content":"}"},{"line":108,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":110,"content":"if ( !~usedContexts.indexOf( name ) ) usedContexts.push( name );","contextAfter":[{"line":111,"content":"}"},{"line":112,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":113,"content":"else if ( indexes.has( name ) ) {","contextBefore":[{"line":111,"content":"}"},{"line":112,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":114,"content":"const context = indexes.get( name );","contextAfter":[{"line":115,"content":"if ( !~usedContexts.indexOf( context ) ) usedContexts.push( context );"},{"line":116,"content":"}"},{"line":117,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":122,"content":"code.appendLeft( node.start, `${name}: ` );","contextBefore":[{"line":119,"content":"// handle shorthand properties"},{"line":120,"content":"if ( parent && parent.type === 'Property' && parent.shorthand ) {"},{"line":121,"content":"if ( key === 'key' ) {"}],"contextAfter":[{"line":123,"content":"return;"},{"line":124,"content":"}"},{"line":125,"content":"}"}],"matches":["name"]},{"file":"generators/Generator.js","line":127,"content":"if ( globalWhitelist.has( name ) ) {","contextBefore":[{"line":124,"content":"}"},{"line":125,"content":"}"},{"line":126,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":128,"content":"code.prependRight( node.start, `( '${name}' in root ? root.` );","matches":["name"]},{"file":"generators/Generator.js","line":129,"content":"code.appendLeft( node.object ? node.object.end : node.end, ` : ${name} )` );","contextAfter":[{"line":130,"content":"} else {"},{"line":131,"content":"code.prependRight( node.start, `root.` );"},{"line":132,"content":"}"}],"matches":["name"]},{"file":"generators/Generator.js","line":134,"content":"dependencies.push( name );","contextBefore":[{"line":131,"content":"code.prependRight( node.start, `root.` );"},{"line":132,"content":"}"},{"line":133,"content":""}],"contextAfter":[{"line":135,"content":"if ( !~usedContexts.indexOf( 'root' ) ) usedContexts.push( 'root' );"},{"line":136,"content":"}"},{"line":137,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":148,"content":"dependencies.forEach( name => {","contextBefore":[{"line":145,"content":"}"},{"line":146,"content":"});"},{"line":147,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":149,"content":"this.expectedProperties.add( name );","contextAfter":[{"line":150,"content":"});"},{"line":151,"content":""},{"line":152,"content":"return {"}],"matches":["name"]},{"file":"generators/Generator.js","line":160,"content":"generate ( result, options, { name, format } ) {","contextBefore":[{"line":157,"content":"};"},{"line":158,"content":"}"},{"line":159,"content":""}],"contextAfter":[{"line":161,"content":"if ( this.imports.length ) {"},{"line":162,"content":"const statements = [];"},{"line":163,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":170,"content":"const defaultImport = declaration.specifiers.find( x => x.type === 'ImportDefaultSpecifier' || x.type === 'ImportSpecifier' && x.imported.name === 'default' );","contextBefore":[{"line":167,"content":"return;"},{"line":168,"content":"}"},{"line":169,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":171,"content":"const namespaceImport = declaration.specifiers.find( x => x.type === 'ImportNamespaceSpecifier' );","matches":["name"]},{"file":"generators/Generator.js","line":172,"content":"const namedImports = declaration.specifiers.filter( x => x.type === 'ImportSpecifier' && x.imported.name !== 'default' );","contextAfter":[{"line":173,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":174,"content":"const name = ( defaultImport || namespaceImport ) ? ( defaultImport || namespaceImport ).local.name : `__import${i}`;","contextBefore":[{"line":173,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":175,"content":"declaration.name = name; // hacky but makes life a bit easier later","contextAfter":[{"line":176,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":177,"content":"namedImports.forEach( specifier => {","contextBefore":[{"line":176,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":178,"content":"statements.push( `var ${specifier.local.name} = ${name}.${specifier.imported.name}` );","contextAfter":[{"line":179,"content":"});"},{"line":180,"content":""},{"line":181,"content":"if ( defaultImport ) {"}],"matches":["name"]},{"file":"generators/Generator.js","line":182,"content":"statements.push( `${name} = ( ${name} && ${name}.__esModule ) ? ${name}['default'] : ${name};` );","contextBefore":[{"line":179,"content":"});"},{"line":180,"content":""},{"line":181,"content":"if ( defaultImport ) {"}],"contextAfter":[{"line":183,"content":"}"},{"line":184,"content":"});"},{"line":185,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":205,"content":"const { filename } = options;","contextBefore":[{"line":202,"content":"const intro = getIntro( format, options, this.imports );"},{"line":203,"content":"if ( intro ) addString( intro );"},{"line":204,"content":""}],"contextAfter":[{"line":206,"content":""},{"line":207,"content":"// special case — the source file doesn't actually get used anywhere. we need"},{"line":208,"content":"// to add an empty file to populate map.sources and map.sourcesContent"}],"matches":["name"]},{"file":"generators/Generator.js","line":211,"content":"filename,","contextBefore":[{"line":208,"content":"// to add an empty file to populate map.sources and map.sourcesContent"},{"line":209,"content":"if ( !parts.length ) {"},{"line":210,"content":"compiled.addSource({"}],"contextAfter":[{"line":212,"content":"content: new MagicString( this.source ).remove( 0, this.source.length )"},{"line":213,"content":"});"},{"line":214,"content":"}"}],"matches":["name"]},{"file":"generators/Generator.js","line":225,"content":"filename,","contextBefore":[{"line":222,"content":"const snippet = this.code.snip( +match[1], +match[2] );"},{"line":223,"content":""},{"line":224,"content":"compiled.addSource({"}],"contextAfter":[{"line":226,"content":"content: snippet"},{"line":227,"content":"});"},{"line":228,"content":"});"}],"matches":["name"]},{"file":"generators/Generator.js","line":231,"content":"addString( '\\n\\n' + getOutro( format, name, options, this.imports ) );","contextBefore":[{"line":228,"content":"});"},{"line":229,"content":""},{"line":230,"content":"addString( finalChunk );"}],"contextAfter":[{"line":232,"content":""},{"line":233,"content":"return {"},{"line":234,"content":"code: compiled.toString(),"}],"matches":["name"]},{"file":"generators/Generator.js","line":235,"content":"map: compiled.generateMap({ includeContent: true, file: options.outputFilename }),","contextBefore":[{"line":232,"content":""},{"line":233,"content":"return {"},{"line":234,"content":"code: compiled.toString(),"}],"contextAfter":[{"line":236,"content":"css: this.css"},{"line":237,"content":"};"},{"line":238,"content":"}"}],"matches":["name"]},{"file":"generators/Generator.js","line":240,"content":"getUniqueName ( name ) {","contextBefore":[{"line":237,"content":"};"},{"line":238,"content":"}"},{"line":239,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":241,"content":"let alias = name;","matches":["name"]},{"file":"generators/Generator.js","line":242,"content":"for ( let i = 1; reservedNames.has( alias ) || this.importedNames.has( alias ) || this._usedNames.has( alias ); alias = `${name}_${i++}` );","contextAfter":[{"line":243,"content":"this._usedNames.add( alias );"},{"line":244,"content":"return alias;"},{"line":245,"content":"}"}],"matches":["name"]},{"file":"generators/Generator.js","line":249,"content":"return name => {","contextBefore":[{"line":246,"content":""},{"line":247,"content":"getUniqueNameMaker ( params ) {"},{"line":248,"content":"const localUsedNames = new Set( params );"}],"matches":["name"]},{"file":"generators/Generator.js","line":250,"content":"let alias = name;","matches":["name"]},{"file":"generators/Generator.js","line":251,"content":"for ( let i = 1; reservedNames.has( alias ) || this.importedNames.has( alias ) || this._usedNames.has( alias ) || localUsedNames.has( alias ); alias = `${name}_${i++}` );","contextAfter":[{"line":252,"content":"localUsedNames.add( alias );"},{"line":253,"content":"return alias;"},{"line":254,"content":"};"}],"matches":["name"]},{"file":"generators/Generator.js","line":265,"content":"let namespace = null;","contextBefore":[{"line":262,"content":"const computations = [];"},{"line":263,"content":"const templateProperties = {};"},{"line":264,"content":""}],"contextAfter":[{"line":266,"content":"let hasJs = !!js;"},{"line":267,"content":""},{"line":268,"content":"if ( js ) {"}],"matches":["name"]},{"file":"generators/Generator.js","line":280,"content":"this.importedNames.add( specifier.local.name );","contextBefore":[{"line":277,"content":"imports.push( node );"},{"line":278,"content":""},{"line":279,"content":"node.specifiers.forEach( specifier => {"}],"contextAfter":[{"line":281,"content":"});"},{"line":282,"content":"}"},{"line":283,"content":"}"}],"matches":["name"]},{"file":"generators/Generator.js","line":289,"content":"templateProperties[ prop.key.name ] = prop;","contextBefore":[{"line":286,"content":""},{"line":287,"content":"if ( defaultExport ) {"},{"line":288,"content":"defaultExport.declaration.properties.forEach( prop => {"}],"contextAfter":[{"line":290,"content":"});"},{"line":291,"content":"}"},{"line":292,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":296,"content":"this[ key ].add( prop.key.name );","contextBefore":[{"line":293,"content":"[ 'helpers', 'events', 'components' ].forEach( key => {"},{"line":294,"content":"if ( templateProperties[ key ] ) {"},{"line":295,"content":"templateProperties[ key ].value.properties.forEach( prop => {"}],"contextAfter":[{"line":297,"content":"});"},{"line":298,"content":"}"},{"line":299,"content":"});"}],"matches":["name"]},{"file":"generators/Generator.js","line":305,"content":"const key = prop.key.name;","contextBefore":[{"line":302,"content":"const dependencies = new Map();"},{"line":303,"content":""},{"line":304,"content":"templateProperties.computed.value.properties.forEach( prop => {"}],"contextAfter":[{"line":306,"content":"const value = prop.value;"},{"line":307,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":308,"content":"const deps = value.params.map( param => param.type === 'AssignmentPattern' ? param.left.name : param.name );","contextBefore":[{"line":306,"content":"const value = prop.value;"},{"line":307,"content":""}],"contextAfter":[{"line":309,"content":"dependencies.set( key, deps );"},{"line":310,"content":"});"},{"line":311,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":326,"content":"templateProperties.computed.value.properties.forEach( prop => visit( prop.key.name ) );","contextBefore":[{"line":323,"content":"computations.push({ key, deps });"},{"line":324,"content":"}"},{"line":325,"content":""}],"contextAfter":[{"line":327,"content":"}"},{"line":328,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":329,"content":"if ( templateProperties.namespace ) {","contextBefore":[{"line":327,"content":"}"},{"line":328,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":330,"content":"const ns = templateProperties.namespace.value.value;","matches":["name"]},{"file":"generators/Generator.js","line":331,"content":"namespace = namespaces[ ns ] || ns;","contextAfter":[{"line":332,"content":""}],"matches":["name"]},{"file":"generators/Generator.js","line":333,"content":"removeObjectKey( this.code, defaultExport.declaration, 'namespace' );","contextBefore":[{"line":332,"content":""}],"contextAfter":[{"line":334,"content":"}"},{"line":335,"content":""},{"line":336,"content":"if ( templateProperties.components ) {"}],"matches":["name"]},{"file":"generators/Generator.js","line":339,"content":"const key = property.key.name;","contextBefore":[{"line":336,"content":"if ( templateProperties.components ) {"},{"line":337,"content":"let hasNonImportedComponent = false;"},{"line":338,"content":"templateProperties.components.value.properties.forEach( property => {"}],"contextAfter":[{"line":340,"content":"const value = source.slice( property.value.start, property.value.end );"},{"line":341,"content":"if ( this.importedNames.has( value ) ) {"},{"line":342,"content":"this.importedComponents.set( key, value );"}],"matches":["name"]},{"file":"generators/Generator.js","line":423,"content":"namespace,","contextBefore":[{"line":420,"content":"return {"},{"line":421,"content":"computations,"},{"line":422,"content":"hasJs,"}],"contextAfter":[{"line":424,"content":"templateProperties"},{"line":425,"content":"};"},{"line":426,"content":"}"}],"matches":["name"]},{"file":"shared/dom.js","line":25,"content":"export function createElement ( name ) {","contextBefore":[{"line":22,"content":"}"},{"line":23,"content":"}"},{"line":24,"content":""}],"matches":["name"]},{"file":"shared/dom.js","line":26,"content":"return document.createElement( name );","contextAfter":[{"line":27,"content":"}"},{"line":28,"content":""}],"matches":["name"]},{"file":"shared/dom.js","line":29,"content":"export function createSvgElement ( name ) {","contextBefore":[{"line":27,"content":"}"},{"line":28,"content":""}],"matches":["name"]},{"file":"shared/dom.js","line":30,"content":"return document.createElementNS( 'http://www.w3.org/2000/svg', name );","contextAfter":[{"line":31,"content":"}"},{"line":32,"content":""},{"line":33,"content":"export function createText ( data ) {"}],"matches":["name"]},{"file":"validate/html/index.js","line":1,"content":"import * as namespaces from '../../utils/namespaces.js';","contextAfter":[{"line":2,"content":""}],"matches":["name"]},{"file":"validate/html/index.js","line":3,"content":"const svg = /^(?:altGlyph|altGlyphDef|altGlyphItem|animate|animateColor|animateMotion|animateTransform|circle|clipPath|color-profile|cursor|defs|desc|discard|ellipse|feBlend|feColorMatrix|feComponentTransfer|feComposite|feConvolveMatrix|feDiffuseLighting|feDisplacementMap|feDistantLight|feDropShadow|feFlood|feFuncA|feFuncB|feFuncG|feFuncR|feGaussianBlur|feImage|feMerge|feMergeNode|feMorphology|feOffset|fePointLight|feSpecularLighting|feSpotLight|feTile|feTurbulence|filter|font|font-face|font-fac...[truncated]","contextBefore":[{"line":2,"content":""}],"contextAfter":[{"line":4,"content":""},{"line":5,"content":"export default function validateHtml ( validator, html ) {"},{"line":6,"content":"let elementDepth = 0;"}],"matches":["name"]},{"file":"validate/html/index.js","line":10,"content":"if ( elementDepth === 0 && validator.namespace !== namespaces.svg && svg.test( node.name ) ) {","contextBefore":[{"line":7,"content":""},{"line":8,"content":"function visit ( node ) {"},{"line":9,"content":"if ( node.type === 'Element' ) {"}],"matches":["name"]},{"file":"validate/html/index.js","line":11,"content":"validator.warn( ` is an SVG element – did you forget to add { namespace: 'svg' } ?`, node.start );","contextAfter":[{"line":12,"content":"}"},{"line":13,"content":""},{"line":14,"content":"elementDepth += 1;"}],"matches":["name","mesp"]},{"file":"utils/namespaces.js","line":5,"content":"export const xml    = 'http://www.w3.org/XML/1998/namespace';","contextBefore":[{"line":2,"content":"export const mathml = 'http://www.w3.org/1998/Math/MathML';"},{"line":3,"content":"export const svg    = 'http://www.w3.org/2000/svg';"},{"line":4,"content":"export const xlink  = 'http://www.w3.org/1999/xlink';"}],"contextAfter":[{"line":6,"content":"export const xmlns  = 'http://www.w3.org/2000/xmlns';"},{"line":7,"content":""},{"line":8,"content":"export default { html, mathml, svg, xlink, xml, xmlns };"}],"matches":["name"]},{"file":"index.js","line":12,"content":"// a filename is necessary for sourcemap generation","contextBefore":[{"line":9,"content":"return assign( {"},{"line":10,"content":"generate: 'dom',"},{"line":11,"content":""}],"matches":["name"]},{"file":"index.js","line":13,"content":"filename: 'SvelteComponent.html',","contextAfter":[{"line":14,"content":""},{"line":15,"content":"onwarn: warning => {"},{"line":16,"content":"if ( warning.loc ) {"}],"matches":["name"]},{"file":"parse/state/mustache.js","line":164,"content":"if ( !block.context ) parser.error( `Expected name` );","contextBefore":[{"line":161,"content":"parser.requireWhitespace();"},{"line":162,"content":""},{"line":163,"content":"block.context = parser.read( validIdentifier ); // TODO check it's not a keyword"}],"contextAfter":[{"line":165,"content":""},{"line":166,"content":"parser.allowWhitespace();"},{"line":167,"content":""}],"matches":["name"]},{"file":"parse/state/mustache.js","line":171,"content":"if ( !block.index ) parser.error( `Expected name` );","contextBefore":[{"line":168,"content":"if ( parser.eat( ',' ) ) {"},{"line":169,"content":"parser.allowWhitespace();"},{"line":170,"content":"block.index = parser.read( validIdentifier );"}],"contextAfter":[{"line":172,"content":"parser.allowWhitespace();"},{"line":173,"content":"}"},{"line":174,"content":""}],"matches":["name"]},{"file":"parse/state/mustache.js","line":177,"content":"if ( !block.key ) parser.error( `Expected name` );","contextBefore":[{"line":174,"content":""},{"line":175,"content":"if ( parser.eat( '@' ) ) {"},{"line":176,"content":"block.key = parser.read( validIdentifier );"}],"contextAfter":[{"line":178,"content":"parser.allowWhitespace();"},{"line":179,"content":"}"},{"line":180,"content":"}"}],"matches":["name"]},{"file":"utils/flattenReference.js","line":7,"content":"parts.unshift( node.property.name );","contextBefore":[{"line":4,"content":""},{"line":5,"content":"while ( node.type === 'MemberExpression' ) {"},{"line":6,"content":"if ( node.computed ) return null;"}],"contextAfter":[{"line":8,"content":""},{"line":9,"content":"node = node.object;"},{"line":10,"content":"}"}],"matches":["name"]},{"file":"utils/flattenReference.js","line":13,"content":"const name = node.type === 'Identifier' ? node.name : node.type === 'ThisExpression' ? 'this' : null;","contextBefore":[{"line":10,"content":"}"},{"line":11,"content":""},{"line":12,"content":"const propStart = node.end;"}],"contextAfter":[{"line":14,"content":""}],"matches":["name"]},{"file":"utils/flattenReference.js","line":15,"content":"if ( !name ) return null;","contextBefore":[{"line":14,"content":""}],"contextAfter":[{"line":16,"content":""}],"matches":["name"]},{"file":"utils/flattenReference.js","line":17,"content":"parts.unshift( name );","contextBefore":[{"line":16,"content":""}],"matches":["name"]},{"file":"utils/flattenReference.js","line":18,"content":"return { name, parts, keypath: `${name}[✂${propStart}-${propEnd}✂]` };","contextAfter":[{"line":19,"content":"}"}],"matches":["name"]},{"file":"shared/methods.js","line":36,"content":"var message = \"The first argument to component.observe(...) must be the name of a top-level property\";","contextBefore":[{"line":33,"content":"export function observeDev ( key, callback, options ) {"},{"line":34,"content":"var c = ( key = '' + key ).search( /[^\\w]/ );"},{"line":35,"content":"if ( c > -1 ) {"}],"contextAfter":[{"line":37,"content":"if ( c > 0 ) message += \", i.e. '\" + key.slice( 0, c ) + \"' rather than '\" + key + \"'\";"},{"line":38,"content":""},{"line":39,"content":"throw new Error( message );"}],"matches":["name"]},{"file":"utils/isVoidElementName.js","line":3,"content":"export default function isVoidElementName ( name ) {","contextBefore":[{"line":1,"content":"const voidElementNames = /^(?:area|base|br|col|command|embed|hr|img|input|keygen|link|meta|param|source|track|wbr)$/;"},{"line":2,"content":""}],"matches":["name"]},{"file":"utils/isVoidElementName.js","line":4,"content":"return voidElementNames.test( name ) || name.toLowerCase() === '!doctype';","contextAfter":[{"line":5,"content":"}"}],"matches":["name"]},{"file":"utils/removeNode.js","line":51,"content":"if ( property.key.type === 'Identifier' && property.key.name === key ) {","contextBefore":[{"line":48,"content":"let i = node.properties.length;"},{"line":49,"content":"while ( i-- ) {"},{"line":50,"content":"const property = node.properties[i];"}],"contextAfter":[{"line":52,"content":"removeNode( code, node, property );"},{"line":53,"content":"}"},{"line":54,"content":"}"}],"matches":["name"]},{"file":"validate/index.js","line":6,"content":"export default function validate ( parsed, source, { onerror, onwarn, name, filename } ) {","contextBefore":[{"line":3,"content":"import { getLocator } from 'locate-character';"},{"line":4,"content":"import getCodeFrame from '../utils/getCodeFrame.js';"},{"line":5,"content":""}],"contextAfter":[{"line":7,"content":"const locator = getLocator( source );"},{"line":8,"content":""},{"line":9,"content":"const validator = {"}],"matches":["name"]},{"file":"validate/index.js","line":17,"content":"error.filename = filename;","contextBefore":[{"line":14,"content":"error.frame = getCodeFrame( source, line, column );"},{"line":15,"content":"error.loc = { line: line + 1, column };"},{"line":16,"content":"error.pos = pos;"}],"contextAfter":[{"line":18,"content":""},{"line":19,"content":"error.toString = () => `${error.message} (${error.loc.line}:${error.loc.column})\\n${error.frame}`;"},{"line":20,"content":""}],"matches":["name"]},{"file":"validate/index.js","line":34,"content":"filename,","contextBefore":[{"line":31,"content":"frame,"},{"line":32,"content":"loc: { line: line + 1, column },"},{"line":33,"content":"pos,"}],"contextAfter":[{"line":35,"content":"toString: () => `${message} (${line + 1}:${column})\\n${frame}`"},{"line":36,"content":"});"},{"line":37,"content":"},"}],"matches":["name"]},{"file":"validate/index.js","line":39,"content":"namespace: null","contextBefore":[{"line":36,"content":"});"},{"line":37,"content":"},"},{"line":38,"content":""}],"contextAfter":[{"line":40,"content":"};"},{"line":41,"content":""}],"matches":["name"]},{"file":"validate/index.js","line":42,"content":"if ( name && !/^[a-zA-Z_$][a-zA-Z_$0-9]*$/.test( name ) ) {","contextBefore":[{"line":40,"content":"};"},{"line":41,"content":""}],"matches":["name"]},{"file":"validate/index.js","line":43,"content":"const error = new Error( `options.name must be a valid identifier` );","contextAfter":[{"line":44,"content":"onerror( error );"},{"line":45,"content":"}"},{"line":46,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":12,"content":"const SELF = ':Self';","contextBefore":[{"line":9,"content":"const validTagName = /^\\!?[a-zA-Z]{1,}:?[a-zA-Z0-9\\-]*/;"},{"line":10,"content":"const invalidUnquotedAttributeCharacters = /[\\s\"'=\\/`]/;"},{"line":11,"content":""}],"contextAfter":[{"line":13,"content":""},{"line":14,"content":"const metaTags = {"},{"line":15,"content":"':Window': true"}],"matches":["Self"]},{"file":"parse/state/tag.js","line":85,"content":"const name = readTagName( parser );","contextBefore":[{"line":82,"content":""},{"line":83,"content":"const isClosingTag = parser.eat( '/' );"},{"line":84,"content":""}],"contextAfter":[{"line":86,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":87,"content":"if ( name in metaTags ) {","contextBefore":[{"line":86,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":88,"content":"if ( name in parser.metaTags ) {","contextAfter":[{"line":89,"content":"if ( isClosingTag && parser.current().children.length ) {"}],"matches":["name"]},{"file":"parse/state/tag.js","line":90,"content":"parser.error( ` cannot have children`, parser.current().children[0].start );","contextBefore":[{"line":89,"content":"if ( isClosingTag && parser.current().children.length ) {"}],"contextAfter":[{"line":91,"content":"}"},{"line":92,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":93,"content":"parser.error( `A component can only have one  tag`, start );","contextBefore":[{"line":91,"content":"}"},{"line":92,"content":""}],"contextAfter":[{"line":94,"content":"}"},{"line":95,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":96,"content":"parser.metaTags[ name ] = true;","contextBefore":[{"line":94,"content":"}"},{"line":95,"content":""}],"contextAfter":[{"line":97,"content":""},{"line":98,"content":"if ( parser.stack.length > 1 ) {"}],"matches":["name"]},{"file":"parse/state/tag.js","line":99,"content":"parser.error( ` tags cannot be inside elements or blocks`, start );","contextBefore":[{"line":97,"content":""},{"line":98,"content":"if ( parser.stack.length > 1 ) {"}],"contextAfter":[{"line":100,"content":"}"},{"line":101,"content":"}"},{"line":102,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":106,"content":"if ( isVoidElementName( name ) ) {","contextBefore":[{"line":103,"content":"parser.allowWhitespace();"},{"line":104,"content":""},{"line":105,"content":"if ( isClosingTag ) {"}],"matches":["name"]},{"file":"parse/state/tag.js","line":107,"content":"parser.error( ` is a void element and cannot have children, or a closing tag`, start );","contextAfter":[{"line":108,"content":"}"},{"line":109,"content":""},{"line":110,"content":"if ( !parser.eat( '>' ) ) parser.error( `Expected '>'` );"}],"matches":["name"]},{"file":"parse/state/tag.js","line":113,"content":"while ( parent.name !== name ) {","contextBefore":[{"line":110,"content":"if ( !parser.eat( '>' ) ) parser.error( `Expected '>'` );"},{"line":111,"content":""},{"line":112,"content":"// close any elements that don't have their own closing tags, e.g. "}],"matches":["name"]},{"file":"parse/state/tag.js","line":114,"content":"if ( parent.type !== 'Element' ) parser.error( ` attempted to close an element that was not open`, start );","contextAfter":[{"line":115,"content":""},{"line":116,"content":"parent.end = start;"},{"line":117,"content":"parser.stack.pop();"}],"matches":["name"]},{"file":"parse/state/tag.js","line":129,"content":"} else if ( disallowedContents.has( parent.name ) ) {","contextBefore":[{"line":126,"content":"parser.stack.pop();"},{"line":127,"content":""},{"line":128,"content":"return null;"}],"contextAfter":[{"line":130,"content":"// can this be a child of the parent element, or does it implicitly"},{"line":131,"content":"// close it, like `onetwo`?"}],"matches":["name"]},{"file":"parse/state/tag.js","line":132,"content":"if ( disallowedContents.get( parent.name ).has( name ) ) {","contextBefore":[{"line":130,"content":"// can this be a child of the parent element, or does it implicitly"},{"line":131,"content":"// close it, like `onetwo`?"}],"contextAfter":[{"line":133,"content":"stripWhitespace( parent );"},{"line":134,"content":""},{"line":135,"content":"parent.end = start;"}],"matches":["name"]},{"file":"parse/state/tag.js","line":152,"content":"if ( specials.has( name ) && parser.stack.length === 1 ) {","contextBefore":[{"line":149,"content":"parser.allowWhitespace();"},{"line":150,"content":""},{"line":151,"content":"// special cases – top-level  and "}],"matches":["name"]},{"file":"parse/state/tag.js","line":153,"content":"const special = specials.get( name );","contextAfter":[{"line":154,"content":""},{"line":155,"content":"if ( parser[ special.property ] ) {"},{"line":156,"content":"parser.index = start;"}],"matches":["name"]},{"file":"parse/state/tag.js","line":157,"content":"parser.error( `You can only have one top-level  tag per component` );","contextBefore":[{"line":154,"content":""},{"line":155,"content":"if ( parser[ special.property ] ) {"},{"line":156,"content":"parser.index = start;"}],"contextAfter":[{"line":158,"content":"}"},{"line":159,"content":""},{"line":160,"content":"parser.eat( '>', true );"}],"matches":["name"]},{"file":"parse/state/tag.js","line":169,"content":"name,","contextBefore":[{"line":166,"content":"start,"},{"line":167,"content":"end: null, // filled in later"},{"line":168,"content":"type: 'Element',"}],"contextAfter":[{"line":170,"content":"attributes,"},{"line":171,"content":"children: []"},{"line":172,"content":"};"}],"matches":["name"]},{"file":"parse/state/tag.js","line":176,"content":"const selfClosing = parser.eat( '/' ) || isVoidElementName( name );","contextBefore":[{"line":173,"content":""},{"line":174,"content":"parser.current().children.push( element );"},{"line":175,"content":""}],"contextAfter":[{"line":177,"content":""},{"line":178,"content":"parser.eat( '>', true );"},{"line":179,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":214,"content":"const name = parser.readUntil( /(\\s|\\/|>)/ );","contextBefore":[{"line":211,"content":"return SELF;"},{"line":212,"content":"}"},{"line":213,"content":""}],"contextAfter":[{"line":215,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":216,"content":"if ( name in metaTags ) return name;","contextBefore":[{"line":215,"content":""}],"contextAfter":[{"line":217,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":218,"content":"if ( !validTagName.test( name ) ) {","contextBefore":[{"line":217,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":219,"content":"parser.error( `Expected valid tag name`, start );","contextAfter":[{"line":220,"content":"}"},{"line":221,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":222,"content":"return name;","contextBefore":[{"line":220,"content":"}"},{"line":221,"content":""}],"contextAfter":[{"line":223,"content":"}"},{"line":224,"content":""},{"line":225,"content":"function readAttribute ( parser, uniqueNames ) {"}],"matches":["name"]},{"file":"parse/state/tag.js","line":228,"content":"let name = parser.readUntil( /(\\s|=|\\/|>)/ );","contextBefore":[{"line":225,"content":"function readAttribute ( parser, uniqueNames ) {"},{"line":226,"content":"const start = parser.index;"},{"line":227,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":229,"content":"if ( !name ) return null;","matches":["name"]},{"file":"parse/state/tag.js","line":230,"content":"if ( uniqueNames.has( name ) ) {","contextAfter":[{"line":231,"content":"parser.error( 'Attributes need to be unique', start );"},{"line":232,"content":"}"},{"line":233,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":234,"content":"uniqueNames.add( name );","contextBefore":[{"line":231,"content":"parser.error( 'Attributes need to be unique', start );"},{"line":232,"content":"}"},{"line":233,"content":""}],"contextAfter":[{"line":235,"content":""},{"line":236,"content":"parser.allowWhitespace();"},{"line":237,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":238,"content":"if ( /^on:/.test( name ) ) {","contextBefore":[{"line":235,"content":""},{"line":236,"content":"parser.allowWhitespace();"},{"line":237,"content":""}],"contextAfter":[{"line":239,"content":"parser.eat( '=', true );"}],"matches":["name"]},{"file":"parse/state/tag.js","line":240,"content":"return readEventHandlerDirective( parser, start, name.slice( 3 ) );","contextBefore":[{"line":239,"content":"parser.eat( '=', true );"}],"contextAfter":[{"line":241,"content":"}"},{"line":242,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":243,"content":"if ( /^bind:/.test( name ) ) {","contextBefore":[{"line":241,"content":"}"},{"line":242,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":244,"content":"return readBindingDirective( parser, start, name.slice( 5 ) );","contextAfter":[{"line":245,"content":"}"},{"line":246,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":247,"content":"if ( /^ref:/.test( name ) ) {","contextBefore":[{"line":245,"content":"}"},{"line":246,"content":""}],"contextAfter":[{"line":248,"content":"return {"},{"line":249,"content":"start,"},{"line":250,"content":"end: parser.index,"}],"matches":["name"]},{"file":"parse/state/tag.js","line":252,"content":"name: name.slice( 4 )","contextBefore":[{"line":249,"content":"start,"},{"line":250,"content":"end: parser.index,"},{"line":251,"content":"type: 'Ref',"}],"contextAfter":[{"line":253,"content":"};"},{"line":254,"content":"}"},{"line":255,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":259,"content":"if ( /^:\\w+$/.test( name ) ) {","contextBefore":[{"line":256,"content":"let value;"},{"line":257,"content":""},{"line":258,"content":"// :foo is shorthand for foo='{{foo}}'"}],"matches":["name"]},{"file":"parse/state/tag.js","line":260,"content":"name = name.slice( 1 );","matches":["name"]},{"file":"parse/state/tag.js","line":261,"content":"value = getShorthandValue( start + 1, name );","contextAfter":[{"line":262,"content":"} else {"},{"line":263,"content":"value = parser.eat( '=' ) ? readAttributeValue( parser ) : true;"},{"line":264,"content":"}"}],"matches":["name"]},{"file":"parse/state/tag.js","line":270,"content":"name,","contextBefore":[{"line":267,"content":"start,"},{"line":268,"content":"end: parser.index,"},{"line":269,"content":"type: 'Attribute',"}],"contextAfter":[{"line":271,"content":"value"},{"line":272,"content":"};"},{"line":273,"content":"}"}],"matches":["name"]},{"file":"parse/state/tag.js","line":345,"content":"function getShorthandValue ( start, name ) {","contextBefore":[{"line":342,"content":"parser.error( `Unexpected end of input` );"},{"line":343,"content":"}"},{"line":344,"content":""}],"matches":["name"]},{"file":"parse/state/tag.js","line":346,"content":"const end = start + name.length;","contextAfter":[{"line":347,"content":""},{"line":348,"content":"return [{"},{"line":349,"content":"type: 'AttributeShorthand',"}],"matches":["name"]},{"file":"parse/state/tag.js","line":356,"content":"name","contextBefore":[{"line":353,"content":"type: 'Identifier',"},{"line":354,"content":"start,"},{"line":355,"content":"end,"}],"contextAfter":[{"line":357,"content":"}"},{"line":358,"content":"}];"},{"line":359,"content":"}"}],"matches":["name"]},{"file":"generators/dom/Block.js","line":5,"content":"constructor ({ generator, name, key, expression, context, contextDependencies, contexts, indexes, params, indexNames, listNames }) {","contextBefore":[{"line":2,"content":"import deindent from '../../utils/deindent.js';"},{"line":3,"content":""},{"line":4,"content":"export default class Block {"}],"contextAfter":[{"line":6,"content":"this.generator = generator;"}],"matches":["name"]},{"file":"generators/dom/Block.js","line":7,"content":"this.name = name;","contextBefore":[{"line":6,"content":"this.generator = generator;"}],"contextAfter":[{"line":8,"content":"this.key = key;"},{"line":9,"content":"this.expression = expression;"},{"line":10,"content":"this.context = context;"}],"matches":["name"]},{"file":"generators/dom/Block.js","line":31,"content":"// unique names","contextBefore":[{"line":28,"content":""},{"line":29,"content":"this.getUniqueName = generator.getUniqueNameMaker( params );"},{"line":30,"content":""}],"contextAfter":[{"line":32,"content":"this.component = this.getUniqueName( 'component' );"},{"line":33,"content":"}"},{"line":34,"content":""}],"matches":["name"]},{"file":"generators/dom/Block.js","line":35,"content":"addElement ( name, renderStatement, parentNode, needsIdentifier = false ) {","contextBefore":[{"line":32,"content":"this.component = this.getUniqueName( 'component' );"},{"line":33,"content":"}"},{"line":34,"content":""}],"contextAfter":[{"line":36,"content":"const isToplevel = !parentNode;"},{"line":37,"content":"if ( needsIdentifier || isToplevel ) {"},{"line":38,"content":"this.builders.create.addLine("}],"matches":["name"]},{"file":"generators/dom/Block.js","line":39,"content":"`var ${name} = ${renderStatement};`","contextBefore":[{"line":36,"content":"const isToplevel = !parentNode;"},{"line":37,"content":"if ( needsIdentifier || isToplevel ) {"},{"line":38,"content":"this.builders.create.addLine("}],"contextAfter":[{"line":40,"content":");"},{"line":41,"content":""}],"matches":["name"]},{"file":"generators/dom/Block.js","line":42,"content":"this.mount( name, parentNode );","contextBefore":[{"line":40,"content":");"},{"line":41,"content":""}],"contextAfter":[{"line":43,"content":"} else {"},{"line":44,"content":"this.builders.create.addLine( `${this.generator.helper( 'appendNode' )}( ${renderStatement}, ${parentNode} );` );"},{"line":45,"content":"}"}],"matches":["name"]},{"file":"generators/dom/Block.js","line":48,"content":"this.builders.detach.addLine( `${this.generator.helper( 'detachNode' )}( ${name} );` );","contextBefore":[{"line":45,"content":"}"},{"line":46,"content":""},{"line":47,"content":"if ( isToplevel ) {"}],"contextAfter":[{"line":49,"content":"}"},{"line":50,"content":"}"},{"line":51,"content":""}],"matches":["name"]},{"file":"generators/dom/Block.js","line":60,"content":"createAnchor ( name, parentNode ) {","contextBefore":[{"line":57,"content":"return this.generator.contextualise( this, expression, context, isEventHandler );"},{"line":58,"content":"}"},{"line":59,"content":""}],"contextAfter":[{"line":61,"content":"const renderStatement = `${this.generator.helper( 'createComment' )}()`;"}],"matches":["name"]},{"file":"generators/dom/Block.js","line":62,"content":"this.addElement( name, renderStatement, parentNode, true );","contextBefore":[{"line":61,"content":"const renderStatement = `${this.generator.helper( 'createComment' )}()`;"}],"contextAfter":[{"line":63,"content":"}"},{"line":64,"content":""}],"matches":["name"]},{"file":"generators/dom/Block.js","line":65,"content":"mount ( name, parentNode ) {","contextBefore":[{"line":63,"content":"}"},{"line":64,"content":""}],"contextAfter":[{"line":66,"content":"if ( parentNode ) {"}],"matches":["name"]},{"file":"generators/dom/Block.js","line":67,"content":"this.builders.create.addLine( `${this.generator.helper( 'appendNode' )}( ${name}, ${parentNode} );` );","contextBefore":[{"line":66,"content":"if ( parentNode ) {"}],"contextAfter":[{"line":68,"content":"} else {"}],"matches":["name"]},{"file":"generators/dom/Block.js","line":69,"content":"this.builders.mount.addLine( `${this.generator.helper( 'insertNode' )}( ${name}, target, anchor );` );","contextBefore":[{"line":68,"content":"} else {"}],"contextAfter":[{"line":70,"content":"}"},{"line":71,"content":"}"},{"line":72,"content":""}],"matches":["name"]},{"file":"generators/dom/Block.js","line":130,"content":"function ${this.name} ( ${this.params.join( ', ' )}, ${this.component}${this.key ? `, ${localKey}` : ''} ) {","contextBefore":[{"line":127,"content":"}"},{"line":128,"content":""},{"line":129,"content":"return deindent`"}],"contextAfter":[{"line":131,"content":"${this.builders.create}"},{"line":132,"content":""},{"line":133,"content":"return {"}],"matches":["name"]},{"file":"generators/server-side-rendering/Block.js","line":9,"content":"addBinding ( binding, name ) {","contextBefore":[{"line":6,"content":"Object.assign( this, options );"},{"line":7,"content":"}"},{"line":8,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/Block.js","line":10,"content":"const conditions = [ `!( '${binding.name}' in root )`].concat( // TODO handle contextual bindings...","contextAfter":[{"line":11,"content":"this.conditions.map( c => `(${c})` )"},{"line":12,"content":");"},{"line":13,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/Block.js","line":18,"content":"tmp = ${name}.data();","contextBefore":[{"line":15,"content":""},{"line":16,"content":"this.generator.bindings.push( deindent`"},{"line":17,"content":"if ( ${conditions.join( '&&' )} ) {"}],"contextAfter":[{"line":19,"content":"if ( '${keypath}' in tmp ) {"}],"matches":["name"]},{"file":"generators/server-side-rendering/Block.js","line":20,"content":"root.${binding.name} = tmp.${keypath};","contextBefore":[{"line":19,"content":"if ( '${keypath}' in tmp ) {"}],"contextAfter":[{"line":21,"content":"settled = false;"},{"line":22,"content":"}"},{"line":23,"content":"}"}],"matches":["name"]},{"file":"generators/shared/processCss.js","line":12,"content":"if ( node.type === 'Atrule' && node.name.toLowerCase() === 'keyframes' ) {","contextBefore":[{"line":9,"content":"const keyframes = new Map();"},{"line":10,"content":""},{"line":11,"content":"function walkKeyframes ( node ) {"}],"contextAfter":[{"line":13,"content":"node.expression.children.forEach( expression => {"},{"line":14,"content":"if ( expression.type === 'Identifier' ) {"}],"matches":["name"]},{"file":"generators/shared/processCss.js","line":15,"content":"const newName = `svelte-${parsed.hash}-${expression.name}`;","contextBefore":[{"line":13,"content":"node.expression.children.forEach( expression => {"},{"line":14,"content":"if ( expression.type === 'Identifier' ) {"}],"contextAfter":[{"line":16,"content":"code.overwrite( expression.start, expression.end, newName );"}],"matches":["name"]},{"file":"generators/shared/processCss.js","line":17,"content":"keyframes.set( expression.name, newName );","contextBefore":[{"line":16,"content":"code.overwrite( expression.start, expression.end, newName );"}],"contextAfter":[{"line":18,"content":"}"},{"line":19,"content":"});"},{"line":20,"content":"} else if ( node.children ) {"}],"matches":["name"]},{"file":"generators/shared/processCss.js","line":56,"content":"if ( property === 'animation' || property === 'animation-name' ) {","contextBefore":[{"line":53,"content":"rule.block.children.forEach( block => {"},{"line":54,"content":"if ( block.type === 'Declaration' ) {"},{"line":55,"content":"const property = block.property.toLowerCase();"}],"contextAfter":[{"line":57,"content":"block.value.children.forEach( block => {"},{"line":58,"content":"if ( block.type === 'Identifier' ) {"}],"matches":["name"]},{"file":"generators/shared/processCss.js","line":59,"content":"const name = block.name;","contextBefore":[{"line":57,"content":"block.value.children.forEach( block => {"},{"line":58,"content":"if ( block.type === 'Identifier' ) {"}],"matches":["name"]},{"file":"generators/shared/processCss.js","line":60,"content":"if ( keyframes.has( name ) ) {","matches":["name"]},{"file":"generators/shared/processCss.js","line":61,"content":"code.overwrite( block.start, block.end, keyframes.get( name ) );","contextAfter":[{"line":62,"content":"}"},{"line":63,"content":"}"},{"line":64,"content":"});"}],"matches":["name"]},{"file":"generators/shared/processCss.js","line":73,"content":"} else if ( node.type === 'Atrule' && node.name.toLowerCase() === 'keyframes' ) {","contextBefore":[{"line":70,"content":"function walk ( node ) {"},{"line":71,"content":"if ( node.type === 'Rule' ) {"},{"line":72,"content":"transform( node );"}],"contextAfter":[{"line":74,"content":"// these have already been processed"},{"line":75,"content":"} else if ( node.children ) {"},{"line":76,"content":"node.children.forEach( walk );"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":10,"content":"scope.declarations.add( node.id.name );","contextBefore":[{"line":7,"content":"enter ( node ) {"},{"line":8,"content":"if ( /Function/.test( node.type ) ) {"},{"line":9,"content":"if ( node.type === 'FunctionDeclaration' ) {"}],"contextAfter":[{"line":11,"content":"} else {"},{"line":12,"content":"node._scope = scope = new Scope( scope, false );"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":13,"content":"if ( node.id ) scope.declarations.add( node.id.name );","contextBefore":[{"line":11,"content":"} else {"},{"line":12,"content":"node._scope = scope = new Scope( scope, false );"}],"contextAfter":[{"line":14,"content":"}"},{"line":15,"content":""},{"line":16,"content":"node.params.forEach( param => {"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":17,"content":"extractNames( param ).forEach( name => {","contextBefore":[{"line":14,"content":"}"},{"line":15,"content":""},{"line":16,"content":"node.params.forEach( param => {"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":18,"content":"scope.declarations.add( name );","contextAfter":[{"line":19,"content":"});"},{"line":20,"content":"});"},{"line":21,"content":"}"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":58,"content":"extractNames( declarator.id ).forEach( name => {","contextBefore":[{"line":55,"content":"this.parent.addDeclaration( node );"},{"line":56,"content":"} else if ( node.type === 'VariableDeclaration' ) {"},{"line":57,"content":"node.declarations.forEach( declarator => {"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":59,"content":"this.declarations.add( name );","contextAfter":[{"line":60,"content":"});"},{"line":61,"content":"});"},{"line":62,"content":"} else {"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":63,"content":"this.declarations.add( node.id.name );","contextBefore":[{"line":60,"content":"});"},{"line":61,"content":"});"},{"line":62,"content":"} else {"}],"contextAfter":[{"line":64,"content":"}"},{"line":65,"content":"}"},{"line":66,"content":""}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":67,"content":"has ( name ) {","contextBefore":[{"line":64,"content":"}"},{"line":65,"content":"}"},{"line":66,"content":""}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":68,"content":"return this.declarations.has( name ) || this.parent && this.parent.has( name );","contextAfter":[{"line":69,"content":"}"},{"line":70,"content":"}"},{"line":71,"content":""}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":73,"content":"const names = [];","contextBefore":[{"line":70,"content":"}"},{"line":71,"content":""},{"line":72,"content":"function extractNames ( param ) {"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":74,"content":"extractors[ param.type ]( names, param );","matches":["name"]},{"file":"generators/annotateWithScopes.js","line":75,"content":"return names;","contextAfter":[{"line":76,"content":"}"},{"line":77,"content":""},{"line":78,"content":"const extractors = {"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":79,"content":"Identifier ( names, param ) {","contextBefore":[{"line":76,"content":"}"},{"line":77,"content":""},{"line":78,"content":"const extractors = {"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":80,"content":"names.push( param.name );","contextAfter":[{"line":81,"content":"},"},{"line":82,"content":""}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":83,"content":"ObjectPattern ( names, param ) {","contextBefore":[{"line":81,"content":"},"},{"line":82,"content":""}],"contextAfter":[{"line":84,"content":"param.properties.forEach( prop => {"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":85,"content":"extractors[ prop.value.type ]( names, prop.value );","contextBefore":[{"line":84,"content":"param.properties.forEach( prop => {"}],"contextAfter":[{"line":86,"content":"});"},{"line":87,"content":"},"},{"line":88,"content":""}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":89,"content":"ArrayPattern ( names, param ) {","contextBefore":[{"line":86,"content":"});"},{"line":87,"content":"},"},{"line":88,"content":""}],"contextAfter":[{"line":90,"content":"param.elements.forEach( element => {"}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":91,"content":"if ( element ) extractors[ element.type ]( names, element );","contextBefore":[{"line":90,"content":"param.elements.forEach( element => {"}],"contextAfter":[{"line":92,"content":"});"},{"line":93,"content":"},"},{"line":94,"content":""}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":95,"content":"RestElement ( names, param ) {","contextBefore":[{"line":92,"content":"});"},{"line":93,"content":"},"},{"line":94,"content":""}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":96,"content":"extractors[ param.argument.type ]( names, param.argument );","contextAfter":[{"line":97,"content":"},"},{"line":98,"content":""}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":99,"content":"AssignmentPattern ( names, param ) {","contextBefore":[{"line":97,"content":"},"},{"line":98,"content":""}],"matches":["name"]},{"file":"generators/annotateWithScopes.js","line":100,"content":"extractors[ param.left.type ]( names, param.left );","contextAfter":[{"line":101,"content":"}"},{"line":102,"content":"};"}],"matches":["name"]},{"file":"generators/dom/index.js","line":9,"content":"constructor ( parsed, source, name, options ) {","contextBefore":[{"line":6,"content":"import * as shared from '../../shared/index.js';"},{"line":7,"content":""},{"line":8,"content":"class DomGenerator extends Generator {"}],"matches":["name"]},{"file":"generators/dom/index.js","line":10,"content":"super( parsed, source, name, options );","contextAfter":[{"line":11,"content":"this.blocks = [];"},{"line":12,"content":"this.uses = new Set();"},{"line":13,"content":""}],"matches":["name"]},{"file":"generators/dom/index.js","line":24,"content":"helper ( name ) {","contextBefore":[{"line":21,"content":"this.blocks.push( block );"},{"line":22,"content":"}"},{"line":23,"content":""}],"matches":["name"]},{"file":"generators/dom/index.js","line":25,"content":"if ( this.options.dev && `${name}Dev` in shared ) {","matches":["name"]},{"file":"generators/dom/index.js","line":26,"content":"name = `${name}Dev`;","contextAfter":[{"line":27,"content":"}"},{"line":28,"content":""}],"matches":["name"]},{"file":"generators/dom/index.js","line":29,"content":"this.uses.add( name );","contextBefore":[{"line":27,"content":"}"},{"line":28,"content":""}],"contextAfter":[{"line":30,"content":""}],"matches":["name"]},{"file":"generators/dom/index.js","line":31,"content":"return this.alias( name );","contextBefore":[{"line":30,"content":""}],"contextAfter":[{"line":32,"content":"}"},{"line":33,"content":"}"},{"line":34,"content":""}],"matches":["name"]},{"file":"generators/dom/index.js","line":37,"content":"const name = options.name || 'SvelteComponent';","contextBefore":[{"line":34,"content":""},{"line":35,"content":"export default function dom ( parsed, source, options ) {"},{"line":36,"content":"const format = options.format || 'es';"}],"contextAfter":[{"line":38,"content":""}],"matches":["name"]},{"file":"generators/dom/index.js","line":39,"content":"const generator = new DomGenerator( parsed, source, name, options );","contextBefore":[{"line":38,"content":""}],"contextAfter":[{"line":40,"content":""}],"matches":["name"]},{"file":"generators/dom/index.js","line":41,"content":"const { computations, hasJs, templateProperties, namespace } = generator.parseJs();","contextBefore":[{"line":40,"content":""}],"contextAfter":[{"line":42,"content":""},{"line":43,"content":"const getUniqueName = generator.getUniqueNameMaker( [ 'root' ] );"},{"line":44,"content":"const component = getUniqueName( 'component' );"}],"matches":["name"]},{"file":"generators/dom/index.js","line":48,"content":"name: generator.alias( 'create_main_fragment' ),","contextBefore":[{"line":45,"content":""},{"line":46,"content":"const mainBlock = new Block({"},{"line":47,"content":"generator,"}],"contextAfter":[{"line":49,"content":"key: null,"},{"line":50,"content":""},{"line":51,"content":"component,"}],"matches":["name"]},{"file":"generators/dom/index.js","line":64,"content":"namespace,","contextBefore":[{"line":61,"content":"});"},{"line":62,"content":""},{"line":63,"content":"const state = {"}],"contextAfter":[{"line":65,"content":"parentNode: null,"},{"line":66,"content":"isTopLevel: true"},{"line":67,"content":"};"}],"matches":["name"]},{"file":"generators/dom/index.js","line":232,"content":"function ${name} ( options ) {","contextBefore":[{"line":229,"content":"` );"},{"line":230,"content":""},{"line":231,"content":"builders.main.addBlock( deindent`"}],"contextAfter":[{"line":233,"content":"${constructorBlock}"},{"line":234,"content":"}"},{"line":235,"content":"` );"}],"matches":["name"]},{"file":"generators/dom/index.js","line":239,"content":"const prototypeBase = `${name}.prototype` + ( templateProperties.methods ? `, ${generator.alias( 'template' )}.methods` : '' );","contextBefore":[{"line":236,"content":""},{"line":237,"content":"const sharedPath = options.shared === true ? 'svelte/shared.js' : options.shared;"},{"line":238,"content":""}],"contextAfter":[{"line":240,"content":"const proto = sharedPath ? `${generator.helper( 'proto' )} ` : deindent`"},{"line":241,"content":"{"},{"line":242,"content":"${"}],"matches":["name"]},{"file":"generators/dom/index.js","line":253,"content":"${name}.prototype._set = function _set ( newState ) {","contextBefore":[{"line":250,"content":""},{"line":251,"content":"// TODO deprecate component.teardown()"},{"line":252,"content":"builders.main.addBlock( deindent`"}],"contextAfter":[{"line":254,"content":"${builders._set}"},{"line":255,"content":"};"},{"line":256,"content":""}],"matches":["name"]},{"file":"generators/dom/index.js","line":257,"content":"${name}.prototype.teardown = ${name}.prototype.destroy = function destroy ( detach ) {","contextBefore":[{"line":254,"content":"${builders._set}"},{"line":255,"content":"};"},{"line":256,"content":""}],"contextAfter":[{"line":258,"content":"this.fire( 'destroy' );${templateProperties.ondestroy ? `\\n${generator.alias( 'template' )}.ondestroy.call( this );` : ``}"},{"line":259,"content":""},{"line":260,"content":"this._fragment.destroy( detach !== false );"}],"matches":["name"]},{"file":"generators/dom/index.js","line":273,"content":"const names = Array.from( generator.uses ).sort().map( name => {","contextBefore":[{"line":270,"content":"throw new Error( `Components with shared helpers must be compiled to ES2015 modules (format: 'es')` );"},{"line":271,"content":"}"},{"line":272,"content":""}],"matches":["name"]},{"file":"generators/dom/index.js","line":274,"content":"return name !== generator.alias( name ) ? `${name} as ${generator.alias( name )}` : name;","contextAfter":[{"line":275,"content":"});"},{"line":276,"content":""},{"line":277,"content":"builders.main.addLineAtStart("}],"matches":["name"]},{"file":"generators/dom/index.js","line":278,"content":"`import { ${names.join( ', ' )} } from ${JSON.stringify( sharedPath )};`","contextBefore":[{"line":275,"content":"});"},{"line":276,"content":""},{"line":277,"content":"builders.main.addLineAtStart("}],"contextAfter":[{"line":279,"content":");"},{"line":280,"content":"} else {"},{"line":281,"content":"generator.uses.forEach( key => {"}],"matches":["name"]},{"file":"generators/dom/index.js","line":282,"content":"const fn = shared[ key ]; // eslint-disable-line import/namespace","contextBefore":[{"line":279,"content":");"},{"line":280,"content":"} else {"},{"line":281,"content":"generator.uses.forEach( key => {"}],"contextAfter":[{"line":283,"content":"builders.main.addBlock( fn.toString().replace( /^function [^(]*/, 'function ' + generator.alias( key ) ) );"},{"line":284,"content":"});"},{"line":285,"content":"}"}],"matches":["name"]},{"file":"generators/dom/index.js","line":287,"content":"return generator.generate( builders.main.toString(), options, { name, format } );","contextBefore":[{"line":284,"content":"});"},{"line":285,"content":"}"},{"line":286,"content":""}],"contextAfter":[{"line":288,"content":"}"}],"matches":["name"]},{"file":"parse/index.js","line":8,"content":"function ParseError ( message, template, index, filename ) {","contextBefore":[{"line":5,"content":"import getCodeFrame from '../utils/getCodeFrame.js';"},{"line":6,"content":"import hash from './utils/hash.js';"},{"line":7,"content":""}],"contextAfter":[{"line":9,"content":"const { line, column } = locate( template, index );"},{"line":10,"content":""}],"matches":["name"]},{"file":"parse/index.js","line":11,"content":"this.name = 'ParseError';","contextBefore":[{"line":9,"content":"const { line, column } = locate( template, index );"},{"line":10,"content":""}],"contextAfter":[{"line":12,"content":"this.message = message;"},{"line":13,"content":"this.frame = getCodeFrame( template, line, column );"},{"line":14,"content":""}],"matches":["name"]},{"file":"parse/index.js","line":17,"content":"this.filename = filename;","contextBefore":[{"line":14,"content":""},{"line":15,"content":"this.loc = { line: line + 1, column };"},{"line":16,"content":"this.pos = index;"}],"contextAfter":[{"line":18,"content":"}"},{"line":19,"content":""},{"line":20,"content":"ParseError.prototype.toString = function () {"}],"matches":["name"]},{"file":"parse/index.js","line":46,"content":"throw new ParseError( message, this.template, index, options.filename );","contextBefore":[{"line":43,"content":"},"},{"line":44,"content":""},{"line":45,"content":"error ( message, index = this.index ) {"}],"contextAfter":[{"line":47,"content":"},"},{"line":48,"content":""},{"line":49,"content":"eat ( str, required ) {"}],"matches":["name"]},{"file":"parse/index.js","line":130,"content":"const type = current.type === 'Element' ? `` : 'Block';","contextBefore":[{"line":127,"content":"if ( parser.stack.length > 1 ) {"},{"line":128,"content":"const current = parser.current();"},{"line":129,"content":""}],"contextAfter":[{"line":131,"content":"parser.error( `${type} was left open`, current.start );"},{"line":132,"content":"}"},{"line":133,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":8,"content":"constructor ( parsed, source, name, options ) {","contextBefore":[{"line":5,"content":"import visit from './visit.js';"},{"line":6,"content":""},{"line":7,"content":"class SsrGenerator extends Generator {"}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":9,"content":"super( parsed, source, name, options );","contextAfter":[{"line":10,"content":"this.bindings = [];"},{"line":11,"content":"this.renderCode = '';"},{"line":12,"content":"}"}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":21,"content":"const name = options.name || 'SvelteComponent';","contextBefore":[{"line":18,"content":""},{"line":19,"content":"export default function ssr ( parsed, source, options ) {"},{"line":20,"content":"const format = options.format || 'cjs';"}],"contextAfter":[{"line":22,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":23,"content":"const generator = new SsrGenerator( parsed, source, name, options );","contextBefore":[{"line":22,"content":""}],"contextAfter":[{"line":24,"content":""},{"line":25,"content":"const { computations, hasJs, templateProperties } = generator.parseJs( true );"},{"line":26,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":83,"content":"filename: ${name}.filename,","contextBefore":[{"line":80,"content":"if ( generator.css ) {"},{"line":81,"content":"builders.renderCss.addBlock( deindent`"},{"line":82,"content":"components.push({"}],"contextAfter":[{"line":84,"content":"css: ${JSON.stringify( generator.css )},"},{"line":85,"content":"map: null // TODO"},{"line":86,"content":"});"}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":97,"content":"if ( seen[ x.filename ] ) return;","contextBefore":[{"line":94,"content":"function addComponent ( component ) {"},{"line":95,"content":"var result = component.renderCss();"},{"line":96,"content":"result.components.forEach( x => {"}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":98,"content":"seen[ x.filename ] = true;","contextAfter":[{"line":99,"content":"components.push( x );"},{"line":100,"content":"});"},{"line":101,"content":"}"}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":105,"content":"const { name } = prop.key;","contextBefore":[{"line":102,"content":"` );"},{"line":103,"content":""},{"line":104,"content":"templateProperties.components.value.properties.forEach( prop => {"}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":106,"content":"const expression = generator.importedComponents.get( name ) || `${generator.alias( 'template' )}.components.${name}`;","contextAfter":[{"line":107,"content":"builders.renderCss.addLine( `addComponent( ${expression} );` );"},{"line":108,"content":"});"},{"line":109,"content":"}"}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":124,"content":"var ${name} = {};","contextBefore":[{"line":121,"content":"}"},{"line":122,"content":""},{"line":123,"content":"builders.main.addBlock( deindent`"}],"contextAfter":[{"line":125,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":126,"content":"${name}.filename = ${JSON.stringify( options.filename )};","contextBefore":[{"line":125,"content":""}],"contextAfter":[{"line":127,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":128,"content":"${name}.data = function () {","contextBefore":[{"line":127,"content":""}],"contextAfter":[{"line":129,"content":"return ${templateProperties.data ? `${generator.alias( 'template' )}.data()` : `{}`};"},{"line":130,"content":"};"},{"line":131,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":132,"content":"${name}.render = function ( root, options ) {","contextBefore":[{"line":129,"content":"return ${templateProperties.data ? `${generator.alias( 'template' )}.data()` : `{}`};"},{"line":130,"content":"};"},{"line":131,"content":""}],"contextAfter":[{"line":133,"content":"${builders.render}"},{"line":134,"content":"};"},{"line":135,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":136,"content":"${name}.renderCss = function () {","contextBefore":[{"line":133,"content":"${builders.render}"},{"line":134,"content":"};"},{"line":135,"content":""}],"contextAfter":[{"line":137,"content":"${builders.renderCss}"},{"line":138,"content":"};"},{"line":139,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/index.js","line":155,"content":"return generator.generate( result, options, { name, format } );","contextBefore":[{"line":152,"content":""},{"line":153,"content":"const result = builders.main.toString();"},{"line":154,"content":""}],"contextAfter":[{"line":156,"content":"}"}],"matches":["name"]},{"file":"generators/shared/utils/getIntro.js","line":27,"content":".map( declaration => `var ${declaration.name} = require( '${declaration.source.value}' );` )","contextBefore":[{"line":24,"content":""},{"line":25,"content":"function getCjsIntro ( options, imports ) {"},{"line":26,"content":"const requireBlock = imports"}],"contextAfter":[{"line":28,"content":".join( '\\n\\n' );"},{"line":29,"content":""},{"line":30,"content":"if ( requireBlock ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getIntro.js","line":38,"content":"if ( !options.name ) {","contextBefore":[{"line":35,"content":"}"},{"line":36,"content":""},{"line":37,"content":"function getIifeIntro ( options, imports ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getIntro.js","line":39,"content":"throw new Error( `Missing required 'name' option for IIFE export` );","contextAfter":[{"line":40,"content":"}"},{"line":41,"content":""}],"matches":["name"]},{"file":"generators/shared/utils/getIntro.js","line":42,"content":"return `var ${options.name} = (function (${paramString( imports )}) { 'use strict';\\n\\n`;","contextBefore":[{"line":40,"content":"}"},{"line":41,"content":""}],"contextAfter":[{"line":43,"content":"}"},{"line":44,"content":""},{"line":45,"content":"function getUmdIntro ( options, imports ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getIntro.js","line":46,"content":"if ( !options.name ) {","contextBefore":[{"line":43,"content":"}"},{"line":44,"content":""},{"line":45,"content":"function getUmdIntro ( options, imports ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getIntro.js","line":47,"content":"throw new Error( `Missing required 'name' option for UMD export` );","contextAfter":[{"line":48,"content":"}"},{"line":49,"content":""},{"line":50,"content":"const amdId = options.amd && options.amd.id ? `'${options.amd.id}', ` : '';"}],"matches":["name"]},{"file":"generators/shared/utils/getIntro.js","line":60,"content":"(global.${options.name} = factory(${globalDeps}));","contextBefore":[{"line":57,"content":"(function ( global, factory ) {"},{"line":58,"content":"typeof exports === 'object' && typeof module !== 'undefined' ? module.exports = factory(${cjsDeps}) :"},{"line":59,"content":"typeof define === 'function' && define.amd ? define(${amdId}${amdDeps}factory) :"}],"contextAfter":[{"line":61,"content":"}(this, (function (${paramString( imports )}) { 'use strict';` + '\\n\\n';"},{"line":62,"content":"}"},{"line":63,"content":""}],"matches":["name"]},{"file":"generators/shared/utils/getIntro.js","line":69,"content":"return imports.length ? ` ${imports.map( dep => dep.name ).join( ', ' )} ` : '';","contextBefore":[{"line":66,"content":"}"},{"line":67,"content":""},{"line":68,"content":"function paramString ( imports ) {"}],"contextAfter":[{"line":70,"content":"}"},{"line":71,"content":""},{"line":72,"content":"function removeExtension ( file ) {"}],"matches":["name"]},{"file":"parse/utils/html.js","line":10,"content":"// Handle named entities","contextBefore":[{"line":7,"content":"return html.replace( entityPattern, ( match, entity ) => {"},{"line":8,"content":"let code;"},{"line":9,"content":""}],"contextAfter":[{"line":11,"content":"if ( entity[0] !== '#' ) {"},{"line":12,"content":"code = htmlEntities[ entity ];"},{"line":13,"content":"} else if ( entity[1] === 'x' ) {"}],"matches":["name"]},{"file":"validate/js/index.js","line":5,"content":"import namespaces from '../../utils/namespaces.js';","contextBefore":[{"line":2,"content":"import FuzzySet from './utils/FuzzySet.js';"},{"line":3,"content":"import checkForDupes from './utils/checkForDupes.js';"},{"line":4,"content":"import checkForComputedKeys from './utils/checkForComputedKeys.js';"}],"contextAfter":[{"line":6,"content":""},{"line":7,"content":"const validPropList = Object.keys( propValidators );"},{"line":8,"content":""}],"matches":["name"]},{"file":"validate/js/index.js","line":13,"content":"// check there are no named exports","contextBefore":[{"line":10,"content":""},{"line":11,"content":"export default function validateJs ( validator, js ) {"},{"line":12,"content":"js.content.body.forEach( node => {"}],"contextAfter":[{"line":14,"content":"if ( node.type === 'ExportNamedDeclaration' ) {"},{"line":15,"content":"validator.error( `A component can only have a default export`, node.start );"},{"line":16,"content":"}"}],"matches":["name"]},{"file":"validate/js/index.js","line":29,"content":"templateProperties[ prop.key.name ] = prop;","contextBefore":[{"line":26,"content":"const templateProperties = {};"},{"line":27,"content":""},{"line":28,"content":"node.declaration.properties.forEach( prop => {"}],"contextAfter":[{"line":30,"content":"});"},{"line":31,"content":""},{"line":32,"content":"// Remove these checks in version 2"}],"matches":["name"]},{"file":"validate/js/index.js","line":43,"content":"const propValidator = propValidators[ prop.key.name ];","contextBefore":[{"line":40,"content":""},{"line":41,"content":"// ensure all exported props are valid"},{"line":42,"content":"node.declaration.properties.forEach( prop => {"}],"contextAfter":[{"line":44,"content":""},{"line":45,"content":"if ( propValidator ) {"},{"line":46,"content":"propValidator( validator, prop );"}],"matches":["name"]},{"file":"validate/js/index.js","line":48,"content":"const matches = fuzzySet.get( prop.key.name );","contextBefore":[{"line":45,"content":"if ( propValidator ) {"},{"line":46,"content":"propValidator( validator, prop );"},{"line":47,"content":"} else {"}],"contextAfter":[{"line":49,"content":"if ( matches && matches[0] && matches[0][0] > 0.7 ) {"}],"matches":["name"]},{"file":"validate/js/index.js","line":50,"content":"validator.error( `Unexpected property '${prop.key.name}' (did you mean '${matches[0][1]}'?)`, prop.start );","contextBefore":[{"line":49,"content":"if ( matches && matches[0] && matches[0][0] > 0.7 ) {"}],"contextAfter":[{"line":51,"content":"} else if ( /FunctionExpression/.test( prop.value.type ) ) {"}],"matches":["name"]},{"file":"validate/js/index.js","line":52,"content":"validator.error( `Unexpected property '${prop.key.name}' (did you mean to include it in 'methods'?)`, prop.start );","contextBefore":[{"line":51,"content":"} else if ( /FunctionExpression/.test( prop.value.type ) ) {"}],"contextAfter":[{"line":53,"content":"} else {"}],"matches":["name"]},{"file":"validate/js/index.js","line":54,"content":"validator.error( `Unexpected property '${prop.key.name}'`, prop.start );","contextBefore":[{"line":53,"content":"} else {"}],"contextAfter":[{"line":55,"content":"}"},{"line":56,"content":"}"},{"line":57,"content":"});"}],"matches":["name"]},{"file":"validate/js/index.js","line":59,"content":"if ( templateProperties.namespace ) {","contextBefore":[{"line":56,"content":"}"},{"line":57,"content":"});"},{"line":58,"content":""}],"matches":["name"]},{"file":"validate/js/index.js","line":60,"content":"const ns = templateProperties.namespace.value.value;","matches":["name"]},{"file":"validate/js/index.js","line":61,"content":"validator.namespace = namespaces[ ns ] || ns;","contextAfter":[{"line":62,"content":"}"},{"line":63,"content":""},{"line":64,"content":"validator.defaultExport = node;"}],"matches":["name"]},{"file":"validate/js/index.js","line":69,"content":"if ( specifier.local.name === 'root' ) {","contextBefore":[{"line":66,"content":""},{"line":67,"content":"if ( node.type === 'ImportDeclaration' ) {"},{"line":68,"content":"node.specifiers.forEach( specifier => {"}],"matches":["name"]},{"file":"validate/js/index.js","line":70,"content":"validator.error( `Imported identifiers cannot have a name of 'root' due to technical limitations`, specifier.start );","contextAfter":[{"line":71,"content":"}"},{"line":72,"content":"});"},{"line":73,"content":"}"}],"matches":["name"]},{"file":"generators/shared/utils/getGlobals.js","line":5,"content":"let name = globalFn( x.source.value );","contextBefore":[{"line":2,"content":"const globalFn = getGlobalFn( globals );"},{"line":3,"content":""},{"line":4,"content":"return imports.map( x => {"}],"contextAfter":[{"line":6,"content":""}],"matches":["name"]},{"file":"generators/shared/utils/getGlobals.js","line":7,"content":"if ( !name ) {","contextBefore":[{"line":6,"content":""}],"matches":["name"]},{"file":"generators/shared/utils/getGlobals.js","line":8,"content":"if ( x.name.startsWith( '__import' ) ) {","matches":["name"]},{"file":"generators/shared/utils/getGlobals.js","line":9,"content":"const error = new Error( `Could not determine name for imported module '${x.source.value}' – use options.globals` );","contextAfter":[{"line":10,"content":"if ( onerror ) {"},{"line":11,"content":"onerror( error );"},{"line":12,"content":"} else {"}],"matches":["name"]},{"file":"generators/shared/utils/getGlobals.js","line":19,"content":"message: `No name was supplied for imported module '${x.source.value}'. Guessing '${x.name}', but you should use options.globals`","contextBefore":[{"line":16,"content":""},{"line":17,"content":"else {"},{"line":18,"content":"const warning = {"}],"contextAfter":[{"line":20,"content":"};"},{"line":21,"content":""},{"line":22,"content":"if ( onwarn ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getGlobals.js","line":29,"content":"name = x.name;","contextBefore":[{"line":26,"content":"}"},{"line":27,"content":"}"},{"line":28,"content":""}],"contextAfter":[{"line":30,"content":"}"},{"line":31,"content":""}],"matches":["name"]},{"file":"generators/shared/utils/getGlobals.js","line":32,"content":"return name;","contextBefore":[{"line":30,"content":"}"},{"line":31,"content":""}],"contextAfter":[{"line":33,"content":"});"},{"line":34,"content":"}"},{"line":35,"content":""}],"matches":["name"]},{"file":"generators/shared/utils/getOutro.js","line":3,"content":"export default function getOutro ( format, name, options, imports ) {","contextBefore":[{"line":1,"content":"import getGlobals from './getGlobals.js';"},{"line":2,"content":""}],"contextAfter":[{"line":4,"content":"if ( format === 'es' ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getOutro.js","line":5,"content":"return `export default ${name};`;","contextBefore":[{"line":4,"content":"if ( format === 'es' ) {"}],"contextAfter":[{"line":6,"content":"}"},{"line":7,"content":""},{"line":8,"content":"if ( format === 'amd' ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getOutro.js","line":9,"content":"return `return ${name};\\n\\n});`;","contextBefore":[{"line":6,"content":"}"},{"line":7,"content":""},{"line":8,"content":"if ( format === 'amd' ) {"}],"contextAfter":[{"line":10,"content":"}"},{"line":11,"content":""},{"line":12,"content":"if ( format === 'cjs' ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getOutro.js","line":13,"content":"return `module.exports = ${name};`;","contextBefore":[{"line":10,"content":"}"},{"line":11,"content":""},{"line":12,"content":"if ( format === 'cjs' ) {"}],"contextAfter":[{"line":14,"content":"}"},{"line":15,"content":""},{"line":16,"content":"if ( format === 'iife' ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getOutro.js","line":18,"content":"return `return ${name};\\n\\n}(${globals.join( ', ' )}));`;","contextBefore":[{"line":15,"content":""},{"line":16,"content":"if ( format === 'iife' ) {"},{"line":17,"content":"const globals = getGlobals( imports, options );"}],"contextAfter":[{"line":19,"content":"}"},{"line":20,"content":""},{"line":21,"content":"if ( format === 'eval' ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getOutro.js","line":23,"content":"return `return ${name};\\n\\n}(${globals.join( ', ' )}));`;","contextBefore":[{"line":20,"content":""},{"line":21,"content":"if ( format === 'eval' ) {"},{"line":22,"content":"const globals = getGlobals( imports, options );"}],"contextAfter":[{"line":24,"content":"}"},{"line":25,"content":""},{"line":26,"content":"if ( format === 'umd' ) {"}],"matches":["name"]},{"file":"generators/shared/utils/getOutro.js","line":27,"content":"return `return ${name};\\n\\n})));`;","contextBefore":[{"line":24,"content":"}"},{"line":25,"content":""},{"line":26,"content":"if ( format === 'umd' ) {"}],"contextAfter":[{"line":28,"content":"}"},{"line":29,"content":""},{"line":30,"content":"throw new Error( `Not implemented: ${format}` );"}],"matches":["name"]},{"file":"parse/read/directives.js","line":4,"content":"export function readEventHandlerDirective ( parser, start, name ) {","contextBefore":[{"line":1,"content":"import { parse, parseExpressionAt } from 'acorn';"},{"line":2,"content":"import spaces from '../../utils/spaces.js';"},{"line":3,"content":""}],"contextAfter":[{"line":5,"content":"const quoteMark = ("},{"line":6,"content":"parser.eat( `'` ) ? `'` :"},{"line":7,"content":"parser.eat( `\"` ) ? `\"` :"}],"matches":["name"]},{"file":"parse/read/directives.js","line":63,"content":"name,","contextBefore":[{"line":60,"content":"start,"},{"line":61,"content":"end: parser.index,"},{"line":62,"content":"type: 'EventHandler',"}],"contextAfter":[{"line":64,"content":"expression"},{"line":65,"content":"};"},{"line":66,"content":"}"}],"matches":["name"]},{"file":"parse/read/directives.js","line":68,"content":"export function readBindingDirective ( parser, start, name ) {","contextBefore":[{"line":65,"content":"};"},{"line":66,"content":"}"},{"line":67,"content":""}],"contextAfter":[{"line":69,"content":"let value;"},{"line":70,"content":""},{"line":71,"content":"if ( parser.eat( '=' ) ) {"}],"matches":["name"]},{"file":"parse/read/directives.js","line":104,"content":"parser.error( `Expected valid property name` );","contextBefore":[{"line":101,"content":"value = parseExpressionAt( source, a );"},{"line":102,"content":""},{"line":103,"content":"if ( value.type !== 'Identifier' && value.type !== 'MemberExpression' ) {"}],"contextAfter":[{"line":105,"content":"}"},{"line":106,"content":""},{"line":107,"content":"parser.allowWhitespace();"}],"matches":["name"]},{"file":"parse/read/directives.js","line":118,"content":"name","contextBefore":[{"line":115,"content":"type: 'Identifier',"},{"line":116,"content":"start: start + 5,"},{"line":117,"content":"end: parser.index,"}],"contextAfter":[{"line":119,"content":"};"},{"line":120,"content":"}"},{"line":121,"content":""}],"matches":["name"]},{"file":"parse/read/directives.js","line":126,"content":"name,","contextBefore":[{"line":123,"content":"start,"},{"line":124,"content":"end: parser.index,"},{"line":125,"content":"type: 'Binding',"}],"contextAfter":[{"line":127,"content":"value"},{"line":128,"content":"};"},{"line":129,"content":"}"}],"matches":["name"]},{"file":"generators/dom/visitors/Text.js","line":17,"content":"if ( state.namespace ) return;","contextBefore":[{"line":14,"content":""},{"line":15,"content":"export default function visitText ( generator, block, state, node ) {"},{"line":16,"content":"if ( !/\\S/.test( node.data ) ) {"}],"contextAfter":[{"line":18,"content":"if ( elementsWithoutText.has( state.parentNodeName) ) return;"},{"line":19,"content":"}"},{"line":20,"content":""}],"matches":["name"]},{"file":"generators/dom/visitors/Text.js","line":21,"content":"const name = block.getUniqueName( `text` );","contextBefore":[{"line":18,"content":"if ( elementsWithoutText.has( state.parentNodeName) ) return;"},{"line":19,"content":"}"},{"line":20,"content":""}],"matches":["name"]},{"file":"generators/dom/visitors/Text.js","line":22,"content":"block.addElement( name, `${generator.helper( 'createText' )}( ${JSON.stringify( node.data )} )`, state.parentNode, false );","contextAfter":[{"line":23,"content":"}"}],"matches":["name"]},{"file":"validate/js/utils/checkForDupes.js","line":5,"content":"if ( seen.has( prop.key.name ) ) {","contextBefore":[{"line":2,"content":"const seen = new Set();"},{"line":3,"content":""},{"line":4,"content":"properties.forEach( prop => {"}],"matches":["name"]},{"file":"validate/js/utils/checkForDupes.js","line":6,"content":"validator.error( `Duplicate property '${prop.key.name}'`, prop.start );","contextAfter":[{"line":7,"content":"}"},{"line":8,"content":""}],"matches":["name"]},{"file":"validate/js/utils/checkForDupes.js","line":9,"content":"seen.add( prop.key.name );","contextBefore":[{"line":7,"content":"}"},{"line":8,"content":""}],"contextAfter":[{"line":10,"content":"});"},{"line":11,"content":"}"},{"line":10,"content":"const start = parser.index;"}],"matches":["name"]},{"file":"parse/read/expression.js","line":12,"content":"const name = parser.readUntil( /\\s*}}/ );","contextBefore":[{"line":9,"content":"export default function readExpression ( parser ) {"},{"line":10,"content":"const start = parser.index;"},{"line":11,"content":""}],"matches":["name"]},{"file":"parse/read/expression.js","line":13,"content":"if ( name && /^[a-z]+$/.test( name ) ) {","matches":["name"]},{"file":"parse/read/expression.js","line":14,"content":"const end = start + name.length;","contextAfter":[{"line":15,"content":""}],"matches":["name"]},{"file":"parse/read/expression.js","line":16,"content":"if ( literals.has( name ) ) {","contextBefore":[{"line":15,"content":""}],"contextAfter":[{"line":17,"content":"return {"},{"line":18,"content":"type: 'Literal',"},{"line":19,"content":"start,"}],"matches":["name"]},{"file":"parse/read/expression.js","line":21,"content":"value: literals.get( name ),","contextBefore":[{"line":18,"content":"type: 'Literal',"},{"line":19,"content":"start,"},{"line":20,"content":"end,"}],"matches":["name"]},{"file":"parse/read/expression.js","line":22,"content":"raw: name","contextAfter":[{"line":23,"content":"};"},{"line":24,"content":"}"},{"line":25,"content":""}],"matches":["name"]},{"file":"parse/read/expression.js","line":29,"content":"end: start + name.length,","contextBefore":[{"line":26,"content":"return {"},{"line":27,"content":"type: 'Identifier',"},{"line":28,"content":"start,"}],"matches":["name"]},{"file":"parse/read/expression.js","line":30,"content":"name","contextAfter":[{"line":31,"content":"};"},{"line":32,"content":"}"},{"line":33,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/visitors/Component.js","line":44,"content":"return `${attribute.name}: ${value}`;","contextBefore":[{"line":41,"content":"value = '`' + attribute.value.map( stringify ).join( '' ) + '`';"},{"line":42,"content":"}"},{"line":43,"content":""}],"contextAfter":[{"line":45,"content":"})"},{"line":46,"content":".concat( bindings.map( binding => {"}],"matches":["name"]},{"file":"generators/server-side-rendering/visitors/Component.js","line":47,"content":"const { name, keypath } = flattenReference( binding.value );","contextBefore":[{"line":45,"content":"})"},{"line":46,"content":".concat( bindings.map( binding => {"}],"matches":["name"]},{"file":"generators/server-side-rendering/visitors/Component.js","line":48,"content":"const value = block.contexts.has( name ) ? keypath : `root.${keypath}`;","matches":["name"]},{"file":"generators/server-side-rendering/visitors/Component.js","line":49,"content":"return `${binding.name}: ${value}`;","contextAfter":[{"line":50,"content":"}))"},{"line":51,"content":".join( ', ' );"},{"line":52,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/visitors/Component.js","line":53,"content":"const expression = node.name === ':Self' ? generator.name : generator.importedComponents.get( node.name ) || `${generator.alias( 'template' )}.components.${node.name}`;","contextBefore":[{"line":50,"content":"}))"},{"line":51,"content":".join( ', ' );"},{"line":52,"content":""}],"contextAfter":[{"line":54,"content":""},{"line":55,"content":"bindings.forEach( binding => {"},{"line":56,"content":"block.addBinding( binding, expression );"}],"matches":["name","Self"]},{"file":"generators/server-side-rendering/visitors/Element.js","line":11,"content":"if ( node.name in meta ) {","contextBefore":[{"line":8,"content":"};"},{"line":9,"content":""},{"line":10,"content":"export default function visitElement ( generator, block, node ) {"}],"matches":["name"]},{"file":"generators/server-side-rendering/visitors/Element.js","line":12,"content":"return meta[ node.name ]( generator, block, node );","contextAfter":[{"line":13,"content":"}"},{"line":14,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/visitors/Element.js","line":15,"content":"if ( generator.components.has( node.name ) || node.name === ':Self' ) {","contextBefore":[{"line":13,"content":"}"},{"line":14,"content":""}],"contextAfter":[{"line":16,"content":"visitComponent( generator, block, node );"},{"line":17,"content":"return;"},{"line":18,"content":"}"}],"matches":["name","Self"]},{"file":"generators/server-side-rendering/visitors/Element.js","line":20,"content":"let openingTag = ` {"},{"line":23,"content":"if ( attribute.type !== 'Attribute' ) return;"}],"matches":["name"]},{"file":"generators/server-side-rendering/visitors/Element.js","line":25,"content":"let str = ` ${attribute.name}`;","contextBefore":[{"line":22,"content":"node.attributes.forEach( attribute => {"},{"line":23,"content":"if ( attribute.type !== 'Attribute' ) return;"},{"line":24,"content":""}],"contextAfter":[{"line":26,"content":""},{"line":27,"content":"if ( attribute.value !== true ) {"},{"line":28,"content":"str += `=\"` + attribute.value.map( chunk => {"}],"matches":["name"]},{"file":"generators/server-side-rendering/visitors/Element.js","line":57,"content":"if ( !isVoidElementName( node.name ) ) {","contextBefore":[{"line":54,"content":""},{"line":55,"content":"generator.elementDepth -= 1;"},{"line":56,"content":""}],"matches":["name"]},{"file":"generators/server-side-rendering/visitors/Element.js","line":58,"content":"generator.append( `` );","contextAfter":[{"line":59,"content":"}"},{"line":60,"content":"}"}],"matches":["name"]},{"file":"generators/dom/visitors/Element/getStaticAttributeValue.js","line":1,"content":"export default function getStaticAttributeValue ( node, name ) {","matches":["name"]},{"file":"generators/dom/visitors/Element/getStaticAttributeValue.js","line":2,"content":"const attribute = node.attributes.find( attr => attr.name.toLowerCase() === name );","contextAfter":[{"line":3,"content":"if ( !attribute ) return null;"},{"line":4,"content":""},{"line":5,"content":"if ( attribute.value.length !== 1 || attribute.value[0].type !== 'Text' ) {"}],"matches":["name"]},{"file":"generators/dom/visitors/Element/getStaticAttributeValue.js","line":7,"content":"throw new Error( `'${name} must be a static attribute` );","contextBefore":[{"line":4,"content":""},{"line":5,"content":"if ( attribute.value.length !== 1 || attribute.value[0].type !== 'Text' ) {"},{"line":6,"content":"// TODO catch this in validation phase, give a more useful error (with location etc)"}],"contextAfter":[{"line":8,"content":"}"},{"line":9,"content":""},{"line":10,"content":"return attribute.value[0].data;"}],"matches":["name"]},{"file":"validate/js/utils/usesThisOrArguments.js","line":17,"content":"if ( node.type === 'Identifier' && isReference( node ) && node.name === 'arguments' ) {","contextBefore":[{"line":14,"content":"result = true;"},{"line":15,"content":"}"},{"line":16,"content":""}],"contextAfter":[{"line":18,"content":"result = true;"},{"line":19,"content":"}"},{"line":20,"content":"}"}],"matches":["name"]},{"file":"validate/js/propValidators/index.js","line":11,"content":"import namespace from './namespace.js';","contextBefore":[{"line":8,"content":"import methods from './methods.js';"},{"line":9,"content":"import components from './components.js';"},{"line":10,"content":"import events from './events.js';"}],"contextAfter":[{"line":12,"content":""},{"line":13,"content":"export default {"},{"line":14,"content":"data,"}],"matches":["name"]},{"file":"validate/js/propValidators/index.js","line":24,"content":"namespace","contextBefore":[{"line":21,"content":"methods,"},{"line":22,"content":"components,"},{"line":23,"content":"events,"}],"contextAfter":[{"line":25,"content":"};"}],"matches":["name"]}],"appliedLimit":300}
```

5. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/running-swe-polybench1/sveltejs__svelte-464/package.json",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to read the package scripts from the explicit isolated checkout to determine the available build and verification commands."
}
```
Output:
```

File successfully read, file name package.json with file path: enc_file_88jgkl/Documents/running-swe-polybench1/sveltejs__svelte-464/package.json

**File Read Information:**
- Lines read: 1 to 97 (97 lines)
- Total lines in file: 97
- Remaining lines: 0

Content:
{
  "name": "svelte",
  "version": "1.13.7",
  "description": "The magical disappearing UI framework",
  "main": "compiler/svelte.js",
  "files": [
    "compiler",
    "ssr",
    "shared.js",
    "README.md"
  ],
  "scripts": {
    "test": "mocha --opts mocha.opts",
    "precoverage": "export COVERAGE=true && nyc mocha --opts mocha.coverage.opts",
    "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "lint": "eslint src test/*.js",
    "build": "npm run build:main && npm run build:shared && npm run build:ssr",
    "build:main": "rollup -c rollup/rollup.config.main.js",
    "build:shared": "rollup -c rollup/rollup.config.shared.js",
    "build:ssr": "rollup -c rollup/rollup.config.ssr.js",
    "pretest": "npm run build",
    "prepublish": "npm run lint && npm run build"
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
    "acorn": "^4.0.4",
    "babel": "^6.23.0",
    "babel-core": "^6.23.1",
    "babel-plugin-istanbul": "^3.0.0",
    "babel-plugin-transform-es2015-arrow-functions": "^6.22.0",
    "babel-plugin-transform-es2015-block-scoping": "^6.23.0",
    "babel-plugin-transform-es2015-destructuring": "^6.23.0",
    "babel-plugin-transform-es2015-modules-commonjs": "^6.23.0",
    "babel-plugin-transform-es2015-parameters": "^6.23.0",
    "babel-plugin-transform-es2015-spread": "^6.22.0",
    "babel-preset-env": "^1.2.1",
    "babel-register": "^6.23.0",
    "codecov": "^1.0.1",
    "console-group": "^0.3.2",
    "css-tree": "1.0.0-alpha16",
    "eslint": "^3.12.2",
    "eslint-plugin-import": "^2.2.0",
    "estree-walker": "^0.3.0",
    "fuzzyset.js": "0.0.1",
    "glob": "^7.1.1",
    "jsdom": "^9.9.1",
    "locate-character": "^2.0.0",
    "magic-string": "^0.19.0",
    "mocha": "^3.2.0",
    "node-resolve": "^1.3.3",
    "nyc": "^10.0.0",
    "reify": "^0.4.4",
    "rollup": "^0.39.0",
    "rollup-plugin-buble": "^0.15.0",
    "rollup-plugin-commonjs": "^7.0.0",
    "rollup-plugin-json": "^2.1.0",
    "rollup-plugin-node-resolve": "^2.0.0",
    "source-map": "^0.5.6",
    "source-map-support": "^0.4.8"
  },
  "nyc": {
    "include": [
      "src/**/*.js"
    ],
    "exclude": [
      "src/**/__test__.js"
    ]
  },
  "babel": {
    "plugins": [
      "transform-es2015-arrow-functions",
      "transform-es2015-block-scoping",
      "transform-es2015-spread",
      "transform-es2015-parameters",
      "transform-es2015-destructuring",
      "transform-es2015-modules-commonjs"
    ]
  }
}

```

6. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/dom/visitors/Component/Component.js",
      "startLine": 1
    },
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/dom/index.js",
      "startLine": 1
    },
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/server-side-rendering/visitors/Component.js",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to read the full relevant production compiler files from the explicit isolated checkout to trace how `` resolves the component constructor and how local identifiers are deconflicted."
}
```
Output:
```
{"results":[{"status":"success","message":"\nFile successfully read, file name Component.js with file path: enc_file_88jgkl/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/dom/visitors/Component/Component.js\n\n**File Read Information:**\n- Lines read: 1 to 194 (194 lines)\n- Total lines in file: 194\n- Remaining lines: 0\n\nContent:\nimport deindent from '../../../../utils/deindent.js';\nimport CodeBuilder from '../../../../utils/CodeBuilder.js';\nimport visit from '../../visit.js';\nimport visitAttribute from './Attribute.js';\nimport visitEventHandler from './EventHandler.js';\nimport visitBinding from './Binding.js';\nimport visitRef from './Ref.js';\n\nfunction capDown ( name ) {\n\treturn `${name[0].toLowerCase()}${name.slice( 1 )}`;\n}\n\nfunction stringifyProps ( props ) {\n\tif ( !props.length ) return '{}';\n\n\tconst joined = props.join( ', ' );\n\tif ( joined.length > 40 ) {\n\t\t// make larger data objects readable\n\t\treturn `{\\n\\t${props.join( ',\\n\\t' )}\\n}`;\n\t}\n\n\treturn `{ ${joined} }`;\n}\n\nconst order = {\n\tAttribute: 1,\n\tEventHandler: 2,\n\tBinding: 3,\n\tRef: 4\n};\n\nconst visitors = {\n\tAttribute: visitAttribute,\n\tEventHandler: visitEventHandler,\n\tBinding: visitBinding,\n\tRef: visitRef\n};\n\nexport default function visitComponent ( generator, block, state, node ) {\n\tconst hasChildren = node.children.length > 0;\n\tconst name = block.getUniqueName( capDown( node.name === ':Self' ? generator.name : node.name ) );\n\n\tconst childState = Object.assign( {}, state, {\n\t\tparentNode: null\n\t});\n\n\tconst local = {\n\t\tname,\n\t\tnamespace: state.namespace,\n\t\tisComponent: true,\n\n\t\tallUsedContexts: [],\n\t\tstaticAttributes: [],\n\t\tdynamicAttributes: [],\n\t\tbindings: [],\n\n\t\tcreate: new CodeBuilder(),\n\t\tupdate: new CodeBuilder()\n\t};\n\n\tconst isToplevel = !state.parentNode;\n\n\tgenerator.hasComponents = true;\n\n\tnode.attributes\n\t\t.sort( ( a, b ) => order[ a.type ] - order[ b.type ] )\n\t\t.forEach( attribute => {\n\t\t\tvisitors[ attribute.type ]( generator, block, childState, node, attribute, local );\n\t\t});\n\n\tif ( local.allUsedContexts.length ) {\n\t\tconst initialProps = local.allUsedContexts.map( contextName => {\n\t\t\tif ( contextName === 'root' ) return `root: root`;\n\n\t\t\tconst listName = block.listNames.get( contextName );\n\t\t\tconst indexName = block.indexNames.get( contextName );\n\n\t\t\treturn `${listName}: ${listName},\\n${indexName}: ${indexName}`;\n\t\t}).join( ',\\n' );\n\n\t\tconst updates = local.allUsedContexts.map( contextName => {\n\t\t\tif ( contextName === 'root' ) return `${name}._context.root = root;`;\n\n\t\t\tconst listName = block.listNames.get( contextName );\n\t\t\tconst indexName = block.indexNames.get( contextName );\n\n\t\t\treturn `${name}._context.${listName} = ${listName};\\n${name}._context.${indexName} = ${indexName};`;\n\t\t}).join( '\\n' );\n\n\t\tlocal.create.addBlock( deindent`\n\t\t\t${name}._context = {\n\t\t\t\t${initialProps}\n\t\t\t};\n\t\t` );\n\n\t\tlocal.update.addBlock( updates );\n\t}\n\n\tconst componentInitProperties = [\n\t\t`target: ${!isToplevel ? state.parentNode: 'null'}`,\n\t\t`_root: ${block.component}._root || ${block.component}`\n\t];\n\n\t// Component has children, put them in a separate {{yield}} block\n\tif ( hasChildren ) {\n\t\tconst params = block.params.join( ', ' );\n\n\t\tconst childBlock = block.child({\n\t\t\tname: generator.getUniqueName( `create_${name}_yield_fragment` ) // TODO should getUniqueName happen inside Fragment? probably\n\t\t});\n\n\t\tnode.children.forEach( child => {\n\t\t\tvisit( generator, childBlock, childState, child );\n\t\t});\n\n\t\tconst yieldFragment = block.getUniqueName( `${name}_yield_fragment` );\n\n\t\tblock.builders.create.addLine(\n\t\t\t`var ${yieldFragment} = ${childBlock.name}( ${params}, ${block.component} );`\n\t\t);\n\n\t\tblock.builders.update.addLine(\n\t\t\t`${yieldFragment}.update( changed, ${params} );`\n\t\t);\n\n\t\tcomponentInitProperties.push( `_yield: ${yieldFragment}`);\n\n\t\tgenerator.addBlock( childBlock );\n\t}\n\n\tconst statements = [];\n\n\tif ( local.staticAttributes.length || local.dynamicAttributes.length || local.bindings.length ) {\n\t\tconst initialProps = local.staticAttributes\n\t\t\t.concat( local.dynamicAttributes )\n\t\t\t.map( attribute => `${attribute.name}: ${attribute.value}` );\n\n\t\tconst initialPropString = stringifyProps( initialProps );\n\n\t\tif ( local.bindings.length ) {\n\t\t\tconst initialData = block.getUniqueName( `${name}_initial_data` );\n\n\t\t\tstatements.push( `var ${name}_initial_data = ${initialPropString};` );\n\n\t\t\tlocal.bindings.forEach( binding => {\n\t\t\t\tstatements.push( `if ( ${binding.prop} in ${binding.obj} ) ${initialData}.${binding.name} = ${binding.value};` );\n\t\t\t});\n\n\t\t\tcomponentInitProperties.push( `data: ${initialData}` );\n\t\t} else if ( initialProps.length ) {\n\t\t\tcomponentInitProperties.push( `data: ${initialPropString}` );\n\t\t}\n\t}\n\n\tconst expression = node.name === ':Self' ? generator.name : generator.importedComponents.get( node.name ) || `${generator.alias( 'template' )}.components.${node.name}`;\n\n\tlocal.create.addBlockAtStart( deindent`\n\t\t${statements.join( '\\n' )}\n\t\tvar ${name} = new ${expression}({\n\t\t\t${componentInitProperties.join(',\\n')}\n\t\t});\n\t` );\n\n\tif ( isToplevel ) {\n\t\tblock.builders.mount.addLine( `${name}._fragment.mount( target, anchor );` );\n\t}\n\n\tif ( local.dynamicAttributes.length ) {\n\t\tconst updates = local.dynamicAttributes.map( attribute => {\n\t\t\tif ( attribute.dependencies.length ) {\n\t\t\t\treturn deindent`\n\t\t\t\t\tif ( ${attribute.dependencies.map( dependency => `'${dependency}' in changed` ).join( '||' )} ) ${name}_changes.${attribute.name} = ${attribute.value};\n\t\t\t\t`;\n\t\t\t}\n\n\t\t\t// TODO this is an odd situation to encounter – I *think* it should only happen with\n\t\t\t// each block indices, in which case it may be possible to optimise this\n\t\t\treturn `${name}_changes.${attribute.name} = ${attribute.value};`;\n\t\t});\n\n\t\tlocal.update.addBlock( deindent`\n\t\t\tvar ${name}_changes = {};\n\n\t\t\t${updates.join( '\\n' )}\n\n\t\t\tif ( Object.keys( ${name}_changes ).length ) ${name}.set( ${name}_changes );\n\t\t` );\n\t}\n\n\tblock.builders.destroy.addLine( `${name}.destroy( ${isToplevel ? 'detach' : 'false'} );` );\n\n\tblock.builders.create.addBlock( local.create );\n\tif ( !local.update.isEmpty() ) block.builders.update.addBlock( local.update );\n}\n","fileReadMetaData":{"startLine":1,"endLine":194,"totalLines":194,"remainingLines":0},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/dom/visitors/Component/Component.js"},{"status":"success","message":"\nFile successfully read, file name index.js with file path: enc_file_88jgkl/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/dom/index.js\n\n**File Read Information:**\n- Lines read: 1 to 289 (289 lines)\n- Total lines in file: 289\n- Remaining lines: 0\n\nContent:\nimport deindent from '../../utils/deindent.js';\nimport CodeBuilder from '../../utils/CodeBuilder.js';\nimport visit from './visit.js';\nimport Generator from '../Generator.js';\nimport Block from './Block.js';\nimport * as shared from '../../shared/index.js';\n\nclass DomGenerator extends Generator {\n\tconstructor ( parsed, source, name, options ) {\n\t\tsuper( parsed, source, name, options );\n\t\tthis.blocks = [];\n\t\tthis.uses = new Set();\n\n\t\t// initial values for e.g. window.innerWidth, if there's a  meta tag\n\t\tthis.builders = {\n\t\t\tmetaBindings: new CodeBuilder()\n\t\t};\n\t}\n\n\taddBlock ( block ) {\n\t\tthis.blocks.push( block );\n\t}\n\n\thelper ( name ) {\n\t\tif ( this.options.dev && `${name}Dev` in shared ) {\n\t\t\tname = `${name}Dev`;\n\t\t}\n\n\t\tthis.uses.add( name );\n\n\t\treturn this.alias( name );\n\t}\n}\n\nexport default function dom ( parsed, source, options ) {\n\tconst format = options.format || 'es';\n\tconst name = options.name || 'SvelteComponent';\n\n\tconst generator = new DomGenerator( parsed, source, name, options );\n\n\tconst { computations, hasJs, templateProperties, namespace } = generator.parseJs();\n\n\tconst getUniqueName = generator.getUniqueNameMaker( [ 'root' ] );\n\tconst component = getUniqueName( 'component' );\n\n\tconst mainBlock = new Block({\n\t\tgenerator,\n\t\tname: generator.alias( 'create_main_fragment' ),\n\t\tkey: null,\n\n\t\tcomponent,\n\n\t\tcontexts: new Map(),\n\t\tindexes: new Map(),\n\n\t\tparams: [ 'root' ],\n\t\tindexNames: new Map(),\n\t\tlistNames: new Map(),\n\n\t\tgetUniqueName\n\t});\n\n\tconst state = {\n\t\tnamespace,\n\t\tparentNode: null,\n\t\tisTopLevel: true\n\t};\n\n\tparsed.html.children.forEach( node => {\n\t\tvisit( generator, mainBlock, state, node );\n\t});\n\n\tgenerator.addBlock( mainBlock );\n\n\tconst builders = {\n\t\tmain: new CodeBuilder(),\n\t\tinit: new CodeBuilder(),\n\t\t_set: new CodeBuilder()\n\t};\n\n\tif ( options.dev ) {\n\t\tbuilders._set.addBlock ( deindent`\n\t\t\tif ( typeof newState !== 'object' ) {\n\t\t\t\tthrow new Error( 'Component .set was called without an object of data key-values to update.' );\n\t\t\t}\n\t\t`);\n\t}\n\n\tbuilders._set.addLine( 'var oldState = this._state;' );\n\tbuilders._set.addLine( `this._state = ${generator.helper( 'assign' )}( {}, oldState, newState );` );\n\n\tif ( computations.length ) {\n\t\tconst builder = new CodeBuilder();\n\t\tconst differs = generator.helper( 'differs' );\n\n\t\tcomputations.forEach( ({ key, deps }) => {\n\t\t\tconst condition = `isInitial || ${deps.map( dep => `( '${dep}' in newState && ${differs}( state.${dep}, oldState.${dep} ) )` ).join( ' || ' )}`;\n\t\t\tconst statement = `state.${key} = newState.${key} = ${generator.alias( 'template' )}.computed.${key}( ${deps.map( dep => `state.${dep}` ).join( ', ' )} );`;\n\n\t\t\tbuilder.addConditionalLine( condition, statement );\n\t\t});\n\n\t\tbuilders.main.addBlock( deindent`\n\t\t\tfunction ${generator.alias( 'recompute' )} ( state, newState, oldState, isInitial ) {\n\t\t\t\t${builder}\n\t\t\t}\n\t\t` );\n\n\t\tbuilders._set.addLine( `${generator.alias( 'recompute' )}( this._state, newState, oldState, false )` );\n\t}\n\n\t// TODO is the `if` necessary?\n\tbuilders._set.addBlock( deindent`\n\t\t${generator.helper( 'dispatchObservers' )}( this, this._observers.pre, newState, oldState );\n\t\tif ( this._fragment ) this._fragment.update( newState, this._state );\n\t\t${generator.helper( 'dispatchObservers' )}( this, this._observers.post, newState, oldState );\n\t` );\n\n\tif ( hasJs ) {\n\t\tbuilders.main.addBlock( `[✂${parsed.js.content.start}-${parsed.js.content.end}✂]` );\n\t}\n\n\tif ( generator.css && options.css !== false ) {\n\t\tbuilders.main.addBlock( deindent`\n\t\t\tvar ${generator.alias( 'added_css' )} = false;\n\t\t\tfunction ${generator.alias( 'add_css' )} () {\n\t\t\t\tvar style = ${generator.helper( 'createElement' )}( 'style' );\n\t\t\t\tstyle.textContent = ${JSON.stringify( generator.css )};\n\t\t\t\t${generator.helper( 'appendNode' )}( style, document.head );\n\n\t\t\t\t${generator.alias( 'added_css' )} = true;\n\t\t\t}\n\t\t` );\n\t}\n\n\tlet i = generator.blocks.length;\n\twhile ( i-- ) builders.main.addBlock( generator.blocks[i].render() );\n\n\tbuilders.init.addLine( `this._torndown = false;` );\n\n\tif ( parsed.css && options.css !== false ) {\n\t\tbuilders.init.addLine( `if ( !${generator.alias( 'added_css' )} ) ${generator.alias( 'add_css' )}();` );\n\t}\n\n\tif ( generator.hasComponents ) {\n\t\tbuilders.init.addLine( `this._renderHooks = [];` );\n\t}\n\n\tif ( generator.hasComplexBindings ) {\n\t\tbuilders.init.addBlock( deindent`\n\t\t\tthis._bindings = [];\n\t\t\tthis._fragment = ${generator.alias( 'create_main_fragment' )}( this._state, this );\n\t\t\tif ( options.target ) this._fragment.mount( options.target, null );\n\t\t\twhile ( this._bindings.length ) this._bindings.pop()();\n\t\t` );\n\n\t\tbuilders._set.addLine( `while ( this._bindings.length ) this._bindings.pop()();` );\n\t} else {\n\t\tbuilders.init.addBlock( deindent`\n\t\t\tthis._fragment = ${generator.alias( 'create_main_fragment' )}( this._state, this );\n\t\t\tif ( options.target ) this._fragment.mount( options.target, null );\n\t\t` );\n\t}\n\n\tif ( generator.hasComponents ) {\n\t\tconst statement = `this._flush();`;\n\n\t\tbuilders.init.addBlock( statement );\n\t\tbuilders._set.addBlock( statement );\n\t}\n\n\tif ( templateProperties.oncreate ) {\n\t\tbuilders.init.addBlock( deindent`\n\t\t\tif ( options._root ) {\n\t\t\t\toptions._root._renderHooks.push({ fn: ${generator.alias( 'template' )}.oncreate, context: this });\n\t\t\t} else {\n\t\t\t\t${generator.alias( 'template' )}.oncreate.call( this );\n\t\t\t}\n\t\t` );\n\t}\n\n\tconst constructorBlock = new CodeBuilder();\n\n\tconstructorBlock.addLine( `options = options || {};` );\n\tif ( generator.usesRefs ) constructorBlock.addLine( `this.refs = {};` );\n\n\tconstructorBlock.addLine(\n\t\t`this._state = ${templateProperties.data ? `${generator.helper( 'assign' )}( ${generator.alias( 'template' )}.data(), options.data )` : `options.data || {}`};`\n\t);\n\n\tif ( !generator.builders.metaBindings.isEmpty() ) {\n\t\tconstructorBlock.addBlock( generator.builders.metaBindings );\n\t}\n\n\tif ( computations.length ) {\n\t\tconstructorBlock.addLine(\n\t\t\t`${generator.alias( 'recompute' )}( this._state, this._state, {}, true );`\n\t\t);\n\t}\n\n\tif ( options.dev ) {\n\t\tgenerator.expectedProperties.forEach( prop => {\n\t\t\tconstructorBlock.addLine(\n\t\t\t\t`if ( !( '${prop}' in this._state ) ) throw new Error( \"Component was created without expected data property '${prop}'\" );`\n\t\t\t);\n\t\t});\n\n\t\tconstructorBlock.addBlock(\n\t\t\t`if ( !options.target && !options._root ) throw new Error( \"'target' is a required option\" );`\n\t\t);\n\t}\n\n\tif ( generator.bindingGroups.length ) {\n\t\tconstructorBlock.addLine( `this._bindingGroups = [ ${Array( generator.bindingGroups.length ).fill( '[]' ).join( ', ' )} ];` );\n\t}\n\n\tconstructorBlock.addBlock( deindent`\n\t\tthis._observers = {\n\t\t\tpre: Object.create( null ),\n\t\t\tpost: Object.create( null )\n\t\t};\n\n\t\tthis._handlers = Object.create( null );\n\n\t\tthis._root = options._root;\n\t\tthis._yield = options._yield;\n\n\t\t${builders.init}\n\t` );\n\n\tbuilders.main.addBlock( deindent`\n\t\tfunction ${name} ( options ) {\n\t\t\t${constructorBlock}\n\t\t}\n\t` );\n\n\tconst sharedPath = options.shared === true ? 'svelte/shared.js' : options.shared;\n\n\tconst prototypeBase = `${name}.prototype` + ( templateProperties.methods ? `, ${generator.alias( 'template' )}.methods` : '' );\n\tconst proto = sharedPath ? `${generator.helper( 'proto' )} ` : deindent`\n\t\t{\n\t\t\t${\n\t\t\t\t[ 'get', 'fire', 'observe', 'on', 'set', '_flush' ]\n\t\t\t\t\t.map( n => `${n}: ${generator.helper( n )}` )\n\t\t\t\t\t.join( ',\\n' )\n\t\t\t}\n\t\t}`;\n\n\tbuilders.main.addBlock( `${generator.helper( 'assign' )}( ${prototypeBase}, ${proto});` );\n\n\t// TODO deprecate component.teardown()\n\tbuilders.main.addBlock( deindent`\n\t\t${name}.prototype._set = function _set ( newState ) {\n\t\t\t${builders._set}\n\t\t};\n\n\t\t${name}.prototype.teardown = ${name}.prototype.destroy = function destroy ( detach ) {\n\t\t\tthis.fire( 'destroy' );${templateProperties.ondestroy ? `\\n${generator.alias( 'template' )}.ondestroy.call( this );` : ``}\n\n\t\t\tthis._fragment.destroy( detach !== false );\n\t\t\tthis._fragment = null;\n\n\t\t\tthis._state = {};\n\t\t\tthis._torndown = true;\n\t\t};\n\t` );\n\n\tif ( sharedPath ) {\n\t\tif ( format !== 'es' ) {\n\t\t\tthrow new Error( `Components with shared helpers must be compiled to ES2015 modules (format: 'es')` );\n\t\t}\n\n\t\tconst names = Array.from( generator.uses ).sort().map( name => {\n\t\t\treturn name !== generator.alias( name ) ? `${name} as ${generator.alias( name )}` : name;\n\t\t});\n\n\t\tbuilders.main.addLineAtStart(\n\t\t\t`import { ${names.join( ', ' )} } from ${JSON.stringify( sharedPath )};`\n\t\t);\n\t} else {\n\t\tgenerator.uses.forEach( key => {\n\t\t\tconst fn = shared[ key ]; // eslint-disable-line import/namespace\n\t\t\tbuilders.main.addBlock( fn.toString().replace( /^function [^(]*/, 'function ' + generator.alias( key ) ) );\n\t\t});\n\t}\n\n\treturn generator.generate( builders.main.toString(), options, { name, format } );\n}\n\n","fileReadMetaData":{"startLine":1,"endLine":289,"totalLines":289,"remainingLines":0},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/dom/index.js"},{"status":"success","message":"\nFile successfully read, file name Component.js with file path: enc_file_88jgkl/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/server-side-rendering/visitors/Component.js\n\n**File Read Information:**\n- Lines read: 1 to 78 (78 lines)\n- Total lines in file: 78\n- Remaining lines: 0\n\nContent:\nimport flattenReference from '../../../utils/flattenReference.js';\nimport visit from '../visit.js';\n\nexport default function visitComponent ( generator, block, node ) {\n\tfunction stringify ( chunk ) {\n\t\tif ( chunk.type === 'Text' ) return chunk.data;\n\t\tif ( chunk.type === 'MustacheTag' ) {\n\t\t\tconst { snippet } = generator.contextualise( block, chunk.expression );\n\t\t\treturn '${__escape( ' + snippet + ')}';\n\t\t}\n\t}\n\n\tconst attributes = [];\n\tconst bindings = [];\n\n\tnode.attributes.forEach( attribute => {\n\t\tif ( attribute.type === 'Attribute' ) {\n\t\t\tattributes.push( attribute );\n\t\t} else if ( attribute.type === 'Binding' ) {\n\t\t\tbindings.push( attribute );\n\t\t}\n\t});\n\n\tconst props = attributes\n\t\t.map( attribute => {\n\t\t\tlet value;\n\n\t\t\tif ( attribute.value === true ) {\n\t\t\t\tvalue = `true`;\n\t\t\t} else if ( attribute.value.length === 0 ) {\n\t\t\t\tvalue = `''`;\n\t\t\t} else if ( attribute.value.length === 1 ) {\n\t\t\t\tconst chunk = attribute.value[0];\n\t\t\t\tif ( chunk.type === 'Text' ) {\n\t\t\t\t\tvalue = isNaN( chunk.data ) ? JSON.stringify( chunk.data ) : chunk.data;\n\t\t\t\t} else {\n\t\t\t\t\tconst { snippet } = generator.contextualise( block, chunk.expression );\n\t\t\t\t\tvalue = snippet;\n\t\t\t\t}\n\t\t\t} else {\n\t\t\t\tvalue = '`' + attribute.value.map( stringify ).join( '' ) + '`';\n\t\t\t}\n\n\t\t\treturn `${attribute.name}: ${value}`;\n\t\t})\n\t\t.concat( bindings.map( binding => {\n\t\t\tconst { name, keypath } = flattenReference( binding.value );\n\t\t\tconst value = block.contexts.has( name ) ? keypath : `root.${keypath}`;\n\t\t\treturn `${binding.name}: ${value}`;\n\t\t}))\n\t\t.join( ', ' );\n\n\tconst expression = node.name === ':Self' ? generator.name : generator.importedComponents.get( node.name ) || `${generator.alias( 'template' )}.components.${node.name}`;\n\n\tbindings.forEach( binding => {\n\t\tblock.addBinding( binding, expression );\n\t});\n\n\tlet open = `\\${${expression}.render({${props}}`;\n\n\tif ( node.children.length ) {\n\t\topen += `, { yield: () => \\``;\n\t}\n\n\tgenerator.append( open );\n\n\tgenerator.elementDepth += 1;\n\n\tnode.children.forEach( child => {\n\t\tvisit( generator, block, child );\n\t});\n\n\tgenerator.elementDepth -= 1;\n\n\tconst close = node.children.length ? `\\` })}` : ')}';\n\tgenerator.append( close );\n}\n\n","fileReadMetaData":{"startLine":1,"endLine":78,"totalLines":78,"remainingLines":0},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/server-side-rendering/visitors/Component.js"}]}
```

7. **Tool call: grep**
Input:
```json
{
  "pattern": "node\\.name === ':Self'|:Self",
  "searchPath": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators",
  "glob": [
    "*.js"
  ],
  "context": 8,
  "headLimit": 100,
  "outputMode": "matches",
  "toolPurpose": "- I need to find every production code path for `` within the explicit isolated checkout so the fix covers DOM and SSR behavior appropriately."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":4,"numLines":5,"pagination":{"offset":0,"limit":100,"returned":5,"total":5,"hasMore":false},"matches":[{"file":"dom/visitors/Component/Component.js","line":41,"content":"const name = block.getUniqueName( capDown( node.name === ':Self' ? generator.name : node.name ) );","contextBefore":[{"line":33,"content":"Attribute: visitAttribute,"},{"line":34,"content":"EventHandler: visitEventHandler,"},{"line":35,"content":"Binding: visitBinding,"},{"line":36,"content":"Ref: visitRef"},{"line":37,"content":"};"},{"line":38,"content":""},{"line":39,"content":"export default function visitComponent ( generator, block, state, node ) {"},{"line":40,"content":"const hasChildren = node.children.length > 0;"}],"contextAfter":[{"line":42,"content":""},{"line":43,"content":"const childState = Object.assign( {}, state, {"},{"line":44,"content":"parentNode: null"},{"line":45,"content":"});"},{"line":46,"content":""},{"line":47,"content":"const local = {"},{"line":48,"content":"name,"},{"line":49,"content":"namespace: state.namespace,"}],"matches":["node.name === ':Self'"]},{"file":"dom/visitors/Component/Component.js","line":155,"content":"const expression = node.name === ':Self' ? generator.name : generator.importedComponents.get( node.name ) || `${generator.alias( 'template' )}.components.${node.name}`;","contextBefore":[{"line":147,"content":"});"},{"line":148,"content":""},{"line":149,"content":"componentInitProperties.push( `data: ${initialData}` );"},{"line":150,"content":"} else if ( initialProps.length ) {"},{"line":151,"content":"componentInitProperties.push( `data: ${initialPropString}` );"},{"line":152,"content":"}"},{"line":153,"content":"}"},{"line":154,"content":""}],"contextAfter":[{"line":156,"content":""},{"line":157,"content":"local.create.addBlockAtStart( deindent`"},{"line":158,"content":"${statements.join( '\\n' )}"},{"line":159,"content":"var ${name} = new ${expression}({"},{"line":160,"content":"${componentInitProperties.join(',\\n')}"},{"line":161,"content":"});"},{"line":162,"content":"` );"},{"line":163,"content":""}],"matches":["node.name === ':Self'"]},{"file":"server-side-rendering/visitors/Element.js","line":15,"content":"if ( generator.components.has( node.name ) || node.name === ':Self' ) {","contextBefore":[{"line":7,"content":"':Window': visitWindow"},{"line":8,"content":"};"},{"line":9,"content":""},{"line":10,"content":"export default function visitElement ( generator, block, node ) {"},{"line":11,"content":"if ( node.name in meta ) {"},{"line":12,"content":"return meta[ node.name ]( generator, block, node );"},{"line":13,"content":"}"},{"line":14,"content":""}],"contextAfter":[{"line":16,"content":"visitComponent( generator, block, node );"},{"line":17,"content":"return;"},{"line":18,"content":"}"},{"line":19,"content":""},{"line":20,"content":"let openingTag = ` {"},{"line":23,"content":"if ( attribute.type !== 'Attribute' ) return;"}],"matches":["node.name === ':Self'"]},{"file":"server-side-rendering/visitors/Component.js","line":53,"content":"const expression = node.name === ':Self' ? generator.name : generator.importedComponents.get( node.name ) || `${generator.alias( 'template' )}.components.${node.name}`;","contextBefore":[{"line":45,"content":"})"},{"line":46,"content":".concat( bindings.map( binding => {"},{"line":47,"content":"const { name, keypath } = flattenReference( binding.value );"},{"line":48,"content":"const value = block.contexts.has( name ) ? keypath : `root.${keypath}`;"},{"line":49,"content":"return `${binding.name}: ${value}`;"},{"line":50,"content":"}))"},{"line":51,"content":".join( ', ' );"},{"line":52,"content":""}],"contextAfter":[{"line":54,"content":""},{"line":55,"content":"bindings.forEach( binding => {"},{"line":56,"content":"block.addBinding( binding, expression );"},{"line":57,"content":"});"},{"line":58,"content":""},{"line":59,"content":"let open = `\\${${expression}.render({${props}}`;"},{"line":60,"content":""},{"line":61,"content":"if ( node.children.length ) {"}],"matches":["node.name === ':Self'"]},{"file":"dom/visitors/Element/Element.js","line":33,"content":"if ( generator.components.has( node.name ) || node.name === ':Self' ) {","contextBefore":[{"line":25,"content":"Ref: visitRef"},{"line":26,"content":"};"},{"line":27,"content":""},{"line":28,"content":"export default function visitElement ( generator, block, state, node ) {"},{"line":29,"content":"if ( node.name in meta ) {"},{"line":30,"content":"return meta[ node.name ]( generator, block, node );"},{"line":31,"content":"}"},{"line":32,"content":""}],"contextAfter":[{"line":34,"content":"return visitComponent( generator, block, state, node );"},{"line":35,"content":"}"},{"line":36,"content":""},{"line":37,"content":"const name = block.getUniqueName( node.name );"},{"line":38,"content":""},{"line":39,"content":"const childState = Object.assign( {}, state, {"},{"line":40,"content":"isTopLevel: false,"},{"line":41,"content":"parentNode: name,"}],"matches":["node.name === ':Self'"]}]}
```

8. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/dom/Block.js",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to inspect the block identifier-allocation implementation in the explicit isolated checkout to determine the smallest correct deconfliction fix for a lowercase component name."
}
```
Output:
```

File successfully read, file name Block.js with file path: enc_file_88jgkl/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/dom/Block.js

**File Read Information:**
- Lines read: 1 to 144 (144 lines)
- Total lines in file: 144
- Remaining lines: 0

Content:
import CodeBuilder from '../../utils/CodeBuilder.js';
import deindent from '../../utils/deindent.js';

export default class Block {
	constructor ({ generator, name, key, expression, context, contextDependencies, contexts, indexes, params, indexNames, listNames }) {
		this.generator = generator;
		this.name = name;
		this.key = key;
		this.expression = expression;
		this.context = context;

		this.contexts = contexts;
		this.indexes = indexes;
		this.contextDependencies = contextDependencies;

		this.params = params;
		this.indexNames = indexNames;
		this.listNames = listNames;

		this.builders = {
			create: new CodeBuilder(),
			mount: new CodeBuilder(),
			update: new CodeBuilder(),
			detach: new CodeBuilder(),
			detachRaw: new CodeBuilder(),
			destroy: new CodeBuilder()
		};

		this.getUniqueName = generator.getUniqueNameMaker( params );

		// unique names
		this.component = this.getUniqueName( 'component' );
	}

	addElement ( name, renderStatement, parentNode, needsIdentifier = false ) {
		const isToplevel = !parentNode;
		if ( needsIdentifier || isToplevel ) {
			this.builders.create.addLine(
				`var ${name} = ${renderStatement};`
			);

			this.mount( name, parentNode );
		} else {
			this.builders.create.addLine( `${this.generator.helper( 'appendNode' )}( ${renderStatement}, ${parentNode} );` );
		}

		if ( isToplevel ) {
			this.builders.detach.addLine( `${this.generator.helper( 'detachNode' )}( ${name} );` );
		}
	}

	child ( options ) {
		return new Block( Object.assign( {}, this, options, { parent: this } ) );
	}

	contextualise ( expression, context, isEventHandler ) {
		return this.generator.contextualise( this, expression, context, isEventHandler );
	}

	createAnchor ( name, parentNode ) {
		const renderStatement = `${this.generator.helper( 'createComment' )}()`;
		this.addElement( name, renderStatement, parentNode, true );
	}

	mount ( name, parentNode ) {
		if ( parentNode ) {
			this.builders.create.addLine( `${this.generator.helper( 'appendNode' )}( ${name}, ${parentNode} );` );
		} else {
			this.builders.mount.addLine( `${this.generator.helper( 'insertNode' )}( ${name}, target, anchor );` );
		}
	}

	render () {
		if ( this.autofocus ) {
			this.builders.create.addLine( `${this.autofocus}.focus();` );
		}

		// minor hack – we need to ensure that any {{{triples}}} are detached
		// first, so we append normal detach statements to detachRaw
		this.builders.detachRaw.addBlock( this.builders.detach );

		if ( !this.builders.detachRaw.isEmpty() ) {
			this.builders.destroy.addBlock( deindent`
				if ( detach ) {
					${this.builders.detachRaw}
				}
			` );
		}

		const properties = new CodeBuilder();

		let localKey;
		if ( this.key ) {
			localKey = this.getUniqueName( 'key' );
			properties.addBlock( `key: ${localKey},` );
		}

		if ( this.builders.mount.isEmpty() ) {
			properties.addBlock( `mount: ${this.generator.helper( 'noop' )},` );
		} else {
			properties.addBlock( deindent`
				mount: function ( target, anchor ) {
					${this.builders.mount}
				},
			` );
		}

		if ( this.builders.update.isEmpty() ) {
			properties.addBlock( `update: ${this.generator.helper( 'noop' )},` );
		} else {
			if ( this._tmp ) this.builders.update.addBlockAtStart( `var ${this._tmp};` );
			properties.addBlock( deindent`
				update: function ( changed, ${this.params.join( ', ' )} ) {
					${this.builders.update}
				},
			` );
		}

		if ( this.builders.destroy.isEmpty() ) {
			properties.addBlock( `destroy: ${this.generator.helper( 'noop' )}` );
		} else {
			properties.addBlock( deindent`
				destroy: function ( detach ) {
					${this.builders.destroy}
				}
			` );
		}

		return deindent`
			function ${this.name} ( ${this.params.join( ', ' )}, ${this.component}${this.key ? `, ${localKey}` : ''} ) {
				${this.builders.create}

				return {
					${properties}
				};
			}
		`;
	}

	tmp () {
		if ( !this._tmp ) this._tmp = this.getUniqueName( 'tmp' );
		return this._tmp;
	}
}

```

9. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk node -e \"const s=require('./compiler/svelte.js'); const src='# {{heading}}

\\n{{#if subheading}}\\n\\n{{/if}}'; console.log(s.compile(src,{name:'component'}).code)\"",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to confirm the isolated checkout is clean and compile the exact lowercase-name reproduction against the provisioned compiler before changing production source."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 1
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk node -e "const s=require('"'"'./compiler/svelte.js'"'"'); const src='"'"'# {{heading}}

\n{{#if subheading}}\n\n{{/if}}'"'"'; console.log(s.compile(src,{name:'"'"'component'"'"'}).code)"'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
node:internal/modules/cjs/loader:1210
  throw err;
  ^

Error: Cannot find module './compiler/svelte.js'
Require stack:
- /Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/[eval]
    at Module._resolveFilename (node:internal/modules/cjs/loader:1207:15)
    at Module._load (node:internal/modules/cjs/loader:1038:27)
    at Module.require (node:internal/modules/cjs/loader:1289:19)
    at require (node:internal/modules/helpers:182:18)
    at [eval]:1:9
    at runScriptInThisContext (node:internal/vm:209:10)
    at node:internal/process/execution:118:14
    at [eval]-wrapper:6:24
    at runScript (node:internal/process/execution:101:62)
    at evalScript (node:internal/process/execution:133:3) {
  code: 'MODULE_NOT_FOUND',
  requireStack: [
    '/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/[eval]'
  ]
}

Node.js v20.20.2
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

10. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk npm run build",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": false,
      "timeoutMs": 120000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to build the compiler from the isolated checkout using its existing dependencies so I can reproduce and verify the generated-code collision."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk npm run build'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 127.

--- Output (last 4 lines, 157 chars) ---
> npm run build:main && npm run build:shared && npm run build:ssr
> rollup -c rollup/rollup.config.main.js
sh: rollup: command not found
__CMD_FINISHED__ 127
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

11. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/Generator.js",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to inspect the generator's global identifier reservation logic in the explicit isolated checkout before selecting the production fix."
}
```
Output:
```

File successfully read, file name Generator.js with file path: enc_file_88jgkl/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/Generator.js

**File Read Information:**
- Lines read: 1 to 428 (428 lines)
- Total lines in file: 428
- Remaining lines: 0

Content:
import MagicString, { Bundle } from 'magic-string';
import { walk } from 'estree-walker';
import isReference from '../utils/isReference.js';
import flattenReference from '../utils/flattenReference.js';
import globalWhitelist from '../utils/globalWhitelist.js';
import reservedNames from '../utils/reservedNames.js';
import namespaces from '../utils/namespaces.js';
import { removeNode, removeObjectKey } from '../utils/removeNode.js';
import getIntro from './shared/utils/getIntro.js';
import getOutro from './shared/utils/getOutro.js';
import processCss from './shared/processCss.js';
import annotateWithScopes from './annotateWithScopes.js';

export default class Generator {
	constructor ( parsed, source, name, options ) {
		this.parsed = parsed;
		this.source = source;
		this.name = name;
		this.options = options;

		this.imports = [];
		this.helpers = new Set();
		this.components = new Set();
		this.events = new Set();
		this.importedComponents = new Map();

		this.bindingGroups = [];

		// track which properties are needed, so we can provide useful info
		// in dev mode
		this.expectedProperties = new Set();

		this.code = new MagicString( source );
		this.css = parsed.css ? processCss( parsed, this.code ) : null;
		this.cssId = parsed.css ? `svelte-${parsed.hash}` : '';
		this.usesRefs = false;

		// allow compiler to deconflict user's `import { get } from 'whatever'` and
		// Svelte's builtin `import { get, ... } from 'svelte/shared.js'`;
		this.importedNames = new Set();
		this._aliases = new Map();
		this._usedNames = new Set();
	}

	addSourcemapLocations ( node ) {
		walk( node, {
			enter: node => {
				this.code.addSourcemapLocation( node.start );
				this.code.addSourcemapLocation( node.end );
			}
		});
	}

	alias ( name ) {
		if ( this._aliases.has( name ) ) {
			return this._aliases.get( name );
		}
		const alias = this.getUniqueName( name );
		this._aliases.set( name, alias );
		return alias;
	}

	contextualise ( block, expression, context, isEventHandler ) {
		this.addSourcemapLocations( expression );

		const usedContexts = [];
		const dependencies = [];

		const { code, helpers } = this;
		const { contextDependencies, contexts, indexes } = block;

		let scope = annotateWithScopes( expression );
		let lexicalDepth = 0;

		const self = this;

		walk( expression, {
			enter ( node, parent, key ) {
				if ( /^Function/.test( node.type ) ) lexicalDepth += 1;

				if ( node._scope ) {
					scope = node._scope;
					return;
				}

				if ( node.type === 'ThisExpression' ) {
					if ( lexicalDepth === 0 && context ) code.overwrite( node.start, node.end, context, true );
				}

				else if ( isReference( node, parent ) ) {
					const { name } = flattenReference( node );
					if ( scope.has( name ) ) return;

					if ( parent && parent.type === 'CallExpression' && node === parent.callee && helpers.has( name ) ) {
						code.prependRight( node.start, `${self.alias( 'template' )}.helpers.` );
					}

					else if ( name === 'event' && isEventHandler ) {
						// noop
					}

					else if ( contexts.has( name ) ) {
						const contextName = contexts.get( name );
						if ( contextName !== name ) {
							// this is true for 'reserved' names like `root` and `component`
							code.overwrite( node.start, node.start + name.length, contextName, true );
						}

						dependencies.push( ...contextDependencies.get( name ) );
						if ( !~usedContexts.indexOf( name ) ) usedContexts.push( name );
					}

					else if ( indexes.has( name ) ) {
						const context = indexes.get( name );
						if ( !~usedContexts.indexOf( context ) ) usedContexts.push( context );
					}

					else {
						// handle shorthand properties
						if ( parent && parent.type === 'Property' && parent.shorthand ) {
							if ( key === 'key' ) {
								code.appendLeft( node.start, `${name}: ` );
								return;
							}
						}

						if ( globalWhitelist.has( name ) ) {
							code.prependRight( node.start, `( '${name}' in root ? root.` );
							code.appendLeft( node.object ? node.object.end : node.end, ` : ${name} )` );
						} else {
							code.prependRight( node.start, `root.` );
						}

						dependencies.push( name );
						if ( !~usedContexts.indexOf( 'root' ) ) usedContexts.push( 'root' );
					}

					this.skip();
				}
			},

			leave ( node ) {
				if ( /^Function/.test( node.type ) ) lexicalDepth -= 1;
				if ( node._scope ) scope = scope.parent;
			}
		});

		dependencies.forEach( name => {
			this.expectedProperties.add( name );
		});

		return {
			dependencies,
			contexts: usedContexts,
			snippet: `[✂${expression.start}-${expression.end}✂]`,
			string: this.code.slice( expression.start, expression.end )
		};
	}

	generate ( result, options, { name, format } ) {
		if ( this.imports.length ) {
			const statements = [];

			this.imports.forEach( ( declaration, i ) => {
				if ( format === 'es' ) {
					statements.push( this.source.slice( declaration.start, declaration.end ) );
					return;
				}

				const defaultImport = declaration.specifiers.find( x => x.type === 'ImportDefaultSpecifier' || x.type === 'ImportSpecifier' && x.imported.name === 'default' );
				const namespaceImport = declaration.specifiers.find( x => x.type === 'ImportNamespaceSpecifier' );
				const namedImports = declaration.specifiers.filter( x => x.type === 'ImportSpecifier' && x.imported.name !== 'default' );

				const name = ( defaultImport || namespaceImport ) ? ( defaultImport || namespaceImport ).local.name : `__import${i}`;
				declaration.name = name; // hacky but makes life a bit easier later

				namedImports.forEach( specifier => {
					statements.push( `var ${specifier.local.name} = ${name}.${specifier.imported.name}` );
				});

				if ( defaultImport ) {
					statements.push( `${name} = ( ${name} && ${name}.__esModule ) ? ${name}['default'] : ${name};` );
				}
			});

			result = `${statements.join( '\n' )}\n\n${result}`;
		}

		const pattern = /\[✂(\d+)-(\d+)$/;

		const parts = result.split( '✂]' );
		const finalChunk = parts.pop();

		const compiled = new Bundle({ separator: '' });

		function addString ( str ) {
			compiled.addSource({
				content: new MagicString( str )
			});
		}

		const intro = getIntro( format, options, this.imports );
		if ( intro ) addString( intro );

		const { filename } = options;

		// special case — the source file doesn't actually get used anywhere. we need
		// to add an empty file to populate map.sources and map.sourcesContent
		if ( !parts.length ) {
			compiled.addSource({
				filename,
				content: new MagicString( this.source ).remove( 0, this.source.length )
			});
		}

		parts.forEach( str => {
			const chunk = str.replace( pattern, '' );
			if ( chunk ) addString( chunk );

			const match = pattern.exec( str );

			const snippet = this.code.snip( +match[1], +match[2] );

			compiled.addSource({
				filename,
				content: snippet
			});
		});

		addString( finalChunk );
		addString( '\n\n' + getOutro( format, name, options, this.imports ) );

		return {
			code: compiled.toString(),
			map: compiled.generateMap({ includeContent: true, file: options.outputFilename }),
			css: this.css
		};
	}

	getUniqueName ( name ) {
		let alias = name;
		for ( let i = 1; reservedNames.has( alias ) || this.importedNames.has( alias ) || this._usedNames.has( alias ); alias = `${name}_${i++}` );
		this._usedNames.add( alias );
		return alias;
	}

	getUniqueNameMaker ( params ) {
		const localUsedNames = new Set( params );
		return name => {
			let alias = name;
			for ( let i = 1; reservedNames.has( alias ) || this.importedNames.has( alias ) || this._usedNames.has( alias ) || localUsedNames.has( alias ); alias = `${name}_${i++}` );
			localUsedNames.add( alias );
			return alias;
		};
	}

	parseJs ( ssr ) {
		const { source } = this;
		const { js } = this.parsed;

		const imports = this.imports;
		const computations = [];
		const templateProperties = {};

		let namespace = null;
		let hasJs = !!js;

		if ( js ) {
			this.addSourcemapLocations( js.content );
			const body = js.content.body.slice(); // slice, because we're going to be mutating the original

			// imports need to be hoisted out of the IIFE
			for ( let i = 0; i  {
						this.importedNames.add( specifier.local.name );
					});
				}
			}

			const defaultExport = body.find( node => node.type === 'ExportDefaultDeclaration' );

			if ( defaultExport ) {
				defaultExport.declaration.properties.forEach( prop => {
					templateProperties[ prop.key.name ] = prop;
				});
			}

			[ 'helpers', 'events', 'components' ].forEach( key => {
				if ( templateProperties[ key ] ) {
					templateProperties[ key ].value.properties.forEach( prop => {
						this[ key ].add( prop.key.name );
					});
				}
			});

			if ( templateProperties.computed ) {
				const dependencies = new Map();

				templateProperties.computed.value.properties.forEach( prop => {
					const key = prop.key.name;
					const value = prop.value;

					const deps = value.params.map( param => param.type === 'AssignmentPattern' ? param.left.name : param.name );
					dependencies.set( key, deps );
				});

				const visited = new Set();

				function visit ( key ) {
					if ( !dependencies.has( key ) ) return; // not a computation

					if ( visited.has( key ) ) return;
					visited.add( key );

					const deps = dependencies.get( key );
					deps.forEach( visit );

					computations.push({ key, deps });
				}

				templateProperties.computed.value.properties.forEach( prop => visit( prop.key.name ) );
			}

			if ( templateProperties.namespace ) {
				const ns = templateProperties.namespace.value.value;
				namespace = namespaces[ ns ] || ns;

				removeObjectKey( this.code, defaultExport.declaration, 'namespace' );
			}

			if ( templateProperties.components ) {
				let hasNonImportedComponent = false;
				templateProperties.components.value.properties.forEach( property => {
					const key = property.key.name;
					const value = source.slice( property.value.start, property.value.end );
					if ( this.importedNames.has( value ) ) {
						this.importedComponents.set( key, value );
					} else {
						hasNonImportedComponent = true;
					}
				});
				if ( hasNonImportedComponent ) {
					// remove the specific components that were imported, as we'll refer to them directly
					Array.from( this.importedComponents.keys() ).forEach( key => {
						removeObjectKey( this.code, templateProperties.components.value, key );
					});
				} else {
					// remove the entire components portion of the export
					removeObjectKey( this.code, defaultExport.declaration, 'components' );
				}
			}

			// Remove these after version 2
			if ( templateProperties.onrender ) {
				const { key } = templateProperties.onrender;
				this.code.overwrite( key.start, key.end, 'oncreate', true );
				templateProperties.oncreate = templateProperties.onrender;
			}

			if ( templateProperties.onteardown ) {
				const { key } = templateProperties.onteardown;
				this.code.overwrite( key.start, key.end, 'ondestroy', true );
				templateProperties.ondestroy = templateProperties.onteardown;
			}

			// in an SSR context, we don't need to include events, methods, oncreate or ondestroy
			if ( ssr ) {
				if ( templateProperties.oncreate ) removeNode( this.code, defaultExport.declaration, templateProperties.oncreate );
				if ( templateProperties.ondestroy ) removeNode( this.code, defaultExport.declaration, templateProperties.ondestroy );
				if ( templateProperties.methods ) removeNode( this.code, defaultExport.declaration, templateProperties.methods );
				if ( templateProperties.events ) removeNode( this.code, defaultExport.declaration, templateProperties.events );
			}

			// now that we've analysed the default export, we can determine whether or not we need to keep it
			let hasDefaultExport = !!defaultExport;
			if ( defaultExport && defaultExport.declaration.properties.length === 0 ) {
				hasDefaultExport = false;
				removeNode( this.code, js.content, defaultExport );
			}

			// if we do need to keep it, then we need to generate a return statement
			if ( hasDefaultExport ) {
				const finalNode = body[ body.length - 1 ];
				if ( defaultExport === finalNode ) {
					// export is last property, we can just return it
					this.code.overwrite( defaultExport.start, defaultExport.declaration.start, `return ` );
				} else {
					const { declarations } = annotateWithScopes( js );
					let template = 'template';
					for ( let i = 1; declarations.has( template ); template = `template_${i++}` );

					this.code.overwrite( defaultExport.start, defaultExport.declaration.start, `var ${template} = ` );

					let i = defaultExport.start;
					while ( /\s/.test( source[ i - 1 ] ) ) i--;

					const indentation = source.slice( i, defaultExport.start );
					this.code.appendLeft( finalNode.end, `\n\n${indentation}return ${template};` );
				}
			}

			// user code gets wrapped in an IIFE
			if ( js.content.body.length ) {
				const prefix = hasDefaultExport ? `var ${this.alias( 'template' )} = (function () {` : `(function () {`;
				this.code.prependRight( js.content.start, prefix ).appendLeft( js.content.end, '}());' );
			}

			// if there's no need to include user code, remove it altogether
			else {
				this.code.remove( js.content.start, js.content.end );
				hasJs = false;
			}
		}

		return {
			computations,
			hasJs,
			namespace,
			templateProperties
		};
	}
}

```

12. **Tool call: edit_file**
Input:
```json
{
  "operations": [
    {
      "filePath": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/Generator.js",
      "originalContent": "\t\t// allow compiler to deconflict user's `import { get } from 'whatever'` and\n\t\t// Svelte's builtin `import { get, ... } from 'svelte/shared.js'`;\n\t\tthis.importedNames = new Set();\n\t\tthis._aliases = new Map();\n\t\tthis._usedNames = new Set();\n\t}\n\n\taddSourcemapLocations ( node ) {\n\t\twalk( node, {\n\t\t\tenter: node => {",
      "newContent": "\t\t// allow compiler to deconflict user's `import { get } from 'whatever'` and\n\t\t// Svelte's builtin `import { get, ... } from 'svelte/shared.js'`;\n\t\tthis.importedNames = new Set();\n\t\tthis._aliases = new Map();\n\t\tthis._usedNames = new Set([ name ]);\n\t}\n\n\taddSourcemapLocations ( node ) {\n\t\twalk( node, {\n\t\t\tenter: node => {"
    }
  ],
  "toolPurpose": "- I want to reserve the generated component constructor name in the compiler's identifier allocator so fragment parameters and locals cannot shadow a lowercase constructor referenced by ``.",
  "references": {
    "hasJiraContext": false,
    "hasFigmaContext": false
  }
}
```
Output:
```
Successfully replaced content in file Documents/running-swe-polybench1/sveltejs__svelte-464/src/generators/Generator.js
```

13. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff -- src/generators/Generator.js",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk node --check src/generators/Generator.js",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to inspect the production-only working-tree diff, validate the edited JavaScript syntax, and confirm no unintended files changed in the isolated checkout before creating the required patch."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 3
Number of Successful Commands: 3
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff -- src/generators/Generator.js'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
src/generators/Generator.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

Changes:

src/generators/Generator.js
@@ -39,7 +39,7 @@ export default class Generator {
 		// Svelte's builtin `import { get, ... } from 'svelte/shared.js'`;
 		this.importedNames = new Set();
 		this._aliases = new Map();
-		this._usedNames = new Set();
+		this._usedNames = new Set([ name ]);
 	}
 
 	addSourcemapLocations ( node ) {
  +1 -1
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk node --check src/generators/Generator.js'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 3 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
M src/generators/Generator.js__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

14. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "git --no-pager diff -- src/generators/Generator.js > /Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": false,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to write the complete unmodified raw Git diff for the single production compiler file to the exact benchmark output path; RTK is intentionally bypassed here because its compacted Git output is not a valid patch artifact."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'git --no-pager diff -- src/generators/Generator.js > /Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 1 lines, 18 chars) ---
__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

15. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git apply --numstat /Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk grep -E \"^(diff --git|--- |\\+\\+\\+ )\" /Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench1/sveltejs__svelte-464",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to verify the generated patch is valid against the current implementation change and inspect every patch file header to confirm it contains only the production compiler file and no tests or test artifacts."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 3
Number of Successful Commands: 3
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git apply --numstat /Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
1	1	src/generators/Generator.js
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 3 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk grep -E "^(diff --git|--- |\+\+\+ )" /Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
diff --git a/src/generators/Generator.js b/src/generators/Generator.js
--- a/src/generators/Generator.js
+++ b/src/generators/Generator.js
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

## Final Response

Implemented the fix and generated the requested patch.

### Fix
Reserved the compiled component constructor name in the generator’s identifier allocator. This prevents fragment parameters or locals such as `component` from shadowing a lowercase component constructor used by ``.

### Verification
- JavaScript syntax check passed.
- Patch reverse-apply validation passed.
- Patch contains only:
  - `src/generators/Generator.js`
- No tests or test artifacts are included.
- Full build could not run because the provisioned checkout lacks the `rollup` dependency.

Patch written to:

`/Users/mandixit5/Documents/running-swe-polybench1/swe-results/sveltejs__svelte-464.patch`

---
