## 1. Web Socket
### 1.1. WebServer
```typescript
class WebServer
{
    public constructor();
    public constructor(cert: string, key: string);

    public open
        (
            port: number, 
            cb: (acceptor: WebAcceptor)=>Promise<void>
        ): Promise<void>;
    public close(code?: number, reason?: string): Promise<void>;
}
```

### 1.2. WebAcceptor
```typescript
class WebAcceptor
{
    public accept(
            protocol?: string, 
            allowOrigin?: string, 
            cookies?: WebAcceptor.ICoookie[]
        ): Promise<void>;
    public reject(status: number, reason:): Promise<void>;
    
    public listen<Provider extends object>
        (provider: Provider): Promise<void>;
    public close(): Promise<void>;
}
```

### 1.3. WebConnector
```typescript
class WebConnector<Provider extends object = {}>
{
    public constructor();
    public constructor(provider: Provider);

    public connect(path: string, protocols: string[]): Promise<void>;
    public close(): Promise<void>;
    
    public wait(): Promise<void>;
    public wait(ms: number): Promise<boolean>;
    public wait(until: Date): Promise<boolean>;

    public getController<Controller extends object>
        (): Promisify<Controller>;
}
```




## 2. Worker
### 2.1. Dedicated Worker
```typescript
class WorkerConnector<Provider extends object = {}>
{
    public constructor();
    public constructor(provider: Provider);

    public compile(script: string): Promise<void>;
    public connect(jsFile: string): Promise<void>;
    public close(): Promise<void>;

    public getController<Controller extends object>
        (): Promisify<Controller>;
}
```

```typescript
class WorkerServer<Provider extends object = {}>
{
    public constructor();
    public constructor(provider: Provider);

    public getController<Controller extends object>
        (): Promisify<Controller>;
}
```

### 2.2. Shared Worker





## 3. Custom Protocol
