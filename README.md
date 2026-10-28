# BMGenie: a property photo workflow

A case study by [Mohsin Jamil](https://github.com/RandomMoh).

[Read the visual case study](https://portfolio-randommohs-projects.vercel.app/case-studies/bmgenie) · [Visit BMGenie](https://bmgenie.ai/) · [Contact](mailto:mohsinddop2309@gmail.com)

![BMGenie public website](assets/bmgenie-home.png)

## At a glance

Property photographers need more than a finished image. They need to bring in a shoot, understand what is processing, review the results, and get the right files out. My work on BMGenie covers the web and mobile experience around that workflow.

- My work: Web, backend and mobile development.
- Product: property photo editing for web and mobile.
- Stack I worked with: Next.js, TypeScript, NestJS, PostgreSQL, React Native, Expo, Google Cloud, Stripe.

## The edit is only part of the job.

A property shoot can contain several exposures of the same room. Before any processing happens, those source files need to become understandable groups. After processing, the user needs a clear way to review each result, make adjustments, and download the listing.

I worked across those handoffs: the public trial, authenticated listing tools, the processing service, and the mobile app. The frontend and backend source remain private. This case study explains the product decisions and my contributions at a level I can share publicly.

## Make the next step obvious.

On the upload flow, I worked on adding more photos without replacing the existing selection, explicit reset behavior, exposure grouping, and clearer progress. Upload and processing states have different jobs, so each needs feedback that explains what is happening.

For review, I worked on image previews, edit-modal navigation, undo and redo, and a clearer path between previewing and editing. Trial users can inspect a lower-resolution, watermarked result before committing to an account.

I also worked on the mobile photo editor and interaction feedback. The app uses the backend processing flow, while local editing controls need their own navigation, saved state, and touch behavior.

## One shoot, with a clear path through it.

The user selects source photos and checks the groups. Processing happens in the background, with visible status for each result. The review stage then brings previews, editing and delivery into the same listing workflow.

A trial preview and an account-owned listing have different access rules. Keeping those rules on the server allows the web and mobile interfaces to use the same account permissions and purchase state.

## Keep the clients consistent.

Shared processing on the backend keeps the website and mobile app from developing separate interpretations of the same finish. The clients send the selected options; the server coordinates processing and returns job state.

Long-running work needs more than a spinner. I worked on feedback around uploads and generation, clearer failure messages, and flows that let users understand the difference between waiting, retrying and starting over.

For image quality, I worked on making the two finishes distinct. Luminous targets a bright, clean lighting balance. Pure retains the captured lighting while improving exposure and detail. Both need to preserve the actual colors of walls, furnishings and other materials.

I also worked on frontend loading performance and deployment checks. Those changes need to coexist with analytics and the rest of the product, rather than treating a single performance score as the whole result.

## A useful workflow has to survive the details.

Adding photos, waiting for processing, moving between images and saving an edit can each feel small in isolation. Together, they determine whether someone trusts the product enough to finish a listing.

This is ongoing product work. I judge changes against the actual source images and complete user flows. A cleaner prompt, a passing build or a better score is useful evidence, but none of them alone proves that the product works better for the person using it.

## Workflow overview

```mermaid
flowchart LR
  A[Web or mobile upload] --> B[Source grouping]
  B --> C[Background processing]
  C --> D[Preview and review]
  D --> E[Image adjustments]
  E --> F[Account-owned delivery]
```

This diagram describes the user workflow. It is not a production infrastructure map.

## About this repository

The production frontend and backend are private. This repository contains the case-study write-up and a screenshot of the public product website. It does not contain production source code, processing instructions, credentials, infrastructure identifiers or private customer records.

The focus here is my contribution to the product workflow. I do not claim sole authorship of BMGenie, and I have not attached unverified usage, revenue or performance figures.

BMGenie branding and product photography belong to their respective owners. The homepage screenshot is included to identify the product discussed in this case study.
