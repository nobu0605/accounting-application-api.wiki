## How to use a instance inside a loop.  
for ($i=0; $targetTerm < $endOfTerm; $i++) {　   
  $targetTerm = $fiscalStartDate->copy()->addMonth($i)->endOfMonth()->toDateString();  
}　  
https://carbon.nesbot.com/docs/#api-macro