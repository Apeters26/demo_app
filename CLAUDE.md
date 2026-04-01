# CLAUDE.md — DemoApp

## Project Overview

**DemoApp** is a Ruby on Rails 3.2.13 application in its initial scaffold state. It uses SQLite3 for all environments and follows standard Rails conventions. The app has no routes, models, or controllers defined beyond the default `ApplicationController`.

## Tech Stack

- **Framework**: Ruby on Rails 3.2.13
- **Database**: SQLite3 (all environments)
- **Asset Pipeline**: Enabled — sass-rails, coffee-rails, uglifier, jquery-rails
- **Template Engine**: ERB
- **Test Framework**: Rails built-in (ActiveSupport::TestCase) with fixtures
- **JavaScript**: jQuery (via jquery-rails)

## Directory Structure

```
demo_app/
├── app/
│   ├── assets/          # CSS (SCSS), JS (CoffeeScript), images
│   ├── controllers/     # ApplicationController only (base)
│   ├── helpers/         # ApplicationHelper
│   ├── mailers/         # Empty
│   ├── models/          # Empty
│   └── views/layouts/   # application.html.erb (root layout)
├── config/
│   ├── application.rb   # App config (DemoApp::Application)
│   ├── database.yml     # SQLite3 config for dev/test/prod
│   ├── environment.rb
│   ├── environments/    # dev/test/prod environment configs
│   ├── initializers/    # MIME types, sessions, inflections, etc.
│   └── routes.rb        # Empty (no routes defined yet)
├── db/
│   └── seeds.rb         # Empty seed file
├── lib/tasks/           # Custom Rake tasks go here
├── public/              # Static files (default Rails error pages)
├── script/rails         # Rails script runner
├── test/
│   ├── fixtures/        # YAML fixtures for test data
│   ├── functional/      # Controller tests
│   ├── integration/     # Integration tests
│   ├── performance/     # Performance benchmarks
│   ├── unit/            # Model/helper unit tests
│   └── test_helper.rb   # Test setup (loads all fixtures)
├── vendor/              # Third-party code
├── Gemfile
├── Gemfile.lock
└── Rakefile
```

## Development Workflows

### Setup

```bash
bundle install
rake db:create
rake db:migrate
```

### Running the App

```bash
rails server
# or
rails s
```

### Running Tests

```bash
rake test            # Run all tests
rake test:units      # Unit tests only
rake test:functionals # Controller tests only
rake test:integration # Integration tests only
```

### Database Tasks

```bash
rake db:create       # Create databases
rake db:migrate      # Run pending migrations
rake db:seed         # Seed the database (db/seeds.rb)
rake db:setup        # Create + migrate + seed
rake db:reset        # Drop + setup
rake db:rollback     # Rollback last migration
```

### Other Useful Rake Tasks

```bash
rake routes          # List all routes
rake assets:precompile  # Precompile assets for production
rake -T              # List all available tasks
```

### Rails Console

```bash
rails console        # or rails c
rails console test   # Console in test environment
```

## Key Conventions

### Mass Assignment
The app enforces **whitelist mode** for mass assignment (`config.active_record.whitelist_attributes = true`). Every model **must** declare `attr_accessible` for attributes that are mass-assignable, or use `attr_protected` to blacklist them.

### Security
- CSRF protection is enabled globally in `ApplicationController` via `protect_from_forgery`.
- Passwords are filtered from logs (`config.filter_parameters += [:password]`).
- HTML entities are escaped in JSON responses.

### Assets
- Stylesheets: write in SCSS, placed in `app/assets/stylesheets/`
- JavaScript: write in CoffeeScript, placed in `app/assets/javascripts/`
- Images: place in `app/assets/images/`
- The asset pipeline bundles and fingerprints files; use Rails asset helpers (`asset_path`, `image_tag`, etc.)

### Routing
- Follow RESTful conventions: use `resources :model_name` in `config/routes.rb`.
- Run `rake routes` to inspect the full routing table after changes.

### Testing
- Tests live in `test/unit/` (models), `test/functional/` (controllers), `test/integration/`.
- All fixtures are loaded automatically for every test (`fixtures :all` in `test_helper.rb`).
- Fixtures go in `test/fixtures/<model_name>.yml`.
- The test database is wiped and recreated on each `rake` test run.

### Initializers
Custom initialization code goes in `config/initializers/`. Files there are auto-loaded at boot. Do not add app logic to `config/application.rb` directly; use initializers instead.

### Custom Rake Tasks
Add `.rake` files to `lib/tasks/` — they are auto-discovered by the Rakefile.

## Git Branches

- `master` — stable main branch
- `claude/add-claude-documentation-g0LtA` — current development branch

Always develop on the designated feature branch and push with:

```bash
git push -u origin <branch-name>
```

## Environment Notes

- **Development**: SQLite3 at `db/development.sqlite3`, connection pool of 5.
- **Test**: SQLite3 at `db/test.sqlite3` — wiped on each test run. Never set this to the same file as development.
- **Production**: SQLite3 at `db/production.sqlite3`. For real production use, consider switching to PostgreSQL or MySQL.
- SQLite3 database files are gitignored (`/db/*.sqlite3`).
- Log files and `tmp/` are gitignored.
- `.bundle/` is gitignored.

## What Still Needs to Be Built

This is a freshly generated Rails scaffold. The following are not yet implemented:

- No models
- No routes (routes.rb is empty)
- No application-specific controllers
- No views beyond the default layout
- No migrations
- No seeds

When adding features, follow standard Rails RESTful conventions and remember to declare `attr_accessible` on every new model.
