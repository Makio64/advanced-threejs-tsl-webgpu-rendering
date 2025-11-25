# Three.js TSL (Three Shading Language) Node System Guide

A comprehensive guide to leveraging the TSL node system for creating advanced shaders, materials, and visual effects.

---

## Table of Contents

1. [Introduction to TSL](#1-introduction-to-tsl)
2. [Getting Started](#2-getting-started)
3. [Core Concepts](#3-core-concepts)
4. [Data Types & Constructors](#4-data-types--constructors)
5. [Built-in Accessors & Uniforms](#5-built-in-accessors--uniforms)
6. [Texture Nodes](#6-texture-nodes)
7. [Mathematical Operations](#7-mathematical-operations)
8. [Color & Display Operations](#8-color--display-operations)
9. [Control Flow](#9-control-flow)
10. [Creating Custom Functions](#10-creating-custom-functions)
11. [Material Node Properties](#11-material-node-properties)
12. [Compute Shaders](#12-compute-shaders)
13. [Storage Buffers & Instanced Arrays](#13-storage-buffers--instanced-arrays)
14. [Post-Processing Effects](#14-post-processing-effects)
15. [Advanced Patterns](#15-advanced-patterns)
16. [Complete Examples](#16-complete-examples)
17. [Performance Tips](#17-performance-tips)
18. [Quick Reference](#18-quick-reference)

---

## 1. Introduction to TSL

TSL (Three Shading Language) is Three.js's node-based shader system that allows you to create GPU shaders using JavaScript. Instead of writing GLSL/WGSL directly, you compose shader logic using chainable node objects that compile to optimized GPU code.

### Key Benefits

- **JavaScript-native**: Write shaders in familiar JavaScript syntax
- **Type-safe**: Automatic type inference and conversion
- **Composable**: Build complex effects from simple building blocks
- **Cross-platform**: Compiles to both WGSL (WebGPU) and GLSL (WebGL)
- **Optimized**: Automatic caching, variable reuse, and dead code elimination

### When to Use TSL

- Custom material effects (procedural textures, special shading)
- Post-processing effects (bloom, blur, color grading)
- Compute shaders (particle systems, physics simulations)
- Dynamic geometry modification
- Real-time procedural generation

---

## 2. Getting Started

### Basic Import

```javascript
// Import everything from TSL
import * as TSL from 'three/tsl';

// Or import specific functions
import {
  Fn, uniform, float, vec2, vec3, vec4,
  color, texture, uv, time,
  positionLocal, normalWorld
} from 'three/tsl';
```

### Your First TSL Material

```javascript
import * as THREE from 'three';
import { color, uv, sin, time } from 'three/tsl';

// Create a material with TSL nodes
const material = new THREE.MeshBasicNodeMaterial();

// Animate color based on UV and time
material.colorNode = color(
  sin(uv().x.mul(10).add(time)),      // Red channel
  sin(uv().y.mul(10).add(time.mul(1.5))), // Green channel
  0.5                                      // Blue channel
);

const mesh = new THREE.Mesh(geometry, material);
```

---

## 3. Core Concepts

### Nodes and Method Chaining

Everything in TSL is a node. Nodes can be combined using method chaining:

```javascript
// Method chaining example
const result = positionWorld
  .add(offset)           // Add offset
  .mul(scale)            // Multiply by scale
  .normalize()           // Normalize the vector
  .toVar('myPosition');  // Store in a variable
```

### Automatic Type Inference

TSL automatically infers types based on operations:

```javascript
const a = float(1.0);        // float
const b = vec3(1, 2, 3);     // vec3
const c = a.mul(b);          // vec3 (float * vec3 = vec3)
const d = b.dot(b);          // float (dot product returns scalar)
```

### Variables with toVar()

Use `toVar()` to create reusable shader variables:

```javascript
// Without toVar() - expression recalculated each use
const expensive = noise(position.mul(10));
material.colorNode = expensive.add(expensive); // Calculated twice!

// With toVar() - calculated once, reused
const cached = noise(position.mul(10)).toVar('noiseValue');
material.colorNode = cached.add(cached); // Calculated once
```

### Varyings for Vertex-to-Fragment Data

```javascript
import { varying, vec3, positionLocal } from 'three/tsl';

// Create varying in vertex shader
const vPosition = varying(vec3(), 'vPosition');

// Assign in vertex context
material.positionNode = Fn(() => {
  vPosition.assign(positionLocal);
  return positionLocal;
})();

// Use in fragment shader
material.colorNode = vPosition.normalize();
```

---

## 4. Data Types & Constructors

### Scalar Types

```javascript
import { float, int, uint, bool } from 'three/tsl';

const f = float(1.5);      // float
const i = int(-42);        // int
const u = uint(100);       // uint
const b = bool(true);      // bool
```

### Vector Types

```javascript
import { vec2, vec3, vec4, ivec2, ivec3, ivec4, uvec2, uvec3, uvec4 } from 'three/tsl';

// Float vectors
const v2 = vec2(1.0, 2.0);
const v3 = vec3(1.0, 2.0, 3.0);
const v4 = vec4(1.0, 2.0, 3.0, 4.0);

// Integer vectors
const iv2 = ivec2(1, 2);
const iv3 = ivec3(1, 2, 3);

// Unsigned integer vectors
const uv2 = uvec2(1, 2);

// Construct from other vectors
const v3FromV2 = vec3(v2, 1.0);        // vec3(v2.x, v2.y, 1.0)
const v4FromV3 = vec4(v3, 1.0);        // vec4(v3.x, v3.y, v3.z, 1.0)
```

### Matrix Types

```javascript
import { mat2, mat3, mat4 } from 'three/tsl';

const m3 = mat3(
  1, 0, 0,
  0, 1, 0,
  0, 0, 1
);

// Transform a vector
const transformed = m3.mul(vec3(1, 2, 3));
```

### Color Type

```javascript
import { color } from 'three/tsl';

// Multiple ways to create colors
const red = color(0xff0000);           // Hex
const green = color('#00ff00');        // CSS hex string
const blue = color(0, 0, 1);           // RGB components
const fromThree = color(new THREE.Color('purple')); // THREE.Color
```

### Swizzling

Access and rearrange vector components:

```javascript
const v = vec4(1, 2, 3, 4);

// Single component access
v.x;  // 1
v.y;  // 2
v.z;  // 3
v.w;  // 4

// Alternative names (color)
v.r;  // Same as .x
v.g;  // Same as .y
v.b;  // Same as .z
v.a;  // Same as .w

// Multi-component swizzle
v.xy;   // vec2(1, 2)
v.xyz;  // vec3(1, 2, 3)
v.zyx;  // vec3(3, 2, 1) - reversed
v.xxxx; // vec4(1, 1, 1, 1) - repeated
```

---

## 5. Built-in Accessors & Uniforms

### Position Accessors

```javascript
import {
  positionGeometry,      // Raw vertex position attribute
  positionLocal,         // Local/object space position
  positionWorld,         // World space position
  positionView,          // View/camera space position
  positionWorldDirection // Direction from camera to vertex (world space)
} from 'three/tsl';

// Example: World-space gradient
material.colorNode = positionWorld.y.mul(0.1).fract();
```

### Normal Accessors

```javascript
import {
  normalGeometry,        // Raw normal attribute
  normalLocal,           // Local space normal
  normalWorld,           // World space normal
  normalView,            // View space normal
  normalFlat             // Flat shading normal (computed from derivatives)
} from 'three/tsl';

// Example: Normal-based coloring
material.colorNode = normalWorld.mul(0.5).add(0.5);
```

### Tangent & Bitangent

```javascript
import {
  tangentGeometry,       // Raw tangent attribute
  tangentLocal,          // Local space tangent
  tangentView,           // View space tangent
  tangentWorld,          // World space tangent
  bitangentView,         // View space bitangent
  bitangentWorld         // World space bitangent
} from 'three/tsl';
```

### UV Coordinates

```javascript
import { uv } from 'three/tsl';

// Primary UV channel
const mainUV = uv();

// Additional UV channels
const secondUV = uv(1);
const thirdUV = uv(2);

// UV manipulation
const scaledUV = uv().mul(2);
const animatedUV = uv().add(time.mul(0.1));
```

### Time & Animation

```javascript
import { time, deltaTime, frameId } from 'three/tsl';

// time - seconds since start (float)
const pulse = sin(time.mul(2));

// deltaTime - time since last frame (float)
const velocity = direction.mul(deltaTime);

// frameId - current frame number (uint)
const evenFrame = frameId.mod(2).equal(0);
```

### Camera Properties

```javascript
import {
  cameraPosition,              // World space camera position
  cameraNear,                  // Near plane distance
  cameraFar,                   // Far plane distance
  cameraViewMatrix,            // View matrix
  cameraWorldMatrix,           // Camera world matrix
  cameraProjectionMatrix,      // Projection matrix
  cameraProjectionMatrixInverse,
  cameraNormalMatrix
} from 'three/tsl';

// Example: Distance from camera
const dist = positionWorld.sub(cameraPosition).length();
```

### Screen & Viewport

```javascript
import {
  screenUV,           // Normalized screen coordinates [0-1]
  screenSize,         // Viewport size in pixels
  screenCoordinate,   // Pixel coordinates with DPR
  screenDPR           // Device pixel ratio
} from 'three/tsl';

// Example: Vignette effect
const vignette = screenUV.sub(0.5).length().mul(2);
```

### Material Properties

```javascript
import {
  materialColor,
  materialOpacity,
  materialRoughness,
  materialMetalness,
  materialEmissive,
  materialAlphaTest
} from 'three/tsl';

// Access and modify material properties
const adjustedRoughness = materialRoughness.mul(0.5);
```

---

## 6. Texture Nodes

### Basic Texture Sampling

```javascript
import { texture, uv } from 'three/tsl';

const colorMap = new THREE.TextureLoader().load('diffuse.jpg');

// Basic sampling with default UVs
const color = texture(colorMap);

// Custom UV coordinates
const scaledColor = texture(colorMap, uv().mul(2));

// With explicit mip level
const blurredColor = texture(colorMap).level(4);

// With LOD bias
const biasedColor = texture(colorMap).bias(2);
```

### Texture Methods

```javascript
const tex = texture(myTexture);

// Sampling methods
tex.sample(customUV);           // Sample at specific UV
tex.level(mipLevel);            // Explicit mip level
tex.bias(lodBias);              // LOD bias
tex.grad(dFdx, dFdy);           // Gradient-based sampling
tex.compare(depthValue);        // Shadow comparison
tex.offset(texelOffset);        // Texel offset

// Texture info
tex.size();                     // Get texture dimensions (uvec2)
tex.size(mipLevel);             // Dimensions at specific mip
```

### Cube Textures

```javascript
import { cubeTexture, reflectVector } from 'three/tsl';

const envMap = new THREE.CubeTextureLoader().load([...]);

// Sample with reflection vector
material.envMapNode = cubeTexture(envMap, reflectVector);

// With blur level for roughness
material.envMapNode = cubeTexture(envMap).level(roughness.mul(8));
```

### 3D Textures

```javascript
import { texture3D } from 'three/tsl';

const volumeTexture = new THREE.Data3DTexture(data, width, height, depth);

// Sample with 3D coordinates
const volumeSample = texture3D(volumeTexture, vec3(u, v, w));
```

### Storage Textures (Compute)

```javascript
import { storageTexture, textureStore, instanceIndex } from 'three/tsl';

const outputTexture = new THREE.StorageTexture(width, height);

// Write to texture in compute shader
const computeShader = Fn(() => {
  const x = instanceIndex.mod(width);
  const y = instanceIndex.div(width);
  const uv = uvec2(x, y);

  const computedColor = vec4(/* compute something */);

  textureStore(storageTexture(outputTexture), uv, computedColor).toWriteOnly();
})().compute(width * height);
```

### Texture Utilities

```javascript
import {
  textureSize,    // Get texture dimensions
  maxMipLevel,    // Get maximum mip level
  textureBicubic  // High-quality bicubic filtering
} from 'three/tsl';

// Get texture size
const size = textureSize(myTexture); // uvec2

// Bicubic sampling for smoother results
const smoothSample = textureBicubic(myTexture, 1.0);
```

### Special Texture Types

```javascript
import {
  normalMap,              // Apply normal mapping
  bumpMap,                // Height-based normal perturbation
  viewportTexture,        // Capture framebuffer
  viewportDepthTexture,   // Capture depth buffer
  pmremTexture            // Pre-filtered environment maps
} from 'three/tsl';

// Normal mapping
material.normalNode = normalMap(normalTexture, float(1.0));

// Bump mapping from height
material.normalNode = bumpMap(heightTexture, float(0.05));

// Screen capture for post-processing
const screenCapture = viewportTexture(screenUV);
```

### UV Manipulation

```javascript
import {
  rotateUV,         // Rotate UVs around center
  spherizeUV,       // Spherical distortion
  equirectUV,       // Direction to equirectangular UVs
  matcapUV,         // Matcap texture coordinates
  spritesheetUV,    // Animated sprite sheets
  triplanarTexture  // Triplanar projection
} from 'three/tsl';

// Rotate UVs by 45 degrees around center
const rotated = rotateUV(uv(), Math.PI / 4, vec2(0.5));

// Triplanar mapping (avoids UV stretching)
const triplanar = triplanarTexture(
  texture(texX),
  texture(texY),
  texture(texZ),
  float(1.0),        // scale
  positionLocal,
  normalLocal
);

// Sprite sheet animation (6x6 grid, frame 0-35)
const spriteUV = spritesheetUV(uvec2(6, 6), uv(), frameIndex);
```

---

## 7. Mathematical Operations

### Basic Arithmetic

```javascript
import { add, sub, mul, div, mod, negate } from 'three/tsl';

// Function style
const sum = add(a, b, c);      // a + b + c
const diff = sub(a, b);        // a - b
const prod = mul(a, b, c);     // a * b * c
const quot = div(a, b);        // a / b
const remainder = mod(a, b);   // a % b

// Method chaining (preferred)
const result = a.add(b).mul(c).sub(d);

// Special operations
a.negate();      // -a
a.oneMinus();    // 1 - a
a.reciprocal();  // 1 / a
```

### Comparison Operators

```javascript
import {
  equal, notEqual,
  lessThan, greaterThan,
  lessThanEqual, greaterThanEqual
} from 'three/tsl';

// Returns bool node
a.equal(b);           // a == b
a.notEqual(b);        // a != b
a.lessThan(b);        // a < b
a.greaterThan(b);     // a > b
a.lessThanEqual(b);   // a <= b
a.greaterThanEqual(b); // a >= b
```

### Logical Operators

```javascript
import { and, or, not, xor } from 'three/tsl';

// Combine boolean conditions
condition1.and(condition2);    // &&
condition1.or(condition2);     // ||
condition.not();               // !
condition1.xor(condition2);    // ^^
```

### Math Functions

```javascript
// Single input
a.abs();           // Absolute value
a.sign();          // Sign (-1, 0, or 1)
a.floor();         // Floor
a.ceil();          // Ceiling
a.round();         // Round
a.fract();         // Fractional part
a.sqrt();          // Square root
a.inverseSqrt();   // 1/sqrt(x)

// Trigonometry
a.sin();
a.cos();
a.tan();
a.asin();
a.acos();
a.atan();          // atan(y) or atan(y, x)

// Exponential
a.exp();           // e^x
a.exp2();          // 2^x
a.log();           // Natural log
a.log2();          // Base 2 log
a.pow(b);          // a^b

// Angle conversion
a.radians();       // Degrees to radians
a.degrees();       // Radians to degrees
```

### Vector Operations

```javascript
// Vector math
v.length();              // Vector length
v.lengthSq();            // Squared length (faster)
v.normalize();           // Unit vector
v.dot(other);            // Dot product
v.cross(other);          // Cross product (vec3 only)
v.distance(other);       // Euclidean distance
v.reflect(normal);       // Reflection
v.refract(normal, ior);  // Refraction

// Derivatives (fragment shader only)
v.dFdx();                // Partial derivative in x
v.dFdy();                // Partial derivative in y
v.fwidth();              // abs(dFdx) + abs(dFdy)
```

### Range & Interpolation

```javascript
import { clamp, saturate, mix, smoothstep, step, remap } from 'three/tsl';

// Clamping
clamp(value, min, max);    // Clamp to range
saturate(value);           // Clamp to [0, 1]

// Linear interpolation
mix(a, b, t);              // a + (b - a) * t

// Step functions
step(edge, x);             // x < edge ? 0 : 1
smoothstep(edge0, edge1, x); // Smooth interpolation

// Remapping
remap(value, inLow, inHigh, outLow, outHigh);
remapClamp(value, inLow, inHigh, outLow, outHigh); // With clamping
```

### Min/Max

```javascript
import { min, max } from 'three/tsl';

// Multiple arguments supported
min(a, b);
min(a, b, c, d);
max(a, b);
max(a, b, c, d);

// Method style
a.min(b);
a.max(b);
```

### Constants

```javascript
import { PI, TWO_PI, HALF_PI, EPSILON, INFINITY } from 'three/tsl';

const angle = time.mul(TWO_PI);  // Full rotation per second
```

---

## 8. Color & Display Operations

### Color Adjustments

```javascript
import {
  grayscale,
  saturation,
  vibrance,
  hue,
  luminance,
  posterize
} from 'three/tsl';

// Convert to grayscale
const gray = grayscale(colorNode);

// Adjust saturation (1.0 = unchanged)
const saturated = saturation(colorNode, 1.5);

// Adjust vibrance (preserves skin tones better than saturation)
const vibrant = vibrance(colorNode, 0.5);

// Hue rotation (in radians)
const shifted = hue(colorNode, PI);

// Get luminance value
const lum = luminance(colorNode);

// Posterize (reduce color levels)
const poster = posterize(colorNode, 8);
```

### Blend Modes

```javascript
import {
  blendBurn,
  blendDodge,
  blendScreen,
  blendOverlay,
  blendColor
} from 'three/tsl';

const blended = blendScreen(baseColor, blendColor);
```

### Tone Mapping

```javascript
import {
  toneMapping,
  linearToneMapping,
  reinhardToneMapping,
  cineonToneMapping,
  acesFilmicToneMapping,
  agxToneMapping,
  neutralToneMapping
} from 'three/tsl';

// Apply specific tone mapping
const mapped = acesFilmicToneMapping(hdrColor, exposure);

// Or use renderer's tone mapping setting
const autoMapped = toneMapping(THREE.ACESFilmicToneMapping, exposure, hdrColor);
```

### Color Space Conversion

```javascript
import {
  workingToColorSpace,
  colorSpaceToWorking,
  sRGBTransferEOTF,  // sRGB to linear
  sRGBTransferOETF   // Linear to sRGB
} from 'three/tsl';

// Convert from working space to display
const displayColor = workingToColorSpace(linearColor, THREE.SRGBColorSpace);

// Convert from sRGB to linear
const linearColor = sRGBTransferEOTF(srgbColor);
```

### Depth Operations

```javascript
import {
  depth,
  linearDepth,
  viewZToOrthographicDepth,
  viewZToPerspectiveDepth,
  perspectiveDepthToViewZ
} from 'three/tsl';

// Current fragment depth
const fragDepth = depth;

// Linear depth normalized [0-1]
const linear = linearDepth(viewZ, cameraNear, cameraFar);
```

---

## 9. Control Flow

### Conditional Statements

```javascript
import { If, select } from 'three/tsl';

// If-ElseIf-Else blocks
If(condition, () => {
  // Execute if true
  result.assign(valueA);
}).ElseIf(otherCondition, () => {
  // Execute if first false, this true
  result.assign(valueB);
}).Else(() => {
  // Execute if all false
  result.assign(valueC);
});

// Ternary selection (simpler cases)
const result = select(condition, valueIfTrue, valueIfFalse);

// Method style
const result = condition.select(valueIfTrue, valueIfFalse);
```

### Switch Statements

```javascript
import { Switch } from 'three/tsl';

Switch(intValue)
  .Case(0, () => {
    result.assign(red);
  })
  .Case(1, 2, () => {  // Multiple values
    result.assign(green);
  })
  .Default(() => {
    result.assign(blue);
  });
```

### Loops

```javascript
import { Loop, Continue, Break } from 'three/tsl';

// Fixed iteration loop
Loop(10, ({ i }) => {
  // i is the loop index (0-9)
  sum.addAssign(array.element(i));
});

// Loop with break/continue
Loop(100, ({ i }) => {
  If(skipCondition, () => {
    Continue();
  });

  If(exitCondition, () => {
    Break();
  });

  // Process item
});

// Nested loops
Loop(width, ({ i }) => {
  Loop(height, ({ i: j }) => {
    // Access both i and j
  });
});
```

### Discard

```javascript
import { Discard } from 'three/tsl';

// Discard fragment conditionally
If(alpha.lessThan(0.5), () => {
  Discard();
});

// Or inline
Discard(alpha.lessThan(0.5));
```

---

## 10. Creating Custom Functions

### Basic Function Definition

```javascript
import { Fn, float, vec3 } from 'three/tsl';

// Simple function
const doubleValue = Fn(([value]) => {
  return value.mul(2);
});

// Use it
const result = doubleValue(float(5)); // Returns 10
```

### Functions with Multiple Parameters

```javascript
const customMix = Fn(([a, b, t]) => {
  return a.mul(t.oneMinus()).add(b.mul(t));
});

const blended = customMix(color1, color2, float(0.5));
```

### Functions with Type Layout

```javascript
// Explicitly define parameter and return types
const addVectors = Fn(([a, b]) => {
  return a.add(b);
}).setLayout({
  name: 'addVectors',
  type: 'vec3',
  inputs: [
    { name: 'a', type: 'vec3' },
    { name: 'b', type: 'vec3' }
  ]
});
```

### Functions with Local Variables

```javascript
const complexFunction = Fn(([input]) => {
  // Create local variables
  const temp = input.mul(2).toVar('temp');
  const squared = temp.mul(temp).toVar('squared');

  // Use conditional logic
  If(squared.greaterThan(100), () => {
    temp.assign(float(10));
  });

  return temp;
});
```

### Recursive-Style Patterns

```javascript
// Fractal Brownian Motion example
const fbm = Fn(([position, octaves, lacunarity, gain]) => {
  const value = float(0).toVar('value');
  const amplitude = float(1).toVar('amplitude');
  const frequency = float(1).toVar('frequency');

  Loop(octaves, () => {
    const noiseVal = noise(position.mul(frequency));
    value.addAssign(noiseVal.mul(amplitude));
    frequency.mulAssign(lacunarity);
    amplitude.mulAssign(gain);
  });

  return value;
});
```

### Inline Functions for Material Setup

```javascript
const material = new THREE.MeshStandardNodeMaterial();

material.colorNode = Fn(() => {
  const baseColor = texture(diffuseMap).toVar();
  const detail = texture(detailMap, uv().mul(10)).toVar();

  return baseColor.mul(detail);
})();

material.normalNode = Fn(() => {
  const mainNormal = normalMap(normalTexture);
  const detailNormal = normalMap(detailNormalTexture, float(0.5));

  return blendNormals(mainNormal, detailNormal);
})();
```

---

## 11. Material Node Properties

### Available Node Properties

```javascript
const material = new THREE.MeshPhysicalNodeMaterial();

// Color/Albedo
material.colorNode = vec3(1, 0, 0);

// Normal modification
material.normalNode = normalMap(normalTexture);

// PBR properties
material.roughnessNode = float(0.5);
material.metalnessNode = float(0.8);

// Ambient occlusion
material.aoNode = texture(aoMap).r;

// Emission
material.emissiveNode = color(0xff0000).mul(emissiveStrength);

// Opacity/Alpha
material.opacityNode = float(0.5);
material.alphaNode = texture(alphaMap).r;

// Clearcoat
material.clearcoatNode = float(1.0);
material.clearcoatRoughnessNode = float(0.1);
material.clearcoatNormalNode = normalMap(clearcoatNormalMap);

// Sheen
material.sheenNode = color(0xffffff);
material.sheenRoughnessNode = float(0.5);

// Iridescence
material.iridescenceNode = float(1.0);
material.iridescenceIORNode = float(1.5);
material.iridescenceThicknessNode = float(400);

// Anisotropy
material.anisotropyNode = float(1.0);

// Transmission
material.transmissionNode = float(0.9);
material.thicknessNode = float(1.0);
material.attenuationColorNode = color(0x00ff00);
material.attenuationDistanceNode = float(1.0);

// Vertex modification
material.positionNode = positionLocal.add(displacement);

// Final output modification
material.outputNode = Fn(() => {
  // Modify final color after all lighting
  return output.mul(tintColor);
})();
```

### Sprite Materials

```javascript
const material = new THREE.SpriteNodeMaterial();

material.colorNode = texture(spriteTexture);
material.opacityNode = texture(spriteTexture).a;
material.positionNode = /* custom billboard logic */;
material.rotationNode = time; // Rotate over time
material.scaleNode = vec2(1, 1);
```

### Points Materials

```javascript
const material = new THREE.PointsNodeMaterial();

material.colorNode = vertexColor();
material.sizeNode = float(10);
material.sizeAttenuation = true;
```

### Line Materials

```javascript
const material = new THREE.LineBasicNodeMaterial();

material.colorNode = positionLocal.y.remap(-1, 1, 0, 1);
material.opacityNode = float(0.5);
```

---

## 12. Compute Shaders

### Basic Compute Setup

```javascript
import { Fn, instanceIndex, float, storage } from 'three/tsl';

// Create storage buffer
const count = 1000;
const positionBuffer = new THREE.StorageBufferAttribute(count, 4);
const positionStorage = storage(positionBuffer, 'vec4', count);

// Define compute shader
const computeShader = Fn(() => {
  const position = positionStorage.element(instanceIndex);

  // Modify position
  position.x.addAssign(0.01);
  position.y.assign(sin(position.x.mul(10)));
})().compute(count);

// Execute in render loop
renderer.compute(computeShader);
```

### Texture Computation

```javascript
import { storageTexture, textureStore, uvec2 } from 'three/tsl';

const width = 512;
const height = 512;
const outputTexture = new THREE.StorageTexture(width, height);

const computeTexture = Fn(() => {
  const x = instanceIndex.mod(width);
  const y = instanceIndex.div(width);
  const coords = uvec2(x, y);

  // Compute color based on coordinates
  const u = float(x).div(width);
  const v = float(y).div(height);
  const computedColor = vec4(u, v, sin(time), 1);

  textureStore(storageTexture(outputTexture), coords, computedColor).toWriteOnly();
})().compute(width * height);
```

### Particle System

```javascript
import { instancedArray, instanceIndex, If } from 'three/tsl';

const particleCount = 10000;

// Create storage arrays
const positions = instancedArray(particleCount, 'vec3');
const velocities = instancedArray(particleCount, 'vec3');

// Initialize particles
const initCompute = Fn(() => {
  const i = instanceIndex;
  const pos = positions.element(i);
  const vel = velocities.element(i);

  // Random initial position
  pos.x.assign(hash(i).mul(2).sub(1));
  pos.y.assign(hash(i.add(1000)).mul(2).sub(1));
  pos.z.assign(hash(i.add(2000)).mul(2).sub(1));

  // Random velocity
  vel.assign(vec3(0, -0.01, 0));
})().compute(particleCount);

// Update particles
const updateCompute = Fn(() => {
  const i = instanceIndex;
  const pos = positions.element(i);
  const vel = velocities.element(i);

  // Apply gravity
  vel.y.subAssign(0.0001);

  // Update position
  pos.addAssign(vel);

  // Respawn if below ground
  If(pos.y.lessThan(-1), () => {
    pos.y.assign(1);
    vel.y.assign(0);
  });
})().compute(particleCount);

// Use in render loop
renderer.compute(initCompute); // Once
// Per frame:
renderer.compute(updateCompute);
```

---

## 13. Storage Buffers & Instanced Arrays

### Creating Storage Buffers

```javascript
import { storage, instancedArray, attribute } from 'three/tsl';

// From StorageBufferAttribute
const buffer = new THREE.StorageBufferAttribute(new Float32Array(count * 3), 3);
const storageNode = storage(buffer, 'vec3', count);

// Instanced array (simpler API)
const positions = instancedArray(count, 'vec3');
const colors = instancedArray(count, 'vec4');
const matrices = instancedArray(count, 'mat4');
```

### Accessing Elements

```javascript
// In compute shader
const computeShader = Fn(() => {
  // Access by index
  const pos = positions.element(instanceIndex);
  const color = colors.element(instanceIndex);

  // Read values
  const x = pos.x;

  // Write values
  pos.x.assign(newX);
  pos.addAssign(velocity);

  // Whole element assignment
  pos.assign(vec3(0, 0, 0));
})().compute(count);
```

### Using in Materials

```javascript
// Access storage data in vertex shader
const material = new THREE.MeshBasicNodeMaterial();

material.positionNode = Fn(() => {
  const customPos = positions.element(instanceIndex);
  return customPos;
})();

material.colorNode = Fn(() => {
  return colors.element(instanceIndex).rgb;
})();
```

### Indirect Draw

```javascript
import { indirectStorageBuffer } from 'three/tsl';

// Create indirect buffer for variable instance count
const indirectBuffer = new THREE.IndirectStorageBufferAttribute(4);
indirectBuffer.array[0] = vertexCount;
indirectBuffer.array[1] = instanceCount;
indirectBuffer.array[2] = 0; // firstVertex
indirectBuffer.array[3] = 0; // firstInstance

// Use with instanced mesh
mesh.count = indirectBuffer;
```

---

## 14. Post-Processing Effects

### Basic Post-Processing Setup

```javascript
import { pass, PostProcessing } from 'three/tsl';
import { bloom, dof } from 'three/addons/tsl/display/BloomNode.js';

// Create post-processing
const postProcessing = new THREE.PostProcessing(renderer);

// Scene pass
const scenePass = pass(scene, camera);

// Chain effects
postProcessing.outputNode = scenePass
  .pipe(bloom({ strength: 0.5, threshold: 0.8 }))
  .pipe(dof({ focus: 10, aperture: 0.025, maxblur: 0.01 }));

// In render loop
postProcessing.render();
```

### Custom Post-Processing Effect

```javascript
import { Fn, screenUV, passTexture, uniform, vec4, sin, time } from 'three/tsl';

const customEffect = Fn(([inputTexture]) => {
  // Distort UVs
  const distortedUV = screenUV.add(
    vec2(sin(screenUV.y.mul(20).add(time)), 0).mul(0.01)
  );

  // Sample with distorted UVs
  const color = passTexture(inputTexture, distortedUV);

  // Add vignette
  const vignette = screenUV.sub(0.5).length().mul(2);
  const vignetteColor = color.mul(vignette.oneMinus().pow(0.5));

  return vignetteColor;
});

// Apply to pass
const scenePass = pass(scene, camera);
postProcessing.outputNode = customEffect(scenePass);
```

### Available Post-Processing Nodes

```javascript
// From three/addons/tsl/display/
import { BloomNode } from 'three/addons/tsl/display/BloomNode.js';
import { DepthOfFieldNode } from 'three/addons/tsl/display/DepthOfFieldNode.js';
import { GaussianBlurNode } from 'three/addons/tsl/display/GaussianBlurNode.js';
import { ChromaticAberrationNode } from 'three/addons/tsl/display/ChromaticAberrationNode.js';
import { FilmNode } from 'three/addons/tsl/display/FilmNode.js';
import { OutlineNode } from 'three/addons/tsl/display/OutlineNode.js';
import { SSGINode } from 'three/addons/tsl/display/SSGINode.js';
import { SSRNode } from 'three/addons/tsl/display/SSRNode.js';
import { GTAONode } from 'three/addons/tsl/display/GTAONode.js';
import { FXAANode } from 'three/addons/tsl/display/FXAANode.js';
import { TRAANode } from 'three/addons/tsl/display/TRAANode.js';
import { Lut3DNode } from 'three/addons/tsl/display/Lut3DNode.js';
```

---

## 15. Advanced Patterns

### Procedural Noise

```javascript
import { mx_noise_float, mx_noise_vec3, hash, triNoise3D } from 'three/tsl';

// MaterialX noise functions
const noise1D = mx_noise_float(position.mul(scale));
const noise3D = mx_noise_vec3(position.mul(scale));

// Simple hash
const random = hash(instanceIndex);

// Tri-noise (animated)
const animatedNoise = triNoise3D(position, speed, time);

// FBM (Fractal Brownian Motion)
const fbm = Fn(([pos, octaves]) => {
  const value = float(0).toVar();
  const amplitude = float(1).toVar();
  const frequency = float(1).toVar();
  const p = pos.toVar();

  Loop(octaves, () => {
    value.addAssign(mx_noise_float(p.mul(frequency)).mul(amplitude));
    frequency.mulAssign(2);
    amplitude.mulAssign(0.5);
  });

  return value;
});
```

### Procedural Textures

```javascript
import { checker } from 'three/tsl';

// Checkerboard pattern
const checkerPattern = checker(uv().mul(10));

// Gradient
const gradient = uv().x;

// Circular pattern
const circle = uv().sub(0.5).length().step(0.25);

// Stripes
const stripes = sin(uv().x.mul(50)).step(0);

// Voronoi-like
const voronoi = Fn(([p, scale]) => {
  const scaled = p.mul(scale).toVar();
  const cell = scaled.floor();
  const local = scaled.fract();

  const minDist = float(1).toVar();

  Loop(3, ({ i }) => {
    Loop(3, ({ i: j }) => {
      const neighbor = vec2(i.sub(1), j.sub(1));
      const point = hash(cell.add(neighbor).mul(127.1).add(311.7));
      const diff = neighbor.add(point).sub(local);
      minDist.assign(min(minDist, diff.length()));
    });
  });

  return minDist;
});
```

### Vertex Displacement

```javascript
const material = new THREE.MeshStandardNodeMaterial();

material.positionNode = Fn(() => {
  // Get noise based on position
  const noiseValue = mx_noise_float(
    positionLocal.mul(noiseScale).add(time.mul(0.5))
  );

  // Displace along normal
  const displacement = normalLocal.mul(noiseValue.mul(displacementStrength));

  return positionLocal.add(displacement);
})();

// Update normal to match displacement
material.normalNode = Fn(() => {
  // Compute gradient of noise for normal adjustment
  const eps = float(0.001);
  const p = positionLocal.mul(noiseScale).add(time.mul(0.5));

  const nx = mx_noise_float(p.add(vec3(eps, 0, 0))).sub(
    mx_noise_float(p.sub(vec3(eps, 0, 0)))
  );
  const ny = mx_noise_float(p.add(vec3(0, eps, 0))).sub(
    mx_noise_float(p.sub(vec3(0, eps, 0)))
  );
  const nz = mx_noise_float(p.add(vec3(0, 0, eps))).sub(
    mx_noise_float(p.sub(vec3(0, 0, eps)))
  );

  const gradient = vec3(nx, ny, nz).normalize();
  return normalLocal.sub(gradient.mul(displacementStrength)).normalize();
})();
```

### Custom Lighting

```javascript
// Toon shading
const toonLighting = Fn(([normal, lightDir, steps]) => {
  const intensity = normal.dot(lightDir).max(0);
  const quantized = intensity.mul(steps).floor().div(steps);
  return quantized;
});

// Rim lighting
const rimLight = Fn(([normal, viewDir, power, color]) => {
  const rim = normal.dot(viewDir).oneMinus().pow(power);
  return color.mul(rim);
});

// Fresnel effect
const fresnel = Fn(([normal, viewDir, power]) => {
  return normal.dot(viewDir).oneMinus().pow(power);
});
```

### Animated Materials

```javascript
// Scrolling texture
material.colorNode = texture(myTexture, uv().add(vec2(time.mul(0.1), 0)));

// Pulsing emission
material.emissiveNode = color(0xff0000).mul(sin(time.mul(2)).mul(0.5).add(0.5));

// Dissolve effect
const dissolve = Fn(([threshold]) => {
  const noise = mx_noise_float(positionLocal.mul(10));
  If(noise.lessThan(threshold), () => {
    Discard();
  });

  // Edge glow
  const edgeWidth = 0.1;
  const edge = smoothstep(threshold.sub(edgeWidth), threshold, noise);
  return mix(baseColor, edgeColor, edge);
});
```

---

## 16. Complete Examples

### Example 1: Hologram Material

```javascript
import * as THREE from 'three';
import {
  Fn, uniform, float, vec3, vec4, color,
  sin, time, uv, normalWorld, positionWorld,
  cameraPosition, fresnel, mix, fract
} from 'three/tsl';

const hologramMaterial = new THREE.MeshBasicNodeMaterial({
  transparent: true,
  side: THREE.DoubleSide,
  depthWrite: false,
  blending: THREE.AdditiveBlending
});

// Uniforms
const hologramColor = uniform(color(0x00ffff));
const scanlineSpeed = uniform(float(2));
const scanlineCount = uniform(float(50));
const fresnelPower = uniform(float(2));
const glitchStrength = uniform(float(0.02));

hologramMaterial.colorNode = Fn(() => {
  // Fresnel rim effect
  const viewDir = cameraPosition.sub(positionWorld).normalize();
  const fresnelValue = normalWorld.dot(viewDir).oneMinus().pow(fresnelPower);

  // Scanlines
  const scanline = sin(uv().y.mul(scanlineCount).add(time.mul(scanlineSpeed)))
    .mul(0.5).add(0.5);

  // Glitch offset
  const glitch = fract(sin(time.mul(100)).mul(43758.5453)).mul(glitchStrength);

  // Combine
  const intensity = fresnelValue.mul(scanline).add(glitch);

  return vec4(hologramColor.mul(intensity), intensity.mul(0.8));
})();
```

### Example 2: Water Surface

```javascript
import * as THREE from 'three';
import {
  Fn, uniform, float, vec2, vec3, vec4,
  texture, normalMap, sin, cos, time, uv,
  positionWorld, cameraPosition, reflectVector,
  cubeTexture, mix, fresnel
} from 'three/tsl';

const waterMaterial = new THREE.MeshPhysicalNodeMaterial({
  transparent: true,
  roughness: 0.1,
  metalness: 0.0
});

const waveSpeed = uniform(float(0.5));
const waveScale = uniform(float(10));
const waveStrength = uniform(float(0.1));

// Animated normal map
waterMaterial.normalNode = Fn(() => {
  const animatedUV1 = uv().add(vec2(time.mul(waveSpeed), 0));
  const animatedUV2 = uv().add(vec2(0, time.mul(waveSpeed).mul(0.7)));

  const normal1 = normalMap(normalTexture, float(1), animatedUV1.mul(waveScale));
  const normal2 = normalMap(normalTexture, float(1), animatedUV2.mul(waveScale.mul(0.5)));

  return normal1.add(normal2).normalize();
})();

// Fresnel-based transparency
waterMaterial.opacityNode = Fn(() => {
  const viewDir = cameraPosition.sub(positionWorld).normalize();
  const fresnelValue = fresnel(normalWorld, viewDir, float(5));
  return mix(float(0.3), float(0.9), fresnelValue);
})();
```

### Example 3: Particle Galaxy

```javascript
import * as THREE from 'three';
import {
  Fn, instanceIndex, float, vec2, vec3, vec4,
  sin, cos, time, hash, mix, color, uniform,
  range, uv, TWO_PI
} from 'three/tsl';

const particleCount = 50000;

const galaxyMaterial = new THREE.SpriteNodeMaterial({
  transparent: true,
  depthWrite: false,
  blending: THREE.AdditiveBlending
});

const innerColor = uniform(color('#ff6030'));
const outerColor = uniform(color('#1b3984'));
const branches = uniform(float(5));
const spin = uniform(float(1));
const randomness = uniform(float(0.2));

galaxyMaterial.positionNode = Fn(() => {
  // Use range for per-instance variation
  const radiusRatio = range(0, 1);
  const radius = radiusRatio.pow(1.5).mul(5);

  // Spiral angle
  const branchAngle = range(0, branches).floor().mul(TWO_PI.div(branches));
  const spinAngle = radius.mul(spin);
  const angle = branchAngle.add(spinAngle).add(time.mul(0.1));

  // Base position on spiral
  const x = cos(angle).mul(radius);
  const z = sin(angle).mul(radius);

  // Add randomness
  const randomOffset = range(vec3(-1), vec3(1))
    .mul(randomness)
    .mul(radiusRatio);

  return vec3(x, 0, z).add(randomOffset);
})();

galaxyMaterial.colorNode = Fn(() => {
  const radiusRatio = range(0, 1);

  // Color gradient from center to edge
  const baseColor = mix(innerColor, outerColor, radiusRatio);

  // Fade based on distance from sprite center
  const dist = uv().sub(0.5).length();
  const alpha = float(0.1).div(dist).sub(0.2).clamp(0, 1);

  return vec4(baseColor, alpha.mul(radiusRatio.oneMinus().add(0.2)));
})();

// Create particle system
const geometry = new THREE.PlaneGeometry(0.1, 0.1);
const particles = new THREE.InstancedMesh(geometry, galaxyMaterial, particleCount);
```

---

## 17. Performance Tips

### 1. Use toVar() for Repeated Expressions

```javascript
// Bad - calculated multiple times
material.colorNode = noise(pos).add(noise(pos).mul(2));

// Good - calculated once
const n = noise(pos).toVar();
material.colorNode = n.add(n.mul(2));
```

### 2. Prefer Built-in Functions

```javascript
// Bad - manual implementation
const len = sqrt(v.x.mul(v.x).add(v.y.mul(v.y)).add(v.z.mul(v.z)));

// Good - use built-in
const len = v.length();
```

### 3. Minimize Texture Samples

```javascript
// Bad - sample same texture multiple times
const r = texture(tex).r;
const g = texture(tex).g;
const b = texture(tex).b;

// Good - sample once
const sample = texture(tex).toVar();
const r = sample.r;
const g = sample.g;
const b = sample.b;
```

### 4. Use Appropriate Data Types

```javascript
// Use int/uint for indices
const idx = instanceIndex;  // uint

// Use float for continuous values
const t = time;  // float

// Avoid unnecessary conversions
const i = int(idx);  // Unnecessary if already uint
```

### 5. Optimize Loops

```javascript
// Unroll small, fixed loops when possible
// The compiler often does this automatically

// For variable iterations, minimize work inside
Loop(count, ({ i }) => {
  // Move calculations outside loop if they don't depend on i
});
```

### 6. Use Compute for Heavy Workloads

```javascript
// Move heavy per-instance calculations to compute shaders
// Instead of per-vertex in the render pass
const computePositions = Fn(() => {
  // Heavy physics simulation
})().compute(count);
```

---

## 18. Quick Reference

### Common Imports

```javascript
// Core
import { Fn, uniform, float, int, vec2, vec3, vec4, color } from 'three/tsl';

// Control flow
import { If, Loop, Break, Continue, Discard, Switch } from 'three/tsl';

// Geometry
import { positionLocal, positionWorld, normalWorld, uv, tangent } from 'three/tsl';

// Time/Animation
import { time, deltaTime, frameId } from 'three/tsl';

// Camera
import { cameraPosition, cameraNear, cameraFar } from 'three/tsl';

// Textures
import { texture, cubeTexture, normalMap, bumpMap } from 'three/tsl';

// Screen
import { screenUV, screenSize, screenCoordinate } from 'three/tsl';

// Compute
import { instanceIndex, instancedArray, storage } from 'three/tsl';

// Math
import { sin, cos, mix, clamp, smoothstep, step, pow, sqrt } from 'three/tsl';

// Noise
import { mx_noise_float, hash } from 'three/tsl';
```

### Material Node Properties Cheat Sheet

| Property | Type | Description |
|----------|------|-------------|
| `colorNode` | vec3/vec4 | Base color/albedo |
| `normalNode` | vec3 | Surface normal |
| `roughnessNode` | float | Surface roughness |
| `metalnessNode` | float | Metallic factor |
| `emissiveNode` | vec3 | Self-illumination |
| `aoNode` | float | Ambient occlusion |
| `opacityNode` | float | Transparency |
| `alphaNode` | float | Alpha mask |
| `positionNode` | vec3 | Vertex position |
| `outputNode` | vec4 | Final color output |

### Method Chaining Quick Reference

```javascript
// Math
.add() .sub() .mul() .div() .mod() .pow()
.abs() .sign() .floor() .ceil() .round() .fract()
.sin() .cos() .tan() .asin() .acos() .atan()
.sqrt() .exp() .log()

// Vector
.length() .normalize() .dot() .cross()
.distance() .reflect() .refract()

// Range
.clamp() .saturate() .mix() .smoothstep() .step()
.min() .max() .remap()

// Comparison
.equal() .notEqual() .lessThan() .greaterThan()

// Logic
.and() .or() .not() .select()

// Conversion
.toVar() .toVarying() .toAttribute()

// Swizzle
.x .y .z .w .xy .xyz .xyzw
.r .g .b .a .rgb .rgba
```

---

## Source Files Reference

| Category | Location |
|----------|----------|
| TSL Core | `src/nodes/tsl/TSLCore.js` |
| Accessors | `src/nodes/accessors/` |
| Math Nodes | `src/nodes/math/` |
| Display Nodes | `src/nodes/display/` |
| Utility Nodes | `src/nodes/utils/` |
| Lighting Nodes | `src/nodes/lighting/` |
| Procedural | `src/nodes/procedural/` |
| GPGPU/Compute | `src/nodes/gpgpu/` |
| Post-Processing | `examples/jsm/tsl/display/` |

---

This guide covers the essential features of TSL. For more advanced use cases, explore the Three.js examples and source code directly.
