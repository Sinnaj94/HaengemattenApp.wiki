# Entwickler Doku #

## Projektidee ##
bla

## Technologien / Frameworks ##
* Ruby on Rails
* PostgreSQL
* Google Maps

## Datenmodell und Umsetzung ##

## Verlauf

* generate controller
```
      $ bin/rails generate controller Home index
        create  app/controllers/home_controller.rb
         route  get 'home/index'
        invoke  erb
        create    app/views/home
        create    app/views/home/index.html.erb
        invoke  test_unit
        create    test/controllers/home_controller_test.rb
        invoke  helper
        create    app/helpers/home_helper.rb
        invoke    test_unit
        invoke  assets
        invoke    coffee
        create      app/assets/javascripts/home.coffee
        invoke    scss
        create      app/assets/stylesheets/home.scss
```

* Open the file config/routes.rb in your editor.

      Rails.application.routes.draw do
  		get 'home/index'
 
  		root 'home#index'
	  end

* create app/assets/javascripts/application.js
* Ressource hammocks anlegen
config/routes.rb
```
      Rails.application.routes.draw do
  		get 'home/index'

          resources :hammocks

  		root 'home#index'
	  end
```
```
$ bin/rails routes
                   Prefix Verb   URI Pattern                   Controller#Action
               home_index GET    /home/index(.:format)         home#index
                 hammocks GET    /hammocks(.:format)           hammocks#index
                          POST   /hammocks(.:format)           hammocks#create
              new_hammock GET    /hammocks/new(.:format)       hammocks#new
             edit_hammock GET    /hammocks/:id/edit(.:format)  hammocks#edit
                  hammock GET    /hammocks/:id(.:format)       hammocks#show
                          PATCH  /hammocks/:id(.:format)       hammocks#update
                          PUT    /hammocks/:id(.:format)       hammocks#update
                          DELETE /hammocks/:id(.:format)       hammocks#destroy
                     root GET    /                             home#index
       rails_service_blob GET    /rails/active_storage/blobs/:signed_id/*filename(.:format) active_storage/blobs#show
rails_blob_representation GET    /rails/active_storage/representations/:signed_blob_id/:variation_key/*filename(.:format) active_storage/representations#show
       rails_disk_service GET    /rails/active_storage/disk/:encoded_key/*filename(.:format) active_storage/disk#show
update_rails_disk_service PUT    /rails/active_storage/disk/:encoded_token(.:format) active_storage/disk#update
     rails_direct_uploads POST   /rails/active_storage/direct_uploads(.:format) active_storage/direct_uploads#create
```

* Hammocks Controller
      $ bin/rails generate controller Hammocks
        create  app/controllers/hammocks_controller.rb
        invoke  erb
        create    app/views/hammocks
        invoke  test_unit
        create    test/controllers/hammocks_controller_test.rb
        invoke  helper
        create    app/helpers/hammocks_helper.rb
        invoke    test_unit
        invoke  assets
        invoke    coffee
        create  app/assets/javascripts/hammocks.coffee
        invoke    scss
        create  app/assets/stylesheets/hammocks.scss
        
* edit app/controllers/hammocks_controller.rb
      class HammocksController < ApplicationController
        def new
        end
        
        def create
          render plain: params[:hammock].inspect
        end
      end
      
* create app/views/hammocks/new.html.erb and enter

      <h1>New Hammock</h1>

      <%= form_with scope: :hammock, url: hammocks_path, local: true do |form| %>
        <p>
          <%= form.label :name %><br>
          <%= form.text_field :name %>
        </p>
 
        <p>
          <%= form.label :description %><br>
          <%= form.text_area :description %>
        </p>
  
        <p>
          <%= form.label :lang %><br>
          <%= form.text_field :lang %>
        </p>
  
        <p>
          <%= form.label :lat %><br>
          <%= form.text_field :lat %>
        </p>
 
        <p>
          <%= form.submit %>
        </p>
      <% end %>
      
      <%= link_to 'Back', hammocks_path %>

* create the Hammock model
      $ bin/rails generate model Hammock name:string description:text lang:float lat:float
        invoke  active_record
        create    db/migrate/20181221224005_create_hammocks.rb
        create    app/models/hammock.rb
        invoke    test_unit
        create      test/models/hammock_test.rb
        create      test/fixtures/hammocks.yml
        
* run migration
      $ bin/rails db:migrate

* create app/views/hammocks/show.html.erb and enter

      <p>
        <strong>Title:</strong>
        <%= @hammock.name %>
      </p>
 
      <p>
        <strong>Description:</strong>
        <%= @hammock.description %>
      </p>

      <p>
        <strong>Longitude:</strong>
        <%= @hammock.lang %>
      </p>

      <p>
        <strong>Latitude:</strong>
        <%= @hammock.lat %>
      </p>

      <%= link_to 'Back', hammocks_path %>

* create app/views/hammocks/index.html.erb and enter

      <h1>Listing hammocks</h1>
 
      <%= link_to 'New hammock', new_hammock_path %>
      <table>
        <tr>
          <th>Name</th>
          <th>Description</th>
          <th>Longitude</th>
          <th>Latitude</th>
          <th></th>
        </tr>
 
        <% @hammocks.each do |hammock| %>
          <tr>
            <td><%= hammock.name %></td>
            <td><%= hammock.description %></td>
            <td><%= hammock.lang %></td>
            <td><%= hammock.lat %></td>
            <td><%= link_to 'Show', hammock_path(hammock) %></td>
          </tr>
        <% end %>
      </table>

***

* new migration: change columns
      $ bin/rails generate migration ChangeHammockColumns
enter in new db/migrate/xxx_change_hammock_columns.rb
      class ChangeHammockColumns < ActiveRecord::Migration[5.2]
        def change
          change_table :hammocks do |t|
            t.rename :lang, :longitude
            t.rename :lat, :latitude
            t.integer :stars
	      end
        end
      end

* photo upload -> use ActiveStorage (see https://guides.rubyonrails.org/active_storage_overview.html)
      $ rails active_storage:install
      $ bin/rails db:migrate
enter
      
***

** Data model **

* add Rating
      rails g scaffold Review rating:integer comment:text
      rails generate controller Reviews

* remove stars from Hammock and link review to hammock
      bin/rails generate migration RemoveStarsFromHammocks stars:integer
      