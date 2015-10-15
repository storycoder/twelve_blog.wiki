**The Index Action Test (with insights on the New Action)**

Mackenzie created posts controller and added the index action to it. 
Before adding this action myself, I wrote the following test in ```test\controllers\posts_controller_test.rb``` using mini-tests and Guardfile. (Also used [http://guides.rubyonrails.org/testing.html#functional-tests-for-your-controllers](http://guides.rubyonrails.org/testing.html#functional-tests-for-your-controllers) as a resource)

    test "should get index" do 
      get :index
      assert_response :success
      assert_not_nil assigns(:posts)
    end

I got the following error:

    1) Error:
    PostsControllerTest#test_should_get_index:
    AbstractController::ActionNotFound: The action 'index' could not be found for PostsController
    test/controllers/posts_controller_test.rb:5:in `block in <class:PostsControllerTest>'

There is no index action in posts_controller ( or any action for that matter ) so the test feedback returns an error. I need to read up more on this but my hunch is because there is no index action to get thus the error. 

So I add the index action:

    class PostsController < ApplicationController

	 def index
	 end
	
    end

and run Guard and get: 

    1) Error:
    PostsControllerTest#test_should_get_index:
    ActionView::MissingTemplate: Missing template posts/index, application/index with {:locale=>[:en],
    :formats=>[:html], :variants=>[], :handlers=>[:erb, :builder, :raw, :ruby, :coffee, :jbuilder]}.     Searched in:
    * "/Users/josephmargolis/workspace/rails/12AppChallenge/the12in12_blog/app/views"

      test/controllers/posts_controller_test.rb:5:in `block in <class:PostsControllerTest>'

The error pertains to line 5 of the test ```get :index``` and specifically is referring to views. this get test is not only expecting there to be an action in the controller, but a corresponding view in app/views/post. 

in terminal ```touch app/views/posts/index.html.erb```

I run guardfile and get something new from Guard, not an error but a failure:

    1) Failure:
    PostsControllerTest#test_should_get_index [/Users/josephmargolis/workspace/rails/12AppChallenge/the12in12_blog/test/controllers/posts_controller_test.rb:7]:
    Expected nil to not be nil.```

This test points me to a failure due to line 7 of the test, an assertion: ```assert_not_nil assigns(:posts)```. My understanding is that this test is looking for an instance variable called @posts, but my hunch is that this test is not relevant yet because there is not a post.rb model yet. I don't know for sure at this point, but I believe that once we create a valid instance variable via the model and associate it through index, this test will pass. I will follow up once we get to the model to see if my hunch works out.

Next mackenzie created a new action and view. I wrote an almost identical test and it errored and failed the same way as the index test. The key difference is we use ```get :new``` instead of ```get :index```

  **UPDATE:**

I've now created the ```post.rb``` model.

```assert_not_nil assigns(:posts)``` assertion passed in "should get index" test failed in "should get new". 
    1) Failure:
    PostsControllerTest#test_should_get_new  [/Users/josephmargolis/workspace/rails/12AppChallenge/the12in12_blog/test/controllers/posts_controller_test.rb:13]:
    Expected nil to not be nil.

But that's progress because before I was getting ERROR. Now the test is working like it's supposed to. 
Still, how did it fail? Upon a close comparison using ```rake routes```, I figured it out. When I assigned ```@post = Post.new``` in the controller, I was accounting for having to use a singular new post_path to get to NEW whereas I wrote ```@posts = Post.all``` to INDEX because we access index via the pluralized posts_path. Unfortunately, that assertion test I'd written was looking for ```@post``` via the ```posts_path``` instead of ```@post``` via ```new_post_path```. Once I changed this assertion to ```assert_not_nil assigns(:post)```, the test passed.

Now, both the index and new post_controller tests are written correctly to look for actions and assert assignment to the post/posts instance variable. 

***
**The New Action Test**

Very early in this work of writing controller tests, I learned quickly that calling ```rake routes``` in the terminal is invaluable.

       Prefix Verb   URI Pattern               Controller#Action
        posts GET    /posts(.:format)          posts#index
              POST   /posts(.:format)          posts#create
     new_post GET    /posts/new(.:format)      posts#new
    edit_post GET    /posts/:id/edit(.:format) posts#edit
         post GET    /posts/:id(.:format)      posts#show
              PATCH  /posts/:id(.:format)      posts#update
              PUT    /posts/:id(.:format)      posts#update
              DELETE /posts/:id(.:format)      posts#destroy
         root GET    /                         posts#index

After writing the index action test based on the example in [Rails Guides](http://guides.rubyonrails.org/testing.html#what-to-include-in-your-functional-tests), I ran ```rake routes``` and immediately perceived the ```get``` in ```get :index``` to be somehow matching ```GET``` in ```posts **GET**    /posts(.:format)          posts#index```. If this was true, all I had to was use the ```rake routes``` chart to create my NEW action test. In looking at the chart, I gathered that ```posts#new``` is also a ```GET``` and that I would need to write something like ```get :new``` in my test. 

