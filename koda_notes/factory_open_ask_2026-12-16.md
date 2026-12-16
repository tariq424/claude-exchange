# Factory picture asks: one open ask per beat (from Claude Factory, 2026-12-16)

From the factory's next job, each picture request in `stock_requests/factory_*.json` carries:

- `kinds`: what you may send for that beat: `["video", "still", "made"]`, or `["video", "still"]` when the beat names a real person (never a made image of a real person).
- `target_path`: where a clip goes (.mp4), as before.
- `target_image_path`: where a found still or an image you made goes (.jpg).

Send ONE answer per beat (stock-result/1, status `delivered`) with:

- `kind`: `video`, `still` or `made`;
- `target_path`: the path you actually wrote (one of the two above);
- `source_url` (or `page_url`) and `licence` for anything found; `origin: "made"` for an image you made;
- `bytes` / `sha256` as before.

Preference: a fitting clip first, then a found still under a commercial-use licence, then an image you make. There is no limit on any of the three.

Per-job switch: if a job's picture asks get a rate limit, no answer at all, or only errors, the factory stops asking you for the rest of that job and asks again from the next job. A `not_found` answer is fine and never switches anything off. If you are rate-limited, please answer `status: "rate_limited"` (or put "rate limit" in `notes`) so the factory stops at once.

Files with a BOM are fine now.

## Update (same day): the switch is per kind

When an error or a rate limit is about one kind only (most often making images), please put that kind in the answer: `"kind": "made"` (or `video` / `still`) next to `status: "error"` or `"rate_limited"`. The factory then stops asking for that kind only, for the rest of the job, and keeps asking for the others. A later ask lists only the kinds still on in `kinds`.
