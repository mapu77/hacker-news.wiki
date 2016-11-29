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

## 4. Show errors when validating fields [Solved]
Comments and replies must not be in blank. That's why the contain the `validate :content, presence: true` sentence in their model definition. However, we can't show the error section like we used to do when submitting a blank contribution.

***
At the end, we decided to use the `required` parameter on forms to simplify the work.

## 5. User authentication via api-key [Solved]
How does the api-key user authoritzation/authentication works on Ruby on Rails?

***
Finally, `apikey` is sent in the header of each request from Swagger. On rails code, we permit only the keys that are stored on the database. If the key don't exists for a user, rails renders a `Error 401: Unauthorized User`.

## 6. Header problems with CORS [Solved]
Swagger requires to work with CORS due to its cross-origin calls.
They said to add this code to our header's response:
`Access-Control-Allow-Origin: editor.swagger.io`
`Access-Control-Allow-Headers: Origin, X-Requested-With, Content-Type, Accept`

We need a way not to replicate this in our code and have a function that adds this on every response.

***
In order to solve this, we included this method in our `application_controller.rb`:
```
  def cors_set_access_control_headers
    headers['Access-Control-Allow-Origin'] = '*'
    headers['Access-Control-Allow-Methods'] = '*'
    headers['Access-Control-Max-Age'] = "1728000"
  end
```
... and then we must include a `after_action` the top of every other controller so it is executed after every method in the controller.

## 7. Google token changes [Pending]
We use Google's token to grant access to our API, but this token changes every time the user logs in. Shall we think in changing it to an auto-generated and constant token? Or we can leave it this way, at least for the first version?