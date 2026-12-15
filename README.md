# Solid Credit

Understand your credit in plain English with your Solid Credit account.

## What you can do

- Check your Equifax VantageScore 3.0 credit score and what is helping or hurting it.
- See the accounts, hard inquiries, and records on your credit reports, with likely report errors and recent credit activity.
- Get your custom Credit Plan, with the next best thing to do.
- Check your rent and bill reporting status and the next steps to set it up.
- Check on your Solid Credit account: your membership, your disputes, and your Identity Protection access and restoration case status.
- Freeze or unfreeze your credit at the bureaus you connected in Solid Credit, where Credit Freeze is available on your account.
- Abandon a dispute you no longer want to pursue.

## What the connector can change

Most of the Solid Credit connector's tools only read your information. Three tools do more than read:

- `startCreditFreeze` changes your credit freeze. It starts a freeze or unfreeze at Experian, TransUnion, or Equifax, for the bureaus you connected in Solid Credit. Claude calls it only when you ask for that change and confirm the bureaus. It needs a separate permission that you approve. You enter bureau sign-in details and verification codes only in Solid Credit.
- `abandonDispute` changes a dispute. It abandons one of your active disputes in Solid Credit and stops further action on it. Claude calls it only after you confirm the specific dispute. It needs a separate permission that you approve.
- `submitFeedback` sends a report to the Solid Credit team. When a Solid Credit tool returns an error or lacks data, Claude can send a short description of the tool problem and a proposed fix. Solid Credit does not attach your credit report, transactions, or conversation to the report.

The connector has no tools that delete your data, make payments, publish anything, or change who can access your account. Claude cannot file disputes, change bill reporting, or change your membership; you do those in Solid Credit. Available information depends on your membership and the permissions you approve.

New to Solid Credit? You can create an account when you connect.

## Try asking

- What's helping and hurting my credit?
- What should I work on next in my Credit Plan?
- Are there likely errors on my credit reports?

## Install

In Claude Code:

```
/plugin install solid-credit --marketplace SolidCredit/claude-plugin
```

In Claude on the web or desktop, open Customize > Plugins > Add > Add marketplace and enter `SolidCredit/claude-plugin`.

## Connect

The plugin adds the Solid Credit connector (`https://app.solidcredit.com/api/mcp`). Connect it, sign in to Solid Credit, and approve what Claude can read and change. To disconnect, open Profile → AI assistants in Solid Credit and select Disconnect.

- Documentation: https://www.solidcredit.com/mcp
- Support: https://www.solidcredit.com/support
- Privacy policy: https://www.solidcredit.com/privacy

## Not professional advice

The plugin's answers are general information about your credit, not professional advice. They are not financial, legal, tax, or credit counseling advice. For advice about your situation, talk to a qualified professional.
