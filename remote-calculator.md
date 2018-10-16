## Source Codes
### Controllers
#### `calc/ICalculator.ts`
```typescript
export interface ICalculator
{
    plus(x: number, y: number): number;
    minus(x: number, y: number): number;
    multiplies(x: number, y: number): number;
    divides(x: number, y: number): number;
}
```

#### `calc/Calculator.ts`
```typescript
import { ICalculator } from "./ICalculator";

export class Calculator implements ICalculator
{
	public plus(x: number, y: number): number
	{
		return x + y;
	}
	public minus(x: number, y: number): number
	{
		return x - y;
	}
	public multiplies(x: number, y: number): number
	{
		return x * y;
	}
	public divides(x: number, y: number): number
	{
		if (y === 0)
			throw new Error("Divided by zero.");
		return x / y;
	}
}
```

### Network Communication
#### `server.ts`
```typescript
import { WebServer } from "tgrid/protocol/web";
import { Calculator } from "./calc/Calculator";

function main(): void
{
	let server = new WebServer();
	server.open(10101, acceptor =>
	{
		acceptor.accept();
		acceptor.listen(new Calculator());
	});
}
main();
```

#### `client.ts`
```typescript
import { WebConnector } from "tgrid/protocol/web";
import { ICalculator } from "./calc/ICalculator";

async function main(): Promise<void>
{
	let connector = new WebConnector();
	await connector.connect("ws://127.0.0.1:10101");

	let calc = connector.getDriver<ICalculator>();
	console.log("1 + 3 =", await calc.plus(1, 3));
	console.log("7 - 4 =", await calc.minus(7, 4));
	console.log("8 x 9 =", await calc.plus(8, 9));

	try
	{
		await calc.divides(4, 0);
	}
	catch (err)
	{
		console.log("4 / 0 =", err.message);
	}
}
main();
```




## Intensive Course - Composite Calculator
### Controllers
#### `internal/ICalculator.ts`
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

#### `internal/Calculator.ts`
```typescript
import { 
	ICalculator, 
	INormal, IScientific, IStatistics
} from "./ICalculator";

export class Calculator implements ICalculator
{
	public normal = new Normal();
	public scientific = new Scientific();
	public statistics = new Statistics();
}

class Normal implements INormal
{
	public plus(x: number, y: number): number
	{
		return x + y;
	}
	public minus(x: number, y: number): number
	{
		return x - y;
	}
	public multiplies(x: number, y: number): number
	{
		return x * y;
	}
	public divides(x: number, y: number): number
	{
		return x / y;
	}
}

class Scientific implements IScientific
{
	public pow(x: number, y: number): number
	{
		return Math.pow(x, y);
	}
	public log(x: number, y: number): number
	{
		return Math.log(y) / Math.log(x);
	}
	public sqrt(x: number): number
	{
		return Math.sqrt(x);
	}
}

class Statistics implements IStatistics
{
	public mean(...elems: number[]): number
	{
		let ret: number = 0;
		for (let val of elems)
			ret += val;
		return ret / elems.length;
	}

	public stdev(...elems: number[]): number
	{
		let mean: number = this.mean(...elems);
		let ret: number = 0;

		for (let val of elems)
			ret += Math.pow(val - mean, 2);

		return Math.sqrt(ret / elems.length);
	}
}
```

### Network Communication
#### `server.ts`
```typescript
import { WorkerServer } from "tgrid/protocol/worker";
import { Calculator } from "./internal/Calculator";

function main(): void
{
	new WorkerServer(new Calculator());
}
main();
```

#### `client.ts`
```typescript
import { WorkerConnector } from "tgrid/protocol/worker";
import { ICalculator } from "./internal/ICalculator";

async function main(): Promise<void>
{
	//----
	// PREPARES
	//----
	// DO CONNECT
	let connector = new WorkerConnector();
	connector.connect(__dirname + "/server.js");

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
	console.log(
		"Mean (1, 2, 3, 4, 5) =",
		await calc.statistics.mean(1, 2, 3, 4, 5)
	);
	console.log(
		"Stdev. (1, 2, 3, 4, 5) =", 
		await calc.statistics.stdev(1, 2, 3, 4, 5)
	);
}
main();
```