# Career Portfolio Dashboard (CPD)

Keep your experience, achievements and skills on your computer and use them to build tailored résumés and cover letters.

The **Visuals V3 overview** shows your four most recent active jobs and the share of achievements ready for your résumé. Filter jobs by stage, open a posting or select an unfinished achievement to edit it. On smaller screens, résumé readiness appears first.

![Career Portfolio Dashboard overview, shown in Demo mode](docs/screenshots/overview.png)

- **Start a New Portfolio**: upload an old résumé (PDF, DOCX or TXT) to pre-fill your roles, achievements, skills and profile, or start from scratch. The résumé is read locally in your browser and you review the results before anything is saved.
- **Experience, Achievements, Roles, Skills**: one library of everything you've done, with metrics and sources
- **Résumé builder and Saved résumés**: pick the roles, achievements and skills for each target job; export or upload résumés
- **ATS readability score**: checks how well a résumé document can be parsed (see [docs/ats-readability.md](docs/ats-readability.md))
- **Cover letters**: drafts tied to a saved résumé and job
- **Saved jobs**: keep postings and notes together; supported job boards can be imported by URL
- **Optional AI help**: live job search, job matching and achievement rewrites (XYZ format) when you connect an OpenAI API key

Every section starts blank, so you begin with a clean slate. **Demo** in the sidebar opens a demo version of the whole dashboard, filled in with a sample profile built from public information about Elon Musk (not affiliated with or endorsed by him; the cover letter and saved jobs are fictional templates), at `http://127.0.0.1:58325/?demo`. Select **Exit demo** in the banner at the top to return to your portfolio. Demo changes disappear when you leave or reload. The demo data lives in `dist/seed.js`.

## Screenshots

The setup screens show an empty workspace. The remaining screenshots use the sample portfolio in **Demo mode**.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/setup.png" alt="Setup screen with the recommended Demo and the privacy note"><br><b>Get started.</b> Try the Demo first, then start your own portfolio. Your data stays on your computer.</td>
    <td width="50%"><img src="docs/screenshots/new-portfolio.png" alt="Start a new portfolio dialog"><br><b>Start a new portfolio.</b> Import an old résumé (PDF, DOCX or TXT) or start from scratch.</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/achievements.png" alt="Achievements table with impact and résumé readiness"><br><b>Achievements.</b> Every accomplishment with its date, role, category, impact and résumé readiness.</td>
    <td><img src="docs/screenshots/achievement-editor.png" alt="Achievement editor with X, Y and Z fields"><br><b>XYZ achievement editor.</b> Turn a bullet into Outcome (X), Measurement (Y) and Approach (Z), with tips and examples.</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/resume-builder.png" alt="Résumé builder with ATS score and live preview"><br><b>Résumé builder.</b> Pick content for a target job and watch the résumé and its ATS readability score update live.</td>
    <td><img src="docs/screenshots/saved-resumes.png" alt="Saved résumés with ATS readability score"><br><b>Saved résumés.</b> Keep a version per job, each with its ATS readability score.</td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/saved-jobs.png" alt="Saved jobs with status tracking"><br><b>Saved jobs.</b> Save postings, track their status and tailor a résumé or cover letter to each one.</td>
  </tr>
</table>

## Privacy

Your portfolio is stored on your own computer, outside the project folder:

- macOS: `~/Library/Application Support/Career Portfolio Dashboard/` (override with `CPD_PORTFOLIO_DIR`)

The server listens only on `127.0.0.1`. Importing a job by URL contacts the job site. If you set `OPENAI_API_KEY` and use AI features, CPD sends the relevant text to the OpenAI API with `store: false`.

## Quick start

Requires Python 3.10+ (standard library only; no packages to install).

```bash
python3 server.py
```

Open <http://127.0.0.1:58325>. Set `CPD_PORT` to use a different port (the macOS app and installer expect the default).

To enable the AI features:

```bash
OPENAI_API_KEY=sk-... python3 server.py        # optional: OPENAI_MODEL=<model>
```

## macOS app and login service (optional)

Double-click `Install-CPD.command`. It builds a small Dock app (needs Xcode command-line tools), installs it to `~/Applications`, and adds a login service that keeps the dashboard running. See [macos/README.md](macos/README.md) for details and how to remove it.

## Single-file version

`python3 build-local.py` regenerates `dist/dashboard.js` and writes `Career-Portfolio-Dashboard.html`, a standalone copy of the UI with everything inlined.

## Tests

```bash
for f in tests/*.cjs; do node "$f"; done   # includes tests/resume-import.cjs
PYTHONPATH=. python3 tests/portfolio-store.py
PYTHONPATH=. python3 tests/native-job-posting.py
```

## Third-party code

`dist/vendor/` contains [PDF.js](https://github.com/mozilla/pdf.js) (Apache-2.0) and [mammoth.js](https://github.com/mwilliamson/mammoth.js) (BSD-2-Clause), used to read uploaded résumés in the browser. The dashboard also bundles [Inter](https://github.com/rsms/inter) under the SIL Open Font License 1.1 for offline use. All three license notices are included.

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for how to run the project, run the tests, and open a pull request.

## License

MIT. See [LICENSE](LICENSE).
