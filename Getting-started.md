_If you already have an app, refer to the [**Migrating to AMP HTML**](https://github.com/slooob/amp-html/wiki/Guides:-Migrating-to-AMP-HTML) guide._
<br><br>
* [Creating a new Rails app](#creating-a-new-rails-app)
* [Installing amp-html](#installing-amp-html)
<br><br>
## Creating a new Rails app

First things first, we need to create a Rails app with a controller:

    $ rails new hello_amp
    $ cd hello_amp
    $ rails g controller welcome index

Then go into your routes and add:

```ruby
Rails.application.routes.draw do
    root 'welcome#index'
end
```

Now start your server in a new terminal window:

    $ rails s

and open `http://localhost:3000`. You should see the index page of your `app/views/welcome` directory.
<br><br>
## Installing amp-html

Add to your Gemfile:

```ruby
gem 'amp-html'
```

and run `bundle` in your terminal.

Now generate the files necessary:

    $ rails g mozaic:install
    $ rails g amp_html

Your app is now using AMP. Don't forget to **restart your server**.

Let's leverage the power of [Mozaic](https://github.com/jonhue/mozaic) to make the use of AMP in our app fully dynamic. Replace the contents of your `app/views/layouts/application.html.erb` file with:

```haml
= amp_mozaic do
    = yield
```

Lastly before our integration is complete, make sure to remove Turbolinks from your apps asset pipeline (`app/assets/javascripts/application.js`) as it does not work well with AMP.

Now take a look at your app with a browser. Launch `http://localhost:3000#development=1`. Open the Dev-Tools (`F12`) and notice that the AMP validation was successfull.