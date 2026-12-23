# Gemini Notebook: Sites

Last verified: 2026-12-22

## Model purpose
Builds an interactive web page from your sources, such as a dashboard, tracker or visual explainer. 18+ [NLM-11] [NLM-22].

## Context window
Not officially documented as of 2026-12-22.

## Reasoning or effort controls
Not applicable.

## Parameters (supported / unsupported)
The chat request is the only input described [NLM-11]. API: Not officially documented in the API pages opened.

## Output-format control
Describe it in the prompt. The site opens from Studio or a new tab and can be downloaded [NLM-11].

## Tool use
Not applicable.

## Practices

### 1. Ask to "make a site" and describe its use
- **Practice:** Start with an explicit request for a site. Then state the type, its parts and what people will do with it.
- **Applies to:** Sites, requested in chat; web app
- **Why it works:** Google documents this request followed by a description.
- **Example:**
  - Before: `Visualize the sales data.`
  - After: `Make a site: a quarterly sales dashboard. Filter by region and product, show a trend chart, and list the ten largest changes below it.`
- **Evidence:** [NLM-11], [NLM-22]; T1; High

### 2. Ask for inputs that save
- **Practice:** Request checkboxes, notes or text fields when you will return to the site.
- **Applies to:** Sites; web app
- **Why it works:** Sites save selections and inputs. On a shared site, each person sees only their own.
- **Example:**
  - Before: `Make a site listing the project tasks.`
  - After: `Make a site to track my project tasks: a checkbox, due date and notes field for each, grouped by phase.`
- **Evidence:** [NLM-11]; T1; High for the behavior

## Known failure modes
- Not a shared workspace: users do not see each other's inputs [NLM-11].
- Editing a finished site is not described [NLM-11]. Put requirements in the first request (inference).

## Changes from the previous version
New feature, launched 2026-11-16 on the web, with mobile announced as coming [NLM-22].
