## 1. Outline
TGrid supports workers for RFC.



## 2. Dedicated Worker
### 2.1. WorkerServer
```typescript
namespace tgrid.protocols.workers
{
    export class WorkerServer
        extends components.CommunicatorBase
    {
        public readonly state: WorkerServer.State;
        public readonly arguments: string[];

        public constructor();

        public open<Provider extends object>(provider?: Provider): Promise<void>;
        public close(): Promise<void>;
    }
}

namespace tgrid.components
{
    export class CommunicatorBase<Provider extends object>
    {
        public getDriver<Controller extends object>(): Driver<Controller>;
        public join(): Promise<void>;
    }
}
```

### 2.2. WorkerConnector
```typescript
namespace tgrid.protocols.workers
{
    export class WorkerConnector<Provider extends object = {}>
        extends components.CommunicatorBase<Provider>
    {
        public readonly state: WorkerConnector.State;

        public constructor(provider?: Provider);

        public compile(content: string, ...args: string[]): Promise<void>;
        public connect(jsFile: string, ...args: string[]): Promise<void>;
        public wait(): Promise<void>;
        public close(): Promise<void>;
    }
}
```




## 3. Shared Worker
### 3.1. SharedWorkerServer
```typescript
namespace tgrid.protocols.workers
{
    export class SharedWorkerServer
    {
        public readonly state: SharedWorkerServer.State;

        public constructor();

        public open(cb: AcceptorCallback): Promise<void>;
        public close(): Promise<void>;
    }
    type AcceptorCallback = (acceptor: SharedWorkerAcceptor) => void;
}
```

### 3.2. SharedWorkerAcceptor
```typescript
namespace tgrid.protocols.workers
{
    export class SharedWorkerAcceptor
        extends components.CommunicatorBase
    {
        public readonly state: SharedWorkerAcceptor.State;

        public accept(): Promise<void>;
        public reject(): Promise<void>;

        public listen<Provider extends object>(provider: Provider): Promise<void>;
        public close(): Promise<void>;
    }

    namespace tgrid.components
    {
        export class CommunicatorBase<Provider extends object>
        {
            public getDriver<Controller extends object>(): Driver<Controller>;
            public join(): Promise<void>;
        }
    }
}
```

### 3.3. SharedWorkerConnector
```typescript
namespace tgrid.protocols.workers
{
    export class SharedWorkerConnector<Provider extends object = {}>
        extends components.CommunicatorBase<Provider>
    {
        public readonly state: SharedWorkerConnector.State;

        public constructor();
        public constructor(provider: Provider);

        public connect(jsFile: string): Promise<void>;
        public wait(): Promise<void>;
        public close(): Promise<void>;

        public static compile(content: string): string;
    }
}
```




## 4. Examples
### 4.1. Worker with compilation


### 4.2. Imitate Thread with Worker & Mutex
#### [`examples/thread/child.ts`](https://github.com/samchon/tgrid-examples/tree/master/src/thread/child.ts)
```typescript
import { WorkerServer } from "tgrid/protocol/worker";
import { Driver } from "tgrid/base";

import { Mutex } from "tstl/thread";
import { randint } from "tstl/algorithm";

interface IController
{
    mutex: Mutex;
    print(str: string): void;
}

async function main(str: string): Promise<void>
{
    // PREPARE SERVER & DRIVER
    let server: WorkerServer = new WorkerServer();
    let driver: Driver<IController> = server.getDriver<IController>();

    // REMOTE FUNCTION CALLS
    await driver.mutex.lock();
    {
        for (let i: number = 0; i < 20; ++i)
            await driver.print(str);
        await driver.print("\n");
    }
    await driver.mutex.unlock();

    // CLOSE THE SERVER (WORKER)
    await server.close();
}
main(randint(0, 9) + "");
```

#### [`examples/thread/parent.ts`](https://github.com/samchon/tgrid-examples/tree/master/src/thread/parent.ts)
```typescript
import { WorkerConnector } from "tgrid/protocols/workers";

import { Vector } from "tstl/container";
import { Mutex } from "tstl/thread";

// FEATURES TO PROVIDE
namespace provider
{
    export var mutex = new Mutex();
    export function print(str: string): void
    {
        process.stdout.write(str);
    }
}

async function main(): Promise<void>
{
    let workers: Vector<WorkerConnector<typeof provider>> = new Vector();

    // CREATE WORKERS
    for (let i: number = 0; i < 4; ++i)
    {
        // CONNECT TO WORKER
        let w = new WorkerConnector(provider);
        await w.connect(__dirname + "/child.js");

        // ENROLL IT
        workers.push_back(w);
    }

    // WAIT THEM TO BE CLOSED
    for (let w of workers)
        try
        {
            await w.join();
        }
        catch {} // CHILD-PROCESS CAN BE CLOSED VERY QUICKLY
}
main();
```

> ```bash
> 11111111111111111111
> 88888888888888888888
> 44444444444444444444
> 33333333333333333333
> ```

### 4.3. Chat Application with Shared Worker