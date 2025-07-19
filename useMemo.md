---
recall: header
---

# useMemo()
usage

```js
    function TodoList({ todos, tab }) {
        const visibleTodos = useMemo(
            () => filterTodos(todos, tab), // expensive function
            [todos, tab]
        );
    }
```

## When to useMemo?
- preformance issue which can not be resolved by rewriting the component
- better to write your comment in a way that you don’t need it, like passing only required props to the component

## When not to useMemo?