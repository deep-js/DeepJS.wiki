**[HOME](https://github.com/deep-js/DeepJS/wiki) > [DOCUMENTATION](https://github.com/deep-js/DeepJS/wiki/DeepJS-documentation) > IMPORT MODEL**

# Import a JSON model

Before importing a JSON model you either need to export the typescript model with the Tensorflow model.save() method to get the necessary files 1 in .json and another .weights.bin, or converting a Tensorflow model from the Python implementation using the TensorFlow.js library converter : https://www.tensorflow.org/js/guide/conversion

1. Select the "json" type on the button above the text area of the model definition section.

<kbd>![jsonModelButton](https://github.com/deep-js/DeepJS/wiki/pictures/jsonModelButton.png)</kbd>

2. Click on the "Browse" button.

<kbd>![jsonModelChoose](https://github.com/deep-js/DeepJS/wiki/pictures/jsonModelChoose.png)</kbd>
 
3. Select your model that need to be a .json file and your .weights.bin file.
4. Click on the "Open" button.

<kbd>![jsonModelOpen](https://github.com/deep-js/DeepJS/wiki/pictures/jsonModelOpen.png)</kbd>


# Import a Typescript model

1. Select the "typescript" type on the button above the text area of the model definition section.

<kbd>![typescriptModelButton](https://github.com/deep-js/DeepJS/wiki/pictures/typescriptModelButton.png)</kbd>

2. You can either modify the initial model by typing in the text area or copy and paste your own model in the same text area. 

<kbd>![typescriptModelModify](https://github.com/deep-js/DeepJS/wiki/pictures/typescriptModelModify.png)</kbd>