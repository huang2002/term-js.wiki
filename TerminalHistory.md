# TerminalHistory

```ts
class TerminalHistory {

    /**
     * Push an input record to the history
     */
    push(record: string): void;

    /**
     * Reset the history cursor position
     */
    resetCursor(): void;

    /**
     * Get previous input (undefined if it doesn't exist)
     */
    getPrevious(): string | undefined;

    /**
     * Get next input (undefined if it doesn't exist)
     */
    getNext(): string | undefined;
}
```
