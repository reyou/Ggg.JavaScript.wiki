### Create Matrix
````
function createMatrix(width, height) {
  let matrix = [];
  let counter = 1;
  for (let q = 0; q < width; q++) {
    matrix[q] = [];
    for (let w = 0; w < height; w++) {
      matrix[q][w] = counter;
      counter++;
    }
  }
  return matrix;
}
````