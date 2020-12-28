## The foreign key should match the reference key.  
https://qiita.com/kitakrazy/items/6a3e1936da727dbd92b3  

***

## The foreign key constraint error
If you face this error, it means there is already inconsistent data that deviates from the rules of foreign keys.  
`SQLSTATE[23000]: Integrity constraint violation: 1452 Cannot add or update a child row`  
https://hacknote.jp/archives/11243/  

***
## Multiple unique key  
The unique key name is optional.  
$table->unique(['column1', 'column2'], 'unique key name');  
https://qiita.com/komatzz/items/9a2fb15c78aad7a63a90