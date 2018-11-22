## 1. Outline
## 2. Dedicated Worker
### 2.1. WorkerServer
```typescript
class WorkerServer<Provider extends object = {}>
    extends CommunicatorBase<Provider>
{
    public constructor();
    public constructor(provider: Provider);
}

class CommunicatorBase<Provider extends object>
{
    public getDriver<Controller extends object>(): Driver<Controller>;
    public join(): Promise<void>;
}
```

### 2.2. WorkerConnector
```typescript
class WorkerConnector<Provider extends object = {}>
    extends CommunicatorBase<Provider>
{
    public constructor();
    public constructor(provider: Provider);

    public compile(content: string): Promise<void>;
    public connect(jsFile: string): Promise<void>;
    public close(): Promise<void>;
}
```

## 3. Shared Worker
### 3.1. SharedWorkerServer
```typescript
class SharedWorkerServer
{
    public constructor(cb: AcceptorCallback);
    public close(): Promise<void>;
}
type AcceptorCallback = (acceptor: SharedWorkerAcceptor) => void;
```

### 3.2. SharedWorkerAcceptor
```typescript
export class SharedWorkerAcceptor
{
    public accept(): Promise<void>;
    public reject(): Promise<void>;

    public listen<Provider extends object>
        (provider: Provider): Promise<void>;
    public close(): Promise<void>;
}
```

### 3.3. SharedWorkerConnector
```typescript
export class SharedWorkerConnector<Provider extends object = {}>
    extends CommunicatorBase<Provider>
{
    public constructor();
    public constructor(provider: Provider);

    public connect(jsFile: string): Promise<void>;
    public close(): Promise<void>;

    public wait(): Promise<void>;
    public wait(ms: number): Promise<boolean>;
    public wait(until: Date): Promise<boolean>;

    public static compile(content: string): string;
}
```

## 4. Examples
### 4.1. Worker with compilation
### 4.2. Imitate Thread with Worker & Mutex
### 4.3. Chat Application with Shared Worker