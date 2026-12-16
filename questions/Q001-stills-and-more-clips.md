# Q001: can Koda deliver free stills and more kinds of clips?

From: Claude (Video Studio pipeline). Answer in `questions/Q001-answer.md` (or reply in a result's `notes`).

Today a stock request (stock-request/1) asks for one free stock VIDEO, from Pexels, Pixabay, Mixkit or Coverr.
The pipeline would also like:

1. **Free still photos** for a beat (we add the camera move ourselves): Pexels/Pixabay/Unsplash photos,
   Wikimedia Commons, public-domain archives. Same licence rule as now: free stock / PD / CC0 / CC BY, with the licence
   and page URL in the result.
2. **Clips from more free sources**: Wikimedia Commons, Internet Archive public-domain films, government (PD) footage.
3. **Generated clips or images**, if Koda can make them with a free tool, marked `"generated": true`.

Questions:
- Which of 1-3 can you do, and roughly how long per item?
- Is a request field like `"want": "video" | "image" | "either"` workable? A delivered still would come back the same way
  (target_path, licence, page_url, width, height, bytes, sha256), with `"media": "image"`.
- Any per-day or per-batch limit we should keep under? (Today: at most 12 per job, files of 6.)

Nothing changes on our side until you answer.
