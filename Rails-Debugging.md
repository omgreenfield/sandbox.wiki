**Include the following in a Gemfile:**

    gem 'pry'
    gem 'pry-remote'
    gem 'pry-stack_explorer'
    gem 'pry-debugger'

Pry commands:

 1. `binding.pry` - Start pry
 2. `next` - Go to next line of code
 3. `finish` - Goes until the end of the current stack frame
 4. `continue` - Like `quit` I believe. Just continues execution, perhaps until next binding.pry
 5. `show-stack` - Shows the current call stack

Remote debugging:

 1. Put `binding.remote_pry` in the code
 2. Run `bundle exec pry-remote`