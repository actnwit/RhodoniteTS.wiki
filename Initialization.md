Initialization of Rhodonite is simple and consists of two main steps

- Load the required dynamic modules.
- Initialization of WebGL

## Load required modules

Rhodonite utilizes Code Splitting (separating code as modules and loading them dynamically as needed) with the Webpack bundler.
Therefore, all modules required for application development must first be processed for module loading.

WebGL-related processing is also separated as a module, so you must load at least the `webgl` module in effect.

```javascript
// Load the WebGL module
await Rn.ModuleManager.getInstance().loadModule('webgl');
```

If you want to display glTF2, etc., you will need to load the `pbr` module as well, as it needs to support physics-based rendering.

```javascript
// load WebGL module
await Rn.ModuleManager.getInstance().loadModule('webgl');
// load PBR (physics-based rendering) module
await Rn.ModuleManager.getInstance().loadModule('pbr');
```

## Initialize WebGL

Next, initialize WebGL.
Rn.System.getInstance() to obtain an instance of the System class (only one exists), and then
In system.setProcessApproachAndCanvas method, specify the process approach and the Canvas to draw to.

Depending on which process approach is chosen, WebGL's internal processing will differ.
For the latest Rhodonite we recommend FastestWebGL2.

```javascript
const system = Rn.System.getInstance();
const gl = system.setProcessApproachAndCanvas(Rn.ProcessApproach.UniformWebGL1, document.getElementById('world'));
```

### List of Process Approaches

| Type | Characteristics | WebGL version that works |
|:-----------|------------|:------------:|
| UniformWebGL1 | Uniform variables are used to pass shader parameters; suitable for troubleshooting because you can check the parameters passed to the uniform variables in e.g. specter.js. | WebGL1 |
| UniformWebGL2 | Uniform variables are used to pass shader parameters; this is suitable for troubleshooting because you can check the parameters to be passed to the uniform variables in e.g. spector.js. | UniformWebGL2 | Uniform variable is used to pass shader parameters.
| FastestWebGL1 | Uses floating-point textures for passing shader parameters. This allows a large number of parameters to be passed, making it suitable for mobile devices. On the other hand, performance may be degraded when rendering at high resolutions. | WebGL1 |
| FastestWebGL2 | Uses floating-point textures for passing shader parameters. This allows a large number of parameters to be passed, making it suitable for mobile devices. On the other hand, there are cases of performance degradation when rendering at high resolutions. WebGL2 | WebGL2 | WebGL2 | WebGL2

## Summary

The following is a summary of the code up to this point.

```typescript
// Load the WebGL module
await Rn.ModuleManager.getInstance().loadModule('webgl');
// load PBR (physics-based rendering) module
await Rn.ModuleManager.getInstance().loadModule('pbr');

const system = Rn.System.getInstance();
// Set up System (specify process approach and pass the canvas)
const gl = system.setProcessApproachAndCanvas(Rn.ProcessApproach.UniformWebGL1, document.getElementById('world'));
```

Rhodonite initialization is now complete. Now it is time to create 3D data by writing the necessary data in code or importing it from a file such as glTF, etc., and pass it to the process method of System via an Expression instance for rendering. The specific method is explained on the next page.
