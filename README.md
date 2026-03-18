# Effects

## Objectives

At the end of this section you should be able to:

- Explain why we need to use `useEffect` in our components
- Use the `useEffect` hook to sends an HTTP request in a React component
- Implement a React component loading data from a remote server

## Prerequisites

This section relies on knowledge of a few topics you have covered before, that
you may want to refresh yourself on before you continue, or look back to if
there is something here you don't understand. These are:

- HTTP Requests in JavaScript (fetch)
- Component Rendering

For this unit, we will also use this [simple server](https://github.com/makersacademy/todo-list-server/tree/main). 

Here are the main endpoints for the server: 


| Endpoint            | Method | Example Request | Response Data |
|---------------------|--------|----------------|---------------|
| `/all`              | GET    | N/A            | {"todos":[{"title":"Clean hamster cage","done":false,"tags":["chores","pet"]},{"title":"Buy groceries","done":false,"tags":["chores","food"]},{"title":"Write curriculum","done":false,"tags":["chores"]}]} |
| `/tagged/<tagName>` | GET    | `/tagged/food` | {"todos":[{"title":"Buy groceries","done":false,"tags":["chores","food"]}]} |



## The Problem - Render Loops

Whenever we **render** a component, we run its function. As a rule of thumb, we
**re-render** a component _every time_ its _props_ or _state_ change.

This is good for updating the contents or appearance of a component, but it
poses a challenge if we want to do HTTP requests to a server. Consider this
component:

```
const TodoList = () => {
  const [todos, setTodos] = useState([]);

  const URL = `https://makers-todo-list-server.onrender.com/all`;

  const fetchTodos = async () => {
    const response = await fetch(URL)
    const data = await response.json();
   
    setTodos(data.todos)
  }

  fetchTodos();

  return (
    <>
      <h2>Todos List:</h2>
      <div className="todo-list">
        {todos.map((todoData) => (
          <Todo todo={todoData} />
        ))}
      </div>
    </>
  );
};

```

There's a few parts to the `TodoList` component, so let's break it down.

1. We set up some _state_ to hold the list of todos. We initialise this with an
   empty array.
2. We `fetch` the list of todos from our server by calling the `/all` endpoint, then parse the JSON response 
3. We use `setState` to update the state with the data from the server.
4. We iterate over the `todos` array, producing a `<Todo />` for each element,
   passing the `todoData` as a prop. 

Looks good so far? Remember that the `TodoPage` function will run _every time_
the state changes. Which means that every time we fetch the data and set the
todos, we run the function again... meaning we fetch the data again, and set the
todos again.... meaning we fetch the data again and....

**An infinite loop! Not ideal. In react, we call this a _render loop_.**

<details>
<summary>Here is a version of the code you can run on your machine to see the infinite loop in action.</summary>

```jsx
function App() {
  return (
    <TodoList/>
  );
}

const TodoList = () => {
  const [todos, setTodos] = useState([]);

  const URL = `https://makers-todo-list-server.onrender.com/all`;

  const fetchTodos = async () => {
    const response = await fetch(URL)
    const data = await response.json();
   
    setTodos(data.todos)
  }

  fetchTodos();

  return (
    <>
      <h2>Todos List:</h2>
      <div className="todo-list">
        {todos.map((todoData) => (
          <Todo todo={todoData} />
        ))}
      </div>
    </>
  );
};

const Todo = (props) => {
  console.log(props)
   return (
     <div>
       <h3 className="todo-title">{props.todo.title}</h3>
      <p className="todo-done">Done: {props.todo.done}</p>
     </div>
  )
}
```

If you run the above, and **open your network tab to check out what requests are being sent**, you will **see that the server gets send endless requests** one after the other. 

</details> 

## Effects we can control

To avoid this, we need a way to run the fetch _only once_, the first time the
component is rendered. To do this, we can use a built-in react function called
`useEffect`.

> **Note:** `useEffect` and `useState` are known as _hooks_. You don't need to
> worry too much about the details now, but by convention, React hooks always
> start with the word "use".

The `useEffect` function takes two arguments:

1. The function (effect) we want to run.
2. A _dependency array_, which controls _when_ the component will run the
   effect. If the dependency array contains different values between one
   component render and the next, the effect will run.

   This means that if we want the effect to only ever run once, we can provide
   an empty dependency array.

It looks like this:

```javascript
useEffect(() => {
  // Effect code goes here
}, []);
```

We can rewrite our `TodoList` component to only fetch once:

```jsx
const TodoList = () => {
  const [todos, setTodos] = useState([]);

  useEffect(() => {
    const URL = `https://makers-todo-list-server.onrender.com/all`;
    
    const fetchTodos = async () => {
    const response = await fetch(URL)
    const data = await response.json();
   
    setTodos(data.todos)
  }

  fetchTodos();
  }, []);

  return (
    <>
      <h2>Todos List:</h2>
      <div className="todo-list">
        {todos.map((todoData) => (
          <Todo todo={todoData} />
        ))}
      </div>
    </>
  );
};

```

Now, our `fetch` will only run once, the first time this component is loaded.
Once the data comes back, it will update the state, and display the todos on the
page.

> **Note:** ESLint sometimes complains about using an empty dependency array. 
> You're welcome to look up the reasoning behind this, but you can use the
> comment `// eslint-disable-next-line` to ignore it for now.

## Exercise

Write a component called `Joke` that will do a fetch request to the Joke API
below, and display it on the page.

URL: https://official-joke-api.appspot.com/random_joke

You can use `curl` or the browser to see the format of the response.

## Changing the Dependency Array

Our `TodoList` component above is ok, but we can spice things up further! Let's say that instead of always showing all the Todos, **I want to instead be able to switch between them based on their tag**. In that scenario, I might need to rewrite my example above slightly, in order to let the user pick what they want to display: 

```
const App = () => {
  const [selectedTag, setSelectedTag] = useState("chores"); 

  const tagList = ["chores", "pet", "food"];

  return (
    <>
    {tagList.map((tag) => {
      return <button onClick={() => { setSelectedTag(tag)} }>{tag}</button>
    })}
      <TodoList tag={selectedTag} />
  </>
  );
}
```

In this scenario, I set in my App what category of Todo I want to display, either "chore", "pet" or "food". The buttons will let me switch between them easily. Once that's done, we need to make sure we use the `useEffect` hook's **dependency array** properly to change the Todos displayed on the screen:

```
const TodoList = (props) => {
  const [todos, setTodos] = useState([]);

  useEffect(() => {
    const URL = `https://makers-todo-list-server.onrender.com/tagged/${props.tag}`;
    
    const fetchTodos = async () => {
    const response = await fetch(URL)
    const data = await response.json();
   
    setTodos(data.todos);
  }

  fetchTodos();
  //-----------> This is no longer an empty array!
  }, [props.tag]);

  return (
    <>
      <h2>Todos List:</h2>
      <div className="todo-list">
        {todos.map((todoData) => (
          <Todo todo={todoData} />
        ))}
      </div>
    </>
  );
};
```

In the previous version, **we had an empty dependency array**. This means that **the effect woud only run once**, after the first render of the component. Now we have changed this behaviour to instead run every time the `props.tag` value changes. When a user clicks on a button, **the props being passed to the `TodoList` component change, triggering a re-run of the effect.**

**This means that every time the user clicks one of the buttons, the list of Todos will be refetched from the server, and re-displayed on the page.** 

Perfect!