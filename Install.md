Rhodonite can be installed in the following two ways

## Using npm repository

Rhodonite can be installed using npm.

### Installing Rhodonite using npm

You can install Rhodonite from a terminal with the following command.

```bash
$ npm install rhodonite
```

### Coding example when used with webpack

You can import and use Rhodonite from JavaScript/TypeScript files under the `src` directory.
In this case, Rhodonite is used as CommonJS.

Here is an example using TypeScript

```ts
// main.ts
import Rn from 'rhodonite'; // use as CommonJS

document.body.onload = async function load() {
  const gl = await Rn.System.init({
    approach: Rn.ProcessApproach.UniformWebGL1,
    canvas: document.getElementById('world') as HTMLCanvasElement,
  });

  // loading 3D models, draw calls, etc.
}
````

### Using as an ESModule

You can also use it as an ESModule. The following is an example in TypeScript.

```
<! -- index.html -->
...
<script type="module" src="main.js">
...
``.

````ts
// main.ts
import Rn from 'rhodonite/dist/esm/index.js'; // use as ESModule

document.body.onload = async function load() {
  const gl = await Rn.System.init({
    approach: Rn.ProcessApproach.UniformWebGL1,
    canvas: document.getElementById('world') as HTMLCanvasElement,
  });

  // loading 3D models, draw calls, etc.
}
````

```
// tsconfig.json
{
  ...
  "compilerOptions": {
    "module": "ESNext",
    ...
  }
  ...
}
```

## How to use the runtime in the GitHub repository

In this method, you copy the Rhodonite runtime (the js file for execution) to the project folder where you want to deploy it, and refer to it for use.

### Copy the Rhodonite runtime

There is a `dist` directory in the Rhodonite GitHub repository.
Clone the repository and do build, Rhodonite runtime will be generated under the dist directory.

! [dist_dir](https://user-images.githubusercontent.com/3821214/161363331-ff417948-228b-460e-a11a-2cc8481f6df0.png)

Or, the CI (automated test) result page ([https://github.com/actnwit/RhodoniteTS/actions/workflows/test.yml](https://github.com/actnwit/RhodoniteTS/ actions/workflows/test.yml)).
! [image](https://user-images.githubusercontent.com/3821214/161414183-1d070606-771a-47e4-b5c3-330bcd5170d9.png)

Copy `rhodonite.js` in the `dist` directory or its minify version `rhodonite.min.js` under the project folder. The following example uses `rhodonite.js`, but you can replace it with `rhodonite.min.js`.

### Coding example using JavaScript

By referring to `rhodonite.js` from the html file, you can use Rhodonite from the Rn property of the global object (window).

For example, suppose your project folder is configured as shown in the following image.

! [use_runtime_directory](https://user-images.githubusercontent.com/3821214/161363360-26add3ca-54b2-4173-bf2c-aeb4add8168e.png)

In this case, you can use Rhodonite from ``index.html` as follows.

```html:index.html
<body>
  <canvas id="world"></canvas>
  <script src=". /rhodonite.js"></script>
  <script>
    document.body.onload = async function load() {
      const gl = await Rn.System.init({
        approach: Rn.ProcessApproach.UniformWebGL1,
        canvas: document.getElementById('world'),
      });

      // loading 3D model, draw call, etc.
    }
  </script>
</body>
````

