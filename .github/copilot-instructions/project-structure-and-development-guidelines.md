# Project Structure & Development Instructions

##  **Project Overview**
This is a React.js application for allows users to view the latest trends and insights on particular hashtags or topics.

##  **Framework & Architecture Guidelines**

### **Core Technologies**
- **React.js** with JavaScript/TypeScript
- **Redux/Redux Toolkit** for state management  
- **fetch** or **axios** for API operations
- **Styled Components** for styling
- **React Testing Library** for testing

### **Project Structure**
```
src/
├── components/     # Reusable UI components    
├── containers/     # Business logic containers
├── hooks/          # Custom React hooks
├── pages/          # Page-level components
├── store/          # Redux store and slices
├── utils/          # Utility functions
└── __tests__/      # Test files
```

## New UI Development Best Practices for

### Major Folder Usage
- **src**: All the source code of the application should be inside this folder.
- **assets**: All static files like images, fonts, etc. should be inside this folder.
- **components**: All reusable components should be inside this folder.
- **features**: All features of the application should be inside this folder (e.g., meeting, action items).
- **config**: All configuration files should be inside this folder.
- **constants**: All application-wide constants should be inside this folder.
- **hooks**: All custom hooks should be inside this folder.
- **pages**: All page-level components should be inside this folder.
- **redux**: All Redux-related files should be inside this folder.
- **styles**: All global styles should be inside this folder.
- **utils**: All utility functions should be inside this folder.


### File Placement Rules
- **folder Structure**: Each component/feature should have its own folder containing all related files (e.g., component file, styles, tests, mocks).
- **Rules for organizing files within a component/feature folder**:
  - group related files together
  - ask for create a new folder if it does not exist
    - this component folder is not present should be created
      - if user saying yes to this 
        - **folder Structure Example**:
          ```
          src/
          └── components/
              └── CustomeDetails/
                  ├──Form
                    ├── customer-details-form.js
                    ├── customer-details-form.styles.js                  
                    └── (other related files)
                  ├──utils.js  
          ```
     - if user saying no to this then
        - **folder Structure Example**:
          ```
          src/
          └── components/
                    ├── customer-details-form.js
                    ├── customer-details-form.styles.js
                    └── (other related files)
                  ├──utils.js  
          ```
- **Test Files:** Should be in the same folder as the file being tested and have the same name with `.test` at the end (e.g., `meeting-details.test.js`).
- **Snapshot Files:** Should be in the same folder as the file being tested and have the same name with `.snap` at the end, under the `__snapshots__` folder (e.g., `meeting-details.snap`).
- **Mock Files:** Should be in the same folder as the file being tested and have the same name with `.mock` at the end, under the `__mocks__` folder (e.g., `axios.mock.js`).
- **CSS Files:** Should be in the same folder as the component and have the same name with `.styles` at the end (e.g., `meeting-details.styles.js`).
- **Global CSS Files:** Should be in the `styles` folder and have the same name with `.global` at the end (e.g., `global.styles.js`).

  - do not create test case file for new created component by default
  - ask for create test case file for new created component
    - if user saying yes to this then
        - **folder Structure Example for test file**:
          - always create file under the "__tests__" folder
          - if "__tests__" folder is not present then create this folder
          - write basic test case for that component
          - add only snapshot test case if component is UI component
          - only add code coverage and related test cases only when it is asked explicitly 
          ```
          src/
          └── components/
              └── CustomeDetails/ # folder created here with name "CustomeDetails"
                  ├──Form
                    ├──__tests__/
                      ├── customer-details-form.test.js # test file created here
                    ├── customer-details-form.js
                    ├── customer-details-form.styles.js
                    └── (other related files)
                  ├──utils.js  
                    ├──__tests__/
                      ├── utils.test.js # test file created here
          ```
    - if user saying or saying no to this then
      - do not create test case file for new created component at that time
  
### Naming Conventions
- **File Names:** Lowercase with hyphens (e.g., `meeting-details.js`).
- **Component Names:** PascalCase (e.g., `MeetingDetails`).
- **Variable Names:** camelCase (e.g., `meetingDetails`).
- **Function Names:** camelCase (e.g., `getMeetingDetails`).
- **CSS Class Names:** Lowercase with hyphens (e.g., `.meeting-details`).
- **Constants:** Uppercase with underscores (e.g., `MEETING_DETAILS`).
- **Hooks:** camelCase with `use` prefix (e.g., `useMeetingDetails`).

