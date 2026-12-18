---
title: Use one user profile for your whole application
url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-whole-application
description: Get one user profile approved for your whole application, when your path needs no eligibility check, and send its ID on every request.
---

If you answer No to the [question about your end users](platforms.md#who-must-be-eligible) and you hold the key and bucket, one user profile covers your whole application for [Enterprise Frontier Safeguards (EFS)](platforms.md). You skip the eligibility check and the [eligibility mark](platforms-onboard.md#mark-eligible). Use the user profile only with that key and bucket.

This path is for Claude Platform. On a [cloud platform](../user-profiles/platforms.md), including Claude Platform on AWS, ask your account team before you create any user profiles. [EFS availability](platforms.md#availability) says where to start on your platform.

## 1. Get the user profile approved

First, [set up your organization](platforms-set-up.md). You need one approved user profile. Keep using one that’s already approved, even if setup creates another.

The Claude Console might ask about your end users when you [create the workspace with EFS on](platforms-set-up.md#set-up-key-and-bucket) or turn on EFS for it. If you have no approved user profile, the next step depends on that question:

* **It asked:** Answering **No** with EFS selected creates or selects the user profile, which is [marked as non-promptable](../user-profiles/promptable-offerings.md). Copy the ID that the Console shows, and [wait for Anthropic’s approval](platforms-onboard.md#check-status).
* **It didn’t ask, or you used the Admin API:** [Create the user profile](../user-profiles/attribute-requests.md#send-the-create-request) and ask your Anthropic account team for EFS approval.

## 2. Send the user profile ID on every request

Send the ID in the `anthropic-user-profile-id` header, through the workspace with EFS on. [Add the user profile ID to every request](platforms-onboard.md#name-the-customer) has the API details.

The user profile doesn’t tell your customers apart, so log the ID that you use for the customer with each message ID.

## Verify

After the approval and before real traffic, [send test requests](platforms-onboard.md#test-your-setup) and check that new objects appear in your bucket.

## Reference

<CardGroup cols={2}>
  <Card title="Workspace and platform rules" icon="sitemap" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    Credentials, Access Transparency, and other platforms.
  </Card>

  <Card title="Status fields and events" icon="book" href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    Status values, features, and the change event.
  </Card>
</CardGroup>
