There are a few steps involved when adding a [flexible content](https://www.advancedcustomfields.com/resources/flexible-content/) block. 

### 1. Create the block in ACF

We'll create a block for an _image gallery_, following the [naming conventions](Naming-conventions-&-modularity):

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

### 3. Create a block template

Following the [file & folder structure](File-&-folder-structure), we'll create a new template for the block itself:

`templates/blocks/image-gallery-block.twig`

This is the block that will be rendered by the server.

### 4. Create a flex template

Following the [file & folder structure](File-&-folder-structure), we'll create a template for the flex wrapper, which will render the block:

`templates/flexibles/image-gallery-flex.twig`