| Section           | Naming Convention         | Example                |
|-------------------|--------------------------|------------------------|
| File Names        | lowercase-hyphens        | meeting-details.js     |
| Component Names   | PascalCase               | MeetingDetails         |
| Variable Names    | camelCase                | meetingDetails         |
| Function Names    | camelCase                | getMeetingDetails      |
| CSS Class Names   | lowercase-hyphens        | .meeting-details       |
| Constants         | UPPERCASE_UNDERSCORES    | MEETING_DETAILS        |
| Hooks             | camelCase + use prefix   | useMeetingDetails      |

### Code Formatting & Variable Guidelines

- **Code Formatting**
  - Use **Prettier** for automatic code formatting after every file save.
  - Use **ESLint** for code linting and to enforce coding standards.

- **Variables**
  - Variables should have meaningful, descriptive names.
  - Declare all variables at the top of the function before use.

### CSS & SonarQube Analysis Guidelines

- **CSS**
  - Write CSS using **styled-components**.
  - Create CSS variables for colors, fonts, and other common styles under `:root`.

- **SonarQube Analysis**
  - Test coverage should be more than **80%**.
  - No code smells should be present.
  - No bugs should be present.
  - No vulnerabilities/security hotspots should be present.
  - Duplications should be less than **3%**.

### Data-TestIDs Guidelines

- Create `data-testid` attributes for all action elements like buttons, links, etc.
- Data-testids should be in the format `{page/section name}-{element name}` (e.g., `meeting-details-button`, `meeting-details-link`).
- For dynamic elements, use the identifier as `{page/section name}-{element name}-{label/name/index}` (e.g., `meeting-details-button-save`, `meeting-details-button-1`).

### Localization Guidelines

- All strings should be localized.
- Use the existing `customT` function for localization.
- All strings should be in the `en.json` file.
- Customer overrides should be in the customer's specific overridden file.
- Localization keys should be in the format `{modulename}:{key}` (e.g., `Execute:52WeekAvg`).

### Data Handling Guidelines

- Do not fetch all page data in the parent component and pass it down to child components.
- The page component should only handle rendering features and their order (personalization).
- Data should be handled at the section level.
- Use Redux for global data handling (but do not keep everything in Redux).
- Avoid redundant keys in Redux (e.g., `currentDivision` and `divisionCustomer`).
- Use hooks for local data handling.

### Debugging & Issue Resolution Guidelines

- When debugging or fixing issues, always analyze the problem with reference to the relevant code and component.
- Investigate the root cause before applying any fix.
- Document the issue, analysis, and solution for future reference.

### Must-Follow Copilot Guidelines

- Do one thing at a time; complete each step before starting the next.
- Always follow the instructions provided—do not improvise or make assumptions.
- Do not be over-smart; stick to the requested approach and standards.
- Ask for confirmation before moving to the next step or making additional changes.

### Documentation & Comments Guidelines

- Add comments to every component and method to improve maintainability and understanding.
- Comments should explain the purpose, logic, and any important details of the code.

### Precautions to Minimize PR Review Comments

- Write clear, self-explanatory code and add meaningful comments where logic is complex.
- Follow all naming, structure, and documentation guidelines so reviewers do not need to ask for clarification.
- Ensure all functions, components, and files are properly documented.
- Use consistent formatting and linting to avoid style-related comments.
- Address all TODOs and fix warnings before submitting a PR.
- Test thoroughly so reviewers do not need to flag missing test cases or edge conditions.

// TODO: Additional enhancements for Copilot instructions
// - Add example templates for components, hooks, tests, and configs
// - List common pitfalls & anti-patterns to avoid
// - Add contribution & review guidelines (PR process, code review expectations)
// - Document integration points (custom scripts, CLI tools, VS Code extensions)
// - Add references & resources (design systems, API docs, internal wikis)
// These will further improve Copilot's usefulness and onboarding experience.

