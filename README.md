# Set up an AI intake workflow for team knowledge in n8n

This guide shows you how to import, configure and test an n8n workflow that turns messy notes into structured knowledge base entries. Claude structures each note, fixed rules check the result, and a person approves it before it counts as knowledge.

It's written for administrators and technical writers who know the basics of n8n.

> [!NOTE]
> Tallowbrook, the company in the examples, is made up. So are all the notes.

![The workflow in n8n, from the Submit a note form to the Show result page](workflow.png)

## How it works

| Step | What it does |
|---|---|
| **Submit a note** | Collects the note, its source and its date in a form |
| **Structure with AI** | Sends the note to Claude, which returns a title, type, topic, owner, summary, body and sensitivity |
| **Check against standard** | Tests the entry against the [content standard](content-standard.md) and calculates the review date |
| **Passed?** | Sends valid entries to a reviewer, and skips the review for the rest |
| **Review entry** | Shows the entry to a person, who approves or rejects it |
| **Set status** | Marks the entry as Approved, Rejected or Needs fixing |
| **Save to company brain** | Stores the entry in a data table |
| **Show result** | Shows the status, and the reason if the entry wasn't approved |

The AI never decides whether an entry is good enough. It structures text, which it does well. Rules that must give the same result every time, such as valid owners and review dates, are in code.

## Before you start

You need:

- An n8n instance where you can create workflows and data tables
- An Anthropic API key, or Gateway credits on n8n Cloud
- [`workflow.json`](workflow.json) and [`data-table.csv`](data-table.csv) from this repository

## Set up the workflow

### 1. Create the data table

1. In your n8n project, select the **Data tables** tab.
2. Select **Create Data table** from the split button in the top right corner.
3. Name the table `company_brain`.
4. Select **Import CSV** and upload `data-table.csv`.

The file contains only the column names. If your n8n version doesn't accept it, select **From scratch** and add these 13 text columns: `title`, `type`, `topic`, `owner`, `summary`, `body`, `sensitivity`, `source`, `note_date`, `review_date`, `problems`, `status`, `reviewer_note`.

### 2. Import the workflow

1. Create an empty workflow.
2. Open the workflow menu in the canvas header and select **Import JSON**.
3. Choose `workflow.json`.

### 3. Connect Claude

The workflow has two **Anthropic Chat Model** nodes. The first structures the note. The second repairs the answer if its format is broken.

In both nodes, select your Anthropic credential. On n8n Cloud, you can select **Use Gateway credits** instead.

### 4. Connect the data table

Open **Save to company brain** and select the `company_brain` table. The columns are matched by name, so you don't need to map them.

## Test the workflow

Test with one note that should pass and one that shouldn't. You'll find eight more in [test-notes.md](test-notes.md).

1. Select **Execute Workflow**. n8n opens the form.
2. Submit this note with the source **Notion** and the date `2026-12-01`:

   ```text
   Working from another country: allowed up to 30 days per calendar year, inside the EU only. Applies to all employees, not contractors. Ask for approval at least 3 weeks before. Exceptions need approval from the People team, who own this policy.
   ```

3. On the review page, check that the entry is a **Policy**, owned by **People**, with the review date `2027-06-01`.
4. Select **Approve** and submit the page.

   The closing page shows **Approved**, and the entry appears in the data table.

5. Run the workflow again with the source **Slack** and the date `2026-08-12`:

   ```text
   for anyone asking again, api limits are 100 requests per minute on Basic and 600 on Pro. you get a 429 error if you go over. ask Marta if this changes, she looks after it
   ```

   This time, there's no review page. The closing page shows **Needs fixing**, because the owner is a person and the standard requires a team.

## Why an entry needs fixing

The closing page and the `problems` column name every rule that failed.

| Message | Cause | What to do |
|---|---|---|
| `owner is missing or Unknown` | The note doesn't say who owns the information | Find the owner and add it to the note |
| `owner is not a team on the list` | The note names a person or an unknown team | Name the team that is responsible |
| `Restricted: a person must decide who may see it` | The note contains personal data, credentials, salaries or contract terms | Decide who may see it, and store it elsewhere if needed |
| `note date must be a real date written as YYYY-MM-DD` | The date has another format or doesn't exist | Enter it as `2026-12-01` |
| `note date is in the future` | The day and month may be swapped | Correct the date |

## What testing changed

I tested the workflow with 10 difficult notes. Four problems changed the design:

- **A password was copied into an entry.** The prompt now replaces credentials with `[credential removed]`.
- **"Next June" had no year.** Relative dates now keep the note date next to them.
- **A reminder was taken as ownership.** The standard now says that sending a message doesn't make a team the owner.
- **Days and months were swapped.** The date picker followed the browser's language, so the date is now typed in one fixed format.

## Known limits

- The original note, including any password in it, reaches the AI model before the password is removed. Don't submit real credentials.
- The workflow doesn't detect duplicates or contradictions between entries. The reviewer has to notice them.
- The person who submits a note also sees the review page, so there's no separate reviewer yet.
- The form handles one note at a time.

## About this project

This is a personal project, built and documented with Claude. I assembled and tested the workflow in n8n, and reviewed the guide.
