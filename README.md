# Dev AI

Dev AI is an early-access project workspace for building websites, web apps, and developer tools.

## Working now
- Responsive dark frontend
- Email/password sign-up and sign-in through Supabase Auth
- Cloud-saved project briefs in the user's account
- Per-user row-level security for project data
- User profile creation on sign-up
- Private role, credit, and entitlement tables reserved for trusted server-side operations
- Cloudflare Worker deployment

## Not implemented
- AI model inference or code generation
- Server-side daily credit issuance/consumption
- Owner bootstrap and owner-only admin management
- Pro purchase, lifetime entitlement activation, or payment processing
- Production privacy/terms pages, account deletion workflow, and full operational monitoring

The UI must not claim AI generation, 10,000 usable daily credits, unlimited owner credits, or lifetime Pro as active until the corresponding server-side features are implemented and tested. A model backend needs compute; do not promise unlimited generation at zero cost.

## Security notes
- The browser uses only the Supabase publishable key. Never put a service-role key, database password, or payment secret in this repository.
- Project rows are protected by RLS and scoped to the signed-in user.
- Role, credit, and entitlement tables are in the private schema and have no client access policies.
- The first owner must be assigned through a trusted server-side/admin operation after the owner account exists. Never add a public owner-registration flow.

## Deployment
- Frontend source: `index.html`
- Cloudflare Worker entrypoint: `worker.js`
- Keep the embedded `PAGE` in `worker.js` synchronized with `index.html` before deploying.
- Supabase project ref: `xxmujuzfdmdmprdnhrvf`

No provider secrets belong in this public repository.
