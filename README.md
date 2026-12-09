# Canvas Planner

A small personal tool that turns upcoming Canvas coursework into a weekly to-do list. You tap one big **Make Planner** button (it installs as a home-screen app on your phone). That button triggers a Microsoft Power Automate flow, which calls this Flask app to collect the week's tasks and add them to a planner.

## How it works

1. `GET /` serves a single-button page (`templates/index.html`). It's set up as a PWA, so you can add it to your iOS or Android home screen.
2. Pressing the button sends a POST to a Power Automate HTTP trigger (`FLOW_URL`).
3. The flow calls `POST /update_planner` on this app.
4. For each course in `COURSE_SETTINGS`, the app uses the Canvas API to walk the course modules. It collects assignments, pages, discussions, and quizzes that are due between today and 7 days from now, skipping anything you've already submitted.
5. Each item becomes a task with a name, link, due date (in Pacific time), course bucket, and category tags such as `Quiz`, `Reading/Video`, `Short Essay`, and `Discussion`. Per-course `TAG_RULES` assign the tags based on item names and types. `CUSTOM_RULES` can skip items, and anything left unmatched is tagged `Miscellaneous`.
6. The app returns the task list as JSON for the flow to add to the planner.
