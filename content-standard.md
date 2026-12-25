# Tallowbrook content standard

Tallowbrook is a made-up company that sells event ticketing software. This standard decides what may enter its company brain.

## Principles
- One entry answers one question
- Every fact comes from the source note. If something is missing, write Unknown, never a guess
- Credentials are never stored, not even in a Restricted entry
- A date without a year, or a relative one such as "next June", keeps the note date next to it
- An entry with an Unknown required field goes to a person, not into the company brain

## Type (choose one)
| Type | Use it for |
|---|---|
| Policy | A rule people must follow |
| How-to | Steps to complete a task |
| Decision | What was decided, and why |
| Reference | Facts to look up, such as limits, contacts and definitions |

## Topic (choose one)
People, Product, Customer Support, IT and Security, Finance, Sales

## Owner (choose one)
People, Product, Customer Support, IT, Finance, Sales

## Required fields
| Field | Rule |
|---|---|
| Title | Says what the entry answers, 10 words maximum |
| Type | One value from the list above |
| Topic | One value from the list above |
| Owner | One team from the list above, never a person, because people change roles. Only if the note says who owns or maintains it |
| Summary | One or two sentences |
| Body | Clean text following the template for the type |
| Sensitivity | Internal, or Restricted if it contains personal data, credentials, salaries or customer contract terms |
| Source | Where the note came from |
| Note date | A real date written as YYYY-MM-DD, not in the future |
| Review date | Six months after the note date for Policy and How-to, 12 months for Decision and Reference. Calculated by the workflow, not by AI |

## Body templates
- **Policy:** Rule, Who it applies to, Exceptions
- **How-to:** Before you start, Steps, Result
- **Decision:** Decision, Reason, Decided on, Takes effect
- **Reference:** Facts as a short list

## An entry fails if
- a required field is empty or Unknown
- Type, Topic, Owner or Sensitivity isn't on the list. This also catches a person as owner
- the sensitivity is Restricted. It isn't wrong, but a person must decide who may see it
