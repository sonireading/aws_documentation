# Amazon Augmented AI (A2I): Human review for invoice processing

## What is Amazon Augmented AI?

Amazon Augmented AI (Amazon A2I) is a human-in-the-loop service that helps applications route selected machine-learning predictions or document-processing results to people for review. It is useful when automated results are uncertain, when business rules require human approval, or when a quality-control sample must be reviewed.

A2I does not replace the machine-learning or document-analysis service. It provides the human-review workflow around that service: a **human review loop** is created, a reviewer completes a task using a configured UI, and the reviewed result is made available to the application.

A2I is commonly discussed with Amazon SageMaker and Amazon Textract. The example below uses Textract to extract invoice fields and A2I to request review when configured confidence or business rules require it.

## Example use case: invoice extraction and approval

A company receives supplier invoices through a web portal or email intake process. It wants to automatically extract invoice number, supplier, invoice date, line items, tax, and total amount. Most straightforward invoices can be processed automatically, but uncertain or unusual results should be checked by an employee.

![Invoice processing with Amazon Textract and A2I human review](../images/a2i-invoice-human-review.svg)

### End-to-end flow

1. **Invoice upload:** A supplier or employee uploads a PDF or image. The original document is stored in an Amazon S3 input bucket.
2. **Start processing:** An S3 event, Amazon EventBridge rule, or application API invokes an AWS Lambda function to start the processing workflow.
3. **Extract fields:** Lambda calls Amazon Textract (for example, AnalyzeExpense for invoice/receipt analysis) to identify text and structured expense fields.
4. **Evaluate the result:** The application evaluates Textract confidence values and business rules. Examples include a low-confidence invoice number, missing supplier name, a total that does not match the sum of line items, or an invoice above an approval threshold.
5. **Create a human loop when needed:** If the configured review conditions are met, the application starts an A2I human loop using the appropriate flow definition. The task includes the document and the fields that need review.
6. **Human review:** A reviewer opens the assigned task in the configured workforce experience, checks the source invoice and extracted values, and corrects or confirms the fields.
7. **Retrieve the reviewed result:** A2I writes the human-loop output to the configured S3 output location. The application retrieves and validates the result.
8. **Persist and continue:** Lambda stores the normalized invoice and review status in DynamoDB, then continues downstream processing such as ERP integration, accounts-payable approval, or payment scheduling.
9. **No-review path:** If the automated result passes the configured thresholds and business checks, the application can proceed without creating a human loop.

> **Important:** A2I human-loop activation conditions and task templates are configured as part of the flow definition and integration. The application should also enforce business validations (such as arithmetic checks and supplier rules); confidence scores alone do not guarantee that an invoice is correct.

## Main AWS components

| Component | Responsibility |
|---|---|
| Amazon S3 — input bucket | Stores uploaded invoice PDFs/images. |
| Amazon EventBridge / S3 event notification | Starts processing when a document arrives. |
| AWS Lambda | Coordinates extraction, evaluates review conditions, starts/retrieves human-loop work, and persists results. |
| Amazon Textract | Extracts text and structured invoice/expense fields from documents. |
| Amazon Augmented AI (A2I) | Creates and manages human review loops for selected results. |
| A2I flow definition | Defines the human task UI, workforce, task settings, and output location. |
| Human workforce | Reviews and corrects selected extraction results. Depending on the use case, use a private workforce or an eligible external workforce option. |
| Amazon S3 — output location | Stores A2I human-loop output and reviewed results. |
| Amazon DynamoDB | Stores invoice status, extracted fields, review state, and processing references. |
| Amazon CloudWatch | Provides logs, metrics, and alarms for processing and review operations. |

## Key A2I concepts

- **Human loop:** A unit of human review for a specific input, created when review is required.
- **Flow definition:** Configuration that connects the human task UI, workforce, task settings, and output destination.
- **Human task UI template:** The interface presented to reviewers. It can show the source document alongside extracted fields and instructions.
- **Workforce:** The group of people eligible to complete review tasks. Options and availability depend on the A2I task type and AWS offering.
- **HumanLoopName:** A unique identifier for a human loop. Use a stable application identifier and ensure retries do not create duplicate reviews.
- **Human-loop output:** The review result written to the configured S3 output location and made available to the application.

## How the review decision works

A simplified application decision might look like this:

| Condition | Action |
|---|---|
| Required fields present, confidence meets configured threshold, and business checks pass | Continue automatically; record that no human review was needed. |
| One or more required fields have low confidence | Create an A2I human loop. |
| Supplier, tax, or total validation fails | Route to human review or a separate exception queue according to business policy. |
| Reviewer confirms/corrects the fields | Store reviewed values and continue processing. |
| Review cannot be completed or output is invalid | Keep the invoice in a pending/manual-exception state and alert an operator. |

