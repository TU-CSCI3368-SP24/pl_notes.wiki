## Language Servers
### Background
The language server protocol (LSP)  provides a way for programming language developers to easily support their language in a user's integrated development environment (IDE) by implementing a set of ‘capabilities’ such as renaming variables, finding references, and document highlighting. An LSP implementation can implement any number of these capabilities. When a user is developing within an IDE, requests are made in the form of HTTP requests to an active language server (LS), which in turn responds with an HTTP response. Additionally, a LS can send notification messages to the client. Often, both the client and server are executed on a single machine, though it is possible to configure a LS to run remotely (1).

The LSP specification was developed by Microsoft during the development of Microsoft Visual Studio Code with the goal to create a maintainable way to extend the features of an IDE (2). Prior to its introduction and standardization, an IDE would either have custom implementations for each language it supported, or offer hooks for extensions that varied between IDEs (2).

### Example
To get a better understanding of how LS implementations are configured, take a look at adding the capability to rename symbols. First, an interface defines the registration options on the server side (3):

```ts
export interface RenameOptions extends WorkDoneProgressOptions {
	/**
	 * Renames should be checked and tested before being executed.
	 */
	prepareProvider?: boolean;
}
```

Then, a request can be made to the server to execute the rename request (3):

```ts
interface RenameParams extends TextDocumentPositionParams,
	WorkDoneProgressParams {
	/**
	 * The new name of the symbol. If the given name is not valid the
	 * request must return a [ResponseError](#ResponseError) with an
	 * appropriate message set.
	 */
	newName: string;
}
```

The server then will send the following response (3):

* result: `WorkspaceEdit | null` describing the modification to the workspace. null should be treated the same was as `WorkspaceEdit` with no changes (no change was required).
* error: code and message set in case when rename could not be performed for any reason. Examples include: there is nothing at given position to rename (like a space), given symbol does not support renaming by the server or the code is invalid (e.g. does not compile).


### Impact
The implementation of language servers has a significant impact on developer productivity. As a personal anecdote, I used two different Flow (A JavaScript type checker) LSPs with VSCode for development. The first indexed the entire project I was working on before enabling any features for the project, which led to an approximately 5 minute wait time between opening the application and beginning development. One reason for the delay was that it could not detect recursive type structures, and would wait for a type to reach a certain depth before simply stopping, which when working with large and inferred types, is not ideal. The other LSP was developed by my coworker and resolved these issues. His could detect recursive type structures, and only indexed files that were open in the development environment. As such, the startup performance was significantly faster. A good LS makes development much faster, especially when dealing with large projects.

### Sources
1. https://microsoft.github.io/language-server-protocol/
2. https://en.wikipedia.org/wiki/Language_Server_Protocol
3. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/
4. https://www.jsonrpc.org/specification
