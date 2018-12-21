## 1. Outline
TGrid supports web socket protocol.





## 2. Definitions
### 2.1. WebServer
```typescript
namespace tgrid.protocols.web
{
    export class WebServer
    {
        public readonly state: WebServer.State;

        public constructor();
        public constructor(cert: string, key: string);

        public open(port: number, cb: AcceptorCallback): Promise<void>;
        public close(code?: number, reason?: string): Promise<void>;
    }
    type AcceptorCallback = (acceptor: WebAcceptor) => any;
}
```

### 2.2. WebAcceptor
```typescript
namespace tgrid.protocols.web
{
    export class WebAcceptor extends components.CommunicatorBase
    {
        public readonly state: WebAcceptor.State;
        public readonly path: string;
        public readonly protocol: string;
        public readonly extensions: string;

        public accept
            (
                protocol?: string, 
                allowOrigin?: string, 
                cookies?: WebAcceptor.ICoookie[]
            ): Promise<void>;
        public reject(status?: number, reason?: number): Promise<void>;
        
        public listen<Provider extends object>
            (provider?: Provider): Promise<void>;
        
        public close(): Promise<void>;
    }
}

namespace tgrid.components
{
    export class CommunicatorBase<Provider extends object>
    {
        join(): Promise<void>;
        getDriver<Controller extends object>(): Driver<Controller>;
    }
}
```

### 2.3. WebConnector
```typescript
namespace tgrid.protocols.web
{
    export class WebConnector<Provider extends object = {}>
        extends components.CommunicatorBase<Provider>
    {
        public readonly state: WebConnector.State;
        public readonly path: string;
        public readonly protocol: string;
        public readonly extensions: string;

        public constructor();
        public constructor(provider: Provider);

        public connect(url: string, protocols: string[]): Promise<void>;
        public wait(): Promise<void>;
        public close(): Promise<void>;
    }
}
```




## 3. Examples 
### 3.1. Calculator & Vector
### 3.2. Chat Console
#### [`examples/console-chat/internal`](https://github.com/samchon/tgrid-examples/tree/master/src/console-chat/internal)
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

#### [`examples/console-chat/server.ts`](https://github.com/samchon/tgrid-examples/tree/master/src/console-chat/server.ts)
```typescript
import { WebServer, WebAcceptor } from "tgrid/protocols/web";
import { Driver } from "tgrid/components";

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
    let server: WebServer = new WebServer();
    await server.open(10103, async (acceptor: WebAcceptor) =>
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

#### [`examples/console-chat/client.ts`](https://github.com/samchon/tgrid-examples/tree/master/src/console-chat/client.ts)
```typescript
import { WebConnector } from "tgrid/protocols/web";
import { Driver } from "tgrid/components";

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
    // CONNECT WITH LISTENER
    let connector: WebConnector = new WebConnector(new ChatPrinter());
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
