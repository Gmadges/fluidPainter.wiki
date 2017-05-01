### Running Tests

```
$ npm install 
$ npm run build-ts
$ npm test
```

### Thoughts on testing:
I found it quite difficult to write tests for a project like this.
At the moment the coverage of my tests is pitiful.
I used TDD(Test Driven Development) to create the undo class.

##### Improving testing
These are some things I would consider if i were to try and improve the testing of this project.

* Test the dom manipulation side of things using a headless browser. Most of these headless browsers still don't support up to date features such as asm.js etc. This means it would be difficult to test most of these features used in this app. Near the end of this project it was announced that chrome wil have the ability to run headless, that may provide the system needed to test this application.

* If it was possible to test the webGL code. I could look into testing the shaders by using a pre-determined texture as input and then using gl.ReadPixels to test each pixel for its computed value.
