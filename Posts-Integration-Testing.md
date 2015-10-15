**ERROR UPDATE** 10/13/15 4:11 pm ET:
Big oops on my part and big up to the person who responded to my plea for help on the [Capybara Google Forum](https://groups.google.com/forum/#!topic/ruby-capybara/4E4-GCsRHgY). 

The solution was simple simple simple. Did I mention it was simple? Apparently, I'd created my setup method to be able pass my fixtures as ```def set_up``` rather than the correct ```def setup```.

Once I corrected this, the tests passed.

**ERROR UPDATE** 10/11/15 2:28 pm ET:
I just received a response to my query concerned these errors in the [Capybara Google Group](https://groups.google.com/forum/#!topic/ruby-capybara/4E4-GCsRHgY) and the error is so obvious it's inconspicuous. 

I defined the setup method in ```test/integration/posts_test.rb``` as ```def set_up``` instead of the correct ```def setup```. Problem solved. I'm now getting a different error on not having yet created ```posts/show.html.erb```, but this is expected. I will continue with new post integration tests after the hr break just below "SEE ERROR UPDATES ABOVE."

**ERROR UPDATE** 10/11/15 12:01 pm ET: 

I noticed I had an error in method i wrote in ```test/integration/posts_test.rb```

For: 

    def set_up
  	    @entry_one = posts(:entry_one)
  	    @entry_two = posts(:entry_two)

  	    visit posts_path
    end

I'd originally written ```visit_events_path``` and there's all sorts of wrong about that. Unfortunately, I still was returned the same errors after making the correction.
***

Admittedly, I started out backwards. As I'd already formatted ```posts/new.html.erb``` per [the video](https://mackenziechild.me/12-in-12/2/) as such:

    <h1>This is NEW Posts</h1>

    <%= form_for :post, url: posts_path do |f| %>
	<p>
		<%= f.label :title %><br>
		<%= f.text_field :title %>
	</p>
	<p>
		<%= f.label :body %><br>
		<%= f.text_area :body %>
	</p>
	<p>
		<%= f.submit "Create Post" %>
	</p>
    <% end %>

I still saw this as an opportunity to write the test. I created my test ```rails g integration_test posts``` and opened ```test/integration/posts_test.rb``` Next I called a lesson from my Next Level Rails class. Using an integration test from instructor [Tim Cheadle's Movie Night App](https://github.com/timcheadle/movie-night/blob/master/test/integration/events_test.rb) as my template, I wrote:

    require 'test_helper'

    class PostsTest < ActionDispatch::IntegrationTest
  
      def set_up
  	    @entry_one = posts(:entry_one)
  	    @entry_two = posts(:entry_two)

  	    visit_events_path

      end 

    test 'Index page shows all posts' do 
	    assert page.has_content?('Posts')

	    assert page.has_content?(@entry_one.title)
	    assert page.has_content?(@entry_one.body)

	    assert page.has_content?(@entry_two.title)
	    assert page.has_content?(@entry_two.body)

    end

    test 'Can create posts' do 

	    click_link('Create Post')

	    fill_in 'Title', with: 'My Blog Entry'
	    fill_in 'Body', with: 'My ipsum is your ipsum'

	    click_button 'Create Post'

	    assert page.has_content?('My Blog Entry')
	    assert page.has_content?('My ipsum is your ipsum')
    end

    end

So far I get the following errors with the test, that I'm still trying to solve: 

    ERROR["test_Can_create_posts", PostsTest, 2015-10-11 06:15:36 -0400]
    test_Can_create_posts#PostsTest (1444558536.71s)
    Capybara::ElementNotFound:         Capybara::ElementNotFound: Unable to find link "Create Post"
            test/integration/posts_test.rb:26:in `block in <class:PostsTest>'

    ERROR["test_Index_page_shows_all_posts", PostsTest, 2015-10-11 06:15:36 -0400]
    test_Index_page_shows_all_posts#PostsTest (1444558536.72s)
    Capybara::ElementNotFound:         Capybara::ElementNotFound: Unable to find xpath "/html"
            test/integration/posts_test.rb:14:in `block in <class:PostsTest>'

Here is my ```posts/index.html.erb```:

	<h1>Posts</h1>

	<%= link_to 'Create Post', new_post_path %>

	<table>
	  <thead>
	    <tr>
	      <th>Title</th>
	      <th>Body</th>
	    </tr>
	  </thead>
	  <tbody>
	    <% @posts.each do |post| %>
	      <tr>
	        <th><%= link_to post.title, post %></th>
	        <th><%= post.body %></th>
	      </tr>
	    <% end %>
	  </tbody>
	</table>

I'm actively looking for a solution to this and have slacked classmates and teacher on the class slack channel for support. Will continue updating with steps that bring me closer resolving these errors. 

UPDATE: I can now confirm that the test is at least accessing ```posts/index.html.erb``` due to the following failure:

    ERROR["test_Index_page_shows_all_posts", PostsTest, 2015-10-11 06:15:37 -0400]
     test_Index_page_shows_all_posts#PostsTest (1444558537.01s)
    Capybara::ElementNotFound:         Capybara::ElementNotFound: Unable to find xpath "/html"
            test/integration/posts_test.rb:14:in `block in <class:PostsTest>'

Specifically look to the line of code that's causing the error ```rb:14``` which is looking to see if the page has the content, "Posts." This error occurs due to changing ```<h1>Posts</h1>``` to ```<h1>Post</h1>``` in ```posts/index.html.erb```. Once I change it back, the test moves on to original error.

**SEE ERROR UPDATES ABOVE**

***
**The 'index shows all posts' Test**
It's 10/13/15, two days since I wrote these two tests. So I decided to revisit them somewhat anew. Using the two tests I've already written, I repeated the test with the approach of making it fail line by line in order to closely watch for which each specific assertion is testing for with the fixtures. I'm not going to get into specifics. But here is what I learned from each assertion. 

* ```assert page.has_content?('Posts')``` is looking for a string of content that says 'Post' and it is case sensitive. 
* ```assert page.has_content?(@entry_one.title)``` is looking for a post.title to puts from the database via the @posts path.
* The same goes for ```assert page.has_content?(@entry_one.body)``` as went for ```assert page.has_content?(@entry_one.title)```
* calls for ```@entry_one.<method>``` on ```index.html.erb``` tested exactly as calls for ```entry_two.<method> did. 
***
**The 'Can create posts' Test**

Since I was trying to pass the index test with only the necessary lines of code to meet the test assertions, the create test failed when I ran it for the first time. 

    ERROR["test_Can_create_posts", PostsTest, 2015-10-13 14:59:41 -0400]
    test_Can_create_posts#PostsTest (1444762781.81s)
    Capybara::ElementNotFound:         Capybara::ElementNotFound: Unable to find link "Create Post"
            test/integration/posts_test.rb:26:in `block in <class:PostsTest>'

It failed because it's unable to find the "Create Post" link on ```index.html.erb```. Why is it starting at index instead of new? I we recall the setup method, we'll see it's requiring every test to begin by visiting ```posts_path``` - the index page.

That's where ```click_link``` comes in. This command tells the test to follow the path on the index page the "Create Post" link is written to follow. Since Mackenzie wants me to have a way to create a new post. It's linked to ```new_post_path``` as such: ```<%= link_to 'Create Post', new_post_path %>```. 

Once include this line and ran the test, I return a new error.

    ERROR["test_Can_create_posts", PostsTest, 2015-10-13 14:59:41 -0400]
    test_Can_create_posts#PostsTest (1444762781.76s)
    Capybara::ElementNotFound:         Capybara::ElementNotFound: Unable to find field "Title"
            test/integration/posts_test.rb:28:in `block in <class:PostsTest>'  

```Capybara::ElementNotFound: Unable to find field "Title"``` tells me the that the click link element has passed and now I'm getting an error because ```posts/new.html.erb``` is not properly displaying a Title element is looking for. Currently my new page is completely blank based on previous work I did with [controller testing](https://github.com/storycoder/twelve_blog/wiki/Posts-Controller-Testing), so this is to be expected. 

Since I'd made new blank, I re-wrote my code line-by-line to the test requirements and it continued to advance testing to pass step-by-step until the second the last line ```assert page.has_content?('My Blog Entry')```. It was not finding this line there's a step that occurs on the create action in the controller that redirects back to ```show.html.erb```. to duplicate this I added ```visit post``` one line above. All tests passed. That's the 'Can create posts' test. 
***
**The 'can update posts' Test**
This test was interesting to build. I ended up have to look on at a ```show.html.erb``` pages on the Movie Night App to remember how to link up my attributes. But once I did that, everything worked as I designed in the test up until the click_button method on the 'Update Post' line. 

Here is my test:

	test 'Can update posts' do
	   click_link @entry_one.title
           click_link('Edit Post')

	   fill_in 'Title', with: 'My Blog edit'
	   fill_in 'Body', with: 'My test ipsum is your test ipsum'

	   click_button 'Update Post'

	   assert page.has_content?('My Blog edit')
	   assert page.has_content?('My test ipsum is your test ipsum')
	end

I passed the fixture into this test via the set up. Like I said above, all the line passed until I got to my button link that I had written as ```click_button 'Create Edit'```. After much trial and error, review the [Movie night integration test for update](https://github.com/timcheadle/movie-night/blob/master/test/integration/events_test.rb) from my Next Level Rails test and noticed that my teacher had written ```click_button 'Update Post'```. I immediately looked at his ```_form.html.erb``` file and noticed ```<%= f.submit %>``` did not have any text to the right naming the link. I assumed that this method per rails knows whether to do an edit or create based on whether the form is being rendered on ```new.html.erb``` or ```edit.html.erb``` and will auto complete that text in the button based on how new relates to create and edit relates to update in the controller. That's an interesting discovery. It's cool because you don't have to think about it. But it also means that when using a standard form for edit and new views, you can't get fancy with the submit action. Once I connected that and put all the proper views on the show page, so that the test would find the edit link and the completed posts after ```f.submit```, the test passed. 
***
**The 'can delete posts' Test**
I modeled this test from the delete events test in the [Movie Night app](https://github.com/timcheadle/movie-night/blob/master/test/integration/events_test.rb). Once I did this I programmed ```posts/show.html.erb``` to Delete to the test. Again, I passed setup via ```@entry_one```. 

Here's my test: 

	test 'Can destroy posts' do
		click_link @entry_one.title
		click_link('Delete Post')

		refute page.has_content?(@entry_one.title)
		refute page.has_content?(@entry_one.body)
	end

Here's my ```show.html.erb```.

    <h1><%= @post.title %></h1>
    <p><%= @post.body %></p>
    <%= link_to 'Edit Post', edit_post_path %>
    <%= link_to 'Delete Post', post_path(@post), method: :delete, data: { confirm: 'Are you sure you want to delete #{@post.title}'} %>

I had to rely on the Movie Night app integration to recall the refutations at the end of the test. But this makes sense to me now that's i've done this myself. If I delete something, I would want a test the refutes that the page has content because it's not supposed to after @post is deleted. For Create and Update the opposite is true because there is supposed to be content because content is either being created or updated inside those actions, not removed. This makes sense. 