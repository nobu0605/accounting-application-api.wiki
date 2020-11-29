`heroku run composer install`  

`heroku run php artisan migrate`

## Not usual  
`heroku run php artisan passport:install`  
  
Heroku login and generate passport key  
`heroku ps:exec -a accounting-application-api`  
`php artisan passport:keys`  
  

`heroku run php artisan passport:client --personal`