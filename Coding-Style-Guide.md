
# Coding Style Guide


## Table of contents

* [Coding style guide](#coding-style-guide)
  * [Folders and files](#folders-and-files)
    * [Naming conventions for files](#naming-conventions-for-files)
    * [Kebab case for file and folder names](#kebab-case-for-file-and-folder-names)
  * [Git](#git)
    * [Branch naming](#Branch-naming)
    * [PR Style](#pr-Style)
  * [TypeScript](#typescript)
    * [Naming](#naming)
    * [Naming Conventions](#naming-conventions)
    * [Naming Booleans](#naming-booleans)
    * [Naming Arrays](#naming-arrays)
    * [Naming Objects](#naming-objects)
    * [Brackets](#brackets)
    * [Spaces](#spaces)
    * [Semicolons](#semicolons)
    * [Code Comments](#code-comments)
    * [Avoid return types](#avoid-return-types)
    * [Return early principle](#return-early-principle)
  * [React](#react)
    * [Functional Components](#functional-components)
    * [Disallow multiple component definition per file](#disallow-multiple-component-definition-per-file)
  * [Integrating Material UI in Next.js](#integrating-material-ui-in-next.js)
  * [Reference](#reference)

## Folders and files

### Naming conventions for files

When defining a class or an enum, the file containing the code should have a name that matches the name of the class or enum.

```typescript
// File: MyClass.ts
class MyClass {
}
```

For files containing groups of related functions, the file name should describe the purpose of those functions. 

```typescript
// File: StringUtils.ts
export function capitalizeFirstLetter(input: string) {
}

export function truncateString(input: string, maxLength: number) {
}
```

### Kebab case for file and folder names

Instead of using spaces or underscores, separate words in a folder and file name with hyphens.

`my-file-name.ts`


## Git

### Branch naming

The main branch is labeled `main`.

#### Prefixes

Development branches are labeled `features/<name>`.

where `<name>` is a short name for what is changing.

#### Characters

- Pascal or camel case for branch names e.g. `newFeature` or `NewFeature`
- Don’t use `/` or `\`, except to separate prefixes from the name of the branch
- Don’t use special characters

#### Examples

Add a new feature
- **Acceptable:** `feature/newFeature`
- **Unacceptable:** `feature/newfeature`

### PR style

#### Subject Line

The subject of a PR should be a short summary of what is being done by the pull request. This is what will appear in your git history, so it should be informative but concise.

Try to keep your first line short, focused, and to the point.

Write in an imperative tone. 

Example

- **Good:** `Add a versioning feature to the FooBar application`
- **Not Recommended:** `Adding a versioning feature to the FooBar application`

#### Body

This is a longer description of your pull request. It should cover details on what problem is being solved, why this is a good solution, and adds more context about the implementation.

Example:

```
Fixes #24

Documentation and version mismatch is now handled using versioning.  Documentation will be published with a version number matching the package allowing users to find the applicable documentation for their version.

Order of operations:
1. Devs make changes
2. Version bump
3. Package released
4. New docs uploaded to the version folder
5. Pointer to latest documentation updated
```

## Typescript

### Naming

The name of a variable, function, or class, should answer all the big questions. It should tell you why it exists, what it does, and how it is used. If a name requires a comment, then the name does not reveal its intent.

**Use meaningful variable names.**

Distinguish names in such a way that the reader knows what the differences offer.

Bad:

 ``` typescript
 function isBetween(a1: number, a2: number, a3: number): boolean {}
```

Good: 

``` typescript
 function isBetween(value: number, left: number, right: number): boolean {}
```

**Use pronounceable variable names**

If you can't pronounce it, you can't discuss it without sounding weird.

Bad:

``` typescript
class Subs {
  public ccId: number;
  public billingAddrId: number;
  public shippingAddrId: number;
}
```

Good:

``` typescript
class Subscription {
  public creditCardId: number;
  public billingAddressId: number;
  public shippingAddressId: number;
}
```

**Don't use abbreviations**

Bad:

``` typescript
class App {
  public usr: string;
  public pwd: string;
  public authTkn: string;
}
```

Good:

``` typescript
class Application {
  public username: string;
  public password: string;
  public authenticationToken: string;
```

**Avoid mental mapping**

Explicit is better than implicit.<br />
*Clarity is king.*

Bad:

``` typescript
const u = getUser();
const s = getSubscription();
const t = charge(u, s);
```

Good:

``` typescript
const user = getUser();
const subscription = getSubscription();
const transaction = charge(user, subscription);
```

**Don't add unneeded context**

If your class/type/object name tells you something, don't repeat that in your variable name.

Bad:

``` typescript
type Car = {
  carMake: string;
  carModel: string;
  carColor: string;
}

function print(car: Car): void {
  console.log(`${car.carMake} ${car.carModel} (${car.carColor})`);
}
```

Good:

``` typescript
type Car = {
  make: string;
  model: string;
  color: string;
}

function print(car: Car): void {
  console.log(`${car.make} ${car.model} (${car.color})`);
}
```

### Naming Conventions

* Use camelCase for variable and function names (except for React functional components)

Bad:

``` typescript
var FooVar;
function BarFunc() { }
```

Good:

``` typescript
var fooVar;
function barFunc() { }
```

* Use PascalCase for React functional components

Bad:

``` typescript
const userProfile: React.FC = () => {
}
```

Good:

``` typescript
const UserProfile: React.FC = () => {
}
```

* Use camelCase of class members, interface members, methods and methods parameters

Bad:

``` typescript
class Foo {
  Bar: number;
  Baz() { }
}
```

Good:

``` typescript
class Foo {
  bar: number;
  baz() { }
}
```

* Use PascalCase for class names and interface names.

Bad:

``` typescript
class foo { }
```

Good:

``` typescript
class Foo { }
```

* Use PascalCase for enums and camelCase for enum members

Bad:

``` typescript
enum notificationTypes {
  Default = 0,
  Info = 1,
  Success = 2,
  Error = 3,
  Warning = 4
}
```

Good:

``` typescript
enum NotificationTypes {
  default = 0,
  info = 1,
  success = 2,
  error = 3,
  warning = 4
}
```

### Naming Booleans

* Don't use negative names for boolean variables.

Bad:

``` typescript
const isNotEnabled = true;
```

Good:

``` typescript
const isEnabled = false;
```

* A prefix like is, are, or has helps every developer to distinguish a boolean from another variable by just looking at it

Bad:

``` typescript
const enabled = false;
```

Good:

``` typescript
const isEnabled = false;
```

### Naming Arrays

Use plural names for arrays that represent a collection or list of items.

``` typescript 
const products: Product[] = [product1, product2, product3];
```

### Naming Objects

Use singular names for objects that represent a single entity or instance of a type.

``` typescript
const myCar: Car = {
  make: 'Toyota',
  model: 'Camry',
  year: 2022,
  color: 'Silver',
};
```

### Brackets

* **OTBS** (one true brace style). [Wikipedia](https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS_(OTBS))

The one true brace style is one of the most common brace styles in TypeScript, in which the opening brace of a block is placed on the same line as its corresponding statement or declaration.

``` typescript
if (foo) {
  bar();
}
else {
  baz();
}
```

* Do not omit curly brackets
  
* **Always** wrap the body of the statement in curly brackets.

### Spaces

Use 2 spaces. Not tabs.

### Semicolons

Use semicolons.

### Code Comments

> So when you find yourself in a position where you need to write a comment, think it through  and  see  whether  there  isn't  some  way  to  turn  the  tables  and  express  yourself  in code. Every time you express yourself in code, you should pat yourself on the back. Everytime you  write  a  comment,  you  should  grimace  and  feel  the  failure  of  your  ability of expression.

**Bad Comments**

Most comments fall into this category. Usually they are crutches or excuses for poor code or justifications for insufficient  decisions, amounting to little more than the programmer talking to himself.

**Mumbling**

Plopping in a comment just because you feel you should or because the process requires it, is a hack. If you decide to write a comment, then spend the time necessary to make sure it is the best comment you can write.

**Noise Comments**

Sometimes you see comments that are nothing but noise. They restate the obvious and provide no new information.

``` typescript
// redirect to the Contact Details screen
this.router.navigateByUrl(`/${ROOT}/contact`);
```

``` typescript
// self explanatory, parse ...
this.parseProducts(products);
``` 

**Comments**

Comments can sometimes be useful:
* When explaining why something is being implemented in a particular way.
* When explaining complex algorithms (when all other methods for simplifying the algorithm have been tried and come up short).

**Comment conventions**

* Write comments in *English*.
  
* Do not add empty comments
  
* Begin single-line comments with a single space
  
Good:

``` typescript
// Single-line comment
```

Bad:

``` typescript
//Single-line comment
//  Single-line comment
```

* Write single-line comments properly
  
  * Single-line comments should always be preceded by a single blank line.
  * Single-line comments should never be followed by blank line(s).

Good:

``` typescript
const x;

// This comment is valid
const y;
```

Bad:

``` typescript
const x;

// This comment is not valid

const y;
```
``` typescript
const x;
// This comment is not valid

const y;
```

* Do not write embedded comments

  * Do not write comments between declaration of statement and opening curly brackets.
  * Place comments above statements, or within statement body.

Good:

``` typescript
// This method does something..
public method() {
}
```

Bad: 

``` typescript
public method() { // This method does something..
}
```

``` typescript
public method() {
// This method does something..
}
```

### Avoid return types

Avoid using return types. In simple functions like makeId, TypeScript knows what you're returning. This return type ends up just being extra code that you need to maintain.

Bad:

```typescript
function foo(): int {
}

function foo() {
    let bar: int = 6;
}
```

Good:

```typescript
function foo() {
}
```

### Return Early Principle

The "Return Early" principle is a coding approach that suggests structuring functions or methods so that the expected positive result is returned at the end, and the execution terminates early when conditions are not met. This practice aims to enhance code readability and maintainability. Key observations include:

Nonlinear Flow Issues:

- Nested conditions in traditional approaches make code hard to follow.
- Difficulty in identifying corresponding "else" blocks, leading to confusing error handling.
- The need to navigate through nested "ifs" to find the expected positive result.

Return Early Approach:

- Code has one level of indentation, making it more linear and readable.
- Focus on finding errors first, enhancing bug prevention.
- Utilizes a fail-fast mindset similar to Test-Driven Development, making code easier to test.
- Immediate termination on errors prevents unintended code execution.

Bad:
``` typescript
def check_number_properties(num):
    if num > 0:
        if num % 2 == 0:
            if num > 10:
                return;
            else:
                return;
        else:
            return;
    else:
        return;
```

Good:
``` typescript
def check_number_properties(num):
    if num <= 0:
        return;

    if num % 2 != 0:
        return;

    if num <= 10:
        return;

    return;
```

## React

### Functional Components

- Define React components as functions, not as classes.
- Use functional components for simplicity and readability.
- Utilize hooks for state management and side effects.

Bad:
```jsx
class MyComponent extends React.Component {
  render() {
    return (
      <div>
        <p>{this.props.prop1}</p>
        <p>{this.props.prop2}</p>
      </div>
    );
  }
}
```

Good:
```jsx
const MyComponent = ({ prop1, prop2 }) => (
  <div>
    <p>{prop1}</p>
    <p>{prop2}</p>
  </div>
);
```

### Disallow multiple component definition per file

Declaring only one component per file improves readability and reusability of components.

Bad:

```jsx
var Hello = createReactClass({
  render: function() {
    return <div>Hello {this.props.name}</div>;
  }
});

var HelloJohn = createReactClass({
  render: function() {
    return <Hello name="John" />;
  }
});
```

Good:

```jsx
var Hello = require('./components/Hello');

var HelloJohn = createReactClass({
  render: function() {
    return <Hello name="John" />;
  }
});
```

## Integrating Material UI in Next.js
- Follow the config guide from MUI: https://mui.com/material-ui/guides/nextjs/#configuration
- Material UI - Next.js App Router example: https://github.com/mui/material-ui/tree/master/examples/material-ui-nextjs

## Reference:
- https://gist.github.com/anichitiandreea/e1d466022d772ea22db56399a7af576b
- https://www.allisonthackston.com/articles/git-style-guide.html
- https://medium.com/swlh/return-early-pattern-3d18a41bba8

