## 1. Outline
TGrid considers workers as network systems.

*Worker* is designed to support thread in browser. However, the *Worker* cannot share memory variable at all. The only way to interact with *Worker* and its parent is using *MessagePort* with inter-promised message (IPC, inter-process communication).

  - https://developer.mozilla.org/en-US/docs/Web/API/Worker
  - https://developer.mozilla.org/en-US/docs/Web/API/SharedWorker
  - https://developer.mozilla.org/en-US/docs/Web/API/MessagePort

![Worker seems like network system](images/concepts/worker-like-network.png)

  - *Worker*, it's a type of thread in physical level.
  - *Worker*, it's a type of process in logical level.
  - *Worker*, it's same with network system in conceptual level.

It seems like network communication, isn't it? That's the reason why TGrid considers *Worker* as a remote system and supports **RFC** (Remote Function Call) in such worker environments.




## 2. Components
![Class Diagram](images/diagrams/protocols.workers.png)

### 2.1. Dedicated Worker
#### 2.1.1. [`WorkerServer`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_workers.workerserver.html)
*Worker* Server.

The `WorkerServer` is a class representing a *Worker* server in the *Worker* environment. Opposite, remote system of the `WorkerServer` would be [`WorkerConnector`](#212-workerconnector); parent and creator of the *Worker*.

Unlike other servers, `WorkerServer` can accept only a client because the worker is dependent on its parent instance (web page or parent worker). Thus, `WorkerServer` does not have any acceptor and communicates with client (its parent) by itself.

#### 2.1.2. [`WorkerConnector`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_workers.workerconnector.html)
*Worker* Connector.

The `WorkerConnector` is a class who can create an *Worker* instance and communicate with the *Worker* using RFC (Remote Function Call). You open a *Worker* using the `WorkerConnector`, then the *Worker* must open the server with [`WorkerServer`](#211-workerserver), too.

You can connect to the *Worker* not only with its JS file path, but also with compilation. Just put the JS source code into the `WorkerConnector.compile` method. It would compile your source code and connect to there.

> The source code to be compiled, it must be bundled. You can see the detailed example in below section; [3.2. Calculator with compilation](#31-calculator-with-compilation) .

```typescript
namespace tgrid.protocols.workers
{
    export class WorkerConnector
    {
        public compile(source: string, ...args: string[]): Promise<void>
        {
            let path = ...; // compile the source to somewhere
            await this.connect(path, ...args); // connect to there
        }
        public connect(jsFile: string, ...args: string[]): Promise<void>;
    }
}
```

Note that, if your business has been completed, you've to close the *Worker* using `WorkerConnector.close()` (or `WorkerServer.close()`). If you don't close that, vulnerable memory usage and communication channel would not be destroyed and it may cause the memory leak.

### 2.2. Shared Worker
#### 2.2.1. [`SharedWorkerServer`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_workers.sharedworkerserver.html)
*SharedWorker* Server.

The `SharedWorkerServer` is a class representing a *Worker* server in the *Worker* environment. Opposite, remote system of it would be [`SharedWorkerConnector`](#223-sharedworkerconnector); represents a client. Open the server with `open()` method with a callback function which would be called whenever a client has been connected.

```typescript
import { SharedWorkerServer } from "tgrid/protocols/workers";

class Controller { ... }

async function main(): Promise<void>
{
    let server = new SharedWorkerServer();
    await server.open(async acceptor =>
    {
        await acceptor.accept();
        await acceptor.listen(new Controller());
    });
}
main();
```

#### 2.2.2. [`SharedWorkerAcceptor`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_workers.sharedworkeracceptor.html)
*SharedWorker* acceptor for client.

The `SharedWorkerAcceptor` is a communicator class interacting with the remote client ([`SharedWorkerConnector`](#223-sharedworkerconnector)). The `SharedWorkerAcceptor` object is always created by the [`SharedWorkerServer`](#221-sharedworkerserver) class whenever a remote client connects to its server.

If you want to accept and start interaction with the remote client, call methods following such sequence:
  1. Call `accept()` method to accept the connection.
  2. Call `listen()` method to start communication.

#### 2.2.3. [`SharedWorkerConnector`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_workers.sharedworkerconnector.html)
*SharedWorker* Connector.

The `SharedWorkerConnector` is a class who can connect to an *SharedWorker* instance and communicate with it using RFC (Remote Function Call). You open a *SharedWorker* using the `SharedWorkerConnector`, then the *SharedWorker* must open the server with [`SharedWorkerServer`](#221-sharedworkerserver), too.

Note that, although you called the `connect()` method and the connection has been succeded, it means only server accepted (`SharedWorkerAcceptor.accept()`) your request. The acceptance does not mean that server is ready to start communication directly. The server would be ready when it calls the `SharedWorkerAcceptor.listen()` method. If you want to ensure the server to be ready, call the `wait()` method.

```typescript
import { SharedWorkerConnector } from "tgrid/protocols/workers";

interface IController { ... }

async function main(): Promise<void>
{
    // CONNECT & WAIT SERVER TO BE READY
    let connector = new SharedWorkerConnector();
    await connector.connect("some path..."); // accept only
    await connector.wait(); // until server calls listen()

    // YOUR BUSINESS
    let driver = connector.getDriver<IController>();
    {... do somethiing with the driver ...}

    // MUST BE CLOSED
    await connector.close(); // It prevents memory leak
}
```

After that, if your business has been completed, you've to close the *SharedWorker* using one of them below. If you don't close that, vulnerable memory usage and communication channel would not be destroyed and it may cause the memory leak:

  - `SharedWorkerConnector.close()`
  - `SharedWorkerAcceptor.close()`
  - `SharedWorkerServer.close()`




## 3. Examples
### 3.1. Imitate Thread
With TGrid and RFC (Remote Function Call), you can imitate thread although *Worker* in JS does not support the thread in logical level. If you are familiar with [TSTL](https://github.com/samchon/tstl), even critical sections could be imitated.

  - Thread: TGrid & RFC
  - Critical Section: +[TSTL](https://github.com/samchon/tstl)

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
        await w.join();
}
main();
```

#### [`examples/thread/child.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/thread/child.ts)
```typescript
import { WorkerServer } from "tgrid/protocol/worker";
import { Driver } from "tgrid/base";

import { Mutex, sleep_for } from "tstl/thread";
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
        {
            await driver.print(str);
            await sleep_for(randint(50, 100));
        }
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

### 3.2. Calculator with compilation
#### [`examples/compile/child.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/compiler/child.ts)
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

#### [`examples/compiler/index.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/compiler/index.ts)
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

### 3.3. Chat Application with Shared Worker