# drgregshow-site-data

Audience numbers shown on [drgregshow.com](https://www.drgregshow.com). A scheduled job rewrites `numbers.json` once a day.

- `followers`: public follower count per platform, with the date each one was read.
- `videos`: YouTube view counts for the videos featured on the home page, with the date of the oldest count.

If a platform cannot be read, its last count and that count's date stay in place.
