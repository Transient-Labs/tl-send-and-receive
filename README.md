# Send and Receive
Smart contracts where you send ERC-1155 tokens and in return receive something else.

## System Explanation
The system is meant to be quite simple. It takes in ERC-1155 tokens, confirms the token + quantity of that token is available to be redeemed for something else.

![Redeem a ERC1155TL Mint](./public/SendAndReceiveERC1155TL.png)
![Redeem a ERC721TL Mint](./public/SendAndReceiveERC721TL.png)
![Raffle for ERC1155TL Mint](./public/SendAndReceiveERC1155TLRaffle.png)
![Redeem an ERC721 token](./public/SendAndReceiveERC721.png)
![Redeem ETH or ERC-20](./public/SendAndReceiveCurrency.png)


### Attack Vectors
![Attack Vectors](./public/AttackVectors.png)

### Trust Assumptions
The contracts are built to minimize trust, however, there is some level of trust associated with each contract. The trust is meant to be minimized to lower risk and what the owner cannot change the goalposts once the rules of engagement are set.

Some notes...

`SendAndReceiveERC1155TL`: The owner must ensure that the contract stays approved to mint new ERC155TL tokens and that they do not call the emergency close function.

`SendAndReceiveERC721TL`: The owner must ensure that the contract stays approved to mint new ERC721TL tokens and that they do not call the emergency close function.

`SendAndReceiveERC721`: The owner must ensure they keep ownership and approval of the ERC-721 token and that they do not call the emergency close function.

`SendAndReceiveERC1155TLRaffle`: The users trust that the owner will not abandon the raffle if they don't like the results. If the owner does not reveal within 48 hours of entry end, the users can cancel the raffle at least and tokens are not locked.

`SendAndReceiveCurrency`: The users must trust that the owner will open the redemption if they are contributing currency to the contract.

## Test Coverage
```
╭---------------------------------------+-------------------+-------------------+-------------------+-----------------╮
| File                                  | % Lines           | % Statements      | % Branches        | % Funcs         |
+=====================================================================================================================+
| src/SendAndReceiveCurrency.sol        | 100.00% (60/60)   | 100.00% (75/75)   | 100.00% (19/19)   | 100.00% (9/9)   |
|---------------------------------------+-------------------+-------------------+-------------------+-----------------|
| src/SendAndReceiveERC1155TL.sol       | 100.00% (69/69)   | 100.00% (79/79)   | 100.00% (17/17)   | 100.00% (10/10) |
|---------------------------------------+-------------------+-------------------+-------------------+-----------------|
| src/SendAndReceiveERC1155TLRaffle.sol | 100.00% (117/117) | 100.00% (141/141) | 100.00% (28/28)   | 100.00% (13/13) |
|---------------------------------------+-------------------+-------------------+-------------------+-----------------|
| src/SendAndReceiveERC721.sol          | 100.00% (64/64)   | 100.00% (70/70)   | 100.00% (16/16)   | 100.00% (10/10) |
|---------------------------------------+-------------------+-------------------+-------------------+-----------------|
| src/SendAndReceiveERC721TL.sol        | 100.00% (70/70)   | 100.00% (80/80)   | 100.00% (17/17)   | 100.00% (10/10) |
|---------------------------------------+-------------------+-------------------+-------------------+-----------------|
| src/lib/AffinePermutation.sol         | 100.00% (19/19)   | 100.00% (29/29)   | 100.00% (4/4)     | 100.00% (4/4)   |
|---------------------------------------+-------------------+-------------------+-------------------+-----------------|
| src/lib/SendAndReceiveBase.sol        | 100.00% (31/31)   | 100.00% (35/35)   | 100.00% (8/8)     | 100.00% (6/6)   |
|---------------------------------------+-------------------+-------------------+-------------------+-----------------|
| Total                                 | 100.00% (430/430) | 100.00% (509/509) | 100.00% (109/109) | 100.00% (62/62) |
╰---------------------------------------+-------------------+-------------------+-------------------+-----------------╯
```

