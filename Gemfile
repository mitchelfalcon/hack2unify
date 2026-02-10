source 'http://rubygems.org'

gem 'heroku'
gem 'rake', '0.9.3.beta.1'
gem 'rails', '6.1.3'
gem 'jquery-rails'
gem 'haml-rails'
gem 'coffee-filter'
gem 'omniauth'
gem 'omniauth-twitter'
gem 'thumbs_up'
gem 'formtastic'

group :staging, :production do
  gem 'pg'
end

group :assets do
  gem 'sass-rails',   '~> 6.0.0'
  gem 'coffee-rails', '~> 5.0.0'
  gem 'uglifier', '>= 1.0.3'
  gem 'compass', '0.12.alpha.0'
end

group :development do
  gem 'sqlite3'
end

group :test do
  gem 'sqlite3'
  gem 'cucumber-rails'
  gem 'capybara-webkit'
  gem 'headless'
  gem 'database_cleaner'
end
