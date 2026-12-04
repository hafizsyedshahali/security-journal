# Hafiz's Security Journal

Source of **[blog.shahali.dev](https://blog.shahali.dev)**: regular technical posts on networking, endpoint and network defense, cloud security, threat management and SOC work, by Hafiz Syed Shah Ali (AI Engineer · SOC Analyst · Security Automation).

Each post explains one topic in my own words, with the logs, commands and questions that matter during an investigation.

## What's in it

- **Posts** in series: Networking, Cloud, Introduction to Cybersecurity, Endpoint Security, Network Defense, Cyber Threat Management, Cyber Security 101 and Projects. The [Start here](https://blog.shahali.dev/learning-path/) page lists every post in order.
- **[Certifications](https://blog.shahali.dev/certifications/)**: certificates and course completions, with verify links where the issuer offers one.
- **Comments** through [giscus](https://giscus.app), which stores them in this repository's GitHub Discussions.

## Run it locally

You need Ruby and Bundler.

```sh
bundle install
bash tools/run.sh        # serves the site at http://127.0.0.1:4000
bash tools/test.sh       # production build + html-proofer link check
```

## Deploy

[`pages-deploy.yml`](.github/workflows/pages-deploy.yml) builds the site with Jekyll and deploys it to GitHub Pages on every push to `main`.

## Credits

- Theme: [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy), set up from [chirpy-starter](https://github.com/cotes2020/chirpy-starter) (MIT, see [LICENSE](LICENSE)).
- Font: [Mona Sans](https://github.com/github/mona-sans) (SIL Open Font License, see [`assets/fonts/mona-sans/OFL.txt`](assets/fonts/mona-sans/OFL.txt)).

## Links

- Portfolio: [shahali.dev](https://www.shahali.dev/?ref=github)
- [LinkedIn](https://www.linkedin.com/in/hafizsyedshahali)
- Email: [hafizsyedshahali@gmail.com](mailto:hafizsyedshahali@gmail.com)
