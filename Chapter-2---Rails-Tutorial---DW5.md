# Section 2.2.1 - A user tour

## 1 - (For readers who know CSS) Create a new user, then use your browser’s HTML inspector to determine the CSS id for the text “User was successfully created.” What happens when you refresh your browser?
 `a <p> tag have a id="notice" | The <p> tag still exists, but is omit in view page.`

## 2 - What happens if you try to create a user with a name but no email address?
`User is created without email`

## 3 - What happens if you try create a user with an invalid email address, like “@example.com”?
`The user is created in the same way that the email was typed`

## 4 - Destroy each of the users created in the previous exercises. Does Rails display a message by default when a user is destroyed?
`User was sucessfully destroyed.`


# 2.2.2 MVC in action
## By referring to Figure 2.11, write out the analogous steps for visiting the URL /users/1/edit.
> ` The browser issues a request for the /users URL.`
> ` Rails routes /users to the index action in the Users controller.`
> ` The index action asks the User model to retrieve all users (User.all).`
> ` The User model pulls all the users from the database.`
> ` The User model returns the list of users to the controller.`
> ` The controller captures the users in the @users variable, which is passed to the index view.`
> ` The view uses embedded Ruby to render the page as HTML.`
> ` The controller passes the HTML back to the browser.`

## Find the line in the scaffolding code that retrieves the user from the database in the previous exercise.
`@user = User.find(params[:id])
`
## What is the name of the view file for the user edit page?
` /toy_app/app/views/users/edit.html.erb`

## 2.3.1 A micropost microtour

## (For readers who know CSS) Create a new micropost, then use your browser’s HTML inspector to determine the CSS id for the text “Micropost was successfully created.” What happens when you refresh your browser?
`> a <p> tag have a id="notice" | The <p> tag still exists, but is omit in view page.`

## Try to create a micropost with empty content and no user id.
`> M_icropost was successfully created.`

## Try to create a micropost with over 140 characters of content (say, the first paragraph from the Wikipedia article on Ruby).
`> M_icropost was successfully created.`

## Destroy the microposts from the previous exercises.
`> M_icropost was successfully destroyed.`

## 2.3.2 Putting the micro in microposts

## Try to create a micropost with the same long content used in a previous exercise (Section 2.3.1.1). How has the behavior changed?
`> 1 error prohibited this m_icropost from being saved:
Content is too long (maximum is 140 characters)`

## (For readers who know CSS) Use your browser’s HTML inspector to determine the CSS id of the error message produced by the previous exercise.
`> div id="error_explanation" `

## 2.3.3 A user has_many microposts

## Edit the user show page to display the content of the user’s first micropost. (Use your technical sophistication (Box 1.1) to guess the syntax based on the other content in the file.) Confirm by visiting /users/1 that it worked.
> `It work's. The content of the first m_icropost is displayed.`

## The code in Listing 2.16 shows how to add a validation for the presence of micropost content in order to ensure that microposts can’t be blank. Verify that you get the behavior shown in Figure 2.16.
> `A error message is displayed: 1 error prohibited this m_icropost from being saved: Content can't be blank`

## Update Listing 2.17 by replacing FILL_IN with the appropriate code to validate the presence of name and email attributes in the User model (Figure 2.17).
> `validates :name, presence: true`
> `validates :email, presence: true`

## 2.3.4 Inheritance hierarchies

## By examining the contents of the Application controller file, find the line that causes ApplicationController to inherit from ActionController::Base.
> `class ApplicationController < ActionController::Base`

## Is there an analogous file containing a line where ApplicationRecord inherits from ActiveRecord::Base? Hint: It would probably be a file called something like application_record.rb in the app/models directory.
> `class ApplicationRecord < ActiveRecord::Base
  self.abstract_class = true
end`




