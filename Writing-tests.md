Writing tests is a requirement on each new PR and feature we're adding to the repository, that's why we use testing frameworks to ensure that all part of the engine works. We have to kind of tests:

- **CLI tests:** Tests that runs in the command line. They're pretty fast.
- **Browser tests:** Tests that runs in a browser. More time consuming.

## Writing tests (TODO)

```js
import { beforeAll, describe, expect, test } from "vitest";

describe("overall test description", () => {
    beforeAll(async () => {
        await page.addScriptTag({ path: "dist/kaplay.js" });
    });

    test(
        "x should y",
        async () => {
            const result = await page.evaluate(() => {
                const k = kaplay({ global: false });

                k.loadBean();

                k.add([
                    k.sprite("bean"),
                ]);

                return Promise.resolve(
                    new Promise((res, rej) => {
                        k.wait(1, () => {
                            res(true);
                        });
                    }),
                );
            });

            expect(result).toBeTruthy();
        },
        20000,
    );
});
```