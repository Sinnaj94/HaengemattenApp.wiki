# Rails-Doku #

## Authentication and Authorization ##

  see https://medium.com/@wintermeyer/authentication-from-scratch-with-rails-5-2-92d8676f6836
  
* **install bcypt**
  add to *Gemfile*

      # Use ActiveModel has_secure_password
	  gem 'bcrypt', '~> 3.1.7'

  run ‘$ bundle install’

* **scaffold User**

      $ rails g scaffold User first_name:string last_name:string email:uniq password:digest
	  $ rails db:migrate
	  
* **setup user vaidations**

  in *app\models\user.rb*

	  class User < ApplicationRecord
		has_secure_password
  
		validates :email, presence: true, uniqueness: true
	  end

* **setup session controller**

	  $ rails g controller sessions new create destroy
	  
  open *app/controllers/sessions_controller.rb* and enter
  
	  class SessionsController < ApplicationController
		def new
		end

		def create
		  user = User.find_by_email(params[:email])
		  if user && user.authenticate(params[:password])
			session[:user_id] = user.id
			redirect_to root_url, notice: "Logged in!"
		  else
			flash.now[:alert] = "Email or password is invalid"
			render "new"
		  end
		end

		def destroy
		  session[:user_id] = nil
		  redirect_to root_url, notice: "Logged out!"
		end

	  end

  open *app\views\sessions\new.html.erb*

	  <p id="alert"><%= alert %></p>

	  <h1>Login</h1>

	  <%= form_tag sessions_path do |form| %>
		<div class="field">
		  <%= label_tag :email %>
		  <%= text_field_tag :email %>
		</div>

		<div class="field">
		  <%= label_tag :password %>
		  <%= password_field_tag :password %>
		</div>

		<div class="actions">
		  <%= submit_tag "Login" %>
		</div>
	  <% end %>

  fix *config\routes.rb*
  
  add below ‘resources :users‘
  
	  resources :sessions, only: [:new, :create, :destroy]
  
	  get 'signup', to: 'users#new', as: 'signup'
	  get 'login', to: 'sessions#new', as: 'login'
	  get 'logout', to: 'sessions#destroy', as: 'logout'

* **current_user**

  in *app\controllers\application_controller.rb*
  
	  class ApplicationController < ActionController::Base
		helper_method :current_user

		def current_user
		  if session[:user_id]
			@current_user ||= User.find(session[:user_id])
		  else
			@current_user = nil
		  end
		end
	  end

  in *app\views\home\index.html.erb*
  
	  <p id="notice"><%= notice %></p>

	  <h1>Home</h1>

	  <% if current_user %>
		Logged in as <%= current_user.email %>.
		<%= link_to 'Liste der Hängematten', controller: 'sites' %>
		<%= link_to "Log Out", logout_path %>
	  <% else %>
		<%= link_to "Sign Up", signup_path %> or 
		<%= link_to "Log In", login_path %>
	  <% end %>

* **install CanCanCan**

  in the *Gemfile*
  
	  gem 'cancancan', '~> 2.0'
	  
  run ‘$ bundle install’
  
  setup abilities
  
	  rails g cancan:ability