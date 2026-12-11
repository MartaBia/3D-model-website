# 3D-model-website

This is a small project for a static website built with [Hugo](https://gohugo.io/), that lists 3D models and allow for each of them to be shown in an interactive three.js viewer.

## Requirements

- [Hugo](https://gohugo.io/installation/) extended edition (`brew install hugo`)
- [Dart Sass](https://sass-lang.com/install/) on your `PATH` (`brew install sass/sass/sass`)
- Node.js 22 or later (`nvm use 22`)

## Getting started

```bash
npm install
hugo server -D
```

The site is served at http://localhost:1313/.


## Add your model
1. Create a folder under `content/models/`, for example `content/models/model-1/`.
2. Put the `.obj`, `.mtl`, texture image and thumbnail in that folder you just created.
3. Add an `index.md` with the front matter below:

    ```markdown
   ---
   title: "Model 1"
   model: "model.obj"
   material: "model.mtl"
   thumbnail: "thumbnail.png"
   ---
   Description of the model.
   ```

If the model doesn't render properly after a decimation:
- `mtllib` in the `.obj` points to the `.mtl` file.
- `usemtl` in the `.obj` matches a `newmtl` name in the `.mtl`.
- `map_Kd` in the `.mtl` matches the texture file name exactly (case-sensitive).