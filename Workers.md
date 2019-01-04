## 1. Outline
TGrid considers workers as network systems.

Worker is designed to support thread in browser. However, the Worker cannot share memory variable at all. The only way to interact with Worker and its parent is using MessageChannel with inter-promised message (IPC, inter-process communication).

  - https://developer.mozilla.org/en-US/docs/Web/API/Worker
  - https://developer.mozilla.org/en-US/docs/Web/API/MessageChannel

![Worker seems like network systems](images/concepts/worker-like-network.png)

It seems like network communication, isn't it? That's the reason why TGrid considers Worker as a remote system and supports **RFC** (Remote Function Call) in such worker environments.

  - Worker, it's a type of thread in physical level.
  - Worker, it's a type of process in logical level.
  - Worker, it's same with network system in conceptual level.




## 2. Definitions
![Class Diagram](images/diagrams/protocols.workers.png)

### 2.1. Worker
#### 2.1.1. WorkerServer
#### 2.1.2. WorkerConnector

### 2.2. SharedWorker
#### 2.2.1. SharedWorkerServer
#### 2.2.2. SharedWorkerAcceptor
#### 2.2.3. SharedWorkerConnector




## 3. Examples
### 3.1. Worker with compilation
#### [`examples/compile/index.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/compile/index.ts)
```typescript

import { WorkerServer } from "tgrid/protocols/workers";
import { Calculator } from "../utils/Calculator";

async function main(): Promise<void>
{
    let server: WorkerServer = new WorkerServer();
    await server.open(new Calculator());
}
main();
```

#### [`examples/compile/index.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/compile/index.ts)
```typescript

import { WorkerConnector } from "tgrid/protocols/workers";
import { Driver } from "tgrid/basic";

import { ICalculator } from "../utils/ICalculator";
import { Bundler } from "../utils/Bundler";
import * as fs from "fs";

const ORIGIN = __dirname + "/child.js";
const BUNDLE = __dirname + "/child.bundle.js";

async function main(): Promise<void>
{
    //----
    // COMPILIATION
    //----
    // BUNDLE child.js -> child.bundle.js
    await Bundler.bundle(ORIGIN, BUNDLE);

    // READ THE SOURCE CODE
    let content: string = fs.readFileSync(BUNDLE, "utf8");
    
    // OPEN WORKER WITH COMPILATION
    let connector: WorkerConnector = new WorkerConnector();
    await connector.compile(content);

    //----
    // CALL REMOTE FUNCTIONS
    //----
    // GET DRIVER
    let calc: Driver<ICalculator> = connector.getDriver<ICalculator>();

    // FUNCTIONS IN THE ROOT SCOPE
    console.log("1 + 6 =", await calc.plus(1, 6));
    console.log("7 * 2 =", await calc.multiplies(7, 2));

    // FUNCTIONS IN AN OBJECT (SCIENTIFIC)
    console.log("3 ^ 4 =", await calc.scientific.pow(3, 4));
    console.log("log (2, 32) =", await calc.scientific.log(2, 32));

    try
    {
        // TO CATCH EXCEPTION IS STILL POSSIBLE
        await calc.scientific.sqrt(-4);
    }
    catch (err)
    {
        console.log("SQRT (-4) -> Error:", err.message);
    }

    // FUNCTIONS IN AN OBJECT (STATISTICS)
    console.log("Mean (1, 2, 3, 4) =", await calc.statistics.mean(1, 2, 3, 4));
    console.log("Stdev. (1, 2, 3, 4) =", await calc.statistics.stdev(1, 2, 3, 4));

    //----
    // TERMINATE
    //----
    await connector.close();
}
main();
```

> ```bash
> 1 + 6 = 7
> 7 * 2 = 14
> 3 ^ 4 = 81
> log (2, 32) = 5
> SQRT (-4) -> Error: Negative value on sqaure.
> Mean (1, 2, 3, 4) = 2.5
> Stdev. (1, 2, 3, 4) = 1.118033988749895
> ```

### 3.2. Imitate Thread with Worker & Mutex
#### [`examples/thread/index.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/thread/index.ts)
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

#### [`examples/thread/child.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/thread/child.ts)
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

> ```bash
> 11111111111111111111
> 88888888888888888888
> 44444444444444444444
> 33333333333333333333
> ```

### 3.3. Chat Application with Shared Worker