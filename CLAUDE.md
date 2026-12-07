# Working notes for Claude

## Weekly Instagram stories for Friends of Medicine

Every time Ivanna asks for weekly stories:

1. **Ask first, before designing anything:** "Hey, are there any important events going on? Anything that we're trying to sell or highlight? Maybe we should try exploring new ideas?"
2. Build the 7 day weekly series (Mon to-do list, Tech Tuesday, Wellness Wednesday, Unwind Thursday, Founders Friday, Saturday prescription, Sunday reset) plus any event or holiday stories.
   Templates: `social/stories/weekly/weekly.html`, event flyer style: `social/stories/event-thanksgiving/event.html`.
   Quotes: `social/stories/weekly/QUOTE_BANK.md`. Posting times: 10 AM ET for the series, 6 PM ET for promos (Metricool best times).
3. Mark every story that needs an Instagram link sticker; those have to be posted by hand.
4. Render animated videos only (no stills). **Review happens in Google Drive** (the review page did not work for Ivanna and Andre):
   one folder per week, videos named `NN Day Mon DD, time, Title.mp4`, plus a READ ME with the plan, the reasoning and
   which stories need stickers posted by hand. Drive can't overwrite a file, so a fix is uploaded as `(FINAL)` and the old
   copy must be deleted. The older review page, kept for reference only:
   (`social/stories/review/review.html`, published as an artifact with the `db` capability): one story at a time,
   Good to post / Needs changes, plus notes. The page carries the short plan and the reasoning, so Ivanna only
   needs one line to send Andre with the link.
   **Two step review:** Ivanna reviews first. Apply her notes, republish to the same link (changed stories get a new
   id, like `W1_08v2`, so old answers don't carry over), then remind her to share the page with Andre so he can
   answer. A story is ready only when both have approved it.
5. When Andre is done, read both answers from the page's `reviews` collection, then schedule every approved story in
   Metricool (Friends of Medicine brand, Instagram STORY, media from the public GitHub raw URL):
   no link sticker = autoPublish true; needs link = autoPublish false (Metricool pushes a reminder to her phone).
   Tell Ivanna which stories need changes and which she must post by hand.

Style rules: no "DM us" calls to action (DMs are not monitored); use email info@friendsofmed.com, the portal or a link.
Exception, invite only events (for example Nolcha Shows' Under the Stars): never share the event link (André's rule, the link goes out
through the portal system). The story button is "REQUEST AN INVITE" with the line "Invite only. DM for more info." on every
invite story. Always credit the host when the event is a partner's (for example "Nolcha Shows' Under the Stars"); we are official partners.
Facts and quotes: never invent. Events, dates, venues and numbers come from our Instagram (scrape @friends_of_medicine) or from Ivanna.
Every quote is a real line from one of our reels, attributed to the person who said it (check the transcript and tagged accounts);
anything we wrote ourselves is labeled as ours (for example "A clue from Friends of Medicine") and never put in quotation marks.
Founders Friday quotes come from founders only. Don't reuse a quote or a template that ran in the last few weeks.
Keep text inside the Instagram story safe area (250px top and bottom on 1080x1920).
