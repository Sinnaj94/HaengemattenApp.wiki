# Rails-Doku #

## General ##
* **generate home controller**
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

* **create app/assets/javascripts/application.js**
* **Routes**
	Open the file *config/routes.rb* in your editor.

      Rails.application.routes.draw do
  		get 'home/index'
  		root 'home#index'
	  end

    Generate Routes

      $ bin/rails routes
                   Prefix Verb   URI Pattern                   Controller#Action
                     root GET    /                             home#index
       rails_service_blob GET    /rails/active_storage/blobs/:signed_id/*filename(.:format) active_storage/blobs#show
      rails_blob_representation GET    /rails/active_storage/representations/:signed_blob_id/:variation_key/*filename(.:format) active_storage/representations#show
       rails_disk_service GET    /rails/active_storage/disk/:encoded_key/*filename(.:format) active_storage/disk#show
      update_rails_disk_service PUT    /rails/active_storage/disk/:encoded_token(.:format) active_storage/disk#update
      rails_direct_uploads POST   /rails/active_storage/direct_uploads(.:format) active_storage/direct_uploads#create



* **photo upload -> use ActiveStorage** (see https://guides.rubyonrails.org/active_storage_overview.html)
      
      $ rails active_storage:install
      $ bin/rails db:migrate

* Exkurs: Change File endings to LF
      
      $ find . -type f -exec dos2unix {} \;
      
***

## Data model ##

* **add Site**

      $ rails g scaffold Site name:string description:text longitude:decimal latitude:decimal
	  
  and add precision (15) and scale (13) in the migration file
  
	  add_column :sites, :latitude, :decimal, precision: 15, scale: 13
      add_column :sites, :longitude, :decimal, precision: 15, scale: 13

  or (directly)  
	  $ rails g scaffold Site name:string description:text longitude:decimal{15.13} latitude:decimal{15.13}
      invoke  active_record
      create    db/migrate/20181223003131_create_sites.rb
      create    app/models/site.rb
      invoke    test_unit
      create      test/models/site_test.rb
      create      test/fixtures/sites.yml
      invoke  resource_route
       route    resources :sites
      invoke  scaffold_controller
      create    app/controllers/sites_controller.rb
      invoke    erb
      create      app/views/sites
      create      app/views/sites/index.html.erb
      create      app/views/sites/edit.html.erb
      create      app/views/sites/show.html.erb
      create      app/views/sites/new.html.erb
      create      app/views/sites/_form.html.erb
      invoke    test_unit
      create      test/controllers/sites_controller_test.rb
      create      test/system/sites_test.rb
      invoke    helper
      create      app/helpers/sites_helper.rb
      invoke      test_unit
      invoke    jbuilder
      create      app/views/sites/index.json.jbuilder
      create      app/views/sites/show.json.jbuilder
      create      app/views/sites/_site.json.jbuilder
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/sites.coffee
      invoke    scss
      create      app/assets/stylesheets/sites.scss
      
      # scss generation does not work with scaffolding and sassc -> workaround
      $ rails generate controller Reviews
      
      $ rake db:migrate
      
* **add Site validations**
  open *app\models\site.rb* and enter

      class Site < ApplicationRecord
        validates :name, presence: true
      end

* **add Rating**

      $ rails g scaffold Review rating:integer comment:text site:references
      invoke  active_record
      create    db/migrate/20181222180638_create_reviews.rb
      create    app/models/review.rb
      invoke    test_unit
      create      test/models/review_test.rb
      create      test/fixtures/reviews.yml
      invoke  resource_route
       route    resources :reviews
      invoke  scaffold_controller
      create    app/controllers/reviews_controller.rb
      invoke    erb
       exist      app/views/reviews
      create      app/views/reviews/index.html.erb
      create      app/views/reviews/edit.html.erb
      create      app/views/reviews/show.html.erb
      create      app/views/reviews/new.html.erb
      create      app/views/reviews/_form.html.erb
      invoke    test_unit
      create      test/controllers/reviews_controller_test.rb
      create      test/system/reviews_test.rb
      invoke    helper
      create      app/helpers/reviews_helper.rb
      invoke      test_unit
      invoke    jbuilder
      create      app/views/reviews/index.json.jbuilder
      create      app/views/reviews/show.json.jbuilder
      create      app/views/reviews/_review.json.jbuilder
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/reviews.coffee
      invoke    scss
      create      app/assets/stylesheets/reviews.scss
      
      # scss generation does not work with scaffolding and sassc -> workaround
      $ rails generate controller Reviews
      
      $ rake db:migrate
      
* **add Review validations**
  open *app\models\review.erb* and enter

      class Review < ApplicationRecord
        validates :rating, numericality: { only_integer: true, 
                                           greater_than_or_equal_to: 1, 
                                           less_than_or_equal_to: 5}
        ...

* **link Review to Site**
  open *app\models\review.rb* and enter (should be already there)

      class Review < ApplicationRecord
        belongs_to :site
        validates ...
        
  open *app\models\site.rb* and enter

      class Site < ApplicationRecord
        has_many :reviews, dependent: :destroy	# important for cascading operations
        validates ...

      
* **Seed Tables**
 enter in *db\seed.rb*:

      Review.delete_all
      Site.delete_all
      
      site1 = Site.create(name: 'Stadtpark', description: 'abca', latitude: '1.234', longitude: '19.234')
      ...
      Review.create(rating: 3, comment: 'schon okay da...', site_id: site1.id)
      ...
       
 seed

      $ rake db:seed


***

## Frontend ##

* **add Bootstrap 3**
  add to *Gemfile*

      # Use Bootstrap 3
      gem 'jquery-rails', '~> 4.3.1'
      gem 'bootstrap-sass', '~> 3.4.0'   # has now sassc
      # !!! don't use gem 'bootstrap', '~> 4.1.3'

  create *app\assets\stylesheets\style.scss* and enter

      @import "bootstrap-sprockets";
      @import "bootstrap";

  link the new stylesheet in *app\assets\stylesheets\application.css* (delete all other entries)

      /*
       *= require style
       *= require_self
      */

  add to *app\assets\javascripts\application.js* (beginning)

      //= require jquery3
      //= require bootstrap-sprockets

  include bootstrap stylesheet in *app\views\layouts\applicationhtml.erb*

      <%= stylesheet_link_tag href="https://maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css" %>

