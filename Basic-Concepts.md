## 1. Concepts
### 1.1. Communicator
### 1.2. Listener
### 1.3. Driver





## 2. Call Function
### 2.1. Interface
To understand how to handle remote functions, I provide an example code that is an implementation of a *Remote Calculator*. It provides the simple (the four fundamental) arithmetic operations.

The interface `ICalculator` defines those operations provided from server to client. The class `Calculator` is the implementation used in the server.

  - `ICalculator` -> be [Drvier](#13-driver)
  - `Calculator` -> be [Listener](#12-listener)

#### [`internal/ICalculator.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/simple-calculator/internal/ICalculator.ts)
```typescript
export interface ICalculator
{
    plus(x: number, y: number): number;
    minus(x: number, y: number): number;
    multiplies(x: number, y: number): number;
    divides(x: number, y: number): number;
}
```

#### [`internal/Calculator.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/simple-calculator/internal/Calculator.ts)
```
Click upper link to read the implementation code.
```

### 2.2. Server
As I've mentioned in the interface section, server provides the four arithmetic operations to client(s). Clients may request those operations and server may replies solutions of them. Thus, the server configures the `Calculator` to be [Listener](#12-listener).

#### [`server.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/simple-calculator/server.ts)
```typescript
import { WebServer } from "tgrid/protocol/web";
import { Calculator } from "./internal/Calculator";

function main(): void
{
    let server = new WebServer();
    server.open(10101, async acceptor =>
    {
        await acceptor.accept();
        await acceptor.listen(new Calculator());
    });
}
main();
```

### 2.3. Client


#### [`client.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/simple-calculator/client.ts)
```typescript
import { WebConnector } from "tgrid/protocol/web";
import { ICalculator } from "./internal/ICalculator";

async function main(): Promise<void>
{
    //----
    // PREPARES
    //----
    // DO CONNECT
    let connector = new WebConnector();
    await connector.connect("ws://127.0.0.1:10101");

    // GET DRIVER
    let calc = connector.getDriver<ICalculator>();

    //----
    // CALL FUNCTIONS
    //----
    // CALL FUNCTIONS WITH AWAIT SYMBOL
    console.log("1 + 3 =", await calc.plus(1, 3));
    console.log("7 - 4 =", await calc.minus(7, 4));
    console.log("8 x 9 =", await calc.plus(8, 9));

    // TO CATCH EXCEPTION IS ALSO POSSIBLE
    try 
    {
        await calc.divides(4, 0);
    }
    catch (err)
    {
        console.log("4 / 0 =", err.message);
    }

    //----
    // TERMINATE
    //----
    await connector.close();
}
main();
```




## 3. Hierarchical Call
Until now, we've only handled singular objects which do not have any hierarchical structure. Functions have always defined in the top level. However, imagine a situation; you're preparing a remote system who has enormous features. Because of too many features, you should consider the hierarchical structure.

In that case, how should you do that? Answer of **TGrid** is simple and clear. *Just Do It*. Define the interface to have the hierarchical structure like below. That's all.

### 3.1. Interface
To demonstrate the hierarchical call, we'll evolve the previous *Remote Calculator*. In addition to the ordinary (four arithmetic) operations, we'll add `scientific` and `statistics` operations. Of course, those operations would be placed in hirercical scopes. 

Look at the interface `ICalculator` and find what has been changed.

#### [`internal/ICalculator.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/composite-calculator/internal/ICalculator.ts)
```typescript
export interface ICalculator
{
    simple: ISimple;
    scientific: IScientific;
    statistics: IStatistics;
}

export interface ISimple
{
    plus(x: number, y: number): number;
    minus(x: number, y: number): number;
    multiplies(x: number, y: number): number;
    divides(x: number, y: number): number;
}
export interface IScientific
{
    pow(x: number, y: number): number;
    sqrt(x: number): number;
    log(x: number, y: number): number;
}
export interface IStatistics
{
    mean(...elems: number[]): number;
    stdev(...elems: number[]): number;
}
```

#### [`internal/Calculator.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/composite-calculator/internal/Calculator.ts)
```
Click upper link to read the implementation code.
```

### 3.2. Server
Nothing to be changed in the server implementation. Just keep configuring the `Calculator` to be [Listener](#12-listener).

#### [`server.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/composite-calculator/server.ts)
```typescript
import { WebServer } from "tgrid/protocol/web";
import { Calculator } from "./internal/Calculator";

function main(): void
{
    let server = new WebServer();
    server.open(10102, async acceptor =>
    {
        await acceptor.accept();
        await acceptor.listen(new Calculator());
    });
}
main();
```

### 3.3. Client
#### [`client.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/composite-calculator/server.ts)
```typescript
import { WebConnector } from "tgrid/protocol/web";
import { ICalculator } from "./internal/ICalculator";

async function main(): Promise<void>
{
    //----
    // PREPARES
    //----
    // DO CONNECT
    let connector = new WebConnector();
    await connector.connect("ws://127.0.0.1:10102");

    // GET DRIVER
    let calc = connector.getDriver<ICalculator>();
    
    //----
    // CALL FUNCTIONS
    //----
    // NORMAL
    console.log("1 + 6 =", await calc.simple.plus(1, 6));
    console.log("7 * 2 =", await calc.simple.multiplies(7, 2));

    // SCIENTIFIC
    console.log("3 ^ 4 =", await calc.scientific.pow(3, 4));
    console.log("log (2, 32) =", await calc.scientific.log(2, 32));
    console.log("SQRT (64) =", await calc.scientific.sqrt(64));

    // STATISTICS
    console.log
    (
        "Mean (1, 2, 3, 4, 5) =",
        await calc.statistics.mean(1, 2, 3, 4, 5)
    );
    console.log
    (
        "Stdev. (1, 2, 3, 4, 5) =", 
        await calc.statistics.stdev(1, 2, 3, 4, 5)
    );

    //----
    // TERMINATE
    //----
    await connector.close();
}
main();
```