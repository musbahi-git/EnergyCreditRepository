# Energy Credit Repository

An early prototype exploring how energy supplied to a grid could be tracked and traded as credits on a blockchain. Written while learning SmartPy and the Tezos toolchain, so treat it as a sketch of an idea rather than a finished system.

## What is here

- `energy_credits.py` — `EnergyToken` SmartPy contract with `supplyEnergy` and `redeemTokens` entry points. Supplied energy is recorded per sender and issued as tokens that can later be redeemed.
- `energy_supply.py` — intended meter-reading integration via `pytezos`, not yet implemented
- `energy_consumption.py` — credit calculation from consumption figures
- `energy_monitor.py` — Tkinter monitor GUI
- `database.py` — SQLite schema for suppliers and their keys

## Status

Prototype. The contract compiles and the entry points are defined, but the hardware metering side is unimplemented and the simulation is partial.
