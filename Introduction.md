## What is Rhodonite?

Rhodonite is a web3D library written in TypeScript.

## Rhodonite Features

### Component Oriented

　It employs a component-oriented design, which is also seen in the Unity game engine.
By having entities, which are entities in the 3D space, carry various components, "objects" are given functions.

　A component is a minimal unit of various functions that gives an "object" capabilities and is represented by a TypeScript class.
　
　Components, which are the unit of functionality, are mounted on entities, which are the containers, to increase their functionality.

　This approach is superior to classical class inheritance programming in terms of flexibility and code maintainability. It is the predominant design approach in today's game engines.

### Blittable Memory Architecture

　Each member variable of Rhodonite's component classes is memory contiguous.

　Rhodonite first obtains a huge ArrayBuffer memory pool and assigns memory from that pool to each field member of the component.
　Each field member is memory contiguous across entities (potentially taking other memory layouts), which helps improve CPU cache memory hit rates.
 
　In addition, this huge memory pool can be sent to the GPU as textures all at once before rendering, and multiple meshes can be drawn as instances for fast scene rendering.
　The shaders obtain the location and material information from the texture where each entity is drawn. This is called the blittable memory architecture in Rhodonite.

　In WebGL, updating uniform variables is always a major performance bottleneck.
　The blittable memory architecture avoids this bottleneck by sending all data to the GPU at once as a texture without using setUniform.

　This mechanism provides particularly high performance when a large number of geometry batches must be drawn (instance drawing) with a relatively small number of polygons.
　Even in the case of non-instanced rendering, the system avoids heavy setUniform-type processing, resulting in higher performance in many cases than with normal rendering methods.

　It is also suitable for cases where shaders must access complex and large amounts of data, such as in games.
　
### Rhodonite Introduction

 The following Listing 1-1 shows the minimum code for polygon display in Rhodonite at this time.

````javascript
async function main() {
    // Load the WebGL module
    await Rn.ModuleManager.getInstance().loadModule('webgl');

    // Obtain System instance and specify the drawing processing method (UniformWebGL1 in this case) and the canvas to draw to
    const system = Rn.System.getInstance();
    const gl = system.setProcessApproachAndCanvas(Rn.ProcessApproach.UniformWebGL2, document.getElementById('world'));

    // Create Component-loaded Entity
    const firstEntity = EntityHelper.createMesh();

    // create vertex data
    const indices = new Float32Array([
        0, 1, 3, 3, 1, 2
    ]);

    const positions = new Float32Array([
        -1.5, -0.5, 0.0,
        -0.5, -0.5, 0.0,
        -0.5, 0.5, 0.0,
        -1.5, 0.5, 0.0
    ]);

    const colors = new Float32Array([
        0.0, 1.0, 1.0,
        1.0, 1.0, 0.0,
        1.0, 0.0, 0.0, 0.0,
        0.0, 0.0, 1.0
    ]);

    // Create Primitive object with vertex data
    const primitive = Primitive.createPrimitive({
        indices: indices,
        attributeCompositionTypes: [CompositionType.Vec3, CompositionType.Vec3],
        attributeSemantics: [VertexAttribute.Position, VertexAttribute.Color0],
        attributes: [positions, colors],
        material: void 0,
        primitiveMode: PrimitiveMode.Triangles
    });

    // Add Primitive to Entity's Mesh component
    const meshComponent = firstEntity.getMesh();
    meshComponent.addPrimitive(primitive);


    // Drawing.
    // The existence of an Entity is internally known by Rhodonite when it is created, so there is no need for the programmer to explicitly register the Entity in the system.
    const draw = function(time) {
        system.processAuto();
        requestAnimationFrame(draw);
    }

    draw();
}
````
List 1-1

 The design of the Primitive class is designed to conceptually fit the glTF2 format.
