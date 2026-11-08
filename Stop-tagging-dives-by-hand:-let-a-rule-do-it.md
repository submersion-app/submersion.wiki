One feature people tend to overlook is **logbook rules**: "if a dive matches this, do that." It's handy for classifying dives automatically instead of ticking boxes after every import. You set it up once, and it can run by itself every time you import from your dive computer.

<img width="1600" alt="rules-01-rules-page" src="https://github.com/user-attachments/assets/13f4ec05-fbaa-4c2f-83cb-1e19ba1e1888" />

\
**Example: mark every dive at a wreck site as a wreck dive.**

1. Go to **Settings > Manage > Rules** and tap **New rule**.
2. Name it, and choose when it runs: after import, after logging a dive by hand, or only on demand.
3. Under **If**, use the Builder: Site > Site types is Wreck. The editor shows how many dives match as you build it (214 of 700 in the sample logbook).
4. Under **Then**, choose **Add dive types: Wreck**.

<img width="1600" alt="rules-02-editor-builder" src="https://github.com/user-attachments/assets/5ba17a6a-33cf-4aee-91f4-2ca08dc99de2" />

\
Prefer typing? The Text tab shows the same condition: `site.types = "Wreck"`.

<img width="1600" alt="rules-03-editor-text" src="https://github.com/user-attachments/assets/5f9c7a28-921c-417b-b9f4-0142cec2389a" />

\
5. Run it. You get a preview of every dive that will change before anything is saved.

<img width="1600" alt="rules-04-preview" src="https://github.com/user-attachments/assets/f4a4cf9d-9f84-4339-ba3b-1245b252eb8f" />

<img width="1600" alt="rules-06-result" src="https://github.com/user-attachments/assets/c817ee45-7047-4015-a3a1-a2845fdebc94" />

\
6. Changed your mind? **Rule history** keeps every run, and each one can be undone.

<img width="1600" alt="rules-05-history-undo" src="https://github.com/user-attachments/assets/33c4cd0a-e419-42d5-905e-0248a9ba014b" />

\
Rules can also add tags, gear, buddies or courses, set the dive center, operator, boat or trip, and append to notes, and there are site rules too.