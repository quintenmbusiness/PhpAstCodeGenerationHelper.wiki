## Table of Contents
1. [Methods](#methods)
   - [createSetUpMethod](#createsetupmethod)
   - [createTestMethod](#createtestmethod)
   - [createAssertion](#createassertion)
   - [addTestImports](#addtestimports)
   - [createTestClass](#createtestclass)

---

## Methods

### createSetUpMethod
#### `createSetUpMethod(array $body = []): Method`
Creates a `setUp` method to initialize class properties or dependencies.

- **Parameters:**
  - `array $body`: Statements to include in the `setUp` method body.

- **Returns:**  
  - `Method`: A `setUp` method with the given statements.

---

### createTestMethod
#### `createTestMethod(string $methodName, array $body = []): Method`
Creates a test method.

- **Parameters:**
  - `string $methodName`: Name of the test method.
  - `array $body`: Statements to include in the method body.

- **Returns:**  
  - `Method`: The generated test method.

---

### createAssertion
#### `createAssertion(string $assertMethod, array $arguments = []): Expression`
Generates an assertion statement.

- **Parameters:**
  - `string $assertMethod`: Name of the PHPUnit assertion.
  - `array $arguments`: Arguments for the assertion.

- **Returns:**  
  - `Expression`: The assertion statement.

---

### addTestImports
#### `addTestImports(Class_ $class, array $imports = []): Namespace_`
Adds necessary imports to a test class.

- **Parameters:**
  - `Class_ $class`: The class to add imports to.
  - `array $imports`: Additional imports.

- **Returns:**  
  - `Namespace_`: A namespace with imports.

---

### createTestClass
#### `createTestClass(string $className, array $methods, array $imports = [], array $setupBody = []): Class_`
Creates a PHPUnit test class.

- **Parameters:**
  - `string $className`: Name of the class.
  - `array $methods`: Test methods for the class.
  - `array $imports`: Additional imports.
  - `array $setupBody`: Statements for the `setUp` method.

- **Returns:**  
  - `Class_`: The complete test class.
