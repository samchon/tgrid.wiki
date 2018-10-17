## 1. Concepts

## 2. Call Function
### 2.1. Interface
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




### 2.2. Server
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

	// CATCHING EXCEPTION IS ALSO POSSIBLE
	try 
	{
		await calc.divides(4, 0);
	}
	catch (err)
	{
		console.log("4 / 0 =", err.message);
	}

	//----
	// CLOSE CONNECTION
	//----
	await connector.close();
}
main();
```



## 3. Composite Call
### 3.1. Interface
#### [`internal/ICalculator.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/composite-calculator/internal/ICalculator.ts)
```typescript
export interface ICalculator
{
	normal: INormal;
	scientific: IScientific;
	statistics: IStatistics;
}

export interface INormal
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

### 3.2. Server
#### [`server.ts`](https://github.com/samchon/tgrid-examples/blob/master/src/composite-calculator/server.ts)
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
	// COMPUTATIONS
	//----
	// NORMAL
	console.log("1 + 6 =", await calc.normal.plus(1, 6));
	console.log("7 * 2 =", await calc.normal.multiplies(7, 2));
	console.log("3 ^ 4 =", await calc.scientific.pow(3, 4));

	// SCIENTIFIC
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