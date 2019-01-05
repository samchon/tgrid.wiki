## 1. Outline
**TGrid** supports Web Socket Protocol.

Web Socket Protocol is the only one which is supported in the standard Web Browser, as a real-time network communication protocol. How can **TGrid** not support such unique protocol?




## 2. Components
![Class Diagram](images/diagrams/protocols.web.png)

### 2.1. [`WebServer`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webserver.html)
Web Socket Server
  - available only in *NodeJS*

The `WebServer` is a class who can open an websocket server. Clients connecting to the `WebServer` would communicate with this server through [WebAcceptor](#22-webacceptor) objects using RFC (Remote Function Call).

To open websocket server, call the [WebServer.open()](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webserver.html#open) method with a callback function which would be called whenever a client has been connected.

### 2.2. [`WebAcceptor`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webacceptor.html)
Web Socket Acceptor
  - available only in *NodeJS*

The `WebAcceptor` is a communicator class interacting with the remote (web socket) client using RFC (Remote Function Call). The `WebAcceptor` objects are always created by the [WebServer](#21-webserver) class whenever a remote client connects to its server.

To accept connection and start interaction with the remote client, call the [WebAcceptor.accept()](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webacceptor.html#accept) method with special [Provider](Basic-Concepts#12-provider). Also, don't forget to closing the connection after your busines has been completed.

### 2.3. [`WebConnector`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webconnector.html)
Web Socket Connector.

The `WebConnector` is a communicator class who can connect to websocket server and interact with it using RFC (Remote Function Call).

You can connect to the websocket server using [WebConnector.connect()](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webconnector.html#connect) method. The interaction would be started if the server is opened by [WebServer.open()](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webserver.html#open) and the server accepts your connection by [WebAcceptor.accept()](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webacceptor.html#accept).

Note that, after you business has been completed, please close the connection using [WebConnector.close()](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webacceptor.html#close) or let the server to close itself. If you don't close the connection in time, it may waste vulnerable resources of the server.




## 3. Examples 
### 3.1. Calculator
#### [`examples/composite-calculator/server.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/composite-calculator/server.ts)
```typescript
import { WebServer, WebAcceptor } from "tgrid/protocols/web";
import { Calculator } from "../utils/Calculator";

async function main(): Promise<void>
{
    let server: WebServer = new WebServer();
    await server.open(10102, async (acceptor: WebAcceptor) =>
    {
        await acceptor.accept(new Calculator());
    });
}
main();
```

#### [`examples/composite-calculator/client.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/composite-calculator/client.ts)
```typescript
import { WebConnector } from "tgrid/protocols/web";
import { Driver } from "tgrid/basic";
import { ICalculator } from "../utils/ICalculator";

async function main(): Promise<void>
{
    //----
    // PREPARES
    //----
    // DO CONNECT
    let connector: WebConnector = new WebConnector();
    await connector.connect("ws://127.0.0.1:10102");

    // GET DRIVER
    let calc: Driver<ICalculator> = connector.getDriver<ICalculator>();
    
    //----
    // CALL FUNCTIONS
    //----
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

### 3.2. Chat Console
#### [`examples/console-chat/internal`](https://github.com/samchon/tgrid.examples/tree/master/src/console-chat/internal)
```typescript
// IChatPrinter.ts
export interface IChatPrinter
{
    talk(name: string, content: string): void;
}

// IChatService.ts
export interface IChatService
{
    setName(val: string): boolean;
    talk(str: string): void;
}
```

#### [`examples/console-chat/server.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/console-chat/server.ts)
```typescript
import { WebServer, WebAcceptor } from "tgrid/protocols/web";
import { Driver } from "tgrid/basic";

import { HashMap } from "tstl/container/HashMap";
import { IChatPrinter } from "./internal/IChatPrinter";
import { IChatService } from "./internal/IChatService";

class ChatService implements IChatService
{
    private static participants_: HashMap<string, Driver<IChatPrinter>> = new HashMap();

    private driver_: Driver<IChatPrinter>;
    private name_: string;

    public constructor(driver: Driver<IChatPrinter>)
    {
        this.driver_ = driver;
        this.name_ = null;
    }

    public destructor(): void
    {
        if (this.name_ !== null)
            ChatService.participants_.erase(this.name_);
    }

    public setName(str: string): boolean
    {
        if (ChatService.participants_.has(str))
            return false; // DUPLICATED NAME
        
        // SET NAME AND ENROLL IT TO DICTIONARY
        this.name_ = str;
        ChatService.participants_.emplace(str, this.driver_);

        // INFORMS TRUE TO CLIENT
        return true;
    }

    public talk(content: string): void
    {
        // INFORM TO EVERYBODY
        for (let it of ChatService.participants_)
        {
            let driver: Driver<IChatPrinter> = it.second;
            if (driver === this.driver_)
                continue; // SKIP HIMSELF

            // INFORM IT TO CLIENT
            driver.talk(this.name_, content);
        }
        console.log(this.name_ + ": " + content);
    }
}

async function main(): Promise<void>
{
    let server: WebServer<ChatService> = new WebServer();
    await server.open(10103, async (acceptor: WebAcceptor<ChatService>) =>
    {
        // PREPARE DRIVER
        let driver = acceptor.getDriver<IChatPrinter>();

        // HANDSHAKE
        let service = new ChatService(driver);
        await acceptor.accept(service);
        
        // DESTRUCTOR
        await acceptor.join();
        service.destructor();
    });
}
main();
```

#### [`examples/console-chat/client.ts`](https://github.com/samchon/tgrid.examples/tree/master/src/console-chat/client.ts)
```typescript
import { WebConnector } from "tgrid/protocols/web";
import { Driver } from "tgrid/basic";

import { Scanner } from "./internal/Scanner";
import { IChatService } from "./internal/IChatService";
import { IChatPrinter } from "./internal/IChatPrinter";

class ChatPrinter implements IChatPrinter
{
    public talk(name: string, content: string): void
    {
        console.log(`${name}: ${content}`);
    }
}

async function main(): Promise<void>
{
    //----
    // PREPARATIONS
    //----
    // PRINTER WOULD BE THE PROVIDER
    let printer: ChatPrinter = new ChatPrinter();

    // CONNECT WITH LISTENER
    let connector: WebConnector<ChatPrinter> = new WebConnector(printer);
    await connector.connect("ws://127.0.0.1:10103");

    // SPECIFY CONTROLLER
    let service: Driver<IChatService> = connector.getDriver<IChatService>();

    //----
    // DO CHAT
    //----
    // SET MY NAME
    let nickname: string;
    while (true)
    {
        nickname = await Scanner.read("Insert your nickname: ");
        if (await service.setName(nickname) === true)
            break;
    }

    // TALK UNTIL QUIT
    while (true)
    {
        let content: string = await Scanner.read(nickname + ": ");
        if (content == "")
            break;

        await service.talk(content);
    }

    // QUIT
    await connector.close();
}
main().catch(exp =>
{
    console.log(exp);
});
```

### 3.3. Chat Application
