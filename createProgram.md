# createProgram

```ts
/**
 * Create a simple program that handles multiple commands
 * with corresponding handlers
 * @param handlers A map of command-handler pairs
 * @param defaultHandler Unknown command handler
 * @example
 * ```js
 * const handlers = new Map([
 *     ['help', showHelpInfo],
 *     ['exit', exitProgram],
 * ]);
 *
 * const defaultHandler = input => {
 *     terminal.writeln(`Unknown operation: "${input}"`);
 * };
 *
 * const program = T.createProgram(handlers, defaultHandler);
 *
 * const terminal = new T.Terminal(null, program);
 * ```
 */const createProgram: (handlers: Map<string, TerminalHandler>, defaultHandler?: TerminalHandler | undefined) => TerminalHandler;
```
