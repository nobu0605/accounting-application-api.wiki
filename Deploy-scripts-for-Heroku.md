`heroku run composer install`  

`heroku run php artisan migrate`

## Not usual  
`heroku run php artisan passport:install`  
  
Heroku login and generate passport key  
https://github.com/laravel/passport/issues/267#issuecomment-392222152  
`heroku ps:exec -a accounting-application-api`  
`php artisan passport:keys`  
  

`heroku run php artisan passport:client --personal`