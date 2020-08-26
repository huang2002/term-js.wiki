# Terminal

```ts
/**
 * Type of terminal input handlers
 */type TerminalHandler = (input: string) => void | Promise<void>;
class Terminal {

    /**
     * Class name of terminal containers
     */
    static CONTAINER_CLASS: string;

    /**
     * Class of terminal screens
     */
    static SCREEN_CLASS: string;

    /**
     * Class of terminal lines
     */
    static LINE_CLASS: string;

    /**
     * Class of terminal input containers
     */
    static INPUT_CONTAINER_CLASS: string;

    /**
     * Class of terminal input prompt strings
     */
    static PROMPT_CLASS: string;

    /**
     * Class of terminal inputs
     */
    static INPUT_CLASS: string;

    /**
     * Terminal constructor
     */
    constructor(containerStyle?: X.StyleProperties | null, handler?: TerminalHandler | null);

    /**
     * The color of terminal background
     */
    readonly $background: ReactiveValue<string>;

    /**
     * The color of terminal foreground
     */
    readonly $foreground: ReactiveValue<string>;

    /**
     * The color of input prompt
     */
    readonly $prompt: ReactiveValue<string>;

    /**
     * The style of terminal split (between screen and input)
     */
    readonly $split: ReactiveValue<string>;

    /**
     * Input history
     */
    history: TerminalHistory;

    /**
     * Input handler
     */
    handler?: TerminalHandler | null;

    /**
     * Whether to echo inputs
     * @default true
     */
    echo: boolean;

    /**
     * Whether to ignore empty inputs
     * @default true
     */
    ignoreEmptyInput: boolean;

    /**
     * Internal hook
     */
    onInputKeydown: (event: KeyboardEvent) => void;

    /**
     * The element reference of the last line in screen
     */
    protected _lastLine: HTMLElement;

    /**
     * Internal pending flag
     */
    protected _pending: boolean;

    /**
     * Whether the terminal is waiting for some handler to finish
     * (input submission is rejected when a terminal is in pending status)
     */
    get pending(): boolean;

    /**
     * Screen element
     */
    readonly screen: HTMLElement;

    /**
     * Input element
     */
    readonly input: HTMLInputElement;

    /**
     * Container element
     */
    readonly container: HTMLElement;

    /**
     * Internal hook
     */
    onInputSubmit(): void;

    /**
     * Write(Append) some data to the last line
     */
    write(data: unknown, style?: X.StyleProperties): this;

    /**
     * Similar to `write()`, but begins a new line AFTER writting
     */
    writeln(data?: unknown, style?: X.StyleProperties): this;

    /**
     * Withdraw one or some writing operations
     * (only works in the last line)
     */
    withdraw(count?: number): this;

    /**
     * Withdraw one or more lines
     */
    withdrawLine(count?: number): this;

    /**
     * Clear the screen
     */
    clear(): this;
}
```
