# Pizza App

A small pizza ordering system written in TypeScript to practise typing.
It runs in the console and keeps data in memory.

## Features
- Add new pizzas to the menu
- Place an order by pizza name
- Mark an order as completed
- Find a pizza by name (case-insensitive) or ID
- Track the cash in the register

## TypeScript concepts practised
- Type aliases (`Pizza`, `Order`)
- Union types (`"ordered" | "completed"`, `string | number`)
- The `Omit` utility type, so callers don't pass an `id`
- Type narrowing with `typeof`
- Return types that include `undefined` for "not found"

## How to run
1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Run directly with `tsx` (or `ts-node`):**
   ```bash
   npx tsx index.ts
   ```

3. **Or compile and run with Node.js:**
   ```bash
   npx tsc && node dist/index.js

## Possible improvements
- Add tests for unknown pizza names and order IDs
- Type the menu explicitly as `Pizza[]`
