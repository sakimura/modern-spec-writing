# Modern Spec Writing Guidelines

## Scope

This document provides guidance for specification authors and editors.
The goals are to help them:

* write specifications that humans can understand; and
* provide enough information in those specifications for AI systems to create implementations and test requirements.

## Suggested Provisions

### 1. Clear Scope

**1.1** State what the document specifies in the opening paragraph of the specification.

### 2. Normative References

**2.1** Give the version and link for each external specification needed to interpret the document.

**2.3** Identify the external rules that implementations must use.

### 3. Terms and Definitions

**3.1** Put definitions after normative references.

**3.2** Definitions MUST NOT contain requirements or recommendations.

**3.3** Import external terms without redefining them.

[Example 1](#example-1) shows an imported-term statement.

#### Example-1

> **Imported terms (non-normative)**
>
> This statement imports OAuth terms without defining them again.
>
> `From [RFC6749]: Client, Authorization Server`.

### 4. Abbreviations

**4.1** List each abbreviation and symbol with its meaning in a table before the main content.

### 5. Actors

**5.1** Define actors before their requirements.

**5.2** Identify each actor as a conforming actor or an external actor, such as a browser.

**5.4** Use one line or table row per actor definition.

### 6. Goal

**6.1** State the problem and the intended result.

**6.2** State the assumptions and limits of each security claim.

### 7. Interactions and Cross-References

**7.1** Show interactions in a Mermaid `sequenceDiagram`.

**7.2** Use Mermaid `autonumber` as the only source of message numbers.

**7.4** Use Mermaid notes for commentary that has no message number.

**7.5** Label each message with its provision IDs and key parameters.

**7.6** Link each variable to its steps and provisions.

**7.7** If a sentence about an interaction needs three or more provision IDs, put the complete provision-to-step mapping in a table.

**7.8** Check that actors, message order, parameters, and conditions agree across diagrams, tables, and provisions.

**7.9** Label optional paths and illustrative choices.

**7.10** Identify the figure number and message number in interaction reference tables.

**7.11** Identify local actions that have no message step. Do not add messages only to number those actions.

**7.12** Give each figure, table, and example a number and a title. Use a separate number sequence for each type.

**7.13** Refer to each figure, table, or example by its number.

**7.14** Validate each diagram with its diagram tool before review.

**7.15** Put the explanation before cross-reference details.

**7.17** Use Markdown headings as link targets. For a figure, table, or example, use its type and number, such as `#### Example-1`.
Put the descriptive title on the next line.

**7.18** Check internal links in the intended Markdown preview tools.

**7.19** For quoted content, put the link-target heading immediately before the block quote.

### 8. Active Voice and Actor Ownership

**8.1** Use the responsible actor as the grammatical subject of each provision.

**8.2** For external actors, specify what a conforming actor must send or expect. Assign obligations only to conforming actors.

[Example 2](#example-2) makes the responsible actor the subject.

#### Example-2

> **Actor ownership (non-normative)**
>
> This sentence makes the Client responsible for checking the signature.
>
> “The Client MUST verify the signature.”

### 9. Labeled, Atomic Provisions

**9.1** Use one instruction per sentence. Write each provision as one sentence on a separate line or in a separate numbered item.

**9.2** Give each provision a unique ID.

**9.3** State the applicable condition, the action, and the expected result.

**9.4** Give each failure action its own provision that cites the input rule or check that failed.

**9.6** Distinguish receipt of a message from acceptance as valid.

**9.7** Use these prefixes:

#### Table-1

**Provision prefixes**

| Prefix | Keywords |
| --- | --- |
| `REQ` | MUST or MUST NOT. |
| `REC` | SHOULD or SHOULD NOT. |
| `PERM` | MAY. |

**9.8** When rewriting a specification, preserve unspecified failure behavior. Record the gap instead of adding a failure action.

[Example 3](#example-3) shows atomic provisions and a separate failure action.

#### Example-3

> **Atomic provisions (non-normative)**
>
> The first two provisions separate the presence of a parameter from its value.
>
> **REQ1.1**: To request Form Post Response Mode, the Client MUST include `response_mode` in the Authorization Request.
>
> **REQ1.2**: When the Client requests Form Post Response Mode, the Client MUST set `response_mode` to `form_post`.
>
> Each provision has one action and one ID.
>
> The next pair shows a check and a separate failure action.
> It uses [RFC 6749, Sections 3.1.2.3 and 3.1.2.4](https://www.rfc-editor.org/rfc/rfc6749.html#section-3.1.2.3).
> It is not a complete OAuth validation procedure.
>
> **REQ2.1**: The Authorization Server MUST validate a supplied `redirect_uri` under RFC 6749, Section 3.1.2.3.
>
> **REQ2.2**: If the check in `REQ2.1` fails, the Authorization Server MUST NOT automatically redirect the User Agent to that URI.

### 10. Simplified Technical English (STE)

**10.1** Use Simplified Technical English (ASD-STE100).

**10.2** Use at most 20 words per provision or instruction sentence. Use at most 25 words per descriptive sentence.
Count words using [ASD-STE100, section 8](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf#page=110). Exclude the provision label.

**10.4** Use the same term for the same concept.

### 11. Value and Encoding Constraints

**11.1** Use a Markdown table or JSON Schema.

**11.2** State types, allowed values, prohibited values, and presence rules.

**11.3** Distinguish prohibited values from unspecified cases.

**11.4** State whether lists are complete or permit extensions.

**11.5** State where case matters.

**11.6** Distinguish data values from their encoded forms.

**11.7** Identify quotation marks used as delimiters and those that are part of a data value.

**11.9** Use these seven constraint table columns: `Variable / Parameter`, `Context`, `Rule reference`, `Type`, `Presence`, `Allowed Values`, and `Disallowed Values`.

**11.10** For each length limit, state the unit and the representation to measure. Give or cite the rules for counting, escaping, and encoding.
When rewriting, flag any missing rule.

**11.11** Put the governing provision IDs in the `Rule reference` column. Put detailed interaction references in the provision-to-step table.

[Example 4](#example-4) shows the required variable-constraint columns.

#### Example-4

> **Variable constraints (non-normative)**
>
> The table specifies the exact value of `response_mode` when requesting Form Post Response Mode.
>
> **Table 2 — Example variable constraints**
>
> | Variable / Parameter | Context | Rule reference | Type | Presence | Allowed Values | Disallowed Values |
> | --- | --- | --- | --- | --- | --- | --- |
> | `response_mode` | Requesting Form Post Response Mode | `REQ1.1`, `REQ1.2` | String | Required | Exact string `form_post` | Any other value in this context |

### 12. Wire Examples

**12.1** Put wire messages in fenced code blocks.

**12.2** Show at least one wire example for each specified success flow and each distinct error response format.

**12.3** Mark illustrative examples as non-normative.

**12.4** Put references to the applicable figures, message steps, and provisions at the end of each example.

**12.5** Examples MUST NOT add requirements.

**12.6** Make sure that the wire examples follow the applicable rules for byte counts, escaping, and encoding.

**12.7** Identify placeholders and omitted data.

**12.8** Introduce each example next to the provision or interaction it explains. Place the example immediately after its introduction.

**12.12** In Markdown, enclose the entire example in one block quote. Omit the end label.

**12.14** Open each example with one sentence that states what it shows.

A full wire message is not needed for each case.

### 13. Test Requirements

**13.1** Use test vectors or test requirements for detailed cases.

**13.2** For each input constraint, test at least one value of each applicable kind (valid and invalid).
Test each specified boundary. Include the nearest value on each side when it exists.

**13.3** Give the expected result for each case and its governing provision.

[Example 5](#example-5) shows a test condition and its expected result.

#### Example-5

> **A test requirement (non-normative)**
>
> This test checks that the Client requests the exact `form_post` value.
>
> - **Provision**: `REQ1.2`.
> - **Condition**: The Client requests Form Post Response Mode.
> - **Observation**: Read `response_mode` in the generated request.
> - **Expected result**: The decoded value is exactly `form_post`.
>
> The input to this test is the Client's output.
> It does not define how a server must handle other values.

### 14. AI Interoperability Testing

**14.1** Test before the specification becomes final.

**14.2** Give the same document to at least two different AI models.

**14.3** Ask each model to produce its own implementation and test requirements independently.

**14.4** Do an interoperability test with the implementations.

**14.5** Compare each model’s implementation behavior and test requirements with the provisions.

**14.7** Record the models, inputs, assumptions, and results.

**14.8** Use disagreements to find ambiguities in the document.
