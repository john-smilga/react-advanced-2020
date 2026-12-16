# Advanced React (2020)

Short, focused examples of React hooks and patterns, one topic per folder. Built with React 16 and React Router 5.

> This is the 2020 version, kept for students who are following it. For current React, use [react-course-v3](https://github.com/john-smilga/react-course-v3).

The [React tutorial on YouTube](https://youtu.be/iZhV0bILFb0) covers the same topics for free.

## Topics

Each topic has a `setup` folder to work in and a `final` folder with the finished code. The practice projects are in [react-projects](https://github.com/john-smilga/react-projects).

| # | Topic | Practice projects |
|---|---|---|
| 1 | [useState](./src/tutorial/1-useState) | Birthday Reminder, Reviews, Menu |
| 2 | [useEffect](./src/tutorial/2-useEffect) | Tours, Tabs, Slider |
| 3 | [Conditional rendering](./src/tutorial/3-conditional-rendering) | Tours, Accordion, Tabs |
| 4 | [Forms](./src/tutorial/4-forms) | Lorem Ipsum, Color Shades Generator, Grocery Bud |
| 5 | [useRef](./src/tutorial/5-useRef) | Navbar |
| 6 | [useReducer](./src/tutorial/6-useReducer) | Cart |
| 7 | [Prop drilling](./src/tutorial/7-prop-drilling) |  |
| 8 | [useContext](./src/tutorial/8-useContext) | Modal and Sidebar, Stripe Submenus, Cart |
| 9 | [Custom hooks](./src/tutorial/9-custom-hooks) |  |
| 10 | [PropTypes](./src/tutorial/10-prop-types) |  |
| 11 | [React Router 5](./src/tutorial/11-react-router) |  |
| 12 | [memo, useMemo, useCallback](./src/tutorial/12-memo-useMemo-useCallback) |  |

## How to run it

```bash
git clone https://github.com/john-smilga/react-advanced-2020.git
cd react-advanced-2020
npm install
npm start
```

Then import the example you want to see in `src/App.js`.

**On Node 17 or newer** the 2020 build tools stop with `ERR_OSSL_EVP_UNSUPPORTED`. On Mac or Linux, start it like this instead:

```bash
NODE_OPTIONS=--openssl-legacy-provider npm start
```
