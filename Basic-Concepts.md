## 1. Concepts
![Sequence Diagram](images/concepts/sequence.png)

### 1.1. Communicator
Communicator for remote systems.

The `Communicator` is an object taking full charge of network communications and being a bridge between `Controller` and `Provider`. Sequence of the remote function calls are such below:

Step | System A | System B
----:|----------|----------
1    | User calls a function in a `Controller` | 
2    | `Communicator` informs it to **System B**.
3    | | `Communicator` gets the message.
4    | | `Communicator` calls a function in the `Provider`.
5    | | `Communicator` delivers the retured value to **System A**.
6    | `Communicator` gets the returned value.
7    | `Controller` returns the delivered value.

### 1.2. Provider
Provider for remote system.

`Provider` is an object *providing functions* to remote system. Functions in the `Provider` object are provided to the remote system through the `Communicators`. The otherside can call those functions by using the `Controller`.

```typescript
class Calculator // Can be a "Provider"
{
    plus(x: number, y: number): number;
    minus(x: number, y: number): number;
    multiplies(x: number, y: number): number;
    divides(x: number, y: number): number;
}
```

### 1.3. Controller
Controller for remote system.

The `Controller` is a controller who can call remote functions, provided from the remote system. To call a function in a `Controller`, it means to call a matched function in the remote system's `Provider` object.

```typescript
interface ICalculator // Can be a "Controller"
{
    plus(x: number, y: number): Promise<number>;
    minus(x: number, y: number): Promise<number>;
    multiplies(x: number, y: number): Promise<number>;
    divides(x: number, y: number): Promise<number>;
}
```




## 2. Call Function
To understand how to handle remote functions, I provide an example code that is an implementation of a *Remote Calculator*. Server provides the simple (the four fundamental) arithmetic operations and clients use those operations.

  - Server: Provide operations.
  - Client: Use those operations.

