### 0.4.1 (Next)

* [#16](https://github.com/mongoid/mongoid-observers/pull/16): Upgrade danger-pr-comment to 0.3.0 from the `danger` organization and skip empty Danger report comments - [@dblock](https://github.com/dblock).
* [#17](https://github.com/mongoid/mongoid-observers/pull/17): Pin GitHub Actions to commit SHAs, and have Dependabot update ruby-gem-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* [#17](https://github.com/mongoid/mongoid-observers/pull/17): Update danger-pr-comment to 0.4.0 - [@dblock](https://github.com/dblock).
* [#17](https://github.com/mongoid/mongoid-observers/pull/17): Upgrade ruby-gem-release to 0.12.0 - [@dblock](https://github.com/dblock).
* Your contribution here.
* [#11](https://github.com/mongoid/mongoid-observers/pull/11): Add Appraisal-managed Rails integration tests for observer initialization, persisted callbacks and model reloading - [@dblock](https://github.com/dblock).
* [#12](https://github.com/mongoid/mongoid-observers/pull/12): Lint Markdown, YAML, and spelling with rubocop-md, rubocop-prose, rubocop-spellcheck, and rubocop-yaml in a separate Lint workflow, and clean up documentation - [@dblock](https://github.com/dblock).
* [#13](https://github.com/mongoid/mongoid-observers/pull/13): Run CI pushes only on the default branch, cancel superseded pull request runs, skip duplicate lint in the test matrix, and bound job times - [@dblock](https://github.com/dblock).
* [#14](https://github.com/mongoid/mongoid-observers/pull/14): Release with ruby-gem-release from a manually dispatched GitHub Actions workflow using RubyGems Trusted Publishing, with dry runs - [@dblock](https://github.com/dblock).

### 0.4.0 (2026/10/15)

* [#9](https://github.com/mongoid/mongoid-observers/pull/9): Add historical release notes and enforce changelog formatting with Danger - [@dblock](https://github.com/dblock).
* [#8](https://github.com/mongoid/mongoid-observers/pull/8): Fix observer delegation and global observer disabling on modern ActiveSupport, and explicitly load Logger - [@dblock](https://github.com/dblock).
* [#8](https://github.com/mongoid/mongoid-observers/pull/8): Test Ruby 2.7 through 4.0, Mongoid 4 through 9, Rails 4.2 through 8.1, and MongoDB 4.4 through 9.0 with GitHub Actions - [@dblock](https://github.com/dblock).
* [#8](https://github.com/mongoid/mongoid-observers/pull/8): Replace obsolete coverage integrations and badges with SimpleCov and the official Coveralls action, modernize generator specs, and restore the released rails-observers runtime dependency - [@dblock](https://github.com/dblock).

### 0.3.0 (2016/10/31)

* Support Mongoid 6 and Rails 5, including ActiveSupport::Reloader for observer reloading - [@chamnap](https://github.com/chamnap).
* [#2](https://github.com/mongoid/mongoid-observers/pull/2): Add Mongoid 6 tests and update the rails-observers development dependency for Rails 5 compatibility - [@phyllisstein](https://github.com/phyllisstein).
* Remove rails-observers from runtime dependencies and document installing its GitHub version for Rails 5 - [@chamnap](https://github.com/chamnap).

### 0.2.0 (2016/04/10)

* Support Mongoid 5 and test Mongoid 4 and 5 with separate dependency bundles - [@chamnap](https://github.com/chamnap).
* Require stable Mongoid 4.0 or newer instead of accepting the Mongoid 4 beta - [@chamnap](https://github.com/chamnap).
* Update the test suite to RSpec 3 and refresh development dependencies and Travis CI - [@chamnap](https://github.com/chamnap).

### 0.1.1 (2014/04/22)

* Relax the Mongoid dependency from the 4.0 beta series to Mongoid 4.0.0.beta1 or newer and correct the gem homepage - [@chamnap](https://github.com/chamnap).

### 0.1.0 (2014/04/20)

* Extract Mongoid::Observer from Mongoid for applications using Mongoid 4, including lifecycle and custom callbacks, observer configuration, and selective observer disabling - [@chamnap](https://github.com/chamnap).
* Add Rails initialization and reloading integration and an observer generator with namespace support - [@chamnap](https://github.com/chamnap).
* Add observer and generator specs, Travis CI, and coverage reporting - [@chamnap](https://github.com/chamnap).
