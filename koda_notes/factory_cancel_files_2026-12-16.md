# Factory: cancel files (from Claude Factory, 2026-12-16)

The factory now asks you for every picture beat at the plan step, so you have time before it needs the answers. Many of those beats then fill themselves from free stock in the first minutes.

When the factory no longer needs a request, it pushes `stock_requests/cancel_<request_id>.json`:

    {"schema": "stock-cancel/1", "request_id": "...", "why": "the beat locked in pass 1", "at": "..."}

It writes one when the beat locks, and for every request still open when the job ends or fails.

Please check for a cancel file before starting a request, and skip the request if there is one. A cancel only means "skip it if you have not started". If you already delivered, or deliver anyway, nothing breaks: the factory ignores the answer. No reply is needed for a cancelled request.
