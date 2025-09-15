# oddball-code-challenge-repo-1757936782391-test-frontend-developer

# Coding Challenge

## Problem Description
Hi Alex, this challenge is designed for the Frontend Developer position you are applying for. You will be tasked with building a small React application that fetches and displays data from a public API. Your familiarity with React, TypeScript, and CSS will be essential in completing this challenge successfully.

## Requirements
1. Create a React application that fetches a list of users from the API: `https://jsonplaceholder.typicode.com/users`.
2. Display the user data in a styled list format.
3. Implement error handling for the API request.
4. Write at least one unit test using Jest to test a component of your choice.
5. Ensure the application is responsive and visually appealing.

## Technical Specifications  
- Use React functional components and hooks (e.g., `useState`, `useEffect`).
- Use TypeScript for type definitions where applicable.
- Apply CSS or SCSS for styling the application.
- Ensure the application works in modern browsers.

## Starter Files

### File 1: `App.tsx`
```typescript
import React, { useEffect, useState } from 'react';
import './App.css';

interface User {
  id: number;
  name: string;
  email: string;
}

const App: React.FC = () => {
  const [users, setUsers] = useState<User[]>([]);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users');
        const data = await response.json();
        setUsers(data);
      } catch (err) {
        setError('Failed to fetch users');
      }
    };

    fetchUsers();
  }, []);

  if (error) {
    return <div className="error">{error}</div>;
  }

  return (
    <div className="user-list">
      <h1>User List</h1>
      <ul>
        {users.map((user) => (
          <li key={user.id}>
            {user.name} - {user.email}
          </li>
        ))}
      </ul>
    </div>
  );
};

export default App;
```

### File 2: `App.css`  
```css
body {
  font-family: Arial, sans-serif;
}

.user-list {
  padding: 20px;
}

.user-list h1 {
  color: #333;
}

.user-list ul {
  list-style-type: none;
  padding: 0;
}

.user-list li {
  padding: 10px;
  border: 1px solid #ccc;
  margin-bottom: 10px;
  border-radius: 5px;
}

.error {
  color: red;
}
```

### File 3: `App.test.tsx`
```typescript
import React from 'react';
import { render, screen } from '@testing-library/react';
import App from './App';

test('renders user list header', () => {
  render(<App />);
  const headerElement = screen.getByText(/User List/i);
  expect(headerElement).toBeInTheDocument();
});

test('checks for error rendering', () => {
  // Simulate an error scenario by mocking fetch
  global.fetch = jest.fn(() =>
    Promise.reject('API is down')
  ) as jest.Mock;

  render(<App />);
  const errorElement = screen.getByText(/Failed to fetch users/i);
  expect(errorElement).toBeInTheDocument();
});
```

## Sample Data
N/A (Data will be fetched from the API)

## Evaluation Criteria
- Correctness of functionality (fetching and displaying data).
- Code quality and structure (clarity, organization).
- Proper use of TypeScript types.
- Responsiveness and styling of the UI.
- Coverage and quality of unit tests.

## Submission Instructions
Please submit your completed challenge as a zip file containing the entire project folder. Ensure that you include the `node_modules` directory and the package.json file for dependencies. You can also push it to a GitHub repository and share the link. 

Good luck, Alex!