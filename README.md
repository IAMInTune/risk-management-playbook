# Risk Management Playbook

By Katie Greathouse. First published December 16, 2024. Updated December 2026.

This playbook draws on years spent analyzing risks, working through changing challenges and helping to protect organizations. It started as a school project where I was asked to prioritize a list of risks. Before I could rank anything, I needed the program behind the ranking. What began as a classroom exercise grew into a practical guide, which I now share here.

It assumes you already have a security program and strategy. Use it to refine what you have, bring teams together and rank risks in a way that supports the business.

**In this project:**

- [Risk terms in plain language](RISK_TERMS.md): start here, so everyone means the same thing
- [Risk register template](risk_register_template.csv): download it and replace the example row
- [Build a culture of reporting](REPORTING_CULTURE.md): the section I promised when I first shared this playbook
- [How to contribute](CONTRIBUTING.md): add your ideas and lessons

| Section | What it answers |
| --- | --- |
| [1. Why it matters](#1-why-a-risk-management-program-is-essential) | What do we get from this? |
| [2. Build the program](#2-steps-to-build-a-risk-management-program) | What are the steps? |
| [3. Audience and reporting](#3-who-needs-to-see-the-risks) | Who needs to know what? |
| [4. Transparency](#4-transparency-in-risk-management) | How open should we be? |
| [5. Prioritizing](#5-prioritize-risks) | What do we fix first? |
| [6. Frameworks](#6-choose-a-framework) | Which standard fits? |
| [7. Tools and teamwork](#7-tools-and-teamwork) | How do teams work together? |

## A risk most companies will recognize

Someone leaves on a Friday. Their email and laptop are shut off that day. Three months later, an access review finds they can still sign in to one app that a team bought by itself. IT never knew it existed.

Nobody did anything wrong on purpose. The process had a gap.

**The risk scenario:** because some apps aren't connected to single sign-on, a former employee could still reach company data.

| Step | What it looks like |
| --- | --- |
| Inherent risk | 4 x 4 = 16, high |
| Controls today | A checklist when people leave |
| Residual risk | 3 x 4 = 12, medium |
| Treatment | Mitigate |
| Treatment plan | Find every app, connect the important ones to single sign-on, and review access every quarter |
| Target risk | 2 x 4 = 8, medium |

**The lesson:** the fix isn't blaming the person who forgot. It's making the right thing happen without anyone having to remember.

To find gaps like this one, try my [access review tool](https://github.com/IAMInTune/enterprise-access-review).

## 1. Why a risk management program is essential

Every company takes risks. A good program makes sure you choose them on purpose, instead of finding out about them after something goes wrong.

## 2. Steps to build a risk management program

### Step 1: Define the scope and goals

- Tie the program to business goals, such as financial stability, efficiency or compliance.
- Choose focus areas, such as cybersecurity, compliance, operations, vendors and AI.
- **Agree on risk appetite:** how much risk leaders will accept to reach those goals. Write it down. Without it, every risk is an argument.

### Step 2: Identify and rank risks

- **Asset inventory:** list what matters most, such as customer data, intellectual property and key systems.
- **Threat analysis:** ask what could go wrong, such as cyberattacks, natural disasters or new regulations.
- **Vulnerability assessment:** look for weak spots in processes, systems and controls.
- **Risk scoring:** rate how likely each risk is and how much it would hurt, using the [rating scale](#rate-each-risk).

Write each risk as a **risk scenario**, one clear sentence: **"Because of** [cause]**,** [event] **could happen, which would** [impact]**."** "Phishing" is a topic. "Because some staff still use text-message codes, a phishing attack could expose customer data" is a risk scenario someone can act on.

### Step 3: Choose a treatment

Every risk gets one of four treatments:

| Treatment | Meaning | Example |
| --- | --- | --- |
| Mitigate | Add controls to make it less likely or less harmful | Require multi-factor authentication |
| Avoid | Stop the activity | Don't collect data you don't need |
| Transfer | Shift part of the risk to someone else | Insurance or contract terms |
| Accept | Live with it, on purpose | A leader signs off, with a review date |

To mitigate a risk, use a mix of controls, clear policies and training. Write the steps, owner and due date in a **treatment plan**. **An accepted risk with no name and no date isn't accepted. It's ignored.**

### Step 4: Set up tools and processes

- Pick a tool your team will really use. A spreadsheet that's current beats a platform that isn't.
- Define how a risk gets reported, reviewed, assigned and closed.

Keep these in your risk register. The [template](risk_register_template.csv) has them ready to fill in:

| Field | Why it matters |
| --- | --- |
| Risk ID | Lets everyone point to the same risk |
| Risk scenario | Everyone understands the same thing |
| Category | Groups similar risks, such as access or vendors |
| Owner | One person, not a team |
| Inherent and residual risk | Shows whether your controls are helping |
| Target risk | Shows where you'll be when the plan is done |
| Treatment and treatment plan | Mitigate, transfer, avoid or accept, and the steps to get there |
| Controls and tasks | Connects the risk to the work |
| Due date and next review | Keeps it moving |

### Step 5: Monitor and review

- **Watch continuously** with dashboards, vulnerability scans and security monitoring.
- **Review regularly** to check that the program works and the register is current.
- **Practice** with incident simulations.
- **Lower residual risk only when a control is working.** Planned work belongs in the target score.

### Step 6: Communicate

- Give executives a short summary and the decisions you need from them.
- Give operating teams the detail they need to act.
- Use dashboards and alerts to keep people informed between meetings.

## 3. Who needs to see the risks

| Audience | Their role | What they see |
| --- | --- | --- |
| Executive leadership | Oversee risk and make big decisions | Top risks, business impact and decisions needed |
| Risk and compliance | Run the register and drive the work | Everything |
| IT and security | Fix technical risks and weak spots | Risks to systems, data and infrastructure |
| Legal and regulatory | Manage legal and compliance risks | Risks tied to laws and contracts |
| Business units | Spot and manage risks in their own work | Risks that affect their area |

### How often to update

| Risk level | Update |
| --- | --- |
| High | Weekly, or as things change |
| Medium and low | Monthly or quarterly |

Use dashboards, regular risk meetings and a short summary written for each audience.

## 4. Transparency in risk management

| Benefits | Downsides |
| --- | --- |
| **Teamwork:** people solve problems together | **Overload:** too much detail hides what matters |
| **Better decisions:** people know the risks they're taking | **Exposure:** sensitive weaknesses can leak |
| **Accountability:** everyone knows who owns what | **Slow decisions:** too many people in the room |

**Find the balance:**

- **Role-based access:** people see the risks that relate to their work.
- **Layered reporting:** summaries for leaders, detail for the teams doing the work.
- **Confidentiality:** protect details an attacker could use.

Transparency also has to flow **up**. If people are afraid to report bad news, your register only shows what's comfortable. That's why I added a guide to [building a culture of reporting](REPORTING_CULTURE.md).

## 5. Prioritize risks

### Use a risk matrix

This is the quick version. It works well in a first meeting.

| | Low impact | High impact |
| --- | --- | --- |
| **High likelihood** | Put preventive measures in place | Act now, with dedicated resources |
| **Low likelihood** | Document and review from time to time | Watch it and have a backup plan |

### Rate each risk

Use numbers when you need to compare many risks. Rate likelihood and impact from 1 to 5, then multiply them.

**Risk score = likelihood x impact**

| Rating | Likelihood | Impact | Example loss, as a share of yearly revenue |
| --- | --- | --- | --- |
| 5 | Almost certain | Severe | Over 10% |
| 4 | Likely | Major | 5% to 10% |
| 3 | Possible | Moderate | 1% to 5% |
| 2 | Unlikely | Minor | 0.1% to 1% |
| 1 | Rare | Minimal | Under 0.1% |

The score sets the risk level and who can accept it:

| Score | Risk level | Who can accept it |
| --- | --- | --- |
| 15 to 25 | **High** | CEO or board |
| 5 to 14 | **Medium** | Department head |
| 1 to 4 | **Low** | Risk owner |

**Example:** a phishing attack that's likely (4) and would do major harm (4) scores 16, which is high. If working controls bring the likelihood down to 3, it scores 12, which is medium.

Give each risk up to three scores:

| Score | What it tells you | In the example |
| --- | --- | --- |
| Inherent risk | Where you'd be with no controls | 16, high |
| Residual risk | Where you are now, with working controls | 12, medium |
| Target risk | Where you'll be when the treatment plan is done | 8, medium |

If you track only two, keep residual and target. The loss limits and approvers are examples, so set your own with your leaders. Money isn't the only harm, either. Raise the impact if people could get hurt, or if you'd break a law or lose customer trust.

### Break a tie

When two risks have the same score, ask:

1. Which one breaks a promise to a customer or a law?
2. Which one gets worse if we wait?
3. Which one can we fix quickly?

A score is a judgment call, not a measurement. For your biggest risks, try estimating the loss in dollars. It changes the conversation with leaders.

### Watch what's changing

- **AI:** wrong answers, data leaks and tools nobody approved. See my [AI governance guide](https://github.com/IAMInTune/ai-governance-guide).
- **Vendors and supply chain:** know who you depend on. See my [third-party risk framework](https://github.com/IAMInTune/third-party-risk-framework).
- **Cybersecurity:** keep watching for new threats and weak spots.

## 6. Choose a framework

| Framework | Best for |
| --- | --- |
| [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) | Organizing cybersecurity risk |
| [NIST IR 8286 Rev. 1](https://csrc.nist.gov/pubs/ir/8286/r1/final) | Connecting cybersecurity risk to business risk |
| ISO 31000 | A general approach to any kind of risk |
| COSO ERM | Linking risk to strategy and performance |
| COBIT | Aligning IT governance with the business |
| FAIR | Estimating risk in dollars |
| [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | AI risk |

Pick one to organize your program. Borrow from the others when you need them.

## 7. Tools and teamwork

| Tool type | Examples | What it's good for |
| --- | --- | --- |
| GRC platforms for smaller teams | Vanta, Drata | Risks, controls and evidence in one place, with a quick start |
| GRC platforms for larger companies | Optro (formerly AuditBoard), LogicGate, ServiceNow | Custom workflows across audit, risk and compliance |
| Security monitoring (SIEM) | Splunk, Microsoft Sentinel, Google Security Operations, CrowdStrike | Spotting threats and speeding up response |
| Security data lakes | Snowflake, Databricks | Keeping and searching large amounts of security data, alongside a detection tool |
| Dashboards | Power BI, Tableau, Snowsight | Showing trends in a way leaders can use |
| Team chat | Slack, Microsoft Teams | Quick answers during reviews and incidents |
| Project tracking | Jira, Asana | Making sure fixes get done |

These are examples, not endorsements. Checked December 2026. Names and features change, so compare a few before you buy.

**Make them work across teams:**

- Connect them to systems that teams already use.
- Use the same templates and scoring everywhere.
- Share dashboards, so everyone sees the same picture.
- Train people. A tool nobody understands is a cost, not a control.

## Start in 90 days

| When | Do this | You'll have |
| --- | --- | --- |
| Days 1 to 30 | Agree on terms, the rating scale and risk appetite. Ask each team for its top three worries. | One shared language and a first list |
| Days 31 to 60 | Write each worry as a risk scenario. Score it, name an owner and choose a treatment. | A working risk register |
| Days 61 to 90 | Take the top five to leaders. Get decisions, start the work and set the next review. | Funded plans and a regular meeting |

Start with 10 to 20 risks. A short list people act on beats a long one nobody reads.

## See it in action

My [risk assessment case study](https://github.com/IAMInTune/risk-assessment-case-study) applies this thinking to a fictional company, with a full risk register, a heat map and a plan for leaders.

## Sources

- Smartsheet: [Ultimate Guide to Enterprise Risk Management](https://www.smartsheet.com/enterprise-risk-management-guide) and [ERM Implementation](https://www.smartsheet.com/content/implementing-enterprise-risk-management)
- Riskonnect: [6 Risk Management Best Practices](https://riskonnect.com/risk-management-information-systems/6-risk-management-best-practices-to-elevate-your-program/)
- ZenGRC: [5 Best Practices for Risk Management](https://www.zengrc.com/blog/5-best-practices-for-risk-management/)
- Risk Management Magazine: [10 Tips for an Effective ERM Program](https://www.rmmagazine.com/articles/article/2024/05/02/10-tips-for-developing-an-effective-erm-program)
- Aragon Research: [6 Emerging Risk Management Trends in 2024](https://aragonresearch.com/6-emerging-risk-management-trends-in-2024/)
- Splunk: [Top Risk Management Frameworks](https://www.splunk.com/en_us/blog/learn/risk-management-frameworks.html)

## What changed since 2024

| Added | Why |
| --- | --- |
| Risk appetite, risk scenarios and four treatments | The first version explained how to rank risks, but not how to decide |
| A 1 to 5 rating scale and [shared risk terms](RISK_TERMS.md) | Teams need the same numbers and the same words |
| AI risk | It's now part of most companies' daily work |
| A guide to reporting culture | I promised it, and it's the part tools can't fix |
| Updated frameworks and tools | NIST has released new versions, and the tools market has moved on |

---

Scoring and risk terms follow [Vanta's risk scoring guide](https://help.vanta.com/en/articles/15089318-risk-scoring), so the playbook is easy to use with its risk register. This project isn't affiliated with Vanta.

This is general guidance. Adapt it to your organization.

Free to use, share and adapt with credit to Katie Greathouse, under the [Creative Commons Attribution 4.0 license](LICENSE.md).
