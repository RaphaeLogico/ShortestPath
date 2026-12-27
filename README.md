# Word Ladder

[![Tests](https://github.com/raphael-oliveira-io/ShortestPath/actions/workflows/tests.yml/badge.svg)](https://github.com/raphael-oliveira-io/ShortestPath/actions/workflows/tests.yml)

A C# console app that finds a shortest path between two words by changing one letter at a time, where every step must be a word in the dictionary. For example: `same` → `case` → `cast` → `cost`.

Built as a logic challenge to practise clean layering, dependency injection and unit testing.

## How it works

The search is breadth-first. It starts with a single path containing the start word. In each round, every path is extended with all dictionary words that differ by one letter from its last word and are not already in the path. The search stops when a path reaches the target word.

## Project structure

| Project | Responsibility |
|---|---|
| `WordLadder` | Console app: input, output and configuration |
| `Service` | Search engine and word rules |
| `WordLadder.Data` | Reading the dictionary and saving the result |
| `WordLadder.DI` | Dependency injection setup (Unity container) |
| `WordLadder.Tests` | Unit tests (xUnit) |

## Running it

Requires a .NET SDK that supports `netcoreapp3.1`, plus the .NET Core 3.1 runtime.

```bash
cd WordLadder
dotnet run
```

Enter a start word and a target word with four letters each. The path is printed and saved to a text file named after both words. The dictionary file and the word length are set in `WordLadder/App.config`.

Run the tests from the repository root:

```bash
dotnet test
```

## References

- [Word ladder (Wikipedia)](https://en.wikipedia.org/wiki/Word_ladder)
- [Word ladder (Bradfield CS)](https://bradfieldcs.com/algos/graphs/word-ladder/)

## License

[MIT](LICENSE)
