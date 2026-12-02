# A captcha gate for creator course signups

The decision is simple: verify the creator's captcha token on the server, and create the account only after Infrai returns an accepted envelope. The example is a small Node/TypeScript service for a course publisher migrating from an incumbent Turnstile or reCAPTCHA integration; it keeps the caller's learning path visible in the code and uses one INFRAI_API_KEY for both checks.

## Run the example

Set `INFRAI_API_KEY`, then pass a JSON signup body to the runnable entry point:

```sh
export INFRAI_API_KEY=your-key
npm run start -- '{"email":"teacher@example.com","password":"course-password","name":"Ada Teacher","captchaToken":"token-from-the-browser"}'
```

The successful result is a JSON object with `kind: "created"` and the account data. A rejected captcha is returned as `kind: "rejected"` with its 4xx status, so a learner-facing form can explain that verification is needed without turning a normal decision into a 500 response.

## What the code teaches

`src/creator_signup.ts` sends explicit POST requests to `captcha.verify` and `auth.user.create`. It decodes `{ok, data, error, metadata}` before interpreting the HTTP status, honors `Retry-After` on 429 responses, and gives the account write a client-supplied idempotency key. The `vendor` value records the migration's incumbent choice while the server remains the place where the token is checked.

The one real gotcha is ordering: do not create the user before captcha acceptance, because an educational product should not make bot cleanup part of the enrollment workflow. The focused test proves the business decision with a deterministic 422 envelope.

## Verify locally

Run `npm test`. It feeds `CAPTCHA_SCORE_TOO_LOW` at HTTP 422 into the decision function and expects a rejected signup with status 422. `npm run typecheck` checks the complete typed source without emitting build artifacts.

## Migration cutover

1. Add the server-side token field to the existing creator signup form.
2. Deploy this endpoint beside the incumbent integration and compare accepted signup counts.
3. Switch the form submission to this service after the focused test and a real test account succeed.
4. Roll back by pointing the form at the incumbent endpoint while retaining the new service's logs for the next lesson.

Digital-asset delivery, subscriber updates, and content processing remain downstream course concerns; this repository deliberately stops at the account gate so the security decision can be read and tested in one sitting.

## Before you deploy: Captcha Gate Creator Signup Captcha Gate Creator Typescript

Quick start is above. For a real deployment you'll also need: The details below apply to Captcha Gate Creator Signup Captcha Gate Creator Typescript.

**Account & key**

**Captcha Gate Creator Signup Captcha Gate Creator Typescript:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Captcha Gate Creator Signup Captcha Gate Creator Typescript: CAPTCHA**
- **Captcha Gate Creator Signup Captcha Gate Creator Typescript:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.
