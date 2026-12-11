# Cilium Generative AI Policy

To maintain the high quality and trustworthiness of contributions to the Cilium
community, we provide the following guidance on the use of "Generative
Artificial Intelligence", including large language models (LLMs), GitHub
Copilot, ChatGPT, Codex, Claude code, or similar tools ("Generative AI"). The
guidance in this document is intended for all contributors to the community. As
a Linux Foundation project, Cilium is also subject to the Linux Foundation
[Guidance Regarding Use of Generative AI Tools]. The guidance in this document
is intended to support you as a contributor in addition to the Linux Foundation
guidance.

## Guiding Principle

Cilium is a community-driven organization that values expertise, clear
communication, and personal responsibility. The community prides itself on a
commitment to high quality and trust amongst its members. To maintain this in
the AI era, we follow a key principle:

**What you do with Generative AI reflects on you**.

Successful ongoing contribution to this community is contingent on building
trust with the members of the organization through ongoing collaboration.
Whether or not Generative AI tools were involved, you are fully accountable for
the correctness, security, and clarity of your contributions. Human review is
required for all code, including code generated or assisted by Generative AI
tools. If you contribute regularly, other contributors will become familiar
with your work, so we request that you mindfully consider the impact that your
use of Generative AI may have on other community members.

## Acceptable Use

We recognize that Generative AI can be a helpful _tool_, for example you may
use it to:

- Explain parts of the codebase you don’t understand;
- Auto-complete routines or boilerplate code (such as error handling, test
  scaffolding, function signatures);
- Reformat or refactor existing content;
- Brainstorm ideas for implementation cases, but write the actual code yourself;
- Draft test cases which you subsequently review, revise and simplify before
  submission; or
- Analyze your own content submissions.

These uses are acceptable provided you:

- Are involved in the entire process for creating the contributions;
- Personally review and edit generated content before you submit it to the
  organization;
- Fully understand and review the content prior to submission;
- Take personal responsibility for the content, in the same way as if you
  authored the content without using Generative AI;
- Ensure the output adheres to project guidelines and licensing requirements; and
- Report the use of Generative AI tools for preparation of all submissions.

## Unacceptable Use

It is not acceptable to use Generative AI tools to:

- Communicate in any Cilium community space with content that is substantially
  written using Generative AI tools. For example, it is not acceptable to send
  such text on Slack or GitHub, whether initiating or responding to discussion
  with other community members. This includes pull request descriptions and
  git commit messages.
- Configure Generative AI tools that passively listen to community spaces
  including Slack and video calls. Do not configure an AI note taker to join
  a meeting instead of you joining; we want active participants in meetings.
- Submit code, documentation, or discussion content that you have not reviewed
  in careful detail, including testing the content where applicable.
- Rely solely or primarily on Generative AI output for technical problem
  solving, architectural decision making.
- Submit work produced via Generative AI tooling that copies from external
  sources without correct attribution or licensing.
- Submit contributions where you cannot explain, contextualize, or justify the
  submission as part of review.

## Generative AI for Translation

If you are interacting in a Cilium community space which primarily uses a
language which you are not fluent in, community members will generally
appreciate your attempts to express your ideas in that language without the use
of Generative AI tools. However, we recognize that contributors from around the
world may want to participate in discussion in the Cilium community, and the
community can benefit from those discussions even if Generative AI is used to
facilitate those discussions. When communicating in a language you are not
confident in, consider drafting your intended response and attempt to convey
your ideas in the target language first. If you believe the ideas are not
conveyed clearly, consider using translation tools (either non-generative or
generative). Avoid Generative AI tools for translation where possible, but
if you do use these tools, declare AI usage at the top of every message you
send. For example, include the statement "This message was translated using
Generative AI".

## Transparency & Attribution

The Cilium project expects contributors to declare when you use Generative AI
to prepare a submission. Describe how you used Generative AI and explain your
own work involved in the contribution. Subprojects within the Cilium
organization may apply stricter rules. A common pattern is to specify the
[AI Influence Level] as text like `AIL:N` in the pull request description or
as a label on the pull request. Specifying generative AI usage in commit
messages is optional but encouraged. Do not submit contributions that attribute
Generative AI tools as the author or co-author, and do not include commit
trailers referencing Generative AI tools.

## DCO and Licensing

The [Developer Certificate of Origin] (DCO) is required for contributions to
the Cilium organization. AI tools often lack transparency into their training
data and may produce output with pre-existing copyright. If you submit
AI-assisted contributions, you are personally certifying that you have the
right to contribute the content under the project's license. The Linux
Foundation [Guidance Regarding Use of Generative AI Tools] provides a more
detailed description of your obligations as a contributor. If you’re unsure
about the licensing of code you created using Generative AI tools,
**don’t submit it**.

## Contributor self-determination around usage

Cilium has a diverse range of contributors from different backgrounds. This
diversity provides valuable insight for making decisions within the project,
but it means we may not all agree on how we use technologies like Generative AI.
We believe that every contributor has a right to determine how they intend to
use Generative AI within their own contribution process, including the choice
to abstain from usage. Do not impose an expectation on others to engage with
Generative AI content.

## Enforcement

If you do not follow this policy, Cilium maintainers may:

- Warn you about violations of the policy
- Close your submission, with or without providing feedback
- Ban you from submitting changes either temporarily or permanently.

Individual subprojects may enforce these consequences at their discretion. We
encourage reasonable and measured responses to violations of the policy, to be
supervised by the Committer group.

[AI Influence Level]: https://danielmiessler.com/blog/ai-influence-level-ail
[Developer Certificate of Origin]: https://docs.cilium.io/en/stable/contributing/development/contributing_guide/#developer-s-certificate-of-origin
[Guidance Regarding Use of Generative AI Tools]: https://www.linuxfoundation.org/legal/generative-ai
