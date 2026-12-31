# College Recruiting Skills

A small collection of AI assistant skills for student-athletes who want to organize college recruiting, draft personalized coach emails, and keep track of coach responses.

## What is included?

| Skill | Purpose |
| --- | --- |
| `base-recruiting-email` | Draft a consistent recruiting introduction from your player profile. |
| `recruiting-personalize` | Research a school and coach, then tailor the introduction or follow-up. |
| `recruiting-inbox` | Review recruiting conversations, identify important requests, and update a recruiting tracker. |

## Setup

1. Clone or download this repository.
2. Copy the directories inside `skills/` into your Codex skills directory (typically `~/.codex/skills/`). If your AI assistant uses a different skill setup, import the individual `SKILL.md` files using its supported workflow.
3. Copy `examples/recruiting-profile.md` to your own **private** recruiting workspace and fill in your details.
4. Copy `examples/recruiting-tracker.csv` into a spreadsheet or use it as a starting point for your local tracker.
5. Connect your email account through your assistant's supported email tools, if available. You can also provide copied email threads manually. No credentials are required by this repository.
6. Tell the assistant where your private profile and tracker are located. Do not publish them in your GitHub repository.

On macOS or Linux, after cloning, you can copy the skills with:

```bash
mkdir -p ~/.codex/skills
cp -R skills/* ~/.codex/skills/
```

## Example workflow

1. **Create a base introduction:** “Use the base-recruiting-email skill with my recruiting profile.”
2. **Personalize:** “Use recruiting-personalize to draft an introduction to the men's soccer coach at [school]. Verify the coach's contact information and one academic detail.”
3. **Review and send:** Check the draft, recipient, links, and claims before sending.
4. **Scan responses:** “Use recruiting-inbox to review my recruiting emails from the past 30 days and update my tracker. Do not send anything.”
5. **Follow up:** Use the tracker to decide which conversations need your attention.

## Privacy and reliability

- Keep real names, email addresses, phone numbers, grades, school records, screenshots, and mailbox exports in your private workspace.
- Verify coach addresses and current recruiting rules from official sources.
- Do not mistake generic camp invitations or questionnaires for recruiting offers.
- These skills draft and organize; they do not send messages or change your mailbox without your explicit request.
- The skills are sport-agnostic, but you can customize them for your sport, position, academic priorities, or recruiting timeline.

## Requirements

An assistant that can use Markdown-based skills, plus optional browser, email, and spreadsheet access. No external packages or API keys are included.
