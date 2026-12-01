# dev-setup

An Ansible playbook to set up a new Mac.

`ansible-macos-setup.yml`:

1. Installs Homebrew formulae and casks (`tasks/brew-dev-env.yml`), trusting the
   third-party taps they come from.
2. Clones [.dotfiles](https://github.com/jduffy3/.dotfiles) to
   `~/Developer/jduffy3/.dotfiles` and links it into `$HOME` with
   `stow --dotfiles`.
3. Installs Oh My Zsh, keeping the linked `~/.zshrc`.
4. Installs [mise](https://mise.jdx.dev) and runs `mise install` for the global
   tools in the dotfiles' `dot-config/mise/config.toml`.

It is safe to re-run. It also updates Homebrew and upgrades all installed
packages.

## Prerequisites

1. Install Homebrew:

   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   eval "$(/opt/homebrew/bin/brew shellenv)"
   ```

   Don't add `brew shellenv` to `~/.zprofile` as the installer suggests. The
   dotfiles' `.zprofile` already does that, and an existing file blocks Stow.

2. `brew install ansible`

3. Add an SSH key to GitHub (https://github.com/settings/keys) so the dotfiles
   repo can be cloned.

## Run

```sh
ansible-playbook ansible-macos-setup.yml
```

Early in the run the playbook prompts once for your macOS password so casks
such as Docker Desktop can run their privileged install steps. To skip the
prompt, export `HOMEBREW_CASK_PASSWORD` with the same password first.

If Stow reports conflicts (for example a `~/.zshrc` or `~/.zprofile` that
already exists), the playbook skips linking and says so. Move those files aside and run it again.

`kafka-install-macos.yml` separately installs Kafka and its libraries.
