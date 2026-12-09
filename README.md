# pages-hosting-test

A throwaway test of GitHub Pages and scheduled GitHub Actions. It holds only dummy content and will be deleted.

- `site/`: a tiny static site published to GitHub Pages.
- `.github/workflows/schedule-probe.yml`: runs every hour, at minute 0 and minute 23, so start delays can be measured from the run list.
- `.github/workflows/new-item.yml`: run by hand; opens a pull request adding a dummy catalogue item, to try review by merging.
