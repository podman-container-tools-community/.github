# Contributing

Thanks for helping out! This organization only maintains **build and release configuration** for
community builds of Podman, Buildah and Skopeo and of what they need at run time (netavark,
aardvark-dns, containers-common). Changes to the tools themselves belong
[upstream](https://github.com/podman-container-tools).

These guidelines apply to everyone, whether a change is written by hand or with the help
of AI tools. Coding agents read the same rules through `AGENTS.md`. The skopeo, buildah
and podman repositories have their own `CONTRIBUTING.md`, which takes precedence there.

## What we accept

- Fixes and improvements to the goreleaser configuration, Dockerfiles, packaging and workflows.
- Support for new platforms or architectures.
- Documentation fixes.
- Dependency updates (most are handled by Renovate).

We don't accept patches to upstream source code, or changes that build from anything other than
the unmodified upstream release. That rule is what makes our builds verifiable. The one exception
is a commit from upstream's main branch without which a release does not build for our targets:
it is kept as a patch file that names the upstream commit, and the release notes say so
(aardvark-dns, `hack/patches/`).

## How to contribute

1. Open an issue first for anything larger than a small fix, so we can agree on the approach.
2. Fork the repository and create a branch.
3. Sign off every commit (`git commit -s`) to certify the [Developer Certificate of Origin](https://developercertificate.org/).
4. Keep pull requests focused. Pull requests run a dry-run build, which has to pass.
5. Explain in the pull request what you changed and how you tested it, and whether you used
   AI tools (see [AI guidance](#ai-guidance)).

Each build repository's `CONTRIBUTING.md` holds its rules and describes how its build works,
how to run its tests and its release workflows.

## Reporting problems

- A problem with our binaries, images, packages or release process: open an issue in the matching
  repository.
- A bug in the tool itself: reproduce it with an official build and report it upstream.
- A security issue: see [SECURITY.md](SECURITY.md).

## AI guidance

Using AI tools to help write your pull request is acceptable, but as the author you are
responsible for understanding every change. If you used AI tools to prepare your pull
request, disclose it in the description. Something like "This PR was written in part with
the assistance of generative AI" is enough.

Listing an AI tool as co-author, co-signing commits with an AI tool, or adding an
`Assisted-by`, `Co-developed-by` or similar trailer is not allowed. The `Signed-off-by`
line is yours: it certifies the DCO.

The commit message and the pull request description are how you tell maintainers and
other contributors why a change is made. Don't let AI write the commit message: it tends
to become a wall of text with code-level details that misses the original motivation. A
pull request with such a description is not reviewed until that is fixed.

Don't leave the first review of AI-generated changes to the reviewers. Review and test
them yourself before you open the pull request. Reviewers may ask about AI-assisted code,
and if you can't explain why a change was made, the pull request is closed.

Answer review comments yourself, without AI tools. Reviewers want to talk with you, not
with generated replies. If you don't engage with the reviewers directly, the pull request
is closed.

## This repository

The organization's `.github` repository. GitHub uses its files as defaults for every
repository in podman-container-tools-community that has none of its own:

```
profile/README.md                    organization profile page
CONTRIBUTING.md                      contributing guide
CODE_OF_CONDUCT.md                   Code of Conduct
SECURITY.md                          security policy (private vulnerability reporting)
.github/ISSUE_TEMPLATE/              issue forms and their chooser configuration
.github/pull_request_template.md     pull request template
```

Nothing here is built or released. Rules for changing it:

- Work through pull requests; never push to `main`. Sign off every commit
  (`git commit -s`) for the DCO.
- Text here applies to all three tools. Keep it in line with the READMEs of the build
  repositories (trust model, supported platforms, where to report what), and change
  those together when the facts change.
- The organization is an independent community effort, not upstream: keep the notice
  that it is not affiliated with or supported by the upstream maintainers.
- The Code of Conduct contact is [@jkroepke](https://github.com/jkroepke).
- Everything for contributors belongs in this file. `AGENTS.md` only points here and
  adds notes for coding agents; don't repeat these rules there.

## Code of Conduct

Everyone taking part is expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
