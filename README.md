# Intuition V2 Smart Contracts

The Intuition V2 smart contracts for the Intuition protocol, built using [Foundry](https://book.getfoundry.sh/).

## Installation

The contracts, ABIs, and creation bytecode are published to npm as
[`@0xintuition/contracts-v2`](https://www.npmjs.com/package/@0xintuition/contracts-v2):

```sh
npm install @0xintuition/contracts-v2
# or
bun add @0xintuition/contracts-v2
```

### Using the ABIs and bytecode (TypeScript / JavaScript)

The ABIs are exported `as const`, so they work out of the box with viem's type inference, and equally with ethers:

```ts
import { MultiVaultAbi, TrustBondingAbi } from "@0xintuition/contracts-v2/abis";
import { MultiVaultBytecode } from "@0xintuition/contracts-v2/bytecodes";
// or everything from the package root:
import { MultiVaultAbi, MultiVaultBytecode } from "@0xintuition/contracts-v2";

const vault = getContract({ address, abi: MultiVaultAbi, client });
```

`MultiVault` and `MultiVaultMigrationMode` link the external library `MultiVaultLib`, so their bytecode contains
`__$…$__` placeholders. To deploy them, first deploy `MultiVaultLib`, then substitute its address using the exported
link references:

```ts
import {
  MultiVaultBytecode,
  MultiVaultLibBytecode,
  MultiVaultLinkReferences,
} from "@0xintuition/contracts-v2/bytecodes";

const libAddress = await deploy({ bytecode: MultiVaultLibBytecode }); // deploy the library first
const placeholder = MultiVaultLinkReferences["src/libraries/MultiVaultLib.sol:MultiVaultLib"];
const linkedBytecode = MultiVaultBytecode.replaceAll(placeholder, libAddress.slice(2).toLowerCase());
```

Both ESM and CommonJS are supported, with full TypeScript declarations.

### Using the Solidity sources

The `.sol` sources are shipped under `src/`, and all Solidity dependencies (OpenZeppelin v5 and v4, solady, PRB Math,
account-abstraction) are installed automatically as npm dependencies, so you can import and inherit the contracts
directly:

```solidity
import { MultiVault } from "@0xintuition/contracts-v2/src/protocol/MultiVault.sol";
import { IMultiVault } from "@0xintuition/contracts-v2/src/interfaces/IMultiVault.sol";
```

The Solidity sources retain repository import aliases. Foundry consumers must remap those aliases as well as
dependencies (the `src/` alias below is scoped to this package so it does not replace your application's own sources):

```text
@0xintuition/contracts-v2/=node_modules/@0xintuition/contracts-v2/
node_modules/@0xintuition/contracts-v2/:src/=node_modules/@0xintuition/contracts-v2/src/
@openzeppelin/contracts/=node_modules/@openzeppelin/contracts/
@openzeppelin/contracts-upgradeable/=node_modules/@openzeppelin/contracts-upgradeable/
@openzeppelin-v4/contracts/=node_modules/@openzeppelin-v4/contracts/
@openzeppelin-v4/contracts-upgradeable/=node_modules/@openzeppelin-v4/contracts-upgradeable/
solady/=node_modules/solady/src/
@prb/math/=node_modules/@prb/math/
@account-abstraction/=node_modules/@account-abstraction/contracts/
```

Hardhat consumers need an equivalent import-alias configuration; these sources do not resolve unmodified with Hardhat's
default resolver. JavaScript ABI/bytecode imports do not require Solidity configuration.

The contracts are compiled with Solidity `0.8.29`, optimizer enabled at 10,000 runs, EVM version `cancun`.

## Alpha releases

See [the alpha release checklist](docs/npm-alpha-release.md) for the exact versions, verification commands, router
artifact ownership, and SDK handoff. `npm pack` and `npm publish` run the release checks before producing a tarball. The
exported `artifact-manifest.json` records compiler settings, source hashes, ABI/bytecode hashes, and library link
positions; it describes the build and is not a signature or deployment attestation.

## What's Inside

- [Forge](https://github.com/foundry-rs/foundry/blob/master/forge): compile, test, fuzz, format, and deploy smart
  contracts
- [Bun]: Foundry defaults to git submodules, but this template also uses Node.js packages for managing dependencies
- [Forge Std](https://github.com/foundry-rs/forge-std): collection of helpful contracts and utilities for testing
- [Prettier](https://github.com/prettier/prettier): code formatter for non-Solidity files
- [Solhint](https://github.com/protofire/solhint): linter for Solidity code

## Deploy Smart Contracts on Intuition Testnet

1. Execute script/base/BaseEmissionsControllerDeploy.s.sol
   - Update the `BASE_SEPOLIA_BASE_EMISSIONS_CONTROLLER` in .env
2. Execute script/intuition/MultiVaultMigrationModeDeploy.s.sol
   - Update the `INTUITION_SEPOLIA_MULTIVAULT_MIGRATION_MODE_IMPLEMENTATION` in .env
3. Execute script/intuition/IntuitionDeployAndSetup.s.sol
   - Update the `INTUITION_SEPOLIA_MULTI_VAULT_MIGRATION_MODE_PROXY` in .env
   - Update the `INTUITION_SEPOLIA_SATELLITE_EMISSIONS_CONTROLLER` in .env
4. Execute script/base/BaseEmissionsControllerSetup.s.sol

## Upgrade MultiVaultMigrationMode to MultiVault contract post-migration

1. Make sure to set `INTUITION_SEPOLIA_PROXY_ADMIN` in .env
2. Execute MultiVaultMigrationModeUpgrade.s.sol

## Testing

forge test --match-path 'tests/unit/CoreEmissionsController/\*.sol'

## Usage

This is a list of the most frequently needed commands.

### Build

Build the contracts:

```sh
$ forge build
```

### Clean

Delete the build artifacts and cache directories:

```sh
$ forge clean
```

### Compile

Compile the contracts:

```sh
$ forge build
```

### Coverage

Get a test coverage report:

```sh
$ forge coverage
```

### Deploy

Deploy to Anvil:

```sh
$ forge script script/Deploy.s.sol --broadcast --fork-url http://localhost:8545
```

For this script to work, you need to have a `MNEMONIC` environment variable set to a valid
[BIP39 mnemonic](https://iancoleman.io/bip39/).

For instructions on how to deploy to a testnet or mainnet, check out the
[Solidity Scripting](https://book.getfoundry.sh/tutorials/solidity-scripting.html) tutorial.

### Format

Format the contracts:

```sh
$ forge fmt
```

### Gas Usage

Get a gas report:

```sh
$ forge test --gas-report
```

### Lint

Lint the contracts:

```sh
$ bun run lint
```

### Test

Run the tests:

```sh
$ forge test
```

### Test Coverage

Generate test coverage and output result to the terminal:

```sh
$ bun run test:coverage
```

### Test Coverage Report

Generate test coverage with lcov report (you'll have to open the `./coverage/index.html` file in your browser, to do so
simply copy paste the path):

```sh
$ bun run test:coverage:report
```

> [!NOTE]
>
> This command requires you to have [`lcov`](https://github.com/linux-test-project/lcov) installed on your machine. On
> macOS, you can install it with Homebrew: `brew install lcov`.

## Claude Slash Commands (Shared)

This repo includes team-shared Claude slash commands in `.claude/commands`.

Use `/help` in Claude Code to see them, then run:

- `/audit-solidity [codebase-path] [spec-document-optional]`
- `/audit-context [codebase-path] [--focus <module>]`
- `/audit-entry-points [directory-path]`
- `/audit-static-analysis [codebase-path]`
- `/audit-spec-compliance <spec-document> [codebase-path]`
- `/audit-variants [vulnerability-description]`

Generated reports are written to `audits/automated-reports/`.

## Audits

- [Diligence: v1.1.0 core upgrade (October 2026)](audits/Diligence-Audit-Report-3.pdf)
- [Code4rena (April 2026)](audits/CodeArena-audit-report-April-2026.pdf)
- [Diligence: MultiVault (September 2025)](audits/Diligence-Audit-Report-2.pdf)
- [Diligence: TRUST token, bonding and emissions (September 2025)](audits/Diligence-Audit-Report-1.pdf)
- [Internal adversarial reviews of v1.1.0](audits/internal-audits/v1.1.0)

## License

This project is licensed under BUSL-1.1

## Utility Scripts

### Trust V2 Reinitialize Call Data

Generates the **encoded calldata** for the `reinitialize()` function for the TRUST token upgrade.

```bash
npx tsx script/base/upgrades/generate-trust-v2-upgrade-calldata.ts <ADMIN_ADDRESS> <BASE_EMISSIONS_CONTROLLER_ADDRESS>
```

### Trust Proxy V2 Upgrade

Generates the **encoded calldata** for the Trust `ProxyAdmin.upgradeAndCall()` execution.

```bash
npx tsx script/base/upgrades/generate-trust-proxy-upgrade-and-call-calldata.ts "0x6cd905dF2Ed214b22e0d48FF17CD4200C1C6d8A3" <IMPLEMENTATION_ADDRESS> <REINITIALIZE_CALLDATA_OR_0x>
```

---

### Timelock Update Delay

Prepares the **`TimelockController` schedule parameters** for updating the minimum delay within the `TimelockController`
contract.

```bash
npx tsx script/base/upgrades/generate-timelock-update-delay-calldata.ts <RPC_URL> <NEW_DELAY_IN_SECONDS>
```

Example:

```bash
npx tsx script/base/upgrades/generate-timelock-update-delay-calldata.ts "https://mainnet.base.org" 259200
```

### Timelock Upgrade and Call

Builds the **`TimelockController` schedule parameters** for a `ProxyAdmin.upgradeAndCall()` execution.

```bash
npx tsx script/base/upgrades/generate-timelock-upgrade-and-call-calldata.ts <RPC_URL> <PROXY_ADDRESS> <IMPLEMENTATION_ADDRESS> <REINITIALIZE_CALLDATA_OR_0x>
```

Example:

```bash
npx tsx script/base/upgrades/generate-timelock-upgrade-and-call-calldata.ts "https://mainnet.base.org" "0x000000000000000000000000000000000000dEaD" "0x000000000000000000000000000000000000dEaD" "0x"
```

# Deployed Contracts

## Mainnet

### Base Mainnet

| Contract Name               | Address                                    | ProxyAdmin                                 |
| --------------------------- | ------------------------------------------ | ------------------------------------------ |
| Trust                       | 0x6cd905dF2Ed214b22e0d48FF17CD4200C1C6d8A3 | 0x857552ab95E6cC389b977d5fEf971DEde8683e8e |
| Upgrades TimelockController | 0x1E442BbB08c98100b18fa830a88E8A57b5dF9157 | /                                          |
| BaseEmissionsController     | 0x7745bDEe668501E5eeF7e9605C746f9cDfb60667 | 0x58dCdf3b6F5D03835CF6556EdC798bfd690B251a |

### Intuition Mainnet

| Contract Name                 | Address                                    | ProxyAdmin                                 |
| ----------------------------- | ------------------------------------------ | ------------------------------------------ |
| WrappedTrust                  | 0x81cFb09cb44f7184Ad934C09F82000701A4bF672 | /                                          |
| Upgrades TimelockController   | 0x321e5d4b20158648dFd1f360A79CAFc97190bAd1 | /                                          |
| Parameters TimelockController | 0x71b0F1ABebC2DaA0b7B5C3f9b72FAa1cd9F35FEA | /                                          |
| MultiVault                    | 0x6E35cF57A41fA15eA0EaE9C33e751b01A784Fe7e | 0x1999faD6477e4fa9aA0FF20DaafC32F7B90005C8 |
| AtomWalletFactory             | 0x33827373a7D1c7C78a01094071C2f6CE74253B9B | 0x68667f67986650B8C86A87612c556dc0dC07F9a7 |
| AtomWalletBeacon              | 0xC23cD55CF924b3FE4b97deAA0EAF222a5082A1FF | /                                          |
| AtomWarden                    | 0x98C9BCecf318d0D1409Bf81Ea3551b629fAEC165 | 0xf548dbDd7a18Ee9d91106b3b6967770b504aeE2A |
| SatelliteEmissionsController  | 0x73B8819f9b157BE42172E3866fB0Ba0d5fA0A5c6 | 0xdF60D18E86F3454309aD7734055843F7ee5f30a3 |
| TrustBonding                  | 0x635bBD1367B66E7B16a21D6E5A63C812fFC00617 | 0xF10FEE90B3C633c4fCd49aA557Ec7d51E5AEef62 |
| BondingCurveRegistry          | 0xd0E488Fb32130232527eedEB72f8cE2BFC0F9930 | 0x678c7D3d759611b554A1293295007f2b202C2302 |
| LinearCurve                   | 0xc3eFD5471dc63d74639725f381f9686e3F264366 | 0x6365D6eD0caf54d6290D866d56C043d3fCDc3B8c |
| OffsetProgressiveCurve        | 0x23afF95153aa88D28B9B97Ba97629E05D5fD335d | 0xe58B117aDfB0a141dC1CC22b98297294F6E2c5E7 |
| Multicall3                    | 0xcA11bde05977b3631167028862bE2a173976CA11 | /                                          |
| EntryPoint                    | 0x4337084D9E255Ff0702461CF8895CE9E3b5Ff108 | /                                          |
| SafeSingletonFactory          | 0x914d7Fec6aaC8cd542e72Bca78B30650d45643d7 | /                                          |
| FeeProxy                      | 0x45B65BB9FFC4BC51C9e3a56902d9183dcff51B55 | 0x21f3bdd70eDa50E7d04F0b42cf2CD2dbf9F7FCBa |

## Testnet

### Base Sepolia

| Contract Name               | Address                                    | ProxyAdmin                                 |
| --------------------------- | ------------------------------------------ | ------------------------------------------ |
| TestTrust                   | 0xA54b4E6e356b963Ee00d1C947f478d9194a1a210 | /                                          |
| Upgrades TimelockController | 0x0987E76F5A7C148a686b519f3D626f60A55c8E74 | /                                          |
| BaseEmissionsController     | 0x82592aF86cb8E7BF1167464c6aAE93B2f4447dC4 | 0x1A1150097Fd4Cf967A2d7BDcC4E1a343B8EA2e6E |

### Intuition Testnet

| Contract Name                 | Address                                    | ProxyAdmin                                 |
| ----------------------------- | ------------------------------------------ | ------------------------------------------ |
| WrappedTrust                  | 0xDE80b6EE63f7D809427CA350e30093F436A0fe35 | /                                          |
| Upgrades TimelockController   | 0x2c3Af9B924674096B61B72f2237B4Dc4239b7e50 | /                                          |
| Parameters TimelockController | 0x8E1d09A611AfCcBF1EEd92Be66F518D4AEaDa649 | /                                          |
| MultiVault                    | 0x2Ece8D4dEdcB9918A398528f3fa4688b1d2CAB91 | 0x77d17e29E07133a2E50C23B50ed3b27cf8fc1027 |
| AtomWalletFactory             | 0xa4e96c6dB8Dd3314c64bF9d0E845A4905a8705d4 | 0x2F82e6711EE6aE8F229158EEf7Bcd7c5792e45bf |
| AtomWalletBeacon              | 0x4B0aC884843576dBA0B0fda925f202aB8b546E33 | /                                          |
| AtomWarden                    | 0x040B7760EFDEd7e933CFf419224b57DFB9Eb4488 | 0xfFC09Ac0CE82925E1FD97730A12D8BE03187cC24 |
| SatelliteEmissionsController  | 0x21c20007879b560CCd3470C8F6E137B9fDf120F4 | 0x43484E19AF989c11c6F1d4035F367e8948B10a68 |
| TrustBonding                  | 0xFd318c71928a59D49F1FC6D08B925a656688aD4E | 0x8C4c28882cB14598e10b5D596CB49CDEf3c1F6D6 |
| BondingCurveRegistry          | 0x2AFC4949Dd3664219AA2c20133771658E93892A1 | 0xE63cC1c513d153E8fa2F21826e4c6968694E617B |
| LinearCurve                   | 0x6df5eecd9B14E31C98A027b8634876E4805F71B0 | 0x3939A5b6794F7624156e710Cc49c037f123ca281 |
| OffsetProgressiveCurve        | 0xE65EcaAF5964aC0d94459A66A59A8B9eBCE42CbB | 0x5863a8cfb49cb03c95150e05a6999485C175811E |
| DynamicFeeFlatPriceCurve      | 0x9428214CA6545e653CE420e96De9F09b62feFaFe | 0x330812aD3176942b7EF6020B93b2A89629E5D3b2 |
| Multicall3                    | 0xcA11bde05977b3631167028862bE2a173976CA11 | /                                          |
| EntryPoint                    | 0x4337084D9E255Ff0702461CF8895CE9E3b5Ff108 | /                                          |
| FeeProxy                      | 0xD9BAA732a542F7C964cCa1bF9a246d4a5F1A0d79 | 0x8cBcdb690f03A19CcfF47392E84ad6c2B4B57bcB |
