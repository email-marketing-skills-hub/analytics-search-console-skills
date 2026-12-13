# Worked example: search click to qualified lead

The data below is synthetic. No connection is needed for the exercise.

| Landing page | GSC clicks | GA4 Google organic sessions | Valid leads | Qualified leads | Next test |
| --- | ---: | ---: | ---: | ---: | --- |
| /pricing | 520 | 480 | 20 | 11 | Clarify the plan-to-demo action; avoid interrupting checkout |
| /guides/first-campaign | 2,300 | 2,000 | 40 | 8 | Try a relevant embedded checklist form vs no form |
| /signup | 190 | 180 | 18 | 9 | Verify form error handling on mobile before adding popups |

Match date, Google-organic scope and a canonical-to-landing-page map. If joining tables, first aggregate each source to the agreed page/date grain. Leave unmatched rows visible. Do not join individual Search Console query rows to a page’s GA4 revenue or multiply outcomes by the number of query rows. A click is not a session.

**Follow-on test.** A control of 2,000 eligible sessions yields 40 leads (2.0%) and eight qualified leads (0.4%). A comparable treatment of 2,000 yields 60 leads (3.0%) and six qualified leads (0.3%). Even if bounce falls, the result does not show a win for qualified leads. Check assignments, tracking and sample adequacy before drawing a conclusion. Keep profit, checkout completion and accessibility guardrails, and use a verified no-popup holdout if estimating the impact of a popup itself.

**Poptin implementation if relevant.** Compare one contextual inline form or delayed targeted popup to a suitable control. Bind one authorized event path, keep poptinView separate from actual signups, and don't assume every poptinSubmit is a form lead. QA a real-success state in a controlled environment, then validate downstream qualified leads in aggregated CRM data before rolling out. Do not add the form address or input values to GA4.