### 2.1. Interface
The interface `ICalculator` defines which operations are provided from server to client. Someone who smart already noticed what the `ICallculator` is for. Yes, it would be [Controller](#13-controller) in client system. The class `Calculator` is implementation of those operations and it would be the [Provider](#12-provider) in server system.

  - `ICalculator` -> be [Controller](#13-controller)
  - `Calculator` -> be [Provider](#12-provider)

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
As I've mentioned in the interface section, server provides the four arithmetic operations to client(s). Clients may request those operations and server may replies solutions of them. Thus, the server configures the `Calculator` to be [Provider](#12-provider).

#### [`server.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/simple-calculator/server.ts)
```typescript
import { WebServer, WebAcceptor } from "tgrid/protocol/web";
import { Calculator } from "./internal/Calculator";

async function main(): Promise<void>
{
    let server: WebServer = new WebServer();
    await server.open(10101, async (acceptor: WebAcceptor) =>
    {
        await acceptor.accept();
        await acceptor.listen(new Calculator());
    });
}
main();
```

### 2.3. Client
To call functions in the server, client should get [Controller](#13-controller) instance. Following the below implementation code, you can see the program initialize a [Controller](#13-controller) instance by using that method; `connector.getController<ICalculator>()`. After that, the program calls functions in the server with the [Controller](#13-controller) instance and `await` statement. 

#### [`client.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/simple-calculator/client.ts)
```typescript
import { WebConnector } from "tgrid/protocol/web";
import { Promisify } from "tgrid/base";
import { ICalculator } from "./internal/ICalculator";

async function main(): Promise<void>
{
    //----
    // PREPARES
    //----
    // DO CONNECT
    let connector: WebConnector = new WebConnector();
    await connector.connect("ws://127.0.0.1:10101");
    await connector.wait();

    // GET CONTROLLER
    let calc: Promisify<ICalculator> = connector.getController<ICalculator>();

    //----
    // CALL FUNCTIONS
    //----
    // CALL FUNCTIONS WITH AWAIT SYMBOL
    console.log("1 + 3 =", await calc.plus(1, 3));
    console.log("7 - 4 =", await calc.minus(7, 4));
    console.log("8 x 9 =", await calc.multiplies(8, 9));

    // TO CATCH EXCEPTION IS ALSO POSSIBLE
    try 
    {
        await calc.divides(4, 0);
    }
    catch (err)
    {
        console.log("4 / 0 -> Error:", err.message);
    }

    //----
    // TERMINATE
    //----
    await connector.close();
}
main();
```

> ```console
> 1 + 3 = 4
> 7 - 4 = 3
> 8 x 9 = 72
> 4 / 0 -> Error: Divided by zero.
> ```




## 3. Hierarchical Call
Until now, we've only handled singular objects which do not have any hierarchical structure. Functions have always defined in the top level. However, imagine a situation; you're preparing a remote system who has enormous features. Because of too many features, you should consider the hierarchical structure.

In that case, how should you do that? Answer of **TGrid** is simple and clear. *Just Do It*. Define the interface to have the hierarchical structure like below. That's all.

### 3.1. Interface
To demonstrate the hierarchical call, we'll evolve the previous *Remote Calculator*. In addition to the ordinary (four arithmetic) operations, we'll add `scientific` and `statistics` operations. Of course, those operations would be placed in hirercical scopes. 

Look at the interface `ICalculator` and find what has been changed.

#### [`internal/ICalculator.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/hierarchical-calculator/internal/ICalculator.ts)
```typescript
export interface ICalculator
{
    // FUNCTIONS IN THE ROOT SCOPE
    plus(x: number, y: number): number;
    minus(x: number, y: number): number;
    multiplies(x: number, y: number): number;
    divides(x: number, y: number): number;

    // OBJECTS CONTAINING FUNCTIONS
    scientific: IScientific;
    statistics: IStatistics;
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

#### [`internal/Calculator.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/hierarchical-calculator/internal/Calculator.ts)
```
Click upper link to read the implementation code.
```

### 3.2. Server
Nothing to be changed in the server implementation. Just keep configuring the `Calculator` to be [Provider](#12-provider).

#### [`server.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/hierarchical-calculator/server.ts)
```typescript
import { WebServer, WebAcceptor } from "tgrid/protocol/web";
import { Calculator } from "./internal/Calculator";

async function main(): Promise<void>
{
    let server: WebServer = new WebServer();
    await server.open(10102, async (acceptor: WebAcceptor) =>
    {
        await acceptor.accept();
        await acceptor.listen(new Calculator());
    });
}
main();
```

### 3.3. Client
Any special description is required? Just enjoy the code `\o/`.

#### [`client.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/hierarchical-calculator/server.ts)
```typescript
import { WebConnector } from "tgrid/protocol/web";
import { Promisify } from "tgrid/base";
import { ICalculator } from "./internal/ICalculator";

async function main(): Promise<void>
{
    //----
    // PREPARES
    //----
    // DO CONNECT
    let connector: WebConnector = new WebConnector();
    await connector.connect("ws://127.0.0.1:10102");
    await connector.wait();

    // GET DRIVER
    let calc: Promisify<ICalculator> = connector.getController<ICalculator>();
    
    //----
    // CALL FUNCTIONS
    //----
    // FUNCTIONS IN THE ROOT SCOPE
    console.log("1 + 6 =", await calc.plus(1, 6));
    console.log("7 * 2 =", await calc.multiplies(7, 2));

    // FUNCTIONS IN AN OBJECT (SCIENTIFIC)
    console.log("3 ^ 4 =",       await calc.scientific.pow(3, 4));
    console.log("log (2, 32) =", await calc.scientific.log(2, 32));
    console.log("SQRT (64) =",   await calc.scientific.sqrt(64));

    // FUNCTIONS IN AN OBJECT (STATISTICS)
    console.log("Mean (1, 2, 3, 4) =",   await calc.statistics.mean(1, 2, 3, 4));
    console.log("Stdev. (1, 2, 3, 4) =", await calc.statistics.stdev(1, 2, 3, 4));

    // TO CATCH EXCEPTION IS STILL POSSIBLE
    try
    {
        await calc.scientific.sqrt(-4);
    }
    catch (err)
    {
        console.log("SQRT (-4) -> Error:", err.message);
    }

    //----
    // TERMINATE
    //----
    await connector.close();
}
main();
```

> ```console
> 1 + 6 = 7
> 7 * 2 = 14
> 3 ^ 4 = 81
> log (2, 32) = 5
> SQRT (-4) -> Error: Negative value on sqaure.
> Mean (1, 2, 3, 4) = 2.5
> Stdev. (1, 2, 3, 4) = 1.118033988749895
> ```




## 4. Promisify
Do you remember? None of function in the `ICalculator` returns the `Promise` typed value. However, the program writes the `await` statement; why? The reason is on the return type of `WebConnector.getController()`. Let's see the definition.

```typescript
declare class WebConnector
{
    public getController<T extends object>(): Promisify<T>;
}

declare type Promisify<T extends object=
{
    [P in keyof T]: T[P] extends (...args: any[]) =any
        ? PromisifyFunc<T[P]>
        : T[P] extends object
            ? Promisify<T[P]>
              : never;
};
declare type PromisifyFunc<T extends (...args: any[]) =any=
    T extends (...args: infer Params) =infer Ret
        ? Ret extends Promise<any>
            ? (...args: Params) =Ret
            : (...args: Params) =Promise<Ret>
        : never;
```

As you see, return type of `WebConnector.getController()` is not `T`, but `Promisify<T>`. The `Promisify` type converts all functions to return `Promise<T>` typed value. By the `Promisify` type, `ICalculator` is converted like such below and it's reason why the program uses `await` symbol.

```typescript
type ICalculator = 
{
    plus(x: number, y: number): number;
    minus(x: number, y: number): number;
    multiplies(x: number, y: number): number;
    divides(x: number, y: number): number;

    scientific:
    {
        pow(x: number, y: number): number;
        sqrt(x: number): number;
        log(x: number, y: number): number;
    };
    statistics:
    {
        mean(...elems: number[]): number;
        stdev(...elems: number[]): number;
    };
};

type Promisify<ICalculator> =
{
    // FUNCTIONS TO RETURN PROMISE TYPE
    plus(x: number, y: number): Promise<number>;
    minus(x: number, y: number): Promise<number>;
    multiplies(x: number, y: number): Promise<number>;
    divides(x: number, y: number): Promise<number>;

    // OBJECT TYPES ARE CONVERTED TO `Promisify<Object>`
    scientific:
    {
        pow(x: number, y: number): Promise<number>;
        sqrt(x: number): Promise<number>;
        log(x: number, y: number): Promise<number>;
    };
    statistics:
    {
        mean(...elems: number[]): Promise<number>;
        stdev(...elems: number[]): Promise<number>;
    };
};
```