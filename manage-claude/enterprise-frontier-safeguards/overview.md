---
title: Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview
description: Zero Data Retention (ZDR) for eligible organizations that use Claude's most capable models, with Sealed Safety Data in your own cloud account.
---

<Warning>
  Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).
</Warning>

Enterprise Frontier Safeguards (EFS) is [Zero Data Retention (ZDR)](../api-and-data-retention.md) for eligible organizations that use [Claude’s most capable models](../api-and-data-retention.md#model-specific-data-retention-requirements), such as Claude Fable 5.2. Anthropic doesn’t retain your prompts and responses. [Sealed Safety Data](faq.md#glossary) is written to storage that you own. EFS requires your own bucket. A workspace on [Anthropic-managed storage](faq.md#glossary) isn’t on EFS, because Anthropic stores encrypted copies of that workspace’s prompts and responses.

Use EFS when you want Claude’s most capable models but need to keep your Sealed Safety Data in your own cloud account. With EFS, people at your organization, not reviewers at Anthropic, review [Safety Cases](flagged-cases.md). EFS includes both:

* [Customer-owned storage](customer-owned-storage.md): A bucket that receives your Sealed Safety Data (prompts, responses, and model reasoning, encrypted in Anthropic’s format). Your team can’t read Sealed Safety Data, even in your own bucket.
* [Your team reviews Safety Cases](flagged-cases.md): Anthropic Human Review is always off, so your own team reviews flagged cases that automated safety monitoring finds.

<Frame>
  ![EFS, Anthropic managed, and Legacy ZDR compared. Enterprise Data Controls covers review and the key on Anthropic managed.](https://platform.claude.com/docs/images/efs-how-it-works-enterprise-data-controls.svg)

  * The three cards
    * Enterprise Frontier Safeguards
      * ZDR
    * Anthropic managed
      * Default
    * Legacy ZDR
  * How the cards differ
    * Models
      * Claude's most capable models
      * Claude's most capable models
      * Limited model and capability access
    * Checked by
      * Automated safety monitoring, run by Anthropic
      * Automated safety monitoring, run by Anthropic
      * No automated safety monitoring
    * Sealed Safety Data Stored in
      * Your bucket In your cloud account
      * Anthropic-managed storage
      * Not retained
    * Who reviews Safety Cases
      * Your team
      * Enterprise Data Controls
      * A small, specialized team at Anthropic or your team
    * Encrypted using
      * Your key (Recommended) or Anthropic-managed key
      * Anthropic-managed key or your key
</Frame>

Anthropic doesn’t charge for EFS, and EFS doesn’t change model behavior, API pricing, or rate limits. Your cloud provider bills you for your storage as usual, including reads, writes, and data egress.

EFS covers requests to the Messages API in a workspace configured for EFS regardless of model. It does not cover data that Claude Platform features store for their own use, even within a Messages API request. Examples are code execution containers, Files API uploads, Batch API results, and Claude Managed Agents sessions. See [Data and retention](faq.md#data-and-retention) in the FAQ.

<Warning>
  EFS is not a [HIPAA-eligible service](../api-and-data-retention.md#hipaa-readiness) and is not covered under your Business Associate Agreement (BAA). Do not send protected health information (PHI) to a workspace that uses EFS.
</Warning>

## Get access

On Claude Platform, accepting the terms gives access to EFS only to organizations that [don’t process protected health information (PHI)](setup-console.md#phi). A Business Associate Agreement (BAA) with Anthropic doesn’t change that. With one, EFS is not currently available on Claude Models on Google Cloud (Google managed) or Amazon Bedrock.

If your company has both a Business Associate Agreement (BAA) with Anthropic and Legacy Zero Data Retention (ZDR), [use EFS in a new organization](setup-console.md#baa). Don’t confirm that your current organization is free of PHI, either in the Verification Portal or through your account team.

To get EFS for your organization’s own use, follow these steps:

1. If the [Programs](https://platform.claude.com/settings/programs) page in the Claude Console doesn’t show **Enterprise Frontier Safeguards**, [apply for Enterprise Frontier Safeguards](apply.md).
2. Once Anthropic confirms that your organization is eligible, an Organization Admin accepts the terms from the [Programs](https://platform.claude.com/settings/programs) page in the Claude Console.
3. To set up EFS, follow the [EFS setup guide for your platform](setup-console.md).

On [Claude Models on Google Cloud (Google managed)](setup-google-cloud-agent-platform.md), you get access through your Anthropic account team.

On Amazon Bedrock, you get access through AWS. See [Enterprise Frontier Safeguards on Amazon Bedrock](setup-amazon-bedrock.md).

To offer EFS to your own customers, start with [Offer Enterprise Frontier Safeguards to your customers](platforms.md).

## On Claude Platform, EFS applies to a whole workspace

Once EFS takes effect for a workspace, it applies to every request to every model in that workspace, including models that don’t require data retention.

To use EFS for only some traffic, use separate workspaces. The [Developer API key](../workspaces.md#api-keys-and-resource-scoping) or workspace ID that you send determines which workspace a request uses. A new workspace leaves your existing workspaces and their Developer API keys as they are.

## Enterprise Data Controls

On Claude Platform, accepting the [EFS and Enterprise Data Controls terms](setup-console.md#get-access) gives you both. With Enterprise Data Controls, you can [use a customer-managed key](customer-managed-keys.md) or [turn off Anthropic Human Review](human-review-and-access-transparency.md#turn-off-anthropic-human-review) on Anthropic-managed storage. Either one can turn on [Access Transparency](human-review-and-access-transparency.md#check-access-transparency).

## See also

<CardGroup cols={2}>
  <Card title="Set up customer-owned storage" icon="database" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage">
    Keep your Sealed Safety Data in storage in your own cloud account.
  </Card>

  <Card title="Review Safety Cases" icon="file" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/flagged-cases">
    Receive, investigate, and respond to the Safety Cases that Anthropic sends.
  </Card>

  <Card title="Use a customer-managed key" icon="lock" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/customer-managed-keys">
    Encrypt your data using a key you hold in your own key management service, with EFS or with Anthropic-managed storage.
  </Card>

  <Card title="Use the Cyber Verification Program" icon="shield" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/cyber-verification-program">
    Find where the program works with EFS, and what it needs.
  </Card>
</CardGroup>

## Next steps

<CardGroup cols={2}>
  <Card title="Setup guide" icon="settings" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console">
    Get access and set up EFS on the platform you use.
  </Card>

  <Card title="Enterprise Frontier Safeguards FAQ" icon="book" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/faq">
    Answers to common questions about EFS.
  </Card>
</CardGroup>
