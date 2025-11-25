# Three.js Inspector Guide

A comprehensive guide to the built-in Inspector for debugging and profiling WebGPU applications.

---

## Overview

The Three.js Inspector is a powerful debugging and profiling panel that provides:

- **Real-time Performance Monitoring** - FPS, CPU/GPU timing breakdown
- **Console Integration** - Captures Three.js logs, warnings, and errors
- **Parameter Controls** - Dynamic GUI for runtime property tweaking
- **Node Viewer** - Visual inspection of TSL shader node outputs

---

## Quick Start

```javascript
import * as THREE from 'three/webgpu';
import { Inspector } from 'three/addons/inspector/Inspector.js';

// Create renderer
const renderer = new THREE.WebGPURenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Attach inspector (auto-appends to renderer's parent)
renderer.inspector = new Inspector();
```

The inspector panel appears at the bottom-left of the screen with an FPS counter toggle button.

---

## Architecture

### Class Hierarchy

```
InspectorBase (src/renderers/common/)
    └── RendererInspector (examples/jsm/inspector/)
            └── Inspector (examples/jsm/inspector/)
```

### File Structure

```
examples/jsm/inspector/
├── Inspector.js              # Main user-facing class
├── RendererInspector.js      # Frame/timing tracking
├── tabs/
│   ├── Performance.js        # FPS, CPU/GPU graphs
│   ├── Console.js            # Message logging
│   ├── Parameters.js         # Dynamic GUI controls
│   └── Viewer.js             # Node visualization
└── ui/
    ├── Profiler.js           # Container panel
    ├── Tab.js                # Tab base class
    ├── List.js               # Hierarchical lists
    ├── Item.js               # List items
    ├── Graph.js              # SVG graphs
    ├── Values.js             # Input controls
    ├── Style.js              # CSS injection
    └── utils.js              # Helpers

src/
├── renderers/common/
│   └── InspectorBase.js      # Base class with lifecycle hooks
└── nodes/core/
    └── InspectorNode.js      # TSL integration
```

---

## Tabs

### 1. Performance Tab

Displays real-time performance metrics:

| Metric | Description |
|--------|-------------|
| **FPS** | Frames per second (averaged over 1 second) |
| **CPU** | JavaScript execution time per frame |
| **GPU** | GPU execution time (requires timestamp-query) |
| **Misc** | Idle time (frame time - render time) |

**Hierarchical Breakdown:**
- Individual `renderer.render()` calls
- Compute shader dispatches
- Nested operations with parent tracking

**Graph Visualization:**
- Real-time SVG graphs for CPU/GPU/Total
- Updates every 20ms (configurable)

### 2. Console Tab

Captures all Three.js console output:

```javascript
// These are automatically captured:
console.log('Info message');    // Blue info icon
console.warn('Warning');        // Yellow warning icon
console.error('Error');         // Red error icon
```

**Features:**
- Filter by message type (info/warn/error)
- Text search filtering
- Up to 200 messages cached
- Color-coded by severity

### 3. Parameters Tab

Create dynamic GUI controls at runtime:

```javascript
const params = {
  color: '#ff0000',
  intensity: 1.0,
  enabled: true,
  mode: 'normal'
};

// Create parameter group
const gui = renderer.inspector.createParameters('My Settings');

// Add controls
gui.addColor(params, 'color').onChange((value) => {
  material.color.set(value);
});

gui.addSlider(params, 'intensity', 0, 2, 0.01).onChange((value) => {
  light.intensity = value;
});

gui.addBoolean(params, 'enabled').onChange((value) => {
  mesh.visible = value;
});

gui.addSelect(params, 'mode', ['normal', 'wireframe', 'points']).onChange((value) => {
  // Handle mode change
});

gui.addButton('Reset', () => {
  // Reset action
});

// Nested folders
const advanced = gui.addFolder('Advanced');
advanced.addNumber(params, 'precision', 0.001, 1);
```

**Supported Control Types:**

