## 1. Outline


## 2. Objects
### 2.1. WebServer
```typescript
class WebServer
{
    public constructor();
    public constructor(cert: string, key: string);

    public open(port: number, cb: AcceptorCallback): Promise<void>;
    public close(code?: number, reason?: string): Promise<void>;
}
type AcceptorCallback = (acceptor: WebAcceptor) => void;
```

### 2.2. WebAcceptor
```typescript
class WebAcceptor extends CommunicatorBase
{
    public accept
        (
            protocol?: string, 
            allowOrigin?: string, 
            cookies?: WebAcceptor.ICoookie[]
        ): Promise<void>;
    public reject(status?: number, reason?: number): Promise<void>;
    
    public listen<Provider extends object>
        (provider: Provider): Promise<void>;
    public close(): Promise<void>;
}

class CommunicatorBase<Provider extends object = {}>
{
    public getDriver<Controller extends object>(): Driver<Controller>;
}
```

### 2.3. WebConnector
```typescript
class WebConnector<Provider extends object = {}>
    extends CommunicatorBase<Provider>
{
    public constructor();
    public constructor(provider: Provider);

    public connect(url: string, protocols: string[]): Promise<void>;
    public close(): Promise<void>;
    
    public wait(): Promise<void>;
    public wait(ms: number): Promise<boolean>;
    public wait(until: Date): Promise<boolean>;
}
```

## 3. Examples 
### 3.1. Calculator & Vector
### 3.2. Chat Console
### 3.3. Chat Application
