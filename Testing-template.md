# Jest

## Getting Started
To set up Jest, install `jest`, `jest-environment-jsdom`, `@testing-library/react`, `@testing-library/jest-dom`:
```
npm install --save-dev jest jest-environment-jsdom @testing-library/react @testing-library/jest-dom 
```
The packages will be shown in `devDependencies` in `package.json` as
```json
"devDependencies": {
    "@testing-library/jest-dom": "^6.1.4",
    "@testing-library/react": "^14.0.0",
    "@types/jest": "^29.5.7",
    "jest-environment-jsdom": "^29.7.0",
    "ts-jest": "^29.1.1",
  }
```
**Note**:
- Only jest related packages are shown here
- `@types/jest` and `ts-jest` are also installed, but might not be necessary
- _The package versions are not finalized yet, need to check with everyone_


## Tests in project structure

Each component will have a corresponding `<component>.test.tsx` test file in the corresponding folder

example
```
├── components
│   ├── Banner
│   │   └── Banner.test.tsx
│       └── Banner.tsx
│   └── Header
│       ├── Header.test.tsx
│       └── Header.tsx
```

## UI component test

Each component will be unit tested with the following template.
The test starts with rendering `<TestingComponent/>` from its containing folder. 
Next, we test the content in `<TestingComponent/>` by querying the DOM node from the container `screen` using `getByRole`. This method is recommended because an accessible name is needed for the element by using this method.

Other methods such as `getByLabelText`, `getByText`, `getByDisplayValue` can also be useful for retrieving form, text elements. See more info [here](https://testing-library.com/docs/queries/about#priority)

```tsx
import TestingComponent from '@/components/TestingComponent/TestingComponent'
import '@testing-library/jest-dom'
import { render, screen } from '@testing-library/react'

describe('TestingComponent', () => {
  it('renders component', () => {
    render(<TestingComponent />)

    const testingComponent = screen.getByRole('<aria_semantic_name>', {
      name: '',
    })

    expect(testingComponent).toBeInTheDocument()
  })
})
```
### Resources

[List of ARIA semantics](https://www.w3.org/TR/html-aria/#docconformance)

## Snapshot test



## Event test


## API function test