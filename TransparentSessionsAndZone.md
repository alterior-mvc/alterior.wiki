# Transparent Services & Zone.js 

## Request
```typescript
@WebService()
export class MyService {
    @Get()
    get() {
        return {
            service: '@example/my-service',
            userAgent: WebRequest.current.userAgent
        };
    }
}
```

## Response
```typescript
@WebService()
export class MyService {
    @Get()
    get() {
        WebResponse.current.status(418).send("I'm a teapot!") // I'm a teapot
    }
}
```

## Sessions

```typescript
export class MySession extends Session {
    count = 0;
}

@WebService()
export class MyService {
    @Get()
    get() {
        MySession.current.count += 1
        return {
            service: '@example/my-service',
            count: MySession.current.count
        };
    }
}
```
