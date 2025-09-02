Overview & Why Vitest ⚡️
Our testing strategy is a key part of our development process. We've chosen Vitest as our primary test runner for several reasons:

Speed: Built on Vite, Vitest offers a lightning-fast testing experience, especially in watch mode.

Ease of Use: It provides a simple API and zero-config setup for most projects.

Modern: It has native support for ES Modules, TypeScript, and built-in mocking.

Vite Integration: It seamlessly integrates with our existing Vite-based projects.

Testing Strategy 🧪
We use a multi-layered approach to ensure quality, prioritizing fast, reliable tests.

Unit Tests: Test individual functions and components in isolation with Vitest.

Integration Tests: Verify interactions between components and services with Vitest.

E2E Tests: Test complete user flows with a separate tool like Playwright.

API Tests: Directly test API endpoints for stability and performance.

Visual & Accessibility Tests: Ensure UI consistency and usability for all users.

Running Tests 🏃
Here are the most common commands for running tests locally:

Watch Mode: Run tests in watch mode during development.

Bash

npm test
Specific Tests: Run tests that match a specific filename or pattern.

Bash

npm test -- ComponentName
UI Mode: Launch the interactive Vitest UI.

Bash

npm run test:ui
Coverage Report: Generate a test coverage report in the ./coverage directory. We aim for at least 80% coverage on all code and 95%+ on critical paths.

Bash

npm run coverage
Writing Tests ✍️
File Structure
Place test files next to the code they test with a .test.jsx or .spec.jsx suffix.

Use __tests__ directories for shared test utilities.

Example Test
JavaScript

import { render, screen } from '@testing-library/react';
import Component from './Component';

describe('Component', () => {
  it('renders correctly', () => {
    render(<Component />);
    expect(screen.getByText('Expected Text')).toBeInTheDocument();
  });
});
Mocking
Use vi.mock() to isolate your code by mocking external dependencies like API calls.

User Feedback Process 🗣️
We have a formal process for collecting, categorizing, and prioritizing feedback.

Collection: We gather feedback from in-app widgets, beta testers, and user interviews.

Processing: Feedback is categorized as bug reports, feature requests, or UX improvements, then prioritized based on impact and effort.

Implementation: Prioritized items are added to our sprint plan and tracked via GitHub issues.

Best Practices ✨
Descriptive Naming: Use clear test names, like should [expected behavior] when [state/context].

Organization: Use describe to group tests and beforeEach for shared setup.

Assertions: Prefer one primary expect statement per test.

Avoid Flakiness: For UI tests, use reliable locators like data-testid and smart waits instead of fixed sleep() commands.

CI/CD Integration: Tests run automatically on every push and before every deployment to prevent bugs from reaching production.