Created ```app/models/post.rb``` in terminal ```rails g model Post title:string body:text```

I ran ```rake test``` in terminal and it failed because of a migration error. This is expected because I'd just created a model and database but had not yet migrated.

To correct this error, I ran ```rake db:migrate``` and then ```rake test``` and it passed as expected.

ASIDE: as soon as this model was created and migrated, two controller tests that were reliant on the post attribute from the post.rb model passed. [See here for details](https://github.com/storycoder/twelve_blog/wiki/Post-Controller-Testing). 

Now my next concern is that I have two attributes that I want to ensure are testable as set in the post model. To do this I open ```test/models/post_test.rb``` and write the following [Shoulda Matchers](https://github.com/thoughtbot/shoulda-matchers) test:

    require 'test_helper'

    class PostTest < ActiveSupport::TestCase
      should validate_presence_of(:title)
      should validate_presence_of(:body)
    end    

I ran Guardfile and both tests failed and this is because there are no validations at all right now in the post model, let alone of the the title and body attributes. Now we assign those into ```app/models/post.rb``` as so.

    class Post < ActiveRecord::Base
        validates :title, presence: true
        validates :body, presence: true
    end

I ran Guard again and the tests now pass. 


