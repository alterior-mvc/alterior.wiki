This page is for planning Alterior's *Transparent Services* model.

# Introduction

Alterior has always been focused on a future where Javascript packages are _isomorphic_. This means a package can be consumed transparently in the environment you want to use it, and the right thing happens.

For Alterior, which is a server-side framework, part of this vision means that projects which are built on Alterior should be consumable within the browser, where the end result is that the package acts as a transparent "proxy" for the backend service hosted somewhere on the Internet.

For example, imagine an Alterior web service defined in package `@example/backend`:

```typescript
import { WebService } from '@alterior/web-server';

@WebService()
export class ExampleBackend {
    @Get('/random-quote')
    randomQuote() {
        return {
            text: "All the world’s a stage",
            author: "William Shakespeare"
        };
    }
}
```

From within your frontend project (ie Angular/React), you should be able to:
```bash
npm install @example/backend
```

And then,
```typescript
import { ExampleService } from '@example/backend';

let service : ExampleService;
let result = await service.randomQuote();
console.dir(result);
// { "text": "All the world's a stage", "author": "William Shakespeare" }
``` 