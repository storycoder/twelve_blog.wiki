Created ```app/models/post.rb``` in terminal ```rails g model Post title:string body:text```

I ran ```rake test``` in terminal and it failed because of a migration error. This is expected because I'd just created a model and database but had not yet migrated.

To correct this error, I ran ```rake db:migrate``` and then ```rake test``` and it passed as expected.

    ASIDE: as soon as this model was created and migrated, two controller tests that were reliant on the post attribute from the post.rb model passed. [See here for details](https://github.com/storycoder/twelve_blog/wiki/Post-Controller-Testing). 