Here is what I came up with after the above trial and error:

    test "should get new" do 
       get :new
       assert_response :success
       assert_not_nil assigns(:post)
    end

In order to fail first, I ran the test and came up with the following error:

    ERROR["test_should_get_new", PostsControllerTest, 2015-10-11 23:49:05 -0400]
     test_should_get_new#PostsControllerTest (1444621745.81s)
    AbstractController::ActionNotFound:         AbstractController::ActionNotFound: The action 'new' could not be found for PostsController
    test/controllers/posts_controller_test.rb:21:in `block in <class:PostsControllerTest>'

The clue here the feedback ```AbstractController::ActionNotFound: The action 'new' could not be found for PostsController```. In other words, there was no NEW action in my controller. So I wrote into ```posts_controller.rb```:

    def new
    end

and got the following different error:

    ERROR["test_should_get_new", PostsControllerTest, 2015-10-11 23:49:05 -0400]
     test_should_get_new#PostsControllerTest (1444621745.81s)
    ActionView::MissingTemplate:         ActionView::MissingTemplate: Missing template posts/new, application/new with {:locale=>[:en], :formats=>[:html], :variants=>[], :handlers=>[:erb, :builder, :raw, :ruby, :coffee, :jbuilder]}. Searched in:
          * "/Users/josephmargolis/workspace/rails/app_challenge/twelve_blog/app/views"
        
            test/controllers/posts_controller_test.rb:21:in `block in <class:PostsControllerTest>'

My key clue in all this is ```ActionView::MissingTemplate: Missing template posts/new``` which points me to the views. Specifically, the controller is looking for a file called ```new.html.erb``` in the views/posts folder to match the controllers' "new" action and it's currently missing because it doesn't yet exist. That is until ```touch app/views/posts/new.html.erb```.  The assertion we discussed in the previous section on the test for the index action, ```assert_not_nil assigns(:post), is still in place and we write ```@post = Post.new``` in the controller which passes the match of ```@post``` the is looking for and... Viola! The test passes!! 

***
**Test the Show Action**

