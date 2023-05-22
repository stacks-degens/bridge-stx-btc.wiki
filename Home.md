Here is documented the bridge, its use, flow and how everything interacts.


#### Scope
Bridge using Magic Bridge + AlexGo wrapper smart contracts to be used by both miners and stackers so that they can exchange according to their needs
- stackers want to swap BTC to STX to lock it for compound earnings. 
  - would use the front end to swap it
- miners want to swap STX to BTC 
  - would use directly the call from the coordinator mining code ( call the Smart Contract to swap STX to xBTC and then to BTC )

#### AlexGo Links 
- Creatign a trading pool - https://docs.alexgo.io/trading-lending-and-borrowing/trading-pool#pool-creation
- AlexGo swap mainnet working -  https://explorer.hiro.so/txid/SP2FGK1JPBZ25SXCV7Y3F9B5RTW9EB5R4VVQPB0SC.proper-lavender-crayfish?chain=mainnet
- AlexGo sandbox example parameterized for read-only call - https://app.alexlab.co/_sandbox?contract=swap-helper-v1-03&function=get-helper&args_token-x=SP3K8BC0PPEVCV7NZ6QSRWPQ2JE9E5B6N3PA0KBR9.token-wbtc&args_token-y=SP3K8BC0PPEVCV7NZ6QSRWPQ2JE9E5B6N3PA0KBR9.token-wstx&args_dx=1000 

#### Magic Links
- Docs https://magicstx.gitbook.io/magic-protocol/overview/magic-protocol

#### Flow bridge for stackers and miners. 
![flow-bridge](https://github.com/stacks-degens/bridge-stx-btc/assets/93231870/be5727f6-c292-48bb-a029-6df1d30d2498)

#### To be developed

- Bridge that would provide access to users to swap STX with BTC and the other way around 
  - swapping xBTC <-> BTC through Magic Protocol
  - swapping STX <-> xBTC through AlexGo pools
- will facilitate the STX->BTC exchange using the 2 steps mentioned above, doing it as atomic as possible
- will facilitate the BTC->STX exchange trying to be atomic as possible as well
- Front end for users


#### Milestones
- local AlexGo STX <-> xBTC pool with liquidity (mimicking the mainnet one)
  - fetch real price based on the STX/xBTC ratio
- have a fund in mocknet
  - 25k in STX 
  - 25k in BTC ( through mining bitcoin blocks )
- local magic bridge contract 
  - swap BTC <-> xBTC

### Notion development link
https://www.notion.so/stacksdegens/Bridge-swap-dc7b755790ab4646ab38483b62ede2c1?pvs=4

