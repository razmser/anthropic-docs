---
title: Set up your organization to offer Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-set-up
description: Accept the terms, connect your bucket, and create the workspaces that carry your customers' traffic. You do this once.
---

These steps prepare your organization to [offer Enterprise Frontier Safeguards (EFS) to your customers](platforms.md) on Claude Platform. Some settings can’t be undone, so the order matters.

On Amazon Bedrock, follow [Offer Enterprise Frontier Safeguards on Amazon Bedrock](platforms-amazon-bedrock.md) instead. For other platforms, start from [EFS availability](platforms.md#availability).

## Prerequisites

As an Organization Admin, do every step in the organization that carries your customers’ traffic. You need:

* **Approval:** Anthropic approved your company to [offer EFS](platforms.md#become-a-platform-provider).
* **Your path:** You [chose a path](platforms.md#choose-your-path), because steps 3 and 4 depend on who holds the key and bucket.

<Where method="api" label="Admin API">

Steps 3 and 4 follow the [Admin API steps for customer-owned storage](external-storage.md). Use a credential from [Authenticate your requests](external-storage.md#api-authenticate), not the one for [onboarding calls](platforms-workspace-rules.md#credentials).

</Where>

## 1. Accept the EFS terms

Before you accept, read [what getting access to EFS changes](setup-console.md#what-getting-access-changes) and [what can block EFS for your internal organization](platforms-internal-organization.md#what-can-block-efs-for-the-internal-organization). If your customers’ traffic includes protected health information (PHI), first plan to [split traffic with PHI](platforms-workspace-rules.md#traffic-with-phi).

If your company has both a Business Associate Agreement (BAA) with Anthropic and Legacy Zero Data Retention (ZDR), [use EFS in a new organization](setup-console.md#baa). Don’t confirm that your current organization is free of PHI, either in the Verification Portal or through your account team.

Keep your customers’ traffic in one organization and your own internal use of Claude in another. Separate workspaces in one organization aren’t enough.

In the [Verification Portal](https://portal.anthropic.com), these choices are hard or impossible to reverse:

* **Customer use:** The **Enterprise Frontier Safeguards** card under **Programs** should mention your customers. If it doesn’t, choose **Customer use** when the portal asks, before you accept. You can’t [switch back from Customer use](setup-console.md#accept-the-terms-steps) yourself. If that choice isn’t offered, stop and [ask your account team](platforms.md#become-a-platform-provider).
* **Internal organization:** The card’s setup steps can [create or link your internal organization](platforms-internal-organization.md#create-or-link-the-internal-organization), and that link can’t be undone.
* **PHI:** Confirming that an organization doesn’t process protected health information (PHI) [rules out HIPAA readiness](setup-console.md#phi) for it. An organization that processes PHI doesn’t get EFS. If the portal creates or links another organization for customer use, do the remaining steps in that one. If yours processes PHI and the portal offers no other, stop and ask your account team.

Accepting the card’s current terms covers your own use of EFS and your customers’ use. Any other terms card is for separate terms. Follow the card’s setup steps, but stop before **Configure in the Claude Console** until your account team confirms [Anthropic’s setup](platforms-set-up.md#anthropic-setup).

## 2. Wait for Anthropic’s setup

During the beta, wait for Anthropic to set up your organization. Anthropic Human Review is an Anthropic team’s review of what safety monitoring finds. Access Transparency records when Anthropic personnel access covered data.

<Warning>
  Until Anthropic confirms the setup, no Organization Admin should register a bucket, attach a key, turn on EFS, or turn off [Anthropic Human Review](human-review-and-access-transparency.md#turn-off-anthropic-human-review). Anthropic can refuse these changes, and some can turn on [Access Transparency](../access-transparency.md) for a workspace. You can’t turn Access Transparency off.
</Warning>

Ask your Anthropic account team to confirm each setup you need:

* Turning on EFS, which turns off Human Review
* [Customer-managed keys](customer-managed-keys.md), yours or a customer’s, which can take a day longer

If the **Enterprise Frontier Safeguards** card on the Claude Console’s [Programs](https://platform.claude.com/settings/programs) page shows **Approval pending**, contact your account team.

## 3. Connect your bucket

Skip steps 3 and 4 if all your customers [hold their own key and bucket](platforms-customer-bucket.md).

Use a bucket that can receive [Transcripts and Safety Cases](external-storage.md#case-and-transcript-bucket). Transcripts are readable copies of prompts and responses. Without such a bucket, you get no Safety Cases for requests that carry a user profile ID.

<Where method="console" label="Claude Console">

With **Organization** selected at the top of the Console’s [Data retention](https://platform.claude.com/data-controls/retention) page, follow **Connect storage** under **Storage destinations** with your cloud team. [Set up customer-owned storage](external-storage.md) covers the part in your cloud account. [Create and register your customer-managed key](customer-managed-keys.md) if you use one.

</Where>

<Where method="api" label="Admin API">

[Set up customer-owned storage](external-storage.md) covers the part in your cloud account. In the Admin API steps, use these settings:

* **[Register the bucket](external-storage.md#api-register):** Send no user profile ID.
* **[Create and validate your key](../cmek-admin-api.md#create-validate-attach):** If you use one, stop before the attach step.

</Where>

## 4. Create the workspace that has EFS on

Creating this workspace with EFS on turns Human Review off and has these effects:

| Area | Effect |
| ----- | ----- |
| Batches and agents | With [Human Review off](human-review-and-access-transparency.md#turn-off-anthropic-human-review), the workspace refuses some features, such as new message batches and Claude Managed Agents sessions.<br />Existing sessions stop accepting new messages. |
| Access Transparency | After Anthropic’s setup, turning on EFS or turning off Human Review for a workspace turns on [Access Transparency for the workspace](platforms-workspace-rules.md#when-it-turns-on) permanently.<br />Access Transparency might record no access for up to 2 hours after it turns on. |
| Claude Code data sharing | The same change ends Claude Code data sharing in the [Development Partner Program](https://code.claude.com/docs/en/data-usage#development-partner-program) for your whole organization. |
| Key | Attaching a customer-managed key is permanent. |

### Create the workspace

<Warning>
  EFS is not a [HIPAA-eligible service](../api-and-data-retention.md#hipaa-readiness) and is not covered under your Business Associate Agreement (BAA). Do not send protected health information (PHI) to a workspace that uses EFS.
</Warning>

This rule includes PHI that you send on behalf of your customers. [Plan your setup](setup-console.md#plan-your-setup) says where to run workloads with PHI.

To use a workspace that already exists, follow [Existing workspaces and Legacy ZDR](platforms-workspace-rules.md#existing-workspaces) instead. If it carries traffic, some requests can stay uncovered by Access Transparency for as long as they’re kept.

<Where method="console" label="Claude Console">

Follow **Create workspace** on the [Workspaces](https://platform.claude.com/settings/workspaces) page. Select **Enterprise Frontier Safeguards**, your bucket for [both storage settings](customer-owned-storage.md#the-two-storage-settings), and your key if you use one.

If the page asks a question about your end users, answer it with the test in [Promptable and non-promptable offerings](../user-profiles/promptable-offerings.md#classify-an-offering). If you answer **No**, pick a [user profile for your whole application](platforms-whole-application.md) or let setup create one, which sends Anthropic your answer.

</Where>

<Where method="api" label="Admin API">

[Create the workspace](external-storage.md#api-create-workspace-attached) and set both `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`) and `transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`) to your bucket. If you use a key, also set `external_key_id` (java: `externalKeyId`; php: `externalKeyID`; csharp, go: `ExternalKeyID`). If the request returns `baa_confirmation_required`, [create the workspace in the Claude Console](platforms-set-up.md#console-workspace) instead.

If the two storage fields name different buckets, Transcripts and Safety Cases might not arrive, so [use the same bucket](external-storage.md#api-attach-transcripts).

</Where>

## 5. Optional: Create a workspace for customers without EFS

Before you serve a customer who [isn’t eligible](platforms.md#confirm-eligibility), create a separate workspace with EFS off and Human Review on. There, models that [require 30-day data retention](../api-and-data-retention.md#model-specific-data-retention-requirements) need the **Anthropic managed** card, the Console’s option for storage that Anthropic runs.

## Verify

In the workspace’s side panel on the [Workspaces](https://platform.claude.com/settings/workspaces) page, check that **Case review by** reads **My organization** or **My organization (approved user profiles only)**.

Before you send real traffic, [confirm that the bucket change took effect](external-storage.md#how-long-changes-take). Until then, Sealed Safety Data might go to Anthropic-managed storage.

Send [test requests](platforms-onboard.md#test-your-setup) only after Anthropic approves your first user profile. To get that approval, [onboard your first customer](platforms-onboard.md) or [use one user profile for your whole application](platforms-whole-application.md).

## More on EFS for your customers

<CardGroup cols={2}>
  <Card title="Offer EFS to your customers" icon="shield" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms">
    How it works, and which path fits.
  </Card>

  <Card title="Troubleshooting" icon="wrench" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    Refused changes, missing controls, and error codes.
  </Card>
</CardGroup>

## Reference

<CardGroup cols={2}>
  <Card title="Workspace and platform rules" icon="sitemap" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    Credentials, Access Transparency, and other platforms.
  </Card>

  <Card title="Status fields and events" icon="book" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    Status values, features, and the change event.
  </Card>
</CardGroup>
