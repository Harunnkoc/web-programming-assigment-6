# Post Dashboard – Assignment 6

Web Programming – Fall 2026

Student: Harun Ahmet Koç  
Student ID: 230408013

## About

This is a small React application that loads posts from JSONPlaceholder and lets users filter them by title. It displays loading, error and empty messages depending on the current state.

## File organization

- `src/api/postsApi.js`: Fetches posts and checks the HTTP response.
- `src/reducer/postsReducer.js`: Contains the initial async state and reducer actions.
- `src/components/Post.jsx`: Displays a single post.
- `src/components/PostList.jsx`: Displays posts using map and unique IDs.
- `src/components/FilterForm.jsx`: Controlled title filter input.
- `src/App.jsx`: Manages the async state, effect and filter value.
- `src/main.jsx`: Starts the React application.
- `index.html` and `package.json`: HTML entry point and Vite project configuration.

## Challenges

One challenge is handling loading, success and error states without changing the existing state object. The reducer returns a new object for each action.

Another challenge is keeping fetching separate from rendering. The effect runs on mount, and its cleanup cancels the request if the component is unmounted.

Filtering is done during render using the original posts array and the current filter value. The filtered list is not stored in state, so it stays up to date.

## How to run

Install dependencies and start Vite:

```bash
npm install
npm run dev
```

An internet connection is needed to fetch posts from the API.

To build the project:

```bash
npm run build
```
