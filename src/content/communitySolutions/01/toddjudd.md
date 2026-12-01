---
descriptions: ["node", "typescript"]
---

2026 Solution Typescript

<details>
<summary>Show Typescript Solution</summary>

```typescript
  import { readFileSync } from "fs";
  import { fileURLToPath } from "url";
  import { dirname, join } from "path";

  const __filename = fileURLToPath(import.meta.url);
  const __dirname = dirname(__filename);

  const lettersCountryCodes = readFileSync(
    join(__dirname, "./letters_challenge.txt"),
    "utf-8",
  );

  type CountryCount = readonly [id: number, count: number];

  const parseLetters = (input: string) => {
    if (!input || !input.length || input.length <= 0) {
      throw new Error("input must have a length");
    }

    const parsedInput = input.trim().split(/\s/);

    if (!parsedInput || !parsedInput.length || parsedInput.length <= 0) {
      throw new Error("inputs failed to parse.");
    }

    return parsedInput.map((str) => {
      const numeric = Number(str);

      if (!numeric) {
        throw new Error("letter failed to parse.");
      }

      return numeric;
    });
  };

  const countLettersById = (letters: number[]) => {
    const map = new Map<number, number>();

    letters.forEach((countryCode) =>
      map.set(countryCode, (map.get(countryCode) || 0) + 1),
    );

    return [...map] satisfies CountryCount[];
  };

  const formatCount = ([id, count]: CountryCount) => {
    return `${id}: ${count}`;
  };

  const letters = parseLetters(lettersCountryCodes);
  const counts = countLettersById(letters);

  console.log(counts.map((count) => formatCount(count)).join("\n"));
```