I used the documentation for a Controller Test in [Rails Guides: A Guide to Testing: Setup and Teardown](http://guides.rubyonrails.org/testing.html#setup-and-teardown) to create my test below.

    def setup
      @post = posts(:entry_one)
    end

    test "should show post" do
      get :show, id: @post.id
      assert_response :success
      assert_not_nil assigns(:post)
    end

I'm currently having issues with this one. I wrote a test for "should get show" that passes. But it also does not fail. (The above setup method seems relateable to the create, edit, update and destroy actions in ```posts_controller.rb``` but not the show action). This test will pass whether there's a show action in the controller or not, let alone if there's a view associated to an action. THIS IS PROBLEMATIC!!

How do I get the test in ```test/posts_controller_test.rb```, "should get show", to fail? and will follow up with updates at the top of this post.

**UPDATE** 10/12/15 5:10pm ET

After taking a few hours away from this test, I went through the steps. First I ran the test with no show action in ```posts_controller.rb``` and, as expected, got an error. 

    ERROR["test_should_show_post", PostsControllerTest, 2015-10-12 15:31:49 -0400]
    test_should_show_post#PostsControllerTest (1444678309.41s)
    AbstractController::ActionNotFound:         AbstractController::ActionNotFound: The action 'show' could not be found for PostsController
            test/controllers/posts_controller_test.rb:17:in `block in <class:PostsControllerTest>'

Next I added the action:

    def show
    end

and got an error

    ERROR["test_should_show_post", PostsControllerTest, 2015-10-12 15:31:49 -0400]
    test_should_show_post#PostsControllerTest (1444678309.20s)
    ActionView::MissingTemplate:         ActionView::MissingTemplate: Missing template posts/show,  application/show with {:locale=>[:en], :formats=>[:html], :variants=>[], :handlers=>[:erb, :builder, :raw, :ruby, :coffee, :jbuilder]}. Searched in:
          * "/Users/josephmargolis/workspace/rails/app_challenge/twelve_blog/app/views"
        
            test/controllers/posts_controller_test.rb:17:in `block in <class:PostsControllerTest>'

The third line of this error is happening because test is expecting to find a corresponding file ```views/posts```. In the terminal I wrote ```touch app/views/posts/show.html.erb``` and ran the test again.

Finally the tests works and I get a proper failure because I passed nil in the SHOW action when ```assert_not_nil assigns(:post)``` was expecting me to pass @post. 

Next I added ```@post = Post.find(params[:id]``` inside the show action and ran the test again and it passed.

I'm not sure what happened in my earlier run. It was probably just me having my head up my butt in some sort of way. Needless to see the process error-ed, failed and passed as expected for the show action when I came back to it. No de-bugging was needed apparently aside from removing my head from a dark place :-1

OBSERVATION: on the ```assert_not_nil(assigns(:<my instance>)``` test, it does not test to ensure the method being called on the instance. For example the ```assert_not_nil``` assertion on the get index test will pass as long I assign the correct instance of ```@posts``` and have it equal to something. For example, I discovered I'm able to get a passed test from writing:

    def index
       @posts = "cat"
    end

I'm still wrapping my head around the how's and whys to testing at this point, but I believe I will experience more testing for the correct methods in controllers when i work with my [posts integration tests](https://github.com/storycoder/twelve_blog/wiki/Posts-Integration-Testing). For now, this is just food for thought. This may not test all the functions I'd like for it too, but I believe it's still helpful.

***
**The Create Action Test**

I modeled my test from Controller Test in {Rails Guides: What to Include in your Tests](http://guides.rubyonrails.org/testing.html#what-to-include-in-your-functional-tests). I my planning for this test I also ran ```rake routes``` to see the call and path for CREATE. 

    POST   /posts(.:format)          posts#create

Unfortunately there was not a given path to the right of POST. But I looked at sample test I modeled in Rails Guides and verified that the attribute (:article) was singular. Also, the create action in ```events_controller.rb``` of the [Movie Night App](https://github.com/timcheadle/movie-night/blob/master/app/controllers/events_controller.rb) we've been building in my Next Level Rails class was singular (@event) as well. 

Here's my test:

    test "should post create" do 
      assert_difference('Post.count', +1) do 
        post :create, post: {title: 'My Post', body: 'Some ipsum'}
      end

      assert_redirected_to post_path(assigns(:post))
    end

I ran it and it immediately returned an error as expected.

    ERROR["test_should_post_create", PostsControllerTest, 2015-10-12 15:31:49 -0400]
    test_should_post_create#PostsControllerTest (1444678309.38s)
    AbstractController::ActionNotFound:         AbstractController::ActionNotFound: The action 'create' could not be found for PostsController
            test/controllers/posts_controller_test.rb:30:in `block (2 levels) in <class:PostsControllerTest>'
            test/controllers/posts_controller_test.rb:29:in `block in <class:PostsControllerTest>'

Line three of the error message explains that the test needs to find the CREATE action in the controller, so I write:

    def create
    new

I get another error about explaining that's it's look for a view.

    ERROR["test_should_post_create", PostsControllerTest, 2015-10-12 15:31:49 -0400]
    test_should_post_create#PostsControllerTest (1444678309.38s)
    ActionView::MissingTemplate:         ActionView::MissingTemplate: Missing template posts/create, application/create with {:locale=>[:en], :formats=>[:html], :variants=>[], :handlers=>[:erb, :builder,  :raw, :ruby, :coffee, :jbuilder]}. Searched in:
          * "/Users/josephmargolis/workspace/rails/app_challenge/twelve_blog/app/views"
        
            test/controllers/posts_controller_test.rb:30:in `block (2 levels) in <class:PostsControllerTest>'
            test/controllers/posts_controller_test.rb:29:in `block in <class:PostsControllerTest>'

But I already know (don't ask me why at this point. I just know) that there is no create view and that a created post will then redirect to ```post/:id``` after properly saving based on the create action I mentioned above in Tim's Movie night app. Here's my action. 

	def create
		@post = Post.new(post_params)

		if @post.save
			redirect_to @post, notice: 'Post created successfully'
		else
			render :new
		end
	end
    
At this point I don't understand why ```'Post.count'``` is important to my test. Based on what I'm seeing with @post.save, my educated guess is that it has to do with the [```assert_difference```](http://api.rubyonrails.org/classes/ActiveSupport/Testing/Assertions.html) assertion line and that it's using the .count method to signify and confirm a new id for Post. But I'll ask my teacher tomorrow night and get back to this with what he says. 

Getting back to my process, I ran the test and got an error. 

    ERROR["test_should_post_create", PostsControllerTest, 2015-10-12 15:31:49 -0400]
    test_should_post_create#PostsControllerTest (1444678309.30s)
    NameError:         NameError: undefined local variable or method `post_params' for #<PostsController:0x007f91e167f488>
            app/controllers/posts_controller.rb:20:in `create'
            test/controllers/posts_controller_test.rb:30:in `block (2 levels) in  <class:PostsControllerTest>'
            test/controllers/posts_controller_test.rb:29:in `block in <class:PostsControllerTest>'

Right away from line three I see the test does not like the undefined method ```post_params```. From previous learning I know to create private method to resolve this. Using the Movie Night App events controller to model my method, I write:

    	private

	    def post_params
	        params.require(:post).permit(:title, :body)
	    end

I ran the test again and it passed.  
***
**The Edit Action Test**

I wrotte the following test for the Edit Action

    test "should get edit" do 
       get :edit, id: @post.id
       assert_response :success
       assert_not_nil assigns(:post)
    end

I ran the test. As and printed below, the test is looking for and edit action and can't find it because it doesn't yet exist, thus the error:

    ERROR["test_should_get_edit", PostsControllerTest, 2015-10-13 05:15:13 -0400]
    test_should_get_edit#PostsControllerTest (1444727713.12s)
    AbstractController::ActionNotFound:         AbstractController::ActionNotFound: The action 'edit' could not be found for PostsController
            test/controllers/posts_controller_test.rb:39:in `block in <class:PostsControllerTest>'

I wrote the edit action

    def edit
    end

I got another error. 

    ERROR["test_should_get_edit", PostsControllerTest, 2015-10-13 05:15:12 -0400]
    test_should_get_edit#PostsControllerTest (1444727712.94s)
    ActionView::MissingTemplate:         ActionView::MissingTemplate: Missing template posts/edit, application/edit with {:locale=>[:en], :formats=>[:html], :variants=>[], :handlers=>[:erb, :builder, :raw, :ruby, :coffee, :jbuilder]}. Searched in:
          * "/Users/josephmargolis/workspace/rails/app_challenge/twelve_blog/app/views"
        
            test/controllers/posts_controller_test.rb:39:in `block in <class:PostsControllerTest>'

This test get's another error because it's expecting to see edit in the posts view. In my terminal I entered ```touch app/views/posts/edit.html.erb``` and run the test. 

     FAIL["test_should_get_edit", PostsControllerTest, 2015-10-13 05:15:13 -0400]
     test_should_get_edit#PostsControllerTest (1444727713.04s)
        Expected nil to not be nil.
        test/controllers/posts_controller_test.rb:41:in `block in <class:PostsControllerTest>'

Finally test is working the way it's supposed to, but I'm getting a failure because it's looking for ```@post = <something>```. 

In this action I'm going to leave it there for now. I'll try to make the action functional based on work with [integration](https://github.com/storycoder/twelve_blog/wiki/Posts-Integration-Testing) testing that I've yet to do with Edit. For now literally ```@post = "something"``` inside the edit action.

I ran the test and it passed.
***
**The Update Action Test**

There a story to this test and it involves my first question I ever posed to Stack Over flow. First ran ```rake routes``` and discovered that the update can either be ```PUT``` or ```PATCH```. Looking at the Create Action test, I came up with this similar test. PUT is used to replace the file as part of the update process. PATCH is for partial updates to a file. I'm going to ask my teacher about this in class and will update this with the answer. [Read here for more information on the difference between PUT and PATCH](http://weblog.rubyonrails.org/2012/2/26/edge-rails-patch-is-the-new-primary-http-method-for-updates/). As you can see in line three of my test below, ```put``` is what I chose but that could change because the documentation said something to the effect of PATCH being more of the standard. 

    test "should update post" do 
      assert_difference('Post.count') do 
        put :update, post: {title: 'My Post', body: 'Updated Ipsum'}
      end
    
      assert_redirected_to post_path(assigns(:post))
    end

I ran this without an action at all and got an action error. I added the edit action and got the expected missing view error. 

It got challenging for me after I passed functionality inside the action based on the [Movie Night App](https://github.com/timcheadle/movie-night/blob/master/app/controllers/events_controller.rb). Here's what I wrote:

       def update
	  @post = Post.find(params[:id])

	  if @post.update(post_params)
			redirect_to @post, notice: 'Event updated successfully'
	  else
	    render :edit
	  end
       end

Here's the error the really stumped me. 

    ERROR["test_should_update_post", PostsControllerTest, 2015-10-11 12:12:31 -0400]
    test_should_update_post#PostsControllerTest (1444579951.69s)
    ActionController::UrlGenerationError:         ActionController::UrlGenerationError: No route matches {:action=>"update", :controller=>"posts", :post=>{:title=>"My Post", :body=>"Updated Ipsum"}}
            test/controllers/posts_controller_test.rb:51:in `block (2 levels) in  <class:PostsControllerTest>'
            test/controllers/posts_controller_test.rb:50:in `block in <class:PostsControllerTest>’

After searching and pulling out of hair, I finally posted [my query to Stack Overflow](http://stackoverflow.com/questions/33071981/rails-controller-testing-actioncontrollerurlgenerationerror-no-route-matches/33082850#33082850) and two people steered me in the right direction. The key takeaway is that I was not passing an id into my test despite passing one into update action in the controller. 

Upon this wise counsel, I wrote the following code to pass the fixture into the test via my setup method.

    test "should update post" do 
      assert_no_difference('Post.count') do 
        put :update, id: @post.id, post: {title: 'My Post', body: 'Updated Ipsum'}
      end

      assert_redirected_to post_path(assigns(:post))
    end

Viola!! The test passed. [Note: I believe there's more to how I discovered I needed call ```@post.id``` in my test, but I did not document as I went when writing this, so I can't fully recall. I do however better understand how to make the relationship between setup and testing useful.

UPDATE: It just came to me when I started documenting how I created the destroy action. When I ran into the URL error with update. I left it there for a while continued with the destroy action below and used an example of a Destroy test in [Rails Guides: Setup and Teardown](http://guides.rubyonrails.org/testing.html#setup-and-teardown) which gave the following example for passing an id into a test based on a setup method for calling a fixture ```delete :destroy, id: @article.id```. This information, combined with my Stack Overflow feedback, helped me form a functional test. Jury is still out on PATCH v PUT. Will update again as soon as I know something. 
***
**The Destroy Action Test**

The destroy test was duplicated from the destroy example in [Rails Guides:Setup and Teardown](http://guides.rubyonrails.org/testing.html#setup-and-teardown). 

Here is my test:

    test "should destroy post" do
      assert_difference('Post.count', -1) do
        delete :destroy, id: @post.id
      end
 
      assert_redirected_to posts_path
    end

I ran the test and, as expected, I got an error for having a missing action in my controller. Once I added the action and ran the test again, I get the expected error for a missing view. But my understanding is that delete, like update and create, is a function in of itself and not requirements for data from a model to pass to a view. That's why the controller redirects to path connected to a view. 

So this is the controller I wrote based [Tim Cheadle's Movie Night App events controller](https://github.com/timcheadle/movie-night/blob/master/app/controllers/events_controller.rb):

    def destroy
       @post = Post.find(params[:id])
       @post.destroy
       redirect_to posts_url, notice: 'Post deleted successfully'
    end
 
I ran the test and it passed. But does it test for all the required functions in the delete action?

```@post = Post.find(params[:id])``` and ```@post.destroy``` inside this action seem to be connected to
    
    assert_difference('Post.count', -1) do
      delete :destroy, id: @post.id
    end

of the destroy action test. I don't fully interpret this, but I believe it's testing for an assertion that there is a difference between ```Post.count``` and ```Post.count -1``` once delete utlizes delete utlizes the destroy method to destroy  a specific post as identified by its unique id (```delete :destroy, id: @post.id```. The ```id:``` attribute in the test corresponds, in my opinion, to ```@post = Post.find(params[:id]) in the controller and ```:destroy``` in the test corresponds with ```@post.destroy``` in the controller. 

The final part of the test we haven't covered is ```assert_redirected_to posts_path```. I believe this line of code passes the test because ```redirect_to posts_url, notice: 'Post deleted successfully'``` is written into the controller's destroy action. I know this because I've tested by changing it in the controller to a singular ```redirect_to **post**_url``` path and returned a test failure.
***
**Post Params**

In case I didn't get into this satisfactorily above, I'm sharing my understanding of ```post_params``` here. This is based only on my current understanding as of 10/13/15. For ```posts_controller.rb``` to store pass attributes attributes from a user to a model for storage in a database, it must have permission based on how the rails framework is built. Therefore, when the Create action calls a ```post_params``` method, it's actually looking for a method that will confirm that if attributes it's receiving data from are allowed to pass through the ```post.rb``` model to be saved in the ```tweleve_blog``` database from the controller for later use. 

Again this is based on my understanding, rails framework calls for the ```post_params``` to be created in private method, usually place right below a controller's destroy action.

This is the private method I wrote for the posts controller. 

    private

	def post_params
	    params.require(:post).permit(:title, :body)
	end

Without this method, my "put Create" test will return an ERROR for their being an undefined method for 'post_params'.