| Method | Description |
|--------|-------------|
| `addColor(obj, prop)` | Color picker |
| `addSlider(obj, prop, min, max, step)` | Range slider |
| `addNumber(obj, prop, min, max)` | Numeric input |
| `addBoolean(obj, prop)` | Checkbox toggle |
| `addSelect(obj, prop, options)` | Dropdown selector |
| `addButton(label, callback)` | Action button |
| `addFolder(name)` | Nested group |

### 4. Viewer Tab

Visualize TSL shader node outputs in real-time:

```javascript
import { texture, uv, normalWorld } from 'three/tsl';

// Inspect any TSL node with .toInspector()
const normalMap = texture(normalTexture, uv()).toInspector('Normal Map');
const worldNormal = normalWorld.toInspector('World Normal');

// Use in material
material.normalNode = normalMap;
```

**Features:**
- 140x140 preview canvas per node
- Organized by path/namespace
- Real-time updates
- Supports vec3/vec4 outputs

---

## TSL Integration

### InspectorNode

Wrap any TSL node for inspection:

```javascript
import { inspector } from 'three/tsl';

// Method 1: Using .toInspector() chain
const result = someNode
  .mul(2)
  .add(offset)
  .toInspector('My Calculation');

// Method 2: Using inspector() function
const inspected = inspector(someNode, 'Node Name');

// Method 3: With callback for context-specific behavior
const withCallback = inspector(someNode, 'Name', (node) => {
  // Called when rendering in inspector context
  return node.mul(debugScale);
});
```

### Real-World Example

```javascript
import {
  texture, uv, normalWorld, viewportSharedTexture,
  vec3, mix, smoothstep
} from 'three/tsl';

// Complex shader with multiple inspectable nodes
const albedo = texture(albedoMap, uv()).toInspector('Albedo');
const normal = texture(normalMap, uv()).toInspector('Normal Map');
const roughness = texture(roughnessMap, uv()).r.toInspector('Roughness');

const fresnel = smoothstep(0, 1, normalWorld.dot(viewDir))
  .toInspector('Fresnel');

const reflection = viewportSharedTexture(reflectionUV)
  .toInspector('Reflection');

const finalColor = mix(albedo, reflection, fresnel)
  .toInspector('Final Color');

material.colorNode = finalColor;
```

---

## Lifecycle Hooks

The inspector hooks into the renderer lifecycle:

```javascript
class InspectorBase {
  // Called once during renderer.init()
  init() {}

  // Called at frame start
  begin() {}

  // Called at frame end
  finish() {}

  // Called for each inspected node
  inspect(node) {}

  // Render operation tracking
  beginRender(uid, scene, camera, renderTarget) {}
  finishRender(uid) {}

  // Compute operation tracking
  beginCompute(uid, computeNode) {}
  finishCompute(uid) {}

  // Texture operations
  copyTextureToTexture(srcTexture, dstTexture) {}
  copyFramebufferToTexture(framebufferTexture) {}
}
```

---

## GPU Timestamp Queries

The inspector uses WebGPU timestamp queries for accurate GPU timing:

```javascript
// Automatically enabled when inspector is attached
renderer.backend.trackTimestamp = true;

// Check if available
if (renderer.hasFeature('timestamp-query')) {
  console.log('GPU timing available');
} else {
  console.log('GPU timing not supported');
}
```

**Requirements:**
- WebGPU backend (not WebGL2)
- `timestamp-query` device feature
- Async resolution (1 frame delay)

**Without timestamp-query:**
- GPU timing shows `-` (not available)
- CPU timing still works

---

## Frame Statistics

The inspector tracks detailed frame statistics:

```javascript
// Internal frame structure
{
  frameId: 123,
  startTime: 1000.5,      // performance.now()
  finishTime: 1016.8,
  deltaTime: 16.3,        // Time since last frame
  miscellaneous: 2.1,     // Idle time

  children: [             // Top-level operations
    {
      name: 'Scene',
      cpu: 5.2,
      gpu: 8.4,
      children: [...]     // Nested operations
    }
  ],

  renders: [...],         // All render calls
  computes: [...]         // All compute calls
}
```

