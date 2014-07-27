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

# Configure application secrets. Don't share these with anyone.
#
heroku config:set SECRET_KEY_BASE==`bin/rake secret`
heroku config:set DRAGONFLY_SECRET==`bin/rake secret`
heroku config:set API_TOKEN_SECRET==`bin/rake secret`

# Finally, push the code to Heroku.
#
git push heroku master
```
