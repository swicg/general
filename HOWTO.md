# Social Web Community Group HOWTO

This document describes how to participate in the Social Web Community Group.

The [Social Web Community Group](https://www.w3.org/community/socialcg/) is a [Community Group](https://www.w3.org/community/) of the [World Wide Web Consortium](https://www.w3.org).  The W3C is a membership-based [standards organisation](https://en.wikipedia.org/wiki/Standards_organization). The Social Web Community Group, like other community groups at the W3C, is **free to join** and **open to everyone**.

The group is also called "The Social Web Incubator Community Group", "SocialCG", and "SWICG". It is sometimes just called "The CG" when talking about the [Social Web Working Group](#social-web-working-group) ("the WG") or individual [task forces](#task-forces).

## What it does

The group identifies interoperability problems that require cooperation by ActivityPub developers and operators. The group primarily produces **documents** and **code** to help developers and administrators to cooperate.

The Community Group **does not** directly maintain the [ActivityPub](https://www.w3.org/TR/activitypub/) or [Activity Streams](https://www.w3.org/TR/activitystreams-core/) standards; the [Social Web Working Group](https://www.w3.org/groups/wg/social/) ("the WG") does this.

The main output of the SocialCG, like other W3C community groups, is [Reports](#reports). These are documents that reflect the consensus and review of the SocialCG. The SocialCG also produces discussions on the [mailing list](#mailing-list), [GitHub](#github) and the [wiki](#wiki).

### Extensions

The group develops extensions to ActivityPub and Activity Streams 2.0, and other specifications as needed, to address new use cases and requirements.

For example, the CG has task forces on [groups](https://github.com/swicg/groups/), [end-to-end encrypted messages](https://github.com/swicg/activitypub-e2ee/), [geosocial activities](https://github.com/swicg/geosocial/), [forums](https://github.com/swicg/forums), [aggregation and remixing](https://github.com/swicg/activitypub-remix). The [ActivityPub API](https://github.com/swicg/activitypub-api/) task force develops extensions like [seekItem](https://swicg.github.io/activitypub-api/seekitem).

### Profiles

The group develops and documents integration between ActivityPub and other protocols or document standards. For example, the CG has task forces on profiles for [HTTP Signature](https://github.com/swicg/activitypub-http-signature/), [Webfinger](https://github.com/swicg/activitypub-webfinger/), and [HTML](https://github.com/swicg/activitypub-discovery/). The [ActivityPub API](https://github.com/swicg/activitypub-api) task force develops a profile of [OAuth 2.0](https://swicg.github.io/activitypub-api/basicprofile#oauth) and [Server-sent Events](https://swicg.github.io/activitypub-api/sse).

### Tests and reference implementations

The group develops and supports the development of test suites and reference implementations for ActivityPub and its extensions. Each [task force](#task-forces) may have reference implementations and test suites.

### Education about ActivityPub

The group also provides information for implementers of ActivityPub, including best practices, tutorials, and examples. It also generates useful information on the ActivityPub home page, [activitypub.rocks](https://activitypub.rocks/).

### Touchpoint

The group provides an interface and touchpoint for other W3C groups and external organizations working with ActivityPub and Activity Streams.

## How it works

The rules of operation for the Social Web Community Group are defined in the [charter](https://swicg.github.io/charters/SocialWebCG-Charter-2025-02.html) which was created and agreed to by its members. It is also governed by the W3C's [Community and Business Group Process](https://www.w3.org/community/about/process/) and other [W3C Process](https://www.w3.org/policies/process/).

### Consensus

Most decisions at the W3C are made by [consensus](https://www.w3.org/policies/process/#consensus-building). What defines "consensus" is left up to the Chairs and task force leads, but in general it means that:

- There has been enough time and notification for discussion of a decision that all opinions have been heard and integrated
- That there are a significant number of agreeing responses to a decision
- That there are no disagreeing responses or objections that haven't been integrated into the decision
- That there is general agreement that it's better to move on with the decision than keep discussing

For important decisions, the CG makes ***resolutions*** during in-person [meetings](#meetings).

All important decisions of the group are subject to a 14-day [call for consensus](https://swicg.github.io/charters/SocialWebCG-Charter-2025-02.html#calls-for-consensus). The chair or another responsible person posts to the [mailing list](#mailing-list) with [CfC] in the subject line, and participants have 14 days to object. If there are no unresolved objections after 14 days, the decision is treated as complete.

Task forces often seek consensus in [GitHub](#github) issue comment threads before making changes to reports or report drafts.

### Task forces

The SocialCG has task forces for focusing on particular collections of work. These are usually organised around a set of [use cases](https://en.wikipedia.org/wiki/Use_case) for ActivityPub, like an [extension](#extensions) or a [profile](#profiles). However, some task forces focus on a particular **kind** of work, such as the [Testing Task Force](https://github.com/swicg/ap-test-suite-taskforce) for tests or the [Website Task Force](https://github.com/swicg/activitypub.rocks/) for the activitypub.rocks Website.

Task forces are sometimes abbreviated as "TF", as in "Groups TF".

The SocialCG decides through [consensus](#consensus) which task forces it should start. Ideas for new task forces are tracked on [the SocialCG general GitHub issue tracker](https://github.com/swicg/general).

Task forces usually collaborate on one or more [reports](#reports). These are specifications that developers or others can use to provide the functionality defined by the use cases in an interoperable way.

All task forces have a dedicated [GitHub](#github) repository.  Task forces use GitHub issues to track work to be done and to have conversations about use cases and their solutions.

Many, but not all, task forces have monthly or more frequent [meetings](#meetings) that are tracked in the [SocialCG Calendar](https://www.w3.org/groups/cg/socialcg/calendar/). Anyone is welcome to join these meetings, but only SocialCG members can make substantive contributions under the [CLA](#contributor-license-agreement).

Task forces use [explainers](https://www.w3.org/TR/explainer-explainer/) to communicate briefly what work the task force is doing. The explainer describes the problems that are being addressed, who's working on them, how that work is being done, what the leading proposed solutions are, and where the ideas came from. The are usually the README.md for the task force's GitHub repository.

Every task force has one or more leaders. Task force leaders schedule and facilitate the task force meeting.

A list of the current task forces, their leads and their current deliverables is in the [swicg meetings](https://github.com/swicg/meetings/) repository at [DELIVERABLES-TASKFORCES](https://github.com/swicg/meetings/blob/main/DELIVERABLES-TASKFORCES.md).

### Leadership

There are one or more elected [chairs](https://swicg.github.io/charters/SocialWebCG-Charter-2025-02.html#chair-selection) of the Social Web Community Group. Their main responsibilities are:

- Scheduling CG and task force meetings on the [SocialCG calendar](https://www.w3.org/groups/cg/socialcg/calendar/)
- Facilitating CG meetings
- Facilitating [consensus](#consensus) decision making
- Publishing draft and final [reports](#reports)

Each [task force](#task-forces) has one or more leaders. Their main responsibilities are:

- Scheduling task force meetings
- Facilitating task force meetings
- Facilitating [consensus](#consensus) decision making
- Reporting progress to the SocialCG in the monthly meeting

### Code of Conduct

All meetings and other communications of the group are covered by the [Code of Conduct](https://www.w3.org/policies/code-of-conduct/) of the W3C.

Along with the basic decency required by this code of conduct, the SocialCG comprises participants from a number of Open Source and proprietary software teams.

### Reports

The main deliverable of W3C Community Groups is [reports](https://www.w3.org/community/about/process/#deliverables). These are documents that reflect the consensus of the group.

The Social Web Community Group has a [report process](https://github.com/swicg/general/blob/master/REPORTS.md). Reports are developed in [task forces](#task-forces). When they are ready for broader review or implementation, they become "CG Drafts". When they are finished and ready for publication, they become "CG Final". Decisions on creating and publishing reports are made by [consensus](#consensus).

Reports have an editor or author who is responsible for writing and maintaining the document.

## How to join

**Anyone** can join the SocialCG if they want to participate in the work of the group. There is no fee or restriction on becoming a member.  There is a [list of participants](https://www.w3.org/community/socialcg/participants) that shows other people who have become members.

### W3C account

To participate in the SocialCG, you need to have a W3C account. You can [register](https://www.w3.org/account/request/) for a new account with no charge.

### Contributor License Agreement

To join the group, go to [https://www.w3.org/community/socialcg/join](https://www.w3.org/community/socialcg/join). You will be asked to sign the [contributor license agreement](https://www.w3.org/community/about/process/cla/). This is an agreement that all your contributions to the SocialCG can be re-used by anyone free of charge due to patents or other restrictions.  "Signing" just means approving the agreement electronically through the interface.

You'll also be asked about your employer. This is important for two reasons. First, if your employer is involved in the Web and Web standards, then it may make sense for the organization to [become a member](https://www.w3.org/membership/) of W3C.

Second, if your employer has a very restrictive intellectual property (IP) policy for employees, such that they hold rights like patents on work that you do outside of your work hours, it is better for you to have this difficult but necessary conversation with your employer before you start participating.

This is not a conversation that should happen "later" or that we can hope the employer ignores. If your employer insists on holding patent rights over work you do for the SocialCG, your contributions would do more harm than good.

### Join the mailing list

Subscribing to the [public-swicg](https://lists.w3.org/Archives/Public/public-swicg/) mailing list is required to participate in the SocialCG.

### GitHub account

Much of the work of the SocialCG is done on [GitHub](#github). You can [signup](https://github.com/signup) for a GitHub account for free.

## How to participate

Participating in the SocialCG means contributing to discussions, expressing opinions, helping to make decisions, writing documents, and writing code. Any SocialCG member can participate.

Software developers and protocol architects are especially welcome. "Regular" users of ActivityPub-enabled software are also welcome, as well as community managers, moderators, researchers, and other interested people. Participants from other protocol ecosystems, like ATProto, are also welcome to participate.

Most SocialCG communications are in English.

### Mailing list

The [public-swicg](https://lists.w3.org/Archives/Public/public-swicg/) mailing list is an email list for the Social Web Community Group (sometimes called "SWICG"). It is the canonical place where announcements of meetings are made, where calls for [consensus](#consensus) are started, where [chair](#leadership) elections happen, and where important procedural and technical discussions occur.

Posts to the mailing list are under the W3C [Code of Conduct](#code-of-conduct).

Messages that have limited scope are usually prefixed with an "[topic]" marker on the subject line. This is especially important for conversations about the work of specific task forces, which don't have their own mailing lists. For example, the subject line "[[webfinger] Test accounts for globally inclusive handles](https://lists.w3.org/Archives/Public/public-swicg/2026Oct/0020.html)" is intended primarily for people interested in the [Webfinger task force](https://github.com/swicg/activitypub-webfinger/).

### Meetings

The SocialCG  as a whole meets in videoconference meetings on [Jitsi Meet](https://meet.jit.si) about once per month. Most of the [task forces](#task-forces) have monthly meetings, too. The [SocialCG Calendar](https://www.w3.org/groups/cg/socialcg/calendar/) is used to track when meetings occur.

The meeting agenda is usually published beforehand by the chair or task force lead as an issue on [GitHub](#github). Participants can make comments on the issue to add items to the agenda. Agenda issues usually have an issue label like "agenda". They are usually closed after the meeting is finished and the minutes have been published.

Typically only one person speaks at a time. You can use the "raise hand" function in Jitsi Meet to say that you'd like to speak next. The facilitator will call on people to speak, usually in order.

The CG or a task force will sometimes formalise a decision during a meeting with resolutions. The chair, or another participant, will make a proposal; which can be amended by other participants. Once the proposal is ready, the participants in the meeting "vote" on the proposal. Participants in the meeting use [+1 voting](https://apache.org/foundation/voting.html#expressing-votes-1-0-1-and-fractions), a shorthand adopted from the Apache Foundation and other Open Source groups.

The numbers mean:

- +1 "I agree and want this to go forward"
- -1 "I disagree and do not want this to go forward"
- 0 "I don't care", "I abstain"
- +0 "Mostly don't care, lean towards agreement"
- -0 "Mostly don't care, lean towards objection"
- +0.5 (or another fraction) "Somewhere between +0 and +1"

The meeting facilitator decides if consensus has been reached, and marks the proposal as resolved.

All group meetings at the W3C are minuted -- that is, they have detailed notes that can be used as reference after the meetings. Usually, the group meetings are written on the W3C Etherpad at [https://pad.w3.org/](https://pad.w3.org/), which requires a W3C account to edit. The person who is responsible for keeping the minutes is called the "scribe" and keeping notes is called "scribing". Usually the meeting facilitator can't facilitate the conversation and keep the minutes at the same time, so volunteering to scribe is a huge help to the work of the CG. Anyone can scribe, even a complete newcomer.

The minutes of SocialCG meetings are kept in the [meetings](https://github.com/swicg/meetings/) repository. The Chairs or the task force leads are responsible for adding the meeting minutes to the repository. Proposals in a meeting are usually marked with "PROPOSAL" and if consensus is reached, "RESOLVED". Meeting notes are kept in a directory that identifies the meeting, usually as `YYYY-MM-DD` with an optional suffix for the task force name.

It's possible to chat or post notes as a "backchannel" in the Jitsi Meet interface. However, these notes aren't saved, and the scribe usually doesn't minute them. If something is important to get on the record, the chat poster or someone else should say them out loud.

### In-person meetings

The W3C holds an annual in-person meeting for all its working groups and community groups called [TPAC](https://www.w3.org/news-events/tpac/). "TPAC" stands for "Technical Plenary and Advisory Committee".

In-person meetings operate very much like other meetings; there is an agenda, minutes are kept, and the process is facilitated by the chair. There are two main advantages. First, in-person communications can engender some faster decision-making than

If you're unable to attend the meeting in person, TPAC has a remote participation option with videoconferencing. Remote participants are equal participants in the conversation.

### GitHub

The main collaboration platform for the SocialCG is [GitHub](https://github.com/). You'll need a [GitHub account](#github-account) to participate fully.

Each task force has its own [Git](https://git-scm.com) repository. Files like documents, images, or source code are kept in the repository -- sometimes in sub-directories by theme. The SocialCG uses the [swicg](https://github.com/swicg/) organisation.

Discussions usually happen through [GitHub issues](https://docs.github.com/en/issues), which provide a lightweight discussion experience. Each issue focuses on a particular problem or question, and comments are used to discuss possible resolutions to the issue.

Documents and other files are usually managed through [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow). Contributors make a [pull request](https://docs.github.com/en/pull-requests/reference/pull-requests) to add or change files.

Task forces usually publish documents using [GitHub Pages](https://docs.github.com/en/pages).

Some ActivityPub participants object to the use of GitHub for SocialCG and SocialWG work. GitHub is [extremely centralized](https://arewedecentralizedyet.online), which seems to be against the ethos of the Fediverse. There are also federated code forges like [Forgejo](https://forgejo.org) that use ActivityPub for interoperability. The SocialCG has stuck with GitHub both for historical reasons and because the rest of the W3C uses it.

### Wiki

The [W3C wiki](https://www.w3.org/wiki/Main_Page) is a [MediaWiki](https://www.mediawiki.org/wiki/MediaWiki) server used for collaborating on W3C topics. You need a [W3C account](#w3c-account) to edit pages on the wiki.

There are sections on the wiki for the [SocialCG](https://www.w3.org/wiki/SocialCG) and the [Socialwg](https://www.w3.org/wiki/Socialwg) that list requirements for the ActivityPub and Activity Streams standards as well as the minutes for those groups's meetings.

The wiki is not maintained and probably shouldn't be used except as a scratchpad. [GitHub](#github) has largely replaced it for collaboration. The three sections of the wiki that are actively used for ActivityPub and Activity Streams are the [ActivityPub errata](https://www.w3.org/wiki/ActivityPub_errata), the [ActivityPub Primer](https://www.w3.org/wiki/ActivityPub/Primer) and the [Activity Streams Primer](https://www.w3.org/wiki/Activity_Streams/Primer).

### Fediverse

There is a Fediverse account for the SocialCG at [socialcg@w3c.social](https://w3c.social/@socialcg).

There are two discussion forums for the SocialCG on the Fediverse:

- [activitypub.space](https://activitypub.space/)
- [socialhub.activitypub.rocks](https://socialhub.activitypub.rocks/)

Both of them are Fediverse-enabled; you can follow topics or users remotely.

SocialCG participants use the [#SocialCG](https://tags.pub/profile/socialcg) hashtag to talk about the community group, and the [#ActivityPub](https://tags.pub/profile/activitypub) hashtag to talk about the ActivityPub API and protocol. The [#Fediverse](https://tags.pub/profile/fediverse) hashtag is also used to talk about the active network.

### IRC

The W3C maintains an [Internet Relay Chat](https://en.wikipedia.org/wiki/IRC) ("IRC") server at [https://webirc.w3.org/](https://webirc.w3.org/). The `#social` channel is used by some SocialCG and SocialWG members to chat.

Unlike some W3C groups, IRC is not used for keeping notes or for backchannelling during meetings.

### Names

Most participants in the SocialCG use their "real name" -- that is, the name they use to represent themselves for work and home life. This is not necessarily their "legal name" used on public documents.

Some participants use a pseudonym. Many online communities have a tradition of using pseudonyms, and these participants may be better known for the pseudonym than for their "real name" in those communities.

Participants can use a pseudonym in any of the communications channels of the SocialCG. Some editors and authors even use pseudonyms for attribution in [reports](#reports).

### Asynchronous participation

[Meetings](#meetings) are helpful for collaboration, but not everyone can participate in synchronous meetings. This could be because they have time conflicts like work, or because they live in a place where the time zone difference makes participating in video meetings impractical. Other people are not native speakers of English and either cannot understand the conversation or don't feel comfortable contributing. Still other people have disabilities that make online meetings uncomfortable or impossible.

No matter what the reason, synchronous participation in the SocialCG is **not required**. Anyone should be able to participate on their own time and at their own speed (within some limits). Some important ways to participate asynchronously:

- Follow conversations on the [mailing list](#mailing-list). Messages marked "[CfC]" are calls for [consensus](#consensus) and are the main way the SocialCG makes decisions. You can participate in those decisions at your own pace -- within 14 days.
- Read, post and comment on [GitHub](#github) issues. The details of most task forces' work is in GitHub issues.
- Make pull requests on [GitHub](#github).
- Read meeting minutes on [https://github.com/swicg/meetings](https://github.com/swicg/meetings).

## Relationship to other groups

These are some other groups that the SocialCG maintains relationships with.

### Social Web Working Group

The [Social Web Working Group](https://github.com/w3c/socialwg/) is a [working group](https://www.w3.org/policies/process/#GroupsWG) of the W3C. It's sometimes called "SocialWG" or just "the WG" to distinguish it from the Social Web Community Group.

Representatives of W3C member organisations can participate in the Working Group. The Chair of the SocialWG can choose [invited experts](https://www.w3.org/policies/process/#invited-expert-wg) who don't represent a member organisation but have shown expertise in ActivityPub or related knowledge. If you are interested in becoming an invited expert, you should contact the SocialWG chair or another participant.

The Social Web Working Group is responsible for maintaining the ActivityPub and Activity Streams specifications.

The Working Group and the Community Group follow a [staging process](https://github.com/swicg/charters/blob/main/stage-process.md) so that new ideas start in the CG and are taken up by the WG as they gain consensus and momentum.

The Working Group and the Community Group hold a joint meeting monthly.

The Social Web Working Group has a [GitHub repository](https://github.com/w3c/socialwg/) for documents and issues. The ActivityPub specification has a repository at [https://github.com/w3c/activitypub/](https://github.com/w3c/socialwg/) and the Activity Streams specification is at [https://github.com/w3c/activitystreams/](https://github.com/w3c/activitystreams/).

There was an older Social Web Working Group which initially created ActivityPub and Activity Streams and which was disbanded in 2019. A new Social Web Working Group was [chartered in 2026](https://www.w3.org/2026/01/social-web-wg-charter.html).

### Mastodon

[Mastodon](https://joinmastodon.org/) is an Open Source social networking platform that uses ActivityPub to connect people on different social platforms. It has been a technological leader on implementation of ActivityPub, and many implementations follow Mastodon's informal standards to facilitate interoperability.

The SocialCG mostly concentrates on how server software like Mastodon interoperates with other server software. It does not standardize the [Mastodon API](https://docs.joinmastodon.org/api/), which is cloned by many other ActivityPub implementers. The SocialCG does manage the [ActivityPub API](https://github.com/swicg/activitypub-api/), which serves a similar purpose.

Mastodon is a member of the W3C, and Mastodon team members participate in the SocialCG and the SocialWG.

### Fediverse Enhancement Proposal

The [Fediverse Enhancement Proposal](https://codeberg.org/fediverse/fep) ("FEP") process is a project loosely associated with the SocialCG. It is a collection of public domain (CC0) documents that define implementation or informational specifications for ActivityPub servers.

Many SocialCG participants also participate in the FEP process, and vice versa. Some FEP participants don't want to be part of the SocialCG because of the requirements of the [Contributor License Agreement](#contributor-license-agreement), because many Big Tech companies are members of the W3C, because they don't like the centralised code repostiories like GitHub, or for other reasons.

As specifications, the main difference between FEPs and SocialCG reports is that FEPs do not include a patent license in the way that W3C community group reports do.

Authors of FEPs that want to include their work as inputs to SocialCG reports should first join the SocialCG, sing the CLA, then submit them themselves.

There is some overlap in the areas of work of the SocialCG and certain FEPs.

### Social Web Foundation

The [Social Web Foundation](https://socialwebfoundation.org/) ("SWF") is an American non-profit dedicated to building a bigger, better fediverse. SWF is a member of the W3C, and SWF team members participate in the Social Web Working Group and the Social Web Community Group.
