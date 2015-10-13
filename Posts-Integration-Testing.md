**ERROR UPDATE** 10/13/15 4:11 pm ET:
Big oops on my part and big up to the person who responded to my plea for help on the [Capybara Google Forum](https://groups.google.com/forum/#!topic/ruby-capybara/4E4-GCsRHgY). 

The solution was simple simple simple. Did I mention it was simple? Apparently, I'd created my setup method to be able pass my fixtures as ```def **set_up**``` rather than the correct ```def setup```.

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
