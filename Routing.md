## middleware  
We can write middleware like this.  
  
Route::middleware('auth:api', 'throttle:60,1')->group(function () {  
    // この中に書いたルーティング全てに適用される  
    Route::get('/', 'IndexController@index');  
});  
https://qiita.com/yamotuki/items/b96978f8e379e285ecb6  

***
## Naming  
Routing  
ex)financial-statement  
https://takahashi-it.com/php/laravel-plural-words/