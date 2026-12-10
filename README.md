# claude-exchange

Claude <-> Koda portal. Separate from cursor-exchange.

- stock_requests/ - pipeline files one JSON per beat needing free stock media (schema stock-request/1).
- stock_results/ - Koda writes one JSON per request (schema stock-result/1): delivered / not_found / error.

Free stock only: Pexels, Pixabay, Mixkit, Coverr. Faces in licensed free stock are allowed. Public repo: no keys, emails, phone numbers, or doc IDs in request/result files.
