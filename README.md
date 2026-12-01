# Dev AI

Dev AI is an early-stage AI app-builder interface.

## Current build
- Responsive dark project workspace
- Project brief creation and local browser saving
- Cloudflare Worker deployment
- Clear status that AI generation is not connected yet

## Not implemented yet
- AI model inference or code generation
- Secure user authentication and owner/admin roles
- Server-side credit accounting
- Pro entitlements or checkout / UPI payments

Do not advertise AI generation, unlimited usage, or lifetime Pro as active until a model backend, cost controls, account security, and payment processing are implemented.

## Deploy
The current interface is served by `worker.js` on Cloudflare Workers. The canonical UI is `index.html`. Keep the embedded `PAGE` in `worker.js` synchronized with `index.html` before deploying updates.

No provider API keys or database secrets belong in this public repository.