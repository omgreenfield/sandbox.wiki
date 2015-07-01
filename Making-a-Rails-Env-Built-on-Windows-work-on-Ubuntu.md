Add a platform specific area in your Gemfile

    if RUBY_PLATFORM=~ /win32/
      # Windows Gems
    else
      # Ubuntu Gems
    end

The gemfile will have specific versions in it. E.g. the line `gem 'rails', '4.2.1'`. Remove the version numbers in the `Ubuntu Gems` area. Ideally, you'd find specific versions for Ubuntu, but I'm lazy.

You will probably have to delete your Gemfile.lock before running `bundle install`.

