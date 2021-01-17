How to use Carbon.   
https://qiita.com/shosho/items/ea049f2a28586364e35c　   

## How to use an instance inside a loop.  
We have to use copy(). Otherwise it will be overwritten.  
for ($i=0; $targetTerm < $endOfTerm; $i++) {　   
  $targetTerm = $fiscalStartDate->copy()->addMonth($i)->endOfMonth()->toDateString();  
}　  
https://carbon.nesbot.com/docs/#api-macro