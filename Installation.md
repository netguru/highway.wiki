### Using [Bundler](https://bundler.io/):
Simply add the following line to your Gemfile:
```
gem "highway", git: "https://github.com/netguru/highway.git", ref: "develop"
```
With a Gemfile setup, you run `bundle install` to install, or `bundle update` to update within your Gemfile's constraints.


Next thing will be adding `Fastfile` in `fastlane` directory with content:
```
import_from_git(
	url: "https://github.com/netguru/highway.git",
	branch: "develop"
)
```

You can now run Highway by:
```
bundle exec fastlane highway
```
or by specifying preset:
```
bundle exec fastlane highway preset:<preset-name>
```

Now when you're ready, you can check [how to configure Highway](https://github.com/netguru/highway/wiki/Configuration).

***

### Known problems

#### Installation on CI

This repository is still private, so that's why you will need to configure credentials for gem sources. You can read more about it [here](https://bundler.io/v1.15/bundle_config.html#CREDENTIALS-FOR-GEM-SOURCES).

#### Error: fatal: could not read Username for 'https://github.com': terminal prompts disabled

You may face this problem while trying to run Highway on your local machine. That's because repository is private and you probably have 2FA enabled. This can be solved by forcing git to use ssh for all interactions.

```
git config --global --add url."git@github.com:".insteadOf "https://github.com/"
```

This will use your keys in `~/.ssh` - if you’re struggling with that part you can follow along in the [github tutorial](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).