This wiki serves as documentation to my accompanying tests driven development project I'm writing ahead of the steps Mackenzie Child calls for in the creation of his blog app in his [12 App in 12 Week Challenge Tutorial](https://mackenziechild.me/12-in-12/2/).

Problem: I need to learn how to write effective tests that allow me to fail first in my development and then write the correctly functioning code that ensures a pass.

Approach: I will use resources from my Next Level Rails class and [http://guides.rubyonrails.org/testing.html](http://guides.rubyonrails.org/testing.html) to help me write correct tests.

**UPDATE 10/15/2015:**

It took me a long time, but I finally wrote the tests I need for posts mvc up to this point. I'm now going to get into comments and will probably be revisiting all of tests as well and writing new ones in the process. 

Key takeaway is that practice makes perfect. I'm getting better and learning more each day. Time invested in this is my friend. 

**Other Big Ideas gained:**
* Models have to be in place for controllers and thus their tests to work properly, so in a fail first approaching it seems like building the model tests also should come first.
* form partials account for the actions and views they pass through and will automatically print the name of the action for ```<%= f.submit %>``` for example from edit.html.erb it will appear as 'Update Post' and from new.html.erb it will appear as 'Create Post'. This is important to know because this built in function must be accounted for in the integration test or the test will return a FAIL if you try to have it look for something you'd like to see. If I want to create my own clever label like 'Create your Edit', I have write a ```form_for``` loop on the new view and the write ```<%= f.submit 'Create Your Post' %>``` at the end of the loop.
* Setup methods: something you need them and sometimes you don't. I'm going to keep following up on this as I develop but it seems they are more useful when you want need sample data for a test to manipulate in multiple actions. 

Note to self: 10:14