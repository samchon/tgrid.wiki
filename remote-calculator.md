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