* **link to Site list (from Home)**
  in *app\views\home\index.html.erb*

      <%= link_to 'Liste der Hängematten', controller: 'sites' %>

* **use glyphs** (show rating as stars and links as pics)
  open *app/models/review.erb* and add (bottom)

        def blank_stars
	      5 - rating.to_i
        end

  in *app/views/reviews/index.html.erb*

      <tbody>
        <% @reviews.each do |review| %>
        <tr>
          <td>
		    <% review.rating.to_i.times do  %>
			  <span class="glyphicon glyphicon-star text-warning"></span>
		    <% end %>
		    <% review.blank_stars.times do %>
			  <span class="glyphicon glyphicon-star-empty text-muted"></span>
		    <% end %>
	      </td>
          <td><%= review.comment %></td>
          <td><%= link_to '<i class="fa fa-search"></i>'.html_safe, review %></td>
          <td><%= link_to '<i class="fa fa-pencil"></i>'.html_safe, edit_review_path(review) %></td>
          <td><%= link_to '<i class="fa fa-trash"></i>'.html_safe, 
                           review, method: :delete, data: { confirm: 'Are you sure?' } %>
          </td>
        </tr>
        <% end %>
      </tbody>

* **add Filter to Review List**
  in *app\controllers\review_controller.rb*

      def index
        if params[:site].blank?
		  # get all reviews and their corresponding sites and order them descending
		  @reviews = Review.joins(:site).order(created_at: :desc).includes(:site)
	    else
		  # get all reviews which belong to site name in parameter, order them descending and also get corresponding site
		  @reviews = Review.joins(:site).where( sites: { name: params[:site] }).order(created_at: :desc).includes(:site)
	    end
      end

  Since reviews and sites must be both queried, it is better to use JOIN -> one query instead of two

  create new routine (somewhere at the end)

      # load all sites that are referenced by reviews for use in filter
	  def set_sitesref
        @sitesref = Site.joins(:reviews).group('name')
      end

  set routine load (at beginning)

      before_action :set_sitesref, only: [:index, :destroy]

  in *app\views\reviews\index.html.erb*

      Filter: <%= link_to 'All', reviews_path %>
              <% @sitesref.find_each do |site| %>
				<%= link_to site.name, reviews_path(site: site.name) %>
			  <% end %>

* **show site info with reviews**
  add to *app\views\reviews\index.html.erb* or *show.html.erb*,
  e.g.:

      <%= @review.site_id %>
      <%= @review.site.name %>
      <%= @review.site_name %>     # after delegate in model (see below)

  in *app\models\review.rb*

      delegate :name, :to => :site, :prefix => true    #-> @review.site_name

* **link from review to site**
  (because of join in reviews controller, @review contains now also the corresponding site object -> can be directly accessed via review.site and used as route)

  in *app\views\reviews\index.html.erb*

      <%= link_to review.site.name, review.site %>

  in *app\controllers\reviews_controller.rb*

      def show
	    @review = Review.joins(:site).includes(:site).find(params[:id])
      end

  do not forget to remove :show from before_action :set_review (at the top of the file)

  in *app\views\reviews\show.html.erb*

      <%= link_to @review.site.name, @review.site %>

* **show ratings in site views**
  in *app\controllers\sites_controller.rb*

      def show
        @reviews = Review.where(site_id: @site.id).order("created_at DESC")
      end

  in *app\views\sites\show.html.erb*

      <% @reviews.each do |review| %>
        <% review.rating %>
        <%= review.comment %></li>
      <% end %>

* **add review counter to site**

	  $ rails generate migration AddReviewsCountToSites reviews_count:integer
	  $ rails db:migrate

  open *app\models\review.rb* and change the 'belongs_to' line
  
	  belongs_to :site, counter_cache: true
	  
  in *app\views\sites\index.html.erb* and *app\views\sites\index.html.erb* add
	  `<%= site.reviews.size %>` or
	  `<%= @site.reviews.size %>`