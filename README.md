# A Node liveness take on escrow signer check

A small Node liveness project (JavaScript) for this. Verifies signers before releasing escrow documents.

A live selfie during the session is matched to the ID uploaded earlier, then docs unlock.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Running it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Notes

There is no auth on this endpoint. Put it behind something before you expose it.

## See also

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Only tested on the hardware I had around, so your mileage may vary.
