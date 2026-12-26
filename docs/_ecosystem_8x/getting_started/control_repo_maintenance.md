---
layout: default
title: "Maintaining a Control Repository"
---

[r10k](https://github.com/voxpupuli/r10k) deploys whatever your `Puppetfile` describes, and `r10k puppetfile check` only confirms that the file parses.
This page covers what a syntax check leaves out: pinning modules, references that no longer exist, missing dependencies, and old releases.

The examples assume a control repository laid out like the [OpenVox control repository template](https://github.com/OpenVoxProject/control-repo-template), with the commands run from its root.

## Pin your modules

A commit of your control repository deploys the same code every time only when each module in its `Puppetfile` names one version.

| Declaration | What r10k deploys |
|-------------|-------------------|
| `mod 'puppet/nginx', '8.4.0'` | That release. |
| `mod 'puppet/nginx'` | The latest release at the time the module is first installed. It stays at that release, so a server built later gets a newer one. |
| `mod 'puppet/nginx', :latest` | The latest release at every deploy. |
| A Git module with `:tag` or `:commit` | That tag or commit. A tag can be moved to another commit; a commit ID cannot. |
| A Git module with `:branch` | The newest commit on the branch at every deploy. |
| A Git module with `:ref` | A tag, a branch, or a commit, whichever the name matches. Use `:tag` or `:commit` to say which you mean. |

Give each Forge module an exact version, and each Git module that someone else maintains a tag or a commit:

```ruby
mod 'puppet/nginx',      '8.4.0'
mod 'puppetlabs/concat', '9.1.0'
mod 'puppetlabs/stdlib', '9.7.0'

mod 'chrony',
  :git => 'https://github.com/voxpupuli/puppet-chrony.git',
  :tag => 'v5.0.0'
```

The [r10k Puppetfile reference](https://github.com/voxpupuli/r10k/blob/main/doc/puppetfile.mkd) describes every option.

Tracking a branch is reasonable for a repository you maintain yourself, where its own review process is the control:

* A module or data repository that follows the branches of the control repository with `:branch => :control_branch`, so that a feature branch in both deploys as one environment.
* A module that you deploy on every push with a [module webhook](code_deployment.html#module-repositories).

A commit of the control repository then no longer describes everything that is deployed, and reverting it does not revert those modules.

## Check the Puppetfile in CI

[ra10ke](https://github.com/voxpupuli/ra10ke) adds rake tasks that check a `Puppetfile` against the Forge and your Git remotes.
Add a `Gemfile` and a `Rakefile` to the root of the control repository:

```ruby
# Gemfile
source 'https://rubygems.org'

gem 'ra10ke'
```

```ruby
# Rakefile
require 'ra10ke'

Ra10ke::RakeTask.new
```

Run `bundle install`, then use these tasks. Each one fails with exit status 1 when it finds a problem:

| Task | Fails when |
|------|------------|
| `r10k:syntax` | The `Puppetfile` does not parse. |
| `r10k:duplicates` | A module is declared more than once. |
| `r10k:validate` | A Git URL cannot be reached, or its tag, branch, or commit does not exist. |
| `r10k:deprecation` | A Forge module has been marked as deprecated. |

A GitHub Actions job that runs them on every pull request:

```yaml
jobs:
  puppetfile:
    name: Puppetfile
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.4'
          bundler-cache: true
      - run: bundle exec rake r10k:syntax r10k:duplicates
      - run: bundle exec rake r10k:validate r10k:deprecation
```

## Check dependencies

r10k installs the modules the `Puppetfile` lists and nothing else.
It does not read a module's `metadata.json`, so a dependency you left out is not installed, and catalogs that need it fail to compile.

The `r10k:solve_dependencies` task reads the metadata of every module and reports what is absent.
With `puppetlabs/concat` removed from the example above:

```console
$ bundle exec rake r10k:solve_dependencies
...
Resolving dependencies...

MISSING:  puppetlabs-concat         10.1.0
```

The task exits with status 0 when a module is missing, so read its output. It fails only when no combination of versions satisfies every module.
To read the metadata of Git modules, it clones them into `modules/`, which the template already lists in `.gitignore`.

On a server, `puppet module list` prints a warning for each dependency that is missing from a deployed environment:

```console
$ puppet module list --modulepath /etc/puppetlabs/code/environments/production/modules
Warning: Missing dependency 'puppetlabs-concat':
  'puppet-nginx' (v8.4.0) requires 'puppetlabs-concat' (>= 4.1.0 < 11.0.0)
```

## Keep pinned modules current

A pinned module stays at its version until you change it.
The `r10k:dependencies` task lists the modules that have a newer release:

```console
$ bundle exec rake r10k:dependencies
NAME              | INSTALLED | LATEST | TYPE  | MESSAGE
------------------|-----------|--------|-------|---------
puppetlabs-concat | 9.1.0     | 10.1.0 | forge | outdated
puppetlabs-stdlib | 9.7.0     | 10.2.0 | forge | outdated
chrony            | v5.0.0    | v6.0.0 | git   | outdated
```

It exits with status 1 when anything is outdated, so run it on a schedule or as a job that is allowed to fail, not as a required check.

[Renovate](https://docs.renovatebot.com/modules/manager/puppet/) opens a pull request for each new release.
After you [install Renovate](https://docs.renovatebot.com/getting-started/installing-onboarding/) for the repository, add a `renovate.json` that limits it to the `Puppetfile`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "enabledManagers": ["puppet"]
}
```

Renovate updates Forge modules that have an exact version and Git modules that have a `:tag`.
It skips every other declaration, and it reads only the `:git =>` and `:tag =>` syntax shown on this page, not `git:` and `tag:`.

## Next Steps

* Compile every role in the repository with [Onceover](../devkit/onceover.html).
* See what a module update changes on your nodes with [impact analysis](../devkit/impact_analysis.html).
* Test the modules in `site-modules/` with the [GitHub Actions workflow](../devkit/ci.html).
