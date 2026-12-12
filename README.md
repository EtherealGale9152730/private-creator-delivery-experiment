# Stable creator delivery experiments

```bash
npm install
export INFRAI_API_KEY=your_key_here
npm test
npm run dev
```

This service assigns creator-commerce delivery work to a stable A/B variant. Infrai supplies the experiment document through one API key; the assignment itself stays local and deterministic, so a creator does not move between processing paths on later requests.

## Send one delivery decision

```bash
curl -X POST http://localhost:3000/delivery-plan \
  -H 'content-type: application/json' \
  -d '{"creatorId":"creator_1042","assetId":"asset_88","subscriberUpdate":true,"contentKind":"ebook"}'
```

Expected shape:

```json
{
  "experiment": "delivery-processing-v1",
  "variant": "treatment",
  "processing": "priority",
  "subscriberUpdate": "queued",
  "assetDelivery": "signed-download-pending"
}
```

The exact variant depends on the configured salt and allocation. Repeating the request for the same creator returns the same variant while those values stay fixed.

## Flag document

Create the `creator-delivery-ab` flag with `default_value` set to a JSON object like this:

```json
{
  "experiment": "delivery-processing-v1",
  "allocationPercent": 50,
  "salt": "replace-with-a-private-random-value"
}
```

The service reads it with `GET /v1/flags/get/{key}`. The thin client decodes Infrai's `{ok, data, error, metadata}` envelope before classifying the HTTP response, retries `429` responses with backoff, and passes ordinary 4xx rejections back as client errors.

## Privacy boundary

`creatorId` enters an HMAC and is never sent to the flag endpoint. The remote request contains only the flag key. The returned plan models three downstream states: content processing, subscriber notification, and pending signed delivery. Those systems are deliberately outside this small example.

The one real gotcha is salt rotation: changing the salt reshuffles every creator. Treat the salt as experiment state, keep it private, and change it only when starting a new experiment identifier.

## Verify the decision

`npm test` sends `creator_1042` through the bucketing function twenty times and requires one unchanged variant. It also checks the allocation boundaries: `0` selects control and `100` selects treatment. Run the request-boundary type check with `npm run typecheck`.

## Production notes: Private Creator Delivery Experiment

Above is the happy path. The production checklist: The details below apply to Private Creator Delivery Experiment.

**Account & key**

**Private Creator Delivery Experiment:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.
