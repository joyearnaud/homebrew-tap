# homebrew-tap

Homebrew formulae for [joyearnaud](https://github.com/joyearnaud)'s tools.

## automation

Schedules agent prompts and shell commands on macOS through `launchd`.

```bash
brew tap joyearnaud/tap
brew install joyearnaud/tap/automation
```

Installing the fully qualified name trusts only that formula (Homebrew 6 and later require tap trust). To install by short name, trust the formula first:

```bash
brew trust --formula joyearnaud/tap/automation
brew install automation
```

It updates with the usual `brew upgrade`. The `automation` binary is built from the tagged release by GoReleaser in [joyearnaud/automations](https://github.com/joyearnaud/automations); the `Formula/automation.rb` file in this repository is written by that release workflow — open issues and pull requests upstream.
