## I encountered this error when I executed the test command.
`PHP Fatal error:  Declaration of Tests\PassportTestCase::setUp() must be compatible with Illuminate\Foundation\Testing\TestCase::setUp(): void in /var/www/tests/PassportTestCase.php on line 11`
`Script phpunit handling the test event returned with error code 255`

After I added `void`, it worked.
https://qiita.com/stoneBK7/items/fcc898f38ee161b38ef4


## APIで"Replicating claims as headers is deprecated and will removed from v4.0."が発生した場合  
https://github.com/exceedone/exment/issues/855