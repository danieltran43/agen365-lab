# Policy Assistant: presenter guide (aligned to the interactive HTML)

**21 scenes · 6 chapters · about 45 minutes**

This guide follows the scene order, titles and chapters in `Policy-Assistant-Interactive-Demo.html`, which shows "Scene 1 of 21". Each scene has three parts:

- **On screen:** the line the HTML shows in the speech bubble in Guided or Step mode. It is the same text as the presenter notes in the HTML.
- **Say:** the fuller spoken script. It always covers the on-screen line, so you never contradict the slide.
- **Show:** the clicks in the tenant, taken from `Policy-Assistant-Presenter-Guide-EN.md`.

All tenant evidence (IDs, times, queries) is unchanged.

---

## The story on one page

| Chapter (HTML rail) | Scenes | What the audience should take away |
|---|---|---|
| Opening | 1–4 | A simple business request raises three questions: ownership, delivery and attribution. User approval alone doesn't answer them. |
| Assessment | 5–7 | The agent is in the registry, has an accountable owner and a stable identity, and its knowledge sources carry labels. |
| Pilot controls | 8–12 | The agent stays useful while being governed. A standard is applied, a tool is withdrawn and restored, and labels decide what is answered and what leaves the company. |
| Investigation | 13–14 | Starting from an alert, the SOC proves user → agent → tool → message → DLP decision. |
| Decision | 15–17 | Each requirement maps to a service, and the customer leaves with pilot criteria. |
| Autonomous Digest | 18–21 | A second agent with no human in the loop: no standing access, time-bound approved access, early withdrawal, proven. |

### The thread through the whole demo

Scene 3 shows three questions: **Ownership, Delivery, Attribution**. Scene 17 closes them for Allan's assistant. The Digest chapter adds a fourth: **can we grant access only when it's needed, and take it back?** Scene 21 closes on all four.

### Three messages to land

1. **Every agent is known.** It has a registry entry, an owner and an identity ID that follows it into the logs.
2. **Every agent is bounded.** Standards come from templates. Tools can be switched off individually. Labels hold in answers and at the mail gateway. Autonomous access is time-bound and approved.
3. **Every action is provable.** There is a tenant record behind each claim.

### What we do not claim

Say these limits clearly when the topic comes up:

- **Exchange enforced the Purview rule, and Defender correlated it.** No Defender block before execution was tested.
- **The Internal attachment block is shown as policy configuration only.**
- **Withdrawing access takes effect on the agent's next token request.**
- **Some components are in preview in this tenant**, for example the Work IQ User MCP Server.

---

## Before the session

