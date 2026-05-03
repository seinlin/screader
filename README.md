# Smart Card Reader

A simple command line tool to send APDU commands to a smart card and receive the response.

## High‑Level Design

* **Context** – The smart‑card resource manager. It is established once via `Context::establish_context_auto()` and shared across the application.
* **Reader** – Enumerated from the context. The first reader in the list is chosen (future work: allow selection).
* **Card Connection** – The selected reader connects to the card with auto‑chosen share mode and protocol (`ShareMode::Auto`, `Protocol::Auto`).
* **Interactive REPL** – The program loops reading hex strings from stdin, converts them to raw APDU bytes, sends the command using `send_raw_command`, and prints the raw response in hex.
* **Error Handling** – Each step returns a `Result`; on error the message is printed and the loop continues until `quit` is entered.

The design keeps the main logic in a single `main` loop for simplicity, relying on the `smartcard` crate for low‑level communication.

![image info](res/img/screader.png)
