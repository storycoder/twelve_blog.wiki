This is my To Do list for things I need to do that I need to spend time figuring out. For example, a test line I need to figure out how to write.

1. I need to add a test to ```test/integration/posts_test``` that tests for the ```a_time_ago_in_words``` method on the ```posts/show.html.erb``` page. I tried installing timecop after some advice in the Capybara forum, but that broke my app. I had to destroy and clone from git. 

2. I need a test in ```test/integration/posts_test``` that tests for two functions in ```posts/index.html.erb```
   * strftime
   * character max limits ie ```[0..250] %>...[<%= link_to "READ MORE", post %>]```

