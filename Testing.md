# Testing Documentation

## Overview & Why Jest

Our testing strategy is a key part of our development process. We've chosen **Jest** as our primary test runner for several reasons:

* **Speed**: Parallel test execution and intelligent caching makes Jest fast even on large projects.
* **Ease of Use**: It provides a simple API and zero-config setup for most projects.
* **Built-in Assertions**: Jest comes with a set of built-in assertion functions that allow you to test different conditions in your code. These assertions include expect, which is used to make assertions about your code's behaviour.
* **Asynchronous Testing** : Jest provides tools for testing asynchronous code, including support for promises and async/await syntax. This makes it easy to test functions that involve asynchronous operations.
* **Visual Diff and Effective Verbosity** : When tests fail you want to know exactly what went wrong fast. Jest highlights the file, line number, and exact code causing the failure, complete with syntax colouring and arrows pointing to the issue. When comparing objects, Jest provides detailed visual diffs, even for nested keys, so you can immediately spot what’s mismatched. This lets you spend more time fixing issues instead of finding the issues.
* **Relaxed conventions** : Jest is not strict on the test suite syntax used, but rather does its best to optimize productivity instead of strict conventions. Whether one writes test(), or a nested describe() with test(), or use it(), jest will run the test suite.
---

## Testing Strategy 

We use a multi-layered approach to ensure quality, prioritizing fast, reliable tests. 

* **Unit Tests**: Test individual functions and components in isolation with Jest.
* **Integration Tests**: Verify interactions between components and services with Jest.
* **API Tests**: Directly test API endpoints for stability and performance.

---

## Running Tests

Here are the most common commands for running tests locally:

* **Run all test**: Run all test files.
```bash
    npx jest
```

* **Watch Mode**: Run tests in watch mode during development.
```bash
    npx jest --watch
```

* **Specific Tests**: Run tests that match a specific filename or pattern.
```bash
    npx jest ComponentName
```

* **Coverage Report**: Generate a test coverage report in the `./coverage` directory. We aim for at least **80% coverage** on all code and **95%+ on critical paths**.
```bash
    npx jest --coverage
```

---

## Writing Tests ✍️

### File Structure
* Place  all test files in the `frontend/src/__tests__` folder.
* Name test files with a `.test.js` or `.test.jsx` extension.

### Example Test
```js
import { render, screen } from '@testing-library/react';
import Component from './Component';

describe('Component', () => {
  it('renders correctly', () => {
    render(<Component />);
    expect(screen.getByText('Expected Text')).toBeInTheDocument();
  });
});

---
##CODECOV 
[![codecov](https://codecov.io/github/ZaneerahEssop/QUANTIX/graph/badge.svg?token=27W27JSNGD)](https://codecov.io/github/ZaneerahEssop/QUANTIX)

