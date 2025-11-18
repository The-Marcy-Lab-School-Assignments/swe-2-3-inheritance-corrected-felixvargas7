# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1

In object - oriented programming, ** inheritance ** refers to the idea of a ** subclass ** inheriting methods from a ** superclass **.This means that instances of the subclass are able to use and add to methods defined from a superclass.In order to reference a superclass, you would need the `Subclass extends Superclass` syntax, as well the `super` keyword to invoke a superclass constructor.
The use of inheritance provides benefits:
- Allows for smoother and cleaner code
  - Reduces strain on memory by reusing methods
    - Adheres to the DRY principle(Do't Repeat Yourself)

Without inheritance, it would be much more tedious to refer to several different methods that were previously created in other ** Classes **.It would also mean that not following the DRY principle would result in more unnecessary code, wasting memory.

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() { return "eating"; }
}

class Dog extends Animal {
  bark() { return "woof"; }
}

class Puppy extends Dog {
  play() { return "playing"; }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 3

When`rex.eat()` is invoked, the JavaScript searches for the`.eat()` method.Due to ** inheritance ** we know that `rex` will utilize`.eat()`, since it is defined under the class `Puppy`.The ** prototype chain ** for these classes goes from`Puppy`, to`Dog`, to`Animal`.Since`Puppy` uses `extends` syntax, we can also use this to confirm that ** inheritance ** is present, since each class uses this syntax to reference the class before it, in the same order as the prototype chain.So, after JavaScript checks to see if the`.eat()` method is in `Puppy`, it finds out that it is not present.JavaScript then moves to the next class in the prototype chain, `Dog`, where it checks again.After not finding the method in this class, it will move up the prototype chain again to`Animal`.Once it reaches `Animal` and finds that the `.eat()` method is present, so it finds the definition.

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    super(name, salary);
    this.department = department; 
  }
  getDetails() {
    return `${super.getDetails} at ${this.department}`
  }
}
```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3

For the code above, after completing to `constructor` and `getDetails` method, I would need to use`super` in each method in order to comply with ** inheritance ** and being able to access information from the ** superclass ** `Employee` to the ** subclass ** `Manager`.The`super` keyword allows us to draw from the superclass and reference to the subclass, and if we didn't use it, we wouldn't be able to * inherit * any methods, meaning that we would have to resort to using methods in each class specific to their own class, despite them being potentially the copies of each other, ** wasting memory and making messier code **.
