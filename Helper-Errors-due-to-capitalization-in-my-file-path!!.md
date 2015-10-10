 Capitalization in my file path ala ```workspace/rails/12AppChallenge/12in12_blog``` caused me to get two errors in my posts_controller_test.

One looked like:

    ActionView::MissingTemplate: Missing template posts/new, application/new with

(A lot more code followed, but I resolved the error before copying).

The other looked like:
 
    Missing helper file helpers//Users/xxxx/Sites/xxxx/app/helpers/application_helper.rb_helper.rb #18660

I had no idea why this was happening because my tests work running just fine with no errors and I'd done nothing else to the code prior to shutting down. I'd like to think I wasn't quite freaking out, but I was close. 

I even made and new test_app with duplicate tests, gems, controller and model to see what results I got. lo and behold: ```4 runs, 6 assertions, 0 failures, 0 errors, 0 skips```

I now knew the problem was isolated in my specific app. I next pasted the helper error into Google and that's how I found my solution. Ala [Rails Issues](https://github.com/rails/rails/issues/18660), I learned that all of my names of my in filepath MUST BE lowercase. I made this correction and removed any numbers there part of my filenames for good measure. That seems to have done the trick because all of my current tests are back passing. my new file path to through the app name is ```workspace/rails/app_challenge/twelve_blog```

Don't ask me why I got this error. I have no idea. I'm just glad this app works again. 
