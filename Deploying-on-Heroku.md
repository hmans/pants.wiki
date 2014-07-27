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

# If you want to be able to upload local assets, you'll need
# an Amazon S3 bucket and configure your #pants to use it.
#
# Example:
#
heroku config:set S3_REGION=eu-west-1
heroku config:set S3_BUCKET=pants
heroku config:set S3_ACCESS_KEY_ID=<your access key ID>
heroku config:set S3_SECRET_ACCESS_KEY=<your secret access key>

# Finally, push the code to Heroku. Your #pants should now be running!
#
git push heroku master
```
