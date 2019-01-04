## 1. Outline
**TGrid** supports Web Socket Protocol.

Web Socket Protocol is the only one which is supported in the standard Web Browser as a real-time network communication protocol. How can **TGrid** not support such unique protocol?




## 2. Components
![Class Diagram](images/diagrams/protocols.web.png)

### 2.1. [`WebServer`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webserver.html)
### 2.2. [`WebAcceptor`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webacceptor.html)
### 2.3. [`WebConnector`](http://samchon.github.io/tgrid/api/classes/tgrid_protocols_web.webconnector.html)




## 3. Examples 
### 3.1. Calculator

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
        let service = new ChatService(driver);

        // HANDSHAKE
        await acceptor.accept();
        await acceptor.listen(service);
        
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
