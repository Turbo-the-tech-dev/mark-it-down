# Claude Code — Ruby Guide

## Working with Ruby in Claude Code

Claude can write, debug, and test Ruby code — from scripts to Rails applications to gems.

## Running Ruby

```bash
ruby script.rb                       # Run a script
irb                                  # Interactive Ruby
gem install bundler                  # Install Bundler
bundle install                       # Install from Gemfile
bundle exec rake test                # Run tests
```

## Project Patterns

### Simple Script
```ruby
#!/usr/bin/env ruby
puts "Hello from Ruby!"
```

### Gem Project
```
my_gem/
├── lib/
│   ├── my_gem.rb
│   └── my_gem/
│       └── version.rb
├── spec/
│   └── my_gem_spec.rb
├── Gemfile
├── Rakefile
└── my_gem.gemspec
```

### Rails Application
```
my_app/
├── app/
│   ├── controllers/
│   ├── models/
│   └── views/
├── config/
├── db/
├── test/ or spec/
├── Gemfile
└── Rakefile
```

## Common Tasks

### Create
```
"write a Ruby script to parse YAML config files"
"create a Sinatra API for calculator endpoints"
"build a Rake task for database migration"
```

### Debug
```
"this method returns nil instead of the expected hash"
"fix the NoMethodError on line 15"
"why is this loop not iterating?"
```

### Test
```
"write RSpec tests for the Calculator class"
"add minitest tests for the parser module"
"create a test fixture for user data"
```

### Refactor
```
"convert these methods to use Ruby idioms"
"extract this logic into a module"
"replace the if/else chain with a case statement"
```

## Ruby in This Workspace

### Todolite-Ruby
```
Todolite-Ruby/
├── Gemfile
├── MASTER-INDEX.md
└── views/
```

A Ruby implementation of the Todolite to-do app.

```bash
cd Todolite-Ruby
bundle install
ruby app.rb           # Run the app
```

## Dependency Management

### Gemfile
```ruby
source 'https://rubygems.org'

gem 'sinatra'
gem 'json'

group :development, :test do
  gem 'rspec'
  gem 'rubocop'
end
```

### Bundle Commands
```bash
bundle install               # Install dependencies
bundle update                # Update all gems
bundle exec ruby script.rb   # Run with bundled gems
bundle add gem_name          # Add a gem
```

## Testing

### RSpec
```bash
bundle exec rspec                    # All specs
bundle exec rspec spec/model_spec.rb # Single file
bundle exec rspec --format doc       # Verbose output
```

### Minitest
```bash
ruby -Itest test/test_calculator.rb  # Single file
bundle exec rake test                # All tests
```

### Ask Claude
```
"write RSpec tests covering edge cases for the parser"
"add test coverage reporting"
```

## Linting with RuboCop

```bash
gem install rubocop
rubocop                      # Check style
rubocop -a                   # Auto-fix safe issues
rubocop -A                   # Auto-fix all
```

Or ask Claude:
```
"fix RuboCop violations in this file"
"configure RuboCop for this project"
```

## Ruby Idioms Claude Follows

```ruby
# String interpolation over concatenation
"Hello, #{name}!"

# Symbols for hash keys
{ name: "value", count: 42 }

# Blocks and iterators
items.each { |item| process(item) }
items.map(&:name)
items.select { |i| i.active? }

# Guard clauses
def process(item)
  return unless item
  return if item.empty?
  # main logic
end

# Ternary for simple conditionals
status = valid? ? "ok" : "error"
```

## Ruby on Termux

```bash
# Termux native
pkg install ruby

# Inside proot
apt install ruby ruby-dev
```

### Common Issues
- **Native extensions** — Some gems need build tools: `pkg install build-essential`
- **OpenSSL** — May need: `pkg install openssl`
- **SQLite** — For database gems: `pkg install sqlite`

---

*Ruby's expressiveness meets Claude's intelligence.*
