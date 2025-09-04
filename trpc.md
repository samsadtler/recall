# tRPC

Front-end and backend type safety without code generation requirements like graphql. For applications using typescript front and back. schema free. typesafe REST like but calls functions not endpoints!
- REST
- Mono repo  
- reactQuery (under the hood)
- [tRPC](https://trpc.io/docs/getting-started)
- `getUser(id)` instead of GET `/users/:id`

# tRCP server

```js
import { initTRPC } from '@trpc/server';
const t = initTRPC.create();

const appRouter = t.router({
  user: {
    list: t.procedure.query(async () => {
      // Retrieve users from a datasource, this is an imaginary database
      const users = await db.user.findMany();
      return users;
    })
    }
})
```

# tRPC types

from server
```js
    export type AppRouter = typeof appRouter;
```


# tRPC client

```js
const trpc = createTRPCClient<AppRouter>({
  links: [
    splitLink({
      condition: (op) => op.type === 'subscription',
      true: httpSubscriptionLink({
        url: 'http://localhost:3000',
        transformer,
      }),
      false: httpBatchStreamLink({
        url: 'http://localhost:3000',
        transformer,
      }),
    }),
  ],
});

async function main() {

  const users = await trpc.user.list.query();
  const createdUser = await trpc.user.create.mutate({ name: 'sachinraja' });

}
```