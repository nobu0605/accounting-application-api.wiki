## I encountered this error when I executed the test command.
`PHP Fatal error:  Declaration of Tests\PassportTestCase::setUp() must be compatible with Illuminate\Foundation\Testing\TestCase::setUp(): void in /var/www/tests/PassportTestCase.php on line 11`
`Script phpunit handling the test event returned with error code 255`

After I added `void`, it worked.
https://qiita.com/stoneBK7/items/fcc898f38ee161b38ef4
  
  
## APIで"Replicating claims as headers is deprecated and will removed from v4.0."が発生した場合  
https://github.com/exceedone/exment/issues/855
  
  
## Setting up phpunit on GitHub actions.  
I had to set up test DB port as `DB_PORT=${{ job.services.mysql.ports['3306'] }}`. 
Also I had to set up MySQL configurations on CI/CD(laravel.yml).   
・https://crieit.net/posts/GitHub-Actions-MySQL-Laravel  
・https://zenn.dev/nagi125/articles/194f26b5da6523561039   
・[https://www.larajapan.com/2020/02/01](https://www.larajapan.com/2020/02/01/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88/)

## For test DB  
`php artisan migrate --database=mysql_test`