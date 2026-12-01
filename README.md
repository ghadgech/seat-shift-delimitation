# Seat Shift: Lok Sabha seats before and after delimitation

A single-page app. Pick a state and a district to see its 2011 Census population, how many Lok Sabha seats the state has today, and how many it would get under the proposed Delimitation Bill. It also shows the whole House seat by seat, a North / Central / West / East / North-East / South view, and a box where you can ask questions about the data ("Top 5 states by seats gained", "Compare Tamil Nadu and Uttar Pradesh", "Are southern states fairly represented?").

Open `index.html` in Chrome or Edge. No install or server needed.

A 3½ minute walkthrough video is at the top of the page (file: `Seat_Shift_Explainer.mp4`, captions: `Seat_Shift_Explainer.vtt`). The narration is an AI clone of the author's own voice, made with a tool licensed for non-commercial use, so please do not reuse the audio commercially. Keep the video files in the same folder as `index.html` if you download the project.

- **Seats belong to states, not districts.** The district figure is an estimate: district population divided by state population, times the state's seats. Real constituencies cross district lines.
- **Population** is the 2011 Census, using the district list as of 2011. Telangana and Ladakh are shown as separate units, as they are today. The district data comes from a public 2011 Census CSV ([nishusharma1608/India-Census-2011-Analysis](https://github.com/nishusharma1608/India-Census-2011-Analysis)); its total matches the census figure of 1,210,854,977.
- **Present seats** total 543. **Proposed seats** follow reported figures of a 50% rise per state with half rounded up (total 824). These are reported figures and **not confirmed**. If the final bill differs, change them in the "Edit proposed seats" table at the bottom of the page and every chart updates. Your edits are saved in your browser only.
- The "fairly represented" answers compare each region's share of seats with its share of 2011 population. That is a population-only yardstick. It cannot say what is fair; that is a policy question.
- The question box is not an AI model. It reads your wording and works out answers from the data on the page, so it works offline.

Not an official source. Check the seat figures against the final bill.
