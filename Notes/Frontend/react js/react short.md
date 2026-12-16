# React Interview — Complete Master Guide

**830 questions · 19 topical sections · updated November 2026**

Use the Core guide for daily practice. Read each question, answer aloud in about 30–60 seconds, then compare with the concise answer. The Master guide includes advanced and legacy topics. Code examples are illustrations, not scripts to memorize; type them out and explain the trade-offs.

Version notes cross-checked against React documentation and React Router documentation in November 2026; implementation details are version-specific.

## Answering in a technical interview

1. **Answer directly** with a definition or decision.
2. **Explain why** or how it works.
3. **Give an example or trade-off** when asked for depth.

<a id="contents"></a>
## Complete linked table of contents

- **[1. Fundamentals, JSX & Virtual DOM](#section-01)** (57)
  - [1.1. Can React be used without JSX? How?](#qa-01-001)
  - [1.2. How would you add a page title and meta tags in a React application?](#qa-01-002)
  - [1.3. Does the cost of inline arrow functions in JSX always matter?](#qa-01-003)
  - [1.4. How does React keep DOM updates efficient?](#qa-01-004)
  - [1.5. How can we find the version of React at runtime in the browser?](#qa-01-005)
  - [1.6. How do you write comments in JSX?](#qa-01-006)
  - [1.7. How do style objects work in JSX (`style={{...}}`)?](#qa-01-007)
  - [1.8. How do you print falsy values in JSX?](#qa-01-008)
  - [1.9. How would you loop inside JSX?](#qa-01-009)
  - [1.10. What is the Virtual DOM, and how does React update the UI?](#qa-01-010)
  - [1.11. How is event handling in React different from plain HTML?](#qa-01-011)
  - [1.12. How does JSX help prevent injection attacks?](#qa-01-012)
  - [1.13. How do you pass an event handler or arguments to a JSX event?](#qa-01-013)
  - [1.14. How do you associate a label with an input in JSX?](#qa-01-014)
  - [1.15. What is React, and why would you use it?](#qa-01-015)
  - [1.16. Why do React component names begin with a capital letter?](#qa-01-016)
  - [1.17. What are the rules of JSX?](#qa-01-017)
  - [1.18. What is JSX, and how does it become browser-readable JavaScript?](#qa-01-018)
  - [1.19. What is React Dev Tools?](#qa-01-019)
  - [1.20. What is React Intl?](#qa-01-020)
  - [1.21. What is React proptype array with shape?](#qa-01-021)
  - [1.22. What is React scripts?](#qa-01-022)
  - [1.23. How are the render phase and commit phase different in React?](#qa-01-023)
  - [1.24. How is the Virtual DOM different from the real DOM?](#qa-01-024)
  - [1.25. How are error boundaries different from JavaScript try/catch?](#qa-01-025)
  - [1.26. How should React components be named for readability and debugging?](#qa-01-026)
  - [1.27. Can you import an SVG file and use it as a React component?](#qa-01-027)
  - [1.28. Can I use web components in React application?](#qa-01-028)
  - [1.29. Can you list down top websites or applications using React as front end framework?](#qa-01-029)
  - [1.30. What happens during the initial render of a React component?](#qa-01-030)
  - [1.31. Can a React component render nothing? How would you do that?](#qa-01-031)
  - [1.32. Render order of nested Parent → Child → GrandChild components?](#qa-01-032)
  - [1.33. Why does a React component need to return one root element?](#qa-01-033)
  - [1.34. What are inline conditional expressions?](#qa-01-034)
  - [1.35. What is the difference between declarative and imperative programming in React?](#qa-01-035)
  - [1.36. What is `createRoot()` and why replace `ReactDOM.render()`?](#qa-01-036)
  - [1.37. What is `React.createElement()`? What does it return?](#qa-01-037)
  - [1.38. What is a switching component, and when would you use one?](#qa-01-038)
  - [1.39. What does React.lazy do, and when would you use it?](#qa-01-039)
  - [1.40. Why React uses `className` over `class` attribute?](#qa-01-040)
  - [1.41. Why is `React-dom` a separate package from `React`?](#qa-01-041)
  - [1.42. What would be the common mistake of function being called every time the component renders?](#qa-01-042)
  - [1.43. Does React support all HTML attributes?](#qa-01-043)
  - [1.44. How do you update a previously rendered React element?](#qa-01-044)
  - [1.45. What types of values can a React component return?](#qa-01-045)
  - [1.46. Should I learn ES6 before learning React?](#qa-01-046)
  - [1.47. What are synthetic events in React?](#qa-01-047)
  - [1.48. What are the limitations of React?](#qa-01-048)
  - [1.49. What are the Pointer Events supported in React?](#qa-01-049)
  - [1.50. How can you format strings, numbers, and dates in a React app?](#qa-01-050)
  - [1.51. Does modern React support Internet Explorer?](#qa-01-051)
  - [1.52. What are the main differences between React and Angular?](#qa-01-052)
  - [1.53. What is the history behind React evolution?](#qa-01-053)
  - [1.54. What is the purpose of displayName class property?](#qa-01-054)
  - [1.55. Why does `0 && <Component/>` render "0" instead of nothing?](#qa-01-055)
  - [1.56. How does the newer JSX transform differ from the older transform?](#qa-01-056)
  - [1.57. What are decorators in React, and when might you encounter them?](#qa-01-057)
- **[2. Components, Props & State](#section-02)** (120)
  - [2.1. What is lifting state up?](#qa-02-001)
  - [2.2. What is prop drilling and why is it a problem?](#qa-02-002)
  - [2.3. What is React.Fragment and why is it useful?](#qa-02-003)
  - [2.4. What is state in React?](#qa-02-004)
  - [2.5. What is state mutation and how to prevent it?](#qa-02-005)
  - [2.6. What is the difference between props and state in React?](#qa-02-006)
  - [2.7. What are React Portals, and when would you use them?](#qa-02-007)
  - [2.8. What is the difference between controlled and uncontrolled components?](#qa-02-008)
  - [2.9. Can you explain event bubbling through a React portal rendered outside the DOM parent?](#qa-02-009)
  - [2.10. How do you pass dynamic values to JSX attributes?](#qa-02-010)
  - [2.11. Do React state updates merge objects automatically?](#qa-02-011)
  - [2.12. How do you set default value for uncontrolled component?](#qa-02-012)
  - [2.13. How does Immer help with immutable state updates?](#qa-02-013)
  - [2.14. How does React batch multiple state updates?](#qa-02-014)
  - [2.15. How do React components communicate with each other?](#qa-02-015)
  - [2.16. How do you read updated state immediately after dispatching an action?](#qa-02-016)
  - [2.17. If we have var, let, and const, why do we need state variables?](#qa-02-017)
  - [2.18. How do class components consume Context with contextType?](#qa-02-018)
  - [2.19. What happens if you forget the key prop when rendering a list?](#qa-02-019)
  - [2.20. Render props pattern — headless component sharing fetch logic?](#qa-02-020)
  - [2.21. When and why should you split React Context providers?](#qa-02-021)
  - [2.22. What are Keyed Fragments?](#qa-02-022)
  - [2.23. What are props?](#qa-02-023)
  - [2.24. What causes unnecessary re-renders in React? How to avoid them? (memoization, stable props, colocated state)?](#qa-02-024)
  - [2.25. What does React do differently when a `key` changes vs stays the same?](#qa-02-025)
  - [2.26. What is a reducer? Why must reducers be pure functions?](#qa-02-026)
  - [2.27. What is JSX spread attributes (`{...props}`)? What's the risk?](#qa-02-027)
  - [2.28. What is the controlled component pattern for reusable components?](#qa-02-028)
  - [2.29. What is the Controlled/Uncontrolled hybrid pattern?](#qa-02-029)
  - [2.30. What is the difference between a "key prop" warning and a "missing dependency" warning?](#qa-02-030)
  - [2.31. What is the difference between a transition and a regular (synchronous) state update in terms of interruptibility?](#qa-02-031)
  - [2.32. What is the Observer/Pub-Sub pattern's use in React outside of Context (e.g., a lightweight event bus for cross-cutting concerns)?](#qa-02-032)
  - [2.33. What is the purpose of default value in context?](#qa-02-033)
  - [2.34. What happens if you write a boolean prop without a value in JSX?](#qa-02-034)
  - [2.35. When should you NOT use Context for state?](#qa-02-035)
  - [2.36. Why is state update asynchronous?](#qa-02-036)
  - [2.37. When should you split a React component into smaller components?](#qa-02-037)
  - [2.38. Why are inline ref callbacks or functions not recommended?](#qa-02-038)
  - [2.39. What is a wrapper component?](#qa-02-039)
  - [2.40. What is the children prop in React, and why is it useful?](#qa-02-040)
  - [2.41. What is forwardRef, and when do you need it?](#qa-02-041)
  - [2.42. What is the difference between an Element and a Component?](#qa-02-042)
  - [2.43. What goes wrong when you use an array index as a key and reorder the list?](#qa-02-043)
  - [2.44. What is the `key` prop and why is it important?](#qa-02-044)
  - [2.45. What will happen if you use props in initial state?](#qa-02-045)
  - [2.46. Should you dispatch another action inside a reducer?](#qa-02-046)
  - [2.47. What can cause a React component to re-render unexpectedly?](#qa-02-047)
  - [2.48. Can you explain difference between `key`-based remounting and conditional rendering?](#qa-02-048)
  - [2.49. Can you explain conditional rendering in React?](#qa-02-049)
  - [2.50. What is a function component in React?](#qa-02-050)
  - [2.51. Given users = \\[{id:1, active:true}, {id:2, active:false}\\], find all active user IDs?](#qa-02-051)
  - [2.52. How do you pass data child → parent?](#qa-02-052)
  - [2.53. How do you prevent prop explosion in complex components?](#qa-02-053)
  - [2.54. How do you update arrays inside state?](#qa-02-054)
  - [2.55. How do you update nested objects inside state?](#qa-02-055)
  - [2.56. How would you create React class components without ES6?](#qa-02-056)
  - [2.57. How would you use and update the state object?](#qa-02-057)
  - [2.58. Is it ref argument available for all functions or class components?](#qa-02-058)
  - [2.59. Must prop be named as render for render props?](#qa-02-059)
  - [2.60. What is a reducer, and how does it manage state?](#qa-02-060)
  - [2.61. How would you manage the visibility of a modal or sidebar shared between components?](#qa-02-061)
  - [2.62. Do React list keys need to be unique across the entire application?](#qa-02-062)
  - [2.63. What causes re-renders in React, and how can you reduce unnecessary ones?](#qa-02-063)
  - [2.64. Where is state stored in a React application?](#qa-02-064)
  - [2.65. What are default props and PropTypes?](#qa-02-065)
  - [2.66. What are React elements vs React components?](#qa-02-066)
  - [2.67. What are stateful components?](#qa-02-067)
  - [2.68. What are presentational vs container components?](#qa-02-068)
  - [2.69. What are render props?](#qa-02-069)
  - [2.70. What are the guidelines to be followed for writing reducers?](#qa-02-070)
  - [2.71. What are the problems of using render props with pure components?](#qa-02-071)
  - [2.72. What happens if a component wrapped in `memo()` has its own state changes?](#qa-02-072)
  - [2.73. Why should we not update the state directly?](#qa-02-073)
  - [2.74. What is `createSlice()` and what does it contain? (name, initialState, reducers)?](#qa-02-074)
  - [2.75. What is an updater function? Should an updater function be used in all cases?](#qa-02-075)
  - [2.76. What is colocation in React?](#qa-02-076)
  - [2.77. What is composition vs inheritance in React?](#qa-02-077)
  - [2.78. What is flux?](#qa-02-078)
  - [2.79. What is Hot Module Replacement (HMR)? Why does it matter for React development?](#qa-02-079)
  - [2.80. What is prop inversion of control?](#qa-02-080)
  - [2.81. What is prop type narrowing with discriminated unions (conceptually, even pre-TS)?](#qa-02-081)
  - [2.82. What is server state vs client state?](#qa-02-082)
  - [2.83. What is a consumer?](#qa-02-083)
  - [2.84. What is test isolation, and why does it matter for React component tests?](#qa-02-084)
  - [2.85. What is the "render in a loop with composition" pattern vs a monolithic configurable component?](#qa-02-085)
  - [2.86. What are the advantages and trade-offs of a React SPA?](#qa-02-086)
  - [2.87. What is the difference between `interface` and `type` for defining props? When does it matter?](#qa-02-087)
  - [2.88. What is the difference between `setState()` and `replaceState()` methods?](#qa-02-088)
  - [2.89. What is the difference between normalized and nested state shape in a global store?](#qa-02-089)
  - [2.90. What are headless components?](#qa-02-090)
  - [2.91. What is the provider pattern?](#qa-02-091)
  - [2.92. What is the purpose of callback function as an argument of `setState()`?](#qa-02-092)
  - [2.93. What is the recommended approach of removing an array element in React state?](#qa-02-093)
  - [2.94. What is the render props pattern?](#qa-02-094)
  - [2.95. What is the risk of trusting `window.postMessage` data without validation in a React component?](#qa-02-095)
  - [2.96. What is the Slot pattern?](#qa-02-096)
  - [2.97. What is the state reducer pattern?](#qa-02-097)
  - [2.98. When did you get stuck while using React, and how did you fix it?](#qa-02-098)
  - [2.99. Why can't you update props in React?](#qa-02-099)
  - [2.100. Why do you not required to use inheritance?](#qa-02-100)
  - [2.101. Why we need to be careful when spreading props on DOM elements?](#qa-02-101)
  - [2.102. When do you need to use refs?](#qa-02-102)
  - [2.103. Why do you need additional care for component libraries while using forward refs?](#qa-02-103)
  - [2.104. Why is `isMounted()` an anti-pattern and what is the proper solution?](#qa-02-104)
  - [2.105. Why is calling `setState` inside `render` dangerous?](#qa-02-105)
  - [2.106. What is the difference between `super()` and `super(props)` in React using ES6 classes?](#qa-02-106)
  - [2.107. Which method must a class component implement?](#qa-02-107)
  - [2.108. What is a class component in React?](#qa-02-108)
  - [2.109. Can you explain data flow in React?](#qa-02-109)
  - [2.110. Does the statics object work with ES6 classes in React?](#qa-02-110)
  - [2.111. Is it mandatory to define constructor for React component?](#qa-02-111)
  - [2.112. How can a class component subscribe to one Context using contextType?](#qa-02-112)
  - [2.113. How was state initialized in older React.createClass components compared with ES6 classes?](#qa-02-113)
  - [2.114. What is the difference between Flow and PropTypes?](#qa-02-114)
  - [2.115. What is the constructor used for in a React class component?](#qa-02-115)
  - [2.116. What did unmountComponentAtNode do in older React versions?](#qa-02-116)
  - [2.117. Why do class components sometimes call super(props) in the constructor?](#qa-02-117)
  - [2.118. What is unidirectional data flow in React?](#qa-02-118)
  - [2.119. What will happen if you use `setState()` in constructor?](#qa-02-119)
  - [2.120. Why are String Refs legacy?](#qa-02-120)
- **[3. Rendering, Reconciliation & Lifecycle](#section-03)** (35)
  - [3.1. What happens in React’s commit phase?](#qa-03-001)
  - [3.2. What is React Fiber, and why was it introduced?](#qa-03-002)
  - [3.3. What is reconciliation, and how does React’s diffing algorithm work?](#qa-03-003)
  - [3.4. How does React work behind the scenes (render → reconciliation → commit)?](#qa-03-004)
  - [3.5. How is JavaScript strict mode different from React Strict Mode?](#qa-03-005)
  - [3.6. How does the React Fiber architecture change how rendering fundamentally works?](#qa-03-006)
  - [3.7. In what order do class mounting, state updates, and componentDidUpdate run?](#qa-03-007)
  - [3.8. What happens before React commits DOM updates?](#qa-03-008)
  - [3.9. What are Strict Mode's dev-only behaviors?](#qa-03-009)
  - [3.10. What is `getDerivedStateFromProps` and when would you use it?](#qa-03-010)
  - [3.11. What is `PureComponent` vs `Component` in class components?](#qa-03-011)
  - [3.12. Can you explain different trees are produced because of different elements?](#qa-03-012)
  - [3.13. What is the commit phase's "passive effects" vs "layout effects" ordering?](#qa-03-013)
  - [3.14. What is the methods order when component re-rendered?](#qa-03-014)
  - [3.15. Can you explain elements of the same type are compared attribute-wise?](#qa-03-015)
  - [3.16. Can you explain Strict Mode in React?](#qa-03-016)
  - [3.17. What is the structure of a React Fiber tree?](#qa-03-017)
  - [3.18. Is it possible to access a ref in the render method?](#qa-03-018)
  - [3.19. What are the different phases of component lifecycle?](#qa-03-019)
  - [3.20. What is `getSnapshotBeforeUpdate`?](#qa-03-020)
  - [3.21. What is `shouldComponentUpdate` and its functional equivalent?](#qa-03-021)
  - [3.22. What is event delegation in React?](#qa-03-022)
  - [3.23. What is the lifecycle methods order in mounting?](#qa-03-023)
  - [3.24. What is double buffering in React Fiber?](#qa-03-024)
  - [3.25. What is the recommended ordering of methods in component class?](#qa-03-025)
  - [3.26. Why do two sibling components with the same `key` cause a warning or misbehavior?](#qa-03-026)
  - [3.27. Why do you not need error boundaries for event handlers?](#qa-03-027)
  - [3.28. Why should not call setState in componentWillUnmount?](#qa-03-028)
  - [3.29. What are the three main steps React follows to update the screen?](#qa-03-029)
  - [3.30. How does React work behind the scenes?](#qa-03-030)
  - [3.31. What is the difference between mounting and updating in terms of effect behavior?](#qa-03-031)
  - [3.32. Should you use componentWillMount in a modern React application?](#qa-03-032)
  - [3.33. What are the lifecycle methods going to be deprecated in React v16?](#qa-03-033)
  - [3.34. Which is preferred option with in callback refs and findDOMNode()?](#qa-03-034)
  - [3.35. Why is a component constructor called only once?](#qa-03-035)
- **[4. Hooks (Core & Advanced)](#section-04)** (177)
  - [4.1. Can you explain `useMemo` vs `React.memo` — how are they different?](#qa-04-001)
  - [4.2. How does useRef differ from useState?](#qa-04-002)
  - [4.3. How is useTransition different from Suspense?](#qa-04-003)
  - [4.4. How can you avoid unstable dependencies in useEffect?](#qa-04-004)
  - [4.5. How does useEffect behave with a dependency array?](#qa-04-005)
  - [4.6. Can you combine **useReducer** with **useContext**?](#qa-04-006)
  - [4.7. Can you have multiple useEffect hooks in a single component?](#qa-04-007)
  - [4.8. How are useEffect, useLayoutEffect, and useInsertionEffect different?](#qa-04-008)
  - [4.9. Can you explain useEffect, including its cleanup and dependency array?](#qa-04-009)
  - [4.10. When does the cleanup function returned by useEffect run?](#qa-04-010)
  - [4.11. How can Context and custom Hooks work together for feature flags?](#qa-04-011)
  - [4.12. How would you manage event listeners with useEffect?](#qa-04-012)
  - [4.13. Can you explain fix a `useEffect` that has missing dependencies (the ESLint exhaustive-deps warning)?](#qa-04-013)
  - [4.14. How do reactive dependencies in the useEffect dependency array affect its execution behavior?](#qa-04-014)
  - [4.15. How do you fetch data with `useEffect`? What are the pitfalls?](#qa-04-015)
  - [4.16. How does `useOptimistic` (React 19) differ from manually managing optimistic state with `useState`?](#qa-04-016)
  - [4.17. How does `useRef` differ from a regular variable?](#qa-04-017)
  - [4.18. How does useLayoutEffect work during server-side rendering (SSR)?](#qa-04-018)
  - [4.19. When would you use useReducer instead of useState?](#qa-04-019)
  - [4.20. What can cause an infinite loop in useEffect?](#qa-04-020)
  - [4.21. Does useImperativeHandle require forwardRef in React 19?](#qa-04-021)
  - [4.22. In what order do multiple useEffect Hooks execute?](#qa-04-022)
  - [4.23. What happens when you omit the useEffect dependency array?](#qa-04-023)
  - [4.24. How do you manage useEffect dependencies correctly?](#qa-04-024)
  - [4.25. Can you explain react.useMemo() memoizing a JSX element to skip a child's re-render?](#qa-04-025)
  - [4.26. When does the setup function inside useEffect run?](#qa-04-026)
  - [4.27. What is a stale closure in useEffect, and how do you fix it?](#qa-04-027)
  - [4.28. How do you handle subscriptions safely in useEffect?](#qa-04-028)
  - [4.29. When does useEffect cleanup run before the next effect?](#qa-04-029)
  - [4.30. Can you explain useEffect mount/unmount order when toggling between two sibling components?](#qa-04-030)
  - [4.31. When do useEffect and useLayoutEffect run relative to browser paint?](#qa-04-031)
  - [4.32. Why should you not make the useEffect callback itself async?](#qa-04-032)
  - [4.33. What happens when useEffect has an empty dependency array?](#qa-04-033)
  - [4.34. Can you explain useMemo recomputing when a dependency array value is a new array reference each render?](#qa-04-034)
  - [4.35. Can you explain useTransition marking a state update as non-urgent?](#qa-04-035)
  - [4.36. What are common `useEffect` mistakes?](#qa-04-036)
  - [4.37. What are the differences between `useEffect` and the experimental `useEvent`/Effect Event pattern?](#qa-04-037)
  - [4.38. How do Effect Events compare with ordinary useEffect callbacks?](#qa-04-038)
  - [4.39. What are the use cases of useContext hook?](#qa-04-039)
  - [4.40. What is the use of useEffect React Hooks?](#qa-04-040)
  - [4.41. What happens if you return a Promise from useEffect?](#qa-04-041)
  - [4.42. What is useContext? What are the steps to follow for useContext?](#qa-04-042)
  - [4.43. What is `useLayoutEffect` and how does it differ from `useEffect`?](#qa-04-043)
  - [4.44. What is `useReducer` vs `useState`?](#qa-04-044)
  - [4.45. What is an infinite `useEffect` loop and how does it happen?](#qa-04-045)
  - [4.46. What is Formik / React Hook Form used for?](#qa-04-046)
  - [4.47. What is React Hook Form and why is it popular?](#qa-04-047)
  - [4.48. What is React Query (TanStack Query) / SWR, and why use them over manual `useEffect` fetching?](#qa-04-048)
  - [4.49. What is React.memo? How is it different from useMemo and useCallback?](#qa-04-049)
  - [4.50. What is React’s use() API and how does it differ from regular Hooks?](#qa-04-050)
  - [4.51. What is the `useEffect` cleanup function?](#qa-04-051)
  - [4.52. What is the difference between useMemo and useCallback?](#qa-04-052)
  - [4.53. What is the difference between useState and useRef hook?](#qa-04-053)
  - [4.54. What problems does React Query solve vs raw `useEffect` fetching?](#qa-04-054)
  - [4.55. How does React Context help you avoid prop drilling?](#qa-04-055)
  - [4.56. What's a common pitfall when using useContext with objects?](#qa-04-056)
  - [4.57. When does a child's useEffect cleanup run vs the parent's cleanup?](#qa-04-057)
  - [4.58. When is `useMemo`/`useCallback` actually worth it? Cost of overusing?](#qa-04-058)
  - [4.59. When should you use Redux/Zustand instead of Context + `useState`?](#qa-04-059)
  - [4.60. Why is storing derived values in `useState` (and syncing via `useEffect`) usually an anti-pattern?](#qa-04-060)
  - [4.61. How do you cancel a fetch request when a React component unmounts?](#qa-04-061)
  - [4.62. What are Actions and form Actions in modern React?](#qa-04-062)
  - [4.63. Can you explain calling a hook conditionally inside an if block?](#qa-04-063)
  - [4.64. Can Hooks be used in class components?](#qa-04-064)
  - [4.65. Can React Hooks replace Redux?](#qa-04-065)
  - [4.66. Can useRef be used to store previous values?](#qa-04-066)
  - [4.67. Can useState take a function as an initial value?](#qa-04-067)
  - [4.68. Can you describe the useMemo() Hook?](#qa-04-068)
  - [4.69. Can you dispatch multiple actions in a row with useReducer?](#qa-04-069)
  - [4.70. Can you explain how useState works internally?](#qa-04-070)
  - [4.71. When would you use a custom Hook instead of a higher-order component or render prop?](#qa-04-071)
  - [4.72. How do you clean up side effects in a React component?](#qa-04-072)
  - [4.73. How do React Hooks differ from class components?](#qa-04-073)
  - [4.74. Do Hooks cover all the functionalities provided by the classes?](#qa-04-074)
  - [4.75. Do Hooks replace render props and higher order components?](#qa-04-075)
  - [4.76. Does React Hook work with static typing?](#qa-04-076)
  - [4.77. What types of Hooks are available in React?](#qa-04-077)
  - [4.78. How would you build a simple component using React Hooks?](#qa-04-078)
  - [4.79. Can you explain React Hooks and why they were introduced?](#qa-04-079)
  - [4.80. What are Custom Hooks?](#qa-04-080)
  - [4.81. How do you share state logic between components using custom hooks?](#qa-04-081)
  - [4.82. Can You Use Multiple Contexts in One Component?](#qa-04-082)
  - [4.83. Can you use useRef to persist values across renders?](#qa-04-083)
  - [4.84. How can you combine React Hooks to share stateful logic?](#qa-04-084)
  - [4.85. Can you explain defining a child component inside a parent's render function?](#qa-04-085)
  - [4.86. Do I need to rewrite all my class components with hooks?](#qa-04-086)
  - [4.87. Does useMemo prevent re-rendering of child components?](#qa-04-087)
  - [4.88. Types of side effects in React component?](#qa-04-088)
  - [4.89. Can you explain how to create a simple React Hooks example program?](#qa-04-089)
  - [4.90. What are the Rules of Hooks, and why must you follow them?](#qa-04-090)
  - [4.91. Can you explain force-updating a component after mutating a ref directly?](#qa-04-091)
  - [4.92. Can you explain functional update vs direct update?](#qa-04-092)
  - [4.93. How does React track Hooks internally?](#qa-04-093)
  - [4.94. How do Hooks help manage component state?](#qa-04-094)
  - [4.95. How do you avoid unnecessary object/function recreation?](#qa-04-095)
  - [4.96. How do you avoid unnecessary re-renders caused by Context?](#qa-04-096)
  - [4.97. How do you create and consume Context?](#qa-04-097)
  - [4.98. How do you integrate a non-React library (e.g., D3, Leaflet)?](#qa-04-098)
  - [4.99. How do you manage focus after navigation in a SPA?](#qa-04-099)
  - [4.100. How do you pass parent data to the 5th child component?](#qa-04-100)
  - [4.101. How do you prevent an expensive component from blocking user input (e.g., a large table filtering as you type)?](#qa-04-101)
  - [4.102. How do you share logic between a Hook and an effect cleanup safely (avoiding duplicated subscribe/unsubscribe code)?](#qa-04-102)
  - [4.103. How do you use useRef to focus an input in React?](#qa-04-103)
  - [4.104. How does useLayoutEffect cause layout thrashing?](#qa-04-104)
  - [4.105. How does `useReducer` works? Explain with an example?](#qa-04-105)
  - [4.106. How does the performance of using Hooks will differ in comparison with the classes?](#qa-04-106)
  - [4.107. How should you structure a large React application?](#qa-04-107)
  - [4.108. How can you avoid unnecessary re-renders in a React application?](#qa-04-108)
  - [4.109. How would you ensure hooks followed the rules in your project?](#qa-04-109)
  - [4.110. How would you optimize a slow React application?](#qa-04-110)
  - [4.111. Is dispatch from useReducer asynchronous and does it update state immediately?](#qa-04-111)
  - [4.112. Is Hooks cover all use cases for classes?](#qa-04-112)
  - [4.113. Does a React state setter update the state variable immediately?](#qa-04-113)
  - [4.114. What makes a custom Hook easy to maintain?](#qa-04-114)
  - [4.115. Map class lifecycle methods to hooks?](#qa-04-115)
  - [4.116. Why might you memoize a Context provider value?](#qa-04-116)
  - [4.117. What does React Compiler optimize automatically?](#qa-04-117)
  - [4.118. How do you safely manage timers and intervals in React?](#qa-04-118)
  - [4.119. What is the React use() API, and when is it useful?](#qa-04-119)
  - [4.120. Can you explain useCallback returning a stable function reference across re-renders?](#qa-04-120)
  - [4.121. What happens when a useCallback dependency stays unchanged?](#qa-04-121)
  - [4.122. Can you explain useDeferredValue keeping input responsive during an expensive re-render?](#qa-04-122)
  - [4.123. What is referential equality, and why does it matter so much in React?](#qa-04-123)
  - [4.124. When does useMemo recalculate a value?](#qa-04-124)
  - [4.125. Can you explain useRef does not cause re-render?](#qa-04-125)
  - [4.126. How would you track the previous value of a prop or state with useRef?](#qa-04-126)
  - [4.127. Can you explain useTransition keeps UI responsive?](#qa-04-127)
  - [4.128. What are Custom React Hooks, and How Can You Develop One?](#qa-04-128)
  - [4.129. What are the best practices for using React Hooks?](#qa-04-129)
  - [4.130. What are Higher-Order Components (HOCs)?](#qa-04-130)
  - [4.131. What are stateless components?](#qa-04-131)
  - [4.132. What are the common usecases of useRef hook?](#qa-04-132)
  - [4.133. What are the rules needs to follow for hooks?](#qa-04-133)
  - [4.134. What are the rules that must be followed while using React Hooks?](#qa-04-134)
  - [4.135. What are the sources used for introducing hooks?](#qa-04-135)
  - [4.136. What are the usecases of useLayoutEffect?](#qa-04-136)
  - [4.137. What do useActionState and useFormStatus do for React forms?](#qa-04-137)
  - [4.138. What happens if you call `useState` conditionally?](#qa-04-138)
  - [4.139. What happens if you use useLayoutEffect for non-layout logic?](#qa-04-139)
  - [4.140. What is `useActionState` (React 19)?](#qa-04-140)
  - [4.141. What is `useCallback` and why is it used?](#qa-04-141)
  - [4.142. What does useDebugValue do?](#qa-04-142)
  - [4.143. How do useDeferredValue and useTransition differ?](#qa-04-143)
  - [4.144. What is `useId`? Why was it added?](#qa-04-144)
  - [4.145. When would you use useImperativeHandle in React?](#qa-04-145)
  - [4.146. What is `useReducer`? Why do you use useReducer?](#qa-04-146)
  - [4.147. What is `useRef`? What are its two main use cases?](#qa-04-147)
  - [4.148. What is useState() in React?](#qa-04-148)
  - [4.149. What is useSyncExternalStore, and when would you use it?](#qa-04-149)
  - [4.150. What is a "smart" vs "dumb" component?](#qa-04-150)
  - [4.151. What is a monorepo and how does it relate to React projects?](#qa-04-151)
  - [4.152. What is a render prop? How does it compare to Hooks?](#qa-04-152)
  - [4.153. What is focus management and why does it matter?](#qa-04-153)
  - [4.154. What is lazy initialization in `useState`?](#qa-04-154)
  - [4.155. What is the purpose of eslint plugin for hooks?](#qa-04-155)
  - [4.156. What is the `React-error-boundary` library?](#qa-04-156)
  - [4.157. What is the `useTransition` hook for performance?](#qa-04-157)
  - [4.158. What is the container/presenter pattern and is it still relevant?](#qa-04-158)
  - [4.159. What is the difference between `startTransition` and `useTransition`?](#qa-04-159)
  - [4.160. What is the difference between a development build and a production build of a React app?](#qa-04-160)
  - [4.161. What is the difference between optimistic and pessimistic updates?](#qa-04-161)
  - [4.162. What is the order of hook execution in a component?](#qa-04-162)
  - [4.163. What is the risk of using `key` to force-remount a component during a transition?](#qa-04-163)
  - [4.164. What is the stable release for hooks support?](#qa-04-164)
  - [4.165. What is the testing pyramid for a React app?](#qa-04-165)
  - [4.166. What is the use() hook in React 19?](#qa-04-166)
  - [4.167. What is the useId hook and when should you use it?](#qa-04-167)
  - [4.168. What is useInsertionEffect and who should use it?](#qa-04-168)
  - [4.169. What are the two important Rules of Hooks?](#qa-04-169)
  - [4.170. What types of values can `useState` hold?](#qa-04-170)
  - [4.171. When should you avoid using React’s useId?](#qa-04-171)
  - [4.172. When should you still apply manual performance optimizations in React?](#qa-04-172)
  - [4.173. Why do React Hooks make use of refs?](#qa-04-173)
  - [4.174. Why do we use array destructuring (square brackets notation) in `useState`?](#qa-04-174)
  - [4.175. Why React tab is not showing up in DevTools?](#qa-04-175)
  - [4.176. Why use functional updates with `useState`?](#qa-04-176)
  - [4.177. When to use a Class Component over a Function Component?](#qa-04-177)
- **[5. Performance Optimization](#section-05)** (69)
  - [5.1. Can you explain a React component re-renders again and again but you never called setState. Why?](#qa-05-001)
  - [5.2. When is component memoization worth using?](#qa-05-002)
  - [5.3. Can you explain techniques for dynamic code splitting and lazy loading in multi-route SPAs?](#qa-05-003)
  - [5.4. Given a slow React tree, how do you identify and fix the performance bottleneck?](#qa-05-004)
  - [5.5. How do you reduce the performance cost of a component that re-renders on every scroll event?](#qa-05-005)
  - [5.6. How does `React.memo` prevent re-renders? Limitations?](#qa-05-006)
  - [5.7. How does React Context work? When can it hurt performance?](#qa-05-007)
  - [5.8. How would you optimize a React application rendering 100k+ items in a list? (virtualization, windowing, pagination)?](#qa-05-008)
  - [5.9. How does React apply queued state updates on the next render?](#qa-05-009)
  - [5.10. How does React.memo behave when a child receives an object prop?](#qa-05-010)
  - [5.11. What happens when you call a state updater function in React?](#qa-05-011)
  - [5.12. What are React Suspense and React.lazy? How do they enable code splitting?](#qa-05-012)
  - [5.13. When would you use `React.memo`?](#qa-05-013)
  - [5.14. What is `shouldComponentUpdate`? How does it relate to `React.memo`?](#qa-05-014)
  - [5.15. What is code splitting and how does React.lazy work internally?](#qa-05-015)
  - [5.16. What is code splitting? How with `React.lazy`/`Suspense`?](#qa-05-016)
  - [5.17. What is route based code splitting?](#qa-05-017)
  - [5.18. What is the main performance pitfall of Context?](#qa-05-018)
  - [5.19. What is the purpose of Suspense beyond lazy loading?](#qa-05-019)
  - [5.20. What is the React DevTools Profiler used for?](#qa-05-020)
  - [5.21. When does `React.memo` NOT help?](#qa-05-021)
  - [5.22. When is useCallback useful?](#qa-05-022)
  - [5.23. Why does React re-render the whole component function on every update rather than patching just changed JSX?](#qa-05-023)
  - [5.24. What is the difference between virtualization and windowing? Trade-offs?](#qa-05-024)
  - [5.25. What is the Profiler API?](#qa-05-025)
  - [5.26. What are loadable components?](#qa-05-026)
  - [5.27. Can you explain a user complains about slow UI after data load --- how would you optimize rendering and improve UX?](#qa-05-027)
  - [5.28. What are React’s resource preloading APIs used for?](#qa-05-028)
  - [5.29. Can a re-render happen without a commit?](#qa-05-029)
  - [5.30. Can you force a component to re-render without calling setState?](#qa-05-030)
  - [5.31. What is canary deployment, and why is it useful for React apps?](#qa-05-031)
  - [5.32. Can you explain context re-render behavior – what should you know?](#qa-05-032)
  - [5.33. Can you explain cSS Animation Jank: A CSS animation is janky on mobile – how to identify and fix?](#qa-05-033)
  - [5.34. What does React Compiler do at build time?](#qa-05-034)
  - [5.35. How would you deploy a React application to staging and validate it?](#qa-05-035)
  - [5.36. Does the lazy function support named exports?](#qa-05-036)
  - [5.37. Does a child always re-render when its parent re-renders?](#qa-05-037)
  - [5.38. Can you explain the concept of "controlled re‑render boundaries"?](#qa-05-038)
  - [5.39. Can you explain follow-up: What if we set the SAME value?](#qa-05-039)
  - [5.40. How would you prevent re-renders in React?](#qa-05-040)
  - [5.41. How would you re-render the view when the browser is resized?](#qa-05-041)
  - [5.42. How would you implement a robust frontend monitoring and logging system?](#qa-05-042)
  - [5.43. How would you improve Web Vitals (LCP, CLS, INP)?](#qa-05-043)
  - [5.44. How would you optimize a React list with 100,000 items?](#qa-05-044)
  - [5.45. Is it good to use arrow functions in render methods?](#qa-05-045)
  - [5.46. Name a few techniques to optimize React app performance?](#qa-05-046)
  - [5.47. How do you avoid a poor user experience while feature flags are loading?](#qa-05-047)
  - [5.48. What are common React performance optimization techniques? (practical guide)?](#qa-05-048)
  - [5.49. What are common React performance pitfalls?](#qa-05-049)
  - [5.50. What happens if a child uses React.memo() and parent props don't change?](#qa-05-050)
  - [5.51. What is a selector function? Why is memoizing selectors (e.g., with `reselect`) important?](#qa-05-051)
  - [5.52. What is the "render props waterfall" performance risk?](#qa-05-052)
  - [5.53. What will happen by defining nested function components?](#qa-05-053)
  - [5.54. Why are keys important in lists? What happens if keys are unstable?](#qa-05-054)
  - [5.55. Why function is preferred over object for `setState()`?](#qa-05-055)
  - [5.56. Why we need to pass a function to setState()?](#qa-05-056)
  - [5.57. How would you improve a React application with poor SEO and slow time to interactive (TTI)?](#qa-05-057)
  - [5.58. What is the 'why did you render' library?](#qa-05-058)
  - [5.59. How does the browser rendering pipeline work?](#qa-05-059)
  - [5.60. What is windowing technique?](#qa-05-060)
  - [5.61. What strategies would you use to improve page load time for a global audience? (CDN, lazy loading, code splitting, image optimization)?](#qa-05-061)
  - [5.62. When would you still manually optimize components instead of relying on React Compiler?](#qa-05-062)
  - [5.63. How does React identify expensive calculations and renders?](#qa-05-063)
  - [5.64. How would you investigate a React performance bottleneck using DevTools?](#qa-05-064)
  - [5.65. What would you check first when improving an existing website’s performance?](#qa-05-065)
  - [5.66. What are Web Vitals and why do they matter?](#qa-05-066)
  - [5.67. How would you identify and fix a memory leak in a production React SPA?](#qa-05-067)
  - [5.68. What is `flushSync`? When would you need it?](#qa-05-068)
  - [5.69. What is image lazy-loading in React? How do you implement it?](#qa-05-069)
- **[6. Context API & State Management (Redux/Zustand/MobX)](#section-06)** (77)
  - [6.1. Why would you use Redux instead of local component state?](#qa-06-001)
  - [6.2. Compare Redux, MobX, Recoil/Jotai, Zustand, and Context for a large-scale app?](#qa-06-002)
  - [6.3. What is a container component in Redux?](#qa-06-003)
  - [6.4. Can you explain context vs Redux – when to choose which?](#qa-06-004)
  - [6.5. How do you handle async logic with Redux Toolkit?](#qa-06-005)
  - [6.6. How do you get redux scaffolding using create-React-app?](#qa-06-006)
  - [6.7. How do you manage global state? Compare Context, Redux, and modern alternatives?](#qa-06-007)
  - [6.8. How do you persist Redux/Zustand state across page reloads?](#qa-06-008)
  - [6.9. How do you test components connected to Redux/Zustand?](#qa-06-009)
  - [6.10. How does Redux Toolkit work internally?](#qa-06-010)
  - [6.11. How Redux Form `initialValues` get updated from state?](#qa-06-011)
  - [6.12. How Relay is different from Redux?](#qa-06-012)
  - [6.13. How do you configure a Redux Toolkit store?](#qa-06-013)
  - [6.14. How would you reset state in Redux?](#qa-06-014)
  - [6.15. How should you organize a Redux application?](#qa-06-015)
  - [6.16. How does connect() work in React Redux, and what is the modern alternative?](#qa-06-016)
  - [6.17. How do you define a Redux Toolkit slice?](#qa-06-017)
  - [6.18. Why is immutability important in Redux state updates?](#qa-06-018)
  - [6.19. How do you dispatch an action created by Redux Toolkit?](#qa-06-019)
  - [6.20. How is Redux different from the React Context API?](#qa-06-020)
  - [6.21. Should I keep all component's state in Redux store?](#qa-06-021)
  - [6.22. What are Redux selectors and why use them?](#qa-06-022)
  - [6.23. What are the advantages of formik over redux form library?](#qa-06-023)
  - [6.24. What are the three main principles of Redux?](#qa-06-024)
  - [6.25. What are the differences between `call()` and `put()` in redux-saga?](#qa-06-025)
  - [6.26. How are Redux and MobX different as state-management approaches?](#qa-06-026)
  - [6.27. What is middleware in Redux? Example?](#qa-06-027)
  - [6.28. What is Redux and why is it used?](#qa-06-028)
  - [6.29. What is Redux Toolkit, and why is it recommended?](#qa-06-029)
  - [6.30. What is the Context API? When should you use it instead of prop drilling?](#qa-06-030)
  - [6.31. What is the difference between Context API and Redux Toolkit?](#qa-06-031)
  - [6.32. What is Zustand and how does it differ from Redux?](#qa-06-032)
  - [6.33. When should you use Context vs. Redux/Zustand?](#qa-06-033)
  - [6.34. Where and why have you used Redux Toolkit in your projects?](#qa-06-034)
  - [6.35. Can Redux only be used with React?](#qa-06-035)
  - [6.36. Can you explain careful selection of complementary packages?](#qa-06-036)
  - [6.37. What is a presentational component in Redux?](#qa-06-037)
  - [6.38. Do I need to keep all my state into Redux? Should I ever use React internal state?](#qa-06-038)
  - [6.39. Do you need to have a particular build tool to use Redux?](#qa-06-039)
  - [6.40. How would you access Redux store outside a component?](#qa-06-040)
  - [6.41. What are the trade-offs of static typing in Flux-style and Redux applications?](#qa-06-041)
  - [6.42. Give an example of Reselect usage?](#qa-06-042)
  - [6.43. Explain reducers and extraReducers – when to use each?](#qa-06-043)
  - [6.44. What are the downsides of Redux compared to Flux?](#qa-06-044)
  - [6.45. What are the features of Redux DevTools?](#qa-06-045)
  - [6.46. What are the main features of Redux Form?](#qa-06-046)
  - [6.47. How do you avoid unnecessary re-renders with `useSelector`?](#qa-06-047)
  - [6.48. What are the main features of Reselect library?](#qa-06-048)
  - [6.49. What are typical middleware choices for handling asynchronous calls in Redux?](#qa-06-049)
  - [6.50. What is an action in Redux?](#qa-06-050)
  - [6.51. What is createAsyncThunk() and why is it used?](#qa-06-051)
  - [6.52. What is Jotai and how does the atomic model work?](#qa-06-052)
  - [6.53. What is MobX?](#qa-06-053)
  - [6.54. What is Recoil/Jotai? What problem do atom-based libraries solve?](#qa-06-054)
  - [6.55. What is Redux Form?](#qa-06-055)
  - [6.56. What is Redux Thunk vs Redux Saga?](#qa-06-056)
  - [6.57. What is Redux Thunk?](#qa-06-057)
  - [6.58. What is redux-saga?](#qa-06-058)
  - [6.59. What is Redux?](#qa-06-059)
  - [6.60. What is the "single source of truth" principle in state management?](#qa-06-060)
  - [6.61. What is the `useSelector` / `useDispatch` pattern in Redux?](#qa-06-061)
  - [6.62. What is the difference between global state and server state (cache)?](#qa-06-062)
  - [6.63. What is the flux architecture pattern?](#qa-06-063)
  - [6.64. What is the mental model of redux-saga?](#qa-06-064)
  - [6.65. What is the proper way to access Redux store?](#qa-06-065)
  - [6.66. What is the purpose of the constants in Redux?](#qa-06-066)
  - [6.67. What is the use of the `ownProps` parameter in `mapStateToProps()` and `mapDispatchToProps()`?](#qa-06-067)
  - [6.68. What problems does Redux solve in large React applications?](#qa-06-068)
  - [6.69. Whats the purpose of `at` symbol in the Redux connect decorator?](#qa-06-069)
  - [6.70. How would you provide feature flags throughout a React application?](#qa-06-070)
  - [6.71. When would you decide NOT to use Redux and choose a simpler solution?](#qa-06-071)
  - [6.72. Why are Redux state functions called reducers?](#qa-06-072)
  - [6.73. What is reselect and how it works?](#qa-06-073)
  - [6.74. What is createSlice() and what does it contain?](#qa-06-074)
  - [6.75. What is the Provider hell problem, and how do you avoid it?](#qa-06-075)
  - [6.76. Can you explain the Redux Toolkit flow?](#qa-06-076)
  - [6.77. How does async flow work in Redux Toolkit?](#qa-06-077)
- **[7. Routing & Navigation](#section-07)** (32)
  - [7.1. What do useParams, useNavigate and useSearchParams do in React Router?](#qa-07-001)
  - [7.2. How do you prevent open redirect vulnerabilities in a React Router app (e.g., a `?redirect=` query param)?](#qa-07-002)
  - [7.3. How do you test a component with React Router routes?](#qa-07-003)
  - [7.4. How React Router is different from history library?](#qa-07-004)
  - [7.5. How can data be passed between routes in React Router?](#qa-07-005)
  - [7.6. What are nested routes in React Router v6?](#qa-07-006)
  - [7.7. What are route actions in React Router?](#qa-07-007)
  - [7.8. What are route loaders in React Router v6.4+?](#qa-07-008)
  - [7.9. What are the `<Router>` components of React Router v6?](#qa-07-009)
  - [7.10. What is client-side routing? How does it differ from server routing?](#qa-07-010)
  - [7.11. What is React Router and what are its main components?](#qa-07-011)
  - [7.12. What is route matching precedence in React Router v6?](#qa-07-012)
  - [7.13. What is the difference between `Router` and `Link` in React Router?](#qa-07-013)
  - [7.14. How do you define nested routes (v6+)?](#qa-07-014)
  - [7.15. How do you implement a layout route (shared header/sidebar across multiple pages)?](#qa-07-015)
  - [7.16. How do you implement protected/private routes?](#qa-07-016)
  - [7.17. What is the difference between BrowserRouter and HashRouter?](#qa-07-017)
  - [7.18. How do you redirect after a successful form submission/mutation?](#qa-07-018)
  - [7.19. How does client-side routing work?](#qa-07-019)
  - [7.20. How is React different from Angular or Vue?](#qa-07-020)
  - [7.21. What is the difference between `useNavigate` and `<Navigate>`?](#qa-07-021)
  - [7.22. How do you pass state through navigation without putting it in the URL?](#qa-07-022)
  - [7.23. How do you protect routes (auth guards)?](#qa-07-023)
  - [7.24. How do you prevent navigation away from a page with unsaved changes?](#qa-07-024)
  - [7.25. What are search params and how do you use them?](#qa-07-025)
  - [7.26. What are loaders and actions (v6.4+ data APIs)?](#qa-07-026)
  - [7.27. What is `<NavLink>`? How does it differ from `<Link>`?](#qa-07-027)
  - [7.28. What is the purpose of `push()` and `replace()` methods of `history`?](#qa-07-028)
  - [7.29. How do you programmatically navigate using React Router v4?](#qa-07-029)
  - [7.30. How would you get query parameters in React Router v4?](#qa-07-030)
  - [7.31. What are the benefits of React Router V4?](#qa-07-031)
  - [7.32. How did routing syntax change from React Router v5 to v6?](#qa-07-032)
- **[8. Forms & Controlled Components](#section-08)** (14)
  - [8.1. How do you do form validation in React without a library?](#qa-08-001)
  - [8.2. What is Formik?](#qa-08-002)
  - [8.3. What is the popular choice for form handling?](#qa-08-003)
  - [8.4. How do you build a controlled form in React?](#qa-08-004)
  - [8.5. How would you prevent a function from being called multiple times?](#qa-08-005)
  - [8.6. What is a factory/builder pattern for creating typed, reusable form field components?](#qa-08-006)
  - [8.7. What is the difference between `onChange` and `onInput` in React forms?](#qa-08-007)
  - [8.8. How do you handle a form submit without refreshing the page?](#qa-08-008)
  - [8.9. How do you prevent a user from submitting the same form twice?](#qa-08-009)
  - [8.10. How do you show validation errors accessibly?](#qa-08-010)
  - [8.11. How do you upload a file from a React form?](#qa-08-011)
  - [8.12. How do you handle checkbox and select values in a controlled form?](#qa-08-012)
  - [8.13. How would you handle dependent fields in a large form?](#qa-08-013)
  - [8.14. How do you decide between a form library and ordinary React state?](#qa-08-014)
- **[9. Data Fetching & React Query/Suspense](#section-09)** (22)
  - [9.1. How do you deduplicate identical simultaneous requests?](#qa-09-001)
  - [9.2. How does the data-fetching process work with Suspense?](#qa-09-002)
  - [9.3. How do staleTime and gcTime affect TanStack Query caching?](#qa-09-003)
  - [9.4. How do SWR and TanStack Query compare for data fetching?](#qa-09-004)
  - [9.5. What are the patterns for data fetching in React?](#qa-09-005)
  - [9.6. What is `Suspense`? How does it work for data fetching?](#qa-09-006)
  - [9.7. What is an optimistic update in TanStack Query, and how would you implement it?](#qa-09-007)
  - [9.8. What is parallel data fetching in Server Components, and why does it matter?](#qa-09-008)
  - [9.9. What is parallel vs sequential data fetching?](#qa-09-009)
  - [9.10. What is prefetching in React Query? When would you use it?](#qa-09-010)
  - [9.11. What is React Query (TanStack Query)?](#qa-09-011)
  - [9.12. What is React Query's caching model?](#qa-09-012)
  - [9.13. What is the difference between `isLoading` and `isFetching` in React Query?](#qa-09-013)
  - [9.14. What is the difference between a "query" and a "mutation" in React Query?](#qa-09-014)
  - [9.15. Why can Suspense boundaries be nested, and what determines which one catches a given suspension?](#qa-09-015)
  - [9.16. What is `useInfiniteQuery`? When is it used?](#qa-09-016)
  - [9.17. What is optimistic UI? How do you implement it?](#qa-09-017)
  - [9.18. What is query invalidation? How do you trigger a refetch after a mutation?](#qa-09-018)
  - [9.19. How do you cancel a query automatically when its component unmounts?](#qa-09-019)
  - [9.20. How does React prioritize work with its Scheduler?](#qa-09-020)
  - [9.21. What does it mean for a component to "suspend"? What triggers it?](#qa-09-021)
  - [9.22. What is SWR?](#qa-09-022)
- **[10. React 18/19, Concurrent Features](#section-10)** (22)
  - [10.1. How would you ensure a React app performs well at 100k concurrent users?](#qa-10-001)
  - [10.2. Is it possible to prevent automatic batching?](#qa-10-002)
  - [10.3. What are React 19 Actions?](#qa-10-003)
  - [10.4. What are Server Actions (React 19 / Next.js)?](#qa-10-004)
  - [10.5. What are the most important React 19 features?](#qa-10-005)
  - [10.6. What is Concurrent Rendering?](#qa-10-006)
  - [10.7. What is concurrent rendering? When does it help vs hurt?](#qa-10-007)
  - [10.8. What is streaming SSR and how does React 18+ improve it?](#qa-10-008)
  - [10.9. How does concurrent rendering help React prioritize updates?](#qa-10-009)
  - [10.10. What is the "two render passes" behavior you might see in React 18 Strict Mode, and why doesn't it indicate a bug by itself?](#qa-10-010)
  - [10.11. What are Server Actions, and when would you use them?](#qa-10-011)
  - [10.12. What is the difference between async mode and concurrent mode?](#qa-10-012)
  - [10.13. What are the key features introduced in React 18?](#qa-10-013)
  - [10.14. How does React Compiler preserve the behavior of components?](#qa-10-014)
  - [10.15. When can concurrent rendering add complexity instead of improving performance?](#qa-10-015)
  - [10.16. Can I use JavaScript urls in react16.9?](#qa-10-016)
  - [10.17. Is there a functional-component equivalent of error boundaries?](#qa-10-017)
  - [10.18. What is `startTransition`?](#qa-10-018)
  - [10.19. How does React break rendering into work units and schedule them?](#qa-10-019)
  - [10.20. Are custom DOM attributes supported in React v16?](#qa-10-020)
  - [10.21. Can you explain batching in React 18 vs React 17?](#qa-10-021)
  - [10.22. What is the behavior of uncaught errors in React 16?](#qa-10-022)
- **[11. SSR, Next.js & Server Components](#section-11)** (39)
  - [11.1. Can you explain browser downloads the JS bundle (hydration)?](#qa-11-001)
  - [11.2. How do environment variables work differently between server and client code in Next.js?](#qa-11-002)
  - [11.3. How do you fetch data in the App Router?](#qa-11-003)
  - [11.4. How does Next.js handle image optimization?](#qa-11-004)
  - [11.5. How would you implement Server-Side Rendering (SSR) for a React application? When to use SSR, SSG, ISR?](#qa-11-005)
  - [11.6. Can you explain server Action vs API route?](#qa-11-006)
  - [11.7. Can you explain rSC vs SSR – what's the difference?](#qa-11-007)
  - [11.8. How would you load feature flags on the server in a Next.js app?](#qa-11-008)
  - [11.9. Can you explain sSR vs SSG vs ISR?](#qa-11-009)
  - [11.10. What is streaming SSR? How does `Suspense` enable it?](#qa-11-010)
  - [11.11. What are the differences between page router and app router in nextjs?](#qa-11-011)
  - [11.12. What is "hydration cost" in SSR apps, and how do you reduce it?](#qa-11-012)
  - [11.13. What is hydration?](#qa-11-013)
  - [11.14. What is hydration? How do hydration mismatches occur?](#qa-11-014)
  - [11.15. What is request middleware in Next.js, and when would you use it?](#qa-11-015)
  - [11.16. What is ReactDOMServer?](#qa-11-016)
  - [11.17. What is server-side rendering (SSR), and how does it differ from client-side rendering?](#qa-11-017)
  - [11.18. What is the "FOUC" (flash of unstyled content) risk with runtime CSS-in-JS in SSR, and how is it mitigated?](#qa-11-018)
  - [11.19. What is the difference between a dynamic and a static route segment caching behavior in the App Router?](#qa-11-019)
  - [11.20. What is the Next.js App Router, and how does it differ from the Page Router?](#qa-11-020)
  - [11.21. What is the security consideration around React Server Components and passing data from server to client?](#qa-11-021)
  - [11.22. When to use client and server components?](#qa-11-022)
  - [11.23. How are React Server Components different from Client Components?](#qa-11-023)
  - [11.24. What is the difference between `next/link` prefetching and a manual `router.prefetch()` call?](#qa-11-024)
  - [11.25. How do you prevent waterfall requests in a component tree?](#qa-11-025)
  - [11.26. Is it possible to use async/await in plain React?](#qa-11-026)
  - [11.27. What are Next.js `loading.js` and `error.js`?](#qa-11-027)
  - [11.28. What are React Server Components (RSC)?](#qa-11-028)
  - [11.29. What is `getStaticPaths` (Pages Router)? When is it needed?](#qa-11-029)
  - [11.30. What is ISR (Incremental Static Regeneration)?](#qa-11-030)
  - [11.31. What is NextJS and major features of it?](#qa-11-031)
  - [11.32. What is selective hydration? Why does it matter?](#qa-11-032)
  - [11.33. What is SSG (Static Site Generation)?](#qa-11-033)
  - [11.34. What is streaming SSR?](#qa-11-034)
  - [11.35. What does the "use client" directive mean in Next.js?](#qa-11-035)
  - [11.36. What is the `use server` directive (Next.js Server Actions)?](#qa-11-036)
  - [11.37. What is the risk of putting sensitive logic/secrets in a Client Component by mistake?](#qa-11-037)
  - [11.38. How would you implement server-side rendering for a React application?](#qa-11-038)
  - [11.39. What replaced ReactDOMServer.renderToNodeStream for streaming SSR?](#qa-11-039)
- **[12. Error Handling & Error Boundaries](#section-12)** (16)
  - [12.1. Which types of errors are caught by a React error boundary?](#qa-12-001)
  - [12.2. How do you create an error boundary?](#qa-12-002)
  - [12.3. How do you log errors caught by an Error Boundary to a monitoring service (e.g., Sentry)?](#qa-12-003)
  - [12.4. How do you reset an Error Boundary after the user retries (e.g., clicking "Try again")?](#qa-12-004)
  - [12.5. How do you test error boundaries?](#qa-12-005)
  - [12.6. What are the methods invoked during error handling?](#qa-12-006)
  - [12.7. What is an Error Boundary? What errors does it NOT catch?](#qa-12-007)
  - [12.8. What is the benefit of component stack trace from error boundary?](#qa-12-008)
  - [12.9. What is the difference between a recoverable and an unrecoverable error in a React app's error-handling strategy?](#qa-12-009)
  - [12.10. Why can't a single top-level Error Boundary be a complete error-handling strategy?](#qa-12-010)
  - [12.11. Can you describe about componentDidCatch lifecycle method signature?](#qa-12-011)
  - [12.12. What is global error monitoring in React apps?](#qa-12-012)
  - [12.13. What is the purpose of getDerivedStateFromError?](#qa-12-013)
  - [12.14. What is the proper placement for error boundaries?](#qa-12-014)
  - [12.15. What is the behavior of an uncaught error with no error boundary present (React 16+)?](#qa-12-015)
  - [12.16. How are error boundaries handled in React v15?](#qa-12-016)
- **[13. Design Patterns (HOC, Render Props, Compound Components)](#section-13)** (25)
  - [13.1. How would you define a clean API for a reusable React component?](#qa-13-001)
  - [13.2. How do you create HOC using render props?](#qa-13-002)
  - [13.3. How do you build a reusable modal?](#qa-13-003)
  - [13.4. What is a higher-order component (HOC)? Give an example?](#qa-13-004)
  - [13.5. How do you design a component library that's flexible and consistent org-wide?](#qa-13-005)
  - [13.6. What is the difference between a Compound Component and a Slot-based component?](#qa-13-006)
  - [13.7. How would you develop a React component in isolation?](#qa-13-007)
  - [13.8. How would you version the API of a shared React component library?](#qa-13-008)
  - [13.9. How would you build a reusable React component library?](#qa-13-009)
  - [13.10. How would you document reusable React components for a team?](#qa-13-010)
  - [13.11. How do you create a generic, reusable component?](#qa-13-011)
  - [13.12. What is the purpose of forward ref in HOCs?](#qa-13-012)
  - [13.13. What are HOC factory implementations?](#qa-13-013)
  - [13.14. Can you explain higher-Order Component (HOC) that logs props on every render?](#qa-13-014)
  - [13.15. What is render hijacking in React?](#qa-13-015)
  - [13.16. How do you pass a component as a prop (not just data)?](#qa-13-016)
  - [13.17. What is the trade-off of the Compound Components pattern vs a single component with a declarative config object/array prop?](#qa-13-017)
  - [13.18. How does the "Compound Components" pattern handle components that aren't direct children (e.g., nested in a wrapper div)?](#qa-13-018)
  - [13.19. What do you analyze before designing a reusable React component?](#qa-13-019)
  - [13.20. How would you organize folders in a large React codebase?](#qa-13-020)
  - [13.21. What are the limitations of higher-order components (HOCs)?](#qa-13-021)
  - [13.22. What is a design system / component library pattern?](#qa-13-022)
  - [13.23. What is the "props getter" pattern used by headless libraries (e.g., downshift)?](#qa-13-023)
  - [13.24. What is the Compound Components pattern?](#qa-13-024)
  - [13.25. What is a monorepo, and what tools help manage one for a React codebase (e.g., sharing a component library across apps)?](#qa-13-025)
- **[14. Testing React Applications](#section-14)** (26)
  - [14.1. Give a simple example of Jest test case?](#qa-14-001)
  - [14.2. Can you explain `getBy` vs `queryBy` vs `findBy` – when do you use each?](#qa-14-002)
  - [14.3. How do you test that a component is accessible?](#qa-14-003)
  - [14.4. What roles do render, screen and userEvent play in React Testing Library?](#qa-14-004)
  - [14.5. What is React Testing Library (RTL)?](#qa-14-005)
  - [14.6. What is visual regression testing, and how would you implement it?](#qa-14-006)
  - [14.7. What is Vitest and how does it differ from Jest?](#qa-14-007)
  - [14.8. Why does RTL discourage test IDs/class names? When is `data-testid` appropriate?](#qa-14-008)
  - [14.9. How do you mock API calls with `msw`?](#qa-14-009)
  - [14.10. How do you test async behavior (e.g., API calls)?](#qa-14-010)
  - [14.11. How do you test components with context?](#qa-14-011)
  - [14.12. How do you test components wrapped in Providers/Router?](#qa-14-012)
  - [14.13. How do you test error states (e.g., a failed API call shows an error message)?](#qa-14-013)
  - [14.14. How do you test user interactions?](#qa-14-014)
  - [14.15. How do you test a component that fetches data in `useEffect`?](#qa-14-015)
  - [14.16. How do you test custom hooks?](#qa-14-016)
  - [14.17. What is `act()`? Why does RTL warn about updates outside it?](#qa-14-017)
  - [14.18. What is Mock Service Worker (MSW)?](#qa-14-018)
  - [14.19. How do you test a component using fake timers (e.g., a debounce or a countdown)?](#qa-14-019)
  - [14.20. What is Shallow Renderer in React testing?](#qa-14-020)
  - [14.21. What is the difference between visual regression testing and contract testing?](#qa-14-021)
  - [14.22. What is the difference between shallow and deep rendering?](#qa-14-022)
  - [14.23. What are the RTL query priorities?](#qa-14-023)
  - [14.24. What is snapshot testing? When is it useful vs risky?](#qa-14-024)
  - [14.25. How would you test a React application at different levels?](#qa-14-025)
  - [14.26. Is ReactTestUtils still recommended for testing React?](#qa-14-026)
- **[15. TypeScript with React](#section-15)** (21)
  - [15.1. Why use TypeScript with React?](#qa-15-001)
  - [15.2. How do you avoid `any` when typing a third-party library without TypeScript definitions?](#qa-15-002)
  - [15.3. How do you design a reusable button component?](#qa-15-003)
  - [15.4. How do you type children in React with TypeScript?](#qa-15-004)
  - [15.5. How would you use TypeScript in `create-React-app` application?](#qa-15-005)
  - [15.6. What is `PropTypes`? How does it differ from TypeScript?](#qa-15-006)
  - [15.7. Can you explain `React.FC` vs explicit return type – which is better?](#qa-15-007)
  - [15.8. What is a discriminated union and when is it useful in React?](#qa-15-008)
  - [15.9. How do you say that props are readonly?](#qa-15-009)
  - [15.10. How do you type a component that accepts all native `<button>` props plus custom ones?](#qa-15-010)
  - [15.11. How do you type a React function component’s props in TypeScript?](#qa-15-011)
  - [15.12. How do you type event handlers?](#qa-15-012)
  - [15.13. How do you type `useContext` so consumers get a properly-typed value (and a helpful error if used outside the Provider)?](#qa-15-013)
  - [15.14. How do you type `useRef` for a DOM node vs a mutable value?](#qa-15-014)
  - [15.15. How do you type `useState` when the initial value doesn't convey the full type?](#qa-15-015)
  - [15.16. How do you type a custom Hook's tuple return value?](#qa-15-016)
  - [15.17. How do you type a reducer function and its actions for `useReducer`?](#qa-15-017)
  - [15.18. How do you type a `forwardRef` component?](#qa-15-018)
  - [15.19. How React PropTypes allow different types for one prop?](#qa-15-019)
  - [15.20. What is `satisfies` and how is it useful for typing component configuration objects?](#qa-15-020)
  - [15.21. What is Flow?](#qa-15-021)
- **[16. Styling in React](#section-16)** (15)
  - [16.1. How would you use Font Awesome icons in React?](#qa-16-001)
  - [16.2. Is it recommended to use CSS In JS technique in React?](#qa-16-002)
  - [16.3. What is a "zero-runtime" CSS-in-JS library (e.g., vanilla-extract, Panda CSS)? How does it differ from `styled-components`?](#qa-16-003)
  - [16.4. What is CSS-in-JS? Trade-offs vs traditional CSS?](#qa-16-004)
  - [16.5. What is Tailwind CSS? How does it differ from CSS-in-JS?](#qa-16-005)
  - [16.6. What is the purpose of a `postcss`/Tailwind build step in a React project, and how does it interact with the bundler?](#qa-16-006)
  - [16.7. How would you use styles in React?](#qa-16-007)
  - [16.8. How do you keep component styling encapsulated and themeable?](#qa-16-008)
  - [16.9. What are CSS Modules? How do they prevent collisions?](#qa-16-009)
  - [16.10. How would you add Bootstrap to a React application?](#qa-16-010)
  - [16.11. Give an example of Styled Components?](#qa-16-011)
  - [16.12. What are the different ways to style a React component?](#qa-16-012)
  - [16.13. What is the benefit of styles modules?](#qa-16-013)
  - [16.14. How do you theme a React app (light/dark mode) cleanly?](#qa-16-014)
  - [16.15. How would you implement theme customization in React?](#qa-16-015)
- **[17. Security & Accessibility](#section-17)** (19)
  - [17.1. What tools help check React app accessibility?](#qa-17-001)
  - [17.2. Why does accessibility matter in React apps?](#qa-17-002)
  - [17.3. How do you securely store auth tokens in a React app?](#qa-17-003)
  - [17.4. How would you use innerHTML in React?](#qa-17-004)
  - [17.5. How does React help prevent XSS, and what risks remain?](#qa-17-005)
  - [17.6. What are ARIA roles and attributes?](#qa-17-006)
  - [17.7. What is dangerouslySetInnerHTML, and what are its security risks?](#qa-17-007)
  - [17.8. What is `eslint-plugin-jsx-a11y`? What does it catch?](#qa-17-008)
  - [17.9. What is a CSRF attack and how do you prevent it in React apps?](#qa-17-009)
  - [17.10. What is color contrast, and how do you verify a React app meets WCAG requirements?](#qa-17-010)
  - [17.11. Why does accessibility matter in React SPAs specifically?](#qa-17-011)
  - [17.12. How do you prevent a dependency supply-chain attack from affecting a React app?](#qa-17-012)
  - [17.13. How do you prevent clickjacking in a React app?](#qa-17-013)
  - [17.14. How would you implement role-based access control (RBAC) in React?](#qa-17-014)
  - [17.15. What is a Subresource Integrity (SRI) hash, and when would a React app use one?](#qa-17-015)
  - [17.16. What is the risk of exposing API keys/secrets in a client-side React bundle?](#qa-17-016)
  - [17.17. What is a focus trap?](#qa-17-017)
  - [17.18. What is a skip link?](#qa-17-018)
  - [17.19. Can you explain user Authentication and Session Management?](#qa-17-019)
- **[18. React Ecosystem & Build Tools](#section-18)** (35)
  - [18.1. How would you access current locale with React Intl?](#qa-18-001)
  - [18.2. How would you format a date using React Intl?](#qa-18-002)
  - [18.3. How would you use FormattedMessage as a placeholder with React Intl?](#qa-18-003)
  - [18.4. How can Polymer web components be used in a React app?](#qa-18-004)
  - [18.5. How would you implement internationalization (i18n) in React?](#qa-18-005)
  - [18.6. Can you explain a/B Testing: How to implement A/B testing without affecting current users?](#qa-18-006)
  - [18.7. How does tree shaking work in modern bundlers?](#qa-18-007)
  - [18.8. How would you avoid using relative path imports in create-React-app?](#qa-18-008)
  - [18.9. Can you explain webpack vs Vite vs esbuild/SWC for a React app?](#qa-18-009)
  - [18.10. What environment variables are safe to expose in a React app?](#qa-18-010)
  - [18.11. What is the difference between a bundler and a compiler/transpiler in the React toolchain (e.g., Webpack vs Babel/SWC)?](#qa-18-011)
  - [18.12. How do you implement feature flags in a React application?](#qa-18-012)
  - [18.13. What are the main features of React Intl?](#qa-18-013)
  - [18.14. What is the purpose of registerServiceWorker in React?](#qa-18-014)
  - [18.15. How would you debug your React Native?](#qa-18-015)
  - [18.16. How would you do logging in React Native?](#qa-18-016)
  - [18.17. What is blue-green deployment, and how would you use it for a frontend?](#qa-18-017)
  - [18.18. What compatibility issues should you consider when using React in different environments?](#qa-18-018)
  - [18.19. What checks should run in a React application’s build and test pipeline?](#qa-18-019)
  - [18.20. How does the React Hooks ESLint plugin help prevent Hook mistakes?](#qa-18-020)
  - [18.21. What are the popular React-specific linters?](#qa-18-021)
  - [18.22. What is `TestRenderer` package in React?](#qa-18-022)
  - [18.23. What is code-splitting?](#qa-18-023)
  - [18.24. What is the purpose of ESLint and Prettier in a React project?](#qa-18-024)
  - [18.25. What is the difference between React Native and React?](#qa-18-025)
  - [18.26. What is the role of Babel in a React project?](#qa-18-026)
  - [18.27. How would you roll out a new frontend release to production safely?](#qa-18-027)
  - [18.28. Can you explain library Upgrade: A component breaks when upgrading a library version -- how do you manage dependencies?](#qa-18-028)
  - [18.29. How do you handle localization and internationalization in React?](#qa-18-029)
  - [18.30. What should you expect in a React machine-coding interview round?](#qa-18-030)
  - [18.31. How would you roll back a faulty frontend release?](#qa-18-031)
  - [18.32. What is chaos engineering for frontend?](#qa-18-032)
  - [18.33. What are the features of create React app?](#qa-18-033)
  - [18.34. Why is Create React App deprecated, and what should new projects use?](#qa-18-034)
  - [18.35. What is Vite, and why is it preferred over Create React App today?](#qa-18-035)
- **[19. Legacy, Ecosystem & Additional Concepts](#section-19)** (9)
  - [19.1. How do you access imperative API of web components?](#qa-19-001)
  - [19.2. How would you programmatically trigger click event in React?](#qa-19-002)
  - [19.3. What are capture phase events?](#qa-19-003)
  - [19.4. What are the advantages of React over Vue.js?](#qa-19-004)
  - [19.5. What does MVW mean, and is it useful for modern React interviews?](#qa-19-005)
  - [19.6. What happened to event pooling?](#qa-19-006)
  - [19.7. When do we need a Higher Order Component?](#qa-19-007)
  - [19.8. What are React Mixins?](#qa-19-008)
  - [19.9. Why is ReactDOM.render considered a legacy API?](#qa-19-009)

---

<a id="section-01"></a>
## 1. Fundamentals, JSX & Virtual DOM

*57 questions — [Back to contents](#contents)*

<a id="qa-01-001"></a>
### 1.1. Can React be used without JSX? How?

**Interview Answer:**

Yes. JSX is optional syntax, not a requirement. We can create React elements directly using `React.createElement(type, props, ...children)`. JSX is preferred because it is more readable, especially when building nested UI. Both approaches produce React elements that describe the same UI.

**Example:**

Without JSX:

```
React.createElement("h1", null, "Hello World");
```

With JSX:

```
<h1>Hello World</h1>
```

Both describe the same UI.

**Follow-up question:** Does JSX immediately create DOM nodes?

**Answer:** No. JSX creates React element descriptions; the renderer creates or updates host nodes during commit.

<a id="qa-01-002"></a>
### 1.2. How would you add a page title and meta tags in a React application?

**Interview Answer:**

In React 19, we can render `<title>`, `<meta>`, and supported metadata tags directly in a component, and React hoists them to the document head. Older React applications commonly use React Helmet, while frameworks such as Next.js provide their own metadata APIs. This is useful for page-specific titles, descriptions, and SEO.

```
function About() {
  return (
    <>
      <title>About Us</title>
      <meta name="description" content="About our company" />
      <h1>About Us</h1>
    </>
  );
}
```

**Follow-up question:** What if the server and client both set a page title?

**Answer:** Use a consistent metadata strategy so they describe the same page. Multiple competing title elements can cause unpredictable document metadata.

<a id="qa-01-003"></a>
### 1.3. Does the cost of inline arrow functions in JSX always matter?

**Interview Answer:**

No. Creating an inline arrow function is usually inexpensive. The main concern is **reference identity**: a new callback passed to a memoized child can invalidate its props comparison. If profiling shows unnecessary rendering, we can use `useCallback` with the correct dependencies. Avoid memoizing every handler by default.

```
const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
```

However, I would avoid unnecessary memoization and use it only where it provides a measurable benefit.

**Follow-up question:** Will `useCallback` stop the parent component from rendering?

**Answer:** No. It caches a function reference, which may help a memoized child. The parent still renders when its own state or subscriptions update.

<a id="qa-01-004"></a>
### 1.4. How does React keep DOM updates efficient?

**Interview Answer:**

React uses **reconciliation** to compare the next element tree with the previous one, then commits only the necessary DOM changes. A component can re-render without changing the DOM. React also batches multiple state updates when possible, reducing redundant rendering work.

**Follow-up question:** Can a component render without the DOM changing?

**Answer:** Yes. If the resulting host output is unchanged, reconciliation may determine that no DOM mutation is needed.

<a id="qa-01-005"></a>
### 1.5. How can we find the version of React at runtime in the browser?

**Interview Answer:**

We can read `React.version` from the imported React package at runtime. This identifies the React version actually included in the application and helps diagnose compatibility issues. React is not necessarily exposed as a global variable in the browser console.

```
import React from "react";

console.log(React.version);
```

This can be useful when debugging version-related compatibility issues.

<a id="qa-01-006"></a>
### 1.6. How do you write comments in JSX?

**Interview Answer:**

Inside JSX markup, we use a JavaScript block comment enclosed in curly braces: `{/* comment */}`. Outside the JSX markup, we use ordinary JavaScript comments. The JSX comment does not create visible DOM content.

```
function App() {
  return (
    <div>
      {/* This is a JSX comment */}
      <h1>Hello React</h1>
    </div>
  );
}
```

Outside JSX, we can use normal JavaScript comments.

<a id="qa-01-007"></a>
### 1.7. How do style objects work in JSX (`style={{...}}`)?

**Interview Answer:**

The `style` prop accepts a JavaScript object. The outer braces enter JavaScript, and the inner braces define the object. CSS properties use camelCase, such as `backgroundColor`. React adds `px` to many numeric values; unitless properties such as `opacity`, `fontWeight`, and `zIndex` do not receive units.

```
<div
  style={{
    backgroundColor: "blue",
    fontSize: 20,
    fontWeight: 600,
    padding: "10px"
  }}
>
  Hello React
</div>
```

Properties such as `fontWeight`, `opacity`, and `zIndex` are unitless.

<a id="qa-01-008"></a>
### 1.8. How do you print falsy values in JSX?

**Interview Answer:**

React does not display `false`, `true`, `null`, or `undefined` as text when used as children. To display them explicitly, convert them to strings with `String(value)`. Numbers such as `0` are rendered as text, and an empty string produces no visible text.

```
<p>{String(false)}</p>
<p>{String(null)}</p>
<p>{String(undefined)}</p>
```

However, numeric values such as `0` are rendered directly, even though zero is a falsy value in JavaScript.

**Follow-up question:** Why does `{Boolean(count) && <Badge />}` behave differently from `{count && <Badge />}`?

**Answer:** Boolean conversion returns `false` for zero, which React ignores as a child; the second expression returns numeric zero, which React displays.

<a id="qa-01-009"></a>
### 1.9. How would you loop inside JSX?

**Interview Answer:**

We normally use JavaScript's `map()` method to transform an array into React elements inside JSX. Each sibling should have a stable `key`. A `for` loop can build an array before the return statement, but cannot be inserted as a statement directly inside JSX braces.

```
const users = [
  { id: 1, name: "Rahul" },
  { id: 2, name: "Amit" }
];

return (
  <ul>
    {users.map(user => (
      <li key={user.id}>{user.name}</li>
    ))}
  </ul>
);
```

I prefer using stable database IDs as keys instead of array indexes when the list can change dynamically.

**Optional coding illustration:**
```jsx
const items = [{ id: 1, name: 'Asha' }];
return <ul>{items.map(item => <li key={item.id}>{item.name}</li>)}</ul>;
```

**Follow-up question:** Can a key be generated with `Math.random()`?

**Answer:** Avoid it. Every render creates a new identity, leading to remounts, lost local state and unnecessary DOM work.

<a id="qa-01-010"></a>
### 1.10. What is the Virtual DOM, and how does React update the UI?

**Interview Answer:**

The Virtual DOM is a conceptual in-memory representation of the UI. React renders components to produce element descriptions, reconciles them with its existing tree, and commits the necessary changes to the real DOM. The advantage is declarative UI updates, not a guarantee that React is always faster than direct DOM operations.

<a id="qa-01-011"></a>
### 1.11. How is event handling in React different from plain HTML?

**Interview Answer:**

In JSX, event names use camelCase, such as `onClick`, and handlers are passed as functions rather than strings. React provides a SyntheticEvent interface for supported events. We use `event.preventDefault()` to stop the browser's default action rather than returning `false`.

```
<button onclick="handleClick()">Click</button>
```

In React:

```
<button onClick={handleClick}>Click</button>
```

<a id="qa-01-012"></a>
### 1.12. How does JSX help prevent injection attacks?

**Interview Answer:**

React escapes strings rendered as ordinary JSX text or attributes, so user-supplied markup is not automatically interpreted as HTML. However, this is not complete XSS protection: raw HTML injection, unsafe URLs, and third-party DOM code still require care. Validate data and sanitize untrusted HTML before rendering it.

```
const input = "<script>alert('XSS')</script>";

return <div>{input}</div>;
```

React displays the string instead of executing the script.

**Follow-up question:** Is HTML escaping sufficient when user input is used as a URL?

**Answer:** No. Validate URL schemes and destinations independently. HTML escaping does not make an arbitrary URL safe.

<a id="qa-01-013"></a>
### 1.13. How do you pass an event handler or arguments to a JSX event?

**Interview Answer:**

We pass a function reference to an event prop, such as `onClick={handleClick}`. To pass arguments, we wrap the call in a function: `onClick={() => handleClick(id)}`. Calling the function directly in JSX would execute it during render rather than when the event occurs.

```
<button onClick={handleClick}>
  Click
</button>

<button onClick={() => deleteUser(user.id)}>
  Delete
</button>
```

Calling the function directly inside the event handler assignment would execute it during rendering, which is generally not the intended behavior.

**Optional coding illustration:**
```jsx
<button onClick={handleSave}>Save</button>
<button onClick={() => deleteUser(user.id)}>Delete</button>
```

**Follow-up question:** When would you use `event.currentTarget` instead of `event.target`?

**Answer:** `currentTarget` identifies the element the handler is attached to; `target` identifies the event's originating element, which may be a nested child.

<a id="qa-01-014"></a>
### 1.14. How do you associate a label with an input in JSX?

**Interview Answer:**

Use `htmlFor` on a JSX `<label>` and match it to the input's `id`. This connects the label semantically and lets clicking the label focus its input. We can also nest the input inside the label; `useId` can generate unique accessible IDs for reusable fields.

```
<label htmlFor="email">Email</label>

<input id="email" type="email" />
```

This improves accessibility and allows users to focus the input by clicking its label.

<a id="qa-01-015"></a>
### 1.15. What is React, and why would you use it?

**Interview Answer:**

React is a JavaScript library for building **declarative, component-based user interfaces**. We describe the UI for current props and state, and React manages updates to the target environment. Reusable components, Hooks, and its ecosystem make it useful for complex interactive applications.

**Key features:**

- Component-based architecture
- Declarative programming
- Virtual DOM and reconciliation
- Unidirectional data flow
- Hooks for state and other React features
- Large ecosystem

<a id="qa-01-016"></a>
### 1.16. Why do React component names begin with a capital letter?

**Interview Answer:**

JSX treats lowercase tag names as built-in host elements and uppercase names as JavaScript component references. Therefore, custom React components use PascalCase. This lets JSX distinguish `<button>` from a reusable `<Button />` component.

```
<div />      // HTML element

<UserCard /> // React component
```

Therefore, React components should follow the PascalCase naming convention.

<a id="qa-01-017"></a>
### 1.17. What are the rules of JSX?

**Interview Answer:**

JSX must form a valid expression, with properly closed tags and expressions inside curly braces. Use a parent element or Fragment when returning adjacent JSX tags, camelCase for most DOM props, `className` instead of `class`, and PascalCase for custom component names. Statements such as `if` belong outside JSX expressions.

```
function App() {
  return (
    <>
      <h1 className="title">Hello</h1>
      <input type="text" />
      <p>{2 + 2}</p>
    </>
  );
}
```

<a id="qa-01-018"></a>
### 1.18. What is JSX, and how does it become browser-readable JavaScript?

**Interview Answer:**

JSX is a JavaScript syntax extension that lets us describe UI using HTML-like markup. A compiler such as Babel or SWC transforms it into JavaScript calls, typically `jsx`/`jsxs` from the automatic JSX runtime or `React.createElement` with the classic transform. Browsers execute the transformed JavaScript, not JSX directly.

**Follow-up question:** Can TypeScript check JSX without producing the final JavaScript bundle?

**Answer:** Yes. A type-checking process can validate TSX while a separate compiler or bundler handles transformation and output.

<a id="qa-01-019"></a>
### 1.19. What is React Dev Tools?

**Interview Answer:**

React DevTools is a debugging and performance analysis tool. The **Components** tab shows the React tree, props, state, Hooks and Context; the **Profiler** helps identify expensive commits and re-renders. We use it to inspect behavior and measure performance before optimizing.

<a id="qa-01-020"></a>
### 1.20. What is React Intl?

**Interview Answer:**

React Intl is an internationalization library in the FormatJS ecosystem. It provides `IntlProvider`, formatting components, and hooks for translated messages, numbers, dates, currencies and pluralization. It uses locale-aware formatting rather than hardcoding strings and formats for every language.

<a id="qa-01-021"></a>
### 1.21. What is React proptype array with shape?

**Interview Answer:**

In legacy PropTypes validation, `PropTypes.arrayOf(PropTypes.shape({...}))` describes an array whose entries have specified object properties. `isRequired` can require the array or its fields. In modern React 19, built-in PropTypes checks are removed; TypeScript and explicit runtime validation are preferred for new applications.

```
import PropTypes from "prop-types";

UserList.propTypes = {
  users: PropTypes.arrayOf(
    PropTypes.shape({
      id: PropTypes.number.isRequired,
      name: PropTypes.string.isRequired
    })
  ).isRequired
};
```

In modern applications, I prefer TypeScript for compile-time type checking.

**Version note:** React 19 removed built-in PropTypes checking. The above approach is mainly relevant to React 18 and older applications. TypeScript does not replace runtime validation of external API data.

**Version reference:** [React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)

<a id="qa-01-022"></a>
### 1.22. What is React scripts?

**Interview Answer:**

`react-scripts` is the tooling package historically used by Create React App. It provided commands for development, production builds, tests and ejecting configuration, wrapping tools such as Webpack and Babel. CRA is deprecated for new apps, so use a maintained framework or build tool such as Vite for new projects.

Common commands include:

| Command         | Purpose                           |
| --------------- | --------------------------------- |
| `npm start`     | Starts the development server     |
| `npm run build` | Creates a production build        |
| `npm test`      | Runs tests                        |
| `npm run eject` | Exposes underlying configurations |

Since Create React App has been deprecated, I would prefer Vite or a suitable React framework for new projects.

<a id="qa-01-023"></a>
### 1.23. How are the render phase and commit phase different in React?

**Interview Answer:**

The **render phase** calculates what the next UI should look like, including reconciliation; it must remain pure because work can be restarted or abandoned. The **commit phase** applies the completed changes to the DOM, attaches refs and runs layout-related work. Passive Effects run separately after the commit.

| Render phase                 | Commit phase               |
| ---------------------------- | -------------------------- |
| Calculates UI changes        | Applies UI changes         |
| Must remain pure             | Performs DOM mutations     |
| Can be interrupted           | Commit work is synchronous |
| Does not update the real DOM | Updates the real DOM       |

<a id="qa-01-024"></a>
### 1.24. How is the Virtual DOM different from the real DOM?

**Interview Answer:**

The real DOM is the browser's actual document tree, which determines what is displayed. The Virtual DOM is a conceptual JavaScript description of the desired UI. React compares element descriptions through reconciliation and updates the real DOM only where needed; the element tree itself is not a live DOM tree.

| Real DOM                                 | Virtual DOM                        |
| ---------------------------------------- | ---------------------------------- |
| Maintained by the browser                | Maintained by React                |
| Represents actual document nodes         | Represents the desired UI          |
| Mutations may trigger layout or painting | Comparisons happen in memory       |
| Browser rendering structure              | Part of React's rendering strategy |

The Virtual DOM does not replace the real DOM; it helps React manage updates to it.

<a id="qa-01-025"></a>
### 1.25. How are error boundaries different from JavaScript try/catch?

**Interview Answer:**

JavaScript `try/catch` handles exceptions thrown while the enclosed code executes. An Error Boundary catches rendering and lifecycle errors in its React descendant tree and displays fallback UI. It does not generally catch event-handler errors, ordinary asynchronous callbacks, server-rendering errors or its own errors; those need separate handling.

**Follow-up question:** Why doesn't wrapping `<Child />` in a parent's `try/catch` catch rendering errors inside Child?

**Answer:** Creating a JSX element does not call the child immediately. React invokes the child later during its rendering process, outside that `try/catch` scope.

<a id="qa-01-026"></a>
### 1.26. How should React components be named for readability and debugging?

**Interview Answer:**

Use meaningful PascalCase names such as `UserProfile` or `CourseCard`, reflecting a component's responsibility. Named functions and a useful `displayName` for wrappers make component stacks and DevTools easier to understand. Avoid generic or misleading names.

```
function UserProfile() {
  return <div>User Profile</div>;
}

UserProfile.displayName = "UserProfile";
```

<a id="qa-01-027"></a>
### 1.27. Can you import an SVG file and use it as a React component?

**Interview Answer:**

Yes. An SVG can be used as an image URL, embedded as JSX, or transformed into a React component with a tool such as SVGR. Import syntax depends on the bundler configuration; Vite's ordinary SVG import is normally a URL. For inline SVG components, pass supported props and provide appropriate accessibility labels.

For example, in Create React App:

```
import { ReactComponent as Logo } from "./logo.svg";

function App() {
  return <Logo width={100} height={100} />;
}
```

In Vite, we can achieve similar functionality using an SVGR plugin.

Alternatively, we can import the SVG as a URL and render it using an image tag.

```
import logo from "./logo.svg";

<img src={logo} alt="Logo" />;
```

**Follow-up question:** When is an SVG URL preferable to an inline SVG component?

**Answer:** Use an image URL for a static graphic that does not need internal styling or interactive SVG nodes. Inline SVG is useful for dynamic styling or direct SVG manipulation.

<a id="qa-01-028"></a>
### 1.28. Can I use web components in React application?

**Interview Answer:**

Yes. Web Components expose custom elements that React can render using lowercase hyphenated tag names. React 19 improved custom element property and event support. For imperative APIs, use a ref and follow the element's documentation; older React versions may need explicit property assignment or event listeners.

```
function App() {
  return <custom-button label="Submit" />;
}
```

React 19 introduced improved support for custom elements, making their integration with React applications easier.

Custom element integration depends on the installed React version.

<a id="qa-01-029"></a>
### 1.29. Can you list down top websites or applications using React as front end framework?

**Interview Answer:**

Examples of documented React adoption include Facebook, Instagram, Airbnb, Pinterest and Twitter. React is useful in large interactive applications because of component composition, declarative updates and its ecosystem. These are historical examples, not proof that every part of each current application uses React.

*Note: These are documented examples of React adoption, not a claim that every part of their present-day applications uses React.*

<a id="qa-01-030"></a>
### 1.30. What happens during the initial render of a React component?

**Interview Answer:**

On initial mount, React schedules a render, calls the component to compute its output, reconciles it, and commits the required DOM nodes. Refs and layout Effects are processed during commit; passive Effects run afterward. The browser then displays the result. Development Strict Mode can perform extra checks.

**Follow-up question:** Can we fetch data directly during every client component render?

**Answer:** Ordinary render must stay pure. Use an appropriate loader, cache, supported Suspense resource or Effect instead of creating a new request on every render.

<a id="qa-01-031"></a>
### 1.31. Can a React component render nothing? How would you do that?

**Interview Answer:**

Yes. A component can return `null` to render no visible UI. React also treats booleans and undefined as empty children. Returning `null` does not itself unmount that component; its state and effects can remain active while it is in the tree.

```
function Notification({ isVisible }) {
  if (!isVisible) {
    return null;
  }

  return <div>New Notification</div>;
}
```

When `isVisible` is false, the component produces no visible UI.

Returning `null` does not necessarily mean that the component itself has been unmounted.

<a id="qa-01-032"></a>
### 1.32. Render order of nested Parent → Child → GrandChild components?

**Interview Answer:**

During a normal initial render, React starts with the parent, then renders its children and descendants: Parent → Child → GrandChild. This is render order, not necessarily Effect or lifecycle order. Concurrent rendering and development Strict Mode can cause additional or abandoned render calls.

```
function GrandChild() {
  console.log("GrandChild rendered");
  return <div>GrandChild</div>;
}

function Child() {
  console.log("Child rendered");
  return <GrandChild />;
}

function Parent() {
  console.log("Parent rendered");
  return <Child />;
}
```

**Expected initial render order:**

```
Parent rendered
Child rendered
GrandChild rendered
```

However, component rendering order and effect execution order are different concepts. Development Strict Mode can also introduce additional render calls.

<a id="qa-01-033"></a>
### 1.33. Why does a React component need to return one root element?

**Interview Answer:**

JavaScript functions return a single value, so adjacent JSX tags need to be grouped into one valid expression. We can use a Fragment to avoid an extra DOM wrapper. React components can also return arrays of keyed elements, strings, numbers or `null`; a single DOM root is not mandatory.

```
function App() {
  return (
    <>
      <h1>Heading</h1>
      <p>Description</p>
    </>
  );
}
```

Technically, React does not require a single root DOM element because components can also return arrays of React elements.

**Follow-up question:** Can a Fragment have CSS classes or a DOM id?

**Answer:** A Fragment does not create a DOM element, so normal DOM attributes such as `className` and `id` do not apply to it.

<a id="qa-01-034"></a>
### 1.34. What are inline conditional expressions?

**Interview Answer:**

Inline conditional expressions let us choose JSX based on data or state. Use a ternary for two alternatives and `&&` for optional content. Ensure the left side of `&&` is a boolean when a number such as `0` should not appear in the UI.

**Ternary operator:**

```
{isLoggedIn ? <Dashboard /> : <Login />}
```

**Logical AND operator:**

```
{isLoading && <Spinner />}
```

We should be careful when using numeric values with logical AND because React may render `0` instead of hiding the component.

**Optional coding illustration:**
```jsx
return isLoggedIn ? <Dashboard /> : <Login />;
```

<a id="qa-01-035"></a>
### 1.35. What is the difference between declarative and imperative programming in React?

**Interview Answer:**

Declarative programming describes **what the UI should look like** for the current state; React decides how to update the DOM. Imperative programming specifies the exact operations to perform, such as manually creating and updating DOM nodes. React favors declarative rendering but uses refs for necessary imperative interactions.

**Imperative approach:**

```
document.getElementById("message").innerText = "Welcome";
```

**Declarative approach:**

```
function App() {
  const [message, setMessage] = useState("Welcome");

  return <h1>{message}</h1>;
}
```

When the state changes, React automatically updates the corresponding UI.

<a id="qa-01-036"></a>
### 1.36. What is `createRoot()` and why replace `ReactDOM.render()`?

**Interview Answer:**

`createRoot()` from `react-dom/client` creates a modern React root, followed by `root.render(<App />)`. It enables modern scheduling and automatic batching introduced in React 18. The old `ReactDOM.render()` API was removed in React 19. Use `hydrateRoot()` instead when attaching to server-rendered HTML.

**Older approach:**

```
ReactDOM.render(
  <App />,
  document.getElementById("root")
);
```

**Modern approach:**

```
import { createRoot } from "react-dom/client";

const root = createRoot(
  document.getElementById("root")
);

root.render(<App />);
```

The older `ReactDOM.render()` API was removed in React 19.

<a id="qa-01-037"></a>
### 1.37. What is `React.createElement()`? What does it return?

**Interview Answer:**

`React.createElement(type, props, ...children)` returns an immutable React element description. It specifies what to render but does not immediately create a DOM node or call the component. JSX is normally compiled into equivalent element-creation calls.

```
const element = React.createElement(
  "h1",
  { className: "heading" },
  "Hello React"
);
```

Conceptually, it describes an element similar to:

```
{
  type: "h1",
  props: {
    className: "heading",
    children: "Hello React"
  }
}
```

The modern JSX transform uses JSX runtime functions to create React elements instead of directly generating `React.createElement()` calls.

<a id="qa-01-038"></a>
### 1.38. What is a switching component, and when would you use one?

**Interview Answer:**

A switching component chooses which UI or component to render based on a condition, state or prop. We can implement it using a switch statement, conditional expression or component mapping. It is useful for tabs, application modes and status-dependent screens; stable component identity matters when preserving state.

```
function StatusView({ status }) {
  switch (status) {
    case "loading":
      return <Loader />;

    case "success":
      return <Dashboard />;

    case "error":
      return <ErrorMessage />;

    default:
      return <EmptyState />;
  }
}
```

This keeps multiple conditional rendering scenarios organized in a single place.

<a id="qa-01-039"></a>
### 1.39. What does React.lazy do, and when would you use it?

**Interview Answer:**

`React.lazy()` defers loading a component's module until it is first needed. We pass a function returning a Promise that resolves to a default component export, and wrap the lazy component with `Suspense` for loading UI. This supports code splitting and reduces the initial bundle size.

```
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

**Comparison:** Without lazy loading, route code can be included in the initial bundle. With lazy loading, the home route loads first and other route chunks can be fetched on demand.

I would commonly use lazy loading for route-level components or heavy components that are not immediately required.

**Follow-up question:** What happens if a lazy-loaded JavaScript chunk fails?

**Answer:** The rejected import reaches an Error Boundary. Provide a useful recovery UI and handle versioned asset deployments so stale pages can still load their chunks.

<a id="qa-01-040"></a>
### 1.40. Why React uses `className` over `class` attribute?

**Interview Answer:**

React uses `className` as its JSX DOM prop for assigning CSS classes, consistent with the DOM's `className` property. React translates it to the HTML `class` attribute. It is different from the JavaScript `class` keyword used for class definitions.

```
<div class="container">Hello</div>
```

In React:

```
<div className="container">Hello</div>
```

<a id="qa-01-041"></a>
### 1.41. Why is `React-dom` a separate package from `React`?

**Interview Answer:**

The `react` package provides the core component and Hooks APIs. `react-dom` is the renderer that connects React to the browser DOM and provides web-specific client and server APIs. Separating them allows React's component model to work with other renderers, such as React Native.

<a id="qa-01-042"></a>
### 1.42. What would be the common mistake of function being called every time the component renders?

**Interview Answer:**

A common mistake is writing `onClick={handleClick()}` instead of passing a function. This calls the handler during render and may cause unexpected work or a render loop if it changes state. Use `onClick={handleClick}` or an arrow function if arguments are needed.

**Incorrect:**

```
<button onClick={handleClick()}>
  Click
</button>
```

**Correct:**

```
<button onClick={handleClick}>
  Click
</button>
```

With arguments:

```
<button onClick={() => handleClick(id)}>
  Click
</button>
```

If the incorrectly invoked function updates state during rendering, it may also cause repeated renders or a too-many-renders error.

<a id="qa-01-043"></a>
### 1.43. Does React support all HTML attributes?

**Interview Answer:**

React supports most standard HTML and SVG attributes, but many use DOM-style camelCase names, such as `tabIndex` and `htmlFor`. `aria-*` and `data-*` remain hyphenated. Custom attributes and custom element handling depend on React version; avoid blindly forwarding component-only props to DOM elements.

For example:

| HTML attribute | React JSX attribute |
| -------------- | ------------------- |
| `class`        | `className`         |
| `for`          | `htmlFor`           |
| `tabindex`     | `tabIndex`          |
| `readonly`     | `readOnly`          |
| `maxlength`    | `maxLength`         |
| `onclick`      | `onClick`           |

Attributes such as `data-*` and `aria-*` retain their standard HTML naming conventions.

```
<button
  data-testid="submit-button"
  aria-label="Submit form"
  tabIndex={0}
>
  Submit
</button>
```

**Follow-up question:** How do you add a custom HTML data attribute?

**Answer:** Use a `data-*` attribute directly in JSX, such as `data-course-id={id}`. Avoid exposing sensitive data because DOM attributes are visible to users.

<a id="qa-01-044"></a>
### 1.44. How do you update a previously rendered React element?

**Interview Answer:**

React elements are immutable; we do not edit an existing element directly. Instead, update state or props so React computes a new element tree, or render a new element into the root when appropriate. React reconciles the new description with the previous tree.

```
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      {count}
    </button>
  );
}
```

In this example, updating the state causes React to render the component again and update the button's displayed value.

<a id="qa-01-045"></a>
### 1.45. What types of values can a React component return?

**Interview Answer:**

A React component can return React elements, Fragments, arrays of renderable children, strings, numbers, portals, or empty values such as `null` and booleans. Ordinary JavaScript objects are not valid rendered children. Supported async Server Components may also return renderable output through a Promise.

| Return value | Result                             |
| ------------ | ---------------------------------- |
| JSX element  | Renders an element                 |
| String       | Renders text                       |
| Number       | Renders a numeric value            |
| Fragment     | Groups multiple elements           |
| Array        | Renders multiple React nodes       |
| Portal       | Renders into another DOM container |
| `null`       | Renders nothing                    |
| `undefined`  | Renders nothing in modern React    |
| Boolean      | Renders nothing                    |

Plain JavaScript objects are not valid React children unless they represent a valid React element or another supported React node.

<a id="qa-01-046"></a>
### 1.46. Should I learn ES6 before learning React?

**Interview Answer:**

Yes, understanding modern JavaScript is valuable before learning React. Modules, arrow functions, destructuring, spread syntax, array methods, promises and closures appear frequently in React code. You do not need to master every ES6 feature before starting; learn them alongside practical React examples.

<a id="qa-01-047"></a>
### 1.47. What are synthetic events in React?

**Interview Answer:**

SyntheticEvent is React's normalized event object, which gives handlers a consistent event interface across supported browsers. It exposes methods such as `preventDefault()` and `stopPropagation()` and the underlying `nativeEvent`. React DOM no longer pools these event objects starting in React 17.

```
function handleSubmit(event) {
  event.preventDefault();

  console.log(event.target);
  console.log(event.nativeEvent);
}

<form onSubmit={handleSubmit}>
  <button type="submit">Submit</button>
</form>
```

An important point is that React no longer uses event pooling for web applications starting from React 17.

**Follow-up question:** Does `stopPropagation()` prevent a form from submitting?

**Answer:** No. Propagation and default behavior are separate. Use `preventDefault()` to prevent normal form submission.

<a id="qa-01-048"></a>
### 1.48. What are the limitations of React?

**Interview Answer:**

React focuses on UI rather than providing every part of an application. Routing, data fetching, state management and server rendering often need additional tools or a framework. Complex component trees can also require careful performance and state architecture. Its flexibility is useful but creates architectural choices.

| Limitation                                  | Explanation                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| Limited built-in application infrastructure | Routing and other features may require additional tools                   |
| Learning curve                              | Hooks, rendering behavior, and state management require understanding     |
| Architectural flexibility                   | Teams must establish consistent development practices                     |
| SEO considerations                          | Pure client-side rendering can introduce indexing and metadata challenges |
| Performance considerations                  | Poor component design can cause unnecessary rendering work                |
| Ecosystem complexity                        | Multiple libraries are available for similar problems                     |

These limitations can be managed through appropriate architecture, tooling, and development practices.

<a id="qa-01-049"></a>
### 1.49. What are the Pointer Events supported in React?

**Interview Answer:**

React supports pointer events such as `onPointerDown`, `onPointerUp`, `onPointerMove`, `onPointerCancel`, `onPointerEnter`, `onPointerLeave`, `onPointerOver`, `onPointerOut`, `onGotPointerCapture`, and `onLostPointerCapture`. They provide a unified interface for mouse, touch and pen input, subject to browser support.

| Pointer event          | Purpose                          |
| ---------------------- | -------------------------------- |
| `onPointerDown`        | Pointer becomes active           |
| `onPointerUp`          | Pointer is released              |
| `onPointerMove`        | Pointer moves                    |
| `onPointerEnter`       | Pointer enters an element        |
| `onPointerLeave`       | Pointer leaves an element        |
| `onPointerCancel`      | Pointer interaction is cancelled |
| `onPointerOver`        | Pointer moves over an element    |
| `onPointerOut`         | Pointer moves outside an element |
| `onGotPointerCapture`  | Element receives pointer capture |
| `onLostPointerCapture` | Element loses pointer capture    |

```
<div
  onPointerDown={() => console.log("Pressed")}
  onPointerMove={() => console.log("Moving")}
  onPointerUp={() => console.log("Released")}
>
  Interactive Area
</div>
```

We should also consider keyboard accessibility when implementing pointer-based interactions.

Pointer-based interactions should also support keyboard users.

**Follow-up question:** What is pointer capture used for?

**Answer:** It directs subsequent pointer events for an active pointer to a chosen element, useful for dragging even when the pointer moves outside that element.

<a id="qa-01-050"></a>
### 1.50. How can you format strings, numbers, and dates in a React app?

**Interview Answer:**

We can use the browser's `Intl` APIs, such as `Intl.NumberFormat` and `Intl.DateTimeFormat`, to format locale-aware numbers, currencies and dates. React Intl adds message translation, pluralization and React integration. Keep locale and time-zone choices explicit where consistency matters.

**Currency formatting:**

```
const amount = new Intl.NumberFormat("en-IN", {
  style: "currency",
  currency: "INR"
}).format(150000);

console.log(amount);
// ₹1,50,000.00
```

**Date formatting:**

```
const date = new Intl.DateTimeFormat("en-IN", {
  day: "numeric",
  month: "long",
  year: "numeric"
}).format(new Date());
```

This allows us to format values according to the user's locale without hardcoding formatting rules.

<a id="qa-01-051"></a>
### 1.51. Does modern React support Internet Explorer?

**Interview Answer:**

Modern React does not support Internet Explorer. React 18 dropped IE support, and modern APIs and dependencies assume maintained browsers. For legacy enterprise requirements, evaluate an older supported application stack or a browser upgrade rather than expecting a few polyfills to make modern React fully compatible.

<a id="qa-01-052"></a>
### 1.52. What are the main differences between React and Angular?

**Interview Answer:**

React is a UI library that uses JSX and a flexible ecosystem. Angular is a more opinionated full application framework with dependency injection, templates, routing and other integrated features. Both support component-based development. Choose according to team expertise, architecture and ecosystem rather than assuming one is universally better.

| Feature              | React                             | Angular                              |
| -------------------- | --------------------------------- | ------------------------------------ |
| Type                 | UI library                        | Full framework                       |
| Developed by         | Meta                              | Google                               |
| Language             | JavaScript / TypeScript           | Primarily TypeScript                 |
| UI syntax            | JSX                               | HTML-based templates                 |
| Data flow            | Primarily unidirectional          | Supports one-way and two-way binding |
| Routing              | Additional library or framework   | Built-in Angular Router              |
| Dependency injection | No general built-in DI container  | Built-in                             |
| Architecture         | Flexible                          | Opinionated                          |
| Learning curve       | Depends on the selected ecosystem | Broader framework concepts           |

Both are capable of building enterprise-level applications. The selection depends on project requirements, team expertise, and architectural preferences.

<a id="qa-01-053"></a>
### 1.53. What is the history behind React evolution?

**Interview Answer:**

React was developed at Facebook and open-sourced in 2013. Major milestones include Fiber in React 16, Hooks in 16.8, concurrent features and automatic batching in React 18, and Actions, improved refs and other APIs in React 19. The evolution emphasizes declarative UI, reusable logic and flexible scheduling.

| Year | Milestone |
|---|---|
| 2013 | React open-sourced |
| 2015 | React 0.14: React DOM separated |
| 2017 | React 16: Fiber and error boundaries |
| 2019 | React 16.8: Hooks |
| 2020 | React 17: event system changes |
| 2022 | React 18: concurrent features and batching |
| 2024 | React 19: Actions and document metadata |

The major architectural improvements were the introduction of Fiber, Hooks, and concurrent rendering capabilities, which made React more flexible and responsive for modern applications.

<a id="qa-01-054"></a>
### 1.54. What is the purpose of displayName class property?

**Interview Answer:**

`displayName` provides a readable component name for debugging tools and component stacks. It is especially useful for anonymous components or wrappers such as HOCs. It does not change rendering behavior or act as a React key.

```
const UserCard = () => {
  return <div>User Card</div>;
};

UserCard.displayName = "UserCard";
```

It improves the debugging experience without changing the component's actual rendering behavior.

<a id="qa-01-055"></a>
### 1.55. Why does `0 && <Component/>` render "0" instead of nothing?

**Interview Answer:**

JavaScript's `&&` operator returns the left operand when it is falsy. If that value is `0`, React renders the number as text. Use `count > 0 && <Component />` or a ternary returning `null` so the false case renders nothing.

**Problem:**

```
{items.length && <ItemList />}
```

If the array is empty, React displays `0`.

**Solution:**

```
{items.length > 0 && <ItemList />}
```

Alternatively:

```
{items.length ? <ItemList /> : null}
```

Both solutions prevent zero from appearing unexpectedly in the UI.

<a id="qa-01-056"></a>
### 1.56. How does the newer JSX transform differ from the older transform?

**Interview Answer:**

The classic JSX transform compiles JSX to `React.createElement` and normally requires React in scope. The automatic JSX transform imports JSX runtime helpers directly, so React does not need to be imported solely for JSX. React 19 expects the modern transform for newer features and performance improvements.

**Older transform:**

```
import React from "react";

function App() {
  return <h1>Hello</h1>;
}
```

Conceptually transformed into:

```
React.createElement("h1", null, "Hello");
```

**Newer transform:**

```
function App() {
  return <h1>Hello</h1>;
}
```

Conceptually transformed into:

```
import { jsx as _jsx } from "react/jsx-runtime";

function App() {
  return _jsx("h1", { children: "Hello" });
}
```

However, we still need to explicitly import Hooks and other React APIs whenever we use them.

```
import { useState, useEffect } from "react";
```

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

**Follow-up question:** Do we still need to import Hooks under the automatic JSX transform?

**Answer:** Yes. It removes the need to import React solely for JSX; named APIs such as `useState` still need imports or another valid reference.

<a id="qa-01-057"></a>
### 1.57. What are decorators in React, and when might you encounter them?

**Interview Answer:**

Decorators are syntax for applying transformations to classes or class members. Older React codebases sometimes used them to apply HOCs such as `connect`. Decorator semantics depend on the language/toolchain version; they are not a React-specific feature. Modern code usually favors Hooks and explicit composition.

**Legacy decorator syntax:**

```
@connect(mapStateToProps)
class UserProfile extends React.Component {
  render() {
    return <div>User Profile</div>;
  }
}
```

The equivalent higher-order component approach is:

```
class UserProfile extends React.Component {
  render() {
    return <div>User Profile</div>;
  }
}

export default connect(mapStateToProps)(UserProfile);
```

In modern React applications, I generally prefer functional components and Hooks, such as `useSelector()` and `useDispatch()`, because they provide a simpler way to reuse logic and interact with Redux.

Decorators are not a React-specific feature, and their availability and behavior depend on the JavaScript or TypeScript build configuration.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-02"></a>
## 2. Components, Props & State

*120 questions — [Back to contents](#contents)*

<a id="qa-02-001"></a>
### 2.1. What is lifting state up?

**Interview Answer:**

Lifting state up is a React pattern where we move shared state from child components to their **nearest common ancestor**. The parent manages the state and passes values and update functions to its children through props. This keeps the children synchronized and maintains a **single source of truth**.

**Optional coding illustration:**
```jsx
function Parent() {
  const [query, setQuery] = useState('');
  return (
    <>
      <Search value={query} onChange={setQuery} />
      <Results query={query} />
    </>
  );
}
```

**Follow-up question:** When should shared state not be lifted all the way to the app root?

**Answer:** When only nearby components need it. Keep it in their closest common ancestor to minimize coupling and unnecessary updates elsewhere.

<a id="qa-02-002"></a>
### 2.2. What is prop drilling and why is it a problem?

**Interview Answer:**

Prop drilling occurs when we pass props through multiple intermediate components that do not need the data, just to reach a deeply nested child. It makes components unnecessarily dependent on each other and harder to maintain. We can reduce it using **component composition, Context API, or a shared state store** such as Redux when appropriate.

**Follow-up question:** How do you avoid prop drilling without introducing global state?

**Answer:** Pass composed elements or `children` through intermediate components instead of passing every individual dependency through them.

<a id="qa-02-003"></a>
### 2.3. What is React.Fragment and why is it useful?

**Interview Answer:**

React Fragment allows us to group multiple elements without adding an extra DOM node. It is useful when an additional wrapper could affect the layout or HTML structure. We use `<>...</>` for simple grouping and `<Fragment key={id}>...</Fragment>` when a group needs a key.

<a id="qa-02-004"></a>
### 2.4. What is state in React?

**Interview Answer:**

State is data managed by a component that can change over time and affect the UI. React preserves state across renders, and updating it through a setter schedules a re-render. For example, we use `useState` to manage a counter, form input, or modal visibility. State should be treated as an **immutable snapshot**.

**Follow-up question:** Why does a `console.log` after a state setter often show the old value?

**Answer:** The handler uses the state snapshot from its render. The setter schedules a new render instead of mutating that snapshot.

<a id="qa-02-005"></a>
### 2.5. What is state mutation and how to prevent it?

**Interview Answer:**

State mutation means directly modifying an existing state object or array. This can cause React to miss changes because the reference remains the same and can also corrupt previous state snapshots. To prevent it, we create new values using the **spread operator, `map()`, `filter()`, or Immer**.

**Follow-up question:** Is copying only the top-level object enough for a nested update?

**Answer:** Not if the nested object being changed is still shared. Create new objects along the modified path or use Immer.

<a id="qa-02-006"></a>
### 2.6. What is the difference between props and state in React?

**Interview Answer:**

Props are read-only inputs passed to a component, usually from its parent, whereas state is data managed by the component itself. Both can affect the UI, but props are changed by their owner and state is updated through state setters. For example, a product card receives product details as props and manages its expanded status as local state.

**Follow-up question:** Can a prop change automatically update a state variable initialized from that prop?

**Answer:** No. Initialization occurs when state is created. Derive from the prop, use controlled state, or intentionally reset the component when necessary.

<a id="qa-02-007"></a>
### 2.7. What are React Portals, and when would you use them?

**Interview Answer:**

React Portals allow us to render elements into a DOM container outside their normal DOM parent using `createPortal()`. However, the elements remain part of the same React component tree, so Context and React event propagation still work. Portals are commonly used for **modals, tooltips, and overlays** that need to escape clipping or stacking constraints.

**Follow-up question:** Does rendering a modal through a portal move it outside its React Context?

**Answer:** No. A portal changes the physical DOM placement, not its logical React ancestry, so Context still works.

<a id="qa-02-008"></a>
### 2.8. What is the difference between controlled and uncontrolled components?

**Interview Answer:**

In a controlled input, React state or props determine the current value, and an `onChange` callback requests updates. In an uncontrolled input, the DOM manages the current value, which we can read using a ref or form submission. Controlled inputs are useful for immediate validation; uncontrolled inputs are useful for simpler forms.

**Optional coding illustration:**
```jsx
// Controlled input
const [name, setName] = useState('');
<input value={name} onChange={e => setName(e.target.value)} />;

// Uncontrolled input
<input defaultValue="John" />;
```

**Follow-up question:** Can a controlled input switch to uncontrolled during its lifetime?

**Answer:** Avoid switching ownership unexpectedly. Keep controlled values defined from the first render, and use a consistent value or default-value contract.

<a id="qa-02-009"></a>
### 2.9. Can you explain event bubbling through a React portal rendered outside the DOM parent?

**Interview Answer:**

Events from a React Portal bubble through the **React component tree**, rather than following only the physical DOM hierarchy. Therefore, a click inside a portaled modal can trigger a handler on its logical React parent. We can use `event.stopPropagation()` when we need to prevent that bubbling.

<a id="qa-02-010"></a>
### 2.10. How do you pass dynamic values to JSX attributes?

**Interview Answer:**

We pass dynamic values to JSX attributes by placing JavaScript expressions inside curly braces. For example, `src={imageUrl}` uses a variable, and `disabled={isLoading}` uses a boolean. Quoted values such as `src="imageUrl"` are treated as literal strings.

<a id="qa-02-011"></a>
### 2.11. Do React state updates merge objects automatically?

**Interview Answer:**

It depends on the state API. In class components, `this.setState()` **shallowly merges** the supplied object with existing state. In function components, the `useState` setter **replaces** the previous value. Therefore, we use the spread operator to preserve unchanged object properties when updating state with `useState`.

**Optional coding illustration:**
```jsx
setUser(prev => ({ ...prev, name: 'John' })); // Preserve other fields
```

**Follow-up question:** What happens if `setUser({ name: 'Alex' })` is used on an object with other fields?

**Answer:** The `useState` setter replaces the entire object. Other fields disappear unless explicitly preserved in a new object.

<a id="qa-02-012"></a>
### 2.12. How do you set default value for uncontrolled component?

**Interview Answer:**

We set the initial value of an uncontrolled input using `defaultValue`, or `defaultChecked` for checkboxes and radio buttons. After initialization, the DOM manages the current value. Unlike `value` or `checked`, changing the default does not control the live value on every render.

<a id="qa-02-013"></a>
### 2.13. How does Immer help with immutable state updates?

**Interview Answer:**

Immer simplifies immutable state updates by allowing us to write mutation-like code against a temporary **draft**. It tracks the changes and creates a new state while reusing unchanged parts. For example, Redux Toolkit uses Immer in slice reducers, so assigning `state.user.name = name` updates the draft without mutating the original state.

<a id="qa-02-014"></a>
### 2.14. How does React batch multiple state updates?

**Interview Answer:**

Batching is React's process of grouping multiple state updates into fewer renders to improve performance. React 18 and later with a modern root support automatic batching in event handlers, promises, and timers. When an update depends on previous state, we use a **functional updater** to ensure queued updates are applied correctly.

**Optional coding illustration:**
```jsx
setCount(prev => prev + 1);
setCount(prev => prev + 1); // Total increase: 2
```

**Follow-up question:** If `setCount(count + 1)` is called three times from the same render, what is the usual result?

**Answer:** All three calls use the same snapshot, so the count usually increases by one. Three functional updates compose to increase it by three.

<a id="qa-02-015"></a>
### 2.15. How do React components communicate with each other?

**Interview Answer:**

React components communicate through **props and callbacks**. A parent passes data to a child through props, while the child can send information back by calling a callback provided by the parent. Siblings can share state through a common ancestor, and distant components can use Context or a shared store.

<a id="qa-02-016"></a>
### 2.16. How do you read updated state immediately after dispatching an action?

**Interview Answer:**

With React's `useReducer`, dispatch schedules an update, so reading the state immediately after dispatch still returns the current render's snapshot. We read the updated state on the next render or in an Effect when synchronization is needed. With a plain Redux action, the store normally updates synchronously, so `store.getState()` can return the new state immediately after dispatch.

<a id="qa-02-017"></a>
### 2.17. If we have var, let, and const, why do we need state variables?

**Interview Answer:**

Normal local variables are recreated each time a function component renders, and changing them does not notify React to update the UI. State variables persist across renders and their setters schedule updates. We use regular variables for temporary calculations, state for values that affect the UI, and refs for persistent mutable values that do not need to trigger rendering.

**Follow-up question:** Is a module-level variable a replacement for component state?

**Answer:** No. It is shared across instances, is not tracked by React and does not schedule rendering. It can also cause cross-request leakage during SSR.

<a id="qa-02-018"></a>
### 2.18. How do class components consume Context with contextType?

**Interview Answer:**

A class component can consume Context by assigning `static contextType = MyContext` and accessing the value using `this.context`. This lets the class read and subscribe to one Context. For multiple Contexts, we can use Context consumers or a wrapper function component that reads them and passes values as props.

<a id="qa-02-019"></a>
### 2.19. What happens if you forget the key prop when rendering a list?

**Interview Answer:**

When list elements do not have keys, React issues a warning and may match them by position during reconciliation. This can associate existing component state with the wrong item after insertion, deletion, or reordering. We should use **stable, unique IDs among siblings** as keys.

**Follow-up question:** What if a list's ID is only unique within a particular parent?

**Answer:** That is fine if keys are unique among siblings. React does not require global key uniqueness.

<a id="qa-02-020"></a>
### 2.20. Render props pattern — headless component sharing fetch logic?

**Interview Answer:**

A headless component can manage API fetching, loading, and error states while accepting a function as a prop to determine the UI. It calls that function with values such as `data`, `loading`, and `error`, allowing different UIs to reuse the same fetching logic. Custom Hooks are often a simpler modern alternative when only logic needs to be shared.

<a id="qa-02-021"></a>
### 2.21. When and why should you split React Context providers?

**Interview Answer:**

We split Context providers when they contain unrelated values or values that update at different frequencies. When a provider value changes, consumers of that Context can re-render. Separating frequently changing notifications from a rarely changing theme, for example, reduces unnecessary Context-driven updates and keeps responsibilities clear.

**Follow-up question:** Can a component subscribe to only one field of an ordinary Context object?

**Answer:** Reading a single field does not narrow the subscription. Split Context or use a selective subscription mechanism for independent updates.

<a id="qa-02-022"></a>
### 2.22. What are Keyed Fragments?

**Interview Answer:**

Keyed Fragments are React Fragments with a key that is unique among siblings. They allow us to group multiple elements without adding an extra DOM node while helping React identify which groups were added, removed, or reordered during reconciliation. The shorthand `<>...</>` does not support keys, so we use the explicit `<Fragment key={id}>` syntax.

**Optional coding illustration:**
```jsx
items.map(item => (
  <Fragment key={item.id}>
    <dt>{item.name}</dt>
    <dd>{item.description}</dd>
  </Fragment>
));
```

**Follow-up question:** When mapping data to two table cells, where does the key go?

**Answer:** Place it on the explicit Fragment that groups the two sibling cells, rather than adding a key to an unrelated wrapper.

<a id="qa-02-023"></a>
### 2.23. What are props?

**Interview Answer:**

Props, short for properties, are **read-only inputs** passed to React components. They can contain values, objects, functions, or React nodes and help customize reusable components. A child should not mutate its props; it can request changes by calling a callback provided by the parent.

<a id="qa-02-024"></a>
### 2.24. What causes unnecessary re-renders in React? How to avoid them? (memoization, stable props, colocated state)?

**Interview Answer:**

Unnecessary re-renders can occur when a parent renders, a consumed Context changes, or a component receives newly created object or function props that defeat memoization. We can reduce them by keeping state close to where it is used, splitting components or Contexts, and using `memo`, `useMemo`, or `useCallback` where beneficial. We should use React DevTools Profiler to identify actual bottlenecks before optimizing.

<a id="qa-02-025"></a>
### 2.25. What does React do differently when a `key` changes vs stays the same?

**Interview Answer:**

When a component's key stays the same and its type and identity within the parent remain unchanged, React preserves its internal state during reconciliation. When the key changes, React treats it as a new component, unmounts the old component, and mounts a new one with fresh state. This is useful for intentionally resetting a form when the selected user changes.

**Optional coding illustration:**
```jsx
<EditForm key={selectedUserId} userId={selectedUserId} />;
```

**Follow-up question:** What happens to effects when changing a component's key?

**Answer:** The previous instance unmounts and its effects are cleaned up. A new instance mounts with fresh state and effect setup.

<a id="qa-02-026"></a>
### 2.26. What is a reducer? Why must reducers be pure functions?

**Interview Answer:**

A reducer is a function that receives the current state and an action and returns the next state. It must be **pure**: the same inputs produce the same output, and it does not mutate previous state or perform side effects. This makes state transitions predictable and easier to test.

**Optional coding illustration:**
```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { ...state, count: state.count + 1 };
    default:
      return state;
  }
}
```

**Follow-up question:** Is `Date.now()` appropriate inside a reducer?

**Answer:** Generally no, because it is nondeterministic. Calculate the timestamp before dispatch and pass it as part of the action payload.

<a id="qa-02-027"></a>
### 2.27. What is JSX spread attributes (`{...props}`)? What's the risk?

**Interview Answer:**

JSX spread attributes allow us to pass an object's properties as props, such as `<Button {...buttonProps} />`. They are useful for forwarding props, but blindly spreading them can hide the component's API, override values depending on their order, or pass unwanted attributes to DOM elements. We should explicitly select supported props where appropriate.

**Follow-up question:** Which value wins in `<Button {...props} disabled />` if `props.disabled` is false?

**Answer:** The later `disabled` prop wins. Reversing the order lets the spread override the explicit prop.

<a id="qa-02-028"></a>
### 2.28. What is the controlled component pattern for reusable components?

**Interview Answer:**

A reusable controlled component receives its current value from its parent through props and requests changes through a callback such as `onChange`. The parent remains the single source of truth. For example, a reusable select receives `value` and `onChange` so the parent can coordinate it with other form fields.

<a id="qa-02-029"></a>
### 2.29. What is the Controlled/Uncontrolled hybrid pattern?

**Interview Answer:**

The controlled/uncontrolled hybrid pattern allows a reusable component to support both parent-controlled and internally managed values. For example, a dialog may accept `open` and `onOpenChange` in controlled mode or `defaultOpen` in uncontrolled mode. The component should clearly define which mode it uses and avoid switching modes during its lifetime.

**Follow-up question:** How do you determine whether a reusable input is controlled?

**Answer:** Use a clearly documented ownership contract, usually whether a defined `value` prop is supplied. Avoid changing the mode after mounting.

<a id="qa-02-030"></a>
### 2.30. What is the difference between a "key prop" warning and a "missing dependency" warning?

**Interview Answer:**

A missing key warning occurs when React cannot reliably identify sibling elements in a list during reconciliation. A missing dependency warning comes from Hooks linting when a reactive value used by an Effect or memoized callback is omitted from its dependency array, potentially causing stale values. We fix the first with stable keys and the second by declaring dependencies correctly or restructuring the logic.

<a id="qa-02-031"></a>
### 2.31. What is the difference between a transition and a regular (synchronous) state update in terms of interruptibility?

**Interview Answer:**

A regular urgent update, such as typing into an input, should be reflected promptly. A transition, marked using `startTransition` or `useTransition`, is non-urgent rendering work that React can interrupt or restart when higher-priority work arrives. It helps keep the UI responsive during expensive rendering, but does not make synchronous JavaScript calculations faster.

<a id="qa-02-032"></a>
### 2.32. What is the Observer/Pub-Sub pattern's use in React outside of Context (e.g., a lightweight event bus for cross-cutting concerns)?

**Interview Answer:**

The Observer or Pub-Sub pattern allows independent parts of an application to communicate through an event bus. Publishers emit events, and subscribers respond without a direct parent-child relationship. It can be useful for cross-cutting notifications; subscriptions must be cleaned up, and an event bus should not replace predictable shared-state management unnecessarily.

<a id="qa-02-033"></a>
### 2.33. What is the purpose of default value in context?

**Interview Answer:**

The default value passed to `createContext()` is the fallback used when there is no matching provider above the consumer. It is static and does not act as the provider's initial state. If a provider explicitly passes `undefined`, consumers receive `undefined` rather than the default.

**Follow-up question:** Does changing the `createContext` default update consumers?

**Answer:** No. The default is a static fallback when no matching provider exists. To update consumers, change the provider value.

<a id="qa-02-034"></a>
### 2.34. What happens if you write a boolean prop without a value in JSX?

**Interview Answer:**

A boolean prop written without a value in JSX is equivalent to passing `true`. For example, `<Button disabled />` is the same as `<Button disabled={true} />`. To pass false, we use `disabled={false}`; the string `"false"` is not the boolean false.

<a id="qa-02-035"></a>
### 2.35. When should you NOT use Context for state?

**Interview Answer:**

We should avoid Context for state that is only needed locally or changes very frequently when a broad set of consumers would be affected. A changed Context value can trigger all its consumers to re-render. In such cases, we can keep state local, split Context providers, or use a selector-based store such as Redux for more granular subscriptions.

<a id="qa-02-036"></a>
### 2.36. Why is state update asynchronous?

**Interview Answer:**

React state updates are scheduled rather than immediately changing the state variable in the current render. React can queue and batch updates to reduce unnecessary renders. That is why reading state immediately after a setter may show the old value. We use a functional updater when calculating the next value from previous state.

<a id="qa-02-037"></a>
### 2.37. When should you split a React component into smaller components?

**Interview Answer:**

We should split a React component when it has multiple responsibilities, repeated UI, independent state, or logic that becomes difficult to maintain and test. For example, a dashboard can be divided into filters, a table, and pagination. There is no fixed line-count threshold; the goal is **separation of concerns and reusability** without excessive abstraction.

**Follow-up question:** Is there a recommended number of lines at which a component must be split?

**Answer:** No fixed limit exists. Split when responsibilities, state ownership, reuse or testability indicate a meaningful boundary.

<a id="qa-02-038"></a>
### 2.38. Why are inline ref callbacks or functions not recommended?

**Interview Answer:**

An inline callback ref creates a new function reference on every render. React can detach the old ref callback and attach the new one even if the DOM node has not changed. When this causes unnecessary work, we can use an object ref or a stable callback with `useCallback`. Inline callbacks are not inherently wrong when the extra work is negligible.

**Follow-up question:** What can happen when a callback ref is recreated each render?

**Answer:** React can detach the old callback and attach the new one, potentially repeating setup or cleanup even though the DOM node is unchanged.

<a id="qa-02-039"></a>
### 2.39. What is a wrapper component?

**Interview Answer:**

A wrapper component surrounds other components to provide reusable structure or behavior, such as a layout, authorization check, or error boundary. It commonly accepts the `children` prop and renders it within its own structure. For example, a protected route wrapper can render its children only when the user is authenticated.

<a id="qa-02-040"></a>
### 2.40. What is the children prop in React, and why is it useful?

**Interview Answer:**

The `children` prop represents content placed between a component's opening and closing JSX tags. It allows a component to accept and render arbitrary content without knowing its details. For example, a Card can provide a common layout and border while displaying different child content through composition.

<a id="qa-02-041"></a>
### 2.41. What is forwardRef, and when do you need it?

**Interview Answer:**

`forwardRef()` allows a function component in React 18 and earlier to receive a ref from its parent and forward it to a DOM node or expose an imperative handle. It is useful for operations such as focusing an input. In **React 19**, function components can receive `ref` directly as a prop, so `forwardRef` is no longer necessary for new function components targeting that version.

**Follow-up question:** How do you expose only `focus()` instead of the full input DOM node?

**Answer:** Use `useImperativeHandle` to expose a small object with a `focus` method, rather than passing the entire DOM node through the ref.

<a id="qa-02-042"></a>
### 2.42. What is the difference between an Element and a Component?

**Interview Answer:**

A React element is an immutable JavaScript object that describes what should appear in the UI. A React component is a reusable function or class that defines UI and behavior and returns renderable output. For example, `Button` is a component type, whereas `<Button label="Save" />` is an element describing what React should render.

<a id="qa-02-043"></a>
### 2.43. What goes wrong when you use an array index as a key and reorder the list?

**Interview Answer:**

Using array indexes as keys can cause incorrect component identity when items are inserted, removed, or reordered. The same index may then represent different data, and React may preserve local state for the wrong item. We should use stable IDs for dynamic lists; indexes are generally acceptable only when the list is static and its order never changes.

**Follow-up question:** When is an array index an acceptable key?

**Answer:** For a genuinely static list that will not reorder, insert or delete items and has no identity-sensitive state. Stable data IDs are generally safer.

<a id="qa-02-044"></a>
### 2.44. What is the `key` prop and why is it important?

**Interview Answer:**

The `key` prop is a special React attribute used to identify siblings across renders. Stable keys help React reconcile lists efficiently and preserve each item's correct component state. Keys must be unique among siblings, not across the entire application, and are not received as ordinary props by the child component.

**Optional coding illustration:**
```jsx
{todos.map(todo => <TodoItem key={todo.id} todo={todo} />)}
```

<a id="qa-02-045"></a>
### 2.45. What will happen if you use props in initial state?

**Interview Answer:**

When state is initialized from props, React uses the prop value as the initial state, but later prop changes do not automatically update that state. This can create stale or duplicated data. We should derive values directly from props unless we intentionally need an independent editable copy, or use a changed key when we need to reset the component.

<a id="qa-02-046"></a>
### 2.46. Should you dispatch another action inside a reducer?

**Interview Answer:**

No. A reducer should be a pure function that receives state and an action and returns the next state without side effects. Dispatching another action inside a reducer violates this principle and is not allowed in Redux reducers. Additional actions or asynchronous work should be handled in event handlers, Effects, or Redux middleware such as thunks or listener middleware.

**Follow-up question:** Where should an action that triggers another asynchronous operation be handled?

**Answer:** Use an event handler, thunk, listener middleware or an appropriate Effect. Keep the reducer itself pure.

<a id="qa-02-047"></a>
### 2.47. What can cause a React component to re-render unexpectedly?

**Interview Answer:**

A component can re-render when its parent renders, its state changes, a Context it consumes changes, or an external-store subscription reports a new value. New object or function props may also prevent memoized components from skipping a render. We can use React DevTools Profiler to identify the cause before applying targeted optimization.

<a id="qa-02-048"></a>
### 2.48. Can you explain difference between `key`-based remounting and conditional rendering?

**Interview Answer:**

Key-based remounting deliberately changes a component's identity by changing its key, causing React to discard its old state and mount a new instance. Conditional rendering decides whether a component is present in the tree; when it is removed, its state is also discarded. If the same type and key remain at the corresponding position, React can preserve state across conditional branches.

<a id="qa-02-049"></a>
### 2.49. Can you explain conditional rendering in React?

**Interview Answer:**

Conditional rendering means displaying different UI based on props, state, or another condition. We can use `if` statements, early returns, ternary operators, or the logical `&&` operator. For example, we can show a loading indicator while data is being fetched and display the results afterward. With `&&`, use an explicit boolean condition to avoid accidentally rendering `0`.

<a id="qa-02-050"></a>
### 2.50. What is a function component in React?

**Interview Answer:**

A function component is a JavaScript function that accepts props and returns React nodes describing the UI. It can manage state and synchronize with external systems using Hooks such as `useState` and `useEffect`. Function components are generally preferred for new React code because they support composition and custom Hooks.

**Follow-up question:** Can a function component have state without `useState`?

**Answer:** Yes. It can use `useReducer`, consume shared state, or use other appropriate Hooks. Function component syntax does not imply statelessness.

<a id="qa-02-051"></a>
### 2.51. Given users = \[{id:1, active:true}, {id:2, active:false}\], find all active user IDs?

**Interview Answer:**

We use `filter()` to select users whose `active` property is true and then `map()` to extract their IDs. For the given input, the result is `[1]`. Neither operation mutates the original array.

**Optional coding illustration:**
```jsx
const users = [{ id: 1, active: true }, { id: 2, active: false }];
const activeIds = users.filter(user => user.active).map(user => user.id);
// [1]
```

**Follow-up question:** How would you get only the active users' count?

**Answer:** Use `users.filter(user => user.active).length`, or a single `reduce` when avoiding an intermediate array matters.

<a id="qa-02-052"></a>
### 2.52. How do you pass data child → parent?

**Interview Answer:**

Data can be passed from a child to its parent by passing a **callback function** from the parent as a prop. The child calls the callback with the required data, and the parent decides how to update its state. This follows React's unidirectional data flow because state ownership remains with the parent.

**Optional coding illustration:**
```jsx
function Parent() {
  const [name, setName] = useState('');
  return <Child onNameChange={setName} />;
}

function Child({ onNameChange }) {
  return <button onClick={() => onNameChange('John')}>Update</button>;
}
```

**Follow-up question:** Can a child change a parent's state directly?

**Answer:** No. The parent can supply a setter or domain-specific callback; the child invokes it, while the parent retains state ownership.

<a id="qa-02-053"></a>
### 2.53. How do you prevent prop explosion in complex components?

**Interview Answer:**

Prop explosion occurs when a component receives too many props, making its interface difficult to maintain and reuse. We can reduce it by splitting components, grouping related props into meaningful objects, using composition, and using Context or Redux for genuinely shared state. Custom Hooks can help separate reusable logic from UI; a large unstructured configuration object may simply hide the same complexity.

**Follow-up question:** Can grouping all props into one large object make the API worse?

**Answer:** Yes. It may hide complexity and broaden dependencies. Group only cohesive data and split responsibilities using composition.

<a id="qa-02-054"></a>
### 2.54. How do you update arrays inside state?

**Interview Answer:**

Arrays in React state should be updated immutably. We use the spread operator to add items, `filter()` to remove items, and `map()` to update items. These operations create new array references without modifying the original state. We should also create a new object when updating an object inside the array.

**Optional coding illustration:**
```jsx
setItems(prev => [...prev, newItem]); // Add
setItems(prev => prev.filter(item => item.id !== id)); // Remove
setItems(prev => prev.map(item =>
  item.id === id ? { ...item, name: 'John' } : item
)); // Update
```

**Follow-up question:** How do you sort an array stored in state without mutating it?

**Answer:** Create a new array first, for example `setItems(prev => [...prev].sort(compare))`, or use the non-mutating `toSorted()` where supported.

<a id="qa-02-055"></a>
### 2.55. How do you update nested objects inside state?

**Interview Answer:**

In React, we update nested state objects immutably using the spread operator. Instead of directly modifying existing state, we create a new object at every nested level affected by the update while preserving the remaining properties. This creates a new reference so React can detect the change. For complex nested state, we can use `useReducer` to organize updates or Immer to simplify them.

**Optional coding illustration:**
```jsx
setUser(prev => ({
  ...prev,
  address: {
    ...prev.address,
    city: 'Mumbai'
  }
}));
```

<a id="qa-02-056"></a>
### 2.56. How would you create React class components without ES6?

**Interview Answer:**

Before ES6 classes, React supported creating class-like components using `React.createClass()`, which accepted an object containing methods such as `render` and `getInitialState`. This API was removed from React 16; the separate `create-react-class` package exists for legacy code. Modern React generally uses function components or ES6 classes.

<a id="qa-02-057"></a>
### 2.57. How would you use and update the state object?

**Interview Answer:**

We use `useState` to manage state objects in function components. When updating an object, we create a new object with the spread operator, preserve unchanged properties, and pass it to the setter. If the update depends on previous state, we use a functional updater. Unlike class `setState()`, a `useState` setter replaces the state rather than merging it automatically.

**Optional coding illustration:**
```jsx
const [user, setUser] = useState({ name: 'John', age: 25 });
setUser(prev => ({ ...prev, age: 26 }));
```

<a id="qa-02-058"></a>
### 2.58. Is it ref argument available for all functions or class components?

**Interview Answer:**

Refs are not automatically available as a separate argument to all components. In React 18 and earlier, ordinary function components needed `forwardRef` to receive a forwarded ref; in React 19, they can receive `ref` as a prop. A ref attached to a class component refers to its instance and is not passed as an ordinary prop to that class.

**Follow-up question:** Does a class component receive a forwarded ref as `this.props.ref`?

**Answer:** No. A ref attached to a class refers to the class instance; React 19's ref-as-prop change applies to function components.

<a id="qa-02-059"></a>
### 2.59. Must prop be named as render for render props?

**Interview Answer:**

No. The prop in the render props pattern does not have to be named `render`. It can have any name, such as `children`, `renderContent`, or `renderItem`. The important thing is that the component receives a function through a prop and calls it to determine what to render.

<a id="qa-02-060"></a>
### 2.60. What is a reducer, and how does it manage state?

**Interview Answer:**

A reducer is a function that takes the current state and an action and returns the next state. With `useReducer`, we dispatch an action, React calls the reducer, and React schedules a render with the resulting state when it changes. Reducers are useful for complex state with multiple related transitions because they centralize the update logic.

<a id="qa-02-061"></a>
### 2.61. How would you manage the visibility of a modal or sidebar shared between components?

**Interview Answer:**

I would keep the modal or sidebar visibility in the nearest common ancestor of the components that need to control it. The parent passes the current visibility and open/close callbacks through props. If many distant components need access, I would use a dedicated Context or shared store instead of maintaining multiple independent visibility states.

**Follow-up question:** When would you put modal visibility in the URL?

**Answer:** When the open modal is part of navigation and should support bookmarking, direct access or Back/Forward behavior, such as an item detail overlay.

<a id="qa-02-062"></a>
### 2.62. Do React list keys need to be unique across the entire application?

**Interview Answer:**

No. React keys only need to be unique among siblings in the same list or reconciliation group. Different lists can reuse the same keys without conflict. The keys should also be stable across renders, so we normally use IDs from the data.

<a id="qa-02-063"></a>
### 2.63. What causes re-renders in React, and how can you reduce unnecessary ones?

**Interview Answer:**

A React component can re-render when its state changes, its parent renders, or a Context or external store it consumes changes. We can reduce unnecessary renders by keeping state local, maintaining stable props where needed, splitting Contexts, and using `React.memo`, `useMemo`, or `useCallback` appropriately. Re-rendering is normal, so we should optimize only when measurements show a problem.

<a id="qa-02-064"></a>
### 2.64. Where is state stored in a React application?

**Interview Answer:**

React stores component state internally in memory, associated with the component's identity in the React tree. Internally, React uses its **Fiber data structure** to preserve state across renders. State is not automatically saved in localStorage, sessionStorage, or a database, so refreshing the application normally resets it unless we explicitly persist it.

**Follow-up question:** Does React store state inside the component function itself?

**Answer:** No. The function receives a snapshot; React associates the persistent state with that component's identity and position in its internal tree.

<a id="qa-02-065"></a>
### 2.65. What are default props and PropTypes?

**Interview Answer:**

Default props provide fallback values when a prop is missing or `undefined`. PropTypes historically validate expected prop types at runtime and report development warnings. In React 19, built-in PropTypes checks were removed, and function components should use JavaScript default parameters instead of `defaultProps`; class components still support `defaultProps`. TypeScript or Flow can provide static type checking.

<a id="qa-02-066"></a>
### 2.66. What are React elements vs React components?

**Interview Answer:**

A React element is an immutable JavaScript object describing what should be rendered, including its type and props. A React component is a reusable function or class that defines UI and behavior and returns renderable output. When a component re-renders, React can produce new elements and reconcile them with the previous output to update the DOM where necessary.

<a id="qa-02-067"></a>
### 2.67. What are stateful components?

**Interview Answer:**

Stateful components are components that manage their own state, which can change over time and affect their rendered output. Function components use Hooks such as `useState` or `useReducer`, while class components use `this.state` and `this.setState()`. A counter or an interactive form is a common example.

<a id="qa-02-068"></a>
### 2.68. What are presentational vs container components?

**Interview Answer:**

Presentational components focus on how the UI looks and usually receive data and callbacks through props. Container components focus on fetching data, managing state, and coordinating business logic. Separating these responsibilities can improve reusability and testing. In modern React, custom Hooks often handle logic that was previously placed in container components.

<a id="qa-02-069"></a>
### 2.69. What are render props?

**Interview Answer:**

Render props is a React design pattern in which a component receives a function as a prop and invokes it to determine what to render. It separates reusable state and behavior from UI presentation, allowing different UIs to reuse the same logic. For example, a counter component can provide `count` and `increment` to a render function that chooses how to display them.

**Optional coding illustration:**
```jsx
function Counter({ render }) {
  const [count, setCount] = useState(0);
  return render({ count, increment: () => setCount(c => c + 1) });
}

function App() {
  return (
    <Counter render={({ count, increment }) => (
      <button onClick={increment}>Count: {count}</button>
    )} />
  );
}
```

**Follow-up question:** Does each consumer of a render-prop component automatically share the same state instance?

**Answer:** No. Each mounted instance owns its own state unless the implementation explicitly reads a shared provider or store.

<a id="qa-02-070"></a>
### 2.70. What are the guidelines to be followed for writing reducers?

**Interview Answer:**

Reducers should be pure and predictable functions that take the current state and an action and return the next state. They should not directly mutate previous state, perform API calls or other side effects, or generate nondeterministic values. We return the existing state for unhandled actions where appropriate and use immutable updates for changes. Redux Toolkit allows mutation-like syntax inside its Immer-powered draft reducers.

**Follow-up question:** Can reducers return the same state object?

**Answer:** Yes, when no change is required. Return a new value for actual changes, or use Immer-backed draft updates where supported.

<a id="qa-02-071"></a>
### 2.71. What are the problems of using render props with pure components?

**Interview Answer:**

A render function defined inline receives a new reference every time its parent renders. Since `PureComponent` and `React.memo` use shallow prop comparisons by default, the new function prop can defeat their ability to skip unnecessary renders. We can use stable callback references when useful or prefer custom Hooks for sharing logic, rather than memoizing everything automatically.

**Follow-up question:** Why can an inline render-prop function defeat a pure component's optimization?

**Answer:** A new function reference is created each parent render, so a shallow props comparison sees it as changed.

<a id="qa-02-072"></a>
### 2.72. What happens if a component wrapped in `memo()` has its own state changes?

**Interview Answer:**

`React.memo()` can skip re-rendering a component when its parent renders and its props have not changed. However, it does not prevent a component from re-rendering when its own state changes or a Context it consumes changes. It is a **performance optimization for parent-driven renders**, not a way to freeze the component.

**Follow-up question:** Will `React.memo` prevent a child from rendering when its Context value changes?

**Answer:** No. A component's own state and consumed Context can trigger updates independently of prop memoization.

<a id="qa-02-073"></a>
### 2.73. Why should we not update the state directly?

**Interview Answer:**

We should not directly update React state because React treats state as an immutable snapshot and uses equality checks to detect changes. Mutating an object and passing back the same reference may cause React to skip a necessary render and can corrupt earlier snapshots. Instead, we create a new value and update it through a state setter or dispatch.

**Follow-up question:** What is structural sharing?

**Answer:** Creating new references only for changed parts while reusing unchanged branches. It supports efficient immutable updates and identity comparisons.

<a id="qa-02-074"></a>
### 2.74. What is `createSlice()` and what does it contain? (name, initialState, reducers)?

**Interview Answer:**

`createSlice()` is a Redux Toolkit function that simplifies creating Redux state logic. It accepts a slice `name`, `initialState`, and `reducers` that define how state changes. It automatically generates a reducer and corresponding action creators, and uses Immer to support immutable updates with mutation-like syntax. We can also use `extraReducers` to handle actions defined elsewhere.

**Optional coding illustration:**
```jsx
const counterSlice = createSlice({
  name: 'counter',
  initialState: { count: 0 },
  reducers: {
    increment(state) { state.count += 1; }
  }
});
```

**Follow-up question:** Can two Redux Toolkit slices respond to the same action?

**Answer:** Yes. Each can handle a shared action through `extraReducers`, such as resetting relevant state when the user logs out.

<a id="qa-02-075"></a>
### 2.75. What is an updater function? Should an updater function be used in all cases?

**Interview Answer:**

An updater function is a function passed to a state setter that receives the previous pending state and returns the next state, such as `setCount(prev => prev + 1)`. We use it when the next value depends on the previous value, especially when updates may be batched. It is not required when setting an independent value, such as `setIsOpen(false)`.

**Optional coding illustration:**
```jsx
setCount(prev => prev + 1); // Depends on previous state
setIsOpen(false); // Independent value
```

<a id="qa-02-076"></a>
### 2.76. What is colocation in React?

**Interview Answer:**

Colocation means keeping state, logic, and related code as close as possible to the components that use them. For example, a modal's open state should remain in the modal or its closest controlling parent rather than being placed in global state unnecessarily. This reduces coupling, simplifies maintenance, and can limit unnecessary rendering.

**Follow-up question:** How can state colocation improve performance?

**Answer:** A frequently changing local state update starts work closer to the consumer instead of unnecessarily scheduling a much larger shared subtree.

<a id="qa-02-077"></a>
### 2.77. What is composition vs inheritance in React?

**Interview Answer:**

Composition means building complex UI by combining smaller reusable components through props and `children`. Inheritance means extending another class to reuse behavior. React generally prefers composition because it provides more flexible component relationships and avoids rigid inheritance hierarchies. Reusable stateful logic can also be shared through custom Hooks.

<a id="qa-02-078"></a>
### 2.78. What is flux?

**Interview Answer:**

Flux is an application architecture based on **unidirectional data flow**. In the original Flux pattern, views trigger actions, a dispatcher sends them to stores, stores update their data, and views receive the updated state. This makes changes easier to trace. Redux is inspired by Flux but uses a centralized store and reducers rather than the original Flux dispatcher pattern.

<a id="qa-02-079"></a>
### 2.79. What is Hot Module Replacement (HMR)? Why does it matter for React development?

**Interview Answer:**

Hot Module Replacement, or HMR, allows a development server to replace changed modules without reloading the entire page. React Fast Refresh builds on this idea and can preserve component state when edits are compatible. It provides faster development feedback, although some changes require a remount or full reload. HMR is a development feature, not a production rendering optimization.

<a id="qa-02-080"></a>
### 2.80. What is prop inversion of control?

**Interview Answer:**

Prop inversion of control means allowing the caller to decide part of a component's behavior or UI through props rather than hardcoding that decision inside the component. We can achieve this using callbacks, render props, or `children`. For example, a reusable list can accept a `renderItem` function so each caller controls how items are displayed.

<a id="qa-02-081"></a>
### 2.81. What is prop type narrowing with discriminated unions (conceptually, even pre-TS)?

**Interview Answer:**

Prop type narrowing uses a common discriminant property to determine which set of props is valid. For example, a component with `kind: 'link'` requires `href`, while `kind: 'button'` requires an `onClick` handler. TypeScript discriminated unions enforce these combinations and narrow the available properties inside conditional branches. In plain JavaScript, the same design can be implemented with conditional checks and runtime validation.

<a id="qa-02-082"></a>
### 2.82. What is server state vs client state?

**Interview Answer:**

Server state is data owned by the backend and retrieved through APIs, such as user profiles, products, or database records. It often requires caching, synchronization, and refetching. Client state is data managed within the frontend, such as modal visibility, form inputs, or a selected theme. We commonly use TanStack Query or RTK Query for server state and `useState`, `useReducer`, Context, or Redux for client state. The difference is **data ownership**, not execution speed.

**Follow-up question:** Should fetched user profiles be copied from a query cache into Redux?

**Answer:** Usually not. The query cache already owns that client-side copy of server data; duplication adds synchronization problems unless there is a specific requirement.

<a id="qa-02-083"></a>
### 2.83. What is a consumer?

**Interview Answer:**

A Context consumer is a component that reads the value provided by the nearest matching Context provider in the React tree. Function components typically use `useContext(MyContext)`, while legacy code can use `<MyContext.Consumer>` with a render function. Class components can also use `contextType`. If no matching provider exists, the Context's default value is used.

<a id="qa-02-084"></a>
### 2.84. What is test isolation, and why does it matter for React component tests?

**Interview Answer:**

Test isolation means each component test runs independently without depending on the state or execution order of other tests. We reset mocks, create fresh stores or providers, and clean up rendered components and side effects between tests. This makes failures reproducible and prevents one test's changes from affecting another test.

<a id="qa-02-085"></a>
### 2.85. What is the "render in a loop with composition" pattern vs a monolithic configurable component?

**Interview Answer:**

Rendering in a loop with composition means mapping data to smaller reusable components, each receiving the content and behavior it needs. A monolithic configurable component instead handles many variations through a large set of options and conditional logic. Composition often improves readability and flexibility, while a single configurable component may be simpler for a small, consistent set of variants.

<a id="qa-02-086"></a>
### 2.86. What are the advantages and trade-offs of a React SPA?

**Interview Answer:**

A React single-page application loads an application shell and updates views through client-side routing without a full document reload on every navigation. It provides smooth interactions, reusable UI, and persistent client-side state between routes. Trade-offs include initial JavaScript loading, SEO and first-render challenges with purely client-rendered pages, and additional routing and data-management complexity. SSR, prerendering, and code splitting can help address these limitations.

<a id="qa-02-087"></a>
### 2.87. What is the difference between `interface` and `type` for defining props? When does it matter?

**Interview Answer:**

Both TypeScript `interface` and `type` can describe React component props. Interfaces support declaration merging and are commonly extended for object-shaped contracts. Type aliases can describe unions, intersections, and other types, making them useful for discriminated union props. For simple object props, either is appropriate; consistency and the required type features matter most.

**Follow-up question:** Which TypeScript type is more natural for mutually exclusive component props?

**Answer:** A discriminated union defined with `type` is usually convenient because it can express alternatives and narrow them based on a literal property.

<a id="qa-02-088"></a>
### 2.88. What is the difference between `setState()` and `replaceState()` methods?

**Interview Answer:**

In class components, `setState()` shallowly merges the supplied partial state with the existing state. The old `replaceState()` API replaced the entire state object rather than merging it. `replaceState()` is a legacy API and is not available on modern `React.Component`; use `setState()` for class components. In function components, `useState` setters replace their state value by design.

<a id="qa-02-089"></a>
### 2.89. What is the difference between normalized and nested state shape in a global store?

**Interview Answer:**

Nested state stores related objects inside one another, which can be easy to read but may duplicate entities and complicate updates. Normalized state stores entities by their IDs and represents relationships using those IDs. This makes shared data easier to update consistently and reduces duplication. In Redux Toolkit, `createEntityAdapter()` can help manage normalized collections.

<a id="qa-02-090"></a>
### 2.90. What are headless components?

**Interview Answer:**

Headless components provide reusable state and behavior without prescribing a specific visual appearance. They expose data, actions, or accessibility-related behavior through render props, Hooks, or other composition APIs, allowing the caller to customize the UI. For example, a headless dropdown can manage selection and keyboard interaction while leaving styling to the application.

**Follow-up question:** Can headless components still manage accessibility?

**Answer:** Yes. They can provide behavior, ARIA attributes, IDs and focus logic without enforcing visual styling. The caller must apply the supplied props correctly.

<a id="qa-02-091"></a>
### 2.91. What is the provider pattern?

**Interview Answer:**

The provider pattern allows shared values or services to be made available to a subtree of components. In React, we commonly use a Context provider at an appropriate level and consume the value with `useContext`. It helps avoid unnecessary prop drilling and supports shared concerns such as authentication, theme, or localization. We should scope providers to the components that actually need them.

<a id="qa-02-092"></a>
### 2.92. What is the purpose of callback function as an argument of `setState()`?

**Interview Answer:**

In a class component, `this.setState(updates, callback)` accepts an optional second argument that runs after the state update has been committed. It is useful when we need to perform an operation after the updated state is available. This is different from the functional updater, which computes the next state. `useState` setters do not support this second callback; an Effect can synchronize with committed state when appropriate.

<a id="qa-02-093"></a>
### 2.93. What is the recommended approach of removing an array element in React state?

**Interview Answer:**

To remove an element from an array stored in React state, we use `filter()` to create a new array excluding the unwanted element, then pass it to the state setter. This maintains immutability and gives React a new reference. We avoid calling `splice()` directly on the state array because it mutates the original array.

**Optional coding illustration:**
```jsx
setItems(prev => prev.filter(item => item.id !== id));
```

**Follow-up question:** Why not use `delete items[index]` to remove an array element?

**Answer:** It mutates the array and leaves a hole. `filter()` creates a new array containing the intended remaining items.

<a id="qa-02-094"></a>
### 2.94. What is the render props pattern?

**Interview Answer:**

The render props pattern shares reusable component logic by passing a function as a prop. The component manages its internal state or behavior and calls the function with the relevant values; the caller decides what UI to render. This separates logic from presentation, allowing different UIs to reuse the same behavior. Custom Hooks are often preferred when the shared logic does not need a wrapper component.

<a id="qa-02-095"></a>
### 2.95. What is the risk of trusting `window.postMessage` data without validation in a React component?

**Interview Answer:**

`window.postMessage` can receive messages from other windows, frames, or origins. Trusting those messages without validation can allow an untrusted sender to trigger unintended actions or access sensitive information. We should verify `event.origin`, check the expected `event.source` when applicable, validate the message structure and allowed operations, and use an explicit trusted target origin when sending sensitive messages.

**Follow-up question:** Is checking only a `postMessage` payload's shape sufficient?

**Answer:** No. Verify the sender origin and expected source where applicable, then validate the payload before using it.

<a id="qa-02-096"></a>
### 2.96. What is the Slot pattern?

**Interview Answer:**

The Slot pattern allows a component to define positions where callers can insert custom content. We can implement slots through `children` or named React node props such as `header`, `footer`, and `actions`. For example, a Card can provide a common layout while allowing the caller to supply its header and footer. This improves composition without requiring many configuration props.

<a id="qa-02-097"></a>
### 2.97. What is the state reducer pattern?

**Interview Answer:**

The state reducer pattern allows a reusable component or Hook to expose a mechanism for callers to customize its internal state transitions. The component computes a proposed next state, and a caller-supplied reducer can accept or modify that transition. For example, a dropdown could allow the caller to prevent it from closing after a selection. It provides inversion of control without requiring the caller to implement all component behavior.

<a id="qa-02-098"></a>
### 2.98. When did you get stuck while using React, and how did you fix it?

**Interview Answer:**

A good answer should describe a real issue, how we diagnosed it, the fix, and the result. For example, an editable list may display state for the wrong row after reordering if indexes are used as keys. I would reproduce the issue, inspect the component identities, replace index keys with stable data IDs, and test reordering and deletion. This is an illustrative answer; use a problem you actually encountered rather than presenting an invented experience as your own.

<a id="qa-02-099"></a>
### 2.99. Why can't you update props in React?

**Interview Answer:**

Props are read-only inputs owned by the component that supplies them. Directly mutating props breaks React's unidirectional data flow and can cause inconsistent rendering because React is not notified correctly. If a child needs to change a value, it should call a callback provided by the parent, which updates its own state and passes the new props down.

<a id="qa-02-100"></a>
### 2.100. Why do you not required to use inheritance?

**Interview Answer:**

React generally prefers composition over inheritance for reusing UI and behavior. We combine smaller components using props and `children`, and share stateful logic through custom Hooks or render props. This avoids tight coupling and rigid class hierarchies. Class components extend `React.Component` as part of the API, but application components usually do not need to inherit from one another.

<a id="qa-02-101"></a>
### 2.101. Why we need to be careful when spreading props on DOM elements?

**Interview Answer:**

Spreading all props onto a DOM element can forward unsupported attributes, internal configuration, or unintended event handlers. It can also override explicit props depending on the spread order. We should destructure component-specific props and forward only appropriate DOM attributes, especially in reusable wrapper components. This keeps their public API clear and avoids unexpected behavior.

<a id="qa-02-102"></a>
### 2.102. When do you need to use refs?

**Interview Answer:**

Refs in React are used to directly access DOM elements or store mutable values that persist across re-renders without triggering a re-render when updated. Common uses include focusing an input, controlling media playback, scrolling, measuring a DOM element, and storing timer IDs. In function components, we commonly use the `useRef` Hook. Use state instead when a value determines what should be rendered.

**Optional coding illustration:**
```jsx
function SearchInput() {
  const inputRef = useRef(null);
  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current?.focus()}>Focus</button>
    </>
  );
}
```

**Follow-up question:** Why does changing a ref not update text displayed from that ref?

**Answer:** Ref mutations do not notify React. Visible values should use state or an appropriate external-store subscription.

<a id="qa-02-103"></a>
### 2.103. Why do you need additional care for component libraries while using forward refs?

**Interview Answer:**

A ref is part of a component library's public API because consumers may depend on what it exposes. Introducing ref forwarding or changing the referenced DOM node or imperative handle can break existing consumers. Libraries should define and document the ref contract, ensure compatibility with supported React versions, and treat incompatible ref changes as breaking changes. React 19 allows function components to receive `ref` as a prop, while older versions commonly use `forwardRef`.

<a id="qa-02-104"></a>
### 2.104. Why is `isMounted()` an anti-pattern and what is the proper solution?

**Interview Answer:**

`isMounted()` is a legacy anti-pattern because checking whether a component is mounted does not solve the underlying problem of subscriptions or asynchronous work continuing after they are no longer needed. Instead, we should clean up subscriptions, timers, and requests during `componentWillUnmount` or in the cleanup function of `useEffect`. For asynchronous requests, we can use cancellation or ignore stale responses as appropriate.

**Follow-up question:** Does React 18's removal of the unmounted-state warning mean cleanup is unnecessary?

**Answer:** No. Subscriptions, timers and obsolete requests still need appropriate cleanup. The warning was removed because it was not a reliable leak detector.

<a id="qa-02-105"></a>
### 2.105. Why is calling `setState` inside `render` dangerous?

**Interview Answer:**

Calling `setState()` unconditionally inside `render()` is dangerous because it schedules another render, which calls `setState()` again and can create an infinite rendering loop. Rendering should remain pure and should not perform side effects. State updates generally belong in event handlers or appropriate lifecycle methods or Effects, and derived values should usually be calculated during rendering instead of stored as additional state.

**Follow-up question:** What happens if a class calls `setState` unconditionally in `render`?

**Answer:** It can continuously schedule new renders and eventually hit React's update-depth limit. Move updates to events or suitable lifecycle/effect logic.

<a id="qa-02-106"></a>
### 2.106. What is the difference between `super()` and `super(props)` in React using ES6 classes?

**Interview Answer:**

Both `super()` and `super(props)` call the constructor of the parent class, `React.Component`. However, `super(props)` passes the props to the base constructor and makes `this.props` available inside the class constructor. With `super()` alone, `this.props` may be undefined inside the constructor, although React supplies props afterward. JavaScript requires `super()` before accessing `this` in a derived constructor.

**Follow-up question:** Can `this.props` be undefined in a constructor that calls only `super()`?

**Answer:** Yes. Passing props to the base constructor is what makes `this.props` available there; React assigns props outside the constructor afterward as needed.

<a id="qa-02-107"></a>
### 2.107. Which method must a class component implement?

**Interview Answer:**

A React class component must implement the `render()` method to return the UI or other valid React nodes, such as `null`. Other lifecycle methods, including `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount`, are optional and are implemented only when required.

<a id="qa-02-108"></a>
### 2.108. What is a class component in React?

**Interview Answer:**

A class component is a React component defined using a JavaScript ES6 class that extends `React.Component`. It uses a `render()` method to return UI, manages internal state through `this.state` and `this.setState()`, and supports lifecycle methods such as `componentDidMount` and `componentWillUnmount`. Class components remain supported, but function components with Hooks are generally preferred for new code.

<a id="qa-02-109"></a>
### 2.109. Can you explain data flow in React?

**Interview Answer:**

React follows unidirectional data flow: data flows from parent to child through props. If a child needs to send data or request a state change, it calls a callback passed down by the parent. The parent updates its state and passes updated props to the child. Shared state can be lifted to a common ancestor or accessed through Context or a store when appropriate.

<a id="qa-02-110"></a>
### 2.110. Does the statics object work with ES6 classes in React?

**Interview Answer:**

The `statics` object was a feature of the older `React.createClass()` API. In ES6 class components, we define static properties and methods using the JavaScript `static` keyword or assign them directly to the class. For example, `static contextType = MyContext` defines a static property on the component class rather than on its instances.

<a id="qa-02-111"></a>
### 2.111. Is it mandatory to define constructor for React component?

**Interview Answer:**

No, a constructor is not mandatory for a React class component. We can omit it if no custom initialization is required, and class field syntax can initialize state or define bound arrow functions without an explicit constructor. Function components do not use constructors at all; they initialize state using Hooks.

<a id="qa-02-112"></a>
### 2.112. How can a class component subscribe to one Context using contextType?

**Interview Answer:**

A class component subscribes to a single Context by setting `static contextType = MyContext` and reading `this.context`. React supplies the nearest matching provider's value and updates the component when that Context changes. To consume several Contexts, we can use Context consumers or a function component wrapper that reads them and passes the values as props.

<a id="qa-02-113"></a>
### 2.113. How was state initialized in older React.createClass components compared with ES6 classes?

**Interview Answer:**

In older components created using `React.createClass()`, state was initialized through the `getInitialState()` method, which returned the initial state object. In ES6 class components, state is initialized directly with `this.state` inside the constructor or using class field syntax. Function components use the `useState` Hook or other state Hooks instead.

**Optional coding illustration:**
```jsx
// Legacy React.createClass syntax
getInitialState() {
  return { count: 0 };
}

// ES6 class constructor (inside a class extending React.Component)
constructor(props) {
  super(props);
  this.state = { count: 0 };
}
```

<a id="qa-02-114"></a>
### 2.114. What is the difference between Flow and PropTypes?

**Interview Answer:**

Flow is a static type checker for JavaScript, similar to TypeScript, that detects type-related errors before code execution. PropTypes is a runtime type-checking mechanism historically used in React to validate component props and generate development warnings. PropTypes does not define default values. React 19 removed built-in PropTypes validation, so TypeScript or Flow is recommended for static type safety.

<a id="qa-02-115"></a>
### 2.115. What is the constructor used for in a React class component?

**Interview Answer:**

The constructor of a React class component is used for initial setup, such as initializing `this.state` and binding event handlers when necessary. We call `super(props)` before accessing `this`. The constructor should not perform side effects such as API calls or subscriptions; those belong in appropriate lifecycle methods. A constructor can be omitted when class field syntax is sufficient.

<a id="qa-02-116"></a>
### 2.116. What did unmountComponentAtNode do in older React versions?

**Interview Answer:**

`ReactDOM.unmountComponentAtNode(container)` was a legacy API that unmounted the React tree rendered into a specified DOM container and performed component cleanup. With the modern root API introduced in React 18, we use `root.unmount()` instead. The older `unmountComponentAtNode` API was removed in React 19.

<a id="qa-02-117"></a>
### 2.117. Why do class components sometimes call super(props) in the constructor?

**Interview Answer:**

In React class components, `super(props)` calls the constructor of the base class, `React.Component`, and passes the props to it. This initializes the component instance and makes `this.props` accessible inside the constructor. JavaScript requires us to call `super()` before accessing `this` in a derived class constructor. Here, the parent class is not the parent UI component.

<a id="qa-02-118"></a>
### 2.118. What is unidirectional data flow in React?

**Interview Answer:**

Unidirectional data flow means React data flows in one direction, from parent components to child components through props. Children do not directly mutate parent state or props; instead, they request changes by calling callbacks. The state owner updates its state and sends new values down, making application behavior predictable and easier to debug.

<a id="qa-02-119"></a>
### 2.119. What will happen if you use `setState()` in constructor?

**Interview Answer:**

We should not call `setState()` inside a class component's constructor because the component is still being initialized and React may ignore the update and issue a warning. Instead, we initialize the state directly using `this.state` or a class field. After initialization, state changes should be made through `this.setState()` in appropriate handlers or lifecycle methods. The constructor is for **state initialization**, while `setState()` is for state updates.

**Follow-up question:** Can you initialize class state without a constructor?

**Answer:** Yes. A class field such as `state = { count: 0 }` can initialize it without an explicit constructor.

<a id="qa-02-120"></a>
### 2.120. Why are String Refs legacy?

**Interview Answer:**

String refs were an older way of referencing DOM elements or class component instances using string identifiers and `this.refs`. They are considered legacy because their implicit owner-based reference management makes them difficult to compose, maintain, and statically analyze. String refs were removed in React 19. Modern alternatives are `createRef()` in class components, `useRef()` in function components, and callback refs.
----
<a id="section-03"></a>
## 3. Rendering, Reconciliation & Lifecycle

*35 questions — [Back to contents](#contents)*

<a id="qa-03-001"></a>
### **3.1. What happens in React’s commit phase?**

**Interview Answer:**

The **commit phase** is when React applies the changes calculated during the render phase to the actual DOM.

During this phase, React:

- Updates the necessary DOM elements.
- Attaches or updates refs.
- Runs `useLayoutEffect` and commit-related lifecycle methods.

`useEffect` runs separately after the commit. If a render is cancelled, its changes are not applied to the DOM.

**Follow-up question:** Why should analytics and API calls not be performed in the render phase?

**Answer:** React can run the render phase multiple times or cancel it. Performing API calls or analytics during rendering may cause duplicate requests or events.

Therefore, such operations should be performed inside event handlers or `useEffect`, depending on their purpose.

<a id="qa-03-002"></a>
### **3.2. What is React Fiber, and why was it introduced?**

**Interview Answer:**

React Fiber is React's internal rendering architecture, introduced in React 16.

It breaks rendering work into smaller units, allowing React to pause, resume, restart, and prioritize updates.

It was introduced to improve rendering performance and keep the application responsive during complex updates.

**Follow-up question:** Does Fiber make React multithreaded?

**Answer:** No. React still performs rendering on the main thread. Fiber simply allows React to break rendering into smaller tasks and prioritize important updates.

<a id="qa-03-003"></a>
### **3.3. What is reconciliation, and how does React’s diffing algorithm work?**

**Interview Answer:**

Reconciliation is the process React uses to compare the new Virtual DOM with the previous one and determine what has changed.

React's diffing algorithm follows these basic rules:

- **Same element type:** React updates only the changed properties.
- **Different element type:** React replaces the element and its subtree.
- **Keys:** React uses keys to identify and track elements in a list.

React then applies only the necessary changes to the actual DOM during the commit phase.

**Follow-up question:** What is the effect of changing a wrapper from `div` to `section`?

**Answer:** Since the element type has changed, React removes the old subtree and creates a new one. This also resets the state of child components within that subtree.
<a id="qa-03-004"></a>
### **3.4. How does React work behind the scenes (render → reconciliation → commit)?**

**Interview Answer:**

React works in three main steps:

1. **Render:** When state or props change, React calls the components to generate a new Virtual DOM.
2. **Reconciliation:** React compares the new Virtual DOM with the previous one to identify what has changed.
3. **Commit:** React applies only the necessary changes to the actual DOM, updates refs and runs `useLayoutEffect`.

After the commit phase, React runs `useEffect` separately.

The render phase must remain pure because React can pause, restart, or discard rendering work.

<a id="qa-03-005"></a>
### **3.5. How is JavaScript strict mode different from React Strict Mode?**

**Interview Answer:**

- **JavaScript strict mode:** A JavaScript feature enabled using `"use strict"` that enforces stricter coding rules and helps catch common JavaScript errors.
- **React Strict Mode:** A development-only feature enabled using `<StrictMode>` that helps identify impure components, missing Effect cleanup, and deprecated APIs.

React Strict Mode may intentionally render components and run Effects an extra time to detect potential bugs.

JavaScript strict mode checks **JavaScript code**, while React Strict Mode checks **React component behaviour**.

React Strict Mode does not affect the production build.

<a id="qa-03-006"></a>
### **3.6. How does the React Fiber architecture change how rendering fundamentally works?**

**Interview Answer:**

Before Fiber, React performed rendering synchronously, meaning once rendering started, it had to finish before handling other updates.

Fiber breaks rendering into smaller units of work, allowing React to:

- Pause and resume rendering.
- Prioritize important updates.
- Interrupt or restart low-priority rendering.
- Keep the application responsive.

Once rendering is complete, React applies the necessary changes to the actual DOM during the commit phase.

**Example:** React can prioritize a user's typing over rendering a large list, keeping the input responsive.

<a id="qa-03-007"></a>
### **3.7. In what order do class mounting, state updates, and componentDidUpdate run?**

**Interview Answer:**

React class components follow this lifecycle order:

**1. Mounting (initial render):**

`constructor()` → `render()` → `componentDidMount()`

- `constructor()` initializes the state.
- `render()` generates the UI.
- `componentDidMount()` runs after the component is added to the DOM.

**2. Updating (when state or props change):**

`render()` → DOM update → `componentDidUpdate()`

- `render()` generates the updated UI.
- React applies the necessary DOM changes.
- `componentDidUpdate()` runs after the update is committed.

**Note:** `componentDidUpdate()` does not run during the initial mounting or when an update is skipped.

<a id="qa-03-008"></a>
### **3.8. What happens before React commits changes to the DOM?**

**Interview Answer:**

Before committing changes, React:

- Renders components to generate a new Virtual DOM.
- Compares the new Virtual DOM with the previous one.
- Identifies the necessary changes.

For class components, `getSnapshotBeforeUpdate()` can capture information from the existing DOM, such as the scroll position, before it is updated.

React then applies the necessary changes to the actual DOM during the commit phase.

**Note:** React does not modify the actual DOM during the render phase.

<a id="qa-03-009"></a>
### **3.9. What are Strict Mode's dev-only behaviors?**

**Interview Answer:**

React Strict Mode performs additional checks during development to detect potential bugs.

It:

- Renders components an extra time to detect impure rendering.
- Runs Effects an extra time to detect missing cleanup.
- Runs ref callbacks an extra time to detect missing cleanup.
- Warns about deprecated APIs.

These extra checks only happen during development and do not affect production.

**Follow-up question:** Why might a request appear twice during development Strict Mode?

**Answer:** Strict Mode may run `useEffect` an extra time to check whether cleanup is handled correctly. If an API call is inside `useEffect`, it may be triggered twice.

We can handle this using proper cleanup, request cancellation, or request deduplication.

<a id="qa-03-010"></a>
### 3.10. What is `getDerivedStateFromProps` and when would you use it?

**Interview Answer:**

`getDerivedStateFromProps` is a static class lifecycle method that runs before rendering and returns a partial state update or `null`. It is useful only for rare cases where state genuinely depends on changes in props. Usually, derive values during render, use controlled state or reset state with a key instead.

**Follow-up question:** Why is derived state from props often a bad idea?

**Answer:** It creates two sources of truth that may diverge. Calculate the value directly from props unless an independent state history is genuinely required.

<a id="qa-03-011"></a>
### 3.11. What is `PureComponent` vs `Component` in class components?

**Interview Answer:**

`React.Component` provides normal class component behavior. `React.PureComponent` adds a shallow props and state comparison to skip unnecessary updates. It relies on immutable updates and can still respond to consumed Context changes. For function components, `React.memo` is the related props-based optimization.

<a id="qa-03-012"></a>
### **3.12. Can you explain how different trees are produced because of different elements?**

**Interview Answer:**

React compares the element types in the old and new Virtual DOM to decide whether to update or replace them.

- **Same element type and key:** React reuses the existing element, updates the necessary properties, and preserves component state.
- **Different element type:** React removes the old element and its children, creates a new subtree, and resets component state.

**Example:**

- `<div>` → `<div>`: React updates the existing element.
- `<div>` → `<section>`: React replaces the entire subtree.

This helps React determine which parts of the UI need to be updated or recreated.

<a id="qa-03-013"></a>
### **3.13. What is the commit phase's "passive effects" vs "layout effects" ordering?**

**Interview Answer:**

React has two types of Effects:

- **Layout Effects (**`useLayoutEffect`**):** Run after the DOM is updated but before the browser paints the UI. They are useful for measuring DOM elements and adjusting layouts.
- **Passive Effects (**`useEffect`**):** Usually run after the browser paints the UI. They are useful for API calls, subscriptions, and timers.

**Execution order:**

`DOM Update` → `useLayoutEffect` → `Browser Paint` → `useEffect` (usually)

Prefer `useEffect` unless you need to perform operations before the browser paints.

**Follow-up question:** Can a layout Effect schedule a state update before the browser paints?

**Answer:** Yes. `useLayoutEffect` can update state before the browser paints. However, it can delay painting and affect performance, so it should only be used when necessary.

<a id="qa-03-014"></a>
### 3.14. What is the methods order when component re-rendered?

**Interview Answer:**

For a normal class update, the sequence is `getDerivedStateFromProps` → `shouldComponentUpdate` → `render` → `getSnapshotBeforeUpdate` → `componentDidUpdate`. The snapshot runs before DOM mutations and `componentDidUpdate` runs afterward. If rendering is skipped, later methods may not run.

<a id="qa-03-015"></a>
### **3.15. Can you explain how elements of the same type are compared attribute-wise?**

**Interview Answer:**

When React finds elements of the same type in the old and new Virtual DOM, it compares their attributes and updates only the ones that have changed instead of replacing the entire DOM element.

React then compares their child elements to identify further changes.

**Example:**

```
// Old element
<div className="red" id="container">Hello</div>

// New element
<div className="blue" id="container">Hello</div>
```

React will:

- Reuse the existing `div` element.
- Update only `className` from `red` to `blue`.
- Leave the `id` and content unchanged.

This avoids unnecessary DOM operations and improves performance.

<a id="qa-03-016"></a>
### **3.16. Can you explain Strict Mode in React?**

**Interview Answer:**

Strict Mode is a development-only feature in React that helps identify potential bugs and bad coding practices.

It helps by:

- Rendering components an extra time to detect impure rendering.
- Running Effects and ref callbacks an extra time to detect missing cleanup.
- Warning about deprecated APIs.

**Example:**

```
import { StrictMode } from "react";

<StrictMode>
  <App />
</StrictMode>
```

Strict Mode does not render any visible UI and does not affect production behaviour. It helps developers identify and fix problems early during development.

<a id="qa-03-017"></a>
### **3.17. What is the structure of a React Fiber tree?**

**Interview Answer:**

A Fiber tree is React's internal tree structure used to manage components, track their state, and handle updates.

Each Fiber node stores information such as:

- **Type:** The component or HTML element type.
- **Props:** The properties passed to the component.
- **State:** The current state of the component.
- **Update queue:** Pending updates.
- **Child, sibling and parent:** References to other Fiber nodes.

React maintains two tree representations:

- **Current tree:** Represents the currently committed UI.
- **Work-in-progress tree:** Represents the next UI being prepared.

**Follow-up question:** What is the difference between a React element and a Fiber?

**Answer:** A React element describes **what the UI should look like**, while a Fiber is React's internal structure that **manages the component's state, updates, and rendering work**.

React elements are immutable, while Fiber nodes are mutable.

<a id="qa-03-018"></a>
### **3.18. Is it possible to access a ref in the render method?**

**Interview Answer:**

Yes, but we should generally avoid reading or modifying `ref.current` during rendering because the render phase must remain pure.

React assigns DOM refs during the commit phase, so `ref.current` may be `null` during the initial render.

Refs should generally be accessed inside:

- Event handlers.
- `useEffect`.
- `useLayoutEffect`.
- `componentDidMount()` or `componentDidUpdate()` in class components.

**Exception:** We can initialize a ref during rendering if the initialization is predictable and happens only once.
<a id="qa-03-019"></a>
### **3.19. What are the different phases of component lifecycle?**

**Interview Answer:**

React components have three main lifecycle phases:

1. **Mounting:** When a component is created and added to the DOM.
2. **Updating:** When a component re-renders due to changes in state or props.
3. **Unmounting:** When a component is removed from the DOM and resources are cleaned up.

| Lifecycle Phase | Class Component          | Function Component            |
| --------------- | ------------------------ | ----------------------------- |
| Mounting        | `componentDidMount()`    | `useEffect` with `[]`         |
| Updating        | `componentDidUpdate()`   | `useEffect` with dependencies |
| Unmounting      | `componentWillUnmount()` | `useEffect` cleanup function  |

Class components use lifecycle methods, while functional components use Hooks like `useEffect` to handle side effects and cleanup.

**Note:** `useEffect` is not an exact replacement for lifecycle methods, as it works based on synchronization and dependency changes.

<a id="qa-03-020"></a>
### **3.20. What is&#x20;**`getSnapshotBeforeUpdate`**?**

**Interview Answer:**

`getSnapshotBeforeUpdate()` is a lifecycle method in React class components that runs just before React updates the actual DOM.

It is used to capture information from the existing DOM, such as scroll position or element dimensions.

The value returned by this method is passed to `componentDidUpdate()` as its third argument.

**Execution order:**

`render()` → `getSnapshotBeforeUpdate()` → DOM Update → `componentDidUpdate()`

**Example:** Preserving the user's scroll position when new messages are added to a chat window.

**Follow-up question:** Why not measure the old scroll position in `componentDidUpdate`?

**Answer:** Because the DOM has already been updated when `componentDidUpdate()` runs. `getSnapshotBeforeUpdate()` allows us to capture the information before the DOM changes.

<a id="qa-03-021"></a>
### **3.21. What is&#x20;**`shouldComponentUpdate`**&#x20;and its functional equivalent?**

**Interview Answer:**

`shouldComponentUpdate()` is a lifecycle method in React class components that controls whether a component should re-render.

- Returns `true` → Component re-renders.
- Returns `false` → Component skips re-rendering.

Its functional component equivalent is `React.memo()`, which helps prevent unnecessary re-renders when props remain unchanged.

```
const MyComponent = React.memo(function MyComponent({ name }) {
  return <div>{name}</div>;
});
```

However, `React.memo()` does not prevent re-rendering when the component's own state or consumed Context changes.

Both are used for **performance optimization**.

**Follow-up question:** Can a custom memo comparator introduce stale UI?

**Answer:** Yes. If the comparator incorrectly treats changed props as unchanged, React may skip a necessary re-render, causing the component to display outdated data or use outdated callback functions.

<a id="qa-03-022"></a>
### **3.22. What is event delegation in React?**

**Interview Answer:**

Event delegation is a technique where React attaches event listeners to the root container instead of attaching separate event listeners to every DOM element.

When an event occurs, React identifies the target element and executes the appropriate event handler.

**Benefits:**

- Reduces the number of native event listeners.
- Improves memory efficiency.
- Simplifies event handling for dynamically added elements.

**Follow-up question:** Why is event delegation useful for dynamically added nodes?

**Answer:** Because React can handle events from newly added elements using existing root-level event listeners instead of creating separate native listeners for each element.

**Note:** Not all events in React use event delegation.

<a id="qa-03-023"></a>
### 3.23. What is the lifecycle methods order in mounting?

**Interview Answer:**

The normal mounting order for a class is `constructor` → `getDerivedStateFromProps` → `render` → `componentDidMount`. The first three happen during rendering; `componentDidMount` runs after commit. Legacy unsafe lifecycle methods should be avoided, and Strict Mode may introduce extra development calls.

<a id="qa-03-024"></a>
### **3.24. What is double buffering in React Fiber?**

**Interview Answer:**

Double buffering is a technique where React maintains two Fiber trees:

- **Current tree:** Represents the UI currently displayed on the screen.
- **Work-in-progress tree:** Represents the updated UI that React is preparing.

React calculates changes in the work-in-progress tree without affecting the current UI.

Once the rendering is complete, React applies the necessary DOM changes, and the work-in-progress tree becomes the current tree.

This allows React to prepare updates while keeping the existing UI responsive.

**Follow-up question:** Can React discard a work-in-progress tree?

**Answer:** Yes. If a higher-priority update arrives or the current work becomes outdated, React can discard the unfinished rendering work and prepare a new update without affecting the visible UI.

<a id="qa-03-025"></a>
### 3.25. What is the recommended ordering of methods in component class?

**Interview Answer:**

There is no required declaration order for class methods. For readability, group static fields and initialization first, lifecycle methods together, event handlers and helpers next, and `render()` near the end. React controls lifecycle execution order independently of where methods appear in the class.

<a id="qa-03-026"></a>
### **3.26. Why do two sibling components with the same&#x20;**`key`**&#x20;cause a warning or misbehavior?**

**Interview Answer:**

React uses keys to uniquely identify and track elements in a list during reconciliation.

When two sibling elements have the same key, React cannot reliably identify which element should be updated, removed, or reused.

This can cause:

- Incorrect component updates.
- Incorrect state preservation.
- Missing or duplicate elements.

**Example:**

```
// Incorrect
<li key={1}>Apple</li>
<li key={1}>Banana</li>

// Correct
<li key={1}>Apple</li>
<li key={2}>Banana</li>
```

Always use **unique and stable keys**, preferably IDs from the data.

**Note:** Keys must be unique among siblings, not across the entire application.

<a id="qa-03-027"></a>
### **3.27. Why do you not need error boundaries for event handlers?**

**Interview Answer:**

Error boundaries catch errors that occur during component rendering and lifecycle methods.

Event handlers execute outside React's rendering process, so error boundaries do not normally catch errors that occur inside them.

Instead, we can handle these errors using `try...catch` or Promise rejection handling.

**Example:**

```
const handleClick = () => {
  try {
    performOperation();
  } catch (error) {
    console.error(error);
  }
};
```

**In short:** Use error boundaries for rendering errors and `try...catch` for synchronous event handler errors. For asynchronous operations, use `async/await` with `try...catch` or `.catch()`.

<a id="qa-03-028"></a>
### 3.28. Why should not call setState in componentWillUnmount?

**Interview Answer:**

Do not call `setState()` in `componentWillUnmount` because the component is being removed and will not render the new state. Use this lifecycle to clear timers, remove event listeners, unsubscribe and cancel ongoing work. Cleanup should release resources rather than schedule UI updates.

<a id="qa-03-029"></a>
### **3.29. What are the three main steps React follows to update the screen?**

**Interview Answer:**

React follows three main steps to update the screen:

1. **Trigger:** An initial render or a state update triggers the rendering process.
2. **Render:** React calls components to generate the new Virtual DOM and compares it with the previous one to identify changes.
3. **Commit:** React applies only the necessary changes to the actual DOM.

After the commit phase, the browser paints the updated UI on the screen.

**Execution order:**

`Trigger` → `Render` → `Commit` → `Browser Paint`

**Note:** A component can re-render without causing any changes to the actual DOM.

**Follow-up question:** Is browser paint part of React's commit phase?

**Answer:** No. React's commit phase updates the actual DOM, while the browser is responsible for displaying those changes on the screen.

<a id="qa-03-030"></a>
### **3.30. How does React work behind the scenes?**

**Interview Answer:**

React works through the following steps:

1. **Trigger:** An initial render or changes in state or props trigger rendering.
2. **Render:** React calls components to generate a new Virtual DOM.
3. **Reconciliation:** React compares the new Virtual DOM with the previous one to identify changes using its diffing algorithm.
4. **Commit:** React applies only the necessary changes to the actual DOM.
5. **Browser Paint:** The browser displays the updated UI on the screen.

React also uses:

- **Batching:** Groups multiple state updates to reduce unnecessary renders.
- **Fiber:** Breaks rendering into smaller units of work.
- **Scheduling:** Prioritizes important updates to keep the application responsive.

**Execution flow:**

`Trigger` → `Render` → `Reconciliation` → `Commit` → `Browser Paint`

**Note:** Every re-render does not necessarily result in an actual DOM update.

<a id="qa-03-031"></a>
### 3.31. What is the difference between mounting and updating in terms of effect behavior?

**Interview Answer:**

An Effect's setup runs after the component is committed. On later commits, changed dependencies cause the old cleanup to run before new setup. On unmount, React cleans up the remaining Effect. Development Strict Mode can add a setup/cleanup check, so Effects should be safe to restart.

<a id="qa-03-032"></a>
### 3.32. Should you use componentWillMount in a modern React application?

**Interview Answer:**

No. `componentWillMount` is a legacy unsafe lifecycle. Initialize state in the constructor or class fields and perform client-side subscriptions or side effects in `componentDidMount`. In function components, use state initialization and Effects as appropriate. Avoid side effects during rendering.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-03-033"></a>
### 3.33. What are the lifecycle methods going to be deprecated in React v16?

**Interview Answer:**

React 16 introduced the deprecation path for `componentWillMount`, `componentWillReceiveProps`, and `componentWillUpdate`, which received `UNSAFE_` names. These lifecycles are problematic with interruptible rendering. Use modern lifecycle methods, derive data from props, or migrate to function components and appropriate Hooks.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-03-034"></a>
### 3.34. Which is preferred option with in callback refs and findDOMNode()?

**Interview Answer:**

Explicit callback or object refs are preferred because they identify the intended DOM node without inspecting another component's implementation. `findDOMNode()` was deprecated and removed in React 19. Use explicit ref forwarding or expose a limited imperative handle when necessary.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

**Version reference:** [React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)

<a id="qa-03-035"></a>
### 3.35. Why is a component constructor called only once?

**Interview Answer:**

A class constructor initializes a new component instance, not each ordinary update. A remount creates a new instance and calls the constructor again. Development Strict Mode can invoke it an extra time to detect impurities. Therefore, it is not guaranteed to execute exactly once across every situation.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-04"></a>
## 4. Hooks (Core & Advanced)

*177 questions — [Back to contents](#contents)*

<a id="qa-04-001"></a>
### 4.1. Can you explain `useMemo` vs `React.memo` — how are they different?

**Interview Answer:**

`React.memo` memoizes a **component's rendering based on props**; `useMemo` caches a calculated value inside a component. They can work together when the parent memoizes an expensive calculation or object passed to a memoized child. Neither is a guarantee against all re-renders.

**Follow-up question:** What if a memoized child receives a new array on every parent render?

**Answer:** Its prop reference changes even if array contents are equal, so memo may not skip rendering. Stabilize only when the optimization is useful.

<a id="qa-04-002"></a>
### 4.2. How does useRef differ from useState?

**Interview Answer:**

Both preserve values across renders. `useState` schedules a re-render when its value changes; updating `useRef().current` does not. Use state for displayed values and refs for DOM access, timer IDs and other mutable information that does not determine UI.

**Optional coding illustration:**
```jsx
const inputRef = useRef(null);
<input ref={inputRef} />
<button onClick={() => inputRef.current?.focus()}>Focus</button>
```

<a id="qa-04-003"></a>
### 4.3. How is useTransition different from Suspense?

**Interview Answer:**

`useTransition` marks updates as non-urgent and exposes pending status. `Suspense` defines fallback UI when a descendant suspends, for example while loading a lazy component or supported data resource. A transition can help preserve already revealed content while preparing a suspending view.

<a id="qa-04-004"></a>
### 4.4. How can you avoid unstable dependencies in useEffect?

**Interview Answer:**

Use primitive dependencies where practical, move object or function creation inside the Effect, and move truly constant values outside the component. Use `useMemo` or `useCallback` only when a stable reference is necessary. Do not omit reactive dependencies just to stop repeated execution.

<a id="qa-04-005"></a>
### 4.5. How does useEffect behave with a dependency array?

**Interview Answer:**

React compares each dependency using `Object.is`. No array means the Effect runs after every committed render; `[]` means initial setup on mount; `[a, b]` means setup on mount and after commits where a dependency changes. Cleanup runs before the next setup and on unmount. Strict Mode can add a development cycle.

**Follow-up question:** Why doesn't React deeply compare an Effect's dependency objects?

**Answer:** React uses `Object.is` for predictable identity checks. Deep comparison may be expensive and can conceal mutation problems.

<a id="qa-04-006"></a>
### 4.6. Can you combine **useReducer** with **useContext**?

**Interview Answer:**

Yes. `useReducer` defines state transitions, and Context exposes the state and dispatch function to descendants without prop drilling. For example, an authentication provider can share its user and dispatch. Separate state and dispatch contexts or use a selector-based store if broad updates become expensive.

<a id="qa-04-007"></a>
### 4.7. Can you have multiple useEffect hooks in a single component?

**Interview Answer:**

Yes. We can use multiple Effects in one component, with each responsible for a separate external synchronization task such as subscriptions, timers or fetching. This makes dependency arrays and cleanup easier to maintain. Avoid dividing one synchronization process into unrelated pieces that depend on execution order.

<a id="qa-04-008"></a>
### 4.8. How are useEffect, useLayoutEffect, and useInsertionEffect different?

**Interview Answer:**

`useEffect` is the default for external synchronization and generally runs after paint. `useLayoutEffect` runs after DOM changes and before paint, for layout measurement or preventing flicker. `useInsertionEffect` is intended mainly for CSS-in-JS libraries injecting styles before layout Effects; it is not a general-purpose Effect.

<a id="qa-04-009"></a>
### 4.9. Can you explain useEffect, including its cleanup and dependency array?

**Interview Answer:**

`useEffect` synchronizes React with external systems. Its dependency array determines when it resynchronizes: omitted means every commit, empty means mount, and specified values mean mount plus changes. Return a cleanup function to release old subscriptions, timers or requests before reruns and on unmount. Strict Mode tests cleanup in development.

**Optional coding illustration:**
```jsx
useEffect(() => {
  const onResize = () => console.log(window.innerWidth);
  window.addEventListener('resize', onResize);
  return () => window.removeEventListener('resize', onResize);
}, []);
```

**Follow-up question:** Should you use an Effect to submit an order after the user clicks Buy?

**Answer:** Usually no. The order submission is caused by a user event, so start it in that handler or Action. Effects are for synchronization.

<a id="qa-04-010"></a>
### 4.10. When does the cleanup function returned by useEffect run?

**Interview Answer:**

Cleanup runs before React reruns an Effect with changed dependencies and when the component unmounts. Development Strict Mode can run an extra setup/cleanup cycle. Use cleanup to unsubscribe, remove listeners, clear timers or abort obsolete requests.

<a id="qa-04-011"></a>
### 4.11. How can Context and custom Hooks work together for feature flags?

**Interview Answer:**

Create a feature flag provider and expose its values through Context. A custom hook such as `useFeatureFlag(key)` hides the lookup logic and gives components a consistent interface. Define safe defaults during loading and enforce security-sensitive permissions on the server, not with client flags.

<a id="qa-04-012"></a>
### 4.12. How would you manage event listeners with useEffect?

**Interview Answer:**

Register the event listener inside an Effect and return cleanup that removes the same listener from the same target with matching capture options. Include values that affect the listener in the dependency array. This prevents duplicate subscriptions and stale handlers when props change.

**Follow-up question:** How can you avoid a stale state value in a window event listener?

**Answer:** Include relevant reactive dependencies or use a suitable Effect Event for non-reactive logic. For state increments, a functional updater can remove the need to capture state.

<a id="qa-04-013"></a>
### 4.13. Can you explain fix a `useEffect` that has missing dependencies (the ESLint exhaustive-deps warning)?

**Interview Answer:**

Include every reactive value that the Effect reads. If doing so causes unnecessary runs, restructure the Effect: move object creation inside it, use a functional updater, or move event-driven logic to an event handler. Avoid disabling `exhaustive-deps` simply to silence a stale closure warning.

<a id="qa-04-014"></a>
### 4.14. How do reactive dependencies in the useEffect dependency array affect its execution behavior?

**Interview Answer:**

The dependency array describes which reactive values an Effect reads. React compares dependencies with `Object.is` after commits and runs cleanup/setup when a value changes. No array runs after every commit; an empty array normally runs on mount. A new object reference can trigger an Effect even if its contents are unchanged.

<a id="qa-04-015"></a>
### 4.15. How do you fetch data with `useEffect`? What are the pitfalls?

**Interview Answer:**

Start the request in an inner async function inside `useEffect`; track loading, success and error, and abort or ignore obsolete requests in cleanup. Include reactive inputs such as an ID. Manual fetching can cause waterfalls, race conditions and duplicated caching logic, so prefer a framework loader or query library for complex server state.

**Follow-up question:** How do you prevent a slower old response from overwriting a newer response?

**Answer:** Cancel obsolete requests or use an identity/ignore guard in cleanup, so only the currently relevant request can update the state.

<a id="qa-04-016"></a>
### 4.16. How does `useOptimistic` (React 19) differ from manually managing optimistic state with `useState`?

**Interview Answer:**

`useOptimistic` derives a temporary optimistic value from authoritative state while an Action is pending. When the Action settles, React returns to the authoritative state, which should reflect success or failure. With `useState`, we manually maintain optimistic values, rollback and synchronization. The server remains the source of truth.

**Follow-up question:** What happens if an optimistic action fails?

**Answer:** Handle the failure and ensure authoritative state remains correct. The optimistic overlay should disappear or reconcile; display an appropriate error or retry option.

<a id="qa-04-017"></a>
### 4.17. How does `useRef` differ from a regular variable?

**Interview Answer:**

A local variable in a function component is recreated on each render. `useRef` returns the same ref object across renders and lets us update its `.current` without scheduling rendering. Use a ref for persistent mutable values, not temporary calculations or values that should update the UI.

<a id="qa-04-018"></a>
### 4.18. How does useLayoutEffect work during server-side rendering (SSR)?

**Interview Answer:**

`useLayoutEffect` does not run during server rendering because the server has no browser layout. Measure DOM nodes on the client; use a passive Effect if the result need not be available before paint, or render an appropriate fallback until hydration when layout-dependent output is necessary.

**Follow-up question:** Can a Client Component render on the server before its layout Effect runs?

**Answer:** Yes, in SSR frameworks. Client Components can be pre-rendered into HTML, but layout Effects run only in the browser after commit.

<a id="qa-04-019"></a>
### 4.19. When would you use useReducer instead of useState?

**Interview Answer:**

Use `useState` for simple independent values. Use `useReducer` when related state transitions are complex or many actions affect the same state, such as a multi-step form or shopping cart. Reducers centralize and test update logic; they do not automatically improve rendering performance.

**Optional coding illustration:**
```jsx
const [state, dispatch] = useReducer(reducer, { step: 1 });
dispatch({ type: 'next' });
```

Call `dispatch` from an event handler or another appropriate update path, not unconditionally during render. The snippet illustrates the dispatch API.

<a id="qa-04-020"></a>
### 4.20. What can cause an infinite loop in useEffect?

**Interview Answer:**

An infinite Effect loop occurs when the Effect schedules an update that changes one of its dependencies, triggering another execution repeatedly. Check whether the Effect is necessary, remove redundant derived state, stabilize genuinely unstable dependencies, and use functional updates where appropriate.

<a id="qa-04-021"></a>
### 4.21. Does useImperativeHandle require forwardRef in React 19?

**Interview Answer:**

No. React 19 function components can receive `ref` as a prop and pass it directly to `useImperativeHandle`. React 18 and earlier generally require `forwardRef` to receive the parent's ref. Expose only the imperative methods that callers genuinely need.

<a id="qa-04-022"></a>
### 4.22. In what order do multiple useEffect Hooks execute?

**Interview Answer:**

Effects within a component are set up in their declaration order after the relevant commit. Each Effect has its own dependency tracking and cleanup. Do not rely on cross-component Effect ordering as a coordination mechanism; express dependencies through state or a shared synchronization abstraction.

**Follow-up question:** Should one Effect rely on another Effect running first to initialize its resource?

**Answer:** Avoid implicit order dependencies. Combine tightly coupled setup into one synchronization unit or expose an explicit ready state.

<a id="qa-04-023"></a>
### 4.23. What happens when you omit the useEffect dependency array?

**Interview Answer:**

Omitting the dependency array runs the Effect after every committed render. If it returns cleanup, React runs the previous cleanup before the next setup. This is appropriate only when synchronization needs to occur after every commit; setting state unconditionally can create a loop.

<a id="qa-04-024"></a>
### 4.24. How do you manage useEffect dependencies correctly?

**Interview Answer:**

List all reactive props, state and functions used by the Effect, and let the Hooks linter check them. Move constants outside the component or temporary objects inside the Effect where possible. Use functional updates or memoization when justified, rather than hiding dependencies.

<a id="qa-04-025"></a>
### 4.25. Can you explain react.useMemo() memoizing a JSX element to skip a child's re-render?

**Interview Answer:**

JSX produces a React element object. Memoizing that object with `useMemo` can let React reuse it across parent renders when dependencies stay unchanged. Usually `React.memo` or React Compiler is clearer. The child's own state or consumed Context can still trigger updates.

<a id="qa-04-026"></a>
### 4.26. When does the setup function inside useEffect run?

**Interview Answer:**

An Effect setup runs only after its component's render has committed, initially and whenever its dependencies require resynchronization. Cleanup of the previous setup runs first. Passive Effect timing relative to paint varies with scheduling and interactions; Strict Mode may add a development setup/cleanup cycle.

<a id="qa-04-027"></a>
### 4.27. What is a stale closure in useEffect, and how do you fix it?

**Interview Answer:**

A stale closure occurs when an Effect or callback captures props or state from an older render and continues using them. Include the correct dependencies, use functional state updates when calculating from previous state, or use Effect Events for appropriate non-reactive Effect logic.

**Follow-up question:** Why can an interval using `setCount(count + 1)` repeatedly set the same value?

**Answer:** The callback may close over the count from an earlier render. Use `setCount(c => c + 1)` when incrementing based on previous state.

<a id="qa-04-028"></a>
### 4.28. How do you handle subscriptions safely in useEffect?

**Interview Answer:**

Subscribe in an Effect and return cleanup that unsubscribes from the same resource. When the subscription's ID changes, React cleans up the old connection before opening the new one. For external stores that expose a current snapshot, use `useSyncExternalStore` to integrate consistently with React rendering.

<a id="qa-04-029"></a>
### 4.29. When does useEffect cleanup run before the next effect?

**Interview Answer:**

When dependencies change, React runs the cleanup associated with the previous committed Effect before executing the new setup. For example, switching chat rooms disconnects the old room before connecting to the new one. The cleanup also runs at unmount.

<a id="qa-04-030"></a>
### 4.30. Can you explain useEffect mount/unmount order when toggling between two sibling components?

**Interview Answer:**

Switching between different component types at the same position unmounts the old component and mounts the new one. The old component's effects are cleaned up; the new component starts with fresh state and effects. If the same type and key remain, React may preserve state rather than remount.

<a id="qa-04-031"></a>
### 4.31. When do useEffect and useLayoutEffect run relative to browser paint?

**Interview Answer:**

`useLayoutEffect` runs after React updates the DOM and before the browser repaints, so it can prevent visual flicker. `useEffect` generally runs after paint, although interaction-related effects may run sooner. Use the latter for subscriptions and other work that does not need to block paint.

<a id="qa-04-032"></a>
### 4.32. Why should you not make the useEffect callback itself async?

**Interview Answer:**

An Effect must return either a synchronous cleanup function or nothing. An `async` function always returns a Promise, which is not a valid cleanup. Define and call an async function inside the Effect, then return cleanup that cancels or ignores stale requests.

**Follow-up question:** Does making an inner async function stop requests when a component unmounts?

**Answer:** No. The async function still runs unless explicitly canceled or its results ignored. Return cleanup that handles obsolete work.

<a id="qa-04-033"></a>
### 4.33. What happens when useEffect has an empty dependency array?

**Interview Answer:**

An empty dependency array means no reactive dependency requires the Effect to rerun after initial setup for that mount. Cleanup runs on unmount. Strict Mode can deliberately run extra setup and cleanup in development, and a later remount runs setup again. Do not use `[]` when the Effect reads changing reactive values.

**Follow-up question:** Does an empty dependency array guarantee one request for the application's entire lifetime?

**Answer:** No. Component remounts, development checks and other lifecycle changes can run setup again. Use a cache or application-level coordination for deduplication.

<a id="qa-04-034"></a>
### 4.34. Can you explain useMemo recomputing when a dependency array value is a new array reference each render?

**Interview Answer:**

React compares dependencies using `Object.is`, not deep equality. If an array is recreated during every render, its reference changes and `useMemo` recomputes even when the contents are identical. Derive the array inside the calculation or stabilize it using the real inputs when useful.

<a id="qa-04-035"></a>
### 4.35. Can you explain useTransition marking a state update as non-urgent?

**Interview Answer:**

Wrap non-urgent state updates in `startTransition` from `useTransition`. React can interrupt and restart their rendering if urgent input arrives. Keep controlled input updates urgent and transition the expensive result view instead. `isPending` can show progress; it does not guarantee that a Suspense fallback appears.

<a id="qa-04-036"></a>
### 4.36. What are common `useEffect` mistakes?

**Interview Answer:**

Common mistakes include missing dependencies, unnecessary Effects for derived data, unconditional state updates, unstable object dependencies, missing cleanup, and race conditions in requests. Use Effects only for external synchronization and make setup/cleanup safe to repeat. Prefer event handlers for user-driven side effects.

<a id="qa-04-037"></a>
### 4.37. What are the differences between `useEffect` and the experimental `useEvent`/Effect Event pattern?

**Interview Answer:**

`useEffect` defines reactive synchronization with an external system. `useEffectEvent`, available in React 19.2, lets logic called from Effects read the latest props and state without making those values synchronization dependencies. It is not a general event-handler Hook or a way to hide legitimate dependencies.

**Version reference:** [React 19.2 release notes](https://react.dev/blog/2025/10/01/react-19-2) · [useEffectEvent](https://react.dev/reference/react/useEffectEvent)

**Follow-up question:** Can `useEffectEvent` be used to avoid reconnecting when a theme changes?

**Answer:** Yes, if theme only affects non-reactive work such as a notification fired by the connection. Keep the actual connection dependencies in the Effect.

<a id="qa-04-038"></a>
### 4.38. How do Effect Events compare with ordinary useEffect callbacks?

**Interview Answer:**

A normal Effect callback captures values from its render and resynchronizes when listed dependencies change. An Effect Event reads current values when called from an Effect, so non-reactive logic such as displaying a notification in the latest theme need not reconnect a subscription. User clicks still use ordinary event handlers.

<a id="qa-04-039"></a>
### 4.39. What are the use cases of useContext hook?

**Interview Answer:**

`useContext` reads shared data from the closest matching provider, avoiding prop drilling. Typical examples include theme, locale, authentication metadata and feature flags. Context is best for genuinely shared information; frequently changing data may benefit from split contexts or selective external-store subscriptions.

<a id="qa-04-040"></a>
### 4.40. What is the use of useEffect React Hooks?

**Interview Answer:**

`useEffect` synchronizes a component with systems outside React, such as subscriptions, network connections, browser APIs and third-party widgets. Dependencies determine when synchronization repeats, and cleanup releases previous resources. It should not be used just to calculate data that can be derived during render.

<a id="qa-04-041"></a>
### 4.41. What happens if you return a Promise from useEffect?

**Interview Answer:**

Returning a Promise from an Effect is invalid because React expects a cleanup function or nothing. React cannot treat that Promise as cleanup. Define the async work inside the Effect and handle errors and cancellation there, then return a synchronous cleanup function if needed.

<a id="qa-04-042"></a>
### 4.42. What is useContext? What are the steps to follow for useContext?

**Interview Answer:**

Create a Context using `createContext`, provide a value above the relevant descendants, and read it with `useContext(MyContext)` in a function component. Consumers read the nearest provider and update when its value changes. React 19 also supports rendering the context object itself as a provider.

**Follow-up question:** What does `useContext` return if a matching provider supplies `undefined`?

**Answer:** It returns `undefined`, not the context's default. The default applies only when a matching provider is absent.

<a id="qa-04-043"></a>
### 4.43. What is `useLayoutEffect` and how does it differ from `useEffect`?

**Interview Answer:**

`useLayoutEffect` synchronizes with the DOM after mutations but before paint. It is useful for measuring an element or placing a tooltip without visible movement. `useEffect` generally runs after paint and is preferred for subscriptions or requests. Layout Effects can block painting, so use them sparingly.

<a id="qa-04-044"></a>
### 4.44. What is `useReducer` vs `useState`?

**Interview Answer:**

`useState` manages values using a setter; `useReducer` manages transitions using a reducer and dispatched actions. Both preserve state and schedule renders. Use the reducer when several events affect related state and centralized update rules improve readability or testing.

<a id="qa-04-045"></a>
### 4.45. What is an infinite `useEffect` loop and how does it happen?

**Interview Answer:**

An infinite `useEffect` loop occurs when an Effect sets state, the resulting render changes an Effect dependency, and the Effect sets state again. Inspect the dependency causing the loop. Remove unnecessary synchronization, stabilize references where needed, and avoid mirroring derived values into state.

<a id="qa-04-046"></a>
### 4.46. What is Formik / React Hook Form used for?

**Interview Answer:**

Formik and React Hook Form simplify form state, validation, touched/error tracking and submission. Formik generally manages controlled field values; React Hook Form emphasizes registered, often uncontrolled inputs and targeted subscriptions. Choose based on validation requirements, UI integrations and performance rather than assuming one always wins.

<a id="qa-04-047"></a>
### 4.47. What is React Hook Form and why is it popular?

**Interview Answer:**

React Hook Form is a form management library that registers inputs, handles validation, errors and submission, and offers selective subscriptions. It often avoids re-rendering the whole form on each keystroke and integrates with schema validators. Use `Controller` for components that require controlled values.

<a id="qa-04-048"></a>
### 4.48. What is React Query (TanStack Query) / SWR, and why use them over manual `useEffect` fetching?

**Interview Answer:**

TanStack Query and SWR manage server state by caching data, deduplicating requests and handling loading, errors, revalidation and refetching. Manual `useEffect` fetching requires us to implement these behaviors ourselves. Query keys identify cached resources; mutations and invalidation keep data synchronized with the server.

**Follow-up question:** Should a query key contain a current page number or search filter?

**Answer:** Yes, when those values change the returned data. Different requests need different keys so the cache does not mix resources.

<a id="qa-04-049"></a>
### 4.49. What is React.memo? How is it different from useMemo and useCallback?

**Interview Answer:**

`React.memo` wraps a component to skip many parent-driven renders when props are unchanged. `useMemo` caches a calculated value, and `useCallback` caches a function reference. They optimize different things. State or consumed Context updates can still re-render a memoized component.

<a id="qa-04-050"></a>
### 4.50. What is React’s use() API and how does it differ from regular Hooks?

**Interview Answer:**

React's `use()` API reads a resource such as a Promise or Context during rendering. Unlike ordinary Hooks, it may be called inside conditions and loops, but must run in a component or Hook and cannot be wrapped in `try/catch` for suspension. Pending Promises suspend to the nearest Suspense boundary.

**Follow-up question:** Can you create `Promise.resolve(...)` during every client render and pass it to `use`?

**Answer:** Avoid uncached Promises created during render. Use a supported stable resource, often provided by a server component or a Suspense-compatible framework/library.

<a id="qa-04-051"></a>
### 4.51. What is the `useEffect` cleanup function?

**Interview Answer:**

An Effect cleanup is the function returned from `useEffect` setup. It reverses or releases whatever setup created, such as a subscription, timer or listener. React calls it before the next setup when dependencies change and when the component unmounts, including extra development checks where applicable.

<a id="qa-04-052"></a>
### 4.52. What is the difference between useMemo and useCallback?

**Interview Answer:**

`useMemo` caches the result of a calculation; `useCallback` caches the function reference itself. Both compare dependencies using `Object.is` and are performance optimizations. Use `useMemo` for expensive derived values or stable objects and `useCallback` for callbacks whose identity matters.

<a id="qa-04-053"></a>
### 4.53. What is the difference between useState and useRef hook?

**Interview Answer:**

`useState` stores data that participates in rendering; its setter can schedule a re-render. `useRef` stores a mutable value or DOM reference without notifying React when it changes. Both persist across renders, but only state is appropriate when changing the value must update visible UI.

<a id="qa-04-054"></a>
### 4.54. What problems does React Query solve vs raw `useEffect` fetching?

**Interview Answer:**

TanStack Query adds a server-state cache, deduplication, stale-data handling, retries, invalidation and background refetching. With raw Effects, we must manually implement these features and guard against request races. Use a query library for reusable API data, not for unrelated local UI state.

<a id="qa-04-055"></a>
### 4.55. How does React Context help you avoid prop drilling?

**Interview Answer:**

Context allows a provider to supply a value to descendants, and `useContext` reads it directly without passing props through every intermediate component. It is useful for theme, locale or shared authentication metadata. Prefer ordinary props when only nearby components need the information.

<a id="qa-04-056"></a>
### 4.56. What's a common pitfall when using useContext with objects?

**Interview Answer:**

Context compares the entire provider value by reference. Recreating an object each render or changing one property can notify all consumers even if they use a different property. Split independent contexts, memoize stable provider values where beneficial, or use a selector-based external store for frequent independent updates.

<a id="qa-04-057"></a>
### 4.57. When does a child's useEffect cleanup run vs the parent's cleanup?

**Interview Answer:**

If a child is removed, its Effect cleanup runs. The parent continues its own synchronization unless it also unmounts or its dependencies change. If both are removed, avoid relying on relative parent/child cleanup order as a public coordination contract; each Effect should manage its own resource safely.

<a id="qa-04-058"></a>
### 4.58. When is `useMemo`/`useCallback` actually worth it? Cost of overusing?

**Interview Answer:**

Memoization is valuable when a calculation is expensive or a stable reference prevents costly downstream rendering. It adds dependency comparison, memory and maintenance cost. Profile first, use stable inputs, and avoid memoizing trivial values or functions with no identity-sensitive consumer.

**Follow-up question:** Is memoizing `2 + 2` useful?

**Answer:** Generally no. The calculation is cheaper than the bookkeeping, and a primitive result already compares by value.

<a id="qa-04-059"></a>
### 4.59. When should you use Redux/Zustand instead of Context + `useState`?

**Interview Answer:**

Context with `useState` or `useReducer` is sufficient for modest shared state. Redux Toolkit or Zustand can help when many components need selective subscriptions, complex transitions, middleware or debugging. Use a query library for server state and keep purely local values close to their components.

<a id="qa-04-060"></a>
### 4.60. Why is storing derived values in `useState` (and syncing via `useEffect`) usually an anti-pattern?

**Interview Answer:**

If a value can be calculated from existing props or state, derive it during render rather than storing another copy and synchronizing it with an Effect. Redundant state can become stale and introduces extra renders. Use `useMemo` only when the calculation is expensive or stable identity matters.

<a id="qa-04-061"></a>
### 4.61. How do you cancel a fetch request when a React component unmounts?

**Interview Answer:**

Create an `AbortController` inside the Effect, pass its `signal` to `fetch`, and call `controller.abort()` in cleanup. Handle abort errors separately from real failures. If an API cannot be canceled, ignore obsolete results so old requests cannot overwrite newer state.

**Optional coding illustration:**
```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch('/api/users', { signal: controller.signal }).catch(err => {
    if (err.name !== 'AbortError') console.error(err);
  });
  return () => controller.abort();
}, []);
```

**Follow-up question:** Does aborting `fetch` guarantee the server cancels a mutation?

**Answer:** No. The client can stop waiting for the result, but the server may already have received or processed the operation. Use server-side idempotency for important mutations.

<a id="qa-04-062"></a>
### 4.62. What are Actions and form Actions in modern React?

**Interview Answer:**

React Actions are async-capable operations integrated with transitions and pending UI. A React 19 form can accept a function through `action`, receiving `FormData` on submission. `useActionState`, `useFormStatus` and `useOptimistic` help manage results, pending status and optimistic UI. Server Functions require a supporting framework.

<a id="qa-04-063"></a>
### 4.63. Can you explain calling a hook conditionally inside an if block?

**Interview Answer:**

Ordinary Hooks must be called at the top level so React can match Hook state to the same call order across renders. Calling one inside a conditional can change that order and cause errors. Move the condition inside the Hook's logic or extract a component. The special `use()` API is an exception.

<a id="qa-04-064"></a>
### 4.64. Can Hooks be used in class components?

**Interview Answer:**

No. Hooks are designed for function components and custom Hooks, not class component methods. Classes manage state, lifecycle and Context through their existing APIs. A function wrapper can read a Hook and pass its result to a class through props during gradual migration.

<a id="qa-04-065"></a>
### 4.65. Can React Hooks replace Redux?

**Interview Answer:**

Hooks can replace Redux for local state and modest shared state with Context and `useReducer`. Redux Toolkit still provides a centralized store, selective subscriptions, middleware and DevTools for more complex application state. Hooks and Redux are compatible; React Redux exposes Hooks for accessing the store.

<a id="qa-04-066"></a>
### 4.66. Can useRef be used to store previous values?

**Interview Answer:**

Yes. Store a previous committed value in `ref.current` inside an Effect after rendering. The ref persists without triggering a render. If the previous value affects visible output, prefer a state-based design instead of reading a mutable ref directly during render.

<a id="qa-04-067"></a>
### 4.67. Can useState take a function as an initial value?

**Interview Answer:**

Yes. Passing a function to `useState` treats it as a lazy initializer, so React calls it to obtain the initial state instead of recalculating the value every render. It should be pure; Strict Mode may call it twice in development. To store a function itself, return it from the initializer.

**Follow-up question:** What if the value you actually want to store is a function?

**Answer:** Wrap it in another function, for example `useState(() => handler)` or `setHandler(() => nextHandler)`, so React treats the inner function as the value.

<a id="qa-04-068"></a>
### 4.68. Can you describe the useMemo() Hook?

**Interview Answer:**

`useMemo` caches the result of a pure calculation between renders when its dependencies remain unchanged. Its syntax is `useMemo(() => calculate(value), [value])`. It can reduce expensive work or preserve object identity, but React may discard the cache; never rely on it for correctness.

<a id="qa-04-069"></a>
### 4.69. Can you dispatch multiple actions in a row with useReducer?

**Interview Answer:**

Yes. Each `dispatch(action)` queues a reducer update. React processes the queued actions in order using the state produced by the preceding update and can batch the resulting render. Reading the current render's state variable immediately after dispatch still returns the old snapshot.

**Follow-up question:** If a reducer dispatches increment then reset, which state wins?

**Answer:** React processes the actions in order. If reset returns the initial state, it determines the final value after the preceding increment.

<a id="qa-04-070"></a>
### 4.70. Can you explain how useState works internally?

**Interview Answer:**

`useState` associates a state value and update queue with a component's Hook position in React's internal tree. A setter schedules an update; React processes queued values or updater functions on a later render. State is a snapshot for that render, and equal values may let React skip work.

<a id="qa-04-071"></a>
### 4.71. When would you use a custom Hook instead of a higher-order component or render prop?

**Interview Answer:**

Prefer a custom Hook when sharing stateful logic between modern function components without adding wrapper nodes or render-prop nesting. HOCs remain useful for wrapping component types and legacy classes; render props remain useful when the caller should control rendering. Hooks share behavior, not a single state instance automatically.

<a id="qa-04-072"></a>
### 4.72. How do you clean up side effects in a React component?

**Interview Answer:**

Set up external resources inside an Effect and return cleanup to remove listeners, clear timers, unsubscribe, or abort requests. Cleanup runs before resynchronization and on unmount. Each setup should have a matching cleanup, making it safe under development Strict Mode and repeated mounting.

<a id="qa-04-073"></a>
### 4.73. How do React Hooks differ from class components?

**Interview Answer:**

Hooks let function components use state, Effects, Context and refs without class syntax. Classes use `this.state`, `setState` and lifecycle methods. Hooks group logic by concern and enable reusable custom Hooks, but Effects are not exact one-to-one replacements for class lifecycle methods.

<a id="qa-04-074"></a>
### 4.74. Do Hooks cover all the functionalities provided by the classes?

**Interview Answer:**

Hooks cover most class-component use cases, including state, Context, subscriptions and refs. Some class APIs, notably native Error Boundaries and `getSnapshotBeforeUpdate`, do not have exact built-in Hook equivalents. Use a class boundary or library when necessary; function components are preferred for new code.

<a id="qa-04-075"></a>
### 4.75. Do Hooks replace render props and higher order components?

**Interview Answer:**

Hooks replace many use cases for HOCs and render props by extracting reusable stateful logic into ordinary functions. They avoid additional wrapper layers. HOCs and render props remain valid for injecting component behavior or letting callers customize rendering, especially in older codebases and component libraries.

<a id="qa-04-076"></a>
### 4.76. Does React Hook work with static typing?

**Interview Answer:**

Yes. TypeScript and Flow can type Hook arguments, return values, state, refs and reducer actions. For example, `useState<User | null>(null)` explicitly defines a value that may initially be absent. Static typing catches mistakes before runtime but does not validate untrusted API data.

<a id="qa-04-077"></a>
### 4.77. What types of Hooks are available in React?

**Interview Answer:**

React provides state Hooks (`useState`, `useReducer`), Context (`useContext`), refs, Effects, performance Hooks (`useMemo`, `useCallback`, `useTransition`, `useDeferredValue`), and specialized Hooks such as `useId`, `useSyncExternalStore` and React 19 form/optimistic APIs. Custom Hooks combine built-in Hooks for reusable logic.

<a id="qa-04-078"></a>
### 4.78. How would you build a simple component using React Hooks?

**Interview Answer:**

Create a function component, call a Hook such as `useState(0)` at the top level, render the state in JSX and call its setter from an event handler. For example, a counter increments with `setCount(c => c + 1)`. React schedules an update and displays the new value.

<a id="qa-04-079"></a>
### 4.79. Can you explain React Hooks and why they were introduced?

**Interview Answer:**

Hooks are functions that let React function components use state, Effects, Context, refs and other features. Introduced in React 16.8, they reduce the need for class components and make stateful logic reusable through custom Hooks. Hooks must follow React's call-order rules.

<a id="qa-04-080"></a>
### 4.80. What are Custom Hooks?

**Interview Answer:**

A custom Hook is a function whose name starts with `use` and that calls built-in or other custom Hooks to package reusable stateful logic. For example, `useOnlineStatus` can manage a browser subscription. Each call has its own Hook state unless it explicitly reads a shared store or Context.

**Follow-up question:** Do two calls to `useCounter` automatically share a counter?

**Answer:** No. Each Hook call has its own state. Share through a common provider or store if the values need to be synchronized.

<a id="qa-04-081"></a>
### 4.81. How do you share state logic between components using custom hooks?

**Interview Answer:**

Extract the shared state and synchronization logic into a custom Hook, then call it from each component. The Hook can return values and handlers. Each call normally has independent state; if components must share the same data, the Hook should read a common provider or store.

<a id="qa-04-082"></a>
### 4.82. Can You Use Multiple Contexts in One Component?

**Interview Answer:**

Yes. Call `useContext` separately for each Context, such as `ThemeContext` and `AuthContext`, at the top level. The component reads the nearest provider for each and re-renders when a consumed value changes. Multiple focused contexts can be clearer than one large provider.

<a id="qa-04-083"></a>
### 4.83. Can you use useRef to persist values across renders?

**Interview Answer:**

Yes. `useRef` returns a stable object with a mutable `current` property that persists across renders of the same mounted component. Updating it does not trigger a re-render. This is useful for timer IDs, DOM elements or imperative library instances.

<a id="qa-04-084"></a>
### 4.84. How can you combine React Hooks to share stateful logic?

**Interview Answer:**

Combine built-in Hooks into a custom Hook that exposes a small API. For example, a subscription Hook can use `useState` for data, `useEffect` for setup and cleanup, and `useRef` for an imperative handle. Components reuse the logic without copying implementation details.

<a id="qa-04-085"></a>
### 4.85. Can you explain defining a child component inside a parent's render function?

**Interview Answer:**

Defining a child component inside its parent's function creates a new component type on each parent render. React may unmount the old child and mount a new one, resetting state and effects. Define the child at module scope and pass needed data through props instead.

**Follow-up question:** Why can a nested component definition cause an input to lose focus?

**Answer:** React sees a different component type on each parent render, so it can remount the input's subtree, replacing its DOM node and losing focus.

<a id="qa-04-086"></a>
### 4.86. Do I need to rewrite all my class components with hooks?

**Interview Answer:**

No. Class components remain supported and can coexist with function components. Use Hooks for new code and migrate existing classes when it improves maintainability or is necessary for a feature. There is no need to rewrite stable code solely because Hooks exist.

<a id="qa-04-087"></a>
### 4.87. Does useMemo prevent re-rendering of child components?

**Interview Answer:**

Not by itself. `useMemo` caches a calculation, not all child rendering. It can help a memoized child by preserving a prop reference, or cache a JSX element where appropriate. Use `React.memo` for component-level prop comparison; local state or Context may still trigger renders.

<a id="qa-04-088"></a>
### 4.88. Types of side effects in React component?

**Interview Answer:**

Side effects are operations outside pure rendering, such as requests, subscriptions, timers, logging, DOM interactions and storage access. User-triggered effects usually belong in event handlers; external synchronization belongs in Effects. Keep component render pure and clean up persistent resources.

<a id="qa-04-089"></a>
### 4.89. Can you explain how to create a simple React Hooks example program?

**Interview Answer:**

A simple example is a counter function component with `const [count, setCount] = useState(0)`. Display `count` and call `setCount(c => c + 1)` on button click. The updater calculates from previous state, and React re-renders to display the result.

<a id="qa-04-090"></a>
### 4.90. What are the Rules of Hooks, and why must you follow them?

**Interview Answer:**

Call ordinary Hooks only at the top level of a function component or custom Hook, never in conditional branches, loops or ordinary functions. This preserves Hook order and lets React associate state with the right call. The special `use()` API allows conditions and loops; lint rules help enforce the distinction.

<a id="qa-04-091"></a>
### 4.91. Can you explain force-updating a component after mutating a ref directly?

**Interview Answer:**

Mutating `ref.current` does not notify React. Forcing a render afterward may expose the new value, but it is a poor way to manage visible data because refs bypass React's state model. Use state for values that affect rendering; reserve refs for imperative or non-visual information.

<a id="qa-04-092"></a>
### 4.92. Can you explain functional update vs direct update?

**Interview Answer:**

A direct update such as `setCount(count + 1)` uses the current render's snapshot. A functional update such as `setCount(c => c + 1)` receives the pending state, so multiple queued updates compose correctly. Prefer the functional form when the next value depends on the previous one.

<a id="qa-04-093"></a>
### 4.93. How does React track Hooks internally?

**Interview Answer:**

React associates ordinary Hooks with their call order in a component's internal Fiber. Conceptually, each Hook has a position in a list storing state or other bookkeeping. Calling Hooks in different orders breaks this association. The precise internal representation is not a public contract.

<a id="qa-04-094"></a>
### 4.94. How do Hooks help manage component state?

**Interview Answer:**

Hooks let function components store and update state across renders. `useState` is useful for individual values, and `useReducer` centralizes related transitions in a reducer. Both schedule renders through React. Context and custom Hooks can expose stateful logic to other components when needed.

<a id="qa-04-095"></a>
### 4.95. How do you avoid unnecessary object/function recreation?

**Interview Answer:**

Avoid recreating objects and functions when their identity matters to memoized children, Effects or Context. Move constants outside the component, create temporary values inside the consuming Effect, or use `useMemo`/`useCallback` with correct dependencies. Ordinary recreation is often cheap; profile before optimizing.

**Follow-up question:** What does `useMemo` do if the dependencies are omitted?

**Answer:** Without a dependency array, the calculation is not usefully reused across renders. Supply the actual reactive inputs for caching.

<a id="qa-04-096"></a>
### 4.96. How do you avoid unnecessary re-renders caused by Context?

**Interview Answer:**

Split Context by responsibility and update frequency, colocate state, and keep provider values stable when their contents have not changed. Memoizing an object avoids unnecessary provider changes, but real changes still notify consumers. For frequent independent updates, consider a store with selective subscriptions.

<a id="qa-04-097"></a>
### 4.97. How do you create and consume Context?

**Interview Answer:**

Create a Context with `createContext(defaultValue)`, provide a value in an ancestor, then call `useContext` in descendants. Consumers read the closest matching provider. In React 19 the Context itself can be rendered as the provider; older versions use `.Provider`.

**Optional coding illustration:**
```jsx
const ThemeContext = createContext('light');
function Label() {
  const theme = useContext(ThemeContext);
  return <span>{theme}</span>;
}
```

<a id="qa-04-098"></a>
### 4.98. How do you integrate a non-React library (e.g., D3, Leaflet)?

**Interview Answer:**

Use a ref for the DOM container and initialize the external library in an Effect. Pass relevant configuration, update the instance when inputs change, and destroy or unsubscribe during cleanup. Keep React and the external library from independently mutating the same DOM subtree.

**Follow-up question:** How do you stop a chart library and React from fighting over DOM updates?

**Answer:** Give the library a dedicated ref-backed container, let it own that internal DOM, and synchronize it through an Effect with proper teardown.

<a id="qa-04-099"></a>
### 4.99. How do you manage focus after navigation in a SPA?

**Interview Answer:**

After SPA navigation, update the document title and move focus to an appropriate heading or main content when needed. Preserve keyboard accessibility, use semantic landmarks and restore focus for dialogs. Avoid moving focus on minor updates that should not interrupt the user.

<a id="qa-04-100"></a>
### 4.100. How do you pass parent data to the 5th child component?

**Interview Answer:**

For a deeply nested descendant, use Context when the value is genuinely shared, or composition to avoid intermediate prop forwarding. For a small, straightforward chain, passing props is still acceptable. A shared store is another option for complex application-wide state.

<a id="qa-04-101"></a>
### 4.101. How do you prevent an expensive component from blocking user input (e.g., a large table filtering as you type)?

**Interview Answer:**

Keep the input state urgent and defer expensive result rendering with `useDeferredValue` or `useTransition`. Memoize expensive calculations when useful, virtualize large lists and consider a Web Worker for heavy synchronous computations. Profile first; concurrent rendering does not make a long blocking calculation faster.

**Follow-up question:** Will `useTransition` speed up a single synchronous sorting operation that takes 500 ms?

**Answer:** No. That function blocks until it returns. Optimize the algorithm, move it to a worker or process data on the server; transitions mainly schedule React rendering work.

<a id="qa-04-102"></a>
### 4.102. How do you share logic between a Hook and an effect cleanup safely (avoiding duplicated subscribe/unsubscribe code)?

**Interview Answer:**

Encapsulate subscription setup in a custom Hook or a helper that returns its unsubscribe function. The Effect calls that helper and returns its cleanup. Capture the exact resource created by that setup rather than referring to a mutable global instance. This keeps setup and teardown paired.

<a id="qa-04-103"></a>
### 4.103. How do you use useRef to focus an input in React?

**Interview Answer:**

Create an input ref with `useRef(null)`, attach it using the input's `ref` prop, then call `inputRef.current?.focus()` from an event handler or an appropriate Effect. React assigns the DOM node during commit, so the ref may be null before mounting.

**Follow-up question:** Why can a DOM ref be `null` immediately after setting state to show the input?

**Answer:** The input may not yet be committed. Focus it in a suitable Effect or callback ref after it exists, rather than immediately assuming the DOM has changed.

<a id="qa-04-104"></a>
### 4.104. How does useLayoutEffect cause layout thrashing?

**Interview Answer:**

Layout thrashing occurs when code alternates DOM writes and layout reads, forcing the browser to recalculate layout repeatedly. `useLayoutEffect` also blocks paint, so expensive work increases visible delay. Batch DOM measurements before writes and use passive Effects for non-layout work.

<a id="qa-04-105"></a>
### 4.105. How does `useReducer` works? Explain with an example?

**Interview Answer:**

`useReducer(reducer, initialState)` returns state and a dispatch function. Dispatch sends an action to the reducer, which computes the next state without mutating the previous one. For example, a counter reducer handles `increment` and `reset`. It centralizes complex update rules and keeps them testable.

**Follow-up question:** Can `useReducer` perform an API call from the reducer?

**Answer:** No. Keep the reducer pure and trigger API calls from a handler or appropriate Effect, then dispatch result actions.

<a id="qa-04-106"></a>
### 4.106. How does the performance of using Hooks will differ in comparison with the classes?

**Interview Answer:**

Hooks are not inherently faster than classes. Performance depends on rendering work, state placement, subscriptions and memoization. Function components can use modern optimization tools and custom Hooks; classes can use `PureComponent` and `shouldComponentUpdate`. Measure the actual application instead of comparing syntax alone.

<a id="qa-04-107"></a>
### 4.107. How should you structure a large React application?

**Interview Answer:**

Organize a large React app around features or domains, with shared UI, routing, API clients, state management, utilities and tests separated where useful. Colocate feature-specific logic and tests, define clear module boundaries, and avoid global state for every local concern. Choose conventions the team can maintain.

<a id="qa-04-108"></a>
### 4.108. How can you avoid unnecessary re-renders in a React application?

**Interview Answer:**

Start with the Profiler to identify expensive updates. Colocate state, avoid redundant state and broad Context updates, use stable keys, and memoize components, calculations or callbacks when the measured benefit justifies it. Virtualize large lists and split code when rendering or loading costs demand it.

<a id="qa-04-109"></a>
### 4.109. How would you ensure hooks followed the rules in your project?

**Interview Answer:**

Enable `eslint-plugin-react-hooks` and its recommended rules in development and CI, including Rules of Hooks and exhaustive dependencies. Use code reviews and well-structured custom Hooks to catch improper dependencies and render-time side effects. Fix the underlying design rather than suppressing warnings indiscriminately.

<a id="qa-04-110"></a>
### 4.110. How would you optimize a slow React application?

**Interview Answer:**

Measure the slow interaction with React DevTools Profiler and browser performance tools. Distinguish network, JavaScript rendering, layout, paint and bundle costs. Apply targeted fixes such as caching, state colocation, virtualization or code splitting, then compare the same metrics to verify the improvement.

<a id="qa-04-111"></a>
### 4.111. Is dispatch from useReducer asynchronous and does it update state immediately?

**Interview Answer:**

`useReducer` dispatch schedules a state update rather than changing the state variable in the current render. React processes the queued action using the reducer and provides the next state on a later render. Dispatch does not return a Promise or the new state; multiple updates can be batched.

**Follow-up question:** Can you `await dispatch()` from React's `useReducer` to read the new state?

**Answer:** No. Its dispatch is not an async result API. The updated state is available in the next render.

<a id="qa-04-112"></a>
### 4.112. Is Hooks cover all use cases for classes?

**Interview Answer:**

Hooks cover most class capabilities but do not have exact built-in equivalents for native Error Boundaries and some specialized lifecycle methods such as `getSnapshotBeforeUpdate`. Classes remain supported. Use modern function components for most new UI and a boundary class or library where needed.

<a id="qa-04-113"></a>
### 4.113. Does a React state setter update the state variable immediately?

**Interview Answer:**

No. A setter schedules an update, but the current render's state variable is a snapshot and does not change immediately. The updated value becomes available on a subsequent render. Use a functional updater for calculations based on pending state rather than expecting synchronous assignment.

**Optional coding illustration:**
```jsx
setCount(prev => prev + 1); // queues an update
// count here still belongs to the current render snapshot
```

<a id="qa-04-114"></a>
### 4.114. What makes a custom Hook easy to maintain?

**Interview Answer:**

A maintainable custom Hook has a clear purpose, a small return API, accurate dependencies, predictable cleanup, and consistent call order. Keep UI rendering out of it when possible, name it after the behavior it provides, and test its observable behavior. Avoid extracting abstractions before a real reuse need exists.

<a id="qa-04-115"></a>
### 4.115. Map class lifecycle methods to hooks?

**Interview Answer:**

Class mounting and updating side effects often become an Effect with dependencies; `componentWillUnmount` maps to Effect cleanup. `useLayoutEffect` covers certain pre-paint DOM tasks. State initialization uses `useState` or `useReducer`. This is an analogy, not an exact mapping: Effects synchronize external systems rather than model lifecycle events.

| Class lifecycle | Common function-component approach |
|---|---|
| `componentDidMount` | Effect setup with appropriate dependencies |
| `componentDidUpdate` | Effect that reacts to changing dependencies |
| `componentWillUnmount` | Effect cleanup |
| `getDerivedStateFromProps` | Prefer calculating derived values during render |

I keep the dependency list accurate and remember that cleanup also runs before an effect is set up again.

<a id="qa-04-116"></a>
### 4.116. Why might you memoize a Context provider value?

**Interview Answer:**

Context compares provider values using `Object.is`. Creating a new object or function on each provider render may notify consumers unnecessarily. Memoize a provider object and relevant callbacks when their underlying values are stable. Actual value changes still notify subscribers; split contexts for finer granularity.

<a id="qa-04-117"></a>
### 4.117. What does React Compiler optimize automatically?

**Interview Answer:**

React Compiler analyzes compatible components and Hooks at build time and automatically memoizes values, functions and component work where safe. It reduces the need for manual memoization but does not fix impure code or network, layout and algorithmic bottlenecks. Follow the Rules of React and verify performance.

**Version reference:** [React Compiler introduction](https://react.dev/learn/react-compiler/introduction)

**Follow-up question:** Does React Compiler remove the need for React.memo in every existing project?

**Answer:** Not automatically. It must be enabled and compatible with the code being compiled. Inspect measured results and retain manual optimizations where still useful.

<a id="qa-04-118"></a>
### 4.118. How do you safely manage timers and intervals in React?

**Interview Answer:**

Create timers in an Effect when they synchronize with component state or an external process. Store timer IDs in a ref if needed and clear them in cleanup. Use functional state updates to avoid stale interval closures, and avoid starting timers during render.

**Follow-up question:** How do you avoid duplicate timers when Effect dependencies change?

**Answer:** Return a cleanup that clears the exact timer created by setup. React runs cleanup before the new timer is established.

<a id="qa-04-119"></a>
### 4.119. What is the React use() API, and when is it useful?

**Interview Answer:**

The `use()` API reads a Promise or Context during rendering. A pending Promise causes suspension, while a resolved Promise provides its value and a rejected Promise reaches an error boundary. Unlike ordinary Hooks, `use` can be called in conditions or loops within a component or Hook. Use stable, supported resources.

<a id="qa-04-120"></a>
### 4.120. Can you explain useCallback returning a stable function reference across re-renders?

**Interview Answer:**

`useCallback(fn, dependencies)` returns the same cached function reference across renders when dependencies remain equal. This is useful when passing callbacks to memoized children or identity-sensitive APIs. The function still closes over its render's values, so include all reactive dependencies.

**Optional coding illustration:**
```jsx
const onSelect = useCallback(id => setSelectedId(id), []);
```

**Follow-up question:** How can a functional updater reduce `useCallback` dependencies?

**Answer:** If the callback only reads state to calculate its next value, passing an updater lets React supply the pending state, so the captured state dependency is unnecessary.

<a id="qa-04-121"></a>
### 4.121. What happens when a useCallback dependency stays unchanged?

**Interview Answer:**

If all `useCallback` dependencies are equal by `Object.is`, React can return the previously cached function reference. If any changes, it returns the new function. This is a performance optimization; the function still needs correct dependencies and React may discard its cache in certain situations.

<a id="qa-04-122"></a>
### 4.122. Can you explain useDeferredValue keeping input responsive during an expensive re-render?

**Interview Answer:**

`useDeferredValue` lets a less urgent portion of the UI use an older value while React prepares a new render in the background. The input itself updates immediately. It is useful for expensive lists or charts; it is not a fixed delay or network debounce and works best with optimized child rendering.

**Follow-up question:** Does `useDeferredValue` debounce API requests?

**Answer:** No. It defers rendering of a value, not a guaranteed fixed-delay request policy. Use debouncing, cancellation or query caching separately when needed.

<a id="qa-04-123"></a>
### 4.123. What is referential equality, and why does it matter so much in React?

**Interview Answer:**

Referential equality means two variables point to the same object or function, rather than merely having equal contents. React uses `Object.is` in dependency comparisons, state bailouts and memoized prop comparisons. Immutable updates and stable references help React identify actual changes and avoid unnecessary work.

<a id="qa-04-124"></a>
### 4.124. When does useMemo recalculate a value?

**Interview Answer:**

`useMemo` calculates its value initially and recalculates when any dependency differs by `Object.is`. React can also discard cached values in some situations. Keep the calculation pure, list all reactive inputs, and use it as an optimization rather than permanent storage.

**Follow-up question:** Should a cache inside `useMemo` be used to store an important generated ID permanently?

**Answer:** No. Memoization may be discarded. Use appropriate state or stable application data for correctness, and `useId` for accessibility relationships.

<a id="qa-04-125"></a>
### 4.125. Can you explain useRef does not cause re-render?

**Interview Answer:**

A ref is a mutable object whose `.current` can change without scheduling a render. React does not track ref mutations as state updates. Use a ref for timer IDs, DOM references or other non-visual values; if the UI must reflect the change, use state instead.

<a id="qa-04-126"></a>
### 4.126. How would you track the previous value of a prop or state with useRef?

**Interview Answer:**

Store the latest committed prop or state value in a ref inside an Effect. This provides a persistent record for later event handlers or synchronization logic without adding a render. If a previous value is part of the UI, model it as state rather than depending on render-time ref reads.

<a id="qa-04-127"></a>
### 4.127. Can you explain useTransition keeps UI responsive?

**Interview Answer:**

`useTransition` marks updates as non-urgent so React can interrupt their rendering for higher-priority work such as typing. It returns `isPending` and `startTransition`. Keep the input update urgent and transition the expensive results. It improves responsiveness rather than reducing total computational work.

<a id="qa-04-128"></a>
### 4.128. What are Custom React Hooks, and How Can You Develop One?

**Interview Answer:**

Create a function beginning with `use` that calls other Hooks and exposes reusable behavior through returned values and callbacks. For example, `useWindowSize` can subscribe to resize events and clean them up. Each invocation owns independent state unless it explicitly reads shared data.

<a id="qa-04-129"></a>
### 4.129. What are the best practices for using React Hooks?

**Interview Answer:**

Follow the Rules of Hooks, declare accurate dependencies, keep rendering pure, clean up external resources, and derive values directly when possible. Use functional updates for previous-state calculations, place state near its consumers, and extract meaningful custom Hooks. Memoize only when there is a reason.

<a id="qa-04-130"></a>
### 4.130. What are Higher-Order Components (HOCs)?

**Interview Answer:**

A Higher-Order Component is a function that receives a component and returns an enhanced component. It can add reusable behavior such as authentication or logging without modifying the original. Define HOCs outside render to preserve identity; custom Hooks are often simpler for reusable logic in new function components.

<a id="qa-04-131"></a>
### 4.131. What are stateless components?

**Interview Answer:**

A stateless component does not own mutable React state and renders based on its inputs. It may still receive props and callbacks or read Context. A function component is not automatically stateless because Hooks allow it to manage state; stateless describes ownership, not syntax.

<a id="qa-04-132"></a>
### 4.132. What are the common usecases of useRef hook?

**Interview Answer:**

`useRef` is useful for accessing DOM nodes, focusing inputs, storing timer IDs, keeping an imperative library instance, or remembering values for later callbacks. The ref persists across renders, and changing `.current` does not trigger rendering. Do not use it for state that must update the UI.

<a id="qa-04-133"></a>
### 4.133. What are the rules needs to follow for hooks?

**Interview Answer:**

Call ordinary Hooks at the top level of function components or custom Hooks, in the same order each render. Do not call them in loops, conditions or regular JavaScript functions. The `use()` API has special rules allowing conditional or loop usage. Enforce the rules with the Hooks linter.

<a id="qa-04-134"></a>
### 4.134. What are the rules that must be followed while using React Hooks?

**Interview Answer:**

The two core Rules of Hooks are: call ordinary Hooks at the top level, and call them only from React function components or custom Hooks. This preserves React's association between Hook calls and their state. `use()` is a specific exception to the top-level restriction, not a general exception.

<a id="qa-04-135"></a>
### 4.135. What are the sources used for introducing hooks?

**Interview Answer:**

Hooks were introduced in React 16.8 to solve problems with sharing stateful logic, complex classes and lifecycle methods that mixed unrelated concerns. They let function components use React features and extract behavior into custom Hooks without changing the component hierarchy. Existing class components remain supported.

<a id="qa-04-136"></a>
### 4.136. What are the usecases of useLayoutEffect?

**Interview Answer:**

Use `useLayoutEffect` for DOM measurements, positioning tooltips, preserving scroll or correcting layout before the browser paints. It runs synchronously around commit and can delay paint. Use ordinary `useEffect` for network requests and subscriptions that do not need pre-paint synchronization.

<a id="qa-04-137"></a>
### 4.137. What do useActionState and useFormStatus do for React forms?

**Interview Answer:**

`useActionState` manages the result and pending state of an Action and provides an action dispatch function. `useFormStatus` from `react-dom` reads the submission status of a parent form, enabling a nested submit button to show pending UI. They reduce manual form bookkeeping in React 19.

**Follow-up question:** Why must a component calling `useFormStatus` be rendered inside a form?

**Answer:** It reads the status of a parent form. Calling it in the same component that creates the form does not subscribe to that form's status unless the Hook is used in a descendant.

<a id="qa-04-138"></a>
### 4.138. What happens if you call `useState` conditionally?

**Interview Answer:**

Calling `useState` conditionally changes the ordinary Hook call order if the condition differs between renders. React can then associate state with the wrong call or report a Hooks order error. Always call it at the top level and put the condition inside your logic or rendered output.

<a id="qa-04-139"></a>
### 4.139. What happens if you use useLayoutEffect for non-layout logic?

**Interview Answer:**

Using `useLayoutEffect` for non-layout work unnecessarily blocks browser paint and can make interactions feel slower. Use `useEffect` for ordinary external synchronization. Reserve layout Effects for DOM measurements or corrections that must happen before the user sees the next frame.

<a id="qa-04-140"></a>
### 4.140. What is `useActionState` (React 19)?

**Interview Answer:**

`useActionState(action, initialState)` is a React 19 Hook that returns the current Action result, a dispatch function and a pending flag. The Action receives previous state and its payload, such as `FormData`. It is useful for submission results, validation messages and async state transitions.

<a id="qa-04-141"></a>
### 4.141. What is `useCallback` and why is it used?

**Interview Answer:**

`useCallback` caches a function reference between renders until its dependencies change. We use it when callback identity matters, such as a memoized child or a stable subscription dependency. It does not stop the parent from rendering or guarantee that the function will never be recreated.

<a id="qa-04-142"></a>
### 4.142. What does useDebugValue do?

**Interview Answer:**

`useDebugValue` displays a custom Hook's useful state or status in React DevTools. It helps make shared Hooks easier to inspect, especially in libraries. An optional formatter can defer expensive formatting until the Hook is inspected. It does not affect the rendered UI.

<a id="qa-04-143"></a>
### 4.143. How do useDeferredValue and useTransition differ?

**Interview Answer:**

`useTransition` lets us mark the state update itself as non-urgent and exposes pending status. `useDeferredValue` lets a consumer use a deferred version of a value it already receives. Use a transition when controlling the setter; use deferred values when controlling the expensive downstream rendering.

**Follow-up question:** Can you use `useDeferredValue` if the value comes from a parent prop?

**Answer:** Yes. It is useful when you do not control the original setter but want to defer the consumer's expensive rendering.

<a id="qa-04-144"></a>
### 4.144. What is `useId`? Why was it added?

**Interview Answer:**

`useId` generates an ID suitable for accessibility relationships such as matching labels, inputs and descriptions. It is designed to work with server rendering and hydration when the trees match. It is not intended to generate list keys, database IDs or arbitrary cache keys.

<a id="qa-04-145"></a>
### 4.145. When would you use useImperativeHandle in React?

**Interview Answer:**

Use `useImperativeHandle` when a parent needs a controlled imperative API from a child, such as `focus()` or `reset()`. It customizes what the child's ref exposes instead of exposing its entire DOM node. React 19 accepts `ref` as a prop; earlier versions generally use `forwardRef`.

<a id="qa-04-146"></a>
### 4.146. What is `useReducer`? Why do you use useReducer?

**Interview Answer:**

`useReducer` manages state through actions and a pure reducer function. It returns the current state and a dispatch function. Use it when several related events change complex state, such as a wizard or cart. Centralized state transitions are easier to understand and test.

<a id="qa-04-147"></a>
### 4.147. What is `useRef`? What are its two main use cases?

**Interview Answer:**

`useRef` returns a persistent object with a mutable `.current` property. Its two main uses are referencing DOM nodes for imperative operations and retaining non-visual mutable values across renders. Updating it does not trigger a re-render, unlike state updates.

**Optional coding illustration:**
```jsx
const timerRef = useRef(null);
// Updating timerRef.current does not cause a re-render.
```

<a id="qa-04-148"></a>
### 4.148. What is useState() in React?

**Interview Answer:**

`useState` is a Hook for storing component state across renders. It returns the current state and a setter that schedules updates. State can hold primitive or object values; treat it as an immutable snapshot and use a functional updater when the next state depends on previous state.

<a id="qa-04-149"></a>
### 4.149. What is useSyncExternalStore, and when would you use it?

**Interview Answer:**

`useSyncExternalStore` subscribes a component to an external store and reads its current snapshot consistently with React rendering. It accepts `subscribe`, `getSnapshot`, and optionally `getServerSnapshot` for SSR. The snapshot should be stable while store data is unchanged. It is useful for integrating custom stores and browser subscriptions.

**Follow-up question:** Why must `getSnapshot` return a cached reference when an external store has not changed?

**Answer:** Returning a fresh object on every call can make React see continuous changes and cause unnecessary renders or an update loop.

<a id="qa-04-150"></a>
### 4.150. What is a "smart" vs "dumb" component?

**Interview Answer:**

A smart or container component handles data fetching, state and behavior, while a dumb or presentational component focuses on rendering UI from props. Separating these concerns can improve reuse and testing. Modern custom Hooks often hold the logic instead of a dedicated container component.

<a id="qa-04-151"></a>
### 4.151. What is a monorepo and how does it relate to React projects?

**Interview Answer:**

A monorepo stores multiple applications or packages in one repository, such as a React frontend and shared UI library. Workspace tools manage dependencies, shared configuration, builds and tests. It simplifies coordinated changes but requires clear package boundaries and CI caching or affected-project execution.

<a id="qa-04-152"></a>
### 4.152. What is a render prop? How does it compare to Hooks?

**Interview Answer:**

A render prop is a function passed as a prop and called by a component to determine what UI to render. It separates reusable behavior from presentation. Custom Hooks usually share logic with less wrapper nesting in modern function components, while render props remain useful for caller-controlled rendering.

<a id="qa-04-153"></a>
### 4.153. What is focus management and why does it matter?

**Interview Answer:**

Focus management ensures keyboard and assistive-technology users can navigate interactions predictably. Move focus into a modal when it opens, contain it when appropriate, and restore it when closed. Manage focus after route changes and use semantic controls rather than relying on mouse interactions alone.

<a id="qa-04-154"></a>
### 4.154. What is lazy initialization in `useState`?

**Interview Answer:**

Lazy initialization means passing a pure initializer function to `useState`, such as `useState(() => expensiveCalculation())`. React calls it when creating state rather than evaluating it on every render. Strict Mode may call it twice in development to detect impurities.

<a id="qa-04-155"></a>
### 4.155. What is the purpose of eslint plugin for hooks?

**Interview Answer:**

`eslint-plugin-react-hooks` detects violations of the Rules of Hooks and missing reactive dependencies, helping prevent Hook order errors and stale closures. Modern recommended rules also help catch patterns incompatible with React Compiler. Run it in development and CI, and address warnings at the design level.

<a id="qa-04-156"></a>
### 4.156. What is the `React-error-boundary` library?

**Interview Answer:**

`react-error-boundary` provides a reusable Error Boundary component and helpers for fallback UI, reset behavior and reporting errors. It wraps React's class-based boundary mechanism. We can use it in function-based applications without writing our own boundary class, while still handling ordinary async and event errors appropriately.

<a id="qa-04-157"></a>
### 4.157. What is the `useTransition` hook for performance?

**Interview Answer:**

`useTransition` marks non-urgent state updates so React can keep urgent interactions responsive while rendering complex views. It returns a pending flag and `startTransition`. Use it for expensive navigation or filtering views, not to control the text input value itself or replace network cancellation.

<a id="qa-04-158"></a>
### 4.158. What is the container/presenter pattern and is it still relevant?

**Interview Answer:**

The container/presenter pattern separates data and behavior from UI presentation. A container obtains data and passes props to a reusable presenter. It remains useful for clear boundaries and testing, although custom Hooks now often replace separate container components for shared logic.

<a id="qa-04-159"></a>
### 4.159. What is the difference between `startTransition` and `useTransition`?

**Interview Answer:**

`startTransition` is a standalone function for marking updates as non-urgent, including from code without access to a Hook. `useTransition` provides a component-scoped `startTransition` plus an `isPending` flag. Choose the Hook when the UI needs pending feedback.

**Follow-up question:** How do you show progress when using standalone `startTransition`?

**Answer:** It does not return an `isPending` flag. Use `useTransition` in a component when pending UI is needed, or track an appropriate operation status separately.

<a id="qa-04-160"></a>
### 4.160. What is the difference between a development build and a production build of a React app?

**Interview Answer:**

Development builds include extra warnings, debugging tools and Strict Mode checks. Production builds remove most development checks and are optimized/minified for delivery. Measure realistic performance using production or appropriate profiling builds; development double invocations are not evidence of production behavior.

<a id="qa-04-161"></a>
### 4.161. What is the difference between optimistic and pessimistic updates?

**Interview Answer:**

Optimistic updates show the expected successful result before the server confirms it, then reconcile or roll back if the request fails. Pessimistic updates wait for confirmation before displaying the final result. Optimism improves perceived speed but needs error recovery; pessimism is safer for uncertain or high-impact operations.

**Follow-up question:** Would you use optimistic UI for an irreversible payment?

**Answer:** Usually avoid assuming success for a high-impact operation. Show a pending state until the authoritative confirmation arrives, and support safe retries.

<a id="qa-04-162"></a>
### 4.162. What is the order of hook execution in a component?

**Interview Answer:**

Ordinary Hooks execute in their declaration order during each component render. React tracks their associated state by that order. Effects run later in the commit-related effect phases, not when their Hook calls are evaluated. Keep Hook calls unconditional and independent of incidental ordering across components.

<a id="qa-04-163"></a>
### 4.163. What is the risk of using `key` to force-remount a component during a transition?

**Interview Answer:**

Changing a key tells React that the component has a new identity. During a transition this can discard state, restart Effects and show different Suspense behavior because the old subtree is replaced. Use a changed key only for an intentional reset; do not use random keys to force updates.

<a id="qa-04-164"></a>
### 4.164. What is the stable release for hooks support?

**Interview Answer:**

Hooks first became stable in **React 16.8**. That release introduced APIs such as `useState`, `useEffect` and `useContext` for function components. Later React releases added more Hooks and APIs; use the installed version's documentation for availability.

<a id="qa-04-165"></a>
### 4.165. What is the testing pyramid for a React app?

**Interview Answer:**

A testing pyramid typically has many fast unit tests, a substantial set of integration/component tests, and fewer end-to-end tests for critical flows. In React, favor user-visible behavior and realistic integration tests. Balance confidence, execution time and maintenance rather than applying a fixed ratio.

<a id="qa-04-166"></a>
### 4.166. What is the use() hook in React 19?

**Interview Answer:**

React 19's `use()` API reads resources such as Promises or Context during rendering. Pending Promises suspend to a Suspense boundary; errors reach an error boundary. It can be called in loops or conditions unlike most Hooks, but must be used in a component or custom Hook and with supported resources.

<a id="qa-04-167"></a>
### 4.167. What is the useId hook and when should you use it?

**Interview Answer:**

`useId` generates a stable ID for a component's accessibility relationships, such as `htmlFor`, `aria-describedby` or `aria-labelledby`. It supports hydration when server/client trees match. Use data IDs for list keys instead of `useId`.

<a id="qa-04-168"></a>
### 4.168. What is useInsertionEffect and who should use it?

**Interview Answer:**

`useInsertionEffect` is a specialized Hook designed for CSS-in-JS library authors to inject styles before layout Effects read layout. It is not suitable for fetching data or general DOM work; refs may not be attached and state updates are not allowed inside it. Most applications use `useEffect` or `useLayoutEffect` instead.

**Follow-up question:** Can `useInsertionEffect` read a DOM ref to measure layout?

**Answer:** It is not designed for that; refs may not be attached at that point. Use `useLayoutEffect` for layout measurement.

<a id="qa-04-169"></a>
### 4.169. What are the two important Rules of Hooks?

**Interview Answer:**

Ordinary Hooks must be called at the top level, and only inside React function components or custom Hooks. This lets React preserve Hook state by call order. The special `use` API permits conditional and loop calls, while still requiring a React component or Hook context.

<a id="qa-04-170"></a>
### 4.170. What types of values can `useState` hold?

**Interview Answer:**

`useState` can hold strings, numbers, booleans, arrays, objects, null, undefined and functions. Treat objects and arrays immutably. Because a function argument is treated as an initializer or updater, wrap it in another function when you intend to store the function itself.

**Follow-up question:** What is the risk of storing a non-serializable object in local React state?

**Answer:** Local React state can hold such objects, but mutable instances need careful immutable/state semantics and may be unsuitable for persistence or Redux DevTools serialization.

<a id="qa-04-171"></a>
### 4.171. When should you avoid using React’s useId?

**Interview Answer:**

Avoid `useId` for list keys, persistent identifiers, database IDs or values that must be stable independently of a component instance. It is designed for accessibility IDs that work across rendering and hydration. List keys should come from the data's stable identity.

<a id="qa-04-172"></a>
### 4.172. When should you still apply manual performance optimizations in React?

**Interview Answer:**

Manual optimization remains useful for bottlenecks not solved by automatic memoization, such as huge lists, expensive algorithms, broad subscriptions, data waterfalls and bundle size. Profile the actual application, then use virtualization, better state boundaries, caching or manual memoization where measurements justify them.

<a id="qa-04-173"></a>
### 4.173. Why do React Hooks make use of refs?

**Interview Answer:**

Refs give React components stable mutable storage that survives renders without scheduling updates. Hooks such as `useRef` support DOM access and retaining imperative handles or timer IDs. This avoids storing non-visual mutable information in state; refs should not be used to bypass React's declarative UI model.

<a id="qa-04-174"></a>
### 4.174. Why do we use array destructuring (square brackets notation) in `useState`?

**Interview Answer:**

`useState` returns a two-item array: the current state and its setter. Array destructuring lets us assign meaningful local names, such as `const [count, setCount] = useState(0)`. Unlike object destructuring, the names are chosen by the caller; their order identifies the two values.

<a id="qa-04-175"></a>
### 4.175. Why React tab is not showing up in DevTools?

**Interview Answer:**

Check that React DevTools is installed and enabled, the page actually uses a supported React renderer, and extension permissions allow access. Reload the page or DevTools, and inspect the correct frame or target. React Native uses separate tooling; browser restrictions or unsupported environments can prevent the tab from appearing.

<a id="qa-04-176"></a>
### 4.176. Why use functional updates with `useState`?

**Interview Answer:**

Use a functional updater when the next state depends on previous state, for example `setCount(c => c + 1)`. It receives the pending value when React processes queued updates, avoiding stale snapshot problems during batching. A direct setter is fine when replacing state with an independent value.

<a id="qa-04-177"></a>
### 4.177. When to use a Class Component over a Function Component?

**Interview Answer:**

Use function components and Hooks for most new React code. Choose a class when maintaining existing class-based code or implementing a native Error Boundary or specialized class-only lifecycle API. Do not choose classes solely for performance; both approaches can be efficient depending on the implementation.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-05"></a>
## 5. Performance Optimization

*69 questions — [Back to contents](#contents)*

<a id="qa-05-001"></a>
### 5.1. Can you explain a React component re-renders again and again but you never called setState. Why?

**Interview Answer:**

A component can re-render when its parent renders, its consumed Context changes, an external-store subscription updates, or another Hook schedules state. Strict Mode can also add development renders. Use the Profiler to identify the trigger rather than assuming every re-render came from an explicit `setState` call.

<a id="qa-05-002"></a>
### 5.2. When is component memoization worth using?

**Interview Answer:**

Component memoization is useful when a component renders often with unchanged props and its render work is expensive. `React.memo` can skip many of those renders. If props change every time or the component is cheap, comparison costs may outweigh the benefit. Measure before and after.

<a id="qa-05-003"></a>
### 5.3. Can you explain techniques for dynamic code splitting and lazy loading in multi-route SPAs?

**Interview Answer:**

Split code at route boundaries using dynamic `import()` and `React.lazy` with Suspense, or the router's lazy-route APIs. Load large features only when needed and prefetch likely next routes when justified. Use meaningful loading and error states and inspect the production bundle for duplicate or oversized chunks.

<a id="qa-05-004"></a>
### 5.4. Given a slow React tree, how do you identify and fix the performance bottleneck?

**Interview Answer:**

Reproduce the slow interaction and profile it with React DevTools and browser performance tools. Identify expensive components, repeated commits, network delays or layout work. Apply a targeted fix such as state colocation, memoization or virtualization, then measure the same interaction again to confirm improvement.

**Follow-up question:** Why might a component with many renders be less important than one slow render?

**Answer:** Render count does not capture cost. A cheap component rendering often may be harmless, while one long render can block interaction. Compare duration and user-visible impact.

<a id="qa-05-005"></a>
### 5.5. How do you reduce the performance cost of a component that re-renders on every scroll event?

**Interview Answer:**

Avoid setting state on every scroll event if the UI does not need each value. Use CSS or IntersectionObserver where possible, throttle visual updates with `requestAnimationFrame`, and keep non-visual measurements in refs. Use passive listeners when appropriate and clean them up on unmount.

<a id="qa-05-006"></a>
### 5.6. How does `React.memo` prevent re-renders? Limitations?

**Interview Answer:**

`React.memo` compares each prop with its previous value using `Object.is` by default. When props are equal, React may skip parent-driven rendering. Own state changes or consumed Context changes still trigger updates. Unstable object/function props defeat the comparison, and memoization is not a correctness guarantee.

<a id="qa-05-007"></a>
### 5.7. How does React Context work? When can it hurt performance?

**Interview Answer:**

Context provides data to descendants through a provider. Consumers update when the provider value changes, even if they read only one part of that value. Broad contexts with frequently changing objects can be expensive. Split contexts, stabilize values and use selective store subscriptions when appropriate.

<a id="qa-05-008"></a>
### 5.8. How would you optimize a React application rendering 100k+ items in a list? (virtualization, windowing, pagination)?

**Interview Answer:**

Use server-side pagination or incremental loading to avoid transferring all 100,000 items unnecessarily, and **virtualization** to render only visible rows plus overscan. Use stable IDs, efficient filtering and memoized rows where needed. Account for keyboard navigation, variable heights and scroll position.

**Follow-up question:** Can virtualization alone solve slow initial loading of 100,000 records?

**Answer:** No. It reduces DOM/rendering cost, not necessarily network transfer or memory. Use pagination or server-side filtering as appropriate.

<a id="qa-05-009"></a>
### 5.9. How does React apply queued state updates on the next render?

**Interview Answer:**

React queues state updates and processes them during a subsequent render. Replacement values replace the pending state, while updater functions receive the state produced by earlier queued updates. This is why multiple `setCount(c => c + 1)` calls compose correctly even when React batches them.

<a id="qa-05-010"></a>
### 5.10. How does React.memo behave when a child receives an object prop?

**Interview Answer:**

An object prop is compared by reference, not deep contents. Creating `{...}` in a parent render produces a new object and can cause a memoized child to render even if its fields are unchanged. Pass primitive values or stabilize the object with `useMemo` when measurement supports it.

**Follow-up question:** Should a custom memo comparator ignore callback props?

**Answer:** Usually no. Callbacks may close over updated state. Ignoring them can preserve stale behavior even when displayed props look equal.

<a id="qa-05-011"></a>
### 5.11. What happens when you call a state updater function in React?

**Interview Answer:**

Calling a state setter queues an update. If given an updater function, React passes the pending state to it when calculating the next value. React may batch multiple updates and may skip rendering if the new state is equal by `Object.is`. The current render's state snapshot does not change immediately.

<a id="qa-05-012"></a>
### 5.12. What are React Suspense and React.lazy? How do they enable code splitting?

**Interview Answer:**

`React.lazy` loads a component through dynamic import when it is needed, while `Suspense` displays fallback UI during loading. Together they enable component or route-level code splitting. A rejected module load should be handled by an Error Boundary, not by the Suspense loading fallback alone.

<a id="qa-05-013"></a>
### 5.13. When would you use `React.memo`?

**Interview Answer:**

Use `React.memo` for a component that receives stable props, renders frequently due to parent updates and has measurable rendering cost. Avoid applying it everywhere. Memoized components still update when their own state or consumed Context changes.

<a id="qa-05-014"></a>
### 5.14. What is `shouldComponentUpdate`? How does it relate to `React.memo`?

**Interview Answer:**

`shouldComponentUpdate` is a class lifecycle method that can return false to skip an update. `React.memo` provides a similar props-based optimization for function components. Unlike a class's custom method, memo does not compare the child's state. Both should be used for optimization rather than correctness.

<a id="qa-05-015"></a>
### 5.15. What is code splitting and how does React.lazy work internally?

**Interview Answer:**

Code splitting divides an application bundle into chunks loaded when needed. `React.lazy(() => import('./Page'))` caches the module-loading Promise and its resolved component; a bundler creates the separate chunk. Pending loading suspends rendering, so use a Suspense boundary, and handle loading failures with an Error Boundary.

<a id="qa-05-016"></a>
### 5.16. What is code splitting? How with `React.lazy`/`Suspense`?

**Interview Answer:**

Code splitting reduces initial JavaScript by deferring modules until needed. Define a lazy component at module scope using `React.lazy` and dynamic `import()`, then wrap it with `Suspense`. This is especially useful for routes and large optional features. Measure the cost of additional network requests.

**Optional coding illustration:**
```jsx
const Reports = lazy(() => import('./Reports'));
return <Suspense fallback={<p>Loading...</p>}><Reports /></Suspense>;
```

Define `Reports` at module scope; the `return` statement belongs inside the rendering component.

**Follow-up question:** Why should lazy component declarations be outside the parent function?

**Answer:** Declaring them inside creates a new component type repeatedly, risking remounts and loss of state. Declare the lazy component once at module scope.

<a id="qa-05-017"></a>
### 5.17. What is route based code splitting?

**Interview Answer:**

Route-based code splitting loads the JavaScript required for the current route instead of all pages at startup. Implement it with lazy route modules or `React.lazy` and dynamic imports. It reduces initial download and parse work; prefetch likely next routes to avoid unnecessary navigation delay.

**Follow-up question:** Can code splitting make navigation slower?

**Answer:** Yes, a route may need a new network request before it renders. Use appropriate chunk sizes, caching and selective prefetching to balance startup and navigation latency.

<a id="qa-05-018"></a>
### 5.18. What is the main performance pitfall of Context?

**Interview Answer:**

The main Context performance risk is broad invalidation: when a provider's value changes, all consumers of that Context may re-render, not just consumers reading the changed property. Split unrelated values, colocate frequently updated state, or use a store with selectors.

<a id="qa-05-019"></a>
### 5.19. What is the purpose of Suspense beyond lazy loading?

**Interview Answer:**

Suspense coordinates fallback UI for descendants that suspend, not just code splitting. It supports framework-integrated data fetching, React's `use()` with supported Promises and streaming SSR. Boundaries determine what can reveal independently. Suspense does not automatically detect requests started inside ordinary Effects.

<a id="qa-05-020"></a>
### 5.20. What is the React DevTools Profiler used for?

**Interview Answer:**

React DevTools Profiler records commits and shows component render durations and rendering reasons where available. Use it to identify expensive or unnecessary work during a specific interaction. Compare before/after recordings rather than assuming render count alone measures user-visible performance.

**Follow-up question:** What is the difference between React Profiler and browser Performance profiling?

**Answer:** React Profiler focuses on component rendering and commits. Browser traces include JavaScript tasks, network, layout, paint and other work that can affect the user.

<a id="qa-05-021"></a>
### 5.21. When does `React.memo` NOT help?

**Interview Answer:**

Memoization helps little when props change on every render, the component is cheap, or updates come from its own state or Context. A complex comparator can cost more than rendering. Fix state placement or unstable references and profile before adding `React.memo`.

<a id="qa-05-022"></a>
### 5.22. When is useCallback useful?

**Interview Answer:**

`useCallback` is useful when a stable function reference matters, such as callbacks passed to memoized children or an identity-sensitive subscription. It does not automatically speed up function execution. Correct dependencies and a measured downstream benefit are more important than memoizing every handler.

<a id="qa-05-023"></a>
### 5.23. Why does React re-render the whole component function on every update rather than patching just changed JSX?

**Interview Answer:**

React components declaratively calculate UI from props and state, so React can call the whole function to obtain a fresh element description. Reconciliation determines which host updates are needed, rather than executing only a changed JSX statement. Memoization and the compiler can skip some calculations or component work.

<a id="qa-05-024"></a>
### 5.24. What is the difference between virtualization and windowing? Trade-offs?

**Interview Answer:**

Windowing generally refers to rendering the visible portion of a large list; virtualization is the broader technique, and the terms are often used interchangeably. Both reduce DOM and rendering cost but add complexity around item sizes, keyboard navigation, focus, overscan and scroll restoration.

<a id="qa-05-025"></a>
### 5.25. What is the Profiler API?

**Interview Answer:**

The `<Profiler>` API measures rendering work within a React subtree and calls `onRender` with information such as phase, actual duration and base duration when it commits. It supports programmatic performance measurement. Use appropriate profiling builds for production-like metrics and avoid excessive instrumentation.

**Follow-up question:** What does `baseDuration` help estimate in the Profiler callback?

**Answer:** It estimates rendering cost for the subtree without memoization, based on recent component render durations. Compare it with actual duration as a diagnostic, not an exact benchmark.

<a id="qa-05-026"></a>
### 5.26. What are loadable components?

**Interview Answer:**

Loadable components are components whose code is loaded on demand. React provides `lazy` and Suspense; libraries such as `@loadable/component` can offer additional loading and SSR integration. Choose according to framework support and chunk loading requirements rather than adding a library automatically.

<a id="qa-05-027"></a>
### 5.27. Can you explain a user complains about slow UI after data load --- how would you optimize rendering and improve UX?

**Interview Answer:**

First identify whether the slowdown is data processing, rendering, layout or painting. Keep only necessary data in the UI, virtualize large lists, memoize measured expensive calculations, and defer non-urgent updates. Show loading or progressive results where helpful and verify improvements with real interaction measurements.

<a id="qa-05-028"></a>
### 5.28. What are React’s resource preloading APIs used for?

**Interview Answer:**

React DOM resource APIs such as `preload`, `preconnect`, `prefetchDNS`, `preinit` and their module variants provide browser loading hints or early resource initialization. Use them for critical assets and likely-needed modules. Unnecessary preloading competes for bandwidth, so measure and prioritize important resources.

**Follow-up question:** What is the risk of preloading every JavaScript chunk?

**Answer:** It can consume bandwidth and compete with critical content, defeating code splitting's startup benefits. Prioritize measured critical resources.

<a id="qa-05-029"></a>
### 5.29. Can a re-render happen without a commit?

**Interview Answer:**

Yes. React can render a component and determine that no DOM changes are needed, or abandon concurrent render work before committing. Render functions must stay pure because being called does not mean the result will appear on screen. Effects run only for committed work.

<a id="qa-05-030"></a>
### 5.30. Can you force a component to re-render without calling setState?

**Interview Answer:**

A component can render without its own state setter when its parent, consumed Context or an external-store subscription updates. Classes also expose `forceUpdate`, but it is rarely appropriate. Prefer modeling displayed values as state or using a proper subscription rather than forcing arbitrary renders.

<a id="qa-05-031"></a>
### 5.31. What is canary deployment, and why is it useful for React apps?

**Interview Answer:**

A canary deployment exposes a new frontend release to a small portion of traffic before a wider rollout. Monitor errors, performance and business metrics against the existing version. Expand gradually if healthy and roll back if thresholds fail. Keep frontend assets and API compatibility consistent across versions.

**Follow-up question:** How can a canary release be rolled back without rebuilding code?

**Answer:** Keep the old immutable release available and switch traffic back to it. Ensure cache behavior and backend compatibility support both versions.

<a id="qa-05-032"></a>
### 5.32. Can you explain context re-render behavior – what should you know?

**Interview Answer:**

A Context consumer is notified when its provider's value changes by `Object.is`. `React.memo` does not block updates from consumed Context. Use focused providers, stable values and colocated state; use selector-based stores when consumers need independent pieces of frequently changing data.

<a id="qa-05-033"></a>
### 5.33. Can you explain cSS Animation Jank: A CSS animation is janky on mobile – how to identify and fix?

**Interview Answer:**

Profile the animation on a representative mobile device using browser performance tools. Identify long JavaScript tasks, layout, paint or expensive layers. Prefer animating `transform` and `opacity` when appropriate, avoid repeated layout reads/writes, and respect reduced-motion preferences. Measure dropped frames after changes.

**Follow-up question:** Why are `width` and `height` animations often expensive?

**Answer:** They can cause layout recalculations and painting on each frame. Transform-based animations can often avoid layout work, depending on the element and browser.

<a id="qa-05-034"></a>
### 5.34. What does React Compiler do at build time?

**Interview Answer:**

React Compiler analyzes compatible React code at build time and automatically memoizes certain calculations, references and rendering work. This can reduce manual `memo`, `useMemo` and `useCallback` usage. It depends on valid React code and cannot fix network delays, costly DOM work or inefficient algorithms.

<a id="qa-05-035"></a>
### 5.35. How would you deploy a React application to staging and validate it?

**Interview Answer:**

Build with staging configuration, deploy immutable assets to a staging environment, and run smoke, integration and critical end-to-end tests. Check routes, API connectivity, console errors, performance and monitoring. Keep the exact tested artifact available for promotion, and have a rollback plan.

<a id="qa-05-036"></a>
### 5.36. Does the lazy function support named exports?

**Interview Answer:**

`React.lazy` expects its loader Promise to resolve to an object with a `default` component export. To use a named export, adapt it: `lazy(() => import('./module').then(m => ({ default: m.Widget })))`. Alternatively, re-export that component as the module's default.

<a id="qa-05-037"></a>
### 5.37. Does a child always re-render when its parent re-renders?

**Interview Answer:**

Normally a parent render causes React to consider rendering its children, even if their props are unchanged. React can skip work through memoization, stable element identity or compiler optimizations. A child's own state or Context can also update independently, so the answer is not always.

<a id="qa-05-038"></a>
### 5.38. Can you explain the concept of "controlled re‑render boundaries"?

**Interview Answer:**

A controlled re-render boundary is a deliberate architectural separation that limits the subtree affected by an update. Colocate state with its consumers, split providers and use memoized components or selective subscriptions where helpful. The goal is targeted rendering, not preventing all component updates.

<a id="qa-05-039"></a>
### 5.39. Can you explain follow-up: What if we set the SAME value?

**Interview Answer:**

When a `useState` setter receives a value equal to the current state by `Object.is`, React can skip rendering the component and children, although it may call the component before bailing out. Mutating an object and setting the same reference is therefore unsafe; return a new value for actual changes.

<a id="qa-05-040"></a>
### 5.40. How would you prevent re-renders in React?

**Interview Answer:**

We should prevent unnecessary work, not all re-renders. Colocate state, avoid duplicate state, use stable keys and reduce broad subscriptions. Apply memoization where profiling shows a benefit, and virtualize large lists. Necessary updates must still occur when displayed data changes.

<a id="qa-05-041"></a>
### 5.41. How would you re-render the view when the browser is resized?

**Interview Answer:**

For responsive layout, prefer CSS media or container queries rather than JavaScript state. When JavaScript needs dimensions, subscribe to `resize` or use `ResizeObserver`, update state only when relevant values change, and clean up the subscription. Throttle frequent updates if necessary.

**Follow-up question:** When is `ResizeObserver` preferable to a window resize listener?

**Answer:** When the relevant dimension is a particular element, which may change size without the viewport changing.

<a id="qa-05-042"></a>
### 5.42. How would you implement a robust frontend monitoring and logging system?

**Interview Answer:**

Capture frontend errors, rejected requests and key performance metrics with a monitoring tool; include release version and correlation IDs. Use Error Boundaries for render failures and structured logs for important events. Redact sensitive data, sample noisy events, define alerts and verify source-map handling.

<a id="qa-05-043"></a>
### 5.43. How would you improve Web Vitals (LCP, CLS, INP)?

**Interview Answer:**

Improve LCP by prioritizing the main content and image, reducing server response and render-blocking assets. Improve CLS by reserving space for images and dynamic content. Improve INP by reducing long tasks and expensive interaction rendering. Use real-user measurements and lab tools to locate bottlenecks.

**Follow-up question:** What is a common React cause of poor INP despite fast network requests?

**Answer:** Long main-thread work, such as expensive filtering or rendering after an interaction, can delay the next paint even when the API responds quickly.

<a id="qa-05-044"></a>
### 5.44. How would you optimize a React list with 100,000 items?

**Interview Answer:**

Render only visible items plus overscan with a virtualized list. Fetch data through pagination or incremental loading when possible, and use stable item IDs and efficient row components. For large filtering or sorting operations, consider server-side processing or workers. Preserve accessibility and scroll behavior.

<a id="qa-05-045"></a>
### 5.45. Is it good to use arrow functions in render methods?

**Interview Answer:**

Inline arrow functions in JSX are valid and usually inexpensive. Their new reference can prevent a memoized child from skipping a render. In classes, an arrow field or bound method can preserve `this`; in function components use `useCallback` only when stable identity is beneficial.

**Follow-up question:** Is passing a stable callback enough to guarantee a child never renders?

**Answer:** No. Other props, the child's state, Context, and React's scheduling can still trigger rendering.

<a id="qa-05-046"></a>
### 5.46. Name a few techniques to optimize React app performance?

**Interview Answer:**

Common techniques include route-level code splitting, caching server data, state colocation, selective subscriptions, virtualization, image optimization and measured memoization. Start with profiling to identify the main bottleneck. Optimize network, computation and browser rendering rather than focusing only on React render counts.

<a id="qa-05-047"></a>
### 5.47. How do you avoid a poor user experience while feature flags are loading?

**Interview Answer:**

Use safe default flag values while loading, or resolve essential flags before displaying a feature-dependent screen. Cache or bootstrap flags where appropriate, keep loading UI stable, and avoid flickering between variants. Treat authorization independently; client-side feature flags are not security controls.

<a id="qa-05-048"></a>
### 5.48. What are common React performance optimization techniques? (practical guide)?

**Interview Answer:**

Measure first. Reduce initial bundle size, optimize network/cache behavior, colocate state, avoid redundant Effects, virtualize large lists and use memoization for expensive work with stable inputs. Defer non-urgent rendering when helpful. Confirm the improvement against the same user interaction and production metrics.

<a id="qa-05-049"></a>
### 5.49. What are common React performance pitfalls?

**Interview Answer:**

Common pitfalls include unstable keys, mutating state, unnecessary Effect-driven updates, broad Context providers, repeated expensive calculations, unvirtualized lists, oversized bundles and excessive memoization. Profile to find which issues matter in the actual application; a re-render is not automatically a performance problem.

<a id="qa-05-050"></a>
### 5.50. What happens if a child uses React.memo() and parent props don't change?

**Interview Answer:**

If props compare equal, `React.memo` can skip a child's render caused by its parent. It does not prevent the child's own state changes or consumed Context updates. Object and function props must have stable identities for the default comparison to recognize them as unchanged.

<a id="qa-05-051"></a>
### 5.51. What is a selector function? Why is memoizing selectors (e.g., with `reselect`) important?

**Interview Answer:**

A selector reads or derives a value from store state. Reselect memoizes derived calculations based on their input selectors, reducing repeated work and preserving result references when inputs are unchanged. This helps prevent unnecessary React Redux updates, especially for derived arrays and objects.

**Follow-up question:** Why might a selector with `.filter()` cause unnecessary renders?

**Answer:** It creates a new array even when the source data has not changed. A memoized selector can preserve the result reference when its inputs stay equal.

<a id="qa-05-052"></a>
### 5.52. What is the "render props waterfall" performance risk?

**Interview Answer:**

Nested render-prop components can create a waterfall when each layer starts fetching only after the previous one finishes. Extra wrappers can also add rendering complexity. Start independent requests in parallel, use a shared data cache or loader, and prefer custom Hooks where they make the dependency graph clearer.

<a id="qa-05-053"></a>
### 5.53. What will happen by defining nested function components?

**Interview Answer:**

Defining a function component inside another component creates a new component type on each parent render. React may treat it as a different identity, unmounting and remounting it and losing state. Define component types at module scope and pass changing data through props.

<a id="qa-05-054"></a>
### 5.54. Why are keys important in lists? What happens if keys are unstable?

**Interview Answer:**

Keys provide stable sibling identity during reconciliation. An unstable key such as a random value can force unnecessary remounts; an index key in a reordered list can associate state with the wrong item. Use stable unique IDs from the data, not positions when ordering can change.

<a id="qa-05-055"></a>
### 5.55. Why function is preferred over object for `setState()`?

**Interview Answer:**

Use the functional updater form when new state depends on previous state. React may queue and batch updates, so an object or value calculated from the current render's snapshot can be stale. In classes `setState(prev => ({...}))` receives pending state; direct replacement is fine for independent values.

<a id="qa-05-056"></a>
### 5.56. Why we need to pass a function to setState()?

**Interview Answer:**

Passing a function to a state setter lets React compute the next value from pending state rather than the snapshot captured by the event handler. This is essential for repeated increments and similar dependent updates. For independent replacements, passing the new value directly is sufficient.

<a id="qa-05-057"></a>
### 5.57. How would you improve a React application with poor SEO and slow time to interactive (TTI)?

**Interview Answer:**

Use SSR or static generation where public pages need discoverable HTML and faster initial content. Reduce JavaScript through code splitting, image optimization and caching, and limit hydration and long tasks. Measure search accessibility and Core Web Vitals, including INP, rather than relying only on older TTI metrics.

<a id="qa-05-058"></a>
### 5.58. What is the 'why did you render' library?

**Interview Answer:**

`why-did-you-render` is a development diagnostic library that reports potentially avoidable re-renders, often caused by changed prop or state references. It can help investigate memoization issues. Check compatibility with your React version, and use it alongside the React DevTools Profiler; avoid production instrumentation unless justified.

<a id="qa-05-059"></a>
### 5.59. How does the browser rendering pipeline work?

**Interview Answer:**

The browser parses HTML and CSS, builds the DOM and CSSOM, computes styles, calculates layout, paints pixels and composites layers. Changes may trigger different stages. Repeated forced layout and long JavaScript tasks can cause jank. React's commit changes the DOM, but the browser performs the rendering pipeline.

**Follow-up question:** What is forced synchronous layout?

**Answer:** Reading geometry after pending DOM/style writes can force the browser to calculate layout immediately. Repeated read/write alternation causes costly layout thrashing.

<a id="qa-05-060"></a>
### 5.60. What is windowing technique?

**Interview Answer:**

Windowing renders only the list items currently visible plus a small overscan region. As the user scrolls, the rendered range changes while total scroll space represents the full list. This reduces DOM nodes and work for large lists, at the cost of additional layout and focus management.

<a id="qa-05-061"></a>
### 5.61. What strategies would you use to improve page load time for a global audience? (CDN, lazy loading, code splitting, image optimization)?

**Interview Answer:**

Serve static assets through a CDN with suitable caching, split routes and large features, compress bundles, optimize responsive images, and lazy-load non-critical resources. Use regional infrastructure or server rendering where needed. Measure latency and Core Web Vitals for actual geographic audiences.

<a id="qa-05-062"></a>
### 5.62. When would you still manually optimize components instead of relying on React Compiler?

**Interview Answer:**

React Compiler can reduce redundant rendering and calculations, but manual work remains necessary for large lists, heavy algorithms, network waterfalls, inefficient subscriptions and bundle costs. Profile the problem and apply targeted techniques. Manual memoization can still be useful when compilation does not cover a particular case.

<a id="qa-05-063"></a>
### 5.63. How does React identify expensive calculations and renders?

**Interview Answer:**

React does not automatically know that every JavaScript calculation is expensive. The Profiler measures rendering cost, and developers or React Compiler can optimize repeated calculations based on dependencies and analysis. Use measured performance to identify costly work, then improve algorithms, memoize or move heavy work off the main thread.

<a id="qa-05-064"></a>
### 5.64. How would you investigate a React performance bottleneck using DevTools?

**Interview Answer:**

Record the problematic interaction in React DevTools Profiler, inspect slow commits and components, and compare props/state or rendering reasons where available. Correlate with browser performance traces to identify network, layout or JavaScript costs. Apply one targeted change and record the same interaction again.

<a id="qa-05-065"></a>
### 5.65. What would you check first when improving an existing website’s performance?

**Interview Answer:**

Start by measuring the actual slow pages and interactions, using real-user metrics and browser tools. Check network requests, asset size, LCP, INP, CLS and expensive JavaScript/rendering. Identify the largest user-visible bottleneck before choosing an optimization; avoid optimizing a symptom without evidence.

<a id="qa-05-066"></a>
### 5.66. What are Web Vitals and why do they matter?

**Interview Answer:**

Core Web Vitals measure important aspects of user experience: LCP measures loading of the largest visible content, INP measures responsiveness to interactions, and CLS measures unexpected layout shifts. They help diagnose performance in real use. Combine field measurements with lab traces to identify causes.

<a id="qa-05-067"></a>
### 5.67. How would you identify and fix a memory leak in a production React SPA?

**Interview Answer:**

Reproduce the suspected leak and inspect heap snapshots, allocation timelines and retained objects. Look for abandoned subscriptions, timers, event listeners, cached data and DOM references. Add correct cleanup or bounded caching, then repeat the scenario and verify retained memory stabilizes instead of growing indefinitely.

**Follow-up question:** How do you distinguish a memory leak from normal cache growth?

**Answer:** Repeatedly perform and undo the same interaction, then compare retained objects after garbage collection. Legitimate caches should have expected limits or eviction behavior.

<a id="qa-05-068"></a>
### 5.68. What is `flushSync`? When would you need it?

**Interview Answer:**

`flushSync` from `react-dom` forces React to flush specified updates synchronously so the DOM is updated before the next statement. It is useful for rare browser or third-party integration requirements. It can hurt performance or cause Suspense fallbacks, so prefer normal batching unless immediate DOM access is required.

**Follow-up question:** Does `flushSync` change the state variable captured by an existing function closure?

**Answer:** No. It can force the DOM to commit, but the closure still holds its original render's state snapshot.

<a id="qa-05-069"></a>
### 5.69. What is image lazy-loading in React? How do you implement it?

**Interview Answer:**

Image lazy loading defers offscreen image requests, for example using `<img loading="lazy" ... />`. Use responsive dimensions and reserve layout space to prevent CLS. Do not lazily load an above-the-fold LCP image that should be prioritized; frameworks may offer additional image optimization APIs.

---

<a id="section-06"></a>
## 6. Context API & State Management (Redux/Zustand/MobX)

*77 questions — [Back to contents](#contents)*

<a id="qa-06-001"></a>
### 6.1. Why would you use Redux instead of local component state?

**Interview Answer:**

Redux is useful when many distant components share complex state and we need predictable actions, centralized update logic, selective subscriptions and debugging tools. Local state is simpler for component-specific concerns. Use Redux Toolkit for modern Redux and a query cache for server-owned data where appropriate.

**Follow-up question:** Should every value shared by two components be moved into Redux?

**Answer:** No. Nearby siblings can often share state through a parent. Redux is valuable when wider ownership, complex transitions or store tooling justify it.

<a id="qa-06-002"></a>
### 6.2. Compare Redux, MobX, Recoil/Jotai, Zustand, and Context for a large-scale app?

**Interview Answer:**

Context provides shared values without a separate store; Redux Toolkit offers structured reducers, middleware and DevTools; Zustand provides a lightweight selector-based store; MobX uses observable reactive tracking; Jotai and Recoil use atoms. Choose according to update granularity, team conventions, tooling and maintenance status, not popularity alone.

<a id="qa-06-003"></a>
### 6.3. What is a container component in Redux?

**Interview Answer:**

A Redux container component connects to the store, selects state and dispatches actions, then passes data and callbacks to presentational components. Historically this used `connect`; modern function components generally use `useSelector` and `useDispatch`. The separation can improve UI reuse and testing.

<a id="qa-06-004"></a>
### 6.4. Can you explain context vs Redux – when to choose which?

**Interview Answer:**

Use Context for modest shared values such as theme or locale. Redux Toolkit is more suitable when shared state has many independent consumers, complex transitions, middleware or debugging requirements. Context distributes values but is not by itself a full state-management architecture. Keep local state local.

<a id="qa-06-005"></a>
### 6.5. How do you handle async logic with Redux Toolkit?

**Interview Answer:**

Use RTK Query for API caching and fetching, `createAsyncThunk` for custom async workflows, and listener middleware or thunks for coordinating actions. Reducers remain pure; async logic runs outside reducers. Track loading and error states and handle cancellation or stale responses when necessary.

**Follow-up question:** When would you use `createAsyncThunk` instead of RTK Query?

**Answer:** For an async workflow that is not primarily reusable server-data caching, such as coordinating several stateful steps. RTK Query is often simpler for resource fetching and invalidation.

<a id="qa-06-006"></a>
### 6.6. How do you get redux scaffolding using create-React-app?

**Interview Answer:**

Historically, CRA supported Redux templates such as `npx create-react-app my-app --template redux`. Create React App is now deprecated for new apps. In a modern Vite or framework project, install `@reduxjs/toolkit` and `react-redux`, configure the store and wrap the relevant React tree with `Provider`.

<a id="qa-06-007"></a>
### 6.7. How do you manage global state? Compare Context, Redux, and modern alternatives?

**Interview Answer:**

Use local Hooks first for component-specific state, Context for simple shared values, Redux Toolkit or Zustand for more complex cross-feature state, and TanStack Query or RTK Query for server state. Define a single source of truth for each value and choose tools according to ownership and access patterns.

<a id="qa-06-008"></a>
### 6.8. How do you persist Redux/Zustand state across page reloads?

**Interview Answer:**

Persist selected Redux or Zustand state using a storage adapter, such as Redux Persist or Zustand's `persist` middleware. Rehydrate it on startup, version the schema and migrate or clear stale data. Avoid persisting sensitive credentials or temporary state indiscriminately; browser storage is accessible to injected scripts.

**Follow-up question:** What should happen to persisted state when a user logs out?

**Answer:** Clear user-specific persisted slices and query data, including data in other tabs where appropriate, to prevent a subsequent user seeing the previous session's information.

<a id="qa-06-009"></a>
### 6.9. How do you test components connected to Redux/Zustand?

**Interview Answer:**

Test connected components using a fresh store for each test and a wrapper that supplies the real provider when needed. Initialize relevant state, interact through the UI and assert visible behavior. Mock network responses rather than mocking every Redux Hook, and test complex reducers separately.

**Follow-up question:** Why should each Redux-connected test create a new store?

**Answer:** Store state and subscriptions can otherwise leak between tests, creating order-dependent failures. A fresh store makes tests deterministic.

<a id="qa-06-010"></a>
### 6.10. How does Redux Toolkit work internally?

**Interview Answer:**

Redux Toolkit builds on Redux's store, reducers and dispatch model. `configureStore` supplies sensible defaults and middleware; `createSlice` generates action creators and reducers using Immer; RTK Query and async thunks support async workflows. Reducers calculate state synchronously while middleware handles side effects.

**Follow-up question:** What happens if an Immer reducer both mutates its draft and returns a replacement object?

**Answer:** Avoid doing both in the same reducer. Immer expects either draft changes or an explicit replacement state; combining them can produce errors.

<a id="qa-06-011"></a>
### 6.11. How Redux Form `initialValues` get updated from state?

**Interview Answer:**

Redux Form historically receives `initialValues` from connected Redux state. With reinitialization enabled it can update initial form values when those props change; options such as retaining dirty values affect behavior. In modern forms, prefer explicit reset/reinitialization using a maintained form library or local state.

<a id="qa-06-012"></a>
### 6.12. How Relay is different from Redux?

**Interview Answer:**

Relay manages GraphQL data fetching and a normalized server-data cache, while Redux is a general-purpose client-state store based on actions and reducers. Relay understands GraphQL queries, fragments and mutations. Use the appropriate tool for data ownership rather than storing every fetched record in Redux manually.

<a id="qa-06-013"></a>
### 6.13. How do you configure a Redux Toolkit store?

**Interview Answer:**

Call `configureStore({ reducer: { feature: featureReducer } })`, export the store and wrap the app with React Redux's `Provider`. Create typed dispatch and selector Hooks in TypeScript. Default middleware and development checks are provided; customize middleware only when needed.

**Follow-up question:** How do you infer TypeScript's `RootState` and `AppDispatch`?

**Answer:** Use `ReturnType<typeof store.getState>` and `typeof store.dispatch`, then create typed React Redux hooks using the supported version's API.

<a id="qa-06-014"></a>
### 6.14. How would you reset state in Redux?

**Interview Answer:**

Reset a slice by returning its initial state in a reset reducer. To reset multiple slices on logout, handle a common action in each slice or at the root reducer. Clear relevant persisted state and server caches as needed so data from a previous session is not reused.

**Follow-up question:** Why is resetting Redux alone insufficient when switching authenticated users?

**Answer:** Other caches, storage and active network requests may still contain user-specific data. Clear or scope them and cancel obsolete work as part of the session transition.

<a id="qa-06-015"></a>
### 6.15. How should you organize a Redux application?

**Interview Answer:**

Organize Redux by features: keep slice reducers, actions, selectors and related logic together. Configure the root store centrally and use typed Hooks. Normalize complex relational data, keep derived values in selectors and use RTK Query for suitable server-state workflows. Avoid globalizing every form or modal value.

<a id="qa-06-016"></a>
### 6.16. How does connect() work in React Redux, and what is the modern alternative?

**Interview Answer:**

`connect(mapStateToProps, mapDispatchToProps)` is a higher-order component that subscribes to Redux and passes selected values and dispatch-bound callbacks as props. Modern React Redux generally uses `useSelector` and `useDispatch` in function components. Both approaches work with a store supplied by `Provider`.

<a id="qa-06-017"></a>
### 6.17. How do you define a Redux Toolkit slice?

**Interview Answer:**

Use `createSlice` with a `name`, `initialState` and a `reducers` object. It generates action creators and a slice reducer. `extraReducers` handles actions defined elsewhere, including async thunk lifecycle actions. Redux Toolkit uses Immer to allow mutation-like draft updates safely.

**Follow-up question:** What is the difference between an action creator and a reducer?

**Answer:** An action creator creates the action object. A reducer consumes the current state and action to compute the next state.

<a id="qa-06-018"></a>
### 6.18. Why is immutability important in Redux state updates?

**Interview Answer:**

Redux relies on immutable state updates so selectors and subscribers can detect changes by reference and previous states remain valid for debugging. Do not mutate actual store state. Redux Toolkit's Immer-backed reducers can use mutation-like syntax on drafts while producing immutable results.

**Follow-up question:** Is a shallow copy of the root store enough when updating a nested object?

**Answer:** Not if the nested object is mutated. Preserve immutability along the changed path or use Immer drafts to produce structurally shared updates.

<a id="qa-06-019"></a>
### 6.19. How do you dispatch an action created by Redux Toolkit?

**Interview Answer:**

Import the action creator generated by a slice, obtain `dispatch` through `useDispatch`, and call `dispatch(actionCreator(payload))`. The store passes the action to reducers and updates state synchronously for ordinary actions. Components subscribed to changed selected values then render as scheduled by React.

<a id="qa-06-020"></a>
### 6.20. How is Redux different from the React Context API?

**Interview Answer:**

Context distributes shared values to descendants; Redux maintains an external store with explicit actions, reducers, middleware, selectors and DevTools. Context consumers update when the whole value changes; React Redux supports selective subscriptions. Context is simpler for modest data, Redux Toolkit suits complex shared state.

<a id="qa-06-021"></a>
### 6.21. Should I keep all component's state in Redux store?

**Interview Answer:**

No. Put only genuinely shared or cross-feature state in Redux. Keep temporary component values such as input text, hover or local modal state in React when no other component needs them. Avoid duplicating server-state caches and derived values unnecessarily.

<a id="qa-06-022"></a>
### 6.22. What are Redux selectors and why use them?

**Interview Answer:**

Selectors are functions that read or derive values from Redux state. They hide the store's shape from components and let them subscribe to relevant data. Memoized selectors using Reselect can avoid repeating expensive calculations and preserve stable results when inputs do not change.

<a id="qa-06-023"></a>
### 6.23. What are the advantages of formik over redux form library?

**Interview Answer:**

Formik keeps form logic close to the form rather than storing every keystroke globally in Redux Form. It provides validation, touched state and submission handling with fewer global actions. React Hook Form is another modern option. Use global form state only when cross-feature requirements justify it.

<a id="qa-06-024"></a>
### 6.24. What are the three main principles of Redux?

**Interview Answer:**

Redux's three principles are a single store as the source of truth, state changes described through dispatched actions, and updates calculated by pure reducers. This creates predictable one-way flow. Redux Toolkit simplifies implementation while retaining those principles.

**Follow-up question:** Can Redux reducers handle the same action in multiple slices?

**Answer:** Yes. Each slice reducer independently responds to an action. This is useful for cross-cutting events such as logout.

<a id="qa-06-025"></a>
### 6.25. What are the differences between `call()` and `put()` in redux-saga?

**Interview Answer:**

In redux-saga, `call(fn, ...args)` describes invoking a function and waits for its result within the saga. `put(action)` describes dispatching an action to Redux. These declarative effects let the middleware manage asynchronous execution, errors and cancellation, and make generator logic easier to test.

<a id="qa-06-026"></a>
### 6.26. How are Redux and MobX different as state-management approaches?

**Interview Answer:**

Redux uses explicit actions and reducers with immutable state, making transitions traceable. MobX tracks observable values and automatically updates computations or observers that depend on them, often using mutation-style actions. Redux emphasizes explicit predictable flow; MobX emphasizes fine-grained reactivity. Choose based on team and architecture.

<a id="qa-06-027"></a>
### 6.27. What is middleware in Redux? Example?

**Interview Answer:**

Redux middleware intercepts dispatched actions before they reach reducers and can perform logging, async workflows or other side effects. For example, thunk middleware handles dispatched functions that can call APIs and dispatch ordinary actions. Middleware does not replace pure reducer logic.

**Follow-up question:** What is the difference between middleware and an ordinary reducer?

**Answer:** Middleware can intercept actions and coordinate side effects; reducers synchronously calculate next state and should remain pure.

<a id="qa-06-028"></a>
### 6.28. What is Redux and why is it used?

**Interview Answer:**

Redux is a predictable state-management library that holds shared state in a store. Components dispatch actions, reducers compute the next state, and subscribers read relevant values. It is useful for complex cross-feature state and debugging. Redux Toolkit is the recommended modern way to write Redux.

<a id="qa-06-029"></a>
### 6.29. What is Redux Toolkit, and why is it recommended?

**Interview Answer:**

Redux Toolkit is the official recommended toolkit for writing Redux. It simplifies store configuration, slice reducers, action generation, immutable updates using Immer and async handling. RTK Query adds API caching. It reduces boilerplate while retaining Redux's predictable state model and DevTools.

**Optional coding illustration:**
```jsx
const counterSlice = createSlice({
  name: 'counter', initialState: { value: 0 },
  reducers: { increment: state => { state.value += 1; } }
});
```

**Follow-up question:** Does Redux Toolkit eliminate the need to understand Redux?

**Answer:** No. It simplifies implementation, but actions, reducers, state ownership, subscriptions and immutability are still the underlying model.

<a id="qa-06-030"></a>
### 6.30. What is the Context API? When should you use it instead of prop drilling?

**Interview Answer:**

Context API lets a provider supply a value to descendants without manually passing props through intermediate components. Use it for shared theme, locale or authentication metadata. It distributes data rather than automatically managing state. For frequent independent updates, consider focused contexts or selector-based stores.

<a id="qa-06-031"></a>
### 6.31. What is the difference between Context API and Redux Toolkit?

**Interview Answer:**

Context is a built-in mechanism for distributing shared values through the component tree. Redux Toolkit is an external state-management toolkit with stores, slices, actions, middleware, DevTools and selective subscriptions through React Redux. Choose Context for simple shared values and Redux for more complex workflows.

<a id="qa-06-032"></a>
### 6.32. What is Zustand and how does it differ from Redux?

**Interview Answer:**

Zustand is a lightweight external state-management library with Hook-based store access and selectors. Redux Toolkit provides more structured actions, reducers, middleware and debugging conventions. Zustand often requires less boilerplate; Redux can be useful for larger teams needing explicit, traceable state transitions.

<a id="qa-06-033"></a>
### 6.33. When should you use Context vs. Redux/Zustand?

**Interview Answer:**

Use Context for relatively stable shared values and small-scale state. Use Redux Toolkit when complex actions, middleware, debugging or standardized patterns matter; consider Zustand when a smaller selector-based store is sufficient. Keep local values local and manage server-owned data separately where appropriate.

<a id="qa-06-034"></a>
### 6.34. Where and why have you used Redux Toolkit in your projects?

**Interview Answer:**

A strong interview answer describes a real feature: which state was shared, why local state or Context was insufficient, how slices/selectors and middleware were structured, and the resulting benefit. For example, a dashboard might use Redux Toolkit for shared filters and permissions while keeping individual input state local. Adapt this example to your actual experience.

<a id="qa-06-035"></a>
### 6.35. Can Redux only be used with React?

**Interview Answer:**

No. Redux is independent of React and can be used with other frameworks or plain JavaScript. React Redux is the integration library that connects React components to the store through a provider, Hooks or `connect`. Redux Toolkit works with Redux itself.

<a id="qa-06-036"></a>
### 6.36. Can you explain careful selection of complementary packages?

**Interview Answer:**

Choose packages based on the actual problem, compatibility, maintenance, bundle size, security and team familiarity. For Redux, use Toolkit and add RTK Query, thunks or listener middleware only as required. Avoid overlapping libraries that solve the same problem or increase maintenance without clear value.

<a id="qa-06-037"></a>
### 6.37. What is a presentational component in Redux?

**Interview Answer:**

A presentational component focuses on UI and receives values and callbacks through props. It does not need to know the Redux store structure or dispatch directly. This makes it easier to reuse and test. A container or custom Hook can supply Redux-derived data and behavior.

<a id="qa-06-038"></a>
### 6.38. Do I need to keep all my state into Redux? Should I ever use React internal state?

**Interview Answer:**

No. Redux is for state that genuinely needs to be shared across features or centrally managed. Local React state is appropriate for independent UI values, input drafts and component-specific toggles. Choose state ownership based on who needs to read or update each value.

<a id="qa-06-039"></a>
### 6.39. Do you need to have a particular build tool to use Redux?

**Interview Answer:**

Redux is a JavaScript library and does not require a particular bundler or framework. Use a maintained toolchain that supports the package format of the installed version. Older Redux releases shipped UMD builds; do not assume those artifacts exist in modern releases. Redux Toolkit is recommended for new Redux code.

<a id="qa-06-040"></a>
### 6.40. How would you access Redux store outside a component?

**Interview Answer:**

Outside React, code can access a store instance using `store.getState()` and `store.dispatch()` when appropriate. Prefer passing dependencies explicitly, using thunks or middleware, and avoiding tightly coupled global imports. In SSR, use request-scoped stores rather than sharing user state across requests.

**Follow-up question:** Why can a global Redux store be unsafe during SSR?

**Answer:** A single process-level store may be reused across requests and leak one user's state into another request. Create or scope the store per request.

<a id="qa-06-041"></a>
### 6.41. What are the trade-offs of static typing in Flux-style and Redux applications?

**Interview Answer:**

Static typing helps validate state shapes, action payloads and selectors before runtime, improving refactoring and autocomplete. It adds some annotation and generic complexity. Redux Toolkit provides good TypeScript inference and typed Hooks. Runtime validation is still required for untrusted API data.

<a id="qa-06-042"></a>
### 6.42. Give an example of Reselect usage?

**Interview Answer:**

Reselect's `createSelector` combines input selectors with a result function. For example, select `todos` and `filter`, then derive visible todos. If relevant inputs remain unchanged, the cached result can be reused, avoiding repeated filtering and unnecessary component updates.

<a id="qa-06-043"></a>
### 6.43. Explain reducers and extraReducers – when to use each?

**Interview Answer:**

`reducers` in `createSlice` defines handlers and generates action creators for that slice. `extraReducers` responds to actions created elsewhere, such as logout or `createAsyncThunk` pending/fulfilled/rejected actions. It does not generate its own action creators for those cases. Both support Immer draft updates.

**Follow-up question:** Does `extraReducers` create a new action creator?

**Answer:** No. It handles actions defined elsewhere. The `reducers` field creates action creators for the slice's own named cases.

<a id="qa-06-044"></a>
### 6.44. What are the downsides of Redux compared to Flux?

**Interview Answer:**

Redux's centralized store and explicit reducers improve traceability but can introduce more structure and ceremony than a simple Flux-style or local-state solution. Classic Flux can have several stores and a dispatcher. Redux Toolkit reduces boilerplate, but Redux may still be unnecessary for small, isolated UI state.

<a id="qa-06-045"></a>
### 6.45. What are the features of Redux DevTools?

**Interview Answer:**

Redux DevTools shows dispatched actions, state snapshots and differences, and supports inspecting or replaying action history. It helps trace how a bug developed and verify reducer behavior. Avoid exposing sensitive information in development logs or exported state, and recognize that side effects are not reversed simply by time travel.

**Follow-up question:** Does Redux time travel undo server mutations?

**Answer:** No. Replaying client state changes does not reverse external side effects such as API writes. Be careful when interpreting DevTools history.

<a id="qa-06-046"></a>
### 6.46. What are the main features of Redux Form?

**Interview Answer:**

Redux Form is a legacy form library that stores field values, validation, touched/dirty state and submission information in Redux. It makes form state globally accessible but may generate unnecessary global updates. For modern forms, consider React Hook Form, Formik or local state.

<a id="qa-06-047"></a>
### 6.47. How do you avoid unnecessary re-renders with `useSelector`?

**Interview Answer:**

Select only the state a component needs. `useSelector` compares returned values by reference by default; creating a new object or array every time can trigger extra renders. Use separate selectors, memoized derived selectors or `shallowEqual` where appropriate, and verify using profiling.

**Follow-up question:** When is `shallowEqual` useful with `useSelector`?

**Answer:** When a selector returns a small object whose field references can be compared shallowly. For expensive derived results, prefer memoized selectors.

<a id="qa-06-048"></a>
### 6.48. What are the main features of Reselect library?

**Interview Answer:**

Reselect provides composable memoized selectors for derived data. Input selectors identify dependencies, and the result function computes the derived value. Cached results can avoid expensive repeated calculations and preserve references. Keep selectors pure and use stable inputs for effective memoization.

<a id="qa-06-049"></a>
### 6.49. What are typical middleware choices for handling asynchronous calls in Redux?

**Interview Answer:**

Thunk is a common choice for straightforward async workflows and is included by Redux Toolkit. `createAsyncThunk` provides lifecycle actions; RTK Query handles server caching; listener middleware responds to events. Redux Saga can coordinate complex generator-based workflows and cancellation in existing applications.

<a id="qa-06-050"></a>
### 6.50. What is an action in Redux?

**Interview Answer:**

A Redux action is a plain object describing an event, typically with a string `type` and optional payload. Dispatching it lets reducers calculate new state. Middleware can handle other dispatched values, such as thunks, but reducer-facing ordinary actions are descriptive objects rather than direct state mutations.

<a id="qa-06-051"></a>
### 6.51. What is createAsyncThunk() and why is it used?

**Interview Answer:**

`createAsyncThunk` takes an action type prefix and an async payload creator. It generates pending, fulfilled and rejected actions that slices can handle through `extraReducers`. This simplifies request status and result handling. For reusable API caching and invalidation, RTK Query may be a better fit.

**Follow-up question:** How do you handle a rejected thunk in a component that needs to catch the error?

**Answer:** Use the dispatched thunk's `.unwrap()` method where supported, then handle its rejection in the calling logic. Still maintain slice-level error status as needed.

<a id="qa-06-052"></a>
### 6.52. What is Jotai and how does the atomic model work?

**Interview Answer:**

Jotai represents state as small units called atoms. Components subscribe to atoms they use, and derived atoms calculate values from other atoms. This provides fine-grained subscriptions and flexible composition without one large store object. Keep atom identity stable and consider dependency relationships.

<a id="qa-06-053"></a>
### 6.53. What is MobX?

**Interview Answer:**

MobX is a reactive state-management library based on observables, computed values and actions. It tracks which observable values a computation or observer component reads and updates affected consumers when those values change. Unlike Redux's explicit action/reducer flow, MobX emphasizes automatic dependency tracking.

<a id="qa-06-054"></a>
### 6.54. What is Recoil/Jotai? What problem do atom-based libraries solve?

**Interview Answer:**

Atom-based libraries represent state as independent atoms and support derived state based on other atoms. Components subscribe only to the atoms they use, improving update granularity. Jotai and Recoil illustrate this model; check a library's current maintenance and React compatibility before choosing it.

<a id="qa-06-055"></a>
### 6.55. What is Redux Form?

**Interview Answer:**

Redux Form is an older React library that manages form data in Redux, including field registration, validation, dirty state and submission. It can share form state globally but introduces frequent store updates. Modern projects often use React Hook Form, Formik or local state instead.

<a id="qa-06-056"></a>
### 6.56. What is Redux Thunk vs Redux Saga?

**Interview Answer:**

Redux Thunk runs functions with `dispatch` and `getState` and is simple for typical async tasks. Redux Saga uses generators and declarative effects to coordinate long-running workflows, races and cancellation. Redux Toolkit includes thunk by default; choose Saga only if its additional complexity solves a real need.

**Follow-up question:** What is `takeLatest` useful for in Redux Saga?

**Answer:** It cancels the preceding saga task when a newer matching action arrives, useful for searches. Canceling the underlying network operation may require explicit integration.

<a id="qa-06-057"></a>
### 6.57. What is Redux Thunk?

**Interview Answer:**

Redux Thunk middleware lets us dispatch a function rather than only an action object. The thunk receives `dispatch` and `getState`, so it can perform async work, check conditions and dispatch actions when appropriate. Reducers stay pure and process the resulting ordinary actions.

<a id="qa-06-058"></a>
### 6.58. What is redux-saga?

**Interview Answer:**

Redux Saga is middleware for coordinating side effects using generator functions and declarative effects such as `call`, `put` and `takeLatest`. It supports cancellation and complex workflows. It runs in JavaScript's execution environment, not a separate OS thread, and is often unnecessary for basic fetching.

<a id="qa-06-059"></a>
### 6.59. What is Redux?

**Interview Answer:**

Redux is a JavaScript state-management library using a centralized store, dispatched actions and pure reducers. Subscribers read selected state and update when needed. Its explicit flow helps debugging and shared-state consistency. Redux Toolkit is the standard modern approach to writing Redux.

<a id="qa-06-060"></a>
### 6.60. What is the "single source of truth" principle in state management?

**Interview Answer:**

A single source of truth means each piece of state has one authoritative owner. Other components read or derive that value instead of maintaining conflicting copies. This does not mean every value belongs in a global store; local, URL and server state may each have their own appropriate owner.

**Follow-up question:** Can there be more than one source of truth in an application?

**Answer:** Yes, for different pieces of state. The principle is one authoritative owner per piece, not one storage mechanism for every value.

<a id="qa-06-061"></a>
### 6.61. What is the `useSelector` / `useDispatch` pattern in Redux?

**Interview Answer:**

`useSelector` reads a selected value from the Redux store and subscribes to changes. `useDispatch` returns the store's dispatch function, which sends actions. Reducers calculate the new state; components do not directly mutate the store. Typed Hook wrappers improve TypeScript ergonomics.

<a id="qa-06-062"></a>
### 6.62. What is the difference between global state and server state (cache)?

**Interview Answer:**

Global client state is shared application-owned data such as theme or UI preferences. Server state is remotely owned data fetched and cached on the client, which may become stale. Use a query cache for refetching and invalidation, and avoid duplicating it into a separate global store without a specific reason.

<a id="qa-06-063"></a>
### 6.63. What is the flux architecture pattern?

**Interview Answer:**

Flux is a unidirectional architecture: user action → dispatcher → stores → views → next user action. This makes data flow predictable instead of relying on circular two-way updates. Redux was inspired by Flux but uses a single store and reducers rather than classic Flux's multiple stores and dispatcher.

<a id="qa-06-064"></a>
### 6.64. What is the mental model of redux-saga?

**Interview Answer:**

A saga is a middleware-managed generator task that describes side effects, waits for actions and coordinates async work. Effects such as `take`, `call`, `put` and cancellation are interpreted by the middleware. It behaves like a logical task, not a separate operating-system thread.

<a id="qa-06-065"></a>
### 6.65. What is the proper way to access Redux store?

**Interview Answer:**

In modern React function components, access Redux through `useSelector` and `useDispatch` with a store supplied by `Provider`. Older class-based code often uses `connect`. Outside components, use the store instance or middleware deliberately. Avoid broad selectors and global store imports that make code difficult to test or isolate.

<a id="qa-06-066"></a>
### 6.66. What is the purpose of the constants in Redux?

**Interview Answer:**

Action type constants historically reduced typos and made action usage easier to find. Redux Toolkit generates action types and creators from slices, so manual constants are often unnecessary. Descriptive, consistent action names still matter for debugging and communicating what happened.

<a id="qa-06-067"></a>
### 6.67. What is the use of the `ownProps` parameter in `mapStateToProps()` and `mapDispatchToProps()`?

**Interview Answer:**

`ownProps` in `connect` exposes the props passed to the connected wrapper. It lets `mapStateToProps` select data using a prop such as `userId`, and `mapDispatchToProps` bind callbacks to that value. With modern Hooks, the component can use its props directly in selectors and handlers.

<a id="qa-06-068"></a>
### 6.68. What problems does Redux solve in large React applications?

**Interview Answer:**

Redux helps coordinate shared state across distant components, centralize complex update rules, trace actions and debug transitions. Middleware separates side effects from reducers, and selectors narrow subscriptions. These benefits are valuable in large apps, but local state and dedicated query caching remain appropriate for other concerns.

<a id="qa-06-069"></a>
### 6.69. Whats the purpose of `at` symbol in the Redux connect decorator?

**Interview Answer:**

The `@` syntax is a decorator supported by certain JavaScript/TypeScript toolchains. Older React Redux code used decorators to apply `connect` to class components. It is not a Redux requirement. Modern code usually uses explicit wrapping or React Redux Hooks; decorator semantics depend on the toolchain.

<a id="qa-06-070"></a>
### 6.70. How would you provide feature flags throughout a React application?

**Interview Answer:**

Provide feature flags through Context or a dedicated flag store and expose a custom Hook for reading them. Resolve or bootstrap flags before critical UI decisions, define safe defaults and handle changes consistently. Feature flags control rollout and presentation, not backend authorization.

<a id="qa-06-071"></a>
### 6.71. When would you decide NOT to use Redux and choose a simpler solution?

**Interview Answer:**

Avoid Redux when state is mostly local, transitions are simple, or Context and Hooks meet the sharing needs. Use a dedicated query library if the main problem is API caching. Adding Redux without clear shared-state requirements creates extra concepts and maintenance. Adopt it when its structure and tooling provide value.

<a id="qa-06-072"></a>
### 6.72. Why are Redux state functions called reducers?

**Interview Answer:**

Reducers are named after the functional `reduce` concept: given an accumulated state and an action, they produce the next state. Repeated actions describe state evolution. Redux reducers must be predictable and side-effect-free, and should preserve immutability rather than mutating the current state.

<a id="qa-06-073"></a>
### 6.73. What is reselect and how it works?

**Interview Answer:**

Reselect's `createSelector` builds a memoized selector from input selectors and a result function. When relevant inputs are unchanged, it can reuse a cached result instead of recalculating. This is useful for derived lists, totals and stable references. Its cache behavior depends on the configured memoizer and version.

**Follow-up question:** Why should a Reselect input selector avoid creating a fresh derived array each call?

**Answer:** Fresh references can defeat memoization. Keep input selectors simple and perform expensive derivation in the result function.

<a id="qa-06-074"></a>
### 6.74. What is createSlice() and what does it contain?

**Interview Answer:**

`createSlice` accepts a slice name, initial state and reducer definitions. It generates the reducer and action creators/types. `extraReducers` handles actions from elsewhere, including thunks. Immer produces immutable results from draft-style code. A slice packages related state transitions in one feature module.

<a id="qa-06-075"></a>
### 6.75. What is the Provider hell problem, and how do you avoid it?

**Interview Answer:**

Provider hell refers to deeply nested Context providers that make application setup hard to read. Compose providers into a clear application wrapper, colocate feature-specific providers and combine values only when they genuinely belong together. Avoid merging unrelated state into one frequently changing Context just to reduce JSX nesting.

<a id="qa-06-076"></a>
### 6.76. Can you explain the Redux Toolkit flow?

**Interview Answer:**

Define feature slices with `createSlice`, combine their reducers using `configureStore`, and supply the store through `Provider`. Components use selectors to read state and dispatch action creators. Reducers calculate updates, middleware handles side effects, and async thunks or RTK Query manage appropriate asynchronous flows.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-06-077"></a>
### 6.77. How does async flow work in Redux Toolkit?

**Interview Answer:**

Dispatch a `createAsyncThunk` action to start async work. It dispatches pending, runs the payload creator, and dispatches fulfilled or rejected based on the result. Handle these states in `extraReducers`. For API caching, use RTK Query; handle cancellation, stale results and errors according to the workflow.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-07"></a>
## 7. Routing & Navigation

*32 questions — [Back to contents](#contents)*

<a id="qa-07-001"></a>
### 7.1. What do useParams, useNavigate and useSearchParams do in React Router?

**Interview Answer:**

`useParams` reads dynamic route parameters such as a user ID. `useNavigate` returns a function for programmatic navigation. `useSearchParams` reads and updates the URL query string. Use path parameters for resource identity, search parameters for shareable filters, and navigation for changes initiated by application logic.

**Follow-up question:** When should pagination and filters be stored in search params rather than Context?

**Answer:** When users should be able to bookmark, share or navigate Back/Forward to the same view. Keep transient-only UI state outside the URL.

<a id="qa-07-002"></a>
### 7.2. How do you prevent open redirect vulnerabilities in a React Router app (e.g., a `?redirect=` query param)?

**Interview Answer:**

Never navigate directly to an untrusted `redirect` query parameter. Parse and validate the destination against an allowlist of internal routes or trusted same-origin URLs, reject external schemes and protocol-relative URLs, and use a safe fallback. Enforce authorization on the destination's backend as well.

**Follow-up question:** Is checking `redirect.startsWith('/')` alone safe?

**Answer:** No. Protocol-relative paths such as `//example.com` can point outside the origin. Parse and validate the final destination against an internal-route or origin allowlist.

<a id="qa-07-003"></a>
### 7.3. How do you test a component with React Router routes?

**Interview Answer:**

Render the component inside `MemoryRouter` with suitable initial entries for declarative routes, or use `createMemoryRouter` with `RouterProvider` for data routers. Simulate navigation and assert on visible UI and route-dependent behavior. Test loaders/actions and protected-route cases where relevant.

<a id="qa-07-004"></a>
### 7.4. How React Router is different from history library?

**Interview Answer:**

The history library abstracts navigation history and provides operations such as push, replace and listening for location changes. React Router builds routing, route matching, nested layouts and navigation APIs on top of routing/history concepts. Modern applications usually use React Router's own APIs rather than manipulating history directly.

<a id="qa-07-005"></a>
### 7.5. How can data be passed between routes in React Router?

**Interview Answer:**

Use URL path parameters for resource IDs, search parameters for shareable filters, and navigation state for temporary data passed with a navigation. Use Context or a store for genuinely shared state and loaders for server data. Avoid relying on navigation state for required data that must survive direct visits.

<a id="qa-07-006"></a>
### 7.6. What are nested routes in React Router v6?

**Interview Answer:**

Nested routes define child routes inside a parent route, allowing shared layouts and hierarchical URLs. The parent renders an `<Outlet />` where the matched child appears. Index routes render the default child when the parent's exact path matches. This is useful for dashboard layouts and settings sections.

**Follow-up question:** How does an index route differ from a child route with its own path?

**Answer:** An index route renders at the parent's exact URL without adding another path segment; a child path usually extends the parent's URL.

<a id="qa-07-007"></a>
### 7.7. What are route actions in React Router?

**Interview Answer:**

Route actions handle mutations in React Router data or framework routing. A form or fetcher submits data to the matching action, which validates input and performs the mutation. The router can then revalidate relevant loaders and expose pending or error states. Client-side actions do not replace server-side authorization.

<a id="qa-07-008"></a>
### 7.8. What are route loaders in React Router v6.4+?

**Interview Answer:**

Route loaders fetch or prepare data required by a matched route before its UI renders. React Router's data APIs expose loader results through `useLoaderData` and manage navigation and error handling. Loaders can run concurrently for matched routes; use the request signal for cancellation where applicable.

**Follow-up question:** How do you prevent stale loader requests from finishing after a navigation changes?

**Answer:** Pass the loader request's abort signal to fetch or compatible clients. Respect cancellation and avoid updating unrelated state from an obsolete request.

<a id="qa-07-009"></a>
### 7.9. What are the `<Router>` components of React Router v6?

**Interview Answer:**

Common router components include `BrowserRouter` for browser history, `HashRouter` for hash-based URLs, and `MemoryRouter` for in-memory navigation. Data routers are created with functions such as `createBrowserRouter` and rendered using `RouterProvider`. Choose according to hosting and data-loading needs.

<a id="qa-07-010"></a>
### 7.10. What is client-side routing? How does it differ from server routing?

**Interview Answer:**

Client-side routing updates the displayed route and browser history without a full document reload. Server routing sends a request to the server for each navigation and returns a response, often HTML. SPAs use client routing for smooth navigation, while SSR frameworks may combine server data and client transitions.

<a id="qa-07-011"></a>
### 7.11. What is React Router and what are its main components?

**Interview Answer:**

React Router provides routing and navigation for React applications. Its core concepts include a router, route definitions, links, nested outlets and hooks for params/navigation. Data and framework modes also support loaders, actions, pending UI and error boundaries. It maps URLs to the appropriate application UI.

**Optional coding illustration:**
```jsx
<BrowserRouter>
  <Routes><Route path="/users/:id" element={<UserPage />} /></Routes>
</BrowserRouter>
```

<a id="qa-07-012"></a>
### 7.12. What is route matching precedence in React Router v6?

**Interview Answer:**

React Router v6 ranks route branches by specificity rather than relying primarily on declaration order. Static segments generally rank above dynamic parameters, and splat routes are less specific. For example, `/users/new` is preferred over `/users/:id` for that URL. Avoid ambiguous route definitions.

**Follow-up question:** What happens when `/users/new` and `/users/:id` both match?

**Answer:** The static segment is more specific, so ranked matching chooses `/users/new` under ordinary React Router v6 rules.

<a id="qa-07-013"></a>
### 7.13. What is the difference between `Router` and `Link` in React Router?

**Interview Answer:**

A Router provides routing context and manages the current location and navigation. `Link` is a navigation component that renders an anchor and performs client-side navigation for supported internal links. A `Link` needs the appropriate router context; the router itself is not a navigation link.

<a id="qa-07-014"></a>
### 7.14. How do you define nested routes (v6+)?

**Interview Answer:**

Define child `<Route>` elements within a parent route or use nested route objects. Render an `<Outlet />` in the parent layout so the matching child appears. Relative child paths compose with the parent's path, and an index route supplies the default child content.

<a id="qa-07-015"></a>
### 7.15. How do you implement a layout route (shared header/sidebar across multiple pages)?

**Interview Answer:**

Create a parent layout route that renders the shared header/sidebar and an `<Outlet />`. Define each page as a child route. React Router keeps the matching parent layout while child content changes, making common navigation, layout state and route-level boundaries easier to manage.

<a id="qa-07-016"></a>
### 7.16. How do you implement protected/private routes?

**Interview Answer:**

Create a route guard that checks authenticated user state and permissions, displays a loading state while authentication resolves, and redirects unauthenticated users to login. Data routers can use loader redirects. Always enforce permissions on the server; hiding or redirecting frontend routes is not a security boundary.

**Follow-up question:** Why can a user bypass a React protected route?

**Answer:** The browser is controlled by the user and frontend code can be inspected or modified. The backend must independently authenticate and authorize protected data and actions.

<a id="qa-07-017"></a>
### 7.17. What is the difference between BrowserRouter and HashRouter?

**Interview Answer:**

`BrowserRouter` uses browser history and clean URLs, requiring the server to serve the application for client routes on refresh. `HashRouter` keeps routing information after `#`, which is not sent to the server. Prefer browser routing where hosting supports rewrites; use hash routing when necessary.

**Follow-up question:** Why does a BrowserRouter URL sometimes return 404 on refresh?

**Answer:** The browser requests the path directly from the host. Configure an SPA fallback or appropriate server routing so the application handles that path.

<a id="qa-07-018"></a>
### 7.18. How do you redirect after a successful form submission/mutation?

**Interview Answer:**

After a successful client-side mutation, call `navigate('/destination', { replace: true })` when appropriate. In data-router actions, return or throw a supported `redirect` response. Wait for actual success, handle errors, and invalidate affected data as necessary. Use replace when the previous page should not remain in history.

<a id="qa-07-019"></a>
### 7.19. How does client-side routing work?

**Interview Answer:**

A client router matches the current URL to route definitions, renders the matched components and updates browser history when navigation occurs. It avoids reloading the full document for internal links while supporting back and forward navigation. The server must still support direct route visits when using browser-history URLs.

<a id="qa-07-020"></a>
### 7.20. How is React different from Angular or Vue?

**Interview Answer:**

React is a UI library with JSX and a flexible ecosystem; Angular is a more integrated framework with dependency injection and routing conventions; Vue offers a progressive component framework with templates and reactive APIs. All can build complex applications. Choose based on team skills, ecosystem and architecture.

<a id="qa-07-021"></a>
### 7.21. What is the difference between `useNavigate` and `<Navigate>`?

**Interview Answer:**

`useNavigate` returns an imperative function for navigation from handlers or other appropriate logic. `<Navigate>` is a declarative component that navigates when rendered. Use the hook after a user action and a redirect in data loaders/actions when appropriate; use `<Navigate>` for simple declarative guards.

**Optional coding illustration:**
```jsx
const navigate = useNavigate();
<button onClick={() => navigate('/dashboard')}>Continue</button>
```

<a id="qa-07-022"></a>
### 7.22. How do you pass state through navigation without putting it in the URL?

**Interview Answer:**

Use navigation state, for example `navigate('/details', { state: { from: '/list' } })`, and read it with `useLocation().state`. It is not part of the URL and is not reliable for direct or shared visits. Important resource identity belongs in the URL or server-backed storage.

**Follow-up question:** What happens to navigation state when a user opens the same link in a new tab?

**Answer:** That new navigation may not have the original history state. Required data should be loaded from the route ID, URL or durable storage instead.

<a id="qa-07-023"></a>
### 7.23. How do you protect routes (auth guards)?

**Interview Answer:**

Resolve authentication before displaying protected content, check permissions, and redirect users who lack access. React Router supports component-based guards and loader-level redirects. Keep authorization on every relevant backend endpoint and avoid exposing protected data merely because a route is visually hidden.

<a id="qa-07-024"></a>
### 7.24. How do you prevent navigation away from a page with unsaved changes?

**Interview Answer:**

For supported React Router data/framework modes, use `useBlocker` to intercept in-app navigation when a form is dirty and show an explicit confirmation UI. Handle document unload separately with `beforeunload` where appropriate. Save drafts or warn only when needed; browser navigation blocking has limitations.

**Follow-up question:** Can you customize the browser's native tab-close warning text?

**Answer:** Modern browsers generally control the warning text. Use an in-app confirmation for client navigation and native `beforeunload` only where appropriate.

<a id="qa-07-025"></a>
### 7.25. What are search params and how do you use them?

**Interview Answer:**

Search parameters are key/value pairs in the URL query string, such as `?page=2&sort=name`. `useSearchParams` reads and updates them. They are useful for shareable filters and pagination. Parse and validate values, and avoid storing sensitive data in the URL.

<a id="qa-07-026"></a>
### 7.26. What are loaders and actions (v6.4+ data APIs)?

**Interview Answer:**

Loaders read data needed by a route; actions handle mutations submitted through forms or fetchers. React Router's data APIs coordinate navigation, pending states, errors and revalidation after mutations. This can reduce manual Effect-based route fetching. Server-side authentication and authorization remain necessary.

**Follow-up question:** Can a route action mutate state without navigating to a new page?

**Answer:** Yes. A fetcher can submit to an action without a normal route navigation and expose its own pending state.

<a id="qa-07-027"></a>
### 7.27. What is `<NavLink>`? How does it differ from `<Link>`?

**Interview Answer:**

`Link` performs internal navigation. `NavLink` additionally exposes whether its destination is active and, in supported modes, pending, so it is useful for navigation menus. It can apply active classes/styles and appropriate current-page semantics without manually comparing the location.

<a id="qa-07-028"></a>
### 7.28. What is the purpose of `push()` and `replace()` methods of `history`?

**Interview Answer:**

`push()` adds a new entry to browser history, allowing Back to return to the previous location. `replace()` replaces the current entry instead. Use replace for redirects or completed login flows when returning to the intermediate page is undesirable. Modern React Router exposes these through `navigate` options.

<a id="qa-07-029"></a>
### 7.29. How do you programmatically navigate using React Router v4?

**Interview Answer:**

In React Router v4, components could use a `history` object supplied by route props or `withRouter`, then call `history.push('/path')` or `history.replace('/path')`. In modern React Router, use `useNavigate` or route redirects instead. This question concerns legacy syntax.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-07-030"></a>
### 7.30. How would you get query parameters in React Router v4?

**Interview Answer:**

React Router v4 exposes the query string through `location.search`. Parse it using `URLSearchParams` or a suitable parser, for example `new URLSearchParams(location.search).get('id')`. Modern React Router provides `useSearchParams` for reading and updating query parameters directly.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-07-031"></a>
### 7.31. What are the benefits of React Router V4?

**Interview Answer:**

React Router v4 introduced declarative, component-based routing, making routes part of the React component tree and supporting dynamic and nested routing. It simplified composition compared with earlier route configuration approaches. For new applications, use modern React Router APIs rather than adopting v4.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-07-032"></a>
### 7.32. How did routing syntax change from React Router v5 to v6?

**Interview Answer:**

React Router v6 replaced `Switch` with `Routes`, introduced ranked matching and generally uses `element={<Page />}` instead of the v5 `component` or `render` props. Nested routes use `Outlet`, and `useNavigate` replaces common `useHistory` patterns. Data-router APIs arrived in later v6 releases.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-08"></a>
## 8. Forms & Controlled Components

*14 questions — [Back to contents](#contents)*

<a id="qa-08-001"></a>
### 8.1. How do you do form validation in React without a library?

**Interview Answer:**

Keep form values and validation errors in state, validate required fields and domain rules on change, blur or submission, and prevent submission when invalid. Show meaningful field-level messages linked accessibly to inputs. Repeat all security and business validation on the backend because client checks can be bypassed.

**Follow-up question:** Why must server validation repeat client validation?

**Answer:** Client code can be bypassed or modified. Only the server can enforce authoritative business constraints and security decisions.

<a id="qa-08-002"></a>
### 8.2. What is Formik?

**Interview Answer:**

Formik is a React form-management library for handling values, touched fields, validation errors and submission. It supports controlled fields and schema validation integrations. It reduces repetitive form logic, especially in larger forms. React Hook Form and ordinary local state are alternatives depending on complexity.

<a id="qa-08-003"></a>
### 8.3. What is the popular choice for form handling?

**Interview Answer:**

React Hook Form and Formik are common form libraries. React Hook Form emphasizes field registration and targeted subscriptions, while Formik commonly uses controlled state. For small forms, ordinary React state may be enough. Choose based on validation, UI component integration, performance and team familiarity.

<a id="qa-08-004"></a>
### 8.4. How do you build a controlled form in React?

**Interview Answer:**

Store the current field value in React state, bind it to the input through `value`, and update state in `onChange`. For checkboxes, use `checked`. This makes React the source of truth and enables immediate validation or dependent UI. Handle form submission through a suitable submit handler or Action.

**Follow-up question:** Why does a controlled input become read-only when `value` is provided without `onChange`?

**Answer:** React controls the displayed value, but nothing updates its source state when the user types. Supply an update handler or intentionally mark it read-only.

<a id="qa-08-005"></a>
### 8.5. How would you prevent a function from being called multiple times?

**Interview Answer:**

Choose the mechanism according to the problem: debounce repeated input events, throttle high-frequency events, or prevent duplicate submissions with a pending guard. Use a stable callback and cancel pending work on cleanup if needed. For mutations, server-side idempotency prevents duplicate effects even if requests are repeated.

**Follow-up question:** How are debounce and throttle different?

**Answer:** Debounce waits for a pause in events; throttle limits how frequently work runs while events continue. Use debounce for searches and throttle for suitable continuous events.

<a id="qa-08-006"></a>
### 8.6. What is a factory/builder pattern for creating typed, reusable form field components?

**Interview Answer:**

Define typed field configurations or a builder that produces reusable field components with consistent labels, validation, accessibility and input props. Use discriminated unions for field-specific options and keep rendering flexible through composition. Avoid a giant configuration object that makes uncommon fields difficult to customize.

<a id="qa-08-007"></a>
### 8.7. What is the difference between `onChange` and `onInput` in React forms?

**Interview Answer:**

React's `onChange` for text inputs generally fires as the user edits the value, unlike the traditional native change event that often fires on commit or blur. `onInput` is closer to the browser input event. For controlled React fields, `onChange` is the conventional API.

<a id="qa-08-008"></a>
### 8.8. How do you handle a form submit without refreshing the page?

**Interview Answer:**

Handle the form's `onSubmit` event, call `event.preventDefault()`, validate inputs and submit through a request or mutation. Track pending, success and error states. React 19 also supports function-valued form `action` props for Actions, which can handle submission without manual refresh prevention.

**Optional coding illustration:**
```jsx
function handleSubmit(e) { e.preventDefault(); save({ email }); }
<form onSubmit={handleSubmit}><button type="submit">Save</button></form>
```

*Added to improve practical form interview coverage.*

<a id="qa-08-009"></a>
### 8.9. How do you prevent a user from submitting the same form twice?

**Interview Answer:**

Track whether a submission is pending and disable or guard the submit action while it runs. Keep the guard robust against rapid repeated events. For important operations, use server-side idempotency keys or uniqueness constraints because disabling a button cannot prevent all duplicate requests.

*Added to improve practical form interview coverage.*

**Follow-up question:** Why is a disabled submit button not enough to prevent duplicate payments?

**Answer:** Requests can be retried, sent from another tab or issued directly. The server needs an idempotency mechanism or another authoritative duplicate guard.

<a id="qa-08-010"></a>
### 8.10. How do you show validation errors accessibly?

**Interview Answer:**

Render a clear text error near each invalid field, connect it using `aria-describedby`, and mark invalid controls with `aria-invalid`. Use meaningful labels and move focus to the error summary or first invalid field when appropriate. Do not rely on color alone to communicate errors.

*Added to improve practical form interview coverage.*

**Follow-up question:** Why should you not rely on red borders alone for errors?

**Answer:** Users may not perceive color differences, and screen readers need textual or semantic information. Provide clear messages linked to the relevant controls.

<a id="qa-08-011"></a>
### 8.11. How do you upload a file from a React form?

**Interview Answer:**

Use an `<input type="file">` and read selected `File` objects from its `files` property. Validate size/type for feedback and send the file with `FormData` or a signed upload URL. The server must independently validate uploads, enforce limits and handle security; do not manually set multipart boundaries.

*Added to improve practical form interview coverage.*

**Follow-up question:** Why should you not manually set the `Content-Type` boundary when sending `FormData` with fetch?

**Answer:** The browser generates the multipart boundary matching the body. Setting a conflicting header can make the server unable to parse the upload.

<a id="qa-08-012"></a>
### 8.12. How do you handle checkbox and select values in a controlled form?

**Interview Answer:**

For a checkbox, bind `checked` and read `event.target.checked`. For a select, bind `value` and read `event.target.value`; a multiple select requires collecting selected options. Keep state as the source of truth and convert input strings to the required domain type when necessary.

*Added to improve practical form interview coverage.*

<a id="qa-08-013"></a>
### 8.13. How would you handle dependent fields in a large form?

**Interview Answer:**

Identify dependencies between fields and derive available options or validation from the controlling field. Reset invalid dependent values deliberately when the parent changes. Use targeted subscriptions or local state to avoid re-rendering the entire form, and validate cross-field rules on the backend as well.

*Added to improve practical form interview coverage.*

**Follow-up question:** What should happen to a selected city when the country changes and that city is no longer valid?

**Answer:** Reset or validate the city selection, load options for the new country and avoid submitting the obsolete city value.

<a id="qa-08-014"></a>
### 8.14. How do you decide between a form library and ordinary React state?

**Interview Answer:**

Use ordinary state for small forms with a few independent fields. A form library becomes useful for many fields, complex validation, field arrays, touched/dirty tracking or reusable error handling. Evaluate integration and rendering cost rather than introducing a library solely for a simple form.

*Added to improve practical form interview coverage.*

---

<a id="section-09"></a>
## 9. Data Fetching & React Query/Suspense

*22 questions — [Back to contents](#contents)*

<a id="qa-09-001"></a>
### 9.1. How do you deduplicate identical simultaneous requests?

**Interview Answer:**

Deduplicate requests by using a stable query key and a shared in-flight Promise or query cache. TanStack Query and SWR coordinate matching requests so multiple consumers can reuse the result. Include every input affecting the resource in the key, and isolate user-specific data appropriately.

**Follow-up question:** What happens if two different resources accidentally share one query key?

**Answer:** They may reuse the same cache entry and display incorrect data. Include all parameters and scope that identify the returned resource in the key.

<a id="qa-09-002"></a>
### 9.2. How does the data-fetching process work with Suspense?

**Interview Answer:**

With a Suspense-compatible resource, reading unresolved data during render causes the component to suspend. The nearest Suspense boundary shows fallback UI until the resource resolves, then React retries rendering. Rejected resources reach an error boundary. Ordinary `useEffect` fetching does not automatically activate Suspense.

<a id="qa-09-003"></a>
### 9.3. How do staleTime and gcTime affect TanStack Query caching?

**Interview Answer:**

`staleTime` defines how long cached data is considered fresh before it becomes eligible for stale-data refetch policies. `gcTime` defines how long inactive queries remain cached before garbage collection. They control different concerns: freshness versus unused-cache lifetime. In TanStack Query v4, `gcTime` was called `cacheTime`.

**Version reference:** [TanStack Query useQuery reference](https://tanstack.com/query/latest/docs/framework/react/reference/functions/useQuery)

**Follow-up question:** Does data becoming stale automatically mean a request starts at that exact moment?

**Answer:** No. Staleness makes it eligible for configured refetch triggers. An interval, mount, focus event or explicit invalidation may initiate a request.

<a id="qa-09-004"></a>
### 9.4. How do SWR and TanStack Query compare for data fetching?

**Interview Answer:**

SWR and TanStack Query both handle server-state caching, deduplication and revalidation. SWR focuses on a simple stale-while-revalidate model; TanStack Query offers extensive query/mutation lifecycle, invalidation, pagination and cache configuration. Choose based on workflow complexity and framework integration.

<a id="qa-09-005"></a>
### 9.5. What are the patterns for data fetching in React?

**Interview Answer:**

Common patterns are framework route/server loaders, query libraries such as TanStack Query or SWR, and manual Effect-based requests for simple cases. Server Components can fetch on the server. Choose according to ownership, rendering requirements, caching and error handling; start independent requests in parallel to avoid waterfalls.

<a id="qa-09-006"></a>
### 9.6. What is `Suspense`? How does it work for data fetching?

**Interview Answer:**

Suspense displays fallback UI when a descendant cannot finish rendering because a supported resource is pending. For data fetching, use a framework or Suspense-enabled query API, or supported Promises read with `use`. React retries when data becomes available. It does not detect arbitrary fetch calls made in Effects.

<a id="qa-09-007"></a>
### 9.7. What is an optimistic update in TanStack Query, and how would you implement it?

**Interview Answer:**

For an optimistic TanStack Query mutation, cancel relevant outgoing refetches, snapshot cached data, update the cache in `onMutate`, restore or reconcile on error, and invalidate relevant queries on settlement. Consider concurrent mutations so one rollback does not overwrite another successful update.

**Follow-up question:** How can two simultaneous optimistic mutations complicate rollback?

**Answer:** Restoring a full old snapshot for one failed mutation can erase another successful change. Use scoped updates, mutation ordering or reconciliation to avoid overwriting unrelated changes.

<a id="qa-09-008"></a>
### 9.8. What is parallel data fetching in Server Components, and why does it matter?

**Interview Answer:**

In Server Components, start independent async operations before awaiting their results, for example with `Promise.all`. This avoids sequential network waterfalls and can reduce total latency. Use Suspense boundaries for independently revealable sections. Sequential fetching remains necessary when one request depends on another result.

**Follow-up question:** When is sequential fetching unavoidable?

**Answer:** When the second request requires information returned by the first, such as an ID or authorization result. Parallelize only truly independent operations.

<a id="qa-09-009"></a>
### 9.9. What is parallel vs sequential data fetching?

**Interview Answer:**

Parallel fetching starts independent requests together; sequential fetching waits for one before starting the next. Parallel work reduces total waiting time when resources are independent. Use sequential requests for genuine dependencies, and handle partial failures or concurrency limits where appropriate.

<a id="qa-09-010"></a>
### 9.10. What is prefetching in React Query? When would you use it?

**Interview Answer:**

Prefetching loads data into the query cache before a component needs it, such as when the user hovers over a likely next page. Use `queryClient.prefetchQuery` with the same key and query function as the consumer. Balance lower navigation latency against extra network and cache usage.

**Follow-up question:** Will a prefetched query necessarily make navigation request-free?

**Answer:** Not always. It depends on freshness, query keys, cache lifetime and refetch configuration. Prefetch using the same key and appropriate stale time.

<a id="qa-09-011"></a>
### 9.11. What is React Query (TanStack Query)?

**Interview Answer:**

TanStack Query, formerly React Query, is a server-state management library. It caches API data by query key and manages loading, errors, deduplication, refetching, mutations and invalidation. It reduces repetitive manual fetching code while keeping the backend as the authoritative source.

**Optional coding illustration:**
```jsx
const { data, isPending, error } = useQuery({
  queryKey: ['users'], queryFn: fetchUsers
});
```

<a id="qa-09-012"></a>
### 9.12. What is React Query's caching model?

**Interview Answer:**

TanStack Query stores query data under stable query keys and shares it across observers. `staleTime` controls freshness; `gcTime` controls removal of inactive queries. Stale queries may refetch on mount, window focus or reconnect according to configuration, not merely because a timer reached the stale threshold. Invalidations mark data stale.

**Follow-up question:** What is the difference between invalidating and removing a cached query?

**Answer:** Invalidation marks the data stale and may refetch it. Removal discards the cache entry, so future use may require loading from scratch.

<a id="qa-09-013"></a>
### 9.13. What is the difference between `isLoading` and `isFetching` in React Query?

**Interview Answer:**

`isFetching` indicates an active request, including background refetches. In TanStack Query v5, `isLoading` means the initial pending fetch is actually running (`isPending && isFetching`). A background refetch can set `isFetching` while existing data remains visible. Use the flags to distinguish initial loading from refreshing.

**Version reference:** [TanStack Query useQuery reference](https://tanstack.com/query/latest/docs/framework/react/reference/functions/useQuery)

**Follow-up question:** Should background refetching replace a visible table with a full-page loading spinner?

**Answer:** Usually no. Keep the cached table visible and show a subtle refreshing indicator, unless there is a reason the existing data cannot be displayed safely.

<a id="qa-09-014"></a>
### 9.14. What is the difference between a "query" and a "mutation" in React Query?

**Interview Answer:**

A query retrieves and caches server data, generally identified by a query key. A mutation creates, updates or deletes data and is triggered explicitly. Mutations can update or invalidate related query caches after success. Handle pending, error and reconciliation states for each operation.

<a id="qa-09-015"></a>
### 9.15. Why can Suspense boundaries be nested, and what determines which one catches a given suspension?

**Interview Answer:**

Suspense boundaries can be nested so independently loading parts of the UI have separate fallback experiences. A suspension is handled by the closest appropriate enclosing boundary. Boundary placement determines which content is replaced or preserved; use transitions when appropriate to avoid hiding already revealed UI.

<a id="qa-09-016"></a>
### 9.16. What is `useInfiniteQuery`? When is it used?

**Interview Answer:**

`useInfiniteQuery` manages a sequence of pages under one query key. It uses page parameters and functions such as `getNextPageParam`, exposing methods like `fetchNextPage`. It is useful for infinite scroll and load-more interfaces. Prevent duplicate requests and bound retained pages when necessary.

**Follow-up question:** How do you avoid requesting the next infinite-query page multiple times?

**Answer:** Check next-page availability and pending status, use a controlled observer or event handler, and avoid unnecessary overlapping calls.

<a id="qa-09-017"></a>
### 9.17. What is optimistic UI? How do you implement it?

**Interview Answer:**

Optimistic UI immediately displays an expected successful change before the server confirms it. Keep enough information to reconcile or roll back on failure, and update authoritative state after success. React's `useOptimistic` or a query library can help. Use caution for irreversible or high-impact operations.

<a id="qa-09-018"></a>
### 9.18. What is query invalidation? How do you trigger a refetch after a mutation?

**Interview Answer:**

Query invalidation marks selected cached data as stale so it can be refreshed. In TanStack Query, call `queryClient.invalidateQueries({ queryKey: [...] })` after a mutation affecting that resource. Active queries normally refetch according to configuration. Invalidate precise keys rather than clearing unrelated data.

<a id="qa-09-019"></a>
### 9.19. How do you cancel a query automatically when its component unmounts?

**Interview Answer:**

TanStack Query passes an `AbortSignal` to the query function. Forward it to `fetch` or a compatible client so the library can cancel obsolete work when appropriate. By default, an unused query's Promise may still resolve and populate the cache if the signal is not consumed. Avoid assuming every unmount cancels a request.

**Version reference:** [TanStack Query cancellation](https://tanstack.com/query/latest/docs/framework/react/guides/query-cancellation)

**Follow-up question:** Why might a query complete after the component unmounts?

**Answer:** A query library may keep the request running so its result can populate the cache. Consume the provided abort signal when cancellation is required.

<a id="qa-09-020"></a>
### 9.20. How does React prioritize work with its Scheduler?

**Interview Answer:**

React's Scheduler and internal priority mechanisms help organize work so urgent interactions can take precedence over non-urgent rendering. Concurrent rendering may yield or restart lower-priority work. React cannot interrupt arbitrary long synchronous JavaScript functions, so expensive computation still needs algorithmic or worker-based optimization.

<a id="qa-09-021"></a>
### 9.21. What does it mean for a component to "suspend"? What triggers it?

**Interview Answer:**

A component suspends when rendering reads a supported resource that is not ready, such as a lazy component or pending Promise through `use`. React displays the nearest Suspense fallback where appropriate and retries when the resource resolves. Suspension is distinct from an ordinary thrown error.

<a id="qa-09-022"></a>
### 9.22. What is SWR?

**Interview Answer:**

SWR is a React data-fetching library based on stale-while-revalidate caching. It can display cached data quickly, then revalidate in the background, while providing request deduplication, loading/error state and mutation helpers. It is useful for server data that needs to stay reasonably current.

---

<a id="section-10"></a>
## 10. React 18/19, Concurrent Features

*22 questions — [Back to contents](#contents)*

<a id="qa-10-001"></a>
### 10.1. How would you ensure a React app performs well at 100k concurrent users?

**Interview Answer:**

A React client does not directly handle 100,000 concurrent server connections; design the whole delivery system. Serve static assets via CDN, scale SSR/API services, cache appropriately, reduce bundle size and use pagination/virtualization. Load-test backend throughput and measure real-user frontend latency, errors and Core Web Vitals.

<a id="qa-10-002"></a>
### 10.2. Is it possible to prevent automatic batching?

**Interview Answer:**

React 18 modern roots automatically batch many updates. `flushSync` can force specific updates to commit synchronously when immediate DOM access is required. It should be rare because it can hurt performance and interfere with scheduling. Prefer normal batching and read updated UI at the appropriate commit phase.

<a id="qa-10-003"></a>
### 10.3. What are React 19 Actions?

**Interview Answer:**

React 19 Actions are async-capable operations integrated with transitions and pending UI, especially form submissions and mutations. Function-valued form actions, `useActionState` and `useOptimistic` help coordinate feedback and results. Actions do not inherently run on the server; Server Functions require framework support.

**Follow-up question:** Is every React Action a Server Action?

**Answer:** No. An Action can run client-side. Server Actions are framework-supported Server Functions used to execute mutations on the server.

<a id="qa-10-004"></a>
### 10.4. What are Server Actions (React 19 / Next.js)?

**Interview Answer:**

Server Actions are Server Functions used as actions, allowing a supported React framework such as Next.js to invoke server-side mutation logic from UI. Use them for operations such as saving a form and revalidating data. Validate every input and enforce authentication/authorization because clients can invoke them through requests.

**Follow-up question:** Should a Server Action trust an ID received from a hidden form field?

**Answer:** No. Hidden fields are client-controlled. Validate the input and verify the authenticated user's permission for that specific resource on the server.

<a id="qa-10-005"></a>
### 10.5. What are the most important React 19 features?

**Interview Answer:**

React 19 introduced Actions, form Actions, `useActionState`, `useOptimistic`, `use()` for supported resources, ref-as-prop for function components, and improved document metadata/resource handling and hydration diagnostics. Server Component capabilities depend on framework integration. Distinguish React 19 APIs from features added in later minor releases.

**Optional coding illustration:**
```jsx
const [state, formAction, isPending] = useActionState(saveProfile, { error: null });
<form action={formAction}><input name="name" /><button disabled={isPending}>Save</button></form>
```

**Follow-up question:** What did React 19.2 add beyond the original React 19.0 release?

**Answer:** Examples include `useEffectEvent` and the `<Activity>` API. Check the installed minor version rather than assuming all React 19.x APIs exist in 19.0.

<a id="qa-10-006"></a>
### 10.6. What is Concurrent Rendering?

**Interview Answer:**

Concurrent rendering lets React prepare rendering work in an interruptible way, prioritize urgent updates and discard outdated unfinished work. It improves responsiveness for expensive non-urgent UI updates. React still commits completed changes consistently; it does not mean component JavaScript runs simultaneously on multiple threads.

**Follow-up question:** Does concurrent rendering make two components execute JavaScript in parallel?

**Answer:** Not inherently. React can interrupt and prioritize work, but browser component JavaScript normally runs on the same main thread.

<a id="qa-10-007"></a>
### 10.7. What is concurrent rendering? When does it help vs hurt?

**Interview Answer:**

Concurrent rendering is useful when expensive non-urgent rendering competes with urgent interactions, such as filtering a large list while typing. React can interrupt or restart the work. It adds complexity if code assumes renders run exactly once or performs side effects during render. It does not accelerate blocking calculations or network requests automatically.

<a id="qa-10-008"></a>
### 10.8. What is streaming SSR and how does React 18+ improve it?

**Interview Answer:**

Streaming SSR sends HTML progressively rather than waiting for the complete page. React 18 streaming APIs and Suspense let the server send a shell and reveal slower sections when ready; hydration can prioritize useful interactions. It improves progressive loading but requires appropriate server/framework and error handling.

**Follow-up question:** Can an SSR fallback be visible while client JavaScript is still loading?

**Answer:** Yes. Streamed HTML can show a shell and Suspense fallbacks before all interactive JavaScript has loaded and hydrated.

<a id="qa-10-009"></a>
### 10.9. How does concurrent rendering help React prioritize updates?

**Interview Answer:**

Concurrent rendering allows React to distinguish urgent work, such as input updates, from non-urgent transition work. Lower-priority rendering can yield or restart when urgent work arrives, keeping the UI responsive. The browser main thread remains limited; long synchronous calculations still block it.

<a id="qa-10-010"></a>
### 10.10. What is the "two render passes" behavior you might see in React 18 Strict Mode, and why doesn't it indicate a bug by itself?

**Interview Answer:**

Strict Mode intentionally calls certain rendering logic an extra time in development to detect impure code. It can also test Effect and ref setup/cleanup. This is not evidence that production always renders twice. Fix impure operations and missing cleanup instead of relying on the exact number of calls.

**Follow-up question:** What is a good test for an Effect's Strict Mode safety?

**Answer:** Check that setup followed by cleanup followed by setup leaves exactly one live subscription or resource and no leaked work.

<a id="qa-10-011"></a>
### 10.11. What are Server Actions, and when would you use them?

**Interview Answer:**

Use Server Actions in a framework that supports Server Functions when a UI needs to perform server-side mutations, such as saving a profile or submitting a form. They can integrate with pending UI and data revalidation. Treat them as remotely callable endpoints: validate inputs and check permissions on every invocation.

<a id="qa-10-012"></a>
### 10.12. What is the difference between async mode and concurrent mode?

**Interview Answer:**

Async Mode was an early name for React's work on asynchronous and interruptible rendering. Modern React exposes concurrent rendering through modern roots and features such as transitions and Suspense rather than a separate application-wide mode called Async Mode. Recognize the terminology when reading old documentation.

<a id="qa-10-013"></a>
### 10.13. What are the key features introduced in React 18?

**Interview Answer:**

React 18 introduced modern root APIs (`createRoot`, `hydrateRoot`), automatic batching, transitions, `useDeferredValue`, `useId`, `useSyncExternalStore` and enhanced Suspense/streaming SSR. Concurrent rendering enabled more flexible scheduling. New capabilities are associated with the modern root and relevant APIs.

<a id="qa-10-014"></a>
### 10.14. How does React Compiler preserve the behavior of components?

**Interview Answer:**

React Compiler analyzes React code and inserts memoization only where it can preserve the semantics of components and Hooks. It relies on React's purity and immutability rules and skips unsupported patterns when needed. It optimizes rendering, not arbitrary side effects or all application bottlenecks.

<a id="qa-10-015"></a>
### 10.15. When can concurrent rendering add complexity instead of improving performance?

**Interview Answer:**

Concurrent rendering adds complexity when components assume render executes exactly once, mutate shared state during render, or read external stores inconsistently. Keep rendering pure, use correct subscriptions and cleanup, and test transitions and Suspense boundaries. Simple interactions may not benefit from extra transition logic.

<a id="qa-10-016"></a>
### 10.16. Can I use JavaScript urls in react16.9?

**Interview Answer:**

React 16.9 warned about dangerous `javascript:` URLs as part of its security changes. Modern React blocks such URLs in relevant DOM attributes. Regardless of version, never use a `javascript:` URL for application actions; use a button or safe event handler and validate untrusted URL schemes.

<a id="qa-10-017"></a>
### 10.17. Is there a functional-component equivalent of error boundaries?

**Interview Answer:**

React does not provide a built-in Hook that turns an ordinary function component into a native Error Boundary. Use a class component implementing error-boundary lifecycle methods or a library such as `react-error-boundary`. Frameworks may expose function-based fallback APIs backed by boundaries internally.

<a id="qa-10-018"></a>
### 10.18. What is `startTransition`?

**Interview Answer:**

`startTransition` marks synchronous state updates inside its callback as non-urgent transition updates. React can interrupt their rendering for more urgent work. Use it for expensive view changes, not the controlled input's own value. Updates after an `await` may need another transition wrapper depending on the API/version.

**Follow-up question:** Can a transition control the value of a text input directly?

**Answer:** No, controlled input updates should be urgent. Transition the expensive derived view or use a deferred value instead.

<a id="qa-10-019"></a>
### 10.19. How does React break rendering into work units and schedule them?

**Interview Answer:**

Fiber represents rendering as units of work. React uses internal priority lanes and scheduling to decide which work to process and whether lower-priority rendering can yield or restart. The final commit applies completed changes. Exact scheduling algorithms are implementation details, not public guarantees.

<a id="qa-10-020"></a>
### 10.20. Are custom DOM attributes supported in React v16?

**Interview Answer:**

React 16 began passing many unknown/custom DOM attributes through to the DOM rather than maintaining a narrow whitelist. Use valid standard, `data-*` or `aria-*` attributes and avoid leaking internal component props. Custom elements and property/event handling have additional version-specific behavior, including improvements in React 19.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-10-021"></a>
### 10.21. Can you explain batching in React 18 vs React 17?

**Interview Answer:**

React 17 primarily batched updates inside React event handlers. React 18 with a modern root extends automatic batching to promises, timeouts and native event handlers in many cases. Batching reduces rendering work but does not make state variables update immediately. Use functional updaters for previous-state calculations.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

**Follow-up question:** Can `setCount(c => c + 1)` twice be batched and still increment twice?

**Answer:** Yes. React can batch the rendering but applies updater functions in queue order, so both increments are retained.

<a id="qa-10-022"></a>
### 10.22. What is the behavior of uncaught errors in React 16?

**Interview Answer:**

React 16 introduced Error Boundaries and changed uncaught rendering error behavior: without a suitable boundary, React may unmount the affected root instead of leaving potentially corrupted UI. Place boundaries around meaningful sections and report failures. Event-handler and ordinary async errors still need separate handling.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-11"></a>
## 11. SSR, Next.js & Server Components

*39 questions — [Back to contents](#contents)*

<a id="qa-11-001"></a>
### 11.1. Can you explain browser downloads the JS bundle (hydration)?

**Interview Answer:**

With SSR, the browser first receives server-rendered HTML, which can display before the application JavaScript loads. When the bundle executes, React hydrates the existing HTML, associating it with the client component tree and attaching interactivity. The initial server and client output should match to avoid hydration errors.

<a id="qa-11-002"></a>
### 11.2. How do environment variables work differently between server and client code in Next.js?

**Interview Answer:**

Next.js server code can access server-only environment variables. Values with `NEXT_PUBLIC_` are typically inlined into client bundles at build time and are public. Never place secrets in client code or send them in props. Keep sensitive configuration server-side and distinguish build-time from runtime configuration.

**Follow-up question:** If a server environment variable is passed as a prop to a Client Component, is it still secret?

**Answer:** No. Values serialized to the browser can be inspected, regardless of the original environment variable's name or server-only location.

<a id="qa-11-003"></a>
### 11.3. How do you fetch data in the App Router?

**Interview Answer:**

App Router Server Components can be async and fetch data directly on the server, including through database or service APIs. Start independent requests in parallel and choose caching/revalidation explicitly for the installed Next.js version. Client Components use suitable Hooks or query libraries for client-side data. Use loading/error boundaries where helpful.

**Follow-up question:** Can user-specific data be cached globally on the server?

**Answer:** Only if cache isolation and authorization are designed correctly. Prefer request-scoped data or a cache keyed by the correct user or tenant identity when appropriate.

<a id="qa-11-004"></a>
### 11.4. How does Next.js handle image optimization?

**Interview Answer:**

Next.js `Image` supports optimized image delivery, responsive sizes and lazy loading where appropriate. Specify dimensions or a correctly sized fill container to reserve space and configure allowed remote image sources. Prioritize the actual LCP image and use appropriate sizes; image optimization depends on the deployment configuration.

**Follow-up question:** Why specify dimensions or an aspect ratio for images?

**Answer:** It reserves layout space before the image arrives, reducing cumulative layout shift. The rendered dimensions and responsive sizes also help select an appropriate image resource.

<a id="qa-11-005"></a>
### 11.5. How would you implement Server-Side Rendering (SSR) for a React application? When to use SSR, SSG, ISR?

**Interview Answer:**

Use SSR for request-time data, SSG for pages that can be generated at build time, and ISR for static pages that need periodic or on-demand regeneration. A framework such as Next.js handles routing, server rendering and hydration. Choose according to freshness, personalization, latency and infrastructure cost.

| Strategy | When I would choose it |
|---|---|
| SSR | Request-specific or frequently changing content |
| SSG | Content that can be generated ahead of time, such as documentation |
| ISR | Cacheable pages that need periodic or on-demand regeneration |

I choose the strategy based on freshness, personalization, SEO, caching and infrastructure cost. SSR is not automatically faster in every situation.

**Follow-up question:** Which rendering strategy suits a public product catalog updated every hour?

**Answer:** A cacheable static or incrementally revalidated page can work well if the freshness requirement permits it. Use request-time rendering for personalized or immediately changing information.

<a id="qa-11-006"></a>
### 11.6. Can you explain server Action vs API route?

**Interview Answer:**

A Server Action is a framework-integrated Server Function typically used for UI mutations, with support for form submission and revalidation. An API route or Route Handler exposes an explicit HTTP endpoint useful for other clients, integrations or custom request/response behavior. Both require authentication, authorization and input validation.

**Follow-up question:** When should you prefer an HTTP API endpoint over a Server Action?

**Answer:** When external clients, mobile apps or integrations need a documented HTTP interface, or when custom request/response semantics are important.

<a id="qa-11-007"></a>
### 11.7. Can you explain rSC vs SSR – what's the difference?

**Interview Answer:**

SSR produces HTML on the server for initial display, and interactive client components may then hydrate. React Server Components execute on the server and send a serialized representation of their output rather than shipping their component implementation to the client. They can be used together; RSC reduces client JavaScript, while SSR supplies initial HTML.

**Follow-up question:** Can a Client Component be rendered to HTML on the server?

**Answer:** Yes. A framework may pre-render it for the initial HTML, then hydrate it in the browser. Client Component does not mean client-only rendering.

<a id="qa-11-008"></a>
### 11.8. How would you load feature flags on the server in a Next.js app?

**Interview Answer:**

Resolve feature flags on the server using appropriate request identity and configuration, and pass only safe flag results to Client Components. Ensure user-specific decisions do not leak through shared caches. Use consistent server/client values to avoid hydration flicker. Enforce security permissions independently of feature flags.

<a id="qa-11-009"></a>
### 11.9. Can you explain sSR vs SSG vs ISR?

**Interview Answer:**

SSR renders content per request, SSG produces static HTML at build time, and ISR regenerates static content after a configured interval or explicit revalidation. SSR suits personalized or frequently changing pages; SSG suits stable content; ISR balances freshness and cacheable delivery. Actual caching behavior depends on framework configuration.

<a id="qa-11-010"></a>
### 11.10. What is streaming SSR? How does `Suspense` enable it?

**Interview Answer:**

Streaming SSR sends the initial HTML shell before every data dependency is ready. Suspense boundaries can show fallback content and later stream the completed sections. React's streaming APIs and framework integration coordinate the HTML and hydration. This improves progressive rendering without making the underlying requests faster.

<a id="qa-11-011"></a>
### 11.11. What are the differences between page router and app router in nextjs?

**Interview Answer:**

The Pages Router uses the `pages/` directory and APIs such as `getServerSideProps` and `getStaticProps`. The App Router uses `app/`, nested layouts, Server Components by default, loading/error conventions and Server Functions. Choose according to application requirements and migration constraints; caching behavior is version-specific.

<a id="qa-11-012"></a>
### 11.12. What is "hydration cost" in SSR apps, and how do you reduce it?

**Interview Answer:**

Hydration cost is the client JavaScript download, parsing, execution and React work needed to make server-rendered UI interactive. Reduce it by keeping non-interactive work in Server Components, limiting client boundaries and bundle size, and splitting or deferring costly features. Measure actual interaction responsiveness, not only initial HTML speed.

**Follow-up question:** Does reducing JavaScript bundle size automatically eliminate hydration cost?

**Answer:** No. Hydration also involves component execution, reconciliation and attaching interactivity. Reduce unnecessary client boundaries and measure the actual work.

<a id="qa-11-013"></a>
### 11.13. What is hydration?

**Interview Answer:**

Hydration is the process of connecting React to existing server-rendered HTML so the page becomes interactive without recreating all of its DOM. React uses `hydrateRoot` for this in React DOM. Initial server and client output should match; otherwise hydration warnings or recovery work can occur.

**Optional coding illustration:**
```jsx
// Client entry point for server-rendered markup:
hydrateRoot(document.getElementById('root'), <App />);
```

<a id="qa-11-014"></a>
### 11.14. What is hydration? How do hydration mismatches occur?

**Interview Answer:**

A hydration mismatch occurs when the client's initial render differs from server-generated HTML. Common causes include browser-only values, random numbers, time zones, invalid HTML and inconsistent data. Use deterministic initial output, defer browser-specific behavior to client Effects, and ensure server/client data and component structure agree.

**Follow-up question:** Why can rendering `new Date().toLocaleString()` cause a hydration mismatch?

**Answer:** The server and browser may use different clocks, locales or time zones. Use a deterministic initial value or format client-specific output after hydration.

<a id="qa-11-015"></a>
### 11.15. What is request middleware in Next.js, and when would you use it?

**Interview Answer:**

Next.js request middleware (called Proxy in Next.js 16) can run before a request reaches a matched route, supporting redirects, rewrites and request-level decisions. Keep it lightweight and use version-appropriate APIs. It can help route users but should not replace authorization inside server-side data access or mutation handlers.

**Version reference:** [Next.js Proxy](https://nextjs.org/docs/app/getting-started/proxy)

**Follow-up question:** Is a middleware or Proxy redirect sufficient to secure an administrative Server Action?

**Answer:** No. Authorize each action and data operation itself, since requests may reach those endpoints directly or through different paths.

<a id="qa-11-016"></a>
### 11.16. What is ReactDOMServer?

**Interview Answer:**

`react-dom/server` provides React APIs for rendering component trees to HTML on the server. Examples include `renderToString` and streaming APIs `renderToPipeableStream` for Node.js and `renderToReadableStream` for Web Streams environments. Interactive output normally needs hydration on the client.

<a id="qa-11-017"></a>
### 11.17. What is server-side rendering (SSR), and how does it differ from client-side rendering?

**Interview Answer:**

SSR generates initial HTML on the server and sends it to the browser; CSR generates the main UI after JavaScript loads on the client. SSR can improve initial content visibility and discoverability but increases server work and introduces hydration concerns. CSR can be appropriate for internal interactive applications.

<a id="qa-11-018"></a>
### 11.18. What is the "FOUC" (flash of unstyled content) risk with runtime CSS-in-JS in SSR, and how is it mitigated?

**Interview Answer:**

FOUC occurs when HTML appears before required styles are applied. For runtime CSS-in-JS with SSR, use the library's framework-compatible server style collection and insertion mechanism, and ensure consistent server/client style generation. Build-time CSS or CSS Modules can reduce runtime injection needs.

<a id="qa-11-019"></a>
### 11.19. What is the difference between a dynamic and a static route segment caching behavior in the App Router?

**Interview Answer:**

Static route output can be generated and reused when its data and configuration permit caching; dynamic routes depend on request-time information and render accordingly. In Next.js App Router, data caching and route-output caching are related but distinct. Choose explicit cache/revalidation settings and check the installed version, including Cache Components behavior.

**Version reference:** [Next.js Cache Components](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents) · [Previous caching model](https://nextjs.org/docs/app/guides/caching-without-cache-components)

**Follow-up question:** What is the difference between caching fetched data and caching rendered route output?

**Answer:** Data caching reuses resource results; route-output caching reuses generated UI or route payloads. They may have separate lifetimes, so configure invalidation according to the framework's caching model.

<a id="qa-11-020"></a>
### 11.20. What is the Next.js App Router, and how does it differ from the Page Router?

**Interview Answer:**

The App Router is Next.js's routing architecture based on the `app/` directory. It supports nested layouts, Server Components by default, route-level loading/error files and integrated server data/mutations. The Pages Router uses `pages/` and traditional page-level data APIs. They can coexist during migration.

<a id="qa-11-021"></a>
### 11.21. What is the security consideration around React Server Components and passing data from server to client?

**Interview Answer:**

Server Component implementation and server-only variables do not normally enter the client bundle, but any sensitive data serialized in output or passed to Client Components can reach the browser. Authorize access on the server, return minimal data, and use server-only module boundaries. Never assume server execution alone prevents disclosure.

<a id="qa-11-022"></a>
### 11.22. When to use client and server components?

**Interview Answer:**

Use Server Components for non-interactive rendering, server-side data access and reducing client JavaScript. Use Client Components for state, Effects, browser APIs and event handlers. Place client boundaries as narrowly as practical, and pass serializable data or supported Server Function references between them.

**Version reference:** [Next.js Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)

**Follow-up question:** Can a Server Component pass another Server Component as children to a Client Component?

**Answer:** Yes, with supported framework composition. The server can render the child and pass its output as a prop without the client module importing server-only code.

<a id="qa-11-023"></a>
### 11.23. How are React Server Components different from Client Components?

**Interview Answer:**

Server Components execute on the server and can directly access server-only resources; they cannot use client state or ordinary browser Effects. Client Components support interactivity and may be pre-rendered on the server before hydration. Their implementation ships to the browser. Choose boundaries according to data access and interactivity.

<a id="qa-11-024"></a>
### 11.24. What is the difference between `next/link` prefetching and a manual `router.prefetch()` call?

**Interview Answer:**

Next.js `Link` can automatically prefetch eligible routes according to framework behavior and configuration. `router.prefetch()` explicitly requests a route in advance, useful for predicted navigation or custom interactions. Avoid prefetching every destination indiscriminately; production behavior and cache lifetime vary by version and route type.

<a id="qa-11-025"></a>
### 11.25. How do you prevent waterfall requests in a component tree?

**Interview Answer:**

Avoid a waterfall by starting independent requests together, moving fetching to route/server boundaries, using shared query caches and prefetching likely data. Await sequentially only when results truly depend on each other. Suspense boundaries can progressively reveal independent parts while requests are running.

**Follow-up question:** How do Suspense boundaries improve an independent data section's loading experience?

**Answer:** The surrounding content can become visible while that section waits. Boundaries allow progressive reveal without requiring every request to finish before displaying the whole page.

<a id="qa-11-026"></a>
### 11.26. Is it possible to use async/await in plain React?

**Interview Answer:**

Yes. JavaScript async/await works in event handlers, request functions and inner functions called from Effects. Do not make ordinary client function components or Effect setup functions async. Supported Server Components can be async and await data directly. Handle errors and obsolete requests appropriately.

<a id="qa-11-027"></a>
### 11.27. What are Next.js `loading.js` and `error.js`?

**Interview Answer:**

`loading.js` or `loading.tsx` defines a route segment's loading UI using a Suspense boundary. `error.js` or `error.tsx` defines an error fallback for supported descendant failures and must be a Client Component. Boundary placement matters; an error file does not catch all failures in its own segment layout.

**Follow-up question:** Can a segment's `error.js` catch an error in its own `layout.js`?

**Answer:** Generally not, because that layout is outside its segment error boundary. Place a suitable boundary higher in the route hierarchy.

<a id="qa-11-028"></a>
### 11.28. What are React Server Components (RSC)?

**Interview Answer:**

React Server Components run on the server and return serialized React output that can include Client Component references. They can access server-side data without exposing their implementation to the browser and reduce client JavaScript. They do not support client-only Hooks or event handlers and are integrated through supporting frameworks.

<a id="qa-11-029"></a>
### 11.29. What is `getStaticPaths` (Pages Router)? When is it needed?

**Interview Answer:**

In the Next.js Pages Router, `getStaticPaths` defines which dynamic route paths should be generated for a page using `getStaticProps`. The fallback setting controls paths not generated initially. In the App Router, `generateStaticParams` is the related API. Use dynamic generation when the complete set of paths is too large or changes often.

<a id="qa-11-030"></a>
### 11.30. What is ISR (Incremental Static Regeneration)?

**Interview Answer:**

Incremental Static Regeneration allows static pages or cached content to be regenerated after deployment using a time-based or on-demand revalidation policy. It combines cacheable delivery with fresher content without rebuilding everything. Configure freshness and failure behavior according to the framework and avoid caching personalized content globally.

**Follow-up question:** What happens if regenerating a static page fails?

**Answer:** Many ISR implementations keep the last successfully generated output and retry regeneration later. Check the framework's exact failure and cache behavior.

<a id="qa-11-031"></a>
### 11.31. What is NextJS and major features of it?

**Interview Answer:**

Next.js is a React framework that provides routing, server rendering, static generation, streaming, Server Component integration, data fetching and server-side endpoints. It also offers tooling for images, fonts and production builds. Use it when integrated full-stack or server-rendering capabilities fit the application, rather than needing only a client SPA.

<a id="qa-11-032"></a>
### 11.32. What is selective hydration? Why does it matter?

**Interview Answer:**

Selective hydration lets React prioritize hydrating parts of server-rendered content, especially Suspense boundaries relevant to user interaction, rather than treating the whole page as one blocking task. It works with streaming and concurrent rendering. It can improve responsiveness but still requires controlling client bundle and hydration costs.

<a id="qa-11-033"></a>
### 11.33. What is SSG (Static Site Generation)?

**Interview Answer:**

Static Site Generation generates HTML ahead of requests, typically at build time, and serves it from a CDN or static host. It is useful for documentation, marketing pages and stable content because requests need little server rendering. Content changes require regeneration, a new build or a revalidation mechanism.

<a id="qa-11-034"></a>
### 11.34. What is streaming SSR?

**Interview Answer:**

Streaming SSR sends HTML progressively as parts of the page become ready. The server can send a shell and loading fallbacks early, then stream slower Suspense sections later. It improves time to visible content for independent data dependencies. The client still hydrates interactive parts.

<a id="qa-11-035"></a>
### 11.35. What does the "use client" directive mean in Next.js?

**Interview Answer:**

`'use client'` marks a module as a Client Component entry point, allowing state, Effects, browser APIs and event handlers. Its imported client dependency graph can enter the browser bundle. Client Components can still be server pre-rendered for initial HTML. Keep the boundary small and never import server-only secrets into it.

**Follow-up question:** Does every file containing a Client Component need `'use client'`?

**Answer:** No. The directive establishes a client entry boundary, and its client imports become part of the client module graph. Use it where server code needs to import a client entry point.

<a id="qa-11-036"></a>
### 11.36. What is the `use server` directive (Next.js Server Actions)?

**Interview Answer:**

`'use server'` marks supported async functions or a module's exported async functions as Server Functions that can be invoked through the framework. They execute on the server and can perform mutations or secure data access. Validate and authorize every call; the directive does not automatically restrict who can invoke an exported action.

**Follow-up question:** Does the `'use server'` directive automatically authenticate users?

**Answer:** No. It marks supported server-executed functions; authentication, authorization and input validation are still application responsibilities.

<a id="qa-11-037"></a>
### 11.37. What is the risk of putting sensitive logic/secrets in a Client Component by mistake?

**Interview Answer:**

Client Component code and its exposed configuration can be delivered to the browser, where users can inspect it. Never import private credentials, privileged business logic or unrestricted database clients into that graph. Keep sensitive operations server-side, authorize each request, and send only the minimum data the UI needs.

<a id="qa-11-038"></a>
### 11.38. How would you implement server-side rendering for a React application?

**Interview Answer:**

Use a framework such as Next.js or configure server rendering with React DOM's server APIs. Resolve request data, render HTML on the server, serve it with the client bundle and call `hydrateRoot` on the matching markup. Handle routing, streaming, serialization, caching and errors safely; avoid leaking user data between requests.

<a id="qa-11-039"></a>
### 11.39. What replaced ReactDOMServer.renderToNodeStream for streaming SSR?

**Interview Answer:**

`renderToNodeStream` was replaced by React's modern streaming SSR APIs: `renderToPipeableStream` for Node.js streams and `renderToReadableStream` for Web Streams environments. They integrate with Suspense and progressive rendering. Use the appropriate API for the runtime or let a framework manage it.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-12"></a>
## 12. Error Handling & Error Boundaries

*16 questions — [Back to contents](#contents)*

<a id="qa-12-001"></a>
### 12.1. Which types of errors are caught by a React error boundary?

**Interview Answer:**

An Error Boundary catches errors while rendering descendant components and in supported descendant lifecycle/commit work. It displays a fallback instead of leaving the subtree broken. It does not generally catch its own errors, ordinary event-handler errors, async callbacks or server-rendering failures; these require separate handling.

**Follow-up question:** Where should you handle errors from an ordinary async click handler?

**Answer:** Catch the rejected operation in the handler or mutation abstraction, show a meaningful error state and report failures as needed.

<a id="qa-12-002"></a>
### 12.2. How do you create an error boundary?

**Interview Answer:**

Create a class component with state indicating an error, implement `static getDerivedStateFromError` to choose fallback UI, and optionally `componentDidCatch` to log details. Render children when healthy and fallback content when an error occurs. Function-based applications can use a library such as `react-error-boundary`.

**Optional coding illustration:**
```jsx
class ErrorBoundary extends React.Component {
  state = { failed: false };
  static getDerivedStateFromError() { return { failed: true }; }
  render() { return this.state.failed ? <p>Something went wrong</p> : this.props.children; }
}
```

**Follow-up question:** Why should error reporting not happen in `getDerivedStateFromError`?

**Answer:** It runs as part of rendering and should remain pure. `componentDidCatch` is intended for reporting after the error is captured.

<a id="qa-12-003"></a>
### 12.3. How do you log errors caught by an Error Boundary to a monitoring service (e.g., Sentry)?

**Interview Answer:**

Use `componentDidCatch(error, info)` or a boundary library's error callback to report the error and component stack to monitoring. Include relevant release, route and correlation metadata while redacting sensitive data. Prevent repeated noisy reports and ensure logging failures do not break the fallback UI.

<a id="qa-12-004"></a>
### 12.4. How do you reset an Error Boundary after the user retries (e.g., clicking "Try again")?

**Interview Answer:**

Reset the boundary's error state through a retry callback or a library's `resetErrorBoundary`, after addressing the cause such as stale data. Changing the boundary's key can also remount the subtree, but resets its state. Retrying without correcting the underlying error may immediately show the fallback again.

**Follow-up question:** Why can clicking Retry immediately show the same fallback again?

**Answer:** Resetting the boundary does not automatically fix the underlying invalid data or failed resource. Repair or reload the dependency before attempting the same render.

<a id="qa-12-005"></a>
### 12.5. How do you test error boundaries?

**Interview Answer:**

Render a component that deliberately throws inside a boundary, then assert that the fallback appears. Test the normal children and retry behavior as well, and verify reporting when appropriate. Use React Testing Library and handle expected console error output without masking unrelated failures.

<a id="qa-12-006"></a>
### 12.6. What are the methods invoked during error handling?

**Interview Answer:**

`getDerivedStateFromError(error)` is a static lifecycle method used to update state for fallback rendering. `componentDidCatch(error, info)` runs for reporting or other supported side effects. These methods define the native class Error Boundary mechanism. They handle descendant failures, not arbitrary errors everywhere in the application.

<a id="qa-12-007"></a>
### 12.7. What is an Error Boundary? What errors does it NOT catch?

**Interview Answer:**

An Error Boundary isolates descendant rendering failures and displays fallback UI. Native boundaries are class components; function-based apps can use a boundary library. They do not generally catch errors in ordinary event handlers, asynchronous callbacks, server rendering or the boundary itself. Handle these cases at their appropriate layer.

**Follow-up question:** Which boundary catches an error thrown by another boundary's fallback UI?

**Answer:** An enclosing boundary may catch it. A boundary cannot catch an error thrown by its own rendering or fallback.

<a id="qa-12-008"></a>
### 12.8. What is the benefit of component stack trace from error boundary?

**Interview Answer:**

The component stack shows the React component hierarchy involved in a rendering failure, helping locate the failing subtree even when a JavaScript stack is difficult to interpret. Log both the error and component stack, along with release information and appropriate source maps, while protecting sensitive data.

<a id="qa-12-009"></a>
### 12.9. What is the difference between a recoverable and an unrecoverable error in a React app's error-handling strategy?

**Interview Answer:**

A recoverable error allows a user to retry or continue, such as a temporary request failure. Show local error feedback and preserve unrelated UI. An unrecoverable failure may require a boundary fallback, resetting corrupted state or reloading the application. Choose recovery based on whether continuing is safe and meaningful.

<a id="qa-12-010"></a>
### 12.10. Why can't a single top-level Error Boundary be a complete error-handling strategy?

**Interview Answer:**

A root boundary is a last-resort fallback, but a small widget failure could then replace the whole application. Place boundaries at meaningful route or feature boundaries to isolate failures. Handle request errors, event-handler failures and global monitoring separately because boundaries do not catch all error types.

**Follow-up question:** How would you isolate a dashboard chart failure while keeping the sidebar usable?

**Answer:** Wrap the chart or independent dashboard region in its own boundary, with a local fallback and retry. Retain a root boundary for uncaught failures elsewhere.

<a id="qa-12-011"></a>
### 12.11. Can you describe about componentDidCatch lifecycle method signature?

**Interview Answer:**

`componentDidCatch(error, info)` receives the thrown error and an object containing the React component stack. It runs when an Error Boundary catches a descendant failure and is useful for reporting. Use `getDerivedStateFromError` for fallback state; avoid logging private user data unnecessarily.

<a id="qa-12-012"></a>
### 12.12. What is global error monitoring in React apps?

**Interview Answer:**

Global monitoring captures frontend failures using boundary reporting, root error callbacks where supported, browser `error`/`unhandledrejection` listeners and request instrumentation. Include release and correlation metadata, redact secrets, and define alerts. It complements, rather than replaces, local user-visible error handling.

**Follow-up question:** What should be excluded from an error-monitoring payload?

**Answer:** Secrets, tokens, sensitive form contents and unnecessary personal data. Send only the context needed to diagnose the problem.

<a id="qa-12-013"></a>
### 12.13. What is the purpose of getDerivedStateFromError?

**Interview Answer:**

`getDerivedStateFromError` is a static class lifecycle method that receives a descendant error and returns state used to render fallback UI. It must remain pure because it runs as part of rendering. Use `componentDidCatch` for logging or other side effects.

<a id="qa-12-014"></a>
### 12.14. What is the proper placement for error boundaries?

**Interview Answer:**

Place Error Boundaries around independent features, routes or widgets where a fallback can meaningfully replace the failed subtree. Keep a top-level boundary as a final safety net. Avoid wrapping every tiny element unnecessarily; choose boundaries based on recovery options and the desired user experience.

<a id="qa-12-015"></a>
### 12.15. What is the behavior of an uncaught error with no error boundary present (React 16+)?

**Interview Answer:**

Starting in React 16, an uncaught rendering error without an appropriate boundary can unmount the affected root to avoid leaving a corrupted UI. Add boundaries at meaningful levels, show useful fallback content and report failures. Ordinary async and event errors still require separate mechanisms.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-12-016"></a>
### 12.16. How are error boundaries handled in React v15?

**Interview Answer:**

React 15 did not have the modern Error Boundary API introduced in React 16. Legacy error handling was more limited and rendering errors could corrupt internal state. In maintained applications, migrate to modern React and use class boundaries or a supported boundary library for descendant rendering failures.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-13"></a>
## 13. Design Patterns (HOC, Render Props, Compound Components)

*25 questions — [Back to contents](#contents)*

<a id="qa-13-001"></a>
### 13.1. How would you define a clean API for a reusable React component?

**Interview Answer:**

Design a small, predictable component API with meaningful props, sensible defaults, clear ownership of state and accessible behavior. Use composition or `children` for flexible content instead of many boolean props. Document variants, callbacks and edge cases, and test common usage before adding more configuration.

**Follow-up question:** When should a reusable component accept `children` instead of another configuration prop?

**Answer:** When the caller needs control over the markup or structure. Use simple configuration for standardized variants; use composition for flexible content.

<a id="qa-13-002"></a>
### 13.2. How do you create HOC using render props?

**Interview Answer:**

An HOC can wrap a render-prop component and use its render function to pass shared values into the wrapped component. The wrapper receives the original props and supplies any injected props. Define the enhanced component outside rendering to preserve identity. For new function components, a custom Hook is often simpler.

<a id="qa-13-003"></a>
### 13.3. How do you build a reusable modal?

**Interview Answer:**

Build a modal with clear `open` and `onClose` or `onOpenChange` props, render through a portal if necessary, and implement focus management, Escape handling and appropriate dialog semantics. Support reusable content through `children`. Prevent unintended background interaction and restore focus when the modal closes.

**Follow-up question:** Why should a modal restore focus to the element that opened it?

**Answer:** It lets keyboard and screen-reader users continue from their previous interaction point when the modal closes.

<a id="qa-13-004"></a>
### 13.4. What is a higher-order component (HOC)? Give an example?

**Interview Answer:**

A Higher-Order Component is a function that takes a component and returns an enhanced component with reusable behavior. For example, `withAuth(Page)` can render a login fallback or the wrapped page based on authentication. Forward relevant props and refs, and define the HOC outside render. Backend authorization remains essential.

**Follow-up question:** What happens if `withAuth(Page)` is called inside a rendering component?

**Answer:** It may create a new component type each render, causing remounts and lost state. Define the enhanced component outside render.

<a id="qa-13-005"></a>
### 13.5. How do you design a component library that's flexible and consistent org-wide?

**Interview Answer:**

Build the library around shared design tokens, accessible primitives, predictable component APIs and composition. Offer consistent variants without preventing customization. Use isolated examples, visual and behavior tests, documentation and versioned releases. Gather feedback from consuming teams and maintain compatibility during migrations.

<a id="qa-13-006"></a>
### 13.6. What is the difference between a Compound Component and a Slot-based component?

**Interview Answer:**

Compound components expose related subcomponents that coordinate through shared state or Context, such as `Tabs.List` and `Tabs.Panel`. Slot-based components accept caller-provided content for named regions such as header and footer. Compounds suit coordinated behavior; slots suit flexible layout and content injection.

**Follow-up question:** Can compound components support consumers in different DOM containers?

**Answer:** Yes, if they share Context through the same logical React tree, including portal descendants. Physical DOM placement alone does not determine Context ancestry.

<a id="qa-13-007"></a>
### 13.7. How would you develop a React component in isolation?

**Interview Answer:**

Develop a component in isolation with Storybook or a similar environment, using representative props, themes, loading/error states and edge cases. Add interaction, accessibility and visual tests. Isolated development makes reuse and documentation easier while integration tests confirm it works in the actual application.

<a id="qa-13-008"></a>
### 13.8. How would you version the API of a shared React component library?

**Interview Answer:**

Use semantic versioning and a documented public API. Add compatible changes in minor releases, fix bugs in patches, and reserve major versions for breaking changes. Provide migration guides, deprecation periods and automated tests against consumers. Version design tokens and behavior contracts where appropriate.

**Follow-up question:** Is changing a component's default keyboard behavior potentially breaking even when its prop types are unchanged?

**Answer:** Yes. The public contract includes accessibility and interaction behavior, not only type signatures. Document changes and version accordingly.

<a id="qa-13-009"></a>
### 13.9. How would you build a reusable React component library?

**Interview Answer:**

Identify repeated UI patterns, define accessible primitives and shared tokens, then create composable components with typed APIs. Develop and test them in isolation, publish versioned packages, document use cases and establish a review process. Avoid extracting overly specialized components into the shared library prematurely.

<a id="qa-13-010"></a>
### 13.10. How would you document reusable React components for a team?

**Interview Answer:**

Document each component's purpose, props, variants, accessibility behavior, examples and common pitfalls. Tools such as Storybook can provide interactive examples and generated prop tables. Include migration notes for breaking changes and usage guidelines so teams know when and how to choose the component.

<a id="qa-13-011"></a>
### 13.11. How do you create a generic, reusable component?

**Interview Answer:**

Define a clear reusable responsibility and accept data and behavior through typed props or composition. Use generic types when the component should support multiple data shapes, such as a table with typed row accessors. Keep state ownership explicit and avoid hardcoding application-specific logic inside a general-purpose component.

**Follow-up question:** When would generics improve a reusable table component?

**Answer:** When the table accepts different row shapes and typed columns or accessors. Generics preserve the relationship between rows and column definitions.

<a id="qa-13-012"></a>
### 13.12. What is the purpose of forward ref in HOCs?

**Interview Answer:**

Refs are special component references and older HOCs may fail to pass them to the wrapped component automatically. In React 18 and earlier, use `forwardRef` to forward the intended ref; React 19 function components can receive `ref` as a prop. Preserve the documented imperative API across wrappers.

<a id="qa-13-013"></a>
### 13.13. What are HOC factory implementations?

**Interview Answer:**

An HOC factory accepts configuration and returns an HOC, such as `withPermission('edit')(Page)`. Historically HOCs used props proxy or inheritance inversion approaches. Prefer composition through a wrapper that forwards props over subclassing and manipulating internals. Create the enhanced component outside rendering.

<a id="qa-13-014"></a>
### 13.14. Can you explain higher-Order Component (HOC) that logs props on every render?

**Interview Answer:**

A logging HOC returns a wrapper that receives props and renders the wrapped component with those props. For logging committed changes, use an Effect; render-time logs may occur for abandoned or development-only renders. Define `withLogger(Button)` outside the parent's render so the component identity remains stable.

<a id="qa-13-015"></a>
### 13.15. What is render hijacking in React?

**Interview Answer:**

Render hijacking is a historical HOC technique where a wrapper, often through inheritance inversion, controls or modifies a wrapped component's rendered output. It can be fragile because it depends on internal implementation. Prefer explicit composition, render props or documented extension points for modern components.

<a id="qa-13-016"></a>
### 13.16. How do you pass a component as a prop (not just data)?

**Interview Answer:**

Pass a React element such as `header={<Header />}` when the caller should construct the UI, or a component type such as `ItemComponent={Item}` when the receiver needs to instantiate it with props. A render function offers another flexible option. Choose the contract based on who controls the rendering.

**Follow-up question:** What is the difference between passing `Button` and `<Button />` as a prop?

**Answer:** `Button` is a component type that the receiver can instantiate with props. `<Button />` is an already constructed element description.

<a id="qa-13-017"></a>
### 13.17. What is the trade-off of the Compound Components pattern vs a single component with a declarative config object/array prop?

**Interview Answer:**

Compound components allow flexible JSX composition and can coordinate state through Context, but require clear relationships and conventions. A configuration array or object can simplify repetitive, data-driven UI but becomes restrictive for unusual layouts. Choose compounds for flexible composition and configuration for genuinely uniform structures.

<a id="qa-13-018"></a>
### 13.18. How does the "Compound Components" pattern handle components that aren't direct children (e.g., nested in a wrapper div)?

**Interview Answer:**

Compound components that share state via Context can work even when nested inside intermediary wrappers because Context follows the React tree. Approaches based only on cloning direct children cannot reliably reach deeper descendants. Use a dedicated provider and a guarded custom Hook to enforce the expected relationship.

<a id="qa-13-019"></a>
### 13.19. What do you analyze before designing a reusable React component?

**Interview Answer:**

Before designing a reusable component, identify repeated use cases, required variation, state ownership, accessibility needs and the smallest stable public API. Decide which behavior belongs inside the component and which should be supplied by callers. Prototype real usage before overgeneralizing abstractions.

<a id="qa-13-020"></a>
### 13.20. How would you organize folders in a large React codebase?

**Interview Answer:**

Organize a large app by features or domains, with shared UI, utilities, API clients and application setup separated where useful. Colocate feature logic, tests and styles, define clear import boundaries, and avoid deeply nested generic folders. Choose a structure that reflects ownership and scales with team collaboration.

<a id="qa-13-021"></a>
### 13.21. What are the limitations of higher-order components (HOCs)?

**Interview Answer:**

HOCs can add wrapper nesting, obscure injected props, cause prop collisions and complicate refs or static properties. Creating an HOC result during render can also remount the wrapped component. Use explicit composition or custom Hooks for many modern use cases, while retaining HOCs when they provide clear value.

<a id="qa-13-022"></a>
### 13.22. What is a design system / component library pattern?

**Interview Answer:**

A design system defines shared design tokens, interaction patterns, accessibility standards and usage guidance. A component library implements reusable UI primitives and components aligned with those standards. Together they improve consistency and reuse. They require documentation, testing, ownership and versioned changes.

<a id="qa-13-023"></a>
### 13.23. What is the "props getter" pattern used by headless libraries (e.g., downshift)?

**Interview Answer:**

A props getter is a function that returns the props needed to connect a UI element to reusable headless behavior, such as event handlers, IDs and ARIA attributes. Libraries like Downshift use it to let callers render their own markup while preserving behavior. Compose custom handlers correctly instead of overwriting required props.

**Follow-up question:** How do you preserve a headless library's event handlers when adding your own?

**Answer:** Use its documented prop getter or handler-composition API. Blindly overriding `onClick` or keyboard handlers may break accessibility and behavior.

<a id="qa-13-024"></a>
### 13.24. What is the Compound Components pattern?

**Interview Answer:**

Compound components are related components that cooperate to implement one feature, such as Tabs with List, Trigger and Panel. A parent typically manages shared state through Context and children consume it. This enables flexible markup with consistent behavior, but needs clear component relationships and accessibility contracts.

<a id="qa-13-025"></a>
### 13.25. What is a monorepo, and what tools help manage one for a React codebase (e.g., sharing a component library across apps)?

**Interview Answer:**

A monorepo stores multiple apps and shared packages in one repository, enabling coordinated changes to a component library or tooling. Package-manager workspaces manage dependencies; tools such as Nx or Turborepo can coordinate builds and caching. Define module boundaries, ownership and CI rules to avoid unnecessary coupling.

---

<a id="section-14"></a>
## 14. Testing React Applications

*26 questions — [Back to contents](#contents)*

<a id="qa-14-001"></a>
### 14.1. Give a simple example of Jest test case?

**Interview Answer:**

A Jest test describes expected behavior with `test` or `it` and asserts a result using `expect`. For a React component, render it with React Testing Library, interact with it if needed and assert the visible result. Keep tests focused on observable behavior and isolate shared setup.

<a id="qa-14-002"></a>
### 14.2. Can you explain `getBy` vs `queryBy` vs `findBy` – when do you use each?

**Interview Answer:**

`getBy` returns a matching element immediately and throws if the match is missing or ambiguous. `queryBy` returns `null` when no element matches, useful for absence assertions. `findBy` returns a Promise and waits for an element to appear. All singular queries reject multiple matches.

**Follow-up question:** How do you assert that a removed element is no longer present?

**Answer:** Use a `queryBy...` query with an absence assertion, or `waitForElementToBeRemoved` if removal is asynchronous.

<a id="qa-14-003"></a>
### 14.3. How do you test that a component is accessible?

**Interview Answer:**

Use semantic queries such as `getByRole` with accessible names, simulate keyboard interactions and verify focus management. Automated tools such as axe can catch common accessibility issues. Manually test important workflows with a keyboard and screen reader; automated tests alone cannot prove full accessibility.

<a id="qa-14-004"></a>
### 14.4. What roles do render, screen and userEvent play in React Testing Library?

**Interview Answer:**

`render` mounts the component for testing; `screen` exposes queries against the rendered document; `userEvent` simulates realistic user interactions such as typing and clicking. Together they let us test what users experience instead of internal state or implementation details. Await asynchronous user events and resulting UI changes.

<a id="qa-14-005"></a>
### 14.5. What is React Testing Library (RTL)?

**Interview Answer:**

React Testing Library provides utilities to render React components, query their accessible output and test interactions. Its main principle is testing behavior as users experience it instead of inspecting implementation details. It works with a test runner such as Jest or Vitest and supports realistic integration tests.

**Optional coding illustration:**
```jsx
render(<Counter />);
await userEvent.setup().click(screen.getByRole('button', { name: /increment/i }));
expect(screen.getByText('1')).toBeInTheDocument();
```

<a id="qa-14-006"></a>
### 14.6. What is visual regression testing, and how would you implement it?

**Interview Answer:**

Visual regression testing captures screenshots of UI states and compares them with approved baselines to detect unintended visual changes. Use consistent browser sizes, fonts, data and animation settings, and tools such as Playwright or Storybook-integrated services. Review changes manually because not every pixel difference is a defect.

**Follow-up question:** Why can visual regression tests be flaky across environments?

**Answer:** Fonts, device pixel ratios, animations, browser versions and data can differ. Standardize the environment and mask or stabilize genuinely dynamic regions.

<a id="qa-14-007"></a>
### 14.7. What is Vitest and how does it differ from Jest?

**Interview Answer:**

Vitest is a test runner closely integrated with Vite's module and transformation pipeline, while Jest is a mature general JavaScript test runner with a large ecosystem. Both support assertions, mocks and coverage. Choose based on build tooling, compatibility and existing tests; their APIs are similar but not identical.

<a id="qa-14-008"></a>
### 14.8. Why does RTL discourage test IDs/class names? When is `data-testid` appropriate?

**Interview Answer:**

Role, label and text queries reflect how users find elements and are more resilient to CSS refactors than class-name queries. `data-testid` is appropriate when no meaningful semantic query exists, such as a non-semantic visualization surface. Do not add test IDs merely to avoid fixing accessibility problems.

<a id="qa-14-009"></a>
### 14.9. How do you mock API calls with `msw`?

**Interview Answer:**

Define MSW request handlers that match the endpoint and return controlled responses, then start the test server and reset handlers between tests. Render the component and assert loading, success and error UI. MSW intercepts network requests at the network layer, preserving the application's real fetching code.

**Follow-up question:** Why mock the network rather than mocking the query Hook directly?

**Answer:** Network mocking exercises the real request, caching and error-handling code, making the test more representative of application behavior.

<a id="qa-14-010"></a>
### 14.10. How do you test async behavior (e.g., API calls)?

**Interview Answer:**

Mock the external dependency or API, render the component and verify its initial state. Use `findBy...` or `waitFor` for asynchronous results, then test success, failure and loading behavior. Await interactions and avoid arbitrary sleeps or directly inspecting internal state.

<a id="qa-14-011"></a>
### 14.11. How do you test components with context?

**Interview Answer:**

Wrap the component with the appropriate Context provider and supply a controlled test value. Render with a reusable test wrapper when multiple tests need the same setup. Assert observable behavior for different provider values and use realistic provider logic when testing state changes or integration behavior.

<a id="qa-14-012"></a>
### 14.12. How do you test components wrapped in Providers/Router?

**Interview Answer:**

Create a custom render helper that wraps components with the required Redux, query, Context and router providers. Create fresh stateful providers and stores for each test to prevent cross-test leakage. Configure initial routes and data, then interact with the UI and assert meaningful results.

**Follow-up question:** Should tests share a query client and cache across independent cases?

**Answer:** Usually no. Create isolated clients or clear them between tests to avoid cached results and pending requests leaking across cases.

<a id="qa-14-013"></a>
### 14.13. How do you test error states (e.g., a failed API call shows an error message)?

**Interview Answer:**

Mock a failed response using MSW or the relevant dependency, then trigger the request and wait for the expected error UI. Verify retry behavior, accessibility and whether unrelated content remains usable. Distinguish ordinary request errors from rendering failures that require an Error Boundary.

<a id="qa-14-014"></a>
### 14.14. How do you test user interactions?

**Interview Answer:**

Use `userEvent.setup()` and simulate realistic interactions such as typing, clicking, selecting or tabbing. Await each asynchronous event where needed and assert the resulting visible UI or callback behavior. Prefer semantic queries over implementation selectors; test what the user can actually do.

<a id="qa-14-015"></a>
### 14.15. How do you test a component that fetches data in `useEffect`?

**Interview Answer:**

Intercept the request with MSW, render the component, and assert the initial loading UI followed by success using an async query. Also test an error response and relevant cancellation or changing-input cases. Verify rendered behavior rather than checking whether `useEffect` or a particular setter was called.

<a id="qa-14-016"></a>
### 14.16. How do you test custom hooks?

**Interview Answer:**

Use React Testing Library's `renderHook` for a standalone Hook when necessary, and wrap updates with `act` as appropriate. Supply required providers and test returned values, actions and cleanup. When a Hook's behavior is easiest to observe through a component, prefer a small realistic component test.

<a id="qa-14-017"></a>
### 14.17. What is `act()`? Why does RTL warn about updates outside it?

**Interview Answer:**

`act()` ensures React processes updates associated with a test interaction before assertions. Warnings indicate that updates happened outside the expected testing scope or were not awaited. React Testing Library wraps many operations automatically; await user events and asynchronous results, and use `act` explicitly for direct updates or timers when needed.

**Follow-up question:** Does every React Testing Library interaction need a manual `act()` call?

**Answer:** No. Its common helpers already wrap relevant updates. Use explicit `act` for direct state changes or timer operations when necessary, and await async helpers.

<a id="qa-14-018"></a>
### 14.18. What is Mock Service Worker (MSW)?

**Interview Answer:**

Mock Service Worker intercepts network requests and returns controlled responses using request handlers. It supports browser and test environments, allowing the real API client and application logic to run without a live backend. It is useful for deterministic success, failure and delayed-response tests.

<a id="qa-14-019"></a>
### 14.19. How do you test a component using fake timers (e.g., a debounce or a countdown)?

**Interview Answer:**

Use the test runner's fake timers, trigger the interaction, advance time inside `act` when React updates are involved, then assert the result. Configure `userEvent` to work with fake timers when needed. Restore real timers after the test and avoid leaving pending timers or subscriptions.

**Follow-up question:** Why might `userEvent` hang when fake timers are enabled?

**Answer:** Some simulated interactions rely on timers. Configure the library's timer-advancement option and use the test runner's timer APIs correctly.

<a id="qa-14-020"></a>
### 14.20. What is Shallow Renderer in React testing?

**Interview Answer:**

Shallow rendering renders a component without deeply rendering its child components, focusing on its immediate output. It was common in older React test suites. Modern React testing generally favors React Testing Library and user-visible behavior; shallow-renderer APIs are legacy and have compatibility limitations.

<a id="qa-14-021"></a>
### 14.21. What is the difference between visual regression testing and contract testing?

**Interview Answer:**

Visual regression tests compare screenshots to detect presentation changes. Contract tests verify agreed interfaces or behavior between systems, such as a frontend's assumptions about an API response. Both catch different classes of regressions and complement component and end-to-end tests rather than replacing them.

<a id="qa-14-022"></a>
### 14.22. What is the difference between shallow and deep rendering?

**Interview Answer:**

Shallow rendering tests only a component's immediate output without fully rendering its descendants. Deep rendering mounts the actual component subtree and exercises interactions between children. Older tools such as Enzyme used these terms. Modern React Testing Library emphasizes observable UI behavior rather than implementation-level shallow inspection.

<a id="qa-14-023"></a>
### 14.23. What are the RTL query priorities?

**Interview Answer:**

Prefer semantic queries, especially `getByRole` with an accessible name. Use label-based queries for inputs, text queries for visible content and other user-facing attributes when appropriate. Use `data-testid` only as a fallback. Choose `getBy`, `queryBy` or `findBy` according to timing and expected presence.

<a id="qa-14-024"></a>
### 14.24. What is snapshot testing? When is it useful vs risky?

**Interview Answer:**

Snapshot testing stores a representation of output and compares it with future runs. It can detect unexpected changes in stable, small outputs, but large snapshots are difficult to review and can hide meaningful behavior. Prefer focused assertions for interactions and update snapshots only after reviewing the intended change.

**Follow-up question:** Should a failing snapshot be automatically regenerated?

**Answer:** No. Review the difference to confirm the change is intentional before accepting a new baseline.

<a id="qa-14-025"></a>
### 14.25. How would you test a React application at different levels?

**Interview Answer:**

Use unit tests for pure helpers and reducers, component/integration tests for realistic UI behavior with providers and API mocks, and end-to-end tests for critical workflows in a browser. Add accessibility and visual checks where appropriate. Balance coverage, reliability, maintenance and execution time rather than testing every implementation detail.

<a id="qa-14-026"></a>
### 14.26. Is ReactTestUtils still recommended for testing React?

**Interview Answer:**

`react-dom/test-utils` is a legacy testing API, with many utilities removed in React 19. Modern tests should generally use React Testing Library with Jest or Vitest, and import `act` from `react` when explicitly needed. Avoid old `react-addons-test-utils` and deprecated renderer-dependent approaches for new tests.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-15"></a>
## 15. TypeScript with React

*21 questions — [Back to contents](#contents)*

<a id="qa-15-001"></a>
### 15.1. Why use TypeScript with React?

**Interview Answer:**

TypeScript adds static type checking to React code, helping catch incorrect props, state, event handlers and API usage before runtime. It improves editor autocomplete and refactoring confidence. Types do not validate arbitrary server responses at runtime, so use validation where untrusted data enters the application.

**Follow-up question:** Does TypeScript guarantee that an API response matches its declared interface?

**Answer:** No. Types are erased at runtime. Validate external data with an appropriate schema or parser before relying on its shape.

<a id="qa-15-002"></a>
### 15.2. How do you avoid `any` when typing a third-party library without TypeScript definitions?

**Interview Answer:**

First look for maintained type definitions or the library's own declarations. If none exist, write a small `.d.ts` module declaration for the APIs you use, with precise types or `unknown` and narrowing instead of broad `any`. Keep declarations aligned with actual runtime behavior and update them as the library changes.

<a id="qa-15-003"></a>
### 15.3. How do you design a reusable button component?

**Interview Answer:**

Define custom button props such as `variant`, extend native button props with `ComponentPropsWithoutRef<'button'>`, and forward appropriate attributes and event handlers. Use sensible defaults, correct disabled behavior, keyboard accessibility and predictable styling. In React 19, accept a ref as a prop if callers need DOM access.

<a id="qa-15-004"></a>
### 15.4. How do you type children in React with TypeScript?

**Interview Answer:**

Use `React.ReactNode` for general renderable children such as elements, text, arrays and null. Use `React.ReactElement` when specifically requiring an element object, or type a function when using render props. Define `children` explicitly or use `PropsWithChildren` when children are optional.

**Optional coding illustration:**
```jsx
type CardProps = { title: string; children: React.ReactNode };
function Card({ title, children }: CardProps) {
  return <section><h2>{title}</h2>{children}</section>;
}
```

<a id="qa-15-005"></a>
### 15.5. How would you use TypeScript in `create-React-app` application?

**Interview Answer:**

Historically, CRA supported a TypeScript template, for example `npx create-react-app my-app --template typescript`, or adding TypeScript dependencies and renaming files to `.tsx`. CRA is deprecated for new apps. Prefer a maintained Vite React TypeScript template or framework with TypeScript support.

<a id="qa-15-006"></a>
### 15.6. What is `PropTypes`? How does it differ from TypeScript?

**Interview Answer:**

PropTypes historically validates component props at runtime in development and emits warnings. TypeScript checks types statically before code runs and covers more than props. React 19 removed built-in PropTypes checks. Use TypeScript for development-time type safety and explicit runtime validation for untrusted external data.

<a id="qa-15-007"></a>
### 15.7. Can you explain `React.FC` vs explicit return type – which is better?

**Interview Answer:**

`React.FC<Props>` types a function component using React's component type. Typing the props parameter directly and letting TypeScript infer the return is often simpler and works naturally with generics. Modern `React.FC` does not automatically include children. Choose a consistent approach; neither is required for function components.

**Follow-up question:** Why is typing the props parameter often preferable for generic components?

**Answer:** Generic function declarations preserve type inference naturally. A fixed `React.FC` annotation can make expressing the generic relationship less straightforward.

<a id="qa-15-008"></a>
### 15.8. What is a discriminated union and when is it useful in React?

**Interview Answer:**

A discriminated union combines object types with a common literal field, such as `status: 'loading' | 'success' | 'error'`. TypeScript narrows the available fields based on that discriminant. It is useful for mutually exclusive props or request states, preventing impossible combinations and improving exhaustive handling.

**Follow-up question:** How can you ensure every case of a discriminated union is handled?

**Answer:** Use an exhaustive switch and assign the remaining value to `never` in the default branch. TypeScript reports unhandled alternatives.

<a id="qa-15-009"></a>
### 15.9. How do you say that props are readonly?

**Interview Answer:**

React props are read-only by contract: a child must not mutate them. In TypeScript, mark properties `readonly` or use `Readonly<Props>` to express that restriction statically. This is shallow unless nested types are also readonly. Request changes through callbacks or update state at the appropriate owner.

<a id="qa-15-010"></a>
### 15.10. How do you type a component that accepts all native `<button>` props plus custom ones?

**Interview Answer:**

Combine custom props with `React.ComponentPropsWithoutRef<'button'>` to inherit valid native attributes and handlers. Use `Omit` if a custom prop conflicts with a native one. In React 19, include or accept the ref when the component exposes its DOM node. Forward remaining supported props to the native button.

**Follow-up question:** Why use `Omit` when extending native button props?

**Answer:** It resolves name collisions when a custom property has a different contract from a native attribute, so the resulting type is unambiguous.

<a id="qa-15-011"></a>
### 15.11. How do you type a React function component’s props in TypeScript?

**Interview Answer:**

Define a `type` or `interface` describing the component props, then annotate the function parameter, for example `function Button({ label }: { label: string })`. TypeScript validates required properties and their types at call sites. Use optional properties, unions or generics when the component's contract requires them.

<a id="qa-15-012"></a>
### 15.12. How do you type event handlers?

**Interview Answer:**

Use React event types appropriate to the element and event, such as `React.ChangeEvent<HTMLInputElement>` or `React.MouseEvent<HTMLButtonElement>`. Type a handler directly or use aliases such as `ChangeEventHandler<HTMLInputElement>`. Inline handlers often infer the type automatically. Prefer `currentTarget` when reading the element the handler is attached to.

<a id="qa-15-013"></a>
### 15.13. How do you type `useContext` so consumers get a properly-typed value (and a helpful error if used outside the Provider)?

**Interview Answer:**

Define a Context value type and create the Context with `undefined` or `null` as the fallback. A custom Hook reads it, checks for a missing provider and throws a descriptive error, then returns the narrowed value. Consumers receive the correct type without repeatedly handling an impossible missing-provider case.

**Follow-up question:** Why throw a descriptive error from a custom Context Hook rather than casting away `undefined`?

**Answer:** It catches missing-provider mistakes at runtime and lets TypeScript narrow the result safely instead of hiding a potentially invalid assumption.

<a id="qa-15-014"></a>
### 15.14. How do you type `useRef` for a DOM node vs a mutable value?

**Interview Answer:**

For a DOM ref, use `useRef<HTMLInputElement | null>(null)` and check for null before accessing it. For mutable non-DOM data, specify the value type and initial value, such as a timer ID or number. React 19's ref types differ from earlier versions, so align annotations with installed React type definitions.

<a id="qa-15-015"></a>
### 15.15. How do you type `useState` when the initial value doesn't convey the full type?

**Interview Answer:**

Supply a generic state type when the initial value is too narrow, such as `useState<User | null>(null)` or `useState<Item[]>([])`. This tells TypeScript what future updates may contain and avoids incorrect inference from `null` or an empty array. Use explicit types when the intended state shape is not obvious.

<a id="qa-15-016"></a>
### 15.16. How do you type a custom Hook's tuple return value?

**Interview Answer:**

Return a typed tuple such as `[boolean, () => void]`, or use `as const` when an immutable tuple matches the intended API. This prevents TypeScript from inferring a general array whose elements are a union of every returned type. Use meaningful object returns for more complex Hook APIs.

<a id="qa-15-017"></a>
### 15.17. How do you type a reducer function and its actions for `useReducer`?

**Interview Answer:**

Define the state type and a discriminated union for actions, then type the reducer as accepting state and action and returning state. Switch on `action.type` to narrow payloads and handle cases exhaustively. `useReducer` can infer the state and dispatch types from a well-typed reducer.

**Follow-up question:** How do discriminated action unions protect reducer code?

**Answer:** The action's literal `type` narrows its payload to the correct shape, reducing accidental use of fields that do not exist on that action.

<a id="qa-15-018"></a>
### 15.18. How do you type a `forwardRef` component?

**Interview Answer:**

In React 18-style code, use `forwardRef<ElementType, Props>((props, ref) => ...)`, where the first generic is the ref target and the second is props. React 19 function components can accept a typed `ref` prop directly. Choose the approach required by your supported React versions.

<a id="qa-15-019"></a>
### 15.19. How React PropTypes allow different types for one prop?

**Interview Answer:**

Historically, `PropTypes.oneOfType([PropTypes.string, PropTypes.number])` allowed a prop to match one of several validators; `oneOf` restricts it to particular values. React 19 no longer runs built-in PropTypes checks. TypeScript unions such as `string | number` provide the modern static counterpart.

<a id="qa-15-020"></a>
### 15.20. What is `satisfies` and how is it useful for typing component configuration objects?

**Interview Answer:**

TypeScript's `satisfies` operator checks that an expression conforms to a target type while preserving the expression's more specific inferred type. It is useful for configuration objects or variant maps whose literal keys and values should remain available. Unlike a type assertion, it checks compatibility rather than simply overriding inference.

**Follow-up question:** How is `satisfies` different from `as SomeType`?

**Answer:** `satisfies` checks compatibility while retaining specific inference. A type assertion tells TypeScript to treat a value as a type and can suppress useful errors.

<a id="qa-15-021"></a>
### 15.21. What is Flow?

**Interview Answer:**

Flow is a static type checker for JavaScript. It detects type errors before runtime and supports typing React props, state and functions. Like TypeScript, its type annotations are not runtime validation. It differs from PropTypes, which historically performed development-time runtime checks on React props.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

<a id="section-16"></a>
## 16. Styling in React

*15 questions — [Back to contents](#contents)*

<a id="qa-16-001"></a>
### 16.1. How would you use Font Awesome icons in React?

**Interview Answer:**

Install the Font Awesome React integration and the required icon package, then import `FontAwesomeIcon` and individual icons. Render the icon component with the selected icon. Import only what is needed to limit bundle size and provide accessible names for icon-only buttons; decorative icons should not add unnecessary screen-reader output.

<a id="qa-16-002"></a>
### 16.2. Is it recommended to use CSS In JS technique in React?

**Interview Answer:**

CSS-in-JS is a valid choice when a project needs component-scoped styling, dynamic variants or theme integration. Runtime solutions can add JavaScript and SSR style-insertion overhead, while build-time solutions avoid much of that cost. Choose based on framework compatibility, performance, maintainability and team conventions.

<a id="qa-16-003"></a>
### 16.3. What is a "zero-runtime" CSS-in-JS library (e.g., vanilla-extract, Panda CSS)? How does it differ from `styled-components`?

**Interview Answer:**

Zero-runtime CSS-in-JS tools generate CSS at build time, reducing client-side style calculation and injection. Runtime libraries such as styled-components typically generate or insert styles during execution. Build-time approaches improve delivery and SSR predictability but can restrict arbitrary runtime style expressions; use CSS variables for many dynamic values.

**Follow-up question:** How do build-time CSS libraries handle values known only at runtime?

**Answer:** Use CSS custom properties, predefined variants or inline styles where appropriate. Build-time class generation cannot anticipate every arbitrary dynamic value.

<a id="qa-16-004"></a>
### 16.4. What is CSS-in-JS? Trade-offs vs traditional CSS?

**Interview Answer:**

CSS-in-JS defines styles in JavaScript or TypeScript, often supporting scoped styles, variants and themes. Traditional CSS keeps styles in stylesheets and can use CSS Modules or utility classes for encapsulation. CSS-in-JS may add runtime overhead or SSR complexity; choose according to dynamic styling and tooling needs.

<a id="qa-16-005"></a>
### 16.5. What is Tailwind CSS? How does it differ from CSS-in-JS?

**Interview Answer:**

Tailwind CSS is a utility-first CSS framework that generates CSS for utility classes used by the application. CSS-in-JS defines styles in JavaScript and may generate CSS at build time or runtime. Tailwind favors composing predefined classes in markup; CSS-in-JS can offer component-oriented dynamic style APIs. Both support design tokens and theming.

**Follow-up question:** Why might `bg-${color}-500` fail to produce a Tailwind class?

**Answer:** Build-time detection needs recognizable class names. Map runtime options to complete class strings or use the installed version's supported safelist/source configuration.

<a id="qa-16-006"></a>
### 16.6. What is the purpose of a `postcss`/Tailwind build step in a React project, and how does it interact with the bundler?

**Interview Answer:**

A PostCSS or Tailwind build step transforms source CSS and can generate required utilities, apply plugins and optimize styles. The bundler integrates these outputs into development and production builds. Tailwind setup differs between major versions and integration choices, so use the matching Vite/PostCSS/framework configuration.

<a id="qa-16-007"></a>
### 16.7. How would you use styles in React?

**Interview Answer:**

React supports ordinary CSS through `className`, CSS Modules, inline style objects, utility classes and CSS-in-JS libraries. Use classes or modules for most reusable styling and inline styles for genuinely dynamic individual properties. Choose a consistent approach that supports responsive design, accessibility and maintainability.

<a id="qa-16-008"></a>
### 16.8. How do you keep component styling encapsulated and themeable?

**Interview Answer:**

Use CSS Modules, scoped component styles or consistent utility classes to limit unintended style collisions. Define theme tokens using CSS variables or a shared theme system rather than hardcoded values. Keep variants explicit and test light/dark themes, contrast and responsive behavior across components.

**Follow-up question:** Can CSS Modules prevent all style leakage?

**Answer:** No. Global styles, inherited properties and intentional global selectors still affect components. Modules mainly isolate locally scoped class names.

<a id="qa-16-009"></a>
### 16.9. What are CSS Modules? How do they prevent collisions?

**Interview Answer:**

CSS Modules transform locally scoped class names into generated unique names during the build. Import the module as an object and reference its classes in JSX, for example `className={styles.button}`. This reduces naming collisions while retaining normal CSS features. Global styles still need deliberate management.

<a id="qa-16-010"></a>
### 16.10. How would you add Bootstrap to a React application?

**Interview Answer:**

Install Bootstrap and import its CSS into the application entry point, then use its documented class names. For interactive widgets, use a React-compatible implementation such as React Bootstrap or integrate Bootstrap behavior carefully. Avoid two systems mutating the same DOM independently, and import only needed assets where possible.

<a id="qa-16-011"></a>
### 16.11. Give an example of Styled Components?

**Interview Answer:**

Styled-components lets us create styled React components using tagged template literals, such as `styled.button` with CSS. Props or theme values can control variants. It encapsulates styles and supports component-based design, but runtime style generation and SSR integration can add cost. Use a version compatible with your framework.

<a id="qa-16-012"></a>
### 16.12. What are the different ways to style a React component?

**Interview Answer:**

React components can be styled using external CSS, CSS Modules, inline style objects, utility frameworks such as Tailwind and CSS-in-JS libraries. Each has different scoping, dynamic styling and build/runtime trade-offs. Prefer a consistent styling strategy rather than combining several systems without a clear reason.

<a id="qa-16-013"></a>
### 16.13. What is the benefit of styles modules?

**Interview Answer:**

CSS Modules scope class names to a module, reducing accidental collisions between components. They provide ordinary CSS syntax, predictable build-time output and local imports. This improves maintainability without requiring a runtime style system. They do not eliminate the need for shared tokens, global resets or careful cascade management.

<a id="qa-16-014"></a>
### 16.14. How do you theme a React app (light/dark mode) cleanly?

**Interview Answer:**

Define light and dark theme tokens using CSS custom properties and switch a root attribute or class. Use Context or local state to track the user's preference, persist it if appropriate, and respect `prefers-color-scheme`. Resolve initial theme consistently before paint where possible and verify contrast in both modes.

**Follow-up question:** How do you reduce a light-mode flash before dark mode loads?

**Answer:** Resolve the initial theme before visible paint when possible, for example through server-rendered preferences or a small safe initialization script, and keep hydration consistent.

<a id="qa-16-015"></a>
### 16.15. How would you implement theme customization in React?

**Interview Answer:**

Represent customizable colors, spacing and typography as design tokens or theme variables. Expose a clear provider or configuration API, validate user-supplied values and persist approved preferences. Components consume tokens instead of hardcoded styles. Test accessibility, SSR consistency and fallback values for incomplete themes.

---

<a id="section-17"></a>
## 17. Security & Accessibility

*19 questions — [Back to contents](#contents)*

<a id="qa-17-001"></a>
### 17.1. What tools help check React app accessibility?

**Interview Answer:**

Use `eslint-plugin-jsx-a11y` for source-level checks, axe or Lighthouse for rendered accessibility issues, and manual keyboard and screen-reader testing for real workflows. Verify focus, accessible names, contrast and interaction behavior. Automated checks are valuable but cannot certify full accessibility on their own.

<a id="qa-17-002"></a>
### 17.2. Why does accessibility matter in React apps?

**Interview Answer:**

Accessibility makes applications usable by people with different abilities and assistive technologies, while improving navigation and usability generally. Use semantic HTML, accessible names, keyboard support, focus management and sufficient contrast. Test real interactions rather than treating accessibility as a purely automated compliance score.

<a id="qa-17-003"></a>
### 17.3. How do you securely store auth tokens in a React app?

**Interview Answer:**

A common secure browser-session approach uses `HttpOnly`, `Secure` and appropriately scoped `SameSite` cookies to reduce JavaScript access to session tokens. Cookie-based authentication also requires suitable CSRF protection. Avoid storing long-lived sensitive tokens in localStorage where XSS can read them. Enforce session validation, expiration and authorization on the server.

**Follow-up question:** Do HttpOnly cookies eliminate the risk of XSS?

**Answer:** No. They help prevent JavaScript from directly reading the cookie, but malicious scripts may still perform authenticated actions through the browser. Prevent XSS and enforce server controls.

<a id="qa-17-004"></a>
### 17.4. How would you use innerHTML in React?

**Interview Answer:**

React provides `dangerouslySetInnerHTML={{ __html: html }}` for inserting raw HTML. Use it only for trusted or properly sanitized HTML, such as formatted content from a rich-text editor. Do not pass arbitrary user input directly. Ordinary JSX text is safer because React escapes it automatically.

<a id="qa-17-005"></a>
### 17.5. How does React help prevent XSS, and what risks remain?

**Interview Answer:**

React escapes ordinary strings rendered in JSX, helping prevent them from becoming executable markup. XSS remains possible through raw HTML, unsafe URLs, vulnerable dependencies and direct DOM APIs. Sanitize untrusted HTML, validate URLs, minimize dangerous sinks and use an appropriate Content Security Policy as defense in depth.

**Optional coding illustration:**
```jsx
<div>{userInput}</div> // React escapes the string
// Avoid inserting untrusted HTML with dangerouslySetInnerHTML.
```

**Follow-up question:** Should Content Security Policy replace sanitization?

**Answer:** No. CSP is defense in depth. Sanitize dangerous input, validate URLs, and avoid unsafe DOM sinks even when a CSP is configured.

<a id="qa-17-006"></a>
### 17.6. What are ARIA roles and attributes?

**Interview Answer:**

ARIA roles and attributes communicate semantics, states and relationships to assistive technologies. For example, `aria-expanded` describes a disclosure control and `aria-describedby` links supporting text. Prefer native semantic elements first; ARIA does not automatically implement keyboard behavior, focus or interaction logic.

**Follow-up question:** Does `role='button'` automatically make a div behave like a native button?

**Answer:** No. You must implement keyboard interaction, focus and other behavior yourself. Prefer a native `<button>` whenever possible.

<a id="qa-17-007"></a>
### 17.7. What is dangerouslySetInnerHTML, and what are its security risks?

**Interview Answer:**

`dangerouslySetInnerHTML` sets an element's raw HTML content rather than rendering escaped JSX text. Untrusted HTML can introduce XSS through event attributes or other dangerous markup. Use a maintained sanitizer with a suitable allowlist and safe URL policies, and prefer structured React rendering whenever possible.

<a id="qa-17-008"></a>
### 17.8. What is `eslint-plugin-jsx-a11y`? What does it catch?

**Interview Answer:**

`eslint-plugin-jsx-a11y` detects common accessibility mistakes in JSX, such as missing alternative text, inaccessible click handlers and invalid ARIA attributes. It provides early feedback during development and CI. It cannot evaluate every runtime behavior, so combine it with browser-based and manual accessibility tests.

<a id="qa-17-009"></a>
### 17.9. What is a CSRF attack and how do you prevent it in React apps?

**Interview Answer:**

CSRF tricks a browser into submitting an authenticated request using credentials it sends automatically. Use anti-CSRF tokens where needed, appropriate `SameSite` cookies, origin checks and safe HTTP method design; never perform mutations through GET. Enforce protection on the server. CORS or frontend checks alone are not sufficient.

**Follow-up question:** Can a CSRF token be the only protection against XSS?

**Answer:** No. CSRF and XSS are different threats. CSRF tokens protect request authenticity in appropriate scenarios, while XSS requires safe output handling and other defenses.

<a id="qa-17-010"></a>
### 17.10. What is color contrast, and how do you verify a React app meets WCAG requirements?

**Interview Answer:**

Color contrast measures how distinguishable foreground and background colors are. WCAG AA generally requires 4.5:1 for normal text and 3:1 for large text, subject to exceptions; non-text controls have separate requirements. Check rendered colors with axe or a contrast checker and verify states such as focus and disabled styling where applicable.

<a id="qa-17-011"></a>
### 17.11. Why does accessibility matter in React SPAs specifically?

**Interview Answer:**

SPA route changes do not necessarily trigger a new document load, so focus, page titles and screen-reader announcements may need explicit management. Use semantic landmarks, meaningful route titles, skip links and predictable keyboard navigation. Test route transitions and dynamic updates with assistive technologies.

<a id="qa-17-012"></a>
### 17.12. How do you prevent a dependency supply-chain attack from affecting a React app?

**Interview Answer:**

Reduce supply-chain risk by using maintained dependencies, reviewing lockfile changes, enforcing reproducible installs and running vulnerability scans and update reviews. Limit installation scripts and package permissions where practical. Protect CI credentials and build provenance, and have a rollback plan. Scans alone cannot guarantee that packages are safe.

**Follow-up question:** Why commit the dependency lockfile?

**Answer:** It records resolved dependency versions and integrity information, helping reproduce and review builds. It does not prove packages are trustworthy.

<a id="qa-17-013"></a>
### 17.13. How do you prevent clickjacking in a React app?

**Interview Answer:**

Clickjacking embeds a page in a deceptive frame to trick users into unintended clicks. Set a suitable server response `Content-Security-Policy: frame-ancestors` directive, with `X-Frame-Options` where appropriate for legacy compatibility. Frontend frame-busting scripts are not a reliable primary defense.

<a id="qa-17-014"></a>
### 17.14. How would you implement role-based access control (RBAC) in React?

**Interview Answer:**

Expose roles or permissions through an auth provider and use a permission Hook or guard to decide which UI actions and routes are visible. Enforce the same permissions on every protected backend resource and mutation. Frontend RBAC is a usability layer, not a trusted security boundary.

**Follow-up question:** What is the difference between authentication and authorization?

**Answer:** Authentication verifies who the user is; authorization determines which resources or operations that identity may access.

<a id="qa-17-015"></a>
### 17.15. What is a Subresource Integrity (SRI) hash, and when would a React app use one?

**Interview Answer:**

Subresource Integrity uses a cryptographic hash in an external script or stylesheet's `integrity` attribute so the browser verifies downloaded content before using it. It is useful for fixed-version CDN assets and may require CORS-compatible delivery. It does not protect arbitrary first-party application code or replace secure dependency management.

<a id="qa-17-016"></a>
### 17.16. What is the risk of exposing API keys/secrets in a client-side React bundle?

**Interview Answer:**

Anything shipped in a client-side React bundle can be inspected, including build-time environment values. Exposed secrets can allow unauthorized API use, account abuse or data access. Keep private credentials and privileged operations on the server. Restrict genuinely public client keys by origin, scope and quotas where supported.

**Follow-up question:** What should you do if a private API key was accidentally shipped in a production bundle?

**Answer:** Revoke or rotate it promptly, remove it from the build, investigate misuse and move the privileged operation to a server-controlled endpoint.

<a id="qa-17-017"></a>
### 17.17. What is a focus trap?

**Interview Answer:**

A focus trap keeps keyboard focus inside an active modal or similar interaction while it is open. Implement initial focus, predictable Tab/Shift+Tab behavior, Escape handling where appropriate and focus restoration on close. Use accessible dialog primitives where possible and prevent unintended interaction with the background.

**Follow-up question:** What if a keyboard user cannot escape a modal?

**Answer:** That is an accessibility failure unless a carefully justified interaction requires special handling. Provide a clear close mechanism and predictable keyboard behavior and focus restoration.

<a id="qa-17-018"></a>
### 17.18. What is a skip link?

**Interview Answer:**

A skip link is a keyboard-accessible link that lets users bypass repetitive navigation and jump directly to main content. It is commonly visible when focused. Use a meaningful target and ensure focus moves appropriately so keyboard and screen-reader users can continue navigating the main content.

<a id="qa-17-019"></a>
### 17.19. Can you explain user Authentication and Session Management?

**Interview Answer:**

Manage authentication state through a provider or auth library, resolve sessions on startup and provide appropriate loading, logout and expired-session behavior. Use secure session/token handling, validate credentials and authorization on every protected backend request, and handle CSRF where relevant. Frontend route guards cannot establish security alone.

---

<a id="section-18"></a>
## 18. React Ecosystem & Build Tools

*35 questions — [Back to contents](#contents)*

<a id="qa-18-001"></a>
### 18.1. How would you access current locale with React Intl?

**Interview Answer:**

React Intl's `useIntl()` Hook returns the internationalization object, including `locale` and formatting methods. Call it inside a component under `IntlProvider`. The provider supplies the active locale and messages, so components can format output consistently with the application's chosen language.

<a id="qa-18-002"></a>
### 18.2. How would you format a date using React Intl?

**Interview Answer:**

Use React Intl's `FormattedDate` component or `useIntl().formatDate(value, options)` to display a locale-aware date. Configure options such as year, month, day and time zone as required. Use a consistent locale and time-zone policy, especially for SSR and hydration.

<a id="qa-18-003"></a>
### 18.3. How would you use FormattedMessage as a placeholder with React Intl?

**Interview Answer:**

`FormattedMessage` produces rendered content rather than necessarily a plain string suitable for an input placeholder. Use `useIntl().formatMessage({ id, defaultMessage })` to get a localized string and pass it to `placeholder`. Still provide a visible accessible label; a placeholder is not a replacement for one.

**Follow-up question:** Why is a placeholder not an accessible replacement for a form label?

**Answer:** It can disappear when typing and may be unreliable for accessible naming. Use an explicit label, with a placeholder only as supplementary guidance.

<a id="qa-18-004"></a>
### 18.4. How can Polymer web components be used in a React app?

**Interview Answer:**

Polymer components are Web Components and can be rendered in React using their custom element tags after registration. Depending on the React version, refs or native listeners may be needed for custom properties and events; React 19 improved custom-element support. Polymer is a legacy ecosystem, so check maintenance and compatibility.

<a id="qa-18-005"></a>
### 18.5. How would you implement internationalization (i18n) in React?

**Interview Answer:**

Implement i18n with a library such as React Intl or i18next. Maintain locale-specific message catalogs, choose the locale through a provider, and format numbers, dates and plural forms using locale-aware APIs. Support language switching, fallback messages, right-to-left layouts where needed and consistent server/client locale selection.

**Follow-up question:** How do you handle missing translations?

**Answer:** Use a defined fallback locale or default message, monitor missing keys, and test critical flows. Avoid showing raw translation identifiers to users when a meaningful fallback is available.

<a id="qa-18-006"></a>
### 18.6. Can you explain a/B Testing: How to implement A/B testing without affecting current users?

**Interview Answer:**

Assign eligible users consistently to experiment variants using a feature-flag or experimentation service. Keep assignment stable, define metrics and guardrails, monitor errors and performance, and ramp exposure gradually. Respect privacy requirements and avoid changing critical experiences without a rollback strategy. Experiment flags do not replace authorization.

<a id="qa-18-007"></a>
### 18.7. How does tree shaking work in modern bundlers?

**Interview Answer:**

Tree shaking removes unused code from a production bundle by analyzing statically analyzable module imports and exports, especially ES modules. Bundlers also consider side effects, so package metadata and module structure matter. Inspect the output bundle to verify unused dependencies are removed rather than assuming all imports are automatically eliminated.

**Follow-up question:** Why might a bundler keep an apparently unused module?

**Answer:** The module can have side effects, dynamic usage or incompatible module structure. Tree shaking must preserve behavior and depends on the build configuration.

<a id="qa-18-008"></a>
### 18.8. How would you avoid using relative path imports in create-React-app?

**Interview Answer:**

For CRA, supported versions can configure absolute imports using `baseUrl: 'src'` in `jsconfig.json` or `tsconfig.json`. Older versions used `NODE_PATH`, which is legacy. For modern Vite projects, configure aliases and align TypeScript paths with the bundler. Avoid inconsistent import resolution between development, tests and production.

<a id="qa-18-009"></a>
### 18.9. Can you explain webpack vs Vite vs esbuild/SWC for a React app?

**Interview Answer:**

Webpack is a highly configurable bundler; Vite provides a fast development experience and optimized builds using its version-specific tooling. esbuild and SWC are fast compilation/transformation tools that may be used within build systems. Compare compatibility, build performance, plugin needs and migration cost rather than relying on a universal speed claim.

<a id="qa-18-010"></a>
### 18.10. What environment variables are safe to expose in a React app?

**Interview Answer:**

Only non-secret values should be exposed in a client React app, such as public API base URLs or public configuration. Vite's `VITE_` and CRA's `REACT_APP_` variables can be included in the bundle. Never expose private API keys, database credentials or signing secrets. Client environment files do not provide secrecy.

**Follow-up question:** If a Vite environment file is ignored by Git, can its values still be public?

**Answer:** Yes. If the build embeds a variable in client JavaScript, it is visible to browser users regardless of whether the source file is committed.

<a id="qa-18-011"></a>
### 18.11. What is the difference between a bundler and a compiler/transpiler in the React toolchain (e.g., Webpack vs Babel/SWC)?

**Interview Answer:**

A compiler or transpiler such as Babel or SWC converts syntax, including JSX and supported modern JavaScript, into target-compatible JavaScript. A bundler such as Webpack resolves the module graph, combines or splits modules and optimizes assets. Modern toolchains often integrate both roles.

**Follow-up question:** Does Babel automatically bundle a React application?

**Answer:** No. Babel transforms source syntax. A bundler resolves dependencies, produces chunks and assets, and may invoke a compiler as part of its pipeline.

<a id="qa-18-012"></a>
### 18.12. How do you implement feature flags in a React application?

**Interview Answer:**

Load flags from a configuration or feature-flag service, expose them through Context or a dedicated Hook, and render variants based on stable values. Define defaults, loading and failure behavior, and remove obsolete flags. Enforce permissions separately on the backend; client flags are not security controls.

<a id="qa-18-013"></a>
### 18.13. What are the main features of React Intl?

**Interview Answer:**

React Intl provides message formatting and translation, pluralization, locale-aware number/date/time/currency formatting and React provider/Hook integration. Message catalogs keep user-facing text separate from component code. It uses internationalization standards and APIs to avoid hardcoding language-specific formatting rules.

<a id="qa-18-014"></a>
### 18.14. What is the purpose of registerServiceWorker in React?

**Interview Answer:**

CRA historically offered service worker registration for offline caching and progressive web app behavior. A service worker can intercept requests and serve cached assets even when offline. It also introduces update and cache-invalidation concerns. Modern applications can use an explicitly configured service worker or PWA tooling when offline support is required.

<a id="qa-18-015"></a>
### 18.15. How would you debug your React Native?

**Interview Answer:**

Use React Native DevTools and supported development tools for the installed version, inspect logs and network activity, and reproduce the issue on the target device. Use Android or iOS native debugging tools for platform-specific issues. Older Chrome remote-debugging workflows are version-dependent; do not assume they remain supported.

<a id="qa-18-016"></a>
### 18.16. How would you do logging in React Native?

**Interview Answer:**

During development, use `console` and the React Native/Expo debugging tools appropriate to the installed version. For production, integrate crash reporting and structured logging with relevant release/device context. Avoid logging secrets or personal data, and distinguish JavaScript errors from native crashes.

<a id="qa-18-017"></a>
### 18.17. What is blue-green deployment, and how would you use it for a frontend?

**Interview Answer:**

Blue-green deployment maintains two release environments: the current live version and a separately prepared new version. Validate the new frontend, then switch traffic to it, retaining the old version for rollback. Use immutable assets, compatible backend APIs and suitable CDN/cache behavior to avoid serving mismatched releases.

**Follow-up question:** Why must older hashed JavaScript chunks sometimes remain available after a deployment?

**Answer:** Users may have an older HTML document open that references those chunks. Removing them immediately can cause lazy-load failures in active sessions.

<a id="qa-18-018"></a>
### 18.18. What compatibility issues should you consider when using React in different environments?

**Interview Answer:**

React's core model works with different renderers, but browser DOM APIs do not exist in SSR or React Native environments. Check platform-specific component APIs, browser compatibility and library support. Guard browser-only work and ensure server/client initial output matches when hydrating web apps.

<a id="qa-18-019"></a>
### 18.19. What checks should run in a React application’s build and test pipeline?

**Interview Answer:**

A CI pipeline should install dependencies reproducibly, run lint and type checking, execute relevant unit/integration and end-to-end tests, and produce a production build. Include security/dependency scans and accessibility/performance checks where appropriate. Publish immutable artifacts and block release when critical checks fail.

**Follow-up question:** Why run a production build in CI even if development tests pass?

**Answer:** Production compilation, environment configuration, static analysis and code splitting can reveal problems that do not occur in a development server.

<a id="qa-18-020"></a>
### 18.20. How does the React Hooks ESLint plugin help prevent Hook mistakes?

**Interview Answer:**

The React Hooks ESLint plugin detects incorrect Hook call placement and missing reactive dependencies. Its recommended rules also help identify unsafe patterns that prevent compiler optimizations. Run it during development and CI. Fix the actual code or explain a narrowly justified exception rather than disabling rules broadly.

<a id="qa-18-021"></a>
### 18.21. What are the popular React-specific linters?

**Interview Answer:**

Common React-related linting tools include ESLint with `eslint-plugin-react`, `eslint-plugin-react-hooks`, and `eslint-plugin-jsx-a11y`, plus TypeScript-aware rules where appropriate. They catch component, Hook and accessibility issues. Use a compatible shared configuration and keep formatting concerns separate when using Prettier.

<a id="qa-18-022"></a>
### 18.22. What is `TestRenderer` package in React?

**Interview Answer:**

`react-test-renderer` historically rendered React trees into JavaScript representations without requiring a browser DOM, supporting snapshots and inspection. It is deprecated in modern React and may not track new behavior reliably. Prefer React Testing Library for web components and appropriate native testing tools for React Native.

<a id="qa-18-023"></a>
### 18.23. What is code-splitting?

**Interview Answer:**

Code splitting divides application JavaScript into chunks so only necessary modules are loaded initially. Dynamic `import()` enables bundlers to create async chunks; `React.lazy` and Suspense can load component code on demand. Split by routes or large optional features and measure the resulting network/runtime trade-offs.

<a id="qa-18-024"></a>
### 18.24. What is the purpose of ESLint and Prettier in a React project?

**Interview Answer:**

ESLint analyzes code for bugs, rule violations and maintainability issues. Prettier formats code consistently, such as indentation and wrapping. They serve different purposes and can work together. Configure them to avoid conflicting formatting rules, and run checks automatically in development and CI.

<a id="qa-18-025"></a>
### 18.25. What is the difference between React Native and React?

**Interview Answer:**

React provides the component model, Hooks and declarative rendering. React DOM renders web interfaces, while React Native uses React to build native mobile interfaces with platform components such as `View` and `Text`. Much application logic can be shared, but styling, navigation and platform APIs differ.

<a id="qa-18-026"></a>
### 18.26. What is the role of Babel in a React project?

**Interview Answer:**

Babel is a JavaScript compiler/transpiler used to transform JSX and modern language syntax according to the configured targets. Plugins can support additional transformations and tooling. It is not a bundler by itself. Modern React projects may instead use SWC or other integrated compilers depending on the build setup.

<a id="qa-18-027"></a>
### 18.27. How would you roll out a new frontend release to production safely?

**Interview Answer:**

Build an immutable, tested release; deploy it to staging and verify critical workflows. Roll out through canary, blue-green or feature-flag strategies as appropriate. Monitor errors, performance and business metrics, ensure frontend/backend compatibility and keep a tested rollback path. Gradually expand exposure when the release is healthy.

**Follow-up question:** How do you avoid breaking an older frontend when releasing a new backend?

**Answer:** Maintain compatible APIs during the rollout, introduce additive changes first and coordinate migrations. Retire old behavior only after clients have been upgraded.

<a id="qa-18-028"></a>
### 18.28. Can you explain library Upgrade: A component breaks when upgrading a library version -- how do you manage dependencies?

**Interview Answer:**

Reproduce the failure and identify the changed API using the package changelog, migration guide and dependency tree. Pin or roll back if needed, then upgrade in a controlled branch and update the affected code and tests. Run CI and staging validation before releasing. Avoid unreviewed mass dependency upgrades.

<a id="qa-18-029"></a>
### 18.29. How do you handle localization and internationalization in React?

**Interview Answer:**

Keep translatable messages in locale catalogs, use a library such as React Intl or i18next, and format numbers, dates, currencies and plural forms using locale-aware APIs. Provide language selection, fallback handling and right-to-left support when required. Test translated layouts and ensure consistent locale resolution during hydration.

<a id="qa-18-030"></a>
### 18.30. What should you expect in a React machine-coding interview round?

**Interview Answer:**

A React machine-coding interview typically asks you to implement a practical UI such as a searchable list, form, modal or pagination. Clarify requirements, design state and component boundaries, implement working behavior and handle loading, errors and accessibility. Explain trade-offs and test important interactions rather than focusing only on styling.

<a id="qa-18-031"></a>
### 18.31. How would you roll back a faulty frontend release?

**Interview Answer:**

Roll back by redeploying the previous verified immutable release or switching traffic back to a healthy environment. Ensure CDN and asset caches serve matching HTML and chunks, and preserve API compatibility. Monitor recovery metrics and document the root cause before attempting a corrected rollout.

**Follow-up question:** Why might a rollback not restore functionality immediately?

**Answer:** CDN/browser caches, incompatible backend changes or stale HTML may still affect users. Verify the exact served version and dependency compatibility during recovery.

<a id="qa-18-032"></a>
### 18.32. What is chaos engineering for frontend?

**Interview Answer:**

Frontend chaos engineering deliberately tests resilience against controlled failures such as slow networks, unavailable APIs, failed chunks or intermittent responses. Use safe test environments or limited experiments with clear guardrails. Verify fallback UI, retries, observability and recovery rather than intentionally disrupting users without controls.

<a id="qa-18-033"></a>
### 18.33. What are the features of create React app?

**Interview Answer:**

Create React App historically provided a ready-to-use React toolchain with development server, production builds, tests and hidden bundler configuration via `react-scripts`. It simplified initial setup but limited direct configuration and newer framework integration. CRA is deprecated for new applications; use a maintained alternative.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-18-034"></a>
### 18.34. Why is Create React App deprecated, and what should new projects use?

**Interview Answer:**

Create React App was deprecated for new apps as its older toolchain and lack of integrated modern application features made ongoing maintenance difficult. Use Vite for a client-rendered app when appropriate or a recommended React framework for routing, server rendering and full-stack features. Migrate existing projects deliberately rather than rewriting unnecessarily.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

<a id="qa-18-035"></a>
### 18.35. What is Vite, and why is it preferred over Create React App today?

**Interview Answer:**

Vite is a modern frontend build tool with a fast development server, module-based development, hot updates and optimized production builds. It is a maintained alternative to CRA for client React apps and supports flexible plugins and TypeScript. Choose a React framework instead when integrated server rendering or other full-stack features are required.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

**Follow-up question:** Does a Vite app automatically provide SSR, routing and server APIs?

**Answer:** No. Vite is a build tool with SSR capabilities that require integration; routing and full-stack features usually come from additional libraries or a framework.

---

<a id="section-19"></a>
## 19. Legacy, Ecosystem & Additional Concepts

*9 questions — [Back to contents](#contents)*

<a id="qa-19-001"></a>
### 19.1. How do you access imperative API of web components?

**Interview Answer:**

Use a React ref to obtain the custom element instance, then call its documented imperative methods or set supported properties after mounting. React 19 improves custom-element property and event support; earlier versions may need manual event listeners or property assignment. Clean up any listeners when the component unmounts.

**Follow-up question:** Why might an imperative Web Component call fail before mounting?

**Answer:** The custom element ref may be null or the element may not yet be initialized. Wait for commit and any required custom-element readiness signal.

<a id="qa-19-002"></a>
### 19.2. How would you programmatically trigger click event in React?

**Interview Answer:**

Attach a ref to the intended DOM element and call `ref.current?.click()` when a genuine imperative browser click is required. For shared application logic, prefer calling the underlying handler or action directly rather than simulating a click. Browser security restrictions may still require a trusted user gesture for certain APIs.

**Follow-up question:** Is invoking `.click()` identical to calling an application handler?

**Answer:** No. A DOM click participates in browser event behavior and default actions, whereas invoking a handler directly only runs that function. Some APIs also distinguish trusted user gestures.

<a id="qa-19-003"></a>
### 19.3. What are capture phase events?

**Interview Answer:**

Capture-phase events travel through ancestors toward the target before the normal bubbling phase. In React, handlers such as `onClickCapture` run during capture. Use them when a parent must observe or coordinate an event before descendant bubbling handlers, and avoid stopping propagation unnecessarily.

<a id="qa-19-004"></a>
### 19.4. What are the advantages of React over Vue.js?

**Interview Answer:**

React offers flexible component composition, a broad ecosystem and strong adoption across many applications. Vue provides a progressive framework with integrated conventions and reactive templates that some teams find easier to adopt. Both support modern UI development. Choose based on requirements, team expertise and library compatibility rather than claiming React is universally superior.

<a id="qa-19-005"></a>
### 19.5. What does MVW mean, and is it useful for modern React interviews?

**Interview Answer:**

MVW means Model–View–Whatever, a historical umbrella term for UI architectures that separate data and presentation without prescribing one exact controller or view-model pattern. Its trade-offs depend on the concrete framework. Modern React interviews are better served by discussing component composition, state ownership and unidirectional data flow.

<a id="qa-19-006"></a>
### 19.6. What happened to event pooling?

**Interview Answer:**

React DOM in version 16 and earlier reused SyntheticEvent objects through event pooling, so their fields could be cleared after the handler unless `persist()` was called. React 17 removed pooling on the web, so `event.persist()` is no longer needed there. React Native behavior depends on its version and renderer.

**Follow-up question:** Do React 17+ SyntheticEvents become invalid merely because a handler returned?

**Answer:** On React DOM, no. Event pooling was removed. However, DOM state and event-target properties can still change, so capture relevant values for asynchronous work when needed.

<a id="qa-19-007"></a>
### 19.7. When do we need a Higher Order Component?

**Interview Answer:**

Use an HOC when several existing components need a reusable wrapper behavior, such as authorization presentation or logging, and the wrapper is the natural API. HOCs remain useful in older class-based code. For shared stateful logic in modern function components, custom Hooks are often simpler and avoid extra wrapper layers.

<a id="qa-19-008"></a>
### 19.8. What are React Mixins?

**Interview Answer:**

Mixins were a legacy pattern used with `React.createClass` to share methods and lifecycle behavior between components. They often created implicit dependencies and naming conflicts. Modern React prefers custom Hooks for reusable stateful logic, ordinary helper functions for utilities and explicit composition for UI behavior.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

**Follow-up question:** Why are custom Hooks preferred over mixins?

**Answer:** Hooks share logic through explicit function calls and dependencies instead of merging methods into a component instance, reducing hidden dependencies and naming collisions.

<a id="qa-19-009"></a>
### 19.9. Why is ReactDOM.render considered a legacy API?

**Interview Answer:**

`ReactDOM.render()` was the legacy client mounting API and was removed in React 19. Modern client-rendered applications use `createRoot(container).render(<App />)` from `react-dom/client`, which supports modern scheduling features. For existing server-rendered HTML, use `hydrateRoot` instead of replacing the markup with a new root.

*Version note: this question involves legacy or version-dependent behavior; use the modern approach described in the answer.*

---

## Official references

Use these for version-sensitive topics and deeper examples.
- [React 19 official release](https://react.dev/blog/2024/12/05/react-19)
- [React Hooks and built-in APIs](https://react.dev/reference/react/hooks)
- [React render and commit](https://react.dev/learn/render-and-commit)
- [React Strict Mode](https://react.dev/reference/react/StrictMode)
- [React useEffect](https://react.dev/reference/react/useEffect)
- [React useOptimistic](https://react.dev/reference/react/useOptimistic)
- [React useActionState](https://react.dev/reference/react/useActionState)
- [React useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)
- [Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)
- [React Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1)
- [React Router documentation](https://reactrouter.com/start/modes)
