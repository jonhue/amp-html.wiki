_If you already have an app, refer to the [**Migrating to AMP HTML**](https://github.com/jonhue/amphtml/wiki/Guides:-Migrating-to-AMP-HTML) guide._
<br><br>
* [Creating a new Rails app](https://github.com/jonhue/amphtml/wiki/Getting-started#creating-a-new-rails-app)
* [Installing AMP-HTML](https://github.com/jonhue/amphtml/wiki/Getting-started#installing-amp-html)
<br><br>
## Creating a new Rails app

First things first, we need to create a Rails app with a controller:

    $ rails new hello_amp
    $ rails g controller welcome index

Then go into your routes and add:

```ruby
Rails.application.routes.draw do
  root 'welcome#index'
end
```

Now start your server in a new terminal:

    $ rails s

and open `http://localhost:3000`. You should see the index page of your `app/views/welcome` directory.
<br><br>
## Installing AMP-HTML

Add to your Gemfile:

```ruby
gem 'amphtml'
```

and run `bundle` in your terminal.

Now generate the files necessary for AMP-HTML:

    $ rails g amphtml:bundle -n "Hello AMP"