## Getting Started
1. Install [Foundry](https://book.getfoundry.sh/getting-started/installation)
2. Install [uv](https://docs.astral.sh/uv/getting-started/installation/)
3. Ensure you have python 3.13.1 installed on your machine, either using pyenv, uv, or something else.
4. Run `forge soldeer install`
5. Run `uv sync`
6. You are now ready to go!

## Running Tests
- Run `forge test` for the regular test suite
- Run `forge coverage` for coverage tests
- Run `forge test --gas-report` for a gas report

## Deploying
1. Run `source .env`
2. Run `forge script script/Deploy.s.sol:Deploy --rpc-url mainnet --sender $SENDER --ledger --broadcast`
3. Manually verify contract on etherscan through vyper json

## Adding to TLUniversalDeployer
Each registration appends a version to `0x7c24805454F7972d36BEE9D139BD93423AA29f3f`. The newest entry becomes the default for new deployments. Existing clones are unchanged.

### Safe mainnets

Import the matching JSON into Safe Transaction Builder. Check the network and Safe before signing. Each file contains five zero-value calls to `addDeployableContract`, one per implementation in `deployments.json` for `2.2.0`. Submit each batch only once. The factory accepts duplicates, so check existing registrations and queued transactions before proposing a batch.

| Network | Owner Safe | Batch |
| --- | --- | --- |
| Ethereum (1) | `0xe6C2ade50207b6c6517C3f6F1d5b83B2453252D4` | [Ethereum](safe/2.2.0/ethereum.json) |
| Base (8453) | `0x9036870aA2610fde9CE753351919e5b3c70adb2e` | [Base](safe/2.2.0/base.json) |
| Arbitrum (42161) | `0xcBc1763480c49Efa1B21fbdd0e06a5db7Dce254d` | [Arbitrum](safe/2.2.0/arbitrum.json) |

### EOA networks

Use Bash, Foundry, and jq. Set `SENDER` to the owner address and configure the selected RPC URLs in `.env`. Run a simulation first.

```bash
./script/register.sh testnets
./script/register.sh mainnets
```

`testnets` covers `sepolia`, `arbitrum_sepolia`, `base_sepolia`, `shape_sepolia`, and `robinhood_testnet`. `mainnets` covers only `shape` and `robinhood`. A single alias also works.

After reviewing the output, append `--broadcast` to sign each missing registration with the Trezor. For example, `./script/register.sh shape --broadcast` sends up to five transactions. The script checks chain IDs, deployer ownership, implementation bytecode, and existing versions. It skips matching entries and stops on conflicts or newer versions. If interrupted, check for pending transactions before rerunning.

## Generating Initialization Calldata for Deploying with CREATE2
`SendAndReceiveERC1155TL`:
```
cast calldata "initialize(address, (bool,address,uint256,address,uint64,uint64,uint64,uint64), (address,uint256,uint256)[])" <OWNER ADDRESS> "(false, <OUPUT CONTRACT ADDRESS>, <OUTPUT TOKEN ID>, <TOKEN SINK ADDRESS>, <OPEN AT>, <DURATION>, <MAX REDEMPTIONS>, 0)" "[(<INPUT TOKEN ADDRESS>, <INPUT TOKEN ID>, <INPUT AMOUNT>)]" 
```
Don't forget to approve the deployed contract as a mint contract on the ERC1155TL contract.

`SendAndReceiveERC721TL`:
```
cast calldata "initialize(address, (bool,address,address,uint64,uint64,uint64,uint64,uint64,string), (address,uint256,uint256)[])" <OWNER ADDRESS> "(false, <OUPUT CONTRACT ADDRESS>, <TOKEN SINK ADDRESS>, <OPEN AT>, <DURATION>, <MAX REDEMPTIONS>, 0, 0, <BASE URI>)" "[(<INPUT TOKEN ADDRESS>, <INPUT TOKEN ID>, <INPUT AMOUNT>)]" 
```
Don't forget to approve the deployed contract as a mint contract on the ERC721TL contract.

`SendAndReceiveERC1155TLRaffle`:
```
cast calldata "initialize(address, (bool,address,uint256,address,uint256,uint64,address,uint64,uint64,uint64,uint64), bytes32)" <OWNER ADDRESS> "(false, <OUPUT CONTRACT ADDRESS>, <OUTPUT TOKEN ID>, <INPUT CONTRACT ADDRESS>, <INPUT TOKEN ID>, <INPUT TOKEN AMOUNT>, <TOKEN SINK ADDRESS>, <OPEN AT>, <DURATION>, <NUM WINNERS>, 0)" <RANDOMNESS SEED HASH>
```
Hash the randomness seed with `cast keccak $(cast abi-encode "f(bytes32, string)" <BYTES32 SEED> "<SALT>")`
Don't forget to approve the deployed contract as a mint contract on the ERC1155TL contract.

`SendAndReceiveERC721`:
```
cast calldata "initialize(address, (bool,address,uint256,address,bool,address,uint64,uint64), (address,uint256,uint256)[])" <OWNER ADDRESS> "(false, <OUPUT CONTRACT ADDRESS>, <OUTPUT TOKEN ID>, <TOKEN SINK ADDRESS>, false, <721 TOKEN OWNER>, <OPEN AT>, <DURATION>)" "[(<INPUT TOKEN ADDRESS>, <INPUT TOKEN ID>, <INPUT AMOUNT>)]" 
```

`SendAndReceiveCurrency`:
```
cast calldata "initialize(address, (bool,bool,address,uint256,uint64,address,uint256,uint64,uint64,uint64,uint64))" <OWNER ADDRESS> "(false, false, <INPUT CONTRACT ADDRESS>, <INPUT TOKEN ID>, <INPUT TOKEN AMOUNT>, <CURRENCY ADDRESS>, 0, <MAX_REDEMPTIONS>, 0, 0, <DURATION>)"
```

## Disclaimer
This codebase is provided on an "as is" and "as available" basis.

We do not give any warranties and will not be liable for any loss incurred through any use of this codebase.

## License
Copyright (c) 2026 - Transient Labs, Inc.

Licensed under the MIT License. See the `LICENSE` file for more details.
