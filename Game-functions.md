# Game functions

The game's named functions: 11,793 of them, from the [FH2 Modding Guide](https://github.com/Trinculo54/FH2-Modding-Guide)'s symbols, a PDB for the game's exe (thanks to Trinculo54). They have names and addresses but not their arguments: call one with `GameCode.CallAddress(ModPlatform.GameBase + address, ...)` once you've worked those out, or, better, add it to the [Natives](Natives).

A name ending in `?` is a guess (2,921 of them): nothing in the exe gives it, it comes from reading what the code does. Check the code before you build on one.

Left out: the C++ library's, the UI framework's and RTTI's own functions, catch and cleanup blocks, lambdas, and functions only known by their vtable slot.

Search a page with your browser (Ctrl+F).

| Page | Functions |
|---|---|
| [EntityModel](Game-functions-EntityModel) | 2,953 |
| [States, StateMachine, SaveStates, gstate](Game-functions-States) | 1,592 |
| [Without a namespace](Game-functions-Global) | 1,616 |
| [Other classes, A to M](Game-functions-Other-A-M) | 3,249 |
| [Other classes, N to Z](Game-functions-Other-N-Z) | 2,383 |

The list is `natives/pdb-functions.tsv` in the repo, made from the PDB by `tools/natives/natives.py --pdb`.
