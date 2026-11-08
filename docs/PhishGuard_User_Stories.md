# PhishGuard User Stories

### 3.2 User Stories

These stories describe the proposed PhishGuard application. The primary actors are the Gmail User, Administrator / Maintainer and Automated Controller / System. The final two sections describe optional technical components in the same role-based format; they are not additional human users.

The user connects Gmail, and the backend automatically retrieves a configured email batch. Manual email selection is not required. The stories express intended requirements, not claims that the features have already been implemented.

#### Gmail User

1. **Connect Gmail Securely**  
   As a Gmail User,  
   I want to connect my Gmail account through read-only OAuth authorisation,  
   so that PhishGuard can retrieve emails without collecting my Gmail password.

2. **Receive Automatic Email Screening**  
   As a Gmail User,  
   I want to have the backend automatically retrieve and assess a configured number of emails after connection,  
   so that I can receive assessments without selecting messages individually.

3. **View Assessment Progress**  
   As a Gmail User,  
   I want to see the progress and completion status of the email batch,  
   so that I know which messages have been processed and whether any assessments are incomplete.

4. **View Email Risk Levels**  
   As a Gmail User,  
   I want to see a Low, Medium or High risk assessment for each successfully assessed email,  
   so that I can prioritise messages that may require further checks.

5. **Inspect Supporting Evidence**  
   As a Gmail User,  
   I want to view highlighted warning signs and the specific evidence supporting an assessment,  
   so that I can understand why the email was flagged.

6. **Understand Explanations and Actions**  
   As a Gmail User,  
   I want to receive a plain-language explanation and practical verification steps,  
   so that I can make an informed decision before responding to a suspicious message.

7. **Recognise Assessment Limitations**  
   As a Gmail User,  
   I want to see missing information, AI failures and incomplete assessments clearly,  
   so that I do not mistake an incomplete assessment or a Low result for a guarantee of safety.

8. **Manage Assessment History**  
   As a Gmail User,  
   I want to view previous assessments and delete their local records,  
   so that I can revisit findings and control the assessment information retained on my computer.

9. **Disconnect Gmail**  
   As a Gmail User,  
   I want to disconnect my Gmail account and remove the locally stored connection credentials,  
   so that PhishGuard stops retrieving emails through that connection.

#### Administrator / Maintainer

10. **Restrict Administrative Access**  
   As an Administrator,  
   I want to access configuration functions through an appropriately protected administrative interface,  
   so that only authorised maintainers can change detection behaviour.

11. **Manage Detection Rules**  
   As an Administrator,  
   I want to create, update and disable detection rules,  
   so that technical checks can be refined as requirements and test evidence develop.

12. **Configure Risk and Escalation Thresholds**  
   As an Administrator,  
   I want to adjust risk thresholds and the criteria used to escalate emails to local AI,  
   so that the application can balance detection quality and processing overhead using evaluated settings.

13. **Configure Automatic Retrieval**  
   As an Administrator,  
   I want to configure the email batch size and retrieval policy,  
   so that the backend selects a defined set of messages automatically within resource limits.

14. **Select and Update the Local Model**  
   As an Administrator,  
   I want to select a tested local model or install a suitable updated model version,  
   so that the application can use a model appropriate to the available hardware and evaluation results.

15. **Manage Prompts and Inference Settings**  
   As an Administrator,  
   I want to maintain prompts, output schemas, context limits and inference timeouts,  
   so that AI analysis remains structured, bounded and suitable for the intended workflow.

16. **Test and Activate Configuration Changes**  
   As an Administrator,  
   I want to test detection changes before activating a versioned configuration,  
   so that changes can be reviewed for incorrect findings, unsupported explanations and performance regressions.

17. **Review Detection Performance**  
   As an Administrator,  
   I want to compare rule-only, LLM-only and hybrid results using the same labelled evaluation emails,  
   so that I can assess detection quality, explanation support, latency and resource usage.

18. **Manage Optional Capabilities**  
   As an Administrator,  
   I want to enable or disable the restricted agent and injection detector and configure their policies,  
   so that optional features are introduced deliberately and can be evaluated separately.

#### Automated Controller / System

19. **Retrieve the Configured Email Batch**  
   As an Automated Controller,  
   I want to automatically retrieve the configured email batch after successful Gmail connection,  
   so that email screening starts without manual message selection.

20. **Parse and Normalise Email Content**  
   As an Automated Controller,  
   I want to extract supported message bodies, headers, sender information and URLs while recording unavailable information,  
   so that detection components receive consistent inputs and explicit coverage limitations.

