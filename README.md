# AveFold Assignment

[Open the live profile](https://avefold-assignment-indol.vercel.app/) · [Run the matching tests](https://avefold-assignment-indol.vercel.app/?test) · [Vardan Agarwal’s portfolio](https://vardanagarwal.dev/)

I built a personal profile card for AveFold’s Software Engineer application. A recruiter can see my core skills, open my work and contact links, or paste a job description to compare its technical requirements with my profile.

## Run locally

Download [index.html](./index.html) and open it in a modern browser. The page works offline, including the illustration, avatar, icons and matching logic. No package installation, server, build step or API key is required.

## Try the Recruiter Fit Check

Paste the following into the job description field and select **Analyze fit**.

> We use React, JavaScript (JS), Postgres, version control and Kubernetes.

The result is **80%**. React, JavaScript, PostgreSQL and Git match my profile. Kubernetes appears under **Let’s discuss**. Select **Copy summary** for a short pitch based on those results. If clipboard access is blocked, the page selects the text for manual copying.

## How scoring works

The comparison uses two dictionaries in `index.html`. The first describes my technical skills. The second covers additional technologies and requirements that are useful to discuss.

1. Normalize case and spacing, then recognize complete phrases and common aliases.
2. Count each recognized skill once. For example, JS and JavaScript share a point, and Next.js alone does not imply a separate JavaScript requirement.
3. Divide matched skills by all distinct recognized skills and round to the nearest percent. A description with no shared skills gets guidance instead of a score.

The supplied AveFold description produces **13 of 14 recognized skills (93%)**. Performance tuning appears under **Let’s discuss** because the role mentions performance issues and I haven’t listed tuning separately.

The percentage measures keyword coverage. The matcher ignores unknown terms and does not assess seniority, context, negation or the relative importance of different requirements.

## Design and privacy

- The canvas draws a daytime or nighttime landscape. The layout switches from a split card to a compact banner on smaller screens.
- The page reads the system theme before rendering and saves an explicit choice in local storage when available.
- Native controls, visible focus indicators, status messages and reduced-motion styles support keyboard and motion-sensitive users.
- Job descriptions stay in the browser. The page does not save them or send them to an external service.

## Verification

Open the [test URL](https://avefold-assignment-indol.vercel.app/?test) and open the browser’s developer console. For a local copy, append `?test` to the file URL. The expected final line is `Matching tests: 8 passed, 0 failed`.

The tests cover empty and unrelated text, aliases, duplicates, compound framework names, word boundaries, general versus specific terms, and the full AveFold job description.

For a manual UI check, try 320px, 768px and 1440px in both themes. Tab through the links and form, switch themes and reload, submit an empty field, then analyze the example above and paste the copied summary into a text editor.

## Deployment

Vercel serves the static HTML directly. To publish your own copy from a signed-in Vercel CLI session, run `npx vercel --prod` from the project directory. The Vercel ignore file limits the upload to the page.

Built by [Vardan Agarwal](https://github.com/ferbisbuildin) with OpenAI Codex.
