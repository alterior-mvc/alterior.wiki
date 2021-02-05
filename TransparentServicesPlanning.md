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

@Component()
export RandomQuoteComponent {
    constructor(
        private exampleService : ExampleService
    ) {
    }

    quote : { text : string, author : string };
    ngOnInit() {
        let service : ExampleService;
        this.quote = await service.randomQuote();
        // this.quote is:
        // { "text": "All the world's a stage", "author": "William Shakespeare" }
    }
}
```
This is an example of a _Transparent Service_.

# Wait, I can't bundle my backend's codebase into my frontend!

The magic that makes this work relies on some `package.json` features exposed by Webpack. Previously there was the `browser` field, and now there is a far more flexible `exports` field which allows a package author to specify different implementations for any particular environment. 

An NPM package which contains an Alterior transparent service will use `exports`/`browser` to override the implementation of a backend when it is utilized by Webpack or any other bundler which supports these fields. When this is done, Webpack will have no reason to bundle your backend code, because it is not actually referenced by your frontend. Instead, it will reference the code you intend when the service is used within a browser context.

# Is it that simple? No

## Typescript
When you use an NPM package within Typescript (assuming `moduleResolution: "node"`), Typescript is unaware of the context you are intending to use the package. As such, it has no way to express different module declarations depending on context. So you can only have a single set of type declarations that tell Typescript about the shape of your module. Some types may be backend-only, and be totally "unexposed" to the client. How do we handle this fact in a transparent-services system?

### Story

We should never emit (into the `browser` target) a concrete type unless it is exposed. Any concrete type that is unexposed but referenced within the frontend app will then result in a runtime failure.

## 
