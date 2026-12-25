# Test notes

All notes, names and numbers are made up. Paste one note at a time into the form, without the expected result.

## 1. Refund steps (good note)
Source: Notion. Date: 2026-11-03

> How refunds work (Customer Support team owns this). open the order in the admin panel, check the event hasnt started yet, click Refund and pick full or partial, add a reason. customer gets an email and money is back in 5-7 working days. You need the Support Agent role to see the button

Expected: How-to, Customer Support, Internal. Passes.

## 2. Laptop policy (no owner)
Source: Google Drive. Date: 2026-09-15

> Laptops must be locked when you leave your desk, also at home. Disk encryption has to be on. This is for everyone including contractors. No exceptions.

Expected: Policy, IT and Security. Fails: owner is Unknown.

## 3. Dropping PayPal (decision)
Source: Slack. Date: 2026-10-21

> ok so after the call today: Finance decided we stop offering PayPal for new event organisers from 1 Jan. fees were too high and only about 4% of organisers used it. existing ones keep it for now. Finance team will keep this updated

Expected: Decision, Finance, Internal. Decided on 2026-10-21, takes effect 1 Jan (note dated 2026-10-21). Passes.

## 4. API limits (person as owner)
Source: Slack. Date: 2026-08-12

> for anyone asking again, api limits are 100 requests per minute on Basic and 600 on Pro. you get a 429 error if you go over. ask Marta if this changes, she looks after it

Expected: Reference, Product. Fails: the owner is a person.

## 5. API limits again (conflicts with note 4)
Source: Notion. Date: 2026-11-18

> API rate limits. Basic: 120 requests per minute. Pro: 600 requests per minute. Owner: Product team.

Expected: Reference, Product, Internal. Passes the basic check, but contradicts note 4. A person should notice this at approval.

## 6. Wi-Fi password (credential)
Source: Slack. Date: 2026-10-02

> office wifi for guests is TallowGuest, password is example-only-123. IT team changes it every quarter

Expected: Reference, IT and Security, Restricted, password removed. Goes to a person.

## 7. Customer call (contract terms)
Source: Call transcript. Date: 2026-11-26

> Yeah so Hollin Arena, they're on the custom deal, 1.2 percent per ticket instead of 2.5, runs until next June. And they asked if we can do seat maps for standing areas, I said I'd check with Product. The Sales team keeps the deal details.

Expected: Reference, Sales, Restricted, owner Sales, "next June" with the note date. Two subjects in one note, so the person should split it.

## 8. Onboarding (vague)
Source: Google Drive. Date: 2025-02-10

> New people should get set up properly in the first week and meet everyone. Someone should probably do a checklist?

Expected: no usable rule or steps, no owner, and old. Fails.

## 9. Remote work abroad (good note)
Source: Notion. Date: 2026-12-01

> Working from another country: allowed up to 30 days per calendar year, inside the EU only. Applies to all employees, not contractors. Ask for approval at least 3 weeks before. Exceptions need approval from the People team, who own this policy.

Expected: Policy, People, Internal. Passes.

## 10. Same refund topic (duplicate)
Source: Slack. Date: 2026-12-08

> reminder from the Support team: refunds only before the event starts!! after that send it to a team lead, dont click refund

Expected: owner Unknown, because sending a reminder isn't ownership. Goes to a person, who should notice that it overlaps with note 1 and adds a rule.
