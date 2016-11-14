This page is a place for the contributors where to leave links, doubts and problems that we met through the development of the system.

## 1. Google Authentication [Solved]
We have to use an external user service to maintain sessions and user information. Look at the following gems to choose which one to use:
- [Google Omni Auth2](https://rubygems.org/gems/omniauth-google-oauth2)
- [Twitter OmniAuth](https://rubygems.org/gems/omniauth-twitter)

***
There is a tutorial [here](https://richonrails.com/articles/google-authentication-in-ruby-on-rails) about how to use Google Omni Auth2, so the decision is obvious.

## 2. URL [Solved]
We are trying to use `<% link_to ... %>` rails propriety to link our web. We have always had problems to use it.

***
Use `<a href="...">` instead

## 3. Database migrations [Solved]
At some point our migrations stop working (on execute `heroku run rails db:migration`) on the deployed Heroku app.

***
We have to reset the database if we create our models from scratch. This must be done from the web because it can't be done from command on c9 and then execute the migrations

## 4. Show errors when validating fields [Pending]
Comments and replies must not be in blank. That's why the contain the `validate :content, presence: true` sentence in their model definition. However, we can't show the error section like we used to do when submitting a blank contribution.

***