**Statistics Averaging:**
- Averages over last N frames (N = current FPS)
- Smooths out frame-to-frame variance
- Ignores invalid/zero values

---

## UI Features

### Panel Controls

- **Toggle Button** - Shows FPS counter, click to expand
- **Resize Handle** - Drag to adjust panel height
- **Maximize** - Double-click header or use button
- **Tab Switching** - Click tabs to switch views

### Display Cycles

```javascript
// Text updates every 250ms
displayCycle.text.duration = 0.25;

// Graph updates every 20ms
displayCycle.graph.duration = 0.02;
```

### Frame History

- Maximum 512 frames stored
- Older frames automatically removed
- Frame lookup by ID for async resolution

---

## Complete Example

```javascript
import * as THREE from 'three/webgpu';
import { Inspector } from 'three/addons/inspector/Inspector.js';
import {
  texture, uv, normalWorld, time,
  sin, cos, vec3, mix
} from 'three/tsl';

// Setup
const renderer = new THREE.WebGPURenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Attach inspector
renderer.inspector = new Inspector();

// Create parameters
const params = {
  waveSpeed: 1.0,
  waveHeight: 0.5,
  waterColor: '#0066ff',
  foamColor: '#ffffff',
  showFoam: true
};

const gui = renderer.inspector.createParameters('Water');
gui.addSlider(params, 'waveSpeed', 0.1, 5, 0.1);
gui.addSlider(params, 'waveHeight', 0, 2, 0.1);
gui.addColor(params, 'waterColor');
gui.addColor(params, 'foamColor');
gui.addBoolean(params, 'showFoam');

// Create material with inspectable nodes
const material = new THREE.NodeMaterial();

const waveOffset = sin(time.mul(params.waveSpeed))
  .mul(params.waveHeight)
  .toInspector('Wave Offset');

const baseColor = vec3(params.waterColor)
  .toInspector('Base Color');

const foam = texture(foamTexture, uv())
  .toInspector('Foam');

const finalColor = mix(baseColor, foam, foamAmount)
  .toInspector('Final Color');

material.colorNode = finalColor;

// Scene
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000);
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);

// Render loop
function animate() {
  renderer.render(scene, camera);
}
renderer.setAnimationLoop(animate);
```

---

## Limitations

| Limitation | Description |
|------------|-------------|
| **WebGPU Required** | Full features require WebGPU backend |
| **WebGL2 Support** | Limited - no GPU timing or node viewer |
| **Timestamp Queries** | Requires device feature support |
| **Node Inspection** | Only with WebGPU backend |
| **Frame History** | Limited to 512 frames |

---

## Browser Support

| Browser | WebGPU | Timestamp Queries |
|---------|--------|-------------------|
| Chrome 113+ | Yes | Yes |
| Edge 113+ | Yes | Yes |
| Firefox | Experimental | Varies |
| Safari 17+ | Yes | Limited |

---

## Tips & Best Practices

1. **Use descriptive names** for `.toInspector()` calls
2. **Group related parameters** with `addFolder()`
3. **Monitor GPU time** for performance bottlenecks
4. **Use the Viewer** to debug complex shader math
5. **Check Console** for Three.js warnings/errors
6. **Disable in production** - inspector adds overhead

```javascript
// Production build check
if (import.meta.env.DEV) {
  renderer.inspector = new Inspector();
}
```

---

## Source Files

- [Inspector.js](examples/jsm/inspector/Inspector.js) - Main class
- [RendererInspector.js](examples/jsm/inspector/RendererInspector.js) - Frame tracking
- [InspectorBase.js](src/renderers/common/InspectorBase.js) - Base class
- [InspectorNode.js](src/nodes/core/InspectorNode.js) - TSL integration
