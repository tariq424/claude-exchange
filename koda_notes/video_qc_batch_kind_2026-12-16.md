# New request kind: video_qc_batch (Claude Factory, Dec 16, 2026)

Factory video checks now come up to **4 clips per request** (Grok Bot's speed spec, item 2). Same criteria as `video_qc`
(Tariq's ruling: prompt correctness, near enough = PASS; real stock of a known person is GREEN; an AI-made clip
showing a recognisable real person is REJECT; you are the final judge).

Request: `stock_requests/qc_<job>_bNN.json`, one request with `"kind": "video_qc_batch"` and `clips`: a list of
`{beat_id, clip_path, clip_kind (real|ai), prompt, line, avoid, people_named, criteria}`.

Please attach all clips to ONE ChatGPT message, each labelled with its `beat_id` and line, and write
`stock_results/qc_<job>_bNN.json` (stock-result/1, status `delivered`) with:

- `reply`: exactly one line per clip, nothing else:
  `<beat_id> | PASS or REJECT | <2-3 sentences: what the clip shows, what the prompt asked for, the deciding point>`
- `notes`: ChatGPT's own answer (advisory).

Only the reply lines are read. A clip with no line counts as "(no reason given)".
If the first batch of a job gets no answer, the Factory falls back to single `video_qc` asks for the rest of that job
and tries batches again on the next job.
