# this page is work in progress!
***

# What is dokku?
> Docker powered mini-Heroku. The smallest PaaS implementation you've ever seen.
[see dokku github repo](https://github.com/progrium/dokku)

# requirements
## docker and dokku
Please install [dokku](https://github.com/progrium/dokku) first, be sure that your docker, dokku and nginx setup works like needed.

## database
To get pants working your need a working postgresql setup somehow reachable by your pants instance. Setup postgres with dokku is easy - see dokku documentation on [dokku plugins](https://github.com/progrium/dokku/wiki/Plugins) and also checkout this [example on how to setup your rails app with postgres and dokku.](http://jipiboily.com/2013/install-dokku-postgresql-with-docker-for-your-rails-app-or-whatever-else-almost)

# configure pants
## clone and deploy
First clone the #pants github repository to your workstation, then add your dokku installation and a desired "project name" to your local clone, finally push. This will take some time, dokku build your docker container and boot the application afterwards.

```
git clone git@github.com:hmans/pants.git
git remote add dokku dokku@YOUR_SERVER_GOES_HERE:DOKKU_PROJECT
git push dokku master
Counting objects: 3622, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (1088/1088), done.
Writing objects: 100% (3622/3622), 420.63 KiB | 0 bytes/s, done.
Total 3622 (delta 2433), reused 3601 (delta 2420)
remote: Cloning into '/tmp/tmp.23whfck4jl'...
-----> Cleaning up ...
remote: warning: You appear to have cloned an empty repository.
remote: done.
-----> Building hose ...
remote: HEAD is now at ef2c654... configure production database via environment. better for dokku deployments.
       Ruby app detected
-----> Compiling Ruby/Rails
-----> Using Ruby version: ruby-2.1.2
-----> Installing dependencies using 1.5.2
       Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
       Fetching gem metadata from https://rubygems.org/........
       Fetching additional metadata from https://rubygems.org/..
       Fetching git://github.com/hmans/slodown.git
       Fetching git://github.com/indieweb/mention-client-ruby.git
       Using json (1.8.1)
...
       Installing sanitize (3.0.0)
       Using slodown (0.1.3) from git://github.com/hmans/slodown.git (at master)
       Your bundle is complete!
       Gems in the groups development and test were not installed.
       It was installed into ./vendor/bundle
       Post-install message from dragonfly:
       ================================================================================
       You've installed Dragonfly hooray!!
       Quite a few things have changed since version 0.9.
       Please check the documentation at <http://markevans.github.io/dragonfly>
       and see upgrade notes at <https://github.com/markevans/dragonfly/wiki/Upgrading-from-0.9-to-1.0> if upgrading.
       ================================================================================
       Post-install message from httparty:
       When you HTTParty, you must party hard!
       Bundle completed (50.11s)
       Cleaning up the bundler cache.
-----> Preparing app for Rails asset pipeline
       Running: rake assets:precompile
       I, [2014-08-03T21:27:22.830489 #1033]  INFO -- : Writing /build/app/public/assets/application-dc86c3c83aba82cb4c09c61fed663937.js
       I, [2014-08-03T21:27:25.327067 #1033]  INFO -- : Writing /build/app/public/assets/application-02b66fcef4101b34bf5f5f81d18a19cd.css
       I, [2014-08-03T21:27:25.334421 #1033]  INFO -- : Writing /build/app/public/assets/FontAwesome-5c287b52bc18a90543f9fca24e9aada6.otf
       I, [2014-08-03T21:27:25.335227 #1033]  INFO -- : Writing /build/app/public/assets/fontawesome-webfont-193779f97a012b987d59a85827509b89.eot
       I, [2014-08-03T21:27:25.335950 #1033]  INFO -- : Writing /build/app/public/assets/fontawesome-webfont-d42172918017239238457bdd6f8152bf.svg
       I, [2014-08-03T21:27:25.337001 #1033]  INFO -- : Writing /build/app/public/assets/fontawesome-webfont-b3884e8c99f97377e242bc01a2aebfd6.ttf
       I, [2014-08-03T21:27:25.337846 #1033]  INFO -- : Writing /build/app/public/assets/fontawesome-webfont-8256e2389e155e0b32d94d9afacdf5e6.woff
       Asset precompilation completed (7.61s)
       Cleaning assets
       Running: rake assets:clean
-----> WARNINGS:
       Include 'rails_12factor' gem to enable all platform features
       See https://devcenter.heroku.com/articles/rails-integration-gems for more information.
-----> Discovering process types
       Procfile declares types -> web
       Default process types for Ruby -> rake, console, web, worker
-----> Releasing hose ...
-----> Deploying hose ...
=====> Application deployed:
       http://PROJECT_NAME.YOUR_SERVER
```

Well, your application is almost ready now. You should be able to open the given URL in your webbrowser - but there will be an error message...

## set database and s3 credentials
You need to configure pants with database and amazon s3 credentails bevore using the application. To do so, login to your dokku server and use the dokku commandline tool to configure the container environment:

```
$ dokku config:set hose \
  S3_REGION="s3-eu-west-1" \
  S3_BUCKET=YOUR_BUCKET_NAME \
  S3_ACCESS_KEY_ID=YOUR_ACCESS_KEY_ID \
  S3_SECRET_ACCESS_KEY=YOUR_SECRET_ACCESS_KEY \
  DATABASE_URL="postgres://$USERNAME:$PASSWORD@$DATABASE_SERVER/$DATABASE_NAME"

-----> Setting config vars and restarting hose
S3_REGION:               "s3-eu-west-1"
S3_BUCKET:               YOUR_BUCKET_NAME
S3_ACCESS_KEY_ID:        YOUR_ACCESS_KEY_ID
S3_SECRET_ACCESS_KEY:    YOUR_SECRET_ACCESS_KEY
DATABASE_URL:            postgres://$USERNAME:$PASSWORD@$DATABASE_SERVER/$DATABASE_NAME
-----> Releasing hose ...
-----> Release complete!
-----> Deploying hose ...
-----> Deploy complete!
```

Adjust database and s3 credentials to suit your needs.

## seed the database
Login to your dokku server again and create a new container instance of your pants container and execute commands inside this container. Unfortunately libreadline5 is missing in our new container, so to start rails console we first have to install this lib...

```
$ dokku run hose bash
root@95cb01f8d65f:~# apt-get update && apt-get -y install libreadline5
...
root@95cb01f8d65f:~# rake db:setup
...
-- initialize_schema_migrations_table()
   -> 0.0270s
root@95cb01f8d65f:~# rails console
Loading production environment (Rails 4.1.4)
irb(main):001:0> User.hosted.create! domain: 'your_dokku_domain', \
irb(main):002:0* password: 'your admin password', admin: true
=> #<User id: 1, domain: "your_dokku_domain", display_name: "your_dokku_domain", password_digest: ".....", created_at: "2014-08-11 05:40:51", updated_at: "2014-08-11 05:40:51", locale: "en", url: "http://your_dokku_domain", hosted: true, gosquared_id: nil, image_uid: nil, google_analytics_id: nil, last_polled_at: nil, flair_uid: nil, admin: true, web_links: [], friends_visible: true>
```

## finished

