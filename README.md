# BMGenie case study

Turning up to 200 camera files into one finished property listing.

By [Mohsin Jamil](https://github.com/RandomMoh). The [web version](https://portfolio-randommohs-projects.vercel.app/case-studies/bmgenie) has an interactive before and after of the photo grouping.

![BMGenie's public website](assets/bmgenie-home.png)

BMGenie edits real estate photos. A photographer uploads a shoot, the exposures are blended and edited, and finished photos come back ready to list. I work on the website, the backend and the Android app, mostly on everything around the edit: getting files in, sorting them, surviving bad connections, and reviewing the results.

- My part: Website, backend and Android app, as one developer on a team
- Since: August 2026, ongoing
- Built with: Next.js, TypeScript, NestJS, PostgreSQL, React Native, Expo, Google Cloud, Stripe

## One listing is a lot of files

Rooms are hard to photograph. The window is too bright and the corners are too dark, so photographers take the same view several times at different exposures and blend them later. On BMGenie, a listing can start as 200 source files and end as at most 35 finished photos.

So a lot can go wrong before and after the edit. A photo can land in the wrong group. A large upload can die halfway through. Someone can close the app while it is working. Those are the problems I have spent most of my time on.

## Which photos belong together?

Each set of exposures has to become one group, because one group becomes one finished photo. A test shoot of 15 photos showed how easily that breaks: three views, five exposures each, but the site split them into groups of 5, 4, 1, 1 and 4.

Three things were fooling it. Some camera timestamps were out of order, the flash fired on some frames, and the comparison between dark and bright versions of the same room was too strict.

Before the fix, two photos were stranded in groups of their own:

![Before: 15 photos split into groups of 5, 4, 1, 1 and 4](assets/grouping-before.png)

After the fix, there is one group for each view:

![After: 15 photos in three groups of 5](assets/grouping-after.png)

The group sizes are from the real test shoot. The photos in these pictures are drawings, because the originals are private.

I changed the matching to look at the structure of the picture. It makes a small greyscale version of each photo, ignores areas that are blown out or fully black, and allows for a slightly shaky hand. Capture time, camera model and file number back up the match. A second pass then goes over the small leftover groups.

I checked it against 91 real RAW files in five camera formats. In a load test, grouping 200 photos took between 23 and 507 milliseconds on my desktop, depending on how much camera data the files carried.

It still makes mistakes. A plain white wall gives it little to compare, and a badly clipped photo can end up alone. That is why people can always split, merge and move photos themselves before anything is processed.

## Uploads that pick up where they stopped

One RAW photo can be tens of megabytes, and a phone can lose its connection at any point. Nobody should have to start the whole shoot again.

The Android app sends each original straight to cloud storage in 8 MB pieces. When the connection comes back, it asks storage how much arrived and carries on from there.

```mermaid
sequenceDiagram
  participant App
  participant Storage
  App->>Storage: Pieces 1 to 7
  Note over App,Storage: Connection drops
  App->>Storage: How much arrived?
  Storage-->>App: 7 pieces
  App->>Storage: Pieces 8 to 12
  Storage-->>App: Upload finished
```

The app also keeps its own copy of the chosen photos until the upload is done, so closing it by accident does not lose the shoot. A foreground service keeps the upload going while the person uses other apps. The website resumes dropped uploads too.

## Try it before making an account

Visitors can upload up to 100 photos and preview the edited results without signing up. I built the first version of this flow, and the team has kept improving it since.

Previews are smaller and carry a watermark, and the full-size files stay private. Changes a visitor makes are saved in their own browser, so refreshing the page keeps them. When they sign up, the finished photos move into the new account without being processed again.

![The public trial page, with an upload area and no sign-up required](assets/bmgenie-try.png)

Later I made the page lighter by loading the upload code only when it is needed. That took about 58 KB of compressed JavaScript off the first load.

## Trying again should not save it twice

If the signal drops right after you tap Save, the phone cannot tell whether the server got the request. Trying again might create the same customer twice.

I added a way to make those requests safe to repeat. An app can send a unique key with each one. If the same key arrives again, the server returns the first answer and does not run the work a second time. If the first request is still running, it tells the app to wait. If the key is reused for something different, it refuses.

It is switched on route by route, and requests without a key work as before, so older versions of the app did not break.

## Finding out why the menus felt slow

The pop-up menus in the Android app stuttered when they opened and when you dragged them. There were three causes. The drag was handled in JavaScript, so any other work held it up. The menu travelled the full height of the screen even when it was short. And its contents were redrawn as it moved.

I moved the drag and both animations to the native side, made the menu slide only its own height, and had it drawn once while it moves. Because every menu in the app shares one component, a single fix covered all of them.

## How I know it works

The app has 228 automated tests, covering things like grouping, credits and photo edits. Backend changes that depend on the database are tested on a real PostgreSQL database, including two requests arriving at the same moment.

Tests do not tell you whether a kitchen looks right. For that I use real shoots and go through the whole flow on a real phone. The grouping bug came from a real shoot.

BMGenie is still changing, and so is my part of it. I have not listed user or revenue numbers here because those belong to the company.

## About this repository

This is the written case study only. The production code is private, and there is no source code, customer data or credentials here. BMGenie's branding and product photos belong to BMGenie.

Questions are welcome at [mohsinddop2309@gmail.com](mailto:mohsinddop2309@gmail.com).
