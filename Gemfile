# frozen_string_literal: true

source 'https://rubygems.org'

# The ECMA flavor lives in the combined `relaton` gem now, not in a
# `relaton-ecma` gem of its own. `crawler.rb`'s `require "relaton/ecma/
# data_fetcher"` is the correct path there.
#
# Pin `main` explicitly, for the reason relaton-data-bipm documents: an unpinned
# `github:` freezes whatever branch was current into Gemfile.lock, and relaton's
# remote churns many transient feature branches, so a later `bundle update` can
# fail fetching a branch that has since been deleted.
#
# NOTE: `main` carries the ECMA index-v2 work now — `Relaton::Ecma::INDEXFILE`
# is "index-v2", and the flavor's own fetcher builds the index key from the
# MODEL (`Relaton::Ecma::DataFetcher#index_id`: the number, plus the record's
# `edition` and its `volume` locality), never from a rendered string.
gem 'relaton', git: 'https://github.com/relaton/relaton.git', branch: 'main'

# This repo has to pin pubid itself: bundler reads a git gem's gemspec, never
# its Gemfile, so relaton's own pubid pin does not reach this bundle and a
# released pubid would be resolved instead. `Gemfile.lock` is git-ignored, so CI
# resolves fresh on every crawl. Verify with `bundle list | grep pubid` before
# trusting a generated index.
#
# `pubid/pubid`, not `metanorma/pubid`: the repo was renamed. GitHub still
# redirects the old path, but only until someone creates a new repo at the old
# name -- at which point the pin would silently resolve to a different
# repository instead of failing.
#
# NOTE: `main` carries `Pubid::Ecma::Identifier#volume` and `#edition`, and
# `#to_s` renders BOTH by default (`"ECMA-100 ed2"`, `"ECMA-269 ed3 vol1"`); the
# v1 index opts out of them with `to_s(with_edition: false, with_volume: false)`
# and keys them beside the bare id instead.
gem 'pubid', git: 'https://github.com/pubid/pubid.git', branch: 'main'

group :development, :test do
  gem 'rspec', '~> 3.13'
end

# Producer-side fetchers. The shared crawler workflow (relaton/support
# crawler.yml) runs `bundle exec relaton-fetch <dataset>` once this line is
# present; revert this line to roll back to crawler.rb.
gem "relaton-fetch", git: "https://github.com/relaton/relaton-fetch.git", branch: "main"
