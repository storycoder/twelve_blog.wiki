 Capitalization in my file path ala ```workspace/rails/12AppChallenge/12in12_blog``` caused me to get two errors in my posts_controller_test.

One looked like:

    ActionView::MissingTemplate: Missing template posts/new, application/new with

(A lot more code followed, but I resolved the error before copying).

The other looked like:
 
    Missing helper file helpers//Users/xxxx/Sites/xxxx/app/helpers/application_helper.rb_helper.rb #18660

I discovered ala [Rails Issues](https://github.com/rails/rails/issues/18660) that I needed to ensure all of my names of my in filepath were lowercase. I made the correction and removed any numbers in my file to boot for good measure and that seems to have done the trick because all of my current tests are back passing. my new file path to through the app name is ```workspace/rails/app_challeng/twelve_blog```

