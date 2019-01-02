# Entwickler Doku #

## Projektidee ##
bla

## Technologien / Frameworks ##
* Ruby on Rails (Ruby with RubyGems, Bundler, Rails)
* ~~PostgreSQL~~ sqlite3
* Google Maps
* Bootstrap 3, jQuery
* Image Magick

## Datenmodell ##
![ER Diagram](images/erd.png)

## Umsetzung
### Details
[Link to Rails Documentation (Laura)](Dev-Rails-Laura)
### MVC
### Routen
| Prefix      	| Verb   	| URI Pattern       	| Controller#Action 	|
|-------------	|--------	|-------------------	|-------------------	|
| home_index  	| GET    	| /home/index       	| home#index        	|
| root        	| GET    	| /                 	| home#index        	|
| sites       	| GET    	| /sites            	| sites#index       	|
|             	| POST   	| /sites            	| sites#create      	|
| new_site    	| GET    	| /sites/new        	| sites#new         	|
| edit_site   	| GET    	| /sites/:id/edit   	| sites#edit        	|
| site        	| GET    	| /sites/:id        	| sites#show        	|
|             	| PATCH  	| /sites/:id        	| sites#update      	|
|             	| PUT    	| /sites/:id        	| sites#update      	|
|             	| DELETE 	| /sites/:id        	| sites#destroy     	|
| reviews     	| GET    	| /reviews          	| reviews#index     	|
|             	| POST   	| /reviews          	| reviews#create    	|
| new_review  	| GET    	| /reviews/new      	| reviews#new       	|
| edit_review 	| GET    	| /reviews/:id/edit 	| reviews#edit      	|
| review      	| GET    	| /reviews/:id      	| reviews#show      	|
|             	| PATCH  	| /reviews/:id      	| reviews#update    	|
|             	| PUT    	| /reviews/:id      	| reviews#update    	|
|             	| DELETE 	| /reviews/:id      	| reviews#destroy   	|
