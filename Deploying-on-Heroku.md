``` bash
# Clone the #pants repository to your local development machine.
#
git clone https://github.com/hmans/pants.git
cd pants

# Install gem dependencies.
#
bundle install

# Install the Heroku gem or Toolbelt.
#
gem install heroku

# Create a new Heroku app.
#
heroku create [appname]

# Set a bunch of environment variables. You can generate secrets using `rake secret`.
#
heroku config:set SECRET_KEY_BASE=<a secret key>
heroku config:set DRAGONFLY_SECRET=<a secret key>
heroku config:set API_TOKEN_SECRET=<a secret key>

# Finally, push the code to Heroku.
#
git push heroku master
```
