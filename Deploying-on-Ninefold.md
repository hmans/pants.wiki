## Ninefold is Heroku done right and affordable

If you don't know [Ninefold](https://ninefold.com) yet, you should check them out. They have a free tier promotion running and are specialized in performant Rails hosting.

## Fork the #pants repo

Ninefold uses your GitHub account to retrieve the app to deploy, so you need your own pants fork.

## Create a ninefold account

And choose your GitHub pants fork as app to deploy.

![Git Repo](https://monosnap.com/image/kQZuNKymXHNXvspKlpJOL9O974uYdD.png)

## Choose the architecture of your app

![Architecture](https://monosnap.com/image/GlnlGnOsrYqFIs9szPZeYQYbCgm8kA.png)

1. Choose the region that is nearest to your location (Unfortunately the don't offer an european server yet)
2. Choose the type of server (1GB RAM and 1 VCPU is enough and free)
3. Uncheck the dedicated DB server option (Unless you want to pay extra)
4. Uncheck the background workers option

## Setup ENV vars

Ninefold already generated a `SECRET_KEY_BASE` for you and lets you enter additional keys.

The following two are optional (they will reuse `SECRET_KEY_BASE` if not set)

* `DRAGONFLY_SECRET`
* `API_TOKEN_SECRET`

If you have a local rails app installed then you can use this handy rake task to generate them:

```bash
bin/rake secret
```

Just paste them into the textarea where the `SECRET_KEY_BASE` is already present.

Example:

```bash
...
DRAGONFLY_SECRET=y0urs3cr3tk3y
...
```

### Amazon S3

If you want to be able to upload local assets, you'll need an Amazon S3 bucket and configure your #pants to use it.

Example:

```bash
S3_REGION=eu-west-1
S3_BUCKET=pants
S3_ACCESS_KEY_ID=<your access key ID>
S3_SECRET_ACCESS_KEY=<your secret access key>
```

## Watch the app being deployed

The app should now be deployed automatically.

*This will take some minutes.*

## Setup pants

After the app has been deployed some setup tasks need to run.

These tasks can easily be run with the `ninefold` cli gem.

### Install ninefold cli

```bash
gem install ninefold
```

### Login into ninefold cli

```bash
ninefold login
```

### Prepare the database

```bash
ninefold rake db:setup
```

### Setup your first user

```bash
ninefold console
```

And enter:

```ruby
User.hosted.create! domain: 'your.domain.name', password: 'your new password', admin: true
```

## That's it \o/

hopefully...