Thresholds shown in a real implementation should be tuned using representative documents and measured error rates. Different fields may need different thresholds.

## A2I with Textract vs. a custom ML application

- **Textract integration:** Use the supported Textract–A2I integration for document analysis tasks when its supported API, task type, and activation conditions meet the use case. For invoice/receipt extraction, evaluate the Textract AnalyzeExpense integration and its current A2I support.
- **Custom task type:** For an application that produces its own model predictions or business output, the application can use the A2I custom task workflow and create human loops through the A2I API.
- **SageMaker model workflows:** A2I also supports human review patterns for supported SageMaker inference workflows.

Check the current AWS service documentation for supported API operations, Regions, task types, and workforce options before implementation; A2I integrations and console experiences are service-specific.

## AWS Console walkthrough

1. Open **Amazon SageMaker AI** in the AWS console and locate **Augmented AI / Human review workflows** (console navigation labels can change).
2. Create or inspect a **flow definition**. Configure the human task UI, workforce, task description/instructions, and S3 output location.
3. For a Textract integration, configure the supported Textract analysis operation and the human-loop activation conditions that match the review policy.
4. Upload a sample invoice to the input S3 bucket and trigger the application flow.
5. When the review condition is met, inspect the human loop and its status in the A2I experience.
6. Open the reviewer task, verify the source invoice and extracted fields, then submit the corrected or confirmed values.
7. Inspect the output in the configured S3 location and confirm that the application has persisted the reviewed result and updated the invoice status.
8. Use CloudWatch logs and application correlation IDs to investigate failed extraction, human-loop creation, or result processing.

The diagram in this guide is an illustrative architecture, not a screenshot from a live AWS account.

## Design and operational considerations

- **Protect document data:** Invoices can contain names, addresses, bank details, tax identifiers, and commercial information. Restrict S3, reviewer, and output access; apply encryption, retention, and audit policies appropriate to the data.
- **Avoid duplicate human loops:** Use a stable invoice/review identifier and make event handling idempotent. Check whether a loop already exists before creating another after a retry.
- **Track separate statuses:** Maintain business statuses such as `RECEIVED`, `EXTRACTED`, `AWAITING_REVIEW`, `REVIEWED`, `APPROVED`, and `EXCEPTION`. Do not treat a Lambda invocation or human-loop status as the complete invoice lifecycle.
- **Handle review delays:** Human review is asynchronous. Keep the invoice pending while waiting, and define escalation, reminder, timeout, and manual exception procedures.
- **Validate reviewer output:** Check required fields, data types, totals, and allowed values before sending data to an ERP or payment system.
- **Measure quality:** Track the percentage routed to review, correction rates by field, review turnaround time, and downstream exception rates. Use these measures to tune thresholds and improve upstream extraction.
- **Keep an audit trail:** Store document references, model output, reviewed values, reviewer/task identifiers where appropriate, timestamps, and final decision according to retention policy.

## A2I vs. AWS Step Functions

These services solve different parts of a workflow and can be used together:

| Service | Role |
|---|---|
| Amazon A2I | Provides the human-review task and human-loop lifecycle. |
| AWS Step Functions | Orchestrates the broader business process, including waiting for review completion, timeouts, retries, and downstream actions. |

For a larger accounts-payable process, Step Functions can coordinate upload processing, Textract extraction, the decision to request review, waiting/polling or event-driven continuation, approval, and ERP handoff. A2I supplies the reviewer experience; Step Functions supplies the application-level orchestration.

## Interview-ready summary

**Amazon A2I adds human review to machine-learning workflows.** For invoice processing, Textract extracts invoice data automatically. If confidence thresholds or business rules indicate uncertainty, A2I creates a human review task. A reviewer corrects or confirms the extracted fields, the reviewed output is stored in S3, and the application saves the final result and continues downstream processing. This combines automation speed with human oversight for uncertain cases.

## Operational checklist

- [ ] Store source documents and review output in appropriately protected S3 locations.
- [ ] Define review thresholds using real document samples and field-level quality measurements.
- [ ] Configure the correct A2I flow definition, UI template, workforce, and output location.
- [ ] Make event processing and human-loop creation idempotent.
- [ ] Handle pending, completed, failed, and expired/abandoned review scenarios.
- [ ] Validate reviewed data before downstream financial processing.
- [ ] Monitor review volume, turnaround time, corrections, and processing failures.
- [ ] Confirm current Region, API, integration, and workforce support before deployment.