21. **Run Deterministic Detection Checks**  
   As an Automated Controller,  
   I want to apply the active detection rules to every retrieved email that can be assessed,  
   so that each message receives reproducible technical screening before any AI escalation.

22. **Route Emails for Local AI Analysis**  
   As an Automated Controller,  
   I want to apply the configured escalation criteria to rule findings and available evidence,  
   so that emails requiring deeper analysis are processed by the local model.

23. **Validate AI Findings**  
   As an Automated Controller,  
   I want to validate structured model output and verify its supporting evidence references,  
   so that unsupported AI claims do not become trusted detection findings.

24. **Generate Hybrid Risk Assessments**  
   As an Automated Controller,  
   I want to combine verified technical and AI findings using the configured risk policy,  
   so that the displayed risk level is traceable to the available evidence.

25. **Produce Evidence-Based Explanations**  
   As an Automated Controller,  
   I want to prepare concise explanations and recommended actions from supported findings,  
   so that users receive understandable guidance consistent with the assessment.

26. **Preserve Useful Results During Failures**  
   As an Automated Controller,  
   I want to retain available rule findings and mark the assessment partial when required AI processing fails,  
   so that a model error does not erase technical evidence or appear as a completed hybrid assessment.

27. **Store Results and Report Progress**  
   As an Automated Controller,  
   I want to save assessment records, configuration versions, completion states and limitations locally and report batch progress,  
   so that users can inspect results and maintainers can trace how assessments were produced.

28. **Handle Data and Content Safely**  
   As an Automated Controller,  
   I want to keep inference local, protect credentials separately and treat email content as untrusted data,  
   so that the assessment workflow avoids external AI disclosure and unintended execution of email instructions.

#### Optional: Restricted AI Agent

29. **Review Available Assessment Context**  
   As a Restricted AI Agent,  
   I want to review the email and technical findings within the permitted assessment context,  
   so that I can identify whether predefined additional checks may help clarify the risk.

30. **Request Predefined Checks**  
   As a Restricted AI Agent,  
   I want to request checks only from the configured allowlist using structured arguments,  
   so that the backend can validate each request before permitting execution.

31. **Use Verified Check Outcomes**  
   As a Restricted AI Agent,  
   I want to use backend-returned check results and explicit failures as evidence,  
   so that my final assessment reflects checks that actually ran rather than assumed tool behaviour.

32. **Respect Execution Limits**  
   As a Restricted AI Agent,  
   I want to operate within configured time and check budgets and return an assessment or explicit failure,  
   so that agent-assisted analysis remains bounded and can fall back to technical findings.

#### Optional: Prompt-Injection Detection Model

33. **Screen Untrusted Content**  
   As a Prompt-Injection Detection Component,  
   I want to screen email content before it reaches the generative model or agent when injection screening is enabled,  
   so that suspected embedded instructions can be identified before generative processing.

34. **Return Structured Detection Results**  
   As a Prompt-Injection Detection Component,  
   I want to return a structured detection result or an explicit screening error,  
   so that the backend can apply the configured policy without treating the detector as an execution authority.

35. **Support Safe Handling of Flagged Content**  
   As a Prompt-Injection Detection Component,  
   I want to provide detection outcomes that allow the backend to skip generative processing when content is flagged or screening fails under the proposed policy,  
   so that technical findings can remain available without passing that content to the generative model.

36. **Support Traceable Security Warnings**  
   As a Prompt-Injection Detection Component,  
   I want to provide a detection status that can be recorded with the assessment,  
   so that the application can explain why generative analysis was restricted without claiming the detector guarantees protection.

#### Scope Clarifications

- Administrator and Gmail User are separate permission roles; the same person may hold both in a local deployment.
- Updating the local model means selecting or installing a model version and changing its settings. Model retraining and fine-tuning are not core requirements.
- The core application uses rules first and conditional local AI analysis. When enabled, the restricted agent is an alternative generative analysis path.
- The optional injection detector returns a signal; the backend enforces the handling policy. The proposed policy skips generative AI if content is flagged or screening fails and preserves technical findings.
- Detector screening applies before generative processing when that feature is enabled. It is not a guarantee that all prompt injection will be detected.
- The agent cannot execute arbitrary commands. The backend checks requested operations, arguments and remaining execution budget.
- Gmail API and Google OAuth are external collaborators. SQLite, the rule engine and Ollama support the system stories rather than acting as human stakeholders.
- Periodic mailbox monitoring, automatic blocking, attachment malware analysis and Outlook integration are outside these core user stories.
