## Getting Started

You'll need the following setup on your system to start working:
* [RVM](https://rvm.io)
  * After installing RVM, install Ruby 2.2.2: `rvm install 2.2.2`
* Postgres
  * After installing postgres:
    * `su - postgres; createuser --interactive` (use your system username when it asks for role to add)
    * `createdb hack_cwru_development`

## Workflow

1. Fork the repo
1. Create a topic branch: `git checkout -b my-awesome-feature`
1. Hackity hack hack
  1. Don't forget to write tests for whatever you're writing!
1. Merge any changes from upstream: `git fetch upstream/master; git merge upstream/master`
  1. Helps if you have upstream set as a remote: `git remote add upstream https://github.com/hacsoc/hack_cwru.git`
1. Push to your remote branch: `git push origin my-awesome-feature`
1. Create a pull request on GitHub
  1. Address any feedback you get on the PR
  1. Then an owner will merge in your work!

## Trello

If you're a core contributor, see the information on [how we use Trello](https://github.com/hacsoc/hack_cwru/wiki/Trello).