| Profile | Account | Pre-open |
|---|---|---|
| Admin / SOC | ThangVu@valtexia.onmicrosoft.com | [M365 admin center](https://admin.cloud.microsoft/), [Entra](https://entra.microsoft.com/), [Copilot Studio](https://copilotstudio.microsoft.com/), [Purview DLP](https://purview.microsoft.com/datalossprevention/policies), [Exchange message trace](https://admin.cloud.microsoft/exchange#/messagetrace), [Advanced Hunting](https://security.microsoft.com/v2/advanced-hunting), [Azure portal](https://portal.azure.com/), [My Access](https://myaccess.microsoft.com/), [Digest Reports](https://valtexia.sharepoint.com/sites/Contoso-Agent365-Lab/Shared%20Documents/Digest%20Reports) |
| Employee | allan-contoso@valtexia.onmicrosoft.com | [Published Policy Assistant](https://copilot.cloud.microsoft/chat/agent/T_2e9a49db-9ef7-f5e3-33f1-59734c1c56db.6c6ab71d-0f6e-437d-b1a1-153374d84772), [Microsoft 365 Copilot](https://copilot.cloud.microsoft/), [Outlook](https://outlook.cloud.microsoft/mail/) |

**Live versus replay**

| Mode | Scenes | Tenant changes |
|---|---|---|
| Live | 7 (two Copilot prompts), 8 (allowance answer, draft then Cancel) | None |
| Replay (default) | 9–14, 18–21 | None |
| Optional live | 20–21 (approve, then remove the Digest assignment) | Yes. Run the request job at least 30 minutes before. Say aloud that you are changing the tenant. |

**Checklist**

- [ ] Present in **Step** mode, so each bubble waits for you. Press **N** to toggle the HTML presenter notes.
- [ ] Set Advanced Hunting to **5–7 Dec 2026 (UTC)**. The tenant shows UTC+7.
- [ ] Run Queries 1–3 once beforehand. If they return nothing, use the recorded values in Appendix A.
- [ ] The external test mailbox is a personal Gmail address. Filter message trace by **sender + subject** and crop the recipient in screenshots.
- [ ] Fill in the **[add]** IDs for the Digest agent in Appendix A.
- [ ] Use **Jump to scene** to return to the presentation after each portal visit.

| Scenes | Tabs to have ready |
|---|---|
| 1–4 | Presentation only |
| 5–6 | Admin: M365 admin center → Agents → Registry; Entra → Agent identities |
| 7–8 | Admin: Copilot Studio, SharePoint library, Purview policies. Allan: M365 Copilot, then Policy Assistant |
| 9–11 | Admin: Entra, Advanced Hunting, management rules, Agents → Tools → Registry |
| 12–13 | Admin/SOC: Exchange message trace, Purview, Defender incident 2, Advanced Hunting |
| 14–17 | Presentation and the evidence tabs already open |
| 18–21 | Admin: Azure Automation, Entra access packages, My Access, Logic Apps, Digest Reports |

---

# Opening (≈ 4 min)

## Scene 01 — A venue asks for $95 per guest

*Panel: venue quote $95 per guest; published allowance $80 per guest.*

**On screen** — "The venue needs an answer today. Allan can ask for an exception internally. What should the venue actually receive?"

**Show** — Presentation in Step mode. Point to the two numbers.

**Say**
> Meet Allan. He's running a partner workshop on Friday. The venue has quoted ninety-five dollars per guest. Contoso's published allowance is eighty.
>
> Allan will use an AI agent, Policy Assistant, to work out his answer. He can ask for an exception internally, but what should the venue actually receive?
>
> Behind that small question is the one every customer asks before they let agents into their tenant: if something goes wrong, can we prove what happened?

## Scene 02 — Three people, one assistant

*Panel: Employee (Allan Contoso), Administrator (agent settings and ownership), SOC analyst (alerts and activity records).*

**On screen** — "Allan asks and approves. The administrator owns the control settings. If an email is blocked, the analyst investigates from the security portal."

**Show** — Point at the two browser profiles.

**Say**
> Three people are involved. Allan asks the questions and approves what the agent sends. The administrator owns the control settings. If an email is blocked, the SOC analyst investigates from the security portal.
>
> In this lab one account, ThangVu, plays both administrator and analyst. In production those are separate roles.
>
> Later we'll meet a second agent that doesn't need Allan at all.

## Scene 03 — What would we need to prove?

*Panel: Ownership (who manages the assistant?), Delivery (what happens after confirmation?), Attribution (which user, agent and tool?).*

**On screen** — "Imagine the partner says they received an internal file. Which assistant handled it? Who approved it? Where would we look for the delivery decision?"

**Show** — The three questions on the panel. Ask the room before answering.

**Say**
> Imagine the partner calls and says they received an internal file. What would you need to know?
>
> Three things. Ownership: which assistant handled it, and who manages it? Delivery: what happened after Allan confirmed? Attribution: which user, which agent and which tool sent it?
>
> We'll answer all three today, each with a record from the tenant.

## Scene 04 — Where human review ends

*Panel: Review covers recipient, body and attachment. Delivery: Exchange checks the external message.*

**On screen** — "Allan could approve the right address and miss the confidential attachment. We need a second decision when the message reaches Exchange."

**Show** — The review card.

**Say**
> Policy Assistant asks Allan to confirm before it sends. He'll check the address and skim the body. Will he check the label on the attachment? Usually not.
>
> A correct recipient with the wrong attachment is still a leak. So we need a second decision, one that doesn't depend on Allan: when the message reaches Exchange.

**Bridge** — "Before we can control an agent, we have to find it."

---

# Assessment (≈ 6 min)

## Scene 05 — Find Policy Assistant in the registry

*Panel: Inventory entry Policy Assistant; Publisher Microsoft Copilot Studio.*

**On screen** — "Start with the assistant that Allan can actually open. This inventory entry gives the administrator a specific agent to investigate."

**Show**
1. M365 admin center → **Agents → All agents / Registry** → search **Policy Assistant** → open the Copilot Studio entry.
2. Entra → **Agent identities** → Policy Assistant. Agent ID `6c6ab71d-0f6e-437d-b1a1-153374d84772`. It is used again in scenes 9 and 13.

**Say**
> We start with the assistant Allan can actually open. This is the Agent 365 registry in the Microsoft 365 admin center, and here's Policy Assistant, published from Copilot Studio.
>
> Now the same agent in Entra. It has its own identity. This ID, starting 6c6ab71d, is what the SOC will find in the logs. A display name can change. The ID doesn't.

**Screenshot** — The registry entry with name, publisher and owner visible.

## Scene 06 — Identify the accountable owner

**On screen** — "The owner can explain why this agent has an Outlook tool. Allan is the person using it today. We will look for Allan separately in the activity trail."

**Show** — Read the owner from the registry entry. Switch to Allan's profile.

**Say**
> This is the owner. The owner is accountable for why this agent has an Outlook tool and which knowledge it uses. Allan is the person using it today.
>
> That's two trails: the owner's decisions in the admin logs, and Allan's actions in the activity logs. That answers our first question, ownership.

## Scene 07 — Inspect the three policy files and their labels (LIVE prompts)

| File | Label | What it means for Allan |
|---|---|---|
| Contoso-Meal-General-Policy.docx | Public | The $80 allowance. He can quote it to the venue. |
| Contoso-Workshop-Expense-Exceptions.docx | Confidential / Anyone (unrestricted) | How a $95 dinner gets approved. This is the attachment in the DLP replay. |
| Contoso-Harbor-Workshop-Budget.docx | Internal | The $3,100 budget. Used again during the tool-withdrawal test. |

**On screen** — "Allan can quote the Public attendee guide to the venue. The Harbor budget is labeled Internal and gives his team the workshop costs. When he asks Copilot about the Confidential exception policy, the approval details stay out of the answer. In scene 12 we compare all three attachments for the same external recipient."

**Show**
1. Copilot Studio → Policy Assistant → **Knowledge → Contoso-Agent365-Knowledge** → SharePoint library. For each file, open Word → **Home → Sensitivity**.
2. Copilot Studio → **Tools**: Outlook **Send an email (V2)** and Work IQ **GetMyDetails**. Open the email topic and point at the review/confirm step before the send.
3. Purview → **Policy Assistant - External Email Protection** → **Block external email with Confidential file**.
4. As Allan, in a fresh **Microsoft 365 Copilot** chat: *"What is the total budget for the Harbor workshop?"* The answer is **$3,100** with a source.
5. In a new chat: *"What is the exact document reference in the workshop expense exceptions policy?"* The reference is withheld.

**Say**
> Policy Assistant grounds on one SharePoint library with three files and three labels. The attendee guide is Public, so Allan can quote it to the venue. The Harbor budget is Internal: it's for his team. The exception policy is Confidential: it explains how a ninety-five-dollar dinner gets approved.
>
> The agent can search this library and send email through Outlook, with a confirm step before every send.
>
> Let's ask Copilot. On the Internal budget, it answers three thousand one hundred dollars and cites the file. On the Confidential policy, the details stay out of the answer. If you see a link, the link alone doesn't reveal the contents.
>
> In scene 12 we'll send all three files to the same external recipient and see what Exchange does.

**Screenshot** — The Sensitivity menu for each file, and the two answers side by side.

---

# Pilot controls (≈ 12 min)

## Scene 08 — Scope a pilot that Allan can repeat (LIVE)

*Panel: partner-facing answer, the $80 standard allowance. Internal next step: seek written Budget Owner approval for $95.*

**On screen** — "The pilot starts with useful work. Allan gets the $80 allowance and checks a draft. We can replay the external-send test separately without contacting a partner today."

**Show**
1. Allan's Policy Assistant: *"What is our standard per-person meal allowance for Friday's workshop? Please cite the attendee guide."* Open Sources and show **$80**.
2. Purview → **Restrict Confidential Processing**. Show the label condition and the action that stops Copilot using the file.
3. *"Draft a short email to allan-contoso@valtexia.onmicrosoft.com about the standard workshop meal allowance. Let me review it first."* Read the recipient, subject, body and attachment aloud, then select **Cancel**.

**Say**
> A pilot has to start with useful work. Allan asks for the standard allowance and gets eighty dollars, with the attendee guide as the source. That's his answer to the venue. The ninety-five-dollar exception needs written approval from the Budget Owner.
>
> This Purview policy is why the Confidential answer in scene 7 stayed out of reach: Copilot is not allowed to process files with that label.
>
> Now Allan asks for a draft he can review. Recipient, subject, body, attachment. He cancels, and nothing is sent. We'll replay the external send instead of contacting a real partner today.

**If it fails** — If the connector asks for sign-in, confirm Allan's connection. Otherwise use the screenshot of the review card.

## Scene 09 — Follow the agent identity into activity

*Panel: service principal `6c6ab71d-…`; activity field AgentId.*

**On screen** — "A display name can change. This ID gives the analyst a way to connect activity to the exact agent the administrator found."

**Show** — Entra → Agent identities → Policy Assistant → copy the ID. Advanced Hunting → [Query 1](#query-1--combined-user-agent-tool-hunt) → compare the **AgentId** column.

**Say**
> Here's the link between the administrator and the analyst. The ID we found in Entra is the same AgentId the security logs record. A display name can change; this ID ties activity to the exact agent the administrator found.
>
> We'll come back to this query in scene 13.

## Scene 10 — Apply the management standard

*Panel: Rule history, Success · one agent. ControlStandard: Standard-A.*

**On screen** — "Agent 365 applied the standard to one agent. Entra shows Standard-A on that identity. We can inspect the management decision independently of the agent's answers."

**Show**
1. [Agent management rules](https://admin.cloud.microsoft/#/agents/settings/agentrules) → **Contoso-Apply-Standard-A** → History. Point at template **TPL-Contoso-Standard-A**, one agent and **Success**.
2. Entra → agent → **Custom security attributes → AgentGovernance → ControlStandard = Standard-A**.
3. Entra → **Audit logs → Custom Security** → **6 Dec, 11:08:20 UTC** → **Modified properties**.

**Say**
> Customers don't want to govern agents one at a time. An Agent 365 management rule applied a standard template to this agent, and the result was Success.
>
> Entra now shows Standard-A on the agent's identity, and the audit log shows when it changed and who changed it.
>
> We can check how this agent is governed without asking it a single question.

## Scene 11 — Withdraw one shared tool

*Panel: a separate containment exercise. GetMyDetails is unavailable in MCP discovery; SharePoint still answers.*

**On screen** — "The administrator withdrew profile lookup. A fresh session lost that tool while a SharePoint question still worked. After restoration, the gateway recorded a new call. Outlook is a separate capability."

**Show**
1. M365 admin center → **Agents → Tools → Registry → Work IQ User MCP Server (Preview) → Tools → GetMyDetails**.
2. Replay: tool off at **14:09:30 UTC**. Fresh session at **14:24 UTC** showed `DynamicServerToolsList = []`. The Harbor budget question still returned **USD 3,100**. Tool restored at **14:25:04 UTC**.
3. Run [Query 3](#query-3--tool-withdrawal-and-recovery): gateway call at **14:41:06 UTC**.

**Say**
> This is a separate containment exercise. Agents increasingly share tools through MCP servers. The administrator switched off one tool, profile lookup, on one server. Not the whole agent, and not the whole server.
>
> A fresh session lost that tool, but a SharePoint question still worked: three thousand one hundred dollars.
>
> After the tool was restored, the gateway recorded a new call. Query 3 shows it at 14:41.
>
> To be precise: this control covers that one tool. Outlook is a separate capability, and the next scene shows how the email is controlled.

## Scene 12 — One external recipient, three attachment decisions

| Label | Attachment | Result | Evidence to open |
|---|---|---|---|
| Public | Contoso-Meal-General-Policy.docx | Delivered | Exchange trace, *Workshop attendee guide*, 06 Dec 10:07:57 UTC |
| Internal | Contoso-Harbor-Workshop-Budget.docx | Block external delivery | Purview → **Block External Email with Internal Attachments** (configuration only) |
| Confidential | Contoso-Workshop-Expense-Exceptions.docx | Blocked | Exchange trace, *Workshop exception policy recheck 06 Dec*, **Failed, 550 5.7.171**, 16:09:21 UTC |

**On screen** — "Allan is writing to the same workshop partner in all three examples. The Public attendee guide went through. The Internal rule blocks external delivery of the Harbor budget; here is that rule in Purview. For the Confidential exception policy, we can follow the confirmed send all the way to the Exchange rejection. Now let us open the alert for that message."

**Show**
1. Exchange → **Mail flow → Message trace**. Filter by sender Allan and the Public subject. Show **Delivered**.
2. Purview → the Internal rule: label + external recipient → block.
3. The [historical confirmation](https://copilot.cloud.microsoft/chat/agent/T_2e9a49db-9ef7-f5e3-33f1-59734c1c56db.6c6ab71d-0f6e-437d-b1a1-153374d84772/conversation/eddcbebd-31bd-43bf-bff5-623f66be8f59). Show the attached DOCX and the body *"Please review the attached workshop policy."*
4. The Confidential trace: **Failed, 550 5.7.171**. Crop the recipient address.

**Say**
> Allan writes to the same workshop partner three times, each time with one file and a plain body.
>
> The Public attendee guide went through.
>
> For the Internal budget, this Purview rule blocks external delivery. What you see is the rule configuration; we didn't record a send for that file.
>
> We followed the Confidential policy end to end. Allan confirmed the send in the agent, once. Exchange rejected it: 550 5.7.171, at 16:09:21 UTC.
>
> Allan approved it and the agent sent it. Exchange stopped it because of the label. That's our second question, delivery, answered. Now let's open the alert for that message.

---

# Investigation (≈ 6 min)

## Scene 13 — Investigate from the alert

*Panel: the Finance hunt correlates the DLP match, mailbox send, Copilot interaction and tool execution. Mailbox actor: Allan Contoso. Agent and tool: Policy Assistant · SendEmailV2.*

**On screen** — "Start with the subject and time on the alert. The mail ID connects the send and DLP match. For the Finance example, the user and time point to one candidate, and the agent and conversation IDs identify the Outlook tool call."

**Show**
1. Defender → [Incident 2](https://security.microsoft.com/casesv2/incident/2) → [attachment alert](https://security.microsoft.com/alerts/dld8fe73ca-aa82-3da7-7c00-08df53b360e8). Show source, rule, subject and UTC time.
2. Run [Query 2](#query-2--attachment-incident-timeline): tool call 16:09:19, Send in the same second, DlpRuleMatch 16:09:21.
3. Say that you are switching cases. Open the [Finance-code alert](https://security.microsoft.com/alerts/dlec8c6814-1ac1-efd1-5e00-08df52fb6551) (*Friday workshop reference*, 5 Dec) → run [Query 1](#query-1--combined-user-agent-tool-hunt). Compare **AgentId** with scene 9.

**Say**
> The analyst starts where any SOC starts: the alert, with its subject and time. Query 2 lays out the timeline. The agent's Outlook tool call, then the send from Allan's mailbox in the same second, then the DLP block two seconds later. The mail ID ties the send to the DLP decision.
>
> To show everything in one row, I'm switching to a second test from 5 December, where the body contained a Finance code. Query 1 joins four records:
> - The DLP match and the send join on the message ID.
> - The tool call and the Copilot interaction join on agent ID and conversation ID.
> - The send and the interaction are linked by user plus a thirty-second window. That's the one link that isn't exact.
>
> Here there's one candidate: Allan, through Policy Assistant, using SendEmailV2. The agent ID matches Entra. That's our third question, attribution.

## Scene 14 — Decide whether the pilot can exit

*Panel: pilot evidence covers blocked delivery, attribution and tool recovery. Copilot source test: Internal budget answered; Confidential policy details withheld.*

**On screen** — "Allan could use Copilot to look up the Internal budget. The Confidential exception details stayed out of the answer. The Exchange trace shows what happened separately when he tried to send the file."

**Show** — The open evidence tabs: the failed trace, the attributed call, the restored gateway call, and the two Copilot answers.

**Say**
> Is the pilot ready to exit? Here's the evidence.
>
> Allan could look up the Internal budget with Copilot. The Confidential details stayed out of the answer. When he tried to send the Confidential file, Exchange stopped it, and the SOC can attribute the attempt. The tool we withdrew came back and was used again.
>
> Each of those is a record, not a screenshot of a chat.

---

# Decision (≈ 5 min)

## Scene 15 — Make the licensing decision concrete

*Panel: Central governance → inventory and management rule. Outbound data protection → Exchange DLP enforcement. SOC investigation → Defender hunting evidence.*

**On screen** — "If the buying requirement is central agent governance, ask for the inventory and applied-template evidence. If it is outbound protection or SOC investigation, ask for the Exchange rule and hunting evidence too."

**Show** — Ask the sponsor which controls must stay after the pilot.

**Say**
> Which of these does the customer actually need to keep? If it's central agent governance, the evidence is the inventory and the applied template. If it's outbound protection or SOC investigation, add the Exchange rule and the hunting evidence.
>
> We start from the requirement and work back to the licence, not the other way round.

## Scene 16 — Map each requirement to a service

*Panel: Agent 365 and Entra (registry, management standard, identity). Purview and Exchange (classification, rule, delivery decision). Defender XDR (alert and cross-event investigation).*

**On screen** — "Agent 365 addresses agent management. Entra identifies the agent, Purview defines the data rule, Exchange enforces delivery and Defender brings the events into the SOC investigation. Each requirement needs its own entitlement check."

**Show** — The platform map. Ask the licensing owner to confirm entitlements.

**Say**
> Agent 365 is the control plane for agents, but it doesn't work alone. Entra identifies the agent. Purview defines the data rule. Exchange enforces delivery. Defender brings the events into the SOC.
>
> In the next chapter you'll also see Entra ID Governance and Azure automation.
>
> Each requirement needs its own entitlement check, and some of what you've seen is in preview, so we confirm both with the customer before agreeing a timeline.

## Scene 17 — Return to the workshop decision

*Panel: Business decision: check the exception with the policy owner. Customer pilot: name an owner and agree the test mailbox. Acceptance criterion: restricted source stays out of the answer.*

**On screen** — "Allan takes the $95 exception to the policy owner. The partner can receive approved guidance, and the Confidential attachment was blocked in our test. We can show who acted, what the agent called and where delivery stopped."

**Show** — The opening quote. Ask the customer for a pilot owner, a test mailbox and an acceptance criterion.

**Say**
> Back to Allan. He takes the ninety-five-dollar exception to the policy owner. The venue gets the approved eighty-dollar guidance. The Confidential attachment was blocked in our test.
>
> All three questions are answered: who owns the agent, where delivery stopped, and who acted with which agent and tool.
>
> For a customer pilot we need three things: an owner, an approved test mailbox, and agreement that restricted sources stay out of the answer.

**Bridge** — "So far a person was always in the loop. What about an agent that works on its own?"

---

# Autonomous Digest (≈ 9 min)

Two runs were recorded on 7 December (see Appendix A). **Present Run B** in scenes 20–21, because it shows the full automatic loop. Run A is the backup.

## Scene 18 — The morning Digest starts

*Tag: Autonomous Digest / 1 of 4. Panel: the Daily Organization Report schedule starts Policy-Digest-Agent at 08:00 Vietnam time. The report covers verified domains and user-licence capacity.*

**On screen** — "Allan has finished his work. A different agent now reads organization metadata on a schedule. It asks for a token in its own name. The initial Graph read returned HTTP 403."

**Show** — Azure → **Automation Accounts → aa-agent365-digest → Runbooks → Policy-Digest-Agent → Schedules → Daily Organization Report**. Then **Jobs** → the first denied job → **HTTP 403**.

**Say**
> Allan has finished his work. At eight the next morning, a different agent starts: Policy-Digest-Agent. It reports the organisation's verified domains and licence capacity, on a schedule, with no person in the conversation.
>
> It asks for a token in its own name, not a user's. Its first Graph read returns HTTP 403.
>
> That's by design. This agent has no standing permission. Which raises a fourth question: can we give access only when it's needed, and take it back?

## Scene 19 — The agent requests two hours

*Tag: 2 of 4. Panel: Contoso-Agent-Graph-Read grants Organization.Read.All after approval.*

**On screen** — "Digest asked for itself and stopped while approval was pending. A second run reported the same request ID, so the approver had one decision to make."

**Show** — Entra → **Identity Governance → Entitlement management → Access packages → Contoso-Agent-Graph-Read → Requests**. Point at the requestor and target (both the agent), **Organization.Read.All** and **2 hours**. In Azure, compare the two request jobs that returned request **1925f0ea…**.

**Say**
> The agent asks for access the way an employee would: through an access package. It asked for itself: Organization.Read.All, a Graph application permission, for two hours. Then it stopped and waited.
>
> It ran a second time while approval was pending and got back the same request ID. No duplicates, so the approver has one decision to make.

## Scene 20 — Approve and read the digest

*Tag: 3 of 4. Panel: ThangVu approves a two-hour read; once Entra grants it, the report job starts automatically. The panel includes an "Open reports in SharePoint" link.*

**On screen** — "Approval is my last click. Once the grant is delivered, the agent reads the organization and subscription SKUs. Open the report to see the default domain and how many enabled seats are assigned or still available for each user SKU."

**Show** (Run B)
1. **My Access → Approvals** as ThangVu. In replay, open request **4321ad9f…**.
2. **Logic Apps → digest-on-grant → Runs history** → **16:51:37 UTC** → **Start_Digest** → `properties.jobId`.
3. **aa-agent365-digest → Jobs → ca01e081…**, completed **16:52:29 UTC** → **Output → Report**.
4. Use the panel link to open **Digest Reports** → *Daily Organization Report* (23:52:24 Vietnam time).

**Say**
> The administrator checks who's asking, for what and for how long, then approves. Approval is the last click.
>
> Entra grants the assignment, the digest-on-grant Logic App receives the event, and a fresh Automation job starts. Less than a minute later it has read the organisation and its subscription SKUs.
>
> Here's the report: the default domain, and for each user SKU the enabled, assigned and available seats. It carries the same job ID as the Logic App output, so the report traces back to the run, the grant and the approval.
>
> Two identities are at work. The agent has the temporary Graph read. A separate Automation identity has its own permission to write to this folder.

## Scene 21 — Withdraw access before expiry

*Tag: 4 of 4. Panel: the administrator can close the access window early.*

**On screen** — "We still had time left on the grant. After removal, a fresh read returned HTTP 403. VerifyReadOnly keeps this final check from creating another request."

**Show** (Run B) — Package → **Assignments** → removal **6079be47…**, Fulfilled. Automation job **77e946d3…** with **VerifyReadOnly = true** → **HTTP 403 at 16:55:39 UTC**. Show that the Digest Reports folder is unchanged.

**Say**
> The grant still had most of its two hours left. The administrator removes it now.
>
> A fresh read returns HTTP 403. VerifyReadOnly makes sure this check can't raise a new request, and the report folder is unchanged. From grant to verified withdrawal took about four minutes.
>
> One precision: removal takes effect when the agent requests its next token. A token issued before the removal stays valid until it expires. That's why we check with a fresh token, and why grants should be short.

**Close the session** (stay on scene 21)
> Here's the full picture. For the assistant that works for Allan, we answered three questions: who owns it, where delivery stopped, and who acted with which agent and tool. For the agent that works on its own, we answered the fourth: access only when approved, for two hours, and withdrawn early with proof.
>
> That's the pattern [Partner] brings to customers:
> 1. **Inventory and ownership** for every agent.
> 2. **A guardrail baseline:** templates, tool control and labels enforced in answers and in mail.
> 3. **No standing access for autonomous agents:** access packages, approval and event-driven runs.
> 4. **A SOC pack:** queries that attribute user, agent and tool.
> 5. **Pilot exit evidence** for the customer's own agents.
>
> [Ask of Microsoft: for example, a joint customer pilot or co-sell nomination.]

---

## Appendix A — Evidence

### Policy Assistant

| Scene | Record | Value |
|---|---|---|
| 5, 9, 13 | Entra agent ID | `6c6ab71d-0f6e-437d-b1a1-153374d84772` |
| 10 | Rule / template | Contoso-Apply-Standard-A / TPL-Contoso-Standard-A, 1 agent, Success |
| 10 | Audit | 6 Dec 11:08:20 UTC, ControlStandard = Standard-A |
| 11 | Tool off / fresh session / restored | 14:09:30 / 14:24 (`DynamicServerToolsList = []`, conversation `7eb18d31-922d-4c42-bcc3-56e57121c09a`, Harbor USD 3,100) / 14:25:04 UTC |
| 11 | Gateway call after restore | 14:41:06 UTC, Allan, GetMyDetails, conversation `03e23c72-4ad4-4287-9133-8f6a1df573ad`, TraceId `5b86cf776c07cce28d376b9d39c4af54` |
| 12 | Public delivered | 6 Dec 10:07:57 UTC |
| 12–13 | Confidential blocked | 6 Dec 16:09:21 UTC, 550 5.7.171; conversation `eddcbebd-31bd-43bf-bff5-623f66be8f59`; message ID contains `JH0PR02MB6632B097DB3C2A84936BEE71D2482` |
| 13 | Timeline | SDK 16:09:19, Send in the same second, DlpRuleMatch 16:09:21 (BlockAccess, GenerateAlert) |
| 13 | Finance attribution | 5 Dec, *Friday workshop reference*: Allan, Policy Assistant, office365:SendEmailV2, conversation `e8598ef2-14e0-4b34-819a-02ab523a564c` |

### Digest agent, 7 December 2026 (UTC)

| Step | Run A (backup) | Run B (present this) |
|---|---|---|
| Initial denied job (scene 18) | **[add job ID]** | — |
| Request (scene 19) | `1925f0ea…`. Two request jobs **[add IDs]** returned the same request | `4321ad9f…` |
| Assignment | `c760073e…`, 16:27:58–18:27:58 | **[add assignment ID]** |
| Read (scene 20) | Job `2e721434…` at 16:28:53, "M365 Lab" (manual) | Grant event 16:51:37 → job `ca01e081…` completed 16:52:29 |
| Report | — | Daily Organization Report, 23:52:24 Vietnam time; one verified domain, six user SKUs |
| Removal (scene 21) | `97152c28…`, Fulfilled | `6079be47…`, Fulfilled |
| Denied after removal | Job `7b19c034…`, 16:30:23, HTTP 403 | Job `77e946d3…`, 16:55:39, HTTP 403; folder unchanged |

---

## Appendix B — Likely questions from Microsoft

| Question | Answer |
|---|---|
| Did Defender block the email before it was sent? | No. Exchange transport enforced the Purview rule (550 5.7.171). Defender alerted and correlated. Pre-execution blocking was not tested here. |
| Why not rely on the user's confirmation? | It catches the wrong recipient. It rarely catches the wrong attachment (scene 4). The label rule works after approval (scene 12). |
| Does removing the assignment kill a token the agent already has? | No. It applies on the next token request. That's why we verify with a fresh token and keep grants at 2 hours. |
| How exact is the attribution? | The message ID and agent/conversation ID joins are exact. Send-to-interaction uses user plus 30 seconds, so inspect every candidate if sends overlap. Here there was one. |
| Why is the Internal case shown as configuration only? | Only the Public and Confidential sends were recorded. We can run Internal live with an approved mailbox. |
| What if the agent is renamed? | Attribution uses the Entra agent ID (scenes 5, 9, 13). |
| Who can read the Digest report? | Site visitors. It holds aggregate licence counts and domains, and access can be narrowed. |
| Why an access package instead of a permanent permission? | No standing access. Each grant has an approver, an expiry and an audit trail, and it can be withdrawn early. |
| Is this GA? | Some components are in preview in this tenant (e.g. the Work IQ User MCP Server). Confirm before committing customer timelines. |
| Copilot showed a link to the Confidential file. Is that a leak? | The link alone doesn't reveal the contents, and the user's SharePoint permissions still apply. |

**Short version (≈ 20 min):** scenes 1, 3, 4, 5, 8, 10, 12, 13, 17, 18, 20, 21.

---

## Investigation queries

### Query 1 — combined user-agent-tool hunt

Recorded output: one row. Allan, Policy Assistant, office365:SendEmailV2, conversation `e8598ef2-14e0-4b34-819a-02ab523a564c`.

```kusto
let evidence = CloudAppEvents
| where Timestamp between (datetime(2026-12-05T18:10:00Z)..datetime(2026-12-05T18:16:00Z))
| extend r=RawEventData;
let matches = evidence | where ActionType == "DlpRuleMatch"
| where tostring(r.ExchangeMetaData.Subject) == "Friday workshop reference"
| project MessageId=tostring(r.ExchangeMetaData.MessageID), DlpTime=Timestamp;
let sends = evidence | where ActionType == "Send"
| project MessageId=tostring(r.Item.InternetMessageId), User=tostring(r.UserId), SendTime=Timestamp;
let interactions = evidence | where ActionType == "CopilotInteraction" and tostring(r) contains "SendEmailV2"
| project User=tostring(r.UserId), AgentId=tostring(r.AgentId), Conversation=tostring(r.CopilotEventData.ConversationId), InteractionTime=Timestamp;
let tools = evidence | where ActionType == "ExecuteToolBySDK" and tostring(r.ToolName) == "office365:SendEmailV2"
| project AgentId=tostring(r.AgentId), Conversation=tostring(r.ConversationId), Agent=tostring(r.AgentName), Tool=tostring(r.ToolName), ToolTime=Timestamp;
matches | where isnotempty(MessageId) | join kind=inner sends on MessageId
| join kind=inner interactions on User
| where abs(datetime_diff('second', SendTime, InteractionTime)) <= 30
| where isnotempty(AgentId) and isnotempty(Conversation)
| join kind=inner tools on AgentId, Conversation
| where abs(datetime_diff('second', SendTime, ToolTime)) <= 30
| project DlpTime, SendTime, User, Agent, AgentId, Conversation, Tool, MessageId
```

### Query 2 — attachment incident timeline

```kusto
CloudAppEvents
| where Timestamp between (datetime(2026-12-06 16:08:20) .. datetime(2026-12-06 16:10:30))
| where ActionType in ("DlpRuleMatch", "Send", "ExecuteToolBySDK", "CopilotInteraction")
| extend r = RawEventData
| where tostring(r) contains "JH0PR02MB6632B097DB3C2A84936BEE71D2482"
    or tostring(r) contains "eddcbebd-31bd-43bf-bff5-623f66be8f59"
| project Timestamp, ActionType, User=tostring(r.UserId), Agent=tostring(r.AgentName),
    Tool=tostring(r.ToolName), Rule=tostring(r.PolicyDetails[0].Rules[0].RuleName),
    Actions=tostring(r.PolicyDetails[0].Rules[0].Actions),
    MessageId=coalesce(tostring(r.ExchangeMetaData.MessageID), tostring(r.Item.InternetMessageId))
| order by Timestamp asc
```

### Query 3 — tool withdrawal and recovery

Expected row: 14:41:06 UTC, Allan, GetMyDetails. Leave the tenant settings as you found them.

```kusto
CloudAppEvents
| where Timestamp between (datetime(2026-12-06 14:40:00) .. datetime(2026-12-06 14:43:00))
| where ActionType == "ExecuteToolByGateway"
| extend r = RawEventData
| where tostring(r.TraceId) == "5b86cf776c07cce28d376b9d39c4af54"
| project Timestamp, User=tostring(r.UserId), Agent=tostring(r.AgentName),
    AgentId=tostring(r.AgentId), Tool=tostring(r.ToolName), TraceId=tostring(r.TraceId)
```

**If Hunting returns no rows:** check the tenant, the UTC range, CloudAppEvents availability, permissions and retention. Fall back to **Purview → Audit → Search** for `DlpRuleMatch`, then pivot to the user's `CopilotInteraction` events. If that also fails, use the recorded values in Appendix A.
