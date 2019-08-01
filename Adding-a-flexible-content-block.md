There are a few steps involved when adding a [flexible content](https://www.advancedcustomfields.com/resources/flexible-content/) block. In this case we'll create a block for an 'image gallery'.

### 1. Create the block in ACF

Create the block you want, following the [naming conventions](Naming-conventions-&-modularity). We'll call it:

`Block › Image Gallery`

### 2. Add it to the Flexible Content

Add a new _layout_ to the `Flexible Content` field group:

- `Label`: `Image Gallery`
- `Name`: `image_gallery`

Add one field:

- `Label`: `Clone`
- `Name`: `clone`
- `Type`: `Clone`
- `Fields`: search for the field and select `All fields from Block › Image Gallery field group`

