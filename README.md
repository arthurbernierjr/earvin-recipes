# Earvin recipes

Each branch is a standalone demonstration. Start with the [live directory](https://static.mastersinhustle.com).

| Branch | What to try |
| --- | --- |
| [kofu-wardell](https://github.com/arthurbernierjr/earvin-recipes/tree/kofu-wardell) | Read a server-rendered menu and switch dishes in the browser. |
| [kofu](https://github.com/arthurbernierjr/earvin-recipes/tree/kofu) | Change a counter without reloading the page. |
| [wardell](https://github.com/arthurbernierjr/earvin-recipes/tree/wardell) | Read the JSON response. |
| [mambascript](https://github.com/arthurbernierjr/earvin-recipes/tree/mambascript) | Refresh a page rendered by a MambaScript HTTP server. |
| [node](https://github.com/arthurbernierjr/earvin-recipes/tree/node) | Inspect the response from a dependency-free Node server. |
| [static](https://github.com/arthurbernierjr/earvin-recipes/tree/static) | Inspect public/index.html. NGINX serves it directly. |

To adapt a branch, use your own GitHub repository and hostname in `earvin.mamba`. Start with `exposure: 'private'` and run `earvin . --preview` with your own Earvin installation. Keep keys and deployment profiles out of Git.
