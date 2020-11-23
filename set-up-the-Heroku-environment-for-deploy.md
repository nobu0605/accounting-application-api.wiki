set up the variables for Heroku
https://qiita.com/yukibe/items/5c1910e259ff4e6498db

If you face this error
`  SQLSTATE[42000]: Syntax error or access violation: 1071 Specified key was too long; max key length is 767 bytes (SQL: alter table `users` add unique `use  `
  `rs_email_unique`(`email`)) `

you need to change to like this.
`'charset' => 'utf8',`
`'collation' => 'utf8_unicode_ci',`
https://qiita.com/beer_geek/items/6e4264db142745ea666f