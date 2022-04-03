Rhodonite can be installed in the following two ways

## Using npm repository

Rhodonite can also be installed using npm. This is a prerequisite to use and knowledgable about Rhodonite in combination with a module bundler such as webpack or Browserify.

### Installing Rhodonite with npm

Rhodonite can be installed from a terminal with the following command

```bash
$ npm install rhodonite
```

### Coding example when used with webpack

Rhodonite can be imported and used from JavaScript/TypeScript files under the `src` directory. The following is an example using TypeScript.

```ts:main.ts
import Rn from 'rhodonite';

document.body.onload = async function load() {
  await Rn.ModuleManager.getInstance().loadModule('webgl');
  await Rn.ModuleManager.getInstance().loadModule('pbr');
  const system = Rn.System.getInstance();
  const gl = system.setProcessApproachAndCanvas(Rn.ProcessApproach.UniformWebGL1, document.getElementById('world') as HTMLCanvasElement);

  // loading 3D models, draw calls, etc.
}
````

## How to use runtime in GitHub repository

In this method, the Rhodonite runtime (js file for execution) is copied to the project folder where you want to install it, and then it is referenced for use.

### Copy the Rhodonite Runtime

There is a `dist` directory in the Rhodonite GitHub repository.
Clone the repository and build will generate the Rhodonite runtime under the dist directory.

! [dist_dir](https://user-images.githubusercontent.com/3821214/161363331-ff417948-228b-460e-a11a-2cc8481f6df0.png)

Or, you can also visit the CI (automated testing) results page ([https://github.com/actnwit/RhodoniteTS/actions/workflows/test.yml](https://github.com/actnwit/RhodoniteTS/ You can also Zip download the contents of the dist folder from the Artifact column of the link where the test was successful in actions/workflows/test.yml).
! [image](https://user-images.githubusercontent.com/3821214/161414183-1d070606-771a-47e4-b5c3-330bcd5170d9.png)

Copy `rhodonite.js` in the `dist` directory or its minify version `rhodonite.min.js` under the project folder. In the following, we will deal with an example using `rhodonite.js`, but you can replace it with `rhodonite.min.js` without any problem.

### Coding example using JavaScript

By referencing `rhodonite.js` from the html file, you can use Rhodonite from the Rn property of the global object.

For example, suppose your project folder is configured as shown in the following image.

! [use_runtime_directory](https://user-images.githubusercontent.com/3821214/161363360-26add3ca-54b2-4173-bf2c-aeb4add8168e.png)

In this case, you can use Rhodonite from `index.html` as follows

```html:index.html
<body>
  <canvas id="world"></canvas>
  <script src=". /rhodonite.js"></script>
  <script>
    document.body.onload = async function load() {
      await Rn.ModuleManager.getInstance().loadModule('webgl');
      await Rn.ModuleManager.getInstance().loadModule('pbr');
      const system = Rn.System.getInstance();
      const gl = system.setProcessApproachAndCanvas(Rn.ProcessApproach.UniformWebGL1, document.getElementById('world'));

      // loading 3D models, draw calls, etc.
    }
  </script>
</body>
````

