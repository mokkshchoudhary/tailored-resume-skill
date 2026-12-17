# Country formats

Pick the row for the country the job is in, except for Gulf jobs at companies headquartered outside the Gulf: those use the headquarters country's row (see `SKILL.md`, Research the company). Set `paper`, `sectionOrder` and `maxPages` (the top of the row's length) in `resume.json` from it. For a remote job, use the employer's country. If the job lists several countries, use the first. Anywhere not listed uses the Default row.

Rules written in the person's profile override this table (for example a one-page limit or a fixed section order).

`sectionOrder` lists the four sections that follow the Summary. The standard order is:

`["Skills", "Experience", "Projects", "Education"]`

Recruiters at most employers read the summary and the latest role first. For someone with about 2 or more years of work, education is mostly a checkbox, so it goes last. **Students and people with under about 1 year of work** put Education straight after the Summary in every country: `["Education", "Skills", "Experience", "Projects"]`.

| Country | Paper | Length | sectionOrder | Spelling | Notes |
| --- | --- | --- | --- | --- | --- |
| United Kingdom, Ireland | `a4` | 1-2 pages | standard | British | Called a CV. Add a right-to-work line only when the job asks about it. |
| Germany, Austria, Switzerland | `a4` | 1-2 pages | `["Skills", "Experience", "Education", "Projects"]` | British or the posting's | Degrees count for more here, so Education comes before Projects. A photo and date of birth were once standard; they are optional now, and this skill leaves them out. List spoken languages with levels when the profile has them. |
| Netherlands, Nordics, rest of the EU | `a4` | 1-2 pages | standard | British | English is fine unless the posting is in the local language. Add spoken languages when the profile has them. |
| United States | `letter` | 1 page, 2 for 10+ years | standard | American | Never a photo, date of birth, nationality or marital status. |
| Canada | `letter` | 1-2 pages | standard | Match the posting | Same personal-data rules as the US. |
| India | `a4` | 1-2 pages | standard | British | Skills near the top is expected here. Leave out date of birth, marital status and the declaration line older Indian CVs carry. |
| UAE, Qatar, Saudi Arabia, Kuwait, Bahrain, Oman | `a4` | 2 pages; 3 for senior (about 8+ years) or highly technical roles | standard | British | See Gulf rules below. |
| Australia, New Zealand | `a4` | 2 pages | standard | British | Two pages is normal even mid-career. |
| Singapore | `a4` | 1-2 pages | standard | British | |
| Default | `a4` | 1-2 pages | standard | Match the posting | |

## Gulf rules

- **Length.** Two pages is the norm. Set `maxPages: 3` only when the person is senior (about 8+ years) or the role is highly technical, and the profile has enough relevant material to fill the third page with substance. Many recruiters stop at page two, so the strongest material still goes on the first two.
- **Details line.** Gulf recruiters expect nationality, visa status and notice period or availability near the top, because hiring from abroad means visa paperwork. Put them in `candidate.details`, for example `Nationality: Indian | Visa: sponsorship required | Availability: immediate`. Each value must be stated in the profile; leave out any it does not record.
- **Voice.** Gulf readers respond to confident, achievement-first resumes. Open the summary with the biggest result, not the job title. Lead every role and project with its strongest result. Use the boldest verb the fact supports (led, architected, owned, drove). Confidence comes from how facts are shown, never from bigger facts: titles, team sizes, durations and numbers stay exactly as the profile states them.
- **Photo, date of birth, marital status.** Common in Gulf CVs but not required, and this skill's layout has no photo. Leave them out, and say in the final note that the person can add a photo where an application form asks for one.

## Everywhere

No photo, no date of birth or age, no marital status, gender, religion or national ID number in the resume itself. The Gulf details line above is the only exception for nationality and visa status.
