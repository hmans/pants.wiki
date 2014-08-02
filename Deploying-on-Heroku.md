``` bash
# Clone the #pants repository to your local development machine.
#
# Note that depending on the level of modifications you want to
# perform, you may want to create your own fork of #pants first
# and use that instead.
#
git clone https://github.com/hmans/pants.git
cd pants

# Install gem dependencies.
#
bundle install

# Install the Heroku gem or Toolbelt. The gem always claims it's
# been deprecated, but don't worry, it works fine.
#
# Note that you'll also have to create a Heroku account if you
# haven't done so before. The Heroku gem will ask you for your
# credentials once you start using it.
#
gem install heroku

# Create a new Heroku app.
#
heroku create [appname]

# If you're using your own domain name, add it to your app:
#
heroku domains:add <domain>

# Configure application secrets. Don't share these with anyone.
#
heroku config:set SECRET_KEY_BASE==`bin/rake secret`

# The following two are optional (they will reuse SECRET_KEY_BASE if not set)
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

# Push the code to Heroku.
#
git push heroku master

# Now set up your database.
#
heroku run rake db:setup

# Now all that's left to do is to set up your primary user.
#
heroku run rails console
> User.hosted.create! domain: 'your.domain.name', \
  password: 'your new password', admin: true

# Done! I hope.
```
