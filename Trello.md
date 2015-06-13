This page outlines how we are using Trello to serve as an issue tracker for this project. We want to document the process hoping that it will messed up less easily.

## Introduction

That's right. We're using Trello (*sigh*). We have a private organization set up on the site, so access is going to be a bit of an issue, so email [Andrew](mailto:mason@case.edu) or [Adam](mailto:adam@case.edu).

If you've never used or even heard of Trello before, they have a getting started guide [here](https://trello.com/guide), and a tour [here](https://trello.com/tour). Go check those out if the words in the rest of this document make no sense to you. All set? Let's keep going.

## Basics

This section outlines the basic ideas of how we are using Trello.

### Cards

A card represents a single issue (hopefully, this is "duh" to you; if not, see the links in the introduction). Its description should contain a description of the issue or work that needs to be done, as well as links to any relevant information. We will probably use the words "card" and "issue" interchangeably throughout this page.

If the work involved for a card can or should be itemized, you can create a checklist. Name it something like "TODO" or "Checklist". Then create items for each thing that needs to be done for the card to be finished. This should be pretty intuitive.

#### Assigning a card

When you create an issue, it will not be assigned to anyone. If no one in is a position to work on it, and it's not urgent, this is fine. Otherwise, you should assign it to someone. Trello calls this "adding members", and allows you to add multiple members to a card. Don't. One assignee per card. This makes it much easier to know who is actually responsible for the issue. If you assign multiple people to an issue, or play issue tag, Andrew will come find you and yell at you, or something.

#### Comments

You can comment on issues. This is a good thing. Comments create a more permanent history than simply editing the card description. Plus they provide a timeline of the lifespan of the issue, or something (it's getting late. Words are hard). You can delete comments, but don't. Preserve the history! [*Insert blip about version control here*]. You can edit your comment if you made a typo. If you delete a comment and Andrew finds out about it, he will come find you and take away your TV privileges, or something. In the words of Pep 20, comments are one honking great idea, and we should do more of them. Why are we even referencing Python? This project is in Ruby. Halp.

#### Labels

Cards can - and for us, should - have labels. If Andrew finds a card without a label, he will come find the person responsible and ground you, or something. The person who was assigned the card is the one responsible for keeping the label. Don't go around assigning labels all willy-nilly, though. Different labels have different meanings:

- Shipped (green): The work for this issue has been completed. Any related code changes have been deployed.
- In Review (pink): For issues involving code changes (most issues). The code for the issue is done, and is in a Pull Request in GitHub. You should add a comment providing the link to the PR when this label is applied.
- In Progress (yellow): You're working on it.
- Blocked (red): Something out of your control is stopping you from getting this done. You should add a comment reflecting what is blocking you (bonus points if you can provide links) when this label is applied.
- Backlog (blue): You're not working on this yet. You'll get to it...later.
- Parent (purple): The card is a parent of some other card. More on this later.
- Discarded (black): The issue is no longer considered legitimate. This can happen for various reasons (feature idea was abandoned, bug was mysteriously fixed, etc). You should add a comment explaining why the issue was discarded when this label is applied.

### Lists

Trello lets you group cards into "lists", which help you keep cards organized by whatever arbitrary qualities you determine make two cards related. We use three lists in order to keep our issues organized by how important they are to us. We have lists for High, Medium and Low priority issues. This should be pretty self-explanatory.

As far as we can tell, Trello lets anyone in the organization create a list. Please don't. You can't actually delete a list after it's been created; you can only "archive" it. If you go rouge and create your own list, Andrew will come find you, and you won't get to have dessert, or something. Wouldn't it be great if Trello allowed you to configure these finer-grained permissions for your organizations? If you know how, tell Andrew, and he'll give you the desserts he took away from people going rouge, or something.

### Parents - One Happy Issue Family

Earlier, we discussed using checklists to break up an issue (Card A) into itemized tasks. Sometimes, these tasks can constitute a fair amount of work. When it seems like a checklist item is too large, create a card (Card B) for it, and replace the text in the checklist of Card A with a link to the new card (Card B). Then, you should update the description of Card B to reflect that it has a parent (with a link to the parent), and you should apply the "Parent" label to Card A.