# Contributing to Nexment

Thank you for your interest in contributing to Nexment.

Nexment is built around open-source software, collaboration, and shared learning. We appreciate people who improve our projects, report problems, share ideas, and help the ecosystem grow.

However, **not every Nexment project is open to external contributions at all times.** Each project has its own goals, development stage, and contribution policy.

Before contributing, please follow the process below.

---

## 1. Read the Project Guidelines

Before making any changes, read the project's `CONTRIBUTING.md`, if available, along with its `README.md`.

Project-specific guidelines take precedence over these organization-wide guidelines where they provide more specific instructions.

Nexment projects may differ in their development stage, contribution policies, and maintenance capacity. Some projects may welcome external contributions, while others may be experimental, maintained by a small team, or temporarily closed to contributions.

Check whether the project is accepting contributions and whether your proposed change aligns with its goals.

If a project is not accepting contributions, do not submit unsolicited pull requests. You may still report issues or discuss ideas if the project permits it.

---

## 2. Check Existing Issues

If contributions are welcome, review the project's issue tracker before starting work.

- Check whether an issue already describes the problem or feature.
- Read the discussion and existing proposals.
- Check whether someone is already working on it.
- Confirm that the issue is still relevant and unresolved.

**Do not start work on an issue that has already been resolved or is actively being addressed by someone else.**

For substantial changes, comment on the relevant issue and wait for maintainer feedback when required by the project.

If your idea does not have an existing issue, open one first when the project's guidelines require it.

---

## 3. Read the Documentation

Before writing code, read the project's `README.md` and relevant documentation.

Understand the project's:

- Purpose and scope
- Architecture
- Development setup
- Coding conventions
- Testing requirements
- Contribution workflow

Do not assume that every Nexment project uses the same language, tools, architecture, or workflow.

**Follow the instructions provided by the individual project.**

---

## 4. Fork and Clone

Unless the project specifies another workflow, fork the repository and clone your fork locally.

```bash
git clone https://github.com/nexmentorg/REPOSITORY.git
cd REPOSITORY
```

Add the original repository as an upstream remote if needed:

```bash
git remote add upstream https://github.com/nexmentorg/REPOSITORY.git
```

Create a separate branch for your contribution:

```bash
git switch -c your-change-name
```

Keep each branch focused on a single logical change.

If you have direct write access to a repository, follow that project's guidelines regarding branches, commits, and pull requests.

**Do not assume every Nexment repository uses the same workflow.**

---

## 5. Make Your Changes

Keep contributions focused, maintainable, and consistent with the project's existing conventions.

- Solve the problem described in the issue.
- Avoid unrelated refactoring.
- Follow the project's coding style.
- Add or update tests when appropriate.
- Update documentation when your changes affect user-facing behaviour.
- Keep commits focused and meaningful.
- Never include secrets, credentials, private information, or unrelated generated files.
- Avoid unnecessary dependencies or architectural complexity.

If you discover that the scope of your work needs to change significantly, discuss it with the relevant maintainers before continuing.

---

## 6. Test Your Changes

Before submitting a pull request, run the relevant tests, formatters, linters, and other checks specified by the project.

Review your own changes and confirm that they address the intended problem.

**Do not claim that tests passed if you did not run them.**

If a required check cannot be completed, explain why in your pull request.

---

## 7. Submit a Pull Request

Before opening a pull request, check the repository for:

- `PULL_REQUEST_TEMPLATE.md`
- `.github/PULL_REQUEST_TEMPLATE/`
- Project-specific pull request instructions

If a template is provided, use it and complete every applicable section.

Your pull request should clearly explain:

- What you changed.
- Why the change is necessary.
- Which issue it addresses, if applicable.
- How you tested the changes.
- Any relevant limitations or considerations.

Push your branch to your fork and open a pull request against the appropriate branch of the original repository.

Submitting a pull request does not guarantee acceptance. Maintainers may request changes, decline the contribution, or close it if it falls outside the project's scope, quality standards, or maintenance capacity.

---

## 8. Review and Follow-Up

Maintainers may request changes, ask questions, or explain why a contribution does not fit the project's direction.

Respond constructively and address requested changes when appropriate.

A pull request is not guaranteed to be accepted simply because it follows these guidelines. Maintainers are responsible for protecting the project's quality, scope, stability, and long-term direction.

Do not repeatedly submit rejected changes without addressing the relevant feedback.

---

## 9. Respect the Community

All contributions must follow the [Nexment Code of Conduct](CODE_OF_CONDUCT.md).

Harassment, hostile behaviour, deliberate disruption, and disrespect toward contributors or maintainers are not acceptable.

Technical disagreement is welcome when expressed constructively.

**Critique the code, the design, or the idea — not the person.**

---

## 10. Questions and Support

For project-specific questions, consult the project's documentation and use its designated communication channels when available.

For organization-wide questions, contact [contact@nexment.org](mailto:contact@nexment.org).

Nexment's communication channels and contribution processes may evolve as the organization develops. Follow the instructions published in the relevant repository rather than assuming that every project follows the same process.

---

Thank you for helping Nexment grow through thoughtful contributions.