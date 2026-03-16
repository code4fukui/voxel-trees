# voxel-trees
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

Standalone generator for various types of voxel trees.

Based on [voxel-forest](https://github.com/substack/voxel-forest) by @substack.

## Features
- Generates different types of voxel trees, including "subspace", "guybrush", and "fractal" styles
- Customizable tree parameters such as height, radius, bark and leaf blocks
- Pluggable "setBlock" function to interface with a voxel engine or other system

## Usage

Install the package:

```
npm install voxel-trees
```

Then use the `tree` function to generate a tree:

```javascript
import tree from "voxel-trees";

tree({
  position: { x: 0, y: 0, z: 0 },
  setBlock: (pos, type) => {
    console.log("set", pos, type);
  },
  treeType: "fractal",
});
```

## License
This project is licensed under the [MIT License](LICENSE).
