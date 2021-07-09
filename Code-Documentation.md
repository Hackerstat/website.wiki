# Coding Style Guide

## 1.0 Source File Basics

### 1.1 File Naming
Files must be in CamelCase (i.e. addIntegration.*).

### 1.2 Directory Organization
In the src file there are three main directories that will be mostly used:
  1. `Components` contains all React Components that are used on the Frontend.
  2. `pages` contains both files for API routes and webpages.
  3. `utils` contains all misc. files that include data validation functions, mongo functions, and web scraping functions.

The vast majority of coding work should be put into one of these three directories.

### 2.0 Formatting

#### 2.1 React Component Format
In this project, all React Components have to be **Functional** Components that, if needed, use [Hooks](https://reactjs.org/docs/hooks-reference.html) for Event Lifecycle and State.

#### 2.2 Indent Spacing
Indents have to be double spaced.

#### 2.3 Constants
All variables that are not manipulated must be a constant variable, and the variable must be spelled with all uppercase letters and underscores for spaces. If the constant variable appears in more than one file, it must be put in the `utils/constants.ts` file so it can be accessed by multiple files.

#### 2.4 Braces
All control structures (i.e. `if`, `else`, and etc..) must have braces, no exception.

#### 2.5 Functions
All functions must be arrow functions unless if it is absolutely necessary.

### 3.0 Types

#### 3.1 Type Organization
If you have a function or variable that uses a type is only limited to that current file, you should create that type in the only file it is used. If you have a type that is used in multiple files, store that type in `utils/utils.d.ts` so it can be retrieved from multiple files.

#### 3.2 React Components Type
All React Components must be typed with Generic type `FunctionComponent` along with the type of the functions props.
- Ex.: const component: FunctionComponent<PropType> = ({x}) => {...}

### 4.0 JSDOC
For all functions and components, each need a JSDOC comment on top of it. Using JSDOC cuts down on the amount of excess commenting unless in absolutely necessary. The required properties on the JSDOC comment are:
- @title: Name of the function/component.
- @description: Brief description of the function/components use and functionality.
- @author: List of authors who worked on function from most work done to least work done.
- @params: List of params accepted by the function/component
- @returns: Variable that the function/component returns.
