# vote_dad

Publishes <https://vote.civictechdc.org>, a site about how U.S. elections are run.

This repository holds no site code. The code and the data pipeline are in
[dad_data](https://github.com/civictechdc/dad_data), and the site is in its `site/` folder.

[`publish.yml`](.github/workflows/publish.yml) runs once a day. It takes the newest data release and
site code, builds every page as a plain file, checks the result in a browser, and publishes it to
GitHub Pages. If a check fails, the site stays as it was.

To publish right away, open the **Actions** tab, choose **Publish the site**, then **Run workflow**.
GitHub pauses daily runs after 60 days without a commit here. The same page has the button to turn them back on.

Settings this depends on, under **Settings > Pages**: the source is **GitHub Actions**, and the custom
domain is `vote.civictechdc.org`.
