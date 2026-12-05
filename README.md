# truffle_practice

A collection of Truffle/Solidity practice projects and the Truffle boxes they were based on. Each subdirectory is a separate project with its own `package.json`, `contracts/`, `migrations/` and (in most cases) `truffle-config.js`.

The checkout contains 35,676 tracked files. Most of them are `node_modules`, compiled `build/` artifacts and Jest `coverage/` output committed inside the subprojects; this README describes the project-level layout, manifests, contracts, migrations and tests.

## What it does

### `chapter1`

A minimal Truffle project for a `TaskMaster` contract.

- `contracts/TaskMaster.sol` (`pragma solidity >= 0.4.17`) - the deploying account becomes `owner` with 10000 balance; `reward(address,uint)` transfers balance under `isOwner` and `hasSufficientFunds` modifiers; `getBalance(address)` is a view.
- `contracts/Migrations.sol`, `migrations/1_initial_migration.js`, `migrations/2_deploy_contracts.js` - standard migration setup, deploying `TaskMaster`.
- `test/metacoin.js` and `test/TestMetacoin.sol` - Truffle's default MetaCoin tests, which require a `MetaCoin` contract that is not present in this project's `contracts/`.
- `app/Index.html`, `app/javascripts/app.js`, `app/stylesheets/app.css` - all three are zero-byte files.
- `truffle-config.js` - a `develop` network on port 8545; no compiler version is pinned.
- `package.json` - no dependencies and a `test` script that exits 1.

### `chapter1_react_typescript`

A React + TypeScript dApp template (`"name": "truffle-react-ts-template"`, from `libertylocked/truffle-react-ts-template`).

- `contracts/MetaCoin.sol` (`pragma solidity >= 0.4.18`) - a simple balance/send contract; `contracts/Migrate_MetaCoin.sol` and two migrations deploy it.
- `src/` - `App.tsx`, `index.tsx`, `components/MetaWallet.tsx`, `util/getWeb3.ts`, Jest test `App.test.tsx`.
- `package.json` scripts: `start` (webpack dev server via `dev`), `build`, `dev`, `test` (`jest --verbose --coverage`), `lint` (`tslint`), `clean`.
- Dependencies include `react` 16, `react-dom` 16, `web3` 0.20, `truffle-contract` 3, `bignumber.js`; dev dependencies include `webpack` 3, `typescript` 2.6, `jest` 21 and `ts-jest`.
- `truffle-config.js` - `development` network at `localhost:7545`, network id `5777`.
- `build/`, `coverage/` and `node_modules/` are committed.

### `truffle_pet_shop`

The Truffle pet-shop box.

- `contracts/Adoption.sol` (`pragma solidity ^0.5.0`) - an `address[16]` adopter array with `adopt(uint)` and `getAdopters()`.
- `test/TestAdoption.sol` - Solidity tests using `truffle/Assert.sol` and `DeployedAddresses`.
- `src/` - `index.html`, `pets.json`, CSS/fonts/images, and JS including bundled `web3.min.js` and `truffle-contract.js`.
- `package.json` - `dev` runs `lite-server`; dev dependencies `lite-server` and `typechain`.
- `truffle-config.js` - `development` at `127.0.0.1:7545` and `develop` on port 8545.

### `tutorialtoken`

The Truffle tutorial-token box.

- `contracts/TutorialToken.sol` (`pragma solidity >= 0.4.24`) - `TutorialToken is ERC20, Ownable` from `openzeppelin-solidity`, symbol `TT`, 2 decimals, initial supply 1000 minted to the deployer.
- `package.json` - `dev` runs `lite-server`; dependency `openzeppelin-solidity` `^2.3.0`.
- `truffle-config.js` and `temptruffle.js` - `development` at `127.0.0.1:7545`.
- `src/` - `index.html` and JS/CSS assets for the box UI.

### Submodules

`Demo_Arcade_Game`, `openzeppelin-solidity` and `truffle_practice` are recorded as gitlinks (mode `160000`) in the index, i.e. submodules. They are not initialized in this checkout, and no `.gitmodules` file is present.

## Layout

```
chapter1/                 TaskMaster contract, migrations, empty web app
chapter1_react_typescript/ MetaCoin React/TypeScript dApp
truffle_pet_shop/         Adoption contract and lite-server UI
tutorialtoken/            ERC20 tutorial token and lite-server UI
Demo_Arcade_Game          submodule (not initialized)
openzeppelin-solidity     submodule (not initialized)
truffle_practice          submodule (not initialized)
LICENSE                   GNU GPL v3
```

## Requirements

- Node.js and npm for each subproject.
- The Truffle CLI (`truffle compile`, `truffle test`, `truffle migrate`). Truffle itself is not listed in any `package.json`, so it is assumed to be installed globally.
- An Ethereum JSON-RPC node for migrations and tests. The configs expect Ganache-style endpoints on port 7545 (`chapter1_react_typescript`, `truffle_pet_shop`, `tutorialtoken`) or port 8545 (`chapter1` `develop`, `truffle_pet_shop` `develop`).

## Build / Run

Each subproject is run from its own directory. Typical Truffle workflow:

```
cd truffle_pet_shop
npm install
truffle compile
truffle migrate
npm run dev          # lite-server
```

For the React/TypeScript project:

```
cd chapter1_react_typescript
npm install
npm start            # webpack dev server
npm test             # jest
npm run build        # production webpack build
```

`chapter1` has no npm dependencies; `truffle compile` and `truffle migrate` apply, but its `npm test` script deliberately exits with an error.

## Tests

- `chapter1`: `truffle test`, though `test/metacoin.js` and `test/TestMetacoin.sol` import `MetaCoin`, which is absent from `chapter1/contracts/`.
- `chapter1_react_typescript`: `npm test` (Jest, `src/App.test.tsx`) and `truffle test` (`test/MetaCoin.js`).
- `truffle_pet_shop`: `truffle test` (`test/TestAdoption.sol`).
- `tutorialtoken`: `test/` contains only a `.placeholder` file.

## Status / Notes

- The root `LICENSE` is the GNU General Public License, version 3.
- `truffle_pet_shop/LICENSE` and `tutorialtoken/LICENSE` are MIT licenses from the Truffle boxes; `chapter1_react_typescript/package.json` declares MIT.
- Compiled contracts, coverage reports and `node_modules` are checked in, which accounts for most of the repository size.
- The `chapter1` web app files are empty, and its tests reference a contract that was never added to that project.
