### Spread Operators (Three Dots)

* Title:	Three dots ( … ) in JavaScript - DEV Community 👩‍💻👨‍💻
  * Url:	https://dev.to/sagar/three-dots---in-javascript-26ci

The spread operator is used to expand elements of an iterable (like an array) into places where multiple elements can fit.

```
function myFunc(x, y, ...params) { // used rest operator here
  console.log(x);
  console.log(y);
  console.log(params);
}

var inputs = ["a", "b", "c", "d", "e", "f"];
myFunc(...inputs); // used spread operator here
// "a"
// "b"
// ["c", "d", "e", "f"]
```

### Useful Array Methods

![](https://i.imgur.com/rENkoAr.png)

### Create Matrix
````
function createMatrix(n) {
  let matrix = [];
  let counter = 1;
  for (let i = 0; i < n; i++) {
    matrix[i] = [];
    for (let j = 0; j < n; j++) {
      matrix[i][j] = counter;
      counter++;
    }
  }
  return matrix;
}
function printMatrix(matrix) {
  for (let i = 0; i < matrix.length; i++) {
    let builder = "";
    for (let j = 0; j < matrix[i].length; j++) {
      builder += matrix[i][j];
      if (matrix[i][j] < 10) {
        builder += "   ";
      } else {
        builder += "  ";
      }
    }
    console.log(builder);
    console.log("");
  }
}
let matrix = createMatrix(3);
printMatrix(matrix);
````
***

### Print Matrix
```
let matrix = createMatrix(3, 3);
printMatrix(matrix);
```
````
function printMatrix(matrix) {
  let getSeperator = function(w, l) {
    if (w + 1 < l) {
      return "|";
    } else {
      return "";
    }
  };
  for (let q = 0; q < matrix.length; q++) {
    let builder = "";
    for (let w = 0; w < matrix.length; w++) {
      builder = builder + matrix[q][w] + getSeperator(w, matrix.length);
    }
    console.log(builder);
  }
}
````
````
1|2|3
4|5|6
7|8|9
````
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