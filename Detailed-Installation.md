1. Install Ruby 

   1. with rbenv
      ```
      brew install rbenv
      cd approvals
      rbenv install
      ```

1. Install Node
   ```
   brew install nvm
   nvm install 11.8.0
   ```
1. Install yarn
   ```
   brew install yarn
   ```
1. Bundle & Yarn install
   ```
   bundle install
   yarn install
   ```
1. Install postgres
   ```
   brew install postgres
   brew services start postgres
   psql postgres
      create role approvals with createdb login pass
   ```
1. Run foreman
   ```
   bundle exec foreman start
   ```
1. browse to [welcome](http://localhost:3000/welcome/index) to see lux cards