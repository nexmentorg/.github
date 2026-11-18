# Contributing to Nexment

Thanks for wanting to contribute to Nexment.

Nexment is built around open-source software, collaboration, and shared learning. You can contribute by improving code, fixing bugs, reporting problems, sharing ideas, improving documentation, or helping other people use our projects.

One important thing first:

**Not every Nexment project is open to external contributions at all times.**

Projects may be experimental, under heavy development, maintained by a small team, or temporarily closed to outside contributions. Each repository may also have its own rules.

So before you start building something, check the project first.

---

## 1. Check the Project

Start by reading the project's:

- `README.md`
- `CONTRIBUTING.md`, if available
- Other documentation relevant to development

Project-specific guidelines take precedence over these organization-wide guidelines.

Check whether the project is currently accepting contributions and whether your idea fits its current direction.

If a project is not accepting contributions, please do not open unsolicited pull requests. You can still report bugs or discuss ideas if the project allows it.

---

## 2. Check Existing Issues

If contributions are welcome, look through the issue tracker before starting work.

Check whether:

- The problem or feature already has an issue.
- Someone is already working on it.
- The issue is still relevant.
- There is already a proposed solution.
- The issue has been closed or resolved.

**Please do not start work on something that someone else is already actively working on.**

For larger changes, discuss your idea in the relevant issue before writing code when the project requires it.

If there is no relevant issue, open one first when the project's guidelines ask you to.

---

## 3. Understand the Project

Before changing code, understand what you're working with.

Look at the project's:

- Purpose and scope
- Architecture
- Development setup
- Coding conventions
- Testing requirements
- Build and release process
- Contribution workflow

Different Nexment projects may use completely different languages, tools, architectures, and workflows.

**The repository you're contributing to is the source of truth.**

---

## 4. Fork, Clone, and Branch

Unless the project says otherwise, fork the repository and clone your fork locally.

```bash
git clone https://github.com/nexmentorg/REPOSITORY.git
cd REPOSITORY
```

Add the original repository as an upstream remote if needed:

```bash
git remote add upstream https://github.com/nexmentorg/REPOSITORY.git
```

Create a branch for your work:

```bash
git switch -c your-change-name
```

Keep branches focused on one logical change.

If you already have direct write access to a repository, follow that repository's workflow instead.

**Do not assume every Nexment repository uses exactly the same Git workflow.**

---

## 5. Build the Change

Keep your contribution focused, understandable, and consistent with the project.

Try to:

- Solve the actual problem.
- Avoid unrelated refactoring.
- Follow the existing code style.
- Add or update tests where appropriate.
- Update documentation when behaviour changes.
- Keep commits focused and meaningful.
- Avoid unnecessary dependencies.
- Avoid unnecessary architectural complexity.
- Never commit secrets, credentials, private information, or unrelated generated files.

If your change becomes significantly larger than originally planned, discuss it with the relevant maintainers before continuing.

---

## 6. Test Everything You Can

Before opening a pull request, run the tests, formatters, linters, builds, and other checks required by the project.

Then review your own changes.

Check that:

- The intended problem is actually solved.
- Existing functionality still works.
- Tests cover important changes where appropriate.
- Documentation matches the new behaviour.
- You did not accidentally include unrelated changes.

**Do not say a check passed if you did not actually run it.**

If you cannot run a required check, explain why in your pull request.

---

## 7. Open a Pull Request

Before opening a pull request, check for:

- `PULL_REQUEST_TEMPLATE.md`
- `.github/PULL_REQUEST_TEMPLATE/`
- Repository-specific pull request instructions

If a template exists, use it.

Your pull request should explain:

- What you changed.
- Why you changed it.
- Which issue it addresses, if applicable.
- How you tested it.
- Any limitations, trade-offs, or things maintainers should know.

Push your branch to your fork and open the pull request against the appropriate branch of the Nexment repository.

Opening a pull request does not guarantee that it will be merged.

Maintainers may request changes, suggest a different approach, or close the pull request if it does not fit the project's scope, direction, quality standards, or maintenance capacity.

---

## 8. Review and Follow Up

Maintainers may ask questions, request changes, suggest alternatives, or explain why a contribution does not fit the project.

That's part of contributing.

Respond to feedback constructively and make requested changes when appropriate.

A rejected pull request is not a personal rejection. Sometimes the idea is good but the timing, scope, architecture, or project direction is wrong.

Please do not repeatedly submit the same rejected change without addressing the relevant feedback.

---

## 9. Respect the Community

All contributions and interactions must follow the [Nexment Code of Conduct](CODE_OF_CONDUCT.md).

Harassment, hostility, deliberate disruption, personal attacks, and disrespect toward contributors or maintainers are not acceptable.

Technical disagreement is completely fine.

**Critique the code, design, or idea — not the person.**

---

## 10. Questions

For project-specific questions, check the repository's documentation and use its designated communication channels when available.

For organization-wide questions, contact [contact@nexment.org](mailto:contact@nexment.org).

Nexment's projects and contribution processes will evolve over time. Always follow the instructions in the repository you are contributing to rather than assuming every Nexment project works the same way.

---

## Thanks

Thanks for taking the time to contribute.

Whether you're fixing a tiny typo, reporting a nasty bug, improving documentation, or building something completely new, your contribution helps make Nexment better.

**Build something. Make it better. Share it.**