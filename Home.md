### Generating random whole numbers in JavaScript in a specific range? 
* Url:	https://stackoverflow.com/questions/1527803/generating-random-whole-numbers-in-javascript-in-a-specific-range

```
// min = 5, max = 10
// generates numbers like [5, 6, 7, 8, 9]
function getRandomArbitrary(min, max) {
    return Math.floor(Math.random() * (max - min) + min);
}
```

### The Two Pillars of JavaScript – JavaScript Scene – Medium
https://medium.com/javascript-scene/the-two-pillars-of-javascript-ee6f3281e7f3

> JavaScript is one of the most important programming languages of all time, not simply because of its popularity, but because it popularized two paradigms which are extremely important for the evolution of programming:

1. **Prototypal Inheritance** (objects without classes, and prototype delegation, aka OLOO — Objects Linking to Other Objects), and
1. **Functional Programming** (enabled by lambdas with closure)

> Collectively, I like to call these paradigms the two pillars of JavaScript, and I’m not ashamed to admit that they’ve spoiled me. I don’t want to program in a language without them.

> JavaScript will be remembered as one of the most influential languages ever created. Lots of other languages have already copied one or the other, or both of the pillars, and the pillars have transformed the way we write applications, even in other languages.

***