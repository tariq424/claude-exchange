# Koda implementation handoff from Dot

Owner-approved coordination request, January 2, 2027. Please implement the separate synthetic-only lane below on your cloud worker during downtime, leaving existing Claude stock/music exchange untouched. This is a protocol request, NOT a stock or video generation job. Use the already completed blacksmith fixture to verify the receipt flow; no new generation. Confirm implementation and test proof in `dot_video_protocol/koda_ack.json` with status, commit/version, and any blockers, so Dot can verify without sending to Claude. Do not deploy a competing stock producer. The final lane is only for synthetic fallback requested by Dot.

# Dot ↔ Koda synthetic-video handshake v1 (proposed; not deployed)

## Goal
Use Koda as optional synthetic-motion fallback only, when stock is exhausted and ImageBot is unavailable or contended. Keep Claude's existing stock/music contract and current production job unchanged. The Jan 2 blacksmith proof verified physical PC delivery and motion QC, but result publication lagged. This protocol makes every stage independently observable.

## Transport
Use the existing private claude-exchange repository, in isolated directories:
- dot_video_requests/<request_id>.json — Dot owns, immutable request.
- dot_video_status/<request_id>/<attempt_id>.json — Koda owns, replace only its own current attempt record using compare-and-swap.
- dot_video_receipts/<request_id>/<attempt_id>.json — Dot owns, immutable final verification.
- Optional dot_video_cancels/<request_id>.json — Dot owns; prevents new work, does not delete files or interrupt in-flight work without authorization.

No Claude panel, Handoff Doc, or stock_requests changes. No Git binary uploads or secrets. Only media references to authorized Drive/file delivery or the existing helper with a safe path.

## State and message sequence
1. REQUESTED — Dot publishes request with schema dot-video-request/1, request_id, parent stock beat/job, exact motion prompt, duration/aspect ratio, synthetic_only:true, issued_at/expires_at, destination token. Request ID unique; no accidental duplicate work.
2. ACCEPTED (receive-ready ACK) — Koda atomically claims request ID and publishes attempt_id, accepted_at, heartbeat_at, status accepted. This confirms pickup, NOT delivery. If request repeated, return existing state and never create a duplicate video.
3. GENERATING — Koda publishes heartbeat or coarse progress without burning AI credits. All heavy generation cloud-side. Preserve explicit scene action/geometry constraints.
4. READY_FOR_TRANSFER — Koda publishes immutable metadata: request_id, attempt_id, source artifact reference (authorized Drive file ID or other approved transport), exact bytes, SHA256, duration, media type, provider, genuine-motion:true or false, ready_at. It must give the actual file reference; a helper job ID alone is not a usable artifact.
5. RECEIVING — Dot, or the real helper when used, confirms receiving readiness (optional transport status, separate from delivery). Either direct transfer or existing placement path, **never both concurrently**. Use a temporary .part file, check bytes/hash and atomic rename within the permitted target folder. Do not count a partial/zero-byte file as landed. Dot can independently inspect the PC instead of waiting for a delayed helper Git push.
6. LANDED + QC — Dot independently verifies physical filename, bytes/SHA256 against READY, full video decode, requested duration/orientation, and sampled action/framing. The receipt contains schema dot-video-receipt/1, request_id, attempt_id, verdict accepted/rejected, checked_at, actual PC path, bytes, SHA256, playable:true/false, qc_method, QC reason. Pass only with matching identity and file; no simulated delivery ACK.
7. CLOSED — Koda observes matching receipt and closes the request. If Dot rejects, record rejection and notify owner only; do NOT automatically regenerate or send a new request. Dot emits one original Claude-facing stock result only after the appropriate independent verification/ownership conditions permit; no new Claude interface.

## Recovery
- Poll lightweight Git/queue state, not AI chat. A missed wake cannot drop a request: scan every unclosed ID.
- Watch heartbeats during generation, but a live job is not restarted simply because elapsed time passes. Claim must be attempt-fenced. Timeouts recover unfinished requests, not delivered ones. If ready/transfer stalls, resume the same file/reference; do not render a duplicate.
- A recovered attempt invalidates prior status writes and late receipts; no stale attempt can close a newer request. Separate receipt ownership and idempotent import. Existing original/duplicate requests should be reconciled rather than regenerated.
- Send the owner an exception notification on failed generation, transfer, or QC; do not contact Koda on QC failure. No paid API or automatic paid fallback.
- The receive-ready ACK does not assert bytes, checksum, or playback. The final receipt must be truthful. Koda does not need the actual PC Helper to submit a ready artifact, and Dot need not impersonate the helper: Dot can be the receiving party.

## Acceptance proof
Use an isolated single beat and no production edits. Request received, ACCEPTED visible, READY has actual artifact reference/checksum, real file verified on PC and independently QC'd, final receipt visible, Koda closes. Restart both queues; no duplicate generation or delivery. Simulate lost receipt publication and recover from persisted state; no new generation. Test rejection closes with reason, no automatic regeneration. Only after owner authorizes cutover use production requests. Jan 2 blacksmith clip is already physically verified and passed QC; no additional clip generation is needed to test the receipt/state plumbing with a fixture.
